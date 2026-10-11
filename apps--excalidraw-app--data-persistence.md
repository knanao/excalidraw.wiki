# Local-first persistence

Active contributors: David, Marcel, Aakansha

The app saves the scene to the browser before and instead of any server. Scene state (elements plus appState) goes to localStorage, image files to IndexedDB, and the library and AI chats to their own IndexedDB stores. Everything on excalidraw.com keeps working with the network unplugged; the remote layers (collab rooms, share links) are additive.

## Purpose

`excalidraw-app/data/` implements the persistence split: synchronous small state in localStorage, binary files in IndexedDB, cross-tab coordination through version timestamps, and adapters the editor library consumes (`useHandleLibrary`, TTD chat persistence). The same `FileManager` base class also backs collaboration's Firebase file handling, so status tracking is uniform across local and remote files.

## Directory layout

```
excalidraw-app/data/
├── LocalData.ts     autosave pipeline, Locker, IndexedDB file manager, library adapters
├── localStorage.ts  import/export helpers, username, storage size probes
├── tabSync.ts       cross-tab version timestamps
├── Locker.ts        named pause locks for saving
├── FileManager.ts   abstract file fetch/save tracker, encodeFilesForUpload
├── fileStatusStore.ts  versioned snapshot store of per-file statuses
├── firebase.ts      encrypted remote persistence (rooms and share links)
├── index.ts         share-link backend client, link parsers, payload types
└── TTDStorage.ts    IndexedDB adapter for text-to-diagram chats
```

## Storage map

All keys are declared in `excalidraw-app/app_constants.ts` (`STORAGE_KEYS`):

| Key | Medium | Contents |
| --- | --- | --- |
| `excalidraw` | localStorage | non-deleted elements as JSON |
| `excalidraw-state` | localStorage | appState filtered by `clearAppStateForLocalStorage` |
| `excalidraw-collab` | localStorage | `{ username }` |
| `excalidraw-theme` | localStorage | `"light" \| "dark" \| "system"` |
| `excalidraw-debug` | localStorage | visual debugger enablement |
| `version-dataState` | localStorage | timestamp of the last data-state save |
| `version-files` | localStorage | timestamp of the last file save |
| `excalidraw-library` | localStorage | legacy library location, migration source only |
| `files-db` / `files-store` | IndexedDB | `BinaryFileData` per `FileId` |
| `excalidraw-library-db` | IndexedDB | library items under the `libraryData` key |
| `excalidraw-ttd-chats-db` | IndexedDB | saved AI chats under the `ttdChats` key |

## Autosave pipeline

`LocalData.save()` is called from `onChange` in `excalidraw-app/App.tsx` unless `LocalData.isSavePaused()`. The pause check runs synchronously, outside the debounce, so a paused session costs nothing. `_save` is a 300ms debounce (`SAVE_TO_LOCAL_STORAGE_TIMEOUT`) that:

1. Writes elements with `getNonDeletedElements()` (deleted elements are never persisted locally) and the filtered appState to the two localStorage keys via `saveDataStateToLocalStorage`. The canvas-search sidebar tab is excluded from the persisted `openSidebar`, so a search session does not reopen itself on next load. A successful write bumps the `version-dataState` timestamp and clears the quota flag.
2. Saves new image files to IndexedDB through `LocalData.fileStorage.saveFiles` (a `LocalFileManager`, see below), then invokes the `onFilesSaved` callback, which flips image elements from `pending` to `saved` using `shouldUpdateImageElementStatus`.

```mermaid
graph TD
    ON["App.tsx onChange"]
    P{"isSavePaused?<br/>(hidden tab or collab lock)"}
    D["debounce 300ms"]
    LS["localStorage<br/>excalidraw + excalidraw-state"]
    TS["tabSync<br/>version-dataState timestamp"]
    IDB["IndexedDB files-db<br/>BinaryFileData"]
    FS["FileStatusStore<br/>loading/loaded/error"]
    CB["onFilesSaved<br/>image elements → saved"]

    ON --> P
    P -->|not paused| D
    D --> LS --> TS
    D --> IDB --> CB
    IDB --> FS
```

## Debounce, flush, and unload guards

`LocalData.flushSave()` runs on `unload` and on `blur`/`visibilitychange` while hidden, so the debounce never swallows the last edits. A separate `beforeunload` handler flushes again and calls `preventUnload` (disabled with `VITE_APP_DISABLE_PREVENT_UNLOAD`) when `LocalData.fileStorage.shouldPreventUnload(elements)` says an image is mid-save. `shouldPreventUnload` only counts files currently being saved, regardless of element status, so a stuck status from a previous session never blocks closing the tab.

## The Locker: pausing saves during collaboration

`Locker` in `excalidraw-app/data/Locker.ts` holds named locks; the only lock type today is `"collaboration"`. Starting a room calls `LocalData.pauseSave("collaboration")` (Firebase owns the scene then), and closing the socket calls `resumeSave("collaboration")`. `isSavePaused()` also returns true while `document.hidden`, since a background tab cannot produce user edits worth saving.

## Quota handling

`saveDataStateToLocalStorage` catches write failures: a `DOMException` named `QuotaExceededError` (checked by `isQuotaExceededError`) sets `localStorageQuotaExceededAtom`, which `App.tsx` renders as the `localStorageQuotaExceeded` danger alert. The next successful save resets the flag. IndexedDB write failures are per-file: they land in the `erroredFiles` map and mark the corresponding image elements as errored through `updateStaleImageStatuses`.

## Cross-tab sync

`excalidraw-app/data/tabSync.ts` is a last-write-wins protocol:

- `updateBrowserStateVersion(type)` writes `Date.now()` to `version-dataState` or `version-files` and mirrors it in an in-memory map, so each tab knows what it wrote last.
- `isBrowserStorageStateNewer(type)` compares the localStorage timestamp against the in-memory one. Another tab's newer write means this tab should reload from storage.
- On `focus`/`visibilitychange`, `App.tsx` runs `syncData` (debounced to `SYNC_BROWSER_TABS_TIMEOUT`, 50ms). When not collaborating, it re-imports the localStorage scene, username, language, and library (`LibraryIndexedDBAdapter.load` → `updateLibrary`), and pulls newly saved files from IndexedDB into the scene, skipping files already loaded. Edits made in the active tab win because its saves bump the timestamps.
- `resetBrowserStateVersions()` sets both timestamps to -1. It runs after leaving a collaboration session, so any scene another tab saved while this tab was collaborating loses to the collab scene.

## FileManager and FileStatusStore

`FileManager` (`excalidraw-app/data/FileManager.ts`) is storage-agnostic: callers inject `getFiles`, `saveFiles`, and `onFileStatusChange`. It tracks four maps (fetching, saving, saved-by-version, errored) to answer `isFileTracked`, `isFileSavedOrBeingSaved` (which dedupes uploads by file `version`), `shouldPreventUnload`, and `shouldUpdateImageElementStatus`. `LocalData.fileStorage` is the `LocalFileManager` subclass wiring it to IndexedDB with `idb-keyval` (`createStore("files-db", "files-store")`); `Collab` instantiates another against Firebase Storage.

`FileStatusStore` (`excalidraw-app/data/fileStatusStore.ts`) is a `VersionedSnapshotStore` of `FileId → "loading" | "loaded" | "error"`. `App.tsx` consumes it in the `onExport` async generator: it polls `FileStatusStore.pull(sinceVersion)` until the pending count reaches zero, reporting "Loading images (n/m)..." progress, so an export waits for files still being fetched from IndexedDB or Firebase. `CustomStats` shows storage sizes computed by `getElementsStorageSize`/`getTotalStorageSize` from `excalidraw-app/data/localStorage.ts`.

`encodeFilesForUpload` (also in `FileManager.ts`) compresses each file's dataURL with `compressData` (deflate plus AES-GCM with the room or share-link key, embedding `{id, mimeType, created, lastRetrieved}` metadata) and rejects anything over `FILE_UPLOAD_MAX_BYTES` (4 MiB, aligned with the library's `MAX_ALLOWED_FILE_BYTES`).

## Obsolete file cleanup

Two separate 24-hour rules keep storage bounded:

- `LocalFileManager.clearObsoleteFiles` runs once on fresh load (from `loadImages` in `App.tsx`): it iterates the IndexedDB store and deletes any file not referenced by the current scene whose `lastRetrieved` is older than 24 hours. `lastRetrieved` is bumped every time a file is read, so a file counts as used when it is on the canvas, not when it was created.
- `isSyncableElement` in `excalidraw-app/data/index.ts` keeps deleted elements broadcastable for `DELETED_ELEMENT_TIMEOUT` (24 hours), so collaboration peers have a day to receive a deletion before it stops being synced.

## Library and TTD persistence

The library uses the editor's `useHandleLibrary` hook with two adapters from `excalidraw-app/data/LocalData.ts`: `LibraryIndexedDBAdapter` (an `idb-keyval` database named from the `excalidraw-library` key, with items stored under a `libraryData` key) and `LibraryLocalStorageMigrationAdapter`, which reads the legacy `excalidraw-library` localStorage entry and clears it after migration. `TTDIndexedDBAdapter` (`excalidraw-app/data/TTDStorage.ts`) persists text-to-diagram chats under `excalidraw-ttd-chats` for the `TTDDialog` (see [text-to-diagram](features--text-to-diagram)).

## Entry points for modification

- New persisted appState fields: check `clearAppStateForLocalStorage` in the library first; fields not cleared land in `excalidraw-state`.
- New save-pause reasons: add a lock type to `SavingLockTypes` in `excalidraw-app/data/LocalData.ts`.
- New per-file statuses: extend `FileLoadingStatus` and the consumers in `App.tsx`.
- New stores: follow the `createStore` pattern so each feature gets its own database rather than sharing `files-db`.

## Key source files

| File | Role |
| --- | --- |
| `excalidraw-app/data/LocalData.ts` | autosave, locker, IndexedDB file manager, library adapters |
| `excalidraw-app/data/localStorage.ts` | scene import, username, storage size probes |
| `excalidraw-app/data/tabSync.ts` | cross-tab version timestamps |
| `excalidraw-app/data/FileManager.ts` | file tracking base class, upload encoding |
| `excalidraw-app/data/fileStatusStore.ts` | versioned file status snapshots |
| `excalidraw-app/data/Locker.ts` | named save locks |
| `excalidraw-app/app_constants.ts` | `STORAGE_KEYS`, timeouts, size caps |
| `excalidraw-app/App.tsx` | save/flush/unload wiring and the `syncData` cross-tab path |

# Shape library

Active contributors: David, Márk, Marcel

The shape library is a per-user collection of reusable element groups. Users add a selection to the library, drag items back onto the canvas, import and export `.excalidrawlib` files, and publish libraries to `libraries.excalidraw.com`. The library is editor state, not scene state: it persists across scenes through a host-supplied adapter.

## Purpose

Keep reusable shapes out of the scene until they are needed, and let a host decide where the library lives. The library core in `packages/excalidraw/data/library.ts` is storage-agnostic: the app supplies an IndexedDB adapter, and any embedder can supply its own or none at all.

## Directory layout

```
packages/excalidraw/
├── data/
│   ├── library.ts             Library class, atom, adapters, merge, useHandleLibrary
│   ├── json.ts                serializeAsJSON / saveLibraryAsJSON
│   ├── blob.ts                loadLibraryFromBlob, loadFromBlob
│   ├── restore.ts             restoreLibraryItems (version migration)
│   └── types.ts               ExportedLibraryData, ImportedLibraryData
├── hooks/useLibraryItemSvg.ts per-item SVG rendering and cache
├── components/
│   ├── LibraryMenu.tsx        sidebar panel: pending item, add/insert handlers
│   ├── LibraryMenuItems.tsx   grid, drag, multi-select
│   ├── LibraryMenuHeaderContent.tsx  import/export/publish menu, item actions
│   ├── LibraryMenuControlButtons.tsx, LibraryMenuBrowseButton.tsx
│   ├── LibraryUnit.tsx        one library item tile
│   └── PublishLibrary.tsx     publish dialog and preview image generation
└── components/DefaultSidebar.tsx  hosts the library tab (LIBRARY_SIDEBAR_TAB)
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `Library` | `packages/excalidraw/data/library.ts` | Holds current items, serializes updates, notifies listeners |
| `libraryItemsAtom` | `packages/excalidraw/data/library.ts` | Jotai atom with `status`, `isInitialized`, `libraryItems` |
| `LibraryPersistenceAdapter` | `packages/excalidraw/data/library.ts` | `load({ source })` / `save(data)` contract |
| `LibraryMigrationAdapter` | `packages/excalidraw/data/library.ts` | `load()` / `clear()` for legacy stores |
| `mergeLibraryItems` | `packages/excalidraw/data/library.ts` | Public helper: unique items from `otherItems` first, then local |
| `useHandleLibrary` | `packages/excalidraw/data/library.ts` | Public hook: URL install, init load, migration, persistence |
| `distributeLibraryItemsOnSquareGrid` | `packages/excalidraw/data/library.ts` | Lays inserted items out in a grid |
| `validateLibraryUrl` | `packages/excalidraw/data/library.ts` | Allow-list for install URLs |
| `restoreLibraryItems` | `packages/excalidraw/data/restore.ts` | Migrates any library version to the current shape |
| `LibraryUnit` | `packages/excalidraw/components/LibraryUnit.tsx` | Renders one tile via `useLibraryItemSvg` |
| `PublishLibrary` | `packages/excalidraw/components/PublishLibrary.tsx` | Publish dialog; posts to the library backend |

## How it works

### Item format

A library item (`LibraryItem` in `packages/excalidraw/types.ts`) is `{ id, status: "published" | "unpublished", elements, created, name?, error? }`, where `elements` are non-deleted scene elements. `LibraryItems` is the array. The legacy v1 format is a bare array of element arrays; `restoreLibraryItems` in `packages/excalidraw/data/restore.ts` upgrades both. An exported library file is an `ExportedLibraryData` object with `type`, `version` (`VERSIONS.excalidrawLibrary`), `source`, and `libraryItems`.

### The Library class

`Library` is constructed by `App` and exposed through `ExcalidrawImperativeAPI.updateLibrary`. Internally it keeps `currLibraryItems` and a `prevLibraryItems` snapshot, and every mutation goes through `setLibrary`, which pushes a task onto an update queue so updates apply in order. `setLibrary` accepts a value, a promise, or a function of the latest items, clones the result, then calls `notifyListeners`.

```mermaid
graph TD
    UI["LibraryMenu / PublishLibrary"] --> UL["updateLibrary / setLibrary"]
    UL --> Q["update queue (serialized)"]
    Q --> NL["notifyListeners"]
    NL --> AT["libraryItemsAtom (jotai)"]
    NL --> CB["props.onLibraryChange"]
    NL --> EM["onLibraryUpdateEmitter (diff)"]
    EM --> HUL["useHandleLibrary persistence effect"]
    HUL --> PA["LibraryPersistenceAdapter.save"]
    PA --> DB[("IndexedDB / host store")]
    HUL --> PA2["adapter.load on init"]
    PA2 --> UL
```

`notifyListeners` sets `libraryItemsAtom` to `loading` while tasks remain and to `loaded` with `isInitialized: true` when the queue drains. On the drained path it also calls `props.onLibraryChange` with a clone and triggers `onLibraryUpdateEmitter` with a diff (`deletedItems`, `addedItems`, `updatedItems`) built by `createLibraryUpdate`. That diff is what the persistence adapter consumes.

`updateLibrary` is the public wrapper. It optionally opens the library sidebar, resolves a `LibraryItemsSource` (a value, a promise, a function, or a `Blob`), restores it, optionally prompts with a confirmation showing the item count, optionally merges through `mergeLibraryItems`, and rejects with an `AbortError` when the user cancels. `getLatestLibrary` awaits the queue before returning a clone; `resetLibrary` sets an empty library; `destroy` clears the queue and the SVG cache on unmount.

`mergeLibraryItems(localItems, otherItems)` is exported for hosts. It prepends the unique items from `otherItems` to `localItems`, where uniqueness compares element ids and `versionNonce` per index, which also detects z-order differences.

### Persistence adapters

`LibraryPersistenceAdapter` is two methods: `load({ source })` returns `{ libraryItems } | null`, and `save(data)` persists `{ libraryItems }` as-is. The `source` argument is `"load"` or `"save"` so a host can cache reads more aggressively than writes. `LibraryMigrationAdapter` adds `load()` and `clear()` for a legacy store.

Writes run through `persistLibraryUpdate`, which uses `AdapterTransaction` to serialize access with a shared `Queue`. The transaction reloads the stored library, applies the diff (deleting, adding, and replacing items, keeping DB-only items so a stale editor cannot drop them), and saves only when the resulting `getLibraryItemsHash` differs from the last saved hash. While a save is in flight, `librarySaveCounter` is non-zero and the unload listener calls `preventUnload`, so a closing tab is warned.

### The useHandleLibrary hook

`useHandleLibrary` wires a host's adapter into the editor. It takes `excalidrawAPI` plus either an `adapter` (with an optional `migrationAdapter`) or the deprecated `getInitialLibraryItems`, and an optional `validateLibraryUrl`.

Its first effect runs when `excalidrawAPI` changes, i.e. on editor mount:

- It parses install tokens from the URL with `parseLibraryTokensFromUrl`, which reads the `#addLibrary` hash key (and the legacy query key), plus a `token`. If present it fetches the library blob, validates the URL with `validateLibraryUrl`, and calls `updateLibrary` with `merge: true`, `openLibraryMenu: true`, and `defaultStatus: "published"`. When the token differs from the editor id it prompts first, waiting for the tab to gain focus if the document is hidden. Afterwards it strips the `addLibrary` key from the URL with `replaceState`. A `hashchange` listener does the same for installs that arrive while the editor is open.
- With a `migrationAdapter` it loads the legacy store, persists the items into the new adapter, and clears the legacy store; a missing legacy payload skips all of that.
- Without one it loads the adapter directly. Either way the result merges into the current library, because a URL install may have populated it first. `lastSavedLibraryItemsHash` is seeded from the loaded items.

A second effect, deliberately without dependencies so it survives editor remounts, subscribes to `onLibraryUpdateEmitter` and persists each diff through the current adapter, skipping when the hash matches. Persistence errors surface as an error message only when an editor is loaded.

### URL install flow

Libraries are installed by navigating to the editor with `#addLibrary=<url>&token=<id>`. `validateLibraryUrl` allows only `excalidraw.com` and `raw.githubusercontent.com/excalidraw/excalidraw-libraries` by default, matching the hostname from the end and the pathname from the start so subdomains and subpaths are covered; a host can pass its own validator. The install page on `libraries.excalidraw.com` links to the editor, and the editor's `window.name` is set to `"_excalidraw"` in `excalidraw-app/index.html` so the install reuses an existing editor tab instead of opening a new one. The `libraryReturnUrl` prop and `LibraryMenuBrowseButton` carry the origin back to the libraries site.

### UI

`DefaultSidebar` renders the library tab (`LIBRARY_SIDEBAR_TAB`) containing `LibraryMenu`. The panel reads `libraryItemsAtom` and shows a pending tile for the current selection, then the items grid. Adding an item builds a `LibraryItem` with a random id, `status: "unpublished"`, and `created: Date.now()`, rejects element types listed in `LIBRARY_DISABLED_TYPES`, and calls `library.setLibrary`. Inserting calls `distributeLibraryItemsOnSquareGrid` and adds the elements to the scene.

`LibraryUnit` renders one tile through `useLibraryItemSvg`, which exports the item's elements to SVG and caches the result in `libraryItemSvgsCache`. `LibraryMenuHeaderContent` holds the dropdown: import via `fileOpen` into `updateLibrary({ merge: true })`, export via `saveLibraryAsJSON` from `packages/excalidraw/data/json.ts`, remove, and publish.

`PublishLibrary` shows a dialog with a name field per item. On submit it validates names, generates a preview image by exporting each item with `exportToCanvas` and compositing the tiles onto one canvas, builds an `ExportedLibraryData` blob, and posts a `FormData` with the library, preview, and metadata to `${VITE_APP_LIBRARY_BACKEND}/submit`. On success it marks the selected items `status: "published"` and shows the returned URL. A draft of the publish form is kept in local storage through `EditorLocalStorage` under `EDITOR_LS_KEYS.PUBLISH_LIBRARY`.

### App-side wiring

`excalidraw-app/App.tsx` calls `useHandleLibrary({ excalidrawAPI, adapter: LibraryIndexedDBAdapter, migrationAdapter: LibraryLocalStorageMigrationAdapter })`. `LibraryIndexedDBAdapter` in `excalidraw-app/data/LocalData.ts` stores `LibraryPersistedData` in the `excalidraw-library-db` database under the `libraryData` key; `LibraryLocalStorageMigrationAdapter` reads and clears the legacy `excalidraw-library` local-storage key. The app also reloads library items from IndexedDB during its debounced local sync.

## Integration points

- `ExcalidrawImperativeAPI.updateLibrary` and the `onLibraryChange` prop are the public mutation and observation surface.
- `useHandleLibrary` and the two adapter interfaces are exported from `packages/excalidraw/data/library.ts` for hosts.
- `mergeLibraryItems` is exported for hosts that maintain their own library copy.
- `libraryItemsAtom` is the state source for the UI; `libraryItemSvgsCache` is cleared on `Library.destroy`.
- `LIBRARY_DISABLED_TYPES` in `@excalidraw/common` is the list of element types that cannot enter the library.

## Entry points for modification

- Change persistence semantics: `persistLibraryUpdate` and `AdapterTransaction` in `packages/excalidraw/data/library.ts`.
- Change install URL rules: `validateLibraryUrl` and `ALLOWED_LIBRARY_URLS`.
- Change merge behavior: `mergeLibraryItems` and `isUniqueItem`.
- Change the panel: `LibraryMenu.tsx`, `LibraryMenuItems.tsx`, `LibraryMenuHeaderContent.tsx`.
- Change publishing: `PublishLibrary.tsx` and the `VITE_APP_LIBRARY_BACKEND` endpoint.
- Change insertion layout: `distributeLibraryItemsOnSquareGrid`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/data/library.ts` | `Library`, `libraryItemsAtom`, adapters, `mergeLibraryItems`, `useHandleLibrary`, `validateLibraryUrl`, `distributeLibraryItemsOnSquareGrid` |
| `packages/excalidraw/data/types.ts` | `ExportedLibraryData`, `ImportedLibraryData` |
| `packages/excalidraw/data/restore.ts` | `restoreLibraryItems` |
| `packages/excalidraw/data/json.ts` | `saveLibraryAsJSON` |
| `packages/excalidraw/data/blob.ts` | `loadLibraryFromBlob` |
| `packages/excalidraw/hooks/useLibraryItemSvg.ts` | Item SVG export and cache |
| `packages/excalidraw/components/LibraryMenu.tsx` | Panel and add/insert logic |
| `packages/excalidraw/components/LibraryMenuItems.tsx` | Grid, drag, multi-select |
| `packages/excalidraw/components/LibraryMenuHeaderContent.tsx` | Import, export, publish menu |
| `packages/excalidraw/components/LibraryUnit.tsx` | Item tile |
| `packages/excalidraw/components/PublishLibrary.tsx` | Publish dialog and backend submit |
| `packages/excalidraw/components/LibraryMenuBrowseButton.tsx` | Link to `libraries.excalidraw.com` |
| `excalidraw-app/data/LocalData.ts` | `LibraryIndexedDBAdapter`, `LibraryLocalStorageMigrationAdapter` |
| `excalidraw-app/App.tsx` | `useHandleLibrary` wiring |

## Where to read more

The library item format is documented from the serialized-schema side in [data models](reference--data-models), the host-side helpers in [API utilities](api--utilities), and the app's IndexedDB wiring in [local-first persistence](apps--excalidraw-app--data-persistence).

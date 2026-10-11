# Scene data and serialization

Active contributors: David, Márk, Marcel

A scene leaves the editor as a `.excalidraw` JSON document and comes back through a restore layer that upgrades years of older formats. The same layer backs `.excalidrawlib` libraries, PNG and SVG files with embedded scenes, encrypted share links, and collaboration reconciliation. This page covers the format, the restore pipeline, and the encode and encryption primitives underneath.

## Purpose

Keep one canonical in-memory model and one canonical on-disk format, with all compatibility code in one place. `serializeAsJSON` writes the current `ExportedDataState`; `restore.ts` accepts anything older and produces the current element and app-state shapes. File loading, PNG/SVG embedding, and library import all funnel through the same restore functions, so a fix to a legacy migration applies everywhere.

## Directory layout

```
packages/excalidraw/data/
├── types.ts             ExportedDataState, ImportedDataState, library data types, LegacyAppState
├── json.ts              serializeAsJSON, saveAsJSON, loadFromJSON, library serialization, validators
├── blob.ts              loadFromBlob, loadSceneOrLibraryFromBlob, loadLibraryFromBlob, image helpers
├── restore.ts           1.4k lines: restoreElement(s), restoreAppState, restoreLibraryItems, migrations
├── reconcile.ts         reconcileElements, shouldDiscardRemoteElement
├── encode.ts            byte/base64 helpers, encode/decode, compressData/decompressData
├── encryption.ts        AES-GCM key generation, encryptData, decryptData
├── image.ts             PNG tEXt metadata read/write
├── library.ts           Library class, persistence adapter, merge and hash helpers
├── EditorLocalStorage.ts  typed localStorage access
├── filesystem.ts        fileOpen, fileSave over browser-fs-access
├── resave.ts            resaveAsImageWithScene
└── index.ts             exportCanvas, prepareElementsForExport, loadFromBlob re-export
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `serializeAsJSON` | `packages/excalidraw/data/json.ts` | Writes the `ExportedDataState` document for `"local"` or `"database"` |
| `ExportedDataState` | `packages/excalidraw/data/types.ts` | `{ type, version, source, elements, appState, files }` |
| `ImportedDataState` | `packages/excalidraw/data/types.ts` | The permissive input shape, including legacy keys |
| `restoreElements` | `packages/excalidraw/data/restore.ts` | Migrates an element array; optional binding repair, dimension refresh, invisible-element deletion |
| `restoreElement` | `packages/excalidraw/data/restore.ts` | Migrates one element and stamps defaults |
| `restoreAppState` | `packages/excalidraw/data/restore.ts` | Migrates app state, applies defaults, handles legacy keys |
| `restoreLibraryItems` | `packages/excalidraw/data/restore.ts` | Migrates v1/v2 library items |
| `loadFromBlob` | `packages/excalidraw/data/blob.ts` | Reads a blob, parses, restores, returns scene data |
| `loadSceneOrLibraryFromBlob` | `packages/excalidraw/data/blob.ts` | Same, but accepts library files too |
| `reconcileElements` | `packages/excalidraw/data/reconcile.ts` | Merges local and remote elements for collaboration |
| `compressData` / `decompressData` | `packages/excalidraw/data/encode.ts` | Length-prefixed, encrypted, deflated payload container |
| `encryptData` / `decryptData` | `packages/excalidraw/data/encryption.ts` | AES-GCM over a 12-byte IV |
| `encodePngMetadata` / `decodePngMetadata` | `packages/excalidraw/data/image.ts` | Scene JSON in a PNG `tEXt` chunk |
| `Library` | `packages/excalidraw/data/library.ts` | Library items, persistence adapter, `useHandleLibrary` |
| `EditorLocalStorage` | `packages/excalidraw/data/EditorLocalStorage.ts` | `has`/`get`/`set`/`delete` over `window.localStorage` |

## How it works

```mermaid
graph TD
    subgraph Save
        EL["elements + appState + files"] --> SJ["serializeAsJSON(elements, appState, files, type)"]
        SJ --> CL["cleanAppStateForExport (local) / clearAppStateForDatabase (database)"]
        CL --> DOC["type, version, source, elements, appState, files"]
        DOC --> BLOB["Blob(MIME_TYPES.excalidraw) → fileSave"]
    end

    subgraph Load
        B["Blob / File"] --> PFC["parseFileContents: text, PNG tEXt, or SVG payload"]
        PFC --> JP["JSON.parse"]
        JP --> V{"isValidExcalidrawData?"}
        V -->|yes| RE["restoreElements(repairBindings, deleteInvisibleElements)"]
        RE --> RA["restoreAppState(appState, localAppState)"]
        RA --> SCENE["scene data"]
        V -->|no| LIB{"isValidLibrary?"}
        LIB -->|yes| RLI["restoreLibraryItems"]
    end

    subgraph Collab
        LOCAL["local elements"] --> REC["reconcileElements(local, remote, appState)"]
        REMOTE["remote elements"] --> REC
        REC --> ORD["orderByFractionalIndex + syncInvalidIndices"]
    end

    subgraph Share link
        ENC["encode / compressData(encryptionKey)"] --> PAYLOAD["encrypted payload"]
        PAYLOAD --> DEC["decompressData / decode"]
    end
```

### The `.excalidraw` format

`serializeAsJSON(elements, appState, files, type)` writes an `ExportedDataState`:

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [ /* ExcalidrawElement[] */ ],
  "appState": { /* cleaned app state */ },
  "files": { /* BinaryFiles, local only */ }
}
```

`type` is `EXPORT_DATA_TYPES.excalidraw` (`"excalidraw"`), `version` is `VERSIONS.excalidraw` (currently `2`), and `source` is `window.EXCALIDRAW_EXPORT_SOURCE` or `window.location.origin` (`packages/common/src/constants.ts`). For `"local"` output the app state goes through `cleanAppStateForExport` and files are filtered to those still referenced by non-deleted elements; for `"database"` output the app state goes through `clearAppStateForDatabase` and files are dropped, because the caller stores them separately. `serializeLibraryAsJSON` writes the `.excalidrawlib` equivalent with `libraryItems`.

### The restore layer

`restore.ts` is 1.4k lines because it is the only place that understands old shapes. `restoreElement` takes an arbitrary object and fills every field the current `ExcalidrawElement` requires, converting legacy properties (`boundElementIds` to `boundElements`, `strokeSharpness` to `roundness`) and stamping defaults. Two version fields matter: `version: element.version || 1`, because `getSceneVersion` only picks up elements with `version > 0`, and `versionNonce: element.versionNonce ?? 0`, which collaboration uses to break ties. `restoreElements` runs `restoreElement` over the array, drops legacy `selection` elements, de-duplicates ids, and can repair arrow bindings, refresh text dimensions, and delete invisibly small elements. `restoreAppState` migrates legacy app-state keys first (`LegacyAppStateMigrations`, currently `isSidebarDocked`), then applies `getDefaultAppState()` for every missing key, preferring supplied values over local ones. `restoreLibraryItems` handles both library schema versions.

`App.initializeScene` and `loadSceneOrLibraryFromBlob` both call these functions, so an imported file and `props.initialData` take the same path.

### Loading from a blob

`loadFromBlob` delegates to `loadSceneOrLibraryFromBlob`, which first calls `parseFileContents`. That function returns the embedded JSON string: for `image/png` it reads the `tEXt` chunk via `decodePngMetadata`; for `image/svg+xml` it decodes the base64 payload via `decodeSvgBase64Payload`; otherwise it reads the blob text. It then `JSON.parse`s, validates with `isValidExcalidrawData` or `isValidLibrary`, restores, and returns `{ elements, appState, files }`. A missing scene in an image raises `ImageSceneDataError`. `loadFromBlob` throws when the file is not a scene; `loadLibraryFromBlob` and `parseLibraryJSON` handle library files.

### Reconciliation

`reconcileElements(localElements, remoteElements, localAppState)` is the collaboration merge. For each remote element it decides with `shouldDiscardRemoteElement` whether to keep the local copy: yes when the local element is currently being edited (`editingTextElement`, `resizingElement`, `newElement`), when it has a higher `version`, or when versions tie and the local `versionNonce` is lower. The result is ordered by fractional index, then `syncInvalidIndices` de-duplicates conflicting indices. A throttled dev-only validator checks fractional-index integrity. See [../../apps/excalidraw-app/collaboration.md](apps--excalidraw-app--collaboration).

### Encode and encryption

`packages/excalidraw/data/encode.ts` holds the low-level primitives. `toByteString`, `stringToBase64`, `base64ToString`, `base64ToArrayBuffer`, and `base64urlToString` convert between text, byte strings, and base64. `encode({ text, compress })` deflates text with pako and wraps it in `{ version, encoding: "bstring", compressed, encoded }`; `decode` reverses it and inflates when compressed. `compressData` and `decompressData` build the binary container used for encrypted files and share links: a version chunk, then length-prefixed chunks (`concatBuffers`/`splitBuffers`), with a `FileEncodingInfo` header (`version: 2`, `compression: "pako@1"`, `encryption: "AES-GCM"`), a metadata chunk, and the encrypted data.

`packages/excalidraw/data/encryption.ts` provides `createIV` (12 random bytes), `generateEncryptionKey` (AES-GCM, 128-bit, exported as a JWK `k` string), `getCryptoKey`, `encryptData`, and `decryptData`. The app uses these for share links; see [../../apps/excalidraw-app/share-links.md](apps--excalidraw-app--share-links).

### Local storage and images

`EditorLocalStorage` is a thin, error-tolerant wrapper over `window.localStorage` keyed by `EDITOR_LS_KEYS`. Image files are handled in `data/blob.ts` and `data/image.ts`: `generateIdFromFile` derives a `FileId` from a SHA-1 digest (falling back to a random id), `getDataURL`/`getDataURL_sync` produce data URLs, `resizeImageFile` and `normalizeFile` prepare pasted images, and `SVGStringToFile` wraps SVG text. `encodePngMetadata`/`decodePngMetadata` store the scene JSON in a PNG `tEXt` chunk with the `MIME_TYPES.excalidraw` keyword.

## Integration points

- `serializeAsJSON`, `loadFromBlob`, `loadSceneOrLibraryFromBlob`, `loadLibraryFromBlob`, `restore*`, `reconcileElements`, `serializeLibraryAsJSON`, `mergeLibraryItems`, and `getLibraryItemsHash` are all public exports of `packages/excalidraw/index.tsx`.
- `exportCanvas` and `prepareElementsForExport` in `packages/excalidraw/data/index.ts` handle PNG/SVG export and embedding; `packages/excalidraw/data/resave.ts` re-saves an opened image file with the scene.
- The app consumes `reconcileElements` for collaboration and `compressData`/`encryptData` for share links and Firebase persistence.
- `api.updateScene` accepts `ImportedDataState`-shaped data, so hosts can feed restored scenes without going through a blob.

## Entry points for modification

- Add a legacy element migration: `restoreElement` in `packages/excalidraw/data/restore.ts`.
- Add a legacy app-state migration: `LegacyAppStateMigrations` in `packages/excalidraw/data/restore.ts`.
- Change what is stored: `APP_STATE_STORAGE_CONF` in `packages/excalidraw/appState.ts`, then `serializeAsJSON`.
- Change the file envelope: `ExportedDataState` in `packages/excalidraw/data/types.ts` and `serializeAsJSON` in `packages/excalidraw/data/json.ts`.
- Change the encrypted container: `compressData`/`decompressData` in `packages/excalidraw/data/encode.ts`.
- Change collaboration merge rules: `shouldDiscardRemoteElement` and `reconcileElements` in `packages/excalidraw/data/reconcile.ts`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/data/json.ts` | `serializeAsJSON`, `saveAsJSON`, `loadFromJSON`, library serialization, `isValidExcalidrawData`, `isValidLibrary` |
| `packages/excalidraw/data/types.ts` | `ExportedDataState`, `ImportedDataState`, library types, `LegacyAppState` |
| `packages/excalidraw/data/restore.ts` | `restoreElement(s)`, `restoreAppState`, `restoreLibraryItems`, legacy migrations |
| `packages/excalidraw/data/blob.ts` | `loadFromBlob`, `loadSceneOrLibraryFromBlob`, `parseFileContents`, image helpers |
| `packages/excalidraw/data/reconcile.ts` | `reconcileElements`, `shouldDiscardRemoteElement` |
| `packages/excalidraw/data/encode.ts` | Byte/base64 helpers, `encode`/`decode`, `compressData`/`decompressData` |
| `packages/excalidraw/data/encryption.ts` | `generateEncryptionKey`, `encryptData`, `decryptData`, `createIV` |
| `packages/excalidraw/data/image.ts` | PNG `tEXt` metadata read and write |
| `packages/excalidraw/data/library.ts` | `Library`, persistence adapter, merge and hash helpers |
| `packages/excalidraw/data/EditorLocalStorage.ts` | Typed localStorage access |
| `packages/excalidraw/data/filesystem.ts` | `fileOpen`, `fileSave` |
| `packages/excalidraw/appState.ts` | `cleanAppStateForExport`, `clearAppStateForDatabase`, storage config |

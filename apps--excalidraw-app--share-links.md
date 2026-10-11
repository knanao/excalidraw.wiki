# Shareable links

Active contributors: David, Marcel, Aakansha

A shareable link is a frozen, encrypted snapshot of the scene stored behind a short URL: `#json=<id>,<key>`. Anyone with the link can decrypt and view the scene; nobody without the key can, including the storage backend. Links are read-only by construction and never sync back.

## Purpose

`excalidraw-app/data/index.ts` holds the backend client (`exportToBackend`, `importFromBackend`) and the link grammar; `excalidraw-app/share/ShareDialog.tsx` is the UI. Share links complement [live collaboration](apps--excalidraw-app--collaboration) rooms: a room is a live session on `#room=`, a share link is a point-in-time export on `#json=`.

## How a link is made

`onExportToBackend` in `excalidraw-app/App.tsx` (triggered from `ShareDialog` or the command palette) rejects empty scenes, then calls `exportToBackend` in `excalidraw-app/data/index.ts`:

1. `generateEncryptionKey("string")` creates a fresh 128-bit AES-GCM key.
2. `compressData(serializeAsJSON(elements, appState, files, "database"))` serializes with the database export mode (local-only appState fields excluded), deflates, and encrypts; the IV is embedded in the buffer.
3. The buffer is POSTed to `VITE_APP_BACKEND_V2_POST_URL` (production: `https://json.excalidraw.com/api/v2/post/`), which answers `{id}`. A `RequestTooLargeError` class in the response produces the "too big" error message; anything else produces the generic failure.
4. Initialized image files are `encodeFilesForUpload`'d with the same key (4 MiB cap) and uploaded to Firebase Storage under `/files/shareLinks/<id>` (`FIREBASE_STORAGE_PREFIXES.shareLinkFiles`).
5. The URL is built with `url.hash = "json=<id>,<key>"`, so the key lands in the fragment and is never sent to any server. `App.tsx` shows the result in the library's `ShareableLinkDialog`.

```mermaid
graph TD
    A["ShareDialog / command palette"]
    B["exportToBackend (data/index.ts)"]
    K["generateEncryptionKey"]
    C["compressData(serializeAsJSON)"]
    POST["POST json.excalidraw.com/api/v2/post/"]
    FB["Firebase Storage<br/>files/shareLinks/id"]
    L["#json=id,key"]
    D["ShareableLinkDialog"]

    A --> B --> K --> C
    C --> POST --> L
    C --> FB
    L --> D
```

## URL anatomy

`https://excalidraw.com/#json=<id>,<key>` where:

- `<id>` is the document id minted by the storage backend.
- `<key>` is the client-generated AES-GCM key as a base64url string.
- Everything after `#` stays in the browser; fragments are not part of HTTP requests.

`initializeScene` in `excalidraw-app/App.tsx` parses it with `/^#json=([a-zA-Z0-9_-]+),([a-zA-Z0-9_-]+)$/`. If the current scene is non-empty, the `OverwriteConfirmDialog` asks whether to replace it; declining clears the hash with `history.replaceState` and keeps the local scene (and defers resolution until the tab is focused when the link was opened in a background tab, issue #1919).

## Import path

`importFromBackend(id, key)` fetches `VITE_APP_BACKEND_V2_GET_URL` + id (production: `https://json.excalidraw.com/api/v2/`), then `decompressData` with the key and parses the JSON. If the current format fails, `legacy_decodeFromBackend` retries two historical layouts: ciphertext prefixed with a fixed-length IV, then ciphertext under a fixed IV for the oldest links. Elements are restored with `restoreElements` and bumped against the local scene (`bumpElementVersions`), and appState restores with the local appState as the fallback baseline because the backend payload does not include local-only settings. The scene opens with `scrollToContent`, and the hash is cleared so a reload does not re-import.

## Image files behind a link

Scenes are stored without their images, so `loadImages` in `excalidraw-app/App.tsx` handles files for any external scene: it collects `fileId`s from initialized image elements, marks them `loading` in `FileStatusStore`, calls `loadFilesFromFirebase("files/shareLinks/<id>", key, fileIds)`, adds the decrypted files with `excalidrawAPI.addFiles`, marks them `loaded` or `error`, and pushes errored elements to `status: "error"` via `updateStaleImageStatuses`. The same flow serves collaboration rooms from their own prefix.

## ShareDialog modes

`shareDialogStateAtom` opens the dialog as `"share"` or `"collaborationOnly"`:

- `ShareDialogPicker` (no active room): a "start session" section (live collaboration), and in `"share"` mode a second section with the "create link" button that runs `onExportToBackend`. Opened from the top-right `LiveCollaborationTrigger`, the main menu, or the command palette.
- `ActiveRoomDialog` (an `activeRoomLinkAtom` is set): username field (`collabAPI.setUsername`), the readonly room link, copy to clipboard (`copyTextToSystemClipboard`), `navigator.share` where supported, and the stop-session button. This is the room UI, not the share-link UI.

`QRCode` (`excalidraw-app/share/QRCode.tsx`) renders the active room link as an inline SVG. The generator lives in a lazy chunk (`excalidraw-app/share/qrcode.chunk.ts`, built on the `uqr` library) so the QR code does not load with the app. A load failure renders nothing rather than an error state.

## Read-only semantics

A `#json=` link points at one immutable snapshot:

- Opening it never writes to the backend. Subsequent edits stay in the browser through [local persistence](apps--excalidraw-app--data-persistence).
- There is no update-in-place API; sharing an updated scene produces a new id and a new link.
- Recipients do not see each other, and there is no cursor or presence data, because nothing relays between viewers.
- Image files are also immutable uploads under the link's id.

## Share links vs collab links

| | `#json=<id>,<key>` | `#room=<id>,<key>` |
| --- | --- | --- |
| State | snapshot at export time | live, continuously merged |
| Transport | HTTP GET on open | socket.io relay plus Firebase |
| Writes back | never | every change broadcasts |
| Storage | json.excalidraw.com + `files/shareLinks/<id>` | Firestore `scenes/<id>` + `files/rooms/<id>` |
| Key location | URL fragment only | URL fragment only |
| Key validation | none on import | 22-character check, else `invalidEncryptionKey` |
| Presence | none | cursors, idle state, follow mode |

Both use the same AES-GCM primitives from `packages/excalidraw/data/encryption.ts`; the encryption details and threat model are in [security](security) and the serialization formats in [scene data](packages--excalidraw--scene-data).

## Entry points for modification

- Backend URLs: `VITE_APP_BACKEND_V2_GET_URL` / `VITE_APP_BACKEND_V2_POST_URL` in `.env.production` (see [deployment](deployment)).
- Link grammar: the regexes in `initializeScene` (`excalidraw-app/App.tsx`) and `excalidraw-app/data/index.ts` must stay in sync with `RE_COLLAB_LINK`-style patterns.
- File size caps: `FILE_UPLOAD_MAX_BYTES` in `excalidraw-app/app_constants.ts`, aligned with the library's `MAX_ALLOWED_FILE_BYTES`.

## Key source files

| File | Role |
| --- | --- |
| `excalidraw-app/data/index.ts` | `exportToBackend`, `importFromBackend`, legacy decode, link grammar |
| `excalidraw-app/App.tsx` | `initializeScene` handling, `loadImages`, `onExportToBackend`, `ShareableLinkDialog` |
| `excalidraw-app/share/ShareDialog.tsx` | dialog modes and room link UI |
| `excalidraw-app/share/QRCode.tsx` | lazy QR rendering |
| `excalidraw-app/data/firebase.ts` | `saveFilesToFirebase` / `loadFilesFromFirebase` for link images |
| `excalidraw-app/data/FileManager.ts` | `encodeFilesForUpload` and status updates |
| `excalidraw-app/app_constants.ts` | backend prefixes, size cap, timeouts |

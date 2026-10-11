# Live collaboration

Active contributors: David, Marcel, Aakansha

Rooms are the real-time layer of excalidraw.com: multiple people editing one scene over a socket.io relay, with every payload encrypted in the browser and the decryption key confined to the URL fragment. `excalidraw-app/collab/` implements the client side; the relay server only sees room ids and ciphertext. Firebase stores encrypted snapshots so rooms survive disconnects and server restarts.

## Directory layout

```
excalidraw-app/collab/
├── Collab.tsx       room state machine: lifecycle, presence, merging, persistence
├── Portal.tsx        socket.io transport: join, broadcast, encryption
└── CollabError.tsx  warning indicator for save/broadcast failures
```

Supporting code lives elsewhere: link generation and payload types in `excalidraw-app/data/index.ts`, Firebase scene and file persistence in `excalidraw-app/data/firebase.ts`, protocol constants in `excalidraw-app/app_constants.ts`.

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| Collab | `excalidraw-app/collab/Collab.tsx` | class component holding room state, merge logic, throttled queues, presence |
| Portal | `excalidraw-app/collab/Portal.tsx` | owns the socket; joins rooms, encrypts and emits broadcasts |
| CollabAPI | `excalidraw-app/collab/Collab.tsx` | the method surface the rest of the app calls (`collabAPIAtom`) |
| SocketUpdateDataSource | `excalidraw-app/data/index.ts` | payload type for each message subtype |
| generateCollaborationLinkData | `excalidraw-app/data/index.ts` | room id + key generation, `#room=` link formatting |
| isSyncableElement | `excalidraw-app/data/index.ts` | which elements are worth broadcasting |
| saveToFirebase / loadFromFirebase | `excalidraw-app/data/firebase.ts` | encrypted scene snapshots in Firestore |
| CollabError | `excalidraw-app/collab/CollabError.tsx` | animated warning tooltip driven by `collabErrorIndicatorAtom` |

## Room lifecycle

**Start.** `ShareDialog` calls `collabAPI.startCollaboration(null)`. `generateCollaborationLinkData()` creates a roomId from 10 crypto-random bytes (`ROOM_ID_BYTES`, hex-encoded in `generateRoomId`) and a fresh 128-bit AES-GCM key (`generateEncryptionKey()` from `packages/excalidraw/data/encryption.ts`, 22 base64url characters). The link `#room=<id>,<key>` is pushed with `history.pushState`. If the user has no username yet, one is generated from `@excalidraw/random-username`. Collaboration sets `isCollaboratingAtom` and pauses local autosave (`LocalData.pauseSave("collaboration")`). `socket.io-client` is imported lazily so it stays out of the main bundle.

**New room vs existing room.** Creating a room keeps the current scene: saved image elements flip to `pending`, deleted elements are dropped from the array before the first save so sensitive deletions do not reach the server, and the scene is immediately persisted (`saveCollabRoomToFirebase`). Joining an existing room instead calls `excalidrawAPI.resetScene()`, so local content never leaks into someone else's room.

**Join.** The server greets the socket with `init-room`; the client replies `join-room <roomId>`. Existing members receive `new-user` and each broadcasts a full `SCENE_INIT`. The roster arrives via `room-user-change`, which calls `setCollaborators` (each socket id becomes a `Collaborator` entry; the local user's entry is seeded locally because a client never receives its own broadcasts).

**First-in-room and reconnect.** If the socket is alone, the server emits `first-in-room` and the client loads the scene from Firestore (`initializeRoom({fetchScene: true})` → `loadFromFirebase`). Two fallbacks do the same: a 5-second timer (`INITIAL_SCENE_UPDATE_TIMEOUT`) if no `SCENE_INIT` arrives, and a `connect_error` handler if the relay is unreachable. Firebase is the source of truth; the relay is best-effort fan-out.

**Leave.** `stopCollaboration(keepRemoteState = true)` cancels the throttled broadcast and save queues, saves the room one last time, and then either keeps the remote scene in the editor or, after a `confirm()` prompt, discards it: tab-sync version timestamps are reset (`resetBrowserStateVersions`) so stale writes from other tabs do not win, the URL is pushed back to the origin, the socket closes, file tracking resets, saved images flip to `pending`, and local autosave resumes (`LocalData.resumeSave("collaboration")`). `beforeunload` during a session saves to Firebase and calls `preventUnload` when the scene is not yet saved (`isSavedToFirebase`) or an image is mid-upload.

## Transport

`Portal` emits `join-room`; outgoing payloads go through `_broadcastSocketData`, which emits `server-broadcast` (or `server-volatile-broadcast` for presence, which socket.io may drop instead of queueing). Incoming events: `init-room`, `new-user`, `room-user-change`, `first-in-room`, `client-broadcast`, and `user-follow-room-change`. The socket connects to `VITE_APP_WS_SERVER_URL` (production: `https://oss-collab.excalidraw.com`, dev: `http://localhost:3002`) with `transports: ["websocket", "polling"]`. `Portal.socketInitialized` gates all emits until the room is initialized.

## Encryption, and why the key never leaves the fragment

Every broadcast is `JSON.stringify` of a `SocketUpdateData` variant, encoded to bytes, then `encryptData(roomKey, bytes)`: AES-GCM with a fresh random 12-byte IV per message. The roomKey exists only in the URL fragment. Fragments are not sent in HTTP requests, so the relay server, Firebase, and any logs in between see only the roomId, the IV, and the ciphertext. Decryption failures alert the user (`decryptFailed`) and yield an `INVALID_RESPONSE` sentinel. On load, `getCollaborationLinkData` rejects keys that are not exactly 22 characters (`invalidEncryptionKey`). The full threat model is in [security](security); the primitives are described in [scene data](packages--excalidraw--scene-data).

## Message types

`WS_SUBTYPES` in `excalidraw-app/app_constants.ts`, payload shapes in `SocketUpdateDataSource`:

| Subtype | Payload | Delivery |
| --- | --- | --- |
| SCENE_INIT | full element array | on `new-user`, sent once, `syncAll` enforced |
| SCENE_UPDATE | changed elements | deltas, plus the periodic full resync |
| MOUSE_LOCATION | pointer (x, y, pointer or laser tool), button, selectedElementIds, username, socketId | volatile |
| IDLE_STATUS | userState (active/idle/away), username, socketId | volatile |
| USER_VISIBLE_SCENE_BOUNDS | sceneBounds, username, socketId | volatile, targeted at `follow@<socketId>` |
| INVALID_RESPONSE | none | local sentinel for failed decryptions |

## Delta broadcasts and the 20-second resync

`excalidraw-app/App.tsx` passes every `onChange` to `collabAPI.syncElements()`. `broadcastElements` first checks the scene version against `lastBroadcastedOrReceivedSceneVersion` so its own merges are not rebroadcast. Inside `Portal.broadcastScene`, only elements whose `version` is newer than the per-element `broadcastedElementVersions` map entry are sent, and only "syncable" ones qualify (`isSyncableElement`: not deleted unless deleted within the last 24 hours per `DELETED_ELEMENT_TIMEOUT`, and not invisibly small). Each delta broadcast also schedules `queueBroadcastAllElements`, throttled by lodash to one full-scene `SCENE_UPDATE` per 20 seconds (`SYNC_FULL_SCENE_INTERVAL_MS`), which resets the version map. A client that missed deltas therefore converges within 20 seconds. `queueSaveToFirebase` mirrors the scene to Firestore on the same 20-second cadence (trailing edge only).

## Merging remote updates

`_reconcileElements` in `excalidraw-app/collab/Collab.tsx`:

1. `restoreElements(remoteElements, existingElements)` rehydrates remote elements (reconciling would otherwise regenerate elements like `appState.newElement` and break local state).
2. `reconcileElements(existing, remote, appState)` merges by element version; the algorithm lives in the library, see [scene data](packages--excalidraw--scene-data).
3. `bumpElementVersions` keeps local versions monotonic.
4. `lastBroadcastedOrReceivedSceneVersion` is set to the merged version *before* `updateScene`, so the merge is not echoed back to the room.

`handleRemoteSceneUpdate` pushes the result with `CaptureUpdateAction.NEVER`, keeping remote edits out of the local undo history, and throttles image fetching (`loadImageFiles`, 500ms) to pull any new files from Firebase Storage.

## Presence

Cursors: `onPointerUpdate` is throttled to 33ms (`CURSOR_SYNC_TIMEOUT`, about 30fps) and only broadcasts single-pointer gestures (`pointersMap.size < 2`). Idle detection in `Collab` listens for `pointermove` and `visibilitychange`: an `IDLE_THRESHOLD` timeout reports idle, an `ACTIVE_THRESHOLD` interval reports active, hidden tabs report away. Both go out as volatile `IDLE_STATUS` broadcasts. `setCollaborators`/`updateCollaborator` feed `excalidrawAPI.updateScene({ collaborators })`, which drives avatars and the user list.

## Follow mode

`onUserFollow` (from the library) drives `setUserToFollow`. Following emits `user-follow {action: "FOLLOW", userToFollow}`; unfollow emits `UNFOLLOW` for the previous target. The server tracks followers per followed user and replies `user-follow-room-change` with the follower socket ids, stored in `followedBy`. While anyone follows, each scroll/zoom change relays `getVisibleSceneBounds()` as a volatile `USER_VISIBLE_SCENE_BOUNDS` message to a server-side room named `follow@<socketId>`. The follower zooms with `zoomToFitBounds(fit: "contain")`. Cross-follows (two users following each other) are ignored to avoid feedback loops, and following stops automatically if the target leaves the room. `excalidraw-app/App.tsx` renders the `viewportStatusFrame` labeled "Following <username>" with an unfollow button.

## Firebase fallback

`excalidraw-app/data/firebase.ts`:

- Firestore document `scenes/<roomId>` stores `{sceneVersion, iv, ciphertext}` (`FirebaseStoredScene`). `saveToFirebase` runs a Firestore transaction: if the document is missing it creates one; otherwise it decrypts the stored scene, runs `reconcileElements` against it, and updates, so concurrent savers merge instead of clobbering. A `WeakMap` keyed by socket (`FirebaseSceneVersionCache`) tracks the last saved version for `isSavedToFirebase`.
- Image files go to Storage under `files/rooms/<roomId>/<fileId>` (`FIREBASE_STORAGE_PREFIXES.collabFiles`), each deflated and encrypted with the room key by `encodeFilesForUpload` (4 MiB cap, `FILE_UPLOAD_MAX_BYTES`), uploaded with a one-year `cache-control` (`FILE_CACHE_MAX_AGE_SEC`). `loadFilesFromFirebase` fetches via the public download URL and decompresses with the room key.
- The rules in `firebase-project/firestore.rules` and `firebase-project/storage.rules` allow `get`/`write` but never `list`.

## Failure modes

`onOfflineStatusToggle` listens to `online`/`offline` and sets `isOfflineAtom`; while collaborating, `excalidraw-app/App.tsx` renders the `collabOfflineWarning` alert. Save failures set `collabErrorIndicatorAtom`, which renders the animated `CollabError` tooltip, and show a one-time dialog per message (`collabSaveFailed`, or `collabSaveFailed_sizeExceeded` when the payload is too large). Socket `connect_error` falls back to Firebase as described above.

## The CollabAPI surface

Everything outside `collab/` talks to rooms through `collabAPIAtom`:

| Method | Purpose |
| --- | --- |
| `isCollaborating()` | current session state (also `isCollaboratingAtom`) |
| `startCollaboration(roomLinkData)` | create or join a room; resolves a scene promise |
| `stopCollaboration(keepRemoteState?)` | leave, with a discard confirm |
| `syncElements(elements)` | broadcast deltas and queue the Firestore save |
| `onPointerUpdate` | throttled cursor broadcasts |
| `fetchImageFilesFromFirebase({elements, forceFetchFiles?})` | pull room image files |
| `setUsername` / `getUsername` | persisted under the `excalidraw-collab` key |
| `getActiveRoomLink` / `setCollabError` / `setUserToFollow` | link display, errors, follow |

Shared atoms: `isCollaboratingAtom`, `isOfflineAtom`, `activeRoomLinkAtom`, `userToFollowAtom`, `collabErrorIndicatorAtom`. `Collab` itself renders nothing except error dialogs; it is mounted as an invisible child of `<Excalidraw>` and skipped entirely when running in an iframe.

## A room session

```mermaid
sequenceDiagram
    participant A as Client A (creates room)
    participant S as socket.io relay
    participant F as Firebase
    participant B as Client B (opens link)

    A->>A: roomId = 10 random bytes, roomKey = AES-GCM key
    A->>A: history.pushState #room=id,key
    A->>S: connect, join-room id
    S-->>A: init-room
    S-->>A: first-in-room
    A->>F: saveToFirebase scenes/id (encrypted)
    A->>F: upload files/rooms/id (encrypted)
    Note over B: B opens the link; the key stays in the fragment
    B->>S: connect, join-room id
    S-->>A: new-user
    A->>S: server-broadcast SCENE_INIT (AES-GCM, full scene)
    S-->>B: client-broadcast SCENE_INIT
    B->>B: decrypt, reconcileElements, render
    S-->>A: room-user-change [A, B]
    S-->>B: room-user-change [A, B]
    B->>S: server-broadcast SCENE_UPDATE (deltas)
    S-->>A: client-broadcast SCENE_UPDATE
    A->>A: reconcile, bump versions, no rebroadcast
    Note over A,B: every 20s: full SCENE_UPDATE resync<br/>plus throttled Firestore save
    B->>S: server-volatile-broadcast MOUSE_LOCATION / IDLE_STATUS
    B->>S: user-follow (FOLLOW)
    S-->>A: user-follow-room-change [B]
    A->>S: server-volatile-broadcast USER_VISIBLE_SCENE_BOUNDS (room follow@A)
```

## Dev and test hooks

`window.collab` exposes the `Collab` instance in dev and test environments. `?collaborators=N` (`excalidraw-app/debugCollaborators.ts`) seeds N fake collaborators to exercise avatar UI without a room. `excalidraw-app/tests/collab.test.tsx` runs the full app with Firebase and socket.io mocked and asserts store-increment batching plus undo/redo across force-deleted elements, including the deletion pass that runs on `startCollaboration`.

## Key source files

| File | Role |
| --- | --- |
| `excalidraw-app/collab/Collab.tsx` | room state machine, merge path, throttled queues, `CollabAPI` |
| `excalidraw-app/collab/Portal.tsx` | socket transport, encryption, per-element version map |
| `excalidraw-app/collab/CollabError.tsx` | error indicator |
| `excalidraw-app/data/index.ts` | link parsing/generation, payload types, syncability rules |
| `excalidraw-app/data/firebase.ts` | encrypted scene snapshots and file storage |
| `excalidraw-app/data/FileManager.ts` | file fetch/save tracking shared with local persistence |
| `excalidraw-app/app_constants.ts` | timeouts, WS event names, subtypes, prefixes |
| `excalidraw-app/share/ShareDialog.tsx` | room start/join UI |

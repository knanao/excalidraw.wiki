# Security

Active contributors: David, Marcel, Aakansha

Excalidraw's security model is a division of labor: servers relay and store ciphertext, keys stay in the browser and travel only inside URL fragments — which browsers never send over the network. Everything described here is enforced by code in this repository; no backend is trusted with plaintext. This page maps the boundaries so contributors can tell when a change crosses one.

## The trust model

Two data channels exist, both client-encrypted:

- Live rooms: a socket.io relay for fan-out plus Firebase for encrypted snapshots so rooms survive disconnects. Flow in [collaboration](apps--excalidraw-app--collaboration).
- Shareable links: a json backend plus Firebase Storage for encrypted scenes and files. Flow in [share links](apps--excalidraw-app--share-links).

What a server operator can observe: room and link ids, ciphertext, IVs, file sizes, timing, IP addresses. What they cannot get: keys, scene contents, embedded images. The primitives live in `packages/excalidraw/data/encryption.ts` (primitives walkthrough in [scene data](packages--excalidraw--scene-data)).

## Room keys live in the fragment, and nowhere else

A room link looks like `https://excalidraw.com/#room=<roomId>,<roomKey>` — built by `getCollaborationLink` in `excalidraw-app/data/index.ts`. Both parts are generated client-side: the roomId from 10 crypto-random bytes (`ROOM_ID_BYTES`), the roomKey by `generateEncryptionKey()` — a 128-bit AES-GCM key exported as a JWK string. On load, `getCollaborationLinkData` rejects keys that aren't exactly 22 characters.

The fragment placement is the whole design. Browsers never include the fragment in an HTTP request, and the code never copies the key anywhere else: the socket.io client connects to `VITE_APP_WS_SERVER_URL` and emits `join-room` with only the roomId (`excalidraw-app/collab/Portal.tsx`); Firebase reads and writes carry ids and ciphertext; the roomKey sits in `Portal` state and is used solely as an encryption argument. A query parameter would leak into server logs and `Referer` headers — the fragment doesn't.

## Payload encryption

`packages/excalidraw/data/encryption.ts` does AES-GCM with a fresh random 12-byte IV per payload (`encryptData` / `decryptData`). The algorithm choice is deliberate — the comment notes GCM "includes checks that the ciphertext has not been modified by an attacker", so a tampered relay message fails decryption rather than corrupting a scene. Every socket broadcast passes through it, volatile ones included: cursor positions, idle state, and visible-bounds events all go through `_broadcastSocketData`, which encrypts before emitting (`server-volatile-broadcast` events may be dropped under load; encryption applies regardless).

Firebase room snapshots store `{ sceneVersion, ciphertext, iv }` per document (`createFirebaseSceneDocument` in `excalidraw-app/data/firebase.ts`). Image files are encrypted with the room key before upload (`encodeFilesForUpload` in `excalidraw-app/collab/Collab.tsx`) and land in Firebase Storage under `files/rooms/<roomId>/`.

## Firebase rules, and why list is denied

`firebase-project/firestore.rules` (project `excalidraw-room-persistence`) allows `get` and `write` for anyone but denies `list`, with a comment: "never set this to true, otherwise anyone can delete anyone else's drawing." The reasoning: `write` in Firestore covers create, update, and delete, and rooms need world-writable documents to function. The only thing keeping an attacker from any scene document is knowing its id — which means enumeration has to be impossible. Denying `list` makes documents addressable only by their unguessable id, and the id alone is worthless anyway because the content is ciphertext that needs the fragment key. Relaxing that one line would break the model for every room at once.

`firebase-project/storage.rules` scopes all access to `files/rooms/*` and `files/shareLinks/*` paths.

## Share-link key handling

`exportToBackend` (`excalidraw-app/data/index.ts`) generates a fresh key per link, serializes the scene, compresses and encrypts it client-side (`compressData`), and POSTs the raw buffer to `VITE_APP_BACKEND_V2_POST_URL`. The backend replies with an id, and the client builds the link with both parts in the fragment: `url.hash = "json=<id>,<key>"`. The code comment spells out why: "We need to store the key (and less importantly the id) as hash instead of queryParam in order to never send it to the server". Opening the link fetches ciphertext by id and decrypts locally (`importFromBackend`); a deprecated legacy format with a fixed IV is still readable (`legacy_decodeFromBackend`). Scene files attached to a link go to Firebase Storage under `files/shareLinks/<id>/`, encrypted with that link's key.

## The Excalidraw+ export path

The one place scene data deliberately crosses an origin boundary is the hidden iframe excalidraw.com serves inside Excalidraw+ — `excalidraw-app/ExcalidrawPlusIframeExport.tsx`. Two gates must pass before any scene moves:

1. Origin check: messages from anything but `VITE_APP_PLUS_APP` are rejected, and replies are posted with `targetOrigin` pinned to the same origin.
2. Signature check: the `REQUEST_SCENE` message must carry a JWT, verified as RSASSA-PKCS1-v1_5 with SHA-256 against `VITE_APP_PLUS_EXPORT_PUBLIC_KEY` — a public key compiled into the bundle; the private half never leaves Excalidraw+. The token must also be unexpired.

Only then is the scene read from localStorage and sent back. The `excplus-auth` cookie (`isExcalidrawPlusSignedUser`, `excalidraw-app/app_constants.ts`) gates Plus-side UX, not this export — the JWT is the security boundary.

## Embeddables and element links

Control over what may be embedded is host-side, via the `validateEmbeddable` and `renderEmbeddable` props of `@excalidraw/excalidraw`. `embeddableURLValidator` in `packages/element/src/embeddable.ts` applies the host's policy (a function, boolean, regex, or domain list) and otherwise falls back to the built-in `ALLOWED_DOMAINS` allowlist (youtube, vimeo, drive.google.com, figma, gist.github.com, twitter/x, simplepdf, stackblitz, val.town, giphy, reddit, forms.microsoft.com, link.excalidraw.com). A smaller `ALLOW_SAME_ORIGIN` set decides which embeds get `allow-same-origin` in their iframe sandbox — adding a domain there means trusting it to run same-origin in users' scenes.

Element hyperlinks go through `normalizeLink` / `toValidURL` in `packages/common/src/url.ts`, which run `@braintree/sanitize-url` before the string lands in an `href` or iframe `src`, stripping `javascript:`-style payloads.

## Size caps and deleted-data hygiene

- Files are capped at 4 MiB (`FILE_UPLOAD_MAX_BYTES`, `excalidraw-app/app_constants.ts`), enforced via `encodeFilesForUpload`'s `maxBytes` for both room and share-link files; oversized payloads make the backend reject the POST with `RequestTooLargeError`.
- Deleted elements stay in the sync pipeline for 24 hours (`DELETED_ELEMENT_TIMEOUT`) — enough for undo and late-joiner reconciliation — and then drop out of every broadcast and snapshot (`isSyncableElement` in `excalidraw-app/data/index.ts`).
- When a room is created from a scene that already had deletions, deleted elements are stripped before the first save; the comment in `excalidraw-app/collab/Collab.tsx` states the concern directly: not exposing "potentially sensitive user data" the user deleted moments earlier. Every persistence path filters through `getSyncableElements`.

## Error reporting, and what it can leak

Sentry activates only on excalidraw.com, staging, and vercel.app hostnames, and only if `VITE_APP_DISABLE_SENTRY` isn't set (Docker builds bake it true). `beforeSend` in `excalidraw-app/sentry.ts` strips the fragment from reported URLs, so keys never reach crash reports.

The residual leak is local, not networked: `TopErrorBoundary` (`excalidraw-app/components/TopErrorBoundary.tsx`) dumps localStorage — which includes the current scene — into the error splash so users can paste it into a GitHub issue. The prefilled issue template carries only the Sentry error id; the scene content goes public only if the user copies and submits it. localStorage is a trusted local boundary, but contributors should remember the dump exists when deciding what to store there.

## Response headers

`vercel.json` sets for all routes: `Access-Control-Allow-Origin: https://excalidraw.com`, `X-Content-Type-Options: nosniff`, `Feature-Policy: *`, and `Referrer-Policy: origin` — the last meaning outbound navigation reveals only the origin, never paths or fragments. There is no content-security-policy entry; embed policy is enforced in code through the allowlist and iframe sandbox flags instead. One more trusted input: `window.EXCALIDRAW_ASSET_PATH` (set in `excalidraw-app/index.html`, consumed by `packages/excalidraw/fonts/ExcalidrawFontFace.ts`) is a host-supplied base URL for font assets — whoever embeds the editor chooses where fonts load from.

## Keeping it that way

- Never move keys out of the fragment. Any URL built for a backend must not carry query params; a backend that needs the key to function is a broken design — endpoints accept ciphertext only.
- Never relax the no-list rule in `firebase-project/firestore.rules`.
- Don't log scene payloads: `console.error` is captured by Sentry, and logs outlive code.
- Keep deleted-element stripping in the sync path — new persistence code should filter through `getSyncableElements`.
- Treat `ALLOWED_DOMAINS` / `ALLOW_SAME_ORIGIN` changes as security decisions, not feature flags.
- Keep `sanitize-url` on every path where a user string becomes a URL.

The reasoning behind these tradeoffs is collected in [design decisions](background--design-decisions).

# Excalidraw+ integration

Active contributors: David, Márk, Aakansha

Excalidraw+ is the paid hosted sibling of excalidraw.com. The open-source app does not authenticate anyone; instead it reads a cookie that Excalidraw+ sets, exposes one-click scene exports into Plus, and renders promo surfaces for guests. All the code lives in the app layer, not the editor library.

## Purpose

Three integration channels exist:

1. **Export to Plus**: upload the current scene (encrypted) to a staging area in Firebase Storage and hand Excalidraw+ a one-time import URL. Implemented in `excalidraw-app/components/ExportToExcalidrawPlus.tsx`.
2. **Headless iframe export**: Excalidraw+ embeds a hidden excalidraw.com window that hands over the user's local scene after verifying a JWT. Implemented in `excalidraw-app/ExcalidrawPlusIframeExport.tsx` at the `/excalidraw-plus-export` path.
3. **Auth-aware promo surfaces**: sign-in state from a cookie changes menus, banners, and the welcome screen.

## Auth state

`excalidraw-app/app_constants.ts` defines `COOKIES.AUTH_STATE_COOKIE = "excplus-auth"` and computes `isExcalidrawPlusSignedUser = document.cookie.includes("excplus-auth")` at module scope. Excalidraw+ sets that cookie when a user signs in; the app only checks presence, never reads its value. Every UI that branches on sign-in uses this one boolean.

A second cookie, `excplus-autoredirect`, is handled even earlier: the `PROD` block of `excalidraw-app/index.html` redirects a bare `/` visit (no hash, no query string) to `app.excalidraw.com` when the cookie is present, so Plus users who opted into auto-redirect land in Plus. The check sits in `index.html` rather than the app because it must run before the scene initializes, and it cannot be a server-side redirect since the decision depends on the URL fragment. Room, link, and library URLs are never redirected.

## Export to ExcalidrawPlus

`exportToExcalidrawPlus(elements, appState, files, name)` in `excalidraw-app/components/ExportToExcalidrawPlus.tsx`:

1. Generates a 12-character `nanoid` id and a fresh AES-GCM key.
2. Serializes the scene with `serializeAsJSON(..., "database")` and encrypts it with `encryptData`; the blob is `iv || ciphertext`.
3. Uploads to Firebase Storage at `/migrations/scenes/<id>` with `customMetadata` `{data: {version: 2, name}, created}` so the Plus importer can label the file.
4. Collects initialized image files, encodes them with the same key via `encodeFilesForUpload` (4 MiB cap), and uploads under `/migrations/files/scenes/<id>`.
5. Opens `${VITE_APP_PLUS_APP}/import?excalidraw=<id>,<key>` in a new tab. Plus fetches the blob from Storage, decrypts with the key from the query string, and imports the scene. The key appears in a query string here (unlike `#json=` links) because Plus is the intended recipient; the handoff is one-time and the scene id is unguessable.

Entry points that call it:

- The `ExportToExcalidrawPlus` card, rendered inside the export dialog via `UIOptions.canvasActions.export.renderCustomUI` in `excalidraw-app/App.tsx`.
- An action inside `OverwriteConfirmDialog` (`overwriteConfirm.action.excalidrawPlus`), offered while the dialog is open.
- A command palette command (keywords: plus, export, save, backup).
- Errors surface through `onError` into the scene's `errorMessage`.

## Headless iframe export

`ExcalidrawPlusIframeExport` is selected in `ExcalidrawApp` when `window.location.pathname === "/excalidraw-plus-export"`. Plus embeds this URL in a hidden iframe to migrate a user's local scene without a manual export. The component renders nothing (`return null`); it is pure message handling over data already in localStorage and IndexedDB.

```mermaid
sequenceDiagram
    participant P as Excalidraw+ (parent)
    participant E as iframe /excalidraw-plus-export

    E->>P: postMessage {type: "READY"} (targetOrigin = Plus origin)
    P->>E: postMessage {type: "REQUEST_SCENE", jwt}
    E->>E: reject if event.origin ≠ Plus origin
    E->>E: verify JWT against pinned public key, check exp
    E->>E: parse elements/appState from localStorage,<br/>load files from IndexedDB
    alt verification or parse ok
        E->>P: postMessage {type: "SCENE_DATA", elements, appState, files}
    else anything failed
        E->>P: postMessage {type: "ERROR", message}
    end
```

Details:

- Only messages whose `event.origin` equals `EXCALIDRAW_PLUS_ORIGIN` (from `VITE_APP_PLUS_APP`) are processed; anything else throws.
- The JWT is verified with `verifyJWT`: RSASSA-PKCS1-v1_5 over SHA-256, importing the pinned SPKI public key from `VITE_APP_PLUS_EXPORT_PUBLIC_KEY`, and rejecting expired `exp` claims. The key is baked into the build, so only a Plus backend that signed the token can request scenes.
- The scene comes from the `excalidraw` and `excalidraw-state` localStorage keys; an empty or unparsable scene yields an `ERROR` message ("Scene is empty, nothing to export." and friends).
- Files are fetched through `LocalData.fileStorage.getFiles` and returned as `{loadedFiles, erroredFiles}`.
- `READY` is posted once, guarded by a ref against the double-mount of `StrictMode`.

## Promo surfaces

| Surface | File | Behavior |
| --- | --- | --- |
| Top-right banner | `excalidraw-app/components/ExcalidrawPlusPromoBanner.tsx` | "Upgrade" for guests, "Sign in" for signed-in users; desktop form factor only |
| Main menu | `excalidraw-app/components/AppMainMenu.tsx` | Excalidraw+ link, plus a highlighted sign-in/sign-up link (sign-up routes to `/sign-up`) |
| Welcome screen | `excalidraw-app/components/AppWelcomeScreen.tsx` | Signed-in users see a heading linking to Excalidraw+; guests see a sign-up menu item |
| Sidebar tabs | `excalidraw-app/components/AppSidebar.tsx` | "comments" and "presentation" tabs, both Plus promos with a "14 days of free trial" illustration and sign-up button |
| Command palette | `excalidraw-app/App.tsx` | "Excalidraw+" and "Sign up" commands; signed-in users get "Sign in / Go to Excalidraw+" instead |
| AI rate limits | `excalidraw-app/components/AI.tsx` | the 429 response renders an HTML message pointing to Excalidraw+ for more requests (see [text-to-diagram](features--text-to-diagram)) |

All links carry `utm_source=excalidraw&utm_medium=app&utm_content=<surface>` so Plus can attribute traffic, and they split between `VITE_APP_PLUS_LP` (the landing page, plus.excalidraw.com) and `VITE_APP_PLUS_APP` (the app, app.excalidraw.com).

## Embedding rules

The app distinguishes three iframe situations:

- **Any iframe**: `isCollabDisabled = isRunningInIframe()` in `excalidraw-app/App.tsx`. The `<Collab>` component is not mounted, the top-right collab UI returns null, and the main menu hides the live-collab item. Embedding excalidraw.com therefore never starts a room.
- **Self-embedding**: when the parent origin matches the app's own origin, the app renders only the "I'm not a pretzel!" heading (see [excalidraw.com](apps--excalidraw-app)).
- **The Plus export window** is the one sanctioned iframe mode, and it runs the postMessage protocol above instead of the editor.

## Entry points for modification

- Sign-in detection: `COOKIES` in `excalidraw-app/app_constants.ts`.
- Export payload format: the `version: 2` metadata and blob layout in `exportToExcalidrawPlus`; Plus must keep its importer in sync.
- Iframe protocol: the `MESSAGE_*` types in `excalidraw-app/ExcalidrawPlusIframeExport.tsx` and the pinned key env var; changes need a matching Plus release.

## Key source files

| File | Role |
| --- | --- |
| `excalidraw-app/app_constants.ts` | auth cookie name, `isExcalidrawPlusSignedUser` |
| `excalidraw-app/index.html` | `excplus-autoredirect` prod redirect |
| `excalidraw-app/components/ExportToExcalidrawPlus.tsx` | migration upload and export card |
| `excalidraw-app/ExcalidrawPlusIframeExport.tsx` | headless `/excalidraw-plus-export` window |
| `excalidraw-app/components/ExcalidrawPlusPromoBanner.tsx` | top-right banner |
| `excalidraw-app/components/AppSidebar.tsx` | promo sidebar tabs |
| `excalidraw-app/components/AppMainMenu.tsx` | menu links |
| `excalidraw-app/components/AppWelcomeScreen.tsx` | sign-in-aware heading |

# excalidraw.com

Active contributors: David, Márk, Marcel

`excalidraw-app/` is the Vite app deployed at excalidraw.com. It embeds the `@excalidraw/excalidraw` editor component and adds what the npm package deliberately omits: live collaboration, browser persistence, shareable links, the Excalidraw+ integration, error reporting, and installable PWA support. The editor itself is covered in [the editor library pages](packages--excalidraw); this page covers the shell that wires it together.

## Purpose

The app owns no editor logic. Selection, rendering, tools, and history all live in `packages/excalidraw/`. What the app owns is everything around the canvas: deciding which scene loads on boot, persisting state locally, talking to the collab server and Firebase, and the excalidraw.com chrome (welcome screen, share dialog, Excalidraw+ surfaces).

## Directory layout

```
excalidraw-app/
├── index.html                      EJS-templated document shell
├── index.tsx                       root render, Sentry import, SW registration
├── index.scss                      app-level styles
├── App.tsx                         scene init, ExcalidrawWrapper, chrome wiring
├── sentry.ts                       Sentry init
├── app_constants.ts                storage keys, timeouts, WS event/subtype names
├── app-jotai.ts                    app-scoped jotai store
├── app-language/                   language detection, state, LanguageList UI
├── collab/                         Collab.tsx, Portal.tsx, CollabError.tsx
├── components/                     main menu, welcome screen, sidebar, promos,
│                                   error boundary, debug canvas, AI components
├── data/                           local persistence, Firebase, share-link backend
├── share/                          ShareDialog and QR code
├── tests/                          collab, LanguageList, MobileMenu suites
├── useHandleAppTheme.ts            theme state, persisted to localStorage
├── debugCollaborators.ts           ?collaborators=N dev helper
├── CustomStats.tsx                 stats rows (build version, storage size)
├── ExcalidrawPlusIframeExport.tsx  headless export window for Excalidraw+
└── vite.config.mts                 build, PWA, sitemap, env handling
```

## Boot chain

```mermaid
graph TD
    HTML["index.html (EJS)<br/>meta, dark-mode pre-paint, analytics"]
    SEN["sentry.ts<br/>Sentry.init"]
    IDX["index.tsx<br/>createRoot + registerSW"]
    APP{"ExcalidrawApp<br/>path check"}
    PLUS["ExcalidrawPlusIframeExport<br/>/excalidraw-plus-export"]
    WRAP["TopErrorBoundary → jotai Provider<br/>→ ExcalidrawAPIProvider → ExcalidrawWrapper"]

    HTML --> IDX --> SEN --> APP
    APP -->|plus export| PLUS
    APP -->|everything else| WRAP
```

1. `excalidraw-app/index.html` is processed by `vite-plugin-ejs`. The `PROD` conditional adds the Excalidraw+ auto-redirect (a bare `/` with no hash and no query, plus the `excplus-autoredirect=true` cookie, navigates to app.excalidraw.com), the fonts stylesheet, and a dynamically injected SimpleAnalytics script that also reports iframe embeds. An inline script reads the `excalidraw-theme` localStorage key and sets `html.dark` before first paint so dark mode never flashes white. Non-prod builds set `window.EXCALIDRAW_ASSET_PATH` to the origin instead. `window.name = "_excalidraw"` makes library installs reuse this tab, and `VITE_APP_DEV_DISABLE_LIVE_RELOAD` stubs the dev-server WebSocket.
2. `excalidraw-app/index.tsx` imports `excalidraw-app/sentry.ts` before `./App`, so `Sentry.init` runs before any app module. It stamps `window.__EXCALIDRAW_SHA__` from `VITE_APP_GIT_SHA`, calls `registerSW()` (from `virtual:pwa-register`, see [PWA](apps--excalidraw-app--pwa)), and renders `<ExcalidrawApp />` inside `StrictMode`. `App.tsx` also calls `polyfill()` and sets `window.EXCALIDRAW_THROTTLE_RENDER = true` at module scope.
3. `ExcalidrawApp` branches on `window.location.pathname === "/excalidraw-plus-export"` and renders the headless `ExcalidrawPlusIframeExport` (see [Excalidraw+ integration](apps--excalidraw-app--excalidraw-plus)). Every other path renders `TopErrorBoundary` → jotai `Provider` (the app-scoped store from `excalidraw-app/app-jotai.ts`) → `ExcalidrawAPIProvider` → `ExcalidrawWrapper`.

## Scene initialization

`initializeScene()` in `excalidraw-app/App.tsx` decides what the first scene is. It reads four sources from the URL: `?id=` (legacy), `#json=<id>,<key>` (share link), `#url=<encoded-url>` (arbitrary scene file), and `#room=<id>,<key>` (collab room). The local scene from `importFromLocalStorage()` is always the baseline.

Resolution order:

1. If `id`, `#json=`, or `#room=` is present, the scene is external. The overwrite confirm dialog only appears when the local scene is non-empty and the link is not a room link. It is the `shareableLinkConfirmDialog` rendered by the library's `OverwriteConfirmDialog`; its extra actions (export to image, save to disk, export to Excalidraw+) are declared as children in `ExcalidrawWrapper`.
2. If the user declines and the tab is hidden (a link opened in a background tab), the whole resolution defers until the tab gets focus (issue #1919). The URL hash is cleared with `history.replaceState` either way.
3. `#json=` runs `importFromBackend()` from `excalidraw-app/data/index.ts`, bumps element versions against the local elements, and restores appState with the local appState as fallback, since the backend never stores local-only settings. Details in [shareable links](apps--excalidraw-app--share-links).
4. `#url=` fetches the URL and loads it with `loadFromBlob`, behind the same confirm flow. Fetch or parse failures surface as the `invalidSceneUrl` error dialog.
5. A room link starts collaboration (`collabAPI.startCollaboration(roomLinkData)`), and the returned scene is reconciled against current state because peers may have updated it already. See [live collaboration](apps--excalidraw-app--collaboration).

The result resolves a `resolvablePromise` passed as `<Excalidraw initialData>`, so the editor shows its loading state until the scene is known. `loadImages()` then pulls image files: from IndexedDB for local scenes, from the share-link Firebase prefix for external scenes, and from the room's prefix while collaborating.

## ExcalidrawWrapper wiring

`ExcalidrawWrapper` renders `<Excalidraw>` with:

- `onChange`: fans out to `collabAPI.syncElements()` when collaborating and to `LocalData.save()` when saving is not paused (see [local-first persistence](apps--excalidraw-app--data-persistence)), then flips image elements to `saved` once their files persist.
- `onExport`: an async generator that polls `FileStatusStore` until no image is still loading, yielding progress messages, so exports never miss a pending image.
- `renderTopRightUI`: the Excalidraw+ promo banner, the `CollabError` indicator, and the library's `LiveCollaborationTrigger`. Hidden on mobile, inside iframes, or before `collabAPI` exists.
- `UIOptions.canvasActions.export.renderCustomUI`: the `ExportToExcalidrawPlus` card inside the export dialog.
- `viewportStatusFrame`: the "Following <username>" frame shown while following a collaborator.

Its children are the app chrome plus the invisible `<Collab excalidrawAPI={...} />`, `ShareDialog`, `AIComponents` (the diagram-to-code plugin and text-to-diagram dialog against `VITE_APP_AI_BACKEND`, see [text-to-diagram](features--text-to-diagram)), `TTDDialogTrigger`, warning alerts for offline collab and quota errors, `ShareableLinkDialog` after a link export, and a customized `CommandPalette` (collab start/stop, share, socials, Excalidraw+ items, and install-PWA once `beforeinstallprompt` has fired).

## App chrome

| Component | File | What it does |
| --- | --- | --- |
| AppMainMenu | `excalidraw-app/components/AppMainMenu.tsx` | main menu: load/save/export, collab trigger, Excalidraw+ and sign-in/up links, visual-debug toggle (dev only) |
| AppWelcomeScreen | `excalidraw-app/components/AppWelcomeScreen.tsx` | welcome screen; signed-in users get a heading that links to Excalidraw+ |
| AppSidebar | `excalidraw-app/components/AppSidebar.tsx` | sidebar with comments and presentation tabs, both Excalidraw+ promos |
| ShareDialog | `excalidraw-app/share/ShareDialog.tsx` | share/collab dialog, see [shareable links](apps--excalidraw-app--share-links) |
| AIComponents | `excalidraw-app/components/AI.tsx` | DiagramToCodePlugin and TTDDialog wired to the AI backend |
| CustomStats | `excalidraw-app/CustomStats.tsx` | stats rows: build version (click to copy) and localStorage usage |
| DebugCanvas | `excalidraw-app/components/DebugCanvas.tsx` | dev-only visual debug overlay |

Language handling lives in `excalidraw-app/app-language/`: `getPreferredLanguage()` wraps `i18next-browser-languagedetector` and `useAppLangCode()` keeps a jotai atom in sync (see [localization](features--localization)). Theme state is `excalidraw-app/useHandleAppTheme.ts`, persisted under the `excalidraw-theme` key, with `system` following `prefers-color-scheme`.

## Error reporting

`excalidraw-app/sentry.ts` runs before all app code:

- The DSN is only set when the hostname matches `excalidraw.com` (production) or `staging.excalidraw.com` / `vercel.app` (staging). `VITE_APP_DISABLE_SENTRY=true` (used in Docker builds) turns it off everywhere else, so local dev and self-hosting report nothing.
- `release` is the git SHA. `ignoreErrors` filters known noise: a Safari `window.__pad` bug, IndexedDB close races, service-worker fetches of stale assets, `QuotaExceededError`, and private-mode IndexedDB errors.
- `captureConsoleIntegration` turns `console.error` into events; `beforeSend` builds a stacktrace from `callsites` for those, and strips the URL fragment (`#.*$`) so room and share-link keys never reach Sentry.
- `featureFlagsIntegration` attaches feature flags (currently `COMPLEX_BINDINGS`) to events.

`TopErrorBoundary` in `excalidraw-app/components/TopErrorBoundary.tsx` catches render crashes, reports them through `Sentry.withScope`/`captureException`, and replaces the app with a splash offering reload, clear-localStorage-and-reload, a prefilled GitHub issue (via `excalidraw-app/bug-issue-template.js`, including the Sentry event id), and a textarea with the dumped localStorage contents for bug reports.

## Self-embedding guard

`excalidraw-app/App.tsx` computes `isSelfEmbedding` at module scope: when the page runs inside an iframe (`window.self !== window.top`) and the `document.referrer` origin matches the current origin, it renders only the heading "I'm not a pretzel!". Browsers mostly prevent infinite self-embedding on their own; this is the extra guard, and the app does not whitelist its own origin for embedding. Separately, `isCollabDisabled = isRunningInIframe()` disables all collaboration UI whenever the app runs embedded anywhere.

## Tests

`excalidraw-app/tests/` runs on the shared Vitest/jsdom setup (see [getting started](overview--getting-started)):

- `excalidraw-app/tests/collab.test.tsx` renders the whole app with `excalidraw-app/data/firebase.ts` and `socket.io-client` mocked plus a stubbed `crypto`, then asserts store-increment batching (two ephemeral increments even when remote updates batch) and undo/redo over force-deleted elements, including the force-delete that happens on `startCollaboration`.
- `excalidraw-app/tests/LanguageList.test.tsx` switches the language to `fr-FR` and back through the app's jotai `Provider` and asserts UI text updates.
- `excalidraw-app/tests/MobileMenu.test.tsx` pins phone form-factor behavior and the welcome screen's hide-on-interact.

## Entry points for modification

- New top-level UI or dialogs: add as children of `<Excalidraw>` in `ExcalidrawWrapper`.
- New URL scheme for loading scenes: extend `initializeScene()`, and the link parsers in `excalidraw-app/data/index.ts` for room-style links.
- New storage keys or protocol timings: `excalidraw-app/app_constants.ts`.
- New env vars: declare in `excalidraw-app/vite-env.d.ts` and default in `.env.development` / `.env.production`; see [deployment](deployment).

## Key source files

| File | Role |
| --- | --- |
| `excalidraw-app/index.html` | EJS shell, meta tags, dark-mode pre-paint, Plus auto-redirect |
| `excalidraw-app/index.tsx` | Sentry-first boot, `registerSW`, root render |
| `excalidraw-app/App.tsx` | `ExcalidrawApp`, `initializeScene`, `ExcalidrawWrapper` |
| `excalidraw-app/sentry.ts` | error reporting init and scrubbing |
| `excalidraw-app/app_constants.ts` | storage keys, timeouts, WS names, cookies |
| `excalidraw-app/app-jotai.ts` | app-level jotai store and re-exports |
| `excalidraw-app/components/TopErrorBoundary.tsx` | crash splash and Sentry capture |

# Configuration

Active contributors: David, Aakansha, Márk

Excalidraw's configuration lives in four places: build-time env vars at the repo root, runtime `window` globals, browser storage keys, and a stack of tooling config files. This page catalogs all of them, plus the browserslist strategy and the runtime story for appState defaults. It covers the app and the editor package; the published npm package itself has no configuration file — hosts configure it through props (see [data models](reference--data-models) and `packages/excalidraw/types.ts`).

## Env vars

Three files at the repo root hold them: `.env.development`, `.env.production`, and `.env.test`. Vite loads these for the app with `envDir: "../"` (`excalidraw-app/vite.config.mts`), since the app sits one level below the env files. Anything prefixed `VITE_APP_` becomes `import.meta.env.VITE_APP_*`; the declarations are in `excalidraw-app/vite-env.d.ts` and `packages/excalidraw/vite-env.d.ts`. The files themselves warn not to commit secrets — put those in an untracked `.env.local`. A handful of vars are read by editor-package code, not just the app, which is why `packages/excalidraw/vite-env.d.ts` exists.

| Variable | Purpose | Consumed in | Dev / prod |
| --- | --- | --- | --- |
| `VITE_APP_PORT` | Dev server port | `excalidraw-app/vite.config.mts` | 3001 / n.a. |
| `VITE_APP_BACKEND_V2_GET_URL` | Share-link scene GET endpoint | `excalidraw-app/data/index.ts` | `json-dev.excalidraw.com` / `json.excalidraw.com` |
| `VITE_APP_BACKEND_V2_POST_URL` | Share-link scene POST endpoint | `excalidraw-app/data/index.ts` | same split as GET |
| `VITE_APP_WS_SERVER_URL` | Collaboration WebSocket server | `excalidraw-app/collab/Collab.tsx` | `localhost:3002` / `oss-collab.excalidraw.com` |
| `VITE_APP_FIREBASE_CONFIG` | Firebase project (collab/share-link file storage) | `excalidraw-app/data/firebase.ts` | `excalidraw-oss-dev` / `excalidraw-room-persistence` |
| `VITE_APP_LIBRARY_URL` | Public library browse UI | `packages/excalidraw/components/LibraryMenuBrowseButton.tsx` | `libraries.excalidraw.com` in both |
| `VITE_APP_LIBRARY_BACKEND` | Library publish backend | `packages/excalidraw/components/PublishLibrary.tsx` | Cloud Function in both |
| `VITE_APP_PLUS_LP` | Excalidraw+ landing page | `excalidraw-app/components/*`, `packages/excalidraw/components/TTDDialog/Chat/ChatMessage.tsx` | `plus.excalidraw.com` in both |
| `VITE_APP_PLUS_APP` | Excalidraw+ app origin | `excalidraw-app/components/AppMainMenu.tsx`, `excalidraw-app/ExcalidrawPlusIframeExport.tsx` | `localhost:3000` / `app.excalidraw.com` |
| `VITE_APP_AI_BACKEND` | Text-to-diagram / diagram-to-code backend | `excalidraw-app/components/AI.tsx` | `localhost:3016` / `oss-ai.excalidraw.com` |
| `VITE_APP_GIT_SHA` | Commit SHA for Sentry release and `window.__EXCALIDRAW_SHA__` | `excalidraw-app/sentry.ts`, `excalidraw-app/index.tsx` | set by `build:app` from `$VERCEL_GIT_COMMIT_SHA` |
| `VITE_APP_PLUS_EXPORT_PUBLIC_KEY` | SPKI public key for verifying Excalidraw+ export JWTs | `excalidraw-app/ExcalidrawPlusIframeExport.tsx` | baked into builds |
| `VITE_APP_DISABLE_SENTRY` | `"true"` disables Sentry everywhere (used by Docker builds) | `excalidraw-app/sentry.ts` | unset / set only in `build:app:docker` |
| `VITE_APP_DISABLE_PREVENT_UNLOAD` | `"true"` drops the `beforeunload` guard | `excalidraw-app/collab/Collab.tsx`, `excalidraw-app/App.tsx` | unset |
| `VITE_APP_ENABLE_PWA` | `"true"` enables PWA in the dev server | `excalidraw-app/vite.config.mts` (VitePWA `devOptions`) | `false` / always on in prod |
| `VITE_APP_ENABLE_ESLINT` | `"false"` turns off the Vite eslint checker | `excalidraw-app/vite.config.mts` | `true` / `false` |
| `VITE_APP_ENABLE_TRACKING` | `"true"` enables analytics | `packages/excalidraw/analytics.ts` | `true` / `false` |
| `VITE_APP_COLLAPSE_OVERLAY` | Whether the checker error overlay starts collapsed | `excalidraw-app/vite.config.mts` | `true` / `false` |
| `VITE_APP_DEV_DISABLE_LIVE_RELOAD` | `"true"` stubs the dev-server WebSocket (for service-worker debugging) | `excalidraw-app/index.html` | dev only |
| `VITE_APP_DEBUG_ENABLE_TEXT_CONTAINER_BOUNDING_BOX` | Debug overlay for text container bounds | `packages/element/src/renderElement.ts` | unset / `false` |
| `VITE_DEBUG_DOM` | `"true"` makes testing-library failures include the serialized DOM | `setupTests.ts` (`.env.test`) | tests only |

## Window globals

| Global | Effect |
| --- | --- |
| `window.EXCALIDRAW_ASSET_PATH` | Base URL for font/asset loading, for self-hosting. Accepts a `string` or `string[]` of fallbacks; `packages/excalidraw/fonts/ExcalidrawFontFace.ts` resolves each against it. Unset means the CDN. |
| `window.EXCALIDRAW_THROTTLE_RENDER` | `true` throttles React re-renders instead of syncing them (`packages/excalidraw/reactUtils.ts`). The app sets it to `true` at module scope in `excalidraw-app/App.tsx`; tests toggle it to pace animations. |
| `window.EXCALIDRAW_EXPORT_SOURCE` | Overrides the `source` field written into serialized scenes (`packages/common/src/constants.ts`); defaults to `window.location.origin`. |
| `window.__EXCALIDRAW_SHA__` | Commit SHA stamped from `VITE_APP_GIT_SHA` in `excalidraw-app/index.tsx`. |

## Browser storage keys

All named in `excalidraw-app/app_constants.ts` (`STORAGE_KEYS`), except the files database, which `excalidraw-app/data/LocalData.ts` creates directly.

| Key | Storage | Holds |
| --- | --- | --- |
| `excalidraw` | localStorage | Persisted scene elements |
| `excalidraw-state` | localStorage | Persisted appState (browser-surviving keys only) |
| `excalidraw-collab` | localStorage | Persisted `{ username }` (`excalidraw-app/data/localStorage.ts`) |
| `excalidraw-theme` | localStorage | Theme, read pre-paint by an inline script in `excalidraw-app/index.html` |
| `excalidraw-debug` | localStorage | Declared in `STORAGE_KEYS` (`LOCAL_STORAGE_DEBUG`); no current read/write site in the app |
| `excalidraw-library` | IndexedDB | Library items |
| `excalidraw-library` | localStorage | Legacy library storage, kept only for migrations |
| `excalidraw-ttd-chats` | IndexedDB | Text-to-diagram chat history |
| `files-db` / `files-store` | IndexedDB | Image files, via `idb-keyval`'s `createStore("files-db", "files-store")` |
| `version-dataState` | localStorage | Timestamp used for cross-tab sync of appState |
| `version-files` | localStorage | Timestamp used for cross-tab sync of files |
| `excplus-auth` | cookie | Excalidraw+ signed-in marker (`COOKIES.AUTH_STATE_COOKIE`) |

## Tooling config files

| File | One-liner |
| --- | --- |
| `crowdin.yml` | Maps `packages/excalidraw/locales/en.json` to `%locale%.json` for translation sync. |
| `firebase-project/firebase.json`, `firestore.rules`, `firebase-project/firestore.indexes.json`, `storage.rules` | Firebase CLI project for the collab backend: Firestore rules (deny `list`, see [security](security)), indexes, and Storage rules for `files/rooms/*` and `files/shareLinks/*`. |
| `vercel.json` | excalidraw.com headers (CORS, caching for `.woff2`), redirects (VS Code subdomain, Webex), build output directory `excalidraw-app/build`. |
| `excalidraw-app/vite.config.mts` | App bundler: path aliases to package sources, chunking of locales and CodeMirror, PWA/workbox caching, EJS and sitemap plugins. |
| `vitest.config.mts` | Test runner: same aliases, jsdom environment, `setupTests.ts`, coverage thresholds (60 lines, 70 branches). |
| `tsconfig.json` | Root typecheck config (`yarn test:typecheck`): `strict`, path aliases for all `@excalidraw/*` packages, includes `packages` and `excalidraw-app`. |
| `packages/tsconfig.base.json` | Base config for package builds: emits declarations only (`emitDeclarationOnly`), used by `gen:types` scripts. |
| `packages/eslintrc.base.json` | Overrides for package sources — most importantly, bans importing `@excalidraw/excalidraw` (except types) from other packages to keep them independent. |
| `.eslintrc.json`, `.eslintignore` | Root lint config for the app and scripts. |
| `.lintstagedrc.js`, `.husky/pre-commit` | Pre-commit hook: eslint `--fix` on staged js/ts/tsx, prettier on the rest. |

## Browserslist

The same production list sits in six package.json files: `packages/excalidraw`, `packages/element`, `packages/common`, `packages/math`, `packages/utils`, and `excalidraw-app`. Production targets `>0.2%`, `not dead`, plus explicit floors (`not safari < 12`, `not chrome < 70`, `not edge < 79`, and more). Development relaxes to the latest Chrome, Firefox, and Safari so transpilation stays fast. Keeping the lists identical matters because the app bundles editor-package code directly from workspace sources, so any drift would compile the same code differently.

## How appState defaults resolve at runtime

`getDefaultAppState()` in `packages/excalidraw/appState.ts` returns a value for every key of `AppState`, so there is no "unset" state anywhere in the editor. Host apps pass an `initialData` prop (`{ elements, appState, files, ... }`) to `<Excalidraw>`; imported appState is restored over the defaults by `packages/excalidraw/data/restore.ts`.

Which keys survive persistence is a separate decision, made by `APP_STATE_STORAGE_CONF` in the same file. Each key is flagged for three destinations: `browser` (localStorage/IndexedDB), `export` (scene files), and `server` (share links and collab). Only `gridSize`, `gridStep`, `gridModeEnabled`, `viewBackgroundColor`, and `lockedMultiSelections` are kept in all three; things like `activeTool` and `zoom` persist only to browser storage, and ephemeral state (`newElement`, `snapLines`, `contextMenu`) is stripped everywhere. The helpers `clearAppStateForLocalStorage`, `cleanAppStateForExport`, and `clearAppStateForDatabase` apply the flags. How the app drives these is covered in [data persistence](apps--excalidraw-app--data-persistence).

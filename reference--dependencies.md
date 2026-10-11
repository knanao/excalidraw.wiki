# Dependencies

Active contributors: David, Aakansha, Márk

What each third-party dependency is actually for, grouped by where it's declared. The editor package (`packages/excalidraw/package.json`) carries 36 runtime dependencies; the app (`excalidraw-app/package.json`) carries 12. Versions are pinned to exact strings almost everywhere, which matters more than usual here — see the last section. For the internal `@excalidraw/*` workspace web, see [packages](packages).

## Editor package: drawing

| Dependency | Purpose |
| --- | --- |
| `roughjs` 4.6.4 | The hand-drawn look. Generates sketchy shapes for canvas rendering (`packages/excalidraw/scene/export.ts`, `packages/excalidraw/components/App.tsx`) and SVG export (`packages/excalidraw/renderer/staticSvgScene.ts`); element `seed`s keep output stable across renders. |
| `perfect-freehand` 1.2.0 | Freedraw stroke generation from pointer input (`packages/element/src/shape.ts`). |
| `points-on-curve` 1.0.1 | Converts recorded points to bezier curves — used when converting freedraw to shapes, for bucket fill (`packages/element/src/bucketFill.ts`), bounds (`packages/element/src/bounds.ts`), and lasso simplification (`packages/excalidraw/lasso/utils.ts`). |

## Editor package: state, React, UI

| Dependency | Purpose |
| --- | --- |
| `jotai` 2.11.0 + `jotai-scope` 0.7.2 | Atom-based stores; `jotai-scope` isolates store instances (editor-scoped vs app-scoped providers) so hosts can embed several editors. |
| `tunnel-rat` 0.1.2 | Renders components outside their React subtree through a tunnel (`packages/excalidraw/context/tunnels.ts`), used for UI that must escape z-index or container constraints. |
| `radix-ui` 1.4.3 + `clsx` 1.1.1 | UI primitives and conditional class names. |
| `@excalidraw/random-username` 1.1.0 | Random collaborator names. Declared by the editor package but only imported by the app's collab code (`excalidraw-app/collab/Collab.tsx`), which pins its own 1.0.0 copy. |

## Editor package: text-to-diagram and code editing

| Dependency | Purpose |
| --- | --- |
| `@excalidraw/mermaid-to-excalidraw` 2.2.2 | Converts mermaid syntax into excalidraw elements (`packages/excalidraw/components/TTDDialog/hooks/useTextGeneration.ts`). |
| `@codemirror/commands`, `@codemirror/language`, `@codemirror/state`, `@codemirror/view` (^6.0.0), `@lezer/highlight` (^1.0.0) | The CodeMirror 6 editor powering the mermaid/TTD text editor. These are the editor package's only caret ranges. |

## Editor package: files, images, persistence

| Dependency | Purpose |
| --- | --- |
| `browser-fs-access` 0.38.0 | Open/save dialogs over the File System Access API with legacy fallbacks (`packages/excalidraw/data/filesystem.ts`). |
| `image-blob-reduce` 3.0.1 + `pica` 7.1.1 | Downscales oversized images on insert (`packages/excalidraw/data/blob.ts`); `pica` is the high-quality resizing engine behind `image-blob-reduce`. |
| `pako` 2.0.3 | Deflate/inflate for scenes embedded in PNG and SVG exports (`packages/excalidraw/data/encode.ts`). |
| `png-chunk-text`, `png-chunks-extract`, `png-chunks-encode` 1.0.0 | Read and write PNG `tEXt` chunks carrying the embedded scene (`packages/excalidraw/data/image.ts`). |

## Editor package: utilities

| Dependency | Purpose |
| --- | --- |
| `nanoid` 3.3.3 | Id generation for elements and files (`randomId()` in `packages/common/src/random.ts`, plus `packages/excalidraw/data/blob.ts`); the roughjs-backed `randomInteger()` from the same module generates element `versionNonce`s. |
| `lodash.debounce` 4.0.8, `lodash.throttle` 4.1.1 | Event pacing (saves, cursor sync, rendering). |
| `fuzzy` 0.1.3 | Fuzzy matching in the command palette (`packages/excalidraw/components/CommandPalette/CommandPalette.tsx`). |
| `@braintree/sanitize-url` 6.0.2 | Sanitizes element hyperlinks. |
| `es6-promise-pool` 2.5.0 | Bounded-concurrency async work: the `PromisePool` class in `packages/common/src/promise-pool.ts`, used by `packages/excalidraw/fonts/Fonts.ts` to cap font-loading concurrency. |
| `canvas-roundrect-polyfill` 0.0.1, `pwacompat` 2.0.17 | Older-browser shims for `roundRect` and PWA manifest handling. |
| `sass` 1.51.0 | Compiles the package's styles. Sits in `dependencies` rather than `devDependencies` because hosts import `@excalidraw/excalidraw/index.css` builds produced with it. |
| `cross-env` 7.0.3 | Portable env vars in build scripts; also a runtime-listed dep, though nothing imports it. |

The internal web (`@excalidraw/common`, `@excalidraw/element`, `@excalidraw/math` at 0.18.0, `@excalidraw/laser-pointer` at 1.3.1) is described in [packages](packages); `@excalidraw/fractional-indexing` 3.3.0 is a dependency of `@excalidraw/element`.

## App

The app's 12 dependencies, all excalidraw.com concerns. Note the editor itself is not in this list — Yarn workspaces resolve `@excalidraw/excalidraw` straight from `packages/excalidraw`.

| Dependency | Purpose |
| --- | --- |
| `socket.io-client` 4.7.2 | WebSocket rooms for live collaboration (`excalidraw-app/collab/Collab.tsx`). |
| `firebase` 11.3.1 | Firebase Storage for collab and share-link files (`excalidraw-app/data/firebase.ts`; rooms under `/files/rooms/*`, share links under `/files/shareLinks/*`). |
| `@sentry/browser` 9.0.1 | Error reporting, gated by `VITE_APP_DISABLE_SENTRY` (`excalidraw-app/sentry.ts`). |
| `idb-keyval` 6.0.3 | IndexedDB wrappers, including `createStore("files-db", "files-store")` for images (`excalidraw-app/data/LocalData.ts`). |
| `i18next-browser-languagedetector` 6.1.4 | Picks the UI language from browser settings. |
| `uqr` 0.1.2 | Renders QR-code SVGs for shareable links (`excalidraw-app/share/qrcode.chunk.ts`). |
| `callsites` 4.2.0 | Rebuilds stack traces for console errors reported through Sentry (`beforeSend` in `excalidraw-app/sentry.ts`). |
| `jotai` 2.11.0 | The app-scoped store (`excalidraw-app/app-jotai.ts`). |
| `@excalidraw/random-username` 1.0.0 | Collab usernames — pinned to 1.0.0 here while the editor uses 1.1.0. |
| `react`, `react-dom` 19.0.0 | The app picks React 19; the library itself accepts 17–19 via peerDependencies. |
| `vite-plugin-html` 3.2.2 | Build-time HTML processing; lives in `dependencies` only because `excalidraw-app/vite.config.mts` imports it. |

## Dev and test stack

Declared in `package.json` and the packages' `devDependencies`.

| Dependency | Purpose |
| --- | --- |
| `vite` 5.0.12 + `vite-plugin-{react, checker, ejs, pwa, svgr, sitemap}` | Dev server and production build for the app. |
| `vitest` 3.0.6, `jsdom` 22.1.0, `vitest-canvas-mock`, `fake-indexeddb` | Test runner and browser-environment mocks. |
| `@testing-library/react` 16.2.0, `@testing-library/dom` 10.4.0, `@testing-library/jest-dom` 6.6.3 | Component testing. |
| `pepjs` 0.5.3 | Pointer-events polyfill, loaded in tests (`packages/excalidraw/tests/test-utils.ts`). |
| `esbuild` 0.19.10 + `esbuild-sass-plugin` 2.16.0 | Package builds (`scripts/buildPackage.js`, `scripts/buildBase.js`). |
| `harfbuzzjs` 0.3.6 + `fonteditor-core` 2.4.1 | Source the wasm blobs that `scripts/buildWasm.js` inlines into `packages/excalidraw/subset/` — HarfBuzz for font shaping/subsetting, woff2 for conversion — feeding the in-browser font subsetting pipeline. Nothing is imported from them at runtime. |
| `@size-limit/preset-big-lib` 9.0.0 | Bundle-size budgets on the published package. |
| `husky` 7.0.4 + `lint-staged` 12.3.7 | Pre-commit lint/format. |
| `@excalidraw/eslint-config` 1.0.3, `@excalidraw/prettier-config` 1.0.2 | Shared lint/format config, published separately. |
| `typescript` 5.9.3, `http-server` 14.1.1 | Typechecking across workspaces; serving production builds. |

## Version pinning

Nearly every dependency is an exact version string (`roughjs: "4.6.4"`, `jotai: "2.11.0"`, `firebase: "11.3.1"`), and `@excalidraw/*` internals are locked to the same 0.18.0 and released in lockstep. The exceptions are small: the CodeMirror 6 packages and `@lezer/highlight` use caret ranges in the editor package, and the examples use `^5`/`^20` for their own dev tooling.

The strictness exists for the published npm package. `@excalidraw/excalidraw` ships prebuilt bundles (`dist/prod`, `dist/dev`) that hosts consume directly, so a fresh install has to produce byte-identical behavior to what was tested. Hosts still control React: it's declared as a peer dependency (`^17.0.2 || ^18.2.0 || ^19.0.0`) rather than pinned. The flip side of pinning is staleness — several of these versions trail upstream, which is tracked in [cleanup opportunities: dependency freshness](cleanup-opportunities--dependency-freshness).

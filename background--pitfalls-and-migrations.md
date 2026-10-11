# Pitfalls and migrations

Active contributors: David, Márk, Marcel

Several sharp edges are consequences of long-lived saved scenes, public integration points, or browser APIs that do not behave uniformly. Check these paths before simplifying package boundaries or removing compatibility code.

## Work in progress

### Package dependency back-edges

`packages/common` has a back-edge to element and editor types, but the imports in files such as `packages/common/src/utils.ts` are `import type`. `packages/element` depends on common at runtime, so turning the common-to-element edge into a runtime import would create a stronger package cycle and make extraction/build order harder to reason about. Keep this dependency type-only unless the package graph is deliberately redesigned.

`packages/utils/src/export.ts` imports implementation from `@excalidraw/excalidraw`, while editor code also imports `@excalidraw/utils`. That is a real package-level cycle. `scripts/buildUtils.js` aliases workspace package names to source paths when building utils, and `scripts/release.js` explicitly leaves utils out of the common package release list because it has a separate release process. Do not assume utils can be built or released like an acyclic leaf package; update aliases and release handling if you move this code.

Relevant sources: `packages/common/src/utils.ts`, `packages/element/src/store.ts`, `packages/utils/src/export.ts`, `scripts/buildUtils.js`, and `scripts/release.js`.

### The editor class is being decomposed, not replaced

`packages/excalidraw/components/App.tsx` is still a large class that owns lifecycle, render, and much of the interaction wiring. Feature collaborators such as `packages/excalidraw/components/App.selection.ts`, `packages/excalidraw/components/App.selectionTool.ts`, `packages/excalidraw/components/App.viewport.ts`, and `packages/excalidraw/components/App.pan.ts` are the incremental boundary. Selection was moved out recently; the established direction is to keep extracting cohesive responsibilities rather than add another unrelated subsystem to the class.

There are also compatibility TODOs in `packages/element/src/elbowArrow.ts` that explicitly remain until `Scene.getScene()` is removed. When changing scene access, search for all of those adapters rather than deleting one call site and assuming the transition is complete. See [App class and collaborators](packages--excalidraw--app-class) for the current composition map.

## Historical migrations

### CRA to Vite and the retiring service worker

The app moved from Create React App to Vite, which changed the service-worker filename and lifecycle. `public/service-worker.js` documents that old CRA service workers could keep clients from receiving Vite-era changes until a hard refresh. The checked-in worker installs with `skipWaiting()`, unregisters itself on activation, then navigates open clients so they reload under the new app.

Do not treat this worker as an ordinary service worker or remove it just because Vite has its own generated service worker. Its comment says it is temporary, but its purpose is specifically to migrate clients that have not refreshed. Verify the service-worker rollout and stale-client behavior before changing it. Source: `public/service-worker.js`.

### v0.18.0 ESM and public import paths

The v0.18.0 changelog documents the move from UMD to ESM and a package export map. It calls out ESM resolution and TypeScript `moduleResolution` compatibility. Separately, the package README names the `types/`-prefixed deep imports that were removed and their replacements:

| Old path | New path |
| --- | --- |
| `@excalidraw/excalidraw/types/data/transform.js` | `@excalidraw/excalidraw/element/transform` |
| `@excalidraw/excalidraw/types/data/types.js` | `@excalidraw/excalidraw/data/types` |
| `@excalidraw/excalidraw/types/element/types.js` | `@excalidraw/excalidraw/element/types` |
| `@excalidraw/excalidraw/types/utility-types.js` | `@excalidraw/excalidraw/common/utility-types` |
| `@excalidraw/excalidraw/types/types.js` | `@excalidraw/excalidraw/types` |

Drop the `.js` extension. The public `/types` entry remains; the old internal `types/` prefix does not.

When touching package exports, check `packages/excalidraw/package.json`, `packages/excalidraw/README.md`, and `packages/excalidraw/CHANGELOG.md`. Keep supported imports resolving through the export map rather than generated output paths.

### Integer order to fractional indices

Ordering is now represented on elements as fractional-index strings. The helper can generate keys between existing neighbors; arrays still act as an ordering cache and are kept for compatibility with old scenes and libraries. `restoreElements` calls the index-repair path, and `packages/element/src/fractionalIndex.ts` handles missing, malformed, or out-of-order values.

When changing z-order operations, update the array and indices through the existing helpers. A path that sorts only by the legacy array can disagree with collaboration reconciliation, while a path that renumbers every element can create unnecessary deltas. Add coverage for restore, reconciliation, undo/redo, and insert-between behavior. Sources: `packages/element/src/fractionalIndex.ts`, `packages/element/src/zindex.ts`, `packages/excalidraw/data/restore.ts`, and `packages/excalidraw/data/reconcile.ts`.

## Storage and privacy edges

### Quota failures are handled as a recoverable app state

`excalidraw-app/data/LocalData.ts` catches a `QuotaExceededError` when writing scene elements or app state to localStorage, logs the failure, and sets `localStorageQuotaExceededAtom` so the app can show a warning. Image files are persisted separately in IndexedDB. A failed localStorage write therefore does not mean all local saves failed in the same way; preserve the separate stores and warning path when changing persistence.

`excalidraw-app/components/TopErrorBoundary.tsx` also copies every localStorage entry into the error splash's read-only textarea. In the current code, the contents are shown locally for a user to inspect or include in a bug report; the Sentry call receives the exception and error info, not this textarea value. Still treat a copied dump as potentially sensitive: do not add automatic upload of it or attach it to telemetry without an explicit privacy review.

Related sources: `excalidraw-app/data/LocalData.ts`, `excalidraw-app/components/TopErrorBoundary.tsx`, and `excalidraw-app/App.tsx`.

## Browser behavior is part of the implementation

Do not validate browser-sensitive changes only in a Chromium desktop environment:

- **Safari clipboard:** `packages/excalidraw/clipboard.ts` uses a promise-valued `ClipboardItem` so construction happens in the same user-gesture tick, then falls back to awaiting the blob for browsers that reject that form. Preserve both paths; a promise-valued item is intentional.
- **Safari file and font APIs:** `packages/excalidraw/data/blob.ts` falls back to `FileReader` when `Blob.arrayBuffer()` is unavailable. `packages/excalidraw/components/App.tsx` also has Safari-specific gesture zoom and font-loading handling.
- **Brave text measurement:** `App` checks `isBrave()` and `isMeasureTextSupported()` and shows `BraveMeasureTextError` when the canvas text API is unusable. This protects text layout from silently receiving bad metrics. Keep the check and its focused test if text measurement changes.
- **Pointer-event tests:** `packages/excalidraw/tests/test-utils.ts` imports `pepjs` for the test environment. Do not mistake this for a production pointer-events import; tests rely on the polyfill to exercise pointer interactions in jsdom.
- **iOS input:** `packages/excalidraw/components/App.tsx` contains an Apple Pencil Scribble workaround, while `packages/excalidraw/components/App.text.ts` avoids auto-selecting text on touch because repositioning a selected caret is difficult on iOS. Preserve these branches when consolidating desktop and touch handlers.

Sources include `packages/excalidraw/clipboard.ts`, `packages/excalidraw/data/blob.ts`, `packages/excalidraw/components/App.tsx`, `packages/excalidraw/components/App.text.ts`, `packages/excalidraw/components/BraveMeasureTextError.tsx`, and `packages/excalidraw/tests/test-utils.ts`.

## Stale TODOs are still compatibility code

Two old TODOs are easy to misread as proof that the code is dead:

- `packages/excalidraw/data/types.ts` labels `LegacyAppState.isSidebarDocked` with `TODO remove 23-06-01`. The legacy key is still part of the type used by import/restore code.
- `excalidraw-app/App.tsx` retains `LibraryLocalStorageMigrationAdapter` with a comment asking whether to remove it after the migration shipped in March 2024. It still runs alongside the IndexedDB adapter in the current app.

Dates in comments are not evidence that no stored user data remains. Check the migration's read path and add evidence or tests before removing it.

The deprecated `getSceneVersion` helper in `packages/element/src/index.ts` is similarly not the preferred path: its comment says to use `hashElementsVersion` instead. Migrate callers when convenient, but do not silently change a public export without checking downstream use.

## Further reading

For the broader timeline, see [lore](lore). For package ownership and current architecture, see [package map](packages) and [architecture overview](overview--architecture). Related details live in [scene data](packages--excalidraw--scene-data), [history](packages--excalidraw--history), [collaboration](apps--excalidraw-app--collaboration), and [data persistence](apps--excalidraw-app--data-persistence).

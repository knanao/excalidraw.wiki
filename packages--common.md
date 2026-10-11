# Common

Active contributors: David, Ryan, Márk

`@excalidraw/common` is the bottom of the package graph: the constants, general-purpose helpers, color handling, keyboard helpers, and device detection that every other package imports. Its only external runtime dependency is `tinycolor2`, and nothing above it in the graph is allowed at runtime — with a type-only exception worth knowing about, below.

## Purpose

Common holds code that at least two packages need and that belongs neither to `@excalidraw/math`'s pure geometry nor to `@excalidraw/element`'s data model. In practice:

- constants that encode product behavior — element defaults, interaction thresholds, timeouts, MIME types, font families
- general helpers — `invariant`, `arrayToMap`, `updateObject`, `isShallowEqual`, `memoize`
- small primitives for events, async work, and subscription stores that both the editor and the app build on

What belongs here is codified in `packages/eslintrc.base.json`: every package's `src/` is blocked from importing `@excalidraw/excalidraw` at runtime, with the message "Do not import from '@excalidraw/excalidraw' package anything but types, as this package must be independent." (`allowTypeImports: true`). When lower-layer code needs something from the editor, the code moves down a package — that is how most files here arrived.

## Key modules

| Module | What it provides |
| --- | --- |
| `packages/common/src/constants.ts` | 626 lines of behavior-defining constants: `APP_NAME`, `FONT_FAMILY` (Virgil, Excalifont, Nunito, ... plus generic and emoji fallbacks), `THEME`, the `EVENT` enum, `MIME_TYPES` (including the `application/vnd.excalidraw*` types), `TOOL_TYPE`, stroke widths (`STROKE_WIDTH`, `FREEDRAW_STROKE_WIDTH`, `getStrokeWidthByKey`), the `ROUNDNESS` algorithms, `DEFAULT_ELEMENT_PROPS`, `DEFAULT_UI_OPTIONS`, zoom limits and the frozen `DEFAULT_ZOOM`, export settings, sticky-note geometry, and interaction timeouts |
| `packages/common/src/utils.ts` | 1,240 lines of general helpers: `invariant`, `arrayToMap`/`arrayToObject`, `updateObject`, `isShallowEqual`, `memoize`, `debounce`/`throttleRAF`, `easeOut`, coordinate conversion (`viewportCoordsToSceneCoords`, `sceneCoordsToViewportCoords`), `getSvgPathFromStroke`, `resolvablePromise`/`promiseTry`, feature flags, env predicates (`isTestEnv` and friends), branded-type helpers (`toBrandedType`), and DOM predicates (`isWritableElement`, `queryFocusableElements`) |
| `packages/common/src/colors.ts` | `COLOR_PALETTE` and per-context color picks, `setColorAlpha`, `isColorDark`, and `applyDarkModeFilter`/`removeDarkModeFilter` — a JS re-implementation of the CSS `invert(93%) hue-rotate(180deg)` dark-mode filter, with a browser-only cache |
| `packages/common/src/keys.ts` | `KEYS`/`CODES` maps and `matchKey`, which falls back to `event.code` on non-Latin keyboard layouts (the comment table in the file documents per-layout behavior) |
| `packages/common/src/points.ts` | `rescalePoints`, `getSizeFromPoints`, `getGridPoint` |
| `packages/common/src/queue.ts` | `Queue`, a serial async job runner; used by the library import queue (`packages/excalidraw/data/library.ts`) |
| `packages/common/src/promise-pool.ts` | `PromisePool`, a concurrency-limited pool that preserves result order via index tuples; used to load font faces (`packages/excalidraw/fonts/Fonts.ts`) |
| `packages/common/src/binary-heap.ts` | `BinaryHeap` scored by a function; the open set of the A* router for elbow arrows (`packages/element/src/elbowArrow.ts`) |
| `packages/common/src/emitter.ts` | `Emitter<T>`, a minimal on/once/off/trigger pub-sub whose `on()` returns an unsubscribe callback |
| `packages/common/src/appEventBus.ts` | `AppEventBus`, a typed bus where each event declares `cardinality` ("once"/"many") and `replay` ("none"/"last"); once-only replaying events can be awaited as promises. The editor's App class emits lifecycle events through it (`packages/excalidraw/components/App.tsx`) |
| `packages/common/src/editorInterface.ts` | `EditorInterface`: `formFactor` ("phone"/"tablet"/"desktop"), `desktopUIMode`, a user-agent descriptor, `isTouchScreen`, `canFitSidebar`, `isLandscape`; plus media-query breakpoints, platform flags (`isDarwin`, ...), `getFormFactor`, and `deriveStylesPanelMode` |
| `packages/common/src/versionedSnapshotStore.ts` | `VersionedSnapshotStore<T>`: a snapshot store with monotonic versions, `subscribe`, and `pull(sinceVersion)` for `useSyncExternalStore`-style consumers; used by `excalidraw-app/data/fileStatusStore.ts` for image-load statuses |
| `packages/common/src/url.ts` | `normalizeLink` (sanitized with `@braintree/sanitize-url`), `toValidURL`, `isLocalLink` |
| `packages/common/src/random.ts` | `randomId` (nanoid; deterministic `id0`, `id1`, ... in tests), `randomInteger` on a seeded roughjs PRNG, `reseed`, and `seededRandom` (mulberry32) for renders that must be stable across frames and clients |
| `packages/common/src/font-metadata.ts` | `FONT_METADATA` (unitsPerEm/ascender/descender/lineHeight per font), `GOOGLE_FONTS_RANGES`, `getVerticalOffset`, `getLineHeight` |
| `packages/common/src/utility-types.ts` | `Merge`, `ValueOf`, `MaybePromise`, `MarkOptional`, `DTO`, and friends — `Merge<Base, Overrides>` is the repo's preferred way to override properties of an existing type (per `AGENTS.md`) |
| `packages/common/src/bounds.ts` | the `Bounds` tuple type and the `isBounds` guard |
| `packages/common/debug.ts` | `Debug` perf logging (`logTime`, `logTimeAverage`, `perfWrap`, `logChanged`); sits outside `src/` and is re-exported by the index |

## The type-only back edge

The extraction is not finished. `packages/common/src/constants.ts`, `packages/common/src/utils.ts`, `packages/common/src/font-metadata.ts`, and `packages/common/src/points.ts` import types from `@excalidraw/element/types` and `@excalidraw/excalidraw/types` (`ExcalidrawElement`, `AppState`, `FontFamilyValues`, `NullableGridSize`, ...), and `emitter.ts`/`appEventBus.ts` borrow `UnsubscribeCallback` the same way. These are type-only imports, which the lint rule explicitly permits, so runtime independence holds — but the packages cannot be type-checked in isolation, and common and element are in practice one layer split across two packages. The graph and the other known cycle are in the [packages overview](packages).

## Integration points

- `@excalidraw/element` imports constants and helpers throughout (`packages/element/src/Scene.ts`, `packages/element/src/store.ts`, `packages/element/src/transform.ts`, `packages/element/src/textMeasurements.ts`, ...)
- `@excalidraw/excalidraw` uses all of the above plus the event bus, interface detection, and fonts support (App, actions, charts, wysiwyg, data layer)
- `@excalidraw/utils` uses `MIME_TYPES` for export defaults (`packages/utils/src/export.ts`)
- `excalidraw-app` reaches in for `VersionedSnapshotStore` (`excalidraw-app/data/fileStatusStore.ts`)

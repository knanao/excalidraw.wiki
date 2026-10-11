# Utils

Active contributors: David, Márk, Ryan

`@excalidraw/utils` is the export façade: a small package that takes elements, app state, and files, and returns a canvas, blob, SVG, or clipboard payload. It exists so that the export API can be used without embedding the React editor — it descends from the standalone `excalidraw-utils` package, and it became the first workspace when the repo adopted workspaces in Dec 2023 (#7415).

## The export façade

`packages/utils/src/export.ts` wraps editor internals behind a narrower, more forgiving API:

- `exportToCanvas(opts)` — restores elements (`restoreElements` with `deleteInvisibleElements: true`) and app state (`restoreAppState`) before delegating to the editor's canvas exporter, then applies `maxWidthOrHeight` scaling or a `getDimensions` callback
- `exportToBlob(opts)` — canvas plus `toBlob`, with mime fixups (`"image/jpg"` → jpeg, quality defaults per type, `exportBackground` forced for JPEG) and scene embedding: when `appState.exportEmbedScene` is set, the serialized scene is written into the PNG through `encodePngMetadata`
- `exportToSvg(opts)` — restores and delegates to the editor's SVG exporter, with options for `exportPadding`, `renderEmbeddables`, `skipInliningFonts`, and `reuseImages`
- `exportToClipboard(opts)` — png, svg, or json via the editor's clipboard helpers

All four are re-exported as part of the editor's public API (`packages/excalidraw/index.tsx:424-429`), which is what most hosts actually import. The user-facing export feature is described in [export](features--export).

## Pure shapes

`packages/utils/src/shape.ts` defines shape types independent of roughjs and elements. The design comment at `shape.ts:1-11` states the intent: provide collision and other geometric methods that don't depend on the specifics of roughjs drawables or Excalidraw elements. `GeometricShape` is a tagged union of line, polygon, curve, ellipse, polyline, and polycurve; `getPolygonShape`, `getEllipseShape`, `getCurveShape`, `getFreedrawShape`, `getClosedCurveShape`, and `getSelectionBoxShape` convert elements into those pure shapes, and `getCurvePathOps` extracts the `Op[]` ops from a roughjs `Drawable`. The element package imports `getCurvePathOps` back for bounds and linear-element editing (`packages/element/src/bounds.ts`, `packages/element/src/linearElementEditor.ts`, `packages/element/src/shape.ts`).

`packages/utils/src/index.ts` also re-exports `elementsOverlappingBBox` and `getCommonBounds` from `@excalidraw/element`, and `packages/utils/src/test-utils.ts` registers a `toCloselyEqualPoints` jest matcher.

## The circular import

`export.ts` imports editor internals directly — `getDefaultAppState` from `@excalidraw/excalidraw/appState`, the clipboard helpers, `encodePngMetadata`, `serializeAsJSON`, `restoreAppState`/`restoreElements`, and the scene exporters (`packages/utils/src/export.ts:1-25`). The editor package imports `@excalidraw/utils/export` right back to re-export the API (`packages/excalidraw/index.tsx:429`). Neither declares the other as a dependency in its `package.json`.

The cycle never exists at runtime because it is resolved at build time: `scripts/buildUtils.js` bundles `src/index.ts` with esbuild and aliases every `@excalidraw/*` specifier to the sibling packages' sources, producing a self-contained `dist` ("contains all dependencies bundled inside"). Type-checking goes through the workspace paths in `packages/tsconfig.base.json`. Because of that bundling, and because it versions independently (`0.1.2`, not the lockstep `0.18.0`), `scripts/release.js` excludes it from the publish flow: "skipping utils for now, as it has independent release process" (`scripts/release.js:8`). The build pipeline is covered in [tooling](how-to-contribute--tooling); the graph, in the [packages overview](packages).

## Consumers

- Editor UI: `packages/excalidraw/components/ImageExportDialog.tsx`, `packages/excalidraw/components/PublishLibrary.tsx`, `packages/excalidraw/hooks/useLibraryItemSvg.ts` (library item thumbnails), `packages/excalidraw/components/TTDDialog/common.ts`, and `packages/excalidraw/components/Stats/MultiDimension.tsx` (`getCommonBounds`)
- Tests use `exportToCanvas`/`exportToSvg` as the canonical export path (`packages/excalidraw/tests/scene/export.test.ts`, `packages/excalidraw/tests/stickyNotes.test.tsx`)
- The element package, for `getCurvePathOps` (above)

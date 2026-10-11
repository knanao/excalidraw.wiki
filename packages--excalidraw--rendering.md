# Rendering pipeline

Active contributors: David, Márk, Ryan, Aakansha

The editor paints the scene onto three stacked `<canvas>` elements instead of one. Committed elements go to a static canvas, transient interaction feedback (handles, snap lines, cursors) goes to an interactive canvas on top, and the single element currently being dragged out goes to a third canvas so that the expensive static repaint can stay rare. The same element drawing code backs both the live canvas tree and the export renderers.

## Purpose

Keep the per-frame work proportional to what changed. Element geometry is expensive to draw (rough.js generates multi-stroke drawables, freedraw runs through perfect-freehand), so committed elements are cached as per-element bitmaps and the static canvas is only repainted when the scene or viewport actually changes. Selection handles, collaborator cursors, and snap lines animate every frame but never touch the static canvas.

## Directory layout

```
packages/excalidraw/
├── components/canvases/
│   ├── StaticCanvas.tsx          React.memo wrapper: resizes and invokes the static renderer
│   ├── InteractiveCanvas.tsx     builds collab overlay config, drives the RAF animation loop
│   ├── NewElementCanvas.tsx      transient canvas for the in-progress element
│   └── index.tsx                 re-exports the two memoized canvases
├── renderer/
│   ├── staticScene.ts            grid, frame clipping, link icons, element paint order
│   ├── interactiveScene.ts       2.2k lines of overlay rendering
│   ├── renderNewElementScene.ts  draws a single in-progress element
│   ├── renderSnaps.ts            snap lines, gap lines, pointer crosses
│   ├── staticSvgScene.ts         RoughSVG export path (RoughSVG, not RoughCanvas)
│   ├── animation.ts              AnimationController: one RAF for all overlay animations
│   ├── helpers.ts                canvas bootstrapping, device-pixel scroll snapping
│   └── roundRect.ts              rounded-rect path helper
├── scene/
│   ├── Renderer.ts               visible-element computation, renderable element map, memoization
│   ├── types.ts                  render config types (StaticSceneRenderConfig, etc.)
│   └── export.ts                 exportToCanvas / exportToSvg
└── renderOverrides.ts            transient per-element opacity/offset snapshots
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `Renderer` | `packages/excalidraw/scene/Renderer.ts` | Owns viewport culling and the renderable element map; memoizes both |
| `renderStaticScene` | `packages/excalidraw/renderer/staticScene.ts` | Paints grid, then committed elements, then embeddables and flowchart previews |
| `renderInteractiveScene` | `packages/excalidraw/renderer/interactiveScene.ts` | Paints selection, handles, snaps, cursors; returns next animation state |
| `renderNewElementScene` | `packages/excalidraw/renderer/renderNewElementScene.ts` | Paints only `appState.newElement` |
| `renderSceneToSvg` | `packages/excalidraw/renderer/staticSvgScene.ts` | Draws the same elements through `RoughSVG` for `exportToSvg` |
| `AnimationController` | `packages/excalidraw/renderer/animation.ts` | Single shared requestAnimationFrame driving every overlay animation by string key |
| `bootstrapCanvas` | `packages/excalidraw/renderer/helpers.ts` | Resets transform, scales by DPR, fills or clears the background |
| `snapScrollToDevicePixels` | `packages/excalidraw/renderer/helpers.ts` | Rounds a fractional scroll to whole device pixels so cached bitmaps do not resample |
| `ShapeCache` | `packages/element/src/shape.ts` | WeakMap of element → rough.js `Drawable`, keyed additionally on theme |
| `elementWithCanvasCache` | `packages/element/src/renderElement.ts` | WeakMap of element → its own offscreen bitmap plus zoom/theme/crop keys |
| `ElementRenderState` | `packages/element/src/renderElement.ts` | `{ opacity, offset }` resolved at the drawing boundary, leaving caches keyed on the element |

See [../element/index.md](packages--element) for `renderElement`, `resolveElementRenderState`, and the shape cache internals.

## How it works

```mermaid
graph TD
    subgraph App.render
        R["Renderer.getRenderableElements()<br/>viewport culling + memoize"]
    end
    R --> SC[StaticCanvas]
    R --> NEC[NewElementCanvas]
    R --> IC[InteractiveCanvas]

    SC --> S1["renderStaticScene(throttle?)<br/>bootstrapCanvas · grid · frame clip"]
    S1 --> S2["renderElement() per visible element"]
    S2 --> S3["ShapeCache: rough.js Drawable<br/>or elementWithCanvasCache bitmap blit"]

    NEC --> N1["renderNewElementScene()<br/>single element, no cache reuse"]

    IC --> I1["AnimationController RAF"]
    I1 --> I2["renderInteractiveScene()<br/>selection · handles · snaps · cursors"]
    I2 --> I3["renderSnaps()"]

    S3 --> C1[("static canvas")]
    N1 --> C2[("new element canvas")]
    I2 --> C3[("interactive canvas")]

    S2 --> SVG["staticSvgScene renderSceneToSvg()"]
    SVG --> EX["exportToSvg / exportToCanvas"]
```

### Static path

`Renderer.getRenderableElements` in `packages/excalidraw/scene/Renderer.ts` runs first. It builds an `elementsMap` of renderable elements (skipping the text element currently being edited, and moving a new element out of this map when it should live on the transient canvas), culls to the viewport with `isElementInViewport`, and derives a `canvasNonce` from the scene nonce plus the new element's version nonce. Both the map and the visible list are memoized, so a re-render with identical inputs reuses the arrays and the static canvas's `React.memo` comparison can bail out.

`renderStaticScene` calls `bootstrapCanvas`, which resets the transform and scales by the device pixel ratio, then applies zoom. Grid lines are drawn first by `strokeGrid`, with a per-line `snap` helper that draws whole-device-pixel-wide lines centered on a pixel boundary when they are at least one device pixel wide. `snapScrollToDevicePixels` replaces the real scroll with a whole-device-pixel one before drawing, so blitting a cached bitmap never resamples it under a pan; exports skip this because they draw vectors, not bitmaps.

Elements are then painted in scene order. Text elements that belong to a container are skipped and drawn together with their container. `clipElementToFrame` applies a rounded-rect clip when frame clipping is on. `resolveElementRenderState` computes `{ opacity, offset }` per element, then `renderElement` from `@excalidraw/element` draws it. Element paint order ends with embeddables and pending flowchart nodes so those sit on top.

### Caching and throttling

`ShapeCache` and `elementWithCanvasCache` (both in `packages/element/src/renderElement.ts` and `packages/element/src/shape.ts`) hold the expensive artifacts. `generateElementShape` returns the cached rough.js drawable unless the render is an export, which always regenerates. `generateElementWithCanvas` bakes the element into its own canvas and regenerates when zoom, theme, image crop, or containing-frame opacity changes. Blits are snapped to whole device pixels for unrotated or right-angle elements; the code documents that smoothing stays on for freedraw and size-capped bitmaps. This layer is the reason `elementRenderOverrides` never touches the caches: opacity is applied via `globalAlpha` and offset via a position argument, so cache keys stay element identity.

Throttling is opt-in through `isRenderThrottlingEnabled()` in `packages/excalidraw/reactUtils.ts`, which reads `window.EXCALIDRAW_THROTTLE_RENDER` and refuses to enable on React 17 or older. When on, `renderStaticSceneThrottled` and `renderNewElementSceneThrottled` are `throttleRAF` wrappers from `@excalidraw/common` that collapse calls to at most one per animation frame.

### Interactive path

`InteractiveCanvas` assembles collab data (per-socket pointer coords, button, username, idle state, remote selection IDs) into an `InteractiveCanvasRenderConfig`, captures the render parameters in a ref, and starts the `animateInteractiveScene` animation on `AnimationController`. The controller coalesces every overlay animation into one RAF tick and re-arms only while animations remain, so the overlay loop stops when nothing is animating.

`renderInteractiveScene` paints, in order: linear element point handles while editing a line, the selection box, the auto-resize reset handle, the editing text box, binding highlights (the one part that returns animation state and keeps the loop alive), the text tool hover outline, frame and element highlights, the selection border, transform handles, crop handles, then `renderSnaps` for `appState.snapLines`, `renderRemoteCursors` for collaborator cursors, and finally the scrollbars. See [snapping-viewport.md](packages--excalidraw--snapping-viewport) for how the snap lines are produced and [tools.md](packages--excalidraw--tools) for the handles.

### New element canvas

`NewElementCanvas` renders `appState.newElement` alone, with no reuse of the static canvas's cache. `renderNewElementScene` skips invisibly small elements, applies the same frame clipping rules, and clears the canvas otherwise. It exists so drag-drawing a shape does not repaint the whole scene each frame. The canvas style `opacity` is lowered while a tool is being dragged out of the toolbar to preview the shape translucently.

### Render overrides

`setElementRenderOverrides` on the imperative API (see `packages/excalidraw/components/App.tsx`) stores a snapshot of per-element opacity and position offset. `copyElementRenderOverrides` in `packages/excalidraw/renderOverrides.ts` validates and clamps it, and `getElementRenderOffsets` extracts just the offsets, reusing the previous map when they are unchanged so the memoized viewport computation in `Renderer.getVisibleElementsWithRenderOffsets` is skipped for opacity-only fades. Elements translated by an override can enter or leave the visible set, and bound labels follow their container's offset rather than their own.

### Export path

`exportToCanvas` in `packages/excalidraw/scene/export.ts` calls the same `renderStaticScene` with `isExporting: true`, a synthetic scroll derived from the export bounds, `renderGrid: false`, and disabled optimizations. `exportToSvg` calls `renderSceneToSvg` in `packages/excalidraw/renderer/staticSvgScene.ts`, which draws the same elements through `RoughSVG` and reuses image symbols. Both are re-exported publicly; see [../../features/export.md](features--export) and [../../api/utilities.md](api--utilities).

## Integration points

- The three canvases are instantiated in `App.render` (`packages/excalidraw/components/App.tsx`), which owns the static `canvas` element and the `RoughCanvas` instance.
- `Renderer` belongs to the `Scene`, so element mutations reach rendering through the scene's nonce rather than a direct call.
- The interactive canvas is the event target: its pointer handlers are the entry point for tools (see [tools.md](packages--excalidraw--tools)).
- Hosts can inject overrides through `setElementRenderOverrides` and theme colors through the `--color-selection` CSS variable, which `getSelectionColor` reads.
- `isRenderThrottlingEnabled` is the single switch that also gates the animation controller's scheduling mode (RAF vs `setTimeout`).

## Entry points for modification

- Add a new overlay: write a `render*` helper in `packages/excalidraw/renderer/interactiveScene.ts`, call it from `_renderInteractiveScene`, and return animation state if it needs to keep animating.
- Change how committed elements are drawn: `drawElement` in `packages/element/src/renderElement.ts` is the switch over element types.
- Change caching policy: `generateElementShape` in `packages/element/src/shape.ts` and `generateElementWithCanvas` in `packages/element/src/renderElement.ts`.
- Change what counts as visible: `isElementInViewport` and `Renderer.getRenderableElements`.
- Change the SVG output: `renderSceneToSvg` and `renderElementToSvg` in `packages/excalidraw/renderer/staticSvgScene.ts`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/scene/Renderer.ts` | Viewport culling, renderable map, render-offset visibility, memoization, `destroy` |
| `packages/excalidraw/renderer/staticScene.ts` | `_renderStaticScene`, `strokeGrid`, `frameClip`, `renderLinkIcon`, throttled wrapper |
| `packages/excalidraw/renderer/interactiveScene.ts` | Every interactive overlay renderer |
| `packages/excalidraw/renderer/renderNewElementScene.ts` | In-progress element rendering |
| `packages/excalidraw/renderer/renderSnaps.ts` | Snap line drawing |
| `packages/excalidraw/renderer/animation.ts` | `AnimationController` |
| `packages/excalidraw/renderer/helpers.ts` | `bootstrapCanvas`, `snapScrollToDevicePixels`, `getNormalizedCanvasDimensions` |
| `packages/excalidraw/renderer/staticSvgScene.ts` | `renderSceneToSvg`, SVG element rendering |
| `packages/excalidraw/renderOverrides.ts` | Override validation and offset extraction |
| `packages/excalidraw/components/canvases/*.tsx` | Canvas React components and memo comparisons |
| `packages/element/src/renderElement.ts` | `renderElement`, `resolveElementRenderState`, per-element bitmap cache |
| `packages/element/src/shape.ts` | `ShapeCache`, rough options generation |

# Snapping and viewport

Active contributors: David, Márk, Ryan

Snapping aligns dragged, resized, and newly drawn elements to the corners and edges of other elements, to equal gaps between elements, or to a grid. The viewport is the window onto the scene, defined by `scrollX`, `scrollY`, and `zoom` in `AppState`. Both are computed during pointer gestures and rendered as overlay feedback on the interactive canvas.

## Purpose

Make alignment cheap and predictable. The snapping engine is a pure function of the selected elements, the reference elements, and the pointer modifiers; it returns an offset plus the snap lines to draw. The viewport layer separates stateless geometry (`viewport.ts`, reusable by non-`App` callers) from editor-instance behavior (`App.viewport.ts`, which owns animations, locks, and UI offsets).

## Directory layout

```
packages/excalidraw/
├── snapping.ts                 snap point/gap computation, SnapCache, snap line construction
├── viewport.ts                 stateless viewport math and scroll constraints
├── renderer/renderSnaps.ts     draws appState.snapLines on the interactive canvas
├── gesture.ts                  multi-touch centroid and distance helpers
└── components/
    ├── App.viewport.ts         AppViewport: setViewport, translate, offsets, animations, locks
    ├── App.pan.ts              drag-pan sessions (wheel/secondary/space/hand/view mode)
    └── App.wheel.ts            wheel mappings: pan vs zoom, input-device dependent
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `SnapCache` | `packages/excalidraw/snapping.ts` | Static cache of reference snap points and visible gaps for the current gesture |
| `getPointSnaps` | `packages/excalidraw/snapping.ts` | Nearest per-axis point snaps between selection corners and reference corners |
| `getGapSnaps` | `packages/excalidraw/snapping.ts` | Equal-gap snaps between the dragged selection and neighboring elements |
| `snapDraggedElements` | `packages/excalidraw/snapping.ts` | Drag snapping: returns `snapOffset` and `snapLines` |
| `snapResizingElements` | `packages/excalidraw/snapping.ts` | Resize snapping for transform handles |
| `snapNewElement` / `getSnapLinesAtPointer` | `packages/excalidraw/snapping.ts` | Snapping while drawing and while placing a point with the line/arrow tool |
| `renderSnaps` | `packages/excalidraw/renderer/renderSnaps.ts` | Draws pointer, gap, and points snap lines; zen mode draws crosses only |
| `constrainScrollState` | `packages/excalidraw/viewport.ts` | Clamps scroll/zoom to `appState.scrollConstraints`, with rubberband overscroll |
| `getViewportForZoomWithScrollConstraints` | `packages/excalidraw/viewport.ts` | Focal-point zoom composed with the active lock and existing overscroll |
| `zoomToFitBounds` | `packages/excalidraw/viewport.ts` | Zoom/scroll that fits a bounds box, with `fit` modes |
| `AppViewport` | `packages/excalidraw/components/App.viewport.ts` | `setViewport`, `translate`, `getOffsets`, animated transitions, snap-back |
| `AppPan` | `packages/excalidraw/components/App.pan.ts` | One drag-pan session at a time |
| `AppWheel` | `packages/excalidraw/components/App.wheel.ts` | Wheel pan/zoom decision |
| `resolveInputDevice` | `packages/excalidraw/appState.ts` | Resolves `auto` input device to a concrete one |

## How it works

### Snapping modes

Snapping is gated by `isSnappingEnabled` in `packages/excalidraw/snapping.ts`. With `appState.objectsSnapModeEnabled` on, snapping applies and holding Ctrl/Cmd suppresses it; with it off, the relationship is inverted (Ctrl/Cmd enables snapping, unless grid mode is on). A single selected arrow never snaps, to leave room for binding. The lasso tool snaps only while dragging an existing selection, not while drawing the lasso path.

Grid mode is a separate mode (`appState.gridModeEnabled`, `gridSize`, `gridStep`). When it is on, drags and new elements are rounded to the grid instead of to other elements; `strokeGrid` in `packages/excalidraw/renderer/staticScene.ts` draws it, and `getEffectiveGridSize` is the single source of the current cell size.

### The snapping engine

```mermaid
graph TD
    G["gesture starts"] --> R["getReferenceSnapPoints()<br/>corners of visible, non-selected elements"]
    R --> C["SnapCache.setReferenceSnapPoints()"]
    G --> VG["getVisibleGaps()<br/>SnapCache.setVisibleGaps()"]
    M["pointer move"] --> SP["getElementsCorners(selection, dragOffset)<br/>+ selection snap points"]
    SP --> PS["getPointSnaps(): nearest point per axis<br/>within getSnapDistance(zoom)"]
    VG --> GS["getGapSnaps(): equal-gap candidates"]
    PS --> SO["snapOffset = nearest snap offsets"]
    GS --> SO
    SO --> RP["re-run snaps at the snapped position"]
    RP --> SL["createPointSnapLines / createGapSnapLines"]
    SL --> AS["appState.snapLines"]
    AS --> RS["renderSnaps()"]
```

`getSnapDistance` scales the base 8 px threshold by zoom, so the snap radius is constant on screen. `getReferenceSnapPoints` collects the corners of the reference elements — visible and not selected — grouped by their outermost group, and caches them in `SnapCache`; `getVisibleGaps` does the same for horizontal and vertical gaps. Both caches are invalidated when the gesture ends.

`snapDraggedElements` runs the comparison twice. The first pass finds the nearest point snap and gap snap on each axis, and their offsets become `snapOffset`. The elements are then considered at their snapped position, and a second pass recomputes the nearest snaps with a zero tolerance so the snap lines drawn match the final position rather than shifting under it. `snapResizingElements` follows the same shape for transform handles, and `snapNewElement` snaps the drag origin and the new element's corners while a shape is being drawn. `getSnapLinesAtPointer` is used for the line and arrow tools, where the pointer itself is the point being snapped.

The result is written to `appState.snapLines`, a list of `SnapLine` values: `points` (a line plus crosses at each matched corner), `gap` (an equal-distance gap indicator), and `pointer` (a cross plus a line to the pointer). `renderSnaps` in `packages/excalidraw/renderer/renderSnaps.ts` draws them at zoom-independent widths, using a distinct color in dark mode and, in zen mode, drawing only crosses.

### Viewport state

The viewport is three `AppState` fields: `scrollX`, `scrollY`, and `zoom` (a `Zoom` object wrapping a `NormalizedZoomValue`). `getNormalizedZoom` in `packages/excalidraw/scene` maps a raw zoom to the `MIN_ZOOM`–`MAX_ZOOM` range, and `ZOOM_STEP` is the step used for keyboard and menu zooming. `scrollX`/`scrollY` are the scene coordinate at the viewport's top-left, so a scene point maps to the screen by `(scene + scroll) * zoom`.

### Stateless vs instance viewport

`packages/excalidraw/viewport.ts` holds math that does not depend on the `App` instance:

- `constrainScrollState` clamps scroll and zoom to `appState.scrollConstraints`, which can lock panning to a box, set a minimum zoom, and allow a rubberband overscroll in screen pixels.
- `getViewportForZoom` computes the scroll that keeps a viewport point fixed under a zoom change; `getViewportForZoomWithScrollConstraints` wraps it so the lock and any current rubberband displacement compose instead of cancelling.
- `zoomToFitBounds` fits a bounds box into the viewport with `fit: "scale-down" | "contain" | "none"` and optional stepped zoom.
- `centerScrollOn`, `scrollBoundsIntoView`, and `getScrollToContentState` position the view around content.

`packages/excalidraw/components/App.viewport.ts` is the instance layer. `AppViewport` tracks `lastPosition` (the pointer position used as the zoom focus), exposes `getOffsets` for UI insets (sidebars, stats panel, styles panel), and implements `setViewport`, which resolves a target (bounds, an element, an element id, or an element-link URL), applies the requested `fit` and `lock`, and animates the transition through `AnimationController`. `translate` is the entry point for every user-driven scroll or zoom change: it cancels an in-flight transition, optionally constrains the result, and schedules the rubberband snap-back when a lock allows overscroll.

### Pan

`AppPan` in `packages/excalidraw/components/App.pan.ts` owns the drag-pan. A session starts on the wheel button, the secondary button, the main button while space is held or the hand tool is active, or any button in view mode. Only one session runs at a time; it installs its own window listeners and tears them down on release. A secondary-button session only becomes a pan once the pointer passes a 5 px threshold — released before that it is a right-click. `isNavigating` reports whether navigation owns the pointer, which the text tool uses to suppress hover and cursor updates.

Panning writes fractional scroll (`pointer delta / zoom`); the renderers round it to whole device pixels before drawing (see [rendering.md](packages--excalidraw--rendering)).

### Wheel input

`AppWheel` in `packages/excalidraw/components/App.wheel.ts` decides per event whether the wheel pans or zooms. Wheel input is consumed only over editor surfaces (the canvas, the text area, an iframe, and frame-name labels); elsewhere the DOM scrolls. The decision:

- The wheel button held down zooms, regardless of modifiers, and flushes any pending pan move first so the grabbed point does not drift.
- Otherwise, a plain wheel zooms when the input device resolves to a mouse; on a trackpad a plain wheel pans.
- Ctrl/Cmd plus wheel zooms on any device, because that is how a trackpad pinch is delivered.
- Shift pans horizontally, and Ctrl/Cmd+Shift pans vertically.
- A horizontal-only wheel (tilt wheel, sideways two-finger scroll) always pans.

`zoomBy` scales the zoom by the wheel delta with a cap of `ZOOM_STEP * 100` per event and adds a logarithmic amplification as the zoom grows past 100%, so each step feels similar at every level. It sets `shouldCacheIgnoreZoom` while the gesture is live and clears it on a debounce, which keeps element bitmaps at their old resolution during the zoom rather than re-rasterizing every frame.

### Input device

`appState.inputDevice` is `"auto" | "mouse" | "trackpad"`. `resolveInputDevice` in `packages/excalidraw/appState.ts` currently maps `"auto"` to `"trackpad"` — the historical mapping and the default — because heuristic detection from wheel event shape is not implemented yet. The wheel mapping above reads this value.

### Multi-touch gestures

`packages/excalidraw/gesture.ts` provides `getCenter` and `getDistance` over a map of active pointers. `App.updateGestureOnPointerDown` records each pointer and, when a second one lands, captures the initial center, scale, and distance. `App.updateMultiTouchGesture` applies the two-finger pinch zoom and pan: the zoom is the ratio of current to initial distance (disabled while freedraw and pen mode are active), applied around the gesture center, with the pan delta added on top and the combined result rubberband-clamped against any scroll lock.

## Integration points

- `snapDraggedElements`, `snapResizingElements`, and `snapNewElement` are called from the drag/resize paths in `App` and from `AppSelectionTool`; the returned `snapLines` are written to `appState.snapLines`.
- `appState.scrollConstraints` is set by `setViewport` with a `lock` and read by `constrainScrollState`.
- `ExcalidrawImperativeAPI.setViewport` and `getViewportOffsets` expose the instance viewport publicly; `onScrollChange` reports changes.
- The `inputDevice` preference and grid mode are `AppState` fields, so they are visible to hosts through `getAppState`.

## Entry points for modification

- Change snap tolerance or behavior: `SNAP_DISTANCE`, `getSnapDistance`, and `isSnappingEnabled` in `packages/excalidraw/snapping.ts`.
- Change snap line appearance: `renderSnaps` in `packages/excalidraw/renderer/renderSnaps.ts`.
- Add a wheel mapping: `AppWheel.handle` in `packages/excalidraw/components/App.wheel.ts`.
- Change pan qualification: `AppPan.start` in `packages/excalidraw/components/App.pan.ts`.
- Change viewport fitting or locks: `zoomToFitBounds` and `constrainScrollState` in `packages/excalidraw/viewport.ts`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/snapping.ts` | Snap types, `SnapCache`, point/gap snapping, `snapDraggedElements`, `snapResizingElements`, `snapNewElement`, `getSnapLinesAtPointer`, snap line construction |
| `packages/excalidraw/renderer/renderSnaps.ts` | `renderSnaps`, pointer/gap/points line drawing, zen mode |
| `packages/excalidraw/viewport.ts` | `constrainScrollState`, `getViewportForZoomWithScrollConstraints`, `zoomToFitBounds`, `centerScrollOn`, `scrollBoundsIntoView` |
| `packages/excalidraw/components/App.viewport.ts` | `AppViewport`: `setViewport`, `translate`, `getOffsets`, animated transitions, snap-back |
| `packages/excalidraw/components/App.pan.ts` | `AppPan` drag-pan session |
| `packages/excalidraw/components/App.wheel.ts` | `AppWheel` mappings and `zoomBy` |
| `packages/excalidraw/gesture.ts` | `getCenter`, `getDistance` |
| `packages/excalidraw/appState.ts` | `resolveInputDevice`, default `inputDevice` |

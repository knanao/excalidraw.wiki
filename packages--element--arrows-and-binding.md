# Arrows and binding

Active contributors: Márk, David, Marcel

Arrows in Excalidraw are `arrow` elements — linear elements with points, two optional arrowheads and two optional bindings. Binding is the mechanism that keeps an endpoint attached to a shape or to another arrow endpoint when the target moves, resizes or rotates. Elbow arrows are the same element type with `elbowed: true` and a routing pass that turns the two dragged endpoints into an orthogonal polyline. This is the deepest area of the package: `packages/element/src/binding.ts` is 3.2k lines and `packages/element/src/elbowArrow.ts` is 2.3k.

## Purpose

- Model the arrow: points in element-local space, arrowheads, `elbowed`, and for elbow arrows `fixedSegments` plus `startIsSpecial` / `endIsSpecial`.
- Decide, during a drag, whether an endpoint should bind, unbind or stay as it is.
- Keep both sides of a binding in sync: the arrow stores `startBinding` / `endBinding`, the target stores the arrow in `boundElements`.
- Re-route arrows when their target or their own points change, including the outline intersection and the "too short to cross the shape" cases.
- Route elbow arrows around obstacles with an A* search over a grid derived from element bounding boxes.

## Directory layout

```
packages/element/src/
├── types.ts               # ExcalidrawLinearElement, ExcalidrawArrowElement,
│                          # ExcalidrawElbowArrowElement, FixedPointBinding, Arrowhead
├── binding.ts             # binding lifecycle, focus points, re-anchoring, repair
├── elbowArrow.ts          # updateElbowArrowPoints, grid + A* routing, fixed segments
├── linearElementEditor.ts # point handles, midpoints, editing mode, path parameters
├── arrowEndpointText.ts   # text anchored to a free arrow tip
├── arrows/
│   ├── focus.ts           # focus point visibility, drag, hover
│   └── helpers.ts         # maybeHandleArrowPointlikeDrag
├── textElement.ts         # label arrows: bound text max width, label position
├── newElement.ts          # newLinearElement / newArrowElement
└── ../tests/binding.test.tsx, ../tests/elbowArrow.test.tsx,
    ../tests/linearElementEditor.test.tsx
```

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| `ExcalidrawLinearElement` | `packages/element/src/types.ts` | `points`, `startBinding`, `endBinding`, `startArrowhead`, `endArrowhead` |
| `ExcalidrawElbowArrowElement` | `packages/element/src/types.ts` | Arrow with `elbowed: true`, `fixedSegments`, `startIsSpecial`, `endIsSpecial` |
| `FixedPointBinding` | `packages/element/src/types.ts` | `{ elementId, fixedPoint: [x, y] ratios, mode: "inside" \| "orbit" \| "skip" }` |
| `BindingStrategy` | `packages/element/src/binding.ts` | Per-endpoint decision: create / break / keep |
| `bindOrUnbindBindingElement` | `packages/element/src/binding.ts` | Entry point called while dragging an endpoint |
| `updateBoundElements` | `packages/element/src/binding.ts` | Re-routes everything bound to a moved element |
| `reanchorBindingsToOutline` | `packages/element/src/binding.ts` | Recomputes fixed points when a shape is resized |
| `BoundElement` / `BindableElement` | `packages/element/src/binding.ts` | `unbindAffected` / `rebindAffected` used by delta application |
| `LinearElementEditor` | `packages/element/src/linearElementEditor.ts` | Static point-editing toolkit (`movePoints`, `addMidpoint`, ...) |
| `updateElbowArrowPoints` | `packages/element/src/elbowArrow.ts` | Normalizes and routes elbow arrows; called from `mutateElement` |
| `getUnboundArrowEndpointAtPoint` | `packages/element/src/arrowEndpointText.ts` | Finds a free arrow tip for the text tool |

## How it works

### Anatomy

A linear element's `points` are local coordinates whose first point is always `[0, 0]`; the element's `x`/`y` carry the world position, and `LinearElementEditor`'s constructor repairs the invariant if it is broken. Arrowheads are per end and cover plain arrows, geometric shapes and ER-diagram cardinality markers. A binding is a `FixedPointBinding`: `fixedPoint` is a pair of ratios (0–1) into the target's width and height, and `mode` says whether the arrow may travel into the shape (`inside`) or must stop at the outline (`orbit`); `skip` exists for cases where the user forces a binding off while hovering.

### The binding lifecycle

```mermaid
graph TD
    DRAG["pointer drag on an endpoint"]
    STRAT["getBindingStrategyForDraggingBindingElementEndpoints"]
    HOVER["getHoveredElementForBinding (collision.ts)"]
    FOCUS["focus point (arrows/focus.ts)"]
    BIND["bindBindingElement / unbindBindingElement"]
    FIXED["calculateFixedPointFor{Elbow,NonElbow}ArrowBinding"]
    APPLY["applyBinding: arrow.startBinding + target.boundElements"]
    MOVE["updateBoundPoint -> LinearElementEditor.movePoints"]
    RESIZE["resize/rotate target -> reanchorBindingsToOutline"]
    DELTA["delta.ts: BoundElement/BindableElement repair"]

    DRAG --> STRAT
    STRAT --> HOVER
    STRAT --> FOCUS
    STRAT --> BIND
    BIND --> FIXED
    FIXED --> APPLY
    APPLY --> MOVE
    RESIZE --> APPLY
    DELTA --> APPLY
```

1. **Hit testing for a target.** `getHoveredElementForBinding` in `packages/element/src/collision.ts` walks the element array front to back, collects bindable elements within `maxBindingDistance_simple(zoom)` of the point, and stops at the first opaque element that contains the point. Frames are handled specially: a frame's background only hides elements that are not its children. Locked elements are excluded as targets but still occlude.
2. **Strategy.** `bindOrUnbindBindingElement` asks `getBindingStrategyForDraggingBindingElementEndpoints` for a `BindingStrategy` per endpoint. The rules in the simple path are: fewer than two points means no change; neither endpoint dragged means no change; both endpoints dragged means break both bindings; binding disabled means break the dragged end; an elbow arrow delegates to `bindingStrategyForElbowArrowEndpointDragging`. Otherwise the strategy compares the hovered element with the existing binding and returns `inside`, `orbit`, `null` (break) or `undefined` (keep). When both endpoints would bind to the same element, the second becomes an `inside` binding so the arrow can cross the shape. A `COMPLEX_BINDINGS` feature flag switches to a strategy driven by `appState.bindMode`; both paths live in `packages/element/src/binding.ts`.
3. **Applying.** `bindBindingElement` computes the fixed point — `calculateFixedPointForElbowArrowBinding` for elbow arrows (which also considers midpoint snapping and the shape's outline), `calculateFixedPointForNonElbowArrowBinding` otherwise — then `applyBinding` writes `startBinding`/`endBinding` on the arrow and appends `{ id, type: "arrow" }` to the target's `boundElements`. `unbindBindingElement` removes the record on the target unless the opposite end is bound to the same element.
4. **Focus points.** For two-point non-elbow arrows, the point inside the shape that the arrow aims at is the *focus point*. `packages/element/src/arrows/focus.ts` decides when it is visible (`isFocusPointVisible`), and handles dragging, pointer down/up and hover on it. Dragging a focus point re-binds with an explicit `focusPoint` override.
5. **Following the target.** `updateBoundElements(changedElement, scene, options)` is the reaction to a move, resize or rotate. It visits the changed element's bound elements, and for each arrow calls `updateBoundPoint`, which intersects the focus-point line with the target outline (via `intersectElementWithLineSegment`), applies the binding gap, and short-circuits to the focus point when the arrow would be too short (`BASE_ARROW_MIN_LENGTH`) or would invert. `reanchorBindingsToOutline` is the resize variant: it recomputes each affected `fixedPoint` so the anchor stays where the user put it relative to the shape.
6. **Repair.** `fixBindingsAfterDeletion` unbinds both directions when elements are deleted. `fixDuplicatedBindingsAfterDuplication` rewires bindings on copies. During delta application, `BoundElement.unbindAffected` / `rebindAffected` and `BindableElement.unbindAffected` from `packages/element/src/binding.ts` rebuild `boundElements`, `containerId` and both bindings — `packages/element/src/delta.ts` drives them through the property list in `bindingProperties`.

### Point editing

`LinearElementEditor` (`packages/element/src/linearElementEditor.ts`) is a class of static methods plus a small instance holding the current editing state (`selectedPointsIndices`, `isDragging`, `segmentMidpoint`, `hoveredFocusPointBinding`, `elbowed`). Notable operations:

- `movePoints(element, scene, pointUpdates, otherUpdates?, options?)` — the workhorse. Moving point 0 keeps the `[0, 0]` invariant by shifting every other point and the element's `x`/`y` in the opposite direction. Polygon lines move first and last point together.
- `addMidpoint` / `shouldAddMidpoint` / `deletePoints` / `addPoints` — midpoint insertion is disabled for elbow arrows.
- `getPointAtPathParameter` and `getPointAtIndexGlobalCoordinates` — path-parameter and index lookups used by labels and rendering.
- `moveFixedSegment` / `deleteFixedSegment` — elbow-arrow segment editing.
- `handlePointerDown`, `handlePointDragging`, `handlePointerUp`, `handlePointerMoveInEditMode`, `handleBoundTextDragging` — the interactive surface the editor's pointer handlers call.

### Elbow arrows

Elbow arrows are routed inside `mutateElement`: any update that touches `points` or `fixedSegments` is replaced by `updateElbowArrowPoints` with `angle: 0`. The routing pass:

1. `getElbowArrowData` resolves both endpoints to global points (using the binding's fixed point when bound), determines a `Heading` (up/right/down/left) for each end from the shape it attaches to, computes *dongle positions* — a short stub perpendicular to the attachment side, produced by `getDonglePosition` — and builds dynamic AABBs for the obstacles plus the hovered elements.
2. `routeElbowArrow` builds a grid (`calculateGrid`) whose rows and columns are the interesting x and y coordinates: the two endpoints' lines, every obstacle AABB edge and the common bounding box. It then runs `astar` from the start dongle to the end dongle. The heuristic penalizes direction changes with a bend multiplier, and segments are not allowed to double back over the previous one. `estimateSegmentCount` is used to reason about how many bends a route needs.
3. The resulting path becomes `points`. `normalizeArrowElementUpdate` then recenters the element and converts the path back to local coordinates.
4. `fixedSegments` are user-pinned segments. `handleSegmentRenormalization`, `handleSegmentRelease`, `handleSegmentMove` and `handleEndpointDrag` in `packages/element/src/elbowArrow.ts` keep them consistent; `startIsSpecial` / `endIsSpecial` mark that the second (or second-to-last) point should be used as the true segment start, which lets a bound elbow arrow on a horizontal side move to a vertical side without losing data. `validateElbowPoints` asserts the invariants in dev: every segment horizontal or vertical, and the first and last segments never fixed.

### Labels

Text bound to an arrow is an `ExcalidrawTextElement` with `containerId` pointing at the arrow and `labelPosition` giving its normalized position along the path, so inserting midpoints does not move the label. `getBoundTextMaxWidth` in `packages/element/src/textElement.ts` derives the allowed label width from the arrow's width and font size. The editor's hover affordance and creation flow are `packages/excalidraw/components/App.arrowText.ts`; the geometry for text attached to a *free* arrow tip is `packages/element/src/arrowEndpointText.ts` (`getUnboundArrowEndpointAtPoint`, `getTextBindingForArrowEndpoint`).

## Integration points

- The editor's linear-element tool calls `LinearElementEditor` statics and `bindOrUnbindBindingElement`; see [Tools](packages--excalidraw--tools).
- `mutateElement` re-routes elbow arrows, so no caller can bypass routing.
- `packages/excalidraw/renderer/staticSvgScene.ts` and the canvas renderer read `getArrowheadPoints` from `packages/element/src/bounds.ts` for arrowhead geometry.
- Collaboration and undo rely on `boundElements` staying consistent; that repair is `packages/element/src/delta.ts` calling into `binding.ts`.
- `packages/excalidraw/components/App.arrowText.ts` consumes `arrowEndpointText.ts` for text-on-arrow-tip.

## Entry points for modification

- Binding decisions: `getBindingStrategyForDraggingBindingElementEndpoints` and `bindOrUnbindBindingElement` in `packages/element/src/binding.ts`; the tests to extend are `packages/element/tests/binding.test.tsx`.
- Outline anchoring and focus point behaviour: `updateBoundPoint`, `reanchorBindingsToOutline`, `packages/element/src/arrows/focus.ts`.
- Elbow routing: `routeElbowArrow`, `calculateGrid`, `astar` in `packages/element/src/elbowArrow.ts`; `packages/element/tests/elbowArrow.test.tsx` has routing fixtures.
- Point editing UX: `packages/element/src/linearElementEditor.ts`; run `packages/element/tests/linearElementEditor.test.tsx`.
- Arrowhead shapes: the `Arrowhead` union in `packages/element/src/types.ts` plus `getArrowheadPoints` in `packages/element/src/bounds.ts`.

## Key source files

| File | Why it matters |
| --- | --- |
| `packages/element/src/binding.ts` | Full binding lifecycle, focus points, repair helpers |
| `packages/element/src/elbowArrow.ts` | Elbow routing (grid + A*), fixed segments, normalization |
| `packages/element/src/linearElementEditor.ts` | Point handles, midpoints, editing mode |
| `packages/element/src/collision.ts` | `getHoveredElementForBinding` and the binding-candidate walk |
| `packages/element/src/arrows/focus.ts` | Focus point visibility and interaction |
| `packages/element/src/arrowEndpointText.ts` | Text anchored to a free arrow endpoint |
| `packages/element/src/textElement.ts` | Arrow label width and position |
| `packages/element/src/zindex.ts` | `moveArrowAboveBindable` keeps arrows above the shapes they cross |

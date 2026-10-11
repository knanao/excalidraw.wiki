# Transforms and hit testing

Active contributors: Márk, David, Marcel

Resizing, rotating and flipping live in three files that work together: `transformHandles.ts` decides where the handles are, `resizeTest.ts` decides which handle the pointer grabbed, and `resizeElements.ts` applies the geometry. Hit testing is separate and simpler to describe: `collision.ts` answers "is this point on this element", `distance.ts` answers "how far is this point from this outline", and `bounds.ts` supplies the boxes both of them start from. The same modules also cover image cropping and the freedraw-to-shape recognizer.

## Purpose

- Produce the transform handles for the current selection, per pointer type and per editor form factor.
- Convert a pointer position plus a grabbed handle into new geometry, including rotation, aspect-ratio locking, resizing from center, flips across the opposite edge, and re-layout of bound text and bound arrows.
- Answer pointer queries: which element is under the cursor, is a point inside a shape or on its outline, how far is a point from an element, which elements intersect a box.
- Crop images, and recognise a hand-drawn shape from a freedraw stroke.

## Directory layout

```
packages/element/src/
├── transformHandles.ts  # handle geometry, omit-sides rules, per-pointer sizes
├── resizeTest.ts        # which handle (if any) the pointer is over
├── resizeElements.ts    # transformElements: rotation + single/multi resize
├── bounds.ts            # ElementBounds, absolute coords, common bounds, arrowheads
├── collision.ts         # hitElementItself, binding candidates, outline intersection
├── distance.ts          # distanceToElement per element type
├── cropElement.ts       # image crop geometry and flip handling
├── convertToShape.ts    # moment-based freedraw shape recognition
├── bucketFill.ts        # planar arrangement -> fill polygon
├── shape.ts             # ShapeCache + rough.js drawables used by collision and render
└── ../tests/resize.test.tsx, collision.test.tsx, bounds.test.ts,
    cropElement.test.tsx, recognizeShape.test.ts
```

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| `TransformHandleType` | `packages/element/src/transformHandles.ts` | `n`/`s`/`e`/`w`/`ne`/`nw`/`se`/`sw` plus `rotation` |
| `getTransformHandles` | `packages/element/src/transformHandles.ts` | Handle rectangles for an element, honouring omitted sides |
| `resizeTest` | `packages/element/src/resizeTest.ts` | Returns the grabbed handle or `false` |
| `transformElements` | `packages/element/src/resizeElements.ts` | Dispatcher for rotate/resize on one or many elements |
| `resizeSingleElement` / `resizeMultipleElements` | `packages/element/src/resizeElements.ts` | The actual geometry, including flips and bound-content layout |
| `ElementBounds` | `packages/element/src/bounds.ts` | Cached per-element box with absolute coordinates |
| `hitElementItself` | `packages/element/src/collision.ts` | Precise hit test with a threshold and a small result cache |
| `distanceToElement` | `packages/element/src/distance.ts` | Euclidean distance to an outline, per type |
| `cropElement` | `packages/element/src/cropElement.ts` | Applies a crop drag to an image element |
| `recognizeShape` / `convertToShape` | `packages/element/src/convertToShape.ts` | Freedraw stroke to rectangle/diamond/ellipse/line/arrow |

## How it works

```mermaid
graph TD
    PD["pointer down"]
    RT["resizeTest -> handle type"]
    TE["transformElements"]
    ROT["rotateSingleElement / rotateMultipleElements"]
    RS["resizeSingleElement / resizeMultipleElements"]
    TXT["resizeSingleTextElement / handleBindTextResize"]
    UB["updateBoundElements (binding.ts)"]
    SC["Scene.mutateElement -> version bump"]

    PD --> RT
    RT --> TE
    TE --> ROT
    TE --> RS
    RS --> TXT
    ROT --> UB
    RS --> UB
    TXT --> SC
    UB --> SC
```

### Handles and the resize test

`getTransformHandlesFromCoords` in `packages/element/src/transformHandles.ts` builds a rectangle per handle by rotating a box around the element centre, and `getTransformHandles` wraps it with the rules for which handles to omit. Sides are omitted for multiple-element selections and for frames (a frame also has no rotation handle), and linear elements omit different corners depending on their slope. Handle size depends on pointer type: 8 px for mouse, 16 for pen, 28 for touch, with the rotation handle sitting `ROTATION_RESIZE_HANDLE_GAP` (16 px) above the top edge. `canResizeFromSides` disables side handles on phones.

`resizeTest` in `packages/element/src/resizeTest.ts` checks rotation first, then filters the side handles by `SIDE_RESIZING_THRESHOLD` from `@excalidraw/common`, with extra restrictions for images and linear elements, and returns `MaybeTransformHandleType` (`false` when nothing was grabbed).

### Resizing and rotating

`transformElements` in `packages/element/src/resizeElements.ts` is the dispatcher. For a single selected element it either rotates or resizes; for a multi-selection it rotates around the common centre or resizes the common bounding box. `resizeSingleElement` handles the interesting cases:

- Text elements delegate to `resizeSingleTextElement`, which recomputes the font size from the new width via `measureFontSizeFromWidth` and re-wraps.
- Negative `nextWidth` / `nextHeight` become a flip: the sign is preserved as a flip factor while constraints and font scaling use magnitudes.
- Minimum sizes are enforced: `getStickyNoteMinSize` for sticky notes, and `getApproxMinLineWidth` / `getApproxMinLineHeight` for containers with bound text.
- Bound text inside a container is re-laid out by `handleBindTextResize`, which grows the container when the wrapped text needs more height and repositions the label.
- Linear and freedraw elements rescale their points through `rescalePointsInElement`, which maps `points` onto the new width and height.
- Sticky notes consult `getStickyNoteResizeIntent` so a width-only gesture keeps `baseHeight`, a height gesture sets a new base, and proportional gestures also scale the font ceiling.

`resizeMultipleElements` snapshots each element's start state from `originalElementsMap`, computes a common bounding box (including arrow labels, whose stored coordinates can be stale), applies a per-element scale and translation, and handles `flipByX` / `flipByY`. Rotation is `rotateSingleElement` / `rotateMultipleElements`, which set `angle` (snapped to `SHIFT_LOCKING_ANGLE` steps when Shift is held, and forced to 0 for frames) and move bound text along. Both paths end by calling `updateBoundElements` from `packages/element/src/binding.ts` so arrows follow.

### Bounds and hit testing

`ElementBounds` in `packages/element/src/bounds.ts` caches an element's absolute coordinates and knows whether the element is line-like or rectangular. `getElementAbsoluteCoords`, `getElementBounds`, `getResizedElementAbsoluteCoords`, `getCommonBounds`, `getCommonBoundingBox`, `aabbForElement`, `elementsOverlappingBBox` and `getVisibleSceneBounds` all build on it. Arrowhead geometry (`getArrowheadPoints`, `getArrowheadSize`, `getArrowheadAngle`) lives here too.

`hitElementItself` in `packages/element/src/collision.ts` is the precise test. It first checks a rotated bounding box expanded by `threshold` (freedraw gets extra slack from `getFreedrawMaxStrokeRadius`), then runs the expensive shape test only if that passed. `shouldTestInside` decides whether the interior counts as a hit: arrows never do; shapes only when they have a visible background or bound text; lines and freedraw only when they form a closed loop; images always do. Results are memoized in module-level variables keyed by point, element version and threshold, with a documented asymmetry — a cached hit stays valid for larger thresholds, a cached miss only for smaller ones. Container-bound labels are excluded from the cache because their position can change without a version bump.

Around it sit `hitElementBoundingBox`, `hitElementBoundingBoxOnly`, `hitElementBoundText`, `isPointInElement`, `intersectElementWithLineSegment`, and the binding-candidate walk (`getHoveredElementForBinding`, `getAllHoveredElementAtPoint`) described in [Arrows and binding](packages--element--arrows-and-binding). `distanceToElement` in `packages/element/src/distance.ts` provides the smooth distance used by binding and snapping: it rotates the point into the element's frame and measures against the deconstructed outline (rectanguloid, diamond, ellipse, linear or freedraw), returning 0 for points inside an inked freedraw area.

### Image crop

`cropElement` in `packages/element/src/cropElement.ts` takes a transform handle plus the image's natural size, rotates the pointer into the element frame, and produces a new `crop` rectangle together with the new element width and height. `MINIMAL_CROP_SIZE` (10 px) clamps the result. `getUncroppedWidthAndHeight` converts between natural pixels and unscaled element units, `getUncroppedImageElement` returns the image as if uncropped, and `getFlipAdjustedCropPosition` keeps crops correct on flipped (`scale` of `-1`) images.

### Shape recognition

`convertToShape.ts` turns a freedraw stroke into a shape. `recognizeShape` first gates on apparent size (`RECOGNITION_MIN_SCREEN_SIZE`, 25 px, compared against scene size times zoom) so an accidental scribble is left alone, resamples the stroke to `RESAMPLE_N` (64) points, and extracts features: `gapRatio` (endpoint distance over path length), `elongation` of the principal axes, `majorSkew`, `hullFillRatio` (convex hull area over bounding-box area), `cornerTurnShare`, a kurtosis product, and `shaftDeviationRatio`. Classification is a nearest-prototype match: closed strokes are compared against rectangle (hull fill 1.0), diamond (0.5) and ellipse (π/4 ≈ 0.785), each with a tolerance per feature; open strokes become a `line` or, when the point distribution is lopsided enough, an `arrow`. Anything too far from every prototype stays `freedraw`. `convertToShape` then builds the real element, inheriting frame and group membership from the stroke it replaces, and `convertToShapeHandlePointerMoveFromPointerDown` drives the live preview during the gesture.

`bucketFill.ts` is the neighbouring geometry module: given a click point it builds a planar arrangement of the scene's segments, picks the smallest bounded face containing the click, splices any islands in as zero-width keyhole bridges so holes stay unpainted, and returns the polygon in scene coordinates for the app layer to convert into a `line` element.

## Integration points

- The editor's selection tool reads handles through `getTransformHandles` and `resizeTest`, then calls `transformElements` on pointer move; see [Tools](packages--excalidraw--tools).
- `packages/excalidraw/renderer/interactiveScene.ts` draws the handles and the selection box, and calls `renderSelectionElement` from `packages/element/src/renderElement.ts`.
- `ShapeCache` in `packages/element/src/shape.ts` caches the rough.js drawables that `hitElementItself` and the renderer both consume; `mutateElement` deletes the entry when width, height, `fileId` or `points` change.
- `packages/element/src/visualdebug.ts` can draw the hit volumes and outlines when a hit-test bug needs diagnosing.

## Entry points for modification

- Handle placement or omission rules: `packages/element/src/transformHandles.ts`; tests in `packages/element/tests/resize.test.tsx`.
- Resize geometry, flips, minimum sizes: `resizeSingleElement` / `resizeMultipleElements` in `packages/element/src/resizeElements.ts`.
- Hit-test precision or thresholds: `hitElementItself` and `shouldTestInside` in `packages/element/src/collision.ts`.
- Recognition thresholds: the constants block at the top of `packages/element/src/convertToShape.ts`, with fixtures in `packages/element/tests/recognizeShape.test.ts`.
- Crop behaviour: `packages/element/src/cropElement.ts`, tests in `packages/element/tests/cropElement.test.tsx`.

## Key source files

| File | Why it matters |
| --- | --- |
| `packages/element/src/resizeElements.ts` | All resize and rotate geometry, bound-content re-layout |
| `packages/element/src/transformHandles.ts` | Handle rectangles and omit-sides policy |
| `packages/element/src/resizeTest.ts` | Pointer-to-handle resolution |
| `packages/element/src/bounds.ts` | Absolute coordinates, common bounds, arrowhead geometry |
| `packages/element/src/collision.ts` | Hit tests and binding candidates |
| `packages/element/src/distance.ts` | Distance to outline per element type |
| `packages/element/src/cropElement.ts` | Image crop and flip handling |
| `packages/element/src/convertToShape.ts` | Freedraw shape recognition |
| `packages/element/src/bucketFill.ts` | Planar face extraction for the fill tool |

# Laser pointer

Active contributors: Márk, Mathias

`@excalidraw/laser-pointer` turns a stream of pointer positions into the closed outline of a variable-width stroke. Despite the name, the laser trail is only one of its uses — the eraser and lasso previews and the freedraw stroke outline run through it too. It has zero dependencies and is published on its own version line (1.3.1, outside the `0.18.0` lockstep of the internal packages).

## What it computes

The input is a sequence of `Point` triples — `[x, y, r]` — where the third slot is nominally pressure but is really a free channel: the laser, eraser, and lasso trails pass a `performance.now()` timestamp in it and read it back in their `sizeMapping` to fade the stroke over time (see `packages/excalidraw/laserTrails.ts`). The output of `getStrokeOutline()` is the polygon bounding the stroke: offset points computed along both sides of the path, plus rounded start and end caps. Turning that outline into an SVG path is the consumer's job — `getSvgPathFromStroke` from `@excalidraw/common`.

## The streaming API

`packages/laser-pointer/src/state.ts` holds the `LaserPointer` class:

- `addPoint(point)` ingests one point. Consecutive duplicates are dropped, each new point is smoothed toward the previous one by `1 - streamline`, and points buffer in a tail that flushes into the stable set once its run length exceeds `maxTailLength` (50 units). `close()`/`stabilizeTail()` flush the tail at stroke end.
- `getStrokeOutline(sizeOverride?)` computes the outline from stable plus tail points. Corners sharper than `cornerDetectionMaxAngle` (75°, with a speed-based variance) get an arc treatment on the inside of the turn; points whose computed size is zero are skipped, which is how fading tails shrink to nothing at their ends (one- and two-point strokes return nothing below size ~0.5); `keepHead` pins the head cap at full size instead of letting it fade.
- Options — `size`, `streamline` (default 0.45), `simplify` (0.1), `simplifyPhase` (`"input"`, `"output"`, or `"tail"`; tail throws "Not implemented yet"), `keepHead`, and `sizeMapping({ pressure, runningLength, currentIndex, totalLength })`, a width multiplier hook. The sizeMapping is where every consumer encodes its specific decay behavior.

`packages/laser-pointer/src/simplify.ts` is a recursive Douglas–Peucker implementation applied over the triples — to the raw input points when `simplifyPhase` is `"input"`, or to the finished outline when it is `"output"`. `packages/laser-pointer/src/math.ts` holds the small vector algebra for the `[x, y, r]` triples (`add`, `sub`, `smul`, `rot`, `angle`, `runLength`, `distancePointToSegment`, ...). `packages/laser-pointer/src/index.ts` exports the class and the `Point` type; nothing else is public.

## Consumers

Every trail in the editor subclasses or wraps `AnimatedTrail` (`packages/excalidraw/animatedTrail.ts`), which owns the `LaserPointer` instances, passes each pointer point in as `[x, y, performance.now()]`, and re-computes all outlines on every frame of an `AnimationController` loop — recomputation, not opacity, is what makes the trails fade — until they shrink to empty and are dropped:

- `LaserTrails` (`packages/excalidraw/laserTrails.ts`) — the laser tool; one trail per collaborator, with a sizeMapping that eases out over a 1000 ms decay time and a 50-point decay length
- `EraserTrail` (`packages/excalidraw/eraser/index.ts`) — 200 ms decay, `keepHead: true`
- `LassoTrail` (`packages/excalidraw/lasso/index.ts`) — effectively no time decay (`DECAY_TIME = Infinity`), with a marching-ants stroke animation
- `DrawShapeTrail` (`packages/excalidraw/drawShapeTrail.ts`) — the shape-drawing preview, sized from the current stroke-width key and zoom

Outside the editor, `packages/element/src/shape.ts` uses `LaserPointer` to outline constant-width freedraw strokes (pressure pinned to 1), alongside `perfect-freehand` for the variable-width ones (`shape.ts:1247-1268`).

## Why a separate package

It is pure, dependency-free geometry with a crisp contract, so it can be published and versioned on its own — `scripts/release.js` doesn't manage it with the lockstep packages. Both `@excalidraw/excalidraw` and `@excalidraw/utils` declare it as a runtime dependency (`packages/excalidraw/package.json`, `packages/utils/package.json`); current utils sources don't import it directly — the freedraw outline code that needs it lives in `packages/element/src/shape.ts`, which utils imports for its shape builders. For how the editor turns these outlines into the on-screen trails, see [interaction tools](packages--excalidraw--tools).

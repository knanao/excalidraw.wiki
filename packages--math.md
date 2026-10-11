# Math

Active contributors: Márk, Marcel, David

`@excalidraw/math` is the pure 2D geometry toolkit: points, vectors, segments, curves, ellipses, polygons, ranges, and the numeric helpers around them. It knows nothing about editors — no elements, no app state, no DOM — and its only dependency is `@excalidraw/common`, used for the `toBrandedType` helper in `packages/math/src/range.ts`.

## Purpose

Every geometric question in the codebase — does this pointer hit that shape, how far is the cursor from that arrow, what is the outline of this freedraw stroke — is answered here, so that `@excalidraw/element` and the editor don't each grow their own geometry. The functions are pure and operate on small tuple types, which makes them cheap to call per frame and straightforward to test in `packages/math/tests/`.

## Branded geometry types

`packages/math/src/types.ts` defines the vocabulary as branded tuples: `GlobalPoint` and `LocalPoint` (scene coordinates vs. element-local ones), `Radians` and `Degrees`, `Vector`, `LineSegment`, `Curve` (a cubic with four control points), `Polygon`, `Triangle`, `Rectangle`, `Ellipse` (center plus half-width/half-height), `InclusiveRange`, and `PolarCoords`. Because the brands differ, a scene point cannot be passed where a local point is expected without an explicit conversion — the compiler enforces the scene/local distinction that collision code otherwise gets wrong. Constructors (`pointFrom`, `vector`, `lineSegment`, `curve`, `polygon`, `ellipse`) are the sanctioned way to create branded values.

## Modules

- `packages/math/src/point.ts` — constructors, rotation, translation, distance, `pointsEqual`
- `packages/math/src/segment.ts` — `segmentsIntersectAt`, `pointOnLineSegment`, `distanceToLineSegment`, `lineSegmentIntersectionPoints`, `lineSegmentsDistance`
- `packages/math/src/line.ts` — infinite lines and `linesIntersectAt`
- `packages/math/src/curve.ts` — cubic Bézier helpers: `bezierEquation`, `curveIntersectLineSegment`, `curveClosestPoint`/`curvePointDistance`, arc length via 24-point Gauss–Legendre quadrature (the `LegendreGaussN24*` tables in `packages/math/src/constants.ts`), point-at-length, and Catmull-Rom → Bézier approximations
- `packages/math/src/ellipse.ts` — point inclusion, point distance, and line/segment intersection points
- `packages/math/src/polygon.ts` — point inclusion (even-odd and non-zero winding variants), signed area, `convexHull`, `simplifyConvexPolygon`
- `packages/math/src/triangle.ts`, `packages/math/src/rectangle.ts`, `packages/math/src/range.ts`, `packages/math/src/angle.ts` — triangle inclusion, rectangle intersections, inclusive ranges with overlap helpers, angle conversion and comparison
- `packages/math/src/vector.ts` — add, subtract, scale, dot, cross, normalize, normal
- `packages/math/src/pca.ts` — principal component analysis (below)
- `packages/math/src/utils.ts` — `clamp`, `round`, `average`, `isCloseTo` with `PRECISION = 10e-5`

## PCA and its consumer

`packages/math/src/pca.ts` computes the centroid of a point set and the eigendecomposition of its 2x2 covariance matrix: `principalAxes` returns the orthonormal major/minor axes with their variances, `orientPrincipalAxes` normalizes a shape's orientation, `elongation` measures how stretched the point cloud is, and `standardizedMoment`/`skewness`/`kurtosis` describe distribution shape. The consumer is the shape converter: `packages/element/src/convertToShape.ts` uses these to decide whether a hand-drawn stroke is a straight line, a rectangle, an ellipse, and so on — judging the point cloud's axes and moments rather than its raw coordinates (`packages/element/src/convertToShape.ts:341`).

## Integration points

- `@excalidraw/element` is the main consumer: hit-testing and bounds (`packages/element/src/collision.ts`, `packages/element/src/distance.ts`, `packages/element/src/bounds.ts`), resizing (`packages/element/src/resizeElements.ts`), arrow routing (`packages/element/src/elbowArrow.ts`, `packages/element/src/arrows/focus.ts`, `packages/element/src/heading.ts`), the linear element editor (`packages/element/src/linearElementEditor.ts`), shape conversion (`packages/element/src/convertToShape.ts`), flowchart layout
- The editor's charts (`packages/excalidraw/charts/`) build their geometry with `pointFrom` and `LocalPoint`
- `@excalidraw/common` itself imports the numeric helpers (`clamp`, `average`, `degreesToRadians`) and point constructors (`packages/common/src/points.ts`, `packages/common/src/colors.ts`, `packages/common/src/utils.ts`)
- Rendering code reaches the geometry through the element package's caches (`ShapeCache`, `packages/element/src/renderElement.ts`) — see [rendering](packages--excalidraw--rendering)

The package's position in the dependency graph, and the history of its extraction (Sep 2024), are in the [packages overview](packages).

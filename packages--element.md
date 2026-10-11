# Element package

Active contributors: Márk, David, Marcel

`@excalidraw/element` is the engine behind everything you can draw: the element data model, the factories that create elements, the mutation path that stamps versions, the geometry for resizing, binding, hit testing and z-order, and the render cache the editor draws from. It was extracted from `packages/excalidraw/` in March 2025 and is the largest package in the repo, with roughly 37k lines of source under `packages/element/src/` and 29 test files across `packages/element/tests/` and `packages/element/src/__tests__/`. The extraction is not finished: the package still imports editor types, and `@excalidraw/common` imports back from it.

## Purpose

The package answers a narrow set of questions for the editor:

- What is an element, and what does each type carry? (`packages/element/src/types.ts`)
- How is a new element built and how is an existing one changed without breaking undo or collaboration? (`packages/element/src/newElement.ts`, `packages/element/src/mutateElement.ts`)
- Where is an element on screen, and which element did the user click? (`packages/element/src/bounds.ts`, `packages/element/src/collision.ts`, `packages/element/src/distance.ts`)
- How do arrows stay attached to shapes when the shapes move? (`packages/element/src/binding.ts`, `packages/element/src/elbowArrow.ts`)
- What order do elements paint in, and how does that order survive multiplayer? (`packages/element/src/zindex.ts`, `packages/element/src/fractionalIndex.ts`)
- How does text measure, wrap and fit inside a container? (`packages/element/src/textMeasurements.ts`, `packages/element/src/textWrapping.ts`, `packages/element/src/textElement.ts`)
- Which mutations are undoable? (`packages/element/src/store.ts`, `packages/element/src/delta.ts`)

The editor supplies the input handling, the tools, the actions, the React shell and the font loading. This package supplies the semantics those layers act on. For how the pieces fit into the whole system, see [Architecture](overview--architecture); its own foundations are [Common](packages--common) and [Math](packages--math).

## Directory layout

```
packages/element/
├── package.json          # deps: common, math, fractional-indexing; version 0.18.0
├── README.md
├── src/
│   ├── index.ts          # barrel re-exporting every module below
│   ├── types.ts          # ExcalidrawElement union + base fields
│   ├── newElement.ts     # element factories, text dimension refresh
│   ├── mutateElement.ts  # mutateElement / newElementWith / bumpVersion
│   ├── Scene.ts          # element maps, lookups, selection cache
│   ├── store.ts          # Store, CaptureUpdateAction, StoreDelta, snapshots
│   ├── delta.ts          # Delta<T>, ElementsDelta, AppStateDelta
│   ├── binding.ts        # arrow <-> shape/text binding lifecycle
│   ├── elbowArrow.ts     # right-angle routing (A* over a grid)
│   ├── linearElementEditor.ts  # point handles, midpoints, editing mode
│   ├── arrowEndpointText.ts    # text anchored to an arrow tip
│   ├── arrows/           # focus.ts, helpers.ts
│   ├── transform.ts      # element skeletons -> real elements
│   ├── transformHandles.ts / resizeTest.ts / resizeElements.ts
│   ├── bounds.ts         # ElementBounds, absolute coords, common bounds
│   ├── collision.ts      # hit testing + binding candidates
│   ├── distance.ts       # point-to-outline distance per element type
│   ├── cropElement.ts    # image crop geometry
│   ├── convertToShape.ts # freedraw -> shape recognition
│   ├── bucketFill.ts     # planar face extraction for flood fill
│   ├── frame.ts / groups.ts / zindex.ts / fractionalIndex.ts
│   ├── textMeasurements.ts / textWrapping.ts / textElement.ts
│   ├── stickyNote.ts / listMarker.ts / heading.ts / flowchart.ts
│   ├── renderElement.ts / shape.ts   # render state + rough.js drawable cache
│   ├── embeddable.ts / image.ts / elementLink.ts
│   ├── align.ts / distribute.ts / positionElementsOnGrid.ts
│   └── utils.ts / typeChecks.ts / comparisons.ts / sizeHelpers.ts
├── tests/                # 26 vitest files (binding, elbowArrow, frame, ...)
└── src/__tests__/        # 3 more (transform, flowchart, stickyNote)
```

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| `ExcalidrawElement` | `packages/element/src/types.ts` | Tagged union of all element types over a shared immutable base |
| `newElement` and friends | `packages/element/src/newElement.ts` | Factories that fill defaults and compute text dimensions |
| `mutateElement` / `newElementWith` | `packages/element/src/mutateElement.ts` | The only sanctioned mutation paths; both bump `version` |
| `Scene` | `packages/element/src/Scene.ts` | Ordered element list plus id maps, frames and a selection cache |
| `Store` | `packages/element/src/store.ts` | Captures changes, stamps versions, emits durable/ephemeral increments |
| `StoreDelta` / `ElementsDelta` | `packages/element/src/store.ts`, `packages/element/src/delta.ts` | Serializable diffs shared by undo/redo and collaboration |
| `LinearElementEditor` | `packages/element/src/linearElementEditor.ts` | Static toolkit for editing line and arrow points |
| binding helpers | `packages/element/src/binding.ts` | Arrow endpoint to shape attachment, focus points, re-routing |
| `ShapeCache` / `renderElement` | `packages/element/src/shape.ts`, `packages/element/src/renderElement.ts` | Cached rough.js drawables and per-element render state |
| `syncMovedIndices` / `syncInvalidIndices` | `packages/element/src/fractionalIndex.ts` | Keeps array order and fractional `index` in sync |

## How it works

Elements never change in place from the caller's point of view; a mutation goes through `Scene.mutateElement`, which stamps a new version and notifies the render loop. The `Store` observes the resulting snapshot and emits a delta that `History` records and collaboration sends.

```mermaid
graph TD
    APP["App (packages/excalidraw/components/App.tsx)"]
    SCENE["Scene"]
    MUT["mutateElement / newElementWith"]
    BIND["binding.ts / elbowArrow.ts"]
    RENDER["renderElement.ts + ShapeCache"]
    STORE["Store"]
    DELTA["StoreDelta / ElementsDelta"]
    HIST["History (packages/excalidraw/history.ts)"]
    COLLAB["collab reconcileElements (excalidraw-app/collab/)"]

    APP -->|"mutateElement"| SCENE
    SCENE --> MUT
    MUT -->|"points / fixedSegments"| BIND
    MUT -->|"delete cached drawable"| RENDER
    APP -->|"commit(elements, appState)"| STORE
    STORE --> DELTA
    DELTA -->|"durable increment"| HIST
    DELTA -->|"element versions"| COLLAB
```

The extraction boundary shows up in the dependency graph. The package depends on `@excalidraw/common`, `@excalidraw/math` and `@excalidraw/fractional-indexing` (see `packages/element/package.json`), and the only package that depends on it is `@excalidraw/excalidraw`. But 35 files under `packages/element/src/` (including one test) import from `@excalidraw/excalidraw` — always type-only (`AppState`, `PointerDownState`, `StaticCanvasRenderConfig` and similar). `packages/eslintrc.base.json` enforces this with `no-restricted-imports` and `allowTypeImports: true`. The reverse edge exists too: `packages/common/src/constants.ts` and `packages/common/src/font-metadata.ts` import `ExcalidrawElement` and `FontFamilyValues` from `@excalidraw/element/types`, so the two packages are effectively one layer split in half. See [Packages](packages) for the full graph and timeline.

## What still lives in the editor package

- `App` (`packages/excalidraw/components/App.tsx`): pointer handling, tools, `updateScene`, the public imperative API. It owns the `Scene` and `Store` instances and calls `store.commit(...)` at the end of each update.
- The render pipeline (`packages/excalidraw/renderer/staticScene.ts`, `packages/excalidraw/renderer/interactiveScene.ts`, `packages/excalidraw/renderer/staticSvgScene.ts`): it calls this package's `renderElement`, `resolveElementRenderState` and `ShapeCache` but owns the canvases.
- `History` (`packages/excalidraw/history.ts`): `HistoryDelta extends StoreDelta`, adding undo/redo stack behaviour and history-entry dedup.
- Collaboration (`excalidraw-app/collab/`): reconciliation by `version` / `versionNonce` (`packages/excalidraw/data/reconcile.ts`), which reads `orderByFractionalIndex` and `syncInvalidIndices` from this package.
- Text editing UI (`packages/excalidraw/components/App.text.ts`, `packages/excalidraw/components/App.arrowText.ts`), font loading (`packages/excalidraw/fonts/`), and scene restore (`packages/excalidraw/data/restore.ts`).

## Sub-pages

- [Element model](packages--element--element-model) — the union, base fields, mutation and versioning
- [Store and Scene](packages--element--store-and-scene) — persistence, snapshots, deltas, lookups
- [Arrows and binding](packages--element--arrows-and-binding) — binding lifecycle and elbow routing
- [Transforms and hit testing](packages--element--transforms-and-hit-testing) — resize, rotate, crop, shape recognition
- [Frames and groups](packages--element--frames-and-groups) — containers, clipping, z-order, align
- [Text layout](packages--element--text-layout) — measurement, wrapping, bound text, sticky notes

## Integration points

- `Scene` and `Store` are constructed in `App`'s field initialisers (`packages/excalidraw/components/App.tsx`); `History` wraps the store's `onDurableIncrementEmitter`.
- Every action in `packages/excalidraw/actions/` reaches elements through `Scene.mutateElement` or the helpers exported here, and declares undo intent with `captureUpdate: CaptureUpdateAction.*`.
- `onIncrement` (public API) is `store.onStoreIncrementEmitter`, so host apps see exactly the increments the store produces.
- Exports and clipboard writes read `getNonDeletedElements`, `getCommonBounds` and `ShapeCache` from here.

## Entry points for modification

- Adding an element type: `packages/element/src/types.ts`, then a factory in `packages/element/src/newElement.ts`, a type check in `packages/element/src/typeChecks.ts`, and a branch in `packages/element/src/renderElement.ts` plus the editor's renderer.
- Changing versioning or undo capture: `packages/element/src/mutateElement.ts` and `packages/element/src/store.ts`.
- Changing binding behaviour: `packages/element/src/binding.ts` first, `packages/element/src/elbowArrow.ts` for elbow arrows, with tests in `packages/element/tests/binding.test.tsx` and `packages/element/tests/elbowArrow.test.tsx`.
- Changing text layout: `packages/element/src/textWrapping.ts` and `packages/element/src/textMeasurements.ts`; run `packages/element/tests/textWrapping.test.ts` and `packages/element/tests/textElement.test.ts`.

## Key source files

| File | Why it matters |
| --- | --- |
| `packages/element/src/types.ts` | Single source of truth for element shape and field docs |
| `packages/element/src/mutateElement.ts` | Version stamping and the immutable update helper |
| `packages/element/src/Scene.ts` | Lookup maps and the mutation entry point used by the app |
| `packages/element/src/store.ts` | Undo/collab capture semantics (`CaptureUpdateAction`) |
| `packages/element/src/delta.ts` | Element-level diffing, conflict resolution, post-processing |
| `packages/element/src/binding.ts` | 3.2k lines of binding logic; read before touching arrows |
| `packages/element/src/elbowArrow.ts` | Grid + A* routing for elbow arrows |
| `packages/element/src/index.ts` | Barrel export; shows the public surface |

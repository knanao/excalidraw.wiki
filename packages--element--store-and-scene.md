# Store and Scene

Active contributors: Márk, David, Marcel

`Scene` holds the elements and answers lookups; `Store` watches the scene, decides which changes are undoable, and emits them as deltas. Together they are the boundary between "the app changed some elements" and "undo, redo and collaboration need to know about it". Both live in this package, but the editor owns the instances: `App` constructs them and calls `store.commit(...)` after each update.

## Purpose

- `Scene` (`packages/element/src/Scene.ts`) is the in-memory element list plus the indexes derived from it: an id map including deleted elements, a map of non-deleted elements, the frame-like elements, and a small selection cache. It is the object every other module receives as `scene`.
- `Store` (`packages/element/src/store.ts`) records what changed since the last commit and emits `StoreIncrement` events. Durable increments carry a `StoreDelta` and feed the undo stack; ephemeral increments only notify subscribers.
- `packages/element/src/delta.ts` implements the diff machinery: a generic `Delta<T>` of `deleted`/`inserted` partials, an `AppStateDelta` for observed app state, and `ElementsDelta` for element maps, including the post-processing that keeps bindings and layout consistent after a diff is applied.

## Directory layout

```
packages/element/src/
├── Scene.ts     # Scene class, index validation, insertion helpers
├── store.ts     # Store, CaptureUpdateAction, StoreChange, StoreIncrement,
│                # StoreDelta, StoreSnapshot, getObservedAppState
├── delta.ts     # Delta<T>, AppStateDelta, ElementsDelta, conflict resolution
├── fractionalIndex.ts  # syncInvalidIndices / syncMovedIndices / validateFractionalIndices
├── selection.ts        # getSelectedElements (used by Scene's cache)
└── ../tests/delta.test.tsx, ../tests/selection.test.ts, ../tests/fractionalIndex.test.ts
```

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| `Scene` | `packages/element/src/Scene.ts` | Ordered elements, id maps, frames, selection cache, `mutateElement` |
| `CaptureUpdateAction` | `packages/element/src/store.ts` | `IMMEDIATELY` / `EVENTUALLY` / `NEVER` — undo capture intent |
| `Store` | `packages/element/src/store.ts` | Schedules actions, commits, emits increments |
| `StoreSnapshot` | `packages/element/src/store.ts` | Immutable-ish elements + observed app state with change flags |
| `StoreChange` | `packages/element/src/store.ts` | Changed elements record plus partial observed app state |
| `DurableIncrement` / `EphemeralIncrement` | `packages/element/src/store.ts` | What the emitters hand out |
| `StoreDelta` | `packages/element/src/store.ts` | `{ id, elements: ElementsDelta, appState: AppStateDelta }` |
| `ElementsDelta` | `packages/element/src/delta.ts` | added / removed / updated maps plus binding and layout repair |
| `Delta<T>` | `packages/element/src/delta.ts` | Generic deleted/inserted partial pair |
| `getObservedAppState` | `packages/element/src/store.ts` | The app-state subset the store watches |

## How it works

```mermaid
graph TD
    UP["App.updateScene (packages/excalidraw/components/App.tsx)"]
    SCN["Scene.replaceAllElements / mutateElement"]
    SCH["Store.scheduleAction"]
    CMT["Store.commit(elements, appState)"]
    SNAP["StoreSnapshot.maybeClone"]
    DEL["StoreDelta.calculate"]
    DUR["DurableIncrement"]
    EPH["EphemeralIncrement"]
    HIS["History (packages/excalidraw/history.ts)"]
    INC["onIncrement public API"]

    UP --> SCN
    UP --> SCH
    UP --> CMT
    SCN -->|"syncInvalidIndices / syncMovedIndices"| SCN
    CMT --> SNAP
    SNAP --> DEL
    DEL --> DUR
    SNAP --> EPH
    DUR --> HIS
    DUR --> INC
    EPH --> INC
```

### Scene

The `Scene` constructor optionally takes elements and immediately calls `replaceAllElements`, which is the single entry point for wholesale replacement. That method runs `validateIndicesThrottled` (a 1-in-60s dev/test check of the fractional-index invariant), calls `syncInvalidIndices` so array order and `index` agree, rebuilds `elementsMap`, and derives `nonDeletedElements`, `nonDeletedElementsMap`, `frames` and `nonDeletedFramesLikes`. It then calls `triggerUpdate`, which regenerates `sceneNonce` and invokes every registered callback. `sceneNonce` is not an element version; it is the renderer's cache-invalidation nonce.

`insertElementsAtIndex` is the incremental variant used when new elements appear mid-scene: it splices them in and calls `syncMovedIndices` with only the moved elements, so untouched elements keep their indices. `insertElement` is the same at the end of the array. `getElementsFromId` first tries the element map and then falls back to `getElementsInGroup`, which is why it can resolve both element ids and group ids.

`getSelectedElements` is a cached convenience over `packages/element/src/selection.ts`. The cache key is the `selectedElementIds` object identity plus a hash of the boolean options (`includeBoundTextElement`, `includeElementsInFrames`), and it is only populated when the caller does not pass a custom element list.

`Scene.mutateElement` is the mutation wrapper the editor uses: it calls `mutateElement` from `packages/element/src/mutateElement.ts`, and triggers an update only if the element is in the scene, the version actually changed, and `options.informMutation` is true.

### Store

The `Store` keeps two things: a set of scheduled *macro* actions and a queue of *micro* actions, plus the current `StoreSnapshot`.

- `scheduleAction(action)` adds to the macro set. `scheduleCapture()` is shorthand for `IMMEDIATELY`, and the editor calls it liberally.
- `scheduleMicroAction(...)` queues work that must run *before* the next commit — applying a history entry, or registering a change plus its already-computed delta so the store does not recompute it.
- `commit(elements, appState)` flushes micro actions, resolves the single macro action to run, processes it, and resets the macro set in a `finally`.

Macro-action precedence is `IMMEDIATELY` > `NEVER` > `EVENTUALLY` (the default when nothing was scheduled). `processAction` then:

| Action | Increment emitted | Snapshot |
| --- | --- | --- |
| `IMMEDIATELY` | durable (with `StoreDelta`) | advanced |
| `NEVER` | ephemeral | advanced |
| `EVENTUALLY` | ephemeral | not advanced |

`EVENTUALLY` also short-circuits entirely when nothing is subscribed, since its increment would be the only consumer of the clone. Because it does not advance the snapshot, `StoreSnapshot.maybeClone` sets `shouldCompareHashes` for it — otherwise every component update would report the same elements as changed again.

`StoreSnapshot.maybeClone` is where change detection happens. It compares the passed element map against the snapshot's by identity and hashes, compares the observed app-state subset, and returns `this` when nothing changed. `StoreDelta.calculate` then diffs the previous and next snapshots; `emitDurableIncrement` skips empty deltas, which is why a commit with no real change produces no history entry.

The emitters are the integration surface: `onDurableIncrementEmitter` is for `History`, and `onStoreIncrementEmitter` is what the public `onIncrement` API exposes (`packages/excalidraw/components/App.tsx` wires both).

### Deltas

`Delta<T>` holds a `deleted` and an `inserted` partial that describe the same property set from both sides, so a delta can be applied in either direction. `Delta.calculate` walks objects and arrays and records per-key differences; `ElementsDelta.calculate` uses it on element maps and sorts results into `added`, `removed` and `updated`. An element that disappears from the map is represented as a removal with an `isDeleted: true` patch rather than a hard delete.

`ElementsDelta.applyTo` is the heavy part. It applies the three maps into a fresh copy, then `resolveConflicts` repairs anything the patch set broke: `BoundElement.unbindAffected` / `rebindAffected` and `BindableElement.unbindAffected` keep `boundElements`, `containerId`, `startBinding` and `endBinding` consistent (the property list comes from `bindingProperties` in `packages/element/src/binding.ts`). `redrawElements` then re-wraps text bounding boxes and re-routes bound arrows, and `reorderElements` fixes fractional indices. The return value includes a `containsVisibleDifference` flag computed from the *applied* result rather than the patch, because layout can move elements the delta never named; `History` uses that flag to skip no-op entries on undo.

`StoreDelta` also carries `applyLatestChanges`, `squash`, `inverse`, `restore` and `load`. The last two exist so a delta can be serialized to a DTO and replayed — collaboration sends deltas in this form, and `HistoryDelta` in `packages/excalidraw/history.ts` extends `StoreDelta` with stack semantics while reusing the same application code.

## Integration points

- `App` creates `this.store = new Store(this)` and `this.history = new History(this.store)` (`packages/excalidraw/components/App.tsx`), and commits at the end of `updateScene` with `this.store.commit(elementsMap, this.state)`.
- Every action declares its undo intent through `captureUpdate`, for example `CaptureUpdateAction.IMMEDIATELY` in `packages/excalidraw/actions/actionZindex.tsx` and `CaptureUpdateAction.EVENTUALLY` in `packages/excalidraw/actions/actionAddToLibrary.ts`.
- Collaboration reconciles remote elements by version before they reach the scene; see [Scene data](packages--excalidraw--scene-data) and [History](packages--excalidraw--history).
- `getObservedAppState` deliberately watches only `name`, `editingGroupId`, `viewBackgroundColor`, `selectedElementIds`, `selectedGroupIds`, `croppingElementId`, `activeLockedId`, `lockedMultiSelections` and a reduced `selectedLinearElement`. Adding a field there changes what undo restores.

## Entry points for modification

- Undo semantics: `CaptureUpdateAction` and `processAction` in `packages/element/src/store.ts`; tests in `packages/excalidraw/tests/history.test.tsx` pin the behaviour.
- Diff correctness: `packages/element/src/delta.ts` (`resolveConflicts`, `redrawElements`, `postProcess`) with `packages/element/tests/delta.test.tsx`.
- Scene lookups or index handling: `packages/element/src/Scene.ts` and `packages/element/src/fractionalIndex.ts`.
- Watched app state: `getObservedAppState` in `packages/element/src/store.ts`.

## Key source files

| File | Why it matters |
| --- | --- |
| `packages/element/src/store.ts` | Capture semantics, snapshots, increments, `StoreDelta` |
| `packages/element/src/delta.ts` | Element diffing, conflict resolution, layout repair after a delta |
| `packages/element/src/Scene.ts` | Element maps, index sync, selection cache, mutation wrapper |
| `packages/element/src/fractionalIndex.ts` | Index validation and repair used by `Scene` and `delta.ts` |
| `packages/element/src/selection.ts` | Selection resolution behind `Scene.getSelectedElements` |
| `packages/excalidraw/history.ts` | `HistoryDelta extends StoreDelta`; the consumer to check when changing `StoreDelta` |
| `packages/excalidraw/data/reconcile.ts` | Version-based reconciliation that feeds new element maps in |

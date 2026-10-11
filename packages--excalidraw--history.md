# History and undo/redo

Active contributors: David, Márk, Marcel

Undo and redo are delta-based. Instead of snapshotting the whole scene, the editor records the difference between two `StoreSnapshot`s as a `StoreDelta`, pushes its inverse onto the undo stack, and replays deltas on undo. Deltas keep the memory cost proportional to what changed and let the editor rebase a delta against the latest elements when a remote collaborator has moved the scene on.

## Purpose

Make every undoable change a durable increment with a known inverse, and make the decision of whether a change is undoable explicit at the point of mutation. That decision is the `CaptureUpdateAction` value carried on every store commit. Keeping the inverse rather than the previous snapshot also means undo produces a forward change with new version numbers, which is what collaboration needs.

## Directory layout

```
packages/excalidraw/
├── history.ts                    HistoryDelta, HistoryChangedEvent, History
└── actions/actionHistory.tsx     createUndoAction, createRedoAction

packages/element/src/
├── store.ts                      Store, StoreSnapshot, StoreChange, StoreDelta, CaptureUpdateAction
└── delta.ts                      Delta<T>, ElementsDelta, AppStateDelta
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `History` | `packages/excalidraw/history.ts` | Owns the undo and redo stacks and performs undo/redo |
| `HistoryDelta` | `packages/excalidraw/history.ts` | `StoreDelta` subclass with history-aware `applyTo` |
| `HistoryChangedEvent` | `packages/excalidraw/history.ts` | Carries the empty/not-empty state of both stacks |
| `StoreDelta` | `packages/element/src/store.ts` | An elements delta plus an app-state delta |
| `StoreSnapshot` | `packages/element/src/store.ts` | Elements map plus observed app state, with change metadata |
| `StoreChange` | `packages/element/src/store.ts` | The changed elements and app-state slice between two snapshots |
| `CaptureUpdateAction` | `packages/element/src/store.ts` | `IMMEDIATELY`, `EVENTUALLY`, `NEVER` |
| `Delta<T>` | `packages/element/src/delta.ts` | `{ deleted, inserted }` partials of a value |
| `ElementsDelta` / `AppStateDelta` | `packages/element/src/delta.ts` | Per-element and app-state deltas |

## How it works

```mermaid
graph TD
    MUT["element/appState mutation"] --> SNAP["Store builds next StoreSnapshot"]
    SNAP --> INC["StoreDelta.calculate(prev, next) → StoreChange + DurableIncrement"]
    INC --> EMIT["store.onDurableIncrementEmitter"]
    EMIT --> REC["History.record(delta)"]
    REC --> INV["HistoryDelta.inverse(delta)"]
    INV --> UNDO["undoStack.push(inverse); redoStack cleared if elements changed"]
    REC --> EVT["onHistoryChangedEmitter.trigger(HistoryChangedEvent)"]

    U["undo"] --> POP["pop undoStack"]
    POP --> APPLY["historyDelta.applyTo(elements, appState, prevSnapshot)"]
    APPLY --> NEW["new snapshot, StoreChange, applyLatestChanges → rebase"]
    NEW --> MICRO["store.scheduleMicroAction(IMMEDIATELY)"]
    NEW --> PUSH["redoStack.push(inverse)"]
    POP --> LOOP["repeat while no visible change"]
```

### The delta model

`Delta<T>` holds two partials of the same object: `deleted` (the previous values of changed keys) and `inserted` (the new values). `Delta.calculate(prev, next)` walks the differing keys and fills both. `Delta.inverse()` swaps them, so undoing is applying the swapped delta.

`StoreDelta` pairs an `ElementsDelta` with an `AppStateDelta`. `StoreDelta.calculate(prevSnapshot, nextSnapshot)` builds it from the snapshot metadata, and `StoreDelta.inverse(delta)` is `StoreDelta.create(delta.elements.inverse(), delta.appState.inverse())`. `StoreDelta.applyTo(delta, elements, appState)` applies both halves without touching the stored snapshot.

### Capture semantics

`CaptureUpdateAction` in `packages/element/src/store.ts` has three values, and every mutation that goes through the store chooses one:

| Value | Meaning | Examples |
| --- | --- | --- |
| `IMMEDIATELY` | Undoable now; the change lands on the undo stack at the next commit | Moving or resizing an element and releasing, changing a color or stroke width, adding or deleting elements, pasting, wrapping in a frame. `Store.scheduleCapture()` is a shorthand for this |
| `EVENTUALLY` | Undoable later; not recorded on its own, captured with the next `IMMEDIATELY` | Mid-gesture updates that should not each become an undo entry, and an undo or redo requested while a gesture (`newElement`, `resizingElement`, `editingTextElement`, `selectionElement`, a draw-shape sketch) is still in progress — `actionHistory.tsx` returns `EVENTUALLY` so the history action is retried with the next immediate commit |
| `NEVER` | Never recorded | Remote collaboration updates, scene initialization and `restoreElements`, and the result of an undo or redo itself, so replaying history does not re-record |

The `Store` keeps a set of scheduled macro actions and a queue of micro actions; `scheduleMicroAction` lets history submit its own `StoreChange` and `StoreDelta` (used when an undo spans entries) before the next commit runs.

### Recording

`App.componentDidMount` wires the store's durable increments to history:

```ts
this.store.onDurableIncrementEmitter.on((increment) => {
  this.history.record(increment.delta);
});
```

`History.record(delta)` ignores empty deltas and deltas that are already `HistoryDelta` instances (so replaying history does not re-record). It pushes `HistoryDelta.inverse(delta)` onto the undo stack. It clears the redo stack only when the elements delta is non-empty — a local app-state change such as a click that clears the selection must not discard redo entries. It then triggers `HistoryChangedEvent`.

### Undo and redo

`History.undo` and `History.redo` call `perform` with the opposite stacks. `perform` pops an entry, applies it to the current elements and app state through `HistoryDelta.applyTo`, builds the next snapshot, and derives a `StoreChange` and a rebased delta with `HistoryDelta.applyLatestChanges(historyDelta, prevElements, nextElements)`. That rebase step is what keeps an old delta valid after other edits: `applyLatestChanges` folds the latest element values into the delta. If the rebased delta is not empty, it schedules a micro action with `CaptureUpdateAction.IMMEDIATELY` so collaboration receives the change, and continues with the remaining delta. The loop repeats while the applied delta produced no visible change, so a no-op entry does not stop the undo.

`HistoryDelta.applyTo` applies the elements delta with `excludedProperties: new Set(["version", "versionNonce"])`. Undo and redo therefore always produce a new version, which is what collaboration expects: an undo is a new user action, not a rewind to an older version.

### Stack state and the UI

`History` exposes `isUndoStackEmpty` and `isRedoStackEmpty` and an `onHistoryChangedEmitter`. `createUndoAction` and `createRedoAction` in `packages/excalidraw/actions/actionHistory.tsx` subscribe through `useEmitter` and disable their buttons when the matching stack is empty. `History.clear()` empties both stacks; the imperative API exposes it as `api.history.clear`, and `App.resetScene` calls it.

### Interaction with collaboration

Remote changes are applied with `CaptureUpdateAction.NEVER`, so they never enter a local undo stack. When a local undo runs, the rebased delta is scheduled for immediate capture and broadcast, and the new version numbers mark it as a fresh change. `HistoryDelta.applyLatestChanges` reconciles the replayed delta with whatever the remote peers have since changed. For the collaboration transport that consumes these increments, see [../../apps/excalidraw-app/collaboration.md](apps--excalidraw-app--collaboration).

## Integration points

- Every action that mutates the scene returns `captureUpdate` in its `ActionResult`; that value decides whether the change reaches history. See [actions-system.md](packages--excalidraw--actions-system).
- `props.onIncrement` receives `DurableIncrement` (recorded) and `EphemeralIncrement` (not recorded) events, so hosts can mirror history without reading the stacks.
- `api.history.clear` resets the stacks; `api.applyDeltas` applies deltas without going through the undo decision.
- Collaboration applies remote deltas with `NEVER`; see [../../apps/excalidraw-app/collaboration.md](apps--excalidraw-app--collaboration) and [../../apps/excalidraw-app/share-links.md](apps--excalidraw-app--share-links) for the app-side consumers.

## Entry points for modification

- Change what is undoable: the `CaptureUpdateAction` value at the mutation site, usually in `App.*.ts` or in an action's `ActionResult`.
- Change how deltas are computed: `StoreDelta.calculate` and `Delta.calculate` in `packages/element/src/`.
- Change undo/redo application: `HistoryDelta.applyTo` and `History.perform` in `packages/excalidraw/history.ts`.
- Change stack rules: `History.record` (the redo-clearing rule and the empty check).
- Change the undo/redo actions or their shortcuts: `packages/excalidraw/actions/actionHistory.tsx`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/history.ts` | `History`, `HistoryDelta`, `HistoryChangedEvent` |
| `packages/excalidraw/actions/actionHistory.tsx` | `createUndoAction`, `createRedoAction`, the gesture guard |
| `packages/element/src/store.ts` | `Store`, `StoreSnapshot`, `StoreChange`, `StoreDelta`, `CaptureUpdateAction`, increment emitters |
| `packages/element/src/delta.ts` | `Delta<T>`, `ElementsDelta`, `AppStateDelta`, `inverse`, `applyTo` |
| `packages/excalidraw/components/App.tsx` | Wires `onDurableIncrementEmitter` to `history.record`; owns the `History` instance |

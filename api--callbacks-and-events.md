# Callbacks and events

Active contributors: David, Márk, Ryan

Hosts observe the editor through two channels: callback props on `<Excalidraw />`, and subscriptions on the imperative handle. Both are fed by the same emitters inside `App`, so a prop and its `api.on*` counterpart deliver the same arguments. Everything here is declared in `packages/excalidraw/types.ts` and wired in `packages/excalidraw/components/App.tsx`.

## Two ways to subscribe

| Channel | Shape | Lifetime |
| --- | --- | --- |
| Prop | `onChange={...}`, `onPointerDown={...}` | Set per render; the memo comparator compares callbacks by identity, so wrap them in `useCallback` ([props.md](api--props#memoization-semantics)). |
| Imperative | `const unsub = api.onChange((elements, appState, files) => …)` | Returns an `UnsubscribeCallback`; survives re-renders, and is the only way to subscribe to `api.onEvent`. |

The `on*` subscriptions are declared alongside the other handle members (`packages/excalidraw/types.ts:1435-1467`). The changelog notes that most of them are expected to be superseded by `api.onEvent(name)` in future releases.

## onChange

```ts
onChange?(elements: readonly OrderedExcalidrawElement[], appState: AppState, files: BinaryFiles): void
```

`onChange` fires from `componentDidUpdate` (`packages/excalidraw/components/App.tsx:4467-4476`), after `store.commit()` has processed the update and after the elements have rendered. It is suppressed while the initial scene is still loading — otherwise a background tab would report an empty scene and hosts would overwrite persisted data with it.

The three arguments are the non-deleted ordered elements, the current `AppState`, and the file cache. A typical persistence pattern mirrors `excalidraw-app/App.tsx:715`: push elements to the collaboration layer, then save elements, app state and files together, unless saving is paused. Because it fires for every committed render, treat it as a hot path — it runs on each frame of a drag.

`api.onChange(callback)` subscribes to the same `onChangeEmitter` the prop is fired from (`packages/excalidraw/components/App.tsx:809`), and returns an unsubscribe function.

## onIncrement

```ts
onIncrement?(event: DurableIncrement | EphemeralIncrement): void
```

Increments describe changes at the store level rather than the scene level. `DurableIncrement` carries a `StoreChange` plus a `StoreDelta` and goes to the undo stack; `EphemeralIncrement` carries only the change and is never undoable (`packages/element/src/store.ts:454-495`). The prop is only subscribed if it is defined on the first render — adding it later has no effect (`packages/excalidraw/types.ts:859`).

Use it when you need to know *why* the scene changed, for example to forward an undo-stack operation, rather than the flat snapshot `onChange` gives you.

## Pointer and scroll callbacks

| Callback | Arguments | Notes |
| --- | --- | --- |
| `onPointerUpdate` | `{ pointer: { x, y, tool: "pointer" \| "laser" }, button: "up" \| "down", pointersMap: Gesture["pointers"] }` | Scene-coordinate pointer position. Published through `savePointer` on pointer move, down and up; pointer-move handling is batched and throttled to one call per animation frame (`withBatchedUpdatesThrottled`). Suppressed for a completely non-interactive editor unless the active tool stays user-driven via `interaction.enabled.tools`. |
| `onPointerDown` | `(activeTool, pointerDownState)` | Fires at the end of pointer-down handling, after hit-testing and after the active tool's own pointer-down has been dispatched. The imperative version (`api.onPointerDown`) also passes the `React.PointerEvent<HTMLElement>` as a third argument. |
| `onPointerUp` | `(activeTool, pointerDownState)` | The imperative version passes the native `PointerEvent`. |
| `onScrollChange` | `(scrollX, scrollY, zoom)` | Fires when any of the three viewport values changed since the previous commit (`packages/excalidraw/components/App.tsx:4316-4330`). |

`onPointerUpdate` and the pan sessions deliberately stay quiet while a hand/pan drag is active — the teardown broadcasts once, when the viewport has settled — so collaborators are not fed a lagging viewport.

## Follow mode

`onUserFollow(payload: { userToFollow, action: "FOLLOW" | "UNFOLLOW" })` is an intent, not state. The editor never sets `userToFollow` itself: the host owns that prop and passes the value back, which is what draws the followed user's avatar highlight. Intents are emitted through both the prop and `api.onUserFollow` (`packages/excalidraw/components/App.tsx:4829`). Navigating — a user pan, zoom, or a `setViewport()` call — emits an `UNFOLLOW` intent, because the viewport is no longer the followed user's.

## onStateChange and the app-state hooks

`api.onStateChange` subscribes to individual `appState` keys without re-rendering anything (`packages/excalidraw/components/AppStateObserver.ts`):

```ts
const unsub = api.onStateChange("zoom", (zoomValue) => { /* … */ });
api.onStateChange(["scrollX", "scrollY"], (appState) => { /* … */ });
api.onStateChange((appState) => appState.openSidebar, onSidebar, { once: true });
api.onStateChange({ predicate: (appState) => appState.zoom.value === 1 })
  .then((appState) => { /* resolves on the first match */ });
```

Each form also has a promise variant when the callback is omitted: the promise resolves with the selected value the first time the predicate matches, or immediately if it already does. Without `once`, the subscription persists until you call the returned unsubscribe function. Listeners are flushed once per commit, after the state has settled.

The React wrappers are exported from the package root (`packages/excalidraw/index.tsx:537`, `:556`):

```tsx
const zoom = useExcalidrawStateValue("zoom");                  // re-renders on change
const { zoom: z } = useExcalidrawStateValue(["scrollX", "zoom"]); // whole appState
const selected = useExcalidrawStateValue((s) => s.selectedElementIds);

useOnExcalidrawStateChange("viewModeEnabled", (enabled, appState) => { /* … */ });
```

Both work inside and outside the editor tree as long as `ExcalidrawAPIProvider` is an ancestor. For host apps `useExcalidrawStateValue` returns `undefined` until the handle exists, which is why the exported wrapper narrows its return type to `T | undefined`. `useOnExcalidrawStateChange` also calls the callback once on mount so you can initialize from it.

Note that `UIAppState` deliberately omits per-frame canvas concerns — `scrollX`, `scrollY`, `zoom`, `cursorButton`, `snapLines`, `suggestedBinding`, `frameToHighlight` and friends (`packages/excalidraw/types.ts:604`). Subscribe to those through `onStateChange` / `useExcalidrawStateValue` instead of expecting them in render-prop arguments.

## onEvent and editor lifecycle

`api.onEvent(name)` is a small typed event bus (`ExcalidrawImperativeAPIEventMap`, `packages/excalidraw/types.ts:1354`) with three lifecycle events:

| Event | Payload | Fires |
| --- | --- | --- |
| `editor:mount` | `{ excalidrawAPI, container }` | Editor root mounted. |
| `editor:initialize` | `ExcalidrawImperativeAPI` | Initial scene loaded. |
| `editor:unmount` | none | Before unmount; `onExcalidrawAPI(null)` and `onUnmount` fire at the same point, so the event is the imperative-facing equivalent. |

All three are declared `{ cardinality: "once", replay: "last" }` (`packages/excalidraw/components/App.tsx:478`), so a subscriber that arrives late still receives the last occurrence, and the callback-less form returns a promise:

```ts
api.onEvent("editor:mount", ({ container }) => { /* … */ });
api.onEvent("editor:initialize").then((readyApi) => {
  readyApi.setViewport({ target: readyApi.getSceneElements(), animation: false });
});
```

## onExport

`onExport` lets the host delay or instrument a file export:

```ts
onExport?(
  type: "json",                       // JSON, and JSON-embedded PNG, both report "json"
  data: { elements, appState, files },
  options: { signal: AbortSignal },   // aborted if the user cancels the file picker
): MaybePromise<void> | AsyncGenerator<OnExportProgress, void>
```

Returning an async generator shows a progress toast until it finishes; each `yield { type: "progress", message, progress }` updates it (`OnExportProgress`, `packages/excalidraw/types.ts:708`). `excalidraw-app/App.tsx:836` uses exactly that to wait for pending image loads, pulling from a `FileStatusStore` snapshot and yielding `Loading images (n/total)…` until nothing is pending. The `signal` should be honoured: return early, or throw `AbortError`.

## Content callbacks

| Callback | When it fires | Control |
| --- | --- | --- |
| `onPaste(data, event)` | A paste into the scene, before the native flow commits. | Return `false` (or a promise resolving to it) to cancel the paste entirely. |
| `onDuplicate(nextElements, prevElements, data)` | Any duplication: drag, keyboard, paste, library insert. | Return the elements to use (shallow-merged by id), omit a duplicate to veto it, or return `false` to cancel the whole duplication. |
| `onLinkOpen(element, event)` | A click on a link. | `event.preventDefault()` to handle the navigation yourself. |
| `onLibraryChange(libraryItems)` | Every library change, including clearing it. | May return a promise; used for persistence. |
| `onThemeChange(theme)` | Theme toggled from the default UI. | When supplied, the host owns the theme value. |

## What fires when

| Moment | Order |
| --- | --- |
| Scene still loading | Commits and increments still happen, but `onChange` is suppressed until `appState.isLoading` clears. |
| Committed update | `store.commit()` emits durable/ephemeral increments (→ `onIncrement`), then `onChange` and its subscriptions, then `onStateChange` listeners flush. |
| During a drag | `onPointerUpdate` per animation frame; `onChange` on each committed render, so a drag produces a stream of both. |
| Pointer down / up | The prop first, then the emitter subscribers — `onPointerDown(activeTool, pointerDownState)` followed by `api.onPointerDown` callbacks, which additionally receive the DOM event (`packages/excalidraw/components/App.tsx:7863-7868`, `:9668-9673`). |
| Viewport moved | `onScrollChange` on commit; `UNFOLLOW` intent if the host was following a collaborator. |
| Initialization | In `componentDidMount`: `editor:mount` is emitted, then `onMount`, then `onExcalidrawAPI` (`packages/excalidraw/components/App.tsx:3873-3875`). Once the scene finishes loading: `editor:initialize` and `onInitialize` in the same beat, before state-change listeners flush. |
| Unmount | `editor:unmount`, then `onUnmount`, then `onExcalidrawAPI(null)` (`packages/excalidraw/components/App.tsx:3900-3902`). |

## Related pages

- [props.md](api--props), [imperative-api.md](api--imperative-api), [utilities.md](api--utilities)
- [../packages/excalidraw/history.md](packages--excalidraw--history) — how increments become undo entries
- [../packages/excalidraw/state-management.md](packages--excalidraw--state-management) — `AppState` vs `UIAppState`, observer plumbing
- [../apps/excalidraw-app/collaboration.md](apps--excalidraw-app--collaboration) — `onChange` and `onPointerUpdate` in a real collaboration loop
- [../apps/excalidraw-app/data-persistence.md](apps--excalidraw-app--data-persistence)

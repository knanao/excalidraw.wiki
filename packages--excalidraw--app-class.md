# App class architecture

Active contributors: David, Márk, Ryan

`App` in `packages/excalidraw/components/App.tsx` is the editor core: a single React class component, roughly 11.4k lines, that owns the scene, the store, the canvases, and every pointer and keyboard interaction. The per-subsystem `App.*.ts` modules next to it are separate classes that `App` instantiates and drives, not TypeScript declaration-merged partials. This page covers what `App` owns, how the collaborators are wired, and where new interaction logic belongs.

## Purpose

Keep one long-lived object that can answer "what is the editor doing right now" without a global. `App` holds `AppState` as React state, delegates document mutations to the `Store` and `Scene` from `@excalidraw/element`, and exposes the host API as `ExcalidrawImperativeAPI`. Its size comes from the number of distinct interactions the whiteboard supports; the ongoing refactor moves cohesive groups of them into the `App.*.ts` classes described below.

## Directory layout

```
packages/excalidraw/components/
├── App.tsx                 the class: fields, constructor, lifecycle, render, pointer/keyboard handlers
├── App.arrowText.ts        AppArrowText
├── App.bucketFill.ts       AppBucketFill
├── App.clipboard.ts        AppClipboard
├── App.cursor.ts           AppCursor
├── App.drawshape.ts        AppDrawShape
├── App.duplicate.ts        AppDuplicate
├── App.flowchart.ts        AppFlowchart
├── App.modifiers.ts        AppModifiers
├── App.pan.ts              AppPan
├── App.selection.ts        AppSelection + selection state helpers
├── App.selectionTool.ts    AppSelectionTool
├── App.text.ts             AppText
├── App.textTool.ts         AppTextTool
├── App.toolDrag.ts         AppToolDrag
├── App.viewport.ts         AppViewport
├── App.wheel.ts            AppWheel
├── AppStateObserver.ts     subscription API used by App and the hooks
└── canvases/               StaticCanvas, NewElementCanvas, InteractiveCanvas
```

## Key abstractions

`App` owns the following core instances, most created in the constructor.

| Instance | Class / type | File | Role |
| --- | --- | --- | --- |
| `scene` | `Scene` (`@excalidraw/element`) | `packages/element/src/Scene.ts` | Element array, selection lookups, nonce |
| `store` | `Store` (`@excalidraw/element`) | `packages/element/src/store.ts` | Snapshots, deltas, durable/ephemeral increments |
| `history` | `History` | `packages/excalidraw/history.ts` | Undo/redo stacks of deltas |
| `actionManager` | `ActionManager` | `packages/excalidraw/actions/manager.tsx` | Registered actions, keyboard dispatch, panels |
| `renderer` | `Renderer` | `packages/excalidraw/scene/Renderer.ts` | Visible elements and renderable map |
| `fonts` | `Fonts` | `packages/excalidraw/fonts/Fonts.ts` | Scene font loading and `FontFace` registration |
| `library` | `Library` | `packages/excalidraw/data/library.ts` | Library items and persistence adapter |
| `canvas` | `HTMLCanvasElement` + `rc: RoughCanvas` | `roughjs/bin/rough` | Static canvas and its rough.js renderer |
| `interactiveCanvas` | `HTMLCanvasElement` | — | Overlay canvas, set via `handleInteractiveCanvasRef` |
| `api` | `ExcalidrawImperativeAPI` | `packages/excalidraw/types.ts` | Host-facing handle built by `createExcalidrawAPI()` |
| `appStateObserver` | `AppStateObserver` | `packages/excalidraw/components/AppStateObserver.ts` | `onStateChange` subscription API |
| `laserTrails`, `eraserTrail`, `lassoTrail`, `cursorHints` | trail helpers | `packages/excalidraw/laserTrails.ts`, `packages/excalidraw/eraser/`, `packages/excalidraw/lasso/`, `packages/excalidraw/components/CursorHint.tsx` | Overlay trails |

The interaction collaborators (`selection`, `selectionTool`, `viewport`, `wheel`, `pan`, `cursor`, `clipboard`, `text`, `textTool`, `drawShape`, `duplicate`, `flowchart`, `bucketFill`, `arrowText`, `toolDrag`, `modifiers`) are the `App.*.ts` classes below.

Each file exports one class with a single concern:

| File | Class | Covers |
| --- | --- | --- |
| `packages/excalidraw/components/App.selection.ts` | `AppSelection` | `select`/`add`/`remove`/`clear`, plus pure helpers `getSelectionStateForElements`, `getSelectionStateAddingElements`, `getSelectionStateRemovingElements`, and `selectGroupsForSelectedElements` |
| `packages/excalidraw/components/App.selectionTool.ts` | `AppSelectionTool` | What a pointer down selects, what a click does, alt-click cycling through overlapping elements, resize/rotate/crop handles |
| `packages/excalidraw/components/App.text.ts` | `AppText` | Every way into editing text, text viewport offsets, the auto-resize handle |
| `packages/excalidraw/components/App.textTool.ts` | `AppTextTool` | Text-tool click on an empty container (arms a bound label) and drag (creates free text) |
| `packages/excalidraw/components/App.drawshape.ts` | `AppDrawShape` | The shape gesture, recognition, and the upgrade-to-arrow path |
| `packages/excalidraw/components/App.pan.ts` | `AppPan` | Panning, including the pan-versus-right-click threshold |
| `packages/excalidraw/components/App.wheel.ts` | `AppWheel` | Wheel pans or zooms depending on modifiers and `appState.inputDevice` |
| `packages/excalidraw/components/App.viewport.ts` | `AppViewport` | Viewport transitions, scroll constraints, `RIGHT_SIDEBAR_WIDTH`, `getOffsets` |
| `packages/excalidraw/components/App.clipboard.ts` | `AppClipboard` | `pasteFromClipboard`, `insertClipboardContent` for every paste payload |
| `packages/excalidraw/components/App.duplicate.ts` | `AppDuplicate` | Duplication into the scene and alt-drag duplication |
| `packages/excalidraw/components/App.flowchart.ts` | `AppFlowchart` | Creating/navigating/committed flowchart states |
| `packages/excalidraw/components/App.cursor.ts` | `AppCursor` | Cursor data URLs and `set`/`reset`, set imperatively |
| `packages/excalidraw/components/App.bucketFill.ts` | `AppBucketFill` | Bucket-fill pointer interaction |
| `packages/excalidraw/components/App.arrowText.ts` | `AppArrowText` | Dragging an arrow's label along the arrow |
| `packages/excalidraw/components/App.modifiers.ts` | `AppModifiers` | Held modifier flags, synced from events |
| `packages/excalidraw/components/App.toolDrag.ts` | `AppToolDrag` | Tool drag-out preview and drop |

These classes are composed, not merged. `App` declares them as fields and constructs them with `this`:

```ts
public selection: AppSelection = new AppSelection(this);
public viewport: AppViewport = new AppViewport(this, { getContainer, ... });
```

There is no `interface App` declaration merging and no `Object.assign(App.prototype, ...)`. The `App.*.ts` naming reflects where the code was extracted from, not a runtime mixin.

## How it works

```mermaid
sequenceDiagram
    participant Host
    participant App
    participant Store
    participant History
    participant Scene
    participant Canvas
    Host->>App: render Excalidraw with initialData
    App->>App: constructor: Scene, Store, History, ActionManager, Renderer, Fonts, Library
    App->>App: componentDidMount
    App->>Store: onDurableIncrementEmitter.on(→ history.record)
    App->>Scene: scene.onUpdate(→ triggerRender)
    App->>App: updateDOMRect(initializeScene)
    App->>Scene: restoreElements(initialData) / store.snapshot
    App->>Canvas: render() → StaticCanvas, NewElementCanvas, InteractiveCanvas
    Host->>App: pointer / key event
    App->>App: delegate to App.*.ts collaborator
    App->>Store: mutate + commit
    Store->>History: durable increment → history.record(delta)
    Store->>Scene: new nonce
    Scene->>Canvas: triggerRender → static repaint
```

### Lifecycle

The constructor seeds `AppState` from `getDefaultAppState()` plus props (`theme`, `zenModeEnabled`, `gridModeEnabled`, `name`, viewport size) and constructs `scene`, `store`, `history`, `actionManager`, `renderer`, `fonts`, `library`, and the `App.*.ts` collaborators. `createExcalidrawAPI()` builds the imperative handle, including a `selection` object that is the `AppSelection` instance.

`componentDidMount` subscribes `this.store.onDurableIncrementEmitter` to `this.history.record`, wires `scene.onUpdate(this.triggerRender)`, adds DOM and window event listeners, installs a `ResizeObserver`, and calls `updateDOMRect(this.initializeScene)`. `initializeScene` resolves `props.initialData`, runs it through `restoreElements`/`restoreAppState`, loads scene fonts, and emits `editor:mount` / `editor:initialize` on the lifecycle event bus after `onMount` and `onExcalidrawAPI`.

`componentWillUnmount` flips `api.isDestroyed`, replaces every `get*`/`onStateChange`/`onEvent` member with a throwing stub, emits `editor:unmount`, calls `props.onUnmount`, and destroys the renderer and scene.

### Pointer flow

React pointer handlers on the interactive canvas (`onPointerDown`, `onPointerMove`, `onPointerUp`, `onDoubleClick`, `onContextMenu`) are the single entry point. `handleCanvasPointerDown` records `lastPointerDownEvent` and `pointerDownState`, then routes by `appState.activeTool.type` to the matching collaborator — `selectionTool`, `drawShape`, `textTool`, `pan`, `bucketFill`, or the lasso/eraser paths. Gesture state (`gesture.pointers`) lives on the module, and pointer moves update `appState.newElement`/`selectionElement`/`resizingElement` until a `finalize` commits the gesture.

## Integration points

- `App` is not exported directly; hosts reach it through `<Excalidraw />`, the imperative API, and the React contexts it provides (`useApp`, `useExcalidrawAppState`, `useExcalidrawActionManager`, `useExcalidrawAPI`).
- The `App` instance is passed to `ActionManager` and to every action's `perform(elements, appState, formData, app)`; actions call back into collaborators like `app.viewport.setViewport` or `app.selection`.
- Collaborators talk to the scene only through the `Store` and `Scene` from `@excalidraw/element`, never by mutating the element array directly.
- `AppStateObserver` is created by `App` and its `onStateChange` is exposed on the API; `useAppStateValue` builds on it.

## Entry points for modification

- New interaction of its own: add a collaborator class in a new `packages/excalidraw/components/App.*.ts`, instantiate it in the constructor, and route the relevant pointer/keyboard handler to it.
- Extend an existing interaction: the owning `App.*.ts` file. Selection lives in `App.selection.ts` / `App.selectionTool.ts`, text in `App.text.ts` / `App.textTool.ts`, viewport in `App.viewport.ts` / `App.wheel.ts` / `App.pan.ts`.
- Scene-level geometry, hit-testing, or element mutation: `@excalidraw/element`, not `App`.
- The imperative API surface: `createExcalidrawAPI()` and `ExcalidrawImperativeAPI` in `packages/excalidraw/types.ts`.
- Lifecycle and event listeners: `componentDidMount`, `addEventListeners`, `componentWillUnmount` in `App.tsx`.

The decomposition is active. Commit `e65eca99` ("refactor(editor): app.selection, and the rest of the selection tool out of App") moved the selection API, the selection tool, and `selectGroupsForSelectedElements` into `App.selection.ts` and `App.selectionTool.ts`. New work should follow that pattern: extract a cohesive concern into an `App.*.ts` collaborator rather than growing `App.tsx`. Repo conventions for such code — including the `Merge<Base, Overrides>` preference and the `ownerDocument`/`ownerWindow` rule — are in [../../how-to-contribute/patterns-and-conventions.md](how-to-contribute--patterns-and-conventions).

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/components/App.tsx` | `App` class: fields, constructor, lifecycle, `render`, pointer and keyboard handlers, `createExcalidrawAPI` |
| `packages/excalidraw/components/App.selection.ts` | `AppSelection`, selection state helpers, `selectGroupsForSelectedElements` |
| `packages/excalidraw/components/App.selectionTool.ts` | `AppSelectionTool`, transform handles |
| `packages/excalidraw/components/App.viewport.ts` | `AppViewport`, viewport transitions and locks |
| `packages/excalidraw/components/AppStateObserver.ts` | `AppStateObserver`, `OnStateChange` overloads |
| `packages/excalidraw/types.ts` | `AppProps`, `AppState`, `AppClassProperties`, `ExcalidrawImperativeAPI` |
| `packages/element/src/Scene.ts` | `Scene` |
| `packages/element/src/store.ts` | `Store`, `StoreDelta`, `StoreSnapshot`, `CaptureUpdateAction` |
| `packages/excalidraw/history.ts` | `History` |
| `packages/excalidraw/actions/manager.tsx` | `ActionManager` |

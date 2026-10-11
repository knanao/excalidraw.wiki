# Imperative API

Active contributors: David, Márk, Ryan

`ExcalidrawImperativeAPI` (`packages/excalidraw/types.ts:1360-1468`) is the object a host keeps to read and drive the editor programmatically. Most methods are re-exports of `App` internals, so their behavior matches what the editor's own UI does.

## Obtaining the handle

There is no `ref` API. The handle arrives through `onExcalidrawAPI` on mount (`packages/excalidraw/types.ts:872`):

```tsx
const [api, setApi] = useState<ExcalidrawImperativeAPI | null>(null);
return <Excalidraw onExcalidrawAPI={setApi} />;
```

`onExcalidrawAPI` fires during mount — after `onMount` in the mount sequence, and before state is initialized — and receives `null` on unmount (`packages/excalidraw/components/App.tsx:3873-3875`, `:3900-3902`). `onMount` fires once the editor root exists, and `onInitialize` once the initial scene has loaded. After unmount, `api.isDestroyed` is `true` and `get*` methods, `onStateChange` and `onEvent` throw in development (and `console.error` in production).

To read the handle from a component that is not a child of the editor, wrap both in `ExcalidrawAPIProvider` and call `useExcalidrawAPI()`:

```tsx
<ExcalidrawAPIProvider>
  <Excalidraw />
  <Toolbar /> {/* const api = useExcalidrawAPI(); */}
</ExcalidrawAPIProvider>
```

## Surface

| Group | Members |
| --- | --- |
| Scene reads | `getSceneElements`, `getSceneElementsIncludingDeleted`, `getSceneElementsMapIncludingDeleted`, `getAppState`, `getFiles`, `getName` |
| Scene writes | `updateScene`, `applyDeltas`, `mutateElement`, `addFiles`, `resetScene`, `history.clear`, `refresh` |
| Selection | `selection.select` / `add` / `remove` / `clear` |
| Viewport | `setViewport`, `getViewportOffsets` |
| Presentation | `setElementRenderOverrides`, `registerAction`, `setActiveTool`, `setCursor`, `resetCursor`, `setToast`, `toggleSidebar`, `updateFrameRendering`, `getEditorInterface` |
| Library | `updateLibrary` |
| Identity and subscriptions | `id`, `isDestroyed`, `onChange`, `onIncrement`, `onPointerDown`, `onPointerUp`, `onScrollChange`, `onUserFollow`, `onStateChange`, `onEvent` |

## Scene reads

```ts
const elements = api.getSceneElements();            // non-deleted, ordered
const all = api.getSceneElementsIncludingDeleted();
const map = api.getSceneElementsMapIncludingDeleted();
const appState = api.getAppState();
const files = api.getFiles();                       // may contain unreferenced files
```

`getFiles()` can include files that no element references any more, so diff against persisted elements before storing them. `getSceneElements()` is what export helpers expect.

## updateScene

```ts
api.updateScene({
  elements?: readonly ExcalidrawElement[] | null,
  appState?: Partial<AppState> | null,
  collaborators?: Map<SocketId, Collaborator>,
  captureUpdate?: CaptureUpdateActionType,
});
```

`elements` are expected to be normalized — pass imported data through `restoreElements()` first ([utilities.md](api--utilities)). `appState` is merged, and only observed keys participate in undo. `captureUpdate` decides how the change enters history (`packages/excalidraw/components/App.tsx:4939`):

| Value | Effect |
| --- | --- |
| `CaptureUpdateAction.IMMEDIATELY` | Immediately undoable. Use for most local updates. |
| `CaptureUpdateAction.EVENTUALLY` | Recorded together with the next undoable change (the default). Use for one step of an async multi-step process. |
| `CaptureUpdateAction.NEVER` | Never recorded. Use for remote updates and scene initialization. |

Collaborators and non-observed `appState` keys never reach the undo stack regardless of `captureUpdate`. See [../packages/excalidraw/history.md](packages--excalidraw--history) for how the store turns these into increments.

```ts
api.updateScene({
  elements: restoreElements(remoteElements, api.getSceneElements(), { repairBindings: true }),
  captureUpdate: CaptureUpdateAction.NEVER,
});
```

## applyDeltas

```ts
api.applyDeltas(deltas: StoreDelta[], options?: { excludedProperties?: Set<keyof ElementPartial> })
  : [SceneElementsMap, AppState, boolean];
```

Squashes the deltas, applies them to fresh copies of the element map and app state, and returns `[elements, appState, containsVisibleChange]` without committing anything. This is the low-level primitive collaboration and export reconciliation build on: a host applying remote changes computes the result, then feeds it into `updateScene`. For most integrations `updateScene` plus `reconcileElements` is enough.

## mutateElement

```ts
api.mutateElement(element, updates, informMutation = true)
```

Mutates one element by merging the updates and bumps its version (via the scene). Keep `informMutation` at its default so history and collaborators see the change; pass `false` for internal-only adjustments. For batch edits prefer `updateScene`, which commits once.

## resetScene and history

```ts
api.resetScene({ resetLoadingState?: boolean });
api.history.clear();
```

`resetScene` clears the scene and returns the editor to its empty state (optionally clearing the loading flag). `history.clear()` drops the undo/redo stacks.

## Selection

The selection sub-API (`packages/excalidraw/components/App.selection.ts:540`) takes elements or their ids — one or many — and follows the editor's own rules: an element is selected together with its group, a frame and its children are never selected at the same time, locked elements are skipped, missing and deleted ids are ignored, text editing and cropping end, and a lone selected element shows its link popup.

```ts
api.selection.select(ids);                     // replaces the selection
api.selection.add(elements, { includeLocked: true });
api.selection.remove(ids);
api.selection.clear();
```

| Option | Applies to | Meaning |
| --- | --- | --- |
| `deep` | `select`, `add` | Select the elements themselves rather than their groups, editing the group they share — as Ctrl/Cmd+click does. |
| `includeLocked` | `select`, `add` | Include locked elements, e.g. so a context menu can offer unlocking them. |
| `captureUpdate` | all four | Records the change for undo as `updateScene()` would; by default the change is recorded along with the next undoable change. |

Like `updateScene()`, the change applies on the next render: read it back through `onChange` or `getAppState()` after that, not synchronously. The sub-API also works in view mode, where the selection shows without transform handles.

## Viewport

```ts
api.setViewport({
  target: Bounds | SetViewportRect | ExcalidrawElement | readonly ExcalidrawElement[] | string,
  fit?: "scale-down" | "contain" | "none",
  lock?: { scroll?: boolean; zoom?: boolean; overscroll?: boolean | number },
  animation?: boolean | { duration?: number },
  offsets?: ViewportOffsets,
});
```

`target` accepts a scene-coordinate box, one or more elements, a viewport rect, or an element id / element-link URL. Element targets must already be on the canvas — for elements that are not, compute their bounds with `getCommonBounds()` and pass that. `setViewport(null)` cancels a pending transition and clears any lock. `getViewportOffsets(opts?)` returns the measured per-side insets the editor used, so custom UI can align to them.

```ts
api.setViewport({ target: api.getSceneElements(), fit: "scale-down", animation: { duration: 300 } });
```

`zoomToFitBounds()` is the helper behind the same math, returning the resulting scroll/zoom app state when you need it yourself ([utilities.md](api--utilities)).

## Transient render overrides

```ts
api.setElementRenderOverrides(map | null);
```

Atomically replaces a snapshot of visual-only overrides — for example opacity and label offsets — keyed by element id (`ElementRenderOverride`, `packages/excalidraw/types.ts:823`). Values are copied; omitted fields fall back to document values; `null` clears the snapshot. It repaints without document changes, history entries or `onChange` events, which makes it the right tool for animation previews, but exports and hit-testing still use document values. Frame opacity still multiplies child opacity, and bound labels inherit their container's offset unless targeted directly.

## Actions and tools

```ts
api.registerAction(action: Action);
api.setActiveTool({ type: "laser", locked: true }, { keepSelection: true });
api.toggleSidebar({ name: "default", tab: "library", force: true }); // returns toggled state
api.updateFrameRendering({ enabled: false });                        // use with viewModeEnabled
```

`registerAction` adds the action to the editor's `ActionManager` (`packages/excalidraw/actions/manager.tsx`). Once registered it takes part in keyboard-shortcut matching when it defines `keyTest`, and is subject to the same view-mode and non-interactive gating as built-in actions; the manager can also render it as a panel when the action provides a `PanelComponent`. Registration adds no UI by itself. `setActiveTool` refuses tools disabled via `UIOptions.tools`, tools not allowed by `interaction.enabled.tools` while the editor is non-interactive, and anything that does not match a host-controlled `activeTool` prop — each refusal logs a warning. See [../packages/excalidraw/actions-system.md](packages--excalidraw--actions-system).

## Library

```ts
await api.updateLibrary({
  libraryItems,            // LibraryItems | Promise | Blob | (current) => …
  merge?: boolean,          // merge into the current library instead of replacing
  prompt?: boolean,         // ask the user to confirm
  openLibraryMenu?: boolean,
  defaultStatus?: "unpublished" | "published",
});
```

Resolves with the resulting `LibraryItems`. `useHandleLibrary()` is the higher-level hook that loads, merges and persists the library ([utilities.md](api--utilities), [../packages/excalidraw/library.md](packages--excalidraw--library)).

## Presentation odds and ends

| Method | Purpose |
| --- | --- |
| `setToast({ message, closable?, duration? } \| null)` | Show or dismiss a toast; `duration: Infinity` keeps it open. |
| `setCursor(cursor)` / `resetCursor()` | Set or restore the canvas cursor. |
| `refresh()` | Recompute the canvas offsets after the editor moved for a reason other than page scroll or container resize. |
| `addFiles(data: BinaryFileData[])` | Add file data to the editor's file cache. |
| `getEditorInterface()` | Current `EditorInterface`: form factor, desktop UI mode, touch-screen and landscape flags, user agent info. |
| `getName()` | Current drawing name (the `name` prop or `appState.name`). |
| `id` | Unique id of this editor instance, useful when several are on one page. |

## Related pages

- [props.md](api--props), [callbacks-and-events.md](api--callbacks-and-events), [utilities.md](api--utilities)
- [../packages/excalidraw/app-class.md](packages--excalidraw--app-class) — the class most of these methods come from
- [../packages/excalidraw/scene-data.md](packages--excalidraw--scene-data), [../packages/excalidraw/history.md](packages--excalidraw--history)
- [../packages/excalidraw/snapping-viewport.md](packages--excalidraw--snapping-viewport)

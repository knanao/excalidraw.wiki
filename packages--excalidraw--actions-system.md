# Actions system

Active contributors: David, Márk, Ryan

An action is the editor's unit of user intent: a named object with a `perform` function, an optional keyboard test, an optional properties-panel component, and analytics metadata. The `ActionManager` registers them, dispatches them from the keyboard, renders their panels, and reports them to analytics. Toolbar buttons, the context menu, the command palette, and the host API all go through the same objects.

## Purpose

Centralize commands so one definition drives every surface. A single `actionToggleGridMode` decides the shortcut, the toolbar toggle, the panel rendering, and the analytics event. The `Action` interface is also the extension point hosts use to add their own commands.

## Directory layout

```
packages/excalidraw/actions/
├── types.ts                  Action, ActionResult, ActionFn, ActionName, PanelComponentProps, ActionSource
├── manager.tsx               ActionManager: register, dispatch, render panels, analytics
├── register.ts               the `actions` array and register()
├── shortcuts.ts              ShortcutName, shortcutMap, getShortcutFromShortcutName
├── index.ts                  re-exports the built-in actions
├── colorTargets.ts           resolveColorTarget, getColorTargetAppStateUpdates
├── actionHistory.tsx         createUndoAction, createRedoAction
├── actionClipboard.tsx       copy, cut, paste, copyAsPng, copyAsSvg, copyText
├── actionProperties.tsx      2.3k lines: stroke/fill/font/arrow/opacity property actions
├── actionZindex.tsx          bringForward, sendBackward, bringToFront, sendToBack
├── actionAlign.tsx           the six align actions
├── actionDistribute.tsx      distributeHorizontally, distributeVertically
├── actionCanvas.tsx          zoom, theme, clearCanvas, view background
├── actionExport.tsx          save/load scene and export options
├── actionToggle*.tsx         grid, zen, view, stats, snap modes, hints, shape switch
├── actionBoundText.tsx       bindText, unbindText, wrapTextInContainer
├── actionElementLock.ts      toggleElementLock, unlockAllElements
├── actionFrame.ts            frame selection actions
├── actionLinearEditor.tsx    toggleLinearEditor
├── actionCropEditor.tsx      cropEditor
├── actionElementLink.ts      copyElementLink
├── actionLink.tsx            hyperlink
├── actionMenu.tsx            actionShortcuts (the help dialog)
└── action*.test.tsx          unit tests for select actions
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `Action<TData>` | `packages/excalidraw/actions/types.ts` | The command object |
| `ActionResult` | `packages/excalidraw/actions/types.ts` | What `perform` returns, or `false` to prevent |
| `ActionFn<TData>` | `packages/excalidraw/actions/types.ts` | `(elements, appState, formData, app) => ActionResult \| Promise<ActionResult>` |
| `ActionManager` | `packages/excalidraw/actions/manager.tsx` | Registration, keyboard dispatch, panel rendering, analytics |
| `register` | `packages/excalidraw/actions/register.ts` | Appends an action to the module-level `actions` array |
| `actions` | `packages/excalidraw/actions/register.ts` | Every built-in action, accumulated at import time |
| `ActionSource` | `packages/excalidraw/actions/types.ts` | `"ui" \| "keyboard" \| "contextMenu" \| "api" \| "commandPalette"` |
| `PanelComponentProps` | `packages/excalidraw/actions/types.ts` | Props passed to an action's `PanelComponent` |
| `ShortcutName` / `shortcutMap` | `packages/excalidraw/actions/shortcuts.ts` | Shortcut labels rendered in the help dialog |
| `ActionName` | `packages/excalidraw/actions/types.ts` | The union of built-in action names |

### The `Action` interface

| Field | Type | Meaning |
| --- | --- | --- |
| `name` | `ActionName` | Identity; also the key in `ActionManager.actions` and the key checked against `UIOptions.canvasActions` |
| `label` | `string \| (elements, appState, app) => string` | Translation key or computed label |
| `keywords` | `string[]` | Extra search terms for the command palette |
| `icon` | `ReactNode \| (appState, elements) => ReactNode` | Toolbar icon |
| `PanelComponent` | `React.FC<PanelComponentProps>` | Properties-panel contribution |
| `perform` | `ActionFn` | The command body |
| `keyPriority` | `number` | Higher wins when several actions' `keyTest` match |
| `keyTest` | `(event, appState, elements, app) => boolean` | Keyboard match |
| `predicate` | `(elements, appState, appProps, app) => boolean` | Whether the action is currently enabled |
| `checked` | `(appState: UIAppState) => boolean` | Toggle state |
| `trackEvent` | `false \| { category, action?, predicate? }` | Analytics metadata |
| `viewMode` | `boolean` | Allow in view mode (default `false`) |
| `navigation` | `boolean` | Treat as canvas navigation, allowed in the non-interactive editor |

`perform` receives the elements including deleted ones, the read-only `AppState`, a `formData` value from a panel or the caller, and the `App` instance typed as `AppClassProperties`. It returns an `ActionResult`:

```ts
export type ActionResult =
  | {
      elements?: readonly ExcalidrawElement[] | null;
      appState?: Partial<AppState> | null;
      files?: BinaryFiles | null;
      captureUpdate: CaptureUpdateActionType;
      replaceFiles?: boolean;
    }
  | false;
```

Returning `false` prevents the action. `captureUpdate` is the history decision — `IMMEDIATELY`, `EVENTUALLY`, or `NEVER` — and is the field that connects actions to undo/redo; see [history.md](packages--excalidraw--history). Returning elements and `captureUpdate: IMMEDIATELY` is the common shape for an undoable mutation.

## How it works

```mermaid
graph TD
    MOD["action*.tsx calls register({...})"] --> ARR["actions array (register.ts)"]
    ARR --> REG["App constructor: actionManager.registerAll(actions)"]
    HIST["createUndoAction / createRedoAction(history)"] --> REG
    REG --> AM["ActionManager.actions"]

    KEY["keydown"] --> HK["ActionManager.handleKeyDown"]
    HK --> AM
    AM --> KT["sort by keyPriority, filter keyTest + UIOptions.canvasActions"]
    KT --> PERF["perform(elements, appState, value, app)"]

    UI["toolbar / context menu / command palette"] --> EX["ActionManager.executeAction(action, source, value)"]
    EX --> PERF
    PERF --> RES["ActionResult"]
    RES --> UPD["App.syncActionResult → store commit"]
    UPD --> HISTR["History.record(delta) on durable increment"]
    EX --> TRK["trackAction → trackEvent"]
    HK --> TRK
    PANEL["renderAction(name)"] --> PC["PanelComponent with updateData"]
    PC --> EX
```

### Registration

Each built-in module calls `register({ ... })` at import time, which appends to the `actions` array in `packages/excalidraw/actions/register.ts`. The `App` constructor registers them all plus the two history actions, which need the `History` instance and so are created with `createUndoAction(this.history)` / `createRedoAction(this.history)`:

```ts
this.actionManager.registerAll(actions);
this.actionManager.registerAction(createUndoAction(this.history));
this.actionManager.registerAction(createRedoAction(this.history));
```

### Execution

`ActionManager.executeAction(action, source, value)` reads the current elements and state, reports analytics, calls `action.perform`, and passes the result to the `updater` the `App` supplied (`syncActionResult`). It refuses to run a UI-sourced action when the editor is non-interactive, unless the action is a navigation action and navigation is enabled.

`handleKeyDown(event)` iterates `this.actions`, sorts by `keyPriority`, and keeps actions whose `keyTest` returns true and which `UIOptions.canvasActions` does not disable. It warns if more than one matches, applies the same interaction and view-mode gates, calls `preventDefault`/`stopPropagation`, tracks the event, and runs `perform`. A blocked viewport transition (`app.viewport.isLockedTransitionPending`) swallows navigation actions.

### Properties panels

`ActionManager.renderAction(name, data)` renders an action's `PanelComponent` when it exists and the action is not disabled by `UIOptions.canvasActions`. The panel receives `elements`, `appState` typed as `UIAppState`, `appProps`, `data`, `app`, `renderAction` for nested panels, and an `updateData(formState?)` callback that runs `perform` with that form data and reports the `"ui"` source. Panels read `UIAppState` on purpose: reading canvas-only props would render stale values, so they subscribe through `useAppStateValue` when needed. `ActionManager.isActionEnabled(action)` evaluates the action's `predicate`, which the toolbar uses to enable or disable a button.

### Analytics

`trackAction` in `packages/excalidraw/actions/manager.tsx` reads `action.trackEvent`. When it is an object, an optional `predicate(appState, elements, value)` decides whether to send, and the event carries the configured category, the action name, the source, and the form factor (mobile or desktop). `trackEvent` comes from `packages/excalidraw/analytics.ts`.

### Shortcuts

`packages/excalidraw/actions/shortcuts.ts` maps a `ShortcutName` to one or more shortcut strings built with `getShortcutKey`, and `getShortcutFromShortcutName(name, idx)` returns one for display. The mapping is presentational — the actual key handling is each action's `keyTest`. The help dialog renders this map.

## Integration points

- The toolbar, context menu, and command palette call `actionManager.executeAction`; the command palette uses a curated list of `actionManager.actions` entries plus search commands.
- Hosts register custom actions through `ExcalidrawImperativeAPI.registerAction(action)`, which calls `actionManager.registerAction`. Registered actions then participate in `handleKeyDown` matching (when they define a `keyTest`) and can be invoked through the manager; the built-in command palette list is fixed.
- Actions reach editor internals through the `app` argument (`app.viewport`, `app.selection`, `app.scene`, `app.store`), which is why the interface exposes `AppClassProperties`.
- The undo/redo contract is `ActionResult.captureUpdate`, consumed by the `Store`; see [history.md](packages--excalidraw--history).

## Entry points for modification

- Add a built-in action: create `packages/excalidraw/actions/action*.tsx`, call `register({ ... })`, and re-export it from `packages/excalidraw/actions/index.ts`.
- Add a properties-panel control: add or extend a `PanelComponent` in the owning action; `packages/excalidraw/actions/actionProperties.tsx` holds most of them.
- Change keyboard precedence: `keyPriority` and `keyTest` on the competing actions, or the sort in `ActionManager.handleKeyDown`.
- Change what disables an action: its `predicate`.
- Change the dispatch gates: `ActionManager.executeAction` and `handleKeyDown`.
- Add a shortcut label: `shortcutMap` in `packages/excalidraw/actions/shortcuts.ts`.

## Representative built-ins

| Group | Actions | File |
| --- | --- | --- |
| History | `undo`, `redo` | `packages/excalidraw/actions/actionHistory.tsx` |
| Clipboard | `copy`, `cut`, `paste`, `copyAsPng`, `copyAsSvg`, `copyText` | `packages/excalidraw/actions/actionClipboard.tsx` |
| Element properties | `changeStrokeColor`, `changeBackgroundColor`, `changeStrokeWidth`, `changeFillStyle`, `changeOpacity`, `changeFontFamily`, `changeTextAlign`, `changeArrowProperties` | `packages/excalidraw/actions/actionProperties.tsx` |
| Z-order | `bringForward`, `sendBackward`, `bringToFront`, `sendToBack` | `packages/excalidraw/actions/actionZindex.tsx` |
| Align / distribute | `alignTop`, `alignBottom`, `alignLeft`, `alignRight`, `alignVerticallyCentered`, `alignHorizontallyCentered`, `distributeHorizontally`, `distributeVertically` | `packages/excalidraw/actions/actionAlign.tsx`, `packages/excalidraw/actions/actionDistribute.tsx` |
| Grouping | `group`, `ungroup` | `packages/excalidraw/actions/actionGroup.tsx` |
| Selection | `selectAll`, `deleteSelectedElements`, `duplicateSelection`, `deselect` | `packages/excalidraw/actions/actionSelectAll.ts`, `packages/excalidraw/actions/actionDeleteSelected.tsx`, `packages/excalidraw/actions/actionDuplicateSelection.tsx`, `packages/excalidraw/actions/actionDeselect.ts` |
| Canvas and view | `zoomIn`, `zoomOut`, `resetZoom`, `zoomToFit`, `toggleTheme`, `clearCanvas`, `changeViewBackgroundColor` | `packages/excalidraw/actions/actionCanvas.tsx` |
| Toggles | `gridMode`, `zenMode`, `viewMode`, `objectsSnapMode`, `stats`, `showHints` | `packages/excalidraw/actions/actionToggle*.tsx` |
| Text and binding | `bindText`, `unbindText`, `wrapTextInContainer`, `autoResize`, `toggleLinearEditor`, `cropEditor` | `packages/excalidraw/actions/actionBoundText.tsx`, `packages/excalidraw/actions/actionTextAutoResize.ts`, `packages/excalidraw/actions/actionLinearEditor.tsx`, `packages/excalidraw/actions/actionCropEditor.tsx` |
| Frames | `wrapSelectionInFrame`, `selectAllElementsInFrame`, `removeAllElementsFromFrame` | `packages/excalidraw/actions/actionFrame.ts` |
| Export and file | `saveToActiveFile`, `saveFileToDisk`, `loadScene`, `changeExportBackground`, `changeExportScale`, `changeExportEmbedScene` | `packages/excalidraw/actions/actionExport.tsx` |
| Links | `hyperlink`, `copyElementLink`, `linkToElement` | `packages/excalidraw/actions/actionLink.tsx`, `packages/excalidraw/actions/actionElementLink.ts` |
| Locks | `toggleElementLock`, `unlockAllElements` | `packages/excalidraw/actions/actionElementLock.ts` |
| Menus | `toggleShortcuts` (help dialog), `commandPalette`, `searchMenu`, `toggleShapeSwitch`, `togglePolygon` | `packages/excalidraw/actions/actionMenu.tsx`, `packages/excalidraw/actions/actionToggleSearchMenu.ts`, `packages/excalidraw/actions/actionToggleShapeSwitch.tsx` |

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/actions/types.ts` | `Action`, `ActionResult`, `ActionFn`, `ActionName`, `PanelComponentProps`, `ActionSource` |
| `packages/excalidraw/actions/manager.tsx` | `ActionManager`, `trackAction` |
| `packages/excalidraw/actions/register.ts` | `actions`, `register` |
| `packages/excalidraw/actions/shortcuts.ts` | `ShortcutName`, `shortcutMap`, `getShortcutFromShortcutName` |
| `packages/excalidraw/actions/actionProperties.tsx` | Property actions and their panel components |
| `packages/excalidraw/actions/actionHistory.tsx` | `createUndoAction`, `createRedoAction` |
| `packages/excalidraw/actions/index.ts` | Built-in action re-exports |
| `packages/excalidraw/actions/colorTargets.ts` | Color target resolution shared by color actions |

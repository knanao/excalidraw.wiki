# State management

Active contributors: David, Márk, Marcel

The editor keeps three kinds of state apart: `AppState` as React state on `App`, the element array owned by the `Store` and `Scene` in `@excalidraw/element`, and editor-local jotai atoms for transient UI. Keeping them separate is what lets the canvas repaint without re-rendering the React UI, and lets a component subscribe to one field instead of the whole state.

## Purpose

`AppState` holds everything the editor knows that is not an element: the active tool, the selection, scroll and zoom, open menus, export options, and in-progress interaction transients. The element array is the document. Ephemeral UI flags that would otherwise churn `AppState` on every frame (held modifiers, the shape-switch popup, the language code) live in jotai atoms or plain instance fields. Hosts read state through subscriptions rather than by re-rendering on every change.

## Directory layout

```
packages/excalidraw/
├── types.ts                         AppState, UIAppState, StaticCanvasAppState, InteractiveCanvasAppState
├── appState.ts                      getDefaultAppState(), APP_STATE_STORAGE_CONF, storage cleaners
├── editor-jotai.ts                  isolated jotai API + module-level editorJotaiStore
├── hooks/useAppStateValue.ts        useAppStateValue, useOnAppStateChange
├── context/ui-appState.ts           UIAppStateContext, useUIAppState
├── context/tunnels.ts               tunnel-rat portals for host children
├── components/AppStateObserver.ts   selector/predicate subscriptions, flush, clear
├── components/LayerUI.tsx           provides UIAppStateContext, renders default UI
├── components/canvases/
│   ├── StaticCanvas.tsx             memoized; compares only StaticCanvasAppState props
│   └── InteractiveCanvas.tsx        memoized; compares only InteractiveCanvasAppState props
└── components/App.modifiers.ts      held modifier keys, kept out of AppState
```

The `Store`, `Scene`, and `StoreSnapshot`/`StoreDelta` types live in `packages/element/src/store.ts` and `packages/element/src/Scene.ts`; see [../element/index.md](packages--element).

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `AppState` | `packages/excalidraw/types.ts` | The full editor state; React state on `App` |
| `UIAppState` | `packages/excalidraw/types.ts` | `AppState` minus canvas-only keys (`scrollX`, `scrollY`, `zoom`, `cursorButton`, `snapLines`, `suggestedBinding`, …) |
| `StaticCanvasAppState` / `InteractiveCanvasAppState` | `packages/excalidraw/types.ts` | The narrow slices each canvas compares |
| `AppClassProperties` | `packages/excalidraw/types.ts` | The `App` surface shared with actions, panels, and collaborators |
| `editorJotaiStore` / `EditorJotaiProvider` | `packages/excalidraw/editor-jotai.ts` | Isolated jotai store for editor UI atoms |
| `AppStateObserver` | `packages/excalidraw/components/AppStateObserver.ts` | `onStateChange(selector, cb)`, `onStateChange(selector) → Promise`, predicate form, `flush`, `clear` |
| `useAppStateValue` | `packages/excalidraw/hooks/useAppStateValue.ts` | Subscribes a component to selected `AppState` props; re-renders only on change |
| `useExcalidrawStateValue` | `packages/excalidraw/index.tsx` | Public wrapper that allows `undefined` before the API is ready |
| `useOnAppStateChange` / `useOnExcalidrawStateChange` | `packages/excalidraw/hooks/useAppStateValue.ts`, `packages/excalidraw/index.tsx` | Callback subscription without re-render |
| `UIAppStateContext` | `packages/excalidraw/context/ui-appState.ts` | Context carrying the UI-relevant state to `LayerUI` children |
| `TunnelsContext` / `useInitializeTunnels` | `packages/excalidraw/context/tunnels.ts` | tunnel-rat portals so host children render in editor slots |
| `Store` / `Scene` | `packages/element/src/store.ts`, `packages/element/src/Scene.ts` | Document state, snapshots, deltas, nonce |

## How it works

```mermaid
graph TD
    subgraph React state
        AS["AppState (App.state)"]
        SET["setAppState / setState"]
        AS --> SET --> AS
    end

    subgraph Document
        ST["Store: snapshots, deltas, increments"]
        SC["Scene: element array, nonce"]
        ST <--> SC
    end

    subgraph Editor-local UI state
        JT["jotai atoms (editorJotaiStore)"]
        MOD["AppModifiers, cursor, trails (plain fields)"]
    end

    AS --> CTX["ExcalidrawAppStateContext, UIAppStateContext"]
    CTX --> LUI["LayerUI + default UI"]
    SC --> R["Renderer.getRenderableElements"]
    AS --> R
    R --> SCAN["StaticCanvas (memo)"]
    R --> NESCAN["NewElementCanvas"]
    R --> ICAN["InteractiveCanvas (memo)"]

    AS --> OBS["AppStateObserver.onStateChange"]
    OBS --> H1["useAppStateValue → re-render on change"]
    OBS --> H2["useOnAppStateChange → callback only"]
    AS --> API["ExcalidrawImperativeAPI.onStateChange"]
    JT --> LUI
```

### `AppState` and `UIAppState`

`AppState` is a flat interface in `packages/excalidraw/types.ts`. Defaults come from `getDefaultAppState()` in `packages/excalidraw/appState.ts`, and `APP_STATE_STORAGE_CONF` in the same file decides, per key, whether the value is kept in browser storage, exported to a file, or sent to the server. `cleanAppStateForExport`, `clearAppStateForLocalStorage`, and `clearAppStateForDatabase` read that config.

`UIAppState` is `AppState` with the canvas-only keys removed so their per-frame updates do not re-render UI components. If a component needs `zoom` or `scrollX`, it subscribes with `useExcalidrawStateValue` instead of reading `UIAppState`. `LayerUI` provides the state through `UIAppStateContext`, which is how the default UI and host children read it.

### Elements, `Store`, and `Scene`

The element array is not React state. `App` creates a `Store` (`new Store(this)`) and a `Scene`; mutations go through the store, which computes a new snapshot and emits a durable or ephemeral increment. Durable increments are recorded for undo (see [history.md](packages--excalidraw--history)); ephemeral ones update the scene and trigger a repaint. The `Scene` carries a nonce that the renderer folds into its `canvasNonce`, so a repaint is driven by scene identity rather than by a React state write. Cross-link the element package for the model itself: [../element/index.md](packages--element).

### Jotai isolation

`packages/excalidraw/editor-jotai.ts` calls `createIsolation()` from `jotai-scope`, re-exports `atom`, `useAtom`, `useSetAtom`, `useAtomValue`, and `useStore` from the isolated API, and creates one module-level store, `editorJotaiStore`. `<Excalidraw />` wraps the editor tree in `<EditorJotaiProvider store={editorJotaiStore}>`. The isolation keeps editor atoms out of the host's own jotai atoms; the shared store means editors in one page share these atoms, which `context/tunnels.ts` notes is still to be made per-editor.

A lint rule enforces the boundary: importing from `"jotai"` directly is an error, with the message to use `"editor-jotai"` (or the app's `"app-jotai"`) instead. See `.eslintrc.json`.

### Subscriptions without re-render

`AppStateObserver` normalizes four subscription forms: a single key, an array of keys, a selector function, and a `{ predicate, callback, once }` object. `flush(prevState)` runs every listener whose predicate matches and calls its callback with the selected value. `App.onStateChange` is this observer's `onStateChange`, and it is exposed on the imperative API.

`useAppStateValue` in `packages/excalidraw/hooks/useAppStateValue.ts` subscribes on mount and bumps a local counter only when the selected value changes, so the component re-renders once per relevant change. It works inside and outside the editor tree as long as `ExcalidrawAPIContext.Provider` is an ancestor. The public `useExcalidrawStateValue` wraps it and widens the return type to allow `undefined` for the first render before the API exists. `useOnAppStateChange` takes the same selectors but only invokes a callback.

### Re-render avoidance in rendering

`App.render` computes the renderable elements through `Renderer.getRenderableElements`, then passes `this.state` to `StaticCanvas` and `InteractiveCanvas`. Both are `React.memo` components with comparators that look at only the props they use. `StaticCanvas` compares its own `getRelevantAppStateProps` projection (zoom, scroll, viewport size, theme, grid, frame rendering, …) and the render config; `InteractiveCanvas` compares its `InteractiveCanvasAppState` projection. A change to an unrelated `AppState` field therefore re-renders `App` but bails out of both canvases. When `window.EXCALIDRAW_THROTTLE_RENDER` is set, `renderStaticScene` runs through a `throttleRAF` wrapper so repaints collapse to one per frame; see [rendering.md](packages--excalidraw--rendering).

State that changes every frame is kept out of React entirely. Held modifiers live in `AppModifiers` (`packages/excalidraw/components/App.modifiers.ts`), the canvas cursor is set imperatively by `AppCursor`, and gesture state lives in module-level `gesture` in `packages/excalidraw/components/App.tsx`.

### Tunnels

Host `children` are not rendered where they are declared. `context/tunnels.ts` creates `tunnel()` portals with `tunnel-rat` (`MainMenuTunnel`, `FooterCenterTunnel`, `WelcomeScreenCenterTunnel`, `DefaultSidebarTriggerTunnel`, `TTDDialogTriggerTunnel`, and others) and `useInitializeTunnels` memoizes the set into `TunnelsContext`. A host child such as `<MainMenu>` or `<Footer>` renders into its named tunnel, so it appears in the correct editor slot regardless of where it sits in the host tree.

## Integration points

- Hosts read state with `useExcalidrawStateValue(prop | props[] | selector)` or subscribe with `useOnExcalidrawStateChange`, both of which use `api.onStateChange`.
- Hosts write state through `api.updateScene`, `api.applyDeltas`, `api.mutateElement`, `api.setViewport`, `api.selection`, and `api.setElementRenderOverrides`.
- The default UI reads `UIAppStateContext`; host UI that lives inside the editor tree can do the same, or use the hooks.
- `props.onChange` fires with `(elements, appState, files)` on durable changes; `props.onIncrement` fires with `DurableIncrement`/`EphemeralIncrement`.

## Entry points for modification

- Add an `AppState` field: `packages/excalidraw/types.ts`, a default in `getDefaultAppState()`, an entry in `APP_STATE_STORAGE_CONF`, and a branch in `restoreAppState` in `packages/excalidraw/data/restore.ts`.
- Decide what the UI sees: the `UIAppState` omit list in `packages/excalidraw/types.ts`.
- Add a canvas-relevant field: the `getRelevantAppStateProps` projection in `packages/excalidraw/components/canvases/StaticCanvas.tsx` or `packages/excalidraw/components/canvases/InteractiveCanvas.tsx`.
- Add transient UI state: a jotai atom in the owning module, read through `editor-jotai` exports.
- Add a subscription shape: `normalize` in `packages/excalidraw/components/AppStateObserver.ts`.
- Add a host child slot: a new `tunnel()` in `packages/excalidraw/context/tunnels.ts` and its render site in the editor.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/types.ts` | `AppState`, `UIAppState`, canvas app-state slices, `AppClassProperties` |
| `packages/excalidraw/appState.ts` | `getDefaultAppState`, `APP_STATE_STORAGE_CONF`, storage cleaners |
| `packages/excalidraw/editor-jotai.ts` | Isolated jotai API and `editorJotaiStore` |
| `packages/excalidraw/components/AppStateObserver.ts` | `AppStateObserver`, `OnStateChange` |
| `packages/excalidraw/hooks/useAppStateValue.ts` | `useAppStateValue`, `useOnAppStateChange` |
| `packages/excalidraw/index.tsx` | `useExcalidrawStateValue`, `useOnExcalidrawStateChange` |
| `packages/excalidraw/context/ui-appState.ts` | `UIAppStateContext` |
| `packages/excalidraw/context/tunnels.ts` | Tunnel definitions and `useInitializeTunnels` |
| `packages/excalidraw/components/canvases/StaticCanvas.tsx` | Memo comparison over the static slice |
| `packages/element/src/store.ts` | `Store`, `StoreSnapshot`, `StoreDelta` |
| `packages/element/src/Scene.ts` | `Scene`, nonce |

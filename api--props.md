# Props

Active contributors: David, Márk, Ryan

`ExcalidrawProps` is the whole public prop surface (`packages/excalidraw/types.ts:842-1094`), and every prop is optional. `packages/excalidraw/index.tsx:67` normalizes them into `AppProps` (adding required `UIOptions`, `imageOptions`, `aiEnabled` and the boolean defaults) before rendering the class-based editor.

## Scene and startup

| Prop | Type | Notes |
| --- | --- | --- |
| `initialData` | `ExcalidrawInitialDataState \| null \| Promise<…> \| (() => MaybePromise<…>)` | `elements`, `appState` (imported/partial shape) and `files` for the starting scene, plus `scrollToContent`. `libraryItems` may itself be a promise (`packages/excalidraw/types.ts:674`). Read once, at mount. |
| `initialState` | `{ viewport?: Omit<SetViewportOptions, "animation"> }` | Installs the initial viewport, and optionally a scroll/zoom lock, once the scene loads. Takes precedence over `initialData.scrollToContent`. |
| `onExcalidrawAPI` | `(api: ExcalidrawImperativeAPI \| null) => void` | Fires on mount, after `onMount` and before state is initialized, and again with `null` on unmount (`packages/excalidraw/components/App.tsx:3873-3875`). |
| `onMount` | `(payload: { excalidrawAPI, container }) => void` | Editor root mounted. |
| `onInitialize` | `(api: ExcalidrawImperativeAPI) => void` | Initial scene loaded; the first point where a viewport call is meaningful. |
| `onUnmount` | `() => void` | Fired before unmount. |
| `className` | `string` | Applied to the editor container. |
| `ownerDocument` | `Document` | The document that owns the mounted DOM; only set when it differs from the global `document` (parent-window hosts mounting into an iframe). Must stay stable for the editor's lifetime. |

```tsx
<Excalidraw
  initialData={async () => ({
    elements: await loadElements(),
    appState: { viewBackgroundColor: "#f8f9fa", currentItemStrokeColor: "#1971c2" },
    libraryItems: fetchLibraryItems(), // a promise is fine here
  })}
  onInitialize={(api) => api.setActiveTool({ type: "selection" })}
/>
```

## Presentation

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `theme` | `Theme` (`"light" \| "dark"`) | `light` | Host-controlled while set. The in-app toggle only appears when `UIOptions.canvasActions.toggleTheme` resolves to `true`, which `packages/excalidraw/index.tsx` does automatically when `toggleTheme` is `null` and either `theme` is omitted or `onThemeChange` is supplied. |
| `name` | `string` | `Untitled-<timestamp>` | Used as the export filename; while set the user cannot rename from inside the editor (`packages/excalidraw/components/App.tsx:830`). |
| `langCode` | `Language["code"]` | `defaultLang.code` (`en`) | UI language. `languages` lists the supported codes. |
| `showDeprecatedFonts` | `boolean` | falsy | When off, deprecated font families are filtered out of the font picker. |

## Mode and interaction toggles

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `viewModeEnabled` | `boolean` | falsy | View mode; takes precedence over `initialData.appState.viewModeEnabled` and cannot be toggled by the user. |
| `zenModeEnabled` | `boolean` | falsy | Hides the default UI except the canvas. Controlled the same way. |
| `gridModeEnabled` | `boolean` | falsy | Shows the grid. Controlled the same way. |
| `objectsSnapModeEnabled` | `boolean` | falsy | Snapping to object edges and centers. |
| `interaction` | `boolean \| InteractionConfig` | `true` | `false` makes the editor inert — no pointer, keyboard, wheel, touch, clipboard or drag-and-drop — while the scene still renders and stays drivable through the imperative API. `enabled` opts specific interactions back in: `navigation`, `links`, `embeds`, `interactiveContent`, `browserZoom`, `tools: { laser, custom }`. Implies view mode. |
| `ui` | `boolean \| UIConfig` | `true` | `false` skips Excalidraw's default UI — toolbar, default menus, footer controls, sidebars, canvas popups — while canvas content and host children keep rendering; `enabled: { zoom, scrollBackToContent }` restores single controls. Marked WIP in the type. |
| `activeTool` | `{ type: Exclude<ToolType, "image"> } \| { type: "custom"; customType: string }` | unset | Controlled active tool. While set, user- and API-driven switching is ignored (`setActiveTool` refuses with a warning) and the tool behaves as if locked without touching `appState.activeTool.locked`. |
| `detectScroll` | `boolean` | `true` | Listen for scroll on the nearest scrollable ancestor and recompute canvas offsets. Disable when you call `api.refresh()` yourself. |
| `handleKeyboardGlobally` | `boolean` | `false` | Bind keyboard handling to `document` instead of the editor element. |
| `autoFocus` | `boolean` | `false` | Focus the editor on page load. |

## UI customization

| Prop | Type | Notes |
| --- | --- | --- |
| `UIOptions` | `Partial<UIOptions>` | `canvasActions` (`changeViewBackgroundColor`, `clearCanvas`, `export`, `loadScene`, `saveToActiveFile`, `toggleTheme`, `saveAsImage`), `tools.image`, `dockedSidebarBreakpoint`, `getFormFactor(editorWidth, editorHeight)`. `welcomeScreen` is deprecated and does nothing. Defaults live in `DEFAULT_UI_OPTIONS` (`packages/common/src/constants.ts:387`). |
| `imageOptions` | `{ maxWidthOrHeight?: number; maxFileSizeBytes?: number }` | Constraints applied to inserted images. Defaults 1440 px and 4 MiB (`DEFAULT_IMAGE_OPTIONS`, `packages/common/src/constants.ts:407`). |
| `renderTopLeftUI` / `renderTopRightUI` | `(isMobile: boolean, appState: UIAppState) => JSX.Element \| null` | Render functions for the canvas corners. |
| `renderCustomStats` | `(elements: NonDeletedExcalidrawElement[], appState: UIAppState) => JSX.Element` | Extra rows in the stats dialog. |
| `currentUserControls` | `React.ReactNode \| ((isMobile: boolean) => React.ReactNode)` | Rendered in the collaborator list ("who's here" dropdown, or the mobile menu's collaborators section). |
| `viewportStatusFrame` | `ViewportStatusFrame \| null` | Bottom-center badge (label, icon, colors, `onClick`, `onClose`) plus an optional viewport-edge border. |
| `renderScrollbars` | `boolean` | Renders scrollbars; enabled only when strictly `true` (`packages/excalidraw/components/App.tsx:2687`). |
| `aiEnabled` | `boolean` | Treated as `aiEnabled !== false`; default is on. |
| `children` | `React.ReactNode` | Host UI slotted into the editor through tunnels — `MainMenu`, `Footer`, `WelcomeScreen`, `Sidebar`, `CommandPalette`, `TTDDialogTrigger`, `LiveCollaborationTrigger` and your own components. See [../packages/excalidraw/state-management.md](packages--excalidraw--state-management). |

```tsx
<Excalidraw
  UIOptions={{
    canvasActions: { loadScene: false, toggleTheme: true },
    tools: { image: false },
  }}
  renderTopRightUI={(isMobile) => (isMobile ? null : <MyShareButton />)}
>
  <MainMenu>
    <MainMenu.Item onSelect={save}>Save</MainMenu.Item>
  </MainMenu>
</Excalidraw>
```

## Events

These are summarized here; [callbacks-and-events.md](api--callbacks-and-events) covers firing order and the imperative subscriptions.

| Prop | Signature highlights |
| --- | --- |
| `onChange` | `(elements, appState, files) => void` — after each committed render that changed the scene, unless it is still loading. |
| `onIncrement` | `(event: DurableIncrement \| EphemeralIncrement) => void` — durable increments are undoable, ephemeral ones are not; subscribed only if defined on the first render. |
| `onThemeChange` | `(theme: Theme \| "system") => void` — theme toggled from the default UI. |
| `onPointerUpdate` | `({ pointer, button, pointersMap }) => void` — pointer position in scene coordinates; drives collaboration cursors. |
| `onPointerDown` / `onPointerUp` | `(activeTool, pointerDownState) => void` — the imperative versions also pass the DOM event. |
| `onScrollChange` | `(scrollX, scrollY, zoom) => void`. |
| `onUserFollow` | `(payload: { userToFollow, action: "FOLLOW" \| "UNFOLLOW" }) => void` — follow intents; the host owns the state and passes it back via `userToFollow`. |
| `onDuplicate` | `(nextElements, prevElements, data) => ExcalidrawElement[] \| void \| false` — veto or rewrite a duplication before it commits. |
| `onPaste` | `(data, event) => boolean \| Promise<boolean>` — return `false` to stop the native paste flow. |
| `onLibraryChange` | `(libraryItems: LibraryItems) => void \| Promise<any>` — every library change, including clearing it. |
| `onLinkOpen` | `(element, event) => void` — call `event.preventDefault()` to handle the redirect yourself. |
| `generateLinkForSelection` | `(id, type: "element" \| "group") => string` — overrides element-link URLs. |
| `onExport` | `(type, data, { signal }) => MaybePromise<void> \| AsyncGenerator<OnExportProgress, void>` — runs before a file export; an async generator shows a progress toast until it finishes. |

## Embeddables and external content

| Prop | Type | Notes |
| --- | --- | --- |
| `validateEmbeddable` | `boolean \| string[] \| RegExp \| RegExp[] \| ((link: string) => boolean \| undefined)` | `true` allows every URL; a hostname list is the preferred allowlist form; a function returning `undefined` falls back to the built-in validator. |
| `renderEmbeddable` | `(element: NonDeleted<ExcalidrawEmbeddableElement>, appState) => JSX.Element \| null` | Replaces the built-in `<iframe>` renderer. |
| `generateIdForFile` | `(file: File) => string \| Promise<string>` | Overrides file id generation for inserted images (default is a hash of the file). |

There is no `fetchRetry` prop in this version — scene retry behavior is internal. Content loading is governed by `validateEmbeddable`, `renderEmbeddable` and per-element permissions instead.

## Integration odds and ends

`isCollaborating` marks the editor as collaborative so collaboration-specific behavior is enabled. `libraryReturnUrl` sets where "install library" links return to; it defaults to `window.location.origin + window.location.pathname`.

## Memoization semantics

`Excalidraw` is `React.memo(ExcalidrawBase, areEqual)` (`packages/excalidraw/index.tsx:401`), with a custom comparator at `packages/excalidraw/index.tsx:269-399`:

- `children` is compared by identity first; a new child element re-renders the editor.
- `UIOptions`, `imageOptions`, `interaction`, `ui` and `activeTool` are compared semantically. Inlining `interaction={{ enabled: { links: true } }}`, `ui={{ enabled: { zoom: true } }}` or `activeTool={{ type: "laser" }}` does not bust the memo; `getFormFactor` is skipped inside `UIOptions`, and `canvasActions.export.saveFileToDisk` is compared separately from the rest of `export`.
- Every other prop falls through to `isShallowEqual`, which compares by strict identity (two empty arrays count as equal). Callbacks, `initialData` objects and `className` strings are therefore compared by reference — an inline arrow for `onChange` or an inline `initialData` object re-renders the editor on every host render. Wrap them in `useCallback` / `useMemo` when that matters; `excalidraw-app/App.tsx` does exactly that.

Changing these props never re-initializes the scene. `initialData` is consumed once at mount, so a new `initialData` value only forces a re-render, it does not reload elements — use `api.updateScene()` for that.

## Versioning

0.18.0 moved type-only deep imports off the `types/` prefix (`@excalidraw/excalidraw/element/types`, `/data/types`, `/element/transform`, `/common/utility-types`, and the root `/types`), and renamed the `excalidrawAPI` prop to `onExcalidrawAPI`. The full table is in [index.md](api#versioning-and-deep-imports) and `packages/excalidraw/README.md`.

## Related pages

- [imperative-api.md](api--imperative-api) — what the handle exposes
- [callbacks-and-events.md](api--callbacks-and-events) — when each callback fires
- [../packages/excalidraw/index.md](packages--excalidraw), [../packages/excalidraw/app-class.md](packages--excalidraw--app-class)
- [../apps/excalidraw-app/index.md](apps--excalidraw-app) — every prop in use at excalidraw.com

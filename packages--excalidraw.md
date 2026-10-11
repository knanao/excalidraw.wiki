# Editor package

Active contributors: David, Márk, Marcel

`packages/excalidraw/` is the source of the `@excalidraw/excalidraw` npm package: the embeddable React whiteboard. A host imports the exported `<Excalidraw />` component, renders it inside a sized container, and optionally wires an imperative API and custom UI. This page is the hub for the editor library; each subsystem has its own page, listed at the end.

## Purpose

The package ships one editor, not a framework. `packages/excalidraw/index.tsx` exports a memoized React component that renders the whole editing experience, plus the building blocks a host needs to embed it in a larger product: UI children, hooks, data helpers, and export helpers. The same code powers excalidraw.com through [the app](apps--excalidraw-app).

### Embedding quick start

Two requirements are easy to miss:

1. Import the package CSS: `import "@excalidraw/excalidraw/index.css";`
2. Render inside a container with a non-zero height. The editor fills `100%` of its parent; with no parent height the canvas is invisible.

```tsx
import { Excalidraw } from "@excalidraw/excalidraw";
import "@excalidraw/excalidraw/index.css";

export default function App() {
  return (
    <div style={{ height: "100vh" }}>
      <Excalidraw />
    </div>
  );
}
```

For SSR frameworks, render the editor on the client only: mark the wrapper `"use client"` and load it with `dynamic(..., { ssr: false })` in Next.js. `packages/excalidraw/README.md` documents both, and `examples/with-nextjs` and `examples/with-script-in-browser` are the reference embeds.

## Directory layout

```
packages/excalidraw/
├── index.tsx                 public entry: <Excalidraw />, ExcalidrawAPIProvider, re-exports
├── index-node.ts             Node/headless export example
├── types.ts                  1.6k lines: ExcalidrawProps, AppProps, AppState, ExcalidrawImperativeAPI
├── appState.ts               getDefaultAppState(), storage config, appState cleaners
├── history.ts                HistoryDelta, HistoryChangedEvent, History
├── editor-jotai.ts           isolated jotai API + module-level editorJotaiStore
├── i18n.ts                   locale loading, useI18n, languages
├── clients.ts                per-client pointer data types
├── clipboard.ts              system clipboard + dataTransfer parsing
├── snapping.ts               snap points, gap lines, grid helpers
├── viewport.ts               scroll/zoom geometry, zoomToFitBounds
├── renderOverrides.ts        transient per-element render overrides
├── analytics.ts              trackEvent
├── actions/                  Action interface, ActionManager, ~48 built-in actions, shortcuts
├── charts/                   spreadsheet-to-chart parsing and rendering
├── components/               App.tsx, App.*.ts collaborators, LayerUI, and all UI
├── context/                  tunnels.ts (portals), ui-appState.ts
├── css/                      app.scss, styles.scss, theme.scss
├── data/                     restore, json, blob, reconcile, encode, encryption, library, image
├── eraser/ lasso/ subset/    trail helpers, harfbuzz font subsetting
├── fonts/                    Fonts class, per-family files, fonts.css
├── hooks/                    useAppStateValue, useEmitter, useCreatePortalContainer, ...
├── locales/                  one JSON per language
├── renderer/                 staticScene, interactiveScene, renderSnaps, animation, helpers
├── scene/                    Renderer, export, normalize, scrollbars, types
└── wysiwyg/                  textWysiwyg.tsx contenteditable overlay
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `Excalidraw` | `packages/excalidraw/index.tsx` | Memoized root component; normalizes props and renders provider → `InitializeApp` → `App` |
| `ExcalidrawAPIProvider` | `packages/excalidraw/index.tsx` | Lets `useExcalidrawAPI()` and its hooks work outside the editor tree |
| `App` | `packages/excalidraw/components/App.tsx` | The editor core; see [app-class.md](packages--excalidraw--app-class) |
| `AppState` / `AppProps` | `packages/excalidraw/types.ts` | Editor state and normalized props; see [state-management.md](packages--excalidraw--state-management) |
| `ExcalidrawImperativeAPI` | `packages/excalidraw/types.ts` | Host-facing API: `updateScene`, `applyDeltas`, `selection`, `setViewport`, `registerAction`, subscriptions |
| `Action` / `ActionManager` | `packages/excalidraw/actions/types.ts`, `packages/excalidraw/actions/manager.tsx` | Command layer; see [actions-system.md](packages--excalidraw--actions-system) |
| `History` | `packages/excalidraw/history.ts` | Delta-based undo/redo; see [history.md](packages--excalidraw--history) |
| `Renderer` | `packages/excalidraw/scene/Renderer.ts` | Visible-element computation; see [rendering.md](packages--excalidraw--rendering) |
| `editorJotaiStore` | `packages/excalidraw/editor-jotai.ts` | Isolated store for editor UI atoms |
| `InitializeApp` | `packages/excalidraw/components/InitializeApp.tsx` | Loads the locale before rendering the editor |
| `LayerUI` | `packages/excalidraw/components/LayerUI.tsx` | Renders the default UI and provides `UIAppStateContext` |
| `Fonts` | `packages/excalidraw/fonts/Fonts.ts` | Scene font loading and `FontFace` registration |

### Public export surface

Grouped by purpose (all from `packages/excalidraw/index.tsx`):

- Component: `Excalidraw`, `ExcalidrawAPIProvider`.
- UI children: `MainMenu`, `Footer`, `WelcomeScreen`, `Sidebar`, `DefaultSidebar`, `TTDDialog`, `TTDDialogTrigger`, `CommandPalette`, `LiveCollaborationTrigger`, `Stats`, `Button`, `Ellipsify`, `DiagramToCodePlugin`, `TTDStreamFetch`, `parseSSEStream`.
- Hooks: `useExcalidrawAPI`, `useExcalidrawStateValue`, `useOnExcalidrawStateChange`, `useEditorInterface`, `useStylesPanelMode`, `useHandleLibrary`, `useI18n`.
- Data helpers: `restoreAppState`, `restoreElement(s)`, `restoreLibraryItems`, `reconcileElements`, `serializeAsJSON`, `serializeLibraryAsJSON`, `loadFromBlob`, `loadSceneOrLibraryFromBlob`, `loadLibraryFromBlob`, `mergeLibraryItems`, `getLibraryItemsHash`, `parseLibraryTokensFromUrl`, `getDataURL`, `Fonts`, `setCustomTextMetricsProvider`.
- Element/geometry helpers: `convertToExcalidrawElements`, `mutateElement`, `newElementWith`, `bumpVersion`, `getCommonBounds`, `getVisibleSceneBounds`, `zoomToFitBounds`, `elementsOverlappingBBox`, `isElementLink`, `getTextFromElements`, `getSceneVersion`, `hashElementsVersion`, `hashString`, `getNonDeletedElements`, `CaptureUpdateAction`.
- Constants: `FONT_FAMILY`, `THEME`, `MIME_TYPES`, `ROUNDNESS`, `DEFAULT_LASER_COLOR`, `UserIdleState`, `getFormFactor`, `throttleRAF`, `applyDarkModeFilter`, `getStrokeWidthByKey`.
- Export helpers: `exportToCanvas`, `exportToBlob`, `exportToSvg`, `exportToClipboard` (re-exported from `@excalidraw/utils/export`).
- Charts: `renderSpreadsheet`, `tryParseSpreadsheet`, `isSpreadsheetValidForChartType`.

Deep subpaths (`@excalidraw/excalidraw/common/*`, `/element/*`, `/math/*`, `/utils/*`, `/*`) are type-only and map to `dist/types`.

## How it works

```mermaid
graph TD
    HOST["host app"] --> E["Excalidraw component (index.tsx)"]
    E --> P["EditorJotaiProvider store=editorJotaiStore"]
    P --> I["InitializeApp: setLanguage(langCode)"]
    I --> A["App (React component class)"]
    A --> C1["ExcalidrawAPIContext / AppContext / AppPropsContext"]
    A --> C2["EditorInterface / AppState / Elements / ActionManager contexts"]
    C2 --> L["LayerUI + tunnels → host children"]
    A --> CV["StaticCanvas / NewElementCanvas / InteractiveCanvas"]
    A --> API["ExcalidrawImperativeAPI via onExcalidrawAPI"]
```

`ExcalidrawBase` normalizes `UIOptions`, `imageOptions`, and theme defaults, then wraps `App` in `EditorJotaiProvider` and `InitializeApp`. `React.memo` uses a custom `areEqual` that compares `activeTool`, `interaction`, and `ui` semantically so hosts inlining those objects do not bust the memo. `App` publishes the imperative API through `onExcalidrawAPI` and the `ExcalidrawAPIContext`.

### Build

`scripts/buildPackage.js` runs esbuild twice with `format: "esm"`, `splitting: true`, and `packages: "external"`:

- `dist/dev` — unminified, with source maps, `import.meta.env` set to the development values.
- `dist/prod` — minified, production env.

`yarn gen:types` runs `tsc` to emit `dist/types`. `packages/excalidraw/package.json` `exports` maps `.` to the dev or prod bundle by condition, `./index.css` to the matching CSS, and the deep subpaths to type declarations. Fonts load from the CDN (`https://esm.run/@excalidraw/excalidraw/dist/prod`) unless `window.EXCALIDRAW_ASSET_PATH` points at self-hosted copies.

## Integration points

- Hosts pass `initialData` (or a function returning it) for the starting scene, `onChange` for persistence, `onExcalidrawAPI` for the imperative handle, and `children` for custom UI slotted through [tunnels](packages--excalidraw--state-management).
- `UIOptions.canvasActions` and `UIOptions.tools` gate which default UI and actions appear; `viewModeEnabled` and `interaction` decide what the user can do.
- The editor core is class-based; the exported component is a thin React wrapper. Anything reaching into `App` internals belongs in the library, not the host.
- Foundation behavior — element model, `Store`, `Scene`, hit-testing — lives in `@excalidraw/element`; see [../element/index.md](packages--element).
- Conventions for new code, including `Merge<Base, Overrides>` and `ownerDocument`/`ownerWindow` usage, are in [../../how-to-contribute/patterns-and-conventions.md](how-to-contribute--patterns-and-conventions).

## Entry points for modification

- Add or change a public export: `packages/excalidraw/index.tsx`.
- Change how props are normalized or memoized: `ExcalidrawBase` and `areEqual` in `packages/excalidraw/index.tsx`.
- Add an editor subsystem: a new collaborator class under `packages/excalidraw/components/App.*.ts` (see [app-class.md](packages--excalidraw--app-class)).
- Add a command: `packages/excalidraw/actions/` (see [actions-system.md](packages--excalidraw--actions-system)).
- Change the on-disk format: `packages/excalidraw/data/` (see [scene-data.md](packages--excalidraw--scene-data)).
- Change rendering: `packages/excalidraw/renderer/` and `packages/excalidraw/scene/Renderer.ts` (see [rendering.md](packages--excalidraw--rendering)).

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/index.tsx` | `<Excalidraw />`, `ExcalidrawAPIProvider`, the whole public export surface |
| `packages/excalidraw/types.ts` | `ExcalidrawProps`, `AppProps`, `AppState`, `UIAppState`, `AppClassProperties`, `ExcalidrawImperativeAPI` |
| `packages/excalidraw/appState.ts` | `getDefaultAppState`, storage config, `cleanAppStateForExport` |
| `packages/excalidraw/editor-jotai.ts` | Isolated jotai API and `editorJotaiStore` |
| `packages/excalidraw/components/App.tsx` | The editor core |
| `packages/excalidraw/components/InitializeApp.tsx` | Locale gate before the editor renders |
| `packages/excalidraw/components/LayerUI.tsx` | Default UI tree and `UIAppStateContext` provider |
| `packages/excalidraw/README.md` | Embedding, SSR, self-hosting, and migration notes |
| `scripts/buildPackage.js` | Dual dev/prod esbuild output |

## Sub-pages in this wiki

- [app-class.md](packages--excalidraw--app-class) — the `App` class and its `App.*.ts` collaborators
- [state-management.md](packages--excalidraw--state-management) — `AppState`, `UIAppState`, jotai isolation, tunnels
- [actions-system.md](packages--excalidraw--actions-system) — `Action`, `ActionManager`, shortcuts, custom actions
- [history.md](packages--excalidraw--history) — delta-based undo/redo and capture semantics
- [scene-data.md](packages--excalidraw--scene-data) — `.excalidraw` format, restore, reconcile, encryption
- [rendering.md](packages--excalidraw--rendering) — the three-canvas pipeline
- [tools.md](packages--excalidraw--tools) — the tool set and pointer interactions
- [../index.md](packages) — the package graph
- [../../overview/architecture.md](overview--architecture) — system layers
- [../../api/index.md](api) — host-facing API reference

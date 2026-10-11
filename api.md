# API

Active contributors: David, Márk, Ryan

`@excalidraw/excalidraw` is a React component a host renders into its own app, plus the handle, callbacks, UI components and helper functions that sit around it. The public surface is declared in `packages/excalidraw/types.ts` and re-exported from the package entry point, `packages/excalidraw/index.tsx`.

## The layers

| # | Layer | What the host gets | Declared in | Page |
| --- | --- | --- | --- | --- |
| 1 | Component and props | `<Excalidraw />`, a `React.memo` wrapper around the class-based editor | `packages/excalidraw/types.ts:842` (`ExcalidrawProps`), `packages/excalidraw/index.tsx:401` | [props.md](api--props) |
| 2 | Imperative handle | `ExcalidrawImperativeAPI`: scene reads and writes, viewport, selection, subscriptions | `packages/excalidraw/types.ts:1360` | [imperative-api.md](api--imperative-api) |
| 3 | Callbacks and events | `onChange`, pointer/scroll/follow callbacks, `api.on*` subscriptions, the `api.onEvent` lifecycle bus | `packages/excalidraw/types.ts:854-884`, `packages/excalidraw/types.ts:1354` | [callbacks-and-events.md](api--callbacks-and-events) |
| 4 | Utility functions | Export, serialization, restore, reconcile, library and chart helpers | `packages/excalidraw/index.tsx:404-522` | [utilities.md](api--utilities) |
| 5 | UI children components | `MainMenu`, `Footer`, `WelcomeScreen`, `Sidebar`, `CommandPalette`, `TTDDialog`, `Stats` and friends | `packages/excalidraw/index.tsx:464-518` | [props.md](api--props), [packages/excalidraw/index.md](packages--excalidraw) |

One piece sits between layers 1 and 2: `ExcalidrawAPIProvider` publishes the handle through context so `useExcalidrawAPI()` — and the state hooks built on it — work outside the `<Excalidraw />` tree (`packages/excalidraw/index.tsx:52`).

## Quick start

Two requirements are easy to miss: import the package CSS, and render into a container with a non-zero height. The editor fills `100%` of its parent, so with no parent height the canvas is invisible.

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

In SSR frameworks, render it on the client only — `"use client"` plus `dynamic(() => import(...), { ssr: false })`. `packages/excalidraw/README.md` carries the Next.js variant and the self-hosting notes for fonts and assets.

## Getting the handle

The supported path is the `onExcalidrawAPI` prop, which fires with the handle on mount and with `null` on unmount (`packages/excalidraw/types.ts:872`):

```tsx
import { Excalidraw, type ExcalidrawImperativeAPI } from "@excalidraw/excalidraw";

function App() {
  return (
    <Excalidraw
      onExcalidrawAPI={(api: ExcalidrawImperativeAPI | null) => {
        // cache it, then read and update the scene
      }}
    />
  );
}
```

To read it from a component that is not a child of the editor, wrap both in `ExcalidrawAPIProvider` and call `useExcalidrawAPI()`:

```tsx
<ExcalidrawAPIProvider>
  <Excalidraw />
  <Logger /> {/* const api = useExcalidrawAPI(); */}
</ExcalidrawAPIProvider>
```

There is no `ref` API. Ref support was removed in 0.17, and `ready` / `readyPromise` were dropped with it; use `onMount`, `onUnmount` and `api.isDestroyed` instead ([imperative-api.md](api--imperative-api)).

## Which layer to reach for

| Task | Entry point |
| --- | --- |
| Render an empty editor | `<Excalidraw />` in a container with height |
| Load a saved scene | `initialData` (a promise is fine), or `loadFromBlob()` + `updateScene()` |
| Persist edits | `onChange`, or `api.onChange()` |
| Produce a PNG/SVG/clipboard payload | `exportToBlob`, `exportToSvg`, `exportToClipboard`, or the export dialog via `UIOptions.canvasActions.export` |
| Drive the editor from outside React | `ExcalidrawImperativeAPI` from `onExcalidrawAPI` |
| Add custom UI | `children` components, `renderTopRightUI`, `UIOptions` |
| Read editor state inside React | `useExcalidrawStateValue` / `useOnExcalidrawStateChange` |
| Make a viewer read-only | `viewModeEnabled`, `interaction`, `ui` |
| Build collaboration | `reconcileElements`, `onPointerUpdate`, `isCollaborating` |

## Stability

The package root is the supported surface: `@excalidraw/excalidraw` for runtime imports, `@excalidraw/excalidraw/index.css` for styles, and the type-only subpaths listed above. Internal modules — `packages/excalidraw/components/App.tsx` and its `App.*.ts` collaborators, `scene/`, `renderer/` — are not part of the contract, even though several exported methods delegate to them.

## Full reference

This wiki documents the API as implemented in this repository. The user documentation in `dev-docs/docs/@excalidraw/excalidraw/`, published at docs.excalidraw.com, is the longer reference:

| dev-docs page | Covers |
| --- | --- |
| `api/api-intro.mdx` | the site's three-bucket framing of the API |
| `api/props/props.mdx` | prop-by-prop descriptions with examples |
| `api/props/initialdata.mdx` | `initialData` fields |
| `api/props/ui-options.mdx` | `UIOptions.canvasActions`, `tools`, `dockedSidebarBreakpoint` |
| `api/props/render-props.mdx` | `renderTopRightUI`, `renderCustomStats`, `renderEmbeddable` |
| `api/props/excalidraw-api.mdx` | a tour of the imperative API |
| `api/utils/export.mdx`, `api/utils/utils-intro.md`, `api/utils/restore.mdx` | export, serialization and restore helpers |
| `api/constants.mdx` | `FONT_FAMILY`, `THEME`, `MIME_TYPES` |

Where the two disagree, `packages/excalidraw/types.ts` and `packages/excalidraw/index.tsx` are authoritative. Two known drifts: the dev-docs still show an `excalidrawAPI` prop (now `onExcalidrawAPI`), and they document a combined `restore()` helper that the package root no longer exports.

## Versioning and deep imports

Version 0.18.0 removes the old `types/`-prefixed deep import paths. Type-only subpaths now resolve through the `exports` map in `packages/excalidraw/package.json`:

| Old path | New path |
| --- | --- |
| `@excalidraw/excalidraw/types/data/transform.js` | `@excalidraw/excalidraw/element/transform` |
| `@excalidraw/excalidraw/types/data/types.js` | `@excalidraw/excalidraw/data/types` |
| `@excalidraw/excalidraw/types/element/types.js` | `@excalidraw/excalidraw/element/types` |
| `@excalidraw/excalidraw/types/utility-types.js` | `@excalidraw/excalidraw/common/utility-types` |
| `@excalidraw/excalidraw/types/types.js` | `@excalidraw/excalidraw/types` |

Drop the `.js` extension. These subpaths are for `import type` only — runtime imports belong on the package root, with `@excalidraw/excalidraw/index.css` for styles.

## Related pages

- [packages/excalidraw/index.md](packages--excalidraw) — the package hub and the editor's internals
- [packages/excalidraw/state-management.md](packages--excalidraw--state-management) — `AppState`, `UIAppState`, jotai isolation, children tunnels
- [packages/excalidraw/history.md](packages--excalidraw--history) — what `captureUpdate` means for undo
- [../apps/excalidraw-app/index.md](apps--excalidraw-app) — a full host integration
- [reference/data-models.md](reference--data-models) — the serialized `.excalidraw` format
- [overview/getting-started.md](overview--getting-started)

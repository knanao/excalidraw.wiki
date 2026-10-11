# Architecture

The system has three layers: a set of foundation packages, the editor library, and the web application. Data flows downward only in intent — in practice there are a few build-time cycles worth knowing about, covered in [the packages overview](packages).

```mermaid
graph TD
    subgraph Web app
        APP[excalidraw-app<br/>excalidraw.com]
    end

    subgraph Editor library
        EXC["@excalidraw/excalidraw<br/>packages/excalidraw"]
    end

    subgraph Foundation packages
        EL["@excalidraw/element<br/>element model, store, rendering, hit-testing"]
        COM["@excalidraw/common<br/>constants, utils, event bus"]
        MATH["@excalidraw/math<br/>geometry"]
        UTILS["@excalidraw/utils<br/>export façade"]
        FI["@excalidraw/fractional-indexing<br/>z-order keys"]
        LASER["@excalidraw/laser-pointer<br/>fading trails"]
    end

    subgraph External services
        WS[socket.io collab server<br/>oss-collab.excalidraw.com]
        FB[Firebase<br/>Firestore + Storage]
        JSON[json.excalidraw.com<br/>share-link storage]
        AI[AI backend<br/>text-to-diagram, diagram-to-code]
    end

    APP -->|embeds| EXC
    APP -->|socket.io + E2EE| WS
    APP -->|encrypted scenes + files| FB
    APP -->|encrypted scenes| JSON
    APP -->|SSE streams| AI

    EXC --> EL
    EXC --> COM
    EXC --> MATH
    EXC --> LASER
    EXC --> UTILS
    EL --> COM
    EL --> MATH
    EL --> FI
    COM --> MATH
```

## The editor library

`packages/excalidraw/` is the npm package. Its main export from `packages/excalidraw/index.tsx` is a memoized `<Excalidraw />` React component; everything below it is a class-based editor core, `App`, defined in `packages/excalidraw/components/App.tsx` and split into companion classes (`packages/excalidraw/components/App.selection.ts`, `packages/excalidraw/components/App.wheel.ts`, `packages/excalidraw/components/App.viewport.ts`, and others) that the App class instantiates and owns, each holding a back-reference to the App. The state model is `AppState` (defined in `packages/excalidraw/types.ts`), and the document model is a flat array of `ExcalidrawElement` objects owned by the `Scene` and `Store` classes that live in `packages/element/src/Scene.ts` and `packages/element/src/store.ts`.

Rendering uses three stacked canvases: a static canvas for the committed scene (`packages/excalidraw/renderer/staticScene.ts`), an interactive canvas for selection boxes, snap lines, and collaborator cursors (`packages/excalidraw/renderer/interactiveScene.ts`), and a transient canvas for elements being drawn. The hand-drawn look comes from rough.js drawables, generated once per element and cached in `ShapeCache`. The [editor library pages](packages--excalidraw) walk through this in detail.

## The web application

`excalidraw-app/` is deliberately thin. Its `ExcalidrawWrapper` in `excalidraw-app/App.tsx` renders the library component and wires in the parts the library intentionally does not ship: `excalidraw-app/collab/` (live collaboration over socket.io with AES-GCM payloads), `excalidraw-app/data/` (localStorage autosave, IndexedDB files, Firebase clients, share-link export), PWA registration, Sentry, and the Excalidraw+ integration surfaces. Scene initialization in `App.tsx` resolves the first scene from URL fragments (`#room=`, `#json=`, `#url=`) or local storage.

## External services

The app depends on services that are not in this repository:

- A socket.io room server for collaboration fan-out (prod: `oss-collab.excalidraw.com`). It relays encrypted bytes only; room keys stay in the URL fragment and never reach a server.
- Firebase (`excalidraw-app/data/firebase.ts` plus the security rules in `firebase-project/`) stores encrypted scene snapshots and image files so rooms survive reconnects.
- json.excalidraw.com stores encrypted payloads behind shareable links.
- An AI backend streams text-to-diagram and diagram-to-code completions over SSE.

Because every payload is encrypted client-side, these services are untrusted by design. See [security](security) for the threat model.

## Data flow through the editor

A user gesture travels a fixed path: pointer events enter the `App` class, mutate elements through the `Store` (which stamps version numbers used for reconciliation), and trigger a re-render of the static canvas. Mutations that should be undoable go through `History` in `packages/excalidraw/history.ts`, which stores deltas rather than snapshots. Changes flow out to hosts via `onChange` callbacks and, in the app, fan out to collaboration broadcasts and debounced local saves.

```mermaid
sequenceDiagram
    participant U as User input
    participant A as App class
    participant S as Store/Scene
    participant H as History
    participant R as Renderer
    participant CB as onChange / collab

    U->>A: pointer / keyboard event
    A->>H: capture update (undoable only)
    A->>S: mutateElement / newElementWith
    S-->>R: elements + version bumps
    R-->>U: canvas repaint
    A-->>CB: appState + elements delta
    CB-->>CB: broadcast (E2EE) + autosave
```

## Language and tooling

The repo is almost entirely TypeScript (about 213k lines across `packages/` and `excalidraw-app/`, 678 TS/TSX source files, 142 TS/TSX test files). Tests run on Vitest in jsdom, with package imports aliased to TypeScript source in `vitest.config.mts`, so nothing needs building to run tests. Package builds use esbuild (`scripts/buildBase.js`, `scripts/buildPackage.js`); the app builds with Vite. Two wasm modules — woff2 compression and HarfBuzz glyph subsetting — are embedded as base64 TypeScript modules under `packages/excalidraw/subset/` so the npm package needs no extra fetches for font subsetting.

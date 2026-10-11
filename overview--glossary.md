# Glossary

Terms used across the codebase and this wiki. The pages that use these concepts in depth are linked throughout; start from [architecture](overview--architecture) or [the packages overview](packages) if you want the guided tour.

| Term | Meaning |
| --- | --- |
| Scene | The full document: the flat array of elements plus the `AppState`. Serialized to the `.excalidraw` JSON format. |
| Element (`ExcalidrawElement`) | A single shape on the canvas. A tagged union of subtypes (rectangle, ellipse, arrow, line, text, image, frame, magic frame, embeddable, freedraw, sticky note) defined in `packages/element/src/types.ts`. Immutable; every change produces a new object with a bumped `version`. |
| AppState | Editor UI state: active tool, selected ids, scroll/zoom, current item properties, editing states. Defined in `packages/excalidraw/types.ts`. |
| UIAppState | The subset of `AppState` passed to UI components so panels don't re-render on canvas-critical churn (`packages/excalidraw/types.ts`). |
| Action | A named command in the action system (`packages/excalidraw/actions/types.ts`): performs a state change, optionally bound to a keyboard shortcut, and optionally contributing a panel to the properties UI. |
| ActionManager | Registry that executes actions and applies their results (`packages/excalidraw/actions/manager.tsx`). |
| App class | The editor's core React class component in `packages/excalidraw/components/App.tsx`, which instantiates and owns the interaction helper classes in `App.*.ts` (selection, pan, wheel, viewport, clipboard, and so on). Not the excalidraw.com app. |
| History | Delta-based undo/redo engine (`packages/excalidraw/history.ts`). |
| Store | Element storage with version stamping and delta capture (`packages/element/src/store.ts`). |
| StoreDelta | The delta representation of store changes, defined in `packages/element/src/store.ts` and extended by `History`; the generic `Delta<T>`/`ElementsDelta` types live in `packages/element/src/delta.ts`. |
| CaptureUpdateAction | Enum controlling which store updates are captured for undo (`IMMEDIATELY`, `EVENTUALLY`, `NEVER`). |
| reconcileElements | Merge algorithm combining local and remote element arrays into a consistent order, deduped by id and version (`packages/excalidraw/data/reconcile.ts`). |
| restore | Normalization layer that upgrades old scenes to the current format before use (`packages/excalidraw/data/restore.ts`). |
| rough.js | The library that generates the hand-drawn stroke look; drawables are cached per element in `ShapeCache` (`packages/element/src/renderElement.ts`). |
| ShapeCache | Cache of rough.js drawables keyed by element, so the static canvas repaints without regenerating geometry. |
| Static vs interactive canvas | The editor paints committed elements on one canvas and ephemeral overlays (selection, snaps, cursors, trails) on another stacked above it (`packages/excalidraw/renderer/`). |
| WYSIWYG | The in-canvas text editing overlay (`packages/excalidraw/wysiwyg/textWysiwyg.tsx`), a contenteditable element positioned over the canvas. |
| Binding | The attachment of arrows to shapes or text; binding state and re-routing logic live in `packages/element/src/binding.ts`. |
| Elbow arrow | The re-routed right-angle arrow type, implemented in `packages/element/src/elbowArrow.ts`. |
| LinearElementEditor | Editor state for manipulating line/arrow points (`packages/element/src/linearElementEditor.ts`). |
| Frame | A container element that clips and names groups of elements (`packages/element/src/frame.ts`). |
| Magic frame | A frame variant that accepts a diagram-to-code AI prompt (the "magic" box). |
| Embeddable | An embedded external resource (video, link preview) rendered as an iframe element. |
| Fractional indexing | Order-preserving string keys for z-order between two existing keys without renumbering; vendored in `packages/fractional-indexing/` and used by `packages/element/src/fractionalIndex.ts`. |
| roomKey | The AES-GCM encryption key for a collaboration room, generated client-side and kept only in the URL fragment (`#room=<id>,<key>`). |
| Shareable link | A read-only scene URL of the form `#json=<id>,<key>`; the key never leaves the client, the backend stores only encrypted bytes. |
| Portal | The collaboration transport wrapper around socket.io (`excalidraw-app/collab/Portal.tsx`). |
| TTD (text-to-diagram) | The dialog that converts mermaid definitions or AI chat into excalidraw elements (`packages/excalidraw/components/TTDDialog/`). |
| Laser pointer | The presentation overlay whose fading strokes are powered by `@excalidraw/laser-pointer`; the same trail engine drives the eraser and lasso indicators. |
| AnimatedTrail | Base class for fading stroke overlays (`packages/excalidraw/animatedTrail.ts`). |
| Tunnels | The `tunnel-rat` portal setup that lets host components like `MainMenu` be declared as children but render anywhere (`packages/excalidraw/context/tunnels.ts`). |
| editor-jotai | Per-editor isolated jotai atom store created via `jotai-scope` (`packages/excalidraw/editor-jotai.ts`). All jotai usage must go through it or `excalidraw-app/app-jotai.ts`; direct jotai imports are lint-banned. |
| EditorInterface | Device/form-factor description (`packages/common/src/editorInterface.ts`) driving mobile vs desktop UI decisions. |
| Plus (Excalidraw+) | The commercial sibling product; integrations include export-to-Plus, JWT-verified iframe scene export, and upsells in the app chrome. |
| Crowdin | Translation service feeding `packages/excalidraw/locales/` through the `l10n_master` branch (`crowdin.yml`). |
| PWA | The installable/offline app built with `vite-plugin-pwa` and Workbox; unrelated to the legacy CRA service worker that unregisters itself from `public/service-worker.js`. |
| Subsetting | Trimming a font file to only the glyphs a scene uses, done in Web Workers with HarfBuzz and woff2 wasm (`packages/excalidraw/subset/`). |
| Library | The personal shape library; `Library` class and adapters in `packages/excalidraw/data/library.ts`. |
| render overrides | Transient per-element opacity/offset snapshots set via the imperative API for animations, bypassing history (`packages/excalidraw/renderOverrides.ts`). |
| V2 backend | json.excalidraw.com, the storage endpoint behind shareable links (`excalidraw-app/data/index.ts`). |

# Design decisions

Active contributors: David, Márk, Marcel

These constraints explain code that can look more complicated than a straightforward implementation. Documented rationales are distinguished from inferences.

## Rendering uses separate canvases

**Decision.** Committed scene content, interaction visuals, and an in-progress element are drawn on separate canvas layers.

**Why.** `StaticCanvas` renders scene elements and memoizes against the app-state values relevant to that layer. `InteractiveCanvas` has its own render loop for selections, pointers, and other transient visuals. `NewElementCanvas` is mounted only when a preview element is present. No single rationale is stated, but the separate invalidation paths appear to keep frequent interaction updates from forcing a full redraw of committed shapes. The static renderer also uses a rough-shape cache.

**Where.** `packages/excalidraw/components/canvases/StaticCanvas.tsx`, `packages/excalidraw/components/canvases/InteractiveCanvas.tsx`, `packages/excalidraw/components/canvases/NewElementCanvas.tsx`, `packages/excalidraw/renderer/staticScene.ts`, and `packages/element/src/shape.ts`.

**If you fight it.** Rendering a transient cursor or selection as committed scene content can invalidate the wrong layer and waste work. Removing the preview canvas also changes how creation gestures display before commit; check stacking, pointer handling, and the drag-create tests together.

## `App` remains the interaction owner, with collaborators

**Decision.** The editor is still a `React.Component` class, while cohesive behaviors are moved into collaborator classes under `packages/excalidraw/components/App.*.ts` rather than duplicated as independent React components.

**Why.** The source does not explain why the class was kept. `App` owns React state, canvas and DOM refs, lifecycle listeners, and imperative services; pointer-driven operations share gesture state and call one another directly. A single owner appears to fit this interaction model incrementally, while decomposition is the documented way to reduce the monolith.

**Where.** `packages/excalidraw/components/App.tsx` and collaborators such as `packages/excalidraw/components/App.selection.ts`, `packages/excalidraw/components/App.selectionTool.ts`, `packages/excalidraw/components/App.pan.ts`, and `packages/excalidraw/components/App.viewport.ts`. See [App class and collaborators](packages--excalidraw--app-class).

**If you fight it.** A broad rewrite can split ownership of pointer state, lifecycle cleanup, and the imperative API in ways that are hard to test. New cohesive behavior should generally live in the relevant collaborator; avoid growing `packages/excalidraw/components/App.tsx` just because it has access to everything.

## Element changes are versioned for history and sync

**Decision.** Element updates carry `version`, `versionNonce`, and `updated` metadata; store snapshots produce deltas that can be inverted and reconciled.

**Why.** `mutateElement` increments the element version and nonce when an actual update is applied. `StoreDelta` records changes between snapshots, `HistoryDelta` applies inverses as new changes, and collaboration reconciliation compares versions (with `versionNonce` as a deterministic tie-breaker). This connects mutation tracking to undo and remote conflict resolution. This is not universal immutability: `mutateElement` explicitly mutates its argument, while `newElementWith` creates a replacement object.

**Where.** `packages/element/src/mutateElement.ts`, `packages/element/src/store.ts`, `packages/element/src/delta.ts`, `packages/excalidraw/history.ts`, and `packages/excalidraw/data/reconcile.ts`.

**If you fight it.** Updating an element without the normal mutation path can leave render caches, history, or collaborators unaware of the change. Preserve version metadata and capture semantics; do not assume that merely replacing an array entry is enough. See [history](packages--excalidraw--history) and [store and scene](packages--element--store-and-scene).

## Collaboration encrypts scene payloads in the client

**Decision.** Collaboration payloads are encrypted with AES-GCM in the browser; the room key is encoded in the collaboration URL fragment.

**Why.** The Web Crypto helper explicitly describes AES-GCM as authenticated encryption. The URL parser reads `#room=<id>,<key>`, while the socket path serializes and encrypts scene data before emitting it. This design appears intended to let the transport and persistence services relay ciphertext without holding the key needed to read scene content.

**Where.** `packages/excalidraw/data/encryption.ts`, `excalidraw-app/data/index.ts`, `excalidraw-app/collab/Portal.tsx`, and `excalidraw-app/data/firebase.ts`.

**If you fight it.** Sending scene JSON, image payloads, or the key outside the existing client encryption path changes the trust boundary. Treat room IDs and keys differently: the room ID routes server-side operations, while the key is secret material carried in the fragment. See [collaboration](apps--excalidraw-app--collaboration) and [security](security).

## Z-order uses fractional indices, with arrays as a compatibility cache

**Decision.** Elements carry string fractional indices for persistent ordering, while arrays remain useful as the working order.

**Why.** The fractional-index module documents the intended split: arrays cache order for efficient manipulation and compatibility with old scenes and libraries; the indices allow inserting or moving elements between neighbors without renumbering the whole scene. Reconciliation and undo/redo re-order from those values when needed. Invalid or absent indices are repaired from array order, and ties are resolved by element ID.

**Where.** `packages/element/src/fractionalIndex.ts`, `packages/element/src/types.ts`, `packages/element/src/zindex.ts`, `packages/excalidraw/data/reconcile.ts`, and `packages/excalidraw/data/restore.ts`.

**If you fight it.** A reorder that only changes the array can be lost when another code path sorts by index. A reorder that regenerates every index can create needless collaboration deltas. Keep both representations synchronized and test imports, undo, and reconciliation. See [scene data](packages--excalidraw--scene-data).

## Editor atoms are isolated from the host, but not yet per instance

**Decision.** The editor uses a `jotai-scope` isolation and a dedicated editor store; direct `jotai` imports are restricted by lint.

**Why.** `packages/excalidraw/editor-jotai.ts` builds an isolated Jotai API, and the public editor wrapper provides its store, separating editor atoms from a host application's Jotai context. The store is module-level, however, so multiple editor instances are not fully isolated; `packages/excalidraw/context/tunnels.ts` notes per-instance stores as future work.

**Where.** `packages/excalidraw/editor-jotai.ts`, `packages/excalidraw/index.tsx`, `packages/excalidraw/context/tunnels.ts`, and `.eslintrc.json`.

**If you fight it.** Importing directly from `jotai` can bind a component to the host's provider or store instead of the editor's. New atoms and hooks should use the editor-specific module. Do not claim per-instance state isolation unless the store lifecycle is changed as well.

## Tunnels let host children render in editor slots

**Decision.** The children API uses `tunnel-rat` portals to render supplied components in named locations inside the editor.

**Why.** A host can declare components such as menus, welcome-screen content, or footers as children without having to place them at the exact DOM location where the editor needs to render them. `useInitializeTunnels` creates named tunnels and `TunnelsContext` exposes them to the editor.

**Where.** `packages/excalidraw/context/tunnels.ts` and the editor child components that consume its tunnels.

**If you fight it.** Rendering a host-provided child directly at its declaration point changes the public children API's placement and can put content outside the expected editor layout. Add new slots through the tunnel context and preserve the associated child routing.

## Font subsetting is an in-browser export path

**Decision.** Exports can subset woff2 fonts to the code points used, using embedded wasm and returning an inline data URL.

**Why.** The subsetting pipeline decompresses a woff2 font, calls HarfBuzz with the requested code points, recompresses it, and base64-encodes the result. It runs through lazy-loaded shared code and can fall back to the full font if subsetting fails. The generated wasm modules are embedded into TypeScript by a build script, so the runtime path does not need to fetch wasm binaries from a server.

**Where.** `packages/excalidraw/subset/subset-main.ts`, `packages/excalidraw/subset/subset-shared.chunk.ts`, the generated wasm modules under `packages/excalidraw/subset/woff2/` and `packages/excalidraw/subset/harfbuzz/`, and `scripts/buildWasm.js` (whose `dest` paths are stale — they still point at a `fonts/wasm/` directory that no longer exists).

**If you fight it.** Moving wasm out of generated modules or pulling main-bundle imports into the shared chunk can break worker builds or make the lazy chunk include much more code. Removing subsetting also increases embedded export font payloads; preserve the whole-font fallback.

## Deletions remain tombstones for a limited collaboration window

**Decision.** Deleted elements are marked in the scene; collaboration treats recent deletions as syncable for 24 hours, while local saves store only non-deleted elements.

**Why.** A remote peer needs a deletion marker to learn that an element was removed, so the app allows a recent tombstone through its sync filter. The timeout bounds how long deleted records remain eligible for room updates. Local persistence separately filters deleted elements, which keeps local saves from accumulating tombstones.

**Where.** `excalidraw-app/app_constants.ts`, `excalidraw-app/data/index.ts`, `excalidraw-app/collab/Portal.tsx`, `excalidraw-app/data/firebase.ts`, and `excalidraw-app/data/LocalData.ts`.

**If you fight it.** Filtering deleted elements out of every collaboration path immediately can leave peers with stale content. Persisting them indefinitely has different storage and privacy consequences. Keep the distinction between live scene state, local persistence, and room sync clear.

## Restore logic is part of the saved-file format

**Decision.** Scene loading normalizes old element and app-state shapes instead of assuming that persisted data already matches today's TypeScript types.

**Why.** Restore handles legacy binding schemas (including an explicit v1-to-v2 migration), removed or renamed fields, defaults, unknown fields for forward compatibility, and repairs to ordering and relationships. Saved scenes outlive releases, so this compatibility layer appears to be part of the file format, not a temporary import helper or one global schema gate.

**Where.** `packages/excalidraw/data/restore.ts` and `packages/excalidraw/data/types.ts`.

**If you fight it.** Tightening validation or deleting a migration can make valid old drawings fail to load or silently lose behavior. Add a migration and fixture/test for the old representation before changing its normalized form. See [scene data](packages--excalidraw--scene-data).

# Interaction tools

Active contributors: David, Márk, Ryan

A tool is a mode that decides what a pointer gesture on the canvas means. The active tool lives in `appState.activeTool` as a `ToolType` (see `packages/excalidraw/types.ts`), and every pointer event is dispatched to the tool's handler from `App.handleCanvasPointerDown`. Some tools commit through the action system, others mutate the scene directly.

## Purpose

Give each editing gesture a single owner. The `App` class owns the event plumbing and the shared pointer-down/pointer-up lifecycle; the per-tool code owns only what the gesture produces. New tools register in `packages/excalidraw/components/Tools.tsx`, which is the single source of truth for tool buttons, keyboard shortcuts, and the command palette.

## Directory layout

```
packages/excalidraw/
├── components/
│   ├── App.tsx                pointer/keyboard plumbing, tool dispatch, canvas event binding
│   ├── App.selectionTool.ts   selection + lasso selection, transform handles, alt-click cycling
│   ├── App.selection.ts       AppSelection class: select/add/remove/clear, group rules
│   ├── App.drawshape.ts       autoshape (sketch → recognized element)
│   ├── App.text.ts            text editing session, container/bound-text queries
│   ├── App.textTool.ts        text tool pointer interaction and hover affordance
│   ├── App.flowchart.ts       flowchart node pending state
│   ├── App.modifiers.ts       held modifier keys, kept out of appState
│   ├── App.toolDrag.ts        dragging a tool out of the toolbar
│   ├── App.cursor.ts          imperative cursor management
│   ├── Tools.tsx              TOOLS table, shortcut lookup
│   └── Shapes.tsx             shape tool buttons
├── eraser/index.ts            EraserTrail extends AnimatedTrail
├── lasso/
│   ├── index.ts               LassoTrail extends AnimatedTrail
│   └── utils.ts               point-in-polygon selection
├── animatedTrail.ts           AnimatedTrail: shared fading-stroke engine
├── drawShapeTrail.ts          DrawShapeTrail extends AnimatedTrail
├── laserTrails.ts             LaserTrails: local + collaborator trails
├── textAutoResizeHandle.ts    fixed-width → growing text handle geometry
├── gesture.ts                 multi-touch centroid and distance helpers
├── clients.ts                 collaborator cursor rendering
└── wysiwyg/textWysiwyg.tsx    contenteditable text editor overlay
```

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `TOOLS` | `packages/excalidraw/components/Tools.tsx` | Tool metadata: icon, letter/numeric shortcut, toggle, fillable |
| `AppSelectionTool` | `packages/excalidraw/components/App.selectionTool.ts` | Selection on pointer down, resize/rotate handles, alt-click cycling |
| `AppSelection` | `packages/excalidraw/components/App.selection.ts` | `select`/`add`/`remove`/`clear`, group and frame rules, link popup follow-up |
| `AppTextTool` | `packages/excalidraw/components/App.textTool.ts` | Text tool hover, cursor, and click resolution |
| `AppText` | `packages/excalidraw/components/App.text.ts` | `startTextEditing`, container/bound-text lookup, auto-resize handle |
| `AppDrawShape` | `packages/excalidraw/components/App.drawshape.ts` | Sketch trail, shape recognition, arrow upgrade and binding |
| `AnimatedTrail` | `packages/excalidraw/animatedTrail.ts` | SVG-path fading stroke driven by `AnimationController` |
| `EraserTrail` | `packages/excalidraw/eraser/index.ts` | Intersection testing, group and bound-text erasure |
| `LassoTrail` | `packages/excalidraw/lasso/index.ts` | Freehand polygon selection, enclosure vs intersection |
| `LaserTrails` | `packages/excalidraw/laserTrails.ts` | Local laser plus one trail per collaborator |
| `textWysiwyg` | `packages/excalidraw/wysiwyg/textWysiwyg.tsx` | The contenteditable overlay that actually edits text |
| `DRAGGABLE_TOOLS` | `packages/excalidraw/components/App.toolDrag.ts` | Tools that can be dragged out of the toolbar |

See [../laser-pointer.md](packages--laser-pointer) for the trail engine internals.

## How it works

### Event flow

```mermaid
graph TD
    PD["InteractiveCanvas onPointerDown"] --> A["App.handleCanvasPointerDown"]
    A --> G["updateGestureOnPointerDown (multi-touch)"]
    A --> P{"pan.start()?"}
    P -->|pan| EX[return]
    A --> AR["maybeCleanupAfterMissingPointerUp"]
    A --> H1["text.handleTextAutoResizeHandlePointerDown"]
    A --> H2["handleDraggingScrollBar"]
    A --> H3["selectionTool.handleSelectionOnPointerDown"]
    H3 --> D{"activeTool.type"}
    D -->|selection/lasso| SEL["selection / LassoTrail"]
    D -->|text| TX["AppTextTool.handlePointerDown"]
    D -->|arrow/line| LIN["handleLinearElementOnPointerDown"]
    D -->|freedraw| FD["handleFreeDrawElementOnPointerDown"]
    D -->|frame/magicframe| FR["createFrameElementOnPointerDown"]
    D -->|laser| LS["laserTrails.startPath"]
    D -->|autoshape| DS["drawShape.handlePointerDown"]
    D -->|bucketfill| BF["bucketFill.handlePointerDown"]
    D -->|eraser| ER["eraserTrail.startPath"]
    D -->|rectangle/diamond/ellipse/stickynote/embeddable| GEN["createGenericElementOnPointerDown"]
    A --> WIN["ownerWindow POINTER_MOVE/UP/KEYDOWN/KEYUP listeners"]
```

`handleCanvasPointerDown` in `packages/excalidraw/components/App.tsx` runs a fixed preamble: it syncs `isBindingEnabled` with the user preference unless Ctrl is held, converts the event to scene coordinates, captures the pointer, cleans up any previous missed pointer-up, clears transient state, and updates the multi-touch gesture map. It then tries the shared hit-tests (text auto-resize handle, scrollbars, selection) before dispatching on `activeTool.type`. Tool-specific move/up handlers are attached to `ownerWindow` for the duration of the gesture; a missing pointer-up is replayed later through `missingPointerEventCleanupEmitter`.

Modifier keys are tracked in `AppModifiers` rather than `appState`, so pressing Alt or Shift re-renders only subscribers (tool hints). `getShortcutKey` in `packages/excalidraw/shortcut.ts` maps shortcut strings to platform-aware labels.

### Selection

`AppSelectionTool.handleSelectionOnPointerDown` first asks `getTransformHandleAt` whether the pointer is on a resize or rotation handle; if so it records the handle type and starts a resize. Otherwise it lets `LinearElementEditor.handlePointerDown` handle a line/arrow being edited. Selection semantics live in `AppSelection`: `select` replaces the selection with the given elements and their groups unless `deep` is passed, `add` and `remove` adjust it, and `clear` ends cropping and the edited group. Locked elements are skipped unless `includeLocked`. Frames and their children are never selected together, and text editing or cropping ends when the selection changes (deferred through a microtask so a text submit can flush first). Selecting a lone element with a link or an embeddable opens the link popup through `withFollowingState`.

Clicking without dragging cycles through overlapping elements: `getSelectionCycleTarget` computes the selectable unit of each hit element (its outermost group, or the element id), and an Alt-click moves to the next unit down in z-order, wrapping. Inside an edited group the cycle stays within that group. The same rules are exposed publicly through `ExcalidrawImperativeAPI.selection` (`select`, `add`, `remove`, `clear`), documented in `packages/excalidraw/types.ts`.

### Shape drawing and multi-point shapes

Rectangle, diamond, ellipse, sticky note, and embeddable tools call `createGenericElementOnPointerDown`, which snaps the origin to the grid, finds the top frame under the pointer, builds the element with the current style state, inserts it, and stores it as `appState.newElement` so the new-element canvas can draw it while it is drag-sized. Arrows and lines call `handleLinearElementOnPointerDown`: the first click creates the element, and each further click appends a point to `appState.multiElement`. The handler finalizes the element when a click lands in the commit zone near the last committed point, when a loop closes, or when both endpoints bind to the same element from outside. `actionFinalize` is the single funnel that commits the in-progress element.

### Text

The text tool is a two-stage design. `AppTextTool.getTargetAt` answers one question — what a click at this position would do — and that answer drives the hover affordance (`appState.textToolHover`), the cursor, and the click itself, so the two can never disagree. The resolution order is a free arrow endpoint, then the text under the pointer, then an empty container near its center, then free text. A click on an empty container is armed on pointer down and resolved on pointer up: a click binds a label, a drag past the autowrap threshold creates a free fixed-width text instead.

All entry points — Enter, double-click, the tool, a drag-created text, a dropped sticky note — end in `AppText.startTextEditing`, which creates or selects the element and mounts the `textWysiwyg` contenteditable overlay. The overlay handles typing, wrapping, bound-text resizing against its container, and pasting; measurement itself lives in `@excalidraw/element` (see [text-and-fonts.md](packages--excalidraw--text-and-fonts)). A fixed-width text shows a drag handle on the interactive canvas; `textAutoResizeHandle.ts` computes its geometry and `isPointHittingTextAutoResizeHandle` is the hit test that `App.handleCanvasPointerDown` checks first.

### Freedraw

`handleFreeDrawElementOnPointerDown` creates a `freedraw` element with an initial point, `simulatePressure` derived from `event.pressure === 0.5`, and a streamline factor that depends on pointer type (mouse vs pen/touch). Points and pressures accumulate while the pointer moves; a second finger landing during a freedraw gesture discards very short strokes and finalizes longer ones. Rendering runs the points through perfect-freehand; see `packages/element/src/shape.ts`.

### Eraser, lasso, laser, and the trail engine

All four freehand tools build on `AnimatedTrail` in `packages/excalidraw/animatedTrail.ts`. The trail owns an SVG `<path>` in the editor's SVG container and a `LaserPointer` from `@excalidraw/laser-pointer`; it registers with `AnimationController` under a unique key and, on each frame, asks each trail for its stroke outline and joins them into one path `d`. `startPath`/`addPointToPath`/`endPath` bound a stroke; `cleanup` and `stop` tear the animation down.

- `EraserTrail` tests each eraser segment against visible, unlocked elements and returns the ids to erase, adding whole groups and bound text along with a hit element. Its `eraserTest` does a cheap bounds check first, then a type-specific test: inside-test for shapes that accept it, outline-segment distance for freedraw, per-segment distance for lines and arrows, and `intersectElementWithLineSegment` otherwise.
- `LassoTrail` adds `animateTrail` (a marching-dash stroke) and a fill/stroke taken from the selection color. On each point it rebuilds element line segments when the viewport changed and calls `getLassoSelectedElementIds` in `packages/excalidraw/lasso/utils.ts`, which classifies elements as enclosed or intersected depending on `boxSelectionMode`.
- `LaserTrails` holds a local trail plus one trail per collaborator, driven from each collaborator's pointer position, button state, and `pointer.tool === "laser"`.
- `DrawShapeTrail` feeds the autoshape tool. `AppDrawShape.finalize` calls `convertToShape` to recognize an element, upgrades a sketched line to an arrow when it connects two different bindable elements, inserts the element, and binds the endpoints in orbit mode (or inside→inside when the sketch sits in one shape).

### Frames, embeddables, image, crop

The frame tool calls `createFrameElementOnPointerDown`, which creates a frame at the grid point and drag-sizes it. Embeddables are created like generic shapes (`newEmbeddableElement`) and validated asynchronously, with validation status carried in `renderConfig.embedsValidationStatus`. The image tool is special: activating it opens the file picker through `onImageToolbarButtonClick`, and the placeholder `newImageElement` is inserted and resized once the file is added. Cropping is the `actionToggleCropEditor` action, which sets `appState.croppingElementId`; the crop handles are drawn by the interactive canvas and driven by the selection tool's resize path.

### Bucket fill

The bucket fill tool is a one-shot click tool: `handlePointerDown` only arms the fill, which commits in the shared pointer-up teardown and only if the interaction stayed a single-pointer click.

## Integration points

- New elements are inserted with `App.insertNewElement`, which routes into the action system and the history stack.
- Undoable mutations go through `Store.scheduleAction`; tools that mutate directly must not bypass it.
- Hosts can restrict tools with the `interaction.enabled.tools` prop and can force one with `props.activeTool` (image cannot be forced).
- `App.onPointerDown` and `onPointerUp` on the imperative API let hosts observe every gesture.
- Collaborator cursors and lasers are drawn from `appState.collaborators` (see [rendering.md](packages--excalidraw--rendering)).

## Entry points for modification

- Add a tool: add an entry to `TOOLS` in `packages/excalidraw/components/Tools.tsx`, add the branch in `App.handleCanvasPointerDown`, and implement the handler (a mixin file or a method on `App`).
- Change selection rules: `getSelectionStateForElements` and the `AppSelection` methods.
- Change text tool behavior: `AppTextTool.getTargetAt` is the single decision point.
- Add a trail-based tool: extend `AnimatedTrail` with a `fill`/`sizeMapping` and drive it from a pointer handler, following `EraserTrail`.
- Make a tool draggable from the toolbar: add it to `DRAGGABLE_TOOLS` in `App.toolDrag.ts`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/components/App.tsx` | Tool dispatch, pointer lifecycle, `createGenericElementOnPointerDown`, `handleLinearElementOnPointerDown`, `handleFreeDrawElementOnPointerDown`, `createFrameElementOnPointerDown` |
| `packages/excalidraw/components/App.selectionTool.ts` | Selection pointer-down, transform handles, alt-click cycling, `getSelectableUnit` |
| `packages/excalidraw/components/App.selection.ts` | `AppSelection`, `selectGroupsForSelectedElements` |
| `packages/excalidraw/components/App.textTool.ts` | `getTargetAt`, hover, cursor, pending center click |
| `packages/excalidraw/components/App.text.ts` | `startTextEditing`, container and bound-text queries, viewport offsets |
| `packages/excalidraw/components/App.drawshape.ts` | Sketch finalization, arrow upgrade, endpoint binding |
| `packages/excalidraw/components/Tools.tsx` | `TOOLS`, `findShapeByKey`, shortcut labels |
| `packages/excalidraw/components/App.toolDrag.ts` | `DRAGGABLE_TOOLS` and the drag-out gesture |
| `packages/excalidraw/animatedTrail.ts` | Shared trail engine |
| `packages/excalidraw/eraser/index.ts` | `EraserTrail` and `eraserTest` |
| `packages/excalidraw/lasso/index.ts`, `packages/excalidraw/lasso/utils.ts` | Lasso trail and polygon selection |
| `packages/excalidraw/laserTrails.ts`, `packages/excalidraw/drawShapeTrail.ts` | Laser and autoshape trails |
| `packages/excalidraw/wysiwyg/textWysiwyg.tsx` | Contenteditable text overlay |
| `packages/excalidraw/textAutoResizeHandle.ts` | Auto-resize handle geometry and hit test |

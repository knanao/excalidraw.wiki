# Frames and groups

Active contributors: Márk, David, Marcel

Frames are container elements that clip and own their children; groups are a non-element construct expressed as a `groupIds` list on each member. Both interact with z-order, which in Excalidraw is simply the order of the element array backed by a fractional `index` key on every element. This page covers `frame.ts`, `groups.ts`, `zindex.ts`, `fractionalIndex.ts` and the small arrangement helpers `align.ts`, `distribute.ts` and `positionElementsOnGrid.ts`.

## Purpose

- Give elements a frame owner (`frameId`) and keep the frame's children contiguous in z-order, just above the frame itself.
- Decide whether a frame clips an element, including the group case where one member is inside and another is outside.
- Model group membership, group selection, entering and leaving a group, and moving a group as a unit.
- Reorder elements for the z-index actions while respecting groups, bound text, bound arrows and frame ranges.
- Keep array order and the fractional `index` field in sync, so ordering survives reconciliation, undo and redo.

## Directory layout

```
packages/element/src/
├── frame.ts          # frame membership, clipping, name badges, reordering
├── groups.ts         # group selection, editing, duplication, bucketing
├── zindex.ts         # moveOneLeft/Right, moveAllLeft/Right, frame-aware shifting
├── fractionalIndex.ts# validation, orderByFractionalIndex, sync helpers
├── align.ts          # alignElements (start/center/end on x or y)
├── distribute.ts     # distributeElements (space between, on x or y)
├── positionElementsOnGrid.ts  # layout helper for generated element sets
├── sortElements.ts   # normalizeElementOrder, normalizeBoundElementsOrder
└── ../tests/frame.test.tsx, zindex.test.tsx, align.test.tsx,
    distribute.test.tsx, fractionalIndex.test.ts, selection.test.ts
```

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| `ExcalidrawFrameLikeElement` | `packages/element/src/types.ts` | `frame` or `magicframe`, each with `name` |
| `addElementsToFrame` | `packages/element/src/frame.ts` | Assigns `frameId` and reorders children above the frame |
| `shouldApplyFrameClip` | `packages/element/src/frame.ts` | Whether a frame clips this element, including group cases |
| `getContainingFrame` / `getTargetFrame` | `packages/element/src/frame.ts` | Current and drag-target frame for an element |
| `selectGroup` / `getSelectedElementsByGroup` | `packages/element/src/groups.ts` | Group selection and the bucketing used by align/distribute |
| `addToGroup` / `editGroupForSelectedElement` | `packages/element/src/groups.ts` | Group membership edits and entering group edit mode |
| `moveOneLeft` / `moveOneRight` / `moveAllLeft` / `moveAllRight` | `packages/element/src/zindex.ts` | The four z-index operations |
| `syncMovedIndices` / `syncInvalidIndices` | `packages/element/src/fractionalIndex.ts` | Keep `index` consistent with array order |
| `alignElements` / `distributeElements` | `packages/element/src/align.ts`, `packages/element/src/distribute.ts` | Arrangement actions, group-aware |

## How it works

```mermaid
graph TD
    DRAG["elements dragged or reordered"]
    MEM["updateFrameMembershipOfSelectedElements / addElementsToFrame"]
    ORD["getFrameChildrenInsertionIndex + zindex shift"]
    IDX["syncMovedIndices / syncInvalidIndices"]
    SCENE["Scene.replaceAllElements"]
    CLIP["shouldApplyFrameClip (render time)"]

    DRAG --> MEM
    MEM --> ORD
    ORD --> IDX
    IDX --> SCENE
    SCENE --> CLIP
```

### Frames

A frame is an element with `type: "frame"` (or `"magicframe"`) and a `name`. Membership is a single field on the child: `frameId`. Frames never nest, and a frame's children are kept directly above it in the element array — `getFrameChildrenInsertionIndex` finds the position, and `addElementsToFrame` both assigns `frameId` and moves the elements there, pulling in bound text elements along the way.

`filterElementsEligibleAsFrameChildren` decides what a frame may adopt: no frames, no children of other frames, and for grouped elements, either all members overlap the frame or none do (`omitPartialGroups` covers the partial case). `omitGroupsContainingFrameLikes` excludes any group that contains a frame anywhere in its tree, because such a group cannot be a frame child.

Clipping is resolved per element during rendering. `shouldApplyFrameClip` returns true when the element intersects the frame or contains it (the background-element case), and also when an element sits outside the frame but belongs to a group with members inside. It consults `appState.frameRendering.clip`, `isElementIntersectingFrame`, `isElementContainingFrame` and `elementOverlapsWithFrame`, and it caches group decisions in the `checkedGroups` map. Frame opacity multiplies with element opacity, which is resolved in `resolveElementRenderState` in `packages/element/src/renderElement.ts`.

Name badges come from `getDefaultFrameName` and `getFrameLikeTitle` ("Frame" or "AI Frame" when `name` is null). `updateFrameMembershipOfSelectedElements` runs after a drag and removes elements that left their frame; `getTargetFrame` picks the frame to highlight and adopt during the drag, including the case where the element and its frame are both selected. `bindElementsToFramesAfterDuplication` rewires `frameId` on copies, and `frameAndChildrenSelectedTogether` answers the selection question.

### Groups

`groupIds` is ordered deepest to shallowest. `addToGroup` inserts the new id *before* `editingGroupId` when one is set, so grouping inside an open group nests correctly; `getNewGroupIdsForDuplication` applies the same boundary when duplicating.

Selection is app state, not element state: `selectedGroupIds` is a map of group id to boolean, and `editingGroupId` marks the group whose members can be selected individually. `selectGroup` toggles a group on, requires at least two members, and fills `selectedElementIds` with every member. `selectGroupsFromGivenElements` derives the group set from a selection, trimming `groupIds` at the editing group. `isSelectedViaGroup` and `getSelectedGroupForElement` let the renderer suppress individual selection borders.

`getSelectedElementsByGroup` buckets a selection by immediate group, and is the reason align and distribute move groups as units. `editGroupForSelectedElement` enters group edit mode by setting `editingGroupId` to the element's deepest group. `getMaximumGroups` treats ungrouped elements as singleton groups and pulls in bound text so a container and its label never separate. `elementsAreInSameGroup` and `getNonDeletedGroupIds` support the UI and cleanup paths.

### Z-order

Array order is z-order: later elements paint on top. Four operations in `packages/element/src/zindex.ts` move the selection one step (`moveOneLeft`, `moveOneRight`) or all the way (`moveAllLeft`, `moveAllRight`). They share `shiftElementsAccountingForFrames`, which splits the selection into regular elements and per-frame children so that a frame child moves within its frame and a fully selected frame moves with its children. `getIndicesToMove` expands a selection to include contiguous deleted elements between selected ones, so invisible gaps do not become obstacles. `getTargetIndexAccountingForBinding` treats a container and its bound text (or a linear element and its label) as one unit. `moveArrowAboveBindable` promotes an arrow above the shape it is being drawn across, so the arrowhead stays visible.

After the array has been rearranged, `syncMovedIndices(nextElements, movedElements)` regenerates `index` values for the moved run only, using `generateNKeysBetween` from `@excalidraw/fractional-indexing`. If generation or validation fails it falls back to `syncInvalidIndices`, which fixes whatever is broken scene-wide. `orderByFractionalIndex` is the reverse direction, used during reconciliation: sort by `index`, break ties by id, and keep array order for elements without an index. `validateFractionalIndices` checks that each element's index lies between its neighbours' (and, optionally, that a bound label sits above its container), throwing `InvalidFractionalIndexError` in dev and test. See [Fractional indexing](packages--fractional-indexing) for the key format itself.

### Arrangement

`alignElements` groups the selection with `getSelectedElementsByGroup`, computes the selection's common bounding box, and translates each group so its start, centre or end edge lines up. `distributeElements` sorts groups by midpoint, then either spaces the gaps evenly or — when the required step would be negative because the groups already overlap — distributes from centre points instead, leaving the two extreme groups in place. Both call `updateBoundElements` with `simultaneouslyUpdated` set to the group so arrows re-route once per group rather than once per element. `positionElementsOnGrid` is a simpler helper used by generated layouts: it lays atomic units into a roughly square grid centred on a point, with a fixed padding, and returns new element objects via `newElementWith`.

## Integration points

- Frame membership is updated from the editor's drag end path; clipping is applied by the renderer through `shouldApplyFrameClip`, and frame grouping affects export through `packages/excalidraw/data/`.
- The z-index actions in `packages/excalidraw/actions/actionZindex.tsx` call the four `zindex.ts` functions and declare `CaptureUpdateAction.IMMEDIATELY`; see [Actions system](packages--excalidraw--actions-system).
- Align and distribute are invoked from the element actions menu and from `packages/excalidraw/components/Actions.tsx`.
- `Scene.replaceAllElements` and `Scene.insertElementsAtIndex` are the two places that call the index sync helpers, so anything that builds a new element array must keep array order meaningful.

## Entry points for modification

- Frame adoption and clipping rules: `packages/element/src/frame.ts` (`filterElementsEligibleAsFrameChildren`, `shouldApplyFrameClip`); tests in `packages/element/tests/frame.test.tsx`.
- Group selection semantics: `packages/element/src/groups.ts`; `packages/element/tests/selection.test.ts` covers selection interaction.
- Z-index behaviour: `getIndicesToMove`, `getTargetIndex`, `shiftElementsAccountingForFrames` in `packages/element/src/zindex.ts`; `packages/element/tests/zindex.test.tsx` is the reference.
- Index generation or repair: `packages/element/src/fractionalIndex.ts`, with `packages/element/tests/fractionalIndex.test.ts`.

## Key source files

| File | Why it matters |
| --- | --- |
| `packages/element/src/frame.ts` | Membership, eligibility, clipping, child ordering, name badges |
| `packages/element/src/groups.ts` | Group selection, edit mode, bucketing, duplication ids |
| `packages/element/src/zindex.ts` | The four reorder operations and their frame/binding exceptions |
| `packages/element/src/fractionalIndex.ts` | Index validation and regeneration |
| `packages/element/src/align.ts` | Alignment over grouped selections |
| `packages/element/src/distribute.ts` | Distribution, including the overlapping-groups fallback |
| `packages/element/src/positionElementsOnGrid.ts` | Grid layout for generated element sets |
| `packages/element/src/sortElements.ts` | `normalizeElementOrder` and bound-element ordering |

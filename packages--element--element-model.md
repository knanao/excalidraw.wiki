# Element model

Active contributors: Márk, David, Marcel

Every drawable thing in Excalidraw is an `ExcalidrawElement`: a plain, JSON-serializable object with a shared base and a `type` tag that selects the per-type fields. Elements are treated as immutable by callers, and the two sanctioned change paths — `mutateElement` and `newElementWith` — bump `version`, `versionNonce` and `updated` so that undo and collaboration can order concurrent edits.

## Purpose

The model exists to satisfy three constraints at once:

1. **Serializable.** `packages/element/src/types.ts` states the intent directly: an element should contain no computed data and no peer-local state, so the same list can be shared between clients.
2. **Orderable across peers.** `version` counts edits, `versionNonce` breaks ties, and `index` gives a fractional order key that survives concurrent reordering.
3. **Cheap to compare.** Element identity plus `version`/`versionNonce` is enough to decide whether a remote copy is stale, which is what `packages/excalidraw/data/reconcile.ts` does.

## Directory layout

```
packages/element/src/
├── types.ts          # the union, base type, helper types
├── newElement.ts     # per-type factories + text dimension refresh
├── mutateElement.ts  # ElementUpdate, mutateElement, newElementWith, bumpVersion
├── typeChecks.ts     # isArrowElement, isLinearElement, isBindableElement, ...
├── comparisons.ts    # hasBackground, hasStrokeStyle, canHaveArrowheads, ...
├── fractionalIndex.ts# index validation and sync
├── stickyNote.ts     # sticky-note specific fields and invariants
└── __tests__/, ../tests/  # newElement.test.ts, typeChecks.test.ts, stickyNote.test.ts
```

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| `_ExcalidrawElementBase` | `packages/element/src/types.ts` | `Readonly` base shared by every element type |
| `ExcalidrawElement` | `packages/element/src/types.ts` | Union of generic, text, linear/arrow, freedraw, image, frame, magicframe, iframe, embeddable, sticky note |
| `ElementUpdate<T>` | `packages/element/src/mutateElement.ts` | `Omit<Partial<T>, "id" \| "updated" \| "created">` — the legal patch shape |
| `mutateElement` | `packages/element/src/mutateElement.ts` | In-place patch with version stamping and cache invalidation |
| `newElementWith` | `packages/element/src/mutateElement.ts` | Returns a new object; same stamping, no cache side effects |
| `bumpVersion` | `packages/element/src/mutateElement.ts` | Version bump without any field change |
| `Ordered<T>` / `NonDeleted<T>` | `packages/element/src/types.ts` | Narrow `index: FractionalIndex` / `isDeleted: false` |
| `ElementsMap` family | `packages/element/src/types.ts` | Branded maps for id lookups, split by deleted/ordered |
| `normalizeStickyNote` | `packages/element/src/newElement.ts` | Style and geometry invariants for sticky notes |

## How it works

```mermaid
graph TD
    FACT["newElement* factories"]
    BASE["_newElementBase: defaults, id, seed, version 1"]
    MUT["mutateElement / newElementWith"]
    VER["version, versionNonce, updated"]
    CACHE["ShapeCache.delete on width/height/fileId/points"]
    ELBOW["updateElbowArrowPoints for elbow arrows"]
    SCENE["Scene.mutateElement -> triggerUpdate"]

    FACT --> BASE
    BASE --> MUT
    MUT --> VER
    MUT --> CACHE
    MUT --> ELBOW
    VER --> SCENE
```

### The base

`_ExcalidrawElementBase` in `packages/element/src/types.ts` carries:

| Field | Notes |
| --- | --- |
| `id` | Random string, unique per element |
| `x`, `y` | Scene coordinates of the element's local origin, before rotation |
| `width`, `height` | Unrotated box size |
| `angle` | Radians; rotation about the element centre |
| `strokeColor`, `backgroundColor`, `fillStyle`, `strokeWidth`, `strokeStyle`, `roughness`, `opacity`, `roundness` | Appearance |
| `seed` | Random integer seeding rough.js so a shape does not change between renders |
| `version` | Incremented on each change; used for reconciliation |
| `versionNonce` | Regenerated on each change; tie-breaker when versions match |
| `index` | Fractional order key, or `null` for an element not yet placed in the scene |
| `isDeleted` | Soft delete; deleted elements stay in the scene array for undo and collab |
| `groupIds` | Groups the element belongs to, ordered deepest first |
| `frameId` | Owning frame, or `null` |
| `boundElements` | Elements bound to this one: `{ id, type: "arrow" \| "text" }[]` |
| `updated` | Epoch ms of the last change |
| `created` | Epoch ms of creation; set once and excluded from updates |
| `link` | External link |
| `locked` | Blocks selection and editing |
| `customData` | Escape hatch for host apps |

Two of these deserve emphasis. `index` is a [fractional-indexing](packages--fractional-indexing) key: it is kept in sync with array order by `syncMovedIndices` and `syncInvalidIndices` in `packages/element/src/fractionalIndex.ts`, and it is what makes concurrent reordering deterministic. `created` is lifetime metadata, deliberately excluded from `ElementUpdate` — the comment in `packages/element/src/mutateElement.ts` explains that duplicating an element starts a new lifetime, so a repair must construct a new element rather than patch the old one.

### The union

`ExcalidrawElement` is the union of:

| Type | Extra fields |
| --- | --- |
| `selection` | none (internal marquee element) |
| `rectangle`, `diamond`, `ellipse` | none |
| `stickynote` | `baseHeight` — the height the user set; the note grows above it and never shrinks below it |
| `text` | `fontSize`, `baseFontSize`, `fontFamily`, `text`, `textAlign`, `verticalAlign`, `containerId`, `originalText`, `autoResize`, `lineHeight`, `labelPosition` |
| `line` | `points`, `startBinding`, `endBinding`, `startArrowhead`, `endArrowhead`, `polygon` |
| `arrow` | as `line` plus `elbowed`; when elbowed also `fixedSegments`, `startIsSpecial`, `endIsSpecial` |
| `freedraw` | `points`, `pressures`, `simulatePressure`, `strokeOptions` |
| `image` | `fileId`, `status`, `scale` (per-axis flip), `crop` |
| `frame`, `magicframe` | `name` |
| `iframe`, `embeddable` | iframes may carry `customData.generationData` for AI generation status |

Text is the most heavily loaded type. `originalText` preserves the unwrapped source so re-wrapping is stable, `autoResize` decides whether the box grows with the content or wraps inside a fixed width, `containerId` binds the text to a rectangle, ellipse, diamond, sticky note or arrow, and `labelPosition` is a normalized arc-length parameter (0–1) along a linear element's path so an arrow label survives midpoint insertion. `baseFontSize` is the user-picked size the sticky-note auto-fit shrinks from; read it through `getBaseFontSize` in `packages/element/src/stickyNote.ts`, because generic binding repair can detach a label without clearing the field.

Arrowheads are their own union: `Arrowhead` in `packages/element/src/types.ts` covers `arrow`, `bar`, `circle`, `circle_outline`, `triangle`, `triangle_outline`, `diamond`, `diamond_outline` and the ER-diagram cardinality markers (`cardinality_one`, `cardinality_many`, `cardinality_one_or_many`, `cardinality_exactly_one`, `cardinality_zero_or_one`, `cardinality_zero_or_many`). `ArrowheadLegacy` keeps the old `dot` / `crowfoot_*` spellings loadable.

### Immutability and versioning

`mutateElement(element, elementsMap, updates, options)` in `packages/element/src/mutateElement.ts` writes directly into the passed object (the caller casts to `Mutable`) and then stamps `version = updates.version ?? version + 1`, `versionNonce = randomInteger()`, `updated = getUpdatedTimestamp()`. It skips fields whose value is unchanged, with three exceptions: object-valued fields are always treated as changed, `scale` is compared per axis, and `points` is compared element-wise. If nothing changed it returns the same element and leaves the version alone.

Two side effects matter:

- **Elbow arrows are re-routed here.** If the element is an elbow arrow and the update touches `points` or `fixedSegments` (or is empty, the normalization case), `mutateElement` calls `updateElbowArrowPoints` and forces `angle: 0`. Callers cannot bypass routing by patching points directly.
- **The render cache is invalidated here.** A change to `width`, `height`, `fileId` or `points` calls `ShapeCache.delete(element)`, dropping the cached rough.js drawable (`packages/element/src/shape.ts`).

`newElementWith` is the functional twin: it returns `{ ...element, ...updates, version, versionNonce, updated }` and touches no cache. Use it when you need a new object — property actions, restore, history application. `bumpVersion` only stamps a version, for cases where the field set is identical but the change must still be visible to reconciliation.

### Construction

`packages/element/src/newElement.ts` provides `newElement`, `newStickyNoteElement`, `newTextElement`, `newLinearElement`, `newArrowElement`, `newFreeDrawElement`, `newImageElement`, `newFrameElement`, `newMagicFrameElement`, `newIframeElement` and `newEmbeddableElement`. All of them funnel through the private `_newElementBase`, which applies defaults from `DEFAULT_ELEMENT_PROPS` in `@excalidraw/common`, generates `id` and `seed`, sets `version: 1` and `versionNonce: 0`, and logs when coordinates or sizes exceed 1e6 (a guard against runaway geometry bugs). `newTextElement` goes further: it normalizes the text, measures it, and offsets `x`/`y` according to the alignment anchor, so the anchor point stays put as the text grows. `newStickyNoteElement` deliberately does *not* enforce minimum size — a pointer-down draft starts at 0×0 like every other tool; `normalizeStickyNoteGeometry` enforces the invariants on finalize.

## Integration points

- `Scene.mutateElement` (`packages/element/src/Scene.ts`) wraps `mutateElement` and triggers a scene update when the version changed. The editor uses it almost exclusively; direct `mutateElement` calls appear in binding repair and history application, where triggering a render would be wrong.
- `ElementsDelta` in `packages/element/src/delta.ts` imports `bindingProperties` from `packages/element/src/binding.ts` to know which fields participate in binding bookkeeping.
- Serialization lives in `packages/excalidraw/data/restore.ts`; the schema view of the same fields is in [Data models](reference--data-models).
- `packages/excalidraw/data/reconcile.ts` compares `version` and `versionNonce` to pick a winner, which is the reason both fields are stamped together. The history of these fields, and the traps around changing them, is in [Pitfalls and migrations](background--pitfalls-and-migrations).

## Entry points for modification

- New field: add it to the relevant member of the union in `packages/element/src/types.ts`, set a default in `_newElementBase` or the specific factory, and decide whether it belongs in `bindingProperties` (`packages/element/src/binding.ts`) and in `delta.ts`'s `stripIrrelevantProps`.
- New element type: add the union member, a factory, a `is*Element` check in `packages/element/src/typeChecks.ts`, and a branch in `packages/element/src/renderElement.ts`. Expect the editor's renderer and `packages/excalidraw/data/restore.ts` to need matching changes.
- Version semantics: `packages/element/src/mutateElement.ts` is the only place `version`/`versionNonce`/`updated` are written outside tests.

## Key source files

| File | Why it matters |
| --- | --- |
| `packages/element/src/types.ts` | Union, base fields, branded map types, arrowhead unions |
| `packages/element/src/newElement.ts` | Factories, defaults, text dimension helpers (`refreshTextDimensions`) |
| `packages/element/src/mutateElement.ts` | `ElementUpdate`, mutation, version stamping, cache invalidation |
| `packages/element/src/typeChecks.ts` | Runtime narrowing used everywhere else |
| `packages/element/src/stickyNote.ts` | Sticky-note fields, invariants and layout |
| `packages/element/src/fractionalIndex.ts` | `index` generation and repair |
| `packages/element/tests/newElement.test.ts` | Factory behaviour and default expectations |

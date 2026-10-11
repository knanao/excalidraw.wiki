# Complexity hotspots

Active contributors: David, Márk, Ryan

Twenty-four `.ts`/`.tsx` files in the repo exceed 1,500 lines. Size is not automatically a defect — a 2,500-line icon module is a flat list, a 5,000-line test file is a pile of scenarios — but the distribution matters, because the hand-written files below are where a single edit has the most room to break something else. Measured on 2026-10-11 with `find packages excalidraw-app examples \( -name '*.ts' -o -name '*.tsx' \) | xargs wc -l`; overall scale (213,339 lines of TypeScript, 166 test files) is on [by the numbers](by-the-numbers).

## Hand-written source: 13 files over 1,500 lines

| File | Lines | Purpose | Why it is that size |
| --- | --- | --- | --- |
| `packages/excalidraw/components/App.tsx` | 11,438 | Editor core: one React class holding the scene, store, canvases, pointer and keyboard handling | One class (`App`, line 579) with roughly 60 methods and 98 imports; every interaction routes through it |
| `packages/element/src/binding.ts` | 3,234 | Arrow-to-shape binding: which element an endpoint attaches to, offsets, focus paths | 57 top-level declarations, including five named strategy variants (`bindingStrategyForElbowArrowEndpointDragging`, `..._simple`, `..._complex`, and two `getBindingStrategyForDraggingBindingElementEndpoints_*`) with a dispatcher that picks between them |
| `packages/element/src/linearElementEditor.ts` | 2,856 | Point-level editing of lines and arrows: hit testing, segment and point operations | A single `LinearElementEditor` class (line 143) carrying every point operation |
| `packages/excalidraw/components/icons.tsx` | 2,593 | Inline SVG icon components built with a `createIcon` factory | 203 `createIcon` calls spread over 209 exports; repetitive markup, no branching logic |
| `packages/element/src/elbowArrow.ts` | 2,304 | Routing of elbow (orthogonal) arrows around obstacles | Routing plus its A\* search (a `BinaryHeap` at line 1544) plus point validation (`validateElbowPoints`, line 2293) in one module |
| `packages/excalidraw/actions/actionProperties.tsx` | 2,302 | Property-panel actions: stroke, background, fill style, stroke width, font, and the rest | 16 `register<...>({...})` action definitions, each with its own predicate, form UI, and per-element-type behavior |
| `packages/element/src/delta.ts` | 2,213 | Delta computation behind the store, reconciliation, and undo/redo | Three classes (`Delta` 77, `AppStateDelta` 526, `ElementsDelta` 1034) that encode the incremental-update contract; 7 markers, 3 of them referencing `#7348` |
| `packages/excalidraw/renderer/interactiveScene.ts` | 2,166 | The overlay canvas: selection boxes, binding highlights, transform handles, focus points | Roughly 2,000 lines of module-private render helpers; the exported `renderInteractiveScene` is a nine-line wrapper at line 2158, and one helper (`renderBindingHighlightForBindableElement_complex`) spans lines 525-859 |
| `packages/element/src/bucketFill.ts` | 1,918 | Bucket fill: region matching, curve/polygon geometry, and the fill routine | Tolerance constants and low-level segment, cell, and interval math sit in the same file as the fill entry points |
| `packages/excalidraw/types.ts` | 1,641 | Shared editor types: `AppState`, the imperative API, pointer types | 72 exported type and interface declarations in one file, with 20 imports |
| `packages/element/src/resizeElements.ts` | 1,594 | Resize and rotate transforms, single and multi-element | Eight top-level functions covering the full gesture matrix (proportional, flipped, snap-to-angle, bound text) |
| `packages/element/src/bounds.ts` | 1,571 | Bounding boxes, hit regions, overlap and containment math | 26 top-level declarations; 4 markers, including two "TODO: Implement this" at lines 669 and 671 and "TODO reuse shape.ts" at line 911 |
| `packages/excalidraw/components/App.selectionTool.ts` | 1,501 | `AppSelectionTool`, extracted from `App` in #12258 | One class (line 90) holding the whole selection gesture: drag, resize, rotate, box selection |

Only two of these have visible decomposition in flight: `App.tsx` (16 `App.*.ts` siblings, 7,717 lines, described on [App class architecture](packages--excalidraw--app-class)) and, indirectly, `delta.ts`, where the `#7348` markers describe the in-flight store migration rather than size. `binding.ts`, `elbowArrow.ts`, and `interactiveScene.ts` are the most self-contained candidates: each has an obvious internal seam (strategy variant, routing versus search, overlay concern) and no other module depending on its internals.

## Test files: 10 files over 1,500 lines

| File | Lines | Subject |
| --- | --- | --- |
| `packages/excalidraw/tests/history.test.tsx` | 5,308 | Undo/redo contract; its snapshot (`packages/excalidraw/tests/__snapshots__/history.test.tsx.snap`) is 23,011 lines |
| `packages/excalidraw/wysiwyg/textWysiwyg.test.tsx` | 3,593 | The WYSIWYG text overlay |
| `packages/element/tests/bucketFill.test.ts` | 2,272 | Bucket-fill regions |
| `packages/excalidraw/tests/lasso.test.tsx` | 2,222 | Lasso selection |
| `packages/element/tests/linearElementEditor.test.tsx` | 2,062 | Point-level line and arrow editing |
| `packages/excalidraw/tests/selection.test.tsx` | 2,031 | Selection behaviors, including box selection |
| `packages/element/tests/zindex.test.tsx` | 1,698 | Z-order and fractional indexing |
| `packages/excalidraw/tests/interactivity.test.tsx` | 1,648 | Pointer interaction scenarios |
| `packages/excalidraw/tests/data/restore.test.ts` | 1,597 | Restoring persisted and imported scenes |
| `packages/element/tests/resize.test.tsx` | 1,560 | Resize transforms, including two tests disabled pending other fixes |

Across the repo there are 166 test files holding 125,036 lines, plus 55,742 lines of checked-in snapshots. Large test files here reflect the number of interaction permutations a whiteboard has to cover; they are not cleanup targets in the same sense as the source files above, though the ones carrying skipped or "known wrong" expectations (see [todos and fixmes](cleanup-opportunities--todos-and-fixmes)) repay attention.

## Generated and machine-written files

One file in the top 24 is generated: `packages/excalidraw/subset/woff2/woff2-bindings.ts` (4,051 lines), the emscripten binding for the woff2 encoder, carrying `// @ts-nocheck` and `/* eslint-disable */` at the top. Its siblings `packages/excalidraw/subset/woff2/woff2-wasm.ts` and `packages/excalidraw/subset/harfbuzz/harfbuzz-wasm.ts` are marked "GENERATED CODE -- DO NOT EDIT!", and the three files under `packages/excalidraw/fonts/*/index.ts` are generated by `cn-font-split@5.2.2`. None of them belongs on a refactor list.

No stylesheet crosses 1,500 lines: the largest is `packages/excalidraw/css/styles.scss` at 1,082 lines, followed by `packages/excalidraw/components/TTDDialog/TTDDialog.scss` at 742.

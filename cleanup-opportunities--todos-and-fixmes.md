# Todos and fixmes

Active contributors: David, Márk, Ryan

The repo carries 112 `TODO`/`FIXME`/`HACK` markers in 62 TS/TSX files: 97 `TODO`, 16 `FIXME`, 1 `HACK`. Most are ordinary deferred work; a handful are old enough, or reference machinery removed long ago, that they should be read as archaeology rather than a plan. Counted on 2026-10-11 with `rg -o '\b(TODO|FIXME|HACK)\b' -g '*.{ts,tsx}'` (case-sensitive word match) — this is also the command logged on [by the numbers](by-the-numbers), which reports 74 files; a case-insensitive file scan returns exactly 74, while the case-sensitive one returns 62.

## Where the markers sit

| Area | Markers |
| --- | --- |
| `packages/excalidraw` | 59 |
| `packages/element` | 40 |
| `packages/math` | 5 |
| `packages/common` | 4 |
| `packages/utils` | 1 |
| `excalidraw-app` | 2 |
| `examples/with-script-in-browser` | 1 |

26 of the 112 are inside test files (10 files), so 86 sit in shipping code. The densest single file is `packages/excalidraw/tests/flip.test.tsx` with 9, most of them the same sentence repeated once per test ("elements with curve outside minMax points have a wrong bounding box!!!").

## Clusters

**The `#7348` delta/store migration.** 10 references across three files: `packages/element/src/delta.ts` (lines 728, 1424, 2025), `packages/excalidraw/actions/actionFinalize.tsx` (156, 300, 415), and `packages/excalidraw/tests/history.test.tsx` (2370, 3673, 3776, 4449). These describe an unfinished design — the incremental store records some state it should not, and some rebinding it would rather not do — so they are not stale; they are the honest edge of an in-flight migration ([pitfalls and migrations](background--pitfalls-and-migrations)).

**Element store and capture.** `packages/element/src/store.ts` (109, 434, 980, 981), `packages/element/src/sizeHelpers.ts:58`, and the `actionFinalize.tsx` entries above. `store.ts:109` sits on `scheduleCapture` and says the quiet part on record: "Suspicious that this is called so many places. Seems error-prone."

**Point-tuple migration in `packages/math`.** `packages/math/src/point.ts` (26, 30, 169) and `packages/math/src/types.ts` (42, 60) all point at the same migration: "remove the overload once we migrate to using Point tuples everywhere". Five markers, one destination.

**Recently extracted App subsystems.** The `App.*.ts` modules pulled out of `packages/excalidraw/components/App.tsx` in 2026 carry their own debt now: `packages/excalidraw/components/App.clipboard.ts:111` ("TODO: Cover with tests"), `App.text.ts:318, 841`, `App.selectionTool.ts:568, 1203`. `App.tsx` itself is down to two markers (701, 6147).

**Known-wrong or disabled tests.** `packages/excalidraw/tests/selection.test.tsx:1660, 1683` (memory leak if pointer-up never fires), `packages/element/tests/zindex.test.tsx:1322, 1325` ("FIXME incorrect, should put F1_1 after R3"), `packages/element/tests/resize.test.tsx:737, 753` (tests disabled pending text flip and center-resize fixes), `packages/element/tests/linearElementEditor.test.tsx:1400` ("TODO fix #7029 and rewrite this test").

## The most interesting 15

| Location | Marker | Reading |
| --- | --- | --- |
| `packages/excalidraw/data/types.ts:31` | "@deprecated #6213 TODO remove 23-06-01" | Stale: 3+ years past its own date, on `LegacyAppState.isSidebarDocked` |
| `excalidraw-app/App.tsx:449` | "TODO maybe remove this in several months (shipped: 24-03-11)" | Stale-ish: about two and a half years on, guarding the library `migrationAdapter` in `useHandleLibrary` |
| `packages/excalidraw/types.ts:1003` | "@TODO come with better API before v0.18.0" | Deadline passed: the packages are at 0.18.0 |
| `packages/element/src/elbowArrow.ts:995, 1059` | "Remove this once Scene.getScene() is removed" | Stale: no `getScene()` exists anywhere in the repo any more |
| `packages/element/src/selection.ts:70` | "TODO remove (this flag is effectively unused AFAIK)" | Verified: all six call sites of `getElementsWithinSelection` pass `false` explicitly, so the `true` default is dead |
| `packages/element/src/frame.ts:815` | "this a huge bottleneck for large scenes, optimise" | Actionable performance work, above `isElementInFrame` |
| `packages/element/src/positionElementsOnGrid.ts:6` | "TODO rewrite (mostly vibe-coded)" | The module's only marker and a verdict on the whole file |
| `packages/excalidraw/components/App.clipboard.ts:111` | "TODO: Cover with tests" | Actionable now, in a module extracted in #12197 |
| `packages/excalidraw/data/restore.ts:586` | "we should not do this since it breaks sync / versioning ... (deletion isn't recorded)" | Describes a correctness gap, not cosmetics |
| `packages/excalidraw/components/App.selectionTool.ts:1203` | "HACK: Disable transform handles for linear elements on mobile ..." | The repo's only `HACK`; a deliberate limitation with a stated exit |
| `packages/excalidraw/components/App.tsx:701` | "this is a hack and we should ideally unify touch and pointer events" | Long-standing; touches the event layer that everything else sits on |
| `packages/math/src/point.ts:26, 30` | "remove the overload once we migrate to using Point tuples everywhere" | Migration marker with a clear exit condition |
| `packages/excalidraw/wysiwyg/textWysiwyg.test.tsx:652` | "FIXME too flaky. No one knows why." | Honest flake, unresolved |
| `packages/excalidraw/actions/actionFinalize.tsx:415` | "we should not capture everything, but if we don't, it leads to inconsistencies -> revisit" | Needs a decision, not a patch |
| `packages/excalidraw/tests/history.test.tsx:2975` | "TODO mark with 'noncritical' tag once we migrate to vitest 4" | Tied to the runner upgrade, see [dependency freshness](cleanup-opportunities--dependency-freshness) |

Smaller oddities worth a glance while in the area: `packages/element/tests/sortElements.test.ts:384` is a bare `// TODO` with nothing after it, and `packages/excalidraw/subset/harfbuzz/harfbuzz-loader.ts:18` and `packages/excalidraw/subset/woff2/woff2-loader.ts:30` are the same sentence ("consider adding support for fetching the wasm from an URL") duplicated in two loaders.

## How to read them

Three rough buckets. **Stale** — markers whose subject no longer exists or whose date has passed by years: the two dated ones, the `Scene.getScene()` pair, the `excalidraw/types.ts` pre-0.18 API note, and the unused selection flag. These can be deleted or the code they guard removed with normal review. **Actionable** — a named fix with a clear exit: `frame.ts:815`, `App.clipboard.ts:111`, the disabled tests, the duplicated wasm-loader note. These are the cheapest wins. **Design debt** — the `#7348` cluster, `store.ts:109`, `restore.ts:586`, `actionFinalize.tsx:415`: deleting the comment would only hide the problem, and each needs a maintainer decision about the delta/store contract before the code moves.

One number for calibration: `packages/excalidraw` holds 59 of the markers, but spread across 31 of its 470 TS/TSX files. `packages/element` holds 40 across 21 of its 84 files, a quarter of the package — the foundation extracted last is also the one still carrying the most unresolved questions.

# Cleanup opportunities

Active contributors: David, Márk, Ryan

This section is an inventory of the work the codebase has already acknowledged is unfinished: oversized files, TODO markers that have outlived their deadlines, paths that no longer lead anywhere, and dependency pins that have drifted behind copies already resolved in the lockfile. Everything below was measured against the working tree on 2026-10-11 with the commands recorded in [by the numbers](by-the-numbers); nothing here is a memory of how the code used to look.

## What is in this section

**Complexity hotspots** ([complexity-hotspots.md](cleanup-opportunities--complexity-hotspots)) — 24 `.ts`/`.tsx` files run past 1,500 lines. Ten of them are test files and one is generated WASM binding code, which leaves 13 hand-written sources. `packages/excalidraw/components/App.tsx` accounts for 11,438 of those lines; the largest hand-written file after it is `packages/element/src/binding.ts` at 3,234. No stylesheet crosses the threshold (`packages/excalidraw/css/styles.scss` is the largest at 1,082 lines).

**Todos and fixmes** ([todos-and-fixmes.md](cleanup-opportunities--todos-and-fixmes)) — 112 markers in 62 TS/TSX files (97 `TODO`, 16 `FIXME`, 1 `HACK`), 26 of them inside test files. The clusters are the delta/store migration tracked as issue `#7348`, the element-store capture TODOs in `packages/element/src/store.ts`, and the point-tuple migration in `packages/math`. The oldest marker carries a removal deadline of 2023-06-01.

**Dead ends** ([dead-ends.md](cleanup-opportunities--dead-ends)) — the pre-commit hook has been commented out since January 2023; `yarn build-node` in `excalidraw-app` points at a directory that does not exist; the node-canvas build script depends on `react-scripts`, which is declared nowhere in the repo; `getSceneVersion` is marked deprecated and still called eight times by the app; two declared devDependencies have no references at all.

**Dependency freshness** ([dependency-freshness.md](cleanup-opportunities--dependency-freshness)) — 141 dependency declarations covering 107 unique packages across 11 `package.json` files. Several exact pins are older than versions already resolved in `yarn.lock` (esbuild, roughjs, sass, nanoid), the toolchain still carries Jest-era packages, and four imports inside `packages/common` resolve only because `packages/excalidraw` declares them and Yarn hoists.

## The repo's own cleanup effort

This is not a backlog nobody has touched. The largest file in the repo has been shrinking in steps through 2026: duplication moved into `packages/excalidraw/components/App.duplicate.ts` (#12125), text editing into `packages/excalidraw/components/App.text.ts` (#12195), the clipboard into `packages/excalidraw/components/App.clipboard.ts` (#12197), and the selection tool into `AppSelectionTool` in `packages/excalidraw/components/App.selectionTool.ts` (#12258 — the newest commit on `master` at collection time). Sixteen `App.*.ts`/`App.*.tsx` siblings now total 7,717 lines; the layout and the per-file ownership rules are documented on [App class architecture](packages--excalidraw--app-class).

The package split is the same story one level up: `packages/element`, `packages/math`, and the rest were carved out of a single package between 2023 and 2026, and the extraction is not finished — `packages/common` still imports types back from `packages/element`. The dependency graph and its remaining cycles are in [Packages](packages); the migration mechanics are in [Pitfalls and migrations](background--pitfalls-and-migrations).

## How to use these pages

Each page separates what was verified against the tree from what needs a second look before anyone deletes code. Markers, dead paths, and unreferenced declarations are recorded with file and line references; the judgement calls — which TODO is stale and which one describes a half-finished design — are marked as such rather than blended in. Build, lint, and test mechanics live in [Tooling](how-to-contribute--tooling); the commit history that produced these shapes is in [Lore](lore).

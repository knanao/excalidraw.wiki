# Fun facts

A handful of oddities from the repo, each verified against the code (paths cited) rather than remembered from blog posts. The eras behind them are in [lore](lore).

## "I'm not a pretzel!"

If excalidraw.com detects that it is embedded inside itself, it refuses. The self-embedding guard in `excalidraw-app/App.tsx:897` renders a single centered heading: `<h1>I'm not a pretzel!</h1>`. The comment above it explains the thinking: browsers generally prevent infinite self-embedding, but not always, and while the app avoids whitelisting its own origin, this serves as an additional guard.

## Almost two megabytes of WebAssembly living in .ts files

`packages/excalidraw/subset/woff2/woff2-wasm.ts` is 972,017 bytes. `packages/excalidraw/subset/harfbuzz/harfbuzz-wasm.ts` is 789,957 bytes. Both are base64-encoded wasm binaries — from the `fonteditor-core` and `harfbuzzjs` packages respectively — inlined as TypeScript source by `scripts/buildWasm.js`, and both open with the banner "GENERATED CODE -- DO NOT EDIT!". They feed the editor's in-browser font subsetting pipeline, which is also why `packages/excalidraw/fonts/Xiaolai/index.ts` is a 121,886-byte file that hand-rewrites `@font-face` rules into TypeScript using the FontFace API.

## The first commit is two lines, and the oldest code still shipping

The repo's opening commit (2020-01-01) is titled "Initial commit" and adds only a README. A second commit, also titled "Initial commit", arrives the same day with the actual app: a Create React App `package.json` (React 16.12, `react-scripts` 3.0.1, `roughjs` 3.1.0), `src/index.js`, and `public/FG_Virgil.ttf` — a 122,844-byte handwritten font checked in before the editor could undo anything (`packages/excalidraw/history.ts`, checked in 2020-01-06).

Of what shipped next, `packages/element/src/zindex.ts` is the great survivor: added on 2020-01-03 as `src/zindex.ts`, three days into the project's existence, it has outlasted every restructure since, along with a test from the start (`packages/element/tests/zindex.test.tsx`). The App component is nearly as old — the file lineage of `packages/excalidraw/components/App.tsx` begins as `src/index.tsx` on 2020-01-03. It is now 11,438 lines long, meaning this one file is bigger than the entire `excalidraw-app` package (~7,056 lines of TS/TSX/CSS combined).

## The fonts have stories

- **Virgil** — the original handwritten font, shipped in the initial commit as `public/FG_Virgil.ttf`; still bundled today at `packages/excalidraw/fonts/Virgil/`.
- **Excalifont** — arrived 2024-07-25 with the font picker (#8012) and is now the default (`DEFAULT_FONT_FAMILY` in `packages/common/src/constants.ts`).
- **Xiaolai** — added 2024-10-17 with first-class CJK support (#8530) as 209 separately split woff2 subsets, generated with an online font splitter and wired into the codebase by hand.

## One 527-line package, four fading features

`@excalidraw/laser-pointer` — 527 lines across `packages/laser-pointer` — powers more of what you see on canvas than its name suggests. The laser pointer (`packages/excalidraw/laserTrails.ts`, MVP 2023-10-05), the eraser's fading sweep (`packages/excalidraw/eraser/`), lasso selection (`packages/excalidraw/lasso/`, 2025-04-07), and the shape-drawing preview trail (`packages/excalidraw/drawShapeTrail.ts`) all render through the same `AnimatedTrail` wrapper (`packages/excalidraw/animatedTrail.ts`). Since 2026-06-24 (#11507) even freedraw itself draws through the engine (`packages/element/src/shape.ts`). A presentation pointer quietly became the freehand drawing engine.

## TODO archaeology

Two comments have outlived their own deadlines by years:

- `packages/excalidraw/data/types.ts:31` — "@deprecated #6213 TODO remove 23-06-01". Removal was scheduled for June 2023; it is still shipping in October 2026.
- `excalidraw-app/App.tsx:449` — "// TODO maybe remove this in several months (shipped: 24-03-11)". The several months currently stand at about two and a half years.

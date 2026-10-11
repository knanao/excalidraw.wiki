# Lore

Excalidraw's git history begins on New Year's Day 2020 and has since accumulated 4,121 commits, from a two-line README to a multi-package monorepo. The shape of that history is unusually legible: a frantic first year of prototyping in public, two years of turning the app into a product, and then a long, deliberate unbundling that is still going on. This page tells the story; the raw numbers live in [by-the-numbers](by-the-numbers), the migration mechanics in [pitfalls and migrations](background--pitfalls-and-migrations), and the oddities in [fun facts](fun-facts). (This checkout is the `knanao/excalidraw` fork, but everything below is the shared upstream `excalidraw/excalidraw` history.)

## Eras

### 2020: birth and viral growth

The editor went from nothing to feature-complete-feeling in weeks, and the commit log shows it.

- 2020-01-01 — the first "Initial commit" adds a README and nothing else. A second commit, also titled "Initial commit", arrives the same day with the actual app: a Create React App (React 16.12, react-scripts 3.0.1), `roughjs` 3.1.0 for the hand-drawn rendering, and `public/FG_Virgil.ttf` — the Virgil font that set the look before the editor had anything else. PR #1, "Add selection", lands that same day.
- 2020-01-03 — `src/zindex.ts` arrives with its own test (today `packages/element/src/zindex.ts`), and `src/index.tsx`, the file that becomes the App component, is checked in (renamed 2020-01-05).
- 2020-01-06 — `packages/excalidraw/history.ts` brings undo/redo, six days into the project's life.
- 2020-10-04 — collaboration rooms get server-side persistence via Firebase (#2188), backed by the `excalidraw-room-persistence` project in `firebase-project/` (see `firebase-project/.firebaserc`). The commit title suggests rooms existed before this only in-memory.
- 2020-10-25 — the app code is split from the library code for the first time, into `src/excalidraw-app` (#2272); 2020-12-05 the collaboration logic is factored out of the app entirely (#2313).
- The year ends with 1,509 commits — about 37% of everything the repo contains, ever. The most likely reading is that the app took off almost immediately and a small team shipped against a fast-growing audience, though the commit log itself only proves the pace, not the cause.

### 2021-2022: collaboration, Plus, and docs

The commit rate halves (879 in 2021, 518 in 2022), and the work turns from features to product.

- 2021-06-01 — the first Excalidraw Plus tie-in: export to JSON for the paid product (#3678). The go-to-Plus button follows 2022-05-18 (#5202).
- 2022-03-11 — the eraser tool ships (#4887).
- 2022-07-26 — Docusaurus documentation lands (#5482) and is renamed to `dev-docs/` the same day (#5487).

### 2023: the Vite migration and the monorepo restructure

- 2023-07-26 — "build: Migrate to Vite" (#6713) lands and is reverted the very same day (#6814). The migration succeeds one day later, 2023-07-27 (#6818).
- 2023-09-21 — the app moves out of `src/` to a top-level `excalidraw-app/` (#6987), the physical marker of the app/package split.
- 2023-10-05 — the laser pointer tool MVP (#6739), later the seed of an entire shared engine.
- 2023-12-07 — the app gets its own `package.json` (#7021).
- 2023-12-12 — "decouple package deps and introduce yarn workspaces" (#7415) makes the repo the monorepo it is today: `packages/utils` appears in that commit, `packages/excalidraw/snapping.ts` moves with it, and the `@excalidraw/mermaid-to-excalidraw` dependency arrives. The year totals 414 commits.

### 2024-2025: extracting the core packages

- 2024-04-04 — fractional indexing lands (#7359); its vendored Rocicorp package follows in 2026.
- 2024-06-11 — mermaid support as users know it: paste-as-mermaid (#8116) adds `packages/excalidraw/mermaid.ts`.
- 2024-07-25 — the font picker (#8012) introduces Excalifont, which becomes the default font (`packages/common/src/constants.ts`).
- 2024-09-03 — `packages/math` is extracted.
- 2024-10-17 — first-class CJK support with the Xiaolai font (#8530).
- 2025-02-28 — v0.18.0 releases (#9127), removing the old `types/` deep import paths.
- 2025-03-26 — `packages/common` and `packages/element` are extracted; the element model finally leaves the editor package.
- 2025-04-07 — lasso selection (#9169); 2025-04-16 the eraser's fading-trail module gets its own directory.
- 2025-06-30 — the first multi-package release (#9698). Release automation lives in `scripts/release.js`; the changelog in `packages/excalidraw/CHANGELOG.md`.
- The years total 302 and 264 commits.

### 2026: consolidation and fresh subsystems

- 2026-01-15 — TextToDiagram v2 (#10530); 2026-02-26 the `charts/` subsystem appears; 2026-03-05 the mermaid code editor (#10897).
- 2026-05-04 — `packages/fractional-indexing`, vendored Rocicorp code under CC0.
- 2026-06-24 — `@excalidraw/laser-pointer` becomes its own package (#11507), and freedraw itself is rewritten on top of it.
- 2026-07-05 and 2026-07-14 — embedding control deepens with the `interaction`/`ui` props (#11605) and the controlled `activeTool` prop (#11665).
- Unreleased per the changelog: sticky notes (September 2026, #12064), wheel-button zoom with the `inputDevice` preference (2026-09-13), and the Selection API (2026-10-10, #12258), which moves selection out of `App` into the `@excalidraw/element` Scene/Store.
- 235 commits through mid-October 2026, the lowest yearly pace yet — but the individual PRs are visibly larger and denser than anything from the early years, which appears to reflect a deliberate shift toward bigger, reviewed changes.

## Longest-standing features

- **Rough.js rendering.** `roughjs` 3.1.0 sits in the first `package.json` (2020-01-01); today it is `roughjs` 4.6.4 in `packages/excalidraw/package.json`, still drawing every wobbly stroke. The core visual identity has had one dependency for the whole life of the project.
- **The z-index module.** `src/zindex.ts` (2020-01-03) survives as `packages/element/src/zindex.ts`, test and all.
- **The App component.** The file lineage of `packages/excalidraw/components/App.tsx` begins as `src/index.tsx` on 2020-01-03 and has been renamed and split many times; at 11,438 lines it is still the repo's largest source file.
- **Undo/redo.** `packages/excalidraw/history.ts` has carried it since 2020-01-06.
- **Virgil.** Bundled since the initial commit, still shipped at `packages/excalidraw/fonts/Virgil/` even after Excalifont replaced it as the default (2024-07-25).

## Major rewrites

- **The app/package split**, in four steps: app code into `src/excalidraw-app` (2020-10-25, #2272), out to top-level `excalidraw-app/` (2023-09-21, #6987), its own `package.json` (2023-12-07, #7021), then workspaces (#7415, 2023-12-12).
- **CRA to Vite**, including a same-day attempt-and-revert (2023-07-26, #6713/#6814) before the successful migration (2023-07-27, #6818).
- **Package extraction**, one domain at a time out of `packages/excalidraw`: utils 2023-12-12, math 2024-09-03, common and element 2025-03-26, fractional-indexing 2026-05-04, laser-pointer 2026-06-24.
- **Selection decomposition** (2026-10-10, #12258): the last big App-bound domain, selection, moves into `@excalidraw/element` and gains a public API (`excalidrawAPI.selection`).

## Growth trajectory

| Year | Commits |
| --- | --- |
| 2020 | 1,509 |
| 2021 | 879 |
| 2022 | 518 |
| 2023 | 414 |
| 2024 | 302 |
| 2025 | 264 |
| 2026 | 235 (through mid-October) |

2020 alone holds roughly 37% of all commits. The trend reads as heavy early prototyping that matured into slower, larger, better-planned changes; the one-line commit messages of 2020 give way to paragraph-long changelog entries by 2026. That interpretation is inference, but the direction is not.

## Deprecated and replaced

- `getSceneVersion` is deprecated in favor of `hashElementsVersion` (`packages/element/src/index.ts`), its own docstring calling it unsafe.
- v0.18.0 (2025-02-28) removed the `types/`-prefixed deep import paths; `packages/excalidraw/README.md` still carries the mapping table for downstream users.
- The CRA-era service worker was replaced by `vite-plugin-pwa` (2023-07-27). `public/service-worker.js` survives as a self-destructing tombstone: it unregisters itself and reloads the page so pre-Vite installs flush their old worker.
- `excalidraw-app/data/index.ts` keeps `legacy_decodeFromBackend` as a fallback for the old binary share-link format.
- Two TODOs double as archaeology: `packages/excalidraw/data/types.ts` says "@deprecated #6213 TODO remove 23-06-01" — over three years past its own deadline — and `excalidraw-app/App.tsx` says "TODO maybe remove this in several months (shipped: 24-03-11)".

For the technical how-to behind these transitions, see [pitfalls and migrations](background--pitfalls-and-migrations).

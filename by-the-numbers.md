# By the numbers

Data collected on 2026-10-11.

## Size

The repo is a Yarn workspace with 10 packages: the `@excalidraw/excalidraw` library in `packages/excalidraw`, six support packages under `packages/` (`element`, `common`, `math`, `utils`, `laser-pointer`, `fractional-indexing`), the `excalidraw-app` shell that runs excalidraw.com, and two integration examples (`examples/with-nextjs`, `examples/with-script-in-browser`).

TypeScript is the working language. The eight source areas hold 213,339 lines of `.ts`/`.tsx` across 664 files:

```mermaid
%%{init: {"xychart": {"chartOrientation": "horizontal"}}}%%
xychart-beta
    title "TS/TSX lines by package"
    x-axis ["excalidraw", "element", "excalidraw-app", "common", "math", "utils", "laser-pointer", "fractional-indexing"]
    y-axis "Lines" 0 --> 140000
    bar [136985, 59188, 7056, 4891, 3125, 1245, 527, 322]
```

| Area | TS/TSX lines | Files |
| --- | --- | --- |
| `packages/excalidraw` | 136,985 | 470 |
| `packages/element` | 59,188 | 84 |
| `excalidraw-app` | 7,056 | 42 |
| `packages/common` | 4,891 | 27 |
| `packages/math` | 3,125 | 26 |
| `packages/utils` | 1,245 | 8 |
| `packages/laser-pointer` | 527 | 5 |
| `packages/fractional-indexing` | 322 | 2 |

The shape matters more than the total: `packages/excalidraw` plus `packages/element` are 92% of the TypeScript, and the library package alone is almost two-thirds of it. The small packages are honest about their scope — `math` is 26 files of geometry, `fractional-indexing` is 2 files.

Around the TypeScript sit 84 `.scss` files and 58 locale JSONs in `packages/excalidraw/locales/`. The source locale, `en.json`, has 635 leaf string keys; Crowdin pushes translations of it back out to the other 57 files (see `crowdin.yml`). Tests account for another 142 files (56 `.test.ts`, 86 `.test.tsx`). Coverage floors are set in `vitest.config.mts` at 60% lines, 70% branches, 63% functions, and 60% statements.

## Activity

4,121 commits, from the first on 2020-01-01 ("Initial commit") to the newest at collection time on 2026-10-10.

```mermaid
xychart-beta
    title "Commits per year (2026 through Oct 10)"
    x-axis ["2020", "2021", "2022", "2023", "2024", "2025", "2026"]
    y-axis "Commits" 0 --> 1600
    bar [1509, 879, 518, 414, 302, 264, 235]
```

More than a third of all commits landed in the 2020 launch year. Since then the curve flattens into a steady cadence: the last three full years sit between 264 and 414 commits, and 2026's 235 through mid-October puts it on pace for roughly 300. Monthly totals in 2026 ranged from 7 (April) to 38 (January, July, and September).

Churn over the last 90 days (90 commits) concentrated here:

| File | Touches | What it is |
| --- | --- | --- |
| `packages/excalidraw/components/App.tsx` | 48 | The main editor component; most editor changes route through it |
| `packages/excalidraw/types.ts` | 34 | Central shared types — `AppState`, editor API surface, pointer types |
| `packages/excalidraw/locales/en.json` | 14 | Source locale; every user-facing feature adds strings |
| `packages/excalidraw/css/styles.scss` | 13 | Main stylesheet for the editor UI |
| `packages/excalidraw/tests/__snapshots__/history.test.tsx.snap` | 12 | Generated undo/redo snapshots |
| `packages/excalidraw/tests/__snapshots__/regressionTests.test.tsx.snap` | 11 | Generated regression snapshots |
| `packages/excalidraw/wysiwyg/textWysiwyg.tsx` | 10 | The text-editing overlay |
| `packages/excalidraw/data/restore.ts` | 9 | Rebuilds a scene from saved or imported data |

Past these eight, the rest of the top twelve is snapshots, test files, and the CHANGELOG — generated or bookkeeping files rather than source. Real source churn is therefore even more concentrated in `App.tsx` and `types.ts` than the table shows. The history behind the commit curve is in [lore](lore).

## Bot-attributed commits

907 of the 4,121 commits (22%) were authored by a bot account: `dependabot[bot]` 605, `dependabot-preview[bot]` 232, `Excalidraw Bot` 70. A further 810 commit bodies carry a dependabot `Co-authored-by` trailer, mostly from squash-merged dependency PRs counting the same work a second way.

The caveat: this number only sees attribution trails — the author field and co-author trailers. AI assistance that never leaves a trail, such as suggestions accepted inline in an editor, is invisible to git. So 22% is a floor on automated work, not a ceiling, and it says nothing about who reviewed or wrote the remaining 78%. This page reports no per-person numbers by design; the bot share is included only because it splits machine from human in aggregate.

## Complexity

The largest files, and why they are that size:

| File | Lines | Why it's large |
| --- | --- | --- |
| `packages/excalidraw/components/App.tsx` | 11,438 | Main editor component: canvas and pointer event handling, action routing, glue between subsystems. Recent work is extracting pieces from it — the selection tool moved out in #12258. |
| `packages/excalidraw/tests/history.test.tsx` | 5,308 | Undo/redo test suite. Test file. |
| `packages/excalidraw/subset/woff2/woff2-bindings.ts` | 4,051 | WASM bindings for the woff2 encoder used to subset fonts on export. Generated, checked in with `@ts-nocheck`. |
| `packages/excalidraw/wysiwyg/textWysiwyg.test.tsx` | 3,593 | Tests for the text editor overlay. Test file. |
| `packages/element/src/binding.ts` | 3,234 | Arrow-to-element binding: which shape an arrow end attaches to, offsets, focus paths. |
| `packages/element/src/linearElementEditor.ts` | 2,856 | Point-level editing of lines and arrows: hit testing, segment and point operations. |
| `packages/excalidraw/components/icons.tsx` | 2,593 | Inline SVG icon components; repetitive markup, little logic. |
| `packages/element/src/elbowArrow.ts` | 2,304 | Routing of elbow (orthogonal) arrows around shapes. |

Two of the eight are test files and one is generated, so excluding those, the largest hand-written non-`App.tsx` file is `binding.ts` at 3,234 lines. `App.tsx` is the outlier, which matches the churn table and the ongoing extraction effort.

Average file size by area:

| Area | Lines per file |
| --- | --- |
| `packages/element` | 704 |
| `packages/excalidraw` | 291 |
| `packages/common` | 181 |
| `excalidraw-app` | 168 |
| `packages/fractional-indexing` | 161 |
| `packages/utils` | 155 |
| `packages/math` | 120 |
| `packages/laser-pointer` | 105 |

`packages/element` files run about 2.4 times the size of `packages/excalidraw` files on average — the element package carries the geometry-heavy code, while the library package spreads thinner across components, actions, and tests.

Import chains stay shallow: no relative import needs more than three `../` hops, and 1,489 imports cross package boundaries through package names (`@excalidraw/...`) rather than file paths. There are 112 `TODO`/`FIXME`/`HACK` markers across 74 TS/TSX files; where they cluster is covered in [complexity hotspots](cleanup-opportunities--complexity-hotspots).

## How these numbers were measured

All counts come from git and shell over the working tree on 2026-10-11:

- Commits total: `git rev-list --count HEAD`
- Commits per year: `git log --format=%ad --date=format:%Y | sort | uniq -c` (per month with `%Y-%m`)
- Bot share: `git log --format=%an | grep -cE '(\[bot\]$|github-actions| Bot$)'`
- Lines and files per package: `find <pkg> \( -name '*.ts' -o -name '*.tsx' \) | xargs wc -l`
- Test files: `find . -name '*.test.tsx' -not -path '*/node_modules/*' | wc -l` (and `.test.ts`)
- Churn: `git log --since='90 days ago' --name-only --format= | sort | uniq -c | sort -rn`
- TODO markers: `rg -o '\b(TODO|FIXME|HACK)\b' -g '*.{ts,tsx}'` (case-sensitive)

The bot pattern deliberately matches only machine accounts (`[bot]` suffix, `github-actions`, or a name ending in " Bot") so it can't pick up humans whose names contain "bot". Expect every number here to drift as the repo moves; re-run the commands above to refresh them. For how the languages and packages fit together, see [architecture](overview--architecture); for the history behind the commit curve, [lore](lore).

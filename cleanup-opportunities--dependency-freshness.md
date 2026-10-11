# Dependency freshness

Active contributors: David, Márk, Ryan

Dependency versions here were read from the 11 `package.json` files and from `yarn.lock` on 2026-10-11; no registry lookups were made in this environment, so a claim like "behind" below rests on evidence inside the repo — a newer copy of the same package already resolved in the lockfile, or an in-repo marker naming a version. The repo declares 141 dependency entries covering 107 unique package names across the root, `excalidraw-app`, seven `packages/*`, and two `examples/*` workspaces. Read what follows as an inventory, not a work list: several of the gaps are deliberate, and dependabot has historically handled the routine bumps (837 commit authorships from `dependabot[bot]` and `dependabot-preview[bot]` out of 4,121 commits, about 20%; [by the numbers](by-the-numbers) counts 907 / 22% including `Excalidraw Bot`). There is no `.github/dependabot.yml` in the tree, so whatever drives those updates is configured outside the repository.

## Pins older than copies already resolved in the lockfile

| Package | Declared | Also in `yarn.lock` | Declared in |
| --- | --- | --- | --- |
| `esbuild` | `0.19.10` (exact) | `0.19.12` (`esbuild@^0.19.3`), `0.25.0` (`esbuild@^0.25.0`) | `packages/excalidraw` devDependency |
| `roughjs` | `4.6.4` | `4.6.6` (`roughjs@^4.6.6`) | `packages/excalidraw`, `packages/utils` |
| `sass` | `1.51.0` | `1.85.1` (`sass@^1.7.3`) | `packages/excalidraw` |
| `nanoid` | `3.3.3` | `4.0.2`, plus newer `^3.3.x` ranges | `packages/excalidraw` |

The esbuild case looks coupled rather than neglected: the lockfile's `esbuild@^0.19.3` entry is Vite 5's own requirement, so the pinned `0.19.10` tracks the Vite line while the `^0.25.0` copy arrives from a different tool in the tree. The same pattern holds for the `@excalidraw/*` packages, all pinned to the lockstep `0.18.0`, and for `react` 19.0.0 in the app against the library's `^17.0.2 || ^18.2.0 || ^19.0.0` peer range — deliberate and coherent.

## Jest-era and toolchain leftovers

| Item | Declared | Evidence |
| --- | --- | --- |
| `@types/jest` | `27.4.0` | Runner is `vitest` 3.0.6; `tsconfig.json` `types` lists only `vitest/globals` and `@testing-library/jest-dom` |
| `chai`, `@types/chai` | `4.3.6`, `4.3.0` | No import or `require` anywhere in the repo |
| `rewire` | `6.0.0` | Referenced only by `scripts/build-node.js:12`, a script that cannot run (see [dead ends](cleanup-opportunities--dead-ends)) |
| `jest-diff` | `29.7.0` | Still live: used by `packages/utils/src/test-utils.ts:1` for unified string diffs |
| `pepjs` | `0.5.3` | Still live, but only in tests (`packages/excalidraw/tests/test-utils.ts:1`) |
| `@vitest/ui`, `@vitest/coverage-v8` | `2.0.5`, `3.0.7` | Against `vitest` 3.0.6 — minor skew between the runner and its UI |
| `eslint` | not declared | Resolves to 7.32.0 through `eslint-config-react-app` 7.0.1 (`eslint@^7.32.0` in the lockfile) even though `yarn test:code` calls `eslint` directly |
| `eslint-config-react-app` | `7.0.1` | The Create React App config, and the reason `eslint` sits on the 7 line |
| `prettier`, `eslint-plugin-prettier`, `eslint-config-prettier` | `2.6.2`, `3.3.1`, `8.5.0` | The prettier 2 toolchain; `packages/fractional-indexing` adds `prettier ^2.6.0` |
| `jsdom` | `22.1.0` | Vitest test environment |
| `husky`, `lint-staged` | `7.0.4`, `12.3.7` | Hook disabled since 2023, so neither runs |
| `http-server` | `14.1.1` | Backs the app's `serve` script |
| `@size-limit/preset-big-lib` | `9.0.0` | Drives `packages/excalidraw/.size-limit.json` (340 kB bundle, 290 kB locales, 900 kB vendor) |
| `vite`, `@vitejs/plugin-react`, `vite-plugin-checker`, `vite-plugin-pwa`, `vite-plugin-svgr` | `5.0.12`, `3.1.0`, `0.7.2`, `0.21.1`, `4.2.0` | One Vite 5 toolchain; the lockfile also holds a `vite@^5.0.0 || ^6.0.0` range from another dependency |
| `firebase`, `socket.io-client`, `jotai`, `@sentry/browser` | `11.3.1`, `4.7.2`, `2.11.0`, `9.0.1` | App-side runtime dependencies; `jotai` is shared with the library |
| `next` | `14.1` | `examples/with-nextjs` only, with `@types/node ^20` against the repo's `node >=18` engine floor |

Two of those deserve a pointer rather than a table row: `chai` and its types are dead weight, and `@types/jest` is a leftover whose removal is blocked by eight `jest.fn()` / `jest.spyOn()` calls still in three test files — the details are in [dead ends](cleanup-opportunities--dead-ends).

## External imports that rely on hoisting, not declarations

Both foundation packages import third-party modules they do not declare. It works inside the monorepo because `packages/excalidraw` declares all of them and Yarn hoists them into the root `node_modules`; a consumer installing `@excalidraw/common` alone would not.

| Package | Imports | Declares |
| --- | --- | --- |
| `packages/common` | `es6-promise-pool` (`packages/common/src/promise-pool.ts:1`), `nanoid` (`packages/common/src/random.ts:1`), `roughjs/bin/math` (`packages/common/src/random.ts:2`), `@braintree/sanitize-url` (`packages/common/src/url.ts:1`) | only `tinycolor2` 1.6.0 (+ `@types/tinycolor2`) |
| `packages/element` | `roughjs` (3 files: `packages/element/src/renderElement.ts`, `packages/element/src/shape.ts`, `packages/element/src/bounds.ts`), `points-on-curve` (4 files, including `packages/element/src/bucketFill.ts`), `perfect-freehand` (`packages/element/src/shape.ts:2`), `lodash.throttle` (`packages/element/src/Scene.ts:1`) | only the three `@excalidraw/*` workspaces |

This is a packaging observation, not a runtime bug: every one of these resolves today. The layering rules that do hold are described in [Packages](packages), and the same extraction history explains both this and the type-only import back from `packages/common` into `packages/element`.

## Signals pointing at specific upgrades

`packages/excalidraw/tests/history.test.tsx:2975` carries "TODO mark with 'noncritical' tag once we migrate to vitest 4", and `vitest.config.mts` documents behaviour changes that arrived with Vitest 2 (`sequence.hooks: "parallel"`, coverage `ignoreEmptyLines`), which makes the Vitest line the one with an explicit migration note in the tree. Beyond that, the pins that a reader is most likely to notice as old are the Prettier 2 and ESLint 7 pair, `jsdom` 22, and the Vite 5 toolchain — each of them a single coordinated bump affecting lint config, test environment, and app build respectively, rather than an isolated version string.

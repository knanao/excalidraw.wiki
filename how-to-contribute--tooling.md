# Tooling

Active contributors: David, Aakansha, Márk

Two build systems coexist: esbuild produces the published packages, Vite produces excalidraw.com. Around them sit scripts for wasm embedding, font conversion, version stamping, locale coverage, and releases, plus eleven GitHub Actions workflows. The package layering these scripts depend on is in [packages overview](packages).

## Package builds (esbuild)

Every package runs `build:esm`, which is `rimraf dist && node ../../scripts/<script>.js && yarn gen:types`:

| Package | Script | Notes |
| --- | --- | --- |
| `common`, `element`, `math`, `laser-pointer`, `fractional-indexing` | `scripts/buildBase.js` | Bundles everything inside; `src/index.ts` entry |
| `excalidraw` | `scripts/buildPackage.js` | External deps, chunk splitting, SCSS, woff2 as file loader |
| `utils` | `scripts/buildUtils.js` | Bundles the editor too; server-side font handling |

All three emit the same dual layout:

- `dist/dev/index.js` — unminified, with sourcemaps, `import.meta.env` replaced by `{ DEV: true }`.
- `dist/prod/index.js` — minified, no sourcemaps, `import.meta.env` replaced by `{ PROD: true }`.
- `dist/types/...` — declarations from `gen:types` (`rimraf types && tsc`); `packages/excalidraw/tsconfig.json` sets `outDir: "./dist/types"` with `rootDir: "../"`, which is why types land at `dist/types/excalidraw/...`, `dist/types/element/src/...`, etc.

Each package's `exports` map uses the `development`/`production` conditions to point at `dist/dev` or `dist/prod`, which is how the npm package ships both variants and how `./index.css` resolves per environment.

`scripts/buildBase.js` marks the sibling `@excalidraw/*` packages as external and aliases `@excalidraw/utils` to `packages/utils/src` — the same alias trick that resolves the editor↔utils cycle described in [packages overview](packages).

`scripts/buildPackage.js` is the interesting one: `packages: "external"` plus `splitting: true`, entry points `packages/excalidraw/index.tsx` and `**/*.chunk.ts`, chunk names `[dir]/[name]-[hash]`, `target: "es2020"`, `loader: { ".woff2": "file" }`, and an `esbuild-sass-plugin` instance with a `precompile` hook that rewrites relative `@use`/`@forward` paths into `file://` URLs so Sass resolves partials correctly. Environment values come from `packages/excalidraw/env.cjs`, which parses `.env.development` / `.env.production` and injects `PKG_NAME` and `PKG_VERSION` into the define block.

`scripts/buildUtils.js` bundles the editor into the utils package (aliases for every `@excalidraw/*` package) and adds `woff2ServerPlugin` from `scripts/woff2/woff2-esbuild-plugins.js`: it inlines woff2 imports as base64 for server use and, separately, decompresses and converts the fonts to TTF at build time (Resvg cannot read woff2 or data URLs), merging unicode ranges and deduplicating glyphs. In prod builds it writes the converted fonts to `dist/prod/assets`.

The root orchestration is the `build:packages` chain, whose order is the dependency order:

```bash
yarn build:common && yarn build:fractional-indexing && yarn build:laser-pointer && \
yarn build:math && yarn build:element && yarn build:excalidraw
```

`yarn rm:build` wipes `excalidraw-app/build`, `excalidraw-app/dist`, `excalidraw-app/dev-dist`, `packages/*/dist`, `packages/*/build`, and the examples' output. Tests and the dev server never read `dist/`, so you only build packages for the examples or for testing compiled output.

## App build (Vite)

`excalidraw-app/vite.config.mts` is the whole app build:

- **Aliases** map every `@excalidraw/*` specifier to TypeScript source, so dev and build both compile from `packages/`. `envDir: "../"` pulls env files from the repo root.
- **`manualChunks`** splits locale JSON into per-language chunks (everything except `packages/excalidraw/locales/en.json` and `packages/excalidraw/locales/percentages.json`, which must stay in the main bundle for first load), puts `@excalidraw/mermaid-to-excalidraw` in its own chunk, and buckets CodeMirror/Lezer into `codemirror.chunk`.
- **`assetFileNames`** routes `.woff2` assets into `fonts/<family>/` and everything else into `assets/[name]-[hash][extname]`; `assetsInlineLimit: 0` keeps fonts out of the JS.
- **Plugins**: `Sitemap` (excalidraw.com, no robots.txt generation), `woff2BrowserPlugin` from `scripts/woff2/woff2-vite-plugins.js`, React, `vite-plugin-checker` (TypeScript always; ESLint unless `VITE_APP_ENABLE_ESLINT=false`; the overlay's `initialIsOpen` is keyed off `VITE_APP_COLLAPSE_OVERLAY`), `vite-plugin-svgr`, `ViteEjsPlugin`, `VitePWA`, `createHtmlPlugin` (minify), and `vite-plugin-html`.
- **PWA**: `registerType: "autoUpdate"`, dev options gated on `VITE_APP_ENABLE_PWA`, a 2.3 MB `maximumFileSizeToCacheInBytes`, and runtime caching rules for woff2 (CacheFirst, 90 days), `fonts.css` (StaleWhileRevalidate), locale chunks (30 days), and other chunks (90 days). Fonts, locales, and `CodeMirrorEditor-*` are excluded from precache on purpose.
- `publicDir: "../public"`; output goes to `excalidraw-app/build`.

`woff2BrowserPlugin` also rewrites the built `index.html`: it sets `window.EXCALIDRAW_ASSET_PATH` to `[CDN, "/"]`, preloads the four default fonts, and replaces `packages/excalidraw/fonts/fonts.css` with a CDN-first `@font-face` set. If fonts behave differently in a production build than in dev, that plugin is the reason; see [debugging](how-to-contribute--debugging).

The root `yarn build` is `yarn --cwd ./excalidraw-app build`:

```bash
yarn build:app      # cross-env VITE_APP_GIT_SHA=$VERCEL_GIT_COMMIT_SHA VITE_APP_ENABLE_TRACKING=true vite build
yarn build:version  # node ../scripts/build-version.js
```

`scripts/build-version.js` computes `<commit-date>-<short-sha>` (falling back to `none` outside a git checkout), writes `build/version.json`, and string-replaces `{version}` in `build/index.html`. The app surfaces that value in the Stats panel via `excalidraw-app/CustomStats.tsx`. `build:app:docker` is the same build with `VITE_APP_DISABLE_SENTRY=true`.

## wasm embedding

`scripts/buildWasm.js` turns two binaries into base64 TypeScript modules with the banner `// GENERATED CODE -- DO NOT EDIT!`:

| Source | Package | Size on disk |
| --- | --- | --- |
| `scripts/wasm/woff2.wasm` | `fonteditor-core` | `packages/excalidraw/subset/woff2/woff2-wasm.ts` (~972 kB) |
| `scripts/wasm/hb-subset.wasm` | `harfbuzzjs` | `packages/excalidraw/subset/harfbuzz/harfbuzz-wasm.ts` (~790 kB) |

Worth knowing before you run it: the `dest` paths inside `scripts/buildWasm.js` point at `packages/excalidraw/fonts/wasm/`, but the modules the subsetting code actually imports today live under `packages/excalidraw/subset/{woff2,harfbuzz}/` (`packages/excalidraw/subset/woff2/woff2-loader.ts`, `packages/excalidraw/subset/harfbuzz/harfbuzz-loader.ts`). Neither output directory is imported by the other, so regenerating wasm is a two-step change: fix the destination first, or you will write files nothing consumes. Each generated module carries the upstream license header plus a compact base64 decoder. Details of what consumes them are in [text and fonts](packages--excalidraw--text-and-fonts).

## Locales and docs tooling

```bash
yarn locales-coverage              # node scripts/build-locales-coverage.js
yarn locales-coverage:description  # node scripts/locales-coverage-description.js
```

The first flattens every file in `packages/excalidraw/locales/`, counts non-empty keys, and writes `packages/excalidraw/locales/percentages.json`. The second renders the coverage table used as the body of Crowdin sync PRs, with links mapped to Crowdin. `crowdin.yml` maps `en.json` as the source and `%locale%.json` as the target. The pipeline is documented end to end in [localization](features--localization).

The docs site lives in `dev-docs/` and is *not* a workspace: it has its own `yarn.lock`, pins `@excalidraw/excalidraw` from npm, and runs Docusaurus on port 3003 via `yarn start` from inside that directory. `dev-docs/vercel.json` disables deployments for every branch except `master`. `scripts/buildDocs.js` is the Vercel "ignored build step" helper — it diffs `HEAD^..HEAD`, exits 1 (build) only if a changed path contains `docs`, and otherwise exits 0 (skip). Nothing in this repo invokes it.

`scripts/build-node.js` is a leftover from the CRA era: it `rewire`s `react-scripts/scripts/build.js` to produce a single-file node build from `packages/excalidraw/index-node`, with the native `canvas.node` externalized. It requires a locally installed `canvas` (Cairo) and is not part of any workflow.

## Release automation

Root aliases: `yarn release` (test tag), `yarn release:test`, `yarn release:next`, `yarn release:latest`. All of them call `scripts/release.js`; the tags and what each does are covered in [development workflow](how-to-contribute--development-workflow). Two structural details belong here:

- The release list is `common`, `fractional-indexing`, `math`, `element`, `excalidraw`. `utils` is skipped by an explicit comment (it has its own release process) and `laser-pointer` is not in the list. `updatePackageJsons` rewrites each listed package to one shared version, including the internal `@excalidraw/*` ranges; in the working tree `common`, `element`, `math`, and `excalidraw` sit at `0.18.0`, while `utils` (0.1.2), `laser-pointer` (1.3.1), and `fractional-indexing` (3.3.0) carry their own numbers.
- Before publishing it runs `yarn --frozen-lockfile`, `yarn rm:build`, and each package's `build:esm`, then `yarn publish --tag <tag>` per package. `--tag=latest` additionally regenerates `packages/excalidraw/CHANGELOG.md` through `scripts/updateChangelog.js`.

## CI/CD

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `.github/workflows/semantic-pr-title.yml` | PR opened/edited/labeled | Enforces conventional title + scope; applies `s-app`/`s-editor`/`s-package` labels |
| `.github/workflows/lint.yml` | PR | `yarn install`, then `test:other`, `test:code`, `test:typecheck` |
| `.github/workflows/test-coverage-pr.yml` | PR | `yarn test:coverage`, then posts the vitest coverage report (even on failure) |
| `.github/workflows/size-limit.yml` | PR to `master` | Builds `packages/excalidraw` and checks `packages/excalidraw/.size-limit.json` |
| `.github/workflows/test.yml` | push to `master` | `yarn test:app` |
| `.github/workflows/locales-coverage.yml` | push to `l10n_master` | Regenerates `percentages.json`, commits it, updates the Crowdin PR body |
| `.github/workflows/autorelease-excalidraw.yml` | push to `release` | Publishes all release packages with the `next` tag, non-interactive |
| `.github/workflows/sentry-production.yml` | push to `release` | Builds the app and uploads sourcemaps to a new Sentry release |
| `.github/workflows/build-docker.yml` | push to `release` | `docker build -t excalidraw .` |
| `.github/workflows/publish-docker.yml` | push to `release` | Builds and pushes `excalidraw/excalidraw:latest` for amd64/arm64/armv7 |
| `.github/workflows/cancel.yml` | PR, push to `release` | Cancels superseded runs for the same PR |

Node 20.x on CI, Node >= 18 locally (`engines` in both root and `excalidraw-app` package manifests). Deploy targets and hosting are in [deployment](deployment).

# Getting started

## Prerequisites

- Node.js >= 18 (see `engines` in root `package.json`)
- Yarn 1.22.22 — the repo pins it via the `packageManager` field and uses Yarn 1 workspaces; npm and pnpm will not resolve the workspace layout
- A POSIX shell for the helper scripts in `scripts/`

## Setup

```bash
git clone https://github.com/excalidraw/excalidraw.git
cd excalidraw
yarn
```

One install at the root covers every workspace (`excalidraw-app`, `packages/*`, `examples/*`). There is no per-package install step for development.

## Run the dev server

```bash
yarn start
```

This runs `vite` for `excalidraw-app/` and serves excalidraw.com's local copy at http://localhost:3001 (`.env.development` sets `VITE_APP_PORT`; the Vite config falls back to 3000 when it is unset). The dev server loads the editor library and all `@excalidraw/*` packages directly from their TypeScript source through Vite aliases, so changes to `packages/` hot-reload in the running app.

Useful while iterating:

- `yarn start:production` — build then serve the production bundle on port 5001
- `yarn start:example` — build the packages, then serve `examples/with-script-in-browser/`

## Test

```bash
yarn test              # vitest in watch mode
yarn test:update       # run all tests, updating snapshots (run this before committing)
yarn test:coverage     # vitest with coverage + threshold gates
```

Everything runs through the root `vitest.config.mts`: jsdom environment, canvas mocks, fake IndexedDB, and `@excalidraw/*` imports aliased to TypeScript source. See [testing](how-to-contribute--testing) for how to write and debug tests.

## Type check and lint

```bash
yarn test:typecheck    # tsc, type-only, no emit
yarn test:code         # eslint --max-warnings=0 across the repo
yarn test:other        # prettier --list-different
yarn fix               # prettier --write then eslint --fix
```

`yarn fix` is the one-stop cleanup before a commit. CI runs all three checks on every PR, plus a size-limit check on the published bundle.

## Build

```bash
yarn build:packages    # esbuild: common → fractional-indexing → laser-pointer → math → element → excalidraw
yarn build             # the app: vite build + version stamp
yarn build:preview     # build then vite preview on port 5000
```

Package builds produce dual `dist/dev` and `dist/prod` bundles. You only need `build:packages` when testing something against compiled output (for example, the examples); tests and the dev server never use `dist/`.

## Repository layout

| Path | What it is |
| --- | --- |
| `packages/excalidraw/` | The `@excalidraw/excalidraw` React editor |
| `excalidraw-app/` | The excalidraw.com application |
| `packages/element/` | Element model, store, transforms, rendering, hit-testing |
| `packages/common/` | Shared constants, utilities, event bus |
| `packages/math/` | Pure 2D geometry |
| `packages/utils/` | Export façade (`exportToBlob`, `exportToSvg`, ...) |
| `packages/fractional-indexing/` | Vendored fractional-indexing for z-order keys |
| `packages/laser-pointer/` | Fading-trail outline engine |
| `examples/` | Next.js and browser-script embedding examples |
| `scripts/` | Build, release, locales, and wasm embedding scripts |
| `dev-docs/` | Docusaurus site for docs.excalidraw.com |
| `firebase-project/` | Firestore/Storage security rules for collab persistence |
| `public/` | Static assets served by the app (fonts, icons, legacy service worker) |

## Conventions to know on day one

- Conventional commit titles with a scope, enforced by CI: `feat(editor): ...`, `fix(app): ...`, `chore(repo): ...` (see `.github/workflows/semantic-pr-title.yml`).
- Run `yarn test:update` before committing so snapshots match.
- Type imports are separated from value imports (`import type { ... }`), enforced by ESLint.
- Read [patterns and conventions](how-to-contribute--patterns-and-conventions) before your first PR, and [the development workflow](how-to-contribute--development-workflow) for the PR cycle.

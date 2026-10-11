# Development workflow

Active contributors: David, Aakansha, Márk

The loop is: branch from `master`, run the dev server, make the change in the package that owns it, run tests, open a PR with a conventional title, get CI green. Released artifacts are cut from a separate `release` branch by automation, never by your PR.

## Before you write code

```bash
git clone https://github.com/<you>/excalidraw.git
cd excalidraw
git remote add upstream https://github.com/excalidraw/excalidraw.git
git fetch upstream
git branch --set-upstream-to=upstream/master master
yarn                      # one install for all workspaces
git checkout -b fix-my-thing
```

Yarn 1.22 is pinned through `packageManager`; npm and pnpm will not produce a working workspace layout. One root `yarn` covers `excalidraw-app`, `packages/*`, and `examples/*` — there is no per-package install step.

## Run the app

```bash
yarn start
```

That runs `yarn --cwd ./excalidraw-app start`, i.e. `yarn && vite`. The server listens on the port in `VITE_APP_PORT` (`.env.development` sets `3001`; `excalidraw-app/vite.config.mts` falls back to `3000`) and opens a browser. Vite loads the editor and every `@excalidraw/*` package straight from TypeScript source through the aliases in `excalidraw-app/vite.config.mts`, so editing `packages/` hot-reloads with no build.

Other entry points, all from the root:

```bash
yarn build:packages        # compile the packages (needed by examples, not by tests/dev)
yarn start:example         # build:packages, then serve examples/with-script-in-browser
yarn start:production      # yarn build, then serve the production bundle on :5001
```

## Where the change goes

The repo is layered, and `packages/eslintrc.base.json` enforces the direction: a foundation package may not import `@excalidraw/excalidraw` at runtime (type-only imports are allowed). Put shared logic in the lowest package that can hold it, and import downward.

| You are changing | Edit | Then check |
| --- | --- | --- |
| Canvas behavior, tools, actions, rendering, UI components | `packages/excalidraw/` | The editor's tests in `packages/excalidraw/tests/` |
| Element model, store, transforms, binding, text measurement | `packages/element/` | `packages/element/tests/` |
| Sharing, persistence, collab, PWA, language selection, menus | `excalidraw-app/` | `excalidraw-app/tests/` and manual test in the running app |
| Constants, color utilities, event bus, device interface | `packages/common/` | `packages/common/tests/` |
| Geometry | `packages/math/` | `packages/math/tests/` |
| Export/import façade (`exportToBlob`, `exportToSvg`) | `packages/utils/` | `packages/utils/tests/` |
| Build, CI, scripts | `scripts/`, `.github/workflows/` | See [tooling](how-to-contribute--tooling) |

Two known exceptions to the clean layering, both in [packages overview](packages): `@excalidraw/common` imports types back from `@excalidraw/element`, and `@excalidraw/utils` imports editor internals through build-time aliases that `scripts/buildBase.js`, `scripts/buildPackage.js`, and `scripts/buildUtils.js` set up. Don't add new imports in either direction — move the code down instead. Within `packages/excalidraw`, importing from the `packages/excalidraw/index.tsx` barrel is banned; import the module directly. Conventions beyond layering (element immutability, `CaptureUpdateAction`, actions instead of handlers, i18n keys, SCSS) are in [patterns and conventions](how-to-contribute--patterns-and-conventions).

## Test loop

```bash
yarn test              # vitest in watch mode, re-runs on change
yarn test:update       # full run, writes snapshots — run before committing
yarn test:typecheck    # tsc, no emit
yarn test:code         # eslint --max-warnings=0
yarn test:other        # prettier --list-different
yarn fix               # prettier --write + eslint --fix
```

Vitest runs everything through the root `vitest.config.mts`, with `@excalidraw/*` aliased to source and jsdom + canvas mocks + fake IndexedDB installed by `setupTests.ts`. Nothing needs building first. `yarn test:all` runs typecheck, code, prettier, and the non-watch test run in sequence. Details on writing and debugging the tests themselves: [testing](how-to-contribute--testing); when something misbehaves in the browser rather than in a test: [debugging](how-to-contribute--debugging).

`.husky/pre-commit` exists but its `yarn lint-staged` line is commented out, so the commit hook does nothing today — you have to run `yarn fix` yourself. Do not rely on the hook, and don't re-enable it as a drive-by change.

## PR cycle

1. Push the branch and open a PR against `master`.
2. Title it as a conventional commit with a required scope (`.github/workflows/semantic-pr-title.yml`): types `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`; scopes `app`, `editor`, `packages/excalidraw`, `packages/utils`, `docker`, `repo`. The workflow also auto-applies the `s-app` / `s-editor` / `s-package` label from the scope for same-repo branches, and maintainers can skip the check with the `skip-semantic-title` label.
3. Add the changelog entry for anything user-visible in `packages/excalidraw/CHANGELOG.md`, under `Features` / `Fixes` / `Chore` / `Refactor` with the PR link (rules are in the header comment of that file).
4. Get the checks green. On a PR, the relevant workflows are:

| Check | Workflow | What it runs |
| --- | --- | --- |
| Lint | `.github/workflows/lint.yml` | `yarn test:other`, `yarn test:code`, `yarn test:typecheck` |
| Coverage | `.github/workflows/test-coverage-pr.yml` | `yarn test:coverage`, then posts a coverage report even if tests fail |
| Bundle size | `.github/workflows/size-limit.yml` | `build:esm` in `packages/excalidraw`, then size-limit against `packages/excalidraw/.size-limit.json` budgets |
| Title | `semantic-pr-title.yml` | Conventional title + scope, and scope labels |
| Cancel | `.github/workflows/cancel.yml` | Cancels superseded runs for the same PR |

   `.github/workflows/test.yml` (the plain test run) only fires on pushes to `master`, so a red `.github/workflows/test.yml` is a post-merge problem, not a PR blocker. Fork PRs can sit at `Expected — Waiting for status to be reported` until a maintainer approves the workflow runs — that is a permissions gate, not a failing check.
5. Review, address feedback on the same branch, repeat 2-4. Snapshots you update in response to review should stay readable in the diff.

## What gets released, and when

Nothing in your PR publishes anything. Publishing happens on pushes to the `release` branch:

- `.github/workflows/autorelease-excalidraw.yml` runs `yarn release --tag=next --non-interactive`, which publishes every package in the release list with an `-<short-commit-hash>` version suffix under the `next` npm tag. Shipping therefore means getting the merged change onto the `release` branch; the automation does the rest.
- `.github/workflows/sentry-production.yml` builds the app and uploads sourcemaps as a new Sentry release.
- `.github/workflows/build-docker.yml` and `.github/workflows/publish-docker.yml` build and push `excalidraw/excalidraw:latest` for `linux/amd64`, `linux/arm64`, and `linux/arm/v7`.

`scripts/release.js` is the whole release mechanism, and it is worth knowing what it does:

- The release list is `common`, `fractional-indexing`, `math`, `element`, `excalidraw` — `utils` is skipped because it has its own release process, and `laser-pointer` publishes independently at 1.x.
- It rewrites every package's version to the same value, including the internal `@excalidraw/*` dependency ranges, so the workspace stays version-locked.
- `--tag=test` (the default) publishes a hash-suffixed version for testing; `--tag=next` is what CI uses; `--tag=latest --version=0.19.0` is the manual stable release.
- Only `latest` regenerates the changelog, through `scripts/updateChangelog.js`: it collects commits since the last `release @excalidraw/excalidraw` commit, keeps the `feat`, `fix`, `style`, `refactor`, `perf`, and `build` types, skips ones whose PR number is already in the changelog, rewrites `(#1234)` into a markdown link, and replaces `## Unreleased` with a dated version heading.
- It runs `yarn --frozen-lockfile`, `yarn rm:build`, and each package's `build:esm` before publishing; the stable path also offers to commit the version bumps.

Root aliases exist for local use: `yarn release:test`, `yarn release:next`, `yarn release:latest`. Build internals are in [tooling](how-to-contribute--tooling); deploy targets are in [deployment](deployment).

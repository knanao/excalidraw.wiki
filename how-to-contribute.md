# How to contribute

Active contributors: David, Aakansha, Márk

Excalidraw accepts contributions as GitHub pull requests against `master`: fork, branch, open a PR with a conventional-commit title, and get the CI checks green. This page covers the kinds of work available, where to start, and what a finished PR looks like. The mechanical loop is in [development workflow](how-to-contribute--development-workflow).

## Kinds of work

| Area | Where the work lands | Notes |
| --- | --- | --- |
| Editor features and fixes | `packages/excalidraw/` | The `@excalidraw/excalidraw` component library. Biggest surface, most tests. |
| App features and fixes | `excalidraw-app/` | excalidraw.com: sharing, persistence, collaboration, PWA, language detection. |
| Foundation packages | `packages/common/`, `packages/element/`, `packages/math/`, `packages/utils/`, `packages/fractional-indexing/`, `packages/laser-pointer/` | Shared logic moves down into these, never up; see [packages overview](packages). |
| Docs | `dev-docs/` (docs.excalidraw.com), `packages/excalidraw/README.md`, `README.md` | The integration README is the most-read page in the repo. |
| i18n | Crowdin, then the `l10n_master` branch | Add keys to `packages/excalidraw/locales/en.json` only. Never hand-edit another locale — see [localization](features--localization). |
| Build, CI, tooling | `scripts/`, `.github/workflows/`, `vitest.config.mts` | See [tooling](how-to-contribute--tooling). |
| Tests | Package `tests/` directories and colocated `*.test.ts(x)` | See [testing](how-to-contribute--testing). |

## Where to start

The project roadmap (the org-level GitHub project linked from `dev-docs/docs/introduction/contributing.mdx`) tags work by difficulty, and that page recommends starting with *Easy* items. The workflow it describes: pick something, comment on the issue, and a maintainer assigns it to you before you invest in a branch. Worth saying out loud: for anything larger than a bug fix or a docs change, open or claim an issue first — the maintainers will tell you whether the approach fits.

Work that is always welcome and rarely blocked:

- A test for a bug you just hit, next to the existing tests for that area.
- Docs: `dev-docs/` pages, integration notes in `packages/excalidraw/README.md`, or an example under `examples/`.
- Translation work on Crowdin (no branch required).

Two repo-root files are required reading before your first PR: `AGENTS.md` (the DOM/window and type-override rules) and `CLAUDE.md` (layout and commands). `AGENTS.md` is short, and both of its rules — derive `ownerDocument`/`ownerWindow` instead of using globals, and prefer `Merge<Base, Overrides>` over `Omit<...> & ...` — get flagged in review.

Suggested reading order before touching the editor:

1. [Getting started](overview--getting-started) — install, dev server, commands.
2. [Glossary](overview--glossary) — the vocabulary this wiki uses (`scene`, `CaptureUpdateAction`, `increment`, ...).
3. [Architecture](overview--architecture) — how the app, the editor package, and the foundation packages fit together.
4. [Packages overview](packages) — the dependency graph and what lives where.
5. [Editor package](packages--excalidraw) and [app](apps--excalidraw-app) — the two directories you will spend most of your time in.
6. [Patterns and conventions](how-to-contribute--patterns-and-conventions) — element immutability, store updates, actions, i18n, styling.

## Pull request expectations

**Title.** Conventional-commit format with a required scope, enforced by `.github/workflows/semantic-pr-title.yml`. Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. Allowed scopes: `app`, `editor`, `packages/excalidraw`, `packages/utils`, `docker`, `repo` (comma-separated scopes work). The same workflow applies the `s-app`, `s-editor`, or `s-package` label from the scope, but only for PRs whose head branch is in this repository — from a fork, add them yourself if you care. Maintainers can bypass the title check by applying the `skip-semantic-title` label.

Examples:

```
feat(editor): alt-click to cycle the selection through overlapping elements
fix(app): keep the text editor open on a wheel-button drag
chore(repo): bump vitest
```

**Tests.** Update the tests your change affects, add one for the bug you fixed, and run `yarn test:update` so snapshots on disk match. Which suite to touch is covered in [testing](how-to-contribute--testing).

**Changelog.** User-visible changes get an entry in `packages/excalidraw/CHANGELOG.md`. The header comment at the top of the file is the contract: group the entry under `Features`, `Fixes`, `Chore`, or `Refactor`, put the newest change on top, and include the PR link. `scripts/updateChangelog.js` regenerates a generated "Excalidraw Library" section from commit messages at stable-release time, so a title like `fix(editor): keep the text editor open ... (#1234)` keeps the commit message usable for it. Changelog discipline is one of the few things reviewers consistently ask for, and it is easier to add in the PR than to reconstruct later.

**Bundle size.** `packages/excalidraw/.size-limit.json` holds the budgets (340 kB for the main bundle, 290 kB for locales, 900 kB for the vendor chunk), checked on every PR by `.github/workflows/size-limit.yml` against a build of `packages/excalidraw`. Adding a dependency or a heavy import to the editor bundle is a reviewable decision, not a formality.

**Style.** Run `yarn fix` before pushing. Formatting comes from `@excalidraw/prettier-config`; don't hand-format or argue with prettier in review.

## Definition of done

From the repo root, all of these should pass on your branch:

```bash
yarn test:typecheck   # tsc, no emit
yarn test:code        # eslint --max-warnings=0
yarn test:other       # prettier --list-different
yarn test:update      # vitest, writing snapshots
```

`yarn test:all` chains the first three with `yarn test:app --watch=false`. Beyond that:

- CI is green on the PR (lint, coverage, size-limit, semantic title). Fork PRs may show checks as `Expected — Waiting for status to be reported` until a maintainer approves them; that is not a failure of your branch.
- Snapshots you changed are ones you can justify by reading the diff — a snapshot update that hides a behavior change is worse than a failing test.
- If the change is user-visible, the changelog entry exists.
- You exercised it in the running app (`yarn start`), not only in tests.

## Key files

| File | Why you will open it |
| --- | --- |
| `AGENTS.md`, `CLAUDE.md` | Repo-wide conventions and commands |
| `packages/excalidraw/CHANGELOG.md` | Where the changelog entry goes, and the rules for it |
| `packages/excalidraw/.size-limit.json` | Bundle budgets enforced on PRs |
| `.github/workflows/semantic-pr-title.yml` | The allowed PR types and scopes |
| `dev-docs/docs/introduction/contributing.mdx` | Upstream contribution guide (roadmap, setup, translation) |
| `packages/eslintrc.base.json` | The package dependency direction that must not be broken |

Related: [development workflow](how-to-contribute--development-workflow), [testing](how-to-contribute--testing), [debugging](how-to-contribute--debugging), [tooling](how-to-contribute--tooling), [patterns and conventions](how-to-contribute--patterns-and-conventions), [by the numbers](by-the-numbers).

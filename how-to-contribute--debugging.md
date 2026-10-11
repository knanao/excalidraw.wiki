# Debugging

Active contributors: David, Márk, Ryan

A runbook for what actually breaks: canvases that render nothing, fonts that don't load, undo doing something you didn't ask for, collab state that won't settle, and CI checks that fail for reasons that aren't your code.

## First moves

```bash
yarn start          # the app, with source-level HMR for packages/
yarn test:update    # confirm the failure is real, and see the rendered state in tests
```

Check the browser console before touching code — React warnings, i18n missing-key throws, and errors from scene updates all surface there. `yarn start` serves the port in `VITE_APP_PORT` (`.env.development` sets `3001`).

`window.h` (`packages/excalidraw/components/App.tsx:11411` plus its `componentDidMount` block) is installed in dev as well as test, giving you `h.app`, `h.state`, `h.elements`, `h.scene`, `h.history`, `h.store`, and `h.fonts` from the console — the fastest way to inspect a live scene without adding a `console.log`.

## Blank canvas, or a canvas with no height

The two integration failures that account for most "Excalidraw doesn't render" reports are documented in `packages/excalidraw/README.md`:

1. The package CSS isn't imported. Without `import "@excalidraw/excalidraw/index.css";` the editor mounts but the layout collapses.
2. The parent container has no height. The editor fills `100%` of its parent, so a parent with `height: 0` — a plain `<div>` or a flex child without a basis — shows nothing.

The editor renders `canvas.static` and `canvas.interactive`. If both exist with non-zero dimensions but the screen is empty, the problem is inside the scene (zoom, scroll, deleted elements); if only one exists, `App` hasn't finished mounting. In SSR frameworks, render client-only (`"use client"` plus `dynamic(..., { ssr: false })`) before debugging hydration.

When embedding in unusual documents, remember the `AGENTS.md` rule: no bare `document`/`window`. A component that works in the app but breaks in an iframe usually used a global where it needed `app.ownerDocument` / `app.ownerWindow`; `packages/excalidraw/tests/crossDocument.test.tsx` covers that case.

## Fonts

Symptoms: text elements fall back to a system font, exports render different glyphs than the canvas, or `@font-face` requests 404.

- Fonts normally come from the CDN. `window.EXCALIDRAW_ASSET_PATH` is the override for self-hosting: copy `node_modules/@excalidraw/excalidraw/dist/prod/fonts` into your static path and point the variable at it (`window.EXCALIDRAW_ASSET_PATH = "/"`). `packages/excalidraw/fonts/ExcalidrawFontFace.ts` normalizes the base URL, strips a leading slash from asset paths, accepts a string or an array of base URLs, and falls back to the CDN URL when the configured path misses.
- In the app build, `scripts/woff2/woff2-vite-plugins.js` rewrites `excalidraw-app/index.html` to set `EXCALIDRAW_ASSET_PATH` to `[CDN, "/"]` and preloads the four default fonts; it also replaces the contents of `packages/excalidraw/fonts/fonts.css` in production. If fonts work in dev but not in a production build, that plugin is the first suspect.
- In tests, `setupTests.ts` sets `EXCALIDRAW_ASSET_PATH = "file://<repo>/"` and overrides `ExcalidrawFontFace.fetchFont` to read `file://` URLs from disk. If a font test fails with an unreadable URL, check that the fixture file exists rather than the fetching code.
- Subsetting (woff2 + HarfBuzz wasm, embedded as base64 TypeScript under `packages/excalidraw/subset/`) only runs in export paths; see [text and fonts](packages--excalidraw--text-and-fonts).

**Brave specifically.** Brave's fingerprinting protection can break `measureText`. The app detects it in `App.componentDidMount` (`packages/excalidraw/components/App.tsx:3862`) with `isBrave()` from `packages/common/src/editorInterface.ts`, and shows the `BraveMeasureTextError` dialog (`data-testid="brave-measure-text-error"`) instead of letting text layout go wrong silently. Covered by `packages/excalidraw/tests/App.test.tsx`. The fix on the user's side is turning off aggressive fingerprinting for the site.

## Undo and redo

Undo behavior is defined by `CaptureUpdateAction` on every store update, not by the call site that triggered it:

- `IMMEDIATELY` — record now.
- `EVENTUALLY` — coalesce with the next undoable change (mid-gesture mutations).
- `NEVER` — no history entry (remote/collab updates, transient overrides).

If one drag produces several undo steps, some mutation is passing `IMMEDIATELY` where it should pass `EVENTUALLY`. If a user action produces no undo step at all, look for `NEVER` or for a mutation that bypasses `Store`/`mutateElement` entirely. The semantics are summarized in `packages/element/src/store.ts` and in [patterns and conventions](how-to-contribute--patterns-and-conventions).

`packages/excalidraw/tests/history.test.tsx` is the contract: it checkpoints the render count, stripped appState, elements, and undo/redo stacks at each step. When history looks wrong, extend the nearest existing checkpoint rather than reasoning about the flow — it is faster and leaves a regression test behind. `packages/element/tests/delta.test.tsx` covers which property changes count as visible, and `packages/excalidraw/tests/packages/events.test.tsx` covers increment emission. See [history](packages--excalidraw--history).

## Collaboration

- The dev build points at a local collab server (`VITE_APP_WS_SERVER_URL=http://localhost:3002` in `.env.development`) and expects a local [excalidraw-room](https://github.com/excalidraw/excalidraw-room) instance; pointing a dev build at production collab makes "my bug or the server's" much harder to answer.
- `window.collab` is assigned by `excalidraw-app/collab/Collab.tsx` (around lines 254 and 1090) and is the handle for inspecting the socket, room, and collaborators from the console.
- To exercise the collaborator UI without a second browser or a room, append `?collaborators=5` — `excalidraw-app/debugCollaborators.ts` fabricates that many collaborators with random usernames and marks one as the current user. It is dev-only (`isDevEnv()`), and joining a real room replaces them.
- To test collab code with no network, copy the stubbing pattern from `excalidraw-app/tests/collab.test.tsx` (mock `data/firebase.ts`, `socket.io-client`, `crypto.subtle`); details in [testing](how-to-contribute--testing). Assert on `h.store.onStoreIncrementEmitter` / `onDurableIncrementEmitter` to catch a wrong delta.
- What each piece of collab state owns is in [collaboration](apps--excalidraw-app--collaboration).

## Visual debugging tools

- **Visual debug overlay.** A dev-only *Visual Debug* item in the main menu (`excalidraw-app/components/AppMainMenu.tsx`) sets `window.visualDebug = { data: [] }` and persists the flag. `excalidraw-app/components/DebugCanvas.tsx` then draws an overlay of element outlines, binding links, and fixed points, with footer controls to step through recorded frames (pushed in `packages/element/src/visualdebug.ts`).
- **Stats panel.** Toggle it with `Alt+/` or from the menu (`packages/excalidraw/components/Stats/`). The app adds its own rows through `renderCustomStats` → `excalidraw-app/CustomStats.tsx`: build version/hash (click to copy) and IndexedDB/localStorage scene and total storage sizes. "Why is my scene not saving" is usually answered here.
- **Editor state.** `h.app.scene.getElementsIncludingDeleted()` vs `h.elements` (which already includes deleted), `h.state.selectedElementIds`, `h.history.undoStack.length`. When state looks stale, remember that scene/selection changes apply on the next render — read them back after a render, not synchronously.

## Errors users hit in production

- **Sentry only.** `excalidraw-app/sentry.ts` initializes Sentry only on `excalidraw.com`, `staging.excalidraw.com`, or a `vercel.app` preview, and only if `VITE_APP_DISABLE_SENTRY !== "true"` — so Docker and local builds are deliberately silent (`build:app:docker` sets the flag). It captures `console.error` output with rewritten stack frames and records the `COMPLEX_BINDINGS` feature flag.
- **TopErrorBoundary.** Uncaught render errors land in the splash from `excalidraw-app/components/TopErrorBoundary.tsx`: reload, clear-canvas, the Sentry event id, a read-only `localStorage` dump, and a button that opens a pre-filled GitHub issue via `excalidraw-app/bug-issue-template.js`. When a user reports a crash, ask for that splash.
- **Sourcemaps.** `.github/workflows/sentry-production.yml` uploads sourcemaps on every push to the `release` branch. Two things to check when production stack traces come back minified: whether that workflow ran at all, and its upload path — it points at `./build/static/js/` with `--url-prefix "~/static/js"`, which is the old CRA layout, while the Vite build emits JS under `build/assets/`. Verify the path before assuming the release/SHA is the problem.

## Renders that seem stuck or duplicated

`window.EXCALIDRAW_THROTTLE_RENDER` switches the app to throttled rendering (`packages/excalidraw/reactUtils.ts`); the app sets it to `true` at startup (`excalidraw-app/App.tsx:156`). Tests that assert render counts toggle it explicitly and reset it afterwards — do the same rather than setting it globally, or unrelated suites will flake. Per-frame work belongs in the interactive canvas renderer, not React state ([rendering](packages--excalidraw--rendering)).

## When CI says no

- **Snapshot mismatch** in `.github/workflows/test-coverage-pr.yml` output: run `yarn test:update` and read the diff. If the change is intended, commit it; if not, you just found the bug your change introduced.
- **`.github/workflows/size-limit.yml`**: re-builds `packages/excalidraw` and compares against `packages/excalidraw/.size-limit.json` (340 kB main, 290 kB locales, 900 kB vendor); a new dependency in the editor bundle is the usual cause. The config's entry paths still name CRA-era `dist/excalidraw.production.min.js` artifacts, so check the config against the current build output before hunting your own diff.
- **`.github/workflows/lint.yml`**: prettier, eslint, and tsc run in one step — scroll to the first failure and run that command locally. `yarn fix` clears prettier and most ESLint noise; typecheck failures need real edits.
- **Checks that never start**: fork PRs wait for a maintainer to approve workflow runs and show `Expected — Waiting for status to be reported`. `.github/workflows/test.yml` only runs on pushes to `master`, so it will never appear on your PR.
- **Runs canceling themselves**: `.github/workflows/cancel.yml` cancels superseded workflow runs for the same PR by design.

Related: [testing](how-to-contribute--testing) for reproducing failures in Vitest, [development workflow](how-to-contribute--development-workflow) for what CI runs and when, [by the numbers](by-the-numbers) for the repo-scale context.

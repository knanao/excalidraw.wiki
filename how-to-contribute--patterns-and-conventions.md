# Patterns and conventions

How code in this repo is written. Lint rules enforce most of this; the rest is habit worth copying.

## Element immutability

Elements are immutable. Never assign properties on an element object. Use `mutateElement()` or `newElementWith()` from `packages/element/src/mutateElement.ts`, both of which stamp a new `version` and record the change for reconciliation and undo. Code that mutates in place breaks collaboration and history in ways tests rarely catch.

```ts
// Yes
mutateElement(element, { x: element.x + 10 });

// No
element.x += 10;
```

## Store updates and capture semantics

Element changes flow through the `Store` (`packages/element/src/store.ts`) with an explicit `CaptureUpdateAction`:

- `CaptureUpdateAction.IMMEDIATELY` — record for undo now
- `CaptureUpdateAction.EVENTUALLY` — coalesce with the next undoable change (used mid-gesture)
- `CaptureUpdateAction.NEVER` — no history entry (remote/collab updates, transient overrides)

If you write a mutation and forget to think about which of these applies, you'll produce either broken undo or a history entry for a visual-only change.

## Type imports

`import type` is required and separate, enforced by `consistent-type-imports` in `.eslintrc.json`:

```ts
import type { ExcalidrawElement } from "@excalidraw/element/types";
import { mutateElement } from "@excalidraw/element";
```

## DOM and window access

Never use bare `document` or `window` globals in the editor package. Derive them from the mounted node so the component works in iframes and non-default documents:

- Inside the editor: `this.unmountedRef`... in practice, use `app.ownerDocument` / `app.ownerWindow` (per `AGENTS.md`)
- Without an app instance: derive from the mounted node's `ownerDocument` and its `defaultView`

## Overriding types

When overriding properties of an existing type, prefer `Merge<Base, Overrides>` from `@excalidraw/common/utility-types` over `Omit<Base, keyof Overrides> & Overrides` (also `AGENTS.md`). The internal prop type does this: `type AppProps = Merge<ExcalidrawProps, InternalProps>` in `packages/excalidraw/types.ts`.

## State management rules

- No direct `jotai` imports. Use the per-editor store from `packages/excalidraw/editor-jotai.ts` inside the library, or `excalidraw-app/app-jotai.ts` in the app. ESLint blocks raw jotai imports to keep editor instances isolated.
- UI components receive `UIAppState`, not the full `AppState`, so canvas-frequent updates don't re-render panels (`packages/excalidraw/context/ui-appState.ts`).
- To subscribe to appState from a component, use the observer (`packages/excalidraw/components/AppStateObserver.ts`) or `useAppStateValue` (`packages/excalidraw/hooks/useAppStateValue.ts`) rather than reading state in render loops.

## Actions, not handlers

User-triggered commands are `Action` objects in `packages/excalidraw/actions/` with a `perform()` returning an `ActionResult` delta, plus optional `keyTest` (keyboard), `predicate` (menu visibility), and `PanelComponent` (properties panel contribution). Register new actions in `packages/excalidraw/actions/register.ts`. Hosts can register actions at runtime through the imperative API. Don't add ad-hoc keyboard handlers in the App class when an action fits.

## Package boundaries

- `packages/eslintrc.base.json` forbids foundation packages from importing `@excalidraw/excalidraw` (type-only imports allowed). Keep it that way: new shared logic goes down, not up.
- The known exception is `packages/utils/`, whose export façade still imports editor internals through build-time aliases (`scripts/buildUtils.js`). Don't add new imports like these; see [packages overview](packages).
- Within `packages/excalidraw`, importing from the `packages/excalidraw/index.tsx` barrel is banned (`no-restricted-imports` override in `.eslintrc.json`) — import the module directly.

## i18n

All user-facing strings go through translation keys: `t("labels.myString")` with the key added to `packages/excalidraw/locales/en.json`. Never edit locale files other than `en.json` by hand — Crowdin owns them (`crowdin.yml`), and the `.github/workflows/locales-coverage.yml` workflow updates them on the `l10n_master` branch.

## Styling

- SCSS in `packages/excalidraw/css/`; theme values are CSS variables defined in `packages/excalidraw/css/theme.scss` (light/dark) — no hard-coded colors in components.
- The app's own styles live in `excalidraw-app/index.scss`.
- Prettier formatting comes from `@excalidraw/prettier-config`; run `yarn fix` and don't hand-format.

## Commits and PRs

- Conventional commit PR titles with a required scope: `feat(editor)`, `fix(app)`, `chore(packages/excalidraw)`, `build`, `ci`, `docs`, `perf`, `refactor`, `revert` — enforced by `.github/workflows/semantic-pr-title.yml`, which also labels PRs with `s-app` / `s-editor` / `s-package`.
- Add changelog entries for user-visible changes under the right section in `packages/excalidraw/CHANGELOG.md` (`Features`, `Fixes`, `Chore`, `Refactor`) with a PR link, per its header comment.

## Performance habits worth copying

- Anything per-frame goes through the interactive canvas renderer, not React state (`packages/excalidraw/renderer/interactiveScene.ts`).
- Throttle/debounce persistently-updating outputs (collab broadcasts, autosave) rather than pushing every event.
- Expensive derived values (rough.js drawables, text measurement) are cached — respect the caches (`ShapeCache` in `packages/element/src/renderElement.ts`, `Fonts` metrics) and invalidate on mutation, not per frame.

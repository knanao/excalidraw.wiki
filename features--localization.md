# Localization

Active contributors: David, Aakansha, Marcel

The editor UI is fully translated through a single `t()` function backed by JSON dictionaries, with `en.json` as the source of truth. Translations are produced on Crowdin and synced into the repo; a language only appears in the editor once it is at least 85% translated.

## Purpose

Keep every user-visible string in one typed key space (`TranslationKeys` derived from `en.json`), let translators work on Crowdin instead of GitHub, and gate the language list on completion so users never pick a half-translated locale. The same mechanism powers interpolation and embedded markup, so strings with links and styled spans stay translatable.

## How it works

`t(path, replacement, fallback)` in `packages/excalidraw/i18n.ts` does a dot-path lookup in the current locale's data, falls back to `en.json`, then to an explicit fallback. `{{key}}` placeholders are replaced from the `replacement` object. A missing key throws in development and logs a warning with an empty string in production. Keys are typed as `NestedKeyOf<typeof fallbackLangData>`, so renaming a key in `en.json` breaks compilation at every call site.

`setLanguage` dynamically imports `packages/excalidraw/locales/<code>.json` (each locale is its own chunk, so only the selected language is downloaded), sets the document `dir` (`rtl` for RTL locales, `ltr` otherwise) and `lang` attribute, and updates an internal jotai atom. Components subscribe through the `useI18n` hook, which returns `{ t, langCode }` and re-renders when the atom changes — this matters for components rendered as `<Excalidraw>` children or memoized internally, which don't re-render on `appState` changes. In dev builds, two fake languages (`__test__`, `__test__.rtl`) render every key as `[[path]]` instead of translating, which makes untranslated strings and RTL layout issues visible while clicking through the editor.

Markup inside translations is handled by `packages/excalidraw/components/Trans.tsx`. A key such as `"Please <link>click {{location}}</link> to continue."` splits on tags and placeholders; each `<tag>` maps to a prop of the same name, which is a render function receiving the wrapped children (for example `(el) => <a href="...">{el}</a>`), and each `{{placeholder}}` maps to a plain prop. This keeps the translation file free of JSX while letting translators reorder sentences.

The translation supply chain runs through Crowdin:

```mermaid
flowchart LR
    DEV["en.json<br/>(source, in repo)"] -->|"crowdin.yml maps<br/>%locale%.json"| CROWDIN["Crowdin project"]
    CROWDIN -->|"translation PRs"| L10N["l10n_master branch"]
    L10N --> CI[".github/workflows/locales-coverage.yml"]
    CI -->|"yarn locales-coverage"| PCT["locales/percentages.json<br/>(bot-committed)"]
    CI -->|"locales-coverage:description"| PRDESC["PR description table"]
    PCT --> FILTER["languages array in i18n.ts<br/>drops locales < 85%"]
```

- `crowdin.yml` declares `/packages/excalidraw/locales/en.json` as the source and `/packages/excalidraw/locales/%locale%.json` as the per-language target.
- On pushes to `l10n_master`, `scripts/build-locales-coverage.js` flattens every locale file, counts non-empty keys, and writes `packages/excalidraw/locales/percentages.json`; a bot commits it if it changed.
- `scripts/locales-coverage-description.js` renders the coverage table into the "Update translations from Crowdin" PR description, bolding languages over the 85% threshold and linking mapped locales to their Crowdin editor.
- At runtime, `i18n.ts` builds the `languages` array from a hardcoded list, keeping only locales whose `percentages.json` value is `>= COMPLETION_THRESHOLD` (85), sorted by label, with `rtl: true` flags for Arabic, Farsi, and Hebrew.

On the app side, language detection and caching wrap `i18next-browser-languagedetector`:

- `excalidraw-app/app-language/language-detector.ts` initializes the detector and exposes `getPreferredLanguage()`, which matches the detected code (falling back to prefix matching, e.g. generic `zh` against `zh-CN`) against the filtered `languages` list, defaulting to English.
- `excalidraw-app/app-language/language-state.ts` holds the selected code in the `appLangCodeAtom` jotai atom; `useAppLangCode` persists every change through `languageDetector.cacheUserLanguage(langCode)` so the choice survives reloads.
- `excalidraw-app/app-language/LanguageList.tsx` is the dropdown that sets the atom.
- `excalidraw-app/App.tsx` passes the code as the `langCode` prop to `<Excalidraw>`; `packages/excalidraw/components/InitializeApp.tsx` resolves it against the `languages` list, calls `setLanguage`, and shows a loading message until the locale chunk is in.

## Integration points

- Every component in `packages/excalidraw/components/` reads strings through `t()` or `useI18n()`; actions label themselves with translation keys (for example `label: "labels.fileTitle"` in `packages/excalidraw/actions/actionExport.tsx`).
- Hosts can pass `langCode` to `<Excalidraw>` and render `LanguageList` (or their own picker) inside a menu.
- `excalidraw-app/tests/LanguageList.test.tsx` exercises the app-side selection flow (switching to `fr-FR` and asserting the UI re-renders); the `__test__` language is for manual key coverage while developing (see [testing](how-to-contribute--testing)).

## Entry points for modification

- New UI string: add the key to `packages/excalidraw/locales/en.json` (only), then use it via `t()` or `<Trans>` with the interpolation props.
- New language: do not write the JSON by hand. Request it via an issue so it gets added on Crowdin; once translations exist, add the locale to the `languages` list in `packages/excalidraw/i18n.ts` (with `rtl` if applicable) and to the maps in `scripts/locales-coverage-description.js` so the coverage table links it.
- Plural/gender handling or a new interpolation feature: `t()` and the regexes at the top of `Trans.tsx` are the whole surface.

## What not to do

- Do not edit locale files other than `en.json` directly — `packages/excalidraw/locales/README.md` is explicit that Crowdin manages them; hand edits get overwritten by the next sync.
- Do not commit `percentages.json` manually; the workflow owns it.
- Do not hardcode strings in components or actions; a raw string silently ships untranslated.
- Do not restructure `en.json` keys casually — Crowdin matches by key path, so renames lose existing translations.

## Key source files

| File | Role |
| --- | --- |
| `packages/excalidraw/i18n.ts` | `t()`, `languages` list, `setLanguage`, `useI18n`, 85% threshold |
| `packages/excalidraw/locales/en.json` | Source dictionary; all keys typed from here |
| `packages/excalidraw/components/Trans.tsx` | Markup interpolation for JSX translations |
| `packages/excalidraw/components/InitializeApp.tsx` | Resolves `langCode`, loads locale before first render |
| `packages/excalidraw/locales/percentages.json` | Generated per-language completion percentages |
| `scripts/build-locales-coverage.js` | Generates `percentages.json` from locale files |
| `scripts/locales-coverage-description.js` | Coverage table for sync PRs (threshold, Crowdin links) |
| `.github/workflows/locales-coverage.yml` | CI: regenerates percentages, updates PR descriptions |
| `crowdin.yml` | Source/target mapping for the Crowdin project |
| `excalidraw-app/app-language/language-detector.ts` | Browser language detection (i18next wrapper) |
| `excalidraw-app/app-language/language-state.ts` | Selected-language atom and caching |
| `excalidraw-app/app-language/LanguageList.tsx` | Language dropdown used in the app UI |

Related: [app wiring](apps--excalidraw-app) for where `langCode` originates, and [architecture](overview--architecture) for the package layering.

# Theming

Active contributors: David, Márk, Marcel

Excalidraw has exactly two themes — `light` and `dark` — carried by the `THEME` constants and `appState.theme`. The UI switches through CSS variables in `theme.scss`, the canvas and exports switch through `renderConfig.theme`, and the app adds persistence, a `system` mode, and an inline bootstrap script that prevents a white flash on load.

## Purpose

Give the editor, the app shell, and exported files a consistent light/dark appearance from one switch, and let hosts re-skin the UI with CSS variable overrides rather than a fork. Export dark mode is deliberately decoupled from editor dark mode, so you can work in dark and still export a light-looking image (or the reverse).

## How it works

The constants live in `packages/common/src/constants.ts`: `THEME = { LIGHT: "light", DARK: "dark" }`, plus `DARK_THEME_FILTER = "invert(93%) hue-rotate(180deg)"`. The `Theme` type comes from `@excalidraw/element/types`.

Editor side: `<Excalidraw theme={...}>` seeds `appState.theme` in `packages/excalidraw/components/App.tsx` (initial state also defaults `exportWithDarkMode` to the current theme), and action results fall back to `props.theme` when unset. Two things react to `state.theme`:

- The editor root element gets the `theme--dark` class toggled on it (`excalidrawContainerRef.current.classList.toggle("theme--dark", ...)`), which is what activates the CSS half.
- The renderers receive `theme` through their render config. `packages/excalidraw/renderer/staticScene.ts` picks grid line colors per theme; `packages/excalidraw/renderer/interactiveScene.ts` keeps theme-keyed palettes for binding highlights, midpoint markers, and search matches, and maps light-mode UI colors to dark-mode counterparts with `applyDarkModeFilter` from `packages/common/src/colors.ts`. Element colors themselves (strokes, fills) are user-chosen and never rewritten by the theme.

The CSS half is `packages/excalidraw/css/theme.scss`: about 200 variable declarations on `.excalidraw` for light mode, overridden under `.excalidraw.theme--dark` for dark. That includes the surface ramp (`--color-surface-*`, `--color-on-surface`), brand colors (`--color-primary*`), island/popup backgrounds, shadows, and `--theme-filter`, which holds the invert+hue-rotate filter and is applied to embedded SVG previews (library items in `packages/excalidraw/components/LibraryUnit.scss`, the share dialog) so light-styled SVGs look right on dark backgrounds.

Exports: `exportWithDarkMode` is its own `AppState` flag. `exportToCanvas` and `exportToSvg` in `packages/excalidraw/scene/export.ts` render with `THEME.DARK` when it is set; on the SVG path each element color is passed through `applyDarkModeFilter` (the JS equivalent of the CSS filter, since SVG files can't rely on a stylesheet), frame label colors pick `FRAME_STYLE.nameColorDarkTheme`, and embedded SVG images get an explicit `filter` attribute. The `actionExportWithDarkMode` action also records a `sessionExportThemeOverride`. Details on [export](features--export).

App side, `excalidraw-app/useHandleAppTheme.ts` owns the user preference:

```mermaid
flowchart TD
    LS["localStorage<br/>excalidraw-theme:<br/>light / dark / system"] --> HOOK["useHandleAppTheme"]
    MQ["matchMedia(prefers-color-scheme: dark)"] -->|"change events (system mode only)"| HOOK
    HOOK -->|"editorTheme"| EXC["<Excalidraw theme=...>"]
    EXC --> APPSTATE["appState.theme"]
    APPSTATE --> CLS["theme--dark class<br/>+ renderConfig.theme"]
    EXC -->|"onThemeChange"| HOOK
```

The hook reads the stored value (defaulting to light), listens to the `prefers-color-scheme` media query only while in `system` mode, and persists every change back. The app passes the resolved `editorTheme` down and routes the editor's `onThemeChange` back into `setAppTheme`, so the editor's own dark-mode toggle updates the stored preference.

The no-flash script sits inline in `excalidraw-app/index.html`, before any CSS loads: it reads `excalidraw-theme` from localStorage (resolving `system` through `matchMedia`) and toggles `html.dark`, which sets `background-color: #121212` immediately. Without it, a dark-mode user gets a white document while the JS bundle parses.

Hosts customize the look by overriding the variables with higher-specificity selectors, per `dev-docs/docs/@excalidraw/excalidraw/customizing-styles.mdx`:

```css
.your-app .excalidraw {
  --color-primary: #e64980;
}
.your-app .excalidraw.theme--dark {
  --color-primary: #d64c7e;
}
```

The documented set worth overriding is the `--color-primary*` family plus `--color-primary-contrast-offset`, a Chubb-illusion contrast fix the app itself sets in `excalidraw-app/index.scss`.

## Integration points

- The editor component: `theme` and `onThemeChange` props in `packages/excalidraw/components/App.tsx`; `UIAppState.theme` for child components reading the current theme.
- Renderers: `renderConfig.theme` in `packages/excalidraw/renderer/staticScene.ts`, `interactiveScene.ts`, and `packages/excalidraw/renderer/staticSvgScene.ts` — see [rendering](packages--excalidraw--rendering).
- Export dialogs: the dark-mode switch in `packages/excalidraw/components/ImageExportDialog.tsx` drives `actionExportWithDarkMode`.
- App: `useHandleAppTheme` in `excalidraw-app/App.tsx`, the `html.dark` bootstrap in `excalidraw-app/index.html`, and variable overrides in `excalidraw-app/index.scss`.

## Entry points for modification

- New UI color or surface: add or change the variable in `packages/excalidraw/css/theme.scss` in both the light block and the `theme--dark` override.
- New theme-aware canvas color: use the theme-keyed pattern in `interactiveScene.ts` (`{ [THEME.LIGHT]: ..., [THEME.DARK]: ... }`) rather than an `if`, or `applyDarkModeFilter` for computed colors.
- Default export theme behavior: `exportWithDarkMode` initialization and `actionExportWithDarkMode` in `packages/excalidraw/actions/actionExport.tsx`.
- App theme storage or system-mode semantics: `excalidraw-app/useHandleAppTheme.ts` — keep the inline script in `excalidraw-app/index.html` in sync with whatever key or values you introduce, or dark reloads will flash again.

## Key source files

| File | Role |
| --- | --- |
| `packages/common/src/constants.ts` | `THEME`, `DARK_THEME_FILTER`, theme-keyed style constants |
| `packages/common/src/colors.ts` | `applyDarkModeFilter` / `removeDarkModeFilter` color math |
| `packages/excalidraw/css/theme.scss` | Light and dark CSS variable definitions |
| `packages/excalidraw/components/App.tsx` | `appState.theme` wiring, `theme--dark` class toggle, props |
| `packages/excalidraw/renderer/interactiveScene.ts` | Theme-keyed canvas UI colors (selection, bindings, search) |
| `packages/excalidraw/renderer/staticScene.ts` | Theme-aware grid rendering |
| `packages/excalidraw/scene/export.ts` | `exportWithDarkMode` handling in canvas/SVG export |
| `excalidraw-app/useHandleAppTheme.ts` | Preference persistence, `system` mode, media query listener |
| `excalidraw-app/index.html` | Pre-paint `html.dark` bootstrap to avoid white flash |
| `dev-docs/docs/@excalidraw/excalidraw/customizing-styles.mdx` | Host-facing override guide |

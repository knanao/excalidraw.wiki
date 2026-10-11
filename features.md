# Features

Active contributors: David, Márk, Ryan

This section documents capabilities that users see as features rather than as architecture: getting scenes out of the editor, translating the UI, switching themes, generating diagrams from text, and turning pasted spreadsheet data into charts. Each of them spans package boundaries, so they get their own pages instead of living under a single [package page](packages).

## Pages

- [Export](features--export) — turning a scene into PNG, SVG, clipboard contents, or `.excalidraw` JSON. The pipeline runs from the `@excalidraw/utils` façade through `packages/excalidraw/scene/export.ts` into the same renderers the editor draws with, and it can embed the whole scene inside the exported file.

- [Localization](features--localization) — every editor string goes through `t()` with `packages/excalidraw/locales/en.json` as the source dictionary. Translations are owned by Crowdin, shipped through the `l10n_master` branch, and gated at 85% completion before a language appears in the UI.

- [Theming](features--theming) — light and dark themes driven by `appState.theme`. The UI switches through CSS variables in `packages/excalidraw/css/theme.scss`, the canvas and exports switch through `renderConfig.theme`, and the app adds its own persistence plus a no-flash bootstrap script.

- [Text to diagram and AI](features--text-to-diagram) — the TTD dialog with its two tabs: a deterministic Mermaid parser and an AI chat that streams Mermaid from a host-provided backend. Also covers pasting Mermaid definitions and the diagram-to-code "magic frames".

- [Charts from spreadsheets](features--charts) — pasting spreadsheet cells opens a dialog with bar, line, and radar previews. Parsing lives in `packages/excalidraw/charts/charts.parse.ts`; the renderers emit ordinary editable elements, not a special chart type.

## Where to look instead

The internals these features build on are documented elsewhere and not repeated here: the [rendering pipeline](packages--excalidraw--rendering) (the rough.js drawables that exports reuse), [text and fonts](packages--excalidraw--text-and-fonts) (the font loading and wasm subsetting behind export font inlining), [scene serialization](packages--excalidraw--scene-data), the [export façade package](packages--utils), the [public helper API](api--utilities), and [app wiring](apps--excalidraw-app). For the overall layering, start at [architecture](overview--architecture).

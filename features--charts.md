# Charts from spreadsheets

Active contributors: David, Márk, Ryan

Pasting spreadsheet cells into the canvas opens a dialog offering bar, line, and radar charts built from the data. Parsed cells become a small `Spreadsheet` structure, the renderers emit ordinary excalidraw elements (rectangles, lines, text), and the result is fully editable — there is no special chart element type.

## Purpose

Bridge the clipboard gap between spreadsheet apps and the whiteboard. The detection accepts what Excel, Google Sheets, and TSV/CSV/semicolon-separated text put on the clipboard, and the output must behave like hand-drawn shapes: selectable, restylable, and exportable through the normal [export](features--export) pipeline.

## How it works

```mermaid
flowchart TD
    PASTE["Paste event<br/>App.clipboard.ts"] -->|"tryParseSpreadsheet(text)"| PARSE["charts.parse.ts<br/>delimiter scoring + cell parsing"]
    PARSE -->|"ok: Spreadsheet"| DIALOG["openDialog: charts<br/>PasteChartDialog.tsx"]
    DIALOG -->|"per type + colorSeed"| VALID["isSpreadsheetValidForChartType"]
    VALID --> RENDER["renderSpreadsheet<br/>charts/index.ts dispatch"]
    RENDER --> BAR["charts.bar.ts"]
    RENDER --> LINE["charts.line.ts"]
    RENDER --> RADAR["charts.radar.ts"]
    BAR & LINE & RADAR --> ELS["NonDeletedExcalidrawElement[]"]
    ELS -->|"SVG preview via exportToSvg"| DIALOG
    ELS -->|"onInsertElements"| CANVAS["Canvas"]
```

Detection: on a non-plain paste of text, the paste dispatcher in `packages/excalidraw/components/App.clipboard.ts` calls `tryParseSpreadsheet`; if it returns `ok`, the app state opens the charts dialog with `{ data, rawText }`. Plain paste (Shift held) skips all smart-paste handling.

Parsing (`packages/excalidraw/charts/charts.parse.ts`): `tryParseSpreadsheet` scores tab, comma, and semicolon as delimiters — preferring a candidate that produces consistent row lengths and the most columns, with ties broken in the order tab, comma, semicolon. Every row must have the same column count. `tryParseNumber` accepts signed numbers with currency prefixes (`$`, `€`, `£`, `¥`, `₩`), thousands commas, and `%` suffixes. `tryParseCells` then handles three shapes:

- More than two columns: an all-non-numeric first row is a header; each value column becomes a series titled from the header (`Series N` fallback), and the first column becomes labels. When value columns outnumber data rows, the table is transposed — rows become series and columns become labels — which is what lets wide data produce multi-axis radar charts.
- Two columns: labels plus one series, requiring at least two data rows; the second header cell becomes the title.
- One column: numeric values with an optional title header, at least two values.

The result is `Spreadsheet { title, labels, series: [{ title, values }] }` or `{ ok: false, reason }` from `packages/excalidraw/charts/charts.types.ts`.

Rendering: `renderSpreadsheet(chartType, spreadsheet, x, y, colorSeed)` in `packages/excalidraw/charts/index.ts` dispatches to the three renderers, all of which return plain element arrays:

- `charts.bar.ts` — clusters rectangles via `newElement` for each series across each label slot; multi-series bars switch to solid fill with per-series colors, single-series bars keep the hachure fill over a background color; rotated x-axis labels and a legend come from shared helpers.
- `charts.line.ts` — one polyline per series via `newLinearElement` (`strokeWidth: 2`), over the same axes, grid, and legend.
- `charts.radar.ts` — a web of grid rings and radial axes, one polygon line per series, axis labels, and a logarithmic value scale when a single series spans a max-to-min ratio of at least 100 (`RADAR_SINGLE_SERIES_LOG_SCALE_THRESHOLD`); the chart title uses the Lilita One font. It returns `null` if the data is not valid for radar.

Shared geometry and color logic live in `charts.helpers.ts`: `getCartesianChartLayout` (slot widths, gaps, and heights from the constants in `packages/excalidraw/charts/charts.constants.ts`), `chartBaseElements` (axes and grid at `GRID_OPACITY` 10), `chartXLabels` (rotation and truncation to `CARTESIAN_LABEL_*` bounds), `createSeriesLegend`, and the color scheme — `getSeriesColors` pulls from `getAllColorsSpecificShade(DEFAULT_CHART_COLOR_INDEX)`, offset by `getColorOffset`, which hashes the `colorSeed` so previews and insertions are reproducible.

Styling maps onto standard element properties through `commonProps` in `packages/excalidraw/charts/charts.constants.ts` — `fillStyle: "hachure"`, the default font family and size, `opacity: 100`, `roughness: 1`, `strokeColor: COLOR_PALETTE.black`, `strokeWidth: 1`, `strokeStyle: "solid"`, `roundness: null`, `verticalAlign: MIDDLE`, `locked: false`. The comment in that file spells out why: selecting a chart group should show stable values in the properties panel. Text elements (labels, legend, title) are created with `newTextElement`.

The dialog (`packages/excalidraw/components/PasteChartDialog.tsx`) previews each chart type the data supports — `isSpreadsheetValidForChartType` requires at least two dimensions for bar/line and three for radar — by rendering the elements to an SVG via `exportToSvg` (with `skipInliningFonts: true`, then removing the `.style-fonts` style node), dark-mode aware through `exportWithDarkMode` tied to `appState.theme`. A reshuffle button re-rolls `colorSeed` (`Math.random()`), a plaintext card inserts the raw text as a text element instead, and choosing a chart calls `app.onInsertElements` and tracks `trackEvent("paste", "chart", chartType)`.

Hosts get the same pieces: `tryParseSpreadsheet`, `renderSpreadsheet`, and `isSpreadsheetValidForChartType` are re-exported from `packages/excalidraw/index.tsx`, so an embedding app can build its own paste-to-chart flow without the dialog.

## Integration points

- Paste routing: `insertClipboardContent` in `packages/excalidraw/components/App.clipboard.ts` — spreadsheet parsing runs before image/SVG, element, mermaid, and embeddable-URL handling, and only for non-plain pastes.
- Element factories: `newElement`, `newLinearElement`, `newTextElement`, `measureText` from `@excalidraw/element` (see the [element package](packages--element)); no new element types or custom properties are introduced.
- Previews: the same `exportToSvg` used by [export](features--export) and [rendering](packages--excalidraw--rendering).
- Analytics: `trackEvent("paste", "chart", chartType)` fires from `PasteChartDialog.tsx` via `packages/excalidraw/analytics.ts`.

## Entry points for modification

- New chart type: add a renderer in `packages/excalidraw/charts/`, register it in the `ChartType` union (`@excalidraw/element/types`), the `renderSpreadsheet` dispatch in `charts/index.ts`, the validity check in `charts.helpers.ts`, and the dialog's type list in `PasteChartDialog.tsx`.
- Parser behavior (delimiters, number formats, wide-format transpose): `tryParseCells`/`tryParseNumber` in `charts.parse.ts`.
- Layout and sizing constants: `packages/excalidraw/charts/charts.constants.ts` — most spacing values used by all three renderers are defined there.
- Dialog behavior (preview, reshuffle, plaintext option): `packages/excalidraw/components/PasteChartDialog.tsx`.

## Key source files

| File | Role |
| --- | --- |
| `packages/excalidraw/charts/charts.parse.ts` | Delimiter scoring, number/cell parsing, `tryParseSpreadsheet` |
| `packages/excalidraw/charts/charts.types.ts` | `Spreadsheet`, `ParseSpreadsheetResult`, `ChartElements` |
| `packages/excalidraw/charts/charts.helpers.ts` | Layout, axes, labels, legend, series colors, validity |
| `packages/excalidraw/charts/charts.constants.ts` | Geometry constants and shared `commonProps` |
| `packages/excalidraw/charts/charts.bar.ts` | Bar chart renderer |
| `packages/excalidraw/charts/charts.line.ts` | Line chart renderer |
| `packages/excalidraw/charts/charts.radar.ts` | Radar chart renderer |
| `packages/excalidraw/charts/index.ts` | `renderSpreadsheet` dispatch and public exports |
| `packages/excalidraw/components/PasteChartDialog.tsx` | Type previews, reshuffle, insert flow |
| `packages/excalidraw/components/App.clipboard.ts` | Paste dispatch that opens the dialog |
| `packages/excalidraw/charts.test.ts` | Parser unit tests |
| `packages/excalidraw/tests/charts.test.tsx` | Paste-to-chart tests with element snapshots |

The parser tests in `packages/excalidraw/charts.test.ts` are the fastest check when touching `charts.parse.ts`; see [testing](how-to-contribute--testing) for how to run them.

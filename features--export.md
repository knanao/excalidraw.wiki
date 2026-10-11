# Export

Active contributors: David, Márk, Ryan

A scene can leave the editor as a PNG, an SVG, a clipboard payload, or a `.excalidraw` JSON file — and in the two image formats the whole scene can be embedded inside the file, so dragging the exported image back into Excalidraw restores it. Everything funnels through one core module, `packages/excalidraw/scene/export.ts`, which reuses the same renderers the editor canvas uses.

## Purpose

Provide four export targets (PNG, SVG, clipboard, JSON) with consistent options — background, padding, scale, dark mode, embedded scene — from both the UI dialogs and the programmatic API that npm hosts get. The same machinery also renders chart previews, library item thumbnails, and mermaid preview canvases, so any improvement to the pipeline shows up in all of them.

## How it works

The public entry points live in `packages/utils/src/export.ts` (`exportToCanvas`, `exportToBlob`, `exportToSvg`, `exportToClipboard`), re-exported from `packages/excalidraw/index.tsx`. The façade restores elements and app state before exporting (`restoreElements` with `deleteInvisibleElements: true`, `restoreAppState`), then delegates to the core:

```mermaid
flowchart TD
    HOST["Host / UI caller"] -->|"exportToBlob / exportToSvg / exportToClipboard"| FACADE["packages/utils/src/export.ts<br/>restore + normalize"]
    FACADE --> CANVAS["exportToCanvas<br/>scene/export.ts"]
    FACADE --> SVG["exportToSvg<br/>scene/export.ts"]
    CANVAS -->|"renderStaticScene, isExporting: true"| RC["rough.js drawables<br/>renderer/staticScene.ts"]
    SVG -->|"renderSceneToSvg, rough.svg"| RS["renderer/staticSvgScene.ts"]
    CANVAS --> BLOB["canvas.toBlob<br/>+ optional PNG scene embed"]
    SVG --> SVGEL["SVGSVGElement<br/>+ optional metadata scene embed"]
```

`exportToCanvas` in `packages/excalidraw/scene/export.ts` first loads the fonts the elements use (`Fonts.loadElementsFonts`, see [text and fonts](packages--excalidraw--text-and-fonts)). It then computes a frame-rendering config, prepares the element list, measures bounds with `getCommonBounds` plus `exportPadding` (default 10px from `DEFAULT_EXPORT_PADDING`, 0 when exporting a single frame), creates a canvas scaled by `exportScale`, refreshes the image cache, and renders through `renderStaticScene` with `isExporting: true` and the theme flipped to `THEME.DARK` when `exportWithDarkMode` is set. When frame names are enabled, frame labels are converted into temporary text elements (`addFrameLabelsAsTextElements`) since the editor renders them in DOM, not on canvas.

`exportToSvg` builds the SVG root by hand: viewBox and scaled width/height, an optional scene payload in a `<metadata>` element (`encodeSvgBase64Payload`, base64 of `serializeAsJSON(..., "local")` wrapped in `payload-start`/`payload-end` comments, `payload-version: 2`), clip paths for each frame, a `<style class="style-fonts">` block with `@font-face` declarations, and a background rect. Fonts are inlined as subsets of only the glyphs actually used — `Fonts.generateFontFaceDeclarations` in `packages/excalidraw/fonts/Fonts.ts` drives HarfBuzz and woff2 wasm modules in `packages/excalidraw/subset/`; `skipInliningFonts: true` skips this (library previews do, and strip the style block afterwards). Elements are drawn with `renderSceneToSvg` using `rough.svg`; the dark-mode variant applies `applyDarkModeFilter` from `packages/common/src/colors.ts` per color, which is the JS equivalent of the CSS `invert(93%) hue-rotate(180deg)` filter.

Embeddables (web videos, PDFs) in exports: canvas export disables them entirely (`embedsValidationStatus: new Map()` — an empty map means "don't render embeddables"). SVG export takes an explicit `renderEmbeddables` opt; when true, embeddable elements render as a `<foreignObject>` containing an `<iframe>` pointing at the embed link, otherwise as the rough.js placeholder plus an `<a>` link.

Scene embedding: PNG export appends a `tEXt` chunk (`encodePngMetadata` in `packages/excalidraw/data/image.ts`, keyword `MIME_TYPES.excalidraw`) and saves with a `.excalidraw.png` extension; SVG embeds the metadata payload above (`.excalidraw.svg`). `decodeSvgBase64Payload` and `getTEXtChunk` read them back.

Clipboard is a mixed-content format, handled in `packages/excalidraw/clipboard.ts`. Copying elements serializes `{ type: "excalidrawClipboard", elements, files }` (`serializeAsClipboardJSON`; elements copied out of a not-copied frame get their `frameId` stripped) and writes it under both `application/vnd.excalidraw.clipboard+json` and `text/plain`. `copyTextToSystemClipboard` falls back in three steps: `clipboardEvent.setData`, then `navigator.clipboard.writeText`, then an off-screen `execCommand("copy")` textarea. PNG clipboard goes through `copyBlobToClipboardAsPng`, which passes a `Promise<ClipboardItem>` because Safari requires synchronous construction. Pasting reverses this: `readSystemClipboard` plus HTML parsing (`parseHTMLTree`) yield either excalidraw elements, mixed text/image content, or plain text — see the paste dispatch in `packages/excalidraw/components/App.clipboard.ts`.

Export options: `exportBackground` (forced `true` for JPG, with a warning), `exportPadding`, `exportScale` (`EXPORT_SCALES` is 1/2/3), `exportWithDarkMode`, `exportEmbedScene`, `quality` (0.92 default for jpeg, 0.8 otherwise; ignored for PNG), `maxWidthOrHeight` (scales down, falling back to `exportScale` for smaller content), `getDimensions`, and `exportingFrame`.

## Integration points

- The in-app image flow: `packages/excalidraw/components/ImageExportDialog.tsx` renders a live canvas preview and buttons for PNG, SVG, and copy-PNG-to-clipboard, which call `App.onExportImage` → `exportCanvas` in `packages/excalidraw/data/index.ts`. `prepareElementsForExport` (same file) resolves selection-only exports and detects a single selected frame; `exportCanvas` prepends `SVG_DOCUMENT_PREAMBLE` to SVG files and embeds PNG metadata when `exportEmbedScene` is on.
- The in-app JSON flow: `packages/excalidraw/components/JSONExportDialog.tsx` offers save-to-disk (`actionSaveFileToDisk` → `saveAsJSON`), a shareable link (`onExportToBackend`), and a `renderCustomUI` escape hatch that replaces the cards entirely (excalidraw.com plugs its Excalidraw+ export UI in there).
- Registered actions in `packages/excalidraw/actions/actionExport.tsx` persist the toggles (`actionChangeExportBackground`, `actionChangeExportEmbedScene`, `actionChangeExportScale`, `actionExportWithDarkMode`) and drive saving: `Ctrl/Cmd+S` saves to the active file handle, `Ctrl/Cmd+Shift+S` saves to disk, `Ctrl/Cmd+O` loads a scene.
- Host interception: the `onExport` prop receives export intents (including `"json"`) and can stream progress, which `handleOnExportResult` renders as a toast with a progress bar.
- Library previews (`packages/excalidraw/hooks/useLibraryItemSvg.ts`, `packages/excalidraw/components/PublishLibrary.tsx`) and the mermaid/chart preview canvases call the same helpers with `skipInliningFonts: true`.

## Entry points for modification

- New output format or export option: add it to `packages/utils/src/export.ts` (façade) and `packages/excalidraw/scene/export.ts` (core), then expose it in `packages/excalidraw/index.tsx`.
- Changes to what gets rendered (padding, frames, labels): `prepareElementsForRender`, `getFrameRenderingConfig`, and `getCanvasSize` in `packages/excalidraw/scene/export.ts`.
- Embeddable rendering in SVG: the `iframe`/`embeddable` case in `packages/excalidraw/renderer/staticSvgScene.ts` — see [rendering](packages--excalidraw--rendering).
- Scene embed format: `encodeSvgBase64Payload` / `decodeSvgBase64Payload` in `packages/excalidraw/scene/export.ts` and `packages/excalidraw/data/image.ts`; the JSON itself is [scene serialization](packages--excalidraw--scene-data).

## Key source files

| File | Role |
| --- | --- |
| `packages/excalidraw/scene/export.ts` | Core `exportToCanvas` / `exportToSvg`, scene payload encode/decode, bounds and padding |
| `packages/utils/src/export.ts` | Public façade: restore, blob/clipboard wrappers, scaling and quality options |
| `packages/excalidraw/clipboard.ts` | Element clipboard JSON, system clipboard fallbacks, paste parsing |
| `packages/excalidraw/data/index.ts` | `exportCanvas`, `prepareElementsForExport`, file saving |
| `packages/excalidraw/data/image.ts` | PNG `tEXt` metadata encode/decode |
| `packages/excalidraw/components/ImageExportDialog.tsx` | Image export UI with live preview |
| `packages/excalidraw/components/JSONExportDialog.tsx` | Save/share JSON UI |
| `packages/excalidraw/actions/actionExport.tsx` | Export settings actions and save/load keybindings |
| `packages/excalidraw/fonts/Fonts.ts` | Font loading and `@font-face` subsetting for SVG export |

Testing for this area is snapshot-driven; see [testing](how-to-contribute--testing) and the export-related fixtures under `packages/excalidraw/tests/`.

# Text and fonts

Active contributors: Marcel, zsviczian, David

The editor ships its own font families and loads only the glyphs a scene actually uses. Text is edited through a `contenteditable` overlay that is positioned over the canvas, while the canvas draws the committed text. Fonts are fetched from a CDN by default, can be self-hosted, and are subsetted to the used codepoints before being embedded in exports.

## Purpose

Make the editor's hand-drawn typography available offline and at a small size. Every family is registered once with its metrics and font faces; a scene loads the faces it needs for the characters it contains, and export inlines a subsetted copy so a saved image does not depend on the viewer's fonts.

## Directory layout

```
packages/excalidraw/
├── fonts/
│   ├── Fonts.ts               registration, loading, scene font lifecycle, export declarations
│   ├── ExcalidrawFontFace.ts  one face: URL resolution, fetch, CSS generation
│   ├── index.ts               re-exports Fonts
│   ├── fonts.css              UI-only fonts (Assistant), replaced during app build
│   ├── wasm/                  generated base64 wasm modules (do not edit)
│   ├── Excalifont/ Virgil/ Nunito/ Lilita/ Cascadia/ ComicShanns/
│   ├── Liberation/ Helvetica/ Xiaolai/ Emoji/ Assistant/
│   └── <Family>/index.ts      per-family ExcalidrawFontFaceDescriptor lists
├── subset/
│   ├── subset-main.ts         public entry: subset by codepoints, worker pool, fallback
│   ├── subset-shared.chunk.ts decompress → hb-subset → compress, base64 encoding
│   ├── subset-worker.chunk.ts worker entry point
│   ├── harfbuzz/              hb-subset loader + generated wasm
│   └── woff2/                 woff2 loader + generated wasm
├── workers.ts                 WorkerPool (idle short-lived workers)
├── wysiwyg/textWysiwyg.tsx    contenteditable text editor overlay
└── textAutoResizeHandle.ts    handle geometry for fixed-width text
```

Measurement and wrapping live in `@excalidraw/element`; see [../element/text-layout.md](packages--element--text-layout).

## Key abstractions

| Name | File | Role |
| --- | --- | --- |
| `Fonts` | `packages/excalidraw/fonts/Fonts.ts` | Static registry plus per-scene loader; `loadSceneFonts`, `loadElementsFonts`, `onLoaded`, `generateFontFaceDeclarations` |
| `ExcalidrawFontFace` | `packages/excalidraw/fonts/ExcalidrawFontFace.ts` | One font face: URL list, fetch, subset, `toCSS` |
| `FONT_METADATA` | `packages/common/src/font-metadata.ts` | Per-family metrics: `unitsPerEm`, `ascender`, `descender`, `lineHeight` |
| `FONT_FAMILY` | `packages/common/src/constants.ts` | Numeric family ids stored on text elements |
| `subsetWoff2GlyphsByCodepoints` | `packages/excalidraw/subset/subset-main.ts` | Subset a woff2 buffer to a codepoint set, as a data URL |
| `subsetToBinary` | `packages/excalidraw/subset/subset-shared.chunk.ts` | The actual decompress/subset/compress pipeline |
| `WorkerPool` | `packages/excalidraw/workers.ts` | Pool of idle module workers with a TTL |
| `textWysiwyg` | `packages/excalidraw/wysiwyg/textWysiwyg.tsx` | The editing overlay |
| `charWidth` | `packages/element/src/textMeasurements.ts` | Per-font, per-codepoint width cache |
| `isMeasureTextSupported` | `packages/element/src/textMeasurements.ts` | Probes the canvas measureText API |

## How it works

### Shipped families

`FONT_FAMILY` in `packages/common/src/constants.ts` assigns a stable number to each family, because elements store the number, not the name: Virgil (1), Helvetica (2), Cascadia (3), Excalifont (5), Nunito (6), Lilita One (7), Comic Shanns (8), Liberation Sans (9), Assistant (10, legacy). `Fonts.init` registers Cascadia, Comic Shanns, Excalifont, Helvetica, Liberation Sans, Lilita One, Nunito, and Virgil, plus two fallback-only families: Xiaolai (CJK hand-drawn) and Segoe UI Emoji. Helvetica is a local system font, and Liberation Sans exists for server-side PDF and PNG export. Each family's `index.ts` module (for example `packages/excalidraw/fonts/Excalifont/index.ts`) exports an array of `ExcalidrawFontFaceDescriptor` values (a URI plus optional descriptors).

`FONT_METADATA` in `packages/common/src/font-metadata.ts` holds the metrics each family needs for line height and baseline math; `Fonts.register` falls back to Excalifont metrics when a family has none.

### Registration and loading

`Fonts.registered` is a lazily built static map from family number to `{ metadata, fontFaces }`, built once per process so the descriptors are shared across editor instances. Loading a scene runs `Fonts.loadSceneFonts`, which collects the unique families and, per family, the set of characters used in `originalText`. `loadFontFaces` adds every registered `FontFace` to `document.fonts`, then walks the families through a `PromisePool` with a concurrency of 10, calling `document.fonts.load(font, text)` with the family's actual characters. Passing the characters matters: the browser only loads the unicode-range faces that cover them. `Fonts.loadElementsFonts` is the same path for callers without a scene, and it is the default `loadFonts` in `exportToCanvas`.

When faces finish loading, `Fonts.onLoaded` runs. It keys each face by family, style, weight, and unicode range, bails if nothing is new, and otherwise invalidates the affected text: it deletes their `ShapeCache` entries, clears their `charWidth` cache (stale fallback-font metrics would produce wrong wrapping), deletes the container shape too when the text is a label, and triggers a scene update. This is what makes text re-render once a webfont arrives.

### Asset resolution

`ExcalidrawFontFace.createUrls` turns a descriptor URI into an ordered URL list. A `data:` URI stays as-is, a local font (the `LOCAL_FONT_PROTOCOL` prefix) has no URL, and an `http` URI becomes one URL. For a relative path it consults `window.EXCALIDRAW_ASSET_PATH`, which may be a single string or an array of base paths, and appends a fallback URL on `esm.sh` pinned to the package version. `fetchFont` fetches with `cache: "force-cache"`, relying on the stable hash suffix in the font URL for freshness. `getContent` walks the URL list in order, subsetting the first buffer it can fetch and returning the last URL verbatim if all fetches fail.

The UI-only Assistant faces are declared in `packages/excalidraw/fonts/fonts.css` instead, because they are needed before the editor initializes and cannot go through `EXCALIDRAW_ASSET_PATH`.

### The wasm subsetting pipeline

```mermaid
graph TD
    A["ExcalidrawFontFace.getContent(codepoints)"] --> B["fetchFont(url)"]
    B --> C["subsetWoff2GlyphsByCodepoints(buffer, codepoints)"]
    C --> D{"workers available?"}
    D -->|yes| E["WorkerPool.postMessage(Subset)"]
    E --> F["subset-worker.chunk: subsetToBinary"]
    D -->|no| G["subsetToBase64 (main thread)"]
    F --> H["decompress woff2"]
    G --> H
    H --> I["hb-subset with codepoint set"]
    I --> J["compress to woff2"]
    J --> K["base64 on the main thread"]
    K --> L["data:font/woff2;base64,..."]
    C -.->|worker error| G
```

`subsetToBinary` in `packages/excalidraw/subset/subset-shared.chunk.ts` is the pipeline: decompress the woff2 buffer, call `subset` from the HarfBuzz loader with a `Set` of codepoints, and compress the result back to woff2. The shared chunk is loaded dynamically so that it becomes a separate module used by both the main thread and the worker, and it deliberately imports nothing else, so the worker chunk does not pull in the main bundle.

`subset-main.ts` prefers a worker. It lazily imports the worker chunk, creates a `WorkerPool` over the worker URL, copies the buffer, transfers it, and runs `toBase64` on the main thread to avoid copying a large binary string between threads. If workers are unavailable (Node, jsdom) or fail, it falls back to `subsetToBase64` on the main thread and disables workers for the rest of the session. The worker URL comes from `import.meta.url` in `subset-worker.chunk.ts`; when that is undefined the pool reports a `WorkerUrlNotDefinedError`.

The two wasm modules are embedded as base64 TypeScript modules, each carrying the license header and a small `__toBinary` decoder: the woff2 module (from `fonteditor-core`'s `woff2.wasm`) and the HarfBuzz module (from `harfbuzzjs`'s `hb-subset.wasm`). Nothing needs to be fetched at runtime for subsetting. Caveat: `scripts/buildWasm.js` writes its outputs to `packages/excalidraw/fonts/wasm/`, but the modules the code actually imports live under `packages/excalidraw/subset/woff2/` and `packages/excalidraw/subset/harfbuzz/`, so regenerating the wasm today means fixing the script's destination first. See [tooling](how-to-contribute--tooling).

`ExcalidrawFontFace.toCSS` uses the subset result for export. It first tests the requested characters against the face's `unicodeRange` (converted to a regex), and returns `undefined` when they do not fall in the range, so faces that cannot contribute are skipped. Otherwise it returns an `@font-face` rule with the subsetted data URL as the source.

### Applying fonts during export

`exportToCanvas` calls `Fonts.loadElementsFonts` before rendering, so the canvas has real glyphs to measure and draw. `exportToSvg` calls `Fonts.generateFontFaceDeclarations`, which builds the CSS declarations with the same subsetting path, orders them so CJK fallbacks are defined first and overridden by the primary families, and appends them to a `<style>` element in the SVG. Passing `skipInliningFonts` leaves the declarations out. SVG text carries `font-family` from `getFontFamilyString`.

### Brave measureText detection

Some privacy-hardened Brave configurations make the canvas `measureText` API return zero widths, which would silently break all text layout. `App.componentDidMount` checks `isBrave() && !isMeasureTextSupported()` and, when true, sets an error message rendering `BraveMeasureTextError`, which tells the user to disable aggressive fingerprint blocking. `isMeasureTextSupported` in `packages/element/src/textMeasurements.ts` measures a fixed uppercase-and-digit string and returns whether the width is greater than zero.

### Bound text, labels, and auto-resize

A standalone text element has no container. A bound text element has a `containerId` pointing at a rectangle, ellipse, diamond, frame-like shape, sticky note, or arrow, and its position is derived by `computeBoundTextPosition` rather than stored freely. Arrow labels are the same mechanism, positioned at the arrow's midpoint; the static renderer punches a hole for the label when it draws the arrow. Wrapping, height limits, and vertical alignment for bound text are computed in `@excalidraw/element` and cross-linked above.

A text element has an `autoResize` flag. Auto-resizing text grows with its content; fixed-width text keeps its width and wraps, and shows a drag handle on the interactive canvas to switch back. `textAutoResizeHandle.ts` computes that handle's geometry and `isPointHittingTextAutoResizeHandle` is the hit test checked early in `App.handleCanvasPointerDown`; the action is `actionTextAutoResize`.

### Editing overlay

`wysiwyg/textWysiwyg.tsx` mounts a positioned `contenteditable` div over the canvas while a text is edited. It is scaled and rotated to match the text's transform, keeps the caret in view by panning the canvas, and handles font size shortcuts, paste parsing, and RTL text. Committed text is drawn by the static canvas; the overlay is only the input surface. See [tools.md](packages--excalidraw--tools) for how the text tool decides what a click edits.

## Integration points

- `App` constructs `new Fonts(this.scene, this.ownerDocument)` and calls `loadSceneFonts` during mount; hosts can also load fonts through the library entry points.
- `Fonts.loadElementsFonts` is the injectable `loadFonts` of `exportToCanvas`, and `generateFontFaceDeclarations` backs SVG font inlining.
- `window.EXCALIDRAW_ASSET_PATH` is the single self-hosting switch for bundled families.
- `ShapeCache.delete` and `charWidth.clearCache` are the two invalidations `onLoaded` performs; any new text cache must be cleared there too.

## Entry points for modification

- Add a family: add its `index.ts` descriptors, register it in `Fonts.init`, add its numeric id to `FONT_FAMILY`, and add its metrics to `FONT_METADATA`.
- Change the asset resolution order: `ExcalidrawFontFace.createUrls` and `ASSETS_FALLBACK_URL`.
- Change subsetting: `subsetToBinary` for the pipeline and `scripts/buildWasm.js` for the wasm inputs.
- Change export font embedding: `Fonts.generateFontFaceDeclarations` and the `skipInliningFonts` option in `exportToSvg`.
- Change the editing overlay: `packages/excalidraw/wysiwyg/textWysiwyg.tsx`.

## Key source files

| File | Contents |
| --- | --- |
| `packages/excalidraw/fonts/Fonts.ts` | `Fonts` class, `init`, `register`, `loadFontFaces`, `onLoaded`, `generateFontFaceDeclarations` |
| `packages/excalidraw/fonts/ExcalidrawFontFace.ts` | `ExcalidrawFontFace`, `toCSS`, `getContent`, `fetchFont`, URL resolution |
| `packages/excalidraw/subset/subset-main.ts` | `subsetWoff2GlyphsByCodepoints`, worker pool, fallback |
| `packages/excalidraw/subset/subset-shared.chunk.ts` | `Commands`, `subsetToBase64`, `subsetToBinary`, `toBase64` |
| `packages/excalidraw/subset/subset-worker.chunk.ts` | Worker entry, `WorkerUrl` |
| `packages/excalidraw/workers.ts` | `WorkerPool` |
| `packages/excalidraw/wysiwyg/textWysiwyg.tsx` | Contenteditable editing overlay |
| `packages/excalidraw/textAutoResizeHandle.ts` | Auto-resize handle geometry and hit test |
| `packages/common/src/font-metadata.ts` | `FONT_METADATA` |
| `packages/common/src/constants.ts` | `FONT_FAMILY`, fallbacks, `getFontFamilyFallbacks` |
| `packages/element/src/textMeasurements.ts` | `measureText`, `charWidth`, `isMeasureTextSupported` |
| `scripts/buildWasm.js` | Generates the base64 wasm modules |

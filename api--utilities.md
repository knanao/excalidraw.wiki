# Utilities

Active contributors: David, Márk, Ryan

The package root re-exports the helpers a host needs without reaching into internals: export renderers, serialization, restore and reconcile for stored data, library and chart helpers, and geometry/i18n constants. They are re-exported from `packages/excalidraw/index.tsx:404-522`; most originate in `@excalidraw/element`, `@excalidraw/utils`, or local `packages/excalidraw/data/*` modules.

## Where each helper comes from

| Group | Named exports | Origin module |
| --- | --- | --- |
| Export | `exportToCanvas`, `exportToBlob`, `exportToSvg`, `exportToClipboard` | `@excalidraw/utils/export` (`packages/utils/src/export.ts`) |
| Serialization | `serializeAsJSON`, `serializeLibraryAsJSON` | `packages/excalidraw/data/json.ts` |
| Loading from files | `loadFromBlob`, `loadSceneOrLibraryFromBlob`, `loadLibraryFromBlob`, `getDataURL` | `packages/excalidraw/data/blob.ts` |
| Restore | `restoreElement`, `restoreElements`, `restoreAppState`, `restoreLibraryItems` | `packages/excalidraw/data/restore.ts` |
| Collaboration merge | `reconcileElements` | `packages/excalidraw/data/reconcile.ts` |
| Library | `mergeLibraryItems`, `getLibraryItemsHash`, `useHandleLibrary`, `parseLibraryTokensFromUrl` | `packages/excalidraw/data/library.ts` |
| Charts | `tryParseSpreadsheet`, `renderSpreadsheet`, `isSpreadsheetValidForChartType` | `packages/excalidraw/charts/index.ts` |
| Viewport | `zoomToFitBounds`, `DEFAULT_OVERSCROLL` | `packages/excalidraw/viewport.ts` |
| Element and geometry | `mutateElement`, `newElementWith`, `bumpVersion`, `CaptureUpdateAction`, `convertToExcalidrawElements`, `getCommonBounds`, `getVisibleSceneBounds`, `getNonDeletedElements`, `getTextFromElements`, `elementsOverlappingBBox`, `isLinearElement`, `isElementLink`, `isInvisiblySmallElement`, `getSceneVersion`, `hashElementsVersion`, `hashString`, `setCustomTextMetricsProvider` | `@excalidraw/element` |
| Constants and coords | `FONT_FAMILY`, `THEME`, `MIME_TYPES`, `ROUNDNESS`, `DEFAULT_LASER_COLOR`, `UserIdleState`, `normalizeLink`, `sceneCoordsToViewportCoords`, `viewportCoordsToSceneCoords`, `getFormFactor`, `throttleRAF`, `applyDarkModeFilter`, `getStrokeWidthByKey` | `@excalidraw/common` |
| i18n | `defaultLang`, `languages`, `useI18n` | `packages/excalidraw/i18n.ts` |

## Export helpers

```ts
exportToCanvas(opts: {
  elements, appState?, files, maxWidthOrHeight?, getDimensions?, exportPadding?, exportingFrame?
}): HTMLCanvasElement

exportToBlob(opts: ExportOpts & {
  mimeType?: string; quality?: number; exportPadding?: number;
}): Promise<Blob>

exportToSvg(opts: {
  elements, appState?, files?, exportPadding?, renderEmbeddables?,
  skipInliningFonts?, reuseImages?, exportingFrame?
}): Promise<SVGSVGElement>

exportToClipboard(opts: ExportOpts & {
  mimeType?: string; quality?: number; type: "png" | "svg" | "json";
}): Promise<void>
```

All four normalize what they are given internally — elements through `restoreElements(..., { deleteInvisibleElements: true })`, and the app state through `restoreAppState` in the canvas/blob paths (`packages/utils/src/export.ts:34`) — so they accept persisted data as well as live scene arrays. Notes worth knowing:

- `getDimensions(width, height)` returns the output size and optional `scale`; `maxWidthOrHeight` takes precedence and logs a warning when both are supplied. With `maxWidthOrHeight`, output smaller than the limit falls back to `appState.exportScale`.
- `exportToBlob` defaults to `image/png` and ignores `quality` for PNG (with a warning); the effective default quality is `0.92` for JPEG and `0.8` otherwise. JPEG exports force `exportBackground: true`.
- PNG exports honour `appState.exportEmbedScene`, which embeds the serialized scene in the image metadata so the file can be dragged back into Excalidraw.
- `exportToSvg` renders embeddables only when `renderEmbeddables` is set, and can skip inlining fonts for smaller output.

App-state keys that only affect exports: `exportBackground`, `viewBackgroundColor`, `exportWithDarkMode`, `exportEmbedScene`, `exportScale`. [../features/export.md](features--export) covers the render pipeline; [../packages/utils.md](packages--utils) covers the façade package.

## Serialization

```ts
serializeAsJSON(elements, appState: Partial<AppState>, files: BinaryFiles, type: "local" | "database"): string
serializeLibraryAsJSON(libraryItems: LibraryItems): string
```

`serializeAsJSON` writes the scene as-is but cleans the state it stores: `cleanAppStateForExport` in `"local"` mode, `clearAppStateForDatabase` in `"database"` mode, plus `filterOutDeletedFiles` in `"local"` mode. It does not filter elements, so pass non-deleted ones — the export helpers do that with `getNonDeletedElements`. `window.EXCALIDRAW_EXPORT_SOURCE` overrides the `source` field. The resulting string is the `.excalidraw` payload described in [../reference/data-models.md](reference--data-models).

## Loading from files

```ts
loadFromBlob(blob, localAppState, localElements, fileHandle?): Promise<RestoredDataState>
loadSceneOrLibraryFromBlob(blob, localAppState, localElements, fileHandle?): Promise<{ type, data }>
loadLibraryFromBlob(blob, defaultStatus: "published" | "unpublished")
```

`loadSceneOrLibraryFromBlob` sniffs the file and returns `MIME_TYPES.excalidraw` with a restored data state, or `MIME_TYPES.excalidrawlib` with the library payload; it throws on anything else. `loadFromBlob` throws unless the file holds scene data. Both accept `localAppState` / `localElements` to prefer host values over the persisted ones — the same preference order `restoreAppState` uses.

```ts
const contents = await loadSceneOrLibraryFromBlob(file, null, null);
if (contents.type === MIME_TYPES.excalidraw) {
  api.updateScene(contents.data);
} else if (contents.type === MIME_TYPES.excalidrawlib) {
  api.updateLibrary({
    libraryItems: await loadLibraryFromBlob(file, "unpublished"),
  });
}
```

The library branch of `loadSceneOrLibraryFromBlob` hands back the raw `.excalidrawlib` JSON (an `ImportedLibraryData`), not restored items, so pass it through `loadLibraryFromBlob` — or hand the `File` straight to `updateLibrary`, which does that for any `Blob` source.

## Restore family

| Helper | Signature | Purpose |
| --- | --- | --- |
| `restoreElement` | `(element, targetElementsMap, existingElementsMap, opts?: { deleteInvisibleElements? })` | Normalize a single element, filling missing properties with defaults. Returns `null` for a `selection`-type legacy element. |
| `restoreElements` | `(targetElements?, existingElements?, opts?: { refreshDimensions?, repairBindings?, deleteInvisibleElements? })` | Normalize a whole array; `existingElements` supplies local context and lets versions/nonces be preserved for elements already in the scene. |
| `restoreAppState` | `(appState: ImportedDataState["appState"], localAppState)` | Fill every app-state key: persisted value, else `localAppState`, else default. Migrates legacy keys. |
| `restoreLibraryItems` | `(libraryItems = [], defaultStatus: LibraryItem["status"])` | Normalize library items, adding missing fields and migrating v1 arrays. |

`refreshDimensions` recalculates text dimensions and is the expensive option — leave it off in tight loops such as collaboration. `repairBindings` additionally repairs frame membership and container/bound-text bindings, and `deleteInvisibleElements` marks zero-size elements deleted.

The dev-docs also document a combined `restore()` helper; the current package root does not export it, so call `restoreElements` and `restoreAppState` directly.

## Reconciling remote changes

```ts
reconcileElements(
  localElements: readonly OrderedExcalidrawElement[],
  remoteElements: readonly RemoteExcalidrawElement[],
  localAppState: AppState,
): ReconciledExcalidrawElement[]
```

For collaboration hosts. For each incoming remote element it decides whether to keep the local or the remote version, appends local elements the remote set did not mention, and returns the merged array in fractional-index order — ready for `updateScene({ elements, captureUpdate: CaptureUpdateAction.NEVER })`. `excalidraw-app`'s collaboration layer is the reference consumer; see [../apps/excalidraw-app/collaboration.md](apps--excalidraw-app--collaboration).

## Library helpers

| Helper | Notes |
| --- | --- |
| `mergeLibraryItems(localItems, otherItems)` | Unique items from `otherItems` first, then `localItems`. |
| `getLibraryItemsHash(items)` | Stable hash for change detection; used internally before persisting. |
| `useHandleLibrary({ excalidrawAPI, validateLibraryUrl?, adapter?, getInitialLibraryItems?, migrationAdapter? })` | Loads the library from an `#addLibrary` URL, merges it into the editor, and — when an `adapter` is supplied — persists every subsequent change. `getInitialLibraryItems` is the deprecated predecessor of `adapter`. |
| `parseLibraryTokensFromUrl()` | Returns `{ libraryUrl, idToken }` when the `#addLibrary` hash key is present, otherwise `null`. |

[../packages/excalidraw/library.md](packages--excalidraw--library) documents the adapter queue and merge semantics in depth.

## Spreadsheet and chart helpers

```ts
tryParseSpreadsheet(text: string): { ok: true; data: Spreadsheet } | { ok: false; reason: string }
isSpreadsheetValidForChartType(spreadsheet: Spreadsheet | null, chartType: ChartType): boolean
renderSpreadsheet(chartType: "bar" | "line" | "radar", spreadsheet, x: number, y: number, colorSeed?: number): ChartElements | null
```

`tryParseSpreadsheet` accepts tab-, comma- and semicolon-separated text and picks the delimiter that produces the most consistent columns. `renderSpreadsheet` returns ready-to-insert non-deleted elements positioned at `x`/`y` — the same path the editor's paste handler takes. See [../features/charts.md](features--charts).

## Viewport and geometry

```ts
zoomToFitBounds({ bounds, appState, canvasOffsets?, fit?, minZoom?, maxZoom?, steppedZoom? })
```

Returns the resulting viewport — a partial app state carrying `scrollX`, `scrollY` and `zoom` — together with `captureUpdate: CaptureUpdateAction.EVENTUALLY`, which is what the editor's own zoom-to-fit action feeds into `updateScene`. It honours per-side canvas offsets and a `fit` of `"scale-down" | "contain" | "none"`, and clamps the zoom to `minZoom` / `maxZoom`. `api.setViewport()` is the usual entry point; this helper is for computing the result yourself. `DEFAULT_OVERSCROLL` (150 px) is the rubberband amount `setViewport({ lock: { overscroll: true } })` uses by default.

Coordinate conversion: `sceneCoordsToViewportCoords({ sceneX, sceneY }, appState)` and `viewportCoordsToSceneCoords({ clientX, clientY }, appState)`. Bounds helpers: `getCommonBounds(elements)` returns `[minX, minY, maxX, maxY]`; `getVisibleSceneBounds(appState)` returns the bounds of the visible canvas area; `elementsOverlappingBBox(elements, bounds, errorMargin?, "overlap" | "contain" | "inside")` filters elements against a rectangle.

## Provider and state hooks

`ExcalidrawAPIProvider` (`packages/excalidraw/index.tsx:52`) publishes the handle through React context so `useExcalidrawAPI()`, `useExcalidrawStateValue()` and `useOnExcalidrawStateChange()` work for components outside the editor tree. The provider holds the API in state and renders its children immediately, so consumers must handle `null` (or `undefined`, for `useExcalidrawStateValue`) until the editor mounts. The hooks themselves are described in [callbacks-and-events.md](api--callbacks-and-events).

## Text-to-diagram helpers

Mermaid support is not part of the package root. `@excalidraw/mermaid-to-excalidraw` (a regular dependency of the editor) exports `parseMermaidToExcalidraw`, and the editor's `convertMermaidToExcalidraw` wrapper lives in `packages/excalidraw/components/TTDDialog/common.ts` and is internal. Hosts that want the feature in their own UI should use the exported `TTDDialog` / `TTDDialogTrigger` components; see [../features/text-to-diagram.md](features--text-to-diagram).

## Related pages

- [index.md](api), [props.md](api--props), [imperative-api.md](api--imperative-api), [callbacks-and-events.md](api--callbacks-and-events)
- [../packages/excalidraw/scene-data.md](packages--excalidraw--scene-data) — serialization, restore and reconcile internals
- [../packages/element/index.md](packages--element) — the element package most helpers come from
- [../reference/data-models.md](reference--data-models)

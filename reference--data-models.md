# Data models

Active contributors: David, Aakansha, Márk

This page is the schema view: what a `.excalidraw` file, an embedded scene, and a library item look like as JSON. The types behind these shapes live in `packages/element/src/types.ts` and `packages/excalidraw/types.ts`; for the element model as code, see [packages/element/element-model.md](packages--element--element-model), and for the serialization pipeline, see [packages/excalidraw/scene-data.md](packages--excalidraw--scene-data).

## Top-level `.excalidraw` shape

`serializeAsJSON()` in `packages/excalidraw/data/json.ts` writes:

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [],
  "appState": {},
  "files": {}
}
```

| Field | Meaning |
| --- | --- |
| `type` | Literal `"excalidraw"` (`EXPORT_DATA_TYPES.excalidraw` in `packages/common/src/constants.ts`). The file's MIME type is `application/vnd.excalidraw+json`. |
| `version` | Scene format version, currently `2` (`VERSIONS.excalidraw` in `packages/common/src/constants.ts`). |
| `source` | Who exported it: `window.EXCALIDRAW_EXPORT_SOURCE` or `window.location.origin` (`getExportSource`). |
| `elements` | Array of `ExcalidrawElement` (see below). |
| `appState` | Cleaned by destination: `cleanAppStateForExport` for files, `clearAppStateForDatabase` for share links/collab (see [configuration](reference--configuration)). |
| `files` | Map of binary files. For `"local"` export, `filterOutDeletedFiles` keeps only files referenced by non-deleted elements; for `"database"` export, `files` is stripped entirely. |

## Element base fields

Every element type shares these (from `_ExcalidrawElementBase` in `packages/element/src/types.ts`):

| Field | Meaning |
| --- | --- |
| `id` | Random id (`nanoid`), stable for the element's lifetime. |
| `x`, `y` | Top-left position in scene coordinates. |
| `width`, `height` | Size. |
| `angle` | Rotation in radians. |
| `strokeColor`, `backgroundColor` | CSS colors. |
| `fillStyle` | `hachure`, `cross-hatch`, `solid`, `zigzag`. |
| `strokeWidth`, `strokeStyle`, `roughness`, `opacity` | Stroke look. `strokeStyle` is `solid`, `dashed`, or `dotted`. |
| `roundness` | `null` or `{ type, value? }` (`ROUNDNESS` values). |
| `seed` | Integer seeding roughjs generation, so shapes render identically every time. |
| `version` | Integer incremented on each change; used to reconcile during collaboration. |
| `versionNonce` | Random integer regenerated on each change; disambiguates updates when versions are identical. |
| `index` | Fractional-indexing key (the `rocicorp/fractional-indexing` string format) for ordering; `null` until the element is assigned to the scene. |
| `isDeleted` | Soft-delete flag (see below). |
| `groupIds` | Groups the element belongs to, ordered deepest to shallowest. |
| `frameId` | Containing frame's id, or `null`. |
| `boundElements` | Elements bound to this one (arrows, labels), or `null`. |
| `updated` | Epoch-ms timestamp of the last change. |
| `created` | Epoch-ms creation time, `null` if unknown; survives edits but not duplication. |
| `link`, `locked`, `customData` | Hyperlink, lock flag, and host-app payload. |

## Per-type fields

| `type` | Extra fields |
| --- | --- |
| `selection` | None; internal and transient, never part of a saved scene. |
| `rectangle`, `diamond`, `ellipse` | None beyond the base. |
| `stickynote` | `baseHeight` — the height the user set; the note grows above it to fit its label. |
| `text` | `text`, `originalText`, `fontSize`, `baseFontSize`, `fontFamily`, `textAlign`, `verticalAlign`, `containerId` (bound container), `autoResize`, `lineHeight` (unitless), `labelPosition` (along a bound linear element). |
| `line` | `points`, `polygon` (whether the endpoints join), `startBinding`/`endBinding`, `startArrowhead`/`endArrowhead`. |
| `arrow` | `points`, `startBinding`/`endBinding`, `startArrowhead`/`endArrowhead`, plus `elbowed`; elbow arrows add `fixedSegments`, `startIsSpecial`, `endIsSpecial`. |
| `freedraw` | `points`, `pressures`, `simulatePressure`, `strokeOptions` (`variability`, `streamline`). |
| `image` | `fileId` (key into `files`), `status` (`pending`/`saved`/`error`), `scale` (axis flipping), `crop`. |
| `frame`, `magicframe` | `name`. |
| `embeddable` | None beyond the base. |
| `iframe` | `customData.generationData` for AI-generated content (`pending`/`done`/`error`). |

## Files

`files` maps a `FileId` to `BinaryFileData` (`packages/excalidraw/types.ts`): `mimeType`, `id`, `dataURL` (the image bytes as a data URL), and `created` (epoch ms), plus optional `lastRetrieved` and `version`. Elements reference files only through `image.fileId`; images themselves never live inside `elements`.

## AppState key groups

`AppState` is declared in `packages/excalidraw/types.ts:329`. The keys cluster into groups:

| Group | Keys (examples) |
| --- | --- |
| Tool state | `activeTool` (`type`, `customType`, `locked`, `fromSelection`, `lastActiveTool`), `preferredSelectionTool`, `penMode`, `penDetected`, `inputDevice` |
| Selection | `selectedElementIds`, `previousSelectedElementIds`, `selectedGroupIds`, `editingGroupId`, `selectedLinearElement`, `lockedMultiSelections`, `activeLockedId` |
| Viewport | `scrollX`, `scrollY`, `zoom`, `scrollConstraints`, `gridSize`, `gridStep`, `gridModeEnabled`, `viewBackgroundColor` |
| Current-item defaults | `currentItemStrokeColor`, `currentItemBackgroundColor`, `currentItemFillStyle`, `currentItemStrokeWidthKey`, `currentItemFontFamily`, `currentItemFontSize`, `currentItemTextAlign`, `currentItemRoundness`, `currentItemArrowType`, and the rest of the `currentItem*` family |
| Dialogs, menus, popups | `openMenu`, `openPopup`, `openSidebar`, `openDialog`, `contextMenu`, `toast`, `stats` |
| Collaboration | `collaborators` (a `Map`, not JSON), `fileHandle` (open `FileSystemFileHandle`) |

## Embedded scenes in PNG and SVG

Both formats round-trip a full scene inside the exported image, so opening the file restores the drawing.

| Format | How the scene is embedded |
| --- | --- |
| `.excalidraw.png` | Scene JSON is deflate-compressed by `encode()` in `packages/excalidraw/data/encode.ts` (pako), wrapped as `{ encoded, encoding: "bstring", compressed, version }`, and written into a PNG `tEXt` chunk with keyword `application/vnd.excalidraw+json`, inserted before `IEND` (`encodePngMetadata` in `packages/excalidraw/data/image.ts`). |
| `.excalidraw.svg` | The same compressed payload, base64-encoded and placed inside an SVG `<metadata>` element between HTML comments `payload-type:application/vnd.excalidraw+json`, `payload-version:2`, `payload-start`, and `payload-end` (`encodeSvgBase64Payload` in `packages/excalidraw/scene/export.ts`). |

Loading goes through `loadFromBlob` in `packages/excalidraw/data/blob.ts`: PNGs are decoded via `decodePngMetadata`, SVGs via `decodeSvgBase64Payload` (which also accepts version-1 payloads and legacy unencoded scene JSON). Either path throws `ImageSceneDataError` with `IMAGE_NOT_CONTAINS_SCENE_DATA` if the image carries no scene.

## Library items

A library item (v2, `packages/excalidraw/types.ts:655`) is `{ id, status: "published" | "unpublished", elements, created, name?, error? }`, where `elements` is a readonly array of non-deleted elements. The exported `.excalidrawlib` file wraps them as `{ type: "excalidrawlib", version: 2, source, libraryItems }` (`serializeLibraryAsJSON`). `isValidLibrary` in `packages/excalidraw/data/json.ts` accepts version 1 (legacy bare element arrays) and 2, and `packages/excalidraw/data/restore.ts` upgrades v1 items on load. Persistence and adapters are covered in [packages/excalidraw/library.md](packages--excalidraw--library).

## Versioning and migration

| Mechanism | Rule |
| --- | --- |
| Element `version` | Sequentially incremented on each change; the basis for reconciliation in collaboration and server saves. |
| Element `versionNonce` | Random per change; breaks ties when two clients produce the same `version`. |
| Element `index` | Fractional-indexing key that keeps array order consistent across peers and undo/redo. |
| Scene file `version` | `2`. Older scenes are migrated by `packages/excalidraw/data/restore.ts` (1,415 lines), which fills missing fields, repairs bindings, and normalizes appState before the elements reach the scene. |
| Library file `version` | `2`, with legacy `1` accepted on import. |

## Deleted-element lifecycle

Deleting an element sets `isDeleted: true` rather than removing it. Deleted elements stay in the scene array — skipped by rendering and image export — so collaborators and share-link viewers can reconcile the deletion. The app keeps them in the sync pipeline for `DELETED_ELEMENT_TIMEOUT` — 24 hours (`excalidraw-app/app_constants.ts`) — after their last `updated` timestamp; past that window, `isSyncableElement` in `excalidraw-app/data/index.ts` drops them from every broadcast and snapshot. On local export, `filterOutDeletedFiles` also drops image files referenced only by deleted elements.

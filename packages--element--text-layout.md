# Text layout

Active contributors: Márk, David, Marcel

Text layout is three layers stacked on top of each other: `textMeasurements.ts` measures a line with the canvas API, `textWrapping.ts` reflows text into visual lines using unicode-aware break rules, and `textElement.ts` decides where the resulting box sits — inside a container, along an arrow, or inside a sticky note that shrinks its font to fit. Sticky notes add a fourth concern in `stickyNote.ts`: an auto-fit that trades font size against note height.

## Purpose

- Measure text the same way the browser wraps it, by using canvas `measureText` advance widths.
- Wrap text into lines with rules for whitespace, hyphens, CJK and emoji, including a fallback for browsers without lookbehind assertions.
- Keep container-bound labels (rectangle, ellipse, diamond, sticky note, arrow) correctly wrapped, sized, positioned and rotated, growing the container when the label needs more room.
- Keep free text anchored as it grows, and switch from growing to wrapping once it hits a maximum width.
- Auto-fit sticky-note labels: shrink the font from the user's chosen ceiling before growing the note.
- Advance list markers when list items are duplicated.

## Directory layout

```
packages/element/src/
├── textMeasurements.ts  # measureText, line widths, char-width cache, metrics provider
├── textWrapping.ts      # tokenizer + wrapping rules, wrapText, getWrappedTextLines
├── textElement.ts       # bound text: max sizes, positioning, redraw, resize
├── newElement.ts        # newTextElement, refreshTextDimensions, anchor ratios
├── stickyNote.ts        # font fit, note geometry, footer, resize intents
├── listMarker.ts        # list marker parsing and duplication advances
├── containerCache.ts    # original container height, for resize anchoring
└── ../tests/textWrapping.test.ts, textElement.test.ts, src/__tests__/stickyNote.test.ts
```

## Key abstractions

| Name | File | One-liner |
| --- | --- | --- |
| `measureText` | `packages/element/src/textMeasurements.ts` | Returns `{ width, height }` for wrapped text at a font and line height |
| `TextMetricsProvider` | `packages/element/src/textMeasurements.ts` | Pluggable line-width source; defaults to a canvas |
| `wrapText` | `packages/element/src/textWrapping.ts` | Reflows text to a maximum width |
| `getWrappedTextLines` | `packages/element/src/textWrapping.ts` | Same, plus a map back to source text for caret placement |
| `getBoundTextMaxWidth` / `getBoundTextMaxHeight` | `packages/element/src/textElement.ts` | Available label area per container type |
| `computeContainerDimensionForBoundText` | `packages/element/src/textElement.ts` | Inverse: container size needed for a text dimension |
| `redrawTextBoundingBox` | `packages/element/src/textElement.ts` | Re-wraps a label, grows the container, repositions it |
| `handleBindTextResize` | `packages/element/src/textElement.ts` | Label response during a container resize |
| `refreshTextDimensions` | `packages/element/src/newElement.ts` | Free-text growth and wrap-at-max-width logic |
| `getStickyNoteLayout` / `updateStickyNoteLayout` | `packages/element/src/stickyNote.ts` | The sticky-note fit and its application to a scene |
| `advanceDuplicatedListMarkers` | `packages/element/src/listMarker.ts` | Renumbers duplicated list items |

## How it works

```mermaid
graph TD
    FONT["FontString from getFontString (packages/common/src/utils.ts)"]
    MEAS["measureText (textMeasurements.ts)"]
    WRAP["wrapText (textWrapping.ts)"]
    LAY["textElement.ts / stickyNote.ts layout"]
    MUT["Scene.mutateElement"]
    REN["renderer (packages/excalidraw/renderer/)"]

    FONT --> MEAS
    MEAS --> WRAP
    WRAP --> LAY
    LAY --> MUT
    MUT --> REN
```

### Measurement

`measureText(text, font, lineHeight)` in `packages/element/src/textMeasurements.ts` replaces empty lines with a single space (otherwise leading and trailing blank lines would be trimmed from the measurement), then returns `width` as the widest line and `height` as `lineHeight × fontSize × lineCount`. Line widths come from `getLineWidth`, which lazily creates a `CanvasTextMetricsProvider`: a detached canvas whose 2D context is set to the font string and measured with `measureText`, using the *advance width* because that is the closest analogue to the browser's wrapping algorithm. In test environments the width is multiplied by 10 to compensate for a canvas stub that only counts characters. `setCustomTextMetricsProvider` lets a host app replace the provider entirely — useful where canvas is unavailable.

The font string itself (`"16px Virgil"` and friends) is built by `getFontString` in `packages/common/src/utils.ts`, and the font *loading* side lives in the editor package — see [Text and fonts](packages--excalidraw--text-and-fonts).

Supporting helpers: `normalizeText` normalizes line endings and expands tabs to eight spaces so they measure and render consistently; `detectLineHeight` derives the unitless line height from an element's height, line count and font size when the value is unknown; `getLineHeightInPx` multiplies the unitless value by the font size per the W3C convention; `charWidth` memoizes per-character widths and backs `getMinCharWidth` / `getMaxCharWidth`, which `getApproxMinLineWidth` uses to compute a container's minimum width.

### Wrapping

`packages/element/src/textWrapping.ts` implements browser-like soft wrapping. `parseTokens` splits a hard line into breakable tokens with a unicode-aware regex built from rules for whitespace, hyphens, opening and closing punctuation, CJK characters and punctuation, currency symbols and emoji (including ZWJ sequences and flags). `getWrappedTextLines` reflows each hard line and records where each visual line came from in the source, which the editor uses for caret placement; `wrapText` is the plain-text entry point; `wrapWord` handles a single token wider than the available width; `trimLine` and `trimLineEndAtSoftBreak` mirror browser behaviour around trailing whitespace. Browsers without lookbehind assertions (Safari before 16.4) fall back to `getLineBreakRegexSimple`.

### Bound text

A label is an ordinary `text` element with `containerId` set. `getBoundTextMaxWidth` and `getBoundTextMaxHeight` compute the available area per container type: a rectangle or sticky note uses its width minus padding, an ellipse uses the inscribed rectangle (`width / 2 × √2`), a diamond uses `width / 2`, and an arrow uses `ARROW_LABEL_WIDTH_FRACTION` (0.7) of its width with a minimum derived from the font size. `computeContainerDimensionForBoundText` inverts the same formulas, so the container can be grown to fit text rather than the other way round.

`redrawTextBoundingBox(textElement, container, scene)` is the main pass: it wraps `originalText` at the container's max width, measures the result, grows the container if the text needs more width or height, recomputes the label position with `computeBoundTextPosition`, and mutates both elements. `computeBoundTextPosition` honours `textAlign` and `verticalAlign` and applies the container's rotation; sticky notes have their own centring rule that accounts for the footer band. Arrow labels delegate to `LinearElementEditor.getBoundTextElementPosition` and use `labelPosition`, a normalized arc-length parameter along the path, so the label stays put when midpoints are inserted.

`handleBindTextResize` runs during a container resize: it re-wraps at the new max width, grows the container height when the wrapped text exceeds `maxHeight` (anchoring the growth at the edge the gesture holds still), and repositions the label. Sticky notes hand off to `updateStickyNoteLayout` instead. `containerCache.ts` keeps the pre-resize container height so height changes can be anchored correctly.

### Free text

`newTextElement` positions a fresh text element by its alignment anchor: `getTextAnchorRatios` maps `textAlign`/`verticalAlign` to `[0 | 0.5 | 1]` ratios and the offsets are subtracted from the requested `x`/`y`, so the anchor stays fixed as the text grows. `refreshTextDimensions` is the editing counterpart. While `autoResize` is true the box grows with the content; once the content would exceed an optional `maxWidth`, the text is wrapped at that width and `autoResize` flips to false. When the element is not `autoResize` (or has a container) the text is wrapped at `textElement.width` or the container's max width. `getAdjustedDimensions` then moves the box so the anchored edge or corner stays put, using `adjustXYWithRotation` to handle rotation. `textElement.originalText` is the unwrapped source and is what all wrapping is recomputed from, which keeps repeated edits stable.

### Sticky notes

A sticky note is a `stickynote` element with a bound text label. Its layout has two independent budgets: `baseHeight` is the height the user set, which the note grows above but never shrinks below, and `baseFontSize` (read through the container-aware `getBaseFontSize`) is the font ceiling the auto-fit shrinks from. `getStickyNoteLayout` wraps the label at the note width, then runs `fitStickyNoteFont`: a binary search over font sizes on a fixed step grid, warm-started from the previous fitted size so typing is cheap and so a lowered ceiling cannot keep a stale larger size. If the text still overflows at the minimum size, the note grows past `baseHeight`; otherwise the font shrinks. `updateStickyNoteLayout` applies both halves to a scene and then re-routes bound arrows; `relayoutStickyNotes` does the same over an immutable array for property actions, paste styles and restore. `getStickyNoteResizeIntent` turns a resize gesture into `{ baseHeight, baseFontSize, anchor }`: width-only gestures preserve the base height, height gestures set a new base, proportional gestures scale the ceiling, and flips preserve everything.

The note also paints a creation-date footer: `getStickyNoteDateLabel` formats `created` in the viewer's local time zone (short form while the year is current), `getStickyNoteFooter` positions it and returns null for notes too small to show it, and `getStickyNoteMinSize` computes the smallest usable note from the label's font ceiling.

### List markers

`packages/element/src/listMarker.ts` recognises markers such as `1.`, `1)`, `(1)`, `[1]`, `a.`, `A)`, `iv.` and a lone number, requiring following whitespace so `1.5` and `e.g.` do not match. Letters below `i` count alphabetically; from `i` onward they are read as roman numerals; lists count to 42 and roman numerals to 99 so years like `2024.` are not treated as items. `advanceDuplicatedListMarkers` renumbers duplicated items, continuing the list from the highest duplicated ordinal, and only when nothing but list items was duplicated. `applyListMarkerAdvances` applies the result and returns the information needed to undo it.

## Integration points

- The editor's text tool creates and edits labels through `packages/excalidraw/components/App.text.ts`, which calls `getStickyNoteLayout`, `redrawTextBoundingBox` and the arrow-label helpers.
- The WYSIWYG text editor measures with the same `wrapText`/`measureText` pair so on-screen editing matches canvas rendering.
- `packages/excalidraw/renderer/staticSvgScene.ts` uses `getLineHeightInPx`, `getBoundTextElement` and `getContainerElement` when emitting SVG.
- Restore and paste-style paths call `relayoutStickyNotes` so notes created by other versions land correctly.
- `packages/excalidraw/fonts/` owns font loading and fallbacks; this package only consumes the resulting font string.

## Entry points for modification

- Wrapping rules: `parseTokens` and the `COMMON` / `CJK` / `EMOJI` rule tables in `packages/element/src/textWrapping.ts`; tests in `packages/element/tests/textWrapping.test.ts`.
- Measurement source: `TextMetricsProvider` and `CanvasTextMetricsProvider` in `packages/element/src/textMeasurements.ts`.
- Bound-text sizing: `getBoundTextMaxWidth`, `getBoundTextMaxHeight` and `computeContainerDimensionForBoundText` in `packages/element/src/textElement.ts`.
- Free-text growth: `refreshTextDimensions` and `getAdjustedDimensions` in `packages/element/src/newElement.ts`.
- Sticky-note fit: `fitStickyNoteFont`, `getStickyNoteLayout`, `getStickyNoteResizeIntent` in `packages/element/src/stickyNote.ts`; tests in `packages/element/src/__tests__/stickyNote.test.ts`.

## Key source files

| File | Why it matters |
| --- | --- |
| `packages/element/src/textMeasurements.ts` | Canvas measurement, line width cache, metrics provider hook |
| `packages/element/src/textWrapping.ts` | Tokenizer and wrapping rules, including the Safari fallback |
| `packages/element/src/textElement.ts` | Bound text sizing, positioning, redraw and resize |
| `packages/element/src/newElement.ts` | `newTextElement`, anchor ratios, `refreshTextDimensions` |
| `packages/element/src/stickyNote.ts` | Sticky-note font fit, geometry, footer and resize intents |
| `packages/element/src/listMarker.ts` | List marker parsing and duplication advances |
| `packages/element/src/containerCache.ts` | Original container height used when anchoring resizes |
| `packages/common/src/constants.ts` | `BOUND_TEXT_PADDING`, arrow-label fractions, sticky-note constants |

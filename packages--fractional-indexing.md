# Fractional indexing

Active contributors: Márk

`@excalidraw/fractional-indexing` generates lexicographically ordered string keys. It is vendored from rocicorp's `fractional-indexing` package (CC0, no rights reserved), and Excalidraw uses it for element z-order: every element carries a fractional index, so the draw order of a scene can be reconstructed from the keys alone.

## The problem it solves

Numbering positions 0, 1, 2, ... breaks the moment you insert between two items — everything after the insertion needs renumbering. Fractional indexing instead gives each item a string key ordered by plain string comparison: to insert between `"a0"` and `"a1"` you generate a new key that sorts between them, and every other key stays untouched. Two clients that only know their neighbors' keys can each produce a valid global order without coordinating, which is what makes this a good fit for multiplayer reconciliation.

## API

`packages/fractional-indexing/src/index.ts` (322 lines, no dependencies) exports:

- `generateKeyBetween(a, b)` — a key strictly between `a` and `b`; either bound may be `null` for "before everything" / "after everything". `generateKeyBetween(null, null)` returns `"a0"`. Keys are an integer part plus a fractional part over `BASE_62_DIGITS`
- `generateNKeysBetween(a, b, n)` — `n` distinct keys, sorted, between the bounds
- `validateOrderKey(key)` — format validation; the internal helpers (`midpoint`, `incrementInteger`, `decrementInteger`) throw on malformed keys, such as ones with trailing zeros or wrong integer-part lengths

The header comment records the origin: the rocicorp npm package, itself based on David Greensp's fractional-indexing writeup on Observable.

## How element z-order uses it

Element z-order lives in `packages/element/src/fractionalIndex.ts`, which is where the interesting invariants are:

- every element's `index` is a branded `FractionalIndex` (`packages/element/src/types.ts`), `null` until the element is assigned to the scene
- the elements array is a cache of the order defined by the indices: `orderByFractionalIndex` sorts by index, breaking ties by element id
- `validateFractionalIndices` checks that each element's index sits strictly between its neighbors' — plus that bound text always sorts after its container — and throws `InvalidFractionalIndexError` otherwise
- `syncMovedIndices` regenerates keys only for the group that moved, using `generateNKeysBetween` against the surrounding neighbors' keys, and falls back to `syncInvalidIndices` (re-keys every invalid group) if validation fails; `syncInvalidIndicesImmutable` does the same without mutating

The design comment at the top of the file (`packages/element/src/fractionalIndex.ts:11-24`) spells out the intent: array order is the fast path for z-index actions, while the fractional indices matter for reconciliation, undo/redo, and incremental APIs, because ordering by key doesn't require knowing the whole array.

For how `index` fits on `ExcalidrawElement` itself, see the [element model](packages--element--element-model).

## Key source files

| File | Role |
| --- | --- |
| `packages/fractional-indexing/src/index.ts` | the whole package: key generation and validation, vendored |
| `packages/element/src/fractionalIndex.ts` | z-order logic built on it: ordering, validation, index synchronization |
| `packages/element/src/types.ts` | the `FractionalIndex` brand and the `index: FractionalIndex \| null` field |

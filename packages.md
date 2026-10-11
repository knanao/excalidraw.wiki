# Packages

Seven workspace packages live under `packages/`. One is the editor the world installs; the other six are its foundations, extracted from the original single-package codebase between 2023 and 2026.

Active contributors: David, Márk, Ryan, Marcel

## The dependency graph

The intended layering is strictly downward:

```mermaid
graph TD
    EXC["@excalidraw/excalidraw<br/>137k LOC, 470 files"]
    EL["@excalidraw/element<br/>59k LOC"]
    UTILS["@excalidraw/utils<br/>export façade"]
    COM["@excalidraw/common<br/>4.9k LOC"]
    MATH["@excalidraw/math<br/>3.1k LOC"]
    FI["@excalidraw/fractional-indexing"]
    LASER["@excalidraw/laser-pointer"]

    EXC --> EL
    EXC --> COM
    EXC --> MATH
    EXC --> UTILS
    EXC --> LASER
    EL --> COM
    EL --> MATH
    EL --> FI
    COM --> MATH
```

Two edges break the clean picture, and both are load-bearing to know about:

- `@excalidraw/common` imports types back from `@excalidraw/element` (see `packages/common/src/constants.ts`, `packages/common/src/font-metadata.ts`) — type-only, which the lint rule allows, but a sign the extraction is not finished; the pair is effectively one layer split across two packages.
- `@excalidraw/utils` imports editor internals from `@excalidraw/excalidraw` (see `packages/utils/src/export.ts`), and the editor imports `@excalidraw/utils` back (`packages/excalidraw/index.tsx`). Neither declares the other as a dependency; the cycle is resolved by build-time aliases in `scripts/buildBase.js`, `scripts/buildPackage.js`, and `scripts/buildUtils.js`. This is why `scripts/release.js` skips `utils` from the publish flow.

`packages/eslintrc.base.json` enforces the direction that does hold: foundation packages may not import `@excalidraw/excalidraw` at runtime (type imports allowed). If you add a downward import of something that doesn't exist yet in a lower package, the fix is to move the code down, not to import up.

## Extraction timeline

The packages were carved out of the original single-package repo in waves, and the dates explain the shape of the code:

| Package | Extracted | Notes |
| --- | --- | --- |
| `utils` | Dec 2023 | Same PR that introduced workspaces (#7415) |
| `math` | Sep 2024 | Pure geometry, clean boundary |
| `common`, `element` | Mar 2025 | Big extraction; element is still the largest package |
| `fractional-indexing` | May 2026 | Vendored from rocicorp's `fractional-indexing` (CC0) |
| `laser-pointer` | Jun 2026 | Published independently at 1.x |

## Package pages

- [Editor (`@excalidraw/excalidraw`)](packages--excalidraw) — the npm package: architecture, state, rendering, tools, data, fonts
- [Element](packages--element) — the element data model, store, transforms, binding, and rendering cache
- [Common](packages--common) — constants, general utilities, colors, event bus, device interface
- [Math](packages--math) — pure 2D geometry toolkit
- [Utils](packages--utils) — the public export façade (`exportToBlob`, `exportToSvg`, `exportToClipboard`)
- [Fractional indexing](packages--fractional-indexing) — order-key generation for z-order
- [Laser pointer](packages--laser-pointer) — fading-trail outline engine

The editor-facing packages (`common`, `element`, `math`, `excalidraw`) are version-locked to `0.18.0` and published together; `utils` (0.1.2), `fractional-indexing` (3.3.0), and `laser-pointer` (1.3.1) carry their own version lines, and `scripts/release.js` publishes `common`, `fractional-indexing`, `math`, `element`, and `excalidraw` (it skips `utils`; `laser-pointer` is absent from its list). All package builds use the shared esbuild pipeline in `scripts/buildBase.js` (`dist/dev` + `dist/prod`). See [tooling](how-to-contribute--tooling) for the build system.

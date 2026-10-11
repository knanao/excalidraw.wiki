# Excalidraw overview

Excalidraw is an open-source virtual whiteboard with a hand-drawn look. Two things ship from this repository: the `@excalidraw/excalidraw` npm package, a React component that embeds a complete diagramming editor into any app, and excalidraw.com, the web application built on that package, which adds real-time end-to-end encrypted collaboration, local-first autosave, shareable links, PWA offline support, and error reporting.

The project is a Yarn workspaces monorepo. The editor lives in `packages/excalidraw/`, the website in `excalidraw-app/`, and shared foundations in `packages/common/`, `packages/element/`, `packages/math/`, `packages/utils/`, `packages/fractional-indexing/`, and `packages/laser-pointer/`. Documentation for users and integrators is a separate Docusaurus site in `dev-docs/`, published at docs.excalidraw.com.

## Who uses it

Two audiences work in this codebase. Library integrators embed the editor into their own products (the README credits Google Cloud, Meta, CodeSandbox, Notion, and Replit among others), and they interact with the public React API documented in the [API section](api). Product developers work on excalidraw.com itself, where the interesting parts are the collaboration backend and the persistence model. Most day-to-day contributor work, though, is in the editor package: tools, rendering, and the element data model.

## What the editor does

The core feature set of the npm package, from `README.md`:

- Infinite canvas with zoom and pan
- Rectangle, diamond, ellipse, arrow, line, freedraw, text, and image tools, plus frames, sticky notes, and an eraser and lasso
- Hand-drawn rendering via rough.js
- Arrow binding and labeled arrows, including elbow routing
- Undo/redo, grouping, alignment, snapping, and z-ordering
- Export to PNG, SVG, clipboard, and the open `.excalidraw` JSON format
- Shape libraries, fonts with glyph subsetting, ~60 languages, dark mode

## Where to go next

- [Architecture](overview--architecture) — how the packages, app, and backends fit together
- [Getting started](overview--getting-started) — how to set up a dev environment and run tests
- [Glossary](overview--glossary) — the vocabulary used throughout the codebase and this wiki
- [The apps section](apps) for excalidraw.com, or [the packages section](packages) for the editor library and its building blocks
- [How to contribute](how-to-contribute) — workflow, testing, debugging, and conventions
- The data pages: [by-the-numbers](by-the-numbers) for the stats snapshot, [lore](lore) for the history, [fun facts](fun-facts) for the trivia

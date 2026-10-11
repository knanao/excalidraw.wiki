# Examples

Active contributors: David, Marcel, Ryan

## Purpose

`examples/` holds two runnable reference integrations for the `@excalidraw/excalidraw` npm package. They are Yarn workspaces, and they exercise the two embedding paths hosts actually use: a bundler import and a script tag.

## with-script-in-browser

`examples/with-script-in-browser/` mounts the editor from a global loaded via `<script>` tag. `index.html` loads the built library, and `examples/with-script-in-browser/index.tsx` reads `window.ExcalidrawLib` and renders the shared demo app, `components/ExampleApp.tsx`, which doubles as the demonstration of custom UI: a custom footer (`components/CustomFooter.tsx`, `components/MobileFooter.tsx`) and a sidebar (`components/sidebar/ExampleSidebar.tsx`).

Run it with `yarn start:example` from the repo root (builds packages first, then serves).

## with-nextjs

`examples/with-nextjs/` shows the Next.js pattern, both routers:

- App Router: `src/app/page.tsx` dynamically imports the client component with `ssr: false`
- Pages Router: `src/pages/excalidraw-in-pages.tsx`
- The client wrapper lives in `src/excalidrawWrapper.tsx` — `"use client"`, imports the package and its `index.css`

The editor is browser-only; SSR must be disabled. The example reuses `with-script-in-browser`'s `ExampleApp` via a relative import, so the two examples can't drift apart.

## When to touch them

The examples double as living documentation for integrators (the package README links both), so changes to the public API usually need a matching example update. They are also the fastest way to verify the built package actually works as published: `yarn start:example` exercises `dist/` output end to end. The host-facing API the examples exercise is documented in [the API section](api), and the package they embed in [the editor package](packages--excalidraw).

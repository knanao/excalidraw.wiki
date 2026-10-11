# PWA and offline

Active contributors: David, Márk, Marcel

excalidraw.com is an installable progressive web app. Workbox precaches the app shell so the editor opens with no network, runtime caches cover fonts, locales, and lazy chunks, and the manifest registers OS-level file handlers and a share target. A separate, self-destructing service worker exists only to retire the precache left over from the old Create React App build.

## Build configuration

The PWA is configured entirely in `excalidraw-app/vite.config.mts` through `VitePWA` (vite-plugin-pwa):

- `registerType: "autoUpdate"`: when a new build ships, the new service worker activates as soon as it is ready.
- `devOptions.enabled` is off unless `VITE_APP_ENABLE_PWA === "true"`, so `yarn start` does not serve a caching SW by default.
- `maximumFileSizeToCacheInBytes: 2.3 * 1024 ** 2`: assets larger than 2.3 MiB are not precached.
- The plugin generates sw.js plus the `virtual:pwa-register` module that `excalidraw-app/index.tsx` imports; the boot call is `registerSW()` there, one line after the Sentry import.

## Precache contents

Workbox precaches the built shell: HTML, the main JS and CSS bundles, icons, and the English locale data. `globIgnores` carves out what must not be precached:

| Pattern | Reason |
| --- | --- |
| `fonts.css` | runtime-cached instead (below) |
| `**/locales/**` | all non-English locale chunks, runtime-cached instead |
| `service-worker.js` | the legacy self-destruct script (below), must never be precached |
| `**/*.chunk-*.js` | lazy chunks, runtime-cached instead |
| `**/CodeMirrorEditor-*.js` | same, see the Rollup note |

Two `build.rollupOptions` settings make this split work. `manualChunks` routes each locale JSON (except `packages/excalidraw/locales/en.json` and `packages/excalidraw/locales/percentages.json`) into its own `locales/<name>` chunk, and gives `@excalidraw/mermaid-to-excalidraw` and CodeMirror's `@codemirror`/`@lezer` deps their own chunks. English and percentages stay inside the main bundle because the first load and the offline fallback both need them, a scheme the comment notes matches how CRA behaved. The CodeMirror chunk cannot be produced via `manualChunks` (Rollup would hoist shared deps like React into a static import and defeat lazy loading), so the Workbox ignore list excludes it by filename instead.

## Runtime caching matrix

| URL pattern | Handler | Cache | Limits |
| --- | --- | --- | --- |
| `.woff2` fonts | CacheFirst | `fonts` | 1000 entries, 90 days, opaque responses allowed (`statuses: [0, 200]` for CDN cross-origin) |
| `fonts.css` | StaleWhileRevalidate | `fonts` | 50 entries |
| `locales/*.js` | CacheFirst | `locales` | 50 entries, 30 days |
| `(.chunk-.+` or `CodeMirrorEditor-.+).js` | CacheFirst | `chunk` | 50 entries, 90 days |

CacheFirst fits immutable hashed assets; only `fonts.css` is StaleWhileRevalidate because it is a small file that can change.

## The manifest

| Field | Value |
| --- | --- |
| `name` / `short_name` | Excalidraw |
| `id`, `start_url` | `excalidraw`, `/` |
| `display` | `standalone` |
| `theme_color` / `background_color` | `#121212` / `#ffffff` |
| `icons` | 192, 180, 32, 16 px PNGs |
| `screenshots` | six 462x945 captures (whiteboard, wireframe, illustration, shapes, collaboration, export) for the richer install prompt |
| `file_handlers` | action `/`, accepting `application/vnd.excalidraw+json` (`.excalidraw`), so an installed app can open scene files from the OS |
| `share_target` | action `/web-share-target`, `POST` `multipart/form-data`, one `file` param accepting `.excalidraw` and `application/json` |

The file-handler and share-target halves are only declarations; the receiving logic lives in the editor library. `packages/excalidraw/components/App.tsx` checks for `?web-share-target` on boot and pulls the shared file from a Cache API cache named `web-share-target` (key `shared-file`), loads it onto the canvas, and deletes the entry. Note that this repo's Workbox config does not contain the write side that stores the POSTed file into that cache, so the share target depends on a handler outside the current sw.js configuration.

## Registration and install prompt

`registerSW()` runs in `excalidraw-app/index.tsx`. The `beforeinstallprompt` listener is registered at module scope in `excalidraw-app/App.tsx` (before React mounts, since the event can fire early): it calls `event.preventDefault()` to stop old Chrome from auto-prompting and caches the event in `pwaEvent`. The command palette shows an "Install PWA" item (`labels.installPWA`) only while `pwaEvent` exists, and invoking it calls `pwaEvent.prompt()` once, then drops the event in favor of a future one. Version updates are handled entirely by autoUpdate mode; there is no manual update prompt in the app.

## The self-destructing legacy service worker

`public/service-worker.js` (served at `/service-worker.js` because `publicDir` points at the repo-root `public/`):

```js
self.addEventListener("install", () => {
  self.skipWaiting();
});

self.addEventListener("activate", () => {
  self.registration
    .unregister()
    .then(() => self.clients.matchAll())
    .then((clients) => {
      clients.forEach((client) => client.navigate(client.url));
    });
});
```

Why it exists: the app was built with Create React App, whose service worker was named `service-worker.js` and precached the whole old build. After the Vite migration the real worker moved to sw.js (generated by vite-plugin-pwa). A browser keeps an installed service worker until its script URL changes or it is unregistered, so users who installed the CRA-era app would keep loading the old precached assets and never receive the new build. Since browsers re-fetch `/service-worker.js` when checking for updates, replacing that file with the stub above makes the old worker: install immediately (`skipWaiting`), unregister itself on activation, and force every open client to navigate (reload) so the next load comes from the network and registers sw.js instead. The Workbox `globIgnores` keeps this stub out of the new precache. The file's comment states it can be deleted once all users have migrated.

## What works offline

- Fully offline: the editor and all its tools (the shell is precached), scenes saved locally through [local-first persistence](apps--excalidraw-app--data-persistence), previously loaded locales/fonts/chunks from their runtime caches, and `.excalidraw` file opening via the manifest handler.
- Needs the network: starting or joining rooms, share-link export and import, Firebase scene/file storage, the AI features, and Excalidraw+ handoffs. While collaborating, going offline shows the `collabOfflineWarning` alert (see [live collaboration](apps--excalidraw-app--collaboration)).
- Sentry is disabled outside production/staging hostnames (see [excalidraw.com](apps--excalidraw-app)), so self-hosted offline usage reports nothing.

## Entry points for modification

- New runtime caches: add to `workbox.runtimeCaching` and, if the asset should not be precached, to `globIgnores`; keep both lists in sync with `manualChunks`.
- Manifest changes: the `manifest` object in `excalidraw-app/vite.config.mts`; build and deploy details in [deployment](deployment).
- Removing the legacy worker: delete `public/service-worker.js` and its `globIgnores` entry only after confirming the CRA-era install base has churned away.

## Key source files

| File | Role |
| --- | --- |
| `excalidraw-app/vite.config.mts` | VitePWA/workbox config, manifest, chunking |
| `excalidraw-app/index.tsx` | `registerSW()` |
| `public/service-worker.js` | self-destructing CRA-era worker |
| `excalidraw-app/App.tsx` | `beforeinstallprompt` capture and the install command |
| `packages/excalidraw/components/App.tsx` | share-target file receipt (`restoreFileFromShare`) |

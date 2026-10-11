# Deployment

Active contributors: David, Lipis, Aakansha

excalidraw.com is a static site: each push to master produces a Vite build of `excalidraw-app/` that Vercel serves from `excalidraw-app/build`. Nothing in this repository runs on a server at runtime — the services the app talks to (share-link storage at json.excalidraw.com, the collaboration relay at oss-collab.excalidraw.com, Firebase for encrypted room persistence) are separate deployments the build merely points at. This page covers the Vercel pipeline, the environment variables that get baked in at build time, and what a push to the release branch sets in motion.

## The Vercel build

`vercel.json` pins two settings: `installCommand: yarn install` and `outputDirectory: excalidraw-app/build`. The build command itself isn't in the repo — it lives in the Vercel project settings — but the wiring is visible in the scripts it runs. The root `package.json` delegates `yarn build` to the app package, which chains two scripts:

- `build:app` (`excalidraw-app/package.json`) is `cross-env VITE_APP_GIT_SHA=$VERCEL_GIT_COMMIT_SHA cross-env VITE_APP_ENABLE_TRACKING=true vite build`. `VERCEL_GIT_COMMIT_SHA` is an env var Vercel injects into build steps, which is also the tell that these scripts are written for the Vercel build. The sha becomes the Sentry release id and `window.__EXCALIDRAW_SHA__` (`excalidraw-app/index.tsx`); the tracking flag switches on event telemetry, which `packages/excalidraw/analytics.ts` gates to an allowlist of categories and ships to Simple Analytics via `window.sa_event`.
- `build:version` runs `scripts/build-version.js` after the Vite build: it writes `build/version.json` with `{version: <ISO date>-<shortsha>}` and rewrites the `{version}` placeholder in the built `index.html` — the source of the `<meta name="version">` tag declared in `excalidraw-app/index.html`. If git isn't available it falls back to `"none"` and the current date.

`excalidraw-app/vite.config.mts` shapes the output: sourcemaps on (Sentry needs them, see below), hashed assets under `assets/`, fonts under `fonts/<family>/`, and `manualChunks` splitting locales, `@excalidraw/mermaid-to-excalidraw`, and CodeMirror into separate chunks so most don't ship with the first load. The sitemap plugin emits `sitemap.xml` with hostname `https://excalidraw.com`; the EJS plugin powers conditional blocks in `index.html` (the Excalidraw+ auto-redirect, the dev live-reload kill switch); the PWA plugin registers the service worker with `autoUpdate`. See [pwa](apps--excalidraw-app--pwa).

## Docs-only builds

`scripts/buildDocs.js` is written to serve as Vercel's "ignored build step". It diffs the last two commits (`git diff --name-only HEAD^ HEAD`) and exits 0 — meaning skip this deploy — when no changed path contains `docs`; when docs files did change it exits 1 and the build proceeds. That matches a docs-driven deployment of `dev-docs/`: pushes that don't touch docs don't produce a new docs build. Which Vercel project actually wires this script isn't recorded in the repo; `vercel.json` itself doesn't reference it.

## Environment variables

Vite reads env files from the monorepo root, not from `excalidraw-app/` — that's the `envDir: "../"` and `loadEnv(mode, "../")` in `excalidraw-app/vite.config.mts`. Two files are checked in:

- `.env.development` points at dev infrastructure: `https://json-dev.excalidraw.com` for share links, `http://localhost:3002` for the relay, the `excalidraw-oss-dev` Firebase project.
- `.env.production` points at production: `https://json.excalidraw.com`, `https://oss-collab.excalidraw.com`, the `excalidraw-room-persistence` Firebase project.

Production endpoints being public is deliberate — confidentiality comes from client-side encryption, not from hidden URLs (see [security](security)). Values are baked into the bundle at build time, so changing an endpoint means rebuilding. Vite also merges `.env.local` (gitignored) during builds, which is why `.env.production` explicitly sets debug flags to `false` rather than leaving them unset.

The deployment-critical subset, with where each is consumed:

| Variable | Purpose | Consumed in |
| --- | --- | --- |
| `VITE_APP_BACKEND_V2_GET_URL` / `_POST_URL` | share-link ciphertext storage | `excalidraw-app/data/index.ts` (`BACKEND_V2_GET` / `BACKEND_V2_POST`) |
| `VITE_APP_WS_SERVER_URL` | collaboration relay | `excalidraw-app/collab/Collab.tsx` (socket.io connect) |
| `VITE_APP_FIREBASE_CONFIG` | project for encrypted room snapshots and files | `excalidraw-app/data/firebase.ts` |
| `VITE_APP_GIT_SHA` | commit sha: Sentry release, `window.__EXCALIDRAW_SHA__` | `excalidraw-app/sentry.ts`, `excalidraw-app/index.tsx`; set from `$VERCEL_GIT_COMMIT_SHA` |
| `VITE_APP_ENABLE_TRACKING` | gates `trackEvent` telemetry | `packages/excalidraw/analytics.ts`; forced on by `build:app`, `false` in `.env.production` |
| `VITE_APP_DISABLE_SENTRY` | removes Sentry entirely | `excalidraw-app/sentry.ts`; forced on in Docker builds |
| `VITE_APP_PLUS_APP` / `VITE_APP_PLUS_LP` | Excalidraw+ app and landing-page origins | `excalidraw-app/ExcalidrawPlusIframeExport.tsx` (origin check, `targetOrigin`) |
| `VITE_APP_PLUS_EXPORT_PUBLIC_KEY` | RSA public key verifying Plus export JWTs | `excalidraw-app/ExcalidrawPlusIframeExport.tsx` |
| `VITE_APP_AI_BACKEND` | AI backend | `excalidraw-app/components/AI.tsx` |
| `VITE_APP_LIBRARY_URL` / `_LIBRARY_BACKEND` | public item library frontend and backend | `packages/excalidraw/components/LibraryMenuBrowseButton.tsx` |

Dev-time toggles (`VITE_APP_PORT`, `VITE_APP_ENABLE_ESLINT`, `VITE_APP_ENABLE_PWA`, `VITE_APP_COLLAPSE_OVERLAY`, `VITE_APP_DEV_DISABLE_LIVE_RELOAD`, `VITE_APP_DEBUG_ENABLE_TEXT_CONTAINER_BOUNDING_BOX`, `VITE_APP_DISABLE_PREVENT_UNLOAD`) follow the same mechanism; the full typed catalog is in [configuration](reference--configuration).

## Headers and redirects

`vercel.json` applies to every route: `Access-Control-Allow-Origin: https://excalidraw.com`, `X-Content-Type-Options: nosniff`, `Feature-Policy: *`, and `Referrer-Policy: origin` (mirrored by the `<meta name="referrer">` in `excalidraw-app/index.html`, so outbound navigation reveals only the origin, never paths or fragments). Fonts get special treatment: any `.woff2` response carries `Cache-Control: public, max-age=31536000`; the three hand-writing families (`Virgil`, `Cascadia`, `Assistant-Regular`) additionally get `Access-Control-Allow-Origin: *` rather than the site-restricted value.

Two redirects live there too: `/webex/*` goes to `https://for-webex.excalidraw.com`, and anything arriving on the `vscode.excalidraw.com` host lands on the marketplace page for the `excalidraw-editor` VS Code extension.

## Error reporting

`excalidraw-app/sentry.ts` activates only when the page's hostname matches `excalidraw.com` (production), `staging.excalidraw.com` or `vercel.app` (staging) — otherwise the DSN is `undefined` and nothing loads. The release is `VITE_APP_GIT_SHA`. Console errors are captured via `captureConsoleIntegration` with level `error`, and `beforeSend` strips the URL fragment from every event, so room and share-link keys never reach Sentry (see [security](security)).

`.github/workflows/sentry-production.yml` handles the matching sourcemap upload. On push to the release branch it installs, runs `yarn build:app` (sourcemaps are enabled in the Vite config), then uses `sentry-cli` to propose a version, attach commits, upload sourcemaps from `./build/static/js/` under url-prefix `~/static/js`, and finalize the release with a production deploy record. Note the upload path is the old CRA-era layout; the Vite build writes hashed bundles to `excalidraw-app/build/assets/`, so this path no longer matches the build output.

## The release branch

Master deploys the site; the release branch publishes artifacts. A push to release triggers four workflows (the wider CI picture is in [tooling](how-to-contribute--tooling)):

- `.github/workflows/autorelease-excalidraw.yml` runs `yarn release --tag=next`, which executes `scripts/release.js` and publishes the npm packages — `@excalidraw/common`, `fractional-indexing`, `math`, `element`, `excalidraw` — under the `next` dist-tag with a `-[hash]` version suffix.
- `.github/workflows/build-docker.yml` builds the image without pushing it.
- `.github/workflows/publish-docker.yml` pushes `excalidraw/excalidraw:latest` for three architectures. Details in [docker](deployment--docker).
- `.github/workflows/sentry-production.yml` creates the Sentry release described above.

```mermaid
flowchart TD
    subgraph M[push to master]
        M1[yarn install] --> M2["build:app — vite build<br/>GIT_SHA + tracking baked in"]
        M2 --> M3["build:version — stamp index.html,<br/>write version.json"]
        M3 --> M4[(Vercel serves excalidraw-app/build)]
    end
    subgraph R[push to release]
        R1[npm @next via scripts/release.js] --> R2[@excalidraw packages published]
        R3[docker build + multi-arch push] --> R4[excalidraw/excalidraw:latest]
        R5[yarn build:app + sentry-cli] --> R6[Sentry release with sourcemaps]
    end
```

To approximate a production build locally: `yarn start:production` builds and serves `excalidraw-app/build` with http-server on port 5001, and `yarn build:preview` builds and runs `vite preview` on port 5000.

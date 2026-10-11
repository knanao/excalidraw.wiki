# Docker

Active contributors: David, Lipis, Aakansha

The Docker image is the self-hosting story: the same static build Vercel serves for excalidraw.com, packed into nginx. The build is multi-stage, so the final image carries no Node toolchain — just nginx and the compiled frontend. `docker-compose.yml` layers a local development setup on top of the same image, and a release-branch workflow publishes it for three CPU architectures.

## The Dockerfile, stage by stage

`Dockerfile` at the repo root has two stages, both pinned by digest.

**Stage 1 — build.** `FROM --platform=${BUILDPLATFORM} node:24` keeps the install and Vite work running on the builder's native architecture (no emulation overhead), while `npm_config_target_arch=${TARGETARCH}` tells the package manager which architecture to fetch native optional dependencies for. The inline comment records why this matters: without it the install can die with `Cannot find module @rollup/rollup-linux-x64-gnu`, because rollup ships per-platform binaries as optional dependencies. The steps:

1. `COPY . .` — the whole monorepo goes into `/opt/node_app`.
2. `yarn --frozen-lockfile --network-timeout 600000` with a buildx cache mount on `/root/.cache/yarn` for faster repeat builds.
3. `ARG NODE_ENV=production`, then `yarn build:app:docker` with `npm_config_target_arch=${TARGETARCH}` again.

**What build:app:docker disables.** The script is `cross-env VITE_APP_DISABLE_SENTRY=true vite build` (`excalidraw-app/package.json`). Self-hosted instances shouldn't report crashes into Excalidraw's Sentry project — `excalidraw-app/sentry.ts` already restricts itself to excalidraw.com, staging, and vercel.app hostnames, and baking the flag in at build time means the DSN never enters the bundle at all. The comment in `sentry.ts` states the intent: "Disable Sentry locally or inside the Docker to avoid noise/respect privacy". Two further differences from the Vercel build: it doesn't set `VITE_APP_GIT_SHA` (there's no release to tag), and the Dockerfile never runs `build:version`, so the `<meta name="version">` tag in the built `index.html` keeps its raw `{version}` placeholder.

**Stage 2 — serve.** `FROM nginx:stable-alpine-slim` copies `excalidraw-app/build` into `/usr/share/nginx/html` and declares `HEALTHCHECK CMD wget -q -O /dev/null http://localhost || exit 1`, so orchestrators can tell a wedged container from a healthy one. The stage has no runtime env and no Node: everything the app needs — relay URL, share-link backend, Firebase config — was baked in at build time. If you self-host and want your own collaboration or share-link backends, you rebuild the image with different `VITE_APP_*` values rather than configuring it at run time (see [configuration](reference--configuration)).

## docker-compose

`docker-compose.yml` builds the same Dockerfile with `NODE_ENV=development` and runs a container named `excalidraw`: host port 3000 mapped to container port 80, `restart: on-failure`, `stdin_open: true`, and the image healthcheck disabled. The interesting part is the volume setup:

- `./:/opt/node_app/app:delegated` mounts the repo into the container.
- `./package.json` and `./yarn.lock` are bind-mounted individually.
- `notused:/opt/node_app/app/node_modules` places a named volume over the repo's `node_modules`.

That last line is the classic trick: the named volume shadows whatever `node_modules` exists at that path, so the container's installed packages live in the volume and the host's `node_modules` — likely built for the wrong platform — never leaks into the container, nor the container's into the host checkout. One caveat if you actually use compose today: the mount paths point at `/opt/node_app/app`, while the current Dockerfile builds directly in `/opt/node_app`, so this file predates the present layout.

## CI: build versus publish

Both workflows trigger on push to the release branch:

- `.github/workflows/build-docker.yml` runs `docker build -t excalidraw .` — a plain build on the runner, a smoke check that the image still compiles. Nothing is pushed.
- `.github/workflows/publish-docker.yml` logs into Docker Hub, sets up QEMU and Buildx, then pushes `excalidraw/excalidraw:latest` for `linux/amd64`, `linux/arm64`, and `linux/arm/v7` as one multi-arch manifest. The QEMU-emulated builds for non-native architectures are exactly what stage 1's `BUILDPLATFORM`/`TARGETARCH` dance is for.

## When to use Docker, and when Vercel

Vercel is how excalidraw.com itself ships: a push to master becomes a static deployment with zero infrastructure, preview deploys per pull request (see [deployment](deployment)). Docker is for everyone else — air-gapped environments, deployments pinned behind an existing proxy or load balancer, teams that want a fixed version rather than whatever master built today.

The important limitation is that the image contains only the frontend. Collaboration, share links, and room persistence still call the endpoints that were baked in at build time — `oss-collab.excalidraw.com` for the relay, `json.excalidraw.com` for share links, Firebase for encrypted room data. A fully private deployment means standing up those backend pieces (the room relay is [excalidraw-room](https://github.com/excalidraw/excalidraw-room)) and pointing the env vars at them before building the image. The app's own pages cover what each service does: [app overview](apps--excalidraw-app), [collaboration](apps--excalidraw-app--collaboration), [share links](apps--excalidraw-app--share-links).

Since the servers only ever relay ciphertext — keys stay in URL fragments in the browser — a self-hosted frontend pointed at someone else's backends still doesn't hand over scene contents. The threat model is in [security](security); CI details are in [tooling](how-to-contribute--tooling).

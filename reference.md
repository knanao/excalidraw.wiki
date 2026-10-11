# Reference

Active contributors: David, Aakansha, Márk

Flat catalogs of things you otherwise have to grep for: every env var and storage key, the exact JSON shapes that cross package and process boundaries, what each third-party dependency is paying for, and who last touched each subsystem. Every row cites the repo file that owns the behavior, so you can jump from table to code without a search.

## Pages

| Page | What it covers |
| --- | --- |
| [Configuration](reference--configuration) | The full `VITE_APP_*` env var catalog, `window.*` globals, browser storage keys, tooling config files, browserslist strategy, and how appState defaults resolve at runtime. |
| [Data models](reference--data-models) | The `.excalidraw` schema: top-level shape, element base fields, per-type fields, `AppState` key groups, embedded scenes in PNG/SVG, library items, versioning, and the deleted-element lifecycle. |
| [Dependencies](reference--dependencies) | What each external dependency is for, split by editor package versus app, plus where versions are pinned and why that matters for the published npm package. |
| [Maintainers](maintainers) | Per-subsystem contributor and last-activity table derived from git history, since the repo has no CODEOWNERS file. |

## Common lookups

| Question | Go to |
| --- | --- |
| Which env var turns Sentry off in a Docker build? | [Configuration: env vars](reference--configuration#env-vars) |
| Where does the app store image files in the browser? | [Configuration: storage keys](reference--configuration#browser-storage-keys) |
| What does `versionNonce` on an element mean? | [Data models: versioning](reference--data-models#versioning-and-migration) |
| How do I embed a scene in an exported PNG? | [Data models: embedded scenes](reference--data-models#embedded-scenes-in-png-and-svg) |
| What draws the sketchy shapes? | [Dependencies: drawing](reference--dependencies#editor-package-drawing) |
| Why are dependency versions exact pins? | [Dependencies: version pinning](reference--dependencies#version-pinning) |
| Who reviews a PR in `excalidraw-app/collab`? | [Maintainers](maintainers#subsystem-activity) |

## Where the facts live

| Topic | Source of truth |
| --- | --- |
| Env vars | `.env.development`, `.env.production`, `.env.test`, plus the typed env files `packages/excalidraw/vite-env.d.ts` and `excalidraw-app/vite-env.d.ts` |
| Storage keys | `excalidraw-app/app_constants.ts` and `excalidraw-app/data/LocalData.ts` |
| Serialized scene schema | `packages/excalidraw/data/json.ts`, `packages/excalidraw/types.ts`, `packages/element/src/types.ts` |
| Element code-level model | `packages/element/src/types.ts` (see [packages/element/element-model.md](packages--element--element-model)) |
| Dependency lists | `packages/excalidraw/package.json`, `excalidraw-app/package.json`, `package.json` |

This section is deliberately the schema and catalog view. For how the code actually walks these structures — element mutation, scene restoration, persistence flow — see [packages](packages) and [apps](apps).

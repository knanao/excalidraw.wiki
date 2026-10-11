# Maintainers

The repo has no CODEOWNERS file, so this page reconstructs ownership from history: who actually changes each subsystem, and how recently. Counts are commits on `origin/master` (the default branch) touching each path, bots excluded (`dependabot`, `Excalidraw Bot`, `github-actions`). A commit that touches several paths counts once per path, so the rows overlap; the first row covers the whole editor package, and the rows under it are subsets of that package.

## Subsystem activity

| Subsystem | Recent contributors (commits) | Last activity |
| --- | --- | --- |
| `packages/excalidraw` (core + components) | David 276, Márk 107, Marcel 52, Ryan 51 | 8 hours ago |
| `packages/excalidraw/actions` | David 63, Márk 31, Ryan 29 | 8 hours ago |
| `packages/excalidraw/renderer` | David 32, Márk 22, Ryan 15, Aakansha 13 | 2 weeks ago |
| `packages/excalidraw/wysiwyg` | David 23, Marcel 6 | 3 days ago |
| `packages/excalidraw/fonts` | Marcel 19, zsviczian 2 | 7 weeks ago |
| `packages/excalidraw/data` | David 43, Márk 20, Marcel 16, Aakansha 12 | 2 weeks ago |
| `packages/element` | Márk 63, David 49, Marcel 16, zsviczian 10 | 8 hours ago |
| `packages/common` | David 34, Ryan 10, Márk 10, Marcel 8 | 12 days ago |
| `packages/math` | Márk 16, Marcel 7, David 7 | 2 weeks ago |
| `packages/utils` | David 21, Márk 18, Ryan 15, Marcel 10 | 2 weeks ago |
| `packages/fractional-indexing` | Márk 2 | 4 months ago |
| `packages/laser-pointer` | Márk 2, Mathias 1 | 3 months ago |
| `excalidraw-app` | David 59, Márk 20, Marcel 16, Aakansha 15 | 12 days ago |
| `excalidraw-app/collab` | David 14, Marcel 7, Aakansha 6 | 10 weeks ago |
| `excalidraw-app/data` | David 14, Marcel 8, Aakansha 3 | 5 months ago |
| `excalidraw-app/components` | David 22, Márk 9, Aakansha 5 | 12 days ago |
| `examples` | David 7, Marcel 6 | 3 months ago |
| `scripts` (build and release tooling) | Aakansha 22, Lipis 16, Marcel 13 | 5 months ago |
| `dev-docs` | Aakansha 22, David 15, Marcel 8 | 13 days ago |
| `.github` (CI workflows) | Aakansha 32, Lipis 24, Giovanni 14 | 3 months ago |
| `firebase-project` | David 2, Pete 1 | over 4 years ago |
| `public` (assets served at the root) | David 22, Thomas 21, Lipis 21, Aakansha 17 | 3 months ago |

Last activity is relative to the master snapshot this wiki was built from. Within the editor package, `components/` alone accounts for David 191, Márk 58, Ryan 43, and Marcel 29 of the first row's commits.

A few facts about the shape of the data:

| Observation | Detail |
| --- | --- |
| Overlap | A commit touching several paths counts once per path, so rows are not additive. |
| Subsets | The `packages/excalidraw/*` rows below the first one are parts of the editor package row above them. |
| Small histories | `packages/fractional-indexing` and `packages/laser-pointer` have short histories overall — a few commits each — so their dates reflect few changes, not neglect. |
| Dormant path | `firebase-project` (Firestore/Storage rules for the collab backend) last changed in April 2022. |
| Per-subsystem leads | Each row's top contributor differs: `packages/element`, `packages/math`, `packages/fractional-indexing`, and `packages/laser-pointer` list Márk first; `scripts`, `dev-docs`, and `.github` list Aakansha first; `fonts` lists Marcel first; every other row lists David first. |

## How to reach people

Where a git email maps cleanly to a GitHub account, the handle is:

| Name | GitHub handle |
| --- | --- |
| David Luzar | [dwelle](https://github.com/dwelle) (from a `users.noreply.github.com` email) |
| Aakansha Doshi | [aakansha1216](https://github.com/aakansha1216) |
| Lipis (Panayiotis Lipiridis) | [lipis](https://github.com/lipis) |
| zsviczian (Zsolt Viczián) | [zsviczian](https://github.com/zsviczian) |
| Pete Hunt | [petehunt](https://github.com/petehunt) |
| Thomas Steiner | [tomayac](https://github.com/tomayac) |
| Giovanni Giordano | [giovannigiordano](https://github.com/giovannigiordano) |

Márk Tolmács (`mark@lazycat.hu`), Marcel Mraz (`marcel@excalidraw.com`), Ryan Di, and Mathias Krafft author commits with personal addresses that don't map to an obvious handle; the commit history in the repo is the reliable trail for them.

Excalidraw doesn't do formal ownership. The README routes everything through [GitHub issues](https://github.com/excalidraw/excalidraw/issues) for bugs and feature requests and [Discord](https://discord.gg/UexuTaE) for contributor discussion, and the contribution guide lives at `docs.excalidraw.com`. In practice, pinging the recent contributors for a subsystem on a related PR is the fastest way to a review — see [packages](packages) and [apps](apps) for what each area contains.

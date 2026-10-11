# Background

Active contributors: David, Márk, Marcel

This section explains the constraints and compatibility decisions behind the code, rather than repeating the repository timeline or current package map. Use it when a design looks unusual, or before changing a boundary that carries rendering, persistence, or integration behavior.

## Pages in this section

- [Design decisions](background--design-decisions) collects implementation choices that can look accidental at first: separate render layers, versioned element updates, encrypted collaboration, fractional ordering, and other constraints. Each entry gives the code location and the consequence of changing the pattern.
- [Pitfalls and migrations](background--pitfalls-and-migrations) covers package-boundary work still in progress, historical build and API migrations, and browser or storage edge cases that are easy to regress.

These pages are intended to be consulted before making a structural change. They are not a substitute for reading the relevant code: descriptions of rationale distinguish between what comments state and what the implementation only appears to be optimizing for.

## Related documentation

- [Lore](lore) is the timeline: major events, releases, and architectural milestones. This section focuses on why some of the resulting code is still shaped the way it is.
- [Architecture overview](overview--architecture) describes the current repository shape and the flow between the editor package and the web app. Start there if you need a map before following a particular decision.
- [Package map](packages) documents package responsibilities and extraction history. Pair it with [App class and collaborators](packages--excalidraw--app-class) when changing editor interactions.
- [Rendering](packages--excalidraw--rendering), [history](packages--excalidraw--history), and [scene data](packages--excalidraw--scene-data) go deeper on the editor mechanisms discussed here. The [element package](packages--element) and [store and scene](packages--element--store-and-scene) pages cover the lower-level scene model.
- For app-side behavior, see [collaboration](apps--excalidraw-app--collaboration) and [data persistence](apps--excalidraw-app--data-persistence). For security boundaries and contributor patterns, see [security](security) and [patterns and conventions](how-to-contribute--patterns-and-conventions).
- [Cleanup opportunities](cleanup-opportunities) tracks known debt. An old TODO or compatibility branch is not automatically safe to remove; check whether persisted data or downstream consumers still depend on it.

## How to use this section

When working on rendering, start with the design page's canvas-layer discussion, then read the rendering reference. When changing element mutation, undo, ordering, or collaboration, follow the links from those entries into the element and app data paths. For a proposed package extraction, review the migration page before moving imports: some apparent cycles are currently managed by type-only edges or build aliases.

The migration page also calls out a few long-lived compatibility paths. They exist because Excalidraw opens scenes saved by older releases and runs in browsers with different API behavior. If a change appears to simplify one of these paths, first identify the input formats and environments it serves, then add or update focused tests before removing it.

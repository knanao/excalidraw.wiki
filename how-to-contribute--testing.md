# Testing

Active contributors: David, Márk, Ryan

Tests are Vitest in jsdom through one root config, with no build step: `@excalidraw/*` imports resolve to TypeScript source. This page covers the harness, the two helper layers, snapshots, and the failure modes that eat the most time.

## How the harness works

`vitest.config.mts` at the repo root is the only test config:

- Every `@excalidraw/*` specifier is aliased to source (`@excalidraw/excalidraw` → `packages/excalidraw/index.tsx`, `@excalidraw/element/*` → `packages/element/src/*`), so tests never load `dist/` and never need `yarn build:packages`.
- `environment: "jsdom"`, `globals: true`, `setupFiles: ["./setupTests.ts"]`.
- `sequence: { hooks: "parallel" }` — hooks don't run serially, which is why helpers must be re-entrant.
- `hideSkippedTests: true`, so skipped tests don't clutter failures.
- Coverage: reporters `text`, `json-summary`, `json`, `html`, `lcovonly`; `ignoreEmptyLines: false`; thresholds `lines: 60`, `branches: 70`, `functions: 63`, `statements: 60`. `yarn test:coverage` fails if a threshold drops.

`setupTests.ts` does the environment work and is worth reading once:

1. `vitest-canvas-mock` — canvas 2D API mocks, `measureText` included. Text widths in tests therefore come from the mock, not from real font metrics (see the comments in `packages/element/tests/textWrapping.test.ts`).
2. `@testing-library/jest-dom` matchers.
3. `configure({ getElementError })` strips the serialized DOM out of `getBy*` / `waitFor` failures unless `VITE_DEBUG_DOM` is `true` (`.env.test`). Flip it on with `VITE_DEBUG_DOM=true yarn test`.
4. `vi.mock("@excalidraw/common")` replacing `throttleRAF` with a synchronous version (`packages/excalidraw/tests/helpers/mocks.ts`), so RAF-throttled app code runs immediately.
5. `HTMLElement.prototype.setPointerCapture = vi.fn()` — the pepjs pointer-events polyfill doesn't get along with it.
6. `fake-indexeddb/auto`, plus `PolyfillLocalStorage()` and the `testPolyfills` from `packages/excalidraw/tests/helpers/polyfills.ts` (ClipboardEvent, DataTransfer, `URL`, and a Map-backed `localStorage` that works on every supported Node version).
7. `polyfill()` from `packages/excalidraw/polyfill` (`Array.prototype.at`/`findLast`/`toSorted`/..., `Element.prototype.replaceChildren`).
8. `matchMedia`, `window.FontFace`, and `document.fonts` stubs.
9. `window.EXCALIDRAW_ASSET_PATH = "file://<repo root>/"`, plus an `ExcalidrawFontFace` subclass whose `fetchFont` reads `file://` URLs from disk — that is what lets font loading and subsetting run without a server.
10. A `#root` div for React to mount into.
11. A `console.error` wrapper: messages containing `act(` are re-logged as `<<< WARNING: test "<name>" does not wrap some state update in act() >>>` with the component stack dropped, so you get the test name instead of a wall of React internals.

## Helper layer 1: `API` — build scenes programmatically

`packages/excalidraw/tests/helpers/api.ts` is the fastest way to get a scene into the editor. It wraps every mutation in `act()` and reads through `window.h`.

```ts
import { CaptureUpdateAction } from "@excalidraw/element";
import { API } from "./helpers/api";

const rect = API.createElement({
  type: "rectangle",
  id: "A",
  x: 0,
  y: 0,
  width: 100,
  height: 100,
});

API.updateScene({
  elements: [rect],
  captureUpdate: CaptureUpdateAction.IMMEDIATELY,
});

API.setSelectedElements([rect]);
API.updateElement(rect, { x: 50 });
expect(API.getSelectedElement().x).toBe(50);
```

`createElement` defaults are generous (`type: "rectangle"`, `x: 0`, `y: x`, `width: 100`, `height: width`) and it dispatches to the real constructors per type, so an `"arrow"` or `"stickynote"` gets correct model defaults instead of a hand-written object. The rest of the surface: `updateScene`, `setAppState`, `setElements`, `setSelectedElements`, `updateElement`, `getSelectedElement(s)`, `clearSelection`, `getElement`, `getSnapshot`, `getUndoStack`, `getRedoStack`, `executeAction`, `createTextContainer`, `createLabeledArrow`, and `drop`/`loadFile` for drag-and-drop and fixture files.

The one thing to remember: `CaptureUpdateAction` is required. `IMMEDIATELY` records an undo entry now, `EVENTUALLY` coalesces with the next undoable change, `NEVER` records nothing (remote/collab updates). Getting it wrong produces a history test that passes for the wrong reason.

## Helper layer 2: `UI`, `Pointer`, `Keyboard` — simulate input

`packages/excalidraw/tests/helpers/ui.ts` drives the DOM the way a user does.

```ts
import { KEYS } from "@excalidraw/common";
import { Keyboard, Pointer, UI } from "./helpers/ui";

const mouse = new Pointer("mouse");

UI.clickTool("rectangle");
mouse.downAt(30, 20);
mouse.moveTo(60, 70);
mouse.upAt();

Keyboard.keyPress(KEYS.ESCAPE);
```

- `Pointer` has incremental (`move`, `down`, `up`, `click`) and absolute (`moveTo`, `downAt`, `upAt`, `clickAt`, `doubleClickAt`, `rightClickAt`) APIs, plus `select`, `clickOn`, `doubleClickOn`, `reset()`, and `restorePosition()`. Instances register in `Pointer.activePointers` and the custom `render()` resets them between tests, so a module-scope `const mouse = new Pointer("mouse")` is the normal pattern; events fire on `GlobalTestState.interactiveCanvas`.
- `Keyboard` provides `keyDown`/`keyUp`/`keyPress` (by `key`) and `codeDown`/`codeUp`/`codePress` (by `code`), plus `undo()`, `redo()`, `exitTextEditor(textarea)`, and `withModifierKeys({ alt, shift, ctrl }, cb)` for modifier chords.
- `UI` covers chrome: `clickTool("rectangle")`, `clickExtraTool`, `clickLabeledElement`, `clickOnTestId`, `clickByTitle`, `queryContextMenu`, `queryStats`, `queryStatsProperty`, `updateInput`, and `UI.createElement(type, { x, y, width, height })`, which clicks the tool and drags out an element, returning a proxy whose properties always read the live element (call `.get()` for the object itself). Tests that only need an element in the scene should use `API.createElement`; `UI.createElement` is for when the tool activation itself is under test.

## Rendering the app

`packages/excalidraw/tests/test-utils.ts` exports a `render` that wraps the testing-library one:

- It merges the custom `toolQueries` (`getByToolName`, ...) into the query set, stores the result in `GlobalTestState.renderResult`, and exposes `GlobalTestState.canvas` / `.interactiveCanvas` as getters, since the canvases don't exist until the child `App` mounts.
- It awaits the app being ready — both canvases present, `window.h.state.isLoading` false — which removes most mount-time race conditions.
- `render(ui, { localStorageData })` seeds `localStorage` before mounting, which is how restore-from-storage tests start.

`window.h` is installed by `createTestHook()` (`packages/excalidraw/components/App.tsx:11411` plus its `componentDidMount` block) and exposes `h.app`, `h.state`, `h.setState`, `h.elements` (getter/setter over the scene), `h.scene`, `h.history`, `h.store`, and `h.fonts`. `helpers/api.ts` and `helpers/ui.ts` call `createTestHook()` at import time so `window.h` exists before rendering, and nearly every test starts with `const { h } = window;`.

Typical suite preamble, from `packages/excalidraw/tests/move.test.tsx`:

```ts
// unmountComponent is a re-export of testing-library's cleanup
unmountComponent();

const renderStaticScene = vi.spyOn(StaticScene, "renderStaticScene");

beforeEach(() => {
  localStorage.clear();
  renderStaticScene.mockClear();
  reseed(7); // deterministic ids/nonces
});
```

Seeding with `reseed()` matters for anything snapshot-related.

## Snapshots

Snapshots live in `__snapshots__/` folders next to the tests that use them — the big ones are under `packages/excalidraw/tests/`, `packages/element/tests/`, and `packages/element/src/__tests__/`. Run `yarn test:update` (or `yarn test:app --update`) to write them, then read the diff: a snapshot that changed without a corresponding intent is the bug report.

The best example of snapshotting as a contract is `packages/excalidraw/tests/history.test.tsx` (5.3k lines). Its `checkpoint(name)` helper snapshots the static-scene render count, the appState with unstable keys stripped (`scrolledOutside`, `selectedLinearElement`, element `seed`/`versionNonce`), the element array, and the undo/redo stacks via `checkpointHistory`. That is the shape to copy: assert what a user can observe, strip what is intentionally random.

For a snapshot-only PR, keep the diff mechanical — only the keys you meant to touch, and no renamed tests.

## Where tests live

The bulk sits in per-package central directories: `packages/excalidraw/tests/` (the largest, with `helpers/`, `queries/`, `fixtures/`, `data/`, `scene/`, `packages/`), `packages/element/tests/`, `packages/math/tests/`, `packages/common/tests/`, `packages/utils/tests/`, and `excalidraw-app/tests/`.

Colocated tests appear where a module owns its own fixtures: `packages/excalidraw/components/Stats/stats.test.tsx`, `packages/element/src/__tests__/stickyNote.test.ts`, `packages/common/src/*.test.ts`, `packages/excalidraw/actions/*.test.ts`. Rule of thumb: if the test needs `render(<Excalidraw />)`, `API`, or `UI`, it goes in the central `tests/` directory; if it exercises a pure module in isolation, colocate it.

## Mocking storage and collaboration

`excalidraw-app/tests/collab.test.tsx` is the reference for an app-level test that runs offline. It stubs three things:

```ts
Object.defineProperty(window, "crypto", {
  value: {
    getRandomValues: (arr) => arr.forEach((_, i) => (arr[i] = Math.floor(Math.random() * 256))),
    subtle: {
      generateKey: () => {},
      exportKey: () => ({ k: "sTdLvMC_M3V8_vGa3UVRDg" }),
    },
  },
});

vi.mock("../../excalidraw-app/data/firebase.ts", () => ({
  loadFromFirebase: async () => null,
  saveToFirebase: () => {},
  isSavedToFirebase: () => true,
  loadFilesFromFirebase: async () => ({ loadedFiles: [], erroredFiles: [] }),
  saveFilesToFirebase: async () => ({ savedFiles: new Map(), erroredFiles: new Map() }),
}));

vi.mock("socket.io-client", () => ({
  default: () => ({ close() {}, on() {}, once() {}, off() {}, emit() {} }),
}));
```

From there, the test renders `<ExcalidrawApp />`, drives remote changes with `h.app.updateScene({ elements, captureUpdate: CaptureUpdateAction.NEVER })`, and asserts on `h.store.onStoreIncrementEmitter`. `window.collab.startCollaboration(null)` exercises the collab lifecycle from the same test; see [collaboration](apps--excalidraw-app--collaboration) for what that object owns. Other reusable mocks live in `packages/excalidraw/tests/helpers/mocks.ts`: `mockThrottleRAF`, `mockHTMLImageElement(w, h)` / `mockMultipleHTMLImageElements([[w, h], ...])` (jsdom's image loading is unusable with `resources: "usable"`), and `mockMermaidToExcalidraw`.

## Common pitfalls

- **Fonts.** Fonts load in tests because `EXCALIDRAW_ASSET_PATH` is `file://` and `ExcalidrawFontFace.fetchFont` reads from disk. Don't override either; if a font test fails, check the fixture exists under `packages/excalidraw/fonts/`.
- **`act()` warnings.** Each one is tagged with the test name by the `console.error` wrapper. They mean a state update happened outside a helper — use `API.*`, or wrap the mutation in `act()`.
- **Throttled rendering.** `window.EXCALIDRAW_THROTTLE_RENDER` changes which render path runs. Set it (and reset it to `undefined`) only in the tests that care: `packages/excalidraw/tests/scrollConstraints.test.tsx`, `packages/excalidraw/tests/fitToContent.test.tsx`, `packages/excalidraw/tests/animation.test.ts`.
- **Deterministic output.** Call `reseed(n)` before snapshotting and clear `localStorage` between tests; leaked storage causes "passes alone, fails in the suite".
- **Counting renders.** `vi.spyOn(StaticScene, "renderStaticScene")` with `mockClear()` in `beforeEach` is the standard pattern (`move.test.tsx`, `history.test.tsx`).

Related: [debugging](how-to-contribute--debugging) for when the problem doesn't reproduce in a test, [patterns and conventions](how-to-contribute--patterns-and-conventions) for the `CaptureUpdateAction` rules these tests encode, and [history](packages--excalidraw--history) for the undo/redo contract `history.test.tsx` enforces.

# Text to diagram and AI

Active contributors: David, Márk, Ryan

There are two ways to turn text into elements: a deterministic Mermaid parser in the TTD dialog, and an AI chat tab that streams a Mermaid definition from a backend the host provides. A third surface, the diagram-to-code plugin, does the reverse — it turns selected content into HTML rendered inside a "magic frame".

## Purpose

Let users paste or author diagram-as-code text and get ordinary editable excalidraw elements out. The library deliberately ships no AI backend: parsing comes from the separate `@excalidraw/mermaid-to-excalidraw` package (a regular dependency, imported lazily so it stays out of the initial bundle), and network calls happen only through callbacks the host app implements. That keeps the npm package free of any provider, while excalidraw.com wires it to its own backend.

## How it works

The dialog, `packages/excalidraw/components/TTDDialog/TTDDialog.tsx`, renders when `appState.openDialog.name === "ttd"` with a `tab` of either `"text-to-diagram"` or `"mermaid"`. It lazily imports `@excalidraw/mermaid-to-excalidraw` and keeps the `{ loaded, api }` state object shared by both tabs. Hosts open it with the exported `TTDDialogTrigger` child component, which drops a menu item into the main menu and sets `openDialog: { name: "ttd", tab: "text-to-diagram" }`.

The mermaid tab (`MermaidToExcalidraw.tsx`): a CodeMirror 6 editor (`packages/excalidraw/components/TTDDialog/CodeMirrorEditor.tsx`, with the lightweight grammar in `packages/excalidraw/components/TTDDialog/mermaid-lang-lite.ts` for syntax highlighting and theme-keyed colors) feeds a deferred value into `convertMermaidToExcalidraw` in `packages/excalidraw/components/TTDDialog/common.ts`, which:

1. Calls `parseMermaidToExcalidraw(definition)` — on failure, retries once with double quotes swapped for single quotes, but reports the original error so line references match the user's input.
2. Converts the returned skeletons to real elements via `convertToExcalidrawElements(..., { regenerateIds: true })`.
3. Renders a preview canvas with `exportToCanvas` (see [export](features--export)) sized to the panel and themed via `exportWithDarkMode`.

Errors highlight the offending line in the editor (`getMermaidErrorLineNumber` in `utils/mermaidError.ts`), and an auto-fix pass searches candidate rewrites (`getMermaidAutoFixCandidates` in `utils/mermaidAutoFix.ts`, breadth-first up to depth 4 and 30 candidates, debounced 500ms) and offers the first one that parses. The draft definition is saved to localStorage (`EditorLocalStorage`, key `MERMAID_TO_EXCALIDRAW`) and inserting goes through `app.addElementsFromPasteOrLibrary` with `fit: "scale-down"`.

Paste detection: `packages/excalidraw/mermaid.ts` exports `isMaybeMermaidDefinition`, a regex against known diagram keywords (flowchart, graph, sequenceDiagram, classDiagram, stateDiagram, erDiagram, journey, gantt, pie, quadrantChart, gitGraph, C4Context, mindmap, timeline, zenuml, sankey, xychart, block). The paste dispatcher in `packages/excalidraw/components/App.clipboard.ts` tries it on plain-text pastes, parses on match, and inserts at the cursor (desktop) or center (mobile).

The AI chat tab (`TextToDiagram.tsx` with `Chat/` — `TTDChatPanel.tsx`, `packages/excalidraw/components/TTDDialog/Chat/ChatMessage.tsx`, `packages/excalidraw/components/TTDDialog/Chat/ChatHistoryMenu.tsx`, and `useChatManagement`) is host-driven streaming:

```mermaid
sequenceDiagram
    participant U as User
    participant CHAT as TextToDiagram / Chat
    participant HOST as Host onTextSubmit
    participant BE as AI backend (SSE)
    CHAT->>HOST: { messages, onChunk, signal }
    HOST->>BE: POST chat-streaming
    BE-->>HOST: StreamChunk { content, delta }
    HOST-->>CHAT: generatedResponse (mermaid text)
    CHAT->>CHAT: parse via mermaid pipeline
    CHAT-->>U: preview + insert as elements
```

The message contract lives in `packages/excalidraw/components/TTDDialog/types.ts`: `onTextSubmit` receives `{ messages: LLMMessage[], onChunk, onStreamCreated, signal }` (`LLMMessage` is `{ role: "user" | "assistant", content: string }`) and resolves to `{ generatedResponse }` or `{ error: RequestError }`, optionally with `rateLimit`/`rateLimitRemaining`. The assistant's response is expected to be a Mermaid definition, parsed through the same `convertMermaidToExcalidraw` machinery; parse failures offer an "AI repair" retry that re-prompts with the broken output, a manual retry, and a jump to the mermaid tab. `packages/excalidraw/data/ai/types.ts` mirrors the OpenAI chat-completions shapes (`OpenAIInput`/`OpenAIOutput` namespaces) so a backend can be any OpenAI-compatible endpoint.

The library provides the transport helper `TTDStreamFetch` in `packages/excalidraw/components/TTDDialog/utils/TTDStreamFetch.ts`: a `POST` with `Accept: text/event-stream`, SSE parsing in `parseSSEStream` (splits `data: ` lines, `[DONE]` sentinel), chunk types `content`/`done`/`error`, rate-limit headers (`X-Ratelimit-Limit`, `X-Ratelimit-Remaining`), `429` mapped to a rate-limit `RequestError` (surfaced as a daily-limit upsell warning with `warningType: "messageLimitExceeded" | "rateLimitExceeded"`), and aborts mapped to status 499.

Chat persistence: the dialog takes a `TTDPersistenceAdapter` (`loadChats`/`saveChats`); `useTTDChatStorage.ts` auto-saves after each generation completes, keeps the 10 most recent chats, and titles each from its first user message (truncated to 50 characters). excalidraw.com supplies `TTDIndexedDBAdapter` in `excalidraw-app/data/TTDStorage.ts`, an idb-keyval adapter (database `excalidraw-ttd-chats-db`, store key `ttdChats` from `STORAGE_KEYS.IDB_TTD_CHATS`).

Diagram to code: `packages/excalidraw/components/DiagramToCodePlugin/DiagramToCodePlugin.tsx` is a child component that registers a `generate` callback into `app.plugins.diagramToCode`. When a user hits generate on a magic frame, `App.onMagicFrameGenerate` in `packages/excalidraw/components/App.tsx` collects the frame's children, exports them as a JPG (`exportToBlob` with `exportingFrame`), extracts text via `getTextFromElements`, and calls `generate({ frame, children, onPartial })`. The host streams back HTML; each partial snapshot is `postMessage`d into the frame's rendering iframe (`excalidraw:diagramToCode:partial`), where a streaming shell feeds it to `document.open()` so incomplete markup renders progressively.

Host wiring on excalidraw.com is `excalidraw-app/components/AI.tsx`: `<DiagramToCodePlugin generate={...}>` posts to `${VITE_APP_AI_BACKEND}/v1/ai/diagram-to-code/generate-streaming`, and `<TTDDialog onTextSubmit={...} persistenceAdapter={TTDIndexedDBAdapter}>` posts to `${VITE_APP_AI_BACKEND}/v1/ai/text-to-diagram/chat-streaming`, both parsing responses with `TTDStreamFetch`/`parseSSEStream`; a 429 returns an upsell page for magic frames. `excalidraw-app/App.tsx` mounts `AIComponents` and the trigger.

## Integration points

- Element creation goes through `convertToExcalidrawElements` and `app.addElementsFromPasteOrLibrary`, so diagrams arrive as first-class elements with fresh ids — the [element model](packages--element) needs nothing diagram-specific.
- Previews reuse [export](features--export): `exportToCanvas` for mermaid previews, `exportToBlob` for magic-frame images.
- The app backend and its env var (`VITE_APP_AI_BACKEND`) are documented on the [app page](apps--excalidraw-app); the library itself never imports the app's backend client.

## Entry points for modification

- Editor plumbing for the mermaid tab: `common.ts` (conversion, preview, insert) and the auto-fix helpers under `packages/excalidraw/components/TTDDialog/utils/`.
- Chat behavior (rate-limit UI, retry, history): `TextToDiagram.tsx`, `hooks/useChatManagement.ts`, and the types in `TTDDialog/types.ts`.
- Streaming transport or chunk schema: `TTDStreamFetch.ts` and `StreamChunk` — keep the backend and `data/ai/types.ts` in sync.
- Magic-frame streaming: `App.onMagicFrameGenerate` in `packages/excalidraw/components/App.tsx` and the iframe shell that consumes `excalidraw:diagramToCode:partial`.
- Paste detection keywords: the `chartTypes` list in `packages/excalidraw/mermaid.ts`.

## Key source files

| File | Role |
| --- | --- |
| `packages/excalidraw/components/TTDDialog/TTDDialog.tsx` | Dialog shell, tab switching, lazy mermaid lib |
| `packages/excalidraw/components/TTDDialog/MermaidToExcalidraw.tsx` | Mermaid tab: editor, preview, auto-fix, insert |
| `packages/excalidraw/components/TTDDialog/TextToDiagram.tsx` | AI chat tab host contract and message flow |
| `packages/excalidraw/components/TTDDialog/Chat/TTDChatPanel.tsx` | Chat UI (messages, menus, warnings) |
| `packages/excalidraw/components/TTDDialog/common.ts` | Mermaid → elements conversion, preview render, insert |
| `packages/excalidraw/components/TTDDialog/utils/TTDStreamFetch.ts` | SSE transport helper, rate limits, aborts |
| `packages/excalidraw/components/TTDDialog/types.ts` | `onTextSubmit` / persistence / chat message types |
| `packages/excalidraw/components/TTDDialog/useTTDChatStorage.ts` | Chat save/restore policy (10 chats, auto-save) |
| `packages/excalidraw/components/DiagramToCodePlugin/DiagramToCodePlugin.tsx` | Registers the host `generate` callback |
| `packages/excalidraw/mermaid.ts` | Paste-time mermaid definition heuristic |
| `packages/excalidraw/data/ai/types.ts` | OpenAI-compatible request/response shapes |
| `excalidraw-app/components/AI.tsx` | App wiring to `VITE_APP_AI_BACKEND` endpoints |
| `excalidraw-app/data/TTDStorage.ts` | IndexedDB persistence for TTD chats |

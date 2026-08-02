# 9. tools/trace-viewer — 智能体轨迹查看器

`tools/trace-viewer` 是 JarvisHub 的智能体轨迹查看器。它是 Hono + Vite + React 应用，读取 `apps/agents-cli`（当 `TRACE_CAPTURE=1`）写的 JSONL "trace bundle"，把智能体 run 渲染为 run 树、LLM 请求/响应、工具调用、子智能体派发、skill 加载的交互时间线。支持经 SSE 实时 tail，使运行中也能检视。

## 9.1 包结构

**包元数据** — `file:///workspace/tools/trace-viewer/package.json`
- `name`：`trace-viewer`、`version`：`0.1.0`、`private: true`、ESM（`"type": "module"`）。
- **运行时依赖**：`hono`（^4.6.20）与 `@hono/node-server`（^1.13.0）。注意**无 express** — HTTP server 是 Hono。无 React/Vite 条目在 `dependencies`，因为 web app 是 dev-only 工具。
- **devDependencies**：React 18 栈（`react`、`react-dom`、`@types/react*`）、Mantine UI 7（`@mantine/core`、`@mantine/hooks`）、Vite 5（`vite`、`@vitejs/plugin-react`）、TypeScript 5.6、`tsx` 4（直接跑 TS server）、`concurrently` 9（并行 dev）、`vitest` 2（测试）。
- **脚本**：
  - `dev` → `concurrently "npm:dev:server" "npm:dev:web"`（同时跑）
  - `dev:server` → `tsx watch server/index.ts`
  - `dev:web` → `vite web`
  - `build` → `tsc -p tsconfig.server.json && vite build web`（type-check server、把 web bundle 构建到 `web/dist`）
  - `test`/`test:watch` → `vitest run`/`vitest`
  - `catalog:rebuild` → `tsx server/catalog-rebuild.ts`（手动 catalog 重建索引）

**`tsconfig.json`** — `file:///workspace/tools/trace-viewer/tsconfig.json`
- `target: ES2022`、`module/moduleResolution: NodeNext`、`strict`、`jsx: react-jsx`。
- 定义路径别名 `@trace-events` → `../../apps/agents-cli/src/runtime/trace-events.ts`，给 viewer 类型访问生产者的 event 定义。
- 同时 include `server/**/*.ts` 与 `web/src/**/*.{ts,tsx}`。

**`tsconfig.server.json`** — 仅 include `server/**/*.ts` + `shared/**/*.ts`，排除 `server/**/*.test.ts`。被 `build` 脚本用于 type-check server（然后经 `tsx` 从源跑）。

**如何启动** — `file:///workspace/run.sh`（第 727–756 行）
- `TRACE_ROOT` 默认 `$ROOT_DIR/apps/agents-cli/.agents/runtime/traces`（第 727 行）。
- `agents` 服务（第 729–738 行）以 `TRACE_ROOT="$TRACE_ROOT"` 与 `TRACE_CAPTURE=1` 启动，外加 `AGENTS_HOME`、`AGENTS_SKILLS_DIR` 等。跑 `pnpm --filter agents exec node --loader ts-node/esm src/cli/index.ts serve --port "$AGENTS_PORT"`（默认 8799）。
- `trace-api` 服务（第 751–754 行）：`npx --prefix tools/trace-viewer tsx tools/trace-viewer/server/index.ts`，带 `TRACE_ROOT` 与 `TRACE_VIEWER_PORT=$TRACE_API_PORT`（默认 **5781**）。
- `trace-web` 服务（第 755–756 行）：`npx --prefix tools/trace-viewer vite tools/trace-viewer/web --port "$TRACE_WEB_PORT" --strictPort`（默认 **5782**）。
- 启动器还钉 Node v24.15.0、设 DNS flag、管本地 Postgres、停止时拆 5 个端口（WEB 5175、API 8788、AGENTS 8799、TRACE_API 5781、TRACE_WEB 5782）。

**Vite 配置** — `file:///workspace/tools/trace-viewer/web/vite.config.ts`：dev server 在 5782，`/api` 代理到 `http://127.0.0.1:5781`（经 `TRACE_VIEWER_API_BASE` 可覆盖），React 插件、`root: __dirname`、`outDir: dist`。

## 9.2 Server（`tools/trace-viewer/server/`）

server 是 Hono app，在 trace bundle 目录上暴露 JSON + SSE API。生产中也可从 `web/dist` serve 构建后的 web bundle。

### `index.ts` — `file:///workspace/tools/trace-viewer/server/index.ts`
Server 入口与 boot。解析 trace root、接 catalog/bundle/tail 协作者、挂路由、可选 serve 静态 web 文件、调 `serve()`。
- **`port`**（const）：`parseInt(process.env.TRACE_VIEWER_PORT ?? "5781", 10)` — API 监听端口。
- **`host`**（const）：`process.env.TRACE_VIEWER_HOST ?? "127.0.0.1"`。
- **`traceRoot`**（const）：解析 `process.env.TRACE_ROOT`，回退到 `TRACE_VIEWER_EVENTS_FILE` 的目录，再回退到 `<repoRoot>/apps/agents-cli/.agents/runtime/traces/events.jsonl` 的 dir。所以默认 trace root 是 agents-cli 运行时 traces 目录。
- **`app`**（Hono）：全局应用 `cors()`、把 `createRoutes(...)` 挂在 `/api`、（若 `web/dist` 存在）注册 catch-all `*` handler serve 静态文件带小 mime map 并回退 `index.html` 给 SPA 路由。
- Boot 序列：`createCatalogStore(traceRoot)` → `void catalogStore.refresh()` → `createBundleReader(traceRoot)` → `createTailRegistry(traceRoot, catalogStore)` → `createRoutes({ catalogStore, bundleReader, tailRegistry, traceRoot })`。然后 `serve({ fetch: app.fetch, hostname, port })`。

### `routes.ts` — `file:///workspace/tools/trace-viewer/server/routes.ts`
所有 HTTP 端点定义为挂在 `/api` 的 Hono 子 app。
- **`createRoutes(options)`**：返回 Hono app 的工厂。端点：
  - `GET /health` — refresh catalog、返回 `{ ok, ready, rootRunCount }`。
  - `GET /sessions` — refresh catalog；返回 `SessionSummary[]` 或 catalog 缺失时 503 带 `rebuildCommand: "pnpm --filter trace-viewer catalog:rebuild"`。
  - `GET /sessions/:sessionId/runs` — 返回某 session 的 `RootRunSummary[]`。
  - `GET /runs/:rootRunId/view` — 经 `bundleReader.getView(run)` 返回完整 `TraceTreeView`（带 transcript 的 run 树）。
  - `GET /runs/:rootRunId/events` — 分页 raw compact event；接受 `cursor`（默认 0）与 `limit`（默认 200）；返回 `{ events, nextCursor? }`。
  - `GET /runs/:rootRunId/payload?ref=...` — 读 out-of-line payload 文件（大 LLM payload / stream chunk），由 `payloadRef.path` 引用。
  - `GET /catalog/stream` — 发 `catalog.changed` 事件（与 15s `ping` 心跳）的 SSE 流，用于 live session-list 更新。
  - `GET /runs/:rootRunId/stream` — 发 `run.changed` 事件用于特定 run 实时 tail 的 SSE 流。
  - `GET /projects` — 代理到主 Hono API（`HONO_API_PORT` 默认 8889 / `HONO_API_BASE_URL`）把 project ID 映射到名字用于 session 标签；失败返回 `[]`。
  - `GET /legacy/status` — 报告 trace root 是否存在 legacy `events.jsonl` 与迁移是否完成（读 `migration-state.json`）。
- **`stream(subscribe)`**（helper）：用 `hono/streaming` 的 `streamSSE` 包 SSE 响应；event 格式为 `event: <kind>\ndata: <json>\n\n`、装 15s 心跳、abort 时 unsubscribe。

### `bundle-reader.ts` — `file:///workspace/tools/trace-viewer/server/bundle-reader.ts`
从磁盘读 trace bundle 并 hydrate 到 view model。每个 run 在自己的 bundle 目录（`<traceRoot>/<relativeDir>/`），含 `events.jsonl`、`meta.json`、`payloads/` 子目录存大 out-of-line payload 与 stream chunk。
- **`BundleReader`**（interface）：`getView`、`getEvents`、`readPayload`。
- **`RawEventsPage`**（interface）：`{ events, nextCursor? }`。
- **`safeBundlePath(bundleDir, ref)`**：路径遍历守卫 — 拒绝对 ref 与逃逸 bundle root 的 ref；用于所有 payload 读。
- **`readJsonl(filePath)`**：同步读 `.jsonl` 文件、parse 每非空行、跳畸形行。
- **`streamChunks(filePath)`**：读 stream-chunk `.jsonl`（带 `rawLine` 字段的 record），提取以 `data:` 开头的行、剥 `data:` 前缀、跳 `[DONE]`、JSON parse 每个 — 重建 LLM 流的 SSE chunk。
- **`createBundleReader(traceRootInput)`**：工厂。闭包：
  - `bundleDirFor(summary)` — `safeBundlePath(traceRoot, summary.relativeDir)`。
  - `compactEvents(summary)` — 读 `<bundle>/events.jsonl`。
  - `hydrateEvent(bundleDir, event)` — 若 `payload.payloadRef.path` 设（大 payload 溢出磁盘），读并 parse 引用文件；若 event 是 `llm.response` 带 `streamRef.path`，加载并 parse stream chunk 文件并附为 `payload.body`。返回 hydrated `payload` 的 event。
  - `nodeView(node)` — 把 `RunNode` 转 `TraceRunView`：从 terminal event 派生 `status`（errored/finished/running）、从 `run.started` 找 `startedAt`、经 `buildRunTranscript(node.events)` 构建 transcript。
  - `getView(summary)` — 读 compact event、hydrate、构建 run 树、映射到 `TraceRunView[]`、返回 `{ rootRunId, roots, rawEventCount }`。
  - `getEvents(summary, cursor, limit)` — Raw view 的 compact（未 hydrate）event 分页片（limit clamp 1–500）。
  - `readPayload(summary, ref)` — 按 ref 读 payload 文件；`.jsonl` → 数组、否则单 JSON。

### `catalog-store.ts` — `file:///workspace/tools/trace-viewer/server/catalog-store.ts`
所有 root run 的内存索引，从 trace root 的 `catalog.jsonl` 填充。支持增量 append（catalog 是 append-only）使 live run 无需全扫描即可出现。
- **`SessionSummary`**（interface）：`{ sessionId, runCount, lastTs, lastPromptPreview }`。
- **`RootRunSummary`**（interface）：`{ runId, rootRunId, sessionId, relativeDir, startedAt, firstTs, lastTs, status, prompt, promptPreview, eventCount?, totalBytes?, depth: 0 }`。
- **`CatalogStore`**（interface）：`getSessions`、`getRunsForSession`、`getRun`、`isReady`、`refresh`。
- **`createCatalogStore(traceRootInput)`**：工厂。state：`runs: Map<string, RootRunSummary>`、`lastOffset`、`pendingText`、`ready`、`refreshPromise`。
  - `doRefresh()` — 从 `lastOffset` 起读 `catalog.jsonl`（文件缩小则重置）；按 newline 分割，把 partial 末行留在 `pendingText`；对每条 `upsert` record 校验 bundle 的 `meta.json` 仍存在（缺失则删条目）并 upsert `RootRunSummary`。畸形 record 跳过使单条坏行不隐藏其他 run。
  - `refresh()` — 经 `refreshPromise` 去重并发 refresh。
  - `getSessions()` — 按 `sessionId` 分组 run、按 `lastTs` 降序返回 session。
  - `getRunsForSession(sessionId)` — 按 `startedAt` 升序返回 session 内 run。
  - `getRun(rootRunId)` — 直接 map 查。

### `catalog-rebuild.ts` — `file:///workspace/tools/trace-viewer/server/catalog-rebuild.ts`
独立 catalog 重建索引器（被 `catalog:rebuild` 脚本与 `legacy/status` 迁移路径调用）。遍历 `runs/` 树、读每 bundle 的 `meta.json`、原子重写 `catalog.jsonl`。
- **`rebuildCatalog(traceRootInput)`**：递归访问 `<traceRoot>/runs/**`，对任何含 `meta.json` 的目录 push 一条 `{ version: 1, op: "upsert", ...meta }` record。把所有 record 写到 `catalog.jsonl.tmp` 然后 `renameSync` 到 `catalog.jsonl`（原子替换）。返回 record 数。
- CLI 守卫：当作为主模块跑时，读 `TRACE_ROOT` 或 `argv[2]` 并打印重建数。

### `tail.ts` — `file:///workspace/tools/trace-viewer/server/tail.ts`
经 `fs.watchFile` 实时 tail。catalog 文件或特定 run 的 `events.jsonl` 变化时通知 SSE 订阅者。
- **`TailInvalidation`**（interface）：`{ kind: "catalog.changed" | "run.changed"; rootRunId? }`。
- **`TailRegistry`**（interface）：`subscribeCatalog`、`subscribeRun`、`close`。
- **`createTailRegistry(traceRootInput, catalogStore)`**：工厂。维护 `catalogListeners` 与 `runListeners` set 加 watched 文件路径 set。
  - `watch(filePath, notify)` — 若未 watch 则注册 `fs.watchFile`（非持久、500ms 间隔）；size/mtime 变化时调 `notify`。
  - `subscribeCatalog(listener)` — 加 listener、watch `catalog.jsonl`、变化时 refresh catalog 并广播 `catalog.changed`。
  - `subscribeRun(rootRunId, listener)` — 加 listener、从 catalog 解析 run 的 `events.jsonl` 路径、watch、广播带 `rootRunId` 的 `run.changed`。
  - `close()` — 对所有 watched 路径 `unwatchFile`、清所有 listener。

### Trace 如何存储
- **`TRACE_ROOT`** env 指向目录（默认 `<repo>/apps/agents-cli/.agents/runtime/traces`）。
- catalog 文件是 `<TRACE_ROOT>/catalog.jsonl` — `TraceCatalogRecord` upsert 的 append-only 日志（每个 root run start/finish 一条）。
- 每个 root run 有 bundle 在 `<TRACE_ROOT>/runs/<YYYY-MM-DD>/<sanitized-ts>__<sessionSlug>__<rootRunId-prefix>/`（catalog record 的 `relativeDir`）。一个 bundle 含：
  - `events.jsonl` — 每行一个 compact `TraceEventV2`。大 payload（>256 KB）溢出到 `payloads/event-<runId>-<seq>.json` 并经 `payloadRef` 引用。
  - `meta.json` — `TraceBundleMeta`（status、count、byte、prompt preview），每个 event 原子重写。
  - `payloads/` — out-of-line JSON payload 与 `llm-<callId>-stream.jsonl` stream-chunk 日志（由 `llm.response` event 上的 `streamRef` 引用）。

## 9.3 Shared（`tools/trace-viewer/shared/`）

`shared/` 目录是薄 re-export 层，使 server 能导入物理上在 `web/src/timeline/` 下的规范类型/逻辑。这保持 run-tree 算法与消息归一化的单一真实源，server（`bundle-reader.ts` → `buildRunTree`、`buildRunTranscript`）与 web client 共用。

### `runTree.ts` — `file:///workspace/tools/trace-viewer/shared/runTree.ts`
单行：`export * from "../web/src/timeline/runTree.js";` — re-export 真实实现。

**真实实现** — `file:///workspace/tools/trace-viewer/web/src/timeline/runTree.ts`
核心数据模型：把 flat trace event list 转成镜像 agent 父/子 run 层次（含子智能体派发）的 `RunNode` 森林。
- **`TraceEventLike`**（interface）：builder 消费的最小 event 形状（`ts`、`runId`、`parentRunId?`、`depth`、`seq`、`type`、`payload?`）。
- **`RunNode`**（interface）：`{ runId, parentRunId?, depth, subagentName?, events: TraceEventLike[], children: RunNode[], agentChildrenByToolCallId: Map }` — run 树的一个节点。
- **`groupEventsByRun(events)`**：按 `runId` 把 event 桶到 `Map`。
- **`buildRunTree(events)`**：主算法。(1) 按 run 分组 event 成 `RunNode`；(2) 按 `ts` 然后 `seq` 排序 event；(3) 跟踪 per-run 的 `subagent.dispatch` event FIFO 队列（每个带 `toolCallId` + `subagentName`）；(4) 每个带 `parentRunId` 的 `run.started`，匹配父的排队 dispatch — 优先 `runtimeMeta` 的精确 `parentToolCallId` 匹配，否则 FIFO `shift()` — 来 label 子的 `subagentName` 并在 `agentChildrenByToolCallId` 记录父→子链接；(5) 最终把每个节点链到父的 `children` 数组、收集 root。
- **`mergeRunTreeEvents(current, incoming, rootRunId)`**：按 `runId:seq` 去重 event、重建父链、返回仅属给定 root run（传递地）的 event，按 `ts`/`seq` 排序。用于 event 流的增量/live 合并。

### `runView.ts` — `file:///workspace/tools/trace-viewer/shared/runView.ts`
server `getView` 产出、web Timeline 消费的 view-model 类型。
- **`TraceRunView`**（interface）：`{ runId, parentRunId?, depth, subagentName?, startedAt?, status, transcript: RunTranscript, children: TraceRunView[] }` — 带归一化对话 transcript 的可序列化 run 节点。
- **`TraceTreeView`**（interface）：`{ rootRunId, roots: TraceRunView[], rawEventCount }` — `/runs/:id/view` 的顶层 API 响应。

### `traceMessages.ts` — `file:///workspace/tools/trace-viewer/shared/traceMessages.ts`
单行：`export * from "../web/src/timeline/traceMessages.js";` — re-export 真实实现。

**真实实现** — `file:///workspace/tools/trace-viewer/web/src/timeline/traceMessages.ts`
把异构 LLM wire 格式（OpenAI Responses、OpenAI Chat、Gemini、Bedrock/Anthropic、streaming chunk）归一化为统一 `TraceMessage[]` transcript，并为 run 组装最终 transcript。
- **类型**：`TraceWireFormat`（`"responses"|"chat"|"gemini"|"bedrock"|"unknown"`）、`TraceMessageRole`、`TraceToolCall`、`TraceMessage`、`TraceToolDefinition`、`NormalizedTraceRequest`、`NormalizedTraceResponse`、`RunTranscript`（扩展 `NormalizedTraceRequest` 加 `pendingResponse`）。
- **helper**：`isRecord`、`asString`、`stringify`、`message(role, content, opts)`、`appendMediaMarker(text, mediaCount)`（追加 `[N inline image(s)]`）、`textAndMedia(value)`（从 string 或 content-parts 数组提取 text + image count）。
- **Request 归一化器**（每个 wire 格式一个）：`normalizeResponsesTools`/`normalizeResponsesRequest`、`normalizeChatRequest`、`geminiParts`/`normalizeGeminiRequest`、`normalizeBedrockTools`/`normalizeBedrockRequest`。每个把 provider 特定 message/item/block 形状转成统一 `TraceMessage[]` + `TraceToolDefinition[]`。
- **`normalizeTraceRequest(payload)`**：dispatcher — 通过检查 `body` 选对归一化器（Bedrock 若 `anthropic_version`；Responses 若 `input`；Gemini 若 `contents`；Chat 若 `messages`；否则 `unknown`）。
- **Response 归一化器**：`normalizeOutputItems`、`normalizeResponseObject`（处理 `output`/`choices`/`candidates`/`content` block）、`normalizeStreamResponse(chunks)`（从 streaming delta 重建最终 text + tool call，含 Responses `response.output_text.delta`/`response.output_item.*` 与 Chat `choices[0].delta`）。
- **`normalizeTraceResponse(body)`**：数组 → stream 路径、object → `normalizeResponseObject`。
- **`buildRunTranscript(events)`**：找最后 `llm.request` event、归一化其 request、然后扫后续 event 找匹配 `llm.response`（或回退到 `run.finished.resultText`）；把 assistant response 作为最终 message 追加、当两者均无时设 `pendingResponse`。

## 9.4 Web Client（`tools/trace-viewer/web/`）

React 18 + Mantine 7 SPA，由 Vite 构建。左侧 navbar 列 session/run，主区把选中 run 渲染为嵌套 run 块时间线与（可选）raw compact event。

### `index.html` — `file:///workspace/tools/trace-viewer/web/index.html`
最小 HTML shell：`<div id="root">` + `<script type="module" src="/src/main.tsx">`。`lang="zh-CN"`、title "Trace Viewer"。

### `src/main.tsx` — `file:///workspace/tools/trace-viewer/web/src/main.tsx`
React 入口。在 `<React.StrictMode>` 与 `<MantineProvider defaultColorScheme="light">` 内渲染 `<App />`，导入 Mantine stylesheet。经 `ReactDOM.createRoot` 挂到 `#root`。

### `src/App.tsx` — `file:///workspace/tools/trace-viewer/web/src/App.tsx`
顶层组件，编排 state、数据 fetch、live 更新、布局。
- **`App()`**：管理 `sessions`（LoadState）、`selectedRunId`、`view`（LoadState<TraceTreeView>）、`viewVersion`（bump 以 refetch）、`search`、`live`、`showRaw`、`projects`、`rawPage`、`rawLoading`、`payloadPreview`。
  - `loadSessions(showLoading)` — fetch `/api/sessions`。
  - mount 时：加载 sessions 与 `/api/projects`（建 id→name map 用于 session badge）。
  - `selectedRunId`/`viewVersion` 变化时：fetch `/api/runs/:id/view`（可 abort）。
  - `loadRaw(cursor)` — 分页 fetch `/api/runs/:id/events`；为 "Load more" 追加页。
  - Live catalog：`live` 时开 `EventSource("/api/catalog/stream")`、`catalog.changed` 时 reload sessions。
  - Live run：`live` 且选中 run 时开 `EventSource("/api/runs/:id/stream")`；`run.changed` 对当前 run 时，防抖（150ms）bump `viewVersion` 以 refetch view。
  - `openPayload(ref)` — fetch `/api/runs/:id/payload?ref=...` 并 pretty-print JSON 到 `payloadPreview`。
  - 布局：`AppShell` 带 header（title、search input、Live/Raw 开关、refresh 按钮）、300px navbar（`SessionsPanel`）、主区显示空状态 / loader / error+retry / `<Timeline>`（+ 可选 `<RawEvents>` 与 payload `<Code>`）。
- **`errorMessage(error)`**：把 error 归一化为 string。
- 本地 interface `SessionSummary` 与 `RawPage` 镜像 server 类型。

### `src/api.ts` — `file:///workspace/tools/trace-viewer/web/src/api.ts`
极小 API client。
- **`LoadState<T>`**（type）：discriminated union `loading | ready | error`。
- **`fetchJson<T>(input, init?)`**：`fetch` 包装，非 OK 响应时抛 `Error`（优先 JSON error body 的 `error` 字段），否则返回 parse 的 JSON typed `T`。

### `src/sessions/SessionsPanel.tsx` — `file:///workspace/tools/trace-viewer/web/src/sessions/SessionsPanel.tsx`
左 navbar session/run 列表。
- **`Props`**（interface）：`sessions`、`selectedRunId`、`onSelectRun`、`projects`、`eventsLoading`、`onRetry`。
- **`parseSessionInfo(sessionId)`**：解析结构化 session ID（形如 `project:<id>:conversation:<c>:lane:<l>:skill:<s...>`）成部分；处理 `__no_session__` 与 plain conversation ID。
- **`formatTime(ts)`**：今天则 time-of-day、否则 `MM/DD HH:MM`。
- **`SessionsPanel({...})`**：每 session 渲染 `NavLink`（project badge 来自 `projects` map、time、prompt preview、run-count badge）。展开 session 时惰性 fetch `/api/sessions/:id/runs`、若无选中则自动选第一个 run。每 run 行显示 index、start time、prompt preview、status dot（loaded 时绿点、loading 时 spinner）。显示 loading/error/empty 状态。

### Timeline 组件

**`src/timeline/Timeline.tsx`** — `file:///workspace/tools/trace-viewer/web/src/timeline/Timeline.tsx`
把归一化树视图（`/view` payload）渲染为嵌套 run 块。
- **`ROLE_COLORS`**：role → Mantine color。
- **`highlightText(text, search)`**：把首个大小写不敏感匹配包进 `<mark>`。
- **`includesSearch(value, search)`**：JSON-stringified 子串测试。
- **`MessageRow({ message, search })`**：单条 transcript message — role badge（带 tool-call count）、content text、tool-call 参数 box。
- **`ToolSchemas({ tools, search })`**：可折叠工具定义列表。
- **`RunBlock({ run, search })`**：递归 run 渲染器 — header（RUN/SUBAGENT badge、start time、message count、depth、short runId、status badge）、warning、过滤后的 message row、递归子（带虚线左边框缩进）、tool schema。root run 蓝、subagent 紫。
- **`Timeline({ view, search })`**：把 `view.roots` 映射到 `RunBlock`；无 root 时显示空状态。

**`src/timeline/EventRow.tsx`** — `file:///workspace/tools/trace-viewer/web/src/timeline/EventRow.tsx`
渲染单 raw event 带类型特定摘要与展开/折叠。（注：此组件已定义但当前 `App`/`Timeline` 渲染 `RawEvents` 而非它；`EventRow` 是替代的更丰富 per-event 渲染器。）
- **`TYPE_COLORS`**：event type → color（如 `run.started` 蓝、`llm.request` 紫、`tool.start` 橙、`subagent.dispatch` 青）。
- helper：`highlightText`、`truncate(text, max)`、`extractMessages(body)`、`extractThinking(text)`（parse `<think_never_used_*>` 块）、`extractResponseContent(body)`、`formatToolCallSummary(tc)`、`resolveRole(msg)`、`extractMessageContent(msg)`、`convertToTrainingMessages(body)`（Responses-API input → chat-style message）。
- 子组件：`TrainingDataView`（渲染转换后的 message 列表）、`MessageBlock`、`ToolCallDetail`、`ToolSchemaList`（可折叠 tool schema）。
- **`EventRow({ event, showRaw, search, prevMessageCount })`**：header（type badge、time、stream/legacy/stream-status badge、per-type 摘要如 response 的 status code + durationMs 或 tool.end 的 tool name + status）、`+`/`−` 展开切换、类型特定 body：`run.started` prompt、`run.finished` result text、`run.errored` error、`llm.request` 折叠预览（最后 user message + role count）/ 展开 `TrainingDataView`、`llm.response` 带 extracted thinking block + content + tool-call 摘要/详情、`tool.start`/`tool.end` args/output JSON、`subagent.dispatch`、`skill.load`、`llm.stream.delta`。`showRaw` 时可选 raw JSON。

**`src/timeline/RawEvents.tsx`** — `file:///workspace/tools/trace-viewer/web/src/timeline/RawEvents.tsx`
`App` 在 Raw 开关开时用的"Raw"视图。
- **`RawEvents({ events, nextCursor, loading, onLoadMore, onOpenPayload })`****：渲染 count badge、然后每 event 一个 `<Paper>` 带 type、timestamp、pretty-printed JSON。对带 `payload.payloadRef` 或 `payload.streamRef` 的 event，显示 byte count 与 "Open payload"/"Open stream" 按钮调 `onOpenPayload(ref)`。`nextCursor` 定义时显示 "Load more" 按钮。

## 9.5 Trace 数据流：`apps/agents-cli` → `trace-viewer`

生产者是 `apps/agents-cli`。当 `run.sh` 启动 agents 服务时，它 export `TRACE_CAPTURE=1` 与 `TRACE_ROOT=<repo>/apps/agents-cli/.agents/runtime/traces`。同一 `TRACE_ROOT` 被 export 给 `trace-api` 服务，所以两进程共享目录（viewer 读 agent 写的）。

### Runtime wiring — `file:///workspace/apps/agents-cli/src/runtime/runtime.ts`（第 164–169 行）
- `HookRegistry` 总是注册 `createFileTraceHook(cwd)`（legacy 基于文件的 trace hook）。
- 额外地，**若 `process.env.TRACE_CAPTURE` 设置**，注册 `createWireTraceHook(cwd)` — 喂本 viewer 的 bundle 写 hook。

### Trace context — `file:///workspace/apps/agents-cli/src/runtime/trace-context.ts`
- **`TraceRunContext`**（interface）：`{ runId, rootRunId, sessionId, parentRunId?, depth, seq }`。
- **`traceContext`**：基于 `AsyncLocalStorage` 的 API（`current()`、`run(ctx, fn)`、`nextSeq()`、`bindToRun(...)`），使任何在 agent run 内跑的代码能发带正确 run identity 与递增 `seq` 的 event。

### Event 定义 — `file:///workspace/apps/agents-cli/src/runtime/trace-events.ts`
- **`TraceEventType`**：10 类 event kind 的 union（`run.started`、`run.finished`、`run.errored`、`llm.request`、`llm.response`、`llm.stream.delta`、`tool.start`、`tool.end`、`subagent.dispatch`、`skill.load`）。
- **`TraceEvent`** / **`TraceEventV2`**：wire 形状（V2 加 `version: 2`、`rootRunId`、可选 `llmCallId`、可能 `ExternalTracePayload` 带 `payloadRef` 的 payload）。
- **`TraceCatalogRecord`**：catalog upsert record（匹配 `catalog-store.ts` parse 的）。
- **`TracePayloadRef`**：`{ path, mediaType, bytes }` — 引用溢出 payload。
- per-type payload interface（`RunStartedPayload`、`LlmRequestPayload`、`LlmResponsePayload` 带 optional `streamRef`、`SubagentDispatchPayload` 等）。viewer 的 `tsconfig.json` 路径别名 `@trace-events` 指向此处用于共享类型。

### Bundle store（写者）— `file:///workspace/apps/agents-cli/src/runtime/trace-bundle-store.ts`
- **`TRACE_INLINE_PAYLOAD_MAX_BYTES = 256 * 1024`** — 超此的 payload 溢出到 `payloads/`。
- **`TraceBundleMeta`**（interface）：磁盘 `meta.json` 形状。
- **`sanitizePathSegment`、`sessionSlug`、`bundleRelativeDir(ts, sessionId, rootRunId)`**：构建 `runs/<date>/<ts>__<sessionSlug>__<rootRunId-prefix>` 相对目录。
- **`writeJsonAtomic(filePath, value)`**：temp-file + `renameSync` 用于原子 `meta.json` 更新。
- **`resolveBundlePath(bundleDir, relativePath)`**：遍历守卫（在 viewer 的 `safeBundlePath` 镜像）。
- **`createTraceBundleStore({ traceRoot })`**：维护 `Map<rootRunId, BundleWriter>`。
  - `appendEvent(ctx, event)` — 为 root run 确保 writer；序列化 payload；若超 inline 阈值，写到 `payloads/event-<runId>-<seq>.json` 并把 payload 替换为 `ExternalTracePayload`（`{ type, preview, payloadRef }`）；把 compact `TraceEventV2` 行 append 到 `events.jsonl`；更新 `meta`（lastTs、eventCount、totalBytes）并原子重写 `meta.json`；root run 的 `run.started` 时也 append 一条 `TraceCatalogRecord` 到 `catalog.jsonl`。
  - `appendStreamRecord(ctx, llmCallId, record)` — append 一行 `{ts, eventName?, rawLine}` 到 `payloads/llm-<callId>-stream.jsonl` 并返回 `TracePayloadRef`（`llm.response.streamRef` 指向此）。
  - `closeRoot(rootRunId, status, lastTs)` — 终结 `meta.json` 并 append 关闭 catalog upsert。

### 发 run/tool event 的 hook — `file:///workspace/apps/agents-cli/src/core/hooks/builtins/wire-trace.ts`
- 模块级 `bundleStore` 单例，由 **`setTraceRuntimeCwd(cwd)`** 初始化（用 `process.env.TRACE_ROOT` 或 `<cwd>/.agents/runtime/traces`）。
- **`emit(type, payload)`** / **`emitForContext(ctx, type, payload)`**：构建 `TraceEvent`（ts = now ISO、seq 从 `ctx.seq++`）并调 `bundleStore.appendEvent`；root-run `run.finished`/`run.errored` 时调 `closeRoot`。
- **`emitTraceEvent`**、**`emitTraceEventForContext`**、**`appendTraceStreamRecord`**：别处用的导出包装。
- **`createWireTraceHook(runtimeCwd)`**：调 `setTraceRuntimeCwd`，然后返回名为 `"wire-trace"` 的 `AgentsHook`，实现 `beforeRun`（发带 prompt、workspace summary、required skills、model override、runtimeMeta 的 `run.started`）、`afterRun`（发带 result text、duration、tool-call count 的 `run.finished`）、`onRunError`（发 `run.errored`）、`onToolCall`（发 `tool.start` 然后带 args/output/status/duration 的 `tool.end`）。

### LLM fetch tracing — `file:///workspace/apps/agents-cli/src/llm/wire-trace-fetch.ts`
- 包装 LLM HTTP client。发送前发 `llm.request`（经 `emitTraceEventForContext`）、捕响应、发 `llm.response`（带 status/headers/body/durationMs）。对 streamed response 为每条 SSE 行调 `appendTraceStreamRecord` 并把结果 `streamRef` 附到 `llm.response` payload。这让 viewer 之后能经 `bundle-reader.ts` 的 `streamChunks` 重建完整流内容。

### 端到端流程
1. `run.sh` 以 `TRACE_CAPTURE=1` 与 `TRACE_ROOT=<repo>/apps/agents-cli/.agents/runtime/traces` 启动 agents 服务，并启动指向同一 `TRACE_ROOT` 的 `trace-api`（端口 5781）与 `trace-web`（端口 5782）。
2. `runtime.ts` 注册 `createWireTraceHook`，它调 `setTraceRuntimeCwd` → `createTraceBundleStore({ traceRoot })`。
3. agent 跑时，hook 与 LLM fetch 包装经 `traceContext`（AsyncLocalStorage 给每个 run 自己的 identity/seq）发 `TraceEvent`。
4. `trace-bundle-store.appendEvent` 把 compact `TraceEventV2` 行写到 `<TRACE_ROOT>/runs/<date>/<bundle>/events.jsonl`、溢出大 payload 到 `payloads/`、原子更新 `meta.json`、append upsert record 到 `<TRACE_ROOT>/catalog.jsonl`。
5. viewer 的 `catalog-store.ts` 增量读 `catalog.jsonl`（跟踪 `lastOffset`）使新 run 无需全扫描即出现；`tail.ts` 的 `fs.watchFile` 在 `catalog.jsonl` 与每 run 的 `events.jsonl` 上驱动 SSE `catalog.changed` / `run.changed` 通知。
6. web client（`App.tsx`）经 `/api/sessions` 列 session、经 `/api/runs/:id/view` 打开 run（`bundle-reader.ts` 通过读 `events.jsonl`、hydrate 溢出 payload/stream chunk、跑 `buildRunTree` + `buildRunTranscript` 构建）、经 `EventSource` 在 `/api/catalog/stream` 与 `/api/runs/:id/stream` 上实时 tail。`Raw` 开关分页 `/api/runs/:id/events` 并可经 `/api/runs/:id/payload?ref=...` 打开单个溢出 payload。

## 9.6 关键符号汇总

**Server**
- `index.ts`：`port`、`host`、`traceRoot`（boot const）；`app`（Hono 实例）；static-file catch-all handler。
- `routes.ts`：`createRoutes(options)`（route 工厂）；`stream(subscribe)`（SSE helper）。
- `bundle-reader.ts`：`BundleReader`、`RawEventsPage`（interface）；`safeBundlePath`、`readJsonl`、`streamChunks`、`createBundleReader`（函数）；闭包 `compactEvents`、`hydrateEvent`、`nodeView`、`getView`、`getEvents`、`readPayload`。
- `catalog-store.ts`：`SessionSummary`、`RootRunSummary`、`CatalogStore`（interface）；`createCatalogStore`（工厂）带 `doRefresh`、`refresh`、`getSessions`、`getRunsForSession`、`getRun`。
- `catalog-rebuild.ts`：`rebuildCatalog(traceRootInput)`；CLI main 守卫。
- `tail.ts`：`TailInvalidation`、`TailRegistry`（interface）；`createTailRegistry(traceRootInput, catalogStore)` 带 `watch`、`subscribeCatalog`、`subscribeRun`、`close`。

**Shared / runTree**
- `TraceEventLike`、`RunNode`（interface）；`groupEventsByRun`、`buildRunTree`、`mergeRunTreeEvents`（函数）。
- `runView.ts`：`TraceRunView`、`TraceTreeView`（interface）。
- `traceMessages.ts`：类型（`TraceWireFormat`、`TraceMessageRole`、`TraceToolCall`、`TraceMessage`、`TraceToolDefinition`、`NormalizedTraceRequest`、`NormalizedTraceResponse`、`RunTranscript`）；`normalizeTraceRequest`、`normalizeTraceResponse`、`buildRunTranscript`（公开）；per-format 归一化器与 helper（内部）。

**Web client**
- `main.tsx`：React root mount。
- `App.tsx`：`App()` 组件；`errorMessage` helper；本地 `SessionSummary`/`RawPage` 类型。
- `api.ts`：`LoadState<T>` 类型；`fetchJson<T>` 函数。
- `SessionsPanel.tsx`：`SessionsPanel` 组件；`parseSessionInfo`、`formatTime` helper。
- `Timeline.tsx`：`Timeline` 组件；`RunBlock`、`MessageRow`、`ToolSchemas`、`highlightText`、`includesSearch`。
- `EventRow.tsx`：`EventRow` 组件；`TrainingDataView`、`MessageBlock`、`ToolCallDetail`、`ToolSchemaList` 子组件；helper（`convertToTrainingMessages`、`extractThinking`、`extractResponseContent`、`formatToolCallSummary`、`resolveRole`、`extractMessageContent`）。
- `RawEvents.tsx`：`RawEvents` 组件。

**生产者**（`apps/agents-cli`，作为上下文）
- `trace-events.ts`：`TraceEventType`、`TraceEvent`、`TraceEventV2`、`TraceCatalogRecord`、`TracePayloadRef`、`ExternalTracePayload`、`TraceEventPayload` 与 per-type payload interface。
- `trace-context.ts`：`TraceRunContext`；`traceContext`（`current`、`run`、`nextSeq`、`bindToRun`）。
- `trace-bundle-store.ts`：`TRACE_INLINE_PAYLOAD_MAX_BYTES`、`TraceBundleMeta`、`TraceBundleStore`（interface）；`sanitizePathSegment`、`sessionSlug`、`bundleRelativeDir`、`writeJsonAtomic`、`resolveBundlePath`、`createTraceBundleStore`（函数）。
- `wire-trace.ts`：`setTraceRuntimeCwd`、`emitTraceEvent`、`emitTraceEventForContext`、`appendTraceStreamRecord`、`createWireTraceHook`。
- `wire-trace-fetch.ts`：LLM fetch 包装，发 `llm.request`/`llm.response` 与经 `appendTraceStreamRecord` 的 streaming record。

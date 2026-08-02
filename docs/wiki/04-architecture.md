# 4. 系统架构

## 4.1 三层架构总览

JarvisHub 的核心设计是**三层架构**，每层职责清晰、边界明确：

```
┌─────────────────────────────────────────────────────────────────┐
│                     用户 / 浏览器                                │
└────────────────────────────────┬────────────────────────────────┘
                                 │ HTTP / SSE
┌────────────────────────────────▼────────────────────────────────┐
│  Layer 1: Canvas State（画布状态层）            apps/web         │
│  ─ 可编辑画布 + 节点/边类型系统 + 主 UI                          │
│  ─ Zustand store + React Flow 渲染                               │
│  ─ 与 API 同步（graphReconcile）、乐观并发（flowSaveGuard）        │
└────────────────────────────────┬────────────────────────────────┘
                                 │ REST / SSE / 流式
┌────────────────────────────────▼────────────────────────────────┐
│  Layer 2: Protocol Bridge（协议桥层）           apps/hono-api    │
│  ─ 暴露能力与执行授权、校验画布变更与工具动作                      │
│  ─ flow 画布图补丁引擎（乐观 CAS、拓扑修正、参考自动接线）          │
│  ─ task 厂商路由 + WebHero/PPT Master 分阶段契约                  │
│  ─ Prisma + Postgres + Redis pub/sub + RustFS/R2                 │
└──────────┬─────────────────────────────────────────┬────────────┘
           │ 调用 agents sidecar（HTTP）              │ 远程 LLM / 厂商 API
┌──────────▼──────────────────────┐      ┌────────────▼────────────┐
│  Layer 3: Agent Runtime          │      │  外部模型与工具           │
│  （智能体运行时）apps/agents-cli   │      │  OpenAI/Anthropic/Gemini │
│  ─ AgentRunner 循环（预算+压缩）   │      │  APIMart/Veo/Yunwu/...  │
│  ─ 双层工具目录 + 能力面 + 策略    │      │  MCP / Web 搜索          │
│  ─ Skills / Memory / Subagent     │      └─────────────────────────┘
└──────────────────────────────────┘
           │ 写 JSONL 轨迹
┌──────────▼──────────────────────┐
│  tools/trace-viewer              │  读取同一 TRACE_ROOT
│  ─ Hono server + Vite/React      │  SSE 实时追踪
└──────────────────────────────────┘
```

| 层 | 职责 | 主要实现 | 持久化 |
| --- | --- | --- | --- |
| **Canvas State** | 存储可编辑产物、空间布局、依赖、版本、运行时状态、用户选择、反馈 | `apps/web`、`packages/canvas-layout`、`packages/schemas` | localStorage + 服务端 flow |
| **Protocol Bridge** | 暴露能力与执行授权、校验画布变更与工具动作、提交状态转换 | `apps/hono-api` | PostgreSQL、Redis、R2/RustFS |
| **Agent Runtime** | 观察画布、规划动作、调用 Skills/Memory/Tools/Subagent、返回可提交的观测 | `apps/agents-cli` | 文件系统（memory/traces） |

## 4.2 关键设计原则

### 原则 1：画布是唯一事实来源
所有创意产物都以带类型节点形式存在画布上。智能体不持有隐式状态，每一轮都重新观察画布。

### 原则 2：动作显式、可检视、可恢复
每个画布变更和工具调用都经过协议桥校验、记录证据、可回滚。Trace 完整记录请求/动作/观测。

### 原则 3：能力面 + 策略引擎约束
智能体可调用的工具受 capability grant（`readableRoots`/`writableRoots`/`network`/`budgets`/`tools`）+ policy engine（destructive/costBearing 检测、shell 命令策略）双重约束。

### 原则 4：乐观并发
所有画布写操作走 CAS（`updateFlowIfUpdatedAtMatches`，`WHERE updated_at = baseUpdatedAt`）。冲突时返回 409 `flow_snapshot_stale`，前端按需重试。

### 原则 5：harness-aware 运行时
同一套 agents-cli 运行时，通过 `buildHarnessSystemOverride("canvas")` 注入画布原生规则（中文输出、禁 shell/fs/git、所有输出经 `canvas_create_text_node`），无需 fork 运行时。

## 4.3 跨层数据流：一次「画布上让智能体生成图像」的完整流程

```
[用户在画布选节点 → 点 AI Chat → 输入"生成这个角色的海报"]
        │
        ▼
[apps/web] AiChatDialog → agentsChatStream(POST /agents/chat/stream)
        │   附带：canvasCapabilityManifest、generationContract、
        │         requiredSkills、referenceImages、sessionId、flowId/projectId
        ▼
[apps/hono-api] task.agents-bridge.ts
        │   1. 解析 active canvas models snapshot
        │   2. buildPublicChatExecutionPlanningDirective（WebHero 场景加 5 步清单）
        │   3. 注入 memory context
        │   4. 转发 SSE 到 agents-cli（AGENTS_BRIDGE_BASE_URL）
        ▼
[apps/agents-cli] startAgentsHttpServer → AgentRunner.run
        │   1. resolveAgentRunContext（workspace/memory/runtimeMeta）
        │   2. buildRunEnvelope（capabilityGrant + 预算）
        │   3. resolveCapabilityPlane（合并 local + remote canvas 工具）
        │   4. buildHarnessSystemOverride("canvas") → 系统提示词
        │   5. AgentRunner 循环：
        │      ┌─ consume IterationBudget（父 max 24）
        │      ├─ inject 背景/任务板/flow 状态刷新
        │      ├─ executeAgentTurn → LLMClient.call（raw fetch + wireTraceFetch）
        │      ├─ LLM 返回 tool_calls（如 canvas_image_generate_to_canvas）
        │      ├─ buildExecutionBatches（并行安全分组）
        │      ├─ evaluateToolPolicy → ToolExecutor.execute
        │      │     └─ executeRemoteTool → POST /agents/tools/execute
        └─ 循环直到 finish
        │
        │   每轮事件经 eventSink 流回（run.started/tool.started/text.delta/
        │   tool.completed/turn.completed/run.completed）
        ▼
[apps/hono-api] POST /agents/tools/execute（agents-tool-bridge.routes.ts）
        │   1. prepareToolInvocation（idempotency：context-hash 去重）
        │   2. 路由到对应 handler（generate-image-to-canvas）
        │   3. resolve-model（解析 modelAlias → vendor + modelKey）
        │   4. 调用厂商 API（APIMart/Gemini/...）
        │   5. 生成后处理（绿幕→alpha PNG、contain-pad）
        │   6. 上传到 RustFS/R2
        │   7. applyPublicFlowGraphPatch（patchNodeData 写回画布）
        │      └─ updateFlowIfUpdatedAtMatches（乐观 CAS，冲突重试）
        │      └─ publishCanvasMutation（Redis pub/sub）
        ▼
[apps/web] 同时：
        │   1. liveChatRunStore.recordEvent 处理 SSE 流
        │      └─ tool 事件进 toolCallsByTurn；media_result 合并
        │   2. canvasStreamSync.scheduleCanvasMediaResultStreamSync
        │      └─ 实时 patch 节点媒体状态；终态时 queue reload
        │   3. canvasMutation → createGeneratedAssetToolReloadQueue
        │      └─ 120ms 防抖、toolCallId 去重、cap 200
        │   4. reload 画布（getServerFlow）→ reconcileById 保留 memo
        │   5. autoRunAiChatCanvasNodes（若节点有 prompt 无 asset 则自动跑）
        ▼
[用户看到图像出现在画布节点上]
```

## 4.4 并发与一致性模型

### 画布写并发
- **CAS 原语**：`updateFlowIfUpdatedAtMatches`（`UPDATE ... WHERE updated_at = $baseUpdatedAt`），返回 0 行即冲突。
- **冲突处理**：前端 `isFlowSnapshotStaleError` 检测 409 + `flow_snapshot_stale`，提示用户或自动 reload。
- **WebHero 额外层**：`webhero_code_stage_sessions` 表带 `version` 列的二次 CAS，`commitWebHeroFlowAndStageSession` 在单个 Prisma `$transaction` 内原子提交 stage session + flow。
- **Redis pub/sub**：跨会话画布变更经 `canvas:flow:<flowId>:mutation` 通道广播，agents-cli 的 `subscribeToCanvasMutations` 接收并刷新 TaskBoard。

### 工具调用幂等
- `agent_tool_invocations` 表，键为 `(principal_key, idempotency_key)`。
- `buildToolInvocationContextHash`：SHA-256(toolName + providerKind + context + args)。
- 相同 key 不同 args → 抛 `idempotency_key_conflict`。
- 重复相同 key → 返回缓存的 `cached` 结果。

### 媒体生成状态跟踪
- `getCanvasLayoutSlotKey(toolName, args)` 产生稳定 slot key（基于 nodeId/targetNodeId/outputKey）。
- `recordCanvasGenerationAttempt` / `recordCanvasGenerationWaitResult` 维护 per-nodeId 历史（`submitted|completed|failed|timed_out`）。
- `readFinishBlockDecision` 在仍有未决的 canonical text artifacts 或 pending media attempts 时阻止运行结束。

## 4.5 依赖关系图

### 应用间依赖
```
apps/web ──依赖──► packages/canvas-layout（别名）
                    packages/schemas（image-prompt-spec, image-view-controls 别名）
                    flow-anchor-bindings, flow-production-metadata,
                    canvas-plan-protocol（别名，vendored 类型）

apps/hono-api ──依赖──► packages/canvas-layout（相对路径：textNodeSize,
                                              incrementalPlacement, balancedDagLayout,
                                              harnessOrigin）
                      packages/schemas（全部 4 个，shared-schema-loader 相对 require）
                      apps/agents-cli（HTTP sidecar，非代码依赖）

apps/agents-cli ──依赖──► packages/schemas/webhero-evidence-contract（createRequire）
                        apps/hono-api（运行时 HTTP 依赖：远程 canvas 工具）

tools/trace-viewer ──类型依赖──► apps/agents-cli/src/runtime/trace-events.ts
                                （tsconfig 别名 @trace-events）
                    运行时依赖：TRACE_ROOT 共享文件系统
```

### 共享包的非对称导入规则
> 这是 load-bearing 约束，记录在 `file:///workspace/packages/canvas-layout/src/index.ts` 顶部。

- **前端 `apps/web`**：用别名（`@jarvishub/canvas-layout`、`@jarvishub/image-prompt-spec`），由 `tsconfig.json` paths + `vite.config.ts` resolve.alias 解析。
- **后端 `apps/hono-api`**：用**相对路径**导入单个源文件（如 `../../../../../packages/canvas-layout/src/textNodeSize`），因为后端 esbuild bundle 用 `packages:'external'`，bare specifier 不会被打包，且 Node 无法直接执行 `.ts` 入口。
- 目的：前端（Vite/esbuild）和后端（ts-node/esbuild）能消费**同一份源码/编译产物**，产出**字节一致的布局坐标**和**一致的 schema 校验**。

### 外部运行时依赖
| 依赖 | 用途 | 必需 |
| --- | --- | --- |
| PostgreSQL | 持久化（flows、assets、tasks、model catalog 等） | 是（默认托管本地容器） |
| Redis | 画布变更 pub/sub、BullMQ 队列 | Docker 模式必需；本地模式可选 |
| RustFS / R2 | 媒体对象存储 | 是（默认共享测试桶） |
| agents-cli sidecar | 智能体执行 | 是（`run.sh` 自动启动） |
| PPT Master（Python） | PPTX 导出 | 仅 PPT 功能需要 |
| 厂商 LLM/API key | 图像/视频/对话生成 | 在 Web UI 配置 |

## 4.6 事件与状态流总览

### 智能体运行事件（`RuntimeRunEvent`）
`file:///workspace/apps/agents-cli/src/runtime/events.ts` 定义 8 类事件，经 `eventSink` 流式回传：
`run.started` → `turn.completed`（含 `text.delta`/`tool.started`/`tool.completed`/`todo.updated`）→ `run.completed`/`run.failed`，外加 `subagent.status`。

### 前端 SSE 消费
`file:///workspace/apps/web/src/api/server.ts` 的 `agentsChatStream` / `agentsChatRunEventsStream` 接收 SSE。`liveChatRunStore.recordEvent` 处理：`initial`/`session`/`thinking`/`tool`/`media_result`/`todo_list`/`content`/`thread.started`/`turn.started`/`turn.completed`/`done`/`error`/`result`。

### 轨迹事件（`TraceEventV2`）
当 `TRACE_CAPTURE=1`，`wireTraceFetch` + `createWireTraceHook` 写 10 类 trace 事件到 JSONL bundle：`run.started`/`run.finished`/`run.errored`/`llm.request`/`llm.response`/`llm.stream.delta`/`tool.start`/`tool.end`/`subagent.dispatch`/`skill.load`。trace-viewer 读取并可视化。

### 画布变更事件
`file:///workspace/apps/hono-api/src/modules/flow/flow.canvas-events.ts`：`CanvasMutationEvent {flowId, updatedAt, source, nodeIds?, sessionId?}`，经 `canvas:flow:<flowId>:mutation` 通道发布。

## 4.7 鉴权模型

### 双重身份
- **Login JWT**（`jh_token`）：Web UI 用户登录凭证，HS256（WebCrypto），带 `sub`(userId)/`role`/`vendor`。
- **API Key**（`tc_sk_...`）：外部集成通道密钥，解析为 API key 行，按 key owner 计费；若同时有 JWT，则「使用者付费」。

### Open Workspace 不变量
`file:///workspace/apps/hono-api/src/modules/auth/open-workspace-data-scope.ts` 的 `assertOpenWorkspaceDataScope({userId, resource, operation})` 被**每个 repo 函数**调用。单租户、无 per-user 隔离列，但每次调用必须声明 scope（审计/守卫）。

### 前端
- `apps/web/src/auth/store.ts`：JWT 解码，cookie `jh_token`（SameSite/Secure 按域名+localhost 探测）。
- `apps/web/src/auth/fetch401Interceptor.ts`：包装 `window.fetch`，401 时清 auth + toast（仅内部 API，排除 `/public/*`）。
- 本地 workspace 部署：admin guest 用户（`OPEN_WORKSPACE_USER`）。

## 4.8 代码共享策略

由于前后端都吃 TypeScript，但运行时不同（浏览器 vs Node），项目采用：

1. **共享源码包**（`packages/canvas-layout`）：纯 TS，无依赖，前后端都能吃。
2. **共享编译产物**（`packages/schemas`）：`.d.ts` + `.js`，前端走别名（Vite），后端走相对 `require()`（`shared-schema-loader.ts`）。
3. **后端独有**：Prisma schema、SQL 迁移、Docker、scripts。
4. **前端独有**：React 组件、Zustand store、Vite 配置。
5. **agents-cli 独有**：`trace-events.ts` 的类型经 trace-viewer 的 `@trace-events` 别名共享。

## 4.9 部署形态

| 形态 | 命令 | 说明 |
| --- | --- | --- |
| 本地开发（默认） | `./run.sh` | 5 个进程前台聚合，托管本地 Postgres 容器，共享测试 R2 |
| Docker | `./scripts/dev.sh docker --build` | 含 Redis，全部容器化 |
| 生产 | 部署平台注入凭证 | Cloudflare 部署（见 `.github/workflows/cloudflare-deploy.yml`） |

生产部署应：用独立 R2 桶、强 `JWT_SECRET`/`INTERNAL_WORKER_TOKEN`、配置真实模型 API key、不依赖共享测试桶。

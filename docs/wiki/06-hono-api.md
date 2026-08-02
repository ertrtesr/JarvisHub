# 6. apps/hono-api — 协议桥（Protocol Bridge 层）

`apps/hono-api` 是 JarvisHub 的 **Protocol Bridge 层**，暴露能力与执行授权、校验画布变更与工具动作、提交状态转换、集成存储。栈：Hono（嵌入 NestJS/Express 宿主）on Node.js，Prisma 6 + PostgreSQL，Redis pub/sub（画布变更 fan-out）+ BullMQ（队列），S3 兼容对象存储（RustFS/R2），AI SDK（chat/image/video 生成路由）。

## 6.1 包结构与启动

- `file:///workspace/apps/hono-api/package.json` — 关键依赖：`hono` + `@hono/zod-openapi`（从 Zod 生成 OpenAPI 3.1）、`@nestjs/*`（外层宿主）、`@prisma/client` 6.12、`zod` 3.24 + `zod-to-json-schema`、`ai` + `@ai-sdk/anthropic|google|openai`、`bullmq` + `ioredis`、`@aws-sdk/client-s3`、`@napi-rs/canvas`（图像后处理）、`@xmldom/xmldom`（SVG 校验 polyfill）。脚本：`dev`、`build`（`build.mjs`）、`bootstrap-postgres-schema.mjs`、`seed-postgres-patches.mjs`、`migrate-sqlite-to-postgres.mjs`、`backup-postgres.mjs`、`prompt-evolution-worker.mjs` 等。
- `file:///workspace/apps/hono-api/Dockerfile` + `docker-compose.yml` — 含 Postgres（+ Redis）。

### 启动流程
`file:///workspace/apps/hono-api/src/main.ts` → `src/app.ts` → `src/app.module.ts`

1. `main.ts` 用 `NestFactory.create(AppModule, new ExpressAdapter())` 启动 NestJS，再用 `mountHonoToExpress(app, honoApp, env)` 把 Hono 挂到 Express。
2. `app.module.ts` 经 `createNodeWorkerEnv()`（`file:///workspace/apps/hono-api/src/platform/node/node-env.ts`）装配运行时环境，暴露 Prisma `DB`、`EXECUTION_DO`（`NodeDurableObjectNamespace`）、`WORKFLOW_NODE_QUEUE`，以及约 70 个 env 绑定（Redis、R2/RustFS、厂商 API key、agents bridge、PPT Master、dev bypass 等）。
3. `app.ts` 构建 Hono app，挂中间件（auth/error/requestTrace/httpDebugLog），挂载公开/私有 OpenAPI 路由，注册所有模块路由，暴露 `/openapi.json`、`/docs.md`、`/`（渲染文档）。

### 关键引导文件
- `file:///workspace/apps/hono-api/src/main.ts` — 入口。
- `file:///workspace/apps/hono-api/src/app.ts` — 构建 Hono app，挂中间件与路由。
- `file:///workspace/apps/hono-api/src/app.module.ts` — NestJS `AppModule`，装配 `createNodeWorkerEnv()` 与路由注册。
- `file:///workspace/apps/hono-api/src/config.ts` — 运行时配置（端口、env 派生开关）。
- `file:///workspace/apps/hono-api/src/types.ts` — `AppContext`、`AppEnv`、`Bindings` 类型。
- `file:///workspace/apps/hono-api/src/jwt.ts` — 基于 WebCrypto `crypto.subtle` 的 HS256 JWT；验证并签发 `jh_token`（登录）与 `tc_sk_...`（API key）bearer token。
- `file:///workspace/apps/hono-api/src/trace.ts` — `appendTraceEvent` 辅助。
- `file:///workspace/apps/hono-api/src/httpDebugLog.ts` — `fetchWithHttpDebugLog` 包装（`DEBUG_HTTP_LOG` 开启时抓取请求/响应体，尊重 `DEBUG_HTTP_LOG_BODY_LIMIT`）。

### 平台适配（`src/platform/node/`）
- `prisma.ts` — `getPrismaClient()` 惰性单例。
- `node-env.ts` — `createNodeWorkerEnv()` 构建 env 绑定，跑 `initPostgresSchema()` 应用 `schema.sql`，实例化 `ExecutionDO`，用 `setTimeout`（dev 友好的进程内队列）调度 workflow node job。`normalizeSqliteSchemaForPostgres` + `validateSafeSchemaStatements` 保证只允许 `CREATE TABLE/INDEX IF NOT EXISTS` 与 `ALTER TABLE ADD COLUMN`；禁 DROP/TRUNCATE/DELETE。
- `node-durable.ts` — `NodeDurableObjectNamespace` 在 Node 中模拟 Cloudflare Durable Object（被 execution 模块用）。
- `hono-express-adapter.ts` — `mountHonoToExpress(nestApp, honoApp, env)` 把 Hono 路由挂到 NestJS Express adapter，传播请求上下文与 `Bindings`。
- `shared-schema-loader.ts` — `loadGenerationContractModule`/`loadImagePromptSpecModule`/`loadImageViewControlsModule`/`loadWebHeroEvidenceContractModule`，用相对路径 `require()` 加载 4 个 schema 包并在本地重声明模块形状。
- `agents-bridge-autostart.ts` — agents bridge 自启动逻辑。

## 6.2 中间件（`src/middleware/`）
- `auth.ts` — 主鉴权。校验 `Authorization: Bearer <token>`（登录 JWT）和/或 `X-API-Key: tc_sk_...`。填充 `c.set("auth", {userId, role, vendor})`。合并"谁付费"（JWT user）与"渠道密钥"（`tc_sk_*`）。
- `devPublicBypass.ts` — 可选 dev 快捷：`JARVISHUB_DEV_PUBLIC_BYPASS=1` 且 secret 匹配时注入合成 auth，本地免真凭证调用公共 API。
- `error.ts` — `AppError` 类（status+code+details）+ 全局错误处理器，渲染 `{success, error, code, details}` JSON，把 Zod `ZodError` 渲染为 400。
- `httpDebugLogger.ts` — 抓取请求/响应体，经 `SENSITIVE_JSON_KEYS` 脱敏 API key。
- `requestTrace.ts` — 分配 `requestId`、盖开始时间、记录完成延迟。

### 鉴权模型（双重身份）
- **Login JWT**（`jh_token`）：携带 `sub`(userId)/`role`/`vendor`。用于画布内/web 客户端调用。
- **API Key**（`tc_sk_...`）：外部集成渠道密钥，解析为 API key 行；除非也带 JWT（此时"使用者付费"），否则按 key owner 计费。
- `file:///workspace/apps/hono-api/src/modules/auth/open-workspace-data-scope.ts` — `assertOpenWorkspaceDataScope({userId, resource, operation})` 被**每个 repo 函数**调用，强制 open-workspace 不变量（单租户、无 per-user 隔离列，但每次调用必须声明 scope）。

## 6.3 模块架构（16 个模块）

每个模块在 `file:///workspace/apps/hono-api/src/modules/<name>/`。路由是 Hono 子路由器，挂到 `authed`（私有）或 `publicApiRouter`。每个 repo 函数调 `assertOpenWorkspaceDataScope`。

### 6.3.1 `agents/` — agents-cli sidecar 桥
协调进程外的 `agents-cli` HTTP sidecar（`AGENTS_BRIDGE_BASE_URL`、`AGENTS_BRIDGE_TOKEN`）。用超时（5s–7,200s）与 autostart 支持包装长时运行 agent turn。路由前缀 `/agents`。被 `task.agents-bridge.ts`（画布内 agents）与 `public-agents-chat` 共用。

### 6.3.2 `ai/` — LLM 路由 + 工具 schema
对 AI SDK 与 `tool-schemas.ts`（`buildCanvasCapabilityManifest`）的薄封装。路由前缀 `/ai`。经 `model-config` 解析凭证。

### 6.3.3 `apiKey/` — API key 管理 + canvas plan 协议
- `canvasPlanProtocol.ts` — `CANVAS_PLAN_TAG_NAME`、`canvasPlanSchema`、`ChatCanvasPlan`，被 agents 桥用来把自然语言计划翻译为画布补丁。
- `public-chat-session.repo.ts`、`public-chat-session.constants.ts`、`public-chat-ui-snapshot.ts`、`public-agents-chat-response.ts`、`public-chat-asset-input.ts` — 公共 chat 会话相关。

### 6.3.4 `asset/` — 资产托管 + RustFS/R2 客户端
- `rustfs.client.ts` — `createRustfsClient(env)`、`resolveRustfsConfig(env)`（优先 RustFS，回退 R2）。
- `asset.hosting.ts` — `isHostedAssetUrl(c, url)`。
- `asset.publicBase.ts` — `resolvePublicAssetBaseUrl(env)`。
- `asset.repo.ts`、`asset.routes.ts`、`asset.schemas.ts`、`asset-export.ts`、`asset-zip.ts`、`project-data-root.ts`、`sync-canvas-assets.ts`。

### 6.3.5 `auth/` — open-workspace 守卫
- `open-workspace-data-scope.ts` — `assertOpenWorkspaceDataScope`。
- `local-admin.ts`、`auth.runtime.routes.ts`。

### 6.3.6 `draft/` — 草稿持久化
轻量键值草稿存储，按 user+project 索引。路由前缀 `/drafts`。

### 6.3.7 `dreamina/` — Dreamina CLI 集成
- `dreamina.service.ts` — `fetchDreaminaTaskResult(c, userId, {taskId, taskKind, projectId, accountId})` 轮询 Dreamina CLI 管理的 task 状态；经 `task.polling.ts` 集成。

### 6.3.8 `execution/` — 工作流执行运行时
- `execution.do.ts` — `ExecutionDO` 类，模拟 Cloudflare Durable Object，持有 per-flow 执行状态机。
- `execution.queue.ts` — `handleWorkflowNodeJob(env, body)`，由 `WORKFLOW_NODE_QUEUE.send` 触发。
- `execution.repo.ts`、`execution.routes.ts`、`execution.schemas.ts`。
- 路由前缀 `/executions`。后端表：`workflow_executions`、`workflow_node_runs`、`workflow_execution_events`。

### 6.3.9 `flow/` — 画布状态图（核心大模块，16 文件）
画布是节点（text/image/imageEdit/video/imageFission/mosaic/composeVideo/audio/subtitle/webHero/pptDeck/group）+ 边的有向图。

- `flow.repo.ts` — CRUD 原语。
  - `FlowRow`、`FlowVersionRow`、`FlowVersionReason`（7 值：`manual_save/agent_turn/agent_explicit/rollback/execution/internal_cleanup/legacy`）、`FlowVersionAudience`（`user`|`agent`）。
  - `mapFlowRowToDto`、`listFlowsByOwner`、`listFlowsByProject`、`getFlowForOwner`、`getFlowByIdUnsafe`。
  - `createFlow`、`updateFlow`、**`updateFlowIfUpdatedAtMatches`** — 经 `updateMany WHERE updated_at = baseUpdatedAt` 的乐观 CAS（**整个画布的核心并发原语**）。
  - `createFlowVersion`、`listFlowVersions`（按 audience 过滤）、`getFlowVersion`。
- `flow.schemas.ts` — Zod：`FlowSchema`、`UpsertFlowSchema`（`baseUpdatedAt`、`scopeType`、`allowEmptyGraphOverwrite`）、`FlowVersionReasonSchema`、`FlowVersionSchema`。
- `flow.canvas-events.ts` — Redis pub/sub。`CanvasMutationEvent {flowId, updatedAt, source, nodeIds?, sessionId?}`，`buildCanvasChannel(flowId)` → `canvas:flow:{flowId}:mutation`，`publishCanvasMutation(redisUrl, event)`（单例发布者，惰性连接，错误吞掉）。
- `flow.production-metadata.ts` — `PUBLIC_FLOW_PRODUCTION_LAYER_VALUES`、`PUBLIC_FLOW_CREATION_STAGE_VALUES`、`PUBLIC_FLOW_APPROVAL_STATUS_VALUES` 枚举。
- `flow.anchor-bindings.ts`、`flow.node-protocol.ts`、`flow.optimistic-write.ts`、`flow.reference-autowire.ts`。
- `flow.public.routes.ts` — `registerPublicFlowRoutes(publicApiRouter)`：`GET /flows/{id}`、`POST /flows/{id}/patch`（乐观画布写 `optimisticCanvasWrite` + `versionLabel:"flow-patch"`）、`GET /projects/{projectId}/flows`（dev-only）。调 `narrowWebHeroPolicyGraph`、`assertWebHeroFinalCodeMutationSource`、`assertCanonicalWebHeroStyleReferencePatch`。
- `flow.public.schemas.ts` — Zod。`PublicFlowGraphSchema`、`PublicFlowPatchRequestSchema`（预处理单/复数字段归一化）、`PublicFlowTaskNodeKindSchema`（11 kind）、`PublicFlowPatchNodeDataMergeStrategySchema`（`skip-equal/overwrite/fail`）、`PublicFlowWebHeroRewindPhaseSchema`、`PublicFlowCreateNodeSchema`（task|group union）、`PublicFlowPatchResponseSchema`（stats + idMap）。
- `flow.public.service.ts` — **代码库最复杂文件**（约 2470 行）。画布图补丁引擎。
  - `applyPublicFlowGraphPatch` — 主入口：处理 `deleteNodeIds`、`deleteEdgeIds`、`createNodes`、`createEdges`、`patchNodeData`、`appendNodeArrays`。
  - `migrateFlowLayoutOnRead` — 布局迁移到 `CURRENT_LAYOUT_VERSION=2`（autoAssignParentByContainment、correctTopologyDirection、settleTopLevelLayoutAfterGeometryChange）。
  - `mergePublicFlowNodeData` — 语义合并（WebHero 契约合并、PPT Master 契约合并、WebHero evidence rewind 检测）。
  - `invalidateCommittedWebHeroCodeIfInputsChanged` — 检测上游 evidence 漂移；未授权则抛 `webhero_evidence_rewind_required`。
  - `resetWebHeroCodeFromPhase` — 按 rewind 阶段清下游字段。
  - 布局引擎：`fallbackNodeSize`（经 `estimateTextNodeSize` 内容感知）、`compactSingleGroup`、`resolveTopLevelCollisions`、**`correctTopologyDirection`**（用 `tarjanStronglyConnectedComponents` 处理环）、`autoAssignParentByContainment`、`assignIncrementalPositions`（来自 `packages/canvas-layout`）。
  - `resolveCanvasCreationOrigin` — 从 run context 构建 `CanvasHarnessOrigin`（conversationTurnId、agentRunId、toolCallId）。
  - `autoWireReferenceEdges` — 节点创建后自动连边。
- `flow.webhero-code-policy.ts` — `WebHeroFinalCodeMutationSource`（`generic`|`webhero_transition`|`webhero_code_commit`）。`assertWebHeroFinalCodeMutationSource`：section draft 需 `webhero_transition` 溯源；最终代码（webHeroHtml/Css/DocumentHtml）只能由 `webhero_code_commit` 写；`webhero_code_commit` 需 `allowOverwrite=true`、恰好一个 patchNodeData、规范字段、session id、committed-at。
- `flow.webhero-evidence-phases.ts` — `WEBHERO_CODE_INPUT_PHASES`（4 阶段及关联字段）、`hasMeaningfulWebHeroEvidence(value)`。
- `flow.webhero-style-reference.ts` — 规范 style reference 校验。`readCanonicalWebHeroStyleReference`、`readSelectedWebHeroStyleReference`、`assertCanonicalWebHeroStyleReferencePatch`（拒本地/私有 host、强制 `selectedStyleReference` + `sharedStyleBible` 原子写）。
- `flow.service.ts` — `upsertUserFlow`（校验项目所有权、`attachFlowScopeMeta`、`baseUpdatedAt` CAS、禁空图覆盖、`syncCanvasNodesToAssets` fire-and-forget）、`deleteUserFlow`、`listUserFlowVersions`（audience=user）、`rollbackUserFlow`（CAS + version label `restored-from:{versionId.slice(0,8)}`）、`createUserManualFlowVersion`。

#### flow 关键抽象
- **乐观并发**：`updateFlowIfUpdatedAtMatches` 带 retry+jitter。
- **WebHero 分阶段契约**：6 阶段 evidence pipeline（`style_reference_selection → preview_generation → preview_visual_spec → asset_inventory → asset_resolution → section_codegen`）。
- **画布布局引擎**：DAG-aware 增量放置、group 压缩、Tarjan SCC 拓扑修正。
- **参考自动接线**：从 anchor binding 自动创建边。

### 6.3.10 `internal/` — token 鉴权 worker 端点
- `internal.routes.ts` — `internalRouter`（`X-Internal-Token` header 或 Bearer 鉴权 via `INTERNAL_WORKER_TOKEN`）。`POST /prompt-evolution/run` 分析 `vendor_api_call_logs` 算成功率、建 `prompt_evolution_runs` 记录、返回 `ready_for_optimizer` 或 `skip`。

### 6.3.11 `material/` — 物料资产 + 镜头参考
- 路由：`POST /assets`、`GET /assets`（按 projectId+kind）、`POST /assets/:assetId/versions`、`GET /assets/:assetId/versions`、`POST /shot-refs/upsert`、`GET /shot-refs`、`GET /projects/:projectId/impacted-shots`。

### 6.3.12 `memory/` — 长期记忆 + 执行 trace
- 路由：`POST /context`（构建 memory context + 最近对话）、`POST /write`、`POST /search`、`POST /project-chat-artifacts`、`POST /trace`、`POST /list`、`PATCH /entry`、`DELETE /entry`。

### 6.3.13 `model-catalog/` — vendor + model + mapping 注册表
- 路由：`GET /export`、`GET/POST/DELETE /vendors`、`POST/DELETE /vendors/:key/api-key`、`GET/POST/DELETE /models`、`GET/POST/DELETE /mappings`、`POST /import`。
- Service：`exportModelCatalogPackage`、`importModelCatalogPackage`、CRUD vendor/model/mapping。

### 6.3.14 `model-config/` — 默认模型 + 厂商 API key（**无鉴权**，公开）
- 路由：`GET /`、`PUT/DELETE /defaults/:slot`、`GET /export`（需确认才导 API key）、`POST /import`、`PUT /providers/:key`、`PUT/DELETE /providers/:key/api-key`、`PUT/DELETE /providers/:key/models/:modelKey`。
- Service：`getModelConfig`、`resolveAgentLlmCredentials`、`resolveMultimodalLlmCredentials`。

### 6.3.15 `observability/` — API 请求日志
- `request-logs.repo.ts` — `insertApiRequestLog`、`listApiRequestLogs`（分页、路径前缀过滤）。

### 6.3.16 `project/` & `project-admin/` & `workspace/admin.ts`
- `project/` — 路由 `GET /`、`POST /`、`POST /:id/clone`、`DELETE /:id`。Service：`listUserProjects`、`upsertProjectForUser`、`cloneProjectForUser`、`deleteProjectForUser`。
- `project-admin/` — admin 路由 `GET /`、`PATCH /:projectId`、`DELETE /:projectId`。
- `workspace/admin.ts` — `isAdminRequest(c)`（localhost 请求或 `auth.role==='admin'`）。

### snapshot 模块
- `snapshot.routes.ts` — `POST /:id/snapshot/export`（SSE 流；注册 24h TTL 内存下载 token）、`GET /:id/snapshot/download/:token`（流式 .html，RFC 5987 CJK 文件名 Content-Disposition）。`parseNodeMeta` 提取 PPT deck 幻灯片 SVG/图像。
- `snapshot.pipeline.ts` — `runSnapshotPipeline(c, input, onEvent)` 6 步管线：`parse-flow` → `load-conversation` → `collect-assets`（`collectAssetRefsFromGraph`、`deduplicateAssetRefs`）→ `materialize-asset`（`materializeAssetsConcurrent`）→ `rewrite-canvas-html`（`rewriteAssetUrls`、`buildUrlRewriteMap`、`dedupeNestedSvgImages`、`applyUrlRewriteToNodeMeta`）→ `build-html`（`buildSnapshotHtml`）。`assetRefToken(assetId)` → `data:asset/x-jh;id={assetId}` 占位符。`buildAssetRegistry` 是内容寻址的。

## 6.4 `task/` 模块（核心大模块，约 50 文件）
vendor-task 执行引擎 + agents 工具桥。

### 6.4.1 路由与顶层 service
- `task.routes.ts` — `taskRouter`（authMiddleware）。`POST /`（派发到 `enqueueStoredTaskForVendor` 处理 Gemini/Dreamina 异步，或 `runGenericTaskForVendor`；用 `maybeWrapSyncImageResultAsStoredTask` 包装；经 `upsertTaskResult` 持久化）、`GET /stream`（SSE、15s 心跳、250ms 轮询、`addTaskProgressSubscriber`）、`GET /pending`、`GET /logs`（admin-only 跨用户 → 501）、`POST /result`（`fetchTaskResultForPolling` mode=internal）、vendor 特定 `POST /veo/result`、`/apimart/result`、`/grsai/result`、`/gemini/result`。
- `task.service.ts` — vendor task 执行，支持 APIMart、Seedance Ark、Gemini、Yunwu/Kling、Dreamina、Tuzi、Rightcode、AsyncData、Veo。函数：`fetchApimartTaskResult`、`fetchAsyncDataTaskResult`、`fetchGrsaiDrawTaskResult`、`fetchMappedTaskResultForVendor`、`fetchRightcodeImageTaskResult`、`fetchSeedanceArkTaskResult`、`fetchTuziTaskResult`、`enqueueStoredTaskForVendor`、`runGenericTaskForVendor`。`assertPublicVendorReferenceUrls`（禁私有/本地 IP）、`summarizeInlineImagePayload`（日志脱敏 base64）。

### 6.4.2 schema、轮询、进度
- `task.schemas.ts` — `TaskKindSchema`（7：chat/prompt_refine/text_to_image/image_to_prompt/image_to_video/text_to_video/image_edit）、`TaskStatusSchema`（queued/running/succeeded/failed）、`TaskAssetSchema`、`TaskResultSchema`、`TaskRequestSchema`、`TaskProgressSnapshotSchema`、`RunTaskByVendorSchema`/`RunTaskByProfileSchema`、`VendorCallLogSchema`。
- `task.polling.ts` — `fetchTaskResultForPolling`。快路径：stored terminal result 复用（`isStoredTerminalResultReusable` 检查 hosted-asset URL）。vendor 推断：`vendor=auto` 时按 kind（image|video）查 `vendor_task_refs`。按 vendor 派发，最终结果经 `upsertTaskResult` 回写。
- `task.progress.ts` — 进程内订阅注册表。`addTaskProgressSubscriber`、`emitTaskProgress`、`getPendingTaskSnapshots`。
- `task.agents-bridge.ts`（约 224KB，最大文件）— 为公共 chat 编排 agents-cli sidecar。`resolveActiveCanvasModelsSnapshot`、`buildPublicChatExecutionPlanningDirective`、检测 PPT 意图、合并 memory context。`PUBLIC_AGENTS_LOCAL_ALLOWED_TOOLS`（TodoWrite/Skill/ask_user/task_*/Agent/canvas_*/memory_*）、`PUBLIC_AGENTS_ROOT_DENIED_TOOLS`。转发 SSE 事件：content/media_result/thinking/tool/todo_list/thread/turn/item。

### 6.4.3 厂商工具
- `task.vendor.ts` — `normalizeDispatchVendor`（处理 `comfly:veo` 复合、`google`→`gemini` 别名）、`shouldUseGrsaiDrawPollingForImageTask`。
- `task.vendor-utils.ts` — `normalizeBaseUrl`、`normalizeVendorKey`（google→gemini）、`extractChannelVendor`（grsai/comfly/apimart/yunwu）、`isGrsaiBaseUrl`/`isApimartBaseUrl`/`isYunwuBaseUrl`、`expandProxyVendorKeys`。
- `task.vendor-config-utils.ts` — `defaultBaseUrlForVendor`、`normalizeGeminiBaseUrl`（重写 legacy `generativelanguage.googleapis.com` 到配置网关）。
- `task.vendor-call-utils.ts` — `recordVendorCallStarted`/`recordVendorCallFinal`/`recordVendorCallPayloads`/`recordVendorCallFromTaskResult`/`recordVendorCallsForTaskResult` — 写 `vendor_api_call_logs`。
- `task.mappings.ts` — 模型目录 mapping 解析。`RuntimeModelCatalogMapping`（requestMapping/responseMapping 模板）。
- `task.yunwu-video.ts` — Yunwu/Kling 辅助。`YUNWU_KLING_OMNI_MODELS`、`isYunwuKlingOmniModel`、`inferYunwuAspectRatio`、`normalizeYunwuKlingDurationSeconds`、`buildYunwuKlingImageList`、`extractYunwuKlingTaskStatus`、`extractYunwuKlingVideoUrl`。
- `apimart-video-request.ts` — `buildApimartVideoImageWithRoles`（从多别名字段收集，最多 14 URL）、`buildApimartVideoGenerationRequestBody`。
- `video-gateway-request.ts` — `VIDEO_GATEWAY_VENDOR_KEY`、`normalizeVideoGatewayBaseUrl`（确保 `/api/v3`）、`buildVideoGatewayReferenceImages`、`findUnsupportedVideoGatewayVideoFields`（拒 seed/return_last_frame/watermark）、`buildVideoGatewayVideoGenerationRequestBody`、`normalizeVideoGatewayTaskStatus`、`extractVideoGatewayVideoUrl`。

### 6.4.4 资产/图像工具
- `task.http-utils.ts` — `resolveRequiredVendorHttpContext`、`fetchJsonWithDebug`（用 `fetchWithHttpDebugLog`，暴露厂商特定 502 错误）、`extractUpstreamErrorMessage`。
- `task.image-fit.ts` — `parseSizeToDimensions`、`computeContainPadPlacement`、`renderImageContainPad`（用 `@napi-rs/canvas` 把图像 letterbox 到目标盒，可配背景）。
- `task.mime.ts` — `normalizeMimeType`、`isSupportedImageMimeType`（jpeg/png/webp）、`canContainPadMimeType`。
- `task.inline-asset-utils.ts` — `decodeBase64ToBytes`、`buildInlineAssetKey`、`uploadInlineAssetBytesToRustfs`、`uploadInlineImageToRustfs`。
- `task.reference-image-data-uri.ts` — `inlineReferenceImagesAsDataUris`。模块级 LRU 缓存（64 条、10min TTL、single-flight）。硬限：8MB/图、24MB 总、45s 超时、3 次尝试。
- `generated-image-postprocess.ts` — 绿幕 → alpha PNG 管线。`keyGreenScreenToAlphaPng`（HSV chroma keying）、`prepareGeneratedImageAssetForCanvas`（上传透明 PNG 到对象存储）。
- `webpage-asset-transparency.ts` — `parsePngAlpha`、`webPageAssetRequiresTransparency`（token 检测：transparent png/alpha/cutout/...）、`validateWebPageAssetTransparency`（不透明则抛 `webpage_asset_transparency_required` 422）、`probePngAlpha`（HTTP Range 请求）。
- `audio-signal.ts` — `detectSilentSignal`（中英文静音检测正则）。
- `model-defaults.ts` — `parseModelDefaults`（读 `meta.defaults.generateAudio`）。
- `chat-prompt.types.ts` — `ChatPromptSkill`、`PersonaContextFile`、`PublicChatReferenceImageSlot`、`PublicChatPromptContext`。

### 6.4.5 stored-task 工具
- `task.stored-task-utils.ts` — `resolveStoredTaskId`、`buildStoredQueuedTaskResult`/`buildStoredRunningTaskResult`/`buildStoredFailedTaskResult`、`persistStoredTaskResult`、`upsertStoredTaskRefSafely`、`upsertVendorTaskRefWithWarn`、`resolveImageVendorApiKeyMissingMessage`。
- `task.task-store-wrap.ts` — `maybeWrapSyncImageResultAsStoredTask`（把 `dmxapi` 同步图像成功转 stored task）。

### 6.4.6 Repos
- `task-result.repo.ts` — `TaskResultRow`、`ensureTaskResultsSchema`、`upsertTaskResult`（保留已有 `completed_at`）、`getTaskResultByTaskId`。
- `task-status.repo.ts` — `TaskStatusRow`、`upsertTaskStatus`（复合键 `task_id_provider`）。
- `vendor-call-logs.repo.ts` — `sanitizeValueForLog`（深度 7、60 键、40 数组项、1800 字符串字符；脱敏 data URL 与 base64；1MB JSON 截断）、CRUD。
- `vendor-task-refs.repo.ts` — `VendorTaskRefKind`（video/character/image）、`upsertVendorTaskRef`、`getVendorTaskRefByTaskId`/`getVendorTaskRefByPid`。

### 6.4.7 公共 chat
- `public-agents-chat.ts` — SSE 流。`matchAskUserOptionCardSelection`（处理中文"已选择视觉风格参考"模式）、`mergeAskUserOptionCardSelectionIntoRequest`、`FORWARDED_STREAM_EVENTS`。常量：`STREAM_POLL_INTERVAL_MS=350`、`STREAM_REPLAY_BATCH_SIZE=100`、`MEDIA_RESULT_STREAM_GRACE_MS=90min`。
- `public-chat-delivery-verifier.ts` — 校验 agent 实际交付了承诺的产物。`buildPublicChatExpectedDeliverySummary`（从语义摘要或选定 video context 推断契约）、`verifyPublicChatDelivery`（WebHero 检查：`webhero_final_code_skipped_preview_vision`/`webhero_section_count_below_preview_references`/`webhero_referenced_section_missing`；canvas 持久化检查；按 kind 满足度检查）。
- `public-chat-execution-planning.ts` — `buildPublicChatExecutionPlanningDirective` 返回 5 步清单（WebHero-intent 公共 chat with canvas scope 时）：style_reference_selection → preview_generation → asset_inventory → asset_resolution → final_code。

### 6.4.8 agents 工具桥（`agents-tool-bridge.*` 约 25 文件）
- `agents-tool-bridge.routes.ts`（约 2259 行）— 注册 `POST /agents/tools/execute` 到公开 API router。`AgentsToolExecuteRequestSchema`（toolName/providerKind/args/context{projectId,flowId,nodeId}/run{runId,toolCallId,idempotencyKey,publicChatRunId,sessionKey,agentId,harness}）。经 `buildSemanticFlowPatch` 派发工具、经 `prepareToolInvocation` 幂等（context-hash 去重 against `agent_tool_invocations`）、`buildDefaultWebPageWorkflowContract`（6 步契约带每阶段验收标准）。WebHero commit 流：`beginWebHeroCodeCommitCommand` → `materializeWebHeroAssetReferences` → `replaceWebHeroCodeStageContent` → `commitWebHeroFlowAndStageSession`（原子事务）。
- `agents-tool-bridge.webhero-stage-session.repo.ts` — `commitWebHeroFlowAndStageSession`（单个 `$transaction`：标记 session committed + 经 `updateMany WHERE updated_at = baseUpdatedAt` 更新 flow + 插 `flow_versions` 行 — stage session 与 flow 的原子乐观写）。
- `agents-tool-bridge.webhero-code-stage.ts` — `computeWebHeroCodeInputDigest`、`readWebHeroCodeReadinessSnapshot`（校验 `sha256:...` digest + 1-20 unique preview node IDs）、`assertWebHeroCodeReadinessSnapshotMatches`（漂移则 409）、`buildWebHeroDocumentHtml`、`stageWebHeroCodeChunkCommand`（校验 index<total<200、≤8000 字符/块、拒块冲突）、`beginWebHeroCodeCommitCommand`、`completeWebHeroCodeCommitCommand`、`assertWebHeroCommittedNodeData`（验证持久化 node data 精确匹配 staged session）。
- `agents-tool-bridge.webhero-gate.ts`（约 2406 行）— **WebHero 策略门**。`computeWebHeroCodeInputDigest`（SHA-256 over canonical JSON of style refs/approved previews/visual specs/asset requirements/resolved assets/decisions/brief/font plan/checklist/section drafts/shared style bible）。`WEBHERO_GOAL_STEPS`（8 步：...→ section_codegen → merge_codegen → completed）。`buildDefaultWebHeroGoalContract`（6 硬规则）。`assertWebHeroReadyForFinalCode`、`assertWebHeroFinalCodePayloadUsable`（拒空 `<main></main>`-only 文档）、`assertWebHeroFinalCodeReferencesAllowed`（禁 preview 截图作最终资产、要求 resolved asset URL、要求 `data-preview-node-id` 绑定）、`checkWebHeroReadiness`（5 步 readiness report with `codeInputDigest`）。策略分层：`assertWebHeroCreationDoesNotWriteFinalCode` → `assertWebHeroWorkflowStepPatchAllowed` → `assertWebHeroCompletionPatchAllowed` → `assertWebHeroFinalCodeMutationSource`。
- `agents-tool-bridge.ppt-master-runtime.ts`（984 行）— PPT Master 运行时。`resolvePptMasterWorkspaceBaseDir`、`assertPptMasterProjectOwnedByScope`（lexical + realpath 检查，禁 symlink 逃逸）、`resolvePptMasterRuntime`、`assertPptMasterPythonSupported`（≥3.10）、`runPptMasterCommand`（SIGTERM→SIGKILL 升级）、`serializePptMasterProjectOperation`（per-project 队列防并发文件变更）、`initPptMasterProject`、`validatePptMasterSvgMarkup`（禁 `<script>`/`foreignObject`/`iframe`/`on*` 属性/`javascript:`/`vbscript:`/`data:text/html`/`expression(`/`@import`；要求合法 XML with SVG namespace）、`writePptMasterSlideSvg`（内容寻址文件名 `NN_slide_<sha256>.svg` 经临时文件 + hard link）、`exportPptMasterProject`。
- 其他 bridge 文件：`ppt-master-node-create.ts`、`ppt-master-project-init.ts`、`ppt-master-write-slide-svg.ts`、`ppt-master-export-to-pptx.ts`、`ppt-master-asset-routes.ts`、`ppt-master-gate.ts`、`ppt-master-image-prep.ts`、`ppt-master-step-gate.ts`、`ppt-master-prompt.ts`、`webhero-asset-references.ts`、`webhero-evidence-contract.ts`、`webhero-workflow-contract.ts`、`create-text-node.ts`、`concat-video-to-canvas.ts`、`evaluate-node-read.ts`、`flow-checkpoint.ts`、`flow-inspect.ts`、`generate-image-to-canvas.ts`、`generate-video-to-canvas.ts`、`generation-context.ts`、`image-result.ts`、`media-reference-resolver.ts`、`resolve-model.ts`、`sanitize-args.ts`、`update-node-data.ts`、`video-result.ts`、`wait-image-result.ts`、`wait-video-result.ts`、`web-asset-search.ts`、`web-style-reference-search.ts`、`agent-media-schemas.ts`、`direct-media-schemas.ts`。

### 6.4.9 canvas tools（`canvas-tools/`）
- `catalog.ts` — 所有 canvas 工具参数的 Zod schema。`UpdateNodeDataValueSchema`（拒错位 WebHero workflow 字段）。工具 arg schema：CreateTextNode、CreateWebHeroNode、CreatePptNode、WebAssetSearch、WebStyleReferenceSearch、CheckpointCreate/Restore/List、EvaluateNodeReadMedia、WaitForResult。`buildCanvasAgentRemoteTools({publicAgentsRequest, canvasProjectId, canvasFlowId})`。
- `types.ts` — `CanvasToolScope`、`CanvasToolEffects`（`{readOnly, mutatesCanvas?, generatesMedia?, mediaKind?, destructive?, longRunning?, costBearing?}`）、`CanvasToolPermission`（`{defaultMode: allow|ask|deny, requiresUserIntent?}`）、`CanvasToolExposure`（agent|internal）、`CanvasToolHandler`（40+ handler 名）、`CanvasToolSpec`、`CanvasRemoteToolDefinition`、`ToolResultEffects`（created/updated/deleted node/edge ID、created asset URL、pending task ID、`wroteCanvas`）、`ToolResultEnvelope`。
- `scope.ts` — `assertFlowProjectScope`（flow 不属于请求 project 则抛 `flow_project_scope_mismatch` 403）。
- `effects.ts` — `deriveFlowGraphEffects({before, after})` diff 节点/边集合为 created/updated/deleted 数组、设 `wroteCanvas: true`。`mergeToolResultEffects`、`assertNonEmptyCanvasDelete`。
- `schema.ts` — `buildCanvasJsonSchemaFromZod`（zod → JSON Schema 7）、`defineCanvasTool`、`defineCanvasTools`。
- `idempotency.ts` — `requiresToolInvocationIdempotency(effects)`（mutatesCanvas || costBearing || longRunning 为真）。`buildToolInvocationContextHash`（SHA-256）。`decideToolInvocation` — 返回 `execute` 或 `cached`（或抛 `idempotency_key_conflict` / `tool_idempotency_in_progress` / 前次错误）。

### 6.4.10 PPT Master 集成文档
- `file:///workspace/apps/hono-api/src/modules/task/PPT_MASTER_INTEGRATION.md`（182 行）— 关键概念：`pptMasterWorkspaceId`（不可变服务端 UUID）、ownership tuple `(projectId, flowId, nodeId, pptMasterWorkspaceId)`、工具 `canvas_create_ppt_node`/`canvas_ppt_master_project_init`/`canvas_ppt_master_write_slide_svg`/`canvas_ppt_master_export_to_pptx`、SVG `{{PPT_SLIDE_IMAGE}}` 占位符、env、文件布局。

## 6.5 OpenAPI 与 Utils
- `src/openapi/demoTasks.openapi.ts` — demo task CRUD OpenAPI 路由（中文文档）。
- `src/openapi/docs.zh.ts` — `API_DOCS_ZH_MD` 中文 markdown API 文档，服务在 `/` 与 `/docs.md`。文档公共 API（`/public/draw`、`/public/vision`、`/public/video`）、鉴权模型（JWT vs API Key）、`vendor=auto` 级联、`extras.modelAlias`（推荐）vs `extras.modelKey`（legacy）。
- `src/utils/brandedEnv.ts` — `readBrandedEnv(env, suffix)` 读 `JARVISHUB_{suffix}` env、`readBrandedEnvBool`、`warnIfLegacyBrandedEnvKeysPresent`（警告旧 `TAPCANVAS_*` 前缀）。
- `src/utils/sse.ts` — `createSseEventParser()` 流式 SSE 解析器。
- `src/polyfills/domparser.ts` — `installDomParserIfNeeded()`（Node 上用 `@xmldom/xmldom` polyfill `globalThis.DOMParser`）。
- `src/db/db.ts` — SQLite→Postgres SQL 翻译层。`toPgSql(rawSql)` 替换链：`json_extract(col,'$.path')` → `col::jsonb ->> 'path'`、`datetime('now','X days')` → `NOW() + INTERVAL 'X days'`、`INSERT OR IGNORE` → `INSERT ... ON CONFLICT DO NOTHING`、`IFNULL` → `COALESCE`、`?` 占位符 → `$N`。`queryAll`/`queryOne`/`execute`/`executeWithChanges` 包 Prisma `$queryRawUnsafe`/`$executeRawUnsafe`。特殊处理 `sqlite_master`（→ `information_schema.tables`）与 `PRAGMA table_info`（→ `information_schema.columns`）。
- `src/db/open-schema-reset.ts` — `OPEN_SCHEMA_RESET_CONFIRMATION`、`OPEN_SCHEMA_APP_TABLES`（45 表名）、`buildDropAppTablesSql`（按依赖逆序 DROP TABLE CASCADE）。

### scripts/（分类）
- 备份：`backup-postgres.mjs`
- 引导：`bootstrap-postgres-schema.mjs`、`prompt-evolution-worker.mjs`
- 构建：`build.mjs`
- 清理：`cleanup-legacy-visual-data.mjs`、`strip-legacy-web-asset-board.mjs`、`open-schema-reset.mjs`
- 配置：`configure-gateway-gpt55.mjs`、`configure-tuzi-gpt-image2.mjs`
- 导入：`import-ai-character-library.mjs`、`inspire-image-search.mjs`
- 迁移：`migrate-sqlite-to-postgres.mjs`、`seed-postgres-patches.mjs`
- 种子：`seed-agent-llm-from-legacy-config.mjs`

`seed-postgres-patches.mjs` — 补丁加载器。`resolvePatchDir` 搜索候选路径（`sql/patch`、`../sql/patch` 等）。`isUnsafeStatement` 禁 DROP/TRUNCATE/DELETE FROM/非 ADD COLUMN 的 ALTER。`isIgnorablePatchError` 容忍 Postgres 42P01/42703/42P07/42710。

## 6.6 数据库

### Schema 源
- `file:///workspace/apps/hono-api/schema.sql` — SQLite 风格 schema（单实例，无 login/tenant/billing 表），运行时经 `node-env.ts` 归一化为 Postgres。

#### 前 100 行主要表
- `tasks`（demo）、`projects`、`flows`（+ `idx_flows_project_id`）、`flow_versions`（+ 索引；`ALTER TABLE ADD COLUMN IF NOT EXISTS reason/label`）。
- `workflow_executions`（+ 4 索引）、`workflow_node_runs`（+ unique `(execution_id, node_id)`）、`workflow_execution_events`（+ unique `(execution_id, seq)`）。

#### 其他主要表
- `model_catalog_vendors`、`model_catalog_vendor_api_keys`、`model_catalog_models`、`model_catalog_default_models`、`model_catalog_mappings`。
- `prompt_samples`、`llm_node_presets`、`agent_skills`、`agent_presets`、`agent_pipeline_runs`。
- `assets`、`chapters`、`storyboard_assets`、`storyboard_asset_views`、`storyboard_shots`、`storyboard_render_jobs`、`storyboard_timeline_tracks`、`storyboard_diagnostic_logs`。
- `material_assets`、`material_asset_versions`。
- `task_results`、`task_statuses`、`vendor_api_call_logs`、`vendor_task_refs`、`agent_tool_invocations`、`webhero_code_stage_sessions`。
- `api_request_logs`、`prompt_evolution_runs`。

### 运行时 schema bootstrap
- `node-env.ts` — `readSchemaSql()` 搜索 `schema.sql`。`normalizeSqliteSchemaForPostgres`（`INTEGER PRIMARY KEY AUTOINCREMENT` → `BIGSERIAL PRIMARY KEY`、剥 `PRAGMA`）。`validateSafeSchemaStatements` 拒非 `CREATE TABLE/INDEX IF NOT EXISTS` 或 `ALTER TABLE ADD COLUMN`。`initPostgresSchema` 经 `prisma.$executeRawUnsafe` 应用每条。`createRuntimePrismaClient` 强制 `DATABASE_URL`（SQLite runtime 已移除）。

### SQL 补丁迁移
- 仓库根 `sql/patch/` 目录（按日期命名，如 `20260411_seed_model_catalog_without_api_keys.sql`）。
- 安全规则：只允许 `INSERT`/`UPDATE`/`CREATE TABLE IF NOT EXISTS`/`CREATE INDEX IF NOT EXISTS`/`ALTER TABLE ADD COLUMN`；禁 `DROP`/`TRUNCATE`/`DELETE FROM`/非 ADD COLUMN 的 `ALTER TABLE`/`CREATE SCHEMA|DATABASE`。

### Prisma schema
- `file:///workspace/apps/hono-api/prisma/schema.prisma` — 定义 typed Prisma 模型（`task_results`、`task_statuses`、`vendor_api_call_logs`、`vendor_task_refs`、`agent_tool_invocations`、`webhero_code_stage_sessions`、`flows`、`flow_versions`、`workflow_executions`、`workflow_node_runs`、`workflow_execution_events`、`model_catalog_*`、`material_*`、`projects`、`assets`、`storyboard_*`、`chapters`、`api_request_logs`、`prompt_evolution_runs`、`agent_*` 等）。每个 repo 经 `getPrismaClient()` 并在每次读写前调 `assertOpenWorkspaceDataScope`。

## 6.7 跨切面架构要点

1. **并发模型**：每个画布写经 `updateFlowIfUpdatedAtMatches`（CAS on `updated_at`），`webhero_code_stage_sessions` 加第二层乐观 CAS（`version` 列）。`commitWebHeroFlowAndStageSession` 在单个 Prisma `$transaction` 内原子提交两者。
2. **溯源权威**：WebHero 最终代码只能由 `webhero_code_commit` 写，commit 只能在 `assertWebHeroReadyForFinalCode` 通过后成功。`computeWebHeroCodeInputDigest` SHA-256 canonical evidence JSON，检测 staging 与 commit 间漂移。
3. **幂等**：每个 canvas-mutating/cost-bearing/long-running 工具调用经 `agent_tool_invocations` 去重，键 `(principal_key, idempotency_key)`，带 context-hash 守卫（相同 key 不同 args 抛 `idempotency_key_conflict`）。
4. **厂商路由**：`vendor=auto` 级联 enabled vendor（可能按近期成功率排序）；`extras.modelAlias`（推荐）解耦 caller 与厂商特定 `modelKey`；`direct:` 前缀禁代理；复合键如 `comfly:veo` 携带代理 hint。
5. **存储策略**：生成图像后处理（绿幕→alpha PNG、contain-pad 归一化宽高比）并重托管到 RustFS/R2，使轮询结果在上游 URL 过期后仍有效。
6. **PPT Master 沙箱**：每个文件操作经 `serializePptMasterProjectOperation`（per-project 队列）、`assertPptMasterProjectOwnedByScope`（lexical+realpath）、`isPathInsideConfiguredProjectsRoot`、内容寻址文件名 — 运行时拒 symlink、逃逸尝试、含活动内容的 SVG。
7. **交付校验**：`verifyPublicChatDelivery` 强制 agent 实际产出了承诺的产物 — WebHero 要求 preview-vision 调用先于最终代码、section 数 ≥ preview 数、每个引用 section 存在；canvas 持久化要求声明的 nodeId/asset URL 确实在持久化的 flow graph 中。

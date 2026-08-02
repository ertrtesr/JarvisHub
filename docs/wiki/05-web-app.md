# 5. apps/web — 画布前端（Canvas State 层）

`apps/web` 是 JarvisHub 的画布与主 UI，对应三层架构中的 **Canvas State 层**。技术栈：Vite 5 + React 18 + `@xyflow/react` 12（React Flow）+ Zustand 4 + Mantine 7 + Vercel AI SDK + `@ffmpeg/ffmpeg`（视频编辑）+ `three`（3D 图像预览）。

## 5.1 包结构与构建

- `file:///workspace/apps/web/package.json` — name `@jarvishub/web`，Vite 5.4，React 18.3，`@xyflow/react` 12.10，Zustand 4.5，Mantine 7.13，`ai` 5.0.97，`three` 0.183，`@ffmpeg/ffmpeg` 0.12。脚本：`dev`=`vite`，`build`=`vite build --mode production`。
- `file:///workspace/apps/web/vite.config.ts` — dev server 端口 8888；代理 `/api` → `http://api:8788`（去 `/api` 前缀，移除 `accept-encoding`）；别名解析 monorepo 包（`@jarvishub/canvas-layout`、`flow-anchor-bindings`、`flow-production-metadata`、`image-prompt-spec`、`image-view-controls`）和 `hono-api` 源码（共享类型）；`manualChunks` 拆分 `image-view-editor-3d`/`app-chat`/`app-stats`/`app-canvas`/`app-flows`/`app-api`；生产构建拒绝 `localhost` 的 `VITE_API_BASE`。
- `file:///workspace/apps/web/tsconfig.json` — strict，`Bundler` 模块解析，路径别名对齐 monorepo 包与 `hono-api` 模块。
- 入口：`file:///workspace/apps/web/index.html` → `src/main.tsx` → `src/App.tsx`。

## 5.2 App Shell 与路由

- `file:///workspace/apps/web/src/main.tsx` — 根挂载：`MantineProvider` + `DynamicThemeProvider`（按配色方案 `buildCanvasTheme`）+ `ModalsProvider` + `Notifications`。安装 401 fetch 拦截器，绘制前从 `localStorage` 预读 `data-mantine-color-scheme`（默认 dark，key `canvas-color-scheme`）。
- `file:///workspace/apps/web/src/App.tsx` — 两个路由组件：`CanvasApp`（`/studio` 与 `/oauth/github`）与 `RootEntryPage`（其他路径）。`ProjectManagerPage` 在 `/projects`，`ProjectDefaultEntryRedirectPage` 在 `/projects/:id`。`CanvasApp` 串联 `saveProjectFlow`、防抖 `silentSave`（`useDeferredSilentSave`）、pending remote task 自动恢复、project/flow URL 同步、`FeatureTour`。
- `file:///workspace/apps/web/src/KeyboardShortcuts.tsx` — 全局快捷键：Delete/Backspace、Cmd+C/V（含图片粘贴延迟）、Cmd+Shift+V（从剪贴板导入 workflow JSON）、Cmd+Z/Cmd+Shift+Z 撤销/重做、Cmd+S `persistToLocalStorage`、Cmd+A/Cmd+Shift+A 全选/反选、Cmd+G/Cmd+Shift+G 分组/取消分组、Esc 清空、L 格式化树、Cmd+Enter `runSelected`。
- `file:///workspace/apps/web/src/utils/appRoutes.ts` — `LANDING_PATH=/`、`STUDIO_PATH=/studio`、`GITHUB_OAUTH_CALLBACK_PATH=/oauth/github`；`StudioOwnerType='project'|'chapter'|'shot'`；`buildStudioUrl` 组合 studio URL。
- `file:///workspace/apps/web/src/utils/spaNavigate.ts` — `spaNavigate`（pushState + popstate dispatch）、`spaReplace`、`navigateBackOr`。
- 主题：`file:///workspace/apps/web/src/dark.css`、`light.css`、`styles.css`。

## 5.3 画布核心（中心特性）

### 主组件与渲染上下文
- `file:///workspace/apps/web/src/canvas/Canvas.tsx` — 主画布表面。注册 `NODE_TYPES={taskNode, ioNode, groupNode}` 与 `EDGE_TYPES={typed, orth}`。边校验用 `buildEdgeValidator`。重选阈值、节点可见性过滤（text/image/video/web）、参考选择器、插入菜单、分组模板模态、快照导出触发。
- `file:///workspace/apps/web/src/canvas/CanvasRenderContext.tsx` — React context，暴露 `heavySelectionActive`/`selectedNodeCount` 与 `OrthEdgeObstaclesContext`（正交边绕过节点边界路由）。

### Zustand 状态存储
- `file:///workspace/apps/web/src/canvas/store.ts` — Zustand `useRFStore`（约 4700 行）。状态：`nodes`、`edges`、`nextId`、`nextGroupId`、`historyPast/Future`（上限 50）、`clipboard`、`aiSessionRunningByNode`。
  导出函数：`sanitizeGraphForCanvas`（归一化导入图：legacy 别名、节点形状、parentId、过期媒体尺寸、web-hero 布局）、`normalizeWebHeroTopLevelLayout`、`normalizePptDeckTopLevelLayout`、`computeContextAwarePosition`、`relayoutSiblingsAlongFlow`、`resolveNonOverlappingPosition`、`persistToLocalStorage`、`restoreFromLocalStorage`。
  Actions：`onNodesChange`（尺寸变化、分组缩放带子节点缩放）、`onConnect`（video→video 自动设 `remixTargetId`）、`addNode`、`load`、`removeSelected`、`undo/redo`、`copySelected`、`pasteFromClipboard(At)`、`importWorkflow`、`selectAll/clearSelection/invertSelection`、`addGroupForSelection`、`createGroupForNodeIds`、`fitGroupToChildren`、`ungroupGroupNode`、`arrangeGroupChildren`（grid/column/flow）、`formatTree`、`autoLayoutAllDagVertical`、`autoLayoutForParent`、`beginBatchInsertMeasurement`、`runSelected`、`runDag`、`setNodeStatus`、`beginRunToken/endRunToken/isCanceled`（取消令牌）、`markNodeAiSessionRunning/clearNodeAiSessionRunning/clearAllNodesForAiSession`。
  > `load()` 用 `reconcileById` 保留实体引用身份。

### 节点/边类型系统内核
- `file:///workspace/apps/web/src/canvas/nodes/taskNodeSchema.ts` — **节点类型系统内核**。`TaskNodeKind='text'|'video'|'image'|'imageEdit'|'character'|'webHero'|'pptDeck'`；`TaskNodeCoreType='text'|'video'|'image'`。Schema 定义图标/features/handles（targets/sources）。`LEGACY_TASK_NODE_KIND_ALIASES` 把 `tts/subtitlealign/subflow/texttoimage/mosaic/composevideo/webhero/...` 映射到规范 kind。导出 `getTaskNodeSchema`/`getTaskNodeCoreType`/`normalizeTaskNodeKind`/`listTaskNodeSchemas`。
- `file:///workspace/apps/web/src/canvas/nodes/taskNodeHelpers.ts` — `MAX_VEO_REFERENCE_IMAGES=3`、`computeHandleLayout`（在左/右边缘布置 handle）、`buildHandleStyle`、`genTaskNodeId`（UUID）、`applyMentionFallback`、`extractTextFromResponsePayload`（OpenAI choices/Gemini candidates/Anthropic content blocks）、`tryParseJsonLike`、`isDynamicHandlesConfig/isStaticHandlesConfig`。
- `file:///workspace/apps/web/src/canvas/nodes/TaskNode.tsx` — 大型任务节点组件，导入约 60 个模块（api/server、config、runner、`taskNode/*` 子组件、asset reference、semantic bindings、image-view controls）。
- `file:///workspace/apps/web/src/canvas/nodes/IONode.tsx` — 简单 IO 节点。
- `file:///workspace/apps/web/src/canvas/nodes/GroupNode.tsx` — 分组节点，`NodeResizeControl`；Shift 按住=缩放意图 vs 框选意图；自动适配子节点最小尺寸。

### 边
- `file:///workspace/apps/web/src/canvas/edges/edgeRelationship.ts` — `CanvasEdgeRelationshipKind='primary'|'reference'|'aggregation'`；`getCanvasEdgeOpacity` 调暗 reference(0.12)/aggregation(0.30)/primary(0.55)。
- `file:///workspace/apps/web/src/canvas/edges/useEdgeVisuals.ts` — 按边类型（image/audio/subtitle/video/any）与配色方案的描边色、标签样式、方向 chip 渐变。
- `file:///workspace/apps/web/src/canvas/edges/TypedEdge.tsx`、`OrthTypedEdge.tsx` — 边渲染器。

### 图同步与序列化
- `file:///workspace/apps/web/src/canvas/graphReconcile.ts` — `graphEntityEqual`（剥除 React Flow 运行时键 `width/height/measured/positionAbsolute/dragging/resizing` 后 JSON 比较）；`reconcileById` 对未变实体复用前次引用，保持 `TaskNode` 的 `React.memo` 有效。
- `file:///workspace/apps/web/src/canvas/utils/serialization.ts` — `SerializedCanvas`、`CanvasImportData`、`extractCanvasGraph`、`serializeCanvas`（可选 base64 压缩）、`deserializeCanvas`、`saveCanvasToLocalStorage`、`loadCanvasFromLocalStorage`、`sanitizeNodes`、`migrateData`。
- `file:///workspace/apps/web/src/canvas/utils/edgeRules.ts` — `defaultEdgeRules`（text→image/video、image→image/video、video→video）；`buildEdgeValidator`；`isImageKind`。

### 元数据
- `file:///workspace/apps/web/src/canvas/constants.ts` — `CANVAS_CONFIG`（网格/间距/阈值/历史上限 50）、`NODE_TYPES`/`NODE_KINDS`/`EDGE_TYPES`、`COLORS`、`STORAGE_KEYS`、`SHORTCUTS`、`FILE_TYPES`、`VALIDATION`。
- `file:///workspace/apps/web/src/canvas/nodeSizes.ts` — `MEDIA_BASE_W=320`、`NODE_SIZE_PROFILES`、`pickNodeSizeProfileKey`、`getNodeSizeProfile`、`estimateNodeRenderSize`、`computeMediaNodeHeight`。
- `file:///workspace/apps/web/src/canvas/productionMeta.ts` — 转发自 `@jarvishub/flow-production-metadata`。`ProductionLayer/CreationStage/ApprovalStatus`；`inferProductionNodeMeta` 把节点 kind 映射到 layer/stage；`normalizeProductionNodeMetaRecord`。
- `file:///workspace/apps/web/src/canvas/workflowMeta.ts` — `WORKFLOW_STAGE_VALUES`、`WorkflowNodeMeta`、`WorkflowEdgeMeta`。
- `file:///workspace/apps/web/src/canvas/storyBeatPlan.ts` — `StoryBeatPlanBeat/Item`、`MAX_STORY_BEATS=24`、`storyBeatPlanToPromptText`。
- `file:///workspace/apps/web/src/canvas/systemPromptPresets.ts` — Zustand `useSystemPromptPresets` 持久化到 localStorage（key `canvas-system-prompt-presets`）；默认预设：cinematic-director、aerial-doc、fashion-studio、concept-illustration、character-deconstruction（中文）。
- `file:///workspace/apps/web/src/canvas/pptMasterCloneData.ts` — `sanitizeNodeDataForCanvasClone`（pptDeck 只保留白名单 `PPT_CREATION_FIELDS`）。
- `file:///workspace/apps/web/src/canvas/insertMenuStore.ts` — Zustand 画布插入菜单 store。
- `file:///workspace/apps/web/src/canvas/i18n/index.ts` — `$()` 翻译助手。
- 子目录：`components/`（`GroupTemplateModal`、`PromptSampleDrawer`、`SystemPromptPanel`）、`dnd/`、`snapshot/`、`utils/`（布局/边界/校验辅助）、`nodes/taskNode/*`（庞大子组件树：Header/Handles/TopToolbar、ControlChips、GenerationOverlay、StatusBanner、PromptSection、TextContent/ImageContent/VideoContent、UpstreamReferenceStrip、MosaicModal/VeoImageModal/PptDeckPreview/WebHeroPreview、ImageViewEditor/ImageViewPreview3D/PoseEditor/VideoResultModal 等）。

## 5.4 AI / API 集成层

- `file:///workspace/apps/web/src/ai/canvasService.ts` — `CanvasService` 静态类，把 AI 函数调用翻译为画布变更。方法：`createNode`（按 label 或 `sourceEntityKey` 去重）、`generatePromptAndCreateNode`、`updateNode`、`deleteNode`、`connectNodes/disconnectNodes`、`nodeOperation`、`connectionOperation`、`runDag`、`runNode`、`formatAll`、`smartLayout`、`reflowLayout`、`getNodes`、`findNodes`、`autoLayout`。`normalizeNodeParams` 强制创建时只用 4 个 task kind（text/image/imageEdit/video）。
- `file:///workspace/apps/web/src/ai/types.ts` — `FunctionResult<TData>` = success{data} | failure{error}。
- `file:///workspace/apps/web/src/api/server.ts` — `API_BASE` 解析（`VITE_API_BASE` 或 dev 的 `localhost:8788` 或 `/api`）。`withAuth/withPublicWorkspace/withoutAuth`。`apiFetch`（GET/HEAD 重试）。类型：`FlowDto`、`ProjectDto`、`DreaminaAccountDto`。端点：auth、projects、flows（`saveProjectFlow`、`listProjectFlows`、`getServerFlow`、`listFlowVersions`、`rollbackFlow`）、assets、agentsChat（`agentsChatStream`、`agentsChatRunEventsStream`、`abortAgentsChatRun`、`listActiveAgentsChatRuns`）、tasks（`runPublicTask`、`fetchPublicTaskResult`）、prompt generation、materials、memory、model catalog（`getModelConfig`）。
- `file:///workspace/apps/web/src/api/sse.ts` — `createSseEventParser`（基于行的 SSE 解析器：data/event/id/retry 字段）。
- `file:///workspace/apps/web/src/api/taskProgress.ts` — `subscribeTaskProgress`（fetch-based SSE 到 `/tasks/stream`；`TaskProgressEventMessage` 带 nodeId/taskId/status/progress/assets）。
- `file:///workspace/apps/web/src/api/toolEvents.ts` — `subscribeToolEvents` 到 `/ai/tool-events`；`ToolEventMessage`；`mapToolEventToCanvasOperation`、`extractThinkingEvent`、`extractPlanUpdate`、`extractQaGuardrails`、`isWebSearchEvent`。
- `file:///workspace/apps/web/src/api/flowSaveGuard.ts` — `FLOW_SNAPSHOT_STALE_MESSAGE`、`isFlowSnapshotStaleError`（409 + `flow_snapshot_stale`）、`buildFlowUpsertRequestBody`（id 存在时要求 `baseUpdatedAt`）—— 乐观并发。

## 5.5 鉴权与资产

- `file:///workspace/apps/web/src/auth/store.ts` — Zustand `useAuth`。`User` 类型（sub/login/name/avatarUrl/email/phone/hasPassword/role/guest）。JWT base64url 解码。`OPEN_WORKSPACE_USER`（本地 workspace admin guest）。cookie `jh_token`（SameSite/Secure 按域名+localhost 探测）。`setAuth` 写 cookie+localStorage；`getAuthTokenFromCookie`。
- `file:///workspace/apps/web/src/auth/fetch401Interceptor.ts` — `installAuth401Interceptor` 包装 `window.fetch`，内部 API 请求 401 时调 `useAuth.clear()`（排除 `/public/*`），toast 节流 2s。
- `file:///workspace/apps/web/src/auth/isAdmin.ts` — `useIsAdmin` hook（`VITE_DEV_ALL_ADMIN` 或 `role==='admin'`）。
- `file:///workspace/apps/web/src/assets/registry.ts` — localStorage 支撑的 `AssetRecord` 注册表（key `canvas-assets`）。

## 5.6 Runner 子系统（节点任务执行）

- `file:///workspace/apps/web/src/runner/dag.ts` — `runFlowDag`（并发受限调度器；跟踪 indeg/blocked/done；按绝对 y 然后 x 排序就绪队列）。`runNodeDagToTarget` 回溯上游、过滤需执行的节点。`isRemoteRunnableKind`（webHero/image coreType/video coreType）派发 `runNodeRemote` vs `runNodeMock`。`hasCycle` 检查。
- `file:///workspace/apps/web/src/runner/mockRunner.ts` — `runNodeMock` 模拟 queued→running→success/error（约 85% 成功）。
- `file:///workspace/apps/web/src/runner/remoteRunner.ts` — `runNodeRemote` 按 kind 派发；导入 role-card mention、asset reference、reference sheet、video reference prep、prompt assembly、image resolution、semantic bindings、image-view controls。Role-card + project asset mention 缓存（60s TTL）。
- `file:///workspace/apps/web/src/runner/webHeroRunner.ts` — `runWebHeroNode` **已禁用**，抛 `WEBHERO_TRANSACTIONAL_MERGE_REQUIRED`，引导走 AI Chat 事务流。
- `file:///workspace/apps/web/src/runner/webHeroTransaction.ts` — WebHero 代码提交事务。`CommittedWebHeroCode`、`WebHeroReadinessSnapshot`、`checkWebHeroCodeReadiness`（校验 `flowUpdatedAt`、sha256 `codeInputDigest`、3–4 个 `previewNodeIds`）。
- 其他：`taskErrorClassifier.ts`（`isSafetyBlockedError`）、`promptAssembly.ts`（`mergeExecutionPromptSequence`）、`nodeReferenceInputs.ts`、`referenceSheet.ts`（合成标注参考图）、`assetReference.ts`、`mosaicRunner.ts`、`imageResolution.ts`、`roleCardMention.ts`（`@role-state#disambiguator`）、`videoReferenceAssetPrep.ts`。

## 5.7 Flows / Subflow / Inspector

- `file:///workspace/apps/web/src/flows/LibraryEditor.tsx` — 服务端 flow 库编辑器，带版本管理。`FlowVersionReason`：`manual_save/rollback/agent_explicit/agent_turn/execution/internal_cleanup/legacy`。提供 save/saveAs/delete、IO 端口编辑（image/audio/subtitle/video/any）、历史模态。
- `file:///workspace/apps/web/src/flows/registry.ts` — localStorage flow 注册表（key `canvas-flows`）。`FlowRecord`、`refsOf`（提取 `subflowRef`）、`wouldCreateCycle`、`validateNoCycle`（DFS）。
- `file:///workspace/apps/web/src/subflow/Editor.tsx` — 模态覆盖层，用 `ReactFlow` 编辑节点嵌入子流程。
- `file:///workspace/apps/web/src/inspector/NodeInspector.tsx` — `react-hook-form` + `zodResolver` 检视器。`InspectorActions`、`SubflowSection`、`SubflowIoSection`、`LogsSection`、`PreviewSection`。
- `file:///workspace/apps/web/src/inspector/forms.ts` — Zod schema：`textToImageSchema`、`composeVideoSchema`、`subtitleAlignSchema`。

## 5.8 UI 面板

### 5.8.1 AI Chat（智能体集成枢纽）— `src/ui/chat/`
Chat 子系统分**UI 组件**与**支撑 store/辅助函数**，把流式 agent 协议翻译为画布状态。

**UI 组件**
- `AiChatDialog.tsx` — 主 AI chat 对话；把 `agentsChatStream`/`agentsChatRunEventsStream` 接到 live chat run store。支持 skill-directed prompts、`ask_user` 提示、canvas-plan 执行、附件文档、多 tab chat 会话、chat run 恢复、AI 打补丁后自动跑画布节点。（>220 KB）
- `AgentTraceTimeline.tsx` — 实时/加载的 agent trace 渲染为嵌套时间线（thinking/tool/todo/response/ask）。
- `AiChatTabBar.tsx`、`ChatMarkdownContent.tsx`、`ToolCallsCoworkView.tsx`、`TodoProgressCard.tsx`、`SubagentProgressStrip.tsx`、`AskUserPendingCard.tsx`。

**Store**
- `chatRuntimeStore.ts` — Zustand `useAiChatRuntimeStore`。按 tab id 持有 `ChatTabRuntimeState`（draft/messages/replicateTargetImage/activeSkill/chatSessionLane/manualReferenceImages/...）。
- `liveChatRunStore.ts` — Zustand `useLiveChatRunStore`。流式 run 注册表，按 session key 索引。`LiveChatRunRecord`（status/preview/assetCount/todoItems/logs/agentTraceItems/toolCallsByTurn/turnOrder/currentTurnId/lastAppliedSeq）。处理事件：`initial/session/thinking/tool/media_result/todo_list/content/thread.started/turn.started/.../turn.completed/done/error/result`。上限：logs 120、tool calls 200、agent trace 300。`PENDING_TOOL_CALL_TURN_ID='__pending__'`（turn.started 前到达的 tool calls 暂存桶）。seq-guarded 防乱序。

**Chat → Canvas 集成函数**
- `canvasPlan.ts` — Canvas-plan 执行引擎。`parseCanvasPlanFromReply` 提取 `<canvas_plan>...</canvas_plan>` JSON 并用 `@jarvishub/canvas-plan-protocol` 的 `canvasPlanSchema` 校验。`validateCanvasPlan`（image 节点必须有 `config.prompt`；video storyBeatPlan 按时长限制 beat 数与总时长）。`normalizeCanvasPlanVideoChunks`（长 storyBeatPlan 拆成链式 video 节点）。`executeCanvasPlan`（串行化经 `canvasPlanExecutionChain`，按签名去重，创建边，自动连参考节点，hydrated production meta，触发 `beginBatchInsertMeasurement`）。2 分钟去重窗。
- `canvasPlanLayout.ts` — `resolveCanvasPlanLayout`、`LayoutPlanGroup`。
- `canvasMutation.ts` — Trace canvas 变更读取器。`payloadIsBackendCanvasWrite`、`resolveCanvasWriteToolReloadDecision`、`createGeneratedAssetToolReloadQueue`（防抖 120ms、toolCallId 去重、cap 200）、`resolveReflowLayoutToolDecision`（`canvas_reflow_layout`）、`resolveGroupExistingNodesToolDecision`（`canvas_group_existing_nodes`）、`applyTraceCanvasDeletions`（先删边后删节点）。
- `canvasStreamSync.ts` — `scheduleCanvasToolStreamSync`（reflow/group/canvasWriteReload → 排队 reload）与 `scheduleCanvasMediaResultStreamSync`（实时 patch 节点媒体状态、终态排队 reload）。
- `referenceNodeAutowire.ts` — 计划执行后，按 `referenceImages` URL 匹配现有源节点自动连线。`collectSourceUrls`、`normalizeExactUrl`、`resolveAutoReferenceNodeConnections`（精确 URL 优先、规范 URL 兜底、仅单匹配）。
- `autoRunCanvasNodes.ts` — Post-chat 自动跑。`shouldAutoRunAiChatNode`（仅 image coreType、有 prompt execution、非 active/terminal、无 resolved asset/taskId）。
- `askUserPrompt.ts` — `ChatAskUserPrompt`/`PendingAskUserState`/`ChatAskUserOptionCard`（urgency: info/confirmation/blocker）。`parseAskUserPromptFromToolEvent`。
- `chatSessionKey.ts`、`chatTabs.ts`、`chatMessageState.ts`、`chatRunRecovery.ts`（localStorage-backed 恢复 `ActiveChatRunPointer`）、`chatRequestPayload.ts`、`replyDisposition.ts`（`readChatTurnVerdict` satisfied/partial/failed）、`attachedDocs.ts`（`<<<USER_UPLOADED_FILE>>>` 块）、`pdfTextExtract.ts`、`quickActions.ts`（上下文相关快捷提示，含 WebHero 持久化工作流契约）、`mediaToolStatus.ts`、`mediaContinuation.ts`、`toolCallFinalization.ts`、`toolCallReaders.ts`、`traceToLiveRecord.ts`、`mergeAskUserGroups.ts`、`chatProgress.ts`、`chatTodoTypes.ts`、`agentProgressModel.ts`、`agentsStreamError.ts`、`aiChatExternalRequestStore.ts`。

### 5.8.2 顶层 UI 面板
- `uiStore.ts` — Zustand `useUIStore`。持有 `viewOnly`、`hoveredEdgeId`、`subflowNodeId`/`openSubflow`、`libraryFlowId`、`compact`、`addPanelOpen`、`activePanel`（'add'|'gallery'|'project'|'models'|'history'|'memory'）、`paramNodeId`、`preview`、`focusedNodeId`/`focusNodeSubgraph`、`edgeRoute`、`currentFlow`、`canvasViewport`、`isDirty`、`currentProject`，以及持久化 flag（`assetPersistenceEnabled`、`publicApiKey`、`publicVendorCandidates`、`aiChatWatchAssetsEnabled`）。完整 `creationSession` 生命周期。
- 顶层组件：`AddNodePanel.tsx`、`FloatingNav.tsx`（左侧浮导航：Plus/Folders/Movie/Settings/Brain/History）、`ProjectPanel.tsx`、`ModelPanel.tsx`、`HistoryPanel.tsx`、`StatePanel.tsx`、`AssetCenterPanel.tsx`、`AgentProjectContextPanel.tsx`、`AiCharacterLibraryManagementPanel.tsx`、`memory/MemoryPanel.tsx`、`modelPanel/`（`ModelSlotChip`、`StatusOverview`、`slotStatus`、`useUndoableSlotChange`）、`stats/`（`StatsFullPage` + 6 个管理页 + ModelCatalog 区段）、`tour/FeatureTour.tsx`、`webcut/useFFmpegTrim.ts`（ffmpeg.wasm 视频裁剪）、`WebCutVideoEditModal.tsx`。
- 基础组件：`PreviewModal.tsx`、`ParamModal.tsx`、`PanelCard.tsx`、`BodyPortal.tsx`、`InlinePanel.tsx`、`IconActionButton.tsx`、`StatusBadge.tsx`、`CanvasEntryButton.tsx`、`CanvasEmptyGuide.tsx`、`HomePage.tsx`、`MarkdownContent.tsx`、`PendingUploadsBar.tsx`、`ProjectIdentityCell.tsx`、`AgentDiagnosticsContent.tsx`、`toast.tsx`。
- 资产辅助：`canvasAssetModel.ts`、`assetCenterExport.ts`、`assetEvents.ts`、`pendingUploadGuard.ts`。
- Hook：`hooks/useDeferredSilentSave.ts`。
- 工具：`utils/flowVersionLabel.ts`、`panelPosition.ts`、`panelWheel.ts`。

## 5.9 Projects 模块
- `ProjectManagerPage.tsx` — 项目列表/管理页。分页（24/页 via `?page`）、创建项目流程（`creating-project` → `creating-canvas`）、经 `spaNavigate(buildStudioUrl(...))` 打开 studio。
- `ProjectArtStylePresetPicker.tsx`、`ProjectAssetsViewer.tsx`、`ProjectDefaultEntryRedirectPage.tsx`（`/projects/:id` 重定向）。
- `projectCanvasEntry.ts` — `ProjectCanvasOwnerType`、`resolveStudioProjectSelection`、`pickProjectEntryFlow`（内容优先于时间）、`hasProjectFlowContent`、`sortProjectFlowsByEntryPriority`。
- `projectPresetLibrary.ts` — `PROJECT_ART_STYLE_PRESETS`（6 个：国风二次元/扁平插画/90s 日漫/熟龄都市/现代写实/3D 动漫渲染）与 `PROJECT_DIRECTOR_MANUAL_PRESETS`（6 个导演手册）。`applyArtStylePresetToProfile`。
- `projectSetupProfile.ts` — `ProjectSetupProfile`，持久化为服务端 asset kind `projectSetupProfile`，并同步派生 `visualManualDoc` 与 `directorManualDoc` asset。
- `skipProjectFlowLoad.ts` — 一次性 flag，防止 manager 刚创建 flow 后重新加载。

## 5.10 其他模块
- `src/config/` — `models.ts`（静态模型选项列表，OSS 中为空）、`modelSource.ts`（运行时 anthropic 模型追踪）、`useModelOptions.ts`（`useModelOptions(kind)` 从 `getModelConfig()` 拉取目录、按 enabled vendor 过滤、缓存、监听 `canvas-models-refresh`）、`modelCatalogMeta.ts`（解析 per-model `meta` 为 `ImageModelCatalogConfig`/`VideoModelCatalogConfig`）。
- `src/creative/videoRealism.ts` — `VIDEO_REALISM_RULES`（9 条规则：lighting-logic/handheld/depth-of-field/...）、`buildVideoRealismPrompt`。
- `src/domain/resource-runtime/` — 自包含图像资源生命周期子系统（支撑 `TaskNode` 预览）。导出 `useImageResource` hook、`ManagedImage` 组件、`resourceManager` 单例、用例（`ensureNodePreviewReady`/`invalidateResource`/`pauseBackgroundLoading`/`prefetchViewportResources`/`releaseNodeResources`/`resumeBackgroundLoading`/`trimToBudget`）。含 Web Worker（`imageTransport.worker`）、Zustand store、batch loader、resource reaper。
- `src/theme/canvasTheme.ts` — `canvasDesignTokens`、`buildCanvasTheme(colorScheme)` 返回 Mantine `createTheme`。
- `src/types/` — `canvas-intelligence.ts`（前端 canvas-intelligence 类型，与后端同步：`CanvasActionDomain` 枚举、`ExecutionStep`/`ExecutionPlan`/`ParsedCanvasIntent`、WebSocket 事件类型）、`compat.d.ts`、`jarvishub-image-prompt-spec.d.ts`、`jarvishub-image-view-controls.d.ts`（monorepo 包的 ambient 声明）。
- `src/utils/` — `download.ts`、`imageGridSlicer.ts`、`localUploadDedup.ts`、`orientation.ts`、`videoDuration.ts`、`videoFrameExtractor.ts`、`videoSpec.ts`、`usePreventBrowserSwipeNavigation.ts`（阻止浏览器 swipe 导航）。

## 5.11 架构亮点

1. **节点/边类型系统**：内核在 `taskNodeSchema.ts`，7 个 `TaskNodeKind` 映射到 3 个 `TaskNodeCoreType`，每个 schema 声明 handle 配置，由 `taskNodeHelpers.computeHandleLayout` 定位。Legacy kind 经 `LEGACY_TASK_NODE_KIND_ALIASES` 归一化。边带 `relationshipKind`（primary/reference/aggregation），`getCanvasEdgeOpacity` 按此调暗非主连接。
2. **跨重载身份保持**：`graphReconcile.reconcileById`（在 `useRFStore.load` 内）剥除 React Flow 运行时键后比较，未变则复用前次对象引用，保持 `TaskNode` 的 `React.memo` 在服务端驱动的重载中有效。
3. **Agent Chat ↔ 画布集成**：chat 层是把 SSE agent 协议翻译为画布变更的状态机：流事件 → `liveChatRunStore.recordEvent` → `canvasStreamSync` 防抖 reload → `<canvas_plan>` 执行 → `referenceNodeAutowire` 自动接线 → `autoRunAiChatCanvasNodes` 触发。
4. **WebHero 事务合并**：legacy `webHeroRunner.runWebHeroNode` 已禁用并抛 `WEBHERO_TRANSACTIONAL_MERGE_REQUIRED`；WebHero 代码必须经 AI Chat（`webhero_merge_codegen` → `canvas_webhero_code_stage_raw_chunk` → `canvas_webhero_code_commit`），由 `webHeroTransaction.checkWebHeroCodeReadiness` 把关。
5. **乐观并发**：`flowSaveGuard.buildFlowUpsertRequestBody` 在 flow 有 `id` 时要求 `baseUpdatedAt`；服务端返回 409 `flow_snapshot_stale`，`isFlowSnapshotStaleError` 检测。

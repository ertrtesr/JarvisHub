# 7. apps/agents-cli — 智能体运行时（Agent Runtime 层）

`apps/agents-cli` 是 JarvisHub 的 **Agent Runtime 层** — 一个 orchestrator 风格的智能体 harness，观察远端画布（以及 shell/HTTP 通道）、规划动作、调用 Skills / 分层 Memory / Tools / Subagent，返回可提交的观测。它是自包含的 TypeScript ESM CLI/HTTP 服务（`name: "agents"`，v0.1.0），通过统一的 `LLMAdapter` 接口支持 4 种 LLM 协议（`openai-chat`、`openai-responses`、`google-v1beta`、`anthropic-messages`），每次工具调用经 capability plane + policy engine 门控，运行预算受限的 per-turn 循环（带消息压缩、子智能体派生、分层记忆、skill 加载、分布式 tracing）。它是 **harness-aware**：当 `harness: "canvas"` 时，注入 35+ 远端 canvas 工具（Layer B）到静态本地工具目录（Layer A），并重写 root persona 强制画布原生输出规则。

## 7.1 包结构与入口

- `file:///workspace/apps/agents-cli/package.json` — `name: "agents"`，ESM（`"type": "module"`），`bin.agents → dist/cli/index.js`。关键依赖：`@napi-rs/canvas`（inline media 缩放）、`commander`、`redis`（canvas mutation pubsub）、`undici`（HTTP）、`xlsx`、`zod`。**无 SDK 包** — Anthropic/Gemini/OpenAI 全用原生 `fetch` 经 `undici`。
- 脚本：`dev`（ts-node/esm）、`build`（tsc）、`start`、`serve`（无参默认）、`trace:migrate`、`diagnose:llm`、`validate:agent-defs`。
- `file:///workspace/apps/agents-cli/tsconfig.json` — ES2022 target、NodeNext module、strict、`rootDir: src`、`outDir: dist`。
- `file:///workspace/apps/agents-cli/agents.config.example.json` — `maxTurns: 12000`、`apiBaseUrl: "https://right.codes/codex/v1"`、`maxSubagentDepth: 50`、`stream: true`、`model: "gpt-5.4"`。
- `file:///workspace/apps/agents-cli/src/cli/index.ts` — Commander CLI。命令：`init`、`sessions`、`serve`（默认；`startAgentsHttpServer` 在 127.0.0.1:8799 启动，带 token/body-limit 选项）、`skill new`/`create-skill`、`global-init`。`createRuntime()` 构造 `CanvasRuntime`。SIGINT/SIGTERM 经 `runtime.shutdown()` 优雅退出。

**关键函数**
- `createRuntime()` — 为 CLI/HTTP 路径构造 `CanvasRuntime`。
- `startAgentsHttpServer(input, options)` — `serve` 命令调用的主 HTTP 入口。

## 7.2 核心运行时架构（`src/core/`）

运行时是 **plan→act→report 的 turn 循环**，包裹 capability plane、policy engine、预算受限的 context pipeline、压缩感知的 turn engine。

### `agent-loop.ts` — 中央编排器
`file:///workspace/apps/agents-cli/src/core/agent-loop.ts`

**关键类/类型**
- `class AgentRunner` — 顶层 run 驱动。`constructor(config, registry, client, skills, hooks)`；入口 `run(prompt, cwd, options)`。
- `type AgentLlmCreds` — `{apiKey, baseUrl, model, apiProtocol?}`；`apiProtocol` 选 LLM client。
- `type RunOptions` — depth/sessionId/requiredSkills/maxTurns/modelOverride/currentLlmCreds/allowedTools/abortSignal/history/onToolStart/onToolCall/onTurn/onTextDelta 回调/toolContextMeta/state。

**关键函数**
- `buildClientForCreds(baseConfig, creds)` — 按 `apiProtocol` 选 `GeminiClient`/`AnthropicClient`/`LLMClient`。
- `buildSystemBootstrap(config, skills, options)` — 组装 root 系统提示词：rules + capability block + skill catalog + subagent types。
- `injectBackgroundNotifications(messages, meta)` — 排空 `BackgroundTaskManager` 通知到 user messages。
- `buildTaskBoardSnapshotText(injected)`/`injectTaskBoardSnapshot(messages, meta)` — 注入 `<task_board>` 块列在飞 subagent。
- `injectFlowStateRefresh(messages, meta, deps)` — 调 `canvas_flow_inspect` 远端工具刷新画布状态 hint。
- `buildExecutionBatches(calls, registry, toolCatalog)` — 分组并行安全工具；用 `shouldParallelizeTool`（`isConcurrencySafe` + 远端 media 冲突键）。
- `buildAskUserTurnGate(calls)` — 当 `ask_user` 在 batch 中时门控该 turn（阻 sibling）。
- `withPhaseScopedSkillLoadGate(calls, requiredSkills)` — 推迟非必需 Skill 加载超过 1/turn。
- `readFinishBlockDecision(input)` — 当有 pending canonical text artifacts 或未决 media attempts 时阻 finish。
- `buildHarnessExecutionOrigin(input)` — 为嵌套 subagent tracing 构建 schemaVersion=2 调用路径（最大深度 8）。
- `reuseCanvasLayoutSlot(origin, operationKey, slots)` — 媒体生成工具的稳定 slot 复用。
- 私有 `executeParallelBatch`/`blockPreparedCalls`/`executePreparedCall`/`executeToolCall` — 工具执行管线，含策略评估、webHero 前置、canonical-text-write 处理、generation-attempt 记录、wait-tool 结果跟踪。

**Per-turn 序列**：throwIfAborted → `budget.parent.consume()` → inject 背景/任务板/flow 状态刷新 → reload skills → `resolveCapabilityPlane` → `buildPerTurnToolDefinitions` → `session.buildSystem` → `executeAgentTurn`（带 fetch retry）→ 处理 tool calls 或 finalize。

### `turn-engine.ts` — 单 LLM turn
`file:///workspace/apps/agents-cli/src/core/turn-engine.ts`
- `executeAgentTurn(input)` — 跑 preflight compaction、sanitize context、调 `client.call`；`shouldRetryWithCompaction`（413/`context_length_exceeded`）时跑 recovery compaction；处理 `llm_unsupported_responses_output` recovery（追加 correction prompt 重试）。

### `context-pipeline.ts` — Run-context bootstrap
`file:///workspace/apps/agents-cli/src/core/context-pipeline.ts`
- `resolveAgentRunContext(params)` — 返回 `{workspaceContext, memoryRoot, runtimeMeta, hookContext, contextDiagnostics, contextPromptFragment}`。调 `resolveWorkspaceContext`、`resolveMemoryRoot`、对 `resolveContextSourceFragments` 应用 `applyContextBudgets`。填充 `runtimeMeta`（capabilityGrant/runEnvelope/currentModel/workspaceContextSummary/memoryRoot/systemSnapshot/contextDiagnostics）。构建 `RunHookContext`。

### `context-source-providers.ts` — 9 个预算受限 context 源
`file:///workspace/apps/agents-cli/src/core/context-source-providers.ts`
- `personaContextProvider`、`workspaceRulesContextProvider`、`memoryContextProvider`、`systemSnapshotContextProvider`、`runtimeDiagnosticsContextProvider`、`generationContractContextProvider`、`canvasCapabilityContextProvider`、`activeCanvasModelsContextProvider`、`requestScopeContextProvider` — 每个返回受 per-source char 预算约束的 context fragment（`CONTEXT_BUDGETS`：如 `persona: 6_000`、`canvas_capability: 200_000`）。
- `resolveContextSourceFragments(input)` — 经 `flatMap` 跑所有 provider。

### `tool-catalog.ts` — 本地+远端工具合并
`file:///workspace/apps/agents-cli/src/core/tool-catalog.ts`
- `class ToolCatalog` — `Map<string, RuntimeTool>`；重名抛错。方法 `list()`、`get(name)`、`getDefinition(name)`。
- `class ToolExecutor` — `execute(input)` 包工具执行 with `prepareCanonicalTextWrite`/`acknowledgeCanonicalTextWrite`。
- `createLocalRuntimeTools(registry, definitions)` — 把 registry handler 包成 `RuntimeTool[]`（`local` provider）。
- `createRemoteRuntimeTools(input)` — 把远端工具定义包成调用 `executeRemoteTool` 的 executor。

### `policy-engine.ts` — 每次调用的权限评估
`file:///workspace/apps/agents-cli/src/core/policy-engine.ts`
- `evaluateToolPolicy(input)` — 返回 `ToolPolicyDecision`。逻辑：`defaultMode==="deny"` 拒；`defaultMode==="ask"` 或 `effects.destructive`/`costBearing`（除非远端 canvas 或 `privilegedLocalAccess`）要求 `requires_approval`；工具不在 `capabilityGrant.tools` 拒；远端 scope 用户用特权本地工具（bash/write_file/etc）→ requires_approval（除非 `forceLocalResourceViaBash`）；path-scope 检查（write/append/edit 在 `writableRoots` 内、read 在 `readableRoots` 内）；bash `looksLikeWriteCommand` 检测 → requires_approval。
- `recordPolicyDecision(meta, decision)` — 累积 `policySummary`。
- `PRIVILEGED_LOCAL_TOOLS = {bash, write_file, append_file, edit_file, exec_command, write_stdin}`。

### `capability-plane.ts` & `capability-resolver.ts` — Provider 合并与 grant 构造
`file:///workspace/apps/agents-cli/src/core/capability-plane.ts` · `file:///workspace/apps/agents-cli/src/core/capability-resolver.ts`
- `resolveCapabilityPlane(input)` — 经 `DEFAULT_CAPABILITY_PROVIDER_FACTORIES` 合并 `local`/`remote`/`mcp` provider；返回 `{tools, catalog, snapshot}`；跨 provider 重名抛错。
- `resolveCapabilityProviders(context, factories, allowedProviderKinds)`。
- `buildCapabilityGrant(params)` — 合并已有 grant 或建新（`readableRoots=[workspaceRoot, ...localResourcePaths]`、`writableRoots=[workspaceRoot]`、`network:"approved"`、预算 `maxToolCalls:64, maxTokens:120000, maxWallTimeMs:300000`）。
- `buildRunEnvelope(params)` — `RunEnvelope`，带 `randomUUID()` runId、modelPolicy、capabilityGrant、contextRequest。
- `normalizeWorkspaceResourceRoots(value)`、`uniqueStrings(values, limit)`、`readCapabilityGrant(meta)`。

### `budget.ts` — 迭代预算
`file:///workspace/apps/agents-cli/src/core/budget.ts`
- `class IterationBudget` — `consume()`、`remaining()`、`usageRatio()`、`isExhausted()`、`snapshot()`。父默认 max=24，子 max=12。Notice=0.7、Critical=0.9。
- `createParentBudget(maxOverride?)`/`createSubagentBudget(maxOverride?)` — 读 env `AGENTS_ITERATION_BUDGET_MAX`/`AGENTS_SUBAGENT_BUDGET_MAX`。
- `renderBudgetNoticeIfAny(budget)` — 给工具输出追加 `<!-- BUDGET NOTICE -->`/`<!-- BUDGET CRITICAL -->` HTML 注释。

### `message-compaction.ts` & `message-limits.ts` — 上下文窗口管理
- `compactMessagesForTurn(input)` — preflight/recovery compaction；用 `AGENTS_MESSAGE_HISTORY_MAX_CHARS`（默认 45000）与 `AGENTS_MESSAGE_HISTORY_PRESERVE_MESSAGES`（默认 10）；按 API round 分组、保留 tool-call 关联历史、`computeSafeHeadProtectCount` 头部保护计数。
- `shouldRetryWithCompaction(error)` — 检测"context length"/"413"/`llm_http_413` 等。
- `recordCompactionEvent(meta, event)` — 保留最近 8 事件。
- `getMaxToolOutputChars()` — env `AGENTS_MAX_TOOL_OUTPUT_CHARS`（默认 200000，min 4096）。
- `normalizeToolOutput(content, label, iterationBudget)` — 剥 ANSI、压缩 bash 输出（head/signal/tail）、带 head/tail 预算截断、追加 budget notice。

### `finish-policy.ts` — Run 生命周期钩子
`file:///workspace/apps/agents-cli/src/core/finish-policy.ts`
- `finalizeRunResult(params)` — 经 `syncRootRunMemory` 同步分层记忆，跑 `hooks.afterRun`。
- `reportRunError(params)` — 跑 `hooks.onRunError`。
- `joinSystemSections(...parts)`。

### `root-persona.ts` — Persona 与 harness override
`file:///workspace/apps/agents-cli/src/core/root-persona.ts`
- `DEFAULT_ROOT_PERSONA_INTRO` — orchestrator persona："你不是单一的 code agent，而是一个通用型智能体助手与编排器"。
- `buildHarnessSystemOverride(harness)` — 返回 canvas harness 规则：中文回复、禁 shell/fs/git、所有输出经 `canvas_create_text_node`、storyboard_script 契约、media sub-agent 委托、critic sub-agent 委托、nodeId/assetId-only 引用、async media completion evidence、`memory_save` 用户偏好。

### `config.ts` — 配置加载
`file:///workspace/apps/agents-cli/src/core/config.ts`
- `DEFAULT_CONFIG` — `apiBaseUrl:"https://right.codes/codex/v1"`、`model:"gpt-5.5"`、`apiStyle:"responses"`、`stream:true`、`memoryDir:".agents/memory"`、`skillsDir:"skills"`、`maxTurns:64`、`maxSubagentDepth:2`、`maxAllowedTools:128`。
- `loadConfig(cwd)` — 合并 DEFAULT_CONFIG + 全局（`~/.agents/agents.config.json`）+ 本地（`agents.config.json`）+ env（`AGENTS_*`）。加载 `.env`。
- `resolveWorkspaceRoot(cwd)` — 向上找 `pnpm-workspace.yaml` 或 `agents.config.json`。
- `writeGlobalConfig(config)`、`getAgentsHomeDir()`（`AGENTS_HOME` 或 `~/.agents`）。
- `normalizeMaxAllowedTools(raw, label)` — 1..1024。

### `system-snapshot.ts` — Run-time git 快照
`file:///workspace/apps/agents-cli/src/core/system-snapshot.ts`
- `buildSystemSnapshot(cwd)` — 返回 `{currentDate, gitBranch, gitStatus(max 1200 chars), recentCommits(max 5)}`，经 `execFileSync("git", ...)`。

## 7.3 工具子系统（`src/core/tools/`）

### `registry.ts` — 工具 handler 注册表与共享运行时状态
`file:///workspace/apps/agents-cli/src/core/tools/registry.ts`

**关键类型**
- `type ToolContext = {cwd, depth, meta?, state: ToolRuntimeState}`。
- `type ToolRuntimeState = {cache, guard, checkpoint, budget, visionQueue, attempts, canonicalTextArtifacts?}`。
- `type ToolHandler = {definition, execute, isConcurrencySafe?, isReadOnly?}`。
- `GenerationAttemptKind = "image"|"video"`；`GenerationAttemptStatus = "submitted"|"completed"|"failed"|"timed_out"`。
- `GenerationAttemptRecord`、`CanonicalTextArtifact = {kind:"storyboard_script", outputKey, text, sourceToolCallId}`、`VisionQueueEntry`（image/video/text）。
- `BudgetRuntimeState = {parent: IterationBudget, subagents: Map<string, IterationBudget>}`。

**关键类**
- `class ToolRegistry` — `register(handler)`（重名抛错）、`list()`、`listForGrant(grant)`、`getHandler(name)`、`listAllToolNames()`、`execute(name, args, ctx, toolCallId)`。

### `agent-tool.ts` — 子智能体派生
`file:///workspace/apps/agents-cli/src/core/tools/agent-tool.ts`
- `createAgentTool({runner, registry})` — 返回 `Agent` 工具的 ToolHandler。校验 `subagent_type`，经 `runSubagent` 派发，把 canvas mutation 注册到 `TaskBoard`。管理 canonical storyboard script 注册与 `@agent-output:` 引用前缀。

### `ask-user.ts` — Turn-stopping 用户提问工具
`file:///workspace/apps/agents-cli/src/core/tools/ask-user.ts`
- `askUserTool` ToolHandler — 把问题记入 `ctx.meta.pendingAskUser`。Urgency `info|confirmation|blocker`。Option card 带 `value`+`imageUrl`+可选 `thumbnailUrl`/`title`/`displayValue`。

### `remote.ts` — 远端/MCP 工具执行
`file:///workspace/apps/agents-cli/src/core/tools/remote.ts`
- `type RemoteToolConfig = {endpoint, authToken?, apiKey?, projectId?, flowId?, nodeId?, publicChatRunId?, sessionKey?, timeoutMs?}`。
- `class RemoteToolExecutionError extends Error` — 带 `status` 与可选 `structuredOutput`。
- `normalizeRemoteToolDefinitions(value)` — 校验 name/description/parameters，按 name 去重。
- `readRemoteToolDefinitions(meta)`/`readMcpToolDefinitions(meta)`/`readRemoteToolConfig(meta)`/`readMcpToolConfig(meta)`。
- `executeRemoteTool(input)` — fetch 到远端 endpoint with auth；超时上限 `MAX_REMOTE_TOOL_TIMEOUT_MS`（7,200,000ms）。

### `shell-policy.ts` — Bash 策略强制
`file:///workspace/apps/agents-cli/src/core/tools/shell-policy.ts`
- `isDangerousShellCommand(command)` — 检测 `rm -rf /`、`sudo`、`shutdown`。
- `enforceScopedSearchPolicy(command, meta)` — 远端 scope 用户用 localResourcePaths 时阻 broad `find .`/`rg apps`。
- `enforceProjectDataCommandPolicy(command, meta, cwd)` — 校验 `project-data/` 路径提及 against `localResourcePaths`。
- `enforceCapabilityShellPolicy(command, meta, cwd)` — 检查 write/read 路径 against capability grant。
- `isReadOnlyShellCommand(command)` — 严格白名单（`ls,pwd,cat,sed,head,tail,wc,find,rg,git,pnpm,npm,node,echo,which,stat`）；拒元字符 `[|;&><\`$()]`。`git` 只允许 `status/show/log/diff/ls-files`。
- `buildAgentShellEnv(meta)` — 注入 `AGENT_WORK_ROOT`、`AGENT_REPO_STAGING_ROOT`、`AGENTS_SHARED_WORKSPACE_ROOT`。

### `skill.ts` — Skill 加载工具
- `createSkillTool(loader)` — 返回 `Skill` 工具的 ToolHandler。支持 `skill` name + 可选沙箱化 `resource` 相对路径。`isReadOnly:true`、`isConcurrencySafe:()=>true`。cache miss 时惰性 reload skills。

### `canvas-attempts.ts` — 媒体生成状态跟踪
- `getCanvasLayoutSlotKey(toolName, args)` — 从 `nodeId`/`targetNodeId`/`outputKey` 派生稳定 slot key。
- `canvasGenerationToolKind(definition)` — 媒体生成工具返回 `"image"|"video"`。
- `recordCanvasGenerationAttempt(state, kind, opts)` — 推一条 `GenerationAttemptRecord`（nodeId/model/prompt/taskId/url/status）。
- `recordCanvasGenerationWaitResult(state, kind, opts)` — 用 completed/failed/timed_out 结果 patch 最新匹配 attempt。

### `canvas-checkpoint.ts` — 自动快照门
- `isCanvasMutatingToolName(name, catalog)` — `effects.mutatesCanvas === true`。
- `hasCanvasMutatingCall(calls, catalog)` — batch 谓词。
- `maybeAutoSnapshotBeforeTurn(input)` — `autoSnapshotEnabled` 且 pending calls 含 canvas-mutating 工具时，经远端 `canvas_flow_checkpoint_create` 建检查点。返回 `{kind:"skipped"|"created"|"failed", ...}`。

### `vision-queue.ts` — 多模态输入队列
- `drainVisionQueue(messages, state)` — 把排队的 image/video/text entry 刷成单个带 `contentParts` 的 user message 用于多模态输入；返回排空数。
- `buildVisionPlaceholderText(entries)` — 纯文本回退表示。

> 运行时按 §7.6 还注册了：`TodoWrite`、`task_*`、`component_reference_search`、`icon_search`、`font_recommendation_search`、`web_asset_search`、`web_asset_public_search`、`web_generation_retrieval_prepare`、`web_generation_codegen_prepare`、`webhero_debug_resume_plan`、`retrieval_record_get/list`、`canvas_read_node_media_for_context`、`task_board_read`、`canvas_list_attempts`，外加 canvas harness 的 `createMemoryTools`。

## 7.4 子智能体子系统（`src/core/subagent/`）

### `runner.ts` — 子智能体执行
`file:///workspace/apps/agents-cli/src/core/subagent/runner.ts`
- `runSubagent(options: RunSubagentOptions)` — 解析 definition、创建 `SubagentContext`、构建系统提示词（Runtime Contract + role prompt + task contract fragment）、用 `depth`/`allowedTools`/`requiredSkills`/`currentLlmCreds` 调 `runner.run`。回调把 `RuntimeRunEvent` 发到 `eventSink` 并把 canvas mutation/tool usage 记到 `TaskBoard`。
- `readGoogleV1BetaCreds(meta, declaredModel)`/`readMultimodalSlotCreds(meta, declaredModel)` — 读 meta 的 `multimodalCreds`（无静默回退）。
- `buildSubagentAbortSignal(input)` — 合并父 signal + timeoutMs。
- `extractStructuredOutput(text)` — 提取最后一个 ```json 块。
- `renderTaskContractSystemFragment(meta)` — 把 `task_contract` 渲染为权威 scope。
- `buildCanvasMutationFromToolCall(toolCall)` — 从工具名前缀推断 kind。

### `definitions.ts` — Definition 发现
- `normalizeAgentDefinition(value)` — 校验 `name/description/prompt/tools`，支持 `disallowedTools`/`isReadOnly`/`background`/`maxTurns`/`timeoutMs`/`modelPolicy`/`model`/`modelProvider`/`useMultimodalSlot`/`requiresNativeVideoInput`/`minimalSystemPrompt`。
- `resolveAgentDefinitionFiles(harness, workspaceRoot)` — 从 shipped `DEFINITIONS_DIR`、`workspaceRoot/.agents/agent-definitions/`、`workspaceRoot/agent-definitions/`、`cwd/agent-definitions/` 查找。
- `loadAgentDefinitions(files)` — 按 name 合并到 Map。
- `setActiveAgentDefinitions(definitions)`/`getActiveAgentDefinitions()`/`getAgentDefinition(name)`。

### `types.ts` — Agent 类型工具
- `getAgentDescriptions()`、`getAgentTypeNames()`、`getToolsForAgent(agentType, options)`（展开 `*` 通配、应用 `!` 负向与 `disallowedTools`）、`getMissingDeclaredTools`、`getSystemPromptForAgent`、`isAgentType(value)`。`AGENT_TYPES` 是委托到 `getAgentDefinition` 的 Proxy。

### `context.ts` — 子智能体运行时状态
- `type AbortStrategy = {kind:"sync", parent} | {kind:"async"} | {kind:"override", signal}`。
- `createSubagentContext(options)` — 产出全新 `ToolRuntimeState`（带 `createSubagentBudget`）、可选 `forkHistory` 克隆父消息、构建 `toolContextMeta`（`currentAgentId`/`currentAgentType`/`parentAgentId`/`parentToolCallId`/`depth = parentDepth + 1`）。
- `buildAbortSignal(strategy)` — 父链或独立 AbortController。

## 7.5 Skills / Memory / Hooks / Planner / Session / Runtime / Tasks / Terminal / Background / Logs / Workspace-context

### Skills（`src/core/skills/`）
`file:///workspace/apps/agents-cli/src/core/skills/loader.ts`
- `class SkillLoader` — `reloadSkills()`、`assertNoLoadErrors()`、`listSkills()`、`listSkillSummaries()`、`listShadowedSkills()`、`getDescriptions()`、`getDescriptionsFor(names)`、`renderSkillsSection(options)`（XML 标记 `<available_skills>`）、`renderSkillToolDescription(options)`、`getSkillContent(name)`（body + resource 文件夹列出）、`getSkillResourceContent(name, resourcePath)`（沙箱化）。
- `parseSkillMd(content, skillPath)` — frontmatter 正则 `^---\s*\n([\s\S]*?)\n---\s*\n([\s\S]*)$`；要求 `name` 与 `description`。
- `parseFrontmatter(frontmatter)` — 支持 literal `|` 与 folded `>` block 风格。
- `normalizeSkillResourcePath(resourcePath)` — 拒绝对路径、`\0`、`..` 遍历。

### 分层 Memory（`src/core/memory/`）
`file:///workspace/apps/agents-cli/src/core/memory/layered.ts` · `extractor.ts` · `store.ts`
- `resolveMemoryRoot(meta, fallbackRoot)` — 优先 `meta.userMemoryRoot`，再 `meta.defaultMemoryRoot`，再 fallback。
- `syncLayeredMemory(input)` — 构建 `SessionRollup`、写 JSON+MD、写 candidate runs、同步 summary artifact。
- `buildMemoryPromptFragment(input)` — 组装"Persisted Memory"段（session recall/relevant memory hits/recent sessions/consolidated patterns/summary excerpt）。
- `searchLayeredMemory(input)` — 合并 notes（`MemoryStore.search`）、session rollup、consolidated candidate；按相关性排序。
- `consolidateMemoryCandidates(memoryRoot)` — 按 SHA1 指纹分组跨 session procedural candidate，保留 top 24 by occurrence count。
- `buildSessionRollup(input)` — 提取最近 user/assistant 消息、loaded skills、tool usage summary。
- `extractMemoryInsights(input)` — 最多 4 个 insight：`successful_run_path`/`latest_user_goal`/`latest_delivery`。
- `class MemoryStore` — JSONL 支撑于 `notes.jsonl`。方法：`save`/`list`/`markAccessed`/`search`/`forget`/`prepareReflection`（写 pending-reflection.json/md）/`commitReflection`（写 reward .md、可选 reflection .md、decay snapshot）。
- `computeDecayScore(input)` — `importance * DECAY_WEIGHTS[store] * exp(-0.03 * days) * (1 + log2(accessCount + 1))`。权重：`core:1.5, episodic:0.8, semantic:1.2, procedural:1.0, vault:10`。
- `type MemoryStoreKind = "core"|"episodic"|"semantic"|"procedural"|"vault"`。

### Hooks（`src/core/hooks/`）
`file:///workspace/apps/agents-cli/src/core/hooks/registry.ts` · `runner.ts` · `types.ts`
- `class HookRegistry` — `register(hook)`、`list()`。
- `class HookRunner` — 顺序跑 hook：`beforeRun`/`afterRun`/`onRunError`/`onToolCall`。
- 类型：`ToolCallTrace`、`LlmTurnTrace`、`RunHookContext`、`BeforeRunHookPayload`、`AfterRunHookPayload`、`RunErrorHookPayload`、`ToolCallHookPayload`、`AgentsHook` interface。
- 内置（runtime 注册）：`createFileTraceHook`（总是）、`createWireTraceHook`（当 `TRACE_CAPTURE` env）。wire-trace hook 经 `emitTraceEventForContext` 与 `appendTraceStreamRecord` 发 `llm.request`/`llm.response` payload（`file:///workspace/apps/agents-cli/src/core/hooks/builtins/wire-trace.ts`）。

### Planner（`src/core/planner/todo.ts`）
- `class TodoManager` — `update(items)`（校验状态、最多 1 in_progress、最多 20 项）与 `render()`（用 `[x] [> [~] [!] [ ]` 标记）。注："TodoWrite is ephemeral. Use task_* tools for persistent task graph state."

### Session（`src/core/session/session-engine.ts`）
- `createToolRuntimeState(state?, duplicateToolCallLimit=3)`。
- `class AgentSessionEngine` — 管理 messages、runtimeMeta（初始化 `policySummary`/`usageSummary`/`abortState`/`pendingTeamWaits`）、loadedSkills、state。方法：`appendUserPrompt`、`recordCurrentMessages`、`recordCompletionTrace`、`recordTurn`、`markAborted`、`buildSystem`、`appendAssistantMessage`、`appendToolMessage`、`synthesizeInterruptedTurn`（加 `[interrupted by user]` 合成 assistant turn + 为未满足 tool call ID 加合成 tool result）。

### Runtime — Canvas 订阅与 TaskBoard（`src/core/runtime/`）
`file:///workspace/apps/agents-cli/src/core/runtime/canvas-subscription.ts` · `task-board.ts`
- `subscribeToCanvasMutations(input)` — Redis subscribe `canvas:flow:<flowId>:mutation`；对其他 session 的消息调 `TaskBoard.recordExternalCanvasMutation`。
- `const TaskBoard` 单例 — `type TaskBoardEntry = {taskId, agentType, status, currentTool?, lastSummary?, canvasMutations, startedAt, updatedAt}`。方法：`register`/`recordCanvasMutation`/`recordTool`/`markFinished`/`get`/`snapshot`/`getCanvasMutationCursor`/`hasCanvasChangesSince`/`recordExternalCanvasMutation`。模块级 state：`entries: Map`、`insertionOrder: string[]`、`canvasMutationCounter: number`。

### Tasks（`src/core/tasks/store.ts`）
- `type TaskStatus = "pending"|"in_progress"|"completed"|"failed"|"blocked"`。
- `class TaskStore` — 文件支撑于 `<dir>/task_NNNN.json`。方法：`create`/`get`/`list`/`update`（自动管 blockedBy/blocks 反向边、状态转换）/`renderBoard`/`listClaimable({workspaceLane?})`/`claim(taskId, {owner, workspaceLane?})`/`claimNextAvailable`。完成时自动清依赖。

### Terminal（`src/core/terminal/session-manager.ts`）
- `class TerminalSessionManager` — 内存 session Map。`execCommand(request)` spawn `/bin/sh -lc command`，捕 stdout/stderr（`MAX_BUFFER_CHARS = 1_000_000`），支持 `write_stdin`，`waitForDelta(session, timeoutMs)` 带 waiter Set。返回 `ExecResponse`（`chunk_id`/`wall_time_seconds`/`output`/`original_token_count`/可选 `exit_code`/`session_id`）。

### Background（`src/core/background/manager.ts`）
- `class BackgroundTaskManager` — rootDir 含 `tasks/`/`notifications/`/`output/` 子目录。`start(input)` spawn `/bin/sh -lc command` detached，pipe stdout/stderr 到 output log。`get`/`list`/`readOutput(taskId, limit)`/`drainNotifications(audience)`/`emitAgentNotification(notification)`。子进程关闭时写针对 `requestedBy` 的 notification JSON。

### Logs（`src/core/logs/world-logger.ts`）
- `class WorldLogger` — 到 `worldApiUrl` 的 JSON-RPC 客户端。方法：`start()`（process.upsert）、`updateStatus(status)`、`log(type, content)`（type：stdout/stderr/event/json_patch/session_id/ready/finished）。内容上限 10000 字符。

### Workspace-context（`src/core/workspace-context/assembler.ts`）
- `resolveWorkspaceContext(params)` — 从 `PERSONA_CONTEXT_FILES = ["IDENTITY.md", "SOUL.md"]` 与 `ROOT_CONTEXT_FILES = ["AGENTS.md", "PROJECT.md", "RULES.md", "STYLE.md", "CHARACTERS.md", "STORY_STATE.md", "TOOLS.md"]` 加 `.agents/context/*.md` 目录收集候选路径。`maxCharsPerFile=3000`、`maxTotalChars=12000`。构建 `EvidenceBundle[]`（`kind:"persona"|"workspace_rule"`）。

## 7.6 LLM 适配层（`src/llm/`）

LLM 层把 4 个 provider 协议抽象到一个 `LLMAdapter` 接口背后，并对每次 wire call 做可选分布式 tracing。

### `adapter.ts`
- `interface LLMAdapter { call(request: LLMRequest): Promise<LLMResponse> }` — 所有 client 实现的单一契约。

### `client.ts` — OpenAI Chat 与 Responses
- `class LLMClient implements LLMAdapter` — 支持 `chat` 与 `responses` API 风格。用 `wireTraceFetch`。含 `LlmRequestSummary` 诊断。经 `fetchInlineMediaData` + `shouldInlineForCloudModel` 处理 inline media。检测 unsupported Responses hosted output（`llm_unsupported_responses_output`）。

### `anthropic-client.ts`
- `class AnthropicClient implements LLMAdapter` — post 到 `buildAnthropicMessagesUrl(apiBaseUrl)`，带 `x-api-key` 与 `anthropic-version: 2023-06-01`。构建 `AnthropicContentBlock` 数组（text/image/tool_use/tool_result）。image source 支持 `base64` 与 `url`。

### `gemini-client.ts`
- `class GeminiClient implements LLMAdapter` — post 到 `buildGenerateContentUrl(apiBaseUrl, model)`。构建 `GeminiPart[]`（text/inlineData/functionCall/functionResponse）带 `systemInstruction` part。`MAX_INLINE_BYTES` env 可配最高 80MB。`GENERATE_CONTENT_TIMEOUT_MS` 默认 90s、max 600s。

### `inline-media.ts`
- `ALLOWED_INLINE_IMAGE_MIME = {image/jpeg, image/png, image/webp, image/gif, image/heic, image/heif}`、`ALLOWED_INLINE_VIDEO_MIME = {video/mp4, video/webm}`。用 `@napi-rs/canvas` 缩放（`IMAGE_FIT_MAX_EDGE = 4096`、`IMAGE_FIT_JPEG_QUALITY = 82`）。Inline media cache（64 条、10min TTL）。

### `payload-redaction.ts`
- `redactInlineMediaData(value)` — 递归把 `data:image|video/...;base64,...` 替换为 `[redacted base64Chars=N]`。

### `video-input.ts`
- `NATIVE_VIDEO_INPUT_PROTOCOLS = new Set(["google-v1beta"])` — 仅 Gemini 支持完整原生视频输入。
- `supportsNativeVideoInputProtocol(protocol)` — 谓词。
- `createNativeVideoInputUnsupportedError(protocol)` — 带"frame extraction fallback is disabled"明确消息的 error。

### `wire-trace-fetch.ts`
- `wireTraceFetch(clientKind, url, init)` — `fetch` 包装，当 `TRACE_CAPTURE` env 设置且 `AsyncLocalStorage` trace context 绑定时激活。立即发 `llm.request`，调用后发 `llm.response`。对 SSE 流，tee `response.body`，后台处理 trace 分支（`processStreamInBackground`），返回另一分支给 caller。敏感 header（`authorization`/`x-api-key`/`cookie` 等）经 `headersToRecordForTrace` 脱敏。body 经 JSON parse 与 `redactInlineMediaData` 脱敏。
- `waitForTraceBackgroundWorkForTests()` — 排空后台流处理 promise（测试 helper）。
- `WireTraceClientKind = "responses"|"openai-chat"|"gemini"|"anthropic"`。

## 7.7 运行时层（`src/runtime/`）

### `runtime.ts` — Bootstrap
`file:///workspace/apps/agents-cli/src/runtime/runtime.ts`
- `createAssistantRuntimeBase(input)` — bootstrap。设 `systemOverride = buildRuntimeSystemOverride(harness)`、加载 agent definition、创建 `ToolRegistry`、`HookRegistry`（注册 `createFileTraceHook` 总是、`createWireTraceHook` 若 `TRACE_CAPTURE`）。注册 **Layer A 工具**：`TodoWrite`、`task_*`、`Skill`、`canvas_list_attempts`、`ask_user`、`component_reference_search`、`icon_search`、`font_recommendation_search`、`web_asset_search`、`web_asset_public_search`、`web_generation_retrieval_prepare`、`web_generation_codegen_prepare`、`webhero_debug_resume_plan`、`retrieval_record_get/list`、`canvas_read_node_media_for_context`、`task_board_read`、`Agent`。然后调 `registerHarnessSpecificTools`（canvas 加 memory 工具）。创建 `LLMClient`、`AgentRunner`、`Agent` 工具。
- `AssistantRuntime` 类型暴露：`run`、`shutdown`、`createToolContextMeta`、session store helper、`listSessions`。`run()` 接 `eventSink` 发 `run.started`/`text.delta`/`tool.started`/`turn.completed`/`tool.completed`/`todo.updated`/`run.completed`/`run.failed`。

### `canvas-runtime.ts`
- `createCanvasRuntime(input)` — 用 `harness:"canvas"` 调 `createAssistantRuntimeBase` 并注册 `createMemoryTools(memoryRoot)`。

### `canvas-tool-set.ts` — 双层工具目录
`file:///workspace/apps/agents-cli/src/runtime/canvas-tool-set.ts`
- `LOCAL_CANVAS_TOOLS` — 22 个静态工具（TodoWrite、task_*、Skill、ask_user、search、Agent 等）。
- `KNOWN_REMOTE_CANVAS_TOOLS` — 35+ canvas 工具，由 hono-api per-request 注入（`canvas_flow_*`、`canvas_image/video_*`、`canvas_create_*`、`canvas_webhero_*` 等）。
- `CANVAS_ROOT_AGENT_DENIED_TOOLS` — 10 个工具保留给 subagent（canvas_evaluate_node_read_media、canvas_image/video_*、canvas_video_concat_to_canvas、canvas_webhero_code_*）。
- `isCanvasRootAgentDeniedTool(name)`。

### `channel.ts` — 通道策略
- `type RuntimeChannelKind = "cli"|"tui"|"http"|"shell"`、`RuntimeChannelTransport = "interactive"|"request_response"|"stream"`。
- `deriveRuntimeChannelPolicy(channel)`、`readRuntimeChannelDescriptor(meta)`、`buildRuntimeChannelSystemFragment(channel)`。

### `events.ts` — Run 事件流
- `RuntimeRunEvent` discriminated union：`run.started`、`text.delta`、`tool.started`、`todo.updated`、`turn.completed`、`tool.completed`、`run.completed`、`run.failed`、`subagent.status`。
- `type RuntimeRunEventSink = (event) => void | Promise<void>`。
- `AgentScope` — `{agentId, agentType, agentDepth, parentToolCallId}`。

### `skills.ts` — Skills 目录发现
- `resolveSkillsDirs(cwd, workspaceRoot, configuredSkillsDir)` — 候选：configured（cwd 相对）、`cwd/skills`、discovered workspace skills 目录（递归，忽略 `.git/.next/dist/build/node_modules`）、bundled module skills、可选 `~/.agents/skills`（若 `AGENTS_INCLUDE_GLOBAL_SKILLS`）。

### `profile.ts`
- `buildRuntimeSystemOverride(harness)` — 委托到 `buildHarnessSystemOverride`。重导出 `AgentHarnessName`。

### `trace-context.ts` — AsyncLocalStorage trace 传播
- `interface TraceRunContext = {runId, rootRunId, sessionId, parentRunId?, depth, seq}`。
- `traceContext = {current, run, nextSeq, bindToRun}` — `AsyncLocalStorage<TraceRunContext>`，使 wire-trace fetch 无需显式 threading 即可把 `llmCallId` 归属到正确 run。

### `trace-events.ts` / `trace-bundle-store.ts` / `trace-migrate.ts`
配套模块 — `LlmRequestPayload`/`LlmResponsePayload`/`TracePayloadRef` 类型在 `trace-events.ts` 定义；bundle store 持久化 trace record；`trace-migrate.ts` 驱动 `trace:migrate` 脚本。详见 [09-trace-viewer.md](./09-trace-viewer.md) 的「生产者」一节。

## 7.8 HTTP Server 与类型

### `http-server.ts`
`file:///workspace/apps/agents-cli/src/server/http-server.ts`
- `startAgentsHttpServer(input, options)` — HTTP 入口。请求体 `AgentsChatRequest` 含：`prompt`、`stream`、`diagnosticContext`、`canvasCapabilityManifest`、`generationContract`、`model`/`llmApiKey`/`llmApiBaseUrl`/`llmModel`/`llmApiProtocol`、`multimodalCreds`、`referenceImages`、`assetInputs`、`referenceImageSlots`、`requiredSkills`、`allowedTools`、`allowedSubagentTypes`、`resourceWhitelist`、`maxTurns`、`compactPrelude`、`sessionId`、`userId`、`resetSession`。用 Redis 做 canvas mutation 订阅。

### `types/index.ts`
`file:///workspace/apps/agents-cli/src/types/index.ts`
- `Message`、`ToolDefinition`（带 `effects`/`permission`/`provider`/`scope`）、`ToolCall`。
- `CapabilityGrant`、`CapabilityBudget`。
- `ContextSourceKind`、`ContextDiagnostics`。
- `CapabilityProviderKind = "local"|"remote"|"mcp"|"skill"`。
- `ToolPolicyDecision`、`ToolPolicySummary`。
- `AgentDefinition`（带 `modelPolicy`/`modelProvider`/`useMultimodalSlot`/`requiresNativeVideoInput`/`minimalSystemPrompt`）。
- `EvidenceBundle`、`RunEnvelope`。
- `ToolResult`（带 `isError`/`errorMessage`/`payload.structuredOutput`）。
- `AgentConfig`、`LLMRequest`、`LLMResponse`。

## 7.9 Skills 目录（`apps/agents-cli/skills/`）

skills 目录含**约 50 个 skill**，组织为 6 个功能类别。每个 skill 是一个带 frontmatter（`name`/`description`）的 `SKILL.md` + 可选 `assets/`/`references/`/`scripts/`/`agents/openai.yaml` 的目录。

**类别与成员**

1. **canvas-***（11 个 skill）— 画布原生工作流与资产生产：`canvas-brand-web-design`、`canvas-demo-patterns`、`canvas-design-to-web`、`canvas-image-reference-to-code`、`canvas-long-video-production`、`canvas-public-chat`、`canvas-replicate`、`canvas-video-prompting`、`canvas-visual-focus`、`canvas-workflow-orchestrator`。
2. **flova-***（33 个 skill）— Flova 品牌生产线视频 skill，每个带 `agents/openai.yaml`。例：`flova-action-previs-video`、`flova-aesthetic-style-routes`、`flova-anime-crossover-production`、`flova-cinematic-lighting-planner`、`flova-product-commercial-short`、`flova-music-mv-production`、`flova-east-asian-arthouse-short`、`flova-wool-felt-animation` 等。
3. **storyboard-***（3 个）— 预制作规划：`storyboard-image-production`、`storyboard-script-writer`、`storyboard-visual-assets`。
4. **cognitive-memory**（1 个，含 `assets/templates/`、`references/`、`scripts/`）— 长期分层记忆管理。文档化 `memory_save/search/forget/reflect/reflect_commit` 工具契约、5 个 memory store tier（core/episodic/semantic/procedural/vault）、写/搜/忘/反思规范。含模板文件（`IDENTITY.md`、`MEMORY.md`、`SOUL.md` 等）、参考文档、init/upgrade 脚本。带 `UPGRADE.md` 版本化。
5. **creative-video-production**（1 个，含 `agents/openai.yaml`）— 轻量路由与 SOP 合并层，分类创作任务并派发到下游生产 skill（storyboard、visual assets、video prompting、replicate、prompt specialist）。30s+ 或多 clip 连续生产时委派给 `canvas-long-video-production`。
6. **aesthetic-audit**（1 个）— 商业级视觉/UX 审计。强制 5 段结构：(1) 一句话结论、(2) P0/P1/P2 问题列表（现象-影响-原因假设-修改建议）、(3) style tokens（字体/间距/色彩/圆角/阴影/栅格）、(4) Quick wins（3-7）、(5) 源码级文件路径修改。

## 7.10 Agent 定义与脚本

### `agent-definitions/canvas.json`
`file:///workspace/apps/agents-cli/agent-definitions/canvas.json`

子智能体定义数组（`resolveAgentDefinitionFiles` 查找：shipped `DEFINITIONS_DIR`、`workspaceRoot/.agents/agent-definitions/`、`workspaceRoot/agent-definitions/`、`cwd/agent-definitions/`）：

- **`explore`** — 只读事实采集（8 maxTurns、禁 `Agent`）。
- **`plan`** — 纯综合规划器（6 maxTurns、仅 `Skill` 工具）。
- **`media`** — 单相媒体生产（30 maxTurns；有 `canvas_image/video_*` 工具；视频固定 720p；无 resolution/seed/returnLastFrame）。
- **`webhero_asset_generator`** — 单 preview/slot web asset 生成（10 maxTurns、900000ms 超时）。
- **`critic`** — 多模态评估器（4 maxTurns、180000ms、`useMultimodalSlot:true`、`minimalSystemPrompt:true`）。
- **`codegen`** — WebHero section-draft 编排器（有 `Agent` 工具用于 `section_codegen` 派发）。
- 额外：`section_codegen` 等。

每个定义支持 `normalizeAgentDefinition` schema：`name`、`description`、`prompt`、`tools`、`disallowedTools`、`isReadOnly`、`background`、`maxTurns`、`timeoutMs`、`modelPolicy`、`model`、`modelProvider`、`useMultimodalSlot`、`requiresNativeVideoInput`、`minimalSystemPrompt`。

### scripts/ 与 `emp_code/scrape/`
- `file:///workspace/apps/agents-cli/scripts/` — 经 `package.json` 暴露的运维脚本（`trace:migrate`、`diagnose:llm`、`validate:agent-defs`）。
- `file:///workspace/apps/agents-cli/emp_code/scrape/` — 经验性抓取辅助（`component_card_index.py` 等，次级于运行时架构）。

## 7.11 架构综合（跨切面模式）

1. **双层工具目录** — Layer A（22 个本地工具，`runtime.ts` 静态注册）+ Layer B（35+ 远端 canvas 工具，由 `hono-api` per-request 经 `canvasCapabilityManifest` 注入）。两者经 `resolveCapabilityPlane` 合并，重名抛错。`KNOWN_REMOTE_CANVAS_TOOLS` 文档化远端契约；`CANVAS_ROOT_AGENT_DENIED_TOOLS` 保留部分 canvas 工具仅 subagent 可用。
2. **capability plane → policy engine → executor 管线** — 每次工具调用经 `evaluateToolPolicy` 门控，检查 capability grant（`readableRoots`/`writableRoots`/`network`/`budgets`/`tools`）、destructive effect、shell 特定 path 策略，然后到 `ToolExecutor.execute`（用 canonical-text-write 准备/确认包裹）。
3. **预算受限 turn 循环带压缩恢复** — `AgentRunner.run` 每 turn 消耗一个 `IterationBudget`（父 max 24、子 max 12、env 可覆盖），inject 背景/任务板/flow 状态刷新，然后 `executeAgentTurn`。turn engine 跑 preflight compaction，`shouldRetryWithCompaction` 时跑 recovery compaction。`renderBudgetNoticeIfAny` 把 notice/critical 阈值作为 HTML 注释塞进工具输出。
4. **多 provider LLM 带原生 fetch + wire tracing** — 4 协议（`openai-chat`/`openai-responses`/`google-v1beta`/`anthropic-messages`）全经 `wireTraceFetch` 调原生 HTTP，未设 `TRACE_CAPTURE` 或未绑 `traceContext`（AsyncLocalStorage）时为 no-op。tracing tee SSE 流、脱敏敏感 header 与 base64 media、发 `llm.request`/`llm.response` payload。
5. **分层记忆 + 反思工作流** — 5 store 带加权 decay（`vault:10` 基本永久；`episodic:0.8` 衰减最快）。`syncLayeredMemory` 写 session rollup 与跨 session candidate run；`consolidateMemoryCandidates` 按 SHA1 指纹分组。`prepareReflection`/`commitReflection` 提供 human-in-the-loop reward/reflection 写路径。
6. **经 `SubagentContext` 子智能体隔离** — 每个子智能体获全新 `ToolRuntimeState`、`createSubagentBudget`、可选 `forkHistory` 父消息、父链或独立 abort signal。canvas mutation 回记到单例 `TaskBoard`，后者也经 Redis pubsub 接收外部 mutation。
7. **带沙箱与 shadow 检测的 Skills loader** — frontmatter 解析的 `SKILL.md` 经多目录解析（`resolveSkillsDirs`）加载；resource 读沙箱化（拒绝对路径、`\0`、`..` 遍历）；`listShadowedSkills` 报告重复，使后目录不会静默覆盖前目录。
8. **harness-aware persona override** — `buildHarnessSystemOverride("canvas")` 重写 root persona：禁 shell/fs/git、强制中文输出、所有输出经 `canvas_create_text_node`、media/critic 工作委派给 subagent — 无需 fork 运行时即把通用 orchestrator 变为画布原生 agent。
9. **channel-aware transport** — `RuntimeChannelKind`（`cli|tui|http|shell`）与 `RuntimeChannelTransport`（`interactive|request_response|stream`）经 `deriveRuntimeChannelPolicy` 驱动响应风格与事件 transport，HTTP server 接受 per-request 的 model、凭证、multimodal slot 凭证、allowed tools、required skills 覆盖。
10. **幂等媒体生成跟踪** — `getCanvasLayoutSlotKey` 产生稳定 slot key；`recordCanvasGenerationAttempt`/`recordCanvasGenerationWaitResult` 维护 per-nodeId attempt 历史（`submitted|completed|failed|timed_out`）；`readFinishBlockDecision` 在仍有未决 canonical text artifact 或 pending media attempt 时阻运行终止。

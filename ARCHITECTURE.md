# agents-cli Python 复刻架构文档

> 本文档基于 [`apps/agents-cli/src/`](apps/agents-cli/src) 的实际源码结构归纳,作为用 Python 复刻 agent-cli 的实现参考。原 TS 项目按 **"契约/类型 → 核心引擎 → 运行时装配 → 对外接入"** 的方向分层,Python 版保持同样的依赖方向(上层依赖下层,下层不反向引用上层)。

---

## 一、总体分层模型(自底向上)

```
┌─────────────────────────────────────────────────────────────┐
│  L5  接入层 (entry)        cli / server                      │
├─────────────────────────────────────────────────────────────┤
│  L4  运行时装配层 (runtime)  把 L2/L3 组装成可运行的 Runtime │
├─────────────────────────────────────────────────────────────┤
│  L3  外设层 (peripherals)   llm / hooks / logs / terminal    │
├─────────────────────────────────────────────────────────────┤
│  L2  核心引擎层 (core)      agent-loop / tools / skills /    │
│                             memory / subagent / policy /     │
│                             context / planner / tasks        │
├─────────────────────────────────────────────────────────────┤
│  L1  契约层 (contracts)     types / schemas                  │
└─────────────────────────────────────────────────────────────┘
```

**依赖规则**:`L5 → L4 → L3/L2 → L1`。L1 不引用任何上层;L2 不引用 L4/L5;L4 装配 L2+L3;L5 只依赖 L4。

---

## 二、各层职责边界与包划分

### L1 · 契约层 `agents_cli.contracts`

**职责**:定义全局共享的数据类型与协议 Schema,零业务逻辑、零 I/O。对应原 [`src/types/index.ts`](apps/agents-cli/src/types/index.ts) 与 [`src/contracts/`](apps/agents-cli/src/contracts)。

| Python 子模块 | 对应 TS 源 | 功能 |
| --- | --- | --- |
| `contracts/types.py` | `types/index.ts` | `Message` / `ToolCall` / `ToolDefinition` / `ToolResult` / `AgentConfig` / `CapabilityGrant` / `CapabilityBudget` / `RunEnvelope` / `LLMRequest` / `LLMResponse` 等核心 dataclass / pydantic 模型 |
| `contracts/tool_policy.py` | `types/index.ts` | `ToolPolicyVerdict` / `ToolPolicyDecision` / `ToolPolicySummary` |
| `contracts/capability.py` | `types/index.ts` | `CapabilityProviderKind` / `CapabilitySnapshot` / `ContextSourceKind` / `ContextDiagnostics` |
| `contracts/agent_definition.py` | `types/index.ts` | `AgentDefinition` / `AgentDefinitionModelPolicy` / `AgentDefinitionModelProvider` |
| `contracts/generation_contract.py` | `contracts/generation-contract.ts` | 生成约束契约 `GenerationContract`(version / fixedConstraints / editableVariable / forbiddenChanges / approvedKeyframeId) |
| `contracts/evidence.py` | `contracts/webhero-evidence-contract.ts` | `EvidenceBundle` 证据包契约 |

**实现要点**:全部用 pydantic v2 BaseModel;字段名与 TS 保持一致(便于对接 hono-api)。

---

### L2 · 核心引擎层 `agents_cli.core`

**职责**:Agent 的"大脑"——配置、上下文装配、Agent Loop、工具体系、技能、记忆、子代理、策略、规划。对应原 [`src/core/`](apps/agents-cli/src/core)。

#### 2.1 配置 `core.config`
对应 [`core/config.ts`](apps/agents-cli/src/core/config.ts)。
- `AgentConfig` 默认值常量(参考 [config.ts L10-28](apps/agents-cli/src/core/config.ts#L10-L28))
- `load_config(cwd)`:四层合并 **默认 → 全局 `~/.agents/agents.config.json` → 项目 `agents.config.json` → 环境变量**
- `load_serve_config(cwd)` / `write_global_config(config)` / `get_agents_home_dir()` / `resolve_workspace_root(cwd)`
- `normalize_api_base_url()` / `normalize_max_allowed_tools()`

#### 2.2 上下文装配 `core.context`
对应 [`core/context-pipeline.ts`](apps/agents-cli/src/core/context-pipeline.ts)、[`core/context-source-providers.ts`](apps/agents-cli/src/core/context-source-providers.ts)、[`core/workspace-context/`](apps/agents-cli/src/core/workspace-context)。
- `context/pipeline.py`:`resolve_agent_run_context()` —— 装配 system prompt 的多源片段(persona / workspace_rules / system_snapshot / memory / generation_contract / capability),每个源有 `budgetChars`,超限截断并产出 `ContextDiagnostics`
- `context/workspace_assembler.py`:读取 `AGENTS.md` / `PROJECT.md` / `RULES.md` / `STYLE.md` / `IDENTITY.md` 等约定文件,默认单文件 3000 字符、总 12000 字符
- `context/system_snapshot.py`:`build_system_snapshot()` 运行环境快照
- `context/model_context_sanitizer.py`:送给模型前的内容脱敏
- `context/message_compaction.py` / `context/message_limits.py`:消息裁剪与压缩

#### 2.3 Agent 主循环 `core.agent_loop`
对应 [`core/agent-loop.ts`](apps/agents-cli/src/core/agent-loop.ts)。**这是最核心的模块**。
- `AgentRunner` 类:`run(prompt, options) -> str`
- `build_client_for_creds(config, creds)`:按 `apiProtocol` 选择 LLM 适配器(参考 [agent-loop.ts L28-62](apps/agents-cli/src/core/agent-loop.ts#L28-L62))
- `execute_agent_turn()`(实现在 [`core/turn-engine.ts`](apps/agents-cli/src/core/turn-engine.ts)):单轮 plan→act→report
- `finalize_run_result()` / `report_run_error()`(见 [`core/finish-policy.ts`](apps/agents-cli/src/core/finish-policy.ts))
- 预算控制 [`core/budget.ts`](apps/agents-cli/src/core/budget.ts):`IterationBudget`
- 与 `TaskBoard` / `VisionQueue` / `GenerationAttempt` 联动

#### 2.4 工具体系 `core.tools`
对应 [`core/tools/`](apps/agents-cli/src/core/tools)。这是最大的一块,需要再分子包。

| Python 子模块 | 对应 TS 源 | 功能 |
| --- | --- | --- |
| `tools/registry.py` | `tools/registry.ts` | `ToolRegistry` / `ToolHandler` / `ToolContext` / `ToolRuntimeState`(缓存、guard、checkpoint、budget、visionQueue、attempts) |
| `tools/policy.py` | `tools/shell-policy.ts` + `core/policy-engine.ts` + `core/tool-policy.ts` | 工具策略引擎 `evaluate_tool_policy()` / `record_policy_decision()`,特权工具白名单(bash/write_file/edit_file 等) |
| `tools/catalog.py` | `core/tool-catalog.ts` | `ToolCatalog` / `ToolExecutor`:把 registry 转成模型可见的 tool 列表并执行 |
| `tools/batch.py` | `core/tool-batch-summary.ts` | 批量工具调用切分(按 `isConcurrencySafe` 串/并行) |
| `tools/canvas/` | `canvas-attempts.ts` / `canvas-checkpoint.ts` / `canvas-list-attempts.ts` / `canvas-media-context.ts` | 画布相关工具(MVP 可空,接 JarvisHub 画布时才实现) |
| `tools/web/` | `web-asset-search.ts` / `web-generation-codegen.ts` / `web-generation-retrieval.ts` / `webhero-debug-resume.ts` | Web 生成相关工具 |
| `tools/memory.py` | `tools/memory.ts` / `tools/memory-sync.ts` | `memory_save` / `memory_search` |
| `tools/tasks.py` | `tools/tasks.ts` | `task_create` / `task_update` / `task_get` / `task_list` / `task_claim` |
| `tools/todo.py` | `tools/todo.ts` | `TodoWrite` 工具 |
| `tools/skill.py` | `tools/skill.ts` | `Skill` 工具:按名加载技能正文注入上下文 |
| `tools/agent.py` | `tools/agent-tool.ts` | `Agent` 工具:派发 subagent |
| `tools/ask_user.py` | `tools/ask-user.ts` | `ask_user` 工具(返回 `AskUserToolPrompt`) |
| `tools/remote.py` | `tools/remote.ts` | 远程工具(由 hono-api 动态注入的 Layer B 工具) |
| `tools/model_facing.py` | `tools/model-facing-tool-result.ts` | 把 ToolResult 转成模型可见内容 |
| `tools/cache.py` | `tools/cache.ts` | readFile/bash 缓存 |
| `tools/vision_queue.py` | `tools/vision-queue.ts` | 多模态视觉队列 |

#### 2.5 技能 `core.skills`
对应 [`core/skills/loader.ts`](apps/agents-cli/src/core/skills/loader.ts)。
- `SkillLoader`:扫描 `skills/*/SKILL.md`,解析 frontmatter(name/description)+ 正文
- 多目录加载 + 同名 shadow 检测 + `load_errors` 收集
- `get(name) -> Skill` / `reload()` / `assert_no_load_errors()`

#### 2.6 记忆 `core.memory`
对应 [`core/memory/`](apps/agents-cli/src/core/memory)。
- `memory/session.py`:`SessionStore` / `load_session_messages` / `save_session_messages` / `list_session_summaries` —— JSONL 持久化到 `memoryDir/sessions/`,带 `_index.json`
- `memory/layered.py`:`build_memory_prompt_fragment()` / `resolve_memory_root()`
- `memory/extractor.py`:`extract_memory_insights()` 从对话抽取记忆
- `memory/store.py`:键值存储

#### 2.7 子代理 `core.subagent`
对应 [`core/subagent/`](apps/agents-cli/src/core/subagent)。
- `subagent/definitions.py`:`load_agent_definitions()` 加载 `agent-definitions/*.json`(参考 [`agent-definitions/canvas.json`](apps/agents-cli/agent-definitions/canvas.json))
- `subagent/runner.py`:`SubagentRunner` —— 派发独立子任务,继承父 LLM creds,受 `maxSubagentDepth` 限制
- `subagent/context.py`:`create_subagent_context()` / `AbortStrategy`
- `subagent/types.py`:`get_system_prompt_for_agent()` / `get_tools_for_agent()`

#### 2.8 策略与门控 `core.policy`
对应 [`core/policy-engine.ts`](apps/agents-cli/src/core/policy-engine.ts)、[`core/tool-policy.ts`](apps/agents-cli/src/core/tool-policy.ts)、[`core/capability-plane.ts`](apps/agents-cli/src/core/capability-plane.ts)、[`core/capability-resolver.ts`](apps/agents-cli/src/core/capability-resolver.ts)、[`core/repo-knowledge-policy.ts`](apps/agents-cli/src/core/repo-knowledge-policy.ts)、[`core/webhero-stage-precondition.ts`](apps/agents-cli/src/core/webhero-stage-precondition.ts)。
- `policy/engine.py`:工具策略评估
- `policy/capability.py`:`build_capability_grant()` / `build_run_envelope()` / `read_capability_grant()`
- `policy/precondition.py`:阶段前置条件校验(如 WebHero stage)

#### 2.9 规划与任务 `core.planner` + `core.tasks`
对应 [`core/planner/todo.ts`](apps/agents-cli/src/core/planner/todo.ts)、[`core/tasks/store.ts`](apps/agents-cli/src/core/tasks/store.ts)、[`core/runtime/task-board.ts`](apps/agents-cli/src/core/runtime/task-board.ts)。
- `planner/todo.py`:`TodoManager` —— 里程碑 checklist
- `tasks/store.py`:`TaskStore` 持久化任务图到 `.agents/runtime/tasks/`
- `runtime/task_board.py`:画布任务看板(MVP 可空)

#### 2.10 其他核心
- `core/background/manager.py`(对应 [`core/background/manager.ts`](apps/agents-cli/src/core/background/manager.ts)):后台任务管理
- `core/canonical_text.py`(对应 [`core/canonical-text-artifacts.ts`](apps/agents-cli/src/core/canonical-text-artifacts.ts)):权威文本工件(`@agent-output:<outputKey>`)
- `core/tool_call_trace.py`(对应 [`core/tool-call-trace.ts`](apps/agents-cli/src/core/tool-call-trace.ts))
- `core/session/session_engine.py`(对应 [`core/session/session-engine.ts`](apps/agents-cli/src/core/session/session-engine.ts))
- `core/root_persona.py`(对应 [`core/root-persona.ts`](apps/agents-cli/src/core/root-persona.ts)):`DEFAULT_ROOT_PERSONA_INTRO` / `build_harness_system_override(harness)`

---

### L3 · 外设层 `agents_cli.peripherals`

**职责**:与外部系统交互的可替换适配器。L2 通过抽象接口依赖它们,不绑定具体实现。对应原 [`src/llm/`](apps/agents-cli/src/llm)、[`src/core/hooks/`](apps/agents-cli/src/core/hooks)、[`src/core/logs/`](apps/agents-cli/src/core/logs)、[`src/core/terminal/`](apps/agents-cli/src/core/terminal)。

#### 3.1 LLM 适配 `peripherals.llm`
对应 [`src/llm/`](apps/agents-cli/src/llm)。
- `llm/base.py`(对应 [`llm/adapter.ts`](apps/agents-cli/src/llm/adapter.ts)):`LLMAdapter` 抽象基类 `async call(request: LLMRequest) -> LLMResponse`
- `llm/openai_client.py`(对应 [`llm/client.ts`](apps/agents-cli/src/llm/client.ts)):OpenAI 兼容(chat / responses 两种 apiStyle)
- `llm/anthropic_client.py`(对应 [`llm/anthropic-client.ts`](apps/agents-cli/src/llm/anthropic-client.ts)):Anthropic Messages API
- `llm/gemini_client.py`(对应 [`llm/gemini-client.ts`](apps/agents-cli/src/llm/gemini-client.ts)):Google v1beta
- `llm/inline_media.py`(对应 [`llm/inline-media.ts`](apps/agents-cli/src/llm/inline-media.ts)):内联媒体(base64)
- `llm/video_input.py`(对应 [`llm/video-input.ts`](apps/agents-cli/src/llm/video-input.ts)):原生视频输入能力检测
- `llm/payload_redaction.py`(对应 [`llm/payload-redaction.ts`](apps/agents-cli/src/llm/payload-redaction.ts)):请求脱敏
- `llm/wire_trace.py`(对应 [`llm/wire-trace-fetch.ts`](apps/agents-cli/src/llm/wire-trace-fetch.ts)):线缆级 trace

**协议契约**:`AgentLlmCreds.apiProtocol ∈ {openai-chat, openai-responses, google-v1beta, anthropic-messages}`(见 [agent-loop.ts L15-26](apps/agents-cli/src/core/agent-loop.ts#L15-L26))。

#### 3.2 钩子 `peripherals.hooks`
对应 [`src/core/hooks/`](apps/agents-cli/src/core/hooks)。
- `hooks/types.py`(对应 [`hooks/types.ts`](apps/agents-cli/src/core/hooks/types.ts)):`AgentsHook` / `RunHookContext` / `BeforeRunHookPayload` / `AfterRunHookPayload` / `ToolCallHookPayload` / `LlmTurnTrace` / `ToolCallTrace`
- `hooks/registry.py`:`HookRegistry`
- `hooks/runner.py`:`HookRunner`
- `hooks/builtins/file_trace.py` / `hooks/builtins/wire_trace.py`:内置 trace hook

#### 3.3 日志 `peripherals.logs`
对应 [`src/core/logs/world-logger.ts`](apps/agents-cli/src/core/logs/world-logger.ts)。`WorldLogger.log(event, message)`。

#### 3.4 终端 `peripherals.terminal`
对应 [`src/core/terminal/session-manager.ts`](apps/agents-cli/src/core/terminal/session-manager.ts)。`TerminalSessionManager` —— 持久化 shell 会话。

---

### L4 · 运行时装配层 `agents_cli.runtime`

**职责**:把 L2 的各个组件按 harness 类型装配成一个可运行的 `AssistantRuntime` 对象,对外暴露统一接口。对应原 [`src/runtime/`](apps/agents-cli/src/runtime)。

| Python 子模块 | 对应 TS 源 | 功能 |
| --- | --- | --- |
| `runtime/runtime.py` | `runtime/runtime.ts` | `create_assistant_runtime_base()` —— 装配 registry / hookRegistry / skills / taskStore / backgroundTaskManager / terminalSessionManager / capabilityGrant;`AssistantRuntime` 数据类(cwd/config/harness/skills/runner/memoryRoot/logger/systemOverride/...);`run(prompt, options)` / `shutdown(status)` |
| `runtime/canvas_runtime.py` | `runtime/canvas-runtime.ts` | `create_canvas_runtime()` —— canvas harness 工厂,注册 memory 工具,显式**不**注册 fs/shell/exec 类工具(见 [canvas-runtime.ts L11-13](apps/agents-cli/src/runtime/canvas-runtime.ts#L11-L13)) |
| `runtime/profile.py` | `runtime/profile.ts` | `build_runtime_system_override(harness)` |
| `runtime/channel.py` | `runtime/channel.ts` | `RuntimeChannelDescriptor` / `create_runtime_channel_meta()` |
| `runtime/session.py` | `runtime/session.ts` | `resolve_runtime_session_store_dir()` |
| `runtime/skills.py` | `runtime/skills.ts` | `resolve_skills_dirs(cwd, workspaceRoot, skillsDir)` |
| `runtime/events.py` | `runtime/events.ts` | `RuntimeRunEvent` 事件类型(run.started / text.delta / tool.started / tool.completed / turn.completed / run.completed / run.failed / todo.updated) |
| `runtime/trace_*.py` | `trace-bundle-store.ts` / `trace-context.ts` / `trace-events.ts` / `trace-migrate.ts` | 执行轨迹存储与迁移 |
| `runtime/todo_events.py` | `runtime/todo-events.ts` | `parse_runtime_todo_update()` |
| `runtime/canvas_subscription.py` | `runtime/canvas-subscription.ts` | `subscribe_to_canvas_mutations()`(依赖 Redis) |
| `runtime/canvas_tool_set.py` | `runtime/canvas-tool-set.ts` | `CANVAS_ROOT_AGENT_DENIED_TOOLS` 常量 |

**关键装配顺序**(参考 [runtime.ts L159-200](apps/agents-cli/src/runtime/runtime.ts#L159-L200)):
1. 加载 agent definitions
2. 新建 ToolRegistry / HookRegistry
3. 注册 Layer A 静态工具(todo/tasks/skill/ask_user/memory/各种 search)
4. 调用 `register_harness_specific_tools` 注册 harness 专属工具
5. 构造 `AgentRunner`
6. 返回 `AssistantRuntime`

---

### L5 · 接入层 `agents_cli.entry`

**职责**:进程入口,把 `AssistantRuntime` 暴露成 CLI 命令或 HTTP 服务。对应原 [`src/cli/`](apps/agents-cli/src/cli)、[`src/server/`](apps/agents-cli/src/server)。

#### 5.1 CLI `entry.cli`
对应 [`src/cli/index.ts`](apps/agents-cli/src/cli/index.ts)。用 click 实现。
- `agents init`:写 `agents.config.json` + 建 `skills/` + 建 `.agents/memory/` + `ensure_default_bootstrap_files()`
- `agents sessions --limit N`:列出最近会话
- `agents serve --host --port --token --body-limit --no-stream`:启动 HTTP 服务
- `agents skill new <name>` / `agents create-skill <name>`:scaffold `skills/<name>/SKILL.md`(含 assets/references/scripts 子目录)
- `agents global-init`:写全局配置到 `~/.agents/agents.config.json`
- 无子命令时默认 `serve`(见 [index.ts L174-176](apps/agents-cli/src/cli/index.ts#L174-L176))

#### 5.2 HTTP Server `entry.server`
对应 [`src/server/http-server.ts`](apps/agents-cli/src/server/http-server.ts)。用 FastAPI + sse-starlette。
- `AgentsChatRequest`:prompt / stream / model / llmApiKey / llmApiBaseUrl / llmModel / llmApiProtocol / multimodalCreds / referenceImages / assetInputs / generationContract / canvasCapabilityManifest / systemPrompt(见 [http-server.ts L44-80](apps/agents-cli/src/server/http-server.ts#L44-L80))
- 路由:
  - `POST /chat`:流式 SSE(`text.delta` / `tool.started` / `tool.completed` / `turn.completed` / `run.completed` / `run.failed` / `todo.updated`)
  - `GET /collab/status`:协作状态
- 鉴权:`Authorization: Bearer <token>` 或 `X-Agents-Token`
- body limit(默认 8MB)、`maxAllowedTools` 校验
- 与 Redis `subscribeToCanvasMutations` 集成(MVP 可降级)

---

## 三、层与层之间的依赖关系图

```
entry.cli ──┐
            ├──► runtime.runtime ──┬──► core.agent_loop ──┬──► core.tools.* ──► contracts
            │                      │                      ├──► core.context  ──► contracts
entry.server├──► runtime.canvas_   │                      ├──► core.skills   ──► contracts
            │     runtime          │                      ├──► core.memory   ──► contracts
            │                      ├──► core.config ──────┼──► core.subagent─► contracts
            │                      ├──► peripherals.llm ◄─┘    core.policy
            │                      ├──► peripherals.hooks     core.planner
            │                      ├──► peripherals.logs      core.tasks
            │                      └──► peripherals.terminal  core.background
            │
            └──► contracts (请求/响应模型)
```

**关键依赖约束**:
- `peripherals.llm` 被 `core.agent_loop` 依赖(`build_client_for_creds`),但通过 `LLMAdapter` 抽象接口注入,不反向
- `runtime` 是唯一的装配点,`entry` 只调用 `runtime` 暴露的 `AssistantRuntime` 接口,不直接碰 `core` 内部
- `contracts` 是所有层的公共依赖,自身不依赖任何层

---

## 四、Python 包目录骨架(建议)

```
agents-cli-py/
├── pyproject.toml
├── agents_cli/
│   ├── __init__.py
│   ├── contracts/                # L1
│   │   ├── __init__.py
│   │   ├── types.py
│   │   ├── tool_policy.py
│   │   ├── capability.py
│   │   ├── agent_definition.py
│   │   ├── generation_contract.py
│   │   └── evidence.py
│   ├── core/                     # L2
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── agent_loop.py
│   │   ├── turn_engine.py
│   │   ├── finish_policy.py
│   │   ├── budget.py
│   │   ├── canonical_text.py
│   │   ├── tool_call_trace.py
│   │   ├── root_persona.py
│   │   ├── context/
│   │   │   ├── pipeline.py
│   │   │   ├── source_providers.py
│   │   │   ├── workspace_assembler.py
│   │   │   ├── system_snapshot.py
│   │   │   ├── model_context_sanitizer.py
│   │   │   ├── message_compaction.py
│   │   │   └── message_limits.py
│   │   ├── tools/
│   │   │   ├── registry.py
│   │   │   ├── policy.py
│   │   │   ├── catalog.py
│   │   │   ├── batch.py
│   │   │   ├── cache.py
│   │   │   ├── model_facing.py
│   │   │   ├── vision_queue.py
│   │   │   ├── remote.py
│   │   │   ├── memory.py
│   │   │   ├── tasks.py
│   │   │   ├── todo.py
│   │   │   ├── skill.py
│   │   │   ├── agent.py
│   │   │   ├── ask_user.py
│   │   │   ├── canvas/          # MVP 可空
│   │   │   └── web/             # MVP 可空
│   │   ├── skills/
│   │   │   └── loader.py
│   │   ├── memory/
│   │   │   ├── session.py
│   │   │   ├── layered.py
│   │   │   ├── extractor.py
│   │   │   └── store.py
│   │   ├── subagent/
│   │   │   ├── definitions.py
│   │   │   ├── runner.py
│   │   │   ├── context.py
│   │   │   └── types.py
│   │   ├── policy/
│   │   │   ├── engine.py
│   │   │   ├── capability.py
│   │   │   └── precondition.py
│   │   ├── planner/
│   │   │   └── todo.py
│   │   ├── tasks/
│   │   │   └── store.py
│   │   ├── background/
│   │   │   └── manager.py
│   │   └── session/
│   │       └── engine.py
│   ├── peripherals/              # L3
│   │   ├── __init__.py
│   │   ├── llm/
│   │   │   ├── base.py
│   │   │   ├── openai_client.py
│   │   │   ├── anthropic_client.py
│   │   │   ├── gemini_client.py
│   │   │   ├── inline_media.py
│   │   │   ├── video_input.py
│   │   │   ├── payload_redaction.py
│   │   │   └── wire_trace.py
│   │   ├── hooks/
│   │   │   ├── types.py
│   │   │   ├── registry.py
│   │   │   ├── runner.py
│   │   │   └── builtins/
│   │   ├── logs/
│   │   │   └── world_logger.py
│   │   └── terminal/
│   │       └── session_manager.py
│   ├── runtime/                  # L4
│   │   ├── __init__.py
│   │   ├── runtime.py
│   │   ├── canvas_runtime.py
│   │   ├── profile.py
│   │   ├── channel.py
│   │   ├── session.py
│   │   ├── skills.py
│   │   ├── events.py
│   │   ├── todo_events.py
│   │   ├── canvas_subscription.py
│   │   ├── canvas_tool_set.py
│   │   └── trace/
│   │       ├── bundle_store.py
│   │       ├── context.py
│   │       ├── events.py
│   │       └── migrate.py
│   └── entry/                    # L5
│       ├── __init__.py
│       ├── cli.py
│       └── server/
│           ├── http_server.py
│           └── sse.py
├── skills/
│   └── <name>/SKILL.md
├── agent-definitions/
│   └── canvas.json
├── agents.config.example.json
└── tests/
```

---

## 五、技术栈映射(TS → Python)

| 原 TS 库 | Python 替代 | 用途 |
| --- | --- | --- |
| `commander` | `click`(或 `typer`) | CLI 框架 |
| `undici` / `fetch` | `httpx`(异步) | HTTP 客户端 |
| `node:http` | `FastAPI` + `uvicorn` | HTTP 服务 |
| SSE 流式 | `sse-starlette` / `StreamingResponse` | SSE 推送 |
| `zod` | `pydantic v2` | 数据校验 |
| `@napi-rs/canvas` | `Pillow` | 图像处理 |
| `redis` | `redis.asyncio` | Redis 客户端 |
| `node:fs` | `pathlib` | 文件系统 |
| `node:crypto` | `uuid` / `secrets` | 加密/UUID |
| ESM `.js` import | Python 包 + `pyproject.toml` | 模块系统 |

---

## 六、实现约束(给 Claude Code 的硬性规则)

```
1. 严格遵守五层依赖方向:contracts ← core ← peripherals ← runtime ← entry。
   core 不得 import runtime/entry;peripherals 不得 import core/runtime/entry
   (peripherals 只依赖 contracts)。
2. LLM 客户端必须实现 peripherals.llm.base.LLMAdapter 抽象基类,
   core.agent_loop 通过该接口调用,不直接引用具体 client 类。
3. 工具统一注册到 core.tools.registry.ToolRegistry,每个工具是
   ToolHandler(definition + async execute(args, ctx, tool_call_id))。
   harness 专属工具通过 register_harness_specific_tools 回调注入,
   不要硬编码在 runtime 里。
4. 配置四层合并顺序不可变:DEFAULT → global(~/.agents/) → project(cwd) → env。
   env 覆盖优先级最高。
5. 会话持久化用 JSONL(每行一条 Message),保存到 memoryDir/sessions/,
   配 _index.json 记录 key/updatedAt。ephemeral 消息不持久化。
6. HTTP /chat 默认流式 SSE,事件类型与 runtime.events.RuntimeRunEvent
   一一对应;Bearer/X-Agents-Token 鉴权;默认端口 8799;body limit 8MB。
7. Skills 用 frontmatter(name/description)+ 正文(目标/输入/输出/示例),
   SkillLoader 支持多目录加载和 shadow 检测。
8. Subagent 受 maxSubagentDepth 限制,继承父 LLM creds,
   通过 core.subagent.runner.SubagentRunner 派发。
9. 所有送模型的内容必须经过 model_context_sanitizer 脱敏。
10. 工具策略:特权工具(bash/write_file/edit_file/exec_command/write_stdin)
    默认 ask/deny,由 policy.engine.evaluate_tool_policy 决定。
```

---

## 七、分阶段实施建议

agent-cli 的 `core/tools/` 下有 30+ 个工具,很多跟 JarvisHub 的画布/Protocol Bridge 强耦合。一次全复刻会失控。建议分期:

1. **MVP**:`init` + `serve` + 配置加载 + 一个 OpenAI 兼容 LLM client + Agent Loop + `/chat` 流式 → 能对话
2. **记忆与技能**:session 持久化 + `sessions` 命令 + SkillLoader + `skill new`
3. **多协议 LLM**:补 Anthropic / Gemini adapter
4. **工具体系**:ToolRegistry + policy + 几个通用工具(ask_user、todo、tasks、skill、agent)
5. **按需移植**:canvas-* / web-* 等画布相关工具(只有接 JarvisHub 画布时才需要)

每期结束跑一次 `agents serve` 自测,再开下一期。

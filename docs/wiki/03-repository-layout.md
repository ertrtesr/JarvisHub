# 3. 仓库结构

JarvisHub 是一个 pnpm workspace monorepo。`pnpm-workspace.yaml` 把 `apps/*`、`packages/*`、`packages/*/*`、`tools/*` 注册为 workspace 成员。

## 3.1 顶层目录

```
/workspace
├── apps/                       # 三个主应用
│   ├── web/                    #   画布前端（Canvas State 层）
│   ├── hono-api/               #   API + Protocol Bridge 层
│   └── agents-cli/             #   Agent Runtime 层
├── packages/                   # 共享包
│   ├── canvas-layout/          #   画布自动布局算法（无依赖纯 TS）
│   └── schemas/                #   4 个编译后的 schema 契约包
│       ├── generation-contract/
│       ├── image-prompt-spec/
│       ├── image-view-controls/
│       └── webhero-evidence-contract/
├── tools/
│   └── trace-viewer/           # 智能体轨迹查看器
├── docs/                       # 文档与论文
│   ├── assets/
│   └── paper/
├── scripts/                    # 顶层脚本（dev.sh / deploy.sh / guards）
├── sql/patch/                  # Postgres 补丁迁移
├── assets/                     # 仓库 logo
├── .github/workflows/          # CI（cloudflare-deploy / quality-gate）
├── .husky/                     # pre-commit 钩子
├── README.md / README_ZH.md    # 项目说明（中英）
├── LICENSE                     # Apache-2.0
├── package.json                # workspace 根
├── pnpm-workspace.yaml         # workspace 配置
├── pnpm-lock.yaml / package-lock.json
├── .nvmrc / .pnpmrc
└── run.sh                      # 本地开发唯一入口
```

## 3.2 三个主应用

| 应用 | package name | 角色 | 端口 | 技术栈 |
| --- | --- | --- | --- | --- |
| `apps/web` | `@jarvishub/web` | Canvas State — 画布与主 UI | 5175 | Vite 5 + React 18 + `@xyflow/react` 12 + Zustand + Mantine |
| `apps/hono-api` | `@jarvishub/api` | Protocol Bridge — API + 状态转换 + 存储 | 8788 | Hono（嵌入 NestJS/Express）+ Prisma + Postgres |
| `apps/agents-cli` | `agents` | Agent Runtime — 智能体循环 + Skills/Memory/Tools | 8799 | Node ESM + ts-node + 原生 fetch LLM |

### apps/web 关键子目录
```
apps/web/src/
├── canvas/          # 画布核心（Canvas.tsx、store.ts、nodes/、edges/、utils/）
├── ai/              # CanvasService（AI 函数调用 → 画布变更）
├── api/             # API 客户端、SSE、工具事件
├── auth/            # JWT cookie + 401 拦截
├── runner/          # 节点任务执行器（DAG 调度、remote/mock）
├── flows/           # 服务端 flow 库编辑器
├── subflow/         # 子流程编辑器
├── inspector/       # 节点检视器
├── projects/        # 项目管理
├── ui/              # 面板、Chat、Memory、Model、Stats、Tour
├── config/          # 模型目录与选项
├── theme/           # Mantine 主题
└── utils/           # 通用工具
```

### apps/hono-api 关键子目录
```
apps/hono-api/
├── prisma/schema.prisma   # Prisma 数据模型
├── schema.sql             # SQLite 风格源 schema（运行时归一化为 Postgres）
├── docker-compose.yml     # 含 Postgres
├── scripts/               # 备份/迁移/种子/配置脚本
└── src/
    ├── main.ts / app.ts / app.module.ts   # 启动
    ├── config.ts / jwt.ts / trace.ts
    ├── platform/node/     # Prisma、Node 运行时、Express 适配
    ├── middleware/        # auth、error、requestTrace、devPublicBypass
    ├── modules/           # 16 个业务模块（agents/ai/apiKey/asset/auth/draft/
    │                      #   dreamina/execution/flow/internal/material/memory/
    │                      #   model-catalog/model-config/observability/project/
    │                      #   project-admin/snapshot/task/workspace）
    ├── openapi/           # OpenAPI 文档
    ├── polyfills/         # DOMParser
    ├── utils/             # brandedEnv、sse
    └── db/                # SQLite→Postgres 翻译层
```

### apps/agents-cli 关键子目录
```
apps/agents-cli/
├── package.json / tsconfig.json
├── agents.config.example.json
├── agent-definitions/canvas.json   # 子智能体定义
├── skills/                          # ~50 个内置 Skill
│   ├── canvas-*                     #   画布原生工作流
│   ├── flova-*                      #   Flova 视频生产线（含 agents/openai.yaml）
│   ├── storyboard-*                 #   分镜预制作
│   ├── cognitive-memory/            #   分层记忆管理
│   ├── creative-video-production/   #   路由/SOP 合并层
│   └── aesthetic-audit/             #   商业级视觉审计
├── scripts/                # check-llm / clean-dist / sync-global-config / validate-agent-defs / watch
├── emp_code/scrape/        # 经验性抓取
└── src/
    ├── cli/index.ts        # CLI 入口（serve / init / sessions / skill）
    ├── contracts/          # generation-contract、webhero-evidence-contract
    ├── core/               # 运行时核心
    │   ├── agent-loop.ts / turn-engine.ts / context-pipeline.ts
    │   ├── tool-catalog.ts / policy-engine.ts / capability-plane.ts
    │   ├── budget.ts / message-compaction.ts / finish-policy.ts
    │   ├── root-persona.ts / config.ts / system-snapshot.ts
    │   ├── tools/          # ~25 个工具实现
    │   ├── subagent/       # 子智能体
    │   ├── skills/loader.ts
    │   ├── memory/         # 分层记忆
    │   ├── hooks/          # 钩子注册与运行
    │   ├── planner/todo.ts
    │   ├── session/session-engine.ts
    │   ├── runtime/        # canvas-subscription、task-board
    │   ├── tasks/store.ts
    │   ├── terminal/、background/、logs/、workspace-context/
    ├── llm/                # LLM 适配层（adapter / client / anthropic / gemini / wire-trace-fetch）
    ├── runtime/            # bootstrap（runtime.ts / canvas-runtime.ts / canvas-tool-set.ts / events / trace-*）
    ├── server/http-server.ts
    └── types/index.ts
```

## 3.3 共享包

### packages/canvas-layout
6 个**无运行时依赖**的纯 TS 文件，提供画布 DAG 自动布局：
- `index.ts` — barrel
- `balancedDagLayout.ts` — rank-based 均衡布局（Kahn 拓扑排序 + 交叉最小化 + 列打包）
- `incrementalPlacement.ts` — 仅放置新增节点（不动已有节点）
- `textNodeSize.ts` — 文本节点尺寸估算（前后端一致）
- `turnAwareLayout.ts` — 按对话轮次分列布局
- `harnessOrigin.ts` — 画布节点来源（v1/v2 provenance）

> 无 `package.json`。前端用别名 `@jarvishub/canvas-layout` 导入，后端用相对路径导入（esbuild `packages:'external'` 约束）。详见 [08-shared-packages.md](./08-shared-packages.md)。

### packages/schemas
4 个**编译后**的 schema 契约包（只有 `.d.ts` + `.js`）：
- `generation-contract/` — v1 生成约束契约
- `image-prompt-spec/` — v2 结构化图像提示词
- `image-view-controls/` — 相机 + 双灯光控制
- `webhero-evidence-contract/` — WebHero 分阶段证据契约（唯一依赖 `node:crypto`）

## 3.4 工具

### tools/trace-viewer
Hono server（5781）+ Vite/React/Mantine web（5782），读取 `apps/agents-cli` 写入的 JSONL 轨迹 bundle，可视化智能体运行树。详见 [09-trace-viewer.md](./09-trace-viewer.md)。

## 3.5 其他顶层文件

| 路径 | 用途 |
| --- | --- |
| `run.sh` | 本地开发唯一入口（启动/停止/重启/DB 管理） |
| `scripts/dev.sh` | Docker Compose 启动入口 |
| `scripts/deploy.sh` | 部署脚本 |
| `scripts/guards/` | pre-commit 守卫（禁 debugger、禁 merge 冲突标记） |
| `sql/patch/` | Postgres 补丁迁移（按日期命名，只允许 INSERT/UPDATE/CREATE IF NOT EXISTS/ALTER ADD COLUMN） |
| `.nvmrc` / `.pnpmrc` | Node/pnpm 版本与配置 |
| `.github/workflows/` | CI：`cloudflare-deploy.yml`、`quality-gate.yml` |
| `.husky/pre-commit` | Git pre-commit 钩子 |

## 3.6 vendored 依赖

`vendor/ppt-master/`（由 `run.sh` 引用，仓库内可能为 submodule 或独立下载）提供 PPT Master 运行时，被 `apps/hono-api/src/modules/task/agents-tool-bridge.ppt-master-runtime.ts` 沙箱化调用。

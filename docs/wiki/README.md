# JarvisHub Code Wiki

JarvisHub 是一个 **canvas-native（画布原生）的多模态创意智能体运行框架**。它把一个可编辑的画布作为共享的项目状态，用于长时程、多步骤的创意创作（叙事媒体生成、交互式 Web 开发、演示文稿生成等）。

本 Wiki 是对仓库源码的结构化技术文档，覆盖项目整体架构、主要模块职责、关键类与函数说明、依赖关系以及运行方式。

---

## 文档导航

| # | 文档 | 内容 |
| --- | --- | --- |
| 1 | [项目总览](./01-overview.md) | JarvisHub 是什么、设计动机、技术栈、核心概念 |
| 2 | [快速开始](./02-getting-started.md) | 环境要求、一键启动、Docker、配置、服务端口 |
| 3 | [仓库结构](./03-repository-layout.md) | 顶层目录、monorepo 布局、各 app/package 职责 |
| 4 | [系统架构](./04-architecture.md) | 三层架构（Canvas State / Protocol Bridge / Agent Runtime）、跨层数据流、依赖关系图 |
| 5 | [apps/web — 画布前端](./05-web-app.md) | Vite+React 画布、节点/边类型系统、状态管理、Agent Chat 集成 |
| 6 | [apps/hono-api — 协议桥](./06-hono-api.md) | Hono+Prisma+Postgres、flow 画布图补丁引擎、task 厂商路由、WebHero/PPT Master |
| 7 | [apps/agents-cli — 智能体运行时](./07-agents-cli.md) | AgentRunner 循环、工具目录、子智能体、分层记忆、Skills、多模型 LLM |
| 8 | [packages — 共享包](./08-shared-packages.md) | canvas-layout 自动布局、4 个 schema 契约包 |
| 9 | [tools/trace-viewer — 轨迹查看器](./09-trace-viewer.md) | 智能体运行轨迹的可视化、SSE 实时追踪 |

---

## 阅读建议

- **第一次了解项目**：按 1 → 2 → 3 → 4 顺序阅读，建立整体认知。
- **想要部署/运行**：直接看 [快速开始](./02-getting-started.md)。
- **想要修改某个模块**：直接跳到对应 app 文档（5/6/7/8/9）。
- **想要理解跨层协作**：重点看 [系统架构](./04-architecture.md) 的「跨层数据流」一节。

## 约定

- 文档中所有文件引用均使用 `file:///` 绝对路径，可在 IDE 中点击跳转。
- 类名、函数名、配置项使用行内代码标记。
- 架构图使用 ASCII / 文本表示。

> 本 Wiki 基于仓库当前源码状态生成。项目仍在演进，接口与数据结构可能变化，以代码为准。

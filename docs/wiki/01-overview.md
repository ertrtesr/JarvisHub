# 1. 项目总览

## 1.1 JarvisHub 是什么

**JarvisHub** 是一个 **canvas-native（画布原生）的创意智能体运行框架（harness）**，用于长时程、多模态的创意创作。

核心理念是：**把画布作为唯一的事实来源（single source of truth）**。

与传统创意系统不同，JarvisHub 不只是把画布当作一个可视化界面，而是把画布当作：

- 人与智能体共享的工作空间；
- 智能体可以检视的外部记忆；
- 受协议约束的动作空间；
- 承载产物、依赖、版本、状态、反馈的持久化状态。

画布上的文本、参考图、角色卡、场景、分镜、图像、视频、音频、网页预览、演示幻灯片、候选方案、修订笔记，都被建模为**带类型的节点（node）与连线（edge）**。智能体在每一轮观察当前画布 → 选择一个被允许的动作 → 调用模型或工具 → 把返回的产物和证据提交回同一画布。

> 项目主页：<https://www.jarvishub.site/>
> 论文：<https://arxiv.org/pdf/2607.23588>
> 许可证：Apache-2.0

## 1.2 设计动机

现有创意系统各有缺口：

| 系统类型 | 优势 | 缺口 |
| --- | --- | --- |
| Prompt-to-output 工具 | 单个产物生成高效 | 隐藏中间决策、失败尝试、修订历史 |
| 聊天机器人智能体 | 可调用工具、多步执行 | 线性对话难以表达空间布局、依赖、版本分支、局部编辑 |
| 节点式工作流 | 暴露执行步骤 | 依赖手工编排管道，而非智能体可持续检视/修复/扩展的项目状态 |

JarvisHub 让画布成为唯一事实来源，在一张画布上完整呈现创作过程的全状态，使智能体可在跨长时程工作流中保留上下文、编排工具、利用反馈、从失败中恢复。

## 1.3 三大典型任务

| 任务 | JarvisHub 组织的创作过程 | 代表性产物 |
| --- | --- | --- |
| 叙事媒体生成 | 通过角色/场景参考、镜头规划、分镜、候选、跨镜头修订 | 角色卡、场景设计、分镜、镜头表、图像序列、视频片段、动态分镜 |
| 交互式 Web 开发 | 把设计目标/交互需求转化为布局、前端代码、渲染预览、视觉迭代 | 落地页、动态网站、Web 界面、交互原型、代码、预览 |
| 演示文稿生成 | 选择组织内容、合成图表、跨幻灯片保持叙事与视觉一致 | 学术报告、汇报、路演 deck、讲课幻灯片、解释性图表 |

## 1.4 技术栈

| 维度 | 选型 |
| --- | --- |
| 语言 | TypeScript（前端/后端/智能体）、Python（PPT Master 运行时） |
| 包管理 | pnpm 10.8.1（workspace monorepo） |
| Node 版本 | v24.15.0（`run.sh` 强制校验） |
| 前端 | Vite 5 + React 18 + `@xyflow/react` 12（React Flow）+ Zustand 4 + Mantine 7 |
| 后端 | Hono（嵌入 NestJS/Express 宿主）+ Prisma 6 + PostgreSQL |
| 缓存/消息 | Redis（画布变更 pub/sub、BullMQ 队列） |
| 对象存储 | RustFS / Cloudflare R2（S3 兼容） |
| 智能体 | 自研 harness，原生 `fetch` 调用 OpenAI / Anthropic / Gemini（无 SDK） |
| 视频/图像编辑 | `@ffmpeg/ffmpeg`（前端 wasm）、`@napi-rs/canvas`（后端图像处理） |
| 容器 | Docker / Docker Compose |

## 1.5 核心概念

### 画布（Canvas / Flow）
一个有向无环图（DAG），节点是带类型的创作产物，边表达依赖、参考、聚合关系。后端持久化表 `flows` + `flow_versions`。

### 节点类型（TaskNodeKind）
`text` / `image` / `imageEdit` / `video` / `webHero` / `pptDeck` / `character` 等，归并为 3 个 coreType（text/image/video）。

### 智能体运行时（Agent Runtime）
观察画布 → 规划 → 调用工具/Skill/Memory/Subagent → 提交观测。受 capability plane + policy engine 约束。

### 协议桥（Protocol Bridge）
暴露能力与执行授权、校验画布变更与工具动作、提交状态转换。WebHero / PPT Master 都在此层实现分阶段契约。

### Skills
可复用的创作流程，每个 skill 是一个带 frontmatter 的 `SKILL.md` + 可选资源。约 50 个内置 skill。

### Memory
5 层分层记忆：`core` / `episodic` / `semantic` / `procedural` / `vault`，带衰减评分。

### Subagent
隔离的子智能体，独立预算、独立工具集、独立上下文，结果回传父智能体。

### WebHero
Web 页面生成的分阶段证据契约：style_reference_selection → preview_generation → preview_visual_spec → asset_inventory → asset_resolution → section_codegen → merge_codegen。

### Trace
智能体运行的完整轨迹（请求/动作/观测/工具调用/画布更新），写入 JSONL bundle，由 trace-viewer 可视化。

## 1.6 项目关系

JarvisHub 构建在以下开源项目之上：
- [TapCanvas](https://github.com/anymouschina/TapCanvas) — 基础框架
- [ppt-master](https://github.com/hugohe3/ppt-master) — 演示文稿生成工作流（vendored 在 `vendor/ppt-master/`）

## 1.7 研究范围与限制

- 当前论文报告的是定性演示，而非完整基准或排行榜。
- JarvisHub 关注编排、项目状态、可追溯性。最终产物质量仍依赖外部模型与工具。
- Protocol Bridge 让动作显式、可检视、可恢复，但无法保证每个创意决策语义正确。
- 轨迹可用于分析与未来训练，但需质量过滤、用户同意、匿名化与版权审查。
- 开源运行时仍在演进，接口或数据结构可能变化。

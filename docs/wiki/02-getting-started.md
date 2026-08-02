# 2. 快速开始

## 2.1 环境要求

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| Node.js | `v24.15.0`（`run.sh` 强制校验） | 所有服务运行时 |
| pnpm | `10.8.1` | workspace 包管理 |
| Docker + Docker Compose | 任意现代版本 | 本地 PostgreSQL（默认） |
| Python | `3.10+`，需 `python-pptx` 和 `Pillow` | PPT Master 运行时 |

> `run.sh` 会自动探测可用的 Python（`python3` / `python3.13` / `python3.12` / `python3.11` / `python3.10`，含 conda/homebrew 路径），也可通过 `PPT_MASTER_PYTHON=/abs/path/python3` 显式指定。

## 2.2 一键启动（推荐）

```bash
./run.sh
```

`run.sh` 是本地开发的**唯一入口**。首次运行它会自动：

1. 安装缺失的 workspace 依赖（pnpm install，默认走 npmmirror）；
2. 启动并等待本地 PostgreSQL 容器就绪；
3. 校验 vendored 的 PPT Master 运行时完整性；
4. 选择一个兼容的 Python 可执行文件；
5. 构建 agents-cli（`tsc`）；
6. 启动 Web、API、Agents Bridge、Trace Viewer 五个服务。

启动器在前台运行并聚合各服务日志，按 `Ctrl+C` 停止。

## 2.3 Docker Compose 启动

```bash
./scripts/dev.sh docker --build
```

Docker 模式额外启动 Redis，并启动 Web、API、Agents Bridge、Trace Viewer、PostgreSQL、Redis。首次构建较慢，依赖缓存在 Docker volume 中，后续启动更快。

若 Docker Hub 拉取慢，可指定镜像源：

```bash
DOCKERHUB_REGISTRY=mirror.gcr.io/library ./scripts/dev.sh docker --build
```

停止 Docker 服务：

```bash
docker compose -f apps/hono-api/docker-compose.yml down
```

## 2.4 常用命令

```bash
./run.sh             # 完整启动
./run.sh restart     # 重建 Agents 并重启所有服务
./run.sh stop        # 停止本地服务
./run.sh --install   # 显式重跑 pnpm install
./run.sh --no-build  # 跳过 Agents 构建（快速重启）
./run.sh --clean     # 构建前清理 ~/.agents 与 .agents 缓存
./run.sh db          # 仅启动 PostgreSQL
./run.sh db:logs     # 跟随 PostgreSQL 日志
./run.sh db:stop     # 停止 PostgreSQL
```

## 2.5 服务端口

| 服务 | 默认端口 | 用途 |
| --- | --- | --- |
| Web | `5175` | JarvisHub 画布与主 UI（Vite dev server） |
| API | `8788` | 应用 API 与 Protocol Bridge |
| Agents | `8799` | Agents HTTP Bridge |
| Trace API | `5781` | 轨迹查询 API |
| Trace Web | `5782` | Trace Viewer UI |

> Docker 模式下默认端口为 Web `5173` / API `8788` / Agents `8799` / Trace API `5781` / Trace Web `5782`。

端口被占用时可用环境变量覆盖：

```bash
WEB_PORT=5176 API_PORT=8789 AGENTS_PORT=8800 \
TRACE_API_PORT=5782 TRACE_WEB_PORT=5783 ./run.sh
```

## 2.6 关键环境变量

完整清单见 `run.sh -h`。常用项：

| 变量 | 默认 | 用途 |
| --- | --- | --- |
| `WEB_PORT` / `WEB_HOST` | `5175` / `127.0.0.1` | Web dev server |
| `API_PORT` | `8788` | API |
| `AGENTS_PORT` | `8799` | Agents Bridge |
| `AGENTS_REQUEST_TIMEOUT_MS` | `240000` | 单次 LLM 请求超时 |
| `TRACE_API_PORT` / `TRACE_WEB_PORT` | `5781` / `5782` | Trace Viewer |
| `DATABASE_URL` | 托管本地 Postgres | 数据库 DSN |
| `NPM_REGISTRY` | `https://registry.npmmirror.com` | 依赖安装源 |
| `LOCAL_PROXY_URL` | （空） | 给 spawned 服务导出的代理 |
| `JWT_SECRET` | `dev-secret` | JWT 签名密钥 |
| `INTERNAL_WORKER_TOKEN` | `change-me` | 内部 worker 端点鉴权 |
| `PPT_MASTER_HOME` | `vendor/ppt-master/skills/ppt-master` | PPT Master skill 目录 |
| `PPT_MASTER_PYTHON` | 自动探测 | Python 可执行文件 |
| `PPT_MASTER_PROJECTS_ROOT` | `var/ppt-master-projects` | PPT 项目输出目录 |
| `AGENTS_ITERATION_BUDGET_MAX` | `24` | 父智能体每轮预算 |
| `AGENTS_SUBAGENT_BUDGET_MAX` | `12` | 子智能体预算 |
| `AGENTS_MESSAGE_HISTORY_MAX_CHARS` | `45000` | 消息历史压缩阈值 |
| `AGENTS_MAX_TOOL_OUTPUT_CHARS` | `200000` | 工具输出截断阈值 |
| `TRACE_CAPTURE` | `1`（run.sh 设置） | 是否写 wire-trace bundle |
| `TRACE_ROOT` | `apps/agents-cli/.agents/runtime/traces` | 轨迹输出目录 |

## 2.7 对象存储（R2）

默认连接一个**公共且一次性的共享测试 R2 桶**，方便开源用户快速试用资源上传与生成媒体托管。

> ⚠️ **数据警告**：所有用户共享同一测试空间，对象可能被他人访问、覆盖、清理或删除。**不要上传私密数据**、业务材料、凭证或任何必须保留的内容。

稳定部署与私有数据必须使用独立 R2 桶：

```bash
R2_ACCESS_KEY_ID=... \
R2_SECRET_ACCESS_KEY=... \
R2_BUCKET_URL=https://<account>.r2.cloudflarestorage.com/<bucket> \
R2_REGION=auto \
R2_PUBLIC_BASE_URL=https://assets.example.com \
./run.sh
```

生产部署应通过部署平台注入数据库、存储、基础设施凭证，切勿把私密凭证提交进仓库。

## 2.8 模型配置

模型提供商、API key、默认模型在 **JarvisHub Web UI** 中配置并存入数据库（`model-catalog` + `model-config` 模块）。

应用可以在没有模型配置时启动，但依赖这些模型的生成任务不会运行。

主要厂商路由（`vendor`）支持：APIMart、Seedance Ark、Gemini、Yunwu/Kling、Dreamina、Tuzi、Rightcode、AsyncData、Veo，以及 `auto` 自动级联。

## 2.9 内部启动流程（run.sh 干了什么）

`run.sh` 的执行顺序（详见 `file:///workspace/run.sh`）：

1. `ensure_node_version` — 校验 Node v24.15.0（支持 nvm / `NODE_BIN_DIR`）；
2. 设置 IPv4-first DNS、Happy Eyeballs 关闭（解决 Cloudflare AAAA 不可达问题）；
3. 可选启用 `--use-env-proxy`（Node 24+）；
4. `collect_missing_dependencies` → 缺失则 `pnpm install`（按 `@jarvishub/web...` / `@jarvishub/api...` / `agents...` / `trace-viewer...` 过滤）；
5. `ensure_ppt_projects_root` + `ensure_ppt_master_home` + `ensure_ppt_master_python`；
6. `ensure_database_runtime` — 无 `DATABASE_URL` 则 `start_managed_postgres`（Docker compose）；
7. 设置 `JWT_SECRET` / `INTERNAL_WORKER_TOKEN` / R2 配置；
8. 可选 `clean_agent_caches` + `build_agents_cli`（`tsc`）；
9. `stop_existing_services` — 清理端口占用（SIGTERM → SIGKILL 升级）；
10. 注册 `cleanup` trap（EXIT/INT/TERM）；
11. 顺序启动 5 个后台服务（agents → api → web → trace-api → trace-web）；
12. 前台循环 `kill -0` 监控各 PID，任一退出则整体退出。

## 2.10 调试小贴士

- **看实时轨迹**：打开 `http://localhost:5782`，开 Live 开关即可实时看智能体运行。
- **看服务日志**：`run.sh` 在前台聚合输出；Docker 模式用 `docker compose logs -f <service>`。
- **看 HTTP 调用**：设 `DEBUG_HTTP_LOG=1` 开启 API 端请求/响应抓取。
- **看 LLM 连通性**：`pnpm --filter agents diagnose:llm`。
- **看 Postgres**：`./run.sh db:logs`。
- **端口冲突**：`lsof -nP -iTCP:<port>` 找占用进程。

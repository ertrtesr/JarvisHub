# 8. packages — 共享包

本节覆盖 `/workspace/packages/` 下的两组共享包：**`canvas-layout`**（画布 DAG 自动布局原语）与 **`schemas/`**（4 个编译后的 schema/契约包）。

## 8.1 重要 workspace 上下文

- `file:///workspace/pnpm-workspace.yaml` 把 `packages/*` 与 `packages/*/*` 注册为 workspace 成员。
- **`canvas-layout` 与 4 个 schema 包都没有 `package.json`、`tsconfig.json` 或 `README.md`**。它们是**仅源码 / 仅编译 JS 的共享模块**，不是真正的 npm 包。"包名"（`@jarvishub/canvas-layout`、`@jarvishub/image-prompt-spec`、`@jarvishub/image-view-controls`）是**路径别名/解析约定**，不是发布包名。
- 名字经 `file:///workspace/apps/web/tsconfig.json`（paths）与 `file:///workspace/apps/web/vite.config.ts`（resolve.alias）接入。两个无别名的 schema（`generation-contract`、`webhero-evidence-contract`）与后端对 `canvas-layout` 的消费用**相对路径解析**（显式文件路径的 `require()`）。

---

# 8.2 `packages/canvas-layout/`

**文件**
- `file:///workspace/packages/canvas-layout/src/index.ts`
- `file:///workspace/packages/canvas-layout/src/balancedDagLayout.ts`
- `file:///workspace/packages/canvas-layout/src/harnessOrigin.ts`
- `file:///workspace/packages/canvas-layout/src/incrementalPlacement.ts`
- `file:///workspace/packages/canvas-layout/src/textNodeSize.ts`
- `file:///workspace/packages/canvas-layout/src/turnAwareLayout.ts`

**包名**：`@jarvishub/canvas-layout`（仅路径别名，无 `package.json`）。
**依赖**：**无**。显式无依赖 — 模块只用 `Number`/`Math`/`RegExp`/`String`。**不依赖** `@xyflow/react` 或 `elkjs`。这组里唯一的运行时依赖是 `node:crypto`，仅在 `packages/schemas/webhero-evidence-contract` 中用（`createHash`）。

### 用途
画布渲染一个异构节点 DAG（text/image/video "task" 节点加边 "note" 节点）。本包提供纯、确定的算法：
1. 全 DAG 自动布局（"整理画布"），产出均衡、可读的 rank-and-column packing。
2. 增量放置*仅新增*节点（不动其他节点），用于 live agent 写。
3. 估算文本节点渲染尺寸，前后端一致。
4. 跟踪每个画布节点的 agent-harness 溯源（"origin"），使布局可 turn-aware 且稳定。

### 导入机制（有意非对称 — 在 `index.ts` 文档化）
- **`apps/web`**：经 bare alias `@jarvishub/canvas-layout` → `packages/canvas-layout/src/index.ts` 导入（alias 在 `apps/web/tsconfig.json` 与 `apps/web/vite.config.ts` 声明）。
- **`apps/hono-api`**：**按相对路径导入单个源文件**（如 `../../../../../packages/canvas-layout/src/textNodeSize`），因为后端 esbuild bundle 用 `packages:'external'`（bare specifier 不打包），且 Node 无法在运行时执行 `.ts` 入口。在 `file:///workspace/apps/hono-api/src/modules/flow/flow.public.service.ts`（约第 24–30 行）确认。

### `index.ts` — barrel 入口
纯 re-export 全部 5 个兄弟模块。无逻辑。

### `balancedDagLayout.ts` — 核心 rank-based DAG 布局
头条算法。纯且确定（无 `Date`/`Math.random`），可在乐观写重试下安全重跑。

**算法摘要**（`computeRankedBalancedDagLayout` + `computeBalancedDagLayout`）
1. **Rank 分配**：Kahn 风格拓扑最长路径 ranking，仅用 `weight >= rankEdgeWeightThreshold`（默认 0.5）的边。环中节点回退到 rank 0。
2. **per-rank 初始排序**：rank/lane 内按 family 优先级（`text`=0、`image`=1、`video`=2；`note` role=-1）、再按现有 `position.y/x`、再显式 `order`、再自然字符串比较（处理 "node2" < "node10"）。
3. **交叉最小化**：`orderingPasses`（默认 4）次前向/后向交替扫描，用加权平均邻居 barycenter 评分，保留最低交叉数 lane 序。">=5 个连续 image/video 节点"的可读 media list lane 冻结，使 media gallery 保持自然顺序。
4. **packing**（`choosePackedRank`/`packWithRows`）：每个 lane 打包成最多 `maxRowsPerColumn`（默认 6）节点的 sub-column。行数选择最小化 score = `|log(aspect/targetAspect)| + max(0, blankRatio - maxBlankRatio) + splitPenalty`。特例：小 lane（≤4）打包成单列；media-list lane ≤8 单列；`textDocking:'side'` 按 family 优先级把 lane 拆成 band。
5. **placement**：rank 从左到右；每个 rank 对最高 rank 垂直居中；`rankGapX`(128) 是 inter-rank gap、`gapX`(80) 是 within-rank sub-column gap、`gapY`(72) 是垂直兄弟 gap。text→text 邻居加额外 `TEXT_TEXT_EXTRA_GAP`(24)。
6. **note docking**：`textDocking === 'side'`（默认）时，"note" role 节点从主布局移除，主 DAG 布局后，note 停靠在专用左列（`dockNoteNodes`）— `x = mainBounds.minX - maxNoteWidth - rankGapX`，垂直对齐到主图邻居质心，`gapY` 堆叠。note→note→main 边链经 `buildMainEdgesThroughNotes`（BFS over note 节点、min-edge-weight）桥接以保连通。
7. **locked 节点**保留输入 `position`，跳过。

**规范 spacing 常量**（与后端共享以使两端 spacing 一致）
- `LAYOUT_GAP_X = 80`、`LAYOUT_GAP_Y = 72`、`LAYOUT_RANK_GAP_X = 128`。

**关键导出类型/函数**
- `BalancedDagLayoutPoint` `{x,y}`、`BalancedDagLayoutSize` `{w,h}` — 几何原语。
- `BalancedDagLayoutNode` — 节点输入：`id`、可选 `family`/`role`/`order`/`group`/`weight`/`locked`、必填 `position` 与 `size`。
- `BalancedDagLayoutEdge` — `{source, target, weight?}`。
- `BalancedDagLayoutOptions` — 调参：`gapX/gapY/rankGapX`、`targetGraphAspect`(1.2)、`maxRowsPerColumn`(6)、`maxBlankRatio`(0.55)、`orderingPasses`(4)、`rankEdgeWeightThreshold`(0.5)、`textDocking` `'side'|'inline'`。
- `BalancedDagLayoutResult` — `{positions: Map<id,{x,y}>, sizes: Map<id,{w,h}>}`。
- `LAYOUT_GAP_X`、`LAYOUT_GAP_Y`、`LAYOUT_RANK_GAP_X` — 共享 spacing 常量。
- `computeBalancedDagLayout(nodes, edges, options?)` — 主入口，返回 positions + sizes。

### `harnessOrigin.ts` — 画布节点溯源（"harness origin"）
定义附在每个画布节点上的溯源记录，精确描述哪个 agent-run/tool-call/execution-batch 产出它。这让布局可 turn-aware、确定、跨乐观重试稳定。所有访问经严格 runtime validator。

**关键导出类型/函数**
- `CanvasHarnessOrigin` — v1 base 记录。字段：`conversationTurnId`、`conversationTurnIndex`、`agentRunId`、`agentId`、可选 `parentToolCallId`、`llmTurnIndex`、`executionBatchIndex`、`executionBatchCallIndex`、`executionBatchCallCount`、`toolCallIndex`、`toolCallId`。
- `CanvasInvocationSegment` — `{agentId, layoutStageIndex, executionBatchCallIndex, executionBatchCallCount, toolCallIndex, toolCallId}`（嵌套 agent 调用路径的一跳）。
- `CanvasLayoutItemSegment` — `{index, count}`（layout stage 内位置段）。
- `CanvasHarnessOriginV2` — 扩展 v1 加 `schemaVersion: 2`、`invocationPath: CanvasInvocationSegment[]`（最大深度 8）、`layoutStagePath: number[]`、`layoutItemPath: CanvasLayoutItemSegment[]`（三数组等长）。
- `readCanvasHarnessOrigin(value: unknown): CanvasHarnessOrigin | null` — 严格 validator；任何畸形字段返回 `null`。schemaVersion 非 2 或 v2 数组畸形时返回 base v1；全验证通过才返回完整 v2。
- `isCanvasHarnessOriginV2(origin)` — type guard。
- `getCanvasLayoutStageKey(origin)` — `JSON.stringify([conversationTurnId, layoutStagePath])`（stage identity key）。
- `getCanvasExecutionWaveKey(origin)` — `JSON.stringify([conversationTurnId, agentId, llmTurnIndex, executionBatchIndex])`（并行执行波 identity）。
- `compareCanvasLayoutStagePaths(left, right)`/`compareCanvasLayoutItemPaths(left, right)` — 字典序比较器。
- `compareCanvasHarnessCalls(left, right)` — 按 `executionBatchCallIndex` → `toolCallIndex` → 自然比较 `toolCallId` 排序 wave 内两个 call。

### `incrementalPlacement.ts` — 仅移动新增节点的放置
被**后端 agent-write 路径**使用（前端也可用）。给定当前 box 全集 + 依赖边 + 新增 id 集合，**仅**放置新增节点；已有节点永不动。纯且确定（按 id 平局，无 `Date`/`Math.random`）— 可在乐观写重试下安全重跑。

**算法摘要**（`assignIncrementalPositions`）
- 若**每个**新 box 都带 v2 origin，委托给 `assignActiveHierarchicalStages`：按 layout-stage key 分组新 box，按 `(turnIndex, turnId, layoutStagePath)` 排序 stage，每个 stage 的成员垂直堆叠（按 `layoutItemPath` → `compareCanvasHarnessCalls` → id 排序）。stage X 锚到已有同 stage 成员，否则同 turn 前驱（+`rankGapX`），否则更早 turn box（+`LAYOUT_TURN_GAP_X`=256），否则无 origin box。
- 否则：对全图计算最长路径 rank（仅为了*排序*使节点源先于其后继放置），然后每个新节点按优先级 seed `(x,y)`：
  1. **origin-aware** wave/turn placement（用 `LAYOUT_WAVE_SLOT_STRIDE_Y` = 800 按 `executionBatchCallIndex` 垂直 stride）；
  2. 最右上游源（+`rankGapX`，Y = 平均源中心）；
  3. 最近下游目标（−`rankGapX`，Y = 平均目标中心）；
  4. `existingRight` 右侧新列（+`rankGapX`，Y = `existingTop`）；
  5. origin `(0,0)`。
  然后 `resolveColumnY` 把节点推过共享水平 span 的已放置 box（单次前向扫描 — 与输入顺序无关的确定）。
- 放置前取的 `existingRight`/`existingTop` 快照使一批孤立新节点共享一列并堆叠，而非向右推进。

**关键导出类型/函数/常量**
- `PlacementBox` `{id, x, y, w, h, origin?}` — 节点输入（注意 `x,y` 扁平，非嵌套）。
- `PlacementEdge` `{source, target}`。
- `IncrementalPlacementOptions` `{rankGapX?, gapY?}`。
- `LAYOUT_WAVE_SLOT_STRIDE_Y = 800`、`LAYOUT_TURN_GAP_X = 256` — spacing 常量。
- `assignIncrementalPositions(boxes, edges, newIds, options?)` — 返回 `Map<id,{x,y}>`，仅含新节点。

### `textNodeSize.ts` — 前后端对齐的文本节点 sizer
从 task-node data 记录估算文本节点渲染的 `{w,h}`。**前后端共享以使后端布局坐标与浏览器实际渲染匹配** — 否则长（尤其中文）内容会溢出服务器在下方堆叠的任何东西。零运行时依赖（仅 Number/Math/RegExp/String）。

**关键导出类型/函数/常量**
- `TextNodeSize` `{w, h}`。
- `TEXT_NODE_SIZE_PROFILE` — `{defaultW:460, defaultH:360, minW:240, maxW:1240, minH:240, maxH:680}`。镜像 `apps/web/src/canvas/nodeSizes.ts` 的 `NODE_SIZE_PROFILES.text`（由 parity test 保同步）。
- `readTextLayoutContent(data)` — 按优先级收集 layout 相关文本（prompt → content → text → 最新 `textResults[].text` → label），去重，用 `\n` 连接。
- `estimateTextNodeSize(data, baseSize?)` — 主估算器。尊重 `data.textManualSized===true`（则持久化 `nodeWidth/nodeHeight` 为权威，clamp 到 profile）。否则按最长行的"layout units"（CJK/全角字符 = 1.65、空格 = 0.45、ascii = 1）在 `TEXT_LAYOUT_AVG_CHAR_PX`=8.4 + chrome 估宽，然后 wrap 估高（`TEXT_LAYOUT_LINE_HEIGHT`=22、`TEXT_LAYOUT_CHROME_HEIGHT`=104、`TEXT_LAYOUT_HORIZONTAL_CHROME`=64）。始终 floor 到 `baseSize` 与 profile 默认，clamp 到 `[minW,maxW]×[minH,maxH]`。

### `turnAwareLayout.ts` — 对话轮次感知布局
按垂直"turn"列（每个对话轮次一列）布局画布，使溯源时间线从左到右读。无节点带 origin 时回退到 `computeBalancedDagLayout`。

**算法摘要**（`computeTurnAwareCanvasLayout`）
- 无节点带 `origin` → 完全委托给 `computeBalancedDagLayout`。
- 否则：无 origin 节点先作为 DAG 块布局（`placeDagBlock`），然后 `+ LAYOUT_TURN_GAP_X`。
- 每个 turn（按 `(conversationTurnIndex, conversationTurnId)` 分组）：legacy（v1-origin）节点作为 DAG 块布局；v2-origin 节点分组为**分层 stage**（`buildHierarchicalStages`，按 `getCanvasLayoutStageKey` keyed，按 `layoutStagePath` 排序）。stage 内成员按 `layoutItemPath` → `compareCanvasHarnessCalls` → 自然 id 排序，然后垂直堆叠（`cursorX`、`nodeY += h + gapY`）。stage 间 `cursorX` 推进 stage 最大节点宽 + `rankGapX`。turn 间 `LAYOUT_TURN_GAP_X` 分隔。
- `locked` 节点保留输入位置。

**关键导出类型/函数**
- `TurnAwareLayoutNode` — `BalancedDagLayoutNode & { origin?: CanvasHarnessOrigin | null }`。
- `computeTurnAwareCanvasLayout(nodes, edges, options?)` — 返回 `BalancedDagLayoutResult`（同 `{positions, sizes}` 形状）。

### `canvas-layout` 如何被 `apps/web` 消费
在 `file:///workspace/apps/web/src/canvas/store.ts` 确认
- 从 `@jarvishub/canvas-layout` 导入 `computeTurnAwareCanvasLayout`、`estimateTextNodeSize`、`LAYOUT_GAP_X`、`LAYOUT_GAP_Y`、`readCanvasHarnessOrigin`。
- `estimateTextLayoutSize(node, baseSize?)` 是调 `estimateTextNodeSize(getNodeDataRecord(node), baseSize)` 的薄包装 — 注释明确指出前后端对齐目标。
- "整理画布"路径构建 `TurnAwareLayoutNode[]`（附 `origin: readCanvasHarnessOrigin(node.data.canvasOrigin)`）与 `BalancedDagLayoutEdge[]`（带 `inferEdgeLayoutWeight`），然后调 `computeTurnAwareCanvasLayout(layoutNodes, layoutEdges, {gapX, gapY})`。

后端消费（`apps/hono-api/src/modules/flow/flow.public.service.ts`，约第 24–30 行）按非对称规则用**相对**导入 `textNodeSize`、`incrementalPlacement`、`balancedDagLayout`、`harnessOrigin`。

---

# 8.3 `packages/schemas/`

4 个编译后 schema/契约包。**均无 `package.json` 或 `README.md`**。每个提供编译的 `index.d.ts`（类型）+ `index.js`（CommonJS 运行时）。`image-view-controls` 额外提供 `index.mjs`（ESM）。4 个都是纯 JS（无 TS 源签入），所有 validator 都是 defensive `unknown`-in / typed-out 解析器。

**消费模式**（已确认）
- `apps/web`：`@jarvishub/image-prompt-spec` 与 `@jarvishub/image-view-controls` 在 `tsconfig.json`/`vite.config.ts` 路径别名（`.d.ts` 给类型、`index.mjs`/`index.js` 给运行时）。类型 shim 在 `file:///workspace/apps/web/src/types/jarvishub-image-prompt-spec.d.ts` 与 `file:///workspace/apps/web/src/types/jarvishub-image-view-controls.d.ts`。
- `apps/hono-api`：4 个都由 `file:///workspace/apps/hono-api/src/platform/node/shared-schema-loader.ts` 经**相对路径 `require()`** 加载（`loadGenerationContractModule`、`loadImagePromptSpecModule`、`loadImageViewControlsModule`、`loadWebHeroEvidenceContractModule`），本地重声明模块形状。
- `apps/agents-cli`：`webhero-evidence-contract` 由 `file:///workspace/apps/agents-cli/src/contracts/webhero-evidence-contract.ts` 中 `createRequire` of 显式 file URL 加载。
- `apps/web/src/runner/remoteRunner.ts` 从 `@jarvishub/image-view-controls` 导入 `imageViewControlsModule` default + 类型（第 72 行）。

## 8.3.1 `packages/schemas/generation-contract/`
**契约**：**v1 "生成契约"** — 显式、约束的执行状态交给生成 agent/tool call，使其不能静默扩大 scope。它钉住必须保持固定、命名单一可编辑变量、列出禁止变更、可选引用已批准 keyframe。agent（经 `formatGenerationContractPromptLines`）被指示把它当显式上游执行状态，不发明缺失字段。

**关键导出类型**（`index.d.ts`）
- `GenerationContract` — `{ version: "v1"; fixedConstraints: string[]; editableVariable: string | null; forbiddenChanges: string[]; approvedKeyframeId: string | null }`。
- `GenerationContractParseResult` — discriminated union：`{ ok: true; value: GenerationContract | null } | { ok: false; error: string }`。

**关键导出常量/函数**
- `GENERATION_CONTRACT_VERSION = "v1"`。
- `GENERATION_CONTRACT_MAX_LIST_ITEMS = 12`、`GENERATION_CONTRACT_MAX_TEXT_LENGTH = 240`、`GENERATION_CONTRACT_MAX_ID_LENGTH = 160` — parser 强制上限。
- `parseGenerationContract(input: unknown)` — 严格 validator。接受 `null/undefined`（→ `null`）、拒非 plain object、拒未知 key、要求 `version === "v1"`、要求 `editableVariable` 与 `approvedKeyframeId` key 存在（可空）、trim + 去重 cap 每个 string list 于 `MAX_LIST_ITEMS`/`MAX_TEXT_LENGTH`。
- `formatGenerationContractPromptLines(contract)` — 把契约渲染为 prompt 指令行列表（带尾"do not invent missing fields"指令）；null 返回 `[]`。

## 8.3.2 `packages/schemas/image-prompt-spec/`
**契约**：**v2 "image prompt spec"** — 完全结构化、字段有界的图像生成请求描述（shot intent、spatial layout、subject relations、reference bindings、identity locks、environment、camera、lighting、style、continuity、negatives）。compiler 把它转成中文标签、`；` 连接的 prompt 字符串喂给图像模型。

**关键导出类型**（`index.d.ts`）
- `ImagePromptSpecV2` — `{ version: "v2"; shotIntent: string; spatialLayout: string[]; subjectRelations: string[]; referenceBindings?: string[]; identityConstraints?: string[]; environmentObjects: string[]; cameraPlan: string[]; lightingPlan: string[]; styleConstraints: string[]; continuityConstraints: string[]; negativeConstraints: string[] }`。
- `ImagePromptSpecV2ParseResult` — `{ ok: true; value: ImagePromptSpecV2 | null } | { ok: false; error: string }`。

**关键导出常量/函数**
- `IMAGE_PROMPT_SPEC_V2_VERSION = "v2"`。
- `IMAGE_PROMPT_SPEC_MAX_LIST_ITEMS = 12`、`IMAGE_PROMPT_SPEC_MAX_TEXT_LENGTH = 320`。
- `parseImagePromptSpecV2(input: unknown)` — 严格 validator。拒未知 key；要求 `version === "v2"`；要求非空 `shotIntent`/`spatialLayout`/`cameraPlan`/`lightingPlan`；把 `subjectRelations`/`referenceBindings`/`identityConstraints`/`environmentObjects`/`styleConstraints`/`continuityConstraints`/`negativeConstraints` 当可选（缺 → `[]`，单 string → `[string]`）。string list 项 trim、去重、cap 于 `MAX_LIST_ITEMS`/`MAX_TEXT_LENGTH`。
- `compileImagePromptSpecV2(spec)` — 编译为多行中文 prompt（标签：画面目标/空间布局/主体关系/参考绑定/身份锁定/环境与物件/镜头与构图/光线与材质/风格约束/连续性约束/禁止项），省略空可选段、`\n` 连接；null 返回 `""`。

## 8.3.3 `packages/schemas/image-view-controls/`
**契约**：**相机 + 灯光 rig 视图控制**，叠加在 image prompt 之上。让用户（或 UI）指定 3D 编辑器风格相机（azimuth/elevation/distance，或命名 preset）与双灯光 rig（main + fill，各有 azimuth/elevation/intensity/color），编译成英文 prompt 片段（"front-right three-quarter view, slightly high-angle view, full shot"、"balanced #FFFFFF light from front, slightly elevated"）。关键地，prompt 指示模型在改视角或重打光时保留主体 identity/pose/outfit/scene。

**关键导出类型**（`index.d.ts`）
- `ImageCameraPresetId` — union：`'front'|'left'|'right'|'back'|'left45'|'right45'|'topDown'|'lowAngle'`。
- `ImageLightPresetId` — union：`'left'|'top'|'right'|'topLeft'|'front'|'topRight'|'bottom'|'back'`。
- `ImageCameraPreset` — `{ id, label, azimuthDeg, elevationDeg }`。
- `ImageLightPreset` — `{ id, label, azimuthDeg, elevationDeg }`。
- `ImageCameraControlConfig` — `{ enabled, presetId, azimuthDeg, elevationDeg, distance }`。
- `ImageLightControlConfig` — `{ enabled, presetId, azimuthDeg, elevationDeg, intensity, colorHex }`。
- `ImageLightingRigConfig` — `{ main: ImageLightControlConfig, fill: ImageLightControlConfig }`。

**关键导出常量/函数**
- `IMAGE_CAMERA_PRESETS`（8 项）与 `IMAGE_LIGHT_PRESETS`（8 项）— preset 表带中文 label 与度数值。
- `DEFAULT_IMAGE_CAMERA_CONTROL` — `{enabled:false, presetId:'front', azimuthDeg:0, elevationDeg:0, distance:2.4}`。
- `DEFAULT_IMAGE_LIGHT_CONTROL` — `{enabled:false, presetId:'front', azimuthDeg:0, elevationDeg:12, intensity:45, colorHex:'#FFFFFF'}`。
- `DEFAULT_IMAGE_LIGHTING_RIG` — main（right，45°/18°，intensity 58）+ fill（left，315°/10°，intensity 26），均禁用。
- `normalizeImageCameraControl(value)` — 把任意输入强制为有效 `ImageCameraControlConfig`（校验 preset id、度数 mod 360 归一化、elevation clamp 到 [-45,45]、distance clamp 到 [0.7,3.8]）。
- `normalizeImageLightingRig(value)` — 强制为有效双灯光 rig（light elevation clamp 到 [-45,60]、intensity clamp 到 [0,100]、`colorHex` 归一化为大写 `#RRGGBB`，展开 3 位 hex）。
- `hasActiveImageCameraControl(value)`/`hasActiveImageLightingRig(value)` — 布尔探针（main 或 fill enabled 即 rig active）。
- `buildImageCameraPrompt(value)` — 英文 prompt 片段描述相机视角（front/right/rear/three-quarter）、elevation（low-angle/eye-level/high-angle）、distance（close-up … extreme wide）、加"preserve identity, change only viewpoint"指令；禁用时 `""`。
- `buildImageLightingPrompt(value)` — 英文 prompt 片段描述 main+fill 光（intensity word、color、direction、degree、intensity %）、加"relight preserving identity/layout/material"指令；均禁用时 `""`。
- `appendImageViewPrompt(prompt, {cameraControl, lightingRig})` — 把 base prompt 与 camera + lighting 片段用 `\n\n` 连接。

> 注：`.d.ts` 声明既有 named export 又有 default-exported `imageViewControlsModule` namespace 对象；`remoteRunner.ts` 导入 default。

## 8.3.4 `packages/schemas/webhero-evidence-contract/`
**契约**：**WebHero 网页生成的分阶段证据契约**。WebHero 分阶段生成网页（implementation brief → asset requirements → asset decisions → per-section codegen drafts）。本包提供每阶段的**诊断器**（返回 `{ok, issues[]}` 的 validator）+ 一个 canonicalizer + 一个 section-draft 溯源/完整性的 SHA-256 digest。它是唯一有运行时依赖的 schema 包：`node:crypto`（`createHash`）用于 `computeWebHeroSectionDraftDigest`。

**关键导出类型**（`index.d.ts`）
- `WebHeroEvidenceDiagnosis` — `{ ok: boolean; issues: string[] }`（base diagnosis result）。
- `WebHeroAssetRequirementsDiagnosis` — `WebHeroEvidenceDiagnosis & { visualSlots: Record<string, unknown>[] }`（返回归一化 flat slot list 与 issues 并列）。
- `WEBHERO_ASSET_DECISION_KEYS` — readonly tuple `["icons", "searchAssets", "generatedAssets", "fontPlan", "stylePlan"]`（5 个 asset-decision 类别）。

**关键导出函数**（行为从 `index.js` 验证）
- `diagnoseWebHeroImplementationBrief(value)` — 检查 `webPageImplementationBrief` 是非空 plain object。
- `diagnoseWebHeroAssetRequirements(value, options?)` — 校验 `webPageAssetRequirements.visualSlots` 是**扁平**（非分组）非空数组；每个 slot 必须有 preview identity（众多别名之一：`previewNodeId`/`sourcePreviewNodeId`/`webPreviewNodeId`/`previewId`/`approvedPreviewNodeId`/`sectionId`/`section`/`webScreenshotSectionId`/`targetSectionId`/`screenshotOrder`/`webScreenshotOrder`/`previewOrder`/`order`）、加 `subjectId`/`slotId`/`description`/`assetId`/`implementation`/`renderMode`/`status`/非空 `intendedWebUsage`、（image/photo/media/generate/search/reuse render mode 时）`visualSpecId`/`sourceEvidence`。还校验每个 `options.approvedPreviewNodeIds` 被某 slot 覆盖。返回 flat `visualSlots` list。
- `diagnoseWebHeroAssetDecisions(value)` — 对 `WEBHERO_ASSET_DECISION_KEYS` 中除 `generatedAssets` 的每个 key，要求非空 record 数组 OR `{emptyReason}` object；`generatedAssets` 必须是非空数组，每条 record 带 `slotId`/`assetId`/（`sourceNodeId` 或 `generatedNodeId`）。
- `canonicalWebHeroSectionDraft(draft)` — 剥 `codegenProvenance`，返回递归 key-sorted 的 JSON-stable 形式（丢 `undefined` 值），使 digest 确定。
- `computeWebHeroSectionDraftDigest(draft)` — `sha256:<hex>` of `JSON.stringify(canonicalWebHeroSectionDraft(draft))`。
- `diagnoseWebHeroSectionDraftContent(value)` — 校验 section draft：要求 `sectionId`/`previewNodeId`/整数 `order > 0`/长于 20 字符的 `html` 与 `css`/html 必须含 `data-preview-node-id="<previewNodeId>"`/数组 `usedAssetIds`/`usedAssetUrls`/`motionHooks`/`consistencyNotes`/`blocked === false`。
- `diagnoseWebHeroSectionDraft(value)` — 跑 content 检查**外加**校验 `codegenProvenance`：`{version:"v1", source:"section_codegen", agentToolCallId, subAgentId, outputDigest}`，并验证 `outputDigest === computeWebHeroSectionDraftDigest(value)`（codegen 输出的防篡改证据）。

---

## 8.4 汇总表

| 包（别名） | 文件 | 运行时依赖 | 用途 |
| --- | --- | --- | --- |
| `@jarvishub/canvas-layout` | `src/` 下 6 个 `.ts` | **无** | 纯 DAG 自动布局、增量放置、文本节点 sizer、harness-origin 溯源；`apps/web`（别名）与 `apps/hono-api`（相对）共享 |
| `@jarvishub/image-prompt-spec`（别名）+ `generation-contract`、`webhero-evidence-contract`（相对） | `index.d.ts` + `index.js`（+ `image-view-controls` 的 `.mjs`） | `node:crypto`（仅 webhero） | 编译的、defensive `unknown→typed` schema validator + prompt compiler，用于 agent↔canvas 契约层 |

## 8.5 Code Wiki 关键要点

这些是**约定解析**的共享包（无 `package.json`），刻意保持无依赖（canvas-layout）或仅 Node 原语（schemas），以使**前端（Vite/esbuild）与后端（ts-node/esbuild 带 `packages:'external'`）都能消费完全相同的源码/编译产物**，产出**字节一致的布局坐标**与**一致的 schema 校验**。非对称导入规则（web 用别名、hono-api 用相对）是使此成立的 load-bearing 约束，记录在 `file:///workspace/packages/canvas-layout/src/index.ts` 顶部。

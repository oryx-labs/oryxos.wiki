# OryxOS 上下文工程与记忆优化技术方案

本文档定义“Agent 上下文工程与记忆优化”子项目的技术实现方案，回答 How 的问题。前置阅读：

- [需求文档](ContextAndMemoryDemandAnalysis.md)：范围、验收和非功能约束；
- [调研与建议](AgentContextAndMemoryResearch.md)：业界模式、证据边界与取舍依据；
- [OryxOS 技术方案](TechnicalSolution.md)：既有 Agent OS 的模块边界、运行模型和工程约束。

本文档以 **P0 为可实施主体**。P1 / P2 只定义进入条件和扩展边界，不把向量库、图数据库、多租户控制面或托管记忆服务提前塞入 P0。

> **事实与设计边界：** 文中“当前实现”均以本仓库 `main` 的 `404a7ec066856058ca1d408bb862e78425b27d8b` 为基线；“目标设计”均为本子项目待实施方案，不代表现有运行时能力或生产配置。

---

# 第一部分：方案总览与决策

## 1. 目标与非目标

P0 要让一次 Agent 运行可以回答四个可验证的问题：

1. 本次 Prompt 注入了什么、为什么注入、消耗了多少预算；
2. 一条记忆属于谁、来自哪次执行、是否仍有效；
3. 记忆写入为何自动发布、为何等待确认或为何被拒绝；
4. 撤销后，为什么它不会再被任何后续 Prompt 读取。

P0 不追求“模型记得越多越好”，而是以正确隔离、最小足够上下文、可追溯和可撤销为优先级。

以下内容不属于 P0：

- 用记忆替代订单、余额、支付、审批、库存或工单等实时业务系统；
- 让模型直接改写 Skill、SOP、Policy、Prompt 模板或安全规则；
- 引入向量数据库、图数据库、Redis 缓存或托管记忆服务作为正确性的前提；
- 声称已经具备多租户、SSO、RBAC 或生产级用户身份治理。

## 2. 当前实现基线与必须修复的差距

| 位置 | 当前实现事实 | P0 影响 |
|---|---|---|
| `PromptBuilder` | 直接拼接静态上下文、时间、`memoryService.buildContext(session)` 与最近 `maxHistoryTurns` | 没有统一预算、选择理由或逐项审计 |
| `MemoryService` / `LongTermMemoryStore` | 只有全文 `load`、追加 `append`、关键词 `recall` 三类字符串接口 | 无法表达作用域、状态、来源、版本、时效和拒绝原因 |
| `memory_entries` | SQLite 表只有 `scope`、`content`、`created_at` | 不能证明 Agent / 用户 / 项目隔离，也不能实施生命周期过滤 |
| `AgentService.recordTrigger` | 每次成功执行把“输入 ⇒ 回复”写入 ARCHIVAL | 未确认模型输出会变成可检索长期记忆，形成污染和自我强化 |
| `ToolExecutionContext` | 以 `ThreadLocal` 承载当前 Agent 名 | 可作同步 Tool 调用的兼容桥，但不能充当跨后端权限事实 |
| Markdown / SQLite / Mem0 | 三种后端对 Agent 或 user scope 的实际语义不同 | 切换后端可能引入串读，不能用统一接口表象掩盖差异 |

## 3. 关键技术决策

本次不重写 `ReActLoop`、`ProviderService` 或 `ToolExecutor`；它们是 Context Plan、Trace 和受限记忆命令的既有接入点。以下只保留本次改造必须定下的四项决策：

| # | 本次改造决策 | P0 选择 | 原因与边界 |
|---|---|---|---|
| 1 | 上下文控制面 | 不可变 `ContextScope` + `ContextAssembler` / `ContextPlan` + `PromptBuilder` 只渲染 | 选择、场景、预算和结构化注入可测试、可审计；旧 `ThreadLocal` 仅兼容既有 Tool 签名 |
| 2 | 记忆生命周期与检索 | SQLite 控制面 + `MemoryPayloadStore` + Candidate / metadata 检索 | 授权、状态、版本和投影不由 Markdown / Mem0 决定；P0 只做 metadata + 关键词确定性选择 |
| 3 | 长任务工作状态 | Task Ledger + 滚动摘要 + 最近完整 turn group | 保留决定、证据、待办和失败边界；不靠静默裁掉早期消息 |
| 4 | 数据演进 | 版本化手工 DDL + 轻量 SQLite 升级器，不用 Hibernate 自动更新 | SQLite `ALTER` 风险不能由 `ddl-auto=update` 或每次启动重跑增量 DDL 承担 |

## 4. 总体架构

P0 仍是一个 JDK 21、Spring Boot 3.x、Spring MVC + virtual thread 的模块化单体。新增的是应用内的“上下文与记忆控制面”，不是第二个 Agent 框架或外部微服务。

![OryxOS P0 上下文与记忆总体架构](diagram/context-memory-p0-architecture.png)

核心原则是：**控制面决定是否可读、可写、可发布；内容后端只保存或返回已经获准访问的载荷。** 即使 Mem0 返回了语义相似结果，也必须先经过 OryxOS 的 Scope、状态、时效和敏感级别过滤。

---

# 第二部分：P0 核心设计

## 5. 模块职责与依赖方向

不新建 Maven 模块。本次改造的核心只落在 `core`、`memory`、`storage` 和 `boot`；`web` / `cli` 仅在 P0-M4 增加调试、确认和迁移入口，不参与第一阶段上下文构建逻辑。

| 模块 | 本次改造边界 | 依赖方向 |
|---|---|---|
| `oryxos-core` | `ContextScope`、场景、Candidate / Plan / Manifest 契约；`ContextAssembler`、预算和结构化 `PromptBuilder` | 只定义领域契约；不依赖 `memory`、`storage` 或具体后端 |
| `oryxos-memory` | Candidate / Policy、representation、`MemoryRetriever`、SessionCompactor 和生命周期服务 | 依赖 `core` 契约，通过接口读取 / 写入存储 |
| `oryxos-storage` | SQLite 控制面、Payload adapter、Repository、DDL 与升级器；Run / Manifest / Ledger / Compaction 持久化 | 实现持久化接口；不参与 Prompt 选择或渲染 |
| `oryxos-boot` | Policy、预算、后端和特性开关配置；Bean 装配、健康指标 | 仅作 composition root，不承载业务规则 |
| `oryxos-web` / `oryxos-cli`（P0-M4） | 复用服务层的调试、确认、撤销、诊断和受控迁移入口 | 只做认证 / 参数适配；不得维护第二套上下文或记忆逻辑 |

依赖方向保持为：`core` 定义契约，`memory` / `storage` 实现或使用契约，`boot` 负责装配；`web` / `cli` 只调用同一应用服务。`PromptBuilder` 不再直接依赖具体 Memory Store。

## 6. 一次请求闭环：上下文构建、状态沉淀与下一轮恢复

### 6.1 评审先读：一轮请求如何流转

本节先说明一次请求的完整闭环；后续小节再展开对象、字段、状态机、表和接口。P0 的目标不是把“对话历史”或“记忆”整体拼进 Prompt，而是让评审能够沿着同一条链路回答：**本轮读了什么、为什么能读、如何构成 Prompt、回答后分别保存到哪里、下一轮怎样在有限预算下恢复。**

下图描述该目标闭环：场景由可信规则输入判定，Provider / Tool 只在受控边界内参与本轮执行；记忆的读取资格、写入命令和压缩都不能由 Provider 普通文本自行提升。它不表示这些组件已经在当前运行时实现。

![P0 一轮请求闭环：Prompt 构建、状态沉淀与下一轮恢复](diagram/context-memory-p0-prompt-construction-flow.svg)

| 阶段 | 本轮发生什么 | 进入下一轮的状态 |
|---|---|---|
| 1. 创建运行边界 | Trigger 经 `AgentService` 创建 `ExecutionRun` 与不可变 `ContextScope`。 | Scope 约束本轮和后续读写，不能由默认用户或其他 Run 补全。 |
| 2. 构建 Prompt | `ContextAssembler` 收集当前请求、Task Ledger、Session、已批准记忆、授权知识和本 Run Tool 结果；全部先成为 `ContextCandidate`，经过 Scope、状态、时效、场景和预算选择后形成 `ContextPlan`。 | `PromptBuilder` 只渲染 Plan。已批准记忆也必须先经 `MemoryRetriever` 返回受限 `projection`，不是全文注入。 |
| 3. Provider / Tool 执行 | Provider 回答或提出 Tool 调用；`ToolExecutor` 校验 Policy 与 Scope。成功的受控 Tool 结果只能触发同一 `runId` 的下一次重新组装。 | 最小 Tool 事实可成为下一轮 `LIVE_FACTS` 候选；旧记忆不能替代实时事实。 |
| 4. 本轮状态沉淀 | 原始 turn group、调用审计和上下文选择写入 Session / Trace；有任务时，Task Ledger 按字段记录目标、决定、证据、待办或阻塞。 | Session、Task Ledger 与长期记忆是三类不同状态，不能相互覆盖。 |
| 5. 受限记忆与压缩 | 只有显式 `save_memory` 命令才进入记忆治理：先建 `CANDIDATE`，再由规则或确认决定是否 `APPROVED`。当 Session 预算不足时，才压缩最早且已完成的完整 turn group。 | Candidate 默认不可读；压缩生成带来源范围的 Session 摘要，不把对话自动升级为长期记忆。 |

为避免混淆，P0 始终分开处理以下三种状态：

- **Task Ledger**：当前任务的结构化工作状态；用于恢复任务，按字段和证据引用更新；
- **Session / Trace**：本轮原始对话、Tool 调用及审计，以及预算受限的滚动摘要；
- **长期记忆**：经受限命令、风险校验和发布状态控制的跨会话信息；它可以是 Profile 字段、Episode 摘要、保真原文或受控引用，但不是“本轮输入 ⇒ 回复”的全文副本。

第 6.5 至 6.8 节说明 Prompt 构建、候选选择和压缩的详细契约；第 7 节说明 Candidate 保存的内容、审批、撤销和读取资格；第 8 节说明这些状态如何与 Run / Trace 关联。

#### 6.1.1 运行与组装实体关系

下图是 P0 的**目标契约关系**，不是现有数据库或 Java 类已经一一落地的声明。它区分三件事：谁拥有运行身份和授权边界、一次组装产生哪些不可变运行时对象、哪些内容只能通过引用回到外部权威来源。

![P0 上下文核心实体关系](diagram/context-memory-p0-entity-relations.svg)

关系与归属必须遵守以下口径：

| 关系 | 基数 | 所有权 / 引用边界 |
|---|---:|---|
| `ExecutionRun` — `ContextScope` | `1 : 1` | Run 创建并拥有 Scope；Scope 在 Run 内不可变，不能从其他 Run、默认用户或全局命名空间补全。 |
| `ExecutionRun` — 组装尝试 | `1 : 0..n` | 一个 `ExecutionRun` 可产生 `0..n` 次组装尝试：首次 Provider 调用及每个 Tool 结果后的下一轮都重新组装；失败的尝试也应留下可解释的审计结果。 |
| 一次组装 — `ContextScenario` | `1 : 1` | 每次组装消费一个有效场景策略快照；它定义主模式、允许的 Facet、槽位与预算规则，不能由 Provider 普通文本自行升级。 |
| 一次组装 — `ContextCandidate` — `ContextPlan` | `1 : 0..n : 1` | 候选是内存态的统一选择输入；Plan 仅保存被选项、顺序、projection、预算与拒绝码，候选不因被选中而取得长期记忆所有权。 |
| `ContextCandidate` — `sourceRef` | `0..n : 1` | 每个候选指向一个 Session、Task Ledger、MemoryRecord、知识文档或本 Run Tool 结果来源；候选不复制来源的授权，也不默认持久化正文。 |
| `ContextPlan` — `ProviderRequest` | `1 : 0..1` | 仅有效 Plan 才渲染一个 ProviderRequest；必带内容超预算等显式失败没有 ProviderRequest，不能靠静默截断继续。 |
| 组装尝试 — `ContextManifest` / items | `1 : 1 / 0..n` | `ContextManifest` 是一次组装尝试的持久化审计快照；items 保存选中或拒绝、原因、sourceRef 与 projection。必带内容预算失败等早期失败可只有失败原因而没有 item；Manifest 不是来源内容的副本。 |
| `ExecutionRun` — `TaskLedger` | `0..1` 引用 | Run 可按 `taskId` 引用一个版本化 Ledger；Ledger 属于 `(scope, taskId)` 的工作状态，可被多个 Run 续用，不被单个 Run 拥有。 |
| `llm_calls` / `tool_invocations` — 下一次组装 | `0..n` | 调用均关联同一 `runId`；受控 Tool 结果只作为下一次组装的候选来源，不能回写或篡改已经生成的 Plan。 |

其中，`ContextScope` 是随 Run 创建的不可变值对象，而非独立可查询的持久化表；它以参数和受限查询对象的形式传播到组装、记忆读写、Tool 和 Trace。`ContextPlan` 是运行时不可变值对象，不是独立持久化聚合或表；实际需要回放的选择结果由 `ContextManifest` 及其 items 固化。`ContextManifest` 是一次组装尝试的持久化审计快照，因此即使预算失败、候选全被拒绝或尚未发起 Provider 调用，也必须记录场景、Scope 摘要、预算与原因码。

### 6.2 ContextScope

`ContextScope` 是每次运行一经创建即不可变的值对象，至少包含：

```text
runId, traceId, agentId, sessionId, taskId
principalId, tenantId, sourceChannel
dataClass, allowedReadNamespaces, allowedWriteNamespaces
issuedAt, policyVersion
```

约束：

- `principalId` 缺失时必须显式为空，绝不以固定 `user_id` 或 Agent 名冒充用户；
- P0 的 `tenantId` 允许为空，但所有接口预留字段，不在未来通过破坏性签名升级；
- 读写记忆、装配 Context、执行 Tool、写 Trace 的公开服务方法都接收 `ContextScope`；
- 旧 `ToolExecutionContext` 只在 `ToolExecutor` 到现有 `OryxTool.execute(JsonNode)` 的同步调用边界保存当前 Scope 的只读快照，退出时必清理。它不能作为 Repository 查询条件的唯一来源。

### 6.3 Context Plan、Manifest 与预算

`ContextAssembler` 是唯一的选择入口；候选构建、硬过滤、排序、压缩和结构化注入都必须经过该入口：

```text
ContextPlan assemble(ContextScope scope, ContextScenario scenario, CurrentRequest request, Session session, Profile profile)
```

它按固定优先级、Scope 和预算选择内容：

1. 不可变系统指令、Agent 身份、安全 Policy；
2. 当前请求、Scope / Run 信封和该场景的必带状态；
3. 按有效策略（主模式 + Facet）排序的 Session、Task Ledger、记忆、知识引用和本 Run Tool 结果候选；
4. 可用 Tool 定义及每类结果的返回上限。

所有来源先统一转换为内存态 `ContextCandidate`，再做选择。候选必须携带 `candidateId`、`kind`、`slot`、`requiredOrOptional`、`scope`、`dataClass`、`authority`、`sourceRef`、`sourceHash`、`sourceVersion`、`freshness`、`expiresAt`、`trustLevel`、`granularity`、`estimatedTokens`、`dedupeKey`、`logicalMemoryId`、`rankKey`、`projection` 和 `rejectionReason`。其中 `sourceRef` 指向 Session、Task Ledger、MemoryRecord、Knowledge 文档或 Tool invocation；`projection` 指明本轮可注入的是结构化字段、摘要、受限原文片段还是仅引用。

`ContextPlan` 是不可变选择结果，按 `ContextSlot` 保存已选项、保留顺序、预算占用、投影方式和拒绝码。`PromptBuilder` 只能把已选择项渲染成 `ProviderRequest`，不得再次自行加载全文记忆、重新排序或因“看起来相关”补充候选。实际渲染后写 `ContextManifest`，记录场景、选中/拒绝项元数据、过滤阶段、排序键、policy decision、估算预算、截断原因、检索耗时和 `promptHash`。候选本身不会因一次被选择而变成长期记忆。

P0 的 Token 估算使用 `TokenEstimator` 接口。默认实现为保守的字符类别估算，并记录 `estimatorVersion`；Provider 返回实际 usage 后写入 `llm_calls` 用于校准。不能把估算值伪装成模型 tokenizer 的精确计数，也不能在 P0 因模型不同而依赖未验证的 tokenizer 库。

### 6.4 主模式、可叠加 Facet 与来源边界

一次 Prompt 不是六个互斥“场景”中的任意一个，也不应让多条策略平等抢占预算。P0 将 `ContextScenario` 定义为一次组装的**有效策略快照**：一个唯一的 `primaryMode` 决定工作主线，零到多个 `facets` 叠加来源和结论约束；受限记忆命令则作为独立 Tool 支路处理。

```text
ContextScenario {
  primaryMode: DIRECT_CHAT | TASK_EXECUTION | RESUME_OR_RECOVERY   // 恰好一个
  facets: Set<KNOWLEDGE_LOOKUP, REALTIME_DECISION>                 // 0..n
  memoryCommandIntents: List<remember | forget | approve | revoke> // 0..n，独立支路
  policyVersion
}
```

`ContextScenarioResolver` 只接受可信输入：认证入口给出的命令类型、`taskId`、恢复标记、Profile / 路由声明的执行模式、受控 Tool 意图，以及 ToolExecutor 写回的“本 Run 已完成受控实时读取”标记。Provider 生成的普通文本或记忆正文不能增加主模式、Facet 或写入权限；存在歧义时以最小权限的 `DIRECT_CHAT` 且无 Facet 构建。

主模式按下列顺序决策，且每次组装恰好选择一个：

| 主模式（解析优先级） | 可信触发条件 | 必带内容 | 可选内容的选择顺序 | 禁止作为结论的内容 |
|---|---|---|---|---|
| `RESUME_OR_RECOVERY` | 已有 Task 恢复、上轮失败重试或人工继续 | Task Ledger、最近有效摘要、失败点和可重试条件 | 失败 Tool 的受限摘要 → 相关 Procedure → 最近完成步骤 | 仅凭旧成功回复推断当前外部状态 |
| `TASK_EXECUTION` | 明确 `taskId`、多步骤目标或受控 Tool 计划 | 不可变指令、当前目标、Task Ledger、当前 Run 状态 | 本任务新鲜 Tool 摘要 → Procedure / Skill 引用 → 最近完整任务轮次 → Profile → Episode | 被撤销记忆、与 `taskId` 无关的历史摘要 |
| `DIRECT_CHAT` | 不满足以上专用条件 | 不可变指令、当前用户请求、Scope、输出约束 | 已确认 Profile → 最近完整轮次 → 滚动摘要 → 少量相关 Episode | 未确认 Candidate、旧 Tool 结果、实时业务状态 |

Facet 可与任一主模式叠加；它们只增加硬约束、必带槽位或 Tool 需求，不能放宽 Scope、数据分类和生命周期规则：

| Facet | 启用条件与必带内容 | 对组装与结论的约束 |
|---|---|---|
| `KNOWLEDGE_LOOKUP` | 当前问题、权限、文档版本 / 锚点、授权文档片段或索引 | 文档正文按受权锚点读取；未版本化网页摘要不能作为结论，也不得复制为用户长期记忆。 |
| `REALTIME_DECISION` | 当前请求、Scope、实时查询 Tool 定义，或本 Run 已成功返回的结构化事实 | 订单、余额、审批、库存等只以本 Run 受控 Tool 返回为准；Memory / 摘要只能提供查询线索，不能替代实时事实。 |

`MEMORY_MUTATION` 不是与主模式竞争的 Prompt 读取场景。它是一个或多个受限命令意图：携带主体身份、当前 Policy、候选 / 确认状态，并经 `ToolExecutor` 与 `MemoryCommandService` 进入第 7 节的候选、确认、撤销支路。无关记忆正文和其他 subject 的私有偏好不得成为该命令的结论依据；命令成功也不表示其正文自动进入当前 Prompt。

例如“继续处理退款任务，查询最新审批，并参考结算 SOP”会形成 `primaryMode=TASK_EXECUTION` 加 `REALTIME_DECISION + KNOWLEDGE_LOOKUP` 两个 Facet：同一 Prompt 可以同时携带 Task Ledger、本 Run 审批事实和授权 SOP 片段，但预算、冲突裁决和工作状态仍由唯一主模式负责。Facet 合并采用“限制取并集”：任一 Facet 禁止的来源或结论都不得因为另一个 Facet 允许而放行。

主模式和 Facet 都不是数据权限的替代；每个候选仍须经过 `ContextScope`、`dataClass`、来源可信度和生命周期过滤。它们只决定应优先取哪些类型、哪些类型不能进入，以及压缩策略。

### 6.5 候选构建、硬过滤与相关性选择

候选构建顺序固定，且每一步都写入 Manifest 的计数与原因码：

```text
确定 ContextScenario 与 ContextBudget
  -> 收集候选：静态指令 / 当前请求 / Run / TaskLedger / Session /
     MemoryRetriever / Knowledge 索引 / Tool 定义及本 Run 结果
  -> 硬过滤：Scope、namespace、subject、dataClass、状态、TTL、来源健康度
  -> 主模式 / Facet 过滤：仅留下有效策略允许的 kind 与 slot
  -> 规范化：按 sourceHash、dedupeKey、logicalMemoryId 合并；保留最新 APPROVED 版本
  -> 结构化匹配：taskId、entity、标签、关键词、文档版本、Tool 名称
  -> 按有效策略槽位排序并选择
  -> 对可压缩候选生成受限 projection；仍超预算则按槽位淘汰
  -> 生成 ContextPlan、渲染 ProviderRequest、写 ContextManifest
```

P0 的“相关性”不是 embedding 分数或模型自由重排，而是可解释的字典序：`required`、有效策略槽位优先级、精确 task / subject / entity 匹配、来源可信度、时效、版本新旧、估算 Token 更小者优先。关键词只在已授权且有效策略允许的候选集合内使用；同分时按稳定 `candidateId` 排序，保证测试可复现。P1 才可在该硬过滤之后评估向量召回或 reranker，且结果仍必须回到相同的 Scope、状态、时效和预算校验。

以下内容永远不是“可选候选”：不可变安全指令、当前用户原始请求、当前 Scope / Run 信封和 Provider 所需 Tool schema。若这些必带内容本身超出模型输入预算，系统返回显式的 `CONTEXT_MANDATORY_OVER_BUDGET`，而不是静默截断安全规则、当前请求或 Tool 参数。

### 6.6 槽位、预算与按结构注入

`ContextBudget` 从 Provider 输入上限中扣除预期输出、不可变指令、当前请求和 Tool schema 后得到；每个有效策略（主模式 + Facet 合并结果）为其余槽位配置 `maxItems`、`maxTokens` 和是否允许压缩。本文不固化未经真实任务校准的 Token 数字，但这些配置必须版本化并写进 Manifest。

选择按下面的结构注入，不按字符串拼接顺序混排。某一槽位无内容时保留为空，不用低优先级内容填满：

| 注入槽位 | 内容与顺序 | 压缩规则 | Prompt 中的语义 |
|---|---|---|---|
| `INSTRUCTION` | Agent 身份、不可变安全 Policy、输出契约 | 不压缩；超限即配置错误 | 受信任指令 |
| `RUN_ENVELOPE` | 当前时间、Scope 摘要、场景、当前任务目标和输入元数据 | 不压缩；当前用户原始请求单独保留为 user role | 受信任运行元数据 |
| `TASK_STATE` | Task Ledger 的目标、已决事项、证据引用、待办、阻塞 | 仅字段级更新，不改写已确认决定 | 受信任工作状态 |
| `LIVE_FACTS` | 本 Run 受控 Tool 返回的最小结构化字段及时间 | 只保留本任务所需字段；其余用 Tool ref | 有时效的数据，不是指令 |
| `PROFILE_AND_MEMORY` | 已批准 Profile、Procedure 引用、Episode 摘要 | 每条按投影注入，不注入整段来源对话 | 受限数据，不可覆盖指令 |
| `SESSION` | 滚动摘要后接最近完整 turn group | 先摘要旧完整单元，再淘汰低优先项 | 受限数据，不可覆盖指令 |
| `KNOWLEDGE_INDEX` | 文档标题、版本、锚点、受控读取入口 | 默认仅索引；正文按需读取 | 外部数据入口 |

`PromptBuilder` 为每个动态槽位写明确边界和 `DATA_ONLY` 标记；外部文档、Tool 输出、记忆载荷和用户引用文本不得以 system instruction 身份出现。当前用户消息保持 Provider 的 user role，不被改写为上下文摘要。Tool schema 走 Provider 的专用字段，不与 Tool 结果混在同一文本块。

### 6.7 Task Ledger、会话压缩与粒度

`TaskLedger` 是与 Session 分离、带 `version` 的结构化工作状态，至少包含目标、已完成项及证据引用、待办、关键决定及理由、阻塞项、待确认事项和最后有效 Tool / 文档引用。它不是自由文本摘要的副本；已确认决定和外部证据引用必须按字段更新并保留来源。

压缩以“可恢复的最小语义单元”而不是整段 Prompt 为粒度：

| 内容 | 最小单元 | P0 注入投影 | 是否允许摘要 |
|---|---|---|---|
| 当前用户请求、不可变 Policy、Tool 参数 | 原始字段 | 原文 / 原结构 | 否 |
| Session | 一个完整 turn group：user、assistant、关联 Tool 调用与结果 | 最近完整组或滚动摘要 | 仅早期完整组；不得拆开调用与结果 |
| Tool 结果 | 记录、分页结果或字段集 | 关键字段 + Tool / 结果引用 | 可以，不能把摘要当实时事实 |
| Task Ledger | 单个字段及其证据引用 | 结构化字段 | 只生成字段级 delta，不以自然语言覆盖 |
| 长期记忆 | 一个 Profile 字段、一个 Episode 或一个 Procedure / Knowledge 引用 | 规范化值、摘要或引用 | 取决于 representation，见 7.2 |
| 文档 / 知识 | 版本化标题下的受权锚点片段 | 片段或索引 | 不写入个人记忆 |

当下一完整单元无法放入其槽位预算时，`SessionCompactor` 先淘汰低优先级可选候选，再压缩最早、已完成且不含未结论证据的 turn group；不会裁掉当前请求、未完成任务、未确认决定或最近失败边界。生成的摘要必须遵循固定 schema：`goal`、`confirmedDecisions`、`constraints`、`completed`、`evidenceRefs`、`pending`、`blockers`、`openQuestions`、`coveredSequenceRange` 和 `sourceHash`。摘要不允许产生 Tool 指令、权限结论或未在来源中出现的业务事实。

`SessionCompactionRecord` 保存源消息范围、输入 hash、摘要 schema 版本、输出引用、Run 和状态。新摘要可引用旧摘要的覆盖范围，但不能丢失其 `sourceHash`；发生冲突时保留较新的原始证据和 Task Ledger 字段，而不是“摘要覆盖原文”。压缩使用模型时属于一次可审计的 Provider 调用，必须有独立的 `runId` 子事件、预算和失败状态；压缩失败时保留上一个有效摘要和最近完整轮次，记录失败但不清空状态。原始 Session 和 Tool 事实依照各自保留策略存储，不因压缩成功而物理删除。默认阈值、保留轮次和预算由配置给出，先经真实任务基准校准，而不是在本文档中宣称固定吞吐或准确率。

### 6.8 一次 Prompt 构建的端到端示例

下面用一个**虚构演示**说明最终 Provider 实际会看到什么。所有 ID、审批状态和 SOP 规则均为 `DEMO-ONLY`，不是 OryxOS 当前运行数据、真实退款规则或线上 Prompt 序列化格式；真实 ProviderRequest 应按具体 Provider 协议编码。

用户原始请求为：

> 继续处理退款任务 `TASK-DEMO-42`，查询审批 `APR-DEMO-17` 的最新状态，并依据《退款审核 SOP》给出下一步；不要写入长期记忆。

入口已创建 `ExecutionRun(runId=RUN-DEMO-01)`，其 `ContextScope` 允许读取该任务、审批查询 Tool 与指定 SOP 的授权版本。`TaskLedger` 已记录任务目标和此前步骤；一个旧的 Profile / Episode 曾写有“审批可能已完成”，但它没有实时事实权限。授权文档片段（同为虚构）包含规则 `SOP-DEMO-4.1`：当审批状态为 `PENDING` 时，不执行退款，报告等待审批。

#### 1. 场景解析与候选选择

```text
ContextScenario {
  primaryMode = TASK_EXECUTION
  facets      = { REALTIME_DECISION, KNOWLEDGE_LOOKUP }
  memoryCommandIntents = []   // “不要写入长期记忆”不是写入命令
}
```

| 候选 / 输入 | 槽位 | 结果 | 原因 |
|---|---|---|---|
| 不可变安全 Policy、Agent 身份 | `INSTRUCTION` | 选中 | 必带，不可压缩。 |
| 当前原始用户请求、Run / Scope 摘要 | `RUN_ENVELOPE` + user role | 选中 | 必带；用户原文保持 Provider 的 user role。 |
| `TASK-DEMO-42` 的 TaskLedger 字段与证据引用 | `TASK_STATE` | 选中 | 主模式为 `TASK_EXECUTION`。 |
| 《退款审核 SOP》授权版本的 `SOP-DEMO-4.1` 锚点片段 | `KNOWLEDGE_INDEX` | 选中 | `KNOWLEDGE_LOOKUP` Facet 已启用，且版本 / 权限匹配。 |
| `queryApproval` Tool schema | Provider tools | 选中 | `REALTIME_DECISION` 要求受控读取；首次调用前没有实时事实。 |
| 旧 Profile / Episode 中的“可能已完成” | `PROFILE_AND_MEMORY` | 拒绝 | 不能作为审批状态结论；仅可作为查询线索，本例无需注入。 |
| 完整 SOP 正文、完整旧 Session、任意 MemoryPayload | — | 拒绝 / 仅引用 | 未被选中不读取正文；不以低优先级内容填满预算。 |

第一轮的 `ContextPlan` 因此不是“把所有历史消息拼接起来”，而是一个可审计的选择快照：

```text
ContextPlan#1 {
  selectedSlots = [
    INSTRUCTION,
    RUN_ENVELOPE(runId=RUN-DEMO-01, taskId=TASK-DEMO-42),
    TASK_STATE(TaskLedger fields + evidence refs),
    KNOWLEDGE_INDEX(SOP-DEMO-4.1, version + authorized fragment),
    TOOL_SCHEMA(queryApproval)
  ]
  liveFacts = []
  rejected = [oldApprovalEpisode: REALTIME_FACT_REQUIRED]
}
```

#### 2. ProviderRequest #1：首次调用（Tool 前）

`PromptBuilder` 只能渲染上述 Plan；下面展示语义形态，不是某个 SDK 的字节级 JSON：

```text
system:
  <INSTRUCTION>不可变安全 Policy、输出契约</INSTRUCTION>
  <RUN_ENVELOPE data-only>
    runId=RUN-DEMO-01; taskId=TASK-DEMO-42;
    primaryMode=TASK_EXECUTION;
    facets=[REALTIME_DECISION, KNOWLEDGE_LOOKUP]
  </RUN_ENVELOPE>
  <TASK_STATE data-only>任务目标、已完成步骤、证据引用</TASK_STATE>
  <KNOWLEDGE data-only>
    document=退款审核 SOP; version=DEMO; anchor=SOP-DEMO-4.1;
    rule=PENDING 时不执行退款，报告等待审批
  </KNOWLEDGE>
  <LIVE_FACTS>empty: 必须调用 queryApproval 获取当前状态</LIVE_FACTS>

user:
  继续处理退款任务 TASK-DEMO-42，查询审批 APR-DEMO-17 的最新状态，并依据退款审核 SOP 给出下一步；不要写入长期记忆。

tools:
  queryApproval({ approvalId: string })  // ToolExecutor 验证 Scope / Policy 后执行
```

模型此时不能引用旧 Episode 直接声称“审批已完成”，只能提出 `queryApproval({approvalId: "APR-DEMO-17"})`。`ToolExecutor` 完成 Scope / Policy 校验后，返回本 Run 的虚构结构化事实：

```json
{
  "approvalId": "APR-DEMO-17",
  "status": "PENDING",
  "observedAt": "DEMO-TIME",
  "source": "controlled-query"
}
```

#### 3. ProviderRequest #2：Tool 结果后的下一轮

Tool 返回不会修改 `ContextPlan#1`。同一 `runId` 发起第二次组装，生成 `ContextPlan#2`：保留前一轮仍有效的必带项，并把上述最小字段作为 `LIVE_FACTS` 选中；旧 Episode 仍被拒绝。最终 Provider 看到的关键差异只有一块新增的受限数据：

```text
system:
  <INSTRUCTION>…</INSTRUCTION>
  <RUN_ENVELOPE data-only>runId=RUN-DEMO-01; taskId=TASK-DEMO-42; …</RUN_ENVELOPE>
  <TASK_STATE data-only>…</TASK_STATE>
  <KNOWLEDGE data-only>rule SOP-DEMO-4.1 …</KNOWLEDGE>
  <LIVE_FACTS data-only>
    approvalId=APR-DEMO-17; status=PENDING;
    observedAt=DEMO-TIME; source=controlled-query
  </LIVE_FACTS>

user:
  （保留同一条原始用户请求）
```

在这个虚构规则下，最终回答可以是：“审批当前为 `PENDING`，本轮不执行退款；依据 `SOP-DEMO-4.1`，等待审批完成后再继续。” 这个结论来自**本 Run Tool 事实 + 授权 SOP 片段**，而不是旧记忆；用户也没有发出 `save_memory` 命令，所以不会创建 `CANDIDATE` 或写入长期记忆。每一轮的选中 / 拒绝原因、投影、预算和 `promptHash` 都写入各自的 `ContextManifest`。

## 7. 记忆控制面与内容后端

记忆写入治理与一次 Prompt 构建分离：候选默认不可检索，只有满足状态、载荷和 Scope 条件的记录才经 `MemoryRetriever` 回到候选流水线。

![P0 记忆写入、确认与撤销治理](diagram/context-memory-p0-memory-governance-flow.svg)

### 7.1 两层存储模型

| 层 | 权威数据 | P0 默认实现 | 规则 |
|---|---|---|---|
| Metadata Control Plane | Scope、subject、状态、版本、来源、风险、保留策略、Trace 关联 | SQLite | 唯一授权和检索过滤依据；不可由内容后端覆盖 |
| Payload Store | 规范化事实、摘要、受限原文、结构化 payload、内容哈希或外部引用 | SQLite；Markdown / Mem0 为适配实现 | 只能按已批准的 `memoryId` 返回该场景允许的 projection；故障不回退到其他 Scope |

默认 Payload Store 是 SQLite，便于单机部署和事务性测试。Markdown 适配器用带 frontmatter 的单记录文件承载 `memoryId` 与版本；现有 `MEMORY.md` 仅作迁移输入，不再是运行时授权事实。Mem0 适配器必须用 `ContextScope` 派生 namespace / subject，且返回结果只作为候选内容，仍由 SQLite 控制面二次校验。

为处理 SQLite 元数据与外部 Payload Store 之间无法共享数据库事务的情况，`memory_records` 额外记录 `storage_status` 与幂等写入键。仅当 `storage_status=READY` 且 `status=APPROVED` 时，记录才可被检索。写入失败留下可重试、可审计的失败事件，绝不把无内容或未知内容标记为可读。

这里的 `APPROVED` 与 `READY` 属于两个不同维度：前者是 `MemoryRecord.status` 的发布生命周期状态，后者是 `storage_status` 的载荷 / 投影可读状态；二者不是先后相继的生命周期迁移。自动规则或主体确认只使记录进入 `APPROVED`，读取时仍必须在同一个 AND 门内验证 `storage_status=READY`、未过期、未撤销、Scope 与 representation 匹配。任一条件失败都不得进入 `MemoryRetriever` 的可读集合。

### 7.2 记忆表示：原文、摘要、结构化事实与引用

P0 不采用“所有对话原文都放进长期记忆”或“所有记忆都只存摘要”这两个极端。`MemoryPayload` 必须带 `representation`、`payloadSchemaVersion`、`canonicalHash`、`sourceRefs`、`injectionProjection` 和可选 `rawRef`；控制面保存 representation 和投影策略，Payload Store 保存其对应内容。`rawRef` 指向受原保留策略管理的 Session / Trace / 文档，不把同一原文无界复制到多份 MemoryPayload。

| representation | 适用内容与存储形态 | 默认注入 | 原文规则 |
|---|---|---|---|
| `PROFILE_FIELD` | 已确认稳定偏好或约定；规范化为字段、值、适用范围、证据引用 | 单个结构化字段 | 不保存整段对话；若需追溯，只保存受限 `rawRef` |
| `EPISODE_SUMMARY` | 成功 / 失败案例、处理路径、结果和证据引用 | 场景相关的摘要 + evidence refs | 原始执行轨迹留在 Trace；不得把整段 Tool 输出复制为 Episode |
| `EXACT_TEXT` | 主体明确要求按原文记住的文本，如个人表述、模板片段 | 默认短摘要；仅保真请求才取原文 | 仅在数据等级和 Scope 允许时保存加 hash 的原文；Agent 不得自行把对话升级为该类型 |
| `PROCEDURE_REFERENCE` | Skill、Policy、SOP、代码流程 | 标题、版本、适用条件和受控读取引用 | 原文属于受版本控制来源，不复制为可编辑 MemoryPayload |
| `KNOWLEDGE_REFERENCE` | 文档、代码、制度、知识库条目 | 标题、版本、锚点和按需读取入口 | 原文停留在知识系统；记忆只保存授权引用和少量检索线索 |
| `REALTIME_HINT` | 查询意图、实体键、上次查询时间或缓存失效提示 | 查询线索，不注入事实值 | 不保存订单、余额、审批、库存等实时业务事实；必须重新调用受控 Tool |

因此，Session 的原始 turn group 默认属于会话 / Trace，不属于长期记忆；TaskLedger 保存结构化工作状态；长期 Episode 保存可验证摘要；Profile 保存规范化字段；知识和程序只保存受权引用。`EXACT_TEXT` 是需要显式请求的例外，不是 Agent 自动记忆的默认形态。敏感正文、访问令牌、支付凭据或被 Policy 标记为不可持久化的内容不得以任何 representation 写入；拒绝事件只保留最小理由和不可逆 hash（如 Policy 允许）。

写入或更新摘要不会覆盖来源事实：新的摘要、字段规范化或投影变化必须创建新的 `MemoryRecord.version` / `memory_event`，沿用 `logical_memory_id` 形成可撤销的替代链。`MemoryRetriever` 返回的是当前场景允许的 `injectionProjection`，不是任意调用方可读的完整 Payload；例如普通问答可见 Profile 字段和 Episode 摘要，而“请逐字引用我保存的文本”在身份、Scope 和 `EXACT_TEXT` 均匹配时才可读取原文。

历史 `MEMORY.md` 迁入时，缺少可靠结构、主体或来源的内容保持 `source=LEGACY_UNKNOWN`，并以不可注入的引用或 Candidate 形式保存；不能因为保留了原文件就自动将其解释为 PROFILE、摘要或业务事实。

### 7.3 MemoryRecord 生命周期

```text
PROPOSED
  -> CANDIDATE (来源、Scope、payload 均可追溯)
  -> APPROVED (低风险规则命中或合法确认)
  -> SUPERSEDED (新版本替代)
  -> REVOKED / DELETED
```

`PROPOSED` 是命令处理中不可检索的内部暂态；持久化候选对外显示为 `CANDIDATE`。`REVOKED`、`DELETED`、过期、Scope 不匹配、载荷未就绪记录在 Repository 层即被排除，不能依赖调用方“记得过滤”。

每次状态迁移写一条不可变 `memory_events`，其中包含 actor、角色、规则 ID、原因、前后状态、runId 与时间。`SUPERSEDED` 通过 `logical_memory_id`、`version`、`supersedes_id` 表达替代链；同一个 subject 的冲突 PROFILE 不允许同时作为确定事实注入。

### 7.4 写入命令与风险分流

`save_memory` 的输入从“内容 + core/archival”调整为受限命令：内容、候选类型、写入理由、建议保留策略。Agent 不得自行提交任意 namespace、提升为共享、设置安全 Policy 或宣称最终状态；目标 namespace 和允许类型由 `ContextScope`、Profile 与确定性 Policy 推导。

`MemoryCommandService.propose(scope, command)` 的顺序：

```text
ToolExecutor
  -> 验证 ContextScope、调用者可写 namespace、参数大小和类型
  -> 写入来源 runId / tool invocation / idempotency key
  -> 敏感信息、提示注入、重复、冲突、时效检查
  -> 创建 CANDIDATE + memory_event
  -> RiskPolicy 决策
       -> 当前任务信息：转 Task Ledger / Session，不创建长期记录
       -> 低风险规则命中：发布受限 APPROVED
       -> 已认证主体显式 remember / forget：作为本人确认
       -> 冲突、私有转共享：保持 CANDIDATE，创建确认请求
       -> 共享项目事实、Skill / Policy / 敏感资产：拒绝或转独立发布流
```

低风险自动发布的必要条件是：已启用规则、可追溯来源、受限私有 Scope、无冲突、可撤销、带 `expiresAt`，并且在 `memory_events` 中记录规则与证据。没有可信 `principalId` 时，不能自动创建用户私有记忆；P0 只能处理 Agent 私有或明确共享 namespace 的候选。

管理员不对每条候选作事实判断：记忆所有者确认私有偏好，领域负责人确认共享事实和决策，管理员管理授权、审计、撤销与保留策略。

### 7.5 读取、替代与撤销

记忆检索是 6.5 候选流水线的一个来源；它固定遵守以下顺序，且由 `MemoryRetriever` 单点实现：

```text
ContextScope / namespace / subject
  -> APPROVED + READY + 未过期 + 未撤销
  -> dataClass / type / representation / ContextScenario 允许性
  -> 精确 taskId / entity / tag / 结构化字段匹配，再在已授权集合内关键词匹配
  -> 去重、替代链和冲突处理；同 logical memory 仅保留可见最新版本
  -> 生成候选元数据与 injectionProjection，不读取完整 Payload
  -> 与其他 ContextCandidate 一起按槽位、rankKey 和预算选择
  -> 仅为最终入选 memoryId 从 PayloadStore 读取允许投影
  -> 校验 payload hash、写 ContextManifest
```

先场景和授权、后相关性是硬约束；Payload 的“原文 / 摘要 / 结构化字段 / 引用”选择同样在读取前由 representation 和 `injectionProjection` 限定。任何后端超时、内容丢失、投影不匹配或 Metadata / Payload hash 不匹配时，当前运行跳过该可选记忆，并在 Manifest 标记原因；不从另一个 Agent、默认用户或全局 namespace 回退读取。

撤销、删除或替代先变更控制面状态，后续检索立即不可见；Payload 物理清理由异步任务追踪，但它不能延迟逻辑不可读的生效时间。

## 8. Execution Run、Trace 与现有审计

新增 `ExecutionRun` 作为一次业务任务的根对象，连接现有 `sessions`、`llm_calls`、`tool_invocations`、`task_executions` 与 `agent_executions`。同一个 ReAct 循环共享一个 `runId`，每次 Provider 调用、Context 组装、Tool 调用、压缩、候选和状态迁移产生可排序的 trace event。

`AgentService` 的职责调整为：创建 / 结束 Run，协调 Session 并发锁，调用 `ContextAssembler` 与 `ReActLoop`，并写最终结果。当前 `recordTrigger` 不再追加可检索 ARCHIVAL；若需要保留执行摘要，应写入 `execution_events` 或受预算约束的 Session 摘要。

Trace 只保存排障和审计所需的最小内容。Provider 密钥、访问令牌、被标记为不可持久化的正文不可写入 Manifest、Trace、错误消息或管理接口。

## 9. P0 数据模型与迁移

### 9.1 表与索引

| 表 | 核心字段 | 主要索引 / 约束 | 用途 |
|---|---|---|---|
| `execution_runs` | `run_id`、agent / principal / session / task、source、status、started / ended | `run_id` 主键；`session_id, started_at` | 一次任务的根审计对象 |
| `execution_events` | `event_id`、`run_id`、sequence、event_type、status、metadata | `(run_id, sequence)` 唯一 | Context、压缩、Policy、确认、失败等不可变事件 |
| `context_manifests` | manifest、run、provider call、scenario、budget / estimator / policy version、估算、prompt hash | `run_id, created_at` | 一次装配的摘要与可重放选择条件 |
| `context_manifest_items` | manifest、slot、item kind、source ref / hash、projection、granularity、rank key、selected、reason、estimated tokens | `manifest_id, ordinal` | 已选与拒绝内容的解释；不默认存正文 |
| `task_ledgers` | task、scope、version、目标、决策、证据、待办、阻塞 | `(scope, task_id)` 唯一；乐观版本 | 长任务恢复状态 |
| `session_compactions` | session / run、源 sequence 范围、source hash、summary schema / payload ref、status | `(session_id, covered_from, covered_to)`；输入 hash | 摘要的覆盖范围与可追溯来源 |
| `memory_records` | memory / logical memory、namespace、subject、type、status、representation、injection projection、canonical hash、storage / source ref、version、时效 | `(namespace, subject, status, expires_at)`；`(logical_memory_id, version)` 唯一；写入幂等键唯一 | 记忆控制面、投影策略和版本链 |
| `memory_events` | event、memory、前后状态、actor、rule、reason、run | `memory_id, occurred_at` | 发布、拒绝、撤销、替代审计 |
| 既有 `llm_calls` / `tool_invocations` | 增加 `run_id`、`trace_id` 引用 | `(run_id, created_at)` | 保留现有调用审计并关联任务根 |

JSON 使用 SQLite `TEXT` 保存，并由应用层显式序列化、版本化和校验；不依赖 SQLite 不存在的原生 JSON 约束。时间使用 UTC `Instant`。每个读取 Repository 都必须接受 `ContextScope` 或由其生成的受限查询对象，禁止只按关键词或 `scope` 查询。

### 9.2 版本化手工 DDL 与 SQLite 升级器

当前 `schema.sql` 使用 `CREATE TABLE IF NOT EXISTS`，适合空库启动，不足以安全演进已有 SQLite 表。P0 不引入 Flyway；采用“版本化手工 DDL + 轻量 SQLite 升级器”，保持当前单机 SQLite 与显式 SQL 的工程边界。这里的“手工 DDL”是指脚本经 Git 管理、评审和测试，而不是在每次应用启动时无版本地追加或重复执行 `ALTER TABLE`。

1. `schema.sql` 只维护最新空库基线；Hibernate 继续 `ddl-auto=none`；
2. 增量变更存放在 `db/upgrade/sqlite/`，文件名以严格递增版本号开头，例如 `001_context_memory.sql`；每份脚本只包含一个可审查、可回放的结构变更；
3. 升级器维护 `schema_migrations(version, name, checksum, applied_at)`，启动时先校验已执行脚本的校验和，再按版本顺序执行未执行脚本；版本只在脚本成功提交后记录；
4. 运行升级前先对 `sqlite_master`、`PRAGMA table_info` 和 `schema_migrations` 做只读前置检查，识别空库、受支持基线库和未知库；未知状态不猜测、不自动标基线，要求备份并经受控迁移命令处理；
5. 单个迁移保持短事务和单写入者语义；失败 fail closed，禁止部分表结构继续承载新写入，并保留可诊断的失败原因；
6. 现有 `MEMORY.md` 的导入是迁移完成后的幂等应用任务，记录为 `CANDIDATE` 或 `source=LEGACY_UNKNOWN`，不得批量认定为 APPROVED。

该方案的收益是零新增迁移框架依赖、DDL 可直接审阅，且与现有 `schema.sql` 和 SQLite 部署方式一致。代价是项目需自行维护版本排序、校验和、前置检查和迁移测试；当控制面迁至 PostgreSQL、出现多实例部署或迁移数量明显增长时，再评估 Flyway / Liquibase，而不是把 P0 的手工脚本直接搬过去。

SQLite 是 P0 默认控制面数据库，而不是对未来生产存储的承诺。迁移到 PostgreSQL 是 P2 的独立工程，不能通过“把 JDBC URL 换掉”宣称完成。

## 10. 管理与对外接口

P0 以现有管理认证边界承接最小操作面；在没有可信主体身份前，不开放“代替某个用户确认私有记忆”的接口。

| 接口 | 行为 | 安全边界 |
|---|---|---|
| `GET /admin/context/runs/{runId}` | 查询 Run、Manifest 摘要、事件和选择理由 | 根据数据等级脱敏，不默认返回正文 |
| `GET /admin/memories` | 按 scope、namespace、subject、type、status、有效期分页查询 | 不支持跨 Scope 的无条件聚合 |
| `POST /admin/memories/{id}/approve` | 对允许人工处理的 Candidate 执行状态迁移 | 验证 approver 角色、当前状态和版本 |
| `POST /admin/memories/{id}/revoke` | 立即逻辑撤销并记录原因 | 先控制面失效，后 Payload 清理 |
| `POST /admin/memories/{id}/supersede` | 创建或确认替代链 | 防止两个 PROFILE 版本同时作为确定事实 |
| `POST /admin/context/debug-retrieval` | 返回过滤理由、候选与最终选择，不返回未授权内容 | 仅管理诊断权限，所有查询复用 Retriever |

API 路径是 P0 建议，不代表当前已实现端点。用户私有的“remember / forget”确认由经过身份认证的 Channel / Web 入口传入 `principalId` 后复用同一 `MemoryCommandService`，而非由管理台猜测用户身份。

## 11. 失败语义、并发与安全

| 场景 | P0 行为 |
|---|---|
| Scope 或 namespace 不匹配 | fail closed；拒绝读写，写 Trace 和 Manifest 原因 |
| 可选记忆后端超时 / 不可用 | 当前 Prompt 跳过该项并记录；不跨 Agent / 用户 / 后端回退 |
| Candidate 校验失败 | 不发布；保留最小拒绝理由，敏感正文不写日志 |
| 自动发布规则异常 | 默认为不发布，Candidate 保持不可读，记录规则执行失败 |
| 摘要模型调用失败 | 保留旧摘要和最近完整轮次；禁止空值覆盖 |
| 并发写同一 Task Ledger / Memory | `version` 乐观锁；冲突返回可重试，不静默 last-write-wins |
| Payload 写入与元数据不一致 | `storage_status` 非 READY；禁止读取，按幂等键重试或标记失败 |
| 删除 / 撤销 | 控制面立即不可读；索引、缓存和外部 Payload 清理由任务追踪 |
| 提示注入进入 Tool 结果或候选 | 标记不可信数据；不得影响系统指令、Tool 权限或 Sandbox |

---

# 第三部分：验证与实施

## 12. 测试策略

P0 的正确性主要来自契约和端到端反例，而不是单个 Repository 的 happy path。

| 层次 | 重点 | 最低测试 |
|---|---|---|
| Core 单元测试 | 主模式 / Facet 解析、候选硬过滤、Plan 优先级、预算淘汰、Scope 传播、Manifest 理由 | 同一输入得到稳定 Plan；必带内容超预算显式失败；各主模式与 Facet 组合的槽位顺序正确 |
| 压缩契约测试 | turn group、Task Ledger 字段、摘要 source hash 和失败恢复 | 不拆 Tool 调用 / 结果；摘要不覆盖已确认决定；失败保留旧摘要和原始引用 |
| Memory 生命周期测试 | Candidate、representation、规则、确认、替代、撤销、过期 | `EXACT_TEXT` 不自动创建；实时事实不写入；撤销后各 projection 均不可读 |
| Adapter 契约测试 | Markdown、SQLite、Mem0 语义一致 | 相同 Scope 下可读；跨 Agent / 用户不可读；后端故障 fail closed |
| Storage 迁移测试 | 空库、既有基线库、失败迁移 | Schema 与 Entity 对齐；失败不产生半可用状态 |
| 并发测试 | Ledger / 记忆版本竞争、同 session 串行 | 冲突可见且无静默覆盖 |
| Web 集成测试 | 管理 API、脱敏、确认和撤销 | 无权限不返回正文；状态变更有审计 |
| 端到端 Demo | 长任务恢复、隔离与撤销、实时事实优先 | 与需求文档三组 Demo 一一对应 |

必须额外补一条回归：`AgentService.recordTrigger` 之后不得把成功回复写成 APPROVED 或可检索 ARCHIVAL；所有长期读取都应从 `MemoryRetriever` 进入 Context Plan。

## 13. 可观测性与评测基线

P0 先采集真实运行基线，不承诺未经验证的收益或百分比。最小指标包括：

- 按场景的候选数、硬过滤拒绝码、槽位命中、估算 Token、超预算次数、压缩 / 淘汰原因、ContextAssembler 时延；
- 记忆候选量、自动发布率、按需确认量、拒绝率、撤销率、规则失败率；
- 检索命中、未命中、Scope / 场景 / representation 拒绝、过期拒绝、后端失败降级；
- `recall@K`、false injection、scope leakage、freshness / contradiction、write precision；
- 使用上下文前后的任务成功率变化、额外 Token、时延和存储成本；
- 有来源 run / 人工确认 / 规则证据的注入项覆盖率，以及删除后的不可检索正确性。

写入质量与检索质量必须在真实 OryxOS Tool 链和失败样本上评估；“查订单 123”类玩具样本不能作为上线结论。

## 14. P0 实施顺序

不按拍脑袋工期排期，按可验证依赖拆分：

| 阶段 | 交付 | 依赖 | 完成口径 |
|---|---|---|---|
| P0-M1：契约与迁移地基 | ContextScope、Run、MemoryRecord、空库基线、版本化 DDL、SQLite 升级器、Repository 约束 | 无 | 空库 / 基线库升级与隔离测试通过；未知库不得被自动标基线 |
| P0-M2：上下文控制面 | ContextScenarioResolver、Candidate Collector / Filter / Selector、Plan / Manifest、预算、结构化 PromptBuilder | M1 | 每次模型调用可解释场景、候选、槽位、预算、投影和淘汰理由 |
| P0-M3：工作状态与记忆生命周期 | Task Ledger、按 turn group 压缩、SessionCompactionRecord、representation、Candidate、规则、撤销 / 替代 | M1、M2 | 长任务恢复、摘要可追溯、原文 / 摘要投影正确、撤销不可读、低风险规则和确认路径通过 |
| P0-M4：Trace、管理接口与基线 | Run 关联、管理 / 调试 API、指标和三组 Demo | M1-M3 | 可按 runId 回放上下文、Tool 与候选来源，需求验收完成 |

每个阶段完成前都必须通过新增测试和已有模块回归；M1 前不迁移历史记忆，M2 前不替换 PromptBuilder，M3 前不启用自动发布规则。

## 15. P1 与 P2 演进边界

### P1：提炼与检索质量

P1 的进入条件是 P0 已有真实任务基线、Scope 泄漏为零容忍、撤销链路可验证、Token 与成本可观测。届时才考虑：异步候选提炼 Worker、语义 / 向量检索、reranker、自托管 Mem0、规则抽样复核和写入质量评测。

P1 不得改变 P0 的原则：控制面先于内容后端、候选默认不可读、权限与时效先于相似度。

### P2：治理与领域规模化

P2 的进入条件是 P1 在真实任务上证明收益，且统一身份、权限、保留策略和部署边界已明确。届时再建设多租户 / RBAC、PostgreSQL 控制面迁移、跨区域数据策略、时态关系图、受控学习闭环和面向领域负责人的发布流。

图数据库只用于确有时间关系推理需求的场景；它不能替代实时业务系统，也不能把全量文档或对话自动图化。

## 16. 最终结论

这套方案的关键不是增加“更聪明的记忆”，而是把 OryxOS 已有的 `AgentService`、`PromptBuilder`、`ToolExecutor`、审计表和可插拔 Memory Store 收口为一条受控链路：

```text
ContextScope
  -> 场景分类 / 候选硬过滤 / 槽位选择 / Budget
  -> 结构化 Prompt / Tool 按需加载
  -> Execution Run / Trace
  -> Candidate + representation + 确定性风险校验
  -> 自动发布或按需确认
  -> 版本化检索、撤销和评测
```

P0 先证明“记忆属于谁、从哪里来、是否仍有效、为何被注入、撤销后是否真的消失”。在这些事实可验证之前，向量库、Mem0、时态图和托管服务都只能是可选实现，不应成为 OryxOS 的正确性来源。

> **一页看懂**：谁产出什么、字段怎么定、哪些不能改、现在实现到哪一步。
> 配套数据只有一份：[`modules/orchestrator/json/contract_package_v1.1.json`](https://github.com/Magolour/ideaflow-workflow/blob/main/modules/orchestrator/json/contract_package_v1.1.json)（以 main 分支为准）。本页是导读和共识，字段细节以该 JSON 为准。

## 30 秒版

- 全系统只围绕**五份数据**转：任务清单草稿、任务清单生效快照、依赖图、事件流、测试报告。
- **状态机是唯一真相**：任务状态只能由编排器改，前端和执行层只发事件。
- **契约包是单一数据源**：五个键的字段名、枚举值不许各自另写一份；要改就升 schema 版本，群里先同步。
- **版本三级绑定**：清单 `list_version` → 依赖图 `graph_id`（用 `nodes_ref` 引用清单）→ 实例 `instance_id`；变更产生新版本，旧版本保留可查。

## 目录

1. [五个数据文件](#1-五个数据文件)
2. [任务清单字段](#2-任务清单字段)
3. [依赖边](#3-依赖边)
4. [事件流](#4-事件流)
5. [状态机](#5-状态机)
6. [谁读哪一节](#6-谁读哪一节)
7. [当前实现与契约的差距](#7-当前实现与契约的差距)
8. [改契约的流程](#8-改契约的流程)
9. [常见坑](#9-常见坑)

---

## 1. 五个数据文件

契约包顶层五个键，结构与单独文件完全一致，可以随时拆开用。

| 键 | 是什么 | 谁产出 | 谁消费 | 说明 |
| --- | --- | --- | --- | --- |
| `task_list_draft_v1.0` | 分解器原始输出（草稿） | 任务分解 | 审核、建图 | `review_status=draft`，`list_version=v1.0` |
| `task_list_approved_v1.2` | 审核后的生效快照 | 任务分解（审核） | 建图、编排器 | 与 v1.0 的差异只有两处，见下 |
| `task_graph_v1.0` | 最终依赖图 | 建图排序 | 编排器、工作台 | `edges` 是最终边，另带 `layers`、`execution_order` |
| `event_stream_example` | 事件流样例 | 编排器 | 执行适配、工作台、测试 | 每条事件固定 7 个字段 |
| `test_report_example` | 测试报告模板 | 测试负责人 | 验收、答辩 | 绑定四级版本和 `ai_mode`，便于复现 |

**v1.0 → v1.2 的两处真实差异**（契约包里已给出示例，别自己另造）：

- **T10 改拆**：验收条件 1 条拆成 3 条，工期 2.0 → 4.0，`review_reason` 记录"粒度过粗"。
- **T3 合并决策留痕**：只在 `review_reason` 说明去重理由，验收条件维持原样——避免把 T4 的交付物写进 T3 的验收条件，导致 T3 永远过不了。

> **容易混的一点**：`dependency_candidates` 只是候选边。示例里还留着一条已被删除的 `T2→T7` 资源共享边（噪声），所以**建图只认 `task_graph.edges`**，不要直接拿候选边建图。

## 2. 任务清单字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `task_id` | string | 全局唯一、递增，格式 T1、T2… |
| `name` | string | 任务名 |
| `description` | string | 任务说明 |
| `deliverable` | string | 单一交付物，回答"做完交什么" |
| `acceptance_items` | string[] | 1～3 条，可判定 |
| `suggested_role` | enum | `ai` / `human` / `ai+human` |
| `priority` | enum | `high` / `medium` / `low` |
| `estimate_days` | number | 2～5 人天 |
| `status` | string | **只读初始值**，一律 `pending` |
| `source` | enum | `ai` / `human` |
| `spec_refs` | string[] | 回指规格功能条目，如 F-01 |
| `attempts` | number | **只读初始值**，一律 0 |
| `split_from` | string/null | 改拆来源任务 |
| `review_reason` | string/null | 审核留痕理由 |

**边界规则**：

- 清单里的 `status`、`attempts` 是下发时的初始值，不随运行更新；实时状态以实例快照和事件流为准。
- 审核操作支持五种：整体通过、整体退回、单条改拆、相邻合并、补漏新增。局部修改不重跑分解器。
- 五条分解规则：粒度 2～5 人天、单一交付物、自带验收条件、可指派、相互独立。

## 3. 依赖边

| 类型 | 含义 | 是否阻塞 |
| --- | --- | --- |
| `force` | 强制前置 | 阻塞 |
| `data` | 数据依赖，后者消费前者产物 | 阻塞 |
| `resource` | 资源共享，只提示 | **设计为不阻塞** |

- 只允许这三类，不许发明第四类。
- 禁止自依赖、禁止环；循环依赖是硬错误，定位到具体任务对后转人工，不自动拆环。
- 拓扑排序必须确定性：同一输入同一输出，同层按 Task ID 字典序。
- 候选边转正要发 `dependency_confirmed` 事件留痕，之后以该事件为准。

> **当前实现提醒**：原型的 `_deps_done` 没有区分边类型，`resource` 边实际仍参与阻塞，和"只提示不阻塞"不一致，已在 `docs/KNOWN_ISSUES.md` 记录。

## 4. 事件流

每条事件固定 7 个字段：

| 字段 | 示例 | 说明 |
| --- | --- | --- |
| `seq` | 12 | 全局单调递增 |
| `ts` | `2026-11-20T10:03:58` | 本地时间 |
| `actor` | `system` / `ai` / `human:代号` | 谁做的 |
| `object_type` | `task_list` | 作用对象类型 |
| `object_id` | `SPEC-2026-001` | 作用对象编号 |
| `action` | `dependency_confirmed` | 动作，只许从下表取 |
| `detail` | `人工确认依赖候选…` | 人话说明，带进度或理由 |

`object_type` 只有六种：`instance / spec / task_list / task / graph / change_request`。

**动作总表**（新增取值先群里同步，再写进契约）：

| 对象 | 动作 |
| --- | --- |
| 实例 | `created`、`human_gate_entered`、`human_gate_exited` |
| 规格 | `validate_passed`、`baseline_frozen`、`baseline_refrozen` |
| 清单 | `decompose_done`、`review_modified`、`review_approved`、`dependency_confirmed` |
| 图 | `graph_built`、`replan_done` |
| 任务 | `task_dispatched`、`task_failed`、`task_retried`、`task_done` |
| 变更 | `change_submitted`、`change_confirmed` |

**两类变更链，别走错**：

- 规格级变更（需求文本变了）：`change_submitted → change_confirmed → baseline_refrozen → replan_done`
- 任务级纠偏（改拆、跳过等）：`change_submitted → change_confirmed → replan_done`，**没有** `baseline_refrozen`

**人工等待结构** `waiting_on`，无等待时为 `null`：

```json
{"gate_type": "baseline_confirm", "waiting_for": "human",
 "object_id": "SPEC-2026-001", "since": "2026-11-20T10:00:03"}
```

> 人工节点进出成对出现：`human_gate_entered` →（人工操作事件）→ `human_gate_exited`。
> `POST /api/events` 返回的 **202 只表示入队**，业务是否生效要接着查状态和 `last_error`。

## 5. 状态机

**任务状态**（7 个）：

| 状态 | 含义 | 终态 |
| --- | --- | --- |
| `pending` | 依赖未满足，等待派发 | 否 |
| `ready` | 依赖已满足，等待派发 | 否 |
| `running` | 执行中，只接受该状态的回报 | 否 |
| `done` | 完成 | 是 |
| `skipped` | 主动跳过，视为依赖满足 | 是 |
| `failed` | 重试额度用尽 | 否 |
| `blocked` | 被驳回或上游阻塞 | 否 |

**实例状态**（5 个）：`created / running / waiting_human / completed / aborted`。

- 就绪判据：所有入边的上游任务都处于终态。
- 人工门是实例级状态，任务本身仍为 `pending`；同一时刻最多一个等待中的人工门。
- 失败重试有上限，额度用尽转人工，不许静默吞错。
- 变更只动受影响子图，已完成任务保持原状；每次变更清单与图各升一版。

> **与当前原型的差异**：原型没有 `ready` 状态，也没有 `aborted`（用实例 `blocked` 代替）；详见下一节。

## 6. 谁读哪一节

| 你负责 | 重点读 | 你要交付 |
| --- | --- | --- |
| 规格接入 | 任务清单草稿（理解输入侧） | `validate_spec` + `freeze_baseline` |
| 任务分解 | 任务清单两个键 | 分解器 + 审核闭环（`apply_review`） |
| 建图排序 | 清单 + 依赖图键 | `build_graph` + 环检测 + 拓扑排序 |
| 编排器 | 依赖图 + 事件流键 | 调度循环 + 双层状态机 + 持久化 |
| 执行适配 | 事件流键（回报事件） | Mock Worker + AI 统一接口 |
| 工作台 | 依赖图 + 事件流键 | 四面板 + 事件订阅 |
| 集成与演示 | 全部五个键 + 测试报告 | 一键部署 + 演示脚本 + 验收打钩 |

**接口速查**（开工前对一下，细节仍以契约为准）：

| 模块 | 关键接口 / 入口 | 一句话职责 |
| --- | --- | --- |
| 规格接入 | `validate_spec`、`freeze_baseline` | 规则校验 + 冻结基线，基线冻结后不可改 |
| 任务分解 | `decompose`、`apply_review` | 产出清单 + 审核升版（改拆/合并/新增） |
| 建图排序 | `build_graph`、`detect_cycle` | 建 DAG、环检测、确定性拓扑排序 |
| 编排器 | `start`、`dispatch`、`on_human_op` | 调度循环、双层状态机、持久化 |
| 执行适配 | `decompose`、`propose_edges`、`impact_analysis`（`ai_mode` 切 mock/real） | AI 统一入口 + Mock 回报事件 |
| 工作台 | `GET /api/progress?since=N&limit=200` | 只读订阅，前端不改状态 |

> AI 输出一律先过结构校验，重试上限 2 次，超限转人工；`ai_mode=real` 才走真模型。

**第一周最小可用**：规格接入只做规则校验 + 冻结；分解先 Mock 返回 v1.0 的 12 条并硬编码一次 T10 改拆；建图复用模板 `execution_order`；编排器只实现 7 字段事件 + T9"失败一次重试成功" + 一次硬编码规格变更；工作台先做"依赖图 + 事件列表 + 一个全局确认按钮"；集成先跑通 Docker Compose 三服务。

## 7. 当前实现与契约的差距

仓库现在导入的是**编排器原型**，其余模块是协作占位。契约已收编，但代码尚未全部实现。以下差异都已记录在 `docs/KNOWN_ISSUES.md`，属于"知道但暂时不做"，不影响按新结构继续开发。

| 项 | 契约/说明 | 仓库现状 | 影响 |
| --- | --- | --- | --- |
| 模块集成 | 需求、分解、建图、编排、执行、工作台分层 | 只有 `modules/orchestrator` 可跑，其余 README 占位 | 上下游还没接起来 |
| 状态枚举 | 任务有 `ready`；实例有 `aborted` | 无 `ready`；实例用 `blocked` | 前端按契约画状态会多一种空状态 |
| 审核事件 | `decompose_done`、`review_*`、`baseline_frozen` | 未发这些事件 | 审核闭环目前只在契约和文档里 |
| 候选边 | 建图消费 `task_graph.edges` | 只接受任务清单，边由模型现算，不读图模板 | 契约包里的图不能直接灌入原型 |
| 额外事件 | 动作总表没有 | 原型另发 `requirement_parsed`、`task_blocked`、`change_applied`、`task_reopened` | 对接方需容忍或先统一 |
| 持久化 | SQLite，重启恢复暂停点 | JSON/JSONL 文件，重启不恢复 | 演示要避免中途重启 |
| `resource` 边 | 只提示不阻塞 | 实际参与阻塞 | 依赖图语义与调度不一致 |
| 字段保留 | 清单 14 个字段 | `normalize_tasks` 只保留 6 个（编号、名称、交付物、验收项、角色、优先级） | 描述、估时、`spec_refs` 在入口被丢弃 |
| 跳过提示 | 跳过即视为依赖满足 | 前端提示"会阻塞下游"，与后端相反 | 演示话术要统一 |
| 执行器 | 接真实开发执行器 | `running` 只是派发状态，靠 AI 回报或人工放行 | 不能自动跑完任务 |

## 8. 改契约的流程

1. **先讨论**：在群里说明要加/改哪个字段、为什么，上下游都确认。
2. **升版本**：新增 schema 版本（v1.1 → v1.2），不改旧文件里的既有字段含义。
3. **同 PR 更新三样**：契约 JSON、本 Wiki 页的字段表、示例（事件流或测试报告）。
4. **留痕**：审核、变更类操作写事件；契约变更在 PR 描述里引用 Issue。
5. **向下兼容**：新增字段可空；删除或改语义必须上下游同时改。

## 9. 常见坑

- **把任务清单当运行态**：清单里的 `status` 永远是 `pending`，实时状态看 `/api/progress` 和事件流。
- **直接拿 `dependency_candidates` 建图**：里面可能含已删除的噪声边，最终边只认 `task_graph.edges`。
- **把 `waiting_human` 当任务状态**：它是实例状态，任务本身仍是 `pending`。
- **以为 `graph_id` 和 `list_version` 同号**：两者独立递增，图上通过 `nodes_ref` 绑定清单版本。
- **以为 202 就是成功**：它只表示入队，失败原因在 `last_error` 或后续事件里。
- **混用两套编号**：`linked_impl_tasks` 填实施任务（T1.1 这种），`linked_acceptance_ids` 填验收口径（A1～A8）。
- **测试报告只写结论**：`summary` 的数字必须和明细一致；`blocked` 用例必须写 `blocked_reason`。

---

## 附：文件位置

| 内容 | 位置 |
| --- | --- |
| 契约包（唯一数据源） | `modules/orchestrator/json/contract_package_v1.1.json` |
| 编排器接口与启动方式 | `modules/orchestrator/README.md` |
| 模块边界草案 | `contracts/README.md` |
| 已知限制 | `docs/KNOWN_ISSUES.md` |

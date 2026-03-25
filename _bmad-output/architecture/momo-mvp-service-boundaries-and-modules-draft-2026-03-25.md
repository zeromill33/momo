# Momo MVP Service Boundaries And Module Breakdown Draft

**Date:** 2026-03-25
**Author:** zack
**Status:** Draft
**Use Case:** MVP 服务边界与模块划分草案
**Related Documents:**
- `_bmad-output/experience/momo-mvp-content-data-model-draft-2026-03-25.md`
- `_bmad-output/experience/momo-content-generation-pipeline-draft-2026-03-25.md`
- `_bmad-output/experience/momo-content-generation-prompt-contract-draft-2026-03-25.md`
- `_bmad-output/experience/momo-content-quality-validation-rules-draft-2026-03-25.md`

---

## Purpose

这份文档定义 Momo 在 MVP 阶段的服务边界和模块拆分。

目标不是直接做成微服务蓝图，而是先回答：

1. 哪些能力必须独立成模块
2. 哪些职责绝对不能混在一起
3. 数据读写应该沿什么方向流动
4. 哪些地方适合同步调用，哪些地方适合异步任务

## Design Principle

默认推荐走 **模块化单体 + 清晰边界 + 异步内容流水线**。

原因：
- MVP 阶段过早拆微服务只会增加复杂度
- 但如果边界不先画清楚，后面会很快变成一个巨大的“AI 陪伴服务”
- 对 Momo 来说，内容生成、关系状态、触达决策必须逻辑分离

## Strong Recommendation

MVP 阶段先做成一个代码仓内的多个清晰模块，运行时可以是单服务 + worker，而不是一开始就拆多个独立部署单元。

---

## System Goals

MVP 的系统必须稳定支持：

- 用户打开应用看到 Momo 当前状态和最近内容
- 系统按规则生成新的 `life_trace`
- 内容在通过 validator 后进入可见状态
- 系统按低打扰策略决定是否发送 push
- 用户行为能回写关系状态和轻记忆

## System Non-Goals

MVP 不需要优先支持：

- 多角色自治世界
- 实时对话引擎
- 复杂社交图谱
- 多租户内容工作室

---

## Recommended Top-Level Modules

默认建议拆成 7 个模块：

1. `user-app-api`
2. `momo-state-service`
3. `content-orchestrator`
4. `content-generator`
5. `content-validator`
6. `delivery-service`
7. `analytics-and-observability`

如果要再加一个基础层，可以补：

8. `shared-content-store`

但在 MVP 阶段，这个通常是数据层，不一定需要单独作为业务服务存在。

---

## Module 1: user-app-api

## Purpose

作为前端应用的主入口，负责读取用户视图需要的数据，并接收用户动作。

## Responsibilities

- 返回首页所需的 Momo 当前视图
- 返回内容 feed
- 接收用户打开、查看、留一句话等行为
- 提供最小化用户态查询接口

## Must Not Own

- 不能直接生成内容
- 不能直接决定 push
- 不能直接修改 bond stage

## Typical APIs

- `GET /momo/home`
- `GET /momo/feed`
- `POST /momo/actions/open`
- `POST /momo/actions/leave-message`
- `POST /momo/actions/seen-trace`

## Notes

- 这个模块是同步读写入口
- 但它应只做编排，不应承载核心内容逻辑

---

## Module 2: momo-state-service

## Purpose

维护 Momo 的稳定状态、用户关系状态和轻记忆读写。

## Responsibilities

- 读写 `momo_profile`
- 读写 `user_bond_state`
- 读写 `memory_item`
- 提供生成前的最小状态读取接口
- 提供用户行为后的状态回写接口

## Must Not Own

- 不直接调用 LLM
- 不直接决定是否触达
- 不直接负责 validator

## Typical Interfaces

- `load_generation_state(user_id, momo_id)`
- `record_user_open(user_id, momo_id, opened_at)`
- `record_user_message(user_id, momo_id, message)`
- `apply_post_delivery_writeback(...)`

## Notes

- 这是“状态真实来源”
- 其他模块不应各自维护一份关系状态副本并随意改写

---

## Module 3: content-orchestrator

## Purpose

编排完整内容流水线，是“什么时候生成、怎么串模块”的总控层。

## Responsibilities

- 接收 trigger
- 运行 eligibility check
- 组装 generation context
- 调用 planner / generator / validator
- 决定后续进入 delivery 还是 drop

## Must Not Own

- 不长期保存状态真相
- 不直接服务前端页面查询

## Inputs

- trigger events
- state snapshot
- recent traces

## Outputs

- new `life_trace`
- validator result
- delivery request
- writeback request

## Notes

- 这是最适合放在 worker / job handler 的模块
- 不是一个 HTTP controller

---

## Module 4: content-generator

## Purpose

按 prompt contract 将规划好的 trace 写成结构化内容草稿。

## Responsibilities

- 接收 `planned_trace + context + guardrails`
- 调用 LLM
- 返回 strict JSON `trace_draft`

## Must Not Own

- 不决定是否 push
- 不直接写数据库主对象
- 不自己升级关系阶段
- 不自己创造新业务字段

## Notes

- 它应该尽量薄，核心是“生成”
- 业务规则不要塞进这个模块太多，否则后续很难调

---

## Module 5: content-validator

## Purpose

作为独立否决层，对生成结果做结构、风格、关系、连续性、触达适配校验。

## Responsibilities

- 跑 schema / format / style / bond / continuity / delivery 校验
- 产出 `pass / downgrade / block`
- 给出 rule-based failure reasons

## Must Not Own

- 不负责重写大段内容
- 不直接发送通知
- 不直接修改用户关系状态

## Notes

- validator 必须和 generator 解耦
- 否则后面会变成“模型自己给自己打分”的不可靠结构

---

## Module 6: delivery-service

## Purpose

负责将通过校验的内容以适当方式交付给用户。

## Responsibilities

- 创建 `delivery_event`
- 决定 `push / home_feed / return_session_only`
- 选取通知文案模板
- 做频控和发送

## Must Not Own

- 不负责生成 `life_trace`
- 不负责升级关系状态
- 不负责解释内容是否合格

## Notes

- 内容是否值得可见，由前面模块决定
- delivery 只负责“怎么送”和“何时送”

---

## Module 7: analytics-and-observability

## Purpose

为 MVP 提供最基本的可观察性和调优依据。

## Responsibilities

- 记录 trigger 数量
- 记录生成成功率
- 记录 validator 拦截原因
- 记录 push 发送和打开数据
- 记录不同 `trace_type` 的查看表现

## Must Not Own

- 不成为业务流程依赖
- 不阻塞主链路

## Notes

- 默认异步写入
- 先保证结构化事件可查，不要一开始上重 BI

---

## Recommended Supporting Internal Components

在上述模块内，建议再有几个内部组件：

## A. trigger-handler

位于 `content-orchestrator` 内，负责消费：

- 定时触发
- 环境变化触发
- 用户回流触发

## B. trace-planner

位于 `content-orchestrator` 内，负责：

- 选 `trace_type`
- 选 `relation_level`
- 选 `event_seed`

## C. notification-template-selector

位于 `delivery-service` 内，负责：

- 根据 `delivery_reason + trace_type + bond_stage` 选通知文案

## D. writeback-handler

位于 `momo-state-service` 或 orchestrator 边界，负责：

- 用户查看后回写状态
- 生成完成后回写 memory / state

---

## Recommended Data Ownership

为了避免多个模块争抢写权限，建议先固定对象所有权。

## user-app-api

可读：

- read-only projection of `life_trace`
- read-only projection of `momo_profile`
- read-only projection of `user_bond_state`

可写：

- 用户动作事件，不直接改核心对象

## momo-state-service

拥有：

- `momo_profile`
- `user_bond_state`
- `memory_item`

## content-orchestrator

拥有流程控制权，但不拥有长期主数据

## content-generator

只拥有短生命周期 `trace_draft`

## content-validator

只拥有 validation result

## delivery-service

拥有：

- `delivery_event`

并可更新：

- `life_trace.delivery_status`

---

## Sync vs Async Boundary

## Sync Flows

用户打开 App 时建议同步：

- 读取首页
- 读取 feed
- 写入 `open` 行为事件

原因：
- 用户请求链路需要快
- 不适合现场生成重内容

## Async Flows

以下流程建议异步：

- scheduled content generation
- environment-driven generation
- validator-heavy generation path
- push send
- analytics aggregation

## Mixed Flow

`user_return` 可以采用混合模式：

- 先同步返回已有内容
- 再异步触发“是否该生成一条新内容”

这比“用户一打开就同步等 AI 生成”稳很多。

---

## Recommended End-To-End Runtime Flow

## Flow A: Scheduled Generation

1. scheduler 发出 `scheduled_check`
2. `content-orchestrator` 消费 trigger
3. 向 `momo-state-service` 拉取状态
4. planner 决定是否值得生成
5. 调用 `content-generator`
6. 调用 `content-validator`
7. 若通过，则写入 `life_trace`
8. 交给 `delivery-service`
9. 记录 analytics

## Flow B: User Opens App

1. App 调 `user-app-api`
2. API 返回首页 projection 和现有 feed
3. API 发送 `user_opened` 事件
4. `momo-state-service` 更新最近行为
5. 如符合条件，异步投递 `user_return` trigger 给 orchestrator

## Flow C: User Leaves A Short Message

1. App 调 `POST /leave-message`
2. `user-app-api` 写入用户动作事件
3. `momo-state-service` 保存 message memory
4. 后续由 orchestrator 在合适时间决定是否形成 callback trace

---

## Recommended Storage Views

虽然当前不是数据库设计文档，但建议至少准备 3 类投影视图：

## 1. generation view

给 orchestrator / generator 用：

- state + memory + recent traces

## 2. app home view

给前端首页用：

- 当前状态
- 最近一条或几条可见 trace

## 3. delivery view

给 delivery-service 用：

- 可送达 trace
- 用户最近触达记录

原因：
- 不同模块读同一个大对象会越来越乱
- projection 可以显著降低耦合

---

## Boundaries That Must Stay Hard

下面这些边界必须硬，不要为了“方便”打穿。

## Boundary 1

`content-generator` 不能直写数据库

## Boundary 2

`user-app-api` 不能直接组 prompt 调 LLM

## Boundary 3

`delivery-service` 不能跳过 validator 直接发内容

## Boundary 4

`momo-state-service` 不能在没有规则输入时自行升级 bond stage

## Boundary 5

analytics 不能反向驱动主链路同步决策

---

## Failure Isolation

模块拆分的一个关键价值，是让失败不要相互污染。

## If generator fails

- 本次生成 drop
- 不影响首页读取
- 不影响已有内容展示

## If validator fails

- 阻止可见化
- 记录失败原因
- 不影响用户基础访问

## If push send fails

- 内容仍可保留在 home feed
- 不应回滚 `life_trace`

## If analytics fails

- 不阻塞主链路

---

## Suggested Implementation Shape For MVP

默认推荐：

- `api server`
  - 承载 `user-app-api`
  - 部分轻读写入口

- `background worker`
  - 承载 `content-orchestrator`
  - 调用 generator / validator / delivery

- `shared database`
  - 保存状态、trace、memory、delivery_event

- `optional queue`
  - 承载 trigger 和异步任务

这比“每个模块一个服务”更适合当前阶段。

---

## Suggested Module Dependency Direction

推荐依赖方向如下：

```text
user-app-api -> momo-state-service
user-app-api -> read models

content-orchestrator -> momo-state-service
content-orchestrator -> content-generator
content-orchestrator -> content-validator
content-orchestrator -> delivery-service

delivery-service -> momo-state-service (read only where needed)

all modules -> analytics-and-observability (async emit)
```

## Recommended Constraint

不要出现：

```text
content-generator -> delivery-service
delivery-service -> content-generator
user-app-api -> content-generator
```

这些都会把边界打穿。

---

## Phased Rollout Recommendation

## Phase A

先做最小闭环：

- `user-app-api`
- `momo-state-service`
- `content-orchestrator`
- `content-generator`
- `content-validator`

delivery 可先只做站内 feed，不急着 push。

## Phase B

加入：

- `delivery-service`
- 基础 push
- analytics 事件

## Phase C

再考虑：

- 更细的 generation planning
- 更强的 memory 管理
- 更复杂的节奏策略

---

## Open Questions

- `trace-planner` 最初是规则引擎还是半规则半模型？
- `bond_stage` 的升级条件由谁最终判定，state service 还是 orchestrator？
- feed projection 是实时拼装还是预写缓存？
- push 发送是否需要单独的频控存储？

---

## Recommended Next Step

基于这份模块划分草案，最合适继续落地的是：

1. `MVP API 草案`
或者
2. `首周低保真页面线框`

默认推荐先做 `MVP API 草案`，因为现在模块边界已经定了，下一步最自然的是把前端与后端、worker 与状态服务之间的接口面进一步明确。

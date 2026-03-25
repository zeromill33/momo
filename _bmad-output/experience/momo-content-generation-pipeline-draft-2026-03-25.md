# Momo Content Generation Pipeline Draft

**Date:** 2026-03-25
**Author:** zack
**Status:** Draft
**Use Case:** 内容生成流水线草案
**Related Documents:**
- `_bmad-output/experience/momo-mvp-content-data-model-draft-2026-03-25.md`
- `_bmad-output/experience/momo-content-generation-rules-draft-2026-03-25.md`
- `_bmad-output/experience/momo-notification-copy-batch-1-2026-03-25.md`

---

## Purpose

这份文档定义 Momo 在 MVP 阶段的最小内容生成流水线。

目标不是描述底层代码实现，而是把下面这件事讲清楚：

当 Momo 要“带回一点生活痕迹”给用户看时，系统具体应该按什么顺序工作，在哪些点做判断，失败时怎么回退，成功后写回什么。

## Core Principle

默认推荐走：

**先决定“该不该出现” -> 再决定“带什么回来” -> 再决定“怎么送达”**

而不是一上来先生成一段文本，再想怎么塞给用户。

原因：
- 这样更容易控制低打扰
- 更容易保持连续性
- 更容易避免“为了推送而推送”

---

## MVP Pipeline Overview

推荐把流水线拆成 8 个阶段：

1. Trigger Intake
2. Eligibility Check
3. Context Assembly
4. Trace Planning
5. Content Generation
6. Quality Guard
7. Delivery Decision
8. Post-Delivery Writeback

---

## Stage 1: Trigger Intake

## Goal

接收一个“可能值得生成内容”的触发信号。

## Supported Trigger Types

MVP 默认只接 5 类：

- `first_open`
- `scheduled_check`
- `user_return`
- `environment_shift`
- `reentry_after_absence`

## Example Trigger Object

```json
{
  "trigger_id": "trg_001",
  "trigger_type": "scheduled_check",
  "user_id": "user_123",
  "momo_id": "momo_main",
  "triggered_at": "2026-03-25T18:40:00+08:00",
  "source": {
    "time_bucket": "dusk",
    "weather": "windy",
    "days_since_last_open": 1
  }
}
```

## Rules

- Trigger 只说明“可以考虑生成”
- Trigger 不等于必须产出内容
- 一个 trigger 只能尝试生成一个主 `life_trace`

---

## Stage 2: Eligibility Check

## Goal

先判断这次触发是否值得生成内容，以及是否值得对用户可见。

## Inputs

- `momo_profile`
- `user_bond_state`
- 最近的 `delivery_event`
- 最近的 `life_trace`

## Checks

### 1. Frequency Check

- 当天是否已经有太多内容
- 最近一次 push 距现在是否太近
- 是否连续发过 `soft_presence`

### 2. Novelty Check

- 距上一条内容是否太近
- 当前 trigger 是否真的带来新的变化点

### 3. Relationship Check

- 当前关系阶段是否允许更高温度内容
- 用户是否需要 gentle reentry

### 4. User-State Check

- 用户很久没来时，是否应该降低触达强度
- 用户刚看过内容时，是否应只在站内展示

## Decision Output

```json
{
  "eligible": true,
  "visibility_mode": "generate_and_maybe_deliver",
  "guard_notes": [
    "no_recent_push",
    "light_callback_allowed"
  ]
}
```

## Rejection Modes

- `skip_no_novelty`
- `skip_too_frequent`
- `skip_relationship_too_hot`
- `skip_user_recently_opened`

## Notes

- 被拒绝不一定是坏事
- 对 Momo 来说，“不出现”也是体验的一部分

---

## Stage 3: Context Assembly

## Goal

把本次生成真正需要的上下文收拢到一个最小快照里。

## Inputs To Read

- `momo_profile`
- `user_bond_state`
- 活跃 `memory_item`
- 最近 3-7 天的关键 `life_trace`
- 外部环境信号

## Assembly Output

生成一个 `generation_context_snapshot`，至少包含：

- 当前时间桶
- 当前环境特征
- 当前关系阶段
- 可用的 2-3 条活跃记忆
- 可用的 1-2 个 motif
- 当前状态

## Rule

MVP 阶段每次生成最多只选：

- 1 个主事件种子
- 2 个记忆引用
- 2 个 motif

原因：
- 防止一条内容塞太多东西
- 保证生成结果轻而稳定

---

## Stage 4: Trace Planning

## Goal

先规划“这条内容是什么”，再去生成最终文本。

## Planned Outputs

- `trace_type`
- `relation_level`
- `event_seed`
- `target_motifs`
- `callback_target`

## Planning Rules

### Rule 1: Match Stage To Bond

- `presence` 阶段优先 `postcard` / `status_note`
- `familiarity` 阶段允许 `diary_fragment`
- `light_bond` 阶段允许轻 callback

### Rule 2: One New Thing Per Trace

每条内容只引入一个新的变化点：

- 新场景
- 新感觉
- 新回扣

三者不要同时出现

### Rule 3: Callback Sparingly

- 每 2-3 条 `life_trace` 才出现一次明确 callback
- 用户长时间未打开时，callback 也必须低温

## Example Planned Trace

```json
{
  "trace_type": "diary_fragment",
  "relation_level": "callback_to_user",
  "event_seed": "recalled_message",
  "target_motifs": ["evening_walk"],
  "callback_target": "mem_user_msg_1"
}
```

---

## Stage 5: Content Generation

## Goal

根据规划结果，生成一个 `life_trace` 草稿。

## Input Package

- planned trace
- selected context snapshot
- tone guardrails
- content type constraints

## Output

一个 `life_trace`，状态先记为 `draft`。

## Generation Rules

### For postcard

- 1-2 句主内容
- 场景优先
- 轻尾注可选

### For diary_fragment

- 1 个短标题
- 1-3 句碎片文本
- 允许轻感受，不允许长解释

### For status_note

- 只写一句
- 必须短
- 不能像消息催促

## Recommended Output Shape

```json
{
  "trace_id": "trace_new",
  "trace_type": "postcard",
  "relation_level": "self_only",
  "content": {
    "title": "它刚带回来",
    "body_lines": [
      "今天路过一个很亮的地方。",
      "站了一会儿，没进去。"
    ],
    "footer": "它有时候只带回一点点东西。"
  },
  "delivery_status": "draft"
}
```

---

## Stage 6: Quality Guard

## Goal

在任何内容变成可见之前，先做规则校验。

## Checks

### Style Guard

- 是否太像运营 push
- 是否太像客服或聊天回复
- 是否太像宠物拟幼态
- 是否太像恋爱陪伴

### Continuity Guard

- 是否和最近内容完全断裂
- 是否 motif 重复过于机械
- 是否 callback 过热或过早

### Density Guard

- 是否过长
- 是否解释太满
- 是否引入过多新信息

### Safety / Boundary Guard

- 是否出现依赖暗示
- 是否出现 guilt-driven retention
- 是否出现心理治疗式话术

## Quality Outcomes

### Pass

- `delivery_status` -> `ready`

### Soft Fail

- 自动降级
- 例如从 `diary_fragment` 改为 `status_note`

### Hard Fail

- 放弃本次内容
- 记录失败原因，不触达

## Example Quality Result

```json
{
  "pass": true,
  "quality_flags": {
    "has_visual_scene": true,
    "is_too_explanatory": false,
    "is_too_attached": false,
    "passes_style_guard": true
  }
}
```

---

## Stage 7: Delivery Decision

## Goal

决定这条已经合格的 `life_trace` 要不要送达，以及通过什么渠道送达。

## Inputs

- `life_trace`
- `user_bond_state`
- 最近 `delivery_event`
- 本次 trigger 类型

## Delivery Modes

- `return_session_only`
- `home_feed_only`
- `push_and_home_feed`
- `push_only`  不推荐作为默认

## Decision Rules

### Rule 1: Content First

只有当 `life_trace` 本身足够成立时，才考虑 push。

### Rule 2: Use Push For Meaningful Moments

push 更适合：

- 新的 life trace
- 清晰的 callback
- 具体的环境事件

不适合：

- 空 presence
- 没承接内容的提醒

### Rule 3: Reentry Needs Lower Temperature

用户几天没回来时：

- 可以发
- 但要低温
- 且点开后必须有承接内容

## Delivery Output

创建 `delivery_event`：

```json
{
  "delivery_event_id": "de_001",
  "trace_id": "trace_new",
  "channel": "push",
  "delivery_reason": "callback",
  "notification_copy_id": "notif_template_04",
  "sent_at": "datetime"
}
```

---

## Stage 8: Post-Delivery Writeback

## Goal

在送达和用户响应后，把真正影响连续性的状态写回去。

## Immediate Writeback

生成成功后立刻写回：

- `life_trace`
- `generation_context_snapshot`
- `delivery_event`
- `momo_profile.current_state.last_active_at`

## Delayed Writeback

用户打开或忽略后再写回：

- `life_trace.seen_at`
- `delivery_event.opened_at`
- `user_bond_state.recent_behavior`
- `memory_item.last_used_at`

## Relationship Writeback Rules

- 不因单次打开立刻升级关系阶段
- 只在连续多次轻互动后，才可能从 `presence` -> `familiarity`
- callback 被打开可增加相关 `memory_item.strength`

---

## End-To-End Example

## Scenario

- 用户 2 天没打开
- 今天傍晚
- 有风
- 用户曾留过一句话

## Pipeline Walkthrough

1. `scheduled_check` 触发
2. eligibility check 通过
3. 组装上下文：
   - `bond_stage = familiarity`
   - `motif = evening_walk, wind`
   - `memory = user_left_short_message`
4. planner 选择：
   - `trace_type = diary_fragment`
   - `relation_level = callback_to_user`
5. generator 产出：
   - “你前两天留在这里的那句，
      我带出去了一会儿。”
6. quality guard 通过
7. delivery 决定：
   - push + home_feed
8. 用户点开后写回最近行为与记忆强度

---

## Pipeline States

推荐给 `life_trace.delivery_status` 至少定义这几个状态：

- `draft`
- `ready`
- `delivered`
- `seen`
- `archived`
- `dropped`

## Recommended Rule

- `dropped` 用于记录被 guard 淘汰的内容
- 不要直接丢失失败样本，后续调规则时很有用

---

## Failure Handling

MVP 阶段要明确失败回退，不然系统会为了“必须产出”而输出烂内容。

## Failure Type 1: No Good Plan

问题：
- 当前没有足够新意

回退：
- 不生成
- 仅更新内部状态

## Failure Type 2: Content Too Hot

问题：
- 关系表达超过当前阶段

回退：
- 降级为 `status_note`
- 或直接取消触达

## Failure Type 3: Content Too Empty

问题：
- 没有场景、没有记忆点，只剩氛围

回退：
- 要么换 `event_seed`
- 要么跳过本次

## Failure Type 4: Delivery Risk Too High

问题：
- 最近触达太多

回退：
- 只放入 `home_feed`
- 不发 push

---

## Observability

MVP 虽然简单，但至少要观测这些指标：

## Generation Metrics

- trigger 数量
- eligible 比例
- 内容生成成功率
- quality guard 拦截率
- 降级生成比例

## Delivery Metrics

- push 发送率
- push 打开率
- home_feed 查看率
- 不同 `trace_type` 的查看率

## Content Quality Metrics

- 被人工标记为“太像文案”的比例
- callback 内容打开率
- 各种 motif 的重复疲劳情况

## Relationship Metrics

- `presence` -> `familiarity` 的转化
- `familiarity` -> `light_bond` 的转化
- reentry 用户的恢复率

---

## Suggested Separation Of Responsibilities

为了避免系统职责混乱，建议先拆成这 4 层：

## 1. Trigger Layer

负责收集触发，不负责写内容

## 2. Planning Layer

负责决定“是否生成什么”

## 3. Generation Layer

负责把计划变成 `life_trace`

## 4. Delivery Layer

负责决定“以什么方式送达”

这样做的好处是：
- 便于替换生成策略
- 便于单独调 push 逻辑
- 便于人工 review 某一层的问题

---

## What Not To Build Yet

MVP 阶段先不要急着加：

- 多步 agent 自主旅行 simulation
- 复杂日程编排器
- 生成前多轮自我反思
- 过度个性化排序
- 复杂 AB 框架

当前最重要的是：
- 少而稳
- 低打扰
- 有连续性

---

## Recommended Next Step

基于这份流水线草案，最合适继续落地的是：

1. `内容生成 prompt contract 草案`
或者
2. `首周低保真页面线框`

默认推荐先做 `内容生成 prompt contract 草案`，因为现在数据对象和流程都已经有了，下一步最应该明确的是：生成层到底收什么输入、必须返回什么输出、哪些字段不能自由发挥。

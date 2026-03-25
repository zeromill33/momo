# Momo MVP Content Data Model Draft

**Date:** 2026-03-25
**Author:** zack
**Status:** Draft
**Use Case:** MVP 内容数据结构草案
**Related Documents:**
- `_bmad-output/experience/momo-content-generation-rules-draft-2026-03-25.md`
- `_bmad-output/experience/momo-week-1-content-card-samples-2026-03-25.md`
- `_bmad-output/experience/momo-day-1-day-3-day-7-script-2026-03-25.md`

---

## Purpose

这份文档定义 Momo 在 MVP 阶段的最小内容数据模型。

目标不是一次性设计完整后端，而是先回答 3 个问题：

1. 系统最少要存哪些对象，才能支撑“独立生命感”和“连续性”
2. 内容生成前后，哪些数据要被读取和写回
3. 前端展示和通知触达，最少依赖哪些结构

## Design Principle

默认推荐走 **事件驱动 + 轻记忆层 + 成品卡片缓存** 的最小模型。

原因：
- 纯 prompt 即时生成，连续性很容易漂
- 全量 world simulation 对 MVP 来说太重
- 先把“生活痕迹”做稳定，比先做复杂自治系统更重要

---

## Scope

这份草案只覆盖 MVP 必需对象：

- Momo 自身状态
- 用户与 Momo 的关系状态
- 内容生成输入
- 内容生成结果
- 通知触发记录
- 轻量记忆

暂不覆盖：

- 支付
- 多角色世界
- 复杂地图和地点系统
- 长对话历史
- 多用户社交关系

---

## Recommended Core Entities

MVP 默认建议只有 6 个核心实体：

1. `momo_profile`
2. `user_bond_state`
3. `life_trace`
4. `memory_item`
5. `delivery_event`
6. `generation_context_snapshot`

如果工程上需要更简化，`generation_context_snapshot` 可以先做成 `life_trace` 的内嵌 JSON。

---

## 1. momo_profile

## Purpose

定义“这是哪一个 Momo”，保存变化很慢的稳定特征和当前总体状态。

## Required Fields

```json
{
  "momo_id": "string",
  "version": 1,
  "display_name": "Momo",
  "baseline_traits": [
    "prefers_quiet_places",
    "more_active_at_dusk",
    "does_not_talk_too_much"
  ],
  "tone_profile": {
    "warmth": "low|medium",
    "verbosity": "low",
    "poeticness": "low|medium",
    "attachment_style": "light_distance"
  },
  "current_state": {
    "presence_mode": "home|out|just_returned|resting",
    "mood_temperature": "calm|curious|tired|softly_attentive",
    "last_active_at": "datetime"
  },
  "active_motifs": [
    "bright_store",
    "evening_walk",
    "wind",
    "quiet_street"
  ],
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

## Notes

- `baseline_traits` 最多先放 3-5 个
- `active_motifs` 建议控制在 4-6 个，避免内容散掉
- `tone_profile` 是全局风格护栏，不应该频繁变

---

## 2. user_bond_state

## Purpose

记录某个用户与 Momo 的关系状态，但要避免把关系建成传统养成数值体系。

## Required Fields

```json
{
  "user_id": "string",
  "momo_id": "string",
  "bond_stage": "presence|familiarity|light_bond",
  "interaction_style": {
    "prefers_postcard": true,
    "prefers_diary": false,
    "prefers_status": true
  },
  "recent_behavior": {
    "last_opened_at": "datetime",
    "last_seen_trace_at": "datetime",
    "days_since_last_open": 0,
    "recent_open_count_7d": 0,
    "recent_reply_count_7d": 0
  },
  "soft_signals": {
    "has_left_message_before": true,
    "first_message_at": "datetime|null",
    "last_message_at": "datetime|null",
    "needs_gentle_reentry": false
  },
  "relationship_memory_refs": [
    "mem_x1",
    "mem_x2"
  ],
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

## Notes

- 默认推荐 `bond_stage` 只做 3 档，不做复杂分数
- `needs_gentle_reentry` 用于用户几天没回来时控制通知和文案温度
- `interaction_style` 先做偏好信号，不要做个性化黑盒评分

---

## 3. life_trace

## Purpose

这是最核心的内容对象。每一张卡片、每一条短动态，本质上都是一条 `life_trace`。

## Required Fields

```json
{
  "trace_id": "string",
  "momo_id": "string",
  "user_id": "string",
  "trace_type": "postcard|diary_fragment|status_note",
  "relation_level": "self_only|lightly_for_user|callback_to_user",
  "event_seed": {
    "event_kind": "walk|return_home|noticed_light|noticed_wind|recalled_message",
    "time_bucket": "morning|afternoon|dusk|night",
    "environment_tags": ["windy", "cool", "quiet"],
    "source_signals": ["time", "weather", "user_message_memory"]
  },
  "content": {
    "title": "string|null",
    "body_lines": [
      "string",
      "string"
    ],
    "footer": "string|null"
  },
  "continuity": {
    "motif_refs": ["bright_store", "evening_walk"],
    "memory_refs": ["mem_101"],
    "callback_to_trace_id": "trace_prev_1|null"
  },
  "delivery_status": "draft|ready|delivered|seen|archived",
  "quality_flags": {
    "has_visual_scene": true,
    "is_too_explanatory": false,
    "is_too_attached": false,
    "passes_style_guard": true
  },
  "generated_at": "datetime",
  "delivered_at": "datetime|null",
  "seen_at": "datetime|null"
}
```

## Notes

- `trace_type` 决定展示样式和长度约束
- `relation_level` 比“亲密度分数”更可控
- `quality_flags` 对 MVP 很重要，能帮助人工 review 和后续规则调优

---

## 4. memory_item

## Purpose

承载轻量记忆，避免把所有连续性都塞进 prompt 文本。

## Recommended Types

- `stable_trait`
- `recurring_motif`
- `recent_experience`
- `user_message_memory`
- `relationship_memory`

## Required Fields

```json
{
  "memory_id": "string",
  "momo_id": "string",
  "user_id": "string|null",
  "memory_type": "stable_trait|recurring_motif|recent_experience|user_message_memory|relationship_memory",
  "summary": "string",
  "tags": ["quiet", "dusk", "user_left_short_message"],
  "strength": 0.0,
  "first_seen_at": "datetime",
  "last_used_at": "datetime|null",
  "expires_at": "datetime|null",
  "source_trace_id": "string|null",
  "is_active": true
}
```

## Notes

- `strength` 不一定是学习分数，也可以只是排序辅助
- `recent_experience` 和 `recurring_motif` 建议有过期机制
- `stable_trait` 通常不过期

---

## 5. delivery_event

## Purpose

记录一次内容如何到达用户，用于通知频控和体验分析。

## Required Fields

```json
{
  "delivery_event_id": "string",
  "trace_id": "string",
  "user_id": "string",
  "channel": "inbox|push|home_feed|return_session",
  "delivery_reason": "new_life_trace|soft_presence|callback|reentry",
  "notification_copy_id": "string|null",
  "sent_at": "datetime|null",
  "opened_at": "datetime|null",
  "dismissed_at": "datetime|null",
  "was_push_sent": true,
  "was_opened": false
}
```

## Notes

- 这个对象把“内容”与“触达方式”拆开，非常重要
- 否则后面很难判断是内容不行，还是通知打扰感太强

---

## 6. generation_context_snapshot

## Purpose

保存某条 `life_trace` 生成时真正用到的上下文，方便复盘和调试。

## Required Fields

```json
{
  "snapshot_id": "string",
  "trace_id": "string",
  "time_context": {
    "time_bucket": "dusk",
    "local_date": "2026-03-25",
    "days_since_last_open": 2
  },
  "environment_context": {
    "weather": "windy",
    "temperature_feel": "cool",
    "holiday": null
  },
  "relationship_context": {
    "bond_stage": "familiarity",
    "last_user_message_summary": "留了一句很短的话",
    "recent_interaction_level": "light"
  },
  "memory_context": {
    "selected_memory_ids": ["mem_1", "mem_2"],
    "selected_motifs": ["wind", "evening_walk"]
  },
  "state_context": {
    "presence_mode": "just_returned",
    "mood_temperature": "calm"
  }
}
```

## Notes

- 这不是前端对象
- 它主要帮助生成调试、人工评审和后续规则修订

---

## Minimal Relationships

推荐关系如下：

```text
momo_profile 1 --- n life_trace
momo_profile 1 --- n memory_item
user_bond_state 1 --- n life_trace
life_trace 1 --- n delivery_event
life_trace 1 --- 1 generation_context_snapshot
memory_item n --- n life_trace  (via continuity.memory_refs)
```

## Recommended Rule

默认以 `life_trace` 为核心对象，其他实体都围绕它服务。

原因：
- 前端展示看 `life_trace`
- 内容质量 review 看 `life_trace`
- 连续性和关系也最终要落到 `life_trace`

---

## MVP Lifecycle

一条内容从生成到被看到，建议遵循下面这个最小流程：

1. 读取 `momo_profile`
2. 读取 `user_bond_state`
3. 选取活跃 `memory_item`
4. 组装 `generation_context_snapshot`
5. 生成一条 `life_trace`
6. 运行质量校验，更新 `quality_flags`
7. 创建 `delivery_event`
8. 用户打开后回写 `seen_at` 和行为数据
9. 根据结果更新 `user_bond_state` 与 `memory_item`

---

## Suggested Enums

为了避免前后端和内容系统各自发明词，建议先固定这些枚举。

## trace_type

- `postcard`
- `diary_fragment`
- `status_note`

## bond_stage

- `presence`
- `familiarity`
- `light_bond`

## presence_mode

- `home`
- `out`
- `just_returned`
- `resting`

## mood_temperature

- `calm`
- `curious`
- `tired`
- `softly_attentive`

## relation_level

- `self_only`
- `lightly_for_user`
- `callback_to_user`

## delivery_reason

- `new_life_trace`
- `soft_presence`
- `callback`
- `reentry`

---

## Example Objects

## Example: Day 1 postcard

```json
{
  "trace_id": "trace_001",
  "momo_id": "momo_main",
  "user_id": "user_123",
  "trace_type": "postcard",
  "relation_level": "self_only",
  "event_seed": {
    "event_kind": "noticed_light",
    "time_bucket": "night",
    "environment_tags": ["bright", "quiet"],
    "source_signals": ["time", "environment"]
  },
  "content": {
    "title": "它刚带回来",
    "body_lines": [
      "今天路过一个很亮的地方。",
      "站了一会儿，没进去。"
    ],
    "footer": "它有时候只带回一点点东西。"
  },
  "continuity": {
    "motif_refs": ["bright_store"],
    "memory_refs": [],
    "callback_to_trace_id": null
  },
  "delivery_status": "ready"
}
```

## Example: Day 3 diary callback

```json
{
  "trace_id": "trace_014",
  "momo_id": "momo_main",
  "user_id": "user_123",
  "trace_type": "diary_fragment",
  "relation_level": "callback_to_user",
  "event_seed": {
    "event_kind": "recalled_message",
    "time_bucket": "dusk",
    "environment_tags": ["quiet"],
    "source_signals": ["memory", "relationship"]
  },
  "content": {
    "title": "今天想起一句话",
    "body_lines": [
      "你前两天留在这里的那句，",
      "我带出去了一会儿。"
    ],
    "footer": null
  },
  "continuity": {
    "motif_refs": ["evening_walk"],
    "memory_refs": ["mem_user_msg_1"],
    "callback_to_trace_id": "trace_004"
  },
  "delivery_status": "delivered"
}
```

---

## Validation Rules

MVP 阶段至少要有这些结构校验：

## life_trace validation

- `trace_type` 必填
- `content.body_lines` 至少 1 行
- `relation_level` 必须与 `bond_stage` 相容
- `status_note` 不应包含超过 1 行长正文
- `postcard` 和 `diary_fragment` 不应同时为空标题和空尾注且正文过长

## memory_item validation

- `stable_trait` 不应绑定 `expires_at`
- `user_message_memory` 必须绑定 `user_id`
- `recent_experience` 超过一定时间建议失活

## delivery validation

- 同一天 push 数量要受限
- `soft_presence` 不能连续发送
- 未打开用户不能被频繁 callback

---

## Recommended Storage Strategy

默认推荐：

- 结构化字段放主存储
- 原始生成输入输出保留 JSON
- 前端只读 `life_trace + delivery_event` 的一小部分投影视图

## Why

- 结构化字段便于做规则和分析
- 原始 JSON 便于 debug
- 前端不需要知道全部生成上下文

---

## What Not To Overdesign Yet

MVP 阶段先不要急着设计：

- 复杂图数据库关系
- 细粒度情绪向量
- 大而全标签系统
- 自动学习用户人格画像
- 多层 planner / scheduler 编排

这些都可以后移，当前最重要的是把 `life_trace` 的质量和连续性做稳。

---

## Recommended Next Step

基于这份草案，最合适继续落地的是：

1. `内容生成流水线草案`
或者
2. `首周低保真页面线框`

默认推荐先做 `内容生成流水线草案`，因为现在对象模型已经有了，下一步最应该定义的是：什么时候读这些对象，什么时候生成，什么时候回写，避免模型存在但流程断裂。

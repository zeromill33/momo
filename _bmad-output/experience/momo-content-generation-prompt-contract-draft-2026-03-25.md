# Momo Content Generation Prompt Contract Draft

**Date:** 2026-03-25
**Author:** zack
**Status:** Draft
**Use Case:** 内容生成 prompt contract 草案
**Related Documents:**
- `_bmad-output/experience/momo-content-generation-pipeline-draft-2026-03-25.md`
- `_bmad-output/experience/momo-mvp-content-data-model-draft-2026-03-25.md`
- `_bmad-output/experience/momo-content-generation-rules-draft-2026-03-25.md`

---

## Purpose

这份文档定义 Momo 在 MVP 阶段，生成层与上游规划层、下游校验层之间的最小协议。

目标不是写一版最终 prompt，而是先把边界讲清楚：

1. 生成器会收到什么输入
2. 生成器必须返回什么结构
3. 哪些字段允许创造，哪些字段只能受控填充
4. 什么时候应该返回 `no_output`

## Core Principle

生成器不是产品经理，也不是世界观编剧。

生成器的职责只有一件事：

**把已经规划好的一个 `life_trace`，写成符合 Momo 气质的最小内容对象。**

所以：

- 规划层决定“生成什么”
- 生成层决定“怎么写出来”
- 校验层决定“能不能通过”

---

## Contract Boundary

生成层：

- 不能自行升级关系温度
- 不能自行发明新设定
- 不能自行改 `trace_type`
- 不能自行决定是否 push

生成层可以做的：

- 在给定事件种子内选择更自然的表达
- 在给定 motif 内组织句子
- 在给定关系边界内做轻微语言变化

---

## Input Contract

## Required Input Shape

生成器输入建议统一为一个 JSON payload。

```json
{
  "request_id": "string",
  "momo_profile": {},
  "bond_state": {},
  "planned_trace": {},
  "context_snapshot": {},
  "style_guardrails": {},
  "format_constraints": {},
  "output_mode": "strict_json"
}
```

## 1. request_id

用于日志和追踪。

```json
{
  "request_id": "gen_req_001"
}
```

## 2. momo_profile

只传生成必需的最小子集，不要整包塞太多字段。

```json
{
  "display_name": "Momo",
  "baseline_traits": [
    "prefers_quiet_places",
    "more_active_at_dusk",
    "does_not_talk_too_much"
  ],
  "tone_profile": {
    "warmth": "medium",
    "verbosity": "low",
    "poeticness": "low",
    "attachment_style": "light_distance"
  },
  "active_motifs": [
    "bright_store",
    "evening_walk",
    "wind"
  ]
}
```

## 3. bond_state

只传和语言边界有关的最小关系信息。

```json
{
  "bond_stage": "familiarity",
  "has_left_message_before": true,
  "days_since_last_open": 2,
  "needs_gentle_reentry": false
}
```

## 4. planned_trace

这是最关键输入。规划层已经决定好这条内容要是什么。

```json
{
  "trace_type": "diary_fragment",
  "relation_level": "callback_to_user",
  "event_seed": {
    "event_kind": "recalled_message",
    "time_bucket": "dusk",
    "environment_tags": ["quiet", "cool"]
  },
  "target_motifs": ["evening_walk"],
  "callback_target": {
    "kind": "user_message_memory",
    "summary": "user left a short message two days ago"
  }
}
```

## 5. context_snapshot

只传本次生成实际需要的上下文。

```json
{
  "selected_memories": [
    {
      "memory_type": "user_message_memory",
      "summary": "你前两天留过一句很短的话"
    }
  ],
  "recent_trace_summaries": [
    "前几天傍晚常出去",
    "最近出现过亮着灯的店"
  ],
  "environment_context": {
    "weather": "windy",
    "temperature_feel": "cool"
  },
  "state_context": {
    "presence_mode": "just_returned",
    "mood_temperature": "calm"
  }
}
```

## 6. style_guardrails

这是 prompt contract 的核心护栏。

```json
{
  "must_have": [
    "short",
    "visual",
    "restrained",
    "non_explanatory"
  ],
  "avoid": [
    "too_poetic",
    "too_cute",
    "too_chatty",
    "too_romantic",
    "too_therapeutic"
  ],
  "hard_bans": [
    "主人",
    "宝贝",
    "我一直在等你",
    "你怎么不来看我",
    "我只属于你"
  ]
}
```

## 7. format_constraints

用来约束不同 `trace_type` 的输出形状。

```json
{
  "trace_type": "diary_fragment",
  "title_required": true,
  "max_body_lines": 3,
  "max_chars_per_line": 24,
  "footer_allowed": false
}
```

---

## Output Contract

## Required Output Shape

生成器必须返回严格 JSON，不返回自然语言解释。

```json
{
  "result": "success|no_output|error",
  "trace_draft": {},
  "self_check": {},
  "notes": []
}
```

## 1. result

### success

成功生成一个草稿。

### no_output

在给定约束下，不应强行生成。

### error

结构错误或生成失败。

## 2. trace_draft

当 `result = success` 时必填。

```json
{
  "trace_type": "diary_fragment",
  "relation_level": "callback_to_user",
  "content": {
    "title": "今天想起一句话",
    "body_lines": [
      "你前两天留在这里的那句，",
      "我带出去了一会儿。"
    ],
    "footer": null
  },
  "used_motifs": ["evening_walk"],
  "used_memory_refs": [
    "user_message_memory"
  ]
}
```

## 3. self_check

生成器要做最小自检，但不能代替下游质量校验器。

```json
{
  "has_visual_scene": false,
  "has_continuity": true,
  "is_too_explanatory": false,
  "is_too_attached": false,
  "matches_trace_type": true,
  "respects_bond_stage": true
}
```

## 4. notes

只允许放简短机器可读或半机器可读备注。

例如：

```json
[
  "used callback to prior user message",
  "kept warmth low"
]
```

---

## When To Return no_output

生成器在以下情况应优先返回 `no_output`，而不是硬写一条烂内容：

1. 没有足够具体的 `event_seed`
2. `planned_trace` 与 `bond_stage` 冲突
3. 上下文太弱，写出来只会像空氛围文案
4. 必须突破 `hard_bans` 才能成立
5. 无法在当前长度约束内写出合格内容

## Example

```json
{
  "result": "no_output",
  "trace_draft": null,
  "self_check": {
    "has_visual_scene": false,
    "has_continuity": false,
    "matches_trace_type": false,
    "respects_bond_stage": true
  },
  "notes": [
    "event seed too weak for meaningful trace"
  ]
}
```

---

## Field Ownership

为了避免生成层越权，建议明确字段归属。

## Planner-Owned Fields

这些字段只能由规划层决定：

- `trace_type`
- `relation_level`
- `event_seed`
- `target_motifs`
- `callback_target`

## Generator-Owned Fields

这些字段可以由生成层填写：

- `content.title`
- `content.body_lines`
- `content.footer`
- `used_motifs`
- `used_memory_refs`

## Downstream-Owned Fields

这些字段由后续流程补上：

- `trace_id`
- `delivery_status`
- `quality_flags`
- `generated_at`
- `delivered_at`
- `seen_at`

---

## Prompting Rules

虽然这份文档不是最终 prompt，但建议生成层遵守这些规则：

## Rule 1: Restate Constraints Internally

提示词中要重申：

- 不是聊天回复
- 不是运营推送
- 不是宠物撒娇
- 不是恋爱表达

## Rule 2: Generate Only One Trace

一次只产出一条 `life_trace`。

不要：

- 同时给三版候选
- 自己做 AB test
- 自己多轮扩写

## Rule 3: Prefer Simplicity

如果两种写法都成立，优先更短、更轻、更克制的版本。

## Rule 4: Keep The World Small

不要平白扩展世界观：

- 不要突然冒出新角色
- 不要突然出现复杂地点设定
- 不要突然有完整剧情

---

## Type-Specific Output Rules

## postcard

### Required

- 至少 1 行正文
- 应有外部场景感

### Preferred

- 可选标题
- 可选轻尾注

### Avoid

- 太像旅游文案
- 太像朋友圈 caption

## diary_fragment

### Required

- 有轻微主观感受
- 允许 callback，但必须低温

### Avoid

- 解释自己为什么这样想
- 像在对用户剖白内心

## status_note

### Required

- 一句短句
- 高压缩度

### Avoid

- 问句太多
- 像 IM 消息
- 像提醒用户回来

---

## Example Success Response

```json
{
  "result": "success",
  "trace_draft": {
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
    "used_motifs": ["bright_store"],
    "used_memory_refs": []
  },
  "self_check": {
    "has_visual_scene": true,
    "has_continuity": true,
    "is_too_explanatory": false,
    "is_too_attached": false,
    "matches_trace_type": true,
    "respects_bond_stage": true
  },
  "notes": [
    "kept tone restrained",
    "used existing bright_store motif"
  ]
}
```

## Example Soft Callback Response

```json
{
  "result": "success",
  "trace_draft": {
    "trace_type": "diary_fragment",
    "relation_level": "callback_to_user",
    "content": {
      "title": "今天想起一句话",
      "body_lines": [
        "你前两天留在这里的那句，",
        "我带出去了一会儿。"
      ],
      "footer": null
    },
    "used_motifs": ["evening_walk"],
    "used_memory_refs": ["user_message_memory"]
  },
  "self_check": {
    "has_visual_scene": false,
    "has_continuity": true,
    "is_too_explanatory": false,
    "is_too_attached": false,
    "matches_trace_type": true,
    "respects_bond_stage": true
  },
  "notes": [
    "callback kept low temperature"
  ]
}
```

---

## Validation Expectations For Downstream

下游质量校验层至少还要再做这些检查，不能只相信生成器自检：

1. 长度是否超限
2. 是否触发 hard bans
3. 是否和最近内容过于重复
4. 是否超出当前 `bond_stage`
5. 是否像普通 push / 聊天话术

---

## Failure Modes

以下情况说明 prompt contract 设计得还不够稳：

## Mode 1: Generator Invents Product Logic

表现：
- 自己决定升级关系
- 自己决定用户应该收到什么

## Mode 2: Generator Returns Pretty But Unstructured Text

表现：
- 文案好看，但字段不完整
- 无法进入下游 pipeline

## Mode 3: Generator Ignores Type Constraints

表现：
- `status_note` 写成两段话
- `postcard` 写成长文

## Mode 4: Generator Over-Personalizes

表现：
- 明明是 `presence` 阶段，却写出强关系表达

---

## Recommended Integration Contract

建议后续工程接口保持下面这种顺序：

1. Planner 产出 `planned_trace`
2. Service 组装 input payload
3. LLM 按 strict JSON 返回
4. Parser 解析返回
5. Validator 二次校验
6. 合格后再写入 `life_trace`

## Strong Recommendation

不要让 LLM 直接写数据库对象全量字段。

原因：
- 容易越权
- 容易格式漂移
- 不利于调试

更稳妥的方式是：
- LLM 只返回 `trace_draft`
- 系统层补全元数据

---

## Recommended Next Step

基于这份 prompt contract，最合适继续落地的是：

1. `内容质量校验规则草案`
或者
2. `首周低保真页面线框`

默认推荐先做 `内容质量校验规则草案`，因为现在生成层输入输出边界已经有了，下一步最关键的是把“什么内容必须被拦下”写成独立规则，不然后面风格稳定性会靠人肉兜底。

# Momo Demo Mock Data Package Definition

**Date:** 2026-03-26
**Author:** zack
**Status:** Draft
**Purpose:** 纯前端 mock demo 的状态包与数据结构定义
**Related Documents:**
- `_bmad-output/planning-artifacts/momo-demo-page-list-and-information-architecture-2026-03-26.md`
- `_bmad-output/planning-artifacts/momo-frontend-demo-scope-2026-03-25.md`
- `_bmad-output/experience/momo-day-1-prototype-copy-2026-03-25.md`
- `_bmad-output/experience/momo-week-1-content-card-samples-2026-03-25.md`
- `_bmad-output/experience/momo-notification-copy-batch-1-2026-03-25.md`

---

## Purpose

这份文档定义 Momo frontend demo 使用的 mock 数据包结构。

目标不是复刻未来真实后端模型，而是给前端原型一个稳定、好切换、好演示的数据输入方式。

核心原则：

- 以页面演示为中心
- 以状态包切换为中心
- 不追求和未来数据库 1:1 对齐
- 优先方便 `frontend-design` 直接消费

---

## Design Principle

默认推荐把 demo 数据组织成 **state packages**，而不是按真实业务实体拆很多碎 JSON。

原因：

- 纯前端 demo 的核心是“切状态看感觉”
- 一次演示通常要切 Day 1 / Day 3 / Day 7
- 如果数据按后端对象拆得太细，前端原型阶段会很难维护

所以推荐：

- 先按“可演示状态”组织
- 再在状态包内部保留少量结构化字段

---

## Recommended File Strategy

建议先准备 4 个主状态包：

- `state_day_1.json`
- `state_day_3.json`
- `state_day_7.json`
- `state_notification_entry.json`

如果后续要补更多变体，再追加：

- `state_day_3_user_absent.json`
- `state_day_7_light_bond.json`
- `state_status_note_focus.json`

---

## Recommended Top-Level Shape

每个状态包建议使用同一套顶层结构：

```json
{
  "meta": {},
  "demo_controls": {},
  "entry_context": {},
  "momo_presence": {},
  "home_view": {},
  "trace_detail_view": {},
  "note_input_view": {},
  "notification_preview": {},
  "content_bank": []
}
```

这样做的目标是：

- 一个状态包就能驱动整个 demo
- 页面切换时不需要再拼很多数据源

---

## 1. meta

## Purpose

标记这个状态包是什么，用于 demo 控制和调试。

## Required Fields

```json
{
  "state_id": "day_1",
  "label": "Day 1 - First Encounter",
  "day_stage": "day_1",
  "entry_mode": "direct_open",
  "bond_stage": "presence"
}
```

## Notes

- `day_stage` 用于体验切换
- `entry_mode` 用于区分是否从通知进入
- `bond_stage` 用于调页面语气和轻互动入口

---

## 2. demo_controls

## Purpose

给 `P0 Demo Control Panel` 用，方便在前端切换状态和局部变量。

## Required Fields

```json
{
  "available_states": [
    "day_1",
    "day_3",
    "day_7",
    "notification_entry"
  ],
  "trace_focus": "postcard",
  "environment_mode": "quiet_night",
  "user_flags": {
    "user_absent_2_days": false,
    "user_left_short_note": false
  }
}
```

## Notes

- 这个对象只服务 demo，不是产品真实数据

---

## 3. entry_context

## Purpose

描述用户是如何进入当前页面状态的。

## Required Fields

```json
{
  "entry_mode": "direct_open",
  "show_first_encounter": true,
  "show_notification_preview": false,
  "transition_hint": "初次打开，进入 Momo 的空间"
}
```

## Recommended Values

- `direct_open`
- `notification_entry`
- `return_open`

---

## 4. momo_presence

## Purpose

为 `P1 First Encounter` 和 `P2 Momo Home` 提供当前在场状态。

## Required Fields

```json
{
  "presence_mode": "home",
  "mood_temperature": "calm",
  "visual_pose": "waiting_quietly",
  "hero_copy": {
    "headline": "它今天在这里。",
    "subheadline": "有时候会待着，有时候会出去。"
  },
  "voice_lines": [
    "你来了。",
    "我刚待了一会儿。"
  ]
}
```

## Notes

- `visual_pose` 给前端视觉表现留钩子
- `voice_lines` 只放当前页面会看到的短句，不放完整历史

---

## 5. home_view

## Purpose

驱动 `P2 Momo Home` 的主页面内容。

## Required Fields

```json
{
  "status_strip": {
    "label": "刚回来",
    "line": "这里下午会安静一点。"
  },
  "featured_trace_id": "trace_day1_main",
  "recent_trace_ids": [
    "trace_day1_main",
    "trace_day1_status_1"
  ],
  "light_actions": {
    "can_leave_note": true,
    "can_collect_trace": true,
    "can_exit_softly": true
  },
  "notification_echo": {
    "enabled": false,
    "label": null
  }
}
```

## Notes

- `featured_trace_id` 指向 `content_bank`
- `recent_trace_ids` 控制卡片列表顺序

---

## 6. trace_detail_view

## Purpose

驱动 `P3 Trace Detail`。

## Required Fields

```json
{
  "default_trace_id": "trace_day1_main",
  "context_whisper": "今天带回来的一小段",
  "actions": {
    "can_leave_note": true,
    "can_go_back": true,
    "can_collect_trace": true
  }
}
```

## Notes

- 这是 detail 页默认打开的对象
- detail 页不需要复杂 metadata

---

## 7. note_input_view

## Purpose

驱动 `P4 Leave A Note`。

## Required Fields

```json
{
  "enabled": true,
  "prompt_lines": [
    "你也可以留下一句话。",
    "它不一定马上回，但有时会记得。"
  ],
  "placeholder": "留一句很短的话",
  "submit_label": "留给它",
  "cancel_label": "算了",
  "prefill_value": ""
}
```

## Optional Fields

```json
{
  "last_user_note_preview": "今天早点回来。"
}
```

---

## 8. notification_preview

## Purpose

驱动通知预览和“从通知进入”演示路径。

## Required Fields

```json
{
  "enabled": false,
  "title": null,
  "body": null,
  "tap_target_trace_id": null,
  "delivery_reason": null
}
```

## Example Enabled Shape

```json
{
  "enabled": true,
  "title": "Momo 刚带回一点东西",
  "body": "不多，但像它今天的一小部分。",
  "tap_target_trace_id": "trace_day3_main",
  "delivery_reason": "new_life_trace"
}
```

---

## 9. content_bank

## Purpose

统一存放当前状态包里可被页面引用的所有内容卡片。

## Required Shape

```json
[
  {
    "trace_id": "trace_day1_main",
    "trace_type": "postcard",
    "relation_level": "self_only",
    "surface": {
      "eyebrow": "它刚带回来",
      "title": null,
      "body_lines": [
        "今天路过一个很亮的地方。",
        "站了一会儿，没进去。"
      ],
      "footer": "它有时候只带回一点点东西。"
    },
    "context": {
      "time_label": "今天傍晚",
      "mood_label": "安静",
      "motifs": ["bright_store", "quiet"]
    }
  }
]
```

## Required Fields

- `trace_id`
- `trace_type`
- `relation_level`
- `surface`
- `context`

## Notes

- 这里优先服务前端显示，所以用 `surface` 而不是未来后端 `content` 原样
- `context` 只保留前端需要轻展示的字段

---

## Minimal Trace Types For Demo

每个状态包建议至少包含：

- 1 个 `featured postcard`
- 1 个 `status note`

如果是 Day 3 / Day 7，建议再加：

- 1 个 `diary fragment`

## Reason

这样既能表现载体差异，也不至于让 demo 内容显得太多太散。

---

## Recommended State Packages

## Package A: state_day_1.json

## Goal

表达：

- 初遇
- 存在感
- 非聊天、非宠物的第一印象

## Recommended Characteristics

- `day_stage = day_1`
- `entry_mode = direct_open`
- `bond_stage = presence`
- `show_first_encounter = true`
- `notification_preview.enabled = false`
- `content_bank` 以 postcard 为主

## Suggested Content

- 一张主 postcard
- 一条轻 status

---

## Package B: state_day_3.json

## Goal

表达：

- 它有自己的节奏
- 时间在流动
- 用户留下的痕迹会被轻微带走

## Recommended Characteristics

- `day_stage = day_3`
- `entry_mode = return_open`
- `bond_stage = familiarity`
- `show_first_encounter = false`
- `notification_preview.enabled = false`

## Suggested Content

- 一张 recurring postcard
- 一条 callback diary fragment
- 一条短 status

---

## Package C: state_day_7.json

## Goal

表达：

- 轻关系感
- 被惦记，但不被索取

## Recommended Characteristics

- `day_stage = day_7`
- `entry_mode = return_open`
- `bond_stage = light_bond`

## Suggested Content

- 一张更偏“带给你看”的 postcard
- 一条低温关系 diary
- 一条很轻的 status

---

## Package D: state_notification_entry.json

## Goal

表达：

- 通知不是召回，而是入口
- 点开后有承接，不会落空

## Recommended Characteristics

- `entry_mode = notification_entry`
- `notification_preview.enabled = true`
- 首页或 detail 页能承接通知指向内容

## Suggested Content

- 一条通知
- 一张与通知强绑定的 trace
- 页面中保留轻微 notification echo

---

## Example Package: Day 1

```json
{
  "meta": {
    "state_id": "day_1",
    "label": "Day 1 - First Encounter",
    "day_stage": "day_1",
    "entry_mode": "direct_open",
    "bond_stage": "presence"
  },
  "demo_controls": {
    "available_states": ["day_1", "day_3", "day_7", "notification_entry"],
    "trace_focus": "postcard",
    "environment_mode": "quiet_night",
    "user_flags": {
      "user_absent_2_days": false,
      "user_left_short_note": false
    }
  },
  "entry_context": {
    "entry_mode": "direct_open",
    "show_first_encounter": true,
    "show_notification_preview": false,
    "transition_hint": "初次打开，进入 Momo 的空间"
  },
  "momo_presence": {
    "presence_mode": "home",
    "mood_temperature": "calm",
    "visual_pose": "waiting_quietly",
    "hero_copy": {
      "headline": "它今天在这里。",
      "subheadline": "有时候会待着，有时候会出去。"
    },
    "voice_lines": [
      "你来了。",
      "我刚待了一会儿。"
    ]
  },
  "home_view": {
    "status_strip": {
      "label": "刚回来",
      "line": "这里下午会安静一点。"
    },
    "featured_trace_id": "trace_day1_main",
    "recent_trace_ids": [
      "trace_day1_main",
      "trace_day1_status_1"
    ],
    "light_actions": {
      "can_leave_note": true,
      "can_collect_trace": true,
      "can_exit_softly": true
    },
    "notification_echo": {
      "enabled": false,
      "label": null
    }
  },
  "trace_detail_view": {
    "default_trace_id": "trace_day1_main",
    "context_whisper": "今天带回来的一小段",
    "actions": {
      "can_leave_note": true,
      "can_go_back": true,
      "can_collect_trace": true
    }
  },
  "note_input_view": {
    "enabled": true,
    "prompt_lines": [
      "你也可以留下一句话。",
      "它不一定马上回，但有时会记得。"
    ],
    "placeholder": "留一句很短的话",
    "submit_label": "留给它",
    "cancel_label": "算了",
    "prefill_value": ""
  },
  "notification_preview": {
    "enabled": false,
    "title": null,
    "body": null,
    "tap_target_trace_id": null,
    "delivery_reason": null
  },
  "content_bank": [
    {
      "trace_id": "trace_day1_main",
      "trace_type": "postcard",
      "relation_level": "self_only",
      "surface": {
        "eyebrow": "它刚带回来",
        "title": null,
        "body_lines": [
          "今天路过一个很亮的地方。",
          "站了一会儿，没进去。"
        ],
        "footer": "它有时候只带回一点点东西。"
      },
      "context": {
        "time_label": "今天傍晚",
        "mood_label": "安静",
        "motifs": ["bright_store", "quiet"]
      }
    },
    {
      "trace_id": "trace_day1_status_1",
      "trace_type": "status_note",
      "relation_level": "self_only",
      "surface": {
        "eyebrow": null,
        "title": null,
        "body_lines": [
          "我回来没多久。"
        ],
        "footer": null
      },
      "context": {
        "time_label": "刚刚",
        "mood_label": "平静",
        "motifs": ["home"]
      }
    }
  ]
}
```

---

## Optional UI-Only Fields

如果前端原型需要，可以额外加一些纯展示字段，但建议集中到 UI 子对象里，避免污染内容结构。

例如：

```json
{
  "ui": {
    "background_theme": "quiet_room_night",
    "accent_tone": "warm_dim",
    "card_layout": "stacked"
  }
}
```

## Notes

- 这类字段只服务前端视觉
- 不应被误当作未来后端主模型

---

## Recommended Naming Conventions

## state ids

- `day_1`
- `day_3`
- `day_7`
- `notification_entry`

## trace ids

- `trace_day1_main`
- `trace_day3_callback_1`
- `trace_day7_postcard_main`

## labels

尽量用 demo 语义，不要直接暴露内部模型术语给前端 UI。

---

## What Not To Include Yet

当前阶段先不要把这些放进 mock package：

- 真实 API response envelope
- 完整用户资料
- 完整对话历史
- 完整 memory graph
- 大量后端 metadata

原因：

- 会让 demo 原型过早贴近工程
- 会让页面实现分心

---

## Success Criteria

这份 mock 数据定义成功，意味着：

- 前端可以只靠 4 个主状态包就搭出 demo
- 切 Day 1 / Day 3 / Day 7 时不用重写组件结构
- 通知流和卡片流可以共用同一套内容对象
- 后续视觉调整主要改页面，不需要反复推翻数据组织方式

---

## Recommended Next Step

基于这份 mock 数据定义，最适合继续落地的是：

1. `frontend-design` 开始做纯前端 demo
2. 如有必要，再补 `state_day_3.json / state_day_7.json / state_notification_entry.json` 的具体样本文件

默认推荐直接进入 `frontend-design`，边做页面边把这 4 个主状态包实例化即可，不必再先写更多抽象文档。

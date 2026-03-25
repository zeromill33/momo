# Momo Demo Page List And Information Architecture

**Date:** 2026-03-26
**Author:** zack
**Status:** Draft
**Purpose:** 纯前端 mock demo 的页面清单与信息架构
**Related Documents:**
- `_bmad-output/planning-artifacts/momo-frontend-demo-scope-2026-03-25.md`
- `_bmad-output/briefs/momo-product-brief-2026-03-25.md`
- `_bmad-output/experience/momo-day-1-day-3-day-7-script-2026-03-25.md`
- `_bmad-output/experience/momo-day-1-prototype-copy-2026-03-25.md`
- `_bmad-output/experience/momo-week-1-content-card-samples-2026-03-25.md`
- `_bmad-output/experience/momo-notification-copy-batch-1-2026-03-25.md`

---

## Purpose

这份文档把 Momo 的 frontend demo 从“范围定义”进一步收敛成可执行的页面信息架构。

目标不是设计完整 App，而是明确：

- demo 最少需要哪些页面
- 页面之间如何跳转
- 每页要表达什么，不表达什么
- 每页应该承载哪些信息块
- 演示时用户会走哪几条路径

## IA Principle

默认推荐：

- 页面少
- 层级浅
- 感受优先于功能
- 演示路径优先于完整产品结构

Momo 的 demo 不应该像功能型 App IA，更像一个可被带着体验的情绪原型。

---

## Recommended IA Overview

默认建议 demo 由 4 个核心页面 + 1 个辅助面板组成：

1. `P1 First Encounter`
2. `P2 Momo Home`
3. `P3 Trace Detail`
4. `P4 Leave A Note`
5. `P0 Demo Control Panel`

其中：

- `P1-P4` 是用户视角页面
- `P0` 是演示者 / 测试者用的状态切换面板，不属于真实产品 IA

---

## Page Map

推荐页面关系如下：

```text
P0 Demo Control Panel
  -> 切换 demo state: Day 1 / Day 3 / Day 7 / Notification Entry

P1 First Encounter
  -> 进入 P2 Momo Home
  -> 或先离开，再回到 P2

P2 Momo Home
  -> 点击卡片进入 P3 Trace Detail
  -> 点击通知预览进入 P3 Trace Detail
  -> 点击“留一句话”进入 P4 Leave A Note

P3 Trace Detail
  -> 返回 P2 Momo Home
  -> 可进入 P4 Leave A Note

P4 Leave A Note
  -> 提交后回到 P2 Momo Home
  -> 或取消返回 P3 / P2
```

---

## Demo Navigation Model

这版 demo 默认不做传统 tab bar。

原因：

- tab bar 会让产品立刻像普通 App
- Momo 的原型重点不是“探索多个功能区”，而是“进入一个存在的生活片段”

默认导航方式：

- 首屏进入
- 卡片点击深入
- 轻操作返回
- demo 状态切换由外部控制面板完成

---

## P0 Demo Control Panel

## Role

这是给演示者和内部 review 用的控制页面，不属于真实产品。

## Goal

让同一个前端 demo 能快速切换不同状态，而不用重新加载不同版本。

## Must Include

- 状态切换：
  - Day 1
  - Day 3
  - Day 7
  - Notification Entry

- 内容模式切换：
  - postcard
  - diary fragment
  - status note

- 用户关系状态展示：
  - presence
  - familiarity
  - light_bond

- 快速场景开关：
  - windy
  - quiet night
  - user absent 2 days
  - user left a short note

## Notes

- 这个页面可以做得非常 utilitarian
- 不需要追求真实产品视觉
- 主要作用是提高演示效率

---

## P1 First Encounter

## Goal

建立第一印象，让用户知道：

- Momo 已经“在这里”
- 这不是聊天机器人
- 这不是宠物养成开场

## Primary Emotion

“我不是在创建它，而是在遇见它。”

## Must-Have Information Blocks

1. 背景氛围层
2. Momo 当前在场状态
3. 首句轻开口
4. 两个轻量入口动作

## Recommended Content Blocks

### A. Presence Hero

承载：

- Momo 的视觉存在
- 页面主文案
- 当前环境氛围

### B. First Voice

承载：

- Momo 的第一句 / 第二句开口

### C. Soft Entry Actions

承载：

- `看看它`
- `先不打扰`

## Must Not Include

- 长 onboarding
- 功能解释列表
- 聊天输入框
- 任务引导
- “创建你的 Momo”

## Exit Paths

- 进入 `P2 Momo Home`
- 或暂时离开，再由 demo 控制切换到回访状态

---

## P2 Momo Home

## Goal

这是 demo 的主页面，承载“它的生活正在发生”。

## Primary Emotion

“我来到的是它的空间，不是一个工具首页。”

## Role In IA

P2 是整个 demo 的中心页面，大多数体验都从这里展开。

## Must-Have Information Blocks

1. Momo 当前状态区
2. 今日主要 life trace
3. 最近卡片流
4. 轻动作入口
5. 可选通知进入痕迹

## Recommended Content Blocks

### A. Current Presence Strip

展示：

- Momo 当前是 `home / just returned / out`
- 当前一句状态话语

### B. Featured Trace Card

展示：

- 当前最主要的一张内容卡片
- 用户一眼就能看出“今天它带回了什么”

### C. Recent Trace Stack

展示：

- 最近 2-3 张内容卡片
- 用于体现连续性和时间流动

### D. Light Interaction Entry

展示：

- `留一句话`
- `收下了`
- `先这样`

### E. Notification Echo

可选展示：

- “你是从一条通知进来的”这件事的痕迹
- 帮助验证通知与内容承接一致

## Must Not Include

- 复杂 feed 过滤
- 多层 tab
- 设置中心
- 大量系统状态说明

## Main Outbound Paths

- 点主卡片进入 `P3 Trace Detail`
- 点 `留一句话` 进入 `P4 Leave A Note`

---

## P3 Trace Detail

## Goal

放大单张卡片的感受，让用户感知“这不是一句文案，而是它带回来的一个片段”。

## Primary Emotion

“这是一小段被带回来的生活。”

## Must-Have Information Blocks

1. 卡片类型标识
2. 内容主体
3. 极简上下文
4. 轻量回应入口

## Recommended Content Blocks

### A. Trace Frame

展示：

- `postcard / diary fragment / status note`
- 内容主文本

### B. Context Whisper

展示：

- 很轻的上下文提示
- 例如“刚刚回来时留下的”
- 或“今天傍晚的一小段”

### C. Response Entry

展示：

- `留一句话`
- `收下了`
- `返回`

## Notes

- detail 页面不应该变成内容解释页
- 不要出现过多 metadata
- 不要像文章详情

## Outbound Paths

- 返回 `P2 Momo Home`
- 进入 `P4 Leave A Note`

---

## P4 Leave A Note

## Goal

表达用户与 Momo 的关系不是“控制”，而是“轻轻留下痕迹”。

## Primary Emotion

“我不是在和它连续聊天，只是在这里留一点东西。”

## Must-Have Information Blocks

1. 极简输入区
2. 一句边界提示
3. 提交与取消动作

## Recommended Content Blocks

### A. Soft Prompt

例如：

- “你也可以留下一句话。”
- “它不一定马上回，但有时会记得。”

### B. Short Input

只允许短句输入的视觉暗示。

### C. Exit Actions

- `留给它`
- `算了`

## Must Not Include

- 聊天气泡列表
- 多轮对话历史
- AI 正在输入
- 高频互动暗示

## Outbound Paths

- 提交后回 `P2`
- 取消后回 `P2` 或 `P3`

---

## Recommended State Model For Demo IA

为了让 IA 和演示路径稳定，建议页面状态只围绕这几个维度切换：

## Dimension 1: Day State

- `day_1`
- `day_3`
- `day_7`

## Dimension 2: Entry Mode

- `direct_open`
- `notification_entry`

## Dimension 3: Bond Tone

- `presence`
- `familiarity`
- `light_bond`

## Dimension 4: Trace Focus

- `postcard`
- `diary_fragment`
- `status_note`

这些维度足够支撑 demo，而不需要完整产品状态机。

---

## Recommended User Flows

默认建议至少支持 3 条演示路径：

## Flow A: First Impression Flow

目标：
验证第一印象和产品类型理解

路径：

`P1 First Encounter -> P2 Momo Home -> P3 Trace Detail`

## Flow B: Notification Flow

目标：
验证通知不是打扰，而是入口

路径：

`P0 set notification entry -> P2 Momo Home or P3 Trace Detail -> P4 Leave A Note`

## Flow C: Week-1 Relationship Flow

目标：
验证 Day 1 / Day 3 / Day 7 的关系变化

路径：

`P0 switch state -> P2 -> P3 -> switch to next day -> P2`

---

## IA Prioritization

如果时间有限，页面优先级建议如下：

## Tier 1

- `P1 First Encounter`
- `P2 Momo Home`
- `P3 Trace Detail`

这 3 页先做出来，demo 就已经有基本价值。

## Tier 2

- `P4 Leave A Note`

这页用于表达“轻痕迹互动”。

## Tier 3

- `P0 Demo Control Panel`

如果面向内部演示和快速切换，价值很高；如果只做单一路径展示，也可以先简化。

---

## IA Success Criteria

这份 IA 成功，不是因为页面定义完整，而是因为：

- 页面数足够少，不会削弱气质
- 每页职责单一，不互相抢戏
- 演示路径能直接承接核心假设
- 用户能在极少层级内感知 Momo 的“独立生活感”

## IA Failure Signals

- 页面越来越像普通内容 App
- 出现太多功能区和系统说明
- 用户需要学习操作，而不是直接进入感觉
- 原本要验证的 Day 1 / Day 3 / Day 7 被页面复杂度淹没

---

## Recommended Next Step

基于这份页面 IA，最适合继续落地的是：

1. `Demo mock 数据包定义`
2. `frontend-design` 直接开始做页面原型

默认推荐先补 `Demo mock 数据包定义`，因为这样做前端时每一页该展示什么状态会更稳，不会一边搭页面一边临时发明数据。

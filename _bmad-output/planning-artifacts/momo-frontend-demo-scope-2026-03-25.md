# Momo Frontend Demo Scope

**Date:** 2026-03-25
**Author:** zack
**Status:** Draft
**Purpose:** 纯前端、全 mock 数据的产品体验 demo 范围定义
**Related Documents:**
- `_bmad-output/status/momo-progress-checkpoint-2026-03-25.md`
- `_bmad-output/briefs/momo-product-brief-2026-03-25.md`
- `_bmad-output/experience/momo-day-1-day-3-day-7-script-2026-03-25.md`
- `_bmad-output/experience/momo-day-1-prototype-copy-2026-03-25.md`
- `_bmad-output/experience/momo-week-1-content-card-samples-2026-03-25.md`
- `_bmad-output/experience/momo-notification-copy-batch-1-2026-03-25.md`

---

## Why This Exists

Momo 当前的文档已经不少，但仍然存在一个现实问题：

文档可以描述“感觉”，却很难证明“感觉是否真的成立”。

对 Momo 这种产品来说，用户最终不是理解一套功能，而是进入一种关系和气质。  
所以在进入 API、服务边界和真实实现之前，更合适先做一个 **纯前端、全 mock 数据的体验 demo**。

这不是工程 POC，而是 **产品原型**。

---

## Demo Goal

这版 demo 要回答的不是“能不能做”，而是：

1. 用户一眼是否能理解 Momo 的产品类型
2. Momo 的第一印象是否对
3. 首周节奏是否成立
4. 通知、卡片、页面组合后是否仍然统一
5. “低密度陪伴”是成立，还是会被误解成“内容太少”

## Demo Non-Goals

这版 demo 不验证：

- 后端可行性
- LLM 真实生成质量
- 数据结构是否最终定稿
- API 设计是否合理
- 长期留存机制是否闭环

---

## Recommended Stage Position

这版 demo 应放在：

**idea 和核心体验方向初步确认之后，API / 后端实现设计之前。**

推荐顺序：

1. review 当前文档
2. 做 frontend mock demo
3. 拿 demo 做理解验证和体验反馈
4. 根据反馈修文档
5. 再决定是否进入 API / 后端设计

---

## Demo Format

默认推荐：

- 纯前端
- 不接真实 API
- 全部数据 mock
- 可以本地切换不同状态
- 可以直接演示关键路径

## Why

- 开发快
- 修改快
- 更适合反复调整气质
- 不会过早被后端和实现细节锁死

---

## Core Demo Question

如果用户第一次看到这个 demo，她是否会自然产生下面这些感受：

- “这不是聊天机器人”
- “这也不是要我照顾的宠物”
- “它真的像一个有自己生活的家伙”
- “我好像会想偶尔回来看看它”

如果不能，这个 demo 就还没完成任务。

---

## Recommended Demo Scope

默认推荐 demo 只覆盖 5 个核心部分，不要做成完整产品：

1. 首屏 / 初遇
2. 内容卡片展示
3. 通知进入承接
4. Day 1 / Day 3 / Day 7 状态切换
5. 极轻用户动作

---

## 1. First Encounter Screen

## Goal

建立第一印象，避免被误解成聊天产品或宠物养成产品。

## Must Show

- Momo 已经“在这里”
- 极少 UI 元素
- 非任务化入口
- 初次开口的语气

## Uses Existing Inputs

- `momo-day-1-prototype-copy`

---

## 2. Content Card Showcase

## Goal

展示 Momo 的核心价值不是聊天，而是“生活痕迹”。

## Must Show

- postcard
- diary fragment
- status note

## Recommended Interaction

- 可以滑看几张卡片
- 可以对比不同日期状态
- 可以点开看轻量内容详情

## Uses Existing Inputs

- `momo-week-1-content-card-samples`

---

## 3. Notification To Content Flow

## Goal

验证通知不是运营召回，而是关系入口。

## Must Show

- 一条通知样本
- 点击通知后的承接页面
- 通知与卡片内容之间的连续感

## Uses Existing Inputs

- `momo-notification-copy-batch-1`

---

## 4. Day 1 / Day 3 / Day 7 Switch

## Goal

让 review 和访谈对象直接感受到首周关系节奏。

## Recommended Interaction

提供一个简单切换器：

- Day 1
- Day 3
- Day 7

切换后展示：

- 页面状态
- Momo 话语温度
- 卡片内容
- 关系感变化

## Uses Existing Inputs

- `momo-day-1-day-3-day-7-script`

---

## 5. Light User Action

## Goal

展示用户不是在“控制 Momo”，而是在“轻轻留下痕迹”。

## Must Show

- 留一句话
- 收下卡片 / 看过卡片
- 非强迫式离开

## Important Constraint

不要在 demo 中加入：

- 长聊天输入框
- 明确任务系统
- 强数值成长

---

## Recommended Demo Pages

默认建议只做 4 页：

1. `Landing / First Encounter`
2. `Momo Home`
3. `Card Detail / Today Trace`
4. `State Switcher / Demo Controls`

如果要再加一个页面，最多补：

5. `Notification Preview`

---

## Mock Data Strategy

默认建议 mock 数据按“状态包”组织，而不是按零散字段组织。

例如：

- `state_day_1.json`
- `state_day_3.json`
- `state_day_7.json`

每个状态包包含：

- Momo 当前状态
- 首页主文案
- 当前可见卡片
- 最近通知样本
- 是否允许用户留一句话

## Why

- 更接近产品演示思路
- 比先模拟完整后端对象简单很多
- 更适合快速切换不同体验状态

---

## Demo Success Criteria

这版 demo 成功，不是因为页面多，而是因为它能支持这几类反馈：

1. 用户能理解 Momo 是什么
2. 用户能感到“独立生命感”
3. 用户能分辨 Day 1、Day 3、Day 7 的差异
4. 用户不会立即问“聊天入口在哪”
5. 用户不会觉得这是普通内容卡片应用

---

## Demo Failure Signals

如果出现下面这些反应，说明 demo 还没做对：

- “所以这不就是 AI 聊天吗”
- “这不就是宠物挂件吗”
- “内容太少，感觉没东西”
- “为什么它不直接和我说话”
- “为什么我不能控制它”

---

## What Not To Build In This Demo

为了保持速度和判断清晰，暂时不要做：

- 登录注册
- 实时聊天
- 真实消息推送接入
- 真正的生成系统
- 完整用户设置页
- 真实后端状态同步

这些都会把问题从“产品是否成立”转移到“工程是否复杂”。

---

## Suggested Build Order

默认建议按这个顺序做 demo：

1. 先做 Day 1 首屏和初遇
2. 再做内容卡片展示
3. 再做 Day 1 / Day 3 / Day 7 切换
4. 最后补通知承接和轻动作

原因：

- 先把第一印象做对
- 再把节奏和内容补齐
- 最后才处理进入路径和交互细节

---

## Recommended Output After Demo

demo 做完后，建议不要立刻进入开发，而是先做一次基于 demo 的 review，至少回答：

- 哪些感觉成立了
- 哪些地方仍然太抽象
- 哪些文档要回修
- 是否值得进入 API / 后端设计

---

## Recommended Next Step

基于这份 scope，最合适继续落地的是：

1. `Demo 页面清单与信息架构`
或者
2. `Demo mock 数据包定义`

默认推荐先做 `Demo 页面清单与信息架构`，因为先把页面结构和演示路径定住，后面的 mock 数据和 UI 落地会更稳。

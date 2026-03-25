---
stepsCompleted: [1]
inputDocuments:
  - '_bmad-output/brainstorming/brainstorming-session-2026-03-25-momo.md'
workflowType: 'research'
lastStep: 1
research_type: 'phase-1 validation plan'
research_topic: 'Momo 的用户价值、市场定位、体验边界与技术可行性'
research_goals: '把诗意概念转成可验证假设，避免在错误的陪伴模型上投入实现成本'
user_name: 'zack'
date: '2026-03-25'
web_research_enabled: true
source_verification: true
---

# Research Report: Phase 1 Validation Plan

**Date:** 2026-03-25
**Author:** zack
**Research Type:** phase-1 validation plan

---

## Research Overview

这不是最终调研结论，而是一份 Phase 1 的关键调研与验证计划。目标是先回答“这个方向是否成立”，而不是过早回答“全部功能怎么做”。

## Research Goals

1. 验证用户是否真正需要“低负担、非工具化、非高频对话”的 AI 陪伴。
2. 验证 Momo 的差异化是否清晰到足以和宠物养成、AI 聊天、治愈系应用区分开。
3. 找出最容易破坏核心体验的设计决策。
4. 评估 MVP 所需技术能力是否可控。

## Core Assumptions To Validate

### User Assumptions

- 成年用户并不想要一个“更努力和他们聊天”的 AI，而是想要一个“存在但不压迫”的陪伴体。
- 用户对“被惦记”的情绪需求，大于“被即时响应”的功能需求。
- 独居、节奏快、社交疲劳的都市用户会更接受弱目标产品。

### Product Assumptions

- “独立生命感”会显著提升产品辨识度。
- 低密度触达不会显著降低留存，前提是每次出现都足够有意味。
- 明信片 / 日记 / 动态的内容载体比聊天窗口更符合产品定位。

### Business Assumptions

- 用户可能愿意为更深的关系感、更多生活痕迹、空间与装扮表达付费。
- 付费动机更可能来自“长期收藏与情感沉淀”，而不是效率工具价值。

### Technical Assumptions

- 可以稳定实现一个低频但持续、有记忆一致性的 AI 角色。
- 可以用有限输入信号驱动出足够可信的“自主生活”。
- 长期记忆与人格演化不会快速崩坏或模板化。

## Research Tracks

## 1. User Research

### Questions

- 用户如何描述自己的孤独、疲惫、社交负担？
- 他们为什么放弃真实宠物、传统养成、或现有 AI 陪伴产品？
- “想被惦记，但不想被打扰”是否是高频、清晰、可复述的诉求？
- 他们对主动通知、等待回复、偶遇式互动的容忍度分别是多少？

### Recommended Methods

- 8-12 位目标用户深访
- 对现有用户笔记、日常记录内容做情绪动机归因
- 使用概念卡片测试多个价值主张文案

### Success Signal

至少一半以上访谈对象会主动表达类似下面的偏好：
- 不想被要求经营关系
- 不想被高频打扰
- 喜欢一个“有自己生活”的对象

## 2. Market / Positioning Research

### Questions

- 用户现在会把 Momo 替代成什么？
- 市面上的主流陪伴产品分别强调什么：对话、治愈、养成、装扮、社交，还是效率？
- Momo 最容易被误解成哪一类产品？
- 哪个定位最容易被记住：AI 宠物、AI 分身、数字生命、低负担陪伴、情绪搭子？

### Comparison Axes

- 控制感强弱
- 互动频率高低
- 用户是否是世界中心
- 内容载体是聊天、空间、日记还是事件流
- 是否以解决问题为目标

### Deliverable

建议后续补一张二维定位图：
- X 轴：用户控制度
- Y 轴：互动密度

Momo 理论上应位于“低控制、低密度、高情感投射”的象限。

## 3. Experience Research

### Questions

- 什么样的通知文案能让用户感到“被惦记”，而不是被运营触达？
- 用户能接受 Momo 多久不出现？
- 明信片、日记、动态三种载体哪个最能承载“它真的去生活了”的感觉？
- 用户的最小参与动作应该是什么？

### Key Prototype To Test

- 首日 onboarding 文案
- 第一次收到明信片
- 连续 3 天轻度互动后的关系变化
- Momo 一整天没有出现后的补偿性触达

## 4. Technical Research

### Questions

- 人格与长期记忆采用什么结构存储，如何避免冲突与遗忘失真？
- “自主行为”由哪些信号驱动：时间、天气、节日、位置语义、用户历史互动？
- 如何让内容看起来像经历，而不是单次生成结果？
- 如何降低生成成本并保持长期稳定性？

### Feasibility Concerns

- Memory consistency
- Persona drift
- Notification timing quality
- Safe content boundaries
- Privacy perception when using real-world signals

## 5. Risk / Ethics Research

### Questions

- 用户是否会过度依附？
- 如何避免把产品误用为心理治疗替代品？
- 如何在“情感连接”与“非操纵性设计”之间划边界？
- 产品文案如何避免 guilt-driven retention？

## Recommended Validation Order

1. **先做用户价值验证**
原因：如果目标用户并不买“低密度陪伴”这个账，后面再做技术和美术都没有意义。

2. **再做体验原型验证**
原因：Momo 的成败高度依赖感受是否成立，而不是功能清单是否丰富。

3. **然后做技术 feasibility**
原因：在核心体验大致成立后，再确认记忆、事件生成、内容一致性是否可支撑。

4. **最后再补市场与商业化细化**
原因：过早讨论商业化会把概念拉回“高互动高留存”的传统逻辑。

## Immediate Next Steps

### This Week

- 产出 1 页式 product brief
- 写 3 版不同强度的价值主张文案
- 设计 5 个用户访谈问题和 3 个概念测试样本
- 画出 Day 1 / Day 3 / Day 7 的体验脚本

### Later

- 进行小样本用户深访
- 做低保真通知与内容卡片原型
- 基于反馈修订定位与 MVP 范围

## Exit Criteria For Phase 1

满足以下条件再进入下一阶段最稳妥：

- 目标用户画像被真实访谈支持
- 低密度陪伴的价值主张被用户复述认可
- 核心载体形式初步确定
- MVP 范围被压缩到可执行水平
- 至少识别出 3 个不可回避的技术风险

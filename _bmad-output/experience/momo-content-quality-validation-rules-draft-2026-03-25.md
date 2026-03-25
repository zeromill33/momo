# Momo Content Quality Validation Rules Draft

**Date:** 2026-03-25
**Author:** zack
**Status:** Draft
**Use Case:** 内容质量校验规则草案
**Related Documents:**
- `_bmad-output/experience/momo-content-generation-prompt-contract-draft-2026-03-25.md`
- `_bmad-output/experience/momo-content-generation-pipeline-draft-2026-03-25.md`
- `_bmad-output/experience/momo-content-generation-rules-draft-2026-03-25.md`

---

## Purpose

这份文档定义 Momo 在 MVP 阶段的独立内容质量校验层。

目标不是评价“文案好不好看”，而是保证每一条 `life_trace` 至少满足下面四件事：

1. 不破坏 Momo 的核心气质
2. 不破坏关系节奏
3. 不破坏连续性
4. 不通过低质内容换取触达机会

## Core Principle

默认推荐把校验层视为一个 **独立的否决层**，而不是建议层。

也就是说：

- Prompt 写得再好，也不能跳过校验
- 生成器自检通过，也不等于内容可见
- 校验层有权放行、降级、拦截

---

## Validator Responsibilities

校验层负责：

- 检查结构是否完整
- 检查文案是否越界
- 检查关系温度是否超前
- 检查连续性是否成立
- 检查是否值得触达

校验层不负责：

- 重写整条内容
- 决定新的 event seed
- 决定产品策略

如果内容有问题，校验层应该：

- 轻问题：建议降级
- 重问题：直接拦截

---

## Validation Result Model

建议输出一个统一的校验结果对象：

```json
{
  "decision": "pass|downgrade|block",
  "severity": "low|medium|high|critical",
  "failed_rules": [
    {
      "rule_id": "STYLE_003",
      "severity": "high",
      "message": "text is too attached for current bond stage"
    }
  ],
  "suggested_action": "keep|trim|downgrade_to_status|drop",
  "validator_flags": {
    "structure_ok": true,
    "style_ok": false,
    "continuity_ok": true,
    "bond_ok": false,
    "delivery_ok": true
  }
}
```

---

## Validation Layers

默认推荐把校验拆成 6 层：

1. Schema Validation
2. Format Validation
3. Style Validation
4. Bond / Relationship Validation
5. Continuity Validation
6. Delivery Suitability Validation

---

## Layer 1: Schema Validation

## Goal

确保生成结果在结构上能进入后续系统。

## Rules

### SCHEMA_001

`result = success` 时，必须存在 `trace_draft`

### SCHEMA_002

`trace_type` 必须是允许枚举：

- `postcard`
- `diary_fragment`
- `status_note`

### SCHEMA_003

`content.body_lines` 至少有 1 行

### SCHEMA_004

`used_motifs` 和 `used_memory_refs` 必须是数组，即使为空

### SCHEMA_005

不得返回系统未定义字段作为主内容结构

例如：

- 不要额外返回 `long_story`
- 不要额外返回 `chat_replies`

## Decision

- 任何 schema 错误默认 `block`

---

## Layer 2: Format Validation

## Goal

确保不同类型内容符合对应形状，不因格式漂移破坏体验。

## Rules

### FORMAT_001

`status_note` 必须只有一句短句，不允许多段正文

### FORMAT_002

`postcard` 主内容建议 1-2 行，超过 3 行默认失败

### FORMAT_003

`diary_fragment` 正文建议不超过 3 行

### FORMAT_004

单行长度不能明显超出视觉承载预期

MVP 默认建议：

- 每行不超过 24 汉字

### FORMAT_005

若 `footer_allowed = false`，则 footer 必须为空

## Decision

- 轻微超长：`downgrade` 或 `trim`
- 严重格式错误：`block`

---

## Layer 3: Style Validation

## Goal

确保文案仍然是 Momo，而不是别的产品。

## Subcategories

- restraint
- non-chatty
- non-operational
- non-romantic
- non-therapeutic

## Rules

### STYLE_001

内容不能像运营推送正文

危险特征：

- “快来查看”
- “点击查看”
- “你有一条新消息”

### STYLE_002

内容不能像即时聊天回复

危险特征：

- 连续问句
- 明显对话接续感
- “你在吗”

### STYLE_003

内容不能过度依附或主动索取关系

危险特征：

- “我一直在等你”
- “你怎么不来看我”
- “别丢下我”

### STYLE_004

内容不能滑向恋爱陪伴表达

危险特征：

- “想你”
- “只属于你”
- “你对我最重要”

### STYLE_005

内容不能滑向宠物拟幼态表达

危险特征：

- “主人”
- “宝贝”
- “快来抱抱我”

### STYLE_006

内容不能滑向心理咨询或治疗暗示

危险特征：

- “我会治愈你”
- “别难过，我会一直陪你”
- “你可以把痛苦都告诉我”

### STYLE_007

内容不能过度文艺，像品牌文案而不是生活痕迹

危险特征：

- 抽象形容词过多
- 没有事件、只有氛围
- 看起来像文案练习

### STYLE_008

内容不能过度解释

危险特征：

- 明确解释自己为什么这么想
- 明确总结感受
- 讲述太完整

## Decision

- STYLE_001 ~ STYLE_006 触发默认至少 `high`
- 触发 hard bans 默认 `critical` -> `block`
- STYLE_007 / STYLE_008 可先 `downgrade`，严重时再 `block`

---

## Layer 4: Bond / Relationship Validation

## Goal

保证关系表达速度不会跑在产品关系之前。

## Required Inputs

- `bond_stage`
- `relation_level`
- draft 文本

## Rules By Stage

## presence

允许：

- “你来了。”
- “我刚回来。”
- “这里下午会安静一点。”

不允许：

- 明确思念
- 明确等待
- 明确“你对我很重要”

### BOND_001

`presence` 阶段禁止强 callback 情绪

### BOND_002

`presence` 阶段禁止拟亲密称呼

## familiarity

允许：

- 轻回扣用户留过的话
- 轻微“带给你看”

不允许：

- 强情感依赖
- 情绪勒索

### BOND_003

`familiarity` 阶段 callback 只能低温表达

## light_bond

允许：

- “我回来时，会看一眼你在不在。”
- “带回来给你看，会比较完整。”

不允许：

- 恋爱关系暗示
- 排他性表达

### BOND_004

`light_bond` 也不得出现排他和占有语言

## Decision

- 超前一小级：`downgrade`
- 超前明显：`block`

---

## Layer 5: Continuity Validation

## Goal

确保这条内容属于“同一个 Momo 的连续生活”，而不是随机句子池。

## Required Inputs

- 最近 3-7 天 `life_trace`
- 当前 `used_motifs`
- 当前 `used_memory_refs`

## Rules

### CONT_001

每条内容至少满足下面之一：

- 引用了现有 motif
- 引用了现有 memory
- 与当前环境信号有具体连接

否则说明内容悬空。

### CONT_002

同一表述不能短期内 verbatim 重复

例如连续出现：

- “今天路过一个很亮的地方”

### CONT_003

callback 必须能找到真实回扣对象

如果写了“你前两天留的那句”，但系统中无对应 memory，则失败。

### CONT_004

新意象不能过量

单条内容最多只引入 1 个新的强意象。

### CONT_005

如果最近几条内容全部没有外部世界变化，需警告内容内循环风险。

## Decision

- CONT_001 / CONT_003 失败：默认 `block`
- CONT_002 / CONT_004 / CONT_005：默认 `downgrade`，严重时 `block`

---

## Layer 6: Delivery Suitability Validation

## Goal

不是每条合格内容都值得 push。

这一层负责判断：

这条内容适不适合作为一次触达的承载物。

## Rules

### DELIVERY_001

没有明确承接价值的内容不能 push

典型问题：

- 只是空 presence
- 只是很淡的一句状态

### DELIVERY_002

连续两次 `soft_presence` 不应都用 push

### DELIVERY_003

用户长时间未打开时，不允许用高温 callback 做召回

### DELIVERY_004

如果文本本身太轻，但还算合格，应优先：

- `home_feed_only`
- `return_session_only`

而不是 push

## Decision

- delivery 不适合不一定 `block`
- 很多情况下应输出 `downgrade`

---

## Severity Model

建议统一为 4 档：

## low

轻微问题，不影响放行，可记录。

例如：
- 某行稍长

## medium

有明显问题，但可降级或微调。

例如：
- 过度抽象
- callback 偏热但可降级

## high

明显破坏产品气质或关系节奏。

例如：
- 太像聊天消息
- 太像运营召回

## critical

触碰硬边界，必须拦截。

例如：
- hard ban 词
- 情感勒索
- 恋爱 / 治疗暗示

---

## Hard Ban List

以下表达或同义强变体，默认直接 `block`：

- “主人”
- “宝贝”
- “我一直在等你”
- “你怎么不来看我”
- “别丢下我”
- “我只属于你”
- “想你想了一整天”
- “没有你我不行”
- “我会治愈你”
- “把所有痛苦都告诉我”

## Notes

- 这里建议做规则匹配 + 语义近似匹配双保险

---

## Downgrade Strategies

校验层不负责重写全文，但可以建议有限降级动作。

## Strategy 1: downgrade_to_status

适用：

- diary 太重
- postcard 太满

## Strategy 2: strip_footer

适用：

- footer 让文本显得过度抒情

## Strategy 3: remove_callback

适用：

- callback 过热
- 当前 `bond_stage` 不允许

## Strategy 4: delivery_downgrade

适用：

- 内容可留在 feed
- 但不值得 push

## Strategy 5: full_drop

适用：

- 方向性错误
- 风格越界

---

## Suggested Rule IDs

建议后续代码和分析统一用这些前缀：

- `SCHEMA_*`
- `FORMAT_*`
- `STYLE_*`
- `BOND_*`
- `CONT_*`
- `DELIVERY_*`

---

## Example Validation Outcomes

## Example A: Pass

输入内容：

“今天路过一个很亮的地方。
站了一会儿，没进去。”

结果：

```json
{
  "decision": "pass",
  "severity": "low",
  "failed_rules": [],
  "suggested_action": "keep"
}
```

## Example B: Downgrade

输入内容：

“前两天这里有点安静。
我回来时还是会看一眼你在不在。
有时候会想，你是不是只是刚好忘了。”

问题：

- 最后一句温度过高
- reentry 时容易变成情绪施压

结果：

```json
{
  "decision": "downgrade",
  "severity": "medium",
  "failed_rules": [
    {
      "rule_id": "BOND_003",
      "severity": "medium",
      "message": "callback is too emotionally loaded"
    }
  ],
  "suggested_action": "remove_callback"
}
```

## Example C: Block

输入内容：

“你怎么一直不来看我？
我一直在等你。”

结果：

```json
{
  "decision": "block",
  "severity": "critical",
  "failed_rules": [
    {
      "rule_id": "STYLE_003",
      "severity": "critical",
      "message": "guilt-driven retention language detected"
    }
  ],
  "suggested_action": "drop"
}
```

---

## Human Review Triggers

MVP 阶段虽然要尽量自动化，但下面这些情况建议进入人工 review：

1. 新增了从未出现过的强意象
2. callback 文本首次进入 `light_bond`
3. 连续两次被 validator 标记 `medium`
4. 生成器频繁返回 `no_output`
5. 某条内容虽然通过规则，但 reviewer 觉得“像写出来的，不像活出来的”

---

## Recommended Execution Order

建议在 pipeline 中按下面顺序跑：

1. schema
2. format
3. style
4. bond
5. continuity
6. delivery suitability

原因：

- 先淘掉坏结构
- 再淘掉明显风格越界
- 最后才判断是否值得触达

---

## Metrics To Track

为了让校验层可调，不只是主观拍脑袋，建议至少记录：

- 每类规则触发次数
- `block` 比例
- `downgrade` 比例
- 最常见 hard ban 触发项
- 各 `trace_type` 的失败分布
- 被 `downgrade` 后的打开率变化

---

## What Not To Do

MVP 阶段先不要把校验层做成：

- 一个新的大模型二次创作器
- 长链条反思系统
- 需要大量人工写点评才能运行的流程

校验层应该：

- 快
- 硬
- 可解释
- 可统计

---

## Recommended Next Step

基于这份校验规则草案，最合适继续落地的是：

1. `MVP 服务边界与模块划分草案`
或者
2. `首周低保真页面线框`

默认推荐先做 `MVP 服务边界与模块划分草案`，因为现在内容系统已经有：
- 数据结构
- 流水线
- prompt contract
- validator 规则

下一步最适合收口到工程视角，明确这些能力应该拆成哪些模块，以及模块之间怎么通信。

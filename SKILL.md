---
name: codex-vibecoding-cc-enhanced
description: 用于提升 Codex 在 vibe coding 场景下的能力，尤其适合比较 Codex 与 Claude Code 在长会话、高频试错、工具噪声、恢复能力和协作流畅度上的差异，并把 Claude Code 的优势翻译成 Codex-facing skill、spec、roadmap 或实现计划。Do not use for ordinary business repo work.
---

# Codex Vibe Coding CC Enhanced

## 概述

当目标是增强 Codex 在 vibe coding 场景下的表现时，使用这个 skill。

这里的 vibe coding，指的是高频试错、快速改动、边聊边改、长时间连续协作、工具调用很多、对“流畅感”和“不中断感”要求很高的 coding 方式。

这个 skill 的任务不是泛泛比较 Codex 和 Claude Code，而是把 Claude Code 在这类场景下更强的机制，翻译成适合 Codex 的增强方案。

## 默认优先级

面对 vibe coding，默认优先吸收这些机制：
- transcript durability
- tool-result repair
- deliverable result state machine
- aggregated tool views
- file freshness / restore
- top-level render policy
- worker continuity
- provider-aware capability gating

## 工作流

1. 先确认任务是不是在讨论 Codex 本身。
如果请求是在开发普通项目、业务功能、网站、后端、脚本、数据处理，不使用这个 skill。

2. 用 vibe coding 的标准评估问题。
优先问这几个问题：
- 长会话会不会坏？
- 高频工具调用会不会把用户淹没？
- 出错后能不能继续，而不是整轮失效？
- 用户能不能快速恢复到上一个安全状态？
- Codex 是否在保持节奏感，而不是频繁打断 vibe？

3. 把 Claude Code 的优势翻译成 Codex-native 机制。
不要直接复制 Claude Code 的术语或 UI，而是转成 Codex 自己可吸收的机制：
- runtime state machine
- transcript semantics
- tool lifecycle repair
- render policy
- worker orchestration
- skill packaging

4. 输出尽量接近实现。
优先产出：
- 升级路线图
- 实现 spec
- 技术对比结论
- 可直接复用的 skill
- 测试/验收矩阵

## 判断规则

### 当用户问“Claude Code 有什么值得借鉴”

默认不要给功能清单，优先回答：
- 哪些机制对 vibe coding 最有价值
- 为什么它们能改善节奏感、连续性、恢复能力
- Codex 应该按什么顺序吸收

### 当用户问“Codex 应该怎么提升”

默认输出一份按优先级排序的升级计划，并给出：
- 机制
- 作用
- Codex-native 实现方向
- 验收标准

### 当用户问“能不能直接给 Codex App 用”

优先考虑 skill 交付，而不是去修改无关代码仓库。

## 输出模式

### 模式 A：vibe coding 增强路线图

包含：
- 最值得借鉴的 Claude Code 机制
- 对 Codex 的具体收益
- P0 / P1 排序
- 验收方式

### 模式 B：运行时机制说明

包含：
- 状态机或协议边界
- transcript / tool / render / worker 的具体变化
- 失败模式和修复规则

### 模式 C：Codex skill 设计

包含：
- trigger 条件
- skill 工作流
- 对 Codex App 的直接使用方式
- 参考材料

## 参考文件

按需读取：
- `references/vibe-coding-gaps.md`：Claude Code 在 vibe coding 上更强的关键点，以及 Codex 最值得补的缺口。
- `references/upgrade-patterns.md`：把这些优点转换成 Codex-native 提升方案时的建议模式。

## 默认立场

默认以“提升流畅感、连续性、恢复能力”为第一目标。不要为了模仿 Claude Code 而牺牲 Codex 现有的清晰度。能借机制，就不要搬外壳。

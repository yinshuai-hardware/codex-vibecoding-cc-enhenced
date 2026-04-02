# Codex Vibe Coding CC Enhanced

## 作用

这个 skill 专门服务于一个目标：提升 Codex 在 `vibe coding` 场景下的表现。

这里的 `vibe coding`，指的是：
- 长时间连续对话式开发
- 高频试错
- 工具调用很多
- 边聊边改、边跑边修
- 用户更在意流畅感、不中断感和可恢复性

这个 skill 会把 Claude Code 在这些场景下更强的地方，翻译成适合 Codex 的增强方案，而不是简单照抄 Claude Code 的产品外壳。

## 适用场景

在这些情况下使用它：
- 你想分析 Claude Code 在 vibe coding 上哪些地方比 Codex 更强
- 你想为 Codex 设计更适合长会话、高频试错的 runtime 机制
- 你想把 Claude Code 的优势沉淀成 Codex 的路线图、skill、spec 或实现计划
- 你想减少 Codex 在 vibe coding 中的打断感、噪声和脆弱性

不要在这些情况下使用它：
- 普通业务仓库开发
- 普通页面/接口/脚本实现
- 与 Codex 自身能力无关的项目任务

## 核心关注点

默认优先级是：
1. `transcript durability`
2. `tool-result repair`
3. `deliverable result state machine`
4. `aggregated tool views`
5. `file freshness / restore`
6. `top-level render policy`
7. `worker continuity`
8. `provider-aware capability gating`

## 使用方法

在 Codex App 里直接调用：

```text
用 $codex-vibecoding-cc-enhenced 把 Claude Code 在 vibe coding 上的优势翻译成 Codex-native 增强方案。
```

更具体的例子：

```text
用 $codex-vibecoding-cc-enhenced 生成一份面向 vibe coding 的 Codex 提升优先级清单。
```

```text
用 $codex-vibecoding-cc-enhenced 设计 Codex 在长会话和高频工具调用下的运行时增强方案。
```

```text
用 $codex-vibecoding-cc-enhenced 比较 Codex 和 Claude Code 在 vibe coding 上的差距，并输出可执行改进建议。
```

## 默认输出风格

这个 skill 默认会：
- 优先输出 Codex-native 机制，而不是泛泛比较
- 优先给出实现方向，而不是空泛结论
- 优先关注连续性、恢复能力、流畅感、低噪声
- 尽量保留 Codex 自身优势，例如 plan/approval/delegation 的清晰度

## 文件说明

- `SKILL.md`：skill 主规则
- `agents/openai.yaml`：Codex App 展示名称、简介和默认提示
- `references/vibe-coding-gaps.md`：Claude Code 在 vibe coding 上更强的关键点
- `references/upgrade-patterns.md`：把这些优点转成 Codex 增强方案的建议模式

## 当前状态

- 已通过 `skill-creator` 的官方基础校验
- 可直接被 Codex App 发现和使用
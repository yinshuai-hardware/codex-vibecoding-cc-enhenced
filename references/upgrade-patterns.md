# 提升模式

## 模式一：不要先抄功能，先抄机制

如果一个 Claude Code 特性看起来很强，先问：
- 它解决的具体 runtime 问题是什么？
- 这个问题在 Codex 的 vibe coding 里是不是也存在？
- 能不能只吸收机制，而不复制表面产品形式？

## 模式二：优先提升连续性

vibe coding 里最值钱的不是单次最强答案，而是连续几十轮后仍然流畅。

优先级应偏向：
- transcript continuity
- repair
- safe restore
- output compaction
而不是偏向单点功能堆叠。

## 模式三：优先减少打断感

当要在两个改进之间取舍时，优先选择更少打断用户节奏的那个方案。

例如：
- 聚合工具输出优先于增加更多原始日志
- 可恢复状态优先于一次性激进改动
- 明确交付状态优先于“看起来已经结束了”的模糊完成

## 模式四：保留 Codex 本身优势

不要为了追 Claude Code 而损失 Codex 现有长处：
- 更清晰的 plan / approval 语义
- 更清楚的 delegation 契约
- 更低的默认心智负担

正确方向是：
用 Claude Code 的运行时韧性，托住 Codex 的清晰交互。

## 推荐输出模板

### 若产出路线图
- 目标问题
- Claude Code 借鉴点
- Codex-native 翻译
- 优先级
- 验收标准

### 若产出实现 spec
- 子系统
- 行为变化
- 协议/状态机
- 修复策略
- 测试矩阵

### 若产出 skill
- 触发条件
- 工作流
- 默认优先级
- 参考材料
- Codex App 调用方式
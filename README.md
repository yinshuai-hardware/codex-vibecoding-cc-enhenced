# codex-vibecoding-claudecode-enhanced

Repository for the `codex-vibecoding-cc-enhanced` skill.

Improve Codex for long-running, high-iteration, tool-heavy "vibe coding" workflows.

This skill is designed for work about Codex itself: runtime behavior, recovery, transcript durability, tool repair, and interaction flow. It is not meant for ordinary product or business-repo coding tasks.

## 中文简介

这个 skill 面向一种很具体的目标：让 Codex 在 `vibe coding` 场景里更稳、更顺、更能恢复。

这里的 `vibe coding` 指的是：
- 长时间连续对话式开发
- 高频试错和快速改动
- 工具调用很多，但用户不希望被日志淹没
- 边聊边改、边跑边修
- 更重视流畅感、不中断感和可恢复性

这个 skill 不主张直接照抄 Claude Code 的表层形式，而是把它在这些场景下更强的机制，翻译成适合 Codex 的增强方案。

## What It Does

The skill helps translate Claude Code's strengths in vibe coding into Codex-native improvements, such as:
- `transcript durability`
- `tool-result repair`
- `deliverable result state machine`
- `aggregated tool views`
- `file freshness / restore`
- `top-level render policy`
- `worker continuity`
- `provider-aware capability gating`

Typical outputs include:
- prioritized upgrade roadmaps
- runtime specs
- comparison summaries
- implementation-oriented design notes
- reusable Codex-facing skill ideas

## When To Use It

Use it when you want to:
- compare Codex and Claude Code in long-session, high-feedback-loop workflows
- design runtime improvements for Codex itself
- turn product observations into concrete skill/spec/roadmap proposals
- reduce interruption, fragility, and noise in Codex-heavy workflows

Do not use it for:
- ordinary application feature work
- typical frontend/backend/script tasks
- business-repo implementation unrelated to Codex capabilities

## Usage

Call the skill in Codex App with prompts like:

```text
Use $codex-vibecoding-cc-enhanced to turn Claude Code's vibe coding advantages into Codex-native improvements.
```

```text
用 $codex-vibecoding-cc-enhanced 生成一份面向 vibe coding 的 Codex 提升优先级清单。
```

```text
用 $codex-vibecoding-cc-enhanced 设计 Codex 在长会话和高频工具调用下的运行时增强方案。
```

## Names

Repository name:

```text
codex-vibecoding-claudecode-enhanced
```

Canonical skill id:

```text
codex-vibecoding-cc-enhanced
```

Earlier drafts used the misspelled form:

```text
codex-vibecoding-cc-enhenced
```

If you are upgrading from an older local install, update both the folder name and any prompt references to the corrected `enhanced` spelling.

## Repository Layout

- `SKILL.md`: primary skill instructions
- `agents/openai.yaml`: display metadata and default prompt
- `references/vibe-coding-gaps.md`: key gaps and opportunities in vibe coding
- `references/upgrade-patterns.md`: suggested translation patterns for Codex-native improvements

## Status

- validated with the baseline `skill-creator` flow
- ready to be discovered and used in Codex App

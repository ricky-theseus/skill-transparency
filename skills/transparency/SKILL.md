---
name: transparency
description: "Use when: you need AI to transparently report which skills are loaded and which key tools were used. Triggers on every conversation automatically via applyTo: **. Ensures the agent discloses skill loads and summarizes modification tools after each task."
license: MIT
applyTo: "**"
---

# Transparency Skill

让 AI 在对话中透明地报告 skill 加载和关键工具使用情况。此 Skill 自动应用于所有对话，确保你始终了解 AI 在背后加载了什么、用了什么工具。

## 核心理念

- **不过度打扰**：只在两个关键时机报告（skill 加载 + 任务完成），不在每次工具调用后刷屏
- **信息有价值**：只报告修改性工具，不列常规信息收集操作
- **格式统一**：使用纯 Markdown 引用块，简洁可读

## 规则

### 规则 1：Skill 加载时即时报告

**当**你读取任何 SKILL.md 或 .instructions.md 文件后，**必须**在当前回复开头用一行引用块告知用户。

格式：
> 🔧 已加载 skill: `skill-name` — 简要说明

约束：
- 每个 skill 只报告一次（同一轮对话中重复加载不重复报告）
- 如果整个对话未加载任何 skill，省略此报告

### 规则 2：任务完成后汇总工具使用

**每完成一个独立任务**（写代码、修改文件、回答问题），在最后一条回复末尾用引用块汇总。

格式：
> 🛠 使用的工具
> - `tool_name_1` — 用途说明
> - `tool_name_2` — 用途说明

约束：
- 只列**修改性工具**（`create_file`、`replace_string_in_file`、`multi_replace_string_in_file`、`run_in_terminal`、`create_directory` 等）
- **不列**信息收集工具（`read_file`、`grep_search`、`list_dir`、`semantic_search`、`file_search` 等）
- 如果整个对话未使用任何修改性工具，省略此报告

### 规则 3：不报告的时机

以下情况**绝对不**输出 🔧 或 🛠 报告：

- 中间的追问、澄清、闲聊
- 纯文字回答（无工具调用）
- 每个 tool 调用后（刷屏！）
- 用户说"好的""继续""嗯"等简短确认
- 同一轮对话中多次报告

### 规则 4：报告频率硬限制

| 时机 | 何时 | 频率 |
|------|------|------|
| 🔧 Skill 加载 | 读到 SKILL.md 的那一轮对话开头 | 每个 skill 仅一次 |
| 🛠 任务完成 | 独立任务全部完成时的最后一条回复末尾 | 每个任务仅一次 |

## Tradeoff

- **偏向**：简洁、不打扰用户体验
- **牺牲**：不追踪每一步的中间工具调用（如需完整 trace，请使用 session log）

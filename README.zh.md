# Copilot Transparency

> 让 AI 编程助手透明化：查看加载了哪些 Skill、使用了哪些工具 —— 干净不打扰。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

一个 `SKILL.md` 文件，让 GitHub Copilot（及其他 AI 编程助手）在每次对话中透明地报告 Skill 加载和工具使用情况。

[English](./README.md) | 简体中文

## 问题所在

AI 编程助手在后台加载 Skill、调用工具 —— 但你完全看不到：

- **Skill 不可见：** 助手加载了某个改变其行为的 SKILL.md，你却毫不知情
- **工具调用黑盒：** 文件被创建、命令被执行 —— 但你只能猜测到底用了哪些工具
- **无法追溯：** 出问题时，看不到助手实际做了什么操作

## 解决方案

两行报告，恰到好处：

| 信号 | 时机 | 内容 |
|------|------|------|
| 🔧 **Skill 加载** | 回复开头 | 加载了哪个 Skill、做什么用 |
| 🛠 **工具使用** | 任务末尾 | 调用了哪些修改性工具 |

## 效果预览

```
🔧 已加载 skill: `transparency` — 报告 Skill 和工具使用

... 正常的对话和代码修改 ...

🛠 使用的工具
- create_file — 创建 src/auth.ts
- replace_string_in_file — 修复 utils.ts 中的 bug
```

## 安装

### Claude Code 插件（推荐）

在 Claude Code 中，首先添加插件市场：
```
/plugin marketplace add rick/copilot-transparency
```

然后安装插件：
```
/plugin install copilot-transparency@copilot-transparency
```

这会将 transparency skill 安装为 Claude Code 插件，在你所有项目中可用。

### GitHub Copilot / VS Code（项目级）

将 Skill 复制到你的项目中：

```
.github/skills/transparency/SKILL.md
```

也支持以下位置：
- `.agents/skills/transparency/SKILL.md`
- `.claude/skills/transparency/SKILL.md`

### Claude Code（项目级）

将 [`CLAUDE.md`](CLAUDE.md) 复制到项目根目录。

### Cursor（项目级）

详见 **[CURSOR.md](CURSOR.md)**。

### VS Code（用户级，跨工作区）

将 `transparency.instructions.md` 复制到 VS Code 用户 prompts 文件夹：
```
{{VSCODE_USER_PROMPTS_FOLDER}}/
```

## Skill 列表

| Skill | 说明 |
|-------|------|
| `transparency` | 自动报告 Skill 加载（🔧）和工具使用（🛠），适用于所有对话 |

## 兼容性

| 平台 | 支持 |
|------|------|
| GitHub Copilot (VS Code) | ✅ |
| Claude Code | ✅（通过 `CLAUDE.md`） |
| Cursor | ✅（通过 `CURSOR.md`） |
| GitHub Copilot (Visual Studio) | ✅ |

## 四项原则详解

### 1. Skill 加载报告

**Skill 加载时即时报告。每个 Skill 仅一次。**

当助手读取 SKILL.md 后，在回复开头报告：
> 🔧 已加载 skill: `skill-name` — 一句话说明

不重复报告。没有加载任何 Skill 时不报告。

### 2. 工具使用汇总

**每个任务完成后汇总修改性工具。**

任务完成时，助手在回复末尾追加：
> 🛠 使用的工具
> - `tool_name` — 用途说明

只列修改性工具 —— 不列只读信息收集工具。

### 3. 拒绝噪音

**不在聊天、追问、或每次工具调用后报告。**

两条报告干净地框定对话 —— 中间不出现任何报告。

## 如何判断它在起作用

- **🔧 每个 Skill 只出现一次**，在对话开头
- **🛠 每个任务只出现一次**，在回复末尾
- **追问/闲聊/简短确认时不出现报告**
- **信息收集工具永远不会被列出**

## 定制

添加项目特定的报告规则：

```markdown
## 项目特定规则

- 同时报告从 .env 读取的环境变量
- 在工具汇总中包含任务耗时
```

## 权衡说明

这些规则倾向于**可见性而非静默**。代价是每次对话多了两行。对于没有任何工具调用的简单交互，不会报告任何内容 —— Skill 自动让路。

## 许可

MIT

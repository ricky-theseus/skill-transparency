# copilot-transparency

> 让 GitHub Copilot 对话中的 AI 透明地报告 Skill 加载和工具使用情况

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

当你在 VS Code 中使用 GitHub Copilot 进行对话式编程时，AI 可能会在后台加载各种 Skill（技能）并使用多种工具。`copilot-transparency` 让你始终了解 AI 在背后做了什么——但以简洁、不打扰的方式。

## 效果预览

```
🔧 已加载 skill: `transparency` — 自动报告 skill 和工具使用

... 对话内容 ...

🛠 使用的工具
- create_file — 创建 SKILL.md
- replace_string_in_file — 修改配置文件
```

## 安装

### VS Code / GitHub Copilot（工作区级）

将此仓库克隆到你的项目，或将 `skills/transparency/` 文件夹复制到项目中的以下任一位置：

```
.github/skills/transparency/SKILL.md
.agents/skills/transparency/SKILL.md
.claude/skills/transparency/SKILL.md
```

### VS Code（用户级，跨工作区）

将 `transparency.instructions.md`（同目录下）复制到：

```
{{VSCODE_USER_PROMPTS_FOLDER}}/
```

> 注意：用户级部署使用 `.instructions.md` 格式而非 `SKILL.md`。

## Skill 列表

| Skill | 说明 |
|-------|------|
| `transparency` | 自动报告 AI 加载了哪些 Skill、使用了哪些关键修改工具 |

## 兼容性

| 平台 | 支持 |
|------|------|
| GitHub Copilot (VS Code) | ✅ |
| GitHub Copilot (Visual Studio) | ✅ |
| Claude Code | ✅ (`.claude/skills/`) |
| Cursor | ✅ (`.cursor/skills/`) |

## 项目结构

```
copilot-transparency/
├── skills/
│   └── transparency/
│       └── SKILL.md       # Skill 定义
├── README.md
├── EXAMPLES.md
└── LICENSE
```

## 设计理念

- **一个 Skill 只做一件事**：透明报告
- **自动生效**：`applyTo: "**"` 确保在所有对话中生效
- **简洁不打扰**：只在两个时机报告，不刷屏

## 许可证

MIT © 2025

## 贡献

欢迎提交 Issue 和 PR！

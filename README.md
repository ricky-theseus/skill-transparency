# Copilot Transparency

> Make AI coding agents transparent: see which skills are loaded and which tools are used — without noise.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A single `SKILL.md` that makes GitHub Copilot (and other AI coding agents) transparently report skill loads and tool usage in every conversation.

English | [简体中文](./README.zh.md)

## The Problems

AI coding agents load skills and use tools behind the scenes — but you never see it:

- **Hidden skills:** The agent loads a SKILL.md that changes its behavior, but you don't know it happened.
- **Invisible tool calls:** Files get created, commands run — but you have to guess which tools were used.
- **No accountability:** When something goes wrong, there's no trace of what the agent actually did.

## The Solution

Two report lines, in the right places:

| Signal | When | What |
|--------|------|------|
| 🔧 **Skill Loaded** | Start of reply | Which skill was loaded and why |
| 🛠 **Tools Used** | End of task | Which modification tools were called |

## How It Looks

```
🔧 Loaded skill: `transparency` — report skill loads and tool usage

... normal conversation with code changes ...

🛠 Tools used
- create_file — created src/auth.ts
- replace_string_in_file — fixed bug in utils.ts
```

## Install

### Claude Code Plugin (recommended)

From within Claude Code, first add the marketplace:
```
/plugin marketplace add rick/copilot-transparency
```

Then install the plugin:
```
/plugin install copilot-transparency@copilot-transparency
```

This installs the transparency skill as a Claude Code plugin, available across all your projects.

### GitHub Copilot / VS Code (project-level)

Copy the skill into your project:

```
.github/skills/transparency/SKILL.md
```

Or use any supported location:
- `.agents/skills/transparency/SKILL.md`
- `.claude/skills/transparency/SKILL.md`

### Claude Code (project-level)

Copy [`CLAUDE.md`](CLAUDE.md) into your project root.

### Cursor (project-level)

See **[CURSOR.md](CURSOR.md)** for setup instructions.

### VS Code (user-level, all workspaces)

Copy `transparency.instructions.md` into your VS Code user prompts folder:
```
{{VSCODE_USER_PROMPTS_FOLDER}}/
```

## Skill List

| Skill | Description |
|-------|-------------|
| `transparency` | Auto-reports skill loads (🔧) and tool usage (🛠) in every conversation |

## Compatibility

| Platform | Support |
|----------|---------|
| GitHub Copilot (VS Code) | ✅ |
| Claude Code | ✅ (via `CLAUDE.md`) |
| Cursor | ✅ (via `CURSOR.md`) |
| GitHub Copilot (Visual Studio) | ✅ |

## The Principles in Detail

### 1. Skill Load Reports

**Announce skills as they load. Once per skill.**

When the agent reads a SKILL.md, it starts its reply with:
> 🔧 Loaded skill: `skill-name` — one-line description

No duplicate reports. No reports if nothing loaded.

### 2. Tool Summaries

**Summarize modification tools after each task.**

When a task completes, the agent adds:
> 🛠 Tools used
> - `tool_name` — what it did

Only modification tools — not read-only information gathering.

### 3. No Noise

**Don't report during chat, follow-ups, or after every single tool call.**

The two reports bracket the conversation cleanly — nothing in between.

## How to Know It's Working

- **🔧 appears exactly once per skill** at the start of conversations
- **🛠 appears once per task** at the end of replies
- **No reports during** follow-ups, small talk, or short acknowledgements
- **Information-gathering tools are never listed**

## Customization

Add project-specific reporting rules:

```markdown
## Project-Specific

- Also report when environment variables are read from .env
- Include task duration in the tools summary
```

## Tradeoff Note

These guidelines bias toward **visibility over silence**. Two lines per conversation is the cost. For trivial one-liner interactions with no tool calls, nothing is reported — the skill stays out of the way.

## License

MIT

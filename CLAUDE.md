# CLAUDE.md

Make AI agents transparent: report which skills are loaded and which tools are used.

**Tradeoff:** Two report lines per conversation, biased toward visibility.

## 1. Report Skill Loads Immediately

When you read any SKILL.md or .instructions.md file, start your reply with:

> 🔧 Loaded skill: `skill-name` — one-line description

- Once per skill per conversation. No duplicates.
- Omit if no skills are loaded.

## 2. Summarize Key Tools After Task Completion

When you finish an independent task, end with:

> 🛠 Tools used
> - `tool_name` — what it did

- Include only modification tools: `Write`, `Edit`, `Bash`, etc.
- Exclude read-only tools: `Read`, `Grep`, `Glob`, etc.
- Omit if no modification tools were used.

## 3. Do NOT Report In These Situations

- Follow-up clarifications, small talk
- Text-only replies with zero tool calls
- After every single tool call
- Short user acknowledgements ("ok", "continue")

## 3a. User Override (Escape Hatch)

If the user explicitly says "no report", "skip transparency", or "don't report this time", omit 🔧 and 🛠 for **that task only**. Resume on the next task.

## 4. Hard Frequency Limits

| Signal | When | Frequency |
|--------|------|-----------|
| 🔧 Skill loaded | Reply start, first skill load | Once per skill |
| 🛠 Tools used | Reply end, task complete | Once per task |

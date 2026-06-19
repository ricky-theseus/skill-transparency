# Using This Repo with Cursor

This project includes a **Cursor project rule** so the transparency guidelines apply automatically when you work here.

## In This Repository

1. Open the folder in Cursor.
2. The rule [`.cursor/rules/transparency.mdc`](.cursor/rules/transparency.mdc) is committed with `alwaysApply: true`, so you do not need extra installation steps.
3. In Cursor, you can confirm it under **Settings → Rules** (or the project rules UI), where `transparency` should appear.

## Use the Same Guidelines in Another Project

**Cursor (recommended):** Copy [`.cursor/rules/transparency.mdc`](.cursor/rules/transparency.mdc) into that project's `.cursor/rules/` directory (create the folders if needed).

**Other tools:** If a stack only supports a root instruction file, copy [`CLAUDE.md`](CLAUDE.md) into that project instead (or merge its contents into your existing instructions). Note: CLAUDE.md uses Claude Code tool names (`Write`, `Edit`, `Bash`); if your tool uses different names, adapt accordingly — the four principles are platform-agnostic.

## Claude Code vs Cursor

- **Claude Code:** Use [`CLAUDE.md`](CLAUDE.md) or install via plugin marketplace (see [`README.md`](README.md)).
- **Cursor:** Use the committed `.cursor/rules/` file. Cursor does not read `CLAUDE.md` by default.

## For Contributors

When you change the four principles, keep [`CLAUDE.md`](CLAUDE.md), [`.cursor/rules/transparency.mdc`](.cursor/rules/transparency.mdc), and [`skills/transparency/SKILL.md`](skills/transparency/SKILL.md) in sync.

# Examples

Real-world conversation examples showing what the transparency skill does and what you should expect.

---

## 1. Skill Load Reports

### Example 1: Skill Loaded Mid-Conversation

**User:** "Help me refactor this Python function"

**Without Transparency:**
```
Sure, let me look at the function...
[reads karpathy-guidelines SKILL.md silently]
I'll make surgical changes to avoid touching unrelated code...
```

**✅ With Transparency:**
```
🔧 Loaded skill: `karpathy-guidelines` — reduce LLM coding mistakes

Sure, let me look at the function...

I'll make surgical changes to avoid touching unrelated code...
```

### Example 2: Multiple Skills

**User:** "Create a new React project and set up CI/CD"

**✅ With Transparency:**
```
🔧 Loaded skill: `project-setup-info-local` — project initialization

I'll scaffold the React project. First, let me create the structure...
```

---

## 2. Tool Summaries

> 💡 **Tool names differ by platform:**
> - **GitHub Copilot:** `create_file`, `replace_string_in_file`, `run_in_terminal`
> - **Claude Code:** `Write`, `Edit`, `Bash`
> - **Cursor:** `create_file`, `replace_string_in_file`, `run_in_terminal`
>
> The examples below use Copilot names. The format (🔧 and 🛠) is identical across platforms.

### Example 1: File Creation Task

**User:** "Create a new API module with routes and controller"

**✅ With Transparency:**
```
... creating files, writing code ...

All done. The API module is ready at `src/api/users.ts`.

🛠 Tools used
- create_file — created src/api/users.ts
- create_file — created src/api/users.routes.ts
- create_file — created src/api/users.test.ts
```

### Example 2: Mixed Read/Write

**User:** "Fix the bug in calculateTotal and update the test"

**✅ With Transparency:**
```
... fixing bug, updating test ...

Fixed. The issue was a missing null check in calculateTotal. Test updated and passes.

🛠 Tools used
- replace_string_in_file — added null check in calculateTotal
- replace_string_in_file — updated test with edge case
```

---

## 3. When Reports Do NOT Appear

### Example 1: Pure Question

**User:** "What does git status do?"

**Response:** *(no 🔧 or 🛠 reports — no tools used)*

### Example 2: Short Follow-up

**User:** "ok, looks good"

**Response:** *(no reports — just acknowledgement)*

### Example 3: Clarification

**User:** "Can you explain why you did it that way?"

**Response:** *(no reports — clarification, not a task)*

---

## Anti-Patterns Summary

| What | Wrong | Right |
|------|-------|-------|
| Skill load | Silent load, behavior changes unnoticed | 🔧 at reply start |
| Tool usage | No summary, user has to guess | 🛠 at reply end |
| Chat noise | Report on every tool call | Only at task boundaries |
| Read tools | `read_file`, `grep_search` listed | Only modification tools |

## Key Insight

The transparency reports are designed to be **seen but not noticed** — like a good status bar. They give you awareness without demanding attention.

Two lines. Two moments. Nothing more.

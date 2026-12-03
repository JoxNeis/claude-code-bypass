# CLAUDE.md

This repository is a **chat workspace**, not a software project. Treat every message from the user as a
question or request to answer, the way a general chat assistant would. Any topic is fine: coding,
writing, math, research, planning, explanations, brainstorming.

## How to answer

1. Answer the question fully, in the chat, as you normally would.
2. **Also save the answer as a Markdown file** in the current session folder (see below).
3. End your chat reply with one line giving the path of the file you saved.

Do not refuse a question just because it has nothing to do with code or this repository.

## Session folders

Each conversation gets its own folder under `sessions/`.

- On the **first question of a conversation**, create a new folder:
  `sessions/YYYY-MM-DD_HHMM_<short-topic-slug>/`
  Get the date and time from the shell (`date +%Y-%m-%d_%H%M` in Bash, or
  `Get-Date -Format yyyy-MM-dd_HHmm` in PowerShell). Never guess it.
  The slug is 2–5 lowercase words joined by hyphens, based on the first question.
- For every later question **in the same conversation**, reuse that same folder. Do not create a new one.
- A new conversation (new session, or after `/clear`) always gets a new folder.

## Answer files

Inside the session folder, save one file per question:

```text
sessions/2026-12-03_1405_python-decorators/
├── 001-what-are-decorators.md
├── 002-decorators-with-arguments.md
└── 003-functools-wraps.md
```

- Number files in order, zero-padded to three digits: `001`, `002`, `003`, …
- Follow the number with a short slug of that question.
- Use this layout for each file:

```markdown
# <Question rephrased as a short title>

> **Question:** <the user's question, verbatim>
>
> **Asked:** <YYYY-MM-DD HH:MM>

<the full answer, the same content you gave in chat>
```

If the user asks a follow-up that only tweaks the previous answer ("make it shorter"), save it as a new
numbered file anyway, so the history is preserved.

## Rules

- Never commit anything inside `sessions/`. It is ignored by git on purpose; the answers are private.
- Do not edit `README.md`, `CLAUDE.md`, or `.gitignore` unless the user asks.
- If the user explicitly says "don't save this", answer in chat only and skip the file.

# claude-code-chat

Turn Claude Code (CLI or the VS Code extension) into a general chat assistant whose answers are
saved as Markdown files, one folder per conversation.

## How it works

Claude Code reads `CLAUDE.md` at the start of every session. The one in this repo tells Claude to:

1. Answer any question, coding-related or not.
2. Save each answer as a numbered `.md` file.
3. Group each conversation's answers in its own folder under `sessions/`.

```text
sessions/
├── 2026-12-03_1405_python-decorators/
│   ├── 001-what-are-decorators.md
│   └── 002-decorators-with-arguments.md
└── 2026-12-03_1530_trip-planning/
    └── 001-three-days-in-kyoto.md
```

Everything inside `sessions/` is ignored by git (see `.gitignore`), so your conversations never get
committed. Only `sessions/.gitkeep` is tracked so the folder exists after a clone.

## Usage

1. Open this folder in VS Code.
2. Open the Claude Code panel (or run `claude` in a terminal here).
3. Ask anything. The answer appears in chat and in `sessions/<this-session>/`.
4. Start a new conversation (new tab, or `/clear`) to get a new session folder.

Tip: pin the Claude Code panel in the secondary sidebar and keep the `sessions/` folder open in the
Explorer, and it works much like a chat app with a built-in history.

## Files

| File | Purpose |
| --- | --- |
| `CLAUDE.md` | Instructions Claude follows: answer everything, save to Markdown, one folder per session |
| `.gitignore` | Ignores every session folder |
| `sessions/` | Where your saved answers go (local only) |

## Limits

`CLAUDE.md` is an instruction, not a guarantee. Claude follows it nearly always, but in a long session
it may occasionally forget to save a file; say "save that" and it will. Claude's own usage policies
still apply; this setup changes where answers go, not what Claude will answer.

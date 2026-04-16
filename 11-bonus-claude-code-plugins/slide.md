# Claude Code Plugins & Hooks

> Hooks are automation triggers — bash commands that run automatically when Claude does things, like auto-linting after every edit.

## Key Points

### What Are Hooks?

Hooks are shell commands that execute automatically at specific points in Claude's workflow:

| Hook Event | When It Fires | Example Use |
|-----------|---------------|-------------|
| `afterEdit` | After Claude edits a file | Run formatter, linter |
| `afterCommand` | After Claude runs a command | Log activity |
| `beforeSend` | Before Claude sends a message | Validate output |
| `afterSend` | After Claude responds | Notify, log |

### Why Hooks Matter

- **Enforce quality** — auto-run `mypy`, `ruff`, or `pytest` after every code change
- **Stay informed** — get notifications or logs of what Claude is doing
- **Guard rails** — prevent certain actions or validate outputs

### Configuration

Hooks live in `.claude/settings.json` (project) or `~/.claude/settings.json` (global):

```json
{
  "hooks": {
    "afterEdit": [
      {
        "command": "mypy . --ignore-missing-imports",
        "description": "Type-check after edits"
      }
    ]
  }
}
```

## Demo

**Goal:** Set up a hook that automatically checks your code after every Claude edit.

**For Python projects (e.g., RAG MCP):**

```
Set up a hook in .claude/settings.json that runs `mypy . --ignore-missing-imports` after you edit any Python file. This way I get immediate feedback if you introduce type errors.
```

**For Node/TypeScript projects (e.g., stock dashboard):**

```
Set up a hook in .claude/settings.json that runs `npx tsc --noEmit` after you edit any TypeScript file. This way I get immediate feedback on type errors.
```

Then ask Claude to add a feature to your project. Watch the hook fire automatically after the edit.

**What to watch for:** After Claude edits a file, the hook runs automatically. If there's a type error, you'll see it immediately — and you can tell Claude to fix it.

## Notes

- Hooks run in your shell environment — they have access to everything you do
- Keep hook commands fast — they run synchronously and block Claude's workflow
- Use `.claude/settings.local.json` for personal hooks that shouldn't be shared with the team
- You can configure hooks through Claude itself: "Set up a hook that runs X after Y"

# Context Best Practices

> Claude is only as good as the context you give it — CLAUDE.md is the single highest-leverage tool for new users.

## Key Points

- Claude Code's effectiveness is **directly proportional** to the context you provide
- **CLAUDE.md** at your project root is auto-loaded every session — think of it as a README for Claude
- **Hierarchical CLAUDE.md** — subdirectory files for subsystem-specific rules
- **`~/.claude/CLAUDE.md`** — global personal preferences across all projects

### Where CLAUDE.md Files Live

| Location | Scope | Example Use |
|----------|-------|-------------|
| `./CLAUDE.md` | This project | "Use Rich tables for output" |
| `./src/CLAUDE.md` | Subdirectory | "This module handles API calls" |
| `~/.claude/CLAUDE.md` | All projects | "I prefer type hints on all functions" |

## Demo

**Goal:** Create a CLAUDE.md and watch Claude follow its rules without being reminded.

**Step 1 — Create a CLAUDE.md in your project root:**

Create a file called `CLAUDE.md` with conventions for your project. Here are examples depending on what you built:

**If you built the stock dashboard:**
```markdown
# Stock Dashboard — Project Conventions

- Use shadcn/ui components for all UI elements
- All chart components must use the dotted line style (strokeDasharray="4 4")
- Format all monetary values as $X,XXX.XX (with comma separators)
- API routes return { error: string } with appropriate status codes on failure
- Cache API responses to stay within free tier rate limits
```

**If you built the RAG MCP:**
```markdown
# RAG MCP — Project Conventions

- Use type hints on all function signatures
- All MCP tool responses should include a count of results returned
- Log all ingestion operations with source, chunk count, and timestamp
- Error messages should be user-friendly — no raw stack traces
- Use async functions for any I/O operations
```

**Step 2 — Ask Claude to add a new feature** (without mentioning any conventions):

```
Add a new feature to the project.
```

(Pick something relevant — a new view, a new MCP tool, a new command. The specifics don't matter.)

**What to watch for:** Claude follows every convention in CLAUDE.md — formatting, error handling, patterns — without you mentioning any of them. That's the power of persistent context.

## Notes

- CLAUDE.md is plain markdown — keep it concise and actionable
- Bad: "Try to write good code" (vague)
- Good: "Use Rich tables for tabular output" (specific, verifiable)
- You can update CLAUDE.md anytime — changes take effect next session (or immediately if you tell Claude to re-read it)

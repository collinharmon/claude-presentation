# Bonus: Memory & Project Context

> Claude Code can remember things across sessions — user preferences, project decisions, and lessons learned.

## Key Points

### Memory System

Claude Code has a persistent, file-based memory system at `~/.claude/projects/<project>/memory/`. It stores:

| Type | What It Captures | Example |
|------|-----------------|---------|
| **User** | Your role, preferences, expertise | "Senior Python dev, prefers type hints" |
| **Feedback** | Corrections and confirmed approaches | "Don't mock the database in integration tests" |
| **Project** | Ongoing work, decisions, context | "Auth rewrite driven by compliance, not tech debt" |
| **Reference** | Pointers to external resources | "Bugs tracked in Linear project INGEST" |

### How It Works

- Claude builds memory automatically over time as you work
- You can explicitly ask Claude to remember something: "Remember that we use pytest, not unittest"
- Memories persist across sessions — start a new conversation and Claude already knows your preferences
- Stored as markdown files with frontmatter metadata

## Demo

**Try it:**

```
Remember that I prefer Rich tables for all CLI output and that our team uses conventional commits.
```

Start a new session later and ask Claude to make a change — it will follow those preferences without being reminded.

## Notes

- Memory is different from CLAUDE.md: memory is things Claude learns *about you*, CLAUDE.md is instructions *you write for Claude*
- You can ask Claude to forget something too: "Forget that preference about Rich tables"
- Memory files live in `~/.claude/projects/` organized by project

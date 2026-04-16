# Skills

> Reusable prompt templates you trigger on demand — think of them as macros for Claude.

## Key Points

### Three Layers of Claude Code Customization

| Layer | What | How It Works | Analogy |
|-------|------|-------------|---------|
| **CLAUDE.md** | Passive context | Auto-loaded every session | A README for Claude |
| **Skills** | Active behavior | Invoked on demand via `/skill-name` | A macro or script |
| **MCPs** | External capabilities | Tool servers Claude can call | A plugin or extension |

### What Are Skills?

- Markdown files stored in `.claude/skills/`
- Triggered with `/skill-name` from the REPL
- Great for multi-step workflows you repeat often
- Can include structured prompts, templates, and instructions
- Project-specific (in `.claude/skills/`) or global (in `~/.claude/skills/`)

Think of the skill as the "recipe" and Claude as the "chef" — the skill defines what to do, Claude figures out how. Skills can reference CLAUDE.md conventions — they work together.

> See the companion file `CLAUDE.md-vs-skills.md` in this folder for a detailed comparison of CLAUDE.md vs Skills.

## Demo

**Goal:** Create a custom skill for your project.

**Step 1 — Create the skill directory:**

```bash
mkdir -p .claude/skills
```

**Step 2 — Create a skill.** Pick the example that matches your project:

**If you built the stock dashboard** — create `.claude/skills/daily-briefing.md`:

```markdown
---
name: daily-briefing
description: Generate a morning briefing for all watchlist stocks
---

# Daily Briefing Skill

Read the watchlist from the local JSON storage file.
For each stock in the watchlist:
1. Fetch the current quote (price, change, volume)
2. Fetch 5-day price history
3. Note any significant moves (>2% change)

Format the output as a morning briefing with:
- Header with today's date
- Table of all watchlist stocks with current prices and daily change
- "Movers" section highlighting any stocks with significant changes
```

**If you built the RAG MCP** — create `.claude/skills/knowledge-report.md`:

```markdown
---
name: knowledge-report
description: Generate a summary report of all ingested knowledge collections
---

# Knowledge Report Skill

1. Call list_collections to get all collections
2. For each collection, call list_documents to get document details
3. Produce a formatted report showing:
   - Collection name and total document/chunk counts
   - Each document's label, source, and ingestion date
   - Total storage summary across all collections
4. Flag any collections that haven't been updated in over 30 days
```

**Step 3 — Use the skill:**

```
/daily-briefing
```
or
```
/knowledge-report
```

**What to watch for:** The skill acts as a reusable prompt — Claude follows the structured instructions every time you invoke it, producing consistent output.

## Notes

- Skills are just markdown — easy to write, easy to share with your team
- You can iterate on a skill the same way you'd iterate on a prompt
- Common skill ideas: `/deploy`, `/test-suite`, `/generate-report`, `/code-review`

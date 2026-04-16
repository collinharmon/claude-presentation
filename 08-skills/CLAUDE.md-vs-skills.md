# CLAUDE.md vs Skills — When to Use Which

## CLAUDE.md

- **What it is:** A markdown file at the root of your project (or in `~/.claude/`) that Claude Code reads automatically at the start of every session.
- **Purpose:** Persistent project-level instructions, conventions, and context that should always be in scope.
- **Scope:** Global (user-level) or per-project. Always loaded — no opt-in needed.
- **Best for:**
  - Coding conventions and style rules
  - Project architecture notes
  - "Always do X" / "Never do Y" guardrails
  - Links to key files or external resources
  - Team-specific workflows

## Skills

- **What they are:** Markdown files that define reusable, invocable prompt templates (triggered via `/skill-name`).
- **Purpose:** Encapsulate a specific workflow or task that the user triggers on demand.
- **Scope:** On-demand — only loaded when explicitly invoked.
- **Best for:**
  - Multi-step workflows (e.g., `/commit`, `/review-pr`)
  - Tasks with a repeatable structure
  - Wrapping tool sequences into a single command
  - Sharing reusable prompts across projects

## Key Differences

| | CLAUDE.md | Skills |
|---|---|---|
| Loaded | Automatically, every session | On demand (`/skill-name`) |
| Format | Free-form markdown | Structured with frontmatter |
| Role | Passive context | Active behavior |
| Analogy | A README for Claude | A macro / script for Claude |

## When They Work Together

CLAUDE.md can reference skills ("use `/commit` when committing") and skills can assume CLAUDE.md context is present. Think of CLAUDE.md as the **environment** and skills as the **actions** within that environment.

## Rule of Thumb

- If Claude should **always know it** → put it in CLAUDE.md
- If Claude should **do it on command** → make it a skill

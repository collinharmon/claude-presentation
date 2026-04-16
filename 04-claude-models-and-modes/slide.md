# Claude Models and Modes

> Pick the right model for the job, and know when to let Claude drive vs. when to have it plan first.

## Key Points

### Models

| Model | ID | Strength | When to Use | Cost |
|-------|----|----------|-------------|------|
| **Opus 4.6** | `claude-opus-4-6` | Deepest reasoning, most capable | Complex multi-file refactors, architecture decisions | $$$ |
| **Sonnet 4.6** | `claude-sonnet-4-6` | Best balance of speed + quality | Day-to-day coding, default choice | $$ |
| **Haiku 4.5** | `claude-haiku-4-5` | Fastest, cheapest | Quick questions, simple edits, lookups | $ |

**Practical advice:** Start with **Sonnet** for everything. Reach for Opus when you need heavy reasoning. Use Haiku when you just need a quick answer.

### Modes

| Mode | Toggle | What Claude Can Do |
|------|--------|-------------------|
| **Normal** | Default | Read files, write files, run commands — full access |
| **Plan** | `Shift+Tab` | Read-only — explores your code and produces a plan, no edits |

Plan mode is your "think before you build" switch. Toggle it with `Shift+Tab` and Claude becomes read-only — it explores your code, asks clarifying questions, and produces a structured plan (which files to create/modify, what approach to take) without touching anything. Review the plan, push back if needed, then switch back to normal mode and say "execute the plan." Use it for complex tasks, unfamiliar codebases, or anytime you want to vet the strategy before committing to it.

### Roles

Roles let you set a persistent persona or behavior for Claude using the `/role` command. Think of it as a quick way to steer how Claude approaches your work.

| Role | What It Does |
|------|-------------|
| **Default** | General-purpose coding assistant |
| **Code reviewer** | Focus on reviewing code for bugs, style, and best practices |
| **Architect** | Think at a higher level — system design, tradeoffs, patterns |
| **Mentor** | Explain things in detail, teach as it works |
| Custom | Define your own with a description |

**Example:** `/role You have deep expertise in Python type systems and clean architecture — apply that lens to all code you write and review`

**Pro tip:** Frame roles as **context and expertise**, not roleplay. Claude responds much better to "you have deep expertise in X, apply that lens" than "pretend you are an X."

| Better | Worse |
|--------|-------|
| "You have deep expertise in geotechnical engineering, apply that lens" | "Pretend you are a geotechnical engineer" |
| "You are a security-focused reviewer — flag any OWASP top 10 risks" | "Act like a hacker" |

Roles persist for the session — everything Claude does will be shaped by the role until you change it or start a new session.

## Demo

**Goal:** See how to switch models and understand the speed/quality tradeoff.

**Steps:**
1. In the Claude Code REPL, type `/model`
2. Switch to **Haiku** — ask: `What is a Python virtual environment?`
3. Note how fast the response is
4. Switch to **Sonnet** — ask the same question
5. Compare: Sonnet's answer will be more thorough, but took a bit longer
6. Switch back to **Sonnet** for the rest of the workshop

**What to watch for:** The model indicator in your prompt changes when you switch. Speed difference is noticeable — Haiku is near-instant for simple questions.

## Notes

- You can also set the model when launching: `claude --model claude-sonnet-4-6`
- `/cost` will show you the running cost — try it after switching models to see the price difference
- In VS Code, you can change the default model in settings

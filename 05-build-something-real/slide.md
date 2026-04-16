# Build Something Real

> This is where it gets fun — pick a project, give Claude a prompt, and watch it build a full application from scratch.

## Key Points

- Everything before this was setup — now we **build**
- You'll go from an empty directory to a working application in minutes
- Pick one of the two prepared projects below, **or bring your own idea**
- The goal is to experience how Claude Code scaffolds real projects: choosing dependencies, creating file structure, writing runnable code

## Choose Your Project

### Option A: RAG MCP Server (Recommended for learning MCPs)

Build a Retrieval-Augmented Generation system as an MCP server — lets you ingest PDFs, websites, and text, then search them semantically from Claude Code.

**Why this one:** Introduces you to MCPs (Model Context Protocol) hands-on. You'll build a tool that extends Claude's capabilities, which is one of the most powerful concepts in the Claude Code ecosystem. This isn't just a toy example — Kevin has already been using this exact RAG MCP in practice to ingest and query Santa Cruz county policy and codes, and it's been a game-changer for his workflow.

**What you'll need:** Python 3.11+, an OpenAI API key (for embeddings)

**Setup:**
```bash
mkdir rag-mcp && cd rag-mcp
claude
```

**Prompt:** See `prompts/rag-mcp/setup-rag-mcp.md` — copy the full prompt below the line and paste it into Claude Code.

**What you'll get:** A working MCP server with tools to ingest PDFs/webpages/text, semantic search, collection management, and a system architecture diagram.

**Example of what this looks like in practice:** After ingesting Santa Cruz county codes, you could ask Claude:

> "For a proposed new development in Santa Cruz county, what are the primary code restrictions for where the applicant is allowed to place a septic system that could make or break the development being possible?"

Claude searches your ingested documents, pulls the relevant code sections, and gives you a grounded answer with citations — no hallucination, no guessing.

---

### Option B: Stock Dashboard App (Recommended for seeing scale)

Build a full stock analysis dashboard with a Next.js frontend and Express backend — multiple views, technical indicators, real-time quotes.

**Why this one:** Shows just how large and complex of an app Claude can build in a short time. Multi-view UI, backend API proxy, charting, state management — all from a detailed prompt.

**What you'll need:** Node.js 18+, free API keys from Alpha Vantage and Finnhub

**UI Design tip:** Before building, check out **https://21st.dev/home** — it's a library of polished, copy-pasteable UI components and design patterns. Browse it, find a chart or dashboard style you like, and grab the prompt. Feed it to Claude alongside your project prompt so the output looks polished from the start. Great trick for any frontend project.

**Setup:**
```bash
npx create-next-app@latest stock-dashboard
cd stock-dashboard
claude
```

**Prompt:** See `prompts/stock/STOCK_DASHBOARD_PROMPT.md` — this is a planning-mode prompt. Toggle plan mode on (`Shift+Tab`), paste it, review the plan, then switch back to normal mode and say "Execute the plan."

**What you'll get:** A multi-view stock dashboard with watchlist, multi-stock comparison, deep dive analysis, technical indicators, and sector performance views.

---

### Option C: Your Own Idea

Have something you've been wanting to build? Go for it. The best way to learn Claude Code is to use it on something you actually care about.

**Tips for writing a good prompt:**
- Be specific about the tech stack you want
- Describe the features clearly, but let Claude make architectural decisions
- Include what you do NOT want (keeps Claude focused)

**Not sure where to start?** Use plan mode (`Shift+Tab`) — describe your idea in plain English and let Claude help you shape it into a concrete plan before writing any code. You can go back and forth refining the plan until it feels right, then switch back to normal mode and say "Execute the plan."

## What to Watch For

Regardless of which project you pick:

- **Claude creates multiple files** — not one giant script, but a real project structure
- **It picks reasonable dependencies** and installs them
- **The code actually runs** on the first try (usually)
- **It handles edge cases** you didn't mention (error handling, validation, etc.)
- **If something breaks**, just paste the error — watch Claude debug and fix it

## Notes

- Don't stress about picking the "right" project — you can always build the other one later
- If you get stuck, just tell Claude what went wrong in plain English
- We'll use whatever you build here as the foundation for the rest of the workshop (context, plan mode, slash commands, etc.)

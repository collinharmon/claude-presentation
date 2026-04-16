# MCPs (Model Context Protocol)

> MCPs are external tool servers that give Claude new capabilities — web search, database access, APIs, and anything else you can build.

## Key Points

### What Are MCPs?

- External servers that expose tools to Claude via the Model Context Protocol
- Claude calls them like any other tool — but the capability lives outside Claude Code
- Examples: web search, database queries, API calls, file operations
- Installed with `claude mcp add` or configured in `.claude/settings.json`

### Off-the-Shelf MCPs

Pre-built MCP servers for common services. Install and go.

| MCP | What It Gives Claude | Install |
|-----|---------------------|---------|
| **Brave Search** | Web search capability | `claude mcp add brave-search` |
| **GitHub** | Issue/PR management | `claude mcp add github` |
| **Filesystem** | Extended file operations | `claude mcp add filesystem` |
| **PostgreSQL** | Database queries | `claude mcp add postgres` |
| **Memory** | Persistent memory across sessions | `claude mcp add memory` |

### Custom MCPs

You write a server that exposes tools to Claude. Use when:
- You need Claude to interact with an internal API
- No off-the-shelf MCP exists for your service
- You want Claude to have project-specific capabilities

### When to Use Which

| Situation | Choice |
|-----------|--------|
| Need web search? | Off-the-shelf (Brave Search) |
| Need GitHub integration? | Off-the-shelf (GitHub MCP) |
| Need to query your company's internal API? | Custom MCP |
| Need to interact with a niche service? | Custom MCP |

### Configuration

MCPs are configured in `.claude/settings.json`:

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-brave-search"],
      "env": {
        "BRAVE_API_KEY": "your-key-here"
      }
    }
  }
}
```

## Demo

**Goal:** Add web search capability to Claude and use it with your project.

**Step 1 — Add a web search MCP:**

```bash
claude mcp add brave-search
```

(You'll need a Brave Search API key — free tier available at https://brave.com/search/api/)

**Step 2 — Use it with whatever you built:**

If you built the stock dashboard:
```
Search for recent news about AAPL and tell me if there's anything that might affect the stock price this week. Incorporate what you find into the deep dive view.
```

If you built the RAG MCP:
```
Search the web for the latest Santa Cruz county zoning ordinance updates from 2024-2025 and summarize what changed. Then ingest the most relevant page into my "santa-cruz" collection.
```

**What to watch for:** Before the MCP, Claude could only work with local files and APIs in your code. Now it can actively search the web for information — a fundamentally new capability.

**Step 3 (if time) — Discuss custom MCP ideas:**

What would a custom MCP look like for your project?
- Stock dashboard: SEC filings MCP, brokerage API MCP, earnings calendar MCP
- RAG MCP: auto-ingest MCP that monitors a folder for new PDFs, webhook MCP that triggers re-ingestion on document updates

## Notes

- MCP servers run as separate processes — Claude communicates with them via the MCP protocol
- You can have multiple MCPs active at once
- Be mindful of API keys and rate limits when using MCPs
- The MCP ecosystem is growing fast — check https://github.com/modelcontextprotocol for the latest
- If you built the RAG MCP in slide 05, you've already built a custom MCP!

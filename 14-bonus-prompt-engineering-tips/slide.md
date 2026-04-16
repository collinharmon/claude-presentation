# Bonus: Prompt Engineering for Claude Code

> The quality of what Claude produces is directly proportional to the quality of what you ask for.

## Key Points

### Structure Matters

A well-structured prompt isn't just about being verbose — it's about being **precise and organized**.

**Weak prompt:**
```
Make me a dashboard
```

**Strong prompt:**
```
Build a stock dashboard using Next.js, Tailwind, and shadcn/ui.
Include: watchlist view, price chart using Recharts, and a compare view for 2-6 tickers.
Use Alpha Vantage API (free tier) proxied through an Express backend on port 3001.
Store watchlist in localStorage. Cache API responses for 5 minutes.
Do NOT implement auth or a database.
```

### The Formula

1. **Tech stack** — be explicit about what you want used
2. **Features** — describe what it should do, not how to code it
3. **Constraints** — what you do NOT want is as important as what you do
4. **Architecture hints** — file structure, API patterns, state management preferences
5. **Plan mode first** — for anything complex, let Claude plan before building

### Iterating Effectively

- **Be specific about errors:** "When I run `npm start` I get [paste error]" beats "it doesn't work"
- **Reference files:** "Look at `src/utils.ts` and fix the date formatting" beats "fix the dates"
- **Build incrementally:** get the foundation working first, then add features one at a time
- **Use follow-ups:** "Now add error handling to the API routes" after the base is working

## Notes

- The closing slide said it best: the bottleneck is ideation — the quality of what you can imagine and articulate
- Prompts are a skill that improves with practice, not a formula you memorize
- Read your CLAUDE.md conventions before prompting — Claude will follow them, so you don't need to repeat them

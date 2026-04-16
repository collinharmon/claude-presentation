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

Format the output as a Rich-formatted morning briefing with:
- Header with today's date
- Table of all watchlist stocks with current prices and daily change
- "Movers" section highlighting any stocks with significant changes
- Brief market summary

Output this directly to the terminal using Rich formatting.

# Chrome DevTools Integration

> Claude can connect to a running browser — inspect the DOM, read console errors, take screenshots, and debug your UI.

## Key Points

- Claude Code can connect to **Chrome DevTools Protocol** (CDP) to interact with a live browser
- This turns Claude into a frontend debugging partner that can actually **see** your page
- Setup: launch Chrome with remote debugging, then Claude connects via MCP

### What Claude Can Do With DevTools

| Capability | Example |
|-----------|---------|
| Inspect DOM elements | "Why is the sidebar overlapping the main content?" |
| Read console errors | "What errors are showing up in the console?" |
| Take screenshots | "Take a screenshot and tell me what's wrong with the layout" |
| Execute JS in the page | "Check what value is stored in localStorage for 'user'" |
| Monitor network requests | "Are there any failing API calls?" |

## Setup

### Launch Chrome with Remote Debugging

```bash
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

# macOS
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222

# Linux
google-chrome --remote-debugging-port=9222
```

### Connect Claude via MCP

```bash
claude mcp add chrome-devtools
```

## Demo

**Goal:** Use Claude + Chrome DevTools to debug a running web app.

**If you built the stock dashboard**, you already have a UI — just run it:

```bash
npm run dev
```

**If you built the RAG MCP or something without a UI**, ask Claude to add one:

```
Add a simple FastAPI web server with a page that shows all collections and their documents. Use basic HTML with inline CSS.
```

Then launch Chrome with remote debugging and open your app:

```bash
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 http://localhost:3000

# Mac
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 http://localhost:3000
```

**Ask Claude to debug:**

```
Connect to Chrome DevTools and look at my app. Are there any layout issues, console errors, or improvements you'd suggest? Fix anything you find.
```

**What to watch for:** Claude can actually see what your page looks like and identify visual issues — not just syntax errors, but layout problems, broken styling, and UX issues.

## Notes

- DevTools integration is especially powerful for debugging CSS/layout issues that are hard to describe in text
- Claude can iterate: "The sidebar is still too narrow" → Claude inspects, adjusts, and you see the result
- This works with any web app, not just ones you built with Claude
- For security, only enable remote debugging on localhost

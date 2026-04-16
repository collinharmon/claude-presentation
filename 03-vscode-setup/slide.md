# VS Code Setup

> Claude Code works great in the terminal, but the VS Code extension gives you inline diffs, file awareness, and a seamless editing experience.

## Setup (Follow Along)

1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X` on Mac)
3. Search for **"Claude Code"** by Anthropic
4. Click **Install**
5. Reload the window if prompted (`Ctrl+Shift+P` / `Cmd+Shift+P` → "Developer: Reload Window")

> **Mac users:** Anywhere you see `Ctrl` in this workshop, use `Cmd` instead.

## Key Points

- **Two ways to use Claude Code in VS Code:**
  | Mode | How | Best For |
  |------|-----|----------|
  | Sidebar panel | Click the Claude icon in the activity bar | Visual workflow, inline diffs |
  | Terminal mode | Open terminal, type `claude` | Raw control, power users |
  | Both work | Same Claude, same capabilities | Personal preference |

- **Killer features of the extension:**
  - **Inline diff view** — when Claude edits a file, you see the exact changes highlighted
  - **File tree awareness** — Claude knows what's open in your editor
  - **Integrated terminal** — Claude can run commands without leaving VS Code

- **Settings to know about:**
  - Default model selection
  - Auto-approve permissions (careful with this)
  - Theme (matches your VS Code theme)

## Demo

**Goal:** Use Claude Code inside VS Code for the first time.

**Steps:**
1. Open the Claude Code sidebar panel (click the icon in the activity bar)
2. Type: `What files are in this project?`
3. Watch Claude explore the workspace and respond
4. Try: `Create a file called hello.py that prints "Workshop is live!"`
5. Notice the inline diff view showing the new file

**What to watch for:** The diff view is the big difference from terminal mode — you can see exactly what Claude is adding/changing/removing before accepting it.

## Notes

- Terminal mode and sidebar mode share the same session if you're in the same workspace
- You can also open Claude Code with `Ctrl+Shift+P` → "Claude Code: Open"
- The extension auto-updates — you'll always have the latest features

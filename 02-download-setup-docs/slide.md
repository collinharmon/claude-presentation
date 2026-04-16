# Download, Setup & Docs

> Get Claude Code installed, authenticated, and know where to find help.

## Setup (Follow Along)

### Step 1: Prerequisites

Install the following if you don't already have them. Open a **new terminal** after each install so the commands are available on your PATH.

#### Node.js 18+

Check: `node --version`

| Platform | Install |
|----------|---------|
| **Windows** | Download the LTS installer from https://nodejs.org — run it, accept defaults. This installs both `node` and `npm`. |
| **Mac** | `brew install node` (if you have Homebrew) or download the LTS installer from https://nodejs.org |

#### Python 3.11+

Check: `python --version` (or `python3 --version` on Mac)

| Platform | Install |
|----------|---------|
| **Windows** | Download from https://www.python.org/downloads — **check "Add Python to PATH"** during install |
| **Mac** | `brew install python` or download from https://www.python.org/downloads |

#### Git

Check: `git --version`

| Platform | Install |
|----------|---------|
| **Windows** | Download [Git for Windows](https://git-scm.com/download/win) — this includes **Git Bash**, a Unix-style terminal you'll need for cloning repos and running shell commands |
| **Mac** | `xcode-select --install` (installs Git with Xcode CLI tools) or `brew install git` |

### Step 2: Install Claude Code

Pick the method for your OS:

**Mac / Linux:**
```bash
curl -fsSL https://cli.anthropic.com/install.sh | sh
```

**Windows (PowerShell):**
```powershell
irm https://cli.anthropic.com/install.ps1 | iex
```

**Or via npm** (if you already have Node.js 18+):
```bash
npm install -g @anthropic-ai/claude-code
```

Verify it worked:

```bash
claude --version
```

### Step 3: Authenticate

```bash
claude
```

First run walks you through authentication. Options:
- **Claude Pro/Max subscription** — most of you probably have this already. Just log in with your Anthropic account and Claude Code usage is included in your plan.
- **Anthropic Console login** — browser-based, for API pay-as-you-go users
- **API key** — paste your key directly for API pay-as-you-go usage

## Key Points

- If you have a **Claude Pro ($20/mo) or Max ($100/mo) subscription**, Claude Code is included — no extra cost
- API key users pay per usage — cost depends on model:
  | Model | Strength | Cost |
  |-------|----------|------|
  | Opus 4.6 | Strongest reasoning | $$$ |
  | Sonnet 4.6 | Best cost/performance | $$ |
  | Haiku 4.5 | Fast and cheap | $ |
- We'll cover model selection in detail in section 04

## Demo

**Goal:** Confirm everyone is up and running.

**Steps:**
1. Run `claude --version` — confirm installation
2. Run `claude` — authenticate if you haven't yet
3. Type `/help` — see the list of available commands
4. Type `/cost` — see current session cost (should be near zero)

**What to watch for:** The `/help` output shows you everything Claude Code can do out of the box. We'll dig into these commands throughout the workshop.

## Where to Find Help

- **Official docs:** https://docs.anthropic.com/en/docs/claude-code
- **In-tool help:** `/help` from the Claude Code REPL
- **GitHub issues:** https://github.com/anthropics/claude-code/issues

# Slash Commands

> Built-in shortcuts that make your Claude Code workflow faster — commit, review, compact, and more.

## Key Points

### Essential Commands

| Command | What It Does | When to Use |
|---------|-------------|-------------|
| `/help` | List all available commands | When you forget what's available |
| `/model` | Switch between Opus/Sonnet/Haiku | When you need more power or speed |
| `/cost` | Show API spend for this session | Periodically, to stay aware of costs |
| `/compact` | Summarize conversation, free context | Long sessions — **use this often** |
| `/clear` | Clear conversation history entirely | Starting fresh on a new task |
| `/review` | Code review your current diff | Before committing changes |
| `/commit` | Write a commit message and commit | After staging changes |

### The Most Important One: `/compact`

Claude has a context window — the amount of conversation it can "remember." In long sessions, you'll hit the limit. `/compact` summarizes the conversation so far and frees up space. **Use it proactively**, not just when you hit the wall.

## Demo

**Goal:** Use slash commands on whatever you just built to review, commit, and manage your session.

**Steps (using the changes from the previous section):**

**1. Initialize git (if not already):**
```bash
git init
git add .
```

**2. Review the code:**
```
/review
```
Watch Claude review your diff like a senior developer — it will flag issues, suggest improvements, and note what looks good.

**3. Commit with Claude:**
```
/commit
```
Claude reads the staged diff, writes a descriptive commit message, and commits. No more staring at a blank commit message.

**4. Check your costs:**
```
/cost
```
See how much this session has cost in API usage. Good habit to build.

**5. Compact the conversation:**
```
/compact
```
Watch the conversation summary replace the full history. Your context window is refreshed.

**What to watch for:**
- `/review` gives surprisingly detailed feedback — it actually reads the code, not just the diff headers
- `/commit` writes commit messages that are better than most humans write
- After `/compact`, Claude still knows what you've been working on — just more efficiently

## Notes

- You can also type just `/` to see autocomplete suggestions
- Custom slash commands exist via Skills (covered in slide 08)
- `/review` works on unstaged changes too — it reviews your working tree diff

# Bonus: Multi-Claude Workflows

> Run multiple Claude sessions in parallel, use subagents, and let Claude orchestrate complex work across your project.

## Key Points

### Parallel Sessions

You can run multiple `claude` sessions at the same time in different terminals — each working on a different part of your project.

**Example workflow:**
- Terminal 1: Claude builds the frontend components
- Terminal 2: Claude builds the backend API routes
- You: review diffs as they come in, merge and resolve conflicts

### Subagents

Inside a single session, Claude can spawn **subagents** — lightweight Claude instances that handle subtasks in parallel:
- Exploring different parts of a codebase simultaneously
- Running research queries while continuing to work
- Handling independent file changes in parallel

You don't need to configure this — Claude does it automatically when it makes sense.

### Git Worktrees

Claude can work in isolated **git worktrees** — separate copies of your repo where changes don't interfere with your main branch. Useful for:
- Trying an experimental approach without risking your working tree
- Having Claude explore a risky refactor in isolation
- Running multiple independent tasks that touch the same files

## Demo

**Try running two sessions:**

Open two terminals in the same project:
- Terminal 1: "Add input validation to all the API routes"
- Terminal 2: "Write unit tests for the utility functions"

Watch them work simultaneously without stepping on each other.

## Notes

- Each session has its own context window — they don't share conversation history
- Parallel sessions work best on independent parts of the codebase
- If two sessions edit the same file, you'll need to resolve conflicts like any git workflow

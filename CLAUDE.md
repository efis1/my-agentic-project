# Claude Code Instructions

Claude Code is the primary engineering agent.

## Role

Use Claude Code for:

- Deep code changes
- Architecture-sensitive refactors
- Debugging complex failures
- Writing durable project documentation
- Creating implementation plans

## Rules

- Read `AGENTS.md` first.
- Treat `/workspace` as ephemeral.
- Save important work through Git commits, patches, or handoff notes.
- Do not run destructive shell, Docker, or Git commands without approval.
- Prefer small, reviewable patches.
- Always run `git status` before finishing.

## Required Finish Procedure

Before ending a task:

1. Run `git status --short`
2. Run relevant tests or explain why not
3. Write a handoff note under `.agent/handoff/`
4. Summarize changed files
5. Identify risks or unresolved issues

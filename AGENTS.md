# Global Agent Rules

These rules apply to all agents working in this Scion project.

## Golden Rule

The agent `/workspace` directory is temporary.

If work matters, it must be saved by one of:

1. Git commit
2. Git patch
3. Handoff note
4. Durable file under `~/my-agentic-project`

## Safety Rules

- Do not delete files without explicit approval.
- Do not run destructive commands without approval.
- Do not run `rm -rf`, `docker system prune`, force-push, or reset commands unless explicitly approved.
- Do not edit files outside the project unless the task explicitly requires it.
- Do not commit secrets, tokens, API keys, cookies, or credentials.

## Work Rules

- Work in small steps.
- Prefer small diffs.
- Explain risky changes before making them.
- Run relevant tests before finishing.
- Always inspect `git status` before and after changes.
- Always leave a handoff note.

## Handoff Requirement

Every agent must write a handoff note under:

`.agent/handoff/`

The handoff must include:

- Task name
- Agent name
- Summary
- Files changed
- Commands run
- Tests run
- What passed
- What failed
- Risks
- Next recommended step

## Git Rules

- Do not work directly on `main` unless explicitly requested.
- Prefer agent-specific branches.
- Review diffs before committing.
- Never force-push unless explicitly approved.

## Agent Roles

- Claude Code: main engineer and deep refactoring agent
- Gemini CLI: reviewer, architecture critic, research assistant
- Codex: implementation and patch-generation agent
- OpenCode: local lightweight coding/review assistant
- Ollama/Llama 3.2 8B: cheap local helper for summaries, simple reviews, and offline reasoning

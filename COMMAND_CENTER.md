# Agentic Development Command Center

## Durable Project Root

This project lives at:

`~/my-agentic-project`

This is the durable Scion control folder.

Agent sibling `/workspace` directories are temporary and must not be treated as durable state.

## Current Agents

| Agent | Role |
|---|---|
| Claude Code | Primary engineer / deep code modifier |
| Gemini CLI | Reviewer / architecture critic / research |
| Codex | Implementation / patch generation |
| OpenCode | Local lightweight coding assistant |
| Ollama Llama 3.2 8B | Local model for cheap review and summaries |

## Current Rule

All important work must be saved through:

1. Git commit
2. Git patch
3. Handoff note
4. Durable file in this project root

## Active Task

- `tasks/active/001-validate-agentic-dev-env.md`

## Known Risks

- Agent `/workspace` directories may be ephemeral.
- Sibling containers may not share the same filesystem.
- Ollama networking must be validated from each relevant container.
- Docker access should be limited and guarded.
- Secrets must not be committed.

## Next Step

Validate the environment before starting real development.

# My Agentic Development Environment

This repository is the durable control project for a Scion-based agentic development environment.

## Environment

The system includes:

- Scion agentic hypervisor
- Claude Code sibling agent
- Gemini CLI sibling agent
- Codex sibling agent
- OpenCode sibling agent
- Ollama sibling container running Llama 3.2 8B

## Core Rule

Agent sibling containers may use `/workspace`, but `/workspace` is treated as ephemeral.

Important work must be saved through:

1. Git commits
2. Git patches
3. Handoff notes
4. Durable files in this project root

## Project Structure

- `AGENTS.md` — global rules for all agents
- `COMMAND_CENTER.md` — current system status and active tasks
- `agents/` — role definitions for each agent
- `tasks/` — backlog, active, and completed tasks
- `docs/` — architecture notes, decisions, runbooks, workflows, debug logs
- `scripts/` — helper scripts for status, testing, and validation
- `configs/` — Scion, MCP, Ollama, and OpenCode notes
- `.agent/` — agent handoff notes, run records, and internal logs
- `artifacts/` — reports, screenshots, patches, and generated outputs

## First Task

Start with:

`tasks/active/001-validate-agentic-dev-env.md`

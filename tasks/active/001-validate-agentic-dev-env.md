# Task 001: Validate Agentic Development Environment

## Goal

Validate that the Scion-based agentic development environment is ready for real work.

## Expected Components

- Scion manager/container
- Claude Code sibling agent
- Gemini CLI sibling agent
- Codex sibling agent
- OpenCode sibling agent
- Ollama sibling container
- Llama 3.2 8B local model

## Checks From Scion Project Root

Run these commands:

    pwd
    git status
    git branch -a
    git worktree list
    scion list -a

## Checks Inside Each Agent

Run these commands:

    pwd
    ls
    git status
    git branch --show-current

## Ollama Connectivity Check

Try this first:

    curl http://ollama:11434/api/tags

If that fails, try this:

    curl http://host.docker.internal:11434/api/tags

## Success Criteria

- All agents are visible from `scion list -a`
- Each agent can attach or start
- Each agent can see its workspace
- Git state is clear
- Ollama connectivity is understood
- Failures are documented

## Required Output

Write a handoff note here:

    .agent/handoff/task-001-env-validation.md

The handoff note should include:

- What was checked
- Which agents worked
- Which agents failed
- Whether Ollama was reachable
- Any errors found
- Next recommended step

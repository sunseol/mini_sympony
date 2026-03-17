# mini_sympony

Minimal starter repository for experimenting with OpenAI Symphony.

## Purpose

This repository is the target codebase that Symphony will clone into per-issue workspaces and modify in response to Linear tickets.

## Initial workflow

1. Define work as Linear issues in the connected Symphony project.
2. Start Symphony from the local orchestrator checkout.
3. Let Symphony clone this repository into an isolated workspace for each issue.

## Next recommended files

- `AGENTS.md` for repository-specific coding rules
- application source files
- test commands the agent can run

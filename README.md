# mini_sympony

Minimal starter repository for experimenting with OpenAI Symphony.

## Purpose

This repository is the target codebase that Symphony will clone into per-issue workspaces and modify in response to Linear tickets.

## Initial workflow

1. Define work as Linear issues in the connected Symphony project.
2. Start Symphony from the local orchestrator checkout.
3. Let Symphony clone this repository into an isolated workspace for each issue.

## Repository guides

- `AGENTS.md` for repository-specific coding rules
- `docs/LINEAR_TICKET_TEMPLATE.md` for issue writing
- `docs/SYMPHONY_RUNBOOK.md` for the operator flow

## Next recommended work

- bootstrap the web app
- define the canonical TOPIK item schema
- implement validators before large-scale generation

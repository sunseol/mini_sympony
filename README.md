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
- `docs/USAGE.md` for daily usage and progress tracking

## Quick start

1. Write the next Linear issue using `docs/LINEAR_TICKET_TEMPLATE.md`.
2. Keep only that issue in `Todo`.
3. Start Symphony:

```bash
cd /Users/jake/symphony
./start-local.sh
```

4. Watch progress at `http://127.0.0.1:4041/`.
5. Review the result before moving the next issue to `Todo`.

## Next recommended work

- bootstrap the web app
- define the canonical TOPIK item schema
- implement validators before large-scale generation

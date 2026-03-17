# Usage guide

This document explains how to operate Symphony against this repository.

## What has already happened

- The repository is connected to a Linear project named `Symphony`.
- The first planning issue was `JAK-5`.
- `JAK-5` completed on 2026-03-17 and moved to `Done`.

## Daily flow

1. Write or refine a Linear issue using `docs/LINEAR_TICKET_TEMPLATE.md`.
2. Keep only the next desired issue in `Todo`.
3. Leave all dependent follow-up work in `Backlog`.
4. Start Symphony from the local orchestrator checkout.
5. Watch the dashboard and review the resulting code changes.
6. Promote the next issue to `Todo` only after the previous result is reviewed.

## Start Symphony

```bash
cd /Users/jake/symphony
./start-local.sh
```

## See progress

### Web dashboard

Open:

```text
http://127.0.0.1:4041/
```

This shows:

- active issue IDs
- current stage
- session status
- token usage
- recent event summaries

### JSON API

Use this when you want a machine-readable snapshot:

```bash
curl -s http://127.0.0.1:4041/api/v1/state | jq
```

### Linear

Use Linear to see workflow state changes such as:

- `Todo`
- `In Progress`
- `Human Review`
- `Merging`
- `Done`

## Where work happens

Symphony clones this repository into a per-issue workspace under:

```text
/Users/jake/symphony-workspaces/<ISSUE_IDENTIFIER>
```

Example:

```text
/Users/jake/symphony-workspaces/JAK-6
```

## How to start the next real task

1. Confirm Symphony is running.
2. Pick the next issue from `Backlog`.
3. Move only that one issue to `Todo`.
4. Wait for Symphony to pick it up.
5. Review the outcome before moving another issue.

## Recommended rule

Do not keep multiple dependent tickets in `Todo` at the same time.

This project has strong dependencies between:

- product spec
- benchmark and rubric
- schema
- validator
- generators
- ranking
- review UI

Running them out of order will lower quality.

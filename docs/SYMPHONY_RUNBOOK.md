# Symphony runbook

## One-time setup

1. Keep the target repository reachable by `git clone`.
2. Keep GitHub auth configured on the machine running Symphony.
3. Keep `LINEAR_API_KEY` configured for the local Symphony instance.

## Daily operator flow

1. Create or edit a Linear issue using the template in `docs/LINEAR_TICKET_TEMPLATE.md`.
2. Move only the next desired issue to `Todo`.
3. Keep dependent follow-up work in `Backlog` until the previous step is complete.
4. Start Symphony from the local orchestrator checkout:

```bash
cd /Users/jake/symphony
./start-local.sh
```

5. Watch the dashboard at `http://127.0.0.1:4041/`.
6. Review the resulting changes before promoting the next issue.

## Recommended execution order for this product

1. Specs and quality rubric
2. Benchmark data and evaluation rubric
3. Canonical schema
4. Validator
5. Type-specific generators
6. Candidate ranking
7. Review UI
8. Batch generation
9. Metrics and reporting

## Notes

- Keep issue bodies explicit.
- Put exact commands in `Validation`.
- If work is blocked, capture the blocker in the issue instead of guessing.

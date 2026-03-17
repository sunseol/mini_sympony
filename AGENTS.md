# AGENTS.md

This repository is for a web product that generates high-quality TOPIK writing questions for
types 51, 52, 53, and 54.

## Product priorities

1. Quality gates matter more than raw generation volume.
2. Separate generation, validation, evaluation, human review, and batch delivery.
3. Do not ship single-pass generation as "done" without validation and ranking.
4. Treat human review as mandatory until metrics show stable quality.

## Default implementation choices

- Use TypeScript for application code and scripts unless the repo already uses something else.
- If a new web app must be bootstrapped from scratch, prefer Next.js App Router.
- Prefer `pnpm` for package management.
- Prefer `zod` for schema validation.
- Prefer `vitest` for unit tests.

## Architecture guardrails

- Keep schemas and validators independent from the UI layer.
- Keep prompts, templates, and evaluation rubrics under version control.
- Every generation feature should include fixtures and tests.
- Avoid unrelated refactors.
- Keep changes small and reviewable.

## Ticket execution rules

- Treat `Context`, `Acceptance Criteria`, and `Validation` sections in Linear tickets as required.
- Do not claim "human-level quality" without measurable evidence.
- Log failure reasons when validators or evaluators reject an item.
- Prefer building reusable internal modules before adding UI sugar.

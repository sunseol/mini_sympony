# Linear ticket templates

Use these templates for new Linear issues.

## Generic template

```md
Context
- What problem are we solving?
- Why does this matter now?

Scope
- What is included in this ticket?
- What is explicitly out of scope?

Acceptance Criteria
- Concrete, testable outcomes.
- Keep them binary whenever possible.

Validation
- Exact commands to run.
- Exact scenarios to verify.
- Exact artifacts or logs to inspect.
```

## Generator ticket template

```md
Context
- Implement a generator for one TOPIK writing type.
- The generator must produce structured output that fits the canonical schema.

Acceptance Criteria
- Generated items match the schema.
- Generated items pass the validator.
- Failures are logged with machine-readable reasons.
- A sample batch can be generated through one command or script.

Validation
- Run the schema tests.
- Run the validator tests.
- Generate at least 20 sample items.
- Record the pass rate.
```

## Validator or evaluator ticket template

```md
Context
- Add a quality gate that catches bad items before they reach review.

Acceptance Criteria
- The rule set is implemented in code.
- Failure output explains which rule failed.
- Representative fixtures exist for pass and fail cases.

Validation
- Run the unit tests.
- Run the fixtures through the new rule set.
- Confirm that known-bad samples are rejected.
```

## UI ticket template

```md
Context
- Build or extend the web UI used for review and approval.

Acceptance Criteria
- The page renders with real data.
- The key action flow works end to end.
- Errors and empty states are handled.

Validation
- Run the app locally.
- Walk through the review flow manually.
- Capture the expected state changes.
```

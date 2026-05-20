# AGENTS.md

This file is the short routing entry point for coding agents working in this repository.

## Start Here

- Read `ARCHITECTURE.md` for system shape, key flows, risky areas, and validation surfaces.
- Read `CONTEXT.md` for domain language and concept boundaries.
- Read the relevant active plan under `docs/exec-plans/active/` before continuing existing work.
- Read `docs/runbooks/deploy.md` before any push or deploy request.

## Workflow Routing

- Tiny Fix: implement directly, then report validation.
- Normal Change: grill requirements, explore evidence, create or update an active living execution plan, wait for confirmation, implement, then verify.
- Investigation: record evidence and hypotheses before proposing code changes.
- Review: prioritize defects, regressions, missing validation, security risk, and mismatches with the active plan.
- Simplify: prioritize unnecessary complexity, over-abstraction, duplication, unclear naming, and avoidable scope.
- Deploy: use the Push Gate, Deploy Plan Gate, and Production Gate from `docs/runbooks/deploy.md`.

## Required Plan Location

```text
docs/exec-plans/active/
docs/exec-plans/completed/
docs/exec-plans/tech-debt-tracker.md
```

## Validation

Use the smallest validation surface that proves the change. Prefer repo-native commands documented in `ARCHITECTURE.md` or the active execution plan.

## Skill Modules

Optional skills may be used when task type justifies them:

- `grill-with-docs` for requirement clarification and domain docs.
- `zoom-out` when the subsystem is unfamiliar.
- `diagnose` for debugging and root-cause work.
- `tdd` for risky behavior changes with clear testable boundaries.
- `to-prd` and `to-issues` when issue or PRD workflow is needed.
- `improve-codebase-architecture` for architecture review or refactoring discovery.

`setup-matt-pocock-skills` is recommended during repo onboarding, but is not required for every task.

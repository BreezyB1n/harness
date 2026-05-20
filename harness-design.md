# Personal Coding Harness Design

This document captures the first draft of a personal coding workflow harness. It is a documentation-first MVP, intended to be tested on `pangle_ai_ugc_backend` before adding automation.

## Core Shape

The harness uses a two-layer model:

- **Personal Control Plane**: reusable workflow templates, agent prompts, skill mappings, deployment adapters, and onboarding checklists.
- **Repository Record System**: repo-owned truth such as domain language, architecture, execution plans, runbooks, validation rules, and deployment target facts.

The Personal Control Plane should live in an independent Git repository. It stores templates, schemas, examples, and generic adapters. It must not store real internal deployment targets, credentials, tokens, cookies, production links, or repo-specific secrets.

## Repository Record System

Each onboarded repository should prefer this shape:

```text
AGENTS.md
ARCHITECTURE.md
CONTEXT.md
docs/
  design-docs/
  exec-plans/
    active/
    completed/
    tech-debt-tracker.md
  generated/
  product-specs/
  references/
  runbooks/
    deploy.md
```

`AGENTS.md` is a short routing file. It points agents to the right documents and includes brief workflow routing rules. It should not become a full knowledge base.

`ARCHITECTURE.md` is an agent-oriented architecture map. It helps agents locate code paths, runtime boundaries, risky areas, and validation surfaces.

`CONTEXT.md` stores domain language and concept boundaries. It should not be coupled to implementation details.

## Workflow

Normal non-trivial work follows:

```text
Grill -> Explore -> Plan -> Implement -> Verify
```

- **Grill**: clarify terms, requirements, non-goals, and acceptance criteria.
- **Explore**: inspect code, docs, config, logs, runbooks, and prior plans before planning.
- **Plan**: create or update a living execution plan and wait for confirmation.
- **Implement**: edit code according to the plan and update the plan as facts change.
- **Verify**: validate, review, simplify, handle gates, and record evidence.

Tiny fixes may skip durable execution plans when the final response includes the change and validation evidence.

Normal changes must create an active living execution plan.

Investigation tasks must record evidence and hypotheses before proposing code changes.

## Evidence Priority

Use evidence in this order:

1. Repo evidence: code, config, tests, runbooks, existing plans.
2. Runtime evidence: logs, sandbox state, Fornax, BITS/TCE, bytedcli output.
3. User evidence: spoken requirements and confirmed context.
4. Chronicle evidence: recent activity context only, not final truth by itself.
5. External references: official docs and mature workflows, linked with source.

## Skill Modules

The mattpocock skills are optional task-triggered modules, not the core workflow.

- `grill-with-docs`: Grill stage.
- `zoom-out`: Explore stage when unfamiliar with a subsystem.
- `diagnose`: Investigation and bug work.
- `tdd`: risky behavior changes with clear testable boundaries.
- `to-prd` / `to-issues`: product or issue-tracker workflows.
- `improve-codebase-architecture`: architecture review or refactoring discovery.
- `setup-matt-pocock-skills`: recommended repo onboarding, not mandatory.

## Verify Sequence

Verification follows this sequence:

1. Local validation.
2. Review Agent.
3. Simplify Agent.
4. Apply accepted fixes.
5. Re-run targeted validation.
6. Update the living execution plan.
7. Push Gate.
8. Deploy Plan Gate.
9. Release Evidence.

## Gates

**Push Gate** may be automated after validation and review dispositions are complete.

**Deploy Plan Gate** must show the exact branch, commit, service, environment, cluster, and command before deployment.

**Production Gate** always requires explicit human confirmation.

## Dogfood Rollout

The first dogfood repository is `pangle_ai_ugc_backend`.

Use incremental wiki curation. Do not bulk-import all historical notes. Add repository knowledge only when a real task confirms it.

Initial likely runbooks:

- `docs/runbooks/deploy.md`
- `docs/runbooks/sandbox-debugging.md`
- `docs/runbooks/prompt-config-tracing.md`

## References

- OpenAI Harness Engineering: https://openai.com/index/harness-engineering/
- Codex Exec Plans: https://developers.openai.com/cookbook/articles/codex_exec_plans/
- Claude Code Best Practices: https://code.claude.com/docs/en/best-practices
- Claude Subagents: https://code.claude.com/docs/en/subagents
- mattpocock/skills: https://github.com/mattpocock/skills

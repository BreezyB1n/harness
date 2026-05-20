# Repo Onboarding Checklist

Use this checklist to connect a repository to the harness.

## Required

- [ ] Add or update `AGENTS.md` as a short routing file.
- [ ] Add or update `ARCHITECTURE.md` as an agent-oriented architecture map.
- [ ] Add `CONTEXT.md` if the repo does not already have domain language docs.
- [ ] Create `docs/exec-plans/active/`.
- [ ] Create `docs/exec-plans/completed/`.
- [ ] Create `docs/exec-plans/tech-debt-tracker.md`.
- [ ] Create `docs/runbooks/deploy.md` if the repo is deployed.
- [ ] Record deployment target facts in the repo, not in the control plane.
- [ ] Identify the first real task that will use incremental wiki curation.

## Recommended

- [ ] Run `setup-matt-pocock-skills` before using `to-prd`, `to-issues`, `triage`, `tdd`, or `improve-codebase-architecture`.
- [ ] Add `docs/agents/issue-tracker.md` if issue workflow matters.
- [ ] Add `docs/agents/triage-labels.md` if triage labels matter.
- [ ] Add `docs/agents/domain.md` if multiple tools need domain docs layout.
- [ ] Add `docs/runbooks/sandbox-debugging.md` for sandbox-heavy repos.
- [ ] Add `docs/runbooks/prompt-config-tracing.md` for prompt/config-heavy repos.

## Dogfood Notes For `pangle_ai_ugc_backend`

Start with:

- `AGENTS.md`
- `ARCHITECTURE.md`
- `CONTEXT.md`
- `docs/runbooks/deploy.md`
- `docs/runbooks/sandbox-debugging.md`
- `docs/runbooks/prompt-config-tracing.md`

Do not bulk-import historical notes. Add facts only when a real task confirms them.

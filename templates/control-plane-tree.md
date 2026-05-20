# Control Plane Repository Tree

Recommended repository name:

```text
agent-harness
```

First draft structure:

```text
agent-harness/
  README.md
  docs/
    workflow.md
    skill-modules.md
    repo-onboarding.md
    decisions.md
  templates/
    repo/
      AGENTS.md
      ARCHITECTURE.md
      CONTEXT.md
      docs/
        exec-plans/
          tech-debt-tracker.md
        runbooks/
          deploy.md
          sandbox-debugging.md
          prompt-config-tracing.md
    exec-plans/
      normal-change.md
      investigation.md
    agents/
      review-agent.md
      simplify-agent.md
  schemas/
    deployment-target.schema.md
    repo-profile.schema.md
  adapters/
    bytedcli/
      README.md
      bits.md
      tce.md
  scripts/
    README.md
```

First release rule:

- Fill docs, templates, schemas, and adapter notes.
- Keep `scripts/` as a placeholder with a README only.
- Do not store real internal PSMs, clusters, tokens, cookies, rollback links, or production target values.

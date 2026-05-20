# Deploy Runbook

This runbook stores repository-owned deployment target facts and gate procedures. Do not store credentials, tokens, cookies, or secrets.

## Deployment Target Facts

| Field | Value |
| --- | --- |
| Repository | `<repo>` |
| Default branch | `<branch>` |
| Service / PSM | `<psm>` |
| BITS environment | `<env>` |
| TCE service | `<service>` |
| Cluster | `<cluster>` |
| Owner | `<owner>` |
| Oncall | `<oncall>` |
| Rollback reference | `<link or doc path>` |

## Push Gate

Before pushing:

- [ ] Working tree scope is understood.
- [ ] Local validation has run or skipped with reason.
- [ ] Review Agent findings have dispositions.
- [ ] Simplify Agent recommendations have dispositions.
- [ ] Accepted fixes have targeted revalidation.
- [ ] Active living execution plan is updated.

## Deploy Plan Gate

Before executing any deployment command, show the exact command and target:

```text
branch: <branch>
commit: <commit>
service/psm: <service or psm>
environment: <env>
cluster: <cluster>
command: <bytedcli command>
```

Execution requires explicit confirmation.

## Production Gate

Any production deployment requires explicit human confirmation, even if validation passed.

Record:

- Who confirmed
- What target was confirmed
- Command executed
- Time
- Rollback path

## Smoke Test

Describe the smallest post-deploy check that proves the change is active.

```bash
<smoke test command>
```

## Release Evidence Template

Copy this into the active execution plan after push or deploy:

```md
## Release Evidence

- Branch:
- Commit:
- Push command:
- Deploy command:
- Environment:
- Service / PSM:
- Cluster:
- Smoke test:
- Logs / links:
```

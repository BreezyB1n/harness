# Personal Coding Harness

This context defines a personal coding workflow harness that coordinates Codex, repository documentation, review agents, simplification agents, verification, and ByteDance deployment steps.

## Language

**Harness**:
A repeatable operating system for turning a request into documented understanding, reviewed code, verified behavior, and controlled deployment.
_Avoid_: one-off script, prompt bundle

**Personal Control Plane**:
The user-owned layer that stores reusable workflow templates, agent roles, skill conventions, and deployment adapters shared across repositories.
_Avoid_: global repo docs, central code wiki

**Control Plane Repository**:
The Git repository that versions the **Personal Control Plane** templates, prompts, adapters, onboarding checklists, and skill module mappings.
_Avoid_: dotfile-only setup, unversioned local folder

**Automation-Ready Control Plane**:
A **Control Plane Repository** layout that reserves locations for future scripts and adapters while the first release remains document- and template-driven.
_Avoid_: script-first platform, template-only folder

**Repository Record System**:
The repository-owned documentation layer that stores domain language, architecture decisions, execution plans, validation rules, and release notes for that codebase.
_Avoid_: personal notes, chat history

**Agent Entry Point**:
The short repository file that tells coding agents where to find instructions, architecture context, plans, validation commands, and release rules.
_Avoid_: complete knowledge base, long prompt dump

**Short Routing File**:
An **Agent Entry Point** style where the file stays concise and points agents to the smallest relevant documentation set instead of embedding the documentation itself.
_Avoid_: monolithic AGENTS.md, copied architecture guide

**Workflow Routing Rules**:
The short rules in an **Agent Entry Point** that tell agents when to handle a task as a tiny fix, normal change, investigation, review, simplify, or deploy request.
_Avoid_: full workflow manual, hidden task classification

**Architecture Map**:
The durable repository document that explains the system's main modules, data/control flow, ownership boundaries, and extension points.
_Avoid_: file-by-file tour, stale onboarding note

**Agent-Oriented Architecture Map**:
An **Architecture Map** optimized to help agents locate code paths, understand runtime boundaries, identify risky areas, and choose validation surfaces.
_Avoid_: narrative architecture essay, exhaustive source tour

**Execution Plan Archive**:
The repository area that stores active and completed task plans, including assumptions, implementation steps, validation evidence, and follow-up debt.
_Avoid_: chat transcript, temporary todo list

**Living Execution Plan**:
An execution plan that is updated during implementation with confirmed requirements, discovered facts, changed steps, validation evidence, and follow-up debt.
_Avoid_: pre-work checklist, frozen approval note

**Non-Goal**:
A requirement boundary that states what the current task will not solve even if it is related.
_Avoid_: implicit scope, forgotten exclusion

**User Constraint**:
An optional, explicit constraint from the user about implementation scope, collaboration style, verification approach, or operational behavior.
_Avoid_: inferred preference, permanent global rule

**Tiny Fix**:
A small, obvious change that does not alter design boundaries, runtime behavior contracts, release process, or cross-file ownership.
_Avoid_: small-looking risky change

**Normal Change**:
A coding task with meaningful behavior, configuration, architectural, product, or release impact that needs a durable execution plan before implementation.
_Avoid_: feature request, general task

**Investigation Task**:
A debugging or research task where the first deliverable is an evidence chain and the implementation path is not known upfront.
_Avoid_: vague analysis, ad hoc log digging

**Review Agent**:
A secondary agent that evaluates an implementation for defects, regressions, missing validation, security risk, and mismatches with the living execution plan.
_Avoid_: style reviewer, simplification reviewer

**Review Severity**:
The P0-P3 risk level assigned to a review finding based on release-blocking impact, correctness risk, and urgency.
_Avoid_: subjective importance, style priority

**Simplify Agent**:
A secondary agent that evaluates an implementation for unnecessary complexity, over-abstraction, duplication, unclear naming, and opportunities to reduce scope.
_Avoid_: second code reviewer, formatter

**Simplification Priority**:
The must, should, or optional priority assigned to a simplification recommendation based on complexity reduction value and implementation trade-off.
_Avoid_: defect severity, aesthetic preference

**Review Disposition**:
The recorded decision for each review or simplify recommendation, classified as accepted, rejected, or deferred with the reason and follow-up path.
_Avoid_: unresolved comment, hidden chat decision

**Push Gate**:
The local readiness checkpoint before committing and pushing code to the current branch.
_Avoid_: automatic release, blind git push

**Deploy Plan Gate**:
The confirmation checkpoint where the exact deployment target and command are shown before a ByteDance deployment command is executed.
_Avoid_: hidden release command, inferred environment

**Production Gate**:
The explicit human confirmation checkpoint required before any deployment that can affect production traffic or production data.
_Avoid_: unattended production deploy, implicit approval

**Deployment Adapter**:
The reusable Personal Control Plane component that prepares, validates, confirms, and executes deployment commands for systems such as BITS and TCE.
_Avoid_: repository-specific release script

**Deployment Target Facts**:
The repository-owned facts required for deployment, including PSM, environment, cluster, service, validation command, owner, and rollback reference.
_Avoid_: personal deploy defaults, inferred target

**Deployment Schema**:
The reusable field contract that describes what deployment target facts a repository must provide without storing the real target values in the control plane.
_Avoid_: shared production config, hardcoded internal target

**Documentation Harness MVP**:
The first harness release that makes the workflow executable through repository templates, living plans, review prompts, simplify prompts, and release runbooks before adding full automation.
_Avoid_: complete automation platform, throwaway checklist

**Documentation Health Check**:
A mechanical check that verifies required repository documentation exists, remains linkable, and contains the sections needed by agents.
_Avoid_: manual doc review, full documentation CI

**Harness Workflow**:
The standard sequence for non-trivial work: grill the request, explore evidence, plan the change, implement the plan, and verify the result.
_Avoid_: direct-to-code workflow, plan-only workflow

**Verify Sequence**:
The ordered final workflow of local validation, review, simplify, accepted fixes, targeted revalidation, plan update, push gate, deploy plan gate, and release evidence.
_Avoid_: unordered final checks, review-before-basic-validation

**Explore Stage**:
The read-only stage where the agent inspects repository files, logs, configuration, runbooks, and prior plans to validate assumptions before planning.
_Avoid_: implementation research, speculative planning

**Skill Module Pack**:
A set of optional, task-triggered skills that extend a harness stage without replacing the standard harness workflow.
_Avoid_: mandatory mega-process, hidden default workflow

**Repo Onboarding Skill**:
A skill that configures repository-specific agent metadata such as issue tracker, triage labels, and domain documentation layout before other skills rely on them.
_Avoid_: per-task setup, global personal preference

**Repo Onboarding Checklist**:
The required and recommended steps for connecting a repository to the harness without assuming every optional skill integration is needed.
_Avoid_: full migration script, mandatory issue-tracker setup

**Dogfood Repository**:
The first real repository used to validate the harness workflow, templates, review loop, and deployment gates before broader rollout.
_Avoid_: example-only repo, simultaneous migration

**Incremental Wiki Curation**:
The practice of adding repository knowledge only when a real task confirms the fact, rather than bulk-importing historical notes upfront.
_Avoid_: one-shot wiki migration, chat dump

**Artifact Design Stage**:
The harness design stage where confirmed workflow decisions are translated into repository structures, templates, prompts, runbooks, and onboarding checklists.
_Avoid_: abstract workflow discussion, implementation scripting

**Reference Corpus**:
The repository area that stores external or generated material agents need to cite or follow, such as API references, schemas, framework notes, and design-system references.
_Avoid_: browser bookmarks, uncited pasted snippets

**Two-Layer Harness**:
A harness shape where the **Personal Control Plane** defines how work is run and the **Repository Record System** defines what is true for a specific repository.
_Avoid_: all-in-repo harness, all-in-personal harness

## Relationships

- A **Two-Layer Harness** contains exactly one **Personal Control Plane** and one or more **Repository Record Systems**.
- A **Personal Control Plane** is versioned in an **Automation-Ready Control Plane** and may provide templates and automation for many repositories.
- A **Repository Record System** belongs to exactly one repository and must remain versioned with that repository.
- A **Repository Record System** exposes one **Agent Entry Point**.
- An **Agent Entry Point** is a **Short Routing File** that routes agents to the **Architecture Map**, **Execution Plan Archive**, and **Reference Corpus** instead of duplicating their contents.
- An **Agent Entry Point** includes **Workflow Routing Rules** without embedding the full harness workflow.
- The repository **Architecture Map** should be an **Agent-Oriented Architecture Map**.
- An **Execution Plan Archive** separates active **Living Execution Plans** from completed plans and tracks technical debt that survives a completed change.
- A **Tiny Fix** may skip the **Execution Plan Archive** when the final response captures the change and validation evidence.
- A **Normal Change** must create an active **Living Execution Plan** before implementation.
- An **Investigation Task** must record evidence and hypotheses before becoming a **Normal Change**.
- A **Living Execution Plan** must include **Non-Goals**.
- A **Living Execution Plan** may include **User Constraints** when the user gives explicit constraints for the task.
- A **Review Agent** and a **Simplify Agent** use the same task context but evaluate different failure modes.
- A **Review Agent** focuses on correctness and risk; a **Simplify Agent** focuses on complexity and scope.
- A **Review Agent** reports findings with **Review Severity**.
- A **Simplify Agent** reports recommendations with **Simplification Priority**.
- A **Review Agent** and a **Simplify Agent** normally produce recommendations rather than editing code directly.
- Every **Review Agent** or **Simplify Agent** recommendation must receive a **Review Disposition** in the active **Living Execution Plan**.
- Deferred **Review Dispositions** must point to either the active plan follow-up section or the repository technical debt tracker.
- A **Push Gate** may be automated after validation and review dispositions are complete.
- A **Deploy Plan Gate** must show the exact branch, commit, service, environment, cluster, and command before deployment.
- A **Production Gate** always requires explicit human confirmation.
- A **Deployment Adapter** belongs to the **Personal Control Plane**.
- **Deployment Target Facts** belong to the **Repository Record System**.
- A **Deployment Schema** belongs to the **Personal Control Plane**.
- A **Deploy Plan Gate** combines a **Deployment Adapter** with repository-owned **Deployment Target Facts** that satisfy a **Deployment Schema**.
- A **Documentation Harness MVP** establishes the **Repository Record System** and manual gates before automating push, deployment, multi-agent orchestration, Feishu sync, or **Documentation Health Checks**.
- A **Harness Workflow** for **Normal Changes** proceeds through Grill, **Explore Stage**, Plan, Implement, and Verify.
- The **Explore Stage** happens after requirement grilling and before writing the **Living Execution Plan**.
- The Verify stage follows the **Verify Sequence**.
- A **Skill Module Pack** may be attached to one or more **Harness Workflow** stages when the task type justifies it.
- A **Repo Onboarding Skill** runs during repository setup rather than during every task and may be optional in the **Repo Onboarding Checklist**.
- The mattpocock skills are treated as a **Skill Module Pack** in this harness.
- The initial **Dogfood Repository** is `pangle_ai_ugc_backend`.
- The **Dogfood Repository** uses **Incremental Wiki Curation** instead of bulk historical wiki migration.
- The harness design has entered the **Artifact Design Stage**.

## Example dialogue

> **Dev:** "Should the deploy command live in every repo?"
> **Domain expert:** "The generic deploy adapter belongs in the **Personal Control Plane**, but the target service, environment, and validation expectations belong in the **Repository Record System**."

## Flagged ambiguities

- "Harness" can mean a single script, a set of prompts, or an end-to-end operating model. Resolved: here it means the end-to-end **Harness** that includes documentation, planning, coding, review, verification, and deployment.
- "`AGENTS.md`" can mean either an instruction dump or a routing file. Resolved: in this harness it is the **Agent Entry Point** and must remain a **Short Routing File**.
- "`AGENTS.md` workflow content" can overgrow. Resolved: include only **Workflow Routing Rules**, while the full workflow lives in the control plane docs.
- "`ARCHITECTURE.md`" can be a human narrative or agent navigation map. Resolved: prioritize an **Agent-Oriented Architecture Map**.
- "Every task needs a plan" is too broad. Resolved: **Tiny Fixes** can skip durable plans, while **Normal Changes** and **Investigation Tasks** need durable planning or evidence records.
- "Plan" can mean a pre-work approval note or an implementation record. Resolved: this harness uses a **Living Execution Plan** for non-trivial work.
- "User constraints" are not always present. Resolved: **Non-Goals** are required in living plans, while **User Constraints** are optional and explicit.
- "Review" and "simplify" can overlap if both inspect the diff generically. Resolved: **Review Agent** owns risk and correctness, while **Simplify Agent** owns complexity and scope.
- "Priority" means different things for review and simplify. Resolved: review uses **Review Severity**, while simplify uses **Simplification Priority**.
- "Reviewed" can mean comments were generated or decisions were made. Resolved: review is complete only after each recommendation has a **Review Disposition**.
- "Automatic deploy" can mean pushing a branch or affecting runtime traffic. Resolved: **Push Gate** may be automated, **Deploy Plan Gate** requires command confirmation, and **Production Gate** requires explicit approval.
- "Deploy config" can mean reusable command behavior or repository-specific targets. Resolved: command behavior lives in the **Deployment Adapter**, while targets live in **Deployment Target Facts**.
- "First version" can mean either full automation or a usable operating model. Resolved: start with a **Documentation Harness MVP**.
- "Documentation Health Check" is useful but not part of the first release. Resolved: defer it until after the manual documentation workflow proves useful.
- "Plan first" can skip evidence gathering. Resolved: the **Harness Workflow** inserts an **Explore Stage** before planning.
- "Verification" can become unordered. Resolved: use the **Verify Sequence**.
- "Using mattpocock skills" can mean adopting their full workflow or selectively extending this harness. Resolved: use them as a **Skill Module Pack** triggered by task type.
- "`setup-matt-pocock-skills`" can be required or recommended. Resolved: it is recommended onboarding, not mandatory onboarding.
- "Personal Control Plane" could be an untracked local setup. Resolved: it should live in a **Control Plane Repository**.
- "Control plane structure" can be minimal or automation-ready. Resolved: use an **Automation-Ready Control Plane** whose first release contains only templates and docs.
- "Reusable deployment config" must not include real internal targets. Resolved: the control plane stores a **Deployment Schema** and examples, while repositories store **Deployment Target Facts**.
- "First rollout" should not target many repositories at once. Resolved: use `pangle_ai_ugc_backend` as the initial **Dogfood Repository**.
- "Wiki the repo" can mean bulk import or task-driven curation. Resolved: use **Incremental Wiki Curation** for the dogfood rollout.
- "Continue designing" now means producing concrete harness artifacts. Resolved: proceed in the **Artifact Design Stage**.

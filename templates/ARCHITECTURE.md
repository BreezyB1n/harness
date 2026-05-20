# Architecture

This document is an agent-oriented architecture map. It should help an agent locate code paths, understand runtime boundaries, identify risky areas, and choose validation surfaces.

## System Purpose

Describe what this repository owns in one or two paragraphs.

## Primary Flows

List the most important runtime flows. For each flow, include:

- Entry point
- Main modules
- External systems touched
- State or configuration read/write points
- Validation command or observation point

## Module Map

| Area | Path | Owns | Start Here | Notes |
| --- | --- | --- | --- | --- |
| Example | `path/to/module` | Example responsibility | `path/to/file.ext` | Risk or boundary note |

## Configuration Model

Describe:

- Where configuration is stored
- Read path
- Merge order
- Runtime override path
- Environment-specific behavior
- How to verify active config

## External Systems

| System | Purpose | Integration Point | Verification |
| --- | --- | --- | --- |
| Example | Example purpose | `path/to/file.ext` | Command, log, or runbook |

## Data And State Ownership

Describe durable state, caches, queues, sandboxes, generated files, or runtime sessions this repo owns or mutates.

## High-Risk Areas

List code paths that require extra care, such as:

- Runtime routing
- Environment selection
- Prompt/config merge behavior
- Session ownership
- Deployment side effects
- User-visible state transitions

## Where To Start

Map common task types to first files or docs:

| Task Type | Read First | Why |
| --- | --- | --- |
| Example bug | `path/to/file.ext` | Entry point for the flow |

## Validation Surface

Document common validation commands and what each proves.

| Command | Proves | When To Use |
| --- | --- | --- |
| `command here` | Behavior proven | Task type |

## Known Gaps

List important unknowns. Move confirmed facts into the relevant section as tasks validate them.

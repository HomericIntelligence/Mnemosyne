---
name: planning-uninspectable-system-assumptions
license: BSD-3-Clause
description: "Write an implementation plan for a system you cannot inspect without presenting invented paths, infrastructure, or baseline metrics as facts. Use when a plan request supplies no repository, code, or telemetry."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: unverified
tags:
  - planning
  - implementation-plan
  - no-repository
  - unsupplied-context
  - assumptions
  - invented-metrics
  - file-paths
  - baseline-measurement
  - observation-vs-proposal
  - generic-prompt
---

# Plan Without an Inspectable System: Separate Observations from Proposals

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Write a concrete, detailed implementation plan when the request supplies no repository, code, or telemetry, without presenting invented paths, infrastructure, or baseline metrics as facts. |
| **Outcome** | Planning discipline from one authoring session; not applied to a later implementation. |
| **Verification** | unverified — the source was a written plan, not an executed change. |

A plan request can name only the system class, for example "a Python API". It can supply no
repository, framework, file tree, traffic data, or infrastructure facts. The plan can still be
concrete. Cache TTL values, key format, invalidation policy, error fallback, and test cases are
decisions the planner owns. The current latency, the existing infrastructure, and the file layout
are observations and need a source. Do not replace a missing source with a plausible value.

## When to Use

- A request asks for an implementation plan for a service or library and supplies no repository,
  file tree, stack, telemetry, or measured baseline.
- No checkout or target access exists, so a probe cannot confirm a claim about the current system.
- A draft names concrete file paths, a framework, a shared dependency, or existing infrastructure
  that came from convention or memory, not from the request or a source read.
- The Problem section contains baseline figures such as latency, error rate, request mix, or pool
  utilization with no measurement source.
- A reader could implement the plan as if its environment details were observed facts.

## Verified Workflow

> **Warning:** This is a planning-discipline heuristic from one authoring session. It was not
> validated by a later implementation or review.

### Quick Reference

```text
Planner-owned decisions (state as design choices):
  cache store, key format, TTL values, invalidation policy, failure fallback, test cases
Requires a source (cite it, or write a measurement step or marked assumption):
  baseline latency and load, existing infrastructure, framework, exact file layout
Check: if a sentence describes the system as it is today, name its source. Without a source,
       rewrite it as a measurement step or an assumption at that point.
```

### Suggested Approach

1. **Classify each concrete detail as a decision or an observation.** Decisions define the change
   the planner proposes. Observations describe the system as it is now. Decisions can be firm.
   Observations need the request, a source read, or a measurement.
2. **Keep the decisions concrete.** Do not weaken TTL values, invalidation behavior, or failure
   handling into vague prose because the environment is unknown. Those are proposals the planner
   can own. Qualify only the details that describe the existing system.
3. **Replace invented baselines with measurements.** Write the measurement as a step and keep the
   figure as a placeholder. For example: "Record p95 handler latency and database connection-pool
   use before the change. Set the target as a reduction from the recorded baseline." Do not write
   a numeric baseline unless the request supplied it or a source shows it.
4. **Turn infrastructure claims into assumptions with a check and a fallback.** For example: "The
   design assumes a shared cache service is available. Confirm this in the deployment
   environment; if it is absent, use the in-process fallback in step N." This keeps the
   recommendation and removes the unsupported fact.
5. **Name files by role when the layout is unknown.** Use the module that owns the route or
   handler, or a glob pattern, and make locating it the first implementation step. If exact paths
   matter, ask for the repository or file tree. If the plan shows an example layout, label it as
   assumed and confirm it before edits.
6. **Mark the assumption at the point of use.** A closing assumptions list does not correct a
   sentence in Problem or Files that states the invented detail as fact. Rewrite that sentence
   (see [planning-self-identified-defects-must-be-fixed-not-noted](planning-self-identified-defects-must-be-fixed-not-noted.md)).
7. **Deliver the plan, and name the missing input.** Do not block the plan when its decision
   structure can stand alone. After the deliverable, state the one missing input that would most
   improve it, such as the repository or a baseline measurement.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Attempt 1 | Stated baseline figures (query latency, repeat-request share, connection-pool utilization) as current conditions of the API. | The request supplied no repository or telemetry, so the figures had no measurement source. A reader could use them to judge the change as if they were data. | Without a measurement source, write the measurement step and a placeholder, not a current-state number. |
| Attempt 2 | Listed concrete modules for a cache client, decorated views, and an admin command, and specified a singleton client, for a request that named no framework or layout. | The paths and framework came from convention. The plan implied that these files exist. | Use role-based targets or glob patterns, mark one example layout as assumed, and locate the real files first. |
| Attempt 3 | Claimed the cache service is already used by other services in the infrastructure to justify the store choice. | The environment claim was unsupported. If it is false, the connection and deployment design is wrong. | State infrastructure as an assumption with a verification step and a fallback. |

## Results & Parameters

### Configuration

```yaml
plan-detail:
  state-as-design-decision:
    - cache store and key format
    - TTL values and invalidation policy
    - fallback when the cache is unavailable
    - acceptance tests
  require-source-or-mark:
    - baseline latency, error rate, and load figures
    - existing infrastructure and shared dependencies
    - framework and file layout
    - exact paths in the Files section
  mark-at-point-of-use: true
```

### Expected Output

- Every current-state claim has a source, a measurement step, or an explicit assumption label in
  the same section.
- The Files section uses role-based targets or identifies its layout as an assumed example.
- Baseline figures appear as placeholders or as measurement steps, not as invented numbers.
- Decision details stay concrete, and the plan remains usable without the missing input.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Generic planning session | Six-section cache-layer plan written with no repository or telemetry supplied | Planning-only observation; no implementation or review was executed. |

## References

- [planning-pr-body-numeric-claims-source-derived](planning-pr-body-numeric-claims-source-derived.md)
  — numeric claims when a probe target exists.
- [planning-pr-open-file-scope-via-git-diff](planning-pr-open-file-scope-via-git-diff.md) — file
  paths when a repository is available.
- [planning-pr-open-load-bearing-assumption-hygiene](planning-pr-open-load-bearing-assumption-hygiene.md)
  — probe or hedge a load-bearing assumption.
- [planning-self-identified-defects-must-be-fixed-not-noted](planning-self-identified-defects-must-be-fixed-not-noted.md)
  — correct the actionable text instead of adding a caveat.

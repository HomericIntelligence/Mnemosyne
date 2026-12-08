---
name: provider-aware-timeout-defaults
description: "Choose the default budget of a per-stage --*-timeout flag from the provider that will run the stage, not from a shared constant. Use when an automation pipeline exposes per-stage timeout flags whose omission selects a configured default, and providers show materially different measured runtimes for the same work."
category: architecture
date: 2026-12-08
version: "1.0.0"
user-invocable: false
tags: [timeout, provider, default, pipeline, budget, precedence]
---

# Provider-Aware Timeout Defaults

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-08 |
| **Objective** | Resolve the default budget of a per-stage timeout flag from the provider that will run the stage, instead of a single shared constant. |
| **Outcome** | The provider-aware default map let a slow provider complete its first attempt without exhaustion; a shared 1800 s budget had failed three attempts at ~1800 s each. |

## When to Use

- A CLI exposes per-stage `--*-timeout` flags whose omission selects a configured default.
- The same stage can run under different agent providers, and providers show materially different measured runtimes for identical work.
- A non-zero shared default silently short-circuits adaptive retry or other provider-specific budget tuning, because the wrapper returns the configured value verbatim whenever it is greater than zero.
- A precedence regression test asserts that omission selects a fixed default even when the resolved provider may differ.

## Verified Workflow

### Quick Reference

```bash
# The CLI layer carries the flag with default=None.
# The config layer resolves the omitted value from the stage's resolved
# provider (or falls back to the global provider) and applies a
# provider -> budget map after stage resolution.

# Resolution order:
#   explicit flag  >  provider-aware default  >  shared default
# A None flag means "use the resolved provider's default".
# An explicit flag always wins and is validated like any other accepted value.
```

### Suggested Approach

1. Keep the flag default as `None` in the parser. A non-zero default is a shared constant. It cannot express a per-provider value, and it also short-circuits adaptive logic: a wrapper that returns the configured value verbatim whenever it is greater than zero means an adaptive ladder never fires.
2. In config resolution, read the provider resolved for the stage (for example the stage's resolved spec provider, with the global provider as fallback). Apply a provider-to-budget map. Use the shared default for providers with no map entry.
3. Resolve this value late, after the stage spec has resolved, not in the parser and not before the stage's provider is known.
4. An explicit operator flag always wins. Keep the same domain rule for the explicit path.
5. Measure before generalizing the map. A shared map chosen by opinion alone wastes fast-provider budget and says nothing about the slow provider it was meant to fix. A measured attempt by the slow provider, followed by one clean attempt at the new default, is the evidence.
6. Test precedence as a matrix: explicit flag beats the provider-aware default; omitted flag resolves to the resolved provider's budget; omitted flag with a provider outside the map falls back to the shared default. Include a case where the stage is resolved to a different provider than the global default.

### Why not a uniform taller budget

A uniform 7200 s for every provider would cover the slow provider. It would be worse overall: fast providers would burn hours of capacity they do not need, the budget would carry no measured evidence, and the map could not express the difference between the fast and slow providers. The provider-aware map expresses exactly that difference, with the shared default as the fallback.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Shared 1800 s default for the stage | An OpenCode-class planner ran with the shared default: three attempts (one initial plus two retries), each timing out at ~1799 s, queue disposition FAIL, wall time ~91 minutes | The provider's measured runtime (~46 minutes) exceeded the shared default. The non-zero default short-circuits the adaptive retry ladder, so no retry reached a larger budget | Measure the provider's real runtime first; let the omitted default follow the provider |
| Uniform taller budget (e.g. 7200 s for every provider) | Fix the slow provider by raising the one shared default | Wastes fast-provider capacity and records no measured evidence; the budget is indistinguishable from a constant, so the difference between providers is lost | Reject. Use a provider-aware map; the shared default is the fallback for unmapped providers |

## Results & Parameters

### Configuration

```yaml
provider_plan_timeout_defaults:
  opencode: 7200
  opencode2: 7200
  other: 1800
explicit_flag_precedence: always-wins
```

### Expected Output

- An omitted flag resolves to the resolved provider's budget.
- An omitted flag for an unmapped provider resolves to the shared default.
- An explicit flag always wins and is validated.
- The precedence test matrix passes for at least one mapped provider, one unmapped provider, and one explicit-flag case.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An automation pipeline | Plan/plan-review stage budget resolution for a new stage-provider contract | Measured a slow OpenCode-class planner at ~46 min per plan; three 1800 s attempts all timed out. After the provider-aware default landed, one plan completed in one attempt at the new budget. |

## References

- [timeout-refactor-env-var-to-cli-pitfalls](timeout-refactor-env-var-to-cli-pitfalls.md) - the CLI-layer omission and positive-domain contract; the provider-aware default is one layer down in config resolution.
- [hephaestus-agent-timeout-refactor-planning-risks](hephaestus-agent-timeout-refactor-planning-risks.md) - timeout-alias and contract preservation during refactors; does not cover provider-dependent budgets.
- [timeout-centralization-plan-risk-review](timeout-centralization-plan-risk-review.md) - centralization planning risks, unverified as executed.

---
name: pipeline-routing-budget-terminal-vs-retry-paths
license: BSD-3-Clause
description: "Classify routing-table failure reasons as budget-consuming retries or unbudgeted exits (terminal, cross-stage fail-back, or self-loop fail-back that returns before stage bookkeeping), verify the production mechanism that bounds repeated re-entry, and enforce the classification with property tests. Use when: (1) a routing table maps fail-route reasons to budget keys or None, (2) a completeness assertion fails because a new fail-route reason has no budget-map entry, (3) a reason routes to its own stage but the handler returns before the stage increments its retry or round counter, (4) writing or reviewing hypothesis property tests for budget exhaustion, or (5) a comment names a stage hard cap as the bound on repeated re-entry."
category: testing
date: 2026-07-04
version: "1.1.0"
user-invocable: false
verification: verified-ci
tags:
  - pipeline
  - routing
  - budget
  - terminal-paths
  - retry-loops
  - fail-back-exit
  - self-loop
  - safety-cap
  - property-based-testing
  - hypothesis
  - queue-automation
  - budget-attribution
  - work-items
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pipeline-routing-budget-terminal-vs-retry-paths.history"
history-cleanup-date: "2026-09-20"
---

# Pipeline Routing Budget: Terminal, Retry, and Fail-Back Exit Paths

Classify each failure reason in a queue-automation routing table as a budget-consuming retry or an
unbudgeted exit. Verify which production mechanism bounds repeated re-entry. Enforce the
classification with property-based tests.

## Overview

| Item | Details |
| ------ | --------- |
| Date | 2026-07-04 |
| Objective | Give each routing-table failure reason one correct budget classification: a retry budget key, or `None` for terminal exits, cross-stage fail-back exits, and self-loop fail-back exits that return before stage bookkeeping. |
| Outcome | One classification rule, its property-test invariants, and the enforcement site that bounds unbudgeted re-entry. This entry absorbs a duplicate entry with the same intent. |
| Verification | verified-ci for the routing-table classification and property tests; verified-local for the self-loop fail-back branch. |

## When to Use

- A routing table maps failure reasons to budget keys or to `None` for unbudgeted reasons.
- A routing property test asserts that every declared fail-route reason has an explicit entry in the
  reason-to-budget map, and collection fails until you add the missing entry.
- A failure reason routes back to the same stage, and you must decide whether it consumes a
  per-stage retry budget.
- The stage handler for a failure returns before the stage increments the round or retry counter
  that its own hard cap checks.
- You write or review hypothesis property tests for budget exhaustion, termination, or routing
  invariants.
- A test comment or review comment names a stage hard cap as the bound on repeated re-entry.
- A terminal, fail-back, or self-loop reason is mapped to a budget key, or a budget-consuming retry
  is mapped to `None`.

## Verified Workflow

### Quick Reference

```python
# Reason -> budget key consumed when that reason repeats.
# None = unbudgeted: the stage counter is not incremented on that path.
_REASON_BUDGET: dict[str, str | None] = {
    # Terminal exit: routes to FINISHED.
    "no_pr": None,
    # Cross-stage fail-back: leaves the current stage.
    "agent_error": None,
    # Self-loop fail-back: routes to the same stage, but the handler returns
    # before the stage increments its round or retry counter.
    "content_uncovered": None,
    # Budgeted retry: the handler increments this counter on the same path.
    "retry_iteration": "stage_iter",
}

# Completeness check at collection time: every declared fail-route reason must
# state whether it consumes a budget.
assert set(DECLARED_FAIL_REASONS) <= set(_REASON_BUDGET)
```

### Suggested Approach

#### 1. Classify each reason by the handler path, not by the route target alone

| Handler behavior on the reason path | Route target | Budget map value |
| --- | --- | --- |
| Increments the stage retry counter, then re-enters the stage | Same stage | Budget key |
| Returns before the stage increments its retry or round counter | FINISHED or another stage | `None` |
| Returns before the stage increments its retry or round counter (self-loop fail-back) | Same stage | `None` |

A self-loop route does not make a reason budget-consuming. If the failure path returns before the
stage increments its bookkeeping counter, the reason consumes no per-stage budget. Map it to
`None`. Read the handler code to confirm the classification. The routing table alone does not show
which counter increments on each path.

#### 2. Verify the bound that limits repeated re-entry

A stage hard cap usually compares the stage's own round counter in one handler, such as the non-go
handler. It bounds only the paths that reach that handler and increment that counter.

Every fail-back result passes through the coordinator's fail-back router. The router increments one
per-item fail-back counter for each fail-back result. It finishes the item when the count exceeds
the global fail-back safety cap. The cap is commonly the sum of all declared route budgets. This
bound covers every unbudgeted fail-back, including self-loop fail-back exits.

Before you write a comment or review finding that names a bound:

1. Find the line that increments the counter the bound checks.
2. Confirm that the reviewed failure path reaches that line before it returns.
3. Find the enforcement site of each fallback bound, including the coordinator's global fail-back
   cap.
4. Name the mechanism that runs on that path. Do not attribute the bound to a stage cap whose
   counter does not increment on that path.

#### 3. Write property tests for the budget invariants

- Completeness: assert that every fail-route reason declared in the routing table appears in the
  reason-to-budget map. This collection-time assertion stops a new route reason from existing
  without a declared budget classification.
- Budget exhaustion: generate sequences of budgeted reasons longer than the total budget sum.
  Track the budget counters. Assert that the item reaches FINISHED and that the number of
  budget-consuming steps stays within the global bound.
- Mixed sequences: generate sequences from all declared reasons plus an unknown reason. Assert that
  the walk stays in the stage set, consumes no more budgeted steps than the global bound, and that
  FINISHED is absorbing after a budget is exhausted. Unbudgeted reasons resolve through the routing
  table. The coordinator's step semantics and global fail-back cap bound them in production.
- Track whether a budget was actually consumed. Assert FINISHED for the exhaustion case only. Avoid
  vacuous assertions such as "the stage is a valid stage name".
- Ceiling: for each budgeted reason, assert that its declared budget is at least 1.

#### 4. Audit existing fixtures

Search the test tree for the reason-to-budget map and check each entry:

```bash
grep -rn "_REASON_BUDGET\|ROUTES" tests/ --include="*.py" | head -20
```

Check that each map value matches the handler behavior. Use a budget key when the path increments a
stage counter. Use `None` when the path returns before bookkeeping.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Assume all reasons have a budget key | Mapped a terminal reason to a budget key in the fixture | The reason is a one-shot terminal path that routes to FINISHED. It consumed budget and requeued a terminal item | Map terminal paths to `None`. Map a retry path to a budget key only when the handler increments the counter |
| Map the budget correctly but leave the route target wrong | Fixed the budget value but left the route target on a retry loop | The budget and the route contradicted each other, and orchestration could hang | Check the pair: `ROUTES[reason] == FINISHED` requires a `None` budget value |
| Assume a same-stage route consumes budget | Mapped a self-loop fail-back to the stage retry budget because its route target equals the current stage | The handler returned before the stage incremented its round or retry counter. The budget was never consumed, and that counter did not bound the loop | Classify by handler behavior. A self-loop that returns before bookkeeping is unbudgeted (`None`) |
| Name a stage hard cap as the re-entry bound | Wrote a test comment that said the stage hard cap bounds repeated re-entry for an unbudgeted self-loop | The hard cap is checked only in a different handler against a counter that the self-loop path never increments. The coordinator's global fail-back cap is the real bound | Find the enforcement site and the counter increment before you name a bound |
| Write one unit test for each reason | Hardcoded one test function for each reason | Maintenance burden grew, and a new reason needed a new test | Use property-based tests that sample all declared reasons |
| Use a constant strategy for the reason list | Passed one hardcoded reason to hypothesis | Hypothesis exercised only one path | Sample all declared reasons with a sampling strategy |
| Check only budget consumption | Asserted the budget value but skipped the route target check | A terminal reason that routed to a retry stage went undetected | Assert both the budget value and the route target |
| Skip the budget ceiling test | Property tests checked only per-item consumption | A budget ceiling set to 0 was not detected | Assert that each budgeted reason has a ceiling of at least 1 |
| Assume all error reasons are terminal | Treated a fail-back error reason as a terminal exit | A fail-back exits one stage but continues in another stage | Read the routing table to distinguish terminal exits from fail-back exits |
| Fix only one reason in a stage | Fixed one misclassified reason and missed sibling reasons in the same stage | Similar errors stayed in the stage map | Audit all exit reasons in the stage when you fix one |
| Mix routing and budget in one table | Combined the route target and the budget value in one tuple | The two concerns became ambiguous | Keep the routing table and the reason-to-budget map separate |
| Use a vacuous assertion | Asserted only that the stage is a valid stage name | The assertion was always true and proved nothing | Track budget consumption. Assert FINISHED only when a budget is exhausted |

## Results & Parameters

### Classification checklist

```text
For each fail-route reason in ROUTES:
  if the handler increments a stage counter on this path:
      _REASON_BUDGET[reason] = budget_key
  else:
      _REASON_BUDGET[reason] = None
```

### Invariants

- Terminal reason (route target FINISHED): `_REASON_BUDGET[reason]` is `None`.
- Cross-stage fail-back exit: `_REASON_BUDGET[reason]` is `None`.
- Self-loop fail-back that returns before stage counter bookkeeping:
  `_REASON_BUDGET[reason]` is `None`. The coordinator's global fail-back safety cap bounds repeated
  re-entry.
- Retry path that increments a stage counter and re-enters the stage: `_REASON_BUDGET[reason]` is
  the matching budget key.
- Every declared fail-route reason has an explicit `_REASON_BUDGET` entry: a key or `None`.

### Budget tiers and ceilings

Retry paths can use different budget keys, such as a general retry budget, a test-fix budget, or a
discovery budget. Each key has its own declared ceiling. Terminal and fail-back paths consume no
budget from any key. A budget key with a ceiling below 1 is invalid for a retry path.

### Property test structure

```python
# 1. Generate sequences of failure reasons.
# 2. Simulate item routing with per-item budget counters.
# 3. Track whether any counter exceeds its declared budget.
# 4. Assert FINISHED only for exhausted budget sequences.
# 5. Bound the budget-consuming steps by the total budget sum.
```

### Expected output

- The completeness assertion passes after every declared fail-route reason has a budget-map entry.
- Budget-exhaustion property tests reach FINISHED within the global budget bound.
- Each unbudgeted self-loop fail-back cites the coordinator's global fail-back cap as its bound,
  not a stage hard cap that does not run on that path.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A queue-based automation pipeline | Routing-table reason-to-budget map and property tests | Terminal and retry budget classification and property tests verified in CI |
| An automation pipeline review stage | Self-loop fail-back returns before stage round bookkeeping | Reason maps to `None`; the coordinator's global fail-back safety cap bounds repeated re-entry (verified locally by source inspection) |

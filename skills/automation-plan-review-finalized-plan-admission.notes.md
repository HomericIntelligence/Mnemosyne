# Notes: Plan Review Admit a Durable Finalized Plan

Supporting evidence for
[automation-plan-review-finalized-plan-admission.md](automation-plan-review-finalized-plan-admission.md).
Identifiers are generalized. No host paths, repository names, or issue numbers appear in
this file.

## Observed loop

One item in a long-running automation queue looped between planning and plan review for
about 15 hours. The log held 136 entries for the item. The two outcomes repeated about once
per minute:

```text
plan_review:<item>: approved canonical plan missing at admission; forcing a new planning epoch
planning:<item>: verified Athena finalized plan; advancing
```

The planning stage held durable authority from a sealed finalize record in the issue body.
The plan review stage read only the comment journal. The intermediate plan and review
comments were absent from the journal, so the plan review admission returned a fail-back
with the reason for a changed plan. The routing table maps that reason to planning. Planning
then fast-forwarded on the same seal again.

The planning stage fast-forward printed the advance outcome immediately after each
fail-back. The item never reached implementation.

## Why the fail-back cap did not stop it

- The coordinator keeps the fail-back count in the item payload.
- The cap equals the sum of all declared route budgets.
- A loop restart re-seeds each item from the issue state and rebuilds the payload.
- The log showed several restarts during the loop window. Each restart reset the count.

The count bounded one process lifetime only. The deterministic disagreement returned after
each re-seed. Do not treat the cap as termination evidence for a repeating pair of outcomes.

## Verified change

- Plan review admission gained one branch before the missing-plan outcome.
- The branch is active only when the payload carries the finalized-plan flag.
- It checks the durable label state with the planning stage's label check. An operator skip
  label makes the check false, so the branch makes no decision.
- It calls the planning stage's authority helper with the same snapshot and the same
  dry-run label requirement. No verification code is copied.
- On a current authority it clears stale plan payload fields (plan text, plan revision,
  reviewed plan body, prior review) and returns ADVANCE with the note
  `Athena finalized plan remains approved`.
- On a read error or a drifted body or label set it logs a warning and falls through to the
  ordinary missing-plan admission.
- The admission branch does not write labels, comments, or state.
- The planning package re-exports the two private helpers with the same private
  re-export pattern that the package already uses for another stage-to-stage helper.

## Behavior tests

- Bound finalized-plan payload, current plan-go labels, no plan comments: returns ADVANCE
  with the finalized-plan note, records no GitHub mutation, and removes the stale plan
  payload fields.
- Same input with an operator skip label: returns the ordinary missing-plan FAIL_BACK with
  the `plan_missing` reason, records no GitHub mutation, and keeps the skip label.
- Bound flag with a live issue body that has no finalize record: returns the ordinary
  `plan_changed` FAIL_BACK and records no GitHub mutation.

## Validation evidence

- Focused plan-review stage tests: 124 passed, including the three new cases.
- Focused planning stage tests: 128 passed.
- Lint on the changed files: clean.
- Type check on the changed package modules: clean.

## Operator action during the loop

The operator applied the skip label to the looping item while the loop was running. The
planning stage checks the skip label before the finalized-plan fast-forward and returns SKIP.
The item then stayed parked. The other items in the loop kept their worker slots. Remove the
skip label after the fix is deployed and the item should resume.

## Limits

- The fix was verified with focused stage tests, lint, and type checks. A live rerun that
  logs the finalized-plan admission advance was not observed in the fix window.
- The verification did not cover a cluster-level rollout of the fixed tool.

---
name: planning-verify-claimed-absent-control-before-enforcing
description: "Verify a claimed-absent control (gate, check, guard, or detection) at HEAD across every execution surface, including deployment and wrapper scripts, and classify its trigger coverage before planning new enforcement. Use when an issue, plan, or review says that nothing gates, detects, requires, or enforces a behavior, or that a missing gate must be added."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - planning
  - premise-verification
  - absence-claim
  - enforcement-gate
  - deployment-script
  - wrapper-script
  - trigger-coverage
  - git-history
  - issue-evidence
  - plan-review
---

# Planning: Verify a Claimed-Absent Control Before You Enforce

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Correct a claim that no control gates, checks, or detects a behavior before a plan designs new enforcement from that claim. |
| **Outcome** | Operational. In the source case, the plan and the round-1 review accepted the issue's statement that nothing enforced the requirement. The deployment script already enforced it, but only when a deployment ran. The plan re-anchored on the enforcement split, and the review evidence was corrected on the record. |

An issue records an observation at one revision. "Nothing requires, records, or detects this" can be true from the reporter's view and false at HEAD. Application modules and decision records can show no enforcement while a deployment, wrapper, release, or scheduled script performs it. An existing check can also cover only one trigger. Before you plan a new gate, prove the absence at HEAD across all execution surfaces, date each mechanism you find, and measure what its trigger covers.

## When to Use

- An issue or plan says that nothing gates, checks, records, or detects a behavior, or that no process enforces an invariant.
- A plan proposes a new pre-deployment check, admission gate, drift detector, or guard for a requirement that the issue calls unenforced.
- A review finding states that an execution path does not observe a condition.
- An issue cites an observation date near or after recent commits that touch execution scripts.
- A cited decision record does not describe a control that a script implements.

## Verified Workflow

### Quick Reference

```bash
# 1. List execution surfaces that the issue did not cite.
git ls-files | grep -E '(deploy|release|rollout|wrapper|entry|run|apply|install|migrate)[^/]*\.(sh|bash)$'
# Also check CI definitions, service units, and scheduled jobs.

# 2. Search scripts for the observable effect, not for the issue's wording.
git grep -nE 'refus|abort|fail|reject|require|check|verif' -- '*.sh' '*.yml' '*.yaml'

# 3. Date the introducing commit and compare it with the issue's observation date.
git log --follow --format='%h %ad %s' --date=short -- <script-path>
git log -S '<enforcing-command-or-condition>' --format='%h %ad %s' --date=short -- <script-path>
```

### Suggested Approach

1. **Write the absence claim as a checkable premise.** Record the behavior that the issue says nothing enforces, and the date of the issue's observation. Do not use the issue's wording as the only search pattern.
2. **Sweep every execution surface.** Include the cited application module, the deployment and release scripts, wrapper scripts, entry points, CI job definitions, scheduled jobs, and service units. An enforcement script usually lives outside the issue's cited paths and uses different words.
3. **Search for the observable effect.** Look for an exact-set comparison, a nonzero exit, a refusal message, a recorded hash, or a fail-closed branch. A match inside a helper function is not active until you prove that a caller runs it.
4. **Date the mechanism and read its trigger.** Use `git log -S` to find the introducing commit. Record the order of three dates: when the drifted state started, when the mechanism was introduced, and when the issue was observed. Also record what starts the mechanism: every deployment, every timer tick, on demand, or never.
5. **Classify the absence claim.** Use one of these cases:
   - **Confirmed absent:** no surface enforces the condition. Plan the new enforcement and cite the sweep.
   - **Present, introduced after the observation:** the claim was true at filing and is now stale. Record the timeline and re-anchor the plan on the enforcement split.
   - **Present, introduced before the observation, but the trigger did not run:** the claim is wrong about the mechanism, and the observed failure is still real. The gap is the uncovered trigger, not the missing mechanism. Do not build a second check at the same trigger.
   - **Present and every ask is already satisfied:** report the evidence and close the issue as already fixed.
6. **Re-anchor on the enforcement split.** For each enforcement surface, classify it as:
   - enforced automatically and fail-closed at a named trigger;
   - detected on a schedule after the fact;
   - asserted only on demand by an operator; or
   - recorded future work with an explicit owner and boundary.

   Plan only the uncovered gap. A check that runs only when a deployment starts leaves the interval between deployments unobserved. A check that verifies after a mutation does not prevent the mutation. Name the trigger each missing path needs.
7. **Correct the record.** When the absence claim came from a plan or a review finding, state the corrected evidence in the next author or reviewer round. Name the script, the line range, the introducing commit, and the effect on each requirement. Do not resolve the finding silently.
8. **Keep the outcome honest.** A present mechanism does not make the whole issue moot. If the issue still has live asks, such as detection independent of the trigger, an operator command, or a decision record, record them as the remaining work and state which requirement is already enforced.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Trust the issue's absence claim | Planned a new gate because the decision record did not describe one | The decision record governed topology and authorization; the actual check lived in a deployment script | Treat execution scripts as separate premise surfaces |
| Search the cited modules only | Grepped the application package and found nothing | The enforcement was a wrapper script outside the package and outside the cited paths | Sweep deployment, wrapper, and entry scripts too |
| Treat the existing gate as full coverage | Found a fail-closed gate and treated the requirement as met | The gate runs only when a deployment starts; the drift happened between deployments | Measure the trigger coverage, not only the gate existence |
| Reject the whole issue as moot | Found the existing gate and closed the issue as already shipped | Detection independent of the trigger and the operator surface were still missing | Re-anchor on the enforcement split instead of closing |
| Resolve a stale review finding silently | The reviewer accepted the plan's "no gate exists" premise | The reviewer's own premise was stale and had to be corrected with script evidence | Re-verify each finding's premise before you resolve it |

## Results & Parameters

| Observation | Plan response |
| ----------- | ------------- |
| Mechanism absent from every surface | Keep the planned enforcement and cite the sweep |
| Mechanism present, introduced after the observation | Record the timeline and re-anchor on the enforcement split |
| Mechanism present, introduced before the observation, trigger not run | Keep the observed failure as real; plan detection for the uncovered window; add no second gate at the covered trigger |
| Mechanism present and every ask already satisfied | Report the evidence and close the issue as already fixed |
| Recorded claim in a prior plan or review | Correct the evidence in the next round with the script, line range, commit, and dates |

### Expected Output

- The absence claim is classified as confirmed, stale with a present trigger-gated mechanism, or stale and void.
- Each existing mechanism has a script path, a line range, a trigger, and the introducing commit date.
- The plan names the residual gap by trigger, or states that no gap remains.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| (generalized) | Planning and review rounds of a schema-release task | A deployment script enforced the claimed-absent check at one trigger. The plan was re-anchored on the enforcement split, and the round-1 review evidence was corrected. |

## References

- [planning-check-already-shipped-before-planning](planning-check-already-shipped-before-planning.md)
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md)
- [automation-moot-issue-regression-guard-pattern](automation-moot-issue-regression-guard-pattern.md)
- [notes](planning-verify-claimed-absent-control-before-enforcing.notes.md)

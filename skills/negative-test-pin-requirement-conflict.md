---
name: negative-test-pin-requirement-conflict
license: BSD-3-Clause
description: "Detect a requirement conflict when a rewritten test pins a refusal or error as the expected result. Use when a test-alignment change expects a permission error or failure while an open requirement asks for the success path, its rationale says the positive case cannot run in CI, a gate still resolves the expected identity from an old account field, or a split-identity deployment stops on a recorded identity mismatch."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [negative-test, test-pin, requirement-conflict, test-alignment, rewritten-expectation, identity-resolution, service-group, split-identity, planner-premise, stale-gate, positive-red-test, permission-error]
---

# Rewritten Negative Test Pins a Requirement Conflict

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Find a live requirement conflict when a test-alignment change rewrites a failing test to expect a refusal, error, or permission failure. |
| **Outcome** | Treat the pinned refusal as a residual defect, not as settled behavior. Plan a positive behavior-first test and the gate repair. |

A green test does not prove intent. A test that was recently rewritten to expect a failure can encode the exact defect that the governing issue asks to remove. The rewrite removes the red signal, and a later reader can mistake the green suite for evidence of a settled design.

## When to Use

- A recently changed test now asserts a refusal, error, or permission failure where an open requirement asks for the success path.
- The test change says it aligns with the design and gives a reason why the positive case cannot run, for example a fused identity, a privileged host, or a condition that CI cannot express.
- A resolved identity value changed its source, for example from an account record field to a configured group, and a gate still compares a recorded value against the old source.
- You plan an issue whose named surfaces already work at the base commit, and a remaining gate fails only when the account field differs from the configured value.
- A test passes after a test-only commit, and no production file changed with it.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the test-alignment change and its rationale.
git show <test-alignment-commit> -- <test-path>

# 2. Compare the pinned expectation with the governing requirement text.
gh issue view <issue-number> --json title,body --jq '.title, .body'

# 3. Find the production gate the test exercises, and read how it computes the expected value.
git show <base>:<production-path> | grep -nE '<old-field>|<gate-name>'

# 4. Sweep every gate that still reads the old source field.
git grep -n '<old-account-field>' <base> -- '<source-root>'
```

Decision rule: when the requirement asks for the success path and the rewritten test expects the refusal, the pin is a requirement conflict. Plan a positive behavior-first test that is red at the base commit and the gate repair. Do not record the green pin as proof of intended behavior.

### Suggested Approach

1. Read the rewritten test diff and its justification. Record the exact expected failure and the stated reason that the success path is unavailable. Treat that reason as a self-imposed constraint, not as authority. The requirement text remains the authority.
2. Compare the expectation against the governing requirement. If the requirement asks for the success case, the pin is a requirement conflict, not a design decision.
3. Locate the production gate that the test exercises. Read how the gate computes the expected identity. A gate that rebuilds the expected value from the old source, while the identity resolver already reads the configured source, is a residual defect of the same class as the original issue.
4. Sweep the source tree for other gates that read the old source field. The original change can update the main resolver and its named surfaces and still leave an operator or retirement gate on the old field.
5. Plan one positive behavior-first test that runs the success path with the split identity, and keep one negative test for the truly invalid condition, such as a process identity mismatch. Convert the pinned negative case; do not delete the guard.
6. Re-read the rewritten test comment when you plan the fix. Its "not expressible" or "requires fused identity" note marks the code constraint to remove, and it marks the red test for the plan.
7. If the production surfaces already work and the test-alignment change is the only recent change, do not plan a no-op. Report the shipped surfaces with their evidence, then plan only the residual gates and the split-identity tests.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Trust the green aligned test | Treated the rewritten expectation as settled design and planned no work | The test pinned the refusal that the open requirement rejects | Compare the pinned expectation with the requirement text before treating it as an invariant |
| Sweep only the surfaces named in the issue | Checked the named surfaces and stopped | An operator gate and a reconciliation gate still resolved the expected identity from the old account field | Grep the old field after a resolver source change and inspect each gate that compares a recorded value |
| Treat the test rationale as authority | Accepted the claim that the positive case needs a fused identity as a requirement | The rationale described a constraint of the current code, not a requirement | The requirement text outranks a test comment |
| Replace the guard with a success-only test | Removed the negative case when converting the pin | The real invalid condition lost its guard | Convert the pinned negative case to a positive case and keep a negative test for a true mismatch |
| Plan a full reimplementation | Re-planned every fix named by the issue | The merged fix already covered the named surfaces, and the audit work was only the remainder | State the shipped evidence, then plan only the verified gaps |

## Results & Parameters

### Configuration

```yaml
decision:
  requirement_asks_success: true
  rewritten_test_expects_failure: true
  gate_reads_old_source: true
  plan: positive_red_test_plus_gate_repair
  keep_negative_case: true   # only for a true invalid condition
sweep:
  old_field: "<account-record field name>"
  scope: "<source root>"
```

### Expected Output

- One positive behavior-first test that fails at the base commit with the split identity and passes after the gate repair.
- One negative test that still refuses a truly invalid identity.
- A sweep result that names every gate reading the old source field.
- A written requirement comparison that names the conflict and the governing text.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| An issue-planning session on a repository whose service identity resolver changed from an account primary group to a configured group | A test-alignment change pinned the split-identity refusal while the open issue required the success path; the plan found two gates still reading the account field | Generalized from a planning review; see [notes](negative-test-pin-requirement-conflict.notes.md) |

## References

- [Planning: verify issue premises before acting](planning-verify-issue-premise-before-implementing.md) — per-ask premise verification and residual scope
- [Stale plan already resolved](stale-plan-already-resolved.md) — verify captured expectations against the current tree
- [Testing stale assertions after a config-channel migration](testing-stale-assertions-after-config-channel-migration.md) — decide how to update a test assertion from the production call site
- [Serialized-identity digest: re-admission, exclusion, and selected variants](descriptor-digest-readmission-additive-fields.md) — keep identity digests stable when a defaulted contract field is added

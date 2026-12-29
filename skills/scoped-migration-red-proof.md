---
name: scoped-migration-red-proof
description: "Preserve and report a deliberately RED compatibility-migration proof, then bind the blocker only to scopes that consume the affected authority. Use when one scoped test proves that a recorded artifact path and a resolved launch path disagree, a migration plan separates dependent and source-only scopes, and the task asks for the exact failure and diagnostic evidence without changing launch behavior."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - migration
  - red-test
  - launch-authority
  - checkpoint
  - drift
  - scope-boundary
  - verification
---

# Scoped Migration RED Proof

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep a compatibility proof exact, report its distinct failure and diagnostic evidence, and stop only the dependent scope. |
| **Outcome** | Operational. A read-only run confirmed the unchanged assertion, the launch-path drift, and the checkpoint-verification evidence. The dependent migration scope stayed blocked, and an independent source-only scope stayed unblocked by that result. |

A compatibility migration can split one launch view into two authorities: a recorded
artifact authority and a resolved configuration authority. A RED test can prove that the
split exists. The proof is not a general status report. It is exact evidence for the scopes
that consume the affected authority.

## When to Use

- A migration plan names dependent scopes and independent source-only scopes.
- A scoped test must remain RED while one authority still controls one path and another
  authority controls the launch path.
- A request asks you to confirm the exact assertion and to say whether separate drift or
  checkpoint evidence still appears.
- A diagnostic stream shows `"effect": "continued"` while the assertion still fails.
- Someone proposes to change the launch path, relax the assertion, or rewrite the expected
  value to make the proof pass.

Do not use this entry for an ordinary red CI check. Use
[PR CI failure triage](pr-ci-failure-triage-preexisting-vs-introduced.md) to classify whether
the failure is introduced, pre-existing, environmental, or stale. Use
[verification evidence audit](verification-evidence-audit.md) when the main task is to bind a
completion claim to runnable evidence.

## Verified Workflow

### Quick Reference

```text
1. Run the exact scoped proof. Keep the command and assertion unchanged.
2. Report the exact failed assertion and the two authorities it compares.
3. Report diagnostic evidence separately from the assertion.
4. Map each evidence stream to the scope that consumes it.
5. State the blocked scope and the scopes this result does not block.
6. Do not change launch behavior, weaken the proof, or claim unrelated tests green.
```

### Suggested Approach

1. **Bind the proof to the requested scope.** Run the exact test node or command named by
   the plan. Record the command, the source revision when available, the exit status, and
   the summary line. Do not broaden the run into the full test suite unless the request asks
   for it.

2. **Name the competing authorities.** State which path each authority owns. For example, a
   recorded pool artifact may own checkpoint verification, while the resolved configuration
   view may own the rendered launch path. Do not collapse the two paths into one "model path"
   label when the failure depends on their difference.

3. **Read the assertion first.** Quote the exact failed assertion and the expected value it
   compares. A captured warning can explain the system state, but it does not replace the
   failed assertion. If the assertion expects the recorded authority and the render uses the
   resolved authority, report that split directly.

4. **Separate the diagnostic streams.** Report each evidence class that changes the decision:
   - launch-path or recipe drift;
   - checkpoint-manifest verification;
   - runtime-contract digest mismatch;
   - engine-argument or parser-record mismatch;
   - component-record mismatch.
   Keep the expected value, observed value, and effect for each line. Do not merge them into
   one generic warning count.

5. **Preserve the RED proof.** Do not change the launch behavior, alter the assertion, copy
   the observed value into the expected side, or add an exception to make the test pass. A
   passing proof after an unrequested product change no longer proves the original split.

6. **Map scope impact through consumers.** A scope that consumes the affected launch authority
   stays blocked. An independent source-only scope that does not consume that authority is not
   blocked by this result. Do not claim that the source-only scope is green; report only that
   this result does not block it.

7. **Report limits.** State which tests ran, which did not, and whether the launch path was
   executed. A render-only or checkpoint-warning observation is not a live launch proof.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| N/A | The direct read-only proof run was successful for this decision. | N/A | No change was necessary. The constraints below record the failure modes this workflow prevents. |
| Extend one RED proof to every scope | Treated the blocked dependent scope as a block for all migration tests. | The scopes consume different authorities, so the failure gave no evidence about source-only work. | Map the blocker through consumers. Block only the dependent scope. |
| Replace the assertion with a warning summary | Reported drift and checkpoint warnings without the exact failed assertion. | The summary lost the authority split that the proof exists to preserve. | Keep the exact assertion and report diagnostics as separate evidence. |
| Repair the proof by changing the product | Changed the launch path or expected value to make the scoped test pass. | The change removed the evidence that the two authorities still disagree. | Preserve the RED proof when the task is verification, not implementation. |

## Results & Parameters

### Configuration

```yaml
proof:
  command: exact_scoped_test_command
  assertion: unchanged
  expected_authority: recorded_artifact_path
  observed_authority: resolved_configuration_path
  product_change: forbidden

evidence:
  assertion: exact_failure_text
  launch_drift: expected_recorded_and_observed_resolved_paths
  checkpoint_verification: expected_valid_manifest_and_observed_error
  other_streams: report_each_expected_observed_and_effect
  continued_effect: does_not_replace_failed_assertion

scope:
  blocked: scopes_that_consume_affected_authority
  not_blocked_by_this_result: independent_source_only_scopes
  claimed_green: false
```

### Expected Output

- The exact command and the exact failed assertion.
- The recorded authority and the resolved authority, with their distinct roles.
- Separate launch-drift and checkpoint-verification evidence, including effect fields.
- A scope statement that blocks only the affected consumers.
- An explicit statement that unrelated scopes are not claimed green.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private serving-platform migration | One unchanged compatibility proof ran read-only. The assertion stayed RED, launch-path drift and checkpoint-verification evidence remained, and no product file changed. | Generalized evidence is in [notes](scoped-migration-red-proof.notes.md). |

## References

- [Verification evidence audit](verification-evidence-audit.md) — claim-level evidence rules.
- [PR CI failure triage](pr-ci-failure-triage-preexisting-vs-introduced.md) — classification of ordinary red checks.
- [Serving variant validation evidence](serving-variant-validation-evidence.md) — bind validation records to the production-resolved launch.
- [Live hotfix content-addressed identity rotation](live-hotfix-content-addressed-identity-rotation.md) — production recovery when identity and checkpoint bindings rotate.

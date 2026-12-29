---
name: plan-review-failure-claim-static-chain
description: "Verify a plan's claim that a remaining fail-closed gate still rejects a valid deployment configuration at the base commit when the reviewer host cannot reproduce that configuration. Use when a plan says a residual identity or ownership gate fails only on a split-identity, privileged, or fused service configuration, when the base test pins the refusal and says the positive path is not expressible, or when a reviewer must decide whether a failure claim is verifiable by static reasoning instead of an executed test."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - plan-review
  - issue-review
  - failure-claim
  - static-verification
  - data-flow
  - fail-closed
  - identity-gate
  - split-identity
  - unreproducible-environment
  - pinned-negative-test
  - validation-unavailable
  - base-commit
---

# Plan Review: Static Chain for an Unreproducible Failure Claim

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Decide whether a plan's base-commit failure claim is supportable when the affected deployment configuration cannot run on the reviewer host. |
| **Outcome** | Operational. An independent review verified that two residual identity gates reject a split service identity at the base commit by tracing the recorded value through the production code to the gate comparison, corroborated by the pinned negative test and the reported deployment facts. The claim was accepted as static evidence; the review reported validation unavailable and claimed no test run. |

## When to Use

- A plan says a residual fail-closed gate (identity, ownership, permission, or capability) still rejects a valid deployment configuration at the base commit, while the issue's named surfaces already work.
- The configuration that triggers the failure cannot be produced on the reviewer host: the service account primary group differs from the configured group, the host is not privileged, or the identity cannot be fused.
- The base commit has a test that asserts the refusal, and its name, comment, or fixture notes that the positive path is not expressible in the test environment.
- A reviewer must answer "is this failure claim verifiable at base?" and choose between static evidence, a requested runtime record, or an open claim.
- The review host cannot supply a host-enforced execution boundary for repository commands, so the reviewer must report validation as unavailable.

## Verified Workflow

### Quick Reference

```text
Claim: a gate G rejects configuration C at base B.

1. Read the gate comparison and both operands at B:
     git show <B>:<gate-path>
2. Trace the recorded operand to its producer:
     plan record field <- mutation identity <- resolver special case <- configured group
3. Enumerate the call sites that reach G:
     git grep -n '<gate-call>' <B> -- <source-root>
4. Confirm the fail-closed message and the comparison that produces it.
5. Corroborate with the base test that pins the refusal:
     git show <B>:<test-path>   # assertion and the "not expressible" note
6. Close the decision:
     deterministic chain at B  -> verified static; record validation unavailable
     runtime-only dependency   -> unverified; request the runtime record
```

### Suggested Approach

1. **Separate the claim from its trigger facts.** The issue report supplies the deployment facts (for example, the account primary group differs from the configured group). The plan supplies the mechanism claim (a named gate compares the recorded value against the old account field). Verify the mechanism; do not re-derive the reporter's environment facts.

2. **Trace the value from its producer to the comparison.** Read the gate at the base commit. Identify both operands: where the recorded value is created, which resolver produces it, and which account field the gate compares it against. Follow the chain through the identity or authorization seam that binds the configured value: a resolver special case returns the configured group, a mutation identity stores that value in the plan record, and the gate asserts the plan field equals the account field. A closed chain proves the failure for every configuration that satisfies the trigger inequality. The exact host values only confirm that one instance exists.

3. **Enumerate every call site that reaches the gate.** A claim that apply and reconcile fail "before any effect" needs the entry points that invoke the gate: plan creation, apply, and reconcile. List them from the base tree. Confirm that the guard runs before any filesystem or forge effect. A gate reached from one path does not support a claim about all paths.

4. **Corroborate with the base test that pins the refusal.** Read the test that exercises the gate at the base commit. Confirm that it asserts the exact fail-closed message and that its comment or fixture records why the positive path is not expressible, such as an absent supplementary group or an unprivileged host. A pinned negative corroborates the mechanism; it is not evidence that the positive path works.

5. **Report the evidence class honestly.** When the reviewer host has no host-enforced execution boundary for repository commands, do not run the suite and do not report a test result. Record the evidence as static (base-bound source chain) and report validation unavailable with the missing capability. A skipped fixture is neither a passing nor a failing test run. Do not claim a runtime reproduction that you did not perform.

6. **Select the outcome from the chain.** When every link is visible and deterministic at the base commit, accept the failure claim as verified static and cite each link: gate lines, resolver special case, call sites, and pinned test lines. When any link depends on runtime state that the base source cannot determine (live registry content, host-only state, or an uncommitted change), the claim is unverified. Request the specific runtime record or keep the claim open instead of approving it.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ------------- |
| Trust the plan's failure sentence | Repeated the plan's statement that the gate fails on the split configuration without reading the comparison | The sentence does not show which operand comes from which source or that the guard runs before effect | Trace the recorded value from producer to comparison in the base tree |
| Run the positive split test | Executed the split-configuration test to confirm the failure | The fixture cannot express the split identity on the reviewer host and skips without a supplementary group; the result proves nothing about the configuration | Do not treat a skipped or inexpressible fixture as evidence; verify the deterministic chain statically |
| Check only the resolver | Verified that the identity resolver returns the configured group and stopped | The failure is in the gates that compare a recorded plan value against the account field; a correct resolver alone does not prove or refute the gate behavior | Follow the record-to-gate comparison and enumerate the gate call sites |
| Report a green result from static reading | Described the static chain as a validated test run | No test executed and no host-enforced boundary existed; the claim of a run is false evidence | Record the static evidence class and report validation unavailable |

## Results & Parameters

### Configuration

```yaml
claim_verification:
  base: "<base-commit-sha>"
  evidence_class: "static"            # static, or runtime when an execution boundary exists
  validation: "unavailable"           # when no host-enforced execution boundary is available
  chain:
    - recorded_field_producer
    - identity_resolver
    - gate_comparison
    - gate_call_sites
    - pinned_negative_test
  outcome:
    closed_chain: "verified-static"
    runtime_dependent: "unverified-request-record"
```

### Expected Output

- A cited chain from the recorded value's producer to the gate comparison and its call sites, bound to the base commit.
- The pinned negative test lines and its inexpressibility note when present.
- An evidence-class statement that separates static reasoning from executed validation.
- One outcome: `verified-static` or `unverified-request-record`.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private deployment service repository (generalized) | An independent issue-plan review verified that two residual identity gates reject a split service identity at the base commit by a static data-flow chain; the plan received a GO with only nonblocking findings | [notes](plan-review-failure-claim-static-chain.notes.md) |

## References

- [Iterative plan review with strict rubric](plan-review-strict-rubric-iteration.md) — locator and claim verification against the tree
- [PR review evidence discipline](agents-pr-review-evidence-discipline.md) — evidence class tagging and reproduction rules
- [Plan verification commands are dry-run before approval](plan-verification-commands-are-dry-run-before-approval.md) — check acceptance commands before approval
- [Stale plan already resolved](stale-plan-already-resolved.md) — verify captured expectations against the current tree

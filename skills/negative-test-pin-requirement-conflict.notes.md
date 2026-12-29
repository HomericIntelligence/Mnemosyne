# Case notes: negative-test-pin-requirement-conflict

## Observed sequence

1. A release change moved a service identity resolver to bind the service account to the configured
   administrator group instead of the account primary group. The change updated the identity
   resolver and the operator surfaces that resolve service-owned paths.
2. A later test-only change rewrote a failing split-identity test. The rewritten test asserts the
   plan-binding value and then expects a permission error on apply. Its comment says the positive
   apply needs a fused primary identity, which the test host cannot express.
3. An open issue still required split-identity support: the service account primary group can
   differ from the configured filesystem group, and valid roots must be accepted.
4. During plan authoring, the issue's named surfaces were found already fixed at the base commit.
   Two remaining gates compared the recorded plan identity against the account primary group:
   - a retirement identity gate;
   - a reconciliation authority gate.
   Both refuse the split-identity deployment before any filesystem effect. The rewritten test
   exercised one of them and pinned the refusal.

## Decision applied

The plan compared the pinned expectation with the issue requirement and treated the refusal as a
residual defect. It proposed a positive split-identity test (red at the base commit), a negative
test for a process identity mismatch, the gate correction, a configured service-group field in the
deployment contract, and contract tests for identity-digest stability.

## Verification and limits

- The investigation was read-only at a fixed base commit. The plan was published through the
  structured issue-plan review exchange and received a GO with two nonblocking findings: a test
  module pointer outside the declared scope and an imprecise documentation citation.
- The proposed positive tests were not executed in this session; they were specified as red at the
  base commit and green after the gate repair.
- Generalization removed project, repository, account, group, and identifier details.

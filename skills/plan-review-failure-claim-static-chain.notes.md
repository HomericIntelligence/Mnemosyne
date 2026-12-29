# Case notes: plan-review-failure-claim-static-chain

Supporting evidence for `plan-review-failure-claim-static-chain.md`. Main-file rules stay in the
main file; this companion holds privacy-safe session detail.

## Verified context

- Source: one independent round-1 issue-plan review exchange on a deployment service repository
  (generalized).
- The issue reported a service account primary group that differed from the configured
  administrator group. The issue's named surfaces already resolved the configured group at the base
  commit.
- The plan recorded residual gaps: one missing deployment-contract field, two identity gates that
  still compared a recorded plan value against the account primary group, and split-configuration
  tests that existed only as a pinned negative.

## Observed sequence

1. The base test fixture simulated the split identity by selecting a distinct supplementary group
   as the configured group. It skipped when the host had no distinct supplementary group.
2. The split-configuration test asserted the exact fail-closed message of the retirement identity
   gate. Its comment stated that a positive apply pass was not expressible on that host.
3. The reviewer read each cited line at the base commit with Git object reads, followed the
   recorded value from the mutation identity through the resolver special case to the gate
   comparison, and enumerated the call sites that invoke the gate.
4. The comparison was deterministic for every split configuration, so the failure claim was
   verified statically without executing the suite.
5. The review reported validation unavailable because no host-enforced execution boundary was
   available, and recorded the evidence class as static.
6. The review raised one nonblocking placement suggestion (a test file pointer outside the declared
   scope) and one nonblocking citation nit (a document cited for a field it does not name). The
   exchange returned GO with round 1 complete.

## Limits

- The test suite was not executed in the review session. The claim is proven by static reasoning
  over base source; no runtime reproduction occurred.
- The exact deployment values are reporter-supplied environment facts and are not repeated here.
- The exchange later became historical: the plan comment was edited after review and the issue was
  closed as completed after an implementation merge.

## Decision applied

- Verified the failure claim as a static chain at the base commit.
- Linked the general entries for locator verification, evidence-class tagging, and verification
  command dry runs.

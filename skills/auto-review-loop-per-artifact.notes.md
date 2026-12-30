# auto-review-loop-per-artifact — supporting notes

These notes hold privacy-safe supporting evidence for
[auto-review-loop-per-artifact.md](./auto-review-loop-per-artifact.md). They are
not part of normal retrieval.

## Requirements gap after prior-finding repair

### Observed sequence

1. An earlier implementation review returned a blocking verdict with four
   findings. The author repaired all four findings in a later revision. The
   required checks passed at the repaired revision.
2. The author requested a fresh review and listed the four resolved findings.
   The review prompt focused on the repair and its related session and provider
   paths.
3. The fresh review checked the repaired source against the live issue and
   approved plan. It verified that all four prior findings were resolved.
4. It also found two separate acceptance requirements that were not met. One
   implementation-stage request still selected a stage-specific provider where
   the contract required the global selection. One named command-line entry
   point still exposed a retired option and rejected the unified selection
   format. Neither omission was in the prior finding list.
5. The required checks passed because existing tests exercised the covered paths.
   They did not prove that every declared entry point and selection path obeyed
   the new contract.

### Verification evidence and limits

- The findings came from read-only source inspection at the repaired revision
  and the exact-revision required-check results.
- The findings were not established by a permitted runtime failure. No local
  test suite or live provider session ran in that review.
- The earlier review's four findings were material, but its categories did not
  cover all requirements in the issue and approved plan.

### Why the prior-finding-only pass criterion was insufficient

The previous confirmation prompt said the revision passed when all prior
findings verified clean and no new errors appeared. That criterion can approve
a revision that satisfies the disclosed review list but leaves an original
requirement absent or incomplete. Green required checks did not close that gap
because no test asserted the missing contract.

### Disposition

The amendment keeps prior-finding verification and adds an independent original
acceptance check to the confirmation round. For configuration and dispatch
changes, the check also maps every declared entry point and selected path to
current-revision evidence.

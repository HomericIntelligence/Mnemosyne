# Supporting Evidence: Durable Session Recovery Compatibility

This note supports `durable-session-recovery-compatibility.md`. It is not part of
normal skill retrieval.

## Observed failure pattern

A durable store held one record for each participant slot and one record for an
aggregate role. The normal create-or-reset path compared the stored provider,
model, configuration, and plan identity before it reused a record. A recovery
path loaded a completed record directly from the store and checked only the
participant roster fingerprint.

The roster fingerprint contained the participant slots and their model
selections. It did not contain the aggregate role. After an aggregate-only
provider and model change, the resume check rejected the recorded panel, but
the recovery path accepted the completed aggregate record. The stage returned
the completed round with the old aggregate text and did not start a fresh
aggregate job.

A second gap had the same cause. A participant slot with an unset selection took
its effective provider from a global default. The roster entry stored the unset
selection, so a global provider change did not change the fingerprint.

## Regression shape

1. Drive the workflow to the target role and complete its stored record.
2. Change only one compatibility field. Keep the other fields equal.
3. Run one recovery step.
4. Assert that the result is a fresh job for the expected role or slot and that
   the resume session identity is empty.
5. Repeat for each role and each field in the acceptance criterion.

## Check that the regression fails without the fix

Remove the compatibility comparison in an isolated checkout and run the
regression. Confirm that it fails because the stale record is accepted. Restore
the comparison and confirm that the test passes. A regression that passes on
both sides does not protect the behavior.

## Related entries

- `agents-pr-review-evidence-discipline` gives the general old-fails and
  new-passes evidence rule.
- `testing-non-vacuous-regression-guards-behavior-unchanged` gives mutation and
  layered-guard patterns for regression tests.
- `shared-predicate-gate-discovery-parity` gives the single-predicate rule for
  two paths that classify the same records.

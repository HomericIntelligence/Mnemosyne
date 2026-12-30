# Recovery Reuse Checks Source Identity — Notes

## Capture evidence

A review of a persisted multi-session review stage found that the completed-stream
recovery predicate compared these fields:

- the configured reviewer roster;
- the configured aggregate selection;
- the stored provider and model against the effective selection.

The predicate did not compare the stored source digest or source revision.

A fresh round started after an input revision when the in-memory round state was
cleared. The record key included the cycle identifier but not the input revision.
The recovery path ran before the start path. It accepted the completed result from
the old input and returned the next participant job instead of a fresh first job.

A probe reproduced this sequence at the reviewed head:

1. Complete the first participant stream for input revision 1.
2. Publish input revision 2.
3. Clear the in-memory round state, as the amendment path does.
4. Call the stage step.

The next job was the second participant slot with no resume session for the first
slot. The expected result was a fresh first participant job with no resume session.

## Roster-only regression

A second probe changed only the configured reviewer roster, with the same
provider and model, after the first participant stream completed. The create
path recorded the roster in each stream record, but the recovery path read the
completed stream directly and accepted it. The next job was the second
participant slot with no resume session for the first slot. The expected result
was a fresh first participant job.

The first regression added for this fix asserted only that the next job had an
empty resume session. It passed because the next job was a later slot whose own
stream was incomplete. An assertion that the next job was a fresh first slot
failed at the reviewed head.

## Expanded configured fingerprint

A later review of a fixed recovery check showed that adding the missing
configured role selection to the fingerprint did not close the effective
selection gap. A targeted regression that changed the explicit role selection
passed. A change only to an inherited fallback model left the configured
fingerprint equal. The recovery path accepted the completed result from the old
effective model until the stored effective provider and model joined the
comparison.

## Regression mutation check

The regression for the effective selection imported a helper added by the fix
commit. Removing the whole fix commit would remove that helper and fail the
test during import with a missing symbol. The check kept the helper and
replaced only the recovery comparison with the earlier weaker comparison. The
test then failed at the recovery assertion. That failure proved the comparison
condition, not the import.

## Verification

- Focused stage and controller suites passed: 245 tests.
- Type checking on the changed test file reported success.
- Lint and format checks passed.
- The existing regression covered the effective selection axis only.
- The missing source identity comparison was confirmed by a temporary probe test.
  The probe was removed after the run.
- A later head passed 369 focused tests. The effective-model regression passed
  at the fixed head and failed when only the effective comparison was weakened
  in place while the imported helper remained.

## Privacy note

This note keeps the rule and the verification shape. It omits repository names,
paths, issue and pull-request identifiers, and account names.

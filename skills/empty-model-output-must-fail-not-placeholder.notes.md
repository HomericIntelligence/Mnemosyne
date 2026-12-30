# Empty Model Output Must Fail, Not Fill a Placeholder — Notes

Supporting evidence for the main entry. These notes are not part of normal retrieval.

## Source case (generalized)

An independent review of a multi-participant PR-review stage found that the panel
adapter replaced empty participant text with `(empty)` before it constructed the
participant result. The merged result contract rejects empty text for a completed
result. The substitution let the slot complete.

A probe drove the real stage loop with two participant jobs that returned an empty
string and one aggregate job that returned a valid review. The stage published one
review and applied the approval label. The defect was confirmed at the reviewed head
and was not changed by a later lint-only commit.

## Probe shape

1. Use the stage test harness with scripted job responses.
2. Return `""` for every participant job. Return a valid aggregate for the aggregate
   job.
3. Drive the real stage from its entry state until it returns an outcome.
4. Assert the outcome, the publication count, and the label calls. At the defect
   head, the probe observed one publication and an approval.

Run the probe in an isolated checkout. Remove it after the observation.

## Test gap

The result type had direct tests for empty and non-empty text. The stage tests used
only non-empty participant responses. No test sent an empty response through the
panel adapter. A fix needs a stage-level empty-response case and a
whitespace-response case, and it must show that no completed result is accepted.

## Related contract mismatch in the same review

The same adapter bounded each source section with its own limit. The section limits
summed above the enclosing context contract limit, so a large input would raise when
the context contract was constructed. Apply the enclosing bound to the assembled
value, not only to each part. This is a separate trigger from empty output and needs
its own test.

## Verification evidence (privacy-safe)

At the reviewed head, the focused automation tests passed (123 tests). Lint, format
check, and type check on the changed paths passed. Required automated checks for the
head were green. The review posted a no-go verdict with a grade and one blocking
finding. Six prior review threads remained unresolved.

## Limits

- No live provider process was run; the probe used scripted responses.
- The large-input context limit fault was found by reading the section limits and the
  contract check. It was not executed with a full-size payload.

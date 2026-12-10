# Notes: Over-Budget Changed Test Triage

Supporting detail for the isolation, check, and classification rules in the main skill.

## Mechanism (privacy-safe summary)

- A CI budget job reads execution evidence (per-test node identifiers, measured seconds, and the resolved integration marker state and reason for each) and classifies **changed tests only** — tests whose definitions are in the diff against the base reference. Under the default (non-strict) mode, tests not in scope are reported as non-failing.
- A stricter mode requires a complete evidence record; an absent record is a failure, not a pass.
- A changed test that exceeds the threshold **without a valid integration marker** fails the check.
- A separate report mode publishes every over-budget and borderline test for advisory review (nightly), and does not fail the build.
- The marker itself is validated against the measured duration; a marker state other than "valid" counts as not exempt. A missing duration or missing reason fails the check.

## Markers and classification

- Mark the specific test named by the check. Do not mark neighboring tests.
- The reason string carries at least: the measured duration and the production-path reason. Long or vague reasons do not help the check make the decision.
- Do not use the marker as an exemption from the suite; a marked test is still executed and must still pass.

## Boundary rules

- Do not raise the threshold, weaken the threshold, or suppress the check. The gate exists to surface real slow tests.
- Do not mark a test whose slowdown is caused by a defect in the test or the code. Fix the defect, or report it.
- Do not fabricate measurements. If the duration is not reproducible locally, record the measured value reported by the CI check and say that the local re-measure was not performed.

## Cross-reference

- A related concern is a test that is correct but genuinely slow because of the production path it exercises; that is the intended marking case. The marker is not a blanket exemption.

# Notes: testing-external-composition-conformance-proof

Privacy-safe supporting evidence. Source: one read-only review of a test-only
conformance pull request for an external review-panel composition. Details are
generalized.

## Decision trace

- The fixture defined a reference transcript function that repeated the driver
  loop. Both paths used the same panel controller, the same fake executor, and
  the same canonical review construction.
- The test compared slot order from the same policy, body text from the same
  fake executor, and a result-shape tuple that was a literal in both
  transcripts. These values were equal by construction.
- The production reference path for one stage imported coordinator-adjacent
  modules. An in-test call would break the isolation claim. The approved plan
  required a committed canonical fixture from the merged reference path and
  forbade a hand-authored transcript.
- No committed canonical fixture existed. The pull request added a local
  reference copy instead. The review verdict was NO-GO because the central
  conformance claim was circular.
- The driver also used a different round-identity format and a hardcoded
  aggregate verdict. The production path derived both values from its own
  rules and parser.
- The static guard skipped project modules that did not resolve to a file. It
  did not detect a string-literal `getattr` call.
- The test suite passed and the required checks were green. The review still
  returned NO-GO because the oracle could not fail.

## Boundary observations

- The production reference path existed for one stage only. The second stage
  had no production panel path at the reviewed head. Its comparison used only
  the local copy.
- The authority test checked attribute-name substrings on the driver object.
  That check is weak evidence. The static import guard is the stronger
  evidence.
- The participant-failure tests failed the first slot. No case failed the last
  slot before aggregation.

## Verification of a production-backed reference

- At a later head, the first source kind drove the production controller and
  the production stage acceptance helper. A call-count spy on the production
  helper observed three calls: two participant calls and one aggregate call.
- A driver-only identity mutation produced a different round identity, and the
  transcript comparison failed. This showed that the reference path could
  diverge from the driver.
- The second source kind still built its result object with test-written
  statements that matched the driver. The review reported this branch as a
  non-blocking limit because the requirement permitted later extension and the
  first source kind proved the production reference path.
- A mutation placed inside a production helper, between the caller parse and a
  second parse in the helper, caused the reference loop not to terminate. The
  correct mutation point was a seam owned by the driver.

## Limits

- The local knowledge checkout was ahead of the verified remote default branch
  by one unrelated commit. Discovery used the local corpus plus the remote
  default branch and open pull requests.
- The source review did not inspect the implementation loop failure log.

# Notes: durable-handler-branch-shared-save

## Evidence: empty-output branch before the shared save (2026-12-30)

### Context

A sequential review-panel controller records each completed or failed job result in a durable journal. One handler function has a shared tail: it checks the terminal phase, marks a terminal failure, and calls the journal save.

A new branch handled an empty participant result. The branch recorded a retryable empty-output failure. The first version returned a new session object from that branch.

### Observed failure

- The returned in-memory session showed an attempt count of 2 and a non-terminal phase.
- A reload from the journal showed an attempt count of 1.
- Because the save did not run, the retry count did not persist. The second empty result could not reach the terminal failure through the recorded count.
- The terminal-phase check below the branch did not run.

### Fix

The branch now assigns the failure state and falls through to the shared terminal-phase check and save call. The save runs for the non-terminal retry. The terminal phase sets the failure result and clears the journal.

### Regression and verification

- The regression reloads the journal after the first empty result and asserts the persisted attempt count is 2.
- The regression sends a second empty result and asserts that the canonical review is absent and the failure flag is set.
- The focused review, journal, audit, anchor, thread, prompt, and publication suites passed at the reviewed head (114 tests).
- A local type check of the changed regression file passed. The required lint check was green at the reviewed head.
- Limit: the full nightly suite and coverage run were not rerun for this lesson.

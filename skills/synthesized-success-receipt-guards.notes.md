# Notes: synthesized-success-receipt-guards

Supporting evidence for the main entry. One independent read-only review of one
automation stage change. Details are generalized; no repository names, issue identifiers,
internal paths, or source identifiers are recorded here.

## Reviewed change

The change added a post-failure read-only probe to a commit-and-push job. When the job
failed with an ownership or binding error after the push had landed, the job now returns
the local head, the remote head, or a confirmed absent remote head with the failure result.
The stage can convert that failed result into a published "remote at source" receipt. The
receipt is valid only when no retry or refresh is pending and the probe reports equal full
local and remote heads.

## Verified facts from source review

- The probe runs `git rev-parse HEAD` for the local head and `git ls-remote --refs` for
  the remote head. The remote read does not update local refs. The probe catches read
  failures and returns an unavailable result; interruption propagates.
- A confirmed absent remote head is distinct from a failed read. An absent remote head
  stays terminal; a failed read returns no probe facts.
- Synthesis requires: no pending retry or refresh record, the expected ownership error
  prefix, and equal local and remote heads that are both full 40-hex identifiers.
- The synthesized receipt has the exact closed key set, a success state accepted by the
  downstream validator, a full-SHA head, an observed head equal to the head, a pushed flag
  consistent with the state, and a null refresh phase. It passed the same validator and
  success predicate as a genuine receipt.
- The non-synthesis branch uses the identical condition as the pre-change code and sets
  the same terminal cause. No other consumer of the failure result reads the new probe
  payload.
- Focused tests at the reviewed head: 10 stage tests (the five new landed/terminal/pending
  branches plus related existing cases), 4 probe tests (match, absent, mismatch, local
  read failure), and 11 check-reduction table cases all passed.

## Review finding outside the synthesis path

The reviewed head failed a required lint check because a new test read an attribute from a
union-typed step result. The type check reproduced locally with the same two errors on the
new test line. The adjacent tests compare the whole result value with the expected outcome
object and do not trigger it. The review applied a no-go verdict because the required
checks were not green at the reviewed head, although the synthesis design itself passed
verification. This is recorded as the fifth failed-attempt row in the main entry.

A first focused test command repeated the pytest keyword option in one multi-path
invocation. Only the last expression applied, so the stage group was deselected and the
passed count was lower than expected. Corrected runs used separate invocations and
combined expressions. A separate corpus pull request covers that repeated-option behavior.

## Evidence boundary

The review was read-only and did not run a live fault injection or edit the reviewed
source. The probe and receipt facts come from source inspection, a detached worktree test
run at the reviewed head, and the reproduced type-check output. No production failure of
the synthesis path was observed.

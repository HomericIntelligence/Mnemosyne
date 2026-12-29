# Notes: automation-releases-only-the-operator-authority-it-evaluated

Supporting evidence for the main entry. Generalized; specific project names,
paths, identifiers, and counts omitted by the privacy rules.

## Source change

- A serving control-plane change restored demand-start for a manually
  scaled-to-zero pool and added a release mode for the authority record.
- Before: the gate treated every manual record as blocking, so an untimed
  manual zero could never demand-start. This was a regression of the
  demand-start contract, not an intended hold.
- After: the gate admits an untimed manual zero with fresh demand, no other
  skip, and a fresh disk read; the demand up-decision releases the record at
  apply time through a revision-checked mode.

## Key implementation facts

- The authority record carries a revision identifier bound to the
  desired-state write that created it, a shape (a replica target), an
  operation identifier, and an optional end in a companion file keyed by the
  operation identifier.
- Admission re-reads the record from disk. The status projection can be one
  reconcile stale, and a missing projection key must never read as "unowned";
  an existing fallback read already covers that case and rebinds the local
  projection before the shape check.
- The release guard sits after the desired-state write and the generation
  claim. The claim protects the desired-state file only; the authority record
  file is protected by the revision check alone.
- The guard is race-safe in both orderings:
  - Operator write between evaluation and apply: the compare-and-swap
    desired-state write supersedes the decision before the release branch
    runs, so the release never executes against a replaced record.
  - Operator write between the desired-state rename and the record release:
    the replacement carries a newer revision identifier and fails the guard;
    the record survives.
- "No live end" matches the state machine's own reading: an unreadable or
  mismatched end companion grants no end. An unreadable expiry companion
  therefore reads as an untimed record, and the release treats it accordingly.
  This is an explicit decision for consistency with the state machine, not a
  stricter absence check.
- The apply path passes the release mode only for the admitted model's
  up-decision; every other decision preserves the record. The legacy
  no-revision apply path cannot see an admitted pool (a record requires a
  revision identifier), so it keeps the preserve mode.
- Rate limits apply to released starts: a vetoed start (action cooldown,
  hourly start limit) reports a veto and keeps the record.
- Crash window: a crash between the desired-state rename and the record
  release leaves a record that no longer matches the desired state — the
  established repair state. The demand-start then requires an operator retry.
  The ordering is deliberate; do not reorder it.
- The residual microsecond window between the release re-read and the record
  unlink matches the pre-existing record-preservation exposure (read-then-write
  on the record file). It self-heals on the next pass. A record-level
  compare-and-swap would harden it; it is out of scope for the change.

## Test shape

- New tests drive the real reconcile and apply paths and assert observable
  outcomes: replica count, record presence, verdict state, and the post-start
  unowned state.
- Race tests interleave a real operator write between the evaluation and the
  apply. A repeated-zero re-issue test proves the superseded hold keeps the
  fresh record.
- Guard tests for positive targets, timed scales, repair states, blocked and
  paused pools, and operator-wins behavior are unchanged and pass.
- Red-before/green-after was confirmed for the new behavior tests; the full
  pool and autoscaler suites passed after the change.

## Discovery limits

- The knowledge-checkout resolver reported the refresh unavailable. The
  delivery base is the local origin/main tracking reference, verified current
  against the remote HEAD at delivery time. The local main branch was stale
  and diverged; it was not used as the base.
- Duplicate discovery ran against the delivery base (1357 main skills) and
  the live open-PR list. No entry or open PR covers this intent.
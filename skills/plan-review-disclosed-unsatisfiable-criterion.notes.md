# Notes: plan-review-disclosed-unsatisfiable-criterion

## Source case (generalized)

An open issue asked to restore four quarantined rendered-deployment golden test cases and to
obtain successful hosted results for every restored case. An earlier merged change (a release
promotion pull request, merged before the evidence base) removed the four golden snapshots, the
regeneration script, and the golden test node. The same merge removed the four exact quarantine
manifest entries and added targeted render-contract tests for the semantic causes. The issue
stayed open, and only two dead references remained: four path-filter lines in a workflow file
and one stale row in a closed inventory table.

A planner published a plan that:

- recorded the residue removal as the full implementation scope;
- mapped the first acceptance criterion to the merged repair;
- mapped the second acceptance criterion to the merged manifest removal;
- stated that the third acceptance criterion ("obtain successful hosted results for every restored
  case") cannot be satisfied literally because no restored case exists, proposed substitute
  evidence, and named a requirements-reframe exit;
- disclosed that the newest scheduled nightly run failed four unquarantined tests in the module
  that carries the replacement coverage.

## Independent review (round 1)

Read-only verification at the pinned base confirmed:

- the merged change that removed the targets is an ancestor of the base; the golden files, the
  regeneration script, and the golden node are absent at the base;
- the four replacement render-contract tests exist at the base;
- the quarantine manifest has zero entries for the removed node family;
- the two dead references exist at the stated lines;
- a static replication of the documented inventory checker (no host-enforced execution boundary
  was available in the review context; the replication ran on the project's Python version)
  showed the phase-1 pre-existing drift masks the stale-row error, so the documented command
  output is invariant under the fix; a direct call to the later phase raised the exact stale-row
  message;
- the scheduled nightly run failed the named unquarantined tests in the replacement module (and
  many other modules);
- one non-required check had failed on the earlier merge: an unrelated different-GID environment
  assertion in a retirement test.

Review verdict (round 1): NO-GO with one major required finding and four non-blocking records.

- Required finding F-001 asked for explicit adjudication of the third acceptance criterion with
  two arms: an accepted author answer on the substitute evidence, or an authoritative requirements
  reframe. It stated that the substitute path must not be silently accepted.
- Suggestion F-002 asked to relabel the validation step whose documented command output was
  invariant under the fix and to cite the direct-call record as the discriminating evidence.
- FYI F-003 recorded the failed check on the earlier merge so the pull-request evidence body stays
  exact.
- FYI F-004 recorded one more unassigned consumer that appears in the later checker phase after
  the first two are repaired.
- FYI F-005 recorded that the nightly redness extended beyond the four named tests, so the
  follow-up issue scope should be wider.

The review was published through the exchange helpers with a fresh snapshot, identical re-prepare,
and verified readback.

## Outcome

The author updated the plan with an explicit "authoritative resolution of acceptance criterion 3"
section and answered F-001 (kind `fix`) with evidence: the equivalence record of the earlier
merged deletion, the replacement coverage mapping, the bounded substitute hosted evidence, and the
stated reframe exit. The review comment was updated for round 2, F-001 was resolved on the
recorded evidence, and the exchange reached a terminal complete state with verdict GO, round 2,
three accepted events. The issue was later closed by an external policy decision.

## Verification limits

- The review context had no host-enforced execution boundary for repository commands. Checker
  behavior was verified by a faithful static transcription over immutable Git objects at the
  pinned base. The first transcription attempt failed on newer test-runner syntax under an older
  host Python; rerunning under the project's Python version succeeded.
- Hosted evidence came from read-only forge API reads of the cited runs and check records.

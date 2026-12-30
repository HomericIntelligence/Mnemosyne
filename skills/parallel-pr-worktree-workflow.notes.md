# Parallel PR Worktree Workflow Notes

Supporting evidence for
[`parallel-pr-worktree-workflow.md`](parallel-pr-worktree-workflow.md).

## Case Index

| Case | Source | Verification | Result |
| --- | --- | --- | --- |
| Bulk rebase waves | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/parallel-pr-worktree-workflow.md) for the ProjectOdyssey 70-PR and ProjectScylla 13-PR sessions | verified-local | Three/four batched workers with isolated state |
| Six-wave patch series | ProjectArgus [PR #463](https://github.com/HomericIntelligence/Argus/pull/463) through [PR #474](https://github.com/HomericIntelligence/Argus/pull/474) | verified-ci | First-wave bleed-over eliminated by per-agent worktrees |
| Contamination consolidation | ProjectOdyssey [PR #5363](https://github.com/HomericIntelligence/Odyssey/pull/5363) | verified-ci | Eight tangled worker PRs collapsed into one branch |
| Shared prerequisite fan-out | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/parallel-pr-worktree-workflow.md) for the ProjectHephaestus output-log session, 2026-06-13 | verified-local | Prerequisite landed before five isolated fixes |
| Stacked auto-merge orphan | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/parallel-pr-worktree-workflow.md) for the ProjectHephaestus session, 2026-06-14 | verified-local | Retarget-before-arm rule and cherry-pick recovery |
| Current-head CI rescue | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/parallel-pr-worktree-workflow.md) for anonymized PRs #149/#155/#156/#157 | verified-ci | Logs, mergeability, focused tests, current-head polling |
| Conflict-before-validate | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/parallel-pr-worktree-workflow.md) for anonymized PRs #155/#254 | verified-ci | Rebase restored merge refs and checks |
| Endpoint-only workflow drift | [Immutable source snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1ae0cb498e5250c341c2a4bf585f97e2a28060af/skills/parallel-pr-worktree-workflow.md) for anonymized PR #255 | verified-ci | Full-log diagnosis, tests, current CLI commands |
| Stale branch missing trunk dependency fix | ProjectHephaestus [PR #1731](https://github.com/HomericIntelligence/Hephaestus/pull/1731), [PR #1732](https://github.com/HomericIntelligence/Hephaestus/pull/1732), prerequisite [PR #1730](https://github.com/HomericIntelligence/Hephaestus/pull/1730) | verified-ci | Detached rebase, exact lease, green current-head checks |
| Host-enforced publication gate | An internal implementation session for a pull-request-bound prepare and publish command pair, 2026-12 | verified-local | Receipt binding, sibling-ancestry rejection, exact lease, and readback classification tested locally |

## Detailed Evidence

The ProjectArgus series delivered 17 PRs over six waves. The first shared-tree wave showed
working-tree revert bleed-over; subsequent per-agent temporary worktrees had no state interference.
Live repository settings also caught an incorrect rebase-merge assumption and selected squash.

The ProjectOdyssey rescue found eight branches whose commits were cross-contaminated through shared
Git state. Selective per-branch force repair was abandoned in favor of one clean integration branch
and ordered cherry-picks; worker PRs were closed with the consolidation link.

The endpoint-only case demonstrates log-first triage. A truncated log suggested an obsolete parser
problem, while the full traceback showed endpoint dry-runs invoking cluster autodetection on runners
without the expected mounts. Focused tests prevented autodetection, CI workflow commands were updated
to current interfaces, and all current-head checks passed.

For PRs #1731/#1732, both heads predated merged PR #1730, which installed an automation dependency
in CI. Detached temporary worktrees were rebased rather than editing branch code. Focused suites
reported 82 and 24 passing tests, signatures/trailers were checked, exact old-head leases protected
the pushes, and GitHub reported CLEAN/MERGEABLE with all checks passing.

## Host-enforced publication gate

An internal implementation session added a prepare and publish command pair for pull-request-bound
repair worktrees. Real-Git tests with controlled GitHub and remote boundaries covered these cases:

- the immutable digest-named receipt and its validation on every read;
- separate ownership of the bare namespace, local branch, and worktree;
- the three start modes and the fork-owned head destination;
- the start-object equality check after the fetch;
- the bounded open-PR census and rejection of malformed rows, duplicate numbers
  in one page, and a full final page;
- rejection of a candidate that contains another live PR head, including a
  sibling head added after preparation;
- rejection of a base or dependency change that occurs during the census;
- the exact expected-head lease and the readback classes: published,
  reconciled, temporary failure, rejected, and unknown.

Subprocess-level command tests covered success, argument error, rejection,
interruption, temporary failure, unknown, and reconciled outcomes with their
exit classes and output channels. Two unrelated failures in the wider local
suite reproduced on the base revision.

Implementation findings that support the failed-attempt rows:

- A lease-only check did not stop a candidate that contained another PR head
  when the remote head did not move.
- One live PR read before the census did not see a base or dependency change
  during the census.
- A branch move between the API read and the fetch changed the start object
  unless preparation compared the fetched object with the recorded object.
- A shared receipt could not store an unknown outcome without changing the
  prepared state; a separate outcome record allowed readback reconciliation.
- The receipt lock sentinel must persist across calls: an exclusive-create
  open failed on the second publication; create-if-absent plus an advisory
  lock on the same file passed.

## Delivery capability observation

A local audit found published changes whose remote heads matched the intended commits.
Independent source reviews had no remaining source finding, and CI had passed.
A separate required reviewer execution capability was unavailable.
The review therefore remained conditional.

The audit verified the publication state and the missing review stage.
It did not implement or verify a replacement runner.
Repeated planning and source inspection did not supply the missing capability.
Development stopped at the user's request, and the existing work was preserved.

This evidence supports a delivery preflight and distinct stage reports.
It does not prove that a proposed runner works or that the changes are merge-ready.
No source identifiers, private paths, raw logs, or operational data are retained here.

## Earlier provenance

- Superseded main SHA-256:
  `bb8e4a6f8e500ac3e031fcd1422a7f37e9a0e19b88602d9652661f6375af8b5d`
- Issue #3335 base: `1ae0cb498e5250c341c2a4bf585f97e2a28060af`
- Old/new version: `1.8.0` → `2.0.0`

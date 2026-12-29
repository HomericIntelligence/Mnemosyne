# Notes: review-exchange issue-plan closure re-verification

Privacy-safe supporting evidence from one independent round-2 issue-plan review session.
Identifiers, repository names, and issue numbers are omitted.

## Source evidence

- Requirement source listed 17 test node IDs for one module. Mapping node IDs to unique
  definition names gave 13 names: 9 plain plus 4 parametrized definitions with two parameter
  sets each (9 + 4x2 = 17).
- The cited merged change diff on the module had 14 removed `def test_` lines and exactly
  1 re-added `def test_` line: a modified-and-retained definition present at the base.
  Net removed = 14 - 1 = 13. The net removed name set was set-equal to the 13 names derived
  from the node IDs.
- At the base commit, each of the 13 names returned 0 hits and 0 mentions in the module.
  121 `def test_` definitions remained; the retained modified definition was present once.
- The claimed hosted-profile evidence was re-verified from config and scripts at the base:
  the module was in the nightly module list (top-level key preceded the entry), absent from
  the pr module list, and the profile selector mapped the pr profile to the pr list only,
  the nightly profile to the nightly list, and the promotion profile to all discovered root
  test modules. The nightly workflow invoked the nightly profile in the named job.
- All cited commits and the evidence source were confirmed ancestors of the base with
  `git merge-base --is-ancestor`.
- The manifest held exactly 8 issue entries and 0 references to the reviewed issue.
- A code literal claim was confirmed at the cited file:line at the base.

## Carrier revision comparison

- The review comment edit history had 2 nodes, newest first. The newest node's body digest
  equaled the live current body digest. The older node's body was the previously reviewed
  revision (full body digest matched the artifact the round-1 review bound through the
  visible-content digest).
- Visible-content digest recipe check: for both revisions, `sha256` of the text before the
  carrier marker with trailing whitespace trimmed equaled the bound `visible_content_sha256`
  and the artifact digest in the author carrier.
- The visible diff between the two revisions touched only the finding locations: the count
  sentence (three occurrence sites for the corrected number) and the four hosted-evidence
  sites. The accepted deviation section was byte-identical.

## Helper execution

- Working directory checked to contain no Python files before each helper call.
- `mk_issue_snapshot.py`, `inspect`, `prepare-review`, and `verify-publication` were run as
  scripts by absolute path from the isolated working directory.
- Prepare was run twice on separate fresh snapshots; the two prepared JSON results were
  byte-identical (`cmp` exit 0). The precondition digest matched.
- Publication updated the retained review comment; readback body digest matched the
  prepared body digest; `verify-publication` returned a verified receipt. The reduced state
  moved to round 2 with both findings resolved and next action finalize.

## Verification limits

- One session, one exchange, two findings. The mechanics (digest convention, edit-history
  ordering, fresh re-prepare, readback verification) were observed live for the issue-plan
  surface only.

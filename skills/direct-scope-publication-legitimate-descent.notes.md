# Direct-scope publication: legitimate descent — notes

Privacy-safe supporting evidence for the main skill. No paths, hostnames, issue IDs, or identities.

## Evidence of the failure mode

- A direct-scope automation-loop launch failed every item on the same path. The publication surface refused any head that did not match the reservation exactly, so every writer whose normal work was "commit on my own reserved branch" was refused at the entry check and published nothing. The failure was terminal, and the agent's work was lost with the receipt.
- The fix accepts a legitimate descent anchored at the reservation base. Anything else continues to fall through to the refusal that names the exact remediation.

## Refusal wording pattern

- Dirty worktree: `commit_push requires the agent to commit its edits (git commit -S -s) or clean them up (git restore / git clean) before publication` — zero writes, one instruction.
- Publication binding: a distinct refusal for a head that does not descend legitimately.

## Re-sign chain evidence

- `git rev-list <base>..HEAD` enumerates the span; the oldest unsigned commit is the anchor.
- Re-sign: `git rebase --exec 'git commit --amend --no-edit -S -s' -- <anchor-parent>` under the signing provider's environment with a timeout. `--amend --no-edit` preserves the agent's authorship and committer metadata; the provider key produces the signature.
- Verify post-rebase: enumerate the span and confirm every commit carries a real signature (`gpgsig` block plus `Signed-off-by:` trailer, or `%G?` reporting valid). Any failure: abort the rebase and refuse — do not proceed with an unsigned span.

## Push evidence

- Fresh remote read before the push: observed head is used ONLY as the lease token (`--force-with-lease=refs/heads/<branch>:<observed-head>`).
- Skip the push entirely when the observed head equals the source head. Pushing an up-to-date branch is wrong, not just redundant.
- Ancestry anchor for the push is the reservation base (the source head must be a descendant of the reserved base), never the observed remote head.

## Verification

- Automation test suite: 1,297 passed / 5 skipped (exit 0), including the new entry-check, dirty-refusal, unsigned-refusal, and push-skip tests.
- End-to-end publication with a live writer is deferred; the rebase and lease paths are exercised by unit tests only. Treat the live path as unverified until it is run.

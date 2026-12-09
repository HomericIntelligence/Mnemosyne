---
name: direct-scope-publication-legitimate-descent
license: BSD-3-Clause
description: "Accept a direct-scope writer's committed head that legitimately descends from the reserved base instead of requiring an exact-match head; refuse uncommitted edits with instructions to commit or clean them up; verify every commit since the reserved base is signed and re-sign unsigned commits author-preserving; skip the push when the remote already matches the source head."
category: ci-cd
date: 2026-12-09
version: "1.0.0"
user-invocable: false
tags: [direct-scope, publication, head-validation, legitimate-descent, authorship, signing, dirty-edits, force-with-lease, reserved-worktree]
---

# Direct-scope publication: legitimate descent

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-09 |
| **Objective** | Let an automation loop publish the work that a direct-scope writer commits inside its reserved worktree, without losing the agent's commits, inventing a coordinator identity, or leaking a publication that never happened. |
| **Outcome** | The validator accepts a legitimate descent anchored at the reservation base, refuses uncommitted edits with instructions to commit or clean them up, re-signs unsigned commits author-preserving, and skips the push when the remote already matches the source head. |
| **Verification** | verified-ci |

## When to Use

- An automation loop reserves a worktree or branch for a writer and validates the final state at publication time.
- The writer is expected to commit directly on its own reserved branch (a "direct-scope" path).
- The reservation receipt was written before the agent ran, and the agent commits after the receipt is written.
- The publication step leases or pushes against the observed remote head.

## Verified Workflow

### Quick Reference

```bash
# Entry check — accept a legitimate descent anchored at the reservation base
git merge-base --is-ancestor <reserved-base> <physical-head>   # rc 0 → descendant

# Signature check for every commit since the reservation base (authorship must be preserved)
git log <reserved-base>..HEAD --format='%H %G? %GK'

# Re-sign chain — anchor at the oldest unsigned commit's parent, re-sign only that span
git rebase --exec 'git commit --amend --no-edit -S -s' -- <anchor-parent>

# Publication — skip when the remote already matches, else lease against the observed head
git push --force-with-lease=refs/heads/<branch>:<observed-remote-head>
```

### Suggested Approach

**Step 1 — Accept legitimate descent, never an exact head.**

- Read the reservation receipt (the SHA reserved before the writer ran) and the physical head of the reserved worktree.
- If `physical_head == recorded_sha`, accept (the unchanged case).
- Otherwise run the ancestry check anchored at the reservation base: `git merge-base --is-ancestor <base> <physical-head>`. rc 0 means the physical head is a descendant of the reservation base and the work legitimately descended — accept.
- Anything else → refuse: `publication binding changed`.
- Never accept ancestry from a peer branch, from a bare head, or from any anchor other than the reservation base. The base is the one trustworthy identity here.
- **Paused-rebase carve-out**: where the harness temporarily holds a rebase in progress, the receipt binding remains exact-match. A paused rebase can roll back to the exact reserved sha; an ordinary descendant must not have that binding.

**Step 2 — Refuse uncommitted edits.**

- At publication, inspect the dirty state of the reserved worktree.
- Any uncommitted edit → refuse entry. Zero commits, zero pushes, zero mutations. Return an error that names the exact remediation: `git commit -S -s` (signed, DCO sign-off) or clean the tree (restore tracked files). Do not leave the refusal implicit — the agent must read the instruction.
- The coordinator never commits, re-signs, or pushes on the agent's behalf. A refusal with instructions is the only correct answer; a coordinator-side commit invents an identity and hides the refusal.

**Step 3 — Verify and re-sign every commit since the base.**

- Enumerate the commits since the reservation base with `git rev-list <reserved-base>..HEAD` (newest first).
- For each commit, detect a real signature: inspect `git cat-file -p <commit>` for a `gpgsig ` / signature-header block plus a `Signed-off-by:` trailer. A missing or malformed signature counts as unsigned.
- All signed → no re-sign; proceed to publication.
- At least one unsigned → re-sign author-preserving:
  - Pick the oldest unsigned anchor (the newest already-signed commit's child boundary) and rebase from the anchor's parent with `--exec 'git commit --amend --no-edit -S -s'`. Only the unsigned span is rewritten — never the already-valid commits above the anchor.
  - Run the rebase under the signing provider's environment (timeout and private metadata), never a coordinator default identity. The agent's authorship, dates, and trailer are preserved by `--amend --no-edit`; the provider key produces the signature.
  - Abort the rebase on failure (`git rebase --abort`) and refuse with zero publication writes. A failure to re-sign is a terminal refusal, not a skip.
  - Re-verify every commit since the base is signed post-rebase. If any commit is still unsigned, refuse.
- A complete re-sign of a branch whose content must stay byte-identical must not change tool versions or change the diff — the `--amend` chain preserves content, parent threading, and committer-time semantics.

**Step 4 — Publish, skipping an already-matching remote.**

- Read the observed remote head fresh from the remote before pushing (e.g. `git ls-remote origin refs/heads/<branch>`). Never assume the remote matches a prior push.
- If `observed_head == source_head`, skip the push entirely. An already-matching remote is the done state.
- Otherwise push against the observed head only, with a lease: `git push --force-with-lease=refs/heads/<branch>:<observed-head>`. The lease binds the push to the exact remote state that was read — a concurrent writer cannot be silently clobbered.
- Anchor the ancestry check for the push at the reservation base — the reserved `<base>` must be an ancestor of the source head. The observed remote head is only the lease token, never the ancestry anchor.
- Never use a bare force push, an unobserved lease, or a push against a remote you have not read this attempt.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Exact-head requirement | Require `physical_head == recorded_head_sha` at entry validation | Any direct-scope writer that commits work (the normal path) is refused at the entry check; the failure is terminal and the agent's committed work and receipt are lost together | Accept a legitimate descent anchored at the reservation base; keep the exact-match binding only for paused-rebase receipts |
| Silent coordinator commit | Commit the agent's edits from the coordinator and publish the resulting head | Invents a coordinator-authored commit carrying the agent's work; the forge sees the wrong identity, the refusal signal is lost, and the agent cannot tell whether its work was actually committed | Refuse and return the commit-or-clean instructions; the agent commits or cleans, never the coordinator |
| Blanket re-sign of the whole span | Re-sign every commit since the base in a single `--exec` rebase | Wastes operations on already-valid commits and produces an identity that downstream receipts were not written against | Anchor the rebase at the oldest unsigned commit's parent; re-sign only the unsigned span |

If the full publication chain is exercised only in unit tests (no live direct-scope writer), say so in the Verified On table and treat the rebase and the lease path as unverified in production.

## Results & Parameters

### Configuration

No tunables ship with this lesson — it is a decision rule, not a library. The parameters it guards:

- `recorded_head_sha` — the SHA in the reservation receipt (unchanged case).
- `reserved_base_sha` — the SHA the reservation was taken from; ancestry anchor for descent and push.
- `physical_head_sha` — `rev-parse` of the reserved worktree at publication time.
- `signing_environment` — the provider-supplied environment for re-signing; timeout and private metadata required.
- `observed_remote_head_sha` — fresh read of the remote branch head, used only for the lease.

### Expected Output

- Accepted entry: `publication binding unchanged` or the head descends legitimately; publication proceeds.
- Accepted descent with dirty edits: refusal naming the exact remediation; zero writes.
- Signed commits since base: publication is proceedable; any unsigned: re-sign then verify, or refuse.
- Publication: skip result when remote matches (`pushed` + unchanged `head_sha`), or a real push leased against the observed head.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Automation loop (direct-scope writer path) | Unit tests and full test suite of the publication chain | 1,297 passed / 5 skipped in the automation test suite; end-to-end publication exercise deferred |

## References

- [git-rebase-signing-ci](git-rebase-signing-ci.md) — re-sign rebase mechanics (exec hooks, parent-first rebuilds, corruption recovery)
- [parallel-pr-worktree-workflow](parallel-pr-worktree-workflow.md) — worktree isolation and exact-lease rebases
- [hephaestus-interrupted-implementation-lane-recovery](hephaestus-interrupted-implementation-lane-recovery.md) — uninterrupted-lane recovery when publication never happened

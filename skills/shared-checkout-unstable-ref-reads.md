---
name: shared-checkout-unstable-ref-reads
license: BSD-3-Clause
description: "Verify live remote revision state through a forge API or an explicitly pinned SHA before a repair or write decision, because ambient refs in a shared or multi-lane Git environment can silently regress between two reads or differ across checkout lanes. Use when a fetch-by-branch-name result (such as FETCH_HEAD) is read again after any time gap, when two reads of the same ambient ref disagree, when a peer lane can fetch or merge in the same store between your reads, when one checkout lane's remote-tracking ref lags behind a lane another process refreshes, when one fetch command names two or more refs and a later command reads FETCH_HEAD, or when a post-rebase audit diff against an ambient trunk ref shows trunk-added lines missing from the rebased head because a peer fetch advanced the shared ref after the rebase base was pinned."
category: tooling
date: 2026-10-30
version: "1.2.0"
user-invocable: false
verification: verified-live
tags:
  - git
  - shared-checkout
  - ambient-refs
  - fetch-head
  - ancestry-check
  - verify-before-write
  - forge-api
---
# Skill: shared checkout unstable ref reads

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-10-30 |
| **Objective** | Prevent repair or write decisions from accepting stale readings of ambient Git refs (`FETCH_HEAD`, `origin/<branch>`) in shared, concurrently fetched environments |
| **Outcome** | A false "pull request content dropped" conclusion, minutes from an unneeded recovery push, was stopped by a forge API re-read; a stale `origin/main` in a second checkout lane was caught by SHA pinning before it became a stale delivery base |
| **Impact** | Prevents false remote-state conclusions, duplicate recovery writes, branches based on silently outdated tips, and rebase audits that mistake a moved trunk ref for a dropped replay |

## When to Use

- You fetched a branch by name and read `FETCH_HEAD`, `origin/<branch>`, or another
  shared ref again after any pause; a peer lane may have fetched in between.
- Two reads of the same ambient ref disagree, or local Git evidence contradicts a
  recent forge read (`gh pr view --json headRefOid`, `gh pr diff`).
- Local evidence suggests remote content was lost, reverted, or replaced, and you are
  about to re-push, force-push, or open a repair: re-read the forge first.
- A resolver or automation selects one of several checkout lanes for the same
  repository; each lane that is a separate clone advances its remote-tracking refs
  only on its own fetches, so `origin/<branch>` can be days stale in an idle lane.
- One fetch names several refs (for example the base branch and a pull-request head),
  and you then read `FETCH_HEAD` as if it were the last one.
- A rebase finished against a pinned base, and `git diff origin/<trunk>..HEAD` now
  shows that lines which the trunk added after the pinned base are missing from
  the rebased head in files the pull request did not change.

## Verified Workflow

1. Bind remote state through the forge, not the ambient ref:

   ```bash
   gh pr view <n> --repo <user>/<repo> --json headRefOid,files   # binding read
   gh pr diff <n> --repo <user>/<repo>                           # content read
   ```

2. When local Git evidence must be used, pin full SHAs in the same command block as
   the fetch and read only by SHA afterwards:

   ```bash
   git fetch origin <branch>
   HEAD_SHA=$(git rev-parse FETCH_HEAD)     # pin immediately; same command block
   git log --oneline <base>..${HEAD_SHA}
   git show ${HEAD_SHA}:<path>              # never re-read FETCH_HEAD after a gap
   ```

   Name one ref in that fetch. After a fetch of two or more named refs,
   `git rev-parse FETCH_HEAD`, and other commands that read one commit, use the first
   ref on the command line only. `git merge FETCH_HEAD` is different: it merges all
   the named refs. This needs no peer and no time gap. To fetch several refs, read
   each tip by a SHA that the forge gave you, or give each ref its own destination:

   ```bash
   git fetch origin +refs/heads/<base>:refs/tmp/<id>/base +refs/heads/<branch>:refs/tmp/<id>/head
   ```

   The `+` is necessary. Without it, Git refuses the update after a force-push and the
   ref keeps the old commit. Give full source names. If fetch pruning is on, a repeat
   fetch with short names deletes the destination refs and exits 0. Use an `<id>` that
   no peer uses. Stop if the fetch exits nonzero.

3. Treat an ambient-ref read as valid only within one uninterrupted command
   sequence. A resume, a response gap, or any peer activity invalidates the earlier
   read.
4. When local Git evidence and forge evidence disagree on remote state, the forge
   wins. Investigate the checkout (peer fetch lanes, separate clones, helper
   refreshes) instead of repairing the remote.
5. Before branching from `origin/<branch>`, fetch in that exact checkout lane, pin
   the resulting SHA, and compare it against the forge-known tip.
6. Bind a post-rebase audit to the pinned rebase base SHA, not to the ambient
   trunk ref. A peer fetch can advance `origin/<trunk>` after the rebase base is
   pinned. A diff against the moved ref then shows the newer trunk's own
   additions as deletions from the rebased head in files the pull request never
   changed. Diff against the pinned SHA and compare the pinned SHA with the
   live trunk before you treat a missing line as a replay artifact:

   ```bash
   BASE_SHA=$(git rev-parse origin/main)      # pin in the same block as the fetch
   git rebase "$BASE_SHA"
   git diff -U0 "$BASE_SHA"..HEAD -- <path>   # intended pull-request delta only
   gh api repos/<owner>/<repo>/branches/main --jq .commit.sha   # live trunk tip
   ```

   If the live trunk differs from the pinned base, re-pin and rebase again
   onto the live tip. After the rebase, audit against the new pinned base. Do
   not restore lines from the newer trunk into a head that is based on the
   older base, and do not report those lines as replay artifacts.

### Quick Reference

| Symptom | Cause | Action |
| --- | --- | --- |
| Second read of an ambient ref returns an older revision | A peer lane's fetch rewrote the shared ref, or an idle clone lane holds an older copy | Pin the SHA in the same command block as the fetch; fetch in the lane you branch from |
| `git diff <ambient-ref> origin/main` suddenly empty while the forge diff still shows the change | The ambient ref regressed to the checkout's for-merge upstream | Trust `gh pr diff`; investigate the checkout |
| An ancestry or content test says a branch already has a change from the base branch | One fetch named the base first, so `FETCH_HEAD` is the base tip and the test asked about the base branch, not the pull request | Test the branch head by its own SHA |
| Local "content lost" signal after a time gap | Stale ref, not lost content | Re-verify through the forge API before any repair write |
| A post-rebase diff against ambient `origin/<trunk>` shows trunk-added lines missing from the rebased head in files the pull request never touched | A peer fetch advanced the shared `origin/<trunk>` after the rebase base was pinned, so the head is diffed against a newer trunk | Diff against the pinned base SHA. When live trunk moved, re-pin and rebase onto it. Do not restore the lines into the old-base head |

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| 1 | Read `git log --oneline FETCH_HEAD -- <path>`, `git show FETCH_HEAD:<path>`, and `git diff FETCH_HEAD origin/main` minutes after a branch fetch and an ancestor check that had bound the correct head, and nearly concluded that peer merges had silently dropped pending pull-request content | The shared checkout's FETCH_HEAD had been rewritten by peer fetch activity during the gap; the second read resolved an older entry version while the pull-request head still carried the full change (forge diff +107/+37, all checks green) | Ambient refs in a concurrently fetched checkout are mutable across lanes; re-verify remote content through the forge (`gh pr diff`, REST `pulls/<n>/files`) before any repair, and pin SHAs in the fetch command block when local evidence must be used |
| 2 | Created a worktree from `origin/main` in a resolver-selected dependency checkout after a different lane of the same environment had just reported a fresh refresh of main | That checkout lane was a separate clone whose remote-tracking refs moved only on its own fetches; its `origin/main` was days and dozens of merges stale, which silently produced a stale base | Fetch inside the checkout lane that supplies the base, pin the returned SHA, confirm it against the forge-known tip, and branch from the pinned SHA |
| 3 | Fetched the default branch and a pull-request head in one command, then ran `git merge-base --is-ancestor <fix> FETCH_HEAD` to learn whether the pull request had a fix from the default branch | `FETCH_HEAD` named the default-branch tip, which had the fix, so the test reported that the pull request had it too. The pull request did not | A wrong ref can give a confident "yes". Confirm which commit a ref resolves to before you report a result that depends on it |
| 4 | After a rebase onto a pinned base, ran `git diff origin/main..HEAD`, saw trunk-added route and test lines missing from files the pull request never changed, and started to copy them back from `origin/main` | A peer lane's `git fetch` had advanced the shared `origin/main` to a newer tip while the rebased head still had the older pinned base, so the diff attributed the newer trunk's own additions to the replay | Diff against the pinned base SHA, not the ambient trunk ref. If live trunk differs from the pinned base, re-pin and rebase again; never copy lines from a newer trunk into an old-base head |

## Results & Parameters

| Parameter | Value | Notes |
| --- | --- | --- |
| Binding read for pull-request state | `gh pr view --json headRefOid,files`, `gh pr diff`, REST `pulls/<n>/files` | Computed by the forge from live head and base |
| Valid lifetime of a shared FETCH_HEAD read | One uninterrupted command block | Any gap admits a peer rewrite |
| Local fallback when API access is unavailable | `git fetch origin <branch> && SHA=$(git rev-parse FETCH_HEAD)`, one ref per fetch, then SHA-only reads | Extends to `git fetch origin <sha>` pinning |
| Base for a new branch in multi-checkout setups | Pinned SHA after a fetch in that same lane, compared against the forge-known tip | Do not assume another lane's refresh applies |
| Audit reference after a rebase | Pinned base SHA from the fetch that started the rebase | The ambient `origin/<trunk>` can move under a peer fetch; compare the pinned SHA with live trunk before you classify a missing line |
| Verification basis | `verified-live` | Stale-ref regression and stale-clone base observed in a production multi-lane knowledge-corpus environment; the multi-ref case was observed in a live review and reproduced in a scratch repository ([notes](shared-checkout-unstable-ref-reads.notes.md)) |

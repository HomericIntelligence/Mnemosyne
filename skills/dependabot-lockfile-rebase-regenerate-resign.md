---
name: dependabot-lockfile-rebase-regenerate-resign
license: BSD-3-Clause
description: "Resolve dependency-bot manifest and generated-lock conflicts, or integrate newer default-branch content while preserving constraints, history policy, canonical security pins, and commit signing. Use when a bot dependency pull request is stale, conflicting, or needs a required base fix, and rebase or force-push might be prohibited."
category: ci-cd
date: 2026-06-11
version: "1.3.0"
user-invocable: false
verification: verified-ci
tags:
  - dependabot
  - lockfile
  - dependency-bump
  - rebase
  - merge-commit
  - history-preserving
  - semantic-merge
  - regenerate
  - locked
  - signed-commit
  - dco
  - bot-pr
  - conflict-resolution
  - constraint
  - force-with-lease
  - fast-forward-push
  - stale-info
---

# Dependency-Bot Lock Integration: Preserve Constraints, History, and Signatures

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-06-11 |
| **Objective** | Resolve dependency-bot manifest and generated-lock conflicts, or integrate required default-branch content, without weakening constraints, hand-merging generated locks, or violating history and signing policy |
| **Outcome** | The original rebase workflow passed local and hosted checks and merged. The history-preserving merge branch passed local lock, audit, workflow, and focused checks in a later bounded integration and was pushed for independent review. |
| **Verification** | `verified-ci` overall; the history-preserving branch is `verified-local` |

## When to Use

- A dependency-bot pull request is `CONFLICTING` or `DIRTY`, especially on a generated lockfile and its manifest.
- A dependency-bot branch lacks newer default-branch content that an active task needs, such as a security fix, policy fix, or canonical transitive dependency pin.
- The default branch refactored the dependency layout after the bot opened the pull request, so the bot edit targets an obsolete block.
- A generated lockfile conflict tempts a manual merge, `--ours`, or `--theirs` selection.
- Repository policy requires signed commits or DCO trailers, and the bot commits do not satisfy that policy.
- Repository policy or task instructions **prohibit rebase and force-push**, or require preservation of the bot branch history.
- A bot branch moves during integration and a lease push reports stale information.

Do not rewrite or integrate a bot pull request only because it is old. Integrate it when a reported conflict, active task requirement, explicit bounded scope, or necessary default-branch fix requires it. Leave unrelated dependency pins unchanged.

## Verified Workflow

### Quick Reference

Choose one integration mode before you change the branch.

```bash
# Prepare one isolated worktree from the exact live pull-request head.
git fetch origin
git worktree add <worktree> -b <integration-branch> <exact-head>
cd <worktree>
git rev-parse HEAD

# Mode A — permitted rebase: rewrite and re-sign every replayed commit.
git rebase origin/<base> \
  --exec 'git commit --amend --no-edit -s -S --reset-author'
# Resolve manifests and generated locks, then run canonical validation.
git push --force-with-lease=refs/heads/<pr-branch>:<recorded-old-head> \
  origin HEAD:refs/heads/<pr-branch>

# Mode B — history-preserving merge: preserve the bot head as first parent.
git merge --no-ff -S --signoff \
  -m "Merge branch '<base>' into <pr-branch>" origin/<base>
# Resolve only authorized conflicts, then run canonical validation.
git push origin HEAD:refs/heads/<pr-branch>
```

For a conflicted Mode B integration, use `git merge --no-ff --no-commit origin/<base>`, stage only resolved in-scope paths, then create the signed DCO commit with `git commit -S -s`. Do not use force.

### Detailed Steps

1. **Confirm need, mode, and live state.** Record the pull-request state, exact head, base branch, and proposed integration mode. Stop or report if the pull request is closed or already contains the required base change. Use a separate isolated worktree for each bot pull request. Never rewrite a bot branch in a shared checkout.

2. **Follow the repository history policy.**
   - In **rebase mode**, rewrite only when policy permits it and the task needs the base content. Re-sign every replayed commit with a committer email that matches a signing-key UID. Include DCO sign-off when required. Do not keep the bot signature on rewritten commits.
   - In **history-preserving merge mode**, use a signed DCO merge commit. The original bot head must be the first parent and the merged base commit the second parent. Do not rebase, amend, squash, force-push, or alter unrelated pins. Resolve only dependency, workflow, and lock conflicts in scope.
   - Verify the local signature, hosted verification when available, and the required trailer before publication.

3. **Treat manifest conflicts as constraint edits.** Read the intended version change from the bot commit. Apply only that change to the current default-branch layout. Remove an obsolete block that the bot reintroduced. Update every manifest that must agree. A text-valid merge that restores a retired layout is still a defect.

4. **Never hand-merge generated lockfiles.** A lockfile records resolved versions and hashes. On conflict or stale metadata, start from the merged base lockfile and regenerate with the owning tool. Use a plain lock refresh for manifest metadata changes. Do not use a broad upgrade unless the task explicitly authorizes it. If the resolver reports that the lock already satisfies the change, keep it unchanged.

5. **Keep the merged base's canonical security pins.** Compare the final lockfile package record with the merged base for each base-updated or security-pinned transitive dependency. Keep the base version and hashes when the task requires that canonical fix. A clean merge can still be wrong if a stale bot change or manual resolution restores an older entry. Check the final scoped diff against the merged base to prove that only intended bot updates and required base changes remain.

6. **Run the repository's canonical validation before publication.**
   - Install or synchronize the complete locked dependency set.
   - Run the read-only lock freshness check.
   - Run the fail-closed dependency audit without weakening, suppressing, or bypassing it. Report local packages that the scanner cannot audit.
   - For workflow or action updates, run the offline workflow security scan, workflow schema validation, and inventory check.
   - Run focused tests for the changed workflow, policy, bot-identity, or lock behavior.
   - When dependency tools change, run the affected lint, format, and type checks.
   - Run whitespace and conflict-marker checks, and verify that the working tree is clean before commit or push.

7. **Recheck live state and publish by mode.** Re-read pull-request state, head, and remote ref immediately before push. Stop if the pull request closed or the remote head moved. In rebase mode, use a lease pinned to the recorded old head. In merge mode, use a normal fast-forward push. Never use a plain force push. After a normal or lease push, read the remote head again.

8. **Handle a moved bot branch by comparison, not overwrite.** Re-fetch and compare the new bot head and its base. If the bot already regenerated its bump on the required base, that head is newer evidence of the same intent: preserve it and push nothing. If the branch moved to content that still needs integration, start from the new exact head. Do not overwrite the newer bot work with an older local resolution.

9. **Record the exact integrated base.** The default branch can advance during validation. Report the base commit each pull request actually merged. Add another integration only when the task requires the newer base or a new conflict blocks it. Do not silently chase a moving default branch.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Rely on author-scoped sync tooling | Expected a tool scoped to the current user's pull requests to update bot pull requests | Bot-authored branches are outside that scope and are skipped silently | Use a separate manual integration pass for bot branches |
| Keep the bot's manifest block | Resolved the manifest conflict by keeping the bot side | The default branch had refactored and consolidated the dependency block; the bot side restored an obsolete layout | Apply only the constraint edit to the current default-branch layout |
| Hand-merge the lockfile | Removed conflict markers or selected one whole side in a generated lockfile | A mixed generated lockfile can contain inconsistent versions and hashes and fail the locked check | Regenerate the lockfile with the owning tool |
| Keep the bot signature after rewrite | Left the original bot commit identity or signature on a replayed commit | Rewritten objects carry a new identity and can fail signature or DCO policy | Re-sign every rewritten commit with the required committer identity and sign-off |
| Edit only one manifest | Updated one dependency manifest and omitted its peer manifest | A consistency check requires all related manifests to agree | Apply the constraint change to every related manifest |
| Push past a moved bot branch | Retried a lease push after the bot regenerated its branch | The remote head had moved and contained newer evidence of the same intent | Re-fetch, compare base and content, and preserve or integrate from the new head |
| Rebase or force-push under a history-preservation rule | Applied the normal bot-rebase recipe when the task prohibited history rewrite | It violated scope and replaced the preserved bot parent instead of adding a merge commit | Use a signed DCO merge commit and a normal fast-forward push |
| Accept the stale branch lockfile as final | Trusted the bot branch or a direct diff against the default branch without checking the merged lock entry | The stale branch carried an older transitive pin while the default branch had a required canonical security fix | Compare the final package record with the merged base and keep the base version and hashes |
| Chase a moving default branch after merge | Tried to keep replacing the integration base while validation ran | The validation target moved and the bounded integration work could not finish | Record the exact integrated base; merge a newer base only when a new conflict or scope requires it |

## Results & Parameters

`verified-ci` rebase instance:

```text
Constraint edit: re-apply one dependency constraint to the refactored manifest layout
Lockfile:       resolver reports the current lock already satisfies the constraint
Validation:     locked install and required hosted checks pass
Push:           lease-protected push, then merge after checks pass
```

`verified-local` moved-branch branch:

```text
Trigger:        the bot regenerated its branch on the required base during work
Observation:    a lease push reports stale information
Action:         re-fetch, compare base and content, preserve the bot head, push nothing
```

`verified-local` history-preserving integration:

```text
Scope:          two open dependency-bot pull requests needing required base content
Worktrees:      one isolated worktree per exact bot head
Merge:          signed DCO merge commits; original bot head first parent, base second
Lockfile:       generated lock auto-merged cleanly and kept the base canonical pin
Validation:     locked sync, lock check, fail-closed audit, workflow scans and schema,
                focused workflow and policy tests, lint/format/type checks, diff checks
Publication:    normal fast-forward pushes after live head checks; no force or rebase
Outcome:        hosted signatures verified; pull requests stayed open for review
```

Parameters: one worktree per pull request; exact live head as start point; explicit path staging; signed DCO commit; pinned lease for rewrite mode; normal push for merge mode; canonical base pin retained; no unrelated dependency edits.

**Related skills:** `pr-rebase-conflict-resolution-patterns` for general conflict resolution and `dependency-update-automation-bot-prs` for bot pull-request scope review.

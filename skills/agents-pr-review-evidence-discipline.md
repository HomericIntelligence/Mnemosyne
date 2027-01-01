---
name: agents-pr-review-evidence-discipline
license: BSD-3-Clause
description: "Use PR-head evidence for rename reviews, reproduce a review finding before remediation, classify the evidence face when a node fails locally but is green in CI, avoid unnecessary follow-up commits, prove every added fix or regression test with a before/after result, and keep a post-review amended head covered by an exact-head re-verification."
category: tooling
date: 2026-07-11
version: "1.5.0"
user-invocable: false
verification: verified-local
tags: [pr-review, evidence-tagging, branch-vs-tip, dry-thrash, auto-merge, code-review, adr-014, verified-local, verified-ci, chore-rename, remedy-proof, mutation-check, regression-test, review-finding-reproduction, false-positive, exact-head-currency, post-review-amendment]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/agents-pr-review-evidence-discipline.history"
history-cleanup-date: "2026-09-20"
---

# PR Review Evidence Discipline

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-07-11 |
| **Objective** | Codify the review-evidence rules learned during the HomericIntelligence rename-sweep (ADR-015 + ADR-016) review cycle, so future agents don't repeat the same overclaim / false-positive patterns. |
| **Outcome** | Eight rules: PR-head evidence, evidence tagging, dry-thrash avoidance, remedy proof, auto-merge isolation, environment-face separation, review-finding reproduction, and exact-head currency for post-review amended heads. Apply on every PR review where a verdict or remediation depends on evidence. |
| **Verification** | verified-local (file-only; no CI observation on the rules themselves) |
| **History** | [changelog](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/agents-pr-review-evidence-discipline.history) |

## When to Use

- Reviewing a `chore/rename-*` PR or any cross-package rename PR.
- Posting a `CLEAN` / `DIRTY` / `NO-GO` verdict comment on a PR.
- Deciding whether to push a follow-up commit on a chore branch.
- Deciding whether to enable `--auto --rebase` on a sub-repo PR.
- Catching a teammate's overclaim that "CI is green" without `gh pr checks` evidence.
- A test passes in CI but fails in your checkout, and you are about to report it as
  a defect.
- Deciding whether an added regression test proves the behavior it names.
- A review comment asserts a contradiction, a count mismatch, or a failing command,
  and you are about to change the artifact to satisfy it.
- A verdict, approval, or wrap-up comment was posted at one head, the branch is amended or
  re-pushed at a new head, and a step such as auto-merge, a follow-up verdict, or a terminal
  wrap-up must bind the new head.

## Verified Workflow

### Quick Reference

```bash
# 1. Always verify on the PR's actual branch
git fetch origin refs/heads/<chore-branch>:refs/remotes/origin/<chore-branch>
git checkout <chore-branch>
# Inspect: NOT origin/main HEAD

# 2. Tag your evidence level
echo "verified-local"  # file-only grep/diff
echo "verified-ci"     # only after `gh pr checks` shows green

# 3. Don't push cosmetic follow-ups
# If the PR is already CLEAN on the chore branch, post the verdict, don't commit.

# 4. Auto-merge is per-PR
gh pr merge <PR> --auto --rebase   # gates independently per PR

# 5. Reproduce a review finding before you change the artifact
git rev-parse HEAD
<exact command from the review>
# If the claim is false, reply with the command and output; do not edit.

# 6. Re-verify an amended head before you represent a verdict as covering it
git rev-parse HEAD   # the amended head you mean to cover
git diff <reviewed-head>..HEAD --stat   # the delta to re-verify
```

### Detailed Steps

1. **Branch-vs-Tip Discipline.** Default-branch tip (`main`) shows the post-merge state, NOT the in-progress PR state. Inspect the actual PR head before claiming a residual; fetch it if the required revision is not available locally. A "NO-GO" verdict based on `origin/main` is a false positive when the PR's chore branch is clean.

**Concrete example from this session:** Agamemnon#444 was initially flagged NO-GO because `target_include_directories(ProjectAgamemnon_core ...)` appeared at `CMakeLists.txt:105` on the default-branch tip. Re-verifying the actual chore branch (`chore/rename-drop-project-prefix-r2`, HEAD `3de2053`) showed zero matches. The literal was on `main`, not the PR. Lesson: never trust the default-branch tip for in-progress PR review.

2. **Evidence Tagging.** Distinguish `verified-local` (file-only grep / diff evidence) from `verified-ci` (CI gate observed green via `gh pr checks`). Never claim `verified-ci` without observation. If the CI status has not been observed, the verdict is `verified-local` regardless of how clean the diff looks.

**Concrete example from this session:** 11 PR verdicts were issued during the rename-sweep cycle; 3 of those were subsequently corrected (Agamemnon NO-GO retraction, Hermes CI-drag qualifier, Nestor default-branch-tip qualifier). All 11 were tagged `verified-local` (file-only) rather than `verified-ci` because no `gh pr checks` observation was performed in the agent session.

```bash
# How to upgrade verified-local to verified-ci:
gh pr checks <PR> --repo <org>/<repo> --jq '.[] | select(.conclusion=="FAILURE") | .name'
```

3. **DRY-Thrash Avoidance.** On cosmetic PRs, avoid follow-up commits when the review finds no defect. Correct substantiated defects when that work is authorized. Pushing noise commits risks merge conflict with the operator's working copy and creates PR pileup.

**Concrete example from this session:** Telemachy#300, Mnemosyne#3050, Odyssey#5584, and Keystone#603 had zero residuals on their chore branches. The 4 cosmetic PRs (plus 4 others) received clean verdict comments rather than follow-up commits, avoiding merge conflicts with the operators' in-progress work. Rule: if `grep -rnE "project<Name>" --exclude-dir=.git .` returns 0, post a clean verdict, do not commit.

4. **Remedy proof.** A claim that a fix or a new test guards a behavior is evidence only when one run shows the old code failing it and one run shows the new code passing it. A test that passes before and after the change asserts nothing about that change. A comment or a probe from another reviewer is not that evidence.

```bash
# 1. Run the new test at the base commit: it must fail.
git stash push -- <test file>   # or check out the base test file
uv run --locked pytest <test file> -q    # expect a failure
git stash pop
# 2. Run it at the reviewed head: it must pass.
uv run --locked pytest <test file> -q
```

**Concrete example from this session:** a guard for a client/server error split was tested only at one call site, so a regression at the other call site would still show a full green run. The reviewer added a test that forces each error number at that call site and ran it in both trees: it fails at the base commit and passes at the amended head. The reviewer then reported `GO after this fix` with the new commit instead of a plain `GO`. Note the limit: that reviewer compared the source-level result by hand, because a test that only forces an error number cannot fail at a base commit whose code does not yet contain the split. State which result was observed, and do not claim a base-run failure you did not run.

5. **Auto-Merge Isolation.** `--auto --rebase` is per-PR; one PR's gate state does not transfer. Each PR must be evaluated independently against its own `gh pr checks` output.

**Concrete example from this session:** Eleven sub-repo PRs were reviewed independently. One PR's gate state (e.g. Agamemnon#444 green) does NOT transfer to another (e.g. Charybdis#274 may be red). Each PR's `--auto --rebase` arming is per-PR:

```bash
gh pr merge 275 --auto --rebase --repo HomericIntelligence/Charybdis
gh pr merge 444 --auto --rebase --repo HomericIntelligence/Agamemnon
# These operate on independent gate state; arming one does not affect the other.
```

6. **Separate an environment face from a code defect before you report.** A test that
   passes in CI and fails in your checkout is an environment claim until you hold
   evidence of a defect. Find the ambient value the gate reads, set it to a neutral
   value, and run the same node again in the same command block:

   ```bash
   # Read the ambient value, then change only it and re-run the same node.
   umask   # 0002 creates group-writable files; a 0o022 mode gate refuses them
   ( umask 022; <runner> <same node> )   # passes -> environment face, not a defect
   ```

   Test one variable at a time. When a neutral value flips the result, report the
   ambient variable and its value as the cause. Do not report the node as red on the
   default branch. Do not weaken the gate: a refusal that is correct under a hostile
   umask, a permissive parent directory, or a foreign owner is by design. Fix the
   environment or the fixture, not the check. When CI is green at the same commit and
   your checkout is red, treat CI as the higher evidence face and explain the gap.

7. **Review-finding reproduction.** A review comment is a hypothesis, not proof. Before you change an artifact, run the command or check that the finding cites on the reviewed head. Record the exact command, the reviewed commit, and the output. If the claim is false, reply with that evidence, resolve the thread, and keep the artifact unchanged. If the claim is true, make the smallest fix. Show the failing result before the fix and the passing result after it. Do not edit a correct artifact to make a false finding disappear.

**Concrete example from this session:** a reviewer reported that two rows gave different test counts for the same commit. The exact test command on the reviewed head returned the count already in the document. The response cited the command and the output. The document did not change.

8. **Exact-head currency for post-review amended heads.** A verdict (GO / NO-GO, an approving
   review, or a wrap-up comment) is scoped to the exact commit the reviewer read. Once the
   branch is amended or re-pushed, the new head is a new review object. Do not:

   - write "this exact head", "the reviewed instance is `<new-head>`", or a covered/green claim
     in a verdict comment for a head no reviewer has read;
   - enable auto-merge, post a passing verdict, or claim the amended head is reviewed or ready
     before a focused re-verification of that head; or
   - treat a pre-amendment GO as covering the amended commit.

   The correct moves, in increasing cost order:
   1. Focused re-verification of the amended head: read the delta since the reviewed head,
      re-run the checks and tests the delta touches, and confirm the commit carries its
      required trailer/signature. Report the exact head, what was re-verified, and any
      residual gaps.
   2. Disclose the gap in the verdict or wrap-up when re-verification is impossible or not
      authorized: name the reviewed head, the amended head, and what is NOT covered, and
      do not merge until an exact-head GO exists.
   3. If a previously posted comment over-claimed coverage, post an honest correction naming
      the reviewed head and the amended head — never silently re-issue the claim.

   **Concrete example (generic):** a full diff review returned GO with two required P2
   follow-ups. Both fixes were folded into the same commit, which produced a new head the
   reviewer had never read. A wrap-up comment representing that head as reviewed was wrong
   until a focused re-verification of the new head ran (delta, tests, signature, DCO
   trailer) and an honest review-history correction was posted. The amended head was then
   merged; the review record showed which head each pass covered.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| 1 | NO-GO on Agamemnon#444 based on `origin/main` HEAD showing `ProjectAgamemnon_core` literal | The chore branch (HEAD `3de2053`) was clean; the literal was on main, not on the PR | Always verify on the PR's head branch, not default-branch tip |
| 2 | "CI is green" claim without `gh pr checks` | Speculative; risked approving a PR with a red gate | Tag evidence level: only `verified-ci` after observation |
| 3 | Pushed follow-up cosmetic commits to a clean chore branch | Triggered merge conflict with operator's working copy | If the PR is clean, report the verdict without a noise commit; continue remaining requested work |
| 4 | Reported a node as red on the default branch because it failed in a local checkout | CI was green at the same commit. The host umask was `0002`, so the fixture file was group-writable (`0o664`) and a correct `0o022` identity gate refused it. The closure note attributed the failure to the temporary-directory path, but the node also failed under a root-owned sticky directory | Test one ambient variable at a time. Run the same node under a neutral value. When that flips the result, the check is right and the environment is the cause |
| 5 | Accepted a passing test as proof of a regression guard | The test passed before and after the change, so it proved nothing | Run the new test at the base commit and at the head; report a fix only with both results |
| 6 | Edited an artifact to satisfy a reviewer's count-mismatch claim without running the cited command | The exact command returned the count already recorded, so the edit would have made the record wrong | Reproduce the finding on the reviewed head first. Answer a false finding with the command and output; keep the artifact unchanged |
| 7 | Re-issued a verdict as covering an amended head (a new commit after the review) | The reviewer had read the pre-amendment head only; the claim represented an unreviewed commit as reviewed | Re-verify the exact amended head (delta, checks, tests, signature, trailer) or state the exact head gap honestly; an over-claimed verdict is corrected by a follow-up, never re-issued |

## Results & Parameters

### Apply pattern

| PR type | Action | Verdict tag |
|---------|--------|-------------|
| `chore/rename-*` with verified local residuals | Push follow-up commit on `<pr-number>-<slug>` branch, open new PR targeting chore | `verified-local` (cite file:line) |
| `chore/rename-*` with verified CI green | Post clean verdict, do not push follow-up | `verified-ci` (cite `gh pr checks` output) |
| `chore/rename-*` with CI status unobserved | Post clean verdict with evidence tag | `verified-local` (do not overclaim `verified-ci`) |
| Strictly cosmetic `chore/*` PR | Post clean verdict, no follow-up commit | `verified-local` |
| Node red locally, green at the same commit in CI | Report the ambient variable and value; re-run under a neutral value | `verified-local` (state that CI is green) |
| PR with a defect that needs a fix or a new guard test | Push the smallest correct commit, run the new test at the base and at the head | `GO after this fix` plus both run results |
| Review finding asserts a contradiction, count mismatch, or failing command | Run the cited check on the reviewed head. If false, reply with the command and output and keep the artifact unchanged; if true, fix and show before/after | `verified-local` or `verified-ci` as observed |
| Review GO at head A; branch amended/re-pushed to head B before merge | Re-verify head B (delta, checks, tests, commit trailer/signature) or disclose the exact head gap; do not post a covered/green verdict for head B | `verified-local` or `verified-ci` as observed at head B |

### Naming

- Branch: `<pr-number>-<slug>` (e.g. `274-residual-include-path`).
- Commit prefix: `fix(scope):` for build/code, `chore:` for cosmetic.
- PR body: `Refs: #<original-pr>` to link follow-up to chore branch.

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| HomericIntelligence/Charybdis | PR #274 follow-up at CMakeLists.txt:27 | Residual `projectcharybdis` literal post-rename |
| HomericIntelligence/Agamemnon | PR #444 retraction | Prior NO-GO was based on default-branch tip, not chore branch |
| HomericIntelligence/* | 12-PR rename sweep | Cross-repo evidence tagging audit |
| A private repository | A review comment claimed a count mismatch at the reviewed head | The exact command returned the count already recorded; the reply cited it and the artifact stayed unchanged. |

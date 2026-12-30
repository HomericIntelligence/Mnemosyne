---
name: agents-pr-review-evidence-discipline
license: BSD-3-Clause
description: "Use PR-head evidence for rename reviews, reproduce a review finding before remediation, classify the evidence face when a node fails locally but is green in CI (including blob-identity binding when the head's own CI is pending), match the required gate's file scope and new-file hooks before you call a focused local check clean, verify each claimed review fix at an exact pull-request head from remote content, commit-scoped checks, and an extracted head tree, avoid unnecessary follow-up commits, and prove every added fix or regression test with a before/after result, and verify a pre-existing failure claim at the true merge base rather than an earlier pull-request head."
category: tooling
date: 2026-07-11
version: "1.9.0"
user-invocable: false
verification: verified-local
tags: [pr-review, evidence-tagging, branch-vs-tip, dry-thrash, auto-merge, code-review, adr-014, verified-local, verified-ci, chore-rename, remedy-proof, mutation-check, regression-test, review-finding-reproduction, false-positive, blob-identity, pending-ci-run, setup-step-hang, gate-scope, whole-tree-typecheck, test-file-type-error, exact-head-fix-verification, commit-scoped-checks, head-tree-tests, pre-existing-claim, merge-base, base-attribution, end-of-files-hook, new-file-hook]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/agents-pr-review-evidence-discipline.history"
history-cleanup-date: "2026-09-20"
---

# PR Review Evidence Discipline

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-07-11 |
| **Objective** | Codify the review-evidence rules learned during the HomericIntelligence rename-sweep (ADR-015 + ADR-016) review cycle, so future agents don't repeat the same overclaim / false-positive patterns. |
| **Outcome** | Ten rules: PR-head evidence, evidence tagging, dry-thrash avoidance, remedy proof, auto-merge isolation, environment-face separation (with blob-identity binding for a pending head run), review-finding reproduction, required-gate scope and new-file hook matching, exact-head verification of a claimed fix, and pre-existing-claim base binding. Apply on every PR review where a verdict or remediation depends on evidence. |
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
- A test fails locally at the default-branch head, the hosted run for that head is
  pending, stalled, or absent, and you are about to report the head as red.
- A hosted run keeps test shards in progress much longer than their normal duration.
- A focused local type check or lint passes on changed source files, but the required lint job uses a whole-tree hook that also checks the changed tests.
- A required check fails only in a new test file, and you must decide whether the verdict is blocked.
- A new Markdown file fails the required lint job on a final-newline hook while the Markdown linter reports zero errors.
- A read-only review must verify a pull-request head after the author says the prior
  findings are fixed, before you apply a pass label.
- A pull-request check rollup shows a pending or mixed lint row while the
  commit-scoped check records are terminal.
- Deciding whether an added regression test proves the behavior it names.
- A review comment asserts a contradiction, a count mismatch, or a failing command,
  and you are about to change the artifact to satisfy it.
- A pull request says a failing test or check "reproduces at the base", "is pre-existing",
  or "was present before the repair", and you must verify that claim before a verdict.
- A repaired pull request has an earlier review head, and the author treats that earlier
  head as the base.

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

# 6. Bind a green hosted run to the failing tree when the head's own run is pending
gh api repos/<owner>/<repo>/contents/<path>?ref=<failing-sha> --jq .sha
gh api repos/<owner>/<repo>/contents/<path>?ref=<green-sha> --jq .sha
# Equal blob SHAs -> same content. Read both from the remote refs, not a local copy.

# 7. List pending jobs and the step that holds each one
gh api repos/<owner>/<repo>/actions/runs/<run-id>/jobs \
  --jq '.jobs[] | select(.conclusion == null) | {name, open: [.steps[] | select(.status != "completed") | .name]}'

# 8. Read the failed required job log and run the gate hook on every changed file
gh run view --repo <owner>/<repo> --job <job-id> --log | grep -E 'Failed|error:'
<gate-owned hook command> <changed source, test, and Markdown files>

# 9. Read a claimed fix from the remote head, not from the local checkout
gh api repos/<owner>/<repo>/contents/<path>?ref=<head-sha> --jq .content \
  | base64 -d > <tmp>/head-file
# Check byte properties on <head-file>, and check each linked target exists at <head-sha>.

# 10. Read commit-scoped checks and the required lint job steps
gh api repos/<owner>/<repo>/commits/<head-sha>/check-runs \
  --jq '.check_runs[] | select(.status != "completed" or .conclusion != "success") | {name,status,conclusion}'
gh api repos/<owner>/<repo>/actions/jobs/<job-id> \
  --jq '.steps[] | "\(.name)\t\(.conclusion)"'
# The step list must show the required hooks, for example type check, markdown lint, and end-of-file.

# 11. Run focused tests in an extracted head tree without changing the local checkout
mkdir -p <tmp>/head && curl -sSL https://codeload.github.com/<owner>/<repo>/tar.gz/<head-sha> \
  | tar xz -C <tmp>/head --strip-components=1
cd <tmp>/head && PYTHONPATH="$PWD" <env-python> -c "import <pkg>; print(<pkg>.__file__)"
cd <tmp>/head && PYTHONPATH="$PWD" <env-python> -m pytest <tests> --override-ini="addopts=" -q
# The printed module path must be inside <tmp>/head before you trust the run.

# 12. Verify a "pre-existing at base" claim at the true merge base
git fetch origin <target-branch>
base=$(git merge-base <reviewed-head> origin/<target-branch>)
git worktree add --detach <scratch-path> "$base"
# Run the same node in <scratch-path> and in the reviewed head.
# Pass at base + fail at head -> introduced by the branch.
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

   When the failing head has no completed hosted result, qualify a green run at
   another commit by content identity before you rely on it. Compare the blob SHA
   of each file that decides the failing outcome — the test, the affected source or
   template, and the dependency lockfile — between the failing head and the green
   commit. Equal blob SHAs prove that the green run tested the same content, so the
   local failure is an environment face and not a head defect. Read each SHA from
   the remote refs; a scratch copy can lag the head.

   A pending shard is not a failed result. Read the job steps of each pending job:
   a shard that runs much longer than its normal duration while a setup or install
   step stays `in_progress` is an infrastructure hang. Report the run as pending or
   stalled, not red.

7. **Review-finding reproduction.** A review comment is a hypothesis, not proof. Before you change an artifact, run the command or check that the finding cites on the reviewed head. Record the exact command, the reviewed commit, and the output. If the claim is false, reply with that evidence, resolve the thread, and keep the artifact unchanged. If the claim is true, make the smallest fix. Show the failing result before the fix and the passing result after it. Do not edit a correct artifact to make a false finding disappear.

**Concrete example from this session:** a reviewer reported that two rows gave different test counts for the same commit. The exact test command on the reviewed head returned the count already in the document. The response cited the command and the output. The document did not change.

8. **Match the required gate's scope before you call a check clean.** A focused local command can pass while the required gate fails. A whole-tree hook type-checks new test files too. A new Markdown file with no final newline can fail an end-of-files hook that modifies the file, even when the Markdown linter reports zero errors. When a PR body says a type check, lint, or format check is clean, confirm the file scope and the hook that the required job runs. Run the gate's own hooks over every changed file, including new tests and Markdown files. Read the failed required job log for the hook name and the file and line. A required check that fails in a new file is still a blocking defect: post NO-GO and cite the file and line. Do not treat it as an unrelated, cosmetic, or flaky failure.

9. **Exact-head verification of a claimed fix.** When the author says that prior findings are fixed and the review is read-only, verify each claim against content at the exact current head commit. Read the head identity again before you verify and before you publish. Do not trust the commit message, the local checkout, or the default branch. For each claimed fix, fetch the file blob at the head commit and test the property that the finding names: a trailing newline is a byte check, and a cross-reference must resolve to an existing target at the same commit. Read the commit-scoped check records and the required job steps. A pull-request rollup row can show a stale or pending state, and a green job name alone does not prove that a named lint hook ran. When hosted checks do not execute focused behavior tests, extract the head tree into an isolated temporary directory, bind imports to that tree, print the imported module path to prove the binding, and run the focused tests there. Do not change the reviewed checkout or the branch. Apply a pass label only after a fresh read of the head commit, the open threads, and the required checks shows no unresolved blocking thread and only green required checks. Remove the sibling label in the same operation. Do not merge when the instruction reserves that action.

10. **Pre-existing-claim base binding.** When a pull request says that a failing node is
   "pre-existing" or "reproduces at the base", find the true merge base of the reviewed
   head and the target branch. Run the node in a checkout at that merge base. Do not
   use an earlier pull-request head as the base. An earlier pull-request head contains
   the branch's own commits, so a branch-introduced failure can fail there and still
   pass at the merge base. If the node passes at the merge base and fails at the
   reviewed head, classify the failure as introduced by the branch. Report that result
   even when the author compared against an earlier review head.

**Concrete example from a review session:** a repaired pull request said that a failing
test "reproduces at the pre-repair base". The test failed at the reviewed head and at
the earlier review head, but it passed at the true merge base. The failure was
introduced by the branch, and the review returned NO-GO. The earlier review head was
not the base.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| 1 | NO-GO on Agamemnon#444 based on `origin/main` HEAD showing `ProjectAgamemnon_core` literal | The chore branch (HEAD `3de2053`) was clean; the literal was on main, not on the PR | Always verify on the PR's head branch, not default-branch tip |
| 2 | "CI is green" claim without `gh pr checks` | Speculative; risked approving a PR with a red gate | Tag evidence level: only `verified-ci` after observation |
| 3 | Pushed follow-up cosmetic commits to a clean chore branch | Triggered merge conflict with operator's working copy | If the PR is clean, report the verdict without a noise commit; continue remaining requested work |
| 4 | Reported a node as red on the default branch because it failed in a local checkout | CI was green at the same commit. The host umask was `0002`, so the fixture file was group-writable (`0o664`) and a correct `0o022` identity gate refused it. The closure note attributed the failure to the temporary-directory path, but the node also failed under a root-owned sticky directory | Test one ambient variable at a time. Run the same node under a neutral value. When that flips the result, the check is right and the environment is the cause |
| 5 | Accepted a passing test as proof of a regression guard | The test passed before and after the change, so it proved nothing | Run the new test at the base commit and at the head; report a fix only with both results |
| 6 | Edited an artifact to satisfy a reviewer's count-mismatch claim without running the cited command | The exact command returned the count already recorded, so the edit would have made the record wrong | Reproduce the finding on the reviewed head first. Answer a false finding with the command and output; keep the artifact unchanged |
| 7 | Reported the default-branch head as red from a local module run (3 failed, 375 passed) while the head's hosted run was still in progress | The failing test, template, and lockfile had the same blob SHAs as a hosted-CI-green pull-request head that passed all shards. The 6 pending shards had run for more than 65 minutes with the runner package-install step still `in_progress`. The failures were an environment face, not a head defect | Bind a green hosted run to the failing files by blob SHA before you report a head as red. Read pending job steps to tell a setup-step hang from a test failure |
| 8 | Accepted a focused type check on the changed source files as proof that the required lint gate was clean | The required lint job ran a whole-tree hook that also type-checked the new regression test. The test named a module attribute that the module did not export, so the required lint job failed at that test line | Match the gate's file scope and hook. Run the gate hook over changed source and test files before a GO. A required-check failure in a test file blocks the verdict |
| 9 | Accepted the commit message as proof of the fixes and treated mixed pull-request check rows as current evidence at a new head | The commit message is not evidence, and a pull-request rollup row can belong to another attempt or state. A local editable environment resolves the package to another checkout | Verify each claimed fix from head blobs, read commit-scoped check records and job steps, and run focused tests in an extracted head tree with an import-path proof |
| 10 | Accepted a prior review head as the "pre-repair base" for a pre-existing failure claim | The failing node failed at the reviewed head and at the earlier review head, but it passed at the true merge base. The earlier head contained the same branch commits | Resolve the merge base of the reviewed head and the target branch. A prior PR head is not the base. Classify a base pass and a head fail as introduced |
| 11 | Treated clean Markdown linter output as proof that the required lint job was clean | The new Markdown file had no final newline. The end-of-files hook modified it and the required lint job failed, although the Markdown linter reported zero errors | Run the required lint hooks on new files, not only the linter. A hook that modifies a file makes the check red; add the final newline |

## Results & Parameters

### Apply pattern

| PR type | Action | Verdict tag |
|---------|--------|-------------|
| `chore/rename-*` with verified local residuals | Push follow-up commit on `<pr-number>-<slug>` branch, open new PR targeting chore | `verified-local` (cite file:line) |
| `chore/rename-*` with verified CI green | Post clean verdict, do not push follow-up | `verified-ci` (cite `gh pr checks` output) |
| `chore/rename-*` with CI status unobserved | Post clean verdict with evidence tag | `verified-local` (do not overclaim `verified-ci`) |
| Strictly cosmetic `chore/*` PR | Post clean verdict, no follow-up commit | `verified-local` |
| Node red locally, green at the same commit in CI | Report the ambient variable and value; re-run under a neutral value | `verified-local` (state that CI is green) |
| Node red locally, head CI pending or absent, a green commit has the same failing-file blob SHAs | Cite the matching blob SHAs and the green run; report the local failure as an environment face. Report long-pending shards as stalled, not red | `verified-local` (state the blob binding and the green CI) |
| PR with a defect that needs a fix or a new guard test | Push the smallest correct commit, run the new test at the base and at the head | `GO after this fix` plus both run results |
| Review finding asserts a contradiction, count mismatch, or failing command | Run the cited check on the reviewed head. If false, reply with the command and output and keep the artifact unchanged; if true, fix and show before/after | `verified-local` or `verified-ci` as observed |
| Focused local check passes, but a required gate fails in a changed test file | Read the failed job log for the hook and file. Run the gate hook over all changed files. Post NO-GO with the file and line | `verified-ci` when the red required gate is observed, or `verified-local` after the gate hook is reproduced |
| Read-only review of a claimed fix at a pull-request head | Verify each claim from head blobs, read commit-scoped check records and required job steps, and run focused tests in an extracted head tree bound by the import path. Apply the pass label only after a fresh head, thread, and check read | `verified-ci` for the checked commit; name the exact head |
| Author says a failing node is pre-existing or "reproduces at the base" | Resolve the true merge base against the target branch and run the node at that base and at the reviewed head. Do not use an earlier PR head as the base | `verified-local` with both results; a base pass and a head fail is an introduced failure |
| Markdown linter passes, but the required lint job fails after a hook modifies a new Markdown file | Treat the modified-file hook failure as blocking. Add the final newline and rerun the gate hook. Keep NO-GO until the required check is green | `verified-ci` (cite the hook and required check) |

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
| A private repository | Local module run at the default-branch head failed while the head's hosted run was pending | The failing files had the same blob SHAs as a CI-green pull-request head, and the pending shards were hung on a package-install step. Treated as an environment face |
| A private repository | A focused type check on changed source files passed, but the required lint job failed in a new regression test | The lint job used a whole-tree type-check hook. The new test named an unexported module attribute. Reproduced locally and reported as a blocking finding at the exact head |
| A public repository | Read-only review of a claimed fix at a pull-request head | Five prior findings verified from head blobs, required lint hooks verified in the job steps, all commit-scoped checks green, and focused tests run in an extracted head tree; label applied; no unresolved blocking thread |
| A private repository | A repaired pull request claimed a failing test reproduced at the "pre-repair base" | The test failed at the reviewed head and at the earlier review head, but passed at the true merge base. Classified as branch-introduced |
| A private repository | Markdown linter reported zero errors, but the required lint job failed on a new Markdown file | The end-of-files hook modified the file because it had no final newline. The review reported a blocking thread and stayed NO-GO. |

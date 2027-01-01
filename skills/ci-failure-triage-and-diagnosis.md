---
name: ci-failure-triage-and-diagnosis
description: "Diagnose CI failures from run logs and revision-specific workflows. Distinguish source defects, missing required contexts, infrastructure failures, stale runs, explicit-source runs, superseded-attempt job URLs, execution-level platform blocks, rerun identity rejections, and runs that merge conflicts suppressed. Also use when a concluded job still refuses its log because the run is unfinished, when a red run is still in progress and every failing job must be read before a fix is dispatched, when a red run predates repairs already on main, when an open PR already owns the failing node and its diff must be checked against every failing condition, when a task's stated defect may already be reverted so the patch has no base, or when a gated release or promotion run fails repeatedly and each failure must be classified by mode with one repair pull request per defect class."
category: ci-cd
date: 2027-01-01
version: "2.12.0"
license: BSD-3-Clause
user-invocable: false
verification: verified-local
tags: [ci-failure, triage, test-budget, manifest-input, changed-test-duration, integration-marker, log-analysis, core-dump, forensics, gdb, podman, mojo, libkgen, github-actions, rate-limit, subprocess, signal, cpu-survey, workflow-dispatch, merge-conflict, log-gating, run-status, fix-ancestry, open-pr-audit, premise-staleness, gated-delivery-loop, per-job-log-api, escape-sequences, full-failure-set, tested-source, superseded-attempt, execution-block, billing-block]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/ci-failure-triage-and-diagnosis.history"
history-cleanup-date: "2026-09-20"
---

# CI Failure Triage and Diagnosis

## Overview

Use evidence from the failing run to separate a PR regression, broken main, transient failure,
missing required context, environment-specific crash, and hung subprocess. The workflow is
`verified-local`; individual CI-confirmed cases and the unverified downstream hardening proposal
are indexed in [the notes](ci-failure-triage-and-diagnosis.notes.md).

## When to Use

- A CI run failed, a report links a run but claims detailed logs are unavailable, or a proposed
  fix was formed without reading `--log-failed`.
- A job reports a terminal failure but its log returns "run is still in progress", or an open PR
  already fixes the failing node and you must decide whether that fix is complete.
- A PR run is red while other jobs of the same run are still running, and a fix instruction is
  about to be sent: more failing jobs can still arrive, and one job's log shows only its own failure.
- A task states a defect to repair, but the code the defect describes may already be reverted or
  retired on the default branch, so the patch has no base to land on.
- A gated release or promotion run (a required-checks gate on a promotion pull request or a
  release job) fails repeatedly on the same source: the failures fall into distinct modes, each
  with a different fix class, and the fix must land on the default branch before the gate can pass.
- Several unrelated PRs fail in the same job/file, or main may already be broken.
- A PR is `BLOCKED` with no failed check because a required context never posted.
- A push to a PR branch produced no `pull_request` runs at that head at all: the rollup and the
  per-head `actions/runs` list are empty rather than red.
- A containerized JIT crash leaves no core, or a crash appears only on GitHub-hosted CPUs.
- A root-cause claim quotes log lines that were not verified against the bare job log, or a
  quoted failure line cannot be found again in the log that it was attributed to.
- A parallel runner hangs, ignores shutdown, or corrupts the caller's terminal.
- Diagnostic API loops approach rate limits, debug instrumentation should be opt-in, or a stale
  lockfile failure needs a current-SHA rerun.
- A red job URL belongs to an earlier attempt, or a run tests an explicit source commit that
  differs from its `headSha`.
- Runs complete within seconds, jobs fail instantly, log retrieval returns a storage-backend
  not-found error, and the repository shows no recent successful runs: an execution-level
  platform block, not a source defect.
- A refactor or import-only test change makes a changed-test duration gate count every test in the touched
  modules; the loaded manifest may cover only one shard, and only the reported violations look actionable.

Do not use a stale issue narrative as the source of truth. Reconcile the run's workflow snapshot,
action versions, current main, and repository dependency declarations before proposing a fix.

## Verified Workflow

### Quick Reference

```bash
# Read the real failure before hypothesizing.
gh run view <RUN_ID> --repo <org>/<repo>
gh run view --job=<JOB_ID> --repo <org>/<repo> --log-failed

# `--log-failed` stays gated by the run: wait for "completed" before relying on it.
gh run view <RUN_ID> --repo <org>/<repo> --json status,conclusion \
  --jq '"\(.status) \(.conclusion)"'

# List every failing job of the run, then read each one. Re-list when the run completes.
gh run view <RUN_ID> --repo <org>/<repo> --json jobs \
  --jq '.jobs[] | select(.conclusion=="failure") | "\(.databaseId)|\(.name)"'

# The per-job REST log of a concluded job can be readable while the run is unfinished.
# A new `gh` refuses output with terminal escape sequences unless this flag is set.
gh api --allow-escape-sequences repos/<org>/<repo>/actions/jobs/<JOB_ID>/logs \
  | sed -E 's/\x1b\[[0-9;]*[A-Za-z]//g' | grep -E 'FAILED|^E  |[0-9]+ failed'

# Verify quoted text against the bare job log before attributing it.
gh api repos/<org>/<repo>/actions/jobs/<JOB_ID>/logs > job.log
grep -c '<token>' job.log  # the count must be above 0 before attribution

# Check current main and whether the fix already landed.
git log -S '<fix string>' --oneline -- .github/workflows/<workflow>
gh run list --repo <org>/<repo> --workflow=<workflow> --branch main --limit 5 \
  --json conclusion,status,name,createdAt

# Distinguish transient from reproducible failure.
gh run rerun <RUN_ID> --failed --repo <org>/<repo>
gh run watch <RUN_ID> --repo <org>/<repo>

# Recover when the rerun rejects attempt-bound producer outputs.
gh run rerun <RUN_ID> --repo <org>/<repo>

# Budget batch diagnostics.
gh api rate_limit --jq '.resources.core | "used:\(.used)/\(.limit) resets:\(.reset|todate)"'
```

### 0. Rule out an execution-level platform block

A run can complete in seconds with jobs failing instantly and log retrieval returning a
storage-backend not-found error: a job that never ran produces no log, and a minutes-old run
cannot have purged one. With no recent successful runs repo-wide, classify the red as an
execution-level block (a billing, spending-limit, or quota state), not a source defect. Confirm
the scope with `gh run list --repo <org>/<repo> --limit 30`; any success elsewhere refutes the
block. Do not read logs for a fix or rerun while it is active; each rerun dies the same way.
Record the block and its evidence window, wait for the owner-side lift, then rerun. It differs
from the in-progress log gate (the run is already completed) and exit 127 (which has a log).

### 1. Establish the failing evidence

0. Confirm that the failure a task names still exists on the base you will patch. A task premise
   goes stale when another lane reverts, retires, or replaces the code the premise describes.
   The symptom then disappears without your change, or it becomes a different failure in the
   same job. Check the subject symbol on the current default branch before you diagnose it:

   ```bash
   git fetch origin <default-branch>
   git show origin/<default-branch>:<path> | grep -c '<subject-symbol>'  # 0 means retired
   ```

   When the count is zero, the defect is gone rather than unfixed. Do not rebase the patch onto
   the default branch. A rebase resolves each conflict toward the default branch, which leaves
   nothing to land, and a merge re-applies an approach that another lane already rejected.
   Report the patch as superseded, cite the reverting commit, and re-derive the actual current
   red from the newest default-branch run. A task premise, not only an issue narrative, is a
   hypothesis.
1. List the run, identify the failing job and step, then fetch that job's `--log-failed` output.
   Job logs are gated by the run, not by the job. A job that already reports a terminal
   conclusion still returns `run <ID> is still in progress; logs will be available when it
   is complete` while any other job in the same run is unfinished. The gate applies to the
   `gh run view` log path. The per-job REST endpoint (`gh api .../actions/jobs/<JOB_ID>/logs`)
   returned the full log of a concluded job while its run was still in progress, so try it
   before you wait. Treat that as an observed behavior, not a guarantee: if it also reports the
   run as unfinished, wait for the whole run. A new `gh` refuses a response that contains
   terminal escape sequences; pass `--allow-escape-sequences` and strip the sequences before
   you search. Do not diagnose from the conclusion name or the annotated step list alone.
2. Read the error literally. Exit 127 or `command not found` means the recipe may never have run;
   first identify the missing interpreter, tool, or shell function.
3. Record action versions from the run log. A different version on current main proves the run's
   workflow snapshot is stale.
4. Search current history for the suspected fix and inspect the latest main runs. If recent main
   runs are green, document the already-landed fix instead of inventing another.
   A red run may also predate repairs that already sit on main. Test ancestry before you
   attribute a failure to the source: `git merge-base --is-ancestor <fix> <tested-sha>`.
   A fix that is an ancestor of the tested commit cannot explain a new failure; a fix that is
   not an ancestor means the run tested an older tree and a retest on current main comes first.
   Read the tested commit from the job log, not the run `headSha`: a dispatch can test an explicit
   source input while `headSha` names the workflow revision. Resolve that commit to its pull
   request before ancestry checks. A job URL is bound to its run and attempt; after the pull
   request head moves and the newest run passes, the old URL stays red as history and is not
   current failure evidence.
   When an open PR already owns the failing node, read its diff and decide whether that diff
   closes every condition in the failing assertion. An open fix is a claim, not evidence.
   Two open PRs that each handle one trigger of a two-trigger failure do not close the case
   individually, so merge both or amend one. Reproduce each trigger locally before you
   recommend a merge. Do not open a competing PR for a node that another owner has bound.
5. Confirm every proposed verification command exists in the dependency manifest or is installed
   by the same workflow step. Do not cite an unavailable `pixi run <tool>` command.
6. Verify quoted log text against the bare job log before it grounds a root cause. Filtered or
   decorated views, such as pipelines over `gh run view --log`, composed greps, and truncated
   previews, can surface text that is not job-log content. A match in such a view is not
   evidence of log content. Fetch the bare log through the authenticated API into a file, count
   occurrences of the quoted token, and quote only text that appears there, with line context:

   ```bash
   gh api repos/<org>/<repo>/actions/jobs/<JOB_ID>/logs > job.log
   grep -c '<token>' job.log
   ```

   The failure signature is a hypothesis that dissolves at bare-log inspection: the token has
   zero occurrences. Discard the ghost, read the true failed assertion from the bare log, and
   correct every report or dispatch that consumed the quoted text.

7. Read the whole failing set before you dispatch a fix. A matrix run reports failures job by
   job, and each failing job shows only its own failure. List all failing jobs, read every one,
   and send the fixer the complete list. A fix instruction built from one job's log named one
   failing test of five and needed a second instruction when the others were read. Jobs that
   finish later add failures, so re-list when the run completes. When each failing job shows one
   failure of the same error type, and the failing tests are all new in the PR, suspect one
   shared helper or fixture in the new tests before you suspect the changed code. Check that
   existing tests passed in every failing job.

The log retrieval and current-main checks were exercised locally. Any implementation inferred
from them remains unverified until its own tests or CI run succeed.

### 1a. Read every changed-test budget manifest

1. Recognize the setup: a mechanical import/module move can make a changed-test duration gate
   count every test in the touched modules as changed, not only the edited definition. If the
   gate builds repeated `--manifest` arguments with a default `store` action, it silently keeps
   only the last manifest. Treat the loaded count as the proxy for the full set only after
   checking the full manifest inventory and the wrapper argument contract (see
   `argparse-repeated-multivalue-flag-overwrites`).
2. Download and parse every execution manifest for the head, not just the summary report.
   Enumerate changed definitions from the base, then list every observed node above the budget
   threshold that is not already marked valid. Include parametrized cases and prefer a small
   safety margin over the hard threshold so run-to-run variation does not flip the outcome.
3. Repair every listed test with one valid `integration(reason=...)` marker. The reason must
   name the real process/filesystem boundary the test crosses. Do not lower the threshold,
   change the test body, split the case, or suppress the budget job. One marker on a
   parametrized test covers all of its cases.
4. Verify the targeted files pass, keep the delta small and signed, and require fresh delta
   review before arming or re-enabling auto-merge. Re-arm only with an exact head lease; do not
   disable, replace, or overwrite another actor's queue entry or auto-merge request.

### 2. Classify ownership and recurrence

Check main before changing downstream branches. When unrelated PRs fail at the same job/file/line,
confirm the file is on main and absent from each PR diff; fix main once. An active downstream task
may rebase only when that main fix is required to complete the task. A completed, non-conflicting PR
stays unchanged for CI/CD integration. Do not scatter suppressions across the affected PRs. After a
permitted force update, re-arm its auto-merge request because the force update clears it.

Before a retry, compare the run's source SHA with the source that needs validation.
A rerun retains its original source. It does not test a later repair commit.
For a red run on the intended source, rerun only failed jobs. A pass is evidence of a transient failure; a repeated,
same-signature failure is reproducible. Empty commits are unreliable with concurrency
deduplication; use `gh run rerun --failed`.

A failed-job rerun reuses the outputs of jobs that succeeded in the earlier attempt. When a
producer job stamps its output with run-attempt identity, such as `run_id` plus `run_attempt`,
and a consumer job validates that identity before it starts its work, the rerun fails
deterministically: the producer output still names the old attempt while the consumer runs under
the new one. The signature is a previously green job that aborts seconds into the rerun with a
configuration or identity error that the original attempt did not show. Further `--failed`
reruns keep failing by construction. Use a full rerun (`gh run rerun <RUN_ID>`) so the producer
regenerates its output for the current attempt and the consumer identity check aligns again.

For `BLOCKED` with no failure, compare required and posted contexts at the exact PR head.
Inspect both legacy branch protection and the rulesets that apply to the target branch:

```bash
gh api repos/<org>/<repo>/branches/main/protection/required_status_checks \
  --jq '.contexts[]'
gh api repos/<org>/<repo>/rules/branches/main \
  --jq '.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context'
gh pr view <PR> --repo <org>/<repo> --json statusCheckRollup \
  --jq '.statusCheckRollup[] | (.name // .context)'
```

A legacy protection response of `Branch not protected` does not prove that no ruleset applies.
An authorization error or unavailable response is not an empty required-check list.
Check the expected integration identity as well as the context name when the rule binds both.

Distinguish an absent workflow run from a failed, cancelled, queued, or skipped job in an existing run.
An aggregate cannot report when its parent workflow never starts.
Inspect the workflow at the event revision, its event and path filters, and the PR event history.
Consider event-time merge conflicts, workflow admission, and credential-trigger restrictions as hypotheses, not established causes.
Current mergeability does not prove that the PR had no conflict when the event occurred.
Successful push or `pull_request_target` runs do not prove that a `pull_request` workflow started.
If the evidence cannot identify the cause, report that limit instead of declaring a lost event.

A confirmation bundle can convert the merge-conflict hypothesis into an established cause: the
per-head `gh api repos/<org>/<repo>/actions/runs?head_sha=<SHA>` list is empty while other heads
carry runs; `gh pr view <PR> --json mergeable,mergeStateStatus` reports the conflict state at
the same head; `git merge-tree --write-tree <base> <head>` reproduces the conflict and names the
files; and a conflict-resolving push that preserves the PR delta is immediately followed by the
complete run wave for the new head. GitHub does not start `pull_request` workflows while a pull
request has merge conflicts, so no run exists to rerun or dispatch for the old head. For this
confirmed case the supported, authorized trigger is the conflict-resolving push itself: resolve
the isolated files, repush on the updated base, and then verify with `gh pr checks <PR>` that the
new head carries the full wave. Carry prior review evidence forward by tree identity: an
unchanged tree keeps its verdicts, and a tree changed by conflict resolution gets fresh review of
that delta.

Select a supported, authorized trigger for an absent run and verify the resulting source identity.
Do not rerun an older head as evidence for a newer head. Do not manufacture a passing status.
Do not change to privileged PR execution merely to force a trigger.
For a confirmed path-filter problem, preserve the required context while limiting the applicable work.
Do not assume that an administrator merge option overrides a ruleset. Verify actor authority and report a rejected attempt accurately.

### 3. Classify OOM and JIT crashes

Exit code 137 is not decisive: both OOM and an in-process signal handler can produce it. Prefer
log signatures:

| Signal | Disposition |
| --- | --- |
| `Killed`, OOM-killer, address-space or `mmap` failure without libKGEN | Treat as OOM |
| `libKGENCompilerRTShared.so+0x...` without OOM evidence | Treat as a separate JIT crash |
| Mixed or unknown signature | Escalate; neither auto-revert nor auto-ship |

If a container crash leaves an empty core directory, set `/proc/sys/kernel/core_pattern` to a path
visible in the crashing process's mount namespace, such as the container-side bind mount:

```bash
echo '/workspace/crash-bundle/cores/core.%p.%e.%t' \
  | sudo tee /proc/sys/kernel/core_pattern
```

When a user-space libKGEN handler consumes SIGILL/SIGABRT before the kernel dumps, run the inferior
through `pixi run -- gdb`, register `gdb.events.stop`, and accept only `gdb.SignalEvent`. Handle
SIGILL, SIGABRT, SIGSEGV, SIGBUS, and SIGFPE; write `128 + signal` to a temporary exit file because
`--return-child-result` is unreliable in batch mode. Symbolicate inside the container where both
the binary and bind-mounted core paths resolve.

For a GitHub-hosted-only SIGILL, compare repeated runs across CPU families and record model name,
CPUID flags, image digest, iteration count, and exit-code histogram. Do not conclude that missing
AVX-512 flags alone are causal: virtualization may mask CPUID while code generation uses another
CPU identity signal.

### 4. Make expensive diagnostics opt-in

Gate gdb/core capture behind a boolean `workflow_dispatch` input with `default: false`. Set the
derived switch at job-level so every relevant step sees it, and guard against inputs on other
events:

```yaml
env:
  MOJO_TEST_UNDER_GDB: >-
    ${{ (github.event_name == 'workflow_dispatch' && inputs.enable_gdb_cores) && '1' || '0' }}
```

Trigger it explicitly with:

```bash
gh workflow run <workflow>.yml -f enable_gdb_cores=true --ref <branch>
```

### 5. Keep subprocess orchestration interruptible

Replace indefinite completion waits with `wait(pending, timeout=2.0,
return_when=FIRST_COMPLETED)`, checking the shutdown event after every timeout. A completed future
may use `future.result(timeout=0)`. Poll `proc.communicate(timeout=2.0)` and subtract from the total
timeout; on shutdown, kill the process group and raise the shutdown exception.

Use `stdin=subprocess.DEVNULL` for noninteractive children. Restore the terminal only when stdin is
a TTY. Never register SIGTSTP as an ordinary graceful-shutdown signal, and never call
`threading.Event.wait()` without a timeout in the coordinator.

### 6. Preserve API and rerun budgets

Prefer one `gh pr list --json ...` over a per-PR `gh pr view` loop. Stop bulk log retrieval below
500 remaining core calls and stop nonessential API use below 100. For a stale lockfile, regenerate
with the repository package manager, commit the lockfile, push, then rerun the failed run tied to
the current head SHA.

### 7. Deliver a gated release or promotion across reruns

A repeated red gate is a defect signal, not a retry trigger. A rerun executes the same source
and the same invocation, so it cannot clear the defect that lives in the source. Do not count on
rerun attempts to make the gate pass; the gate passes only when the defects land on the default
branch.

1. Classify each observed failure into a mode before any further action: an artifact or identity
   race, a timing budget, runner capacity or disk, a wrapper or job deadline, or a flaky test.
   Each mode has a distinct fix class. Do not fix by guessing the mode; read the failure.
2. Repair each mode with exactly one pull request against the default branch. One pull request per
   defect class. A flaky-test or budget failure is a test-only change — a wait, a deadline, or a
   tolerance — and it never weakens a required check, a floor, or a hard invariant. Never lower a
   gate, raise a threshold, or skip a check to make a red gate go green.
3. Do not rerun-chase. A repeated same-signature failure after a rerun means the defect is still
   in the source, not that the run needs another attempt. A pass after a fix is evidence about the
   fixed source only; it is evidence that the old invocation was bad, never that the old source
   was good. Never merge past a red gate.
4. After each repair lands on the default branch, re-promote or re-cut from the new tip — a new
   promotion pull request, or an authorized re-run of the promotion whose head is the fixed commit.
   A re-cut or re-promotion on the fixed tip is the supported trigger; a rerun of the original
   failing invocation is not.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Hypothesis before log retrieval | Diagnosed workflow internals from an issue narrative | The failing recipe never ran; `--log-failed` showed exit 127 | Fetch the failing job log first |
| Legacy protection only | Treated an absent legacy protection rule as no required checks | A ruleset still required the missing aggregate | Inspect both rule sources before selecting recovery |
| Host-path core capture | Put the runner CWD in `core_pattern` | The path did not exist in the crashing container namespace | Use the container-visible bind path |
| Bare gdb and `hook-stop` | Ran host gdb and dumped on every stop | Environment paths were absent and exit-stop is not a live signal stop | Use `pixi run -- gdb` plus `SignalEvent` |
| Exit 137 as OOM proof | Classified every 137 as OOM | A JIT signal handler produced the same code | Combine exit code with log signatures |
| Per-PR suppression | Patched identical failures on each branch | The defective file came from main | Fix main once; rebase only an active task that needs the fix or a PR with a reported conflict |
| Blocking futures | Used `as_completed()` and unbounded waits | Shutdown could not be observed while nothing completed | Poll at two-second intervals |
| Always-on debug capture | Defaulted gdb collection to true | Every PR paid the diagnostic cost | Use an opt-in dispatch input |
| Failed-job rerun on an attempt-bound producer | Re-ran only the failed shard after a matrix flake | The producer output pinned the earlier attempt, so rerun consumers rejected the identity and exited at startup | Detect attempt-bound producer/consumer validation; switch to a full rerun |
| Re-trigger an absent run | Looked for a run to rerun or dispatch for a head whose PR had merge conflicts | GitHub never created runs for that head, so there was nothing to rerun and a dispatch would test the wrong source | Establish the conflict with the empty per-head run list, `mergeStateStatus`, and `git merge-tree`; resolve, repush, and verify the new head's wave |
| Decorated-view match as evidence | Cited a failure line from a filtered or decorated log view as the root cause in a report and a fix dispatch | The bare job log contained zero occurrences of the quoted text; the ghost hypothesis and the dispatch built on it were wrong | Verify quoted lines in the bare authenticated log before attribution; record the view type with each quote |
| Concluded job treated as readable log | Retried a single job's log while other jobs in the same run still ran | Every attempt returned "run is still in progress"; the conclusion belonged to the job, not the run | Gate on the run status, not the job conclusion, before log retrieval |
| Fix dispatched from the first failing job | Read one failing job and told the fixer to repair that one test while the run was still finishing | Four more tests failed with the same error in other jobs, so the first instruction was incomplete and needed a second one | List all failing jobs, read each, and re-list at run completion before the dispatch |
| Open PR treated as the finish line | Recommended merging the open fix for a two-trigger failure without reading its diff | The open diff covered one trigger only and would have left the node red | Read the open diff against every condition in the assertion; merge both or amend one |
| Rerun-chasing a red gate | Re-ran the promotion with failed-job reruns across many attempts while the promotion pull request was still open | Every attempt re-executed the same defective source; the gate failed identically and the promotion never landed | Classify each failure by mode, repair each mode with one pull request to the default branch, and re-promote from the fixed tip; never merge past a red gate |
| Stale task premise repaired | Rebased a green-at-the-time patch onto the current default branch for a defect the task named | Another lane had already reverted the helper the patch extended, so the rebase resolved everything toward the default branch and left nothing to land, and the stated failure no longer reproduced | Confirm the subject symbol still exists on the default branch before diagnosing; a zero count means the defect was retired, so report the patch as superseded and re-derive the current red |
| Repair only reported budget violations | Marked the flagged test(s) from one report and assumed the full budget was green | The loaded report covered only one manifest/shard; other shards carried additional changed tests above the threshold | Enumerate all manifests and changed definitions and mark every test above the safety margin |

## Results & Parameters

| Parameter | Recommended value or rule |
| --- | --- |
| Failing evidence | `gh run view --job=<JOB_ID> --log-failed` before diagnosis |
| Premise check | `git show origin/<default-branch>:<path> \| grep -c '<subject-symbol>'`; `0` means the defect was retired, so the patch has no base |
| Gated delivery loop | Classify each red-gate failure by mode (identity race, timing budget, disk, deadline, flaky test), repair each mode in exactly one pull request to the default branch, and re-promote or re-cut from the fixed tip; never merge past a red gate |
| Failing set | List every `conclusion=="failure"` job from `gh run view --json jobs`; read each; re-list when the run completes |
| In-progress job log | Try `gh api --allow-escape-sequences .../actions/jobs/<JOB_ID>/logs` and strip escapes with `sed`; if it reports the run as unfinished, wait |
| Quote verification | Bare-log fetch plus an occurrence count above 0 for each quoted token |
| Log availability | Run status `completed`; a concluded job alone does not unlock its log |
| Fix ancestry | `git merge-base --is-ancestor <fix> <tested-sha>` before attributing a failure |
| Tested source | Read the tested commit from the job log, not `headSha`; check its pull request and run attempt before attribution |
| Execution block | Seconds-long runs, instant job failures, not-found logs, zero repo-wide recent successes: platform block, not a defect; no log triage or reruns until the owner-side lift |
| Recurrence | One failed-job rerun; repeated same signature is reproducible |
| Attempt-bound producer rerun | Full `gh run rerun <RUN_ID>`; repeated `--failed` reruns stay misaligned |
| Conflict-suppressed runs | Resolve conflicts, repush on the updated base, verify the new head's full wave; carry reviews by tree identity |
| Shutdown poll interval | `2.0` seconds |
| gdb signals | SIGILL, SIGABRT, SIGSEGV, SIGBUS, SIGFPE |
| Debug input | Boolean, `default: false`, dispatch-only |
| API reserve | Stop bulk logs below 500; nonessential calls below 100 |
| Changed-test budget | Enumerate all manifests and all changed definitions over the hard threshold plus a small safety margin; mark valid `integration(reason=...)`; fresh delta review before auto-merge |
| CPU survey | Same image/reproducer, repeated runs, model/flags/exit histogram |

## Companions

- [Case evidence and detailed verification](ci-failure-triage-and-diagnosis.notes.md)
- [Version history and superseded content](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/ci-failure-triage-and-diagnosis.history)

# CI Failure Triage and Diagnosis — Notes

Supporting case evidence for the canonical
[`ci-failure-triage-and-diagnosis`](ci-failure-triage-and-diagnosis.md) skill. The exact
30,593-byte v1.1.0 main is archived once in
[`ci-failure-triage-and-diagnosis.history`](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/ci-failure-triage-and-diagnosis.history), with
SHA-256 `dbfeed396bb4cb23d547fc0d9077a6e5756b9f71b820cda2b4e2ee6acd83e592`.

## Case Index

| Case | Source | Verification status | Reusable result |
| --- | --- | --- | --- |
| Read the actual failing log before planning | [ProjectOdyssey issue #252](https://github.com/HomericIntelligence/ProjectOdyssey/issues/252) | verified-local | `--log-failed` exposed exit 127 before the recipe body |
| Confirm an already-landed workflow fix | [ProjectOdyssey PR #254](https://github.com/HomericIntelligence/ProjectOdyssey/pull/254) | verified-local against later main runs | Search the fix string and inspect current-main runs before replanning |
| Container/JIT core capture and symbolication | [ProjectOdyssey PR #5380](https://github.com/HomericIntelligence/ProjectOdyssey/pull/5380) | verified-ci | Use a container-visible core path and symbolicate beside the binary |
| Separate OOM from the libKGEN crash | [modular issue #6413](https://github.com/modular/modular/issues/6413) and [ProjectOdyssey PR #5381](https://github.com/HomericIntelligence/ProjectOdyssey/pull/5381) | verified-ci | Log signature outranks exit code 137 |
| Opt-in gdb capture and required-context triage | [ProjectOdyssey PR #5411](https://github.com/HomericIntelligence/ProjectOdyssey/pull/5411) | verified-ci | Dispatch-only diagnostics avoid taxing every PR while keeping the gate visible |
| Interruptible E2E subprocess runner | [ProjectScylla PR #1515](https://github.com/HomericIntelligence/ProjectScylla/pull/1515) | verified-ci | Poll futures/processes every two seconds and isolate stdin/process groups |
| Cross-CPU survey | [Immutable v1.1.0 source](https://github.com/HomericIntelligence/Mnemosyne/blob/10e28497993009cc221cb991e1ee183e6117eda8/skills/ci-failure-triage-and-diagnosis.md) | verified-local survey; causal interpretation not proved | Hold image/reproducer constant and record CPU model, flags, iterations, and exits |
| Proposed pixi/yamllint hardening | [ProjectOdyssey issue #252](https://github.com/HomericIntelligence/ProjectOdyssey/issues/252) | unverified proposal | Do not upgrade a planning suggestion to verified behavior |
| Failed-job rerun rejected by attempt-bound producer output | CI drive-green session, 2026-10 (public project; identifiers withheld) | verified-ci | A startup identity error after a `--failed` rerun means the producer output pins the old attempt; only a full rerun realigns it |
| Confirmed merge-conflict suppression of PR runs | CI drive-green session, 2026-10 (public project; identifiers withheld) | verified-ci | Empty per-head run list plus the conflict state at the same head plus `git merge-tree` isolation plus an immediate post-resolution wave establishes the cause; the conflict-resolving push is the supported trigger |
| Run-gated job logs | Promotion-lane validation, 2026-11 (public project; identifiers withheld) | verified-local | A concluded failing job still refuses its log until every sibling job finishes; gate on run status |
| Stale tested source and incomplete open-PR fix | Promotion-lane validation, 2026-11 (public project; identifiers withheld) | verified-local plus a merged correction | Test fix ancestry before attribution, and read an open diff against every failing condition instead of trusting the open state |
| Tested-source input and superseded attempt | CI triage sessions, 2026-11 to 2026-12 (public project; identifiers withheld) | verified-local and verified-ci | Read the tested commit from the job log, resolve it to its pull request, and treat an old-attempt job URL as history when the newest run on the fixed head passed |
| Gated promotion across reruns | Promotion-tier validation, 2026-12 (public project; identifiers withheld) | verified-local; the gate was still pending at capture time | A repeated red required-checks gate is a defect signal, not a retry trigger: classify the failure mode, repair each mode with exactly one pull request to the default branch, and never merge past a red gate |
| Changed-test budget from one manifest | Test-budget triage, 2026-12 (public project; identifiers withheld) | verified-local | Read every shard manifest and all changed definitions; mark every over-budget slow test, one signed delta, and fresh delta review before auto-merge |
| Execution-level platform block | CI delivery session, 2026-12 (public project; identifiers withheld) | verified-local | A run that completes in seconds with storage-not-found logs and zero repo-wide recent successes is an execution-level block, not a source defect; record it, wait for the owner-side lift, then rerun |

## Detailed Case Notes

### ProjectOdyssey issue #252

The issue described configuration validation as failing in CI while passing locally and suggested
that detailed output was unavailable. Direct job-log retrieval showed `just: command not found`, so
the recipe never ran. The workflow version in the old run and a `git log -S "Install just"` search
then identified PR #254; subsequent main runs were green. The general lesson is evidence ordering,
not the project-specific command name.

### Containerized libKGEN failures

The investigation separated three boundaries that can otherwise be conflated:

- the host controls `core_pattern`, but its path is resolved in the crashing process namespace;
- an in-process signal handler can suppress kernel dumping, requiring ptrace interception;
- the executable and core must be symbolicated in a namespace where both paths exist.

The CI cases validated SIGILL handling, an exit-code side channel from gdb event callbacks, and
container-side symbolication. Exact scripts and workflow fragments remain available in the archived
v1.1.0 snapshot.

### CPU survey boundary

Six surveyed non-AVX-512 Intel hosts ran clean while the hosted environment remained flaky. That
observation rejected the simple “no AVX-512 always crashes” hypothesis; it did not prove the
virtualization/CPU-name mechanism. Treat the latter as a focused hypothesis requiring additional
compiler/runtime evidence.

### Attempt-bound producer output rejects failed-job reruns

A workflow that shards tests behind one gate job re-ran only the failed shard after a single
timing-sensitive test read an empty status payload from a worker process (verified flake; test
file untouched by the change under review). The rerun failed in under a minute: a policy job's
scope record embedded `run_id` and `run_attempt` from attempt 1, and the re-run shard validated
that record against its own attempt 2 environment before it ran any test. The aggregate gate job
then reported the required test job as failed. A full rerun regenerated the scope record for the
new attempt, every shard passed, the gate check succeeded, and the pull request merged on the
green result.

Name this branch early: an identity or configuration error at job startup that the original
attempt did not show is not a test regression. Repeating `--failed` reruns only bumps the
consumer attempt again, so the mismatch is permanent until a full rerun regenerates the producer
output. Verification: `verified-ci` (full rerun green; required gate success observed on the
same head).

### Confirmed merge-conflict suppression

A drive-green session pushed a rebased feature head and observed zero `pull_request` runs for
it: the per-head `actions/runs` listing was empty and the PR rollup showed no pending entries.
`gh pr view --json mergeable,mergeStateStatus` reported the conflict state at that head, and
`git merge-tree --write-tree <base> <head>` reproduced the conflict in one file. After a
base-updating push that preserved the PR delta, the full workflow wave started for the new head
within seconds, which converts the merge-conflict hypothesis into an established cause for this
evidence bundle. Review verdicts bound to the pre-rebase tree carried to the post-rebase head
because the tree hash was unchanged; the single conflict-resolved file received fresh review.

This case complements the unresolved missing-run case in the verification checklist: the
observation shape is identical (an empty per-head run list), but here the evidence bundle
confirms the cause and the recovery. Verification: `verified-ci` (run wave at the post-update
head succeeded on every applicable check; the pre-update head never carried any run).

## Verification Checklist

### Missing-run evidence boundary

A session observed an absent aggregate on a new PR head while documentation and provenance checks passed.
The previous head had a completed CI run. The current workflow declared a PR trigger without a path filter.
Legacy protection reported no protected branch, but the applicable ruleset required the aggregate.
An authorized administrator merge attempt was rejected for that missing check.
The available evidence did not establish why the new PR workflow had not started.

These observations support the missing-run and ruleset diagnostic branches.
They do not verify a recovery trigger or prove an event-delivery defect.
The source case identifiers and operational details are intentionally omitted.
The amendment has no claim of new end-to-end CI verification.

### Retained checks

- Preserve the run ID, job ID, failing step, exact signature, action versions, and head SHA.
- Mark reruns as transient or reproducible only after comparing the same signature.
- For cores, record host/container paths, signal, debugger version, inferior exit, and artifact.
- For CPU surveys, pin image digest and reproducer and report all iterations, including successes.
- Keep proposals labeled unverified until their own implementation and CI evidence exist.

## Amended 2026-10-30 — ghost-match evidence (v2.5.0)

A coordination-lane shard diagnosis quoted a compile error line that a filtered or
decorated log view appeared to show, and attributed it to a CI job. The bare job log,
fetched through the authenticated jobs API (about 60 KB), contained zero occurrences of
the quoted token. The job's only true failure was an unrelated assertion that mirrors an
import rule. The quoted hypothesis was withdrawn, and the report and the fix dispatch
were corrected to the verified failure.

Recovery used four steps: fetch the bare log into a file; count token occurrences
(zero); identify the true failed assertion in the bare log; correct the record. The
source case identifiers and operational details are intentionally omitted. The amendment
has no claim of new end-to-end CI verification.

### Run-gated job logs

A promotion-lane validation reported one failing shard. The job itself had already reached
`conclusion: failure`, so the log appeared ready. Eight `gh run view --job <ID> --log`
attempts over the next half hour each returned:

```
run <ID> is still in progress; logs will be available when it is complete
```

The gate is the run, not the job. A sharded run keeps the whole run `in_progress` while the
database shards and the final aggregate still execute, and every job log in that run stays
unreadable until the run terminal state settles. The annotated step list and the conclusion
name were readable throughout, which is what made the gate easy to miss: `steps[].conclusion`
is per job and says nothing about log availability.

Two consequences for triage order:

- Report the failing job identities immediately from the jobs API; that data is available.
- Defer any root-cause claim until the run is `completed`. Do not infer the failure from the
  annotation text, which truncates long assertion output.

Recovery is one wait on `gh run watch` or a status poll, then the same log command succeeds.

### Stale tested source and incomplete open-PR fix

A promotion lane reported eight failing shards. Two independent confusions made the work
larger than it was.

**Ancestry.** Several repairs for the same nodes were already present in the repository, but
`git merge-base --is-ancestor <fix> <tested-sha>` returned false for every one of them: the
run had tested an older head. A red run therefore does not prove that current main is red.
The cheap check is to bound each candidate fix to the tested commit. A fix that is an
ancestor cannot explain a new failure. A fix that is not an ancestor means the run is stale
and a retest on current main comes first.

**Open is not done.** One failing node was a rendering assertion with two independent
triggers: an unset terminal width, and colour causing the renderer to split the expected
token across separate escape sequences. Two open pull requests each addressed one trigger.
Read in isolation, each looked sufficient, and the issue text blamed only the width. Running
the assertion under each condition separately showed that either fix alone still fails:

| Condition | Untouched | Width fix only | ANSI-strip fix only |
| --- | --- | --- | --- |
| Colour forced, default width | fails | fails | passes |
| `COLUMNS=1`, no colour | fails | passes | fails |

Both landed, and the node went green. The reusable rule is to enumerate the conditions in the
failing assertion and check the open diff against each one. An open fix is a claim. The
evidence is a local run per condition.

The source case identifiers and operational details are intentionally omitted. The
ancestry and per-condition checks are verified-local; the merged pair was later confirmed by
a successful run of the full profile.

### Tested-source input and superseded attempt

Two CI triage cases added the same evidence-bound rule from different directions.

**Explicit source input.** A sharded workflow dispatch reported its run head as the default-branch
commit, while each job log named a different tested-source commit from a feature branch. The
failing shards changed between dispatches and all failed the same assertion. Checking each tested
commit against the repository's pull-request history showed that the commits belonged to two
already-merged pull requests, not to the default branch. Resolving the tested commit to its pull
request before ancestry checks prevented a false main-regression report. A run's `headSha` names
the workflow revision when the workflow checks out an explicit source input; read the tested
commit from the job log and use that commit for the ancestry test.

**Superseded attempt URL.** A promotion pull request failed on one shard because a test fixture
did not supply a new dashboard variable. The gate, the aggregate shard check, and a downstream
lint/type job failed because of that one shard. A fix added the missing selection, the pull
request head moved to the fixed commit, and a new run at that head passed every job, including
the shard and the gate. The original job URLs remain red because they belong to the earlier
attempt and head; GitHub does not rewrite a failed attempt. Bind a job URL to its run, head,
and attempt, and compare it with the pull request's current head and newest run before you call
it current failure evidence. A red attempt URL after a fixed-head pass is history, not a
defect.

Both cases are verified: the branch-run resolution used the CI logs and pull-request history;
the fixed-head promotion run passed all affected jobs and the promotion merged with that head.
Source names and identifiers are intentionally omitted.

### Changed-test budget from one manifest

A mechanical import/module move marked every test in the touched modules changed. A duration gate
reported violations inconsistently from run to run because the workflow repeated one default-action
`--manifest` option per shard and only the last manifest reached the parser. The safe repair is to
read every execution manifest, enumerate the changed definitions from the base, list every observed
node above the threshold or a small safety margin, and mark each with a valid integration reason.
The fix was kept as one small signed delta and reviewed against the new head before re-arming
auto-merge. A report showing only two violating tests can miss the other shards; a check for one
condition is not evidence for the whole budget. Source names and operational details are omitted;
the guidance is the useful result.

### Gated promotion across reruns

A required-checks gate on a promotion pull request failed repeatedly on the same source. The
failures split into distinct modes, each with a different fix class: an artifact or identity
drift between the gate and its steps, timing or deadline budgets that elapsed on slower shards,
runner disk exhaustion, and a handful of flaky assertions.

Three rules held the work down. First, classify before repair: each mode demanded a different
repair, and the classification settled which file to touch and whether the fix was test-only
(a wait, a deadline, or a tolerance) or code-side. Second, one pull request per defect class:
the budget fixes landed as test-only changes, the identity-race fix landed as a workflow-side
change, and no mode was fixed by rerunning the gate. Third, the gate was never merged past: the
armed promotion stayed pending and had not landed while the gate was red; at capture time the
gate was still in flight, so the green outcome is unverified.

Failed-job reruns of the original invocation re-executed the same defective source and reproduced
the same failures. A pass after a fix is evidence about the fixed source only. The supported
trigger after the repair lands is a re-cut or a fresh promotion at the fixed tip, never a rerun
of the original invocation. The gate was still in flight at capture time, so the landed-green
outcome is unverified; the classification and one-pull-request-per-class discipline are recorded
as the reusable result.

### In-progress run: per-job log and the full failing set

A pull request run turned red while most shards were still running. The first check found one
failing shard, and the log of that shard named one failing test. The `gh run view --log-failed`
path returned nothing usable while the run was unfinished, but the REST per-job log endpoint
returned the complete log of the concluded job. A new `gh` refused that response until
`--allow-escape-sequences` was set; the escape sequences were then stripped with `sed` before
the search.

The first fix instruction named the one failing test. Reading the other failing shards found
four more tests with the same error type, and all five were new in the pull request. Existing
tests passed in every failing shard. The shared cause was one helper in the new tests that built a
plan with more than one slot per node, while the tests unpacked exactly one launch. A second
instruction with the full list was needed, and the fix changed the helper input, not the changed
code.

The reusable rules are to list every failing job and re-list at run completion, to read each
one before a dispatch, and to try the per-job REST log before waiting for the run. The REST
behavior was observed once on one `gh` version, so it is recorded as observed, not guaranteed.
Source names and operational details are intentionally omitted. The checks are verified-local.

### Execution-level platform block

A delivery session met CI where every check failed in under ten seconds. Log retrieval for the
failing jobs returned a not-found response from the log storage backend instead of a log, and a
repo-wide run listing showed no successful runs in the recent window — across branches and pull
requests, not only the one under delivery. The recency is the discriminator: a run minutes old
cannot have lost its logs to retention, so a missing log means the job never ran. The platform
recorded the runs and refused to schedule the jobs — a billing, spending-limit, or quota state
on the owner account — and the red said nothing about the diff. The absent-run distinction
completes it: a run record exists here, so this is not the merge-conflict or event-delivery
shape where no run exists.

The response: stop log triage and rerun churn (each rerun dies identically while the block is
active), record the blocked state with its evidence window, and wait for the owner-side lift.
Delivery proceeded by owner decision with the block on record; CI re-verification was queued
for after the lift. Verification: verified-local — the signature, the repo-wide scope, and the
log-not-found retrieval were observed directly; the specific billing, quota, or policy cause is
a class attributed from the signature, not proved per case. Source names and identifiers are
intentionally omitted.

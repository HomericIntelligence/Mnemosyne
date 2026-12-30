# Notes: Verification Evidence Audit — Cited Run Freshness and Claim Scope

Privacy-safe supporting evidence for [verification-evidence-audit.md](verification-evidence-audit.md).
This file is not part of normal retrieval. Details are generalized.

## Source session

An independent plan review of a verification-first CI issue. The plan claimed that a
case-level test sharding mechanism already on the base commit kept every pull-request
profile shard step below a 300-second limit, and it cited one hosted main-branch run as
the proof. The review re-read the cited run, recomputed the claimed values from the jobs
API and run artifacts, and then checked the newest runs of the same workflow to test
whether the hosted evidence was stale.

## Measured evidence

- Cited run: push event on the default branch, head equal to the plan's start commit,
  conclusion success. All 32 pull-request profile shard steps succeeded. Step wall time
  from the jobs API: 52 to 187 seconds, with the maximum on shard 6. The plan's recorded
  maximum of 187 seconds reproduced exactly.
- Neighbor runs cited by the plan: maximum shard step 193 seconds on each. Both values
  reproduced exactly.
- Newer runs on the same branch (the freshness check): two completed runs newer than the
  cited run had maximum shard steps of 196 and 202 seconds. All shard steps stayed below
  300 seconds, so the premise held at review time. A newer run that breached the limit
  would have made the cited green run stale evidence.
- Artifacts of the cited run: 32 unexpired JUnit artifacts. 8970 testcase elements with
  unique node IDs and no ID in two shards. Maximum single-case time 15.963 seconds; zero
  cases at or above 300 seconds.
- Cross-check: the per-shard runner summary lines sum to the same 8970 executed cases.
  Each shard collected all 172 pull-request modules before its shard filter removed the
  other shares.
- The second profile step was skipped on that push run: its condition targets pull
  requests to the production branch or pushes to the production branch. The JUnit
  artifacts therefore contain only pull-request profile cases.

## Commands used

```bash
gh api repos/<owner>/<repo>/actions/runs/<run-id> \
  --jq '{event, head_branch, head_sha, conclusion, created_at}'
gh api --paginate 'repos/<owner>/<repo>/actions/runs/<run-id>/jobs?per_page=100' \
  --jq '.jobs[] | {id, name, conclusion, steps: [.steps[] | {name, started_at, completed_at, conclusion}]}'
gh api 'repos/<owner>/<repo>/actions/workflows/<workflow>.yml/runs?branch=<branch>&per_page=8' \
  --jq '.workflow_runs[] | {id, head_sha, conclusion, created_at}'
gh api 'repos/<owner>/<repo>/actions/runs/<run-id>/artifacts?per_page=100' \
  --jq '.artifacts[] | {id, name, size_in_bytes, expired}'
```

Artifact zips are downloaded with `gh api repos/<owner>/<repo>/actions/artifacts/<artifact-id>/zip`
and parsed with the standard library `zipfile` and `xml.etree.ElementTree` modules.

## Limits

- Read-only forge API and repository-file reads only. No repository code ran locally under
  the review, because the review contract's execution boundary was unavailable.
- The JUnit `time` attribute is one value per case. Modern pytest aggregates the setup,
  call, and teardown durations into that value; this session did not separate the three
  phases. With a maximum case time under 16 seconds against a 300-second limit, the
  separation could not change the verdict.
- The freshness check covers the runs visible at review time. A later run can still change
  the current result.
- This rule differs from the PR status-rollup supersession case in
  [ci-required-checks-gate-superseded-run-false-failure.md](ci-required-checks-gate-superseded-run-false-failure.md):
  it applies to a historical run cited as proof of a branch property, not to a duplicate
  check name in one head's rollup.

## Suite-scope and execution-face case (v1.3.0, 2026-12-30)

### Source session

A read-only review examined a pull request at an exact signed head. The pull request
reported local passing totals for several test selections and reported that lint and
type checks passed. The exact-head required-check run was green. Its fast smoke lane
selected only part of the test tree, excluded a changed suite, and hid the pytest count
in the successful hook output. No run artifact exposed the quoted totals. One quoted
documentation test file was unchanged and did not test the new behavior.

The change also required a real-environment acceptance check. The implementation ran
version probes on host executables before engine creation. Its measurement tests mocked
the probes, and its engine tests used a fixture executable that recorded arguments. No
command output from the target environment existed in the pull request, issue, check
log, or artifacts. The review therefore reported the local totals as author-reported or
unverified and the real-environment criterion as unmet.

### Decision value added over v1.2.0

Version 1.2.0 checks whether a cited hosted run is current and recomputes its claimed
values from primary records. This case adds two conditions:

- A green CI lane is evidence only for the selection that it executed. A quoted suite
  total needs a matching selection rule and a log, report, or artifact that exposes the
  result. A fast or smoke lane cannot corroborate an excluded suite or a hidden count.
- An acceptance criterion that names a real environment needs output from that
  environment. A host probe, mock, fixture, or argument-recording double cannot prove
  container, service, device, or network behavior.

### Disposition

Amend the canonical `verification-evidence-audit` entry. The new rules share its intent
to match claims to applicable evidence, but they add distinct decision branches for test
selection and the execution face. No separate skill is necessary.

### Limits

- The review used read-only source, diff, thread, check, and artifact inspection. It did
  not execute the test suites or the required environment.
- The quoted local totals remained unverified because no command output or artifact was
  available.
- This case does not claim that the target environment fails. It records that the
  required evidence of success was absent.

---
name: live-cli-sweep-invariants
description: "Keep a bounded live CLI acceptance sweep trustworthy: closed case inventory, one verdict per case on hang, mutating cases behind an explicit flag, negative controls that prove the assertions can fail, and post-run classification of red rows against defect bindings. Use when writing or reviewing a PASS/FAIL/SKIP sweep that runs real commands against a live deployment, when a review finds wrong verdicts, and when a finished run has to be read before its red rows are trusted. Use also when a live sequence fails one step because the service fails an async background job, and the failure must be classified, cleaned up, and filed with the bounded evidence instead of hidden."
category: testing
date: 2026-12-07
version: "1.2.0"
user-invocable: false
tags:
  - acceptance-testing
  - cli
  - shell
  - sweep
  - timeout
  - negative-control
  - mutation-gate
  - case-inventory
  - defect-binding
  - post-run
  - service-side-failure
---

# Live CLI Sweep Invariants

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. Keep the headings and table
columns below so that the entry stays compatible with corpus retrieval. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Make a per-case PASS/FAIL/SKIP sweep over live commands report the truth: every command exercised once, one verdict per case, no state change without a flag, and assertions that can fail. |
| **Outcome** | Operational. Four defects found and fixed in one 46-case sweep, all caught by these four invariants or the review they enable; the repaired sweep passed two independent review rounds and its CI. The post-run classification below then separated expected defect rows from unexpected ones on a finished full run; no unexpected row was found. A later live sequence classified one service-side stage-job failure, cleaned up the registration it registered, and filed the defect with bounded evidence. |

## When to Use

- You write a shell or Python sweep that runs one real command per case against a live deployment and prints `PASS`, `FAIL`, or `SKIP` per case.
- You review such a sweep and must decide whether its verdicts can be trusted.
- You read a finished sweep run and must decide which red and skip rows are expected and which are not.
- A live sequence fails one step because the service fails an async background job, and you must classify, clean up, and file the defect instead of hiding it.
- A sweep reports surprising passes: cases pass while the deployment is degraded, or a hang prints two verdict lines for one case.
- A sweep can change live state and you must decide which cases run by default.

## Verified Workflow

### Quick Reference

Keep these four invariants. Each one has a distinct failure mode; check all four on every change to the sweep. After the run, read it before you trust its rows: classify the FAIL and SKIP rows against the defect-binding table and the documented preconditions, as the Read a Finished Run subsection below shows.

| Invariant | Rule | Failure mode it prevents |
| --------- | ---- | ------------------------ |
| Closed inventory | The case listing and the executed case bodies are set-equal: every listed id has exactly one body, and no body is missing from the listing. An unknown selector is a usage error. | A case that never runs, or a selector that matches zero cases and exits zero — a false green. |
| One verdict per hang | The runner reports a timeout once. Every case body that does not use a shared expect helper starts with the already-reported guard before it reads the exit code. | Two FAIL lines and a doubled fail count for one case. |
| Mutation gate | Cases that can change live state run only behind an explicit flag, and the listing marks them. An invocation without the flag must be a provably bounded refusal. | A read-only run that cancels jobs, retries requests, or rotates credentials. |
| Negative control | At least one case uses input that must fail a text assertion. Run it after every assertion-helper change. | Vacuous assertions: a helper bug makes every check match, and the sweep reports passes that prove nothing. |

### Suggested Approach

1. Derive the case list from the command surface, not from memory. One leaf command or one bounded behaviour per case.
2. Keep one shared runner that records the exit code, captures output to a per-case file, and enforces a timeout. Keep shared verdict helpers that read that file.
3. Give every case body the same shape: run, then verdict. When a body needs custom logic instead of a shared helper, start its first condition with the already-reported guard for timeouts.
4. Split groups by the first component of the case id, and make selectors match that component or the full id. A selector that matches nothing must exit with the usage code, not zero.
5. Count the listing against the bodies in review. A one-line script that compares the two sets finds the drift that eyeballs miss.
6. Add the negative control last: run one case with input that cannot satisfy its expected text. If it reports PASS, an assertion helper is vacuous.
7. Treat expected refusals as passes, but bound them: a bounded HTTP status or a usage exit proves the command reached its boundary. It does not prove the deployment works — say so in the header.

When a sweep cannot run against the live deployment (review context, no credential), verify the invariants statically: compare the listing to the bodies, check each raw body for the timeout guard, and check each mutating invocation for its gate.

### Read a Finished Run

The invariants decide whether the sweep can be trusted before a run. A finished run still prints verdict lines, and a verdict is only a claim. Classify every red and skip row before you treat any of it as a failure to fix.

1. Read the defect-binding table and its optional-precondition list from the sweep source. This is a claim to check, not a fact to trust.
2. FAIL row with a defect binding: expected, when the recorded behavior matches the bound defect shape (timeout, refusal shape, or missing feature). Report the issue number that the bound case carries, note the exit code and first line, and keep the row visible. Do not report it as a new defect.
3. FAIL row without a defect binding: do not report it as a new defect first. Fingerprint the symptom from the row's detail (the mechanism string), then search the tracker. A known issue makes the row a reporting gap, not a new product defect: the sweep table omits the binding, so the next run should name the issue in the detail. A row with no tracker match is the only unexpected red row; report it with the exit code, first line, and timeout.
4. SKIP row: match the reason against the documented precondition list. An unexplained skip is unexpected — the row must name the precondition or the fact that it could not run.

A FAIL row whose mechanism is an async service job failure is not a tracker binding — it is the service-side branch below.

Do not read a bound row's issue state as evidence of the defect. A documentation issue can be closed while the bound defect is still present; judge the row from the observed behavior, not from the label. A closed issue is not a fixed defect.

Check the binding side too: a defect-bound case that fails without its issue number in the detail is a sweep-table defect to fix; it is not a new product defect to file.

### Classify a Service-Side Failure

One red row has a different origin: the harness did not fail, and the failure is in the service's async background job. The sweep steps pass — register, confirm the registration active, wait for the control job to run, poll the status — and one later step fails because a service stage job, worker, or probe failed with an internal error. The client never reported a harness refusal, the placement was proven, and the failure names a service job.

1. Classify before you fix. If the harness steps completed and the failure reports an async job's internal error, the finding is a service-side defect, not a harness defect, not a client defect, and not a placement defect. Say that in the report, not as a sweep defect.
2. Do not retry the step. A retry that passes hides the defect; a retry that fails wastes capacity and hides nothing. Keep the red row, stop, and report only what happened.
3. Clean up the shared state on the failure path. The harness deregisters or drains whatever it registered — a donation, an active registration, a fixture — and the cleanup row names the drain result, not just the exit. Nothing is left hold-alive by the harness.
4. Read the scheduler record before filing. Job start, end, elapsed, state, and reason: the elapsed time decides which phase of the service job failed. A job that dies in well under a minute, before the copy or download can plausibly finish, fails early — before the seal, not at it. Name the phase in the issue.
5. File the defect with bounded evidence: the request id, the job id and name, the scheduler record, the exact cause line, what was ruled out (placement, capacity, the harness's own logic), and what remains unknown (the exact statement that raised the error, and the service job log if it is not readable). Do not claim a root cause you could not verify. The issue carries the evidence so the service owner can investigate without re-running the live validation.
6. Report the validation honestly: the failed step is named, the steps after it are unvalidated, and the evidence path is named. Do not report a sequence as validated because the steps before the failure passed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | --------------- |
| 1 | Text assertions through a helper that read the pattern from the wrong positional argument. | Every `contains` call matched every file, so all text assertions passed vacuously; only exit-code checks had meaning. | Add the negative control: one case whose input must fail its expected text. If it passes, an assertion is vacuous. |
| 2 | Raw case bodies that read the exit code after a shared runner that already reported the timeout. | A hang produced two FAIL lines for one case and a doubled fail count. | The already-reported guard must be the first condition of every case body that does not use a shared verdict helper. |
| 3 | Mutating invocations left outside the mutation gate because the expected deployment state made them refusals. | A reviewer found five unguarded mutating invocations; the refusal depended on deployment state, not on the sweep. | Gate on the flag what the command can do, not on the state you expect. A provably bounded refusal shape can stay read-only. |
| 4 | A case group name that matched zero case ids, and a case body missing from the listing. | `--list` looked complete, one selector exited zero with an empty summary, and one case never ran. | Derive group names from case-id prefixes, and compare listing to bodies mechanically. |
| 5 | Reading a finished run by calling every red row unexpected. | A known defect surfaced as a new failure, the tracker was never consulted for the exact symptom, and the reporting gap between the defect table and the issue that tracks it was missed. | Classify every red row against the defect-binding table and the tracker before reporting any of it as new. |
| 6 | Retrying the failed step to make the red row pass. | A retry that passed would hide the service defect; a retry that failed would hide nothing and waste a donated run. | Stop, classify the service-side failure, clean up the shared state, and file the defect with the bounded evidence — never retry to hide it. |

## Results & Parameters

### Configuration

Run shape that carried these invariants:

```bash
sweep.sh --client=PATH --models=MODEL --timeout=N --long-timeout=N \
  --artifact-dir=DIR [--only=GROUP_OR_CASE] [--mutate]
```

- Long flags only; no environment configuration; the run prints a config marker block and writes it to the artifact directory.
- Exit codes: 0 when no case fails, 1 when a case fails, 2 on a usage error or unknown selector.
- Expected output per case: one line, `PASS` or `FAIL` with seconds and a detail, or `SKIP` with a reason. A detail must never carry credential material: key identifiers and bounded statuses only.

### Expected Output

- A hang prints exactly one `FAIL <case> ... [timeout]` line.
- The negative control reports `FAIL missing expected text '...'` while the helper bug exists.
- The summary line counts match the per-case lines exactly.
- A finished run classifies its FAIL rows against the defect-binding table and its SKIP rows against the documented precondition list; the unexpected set is reported with exit code, first line, and timeout.
- A service-side async job failure is classified as a service defect, the shared state is cleaned up, the defect is filed with bounded evidence, and the steps after the failure are reported as unvalidated.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An inference-service CLI (private deployment) | 46-case live acceptance sweep, two independent review rounds | The four defects above were found and fixed; see [notes](live-cli-sweep-invariants.notes.md). |
| A live validation sequence across a donate, pull, load, and smoke chain (private deployment) | One service-side stage-job failure in a real live run, one cleanup, one evidence issue filed | The classification, the donation cleanup, and the bounded-evidence issue carried the result; see [notes](live-cli-sweep-invariants.notes.md). |

## References

- [Enumerated Registry Assertion Drift](enumerated-registry-assertion-drift.md) — exact-list assertions over registries that parallel merges extend.
- [Negative Scan Coverage Attestation](negative-scan-coverage-attestation.md) — prove a negative result covered its inputs before recording it.

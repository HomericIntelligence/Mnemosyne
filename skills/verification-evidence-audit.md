---
name: verification-evidence-audit
license: BSD-3-Clause
description: "Verify completion, fix, passing-check, metric, CI, or benchmark claims with applicable evidence. Use when: (1) about to claim work is complete/fixed/passing/ready, (2) a measured value, CI result, benchmark, or training loss is posted, (3) a success claim cites a committed file or badge instead of a live gate, (4) a plan, review, or issue cites a hosted CI run as proof of a property at a commit or branch and a newer run may have superseded it, or (5) a quoted test suite or count is supported only by a green CI lane, or an acceptance criterion that names a real environment is supported only by host probes, mocks, or fixtures"
category: testing
date: 2026-12-30
version: "1.3.0"
user-invocable: false
tags: [verification, evidence, ci, claims, integrity]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/verification-evidence-audit.history"
history-cleanup-date: "2026-09-20"
---

# Verification: Evidence Audit for Claims

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Determine whether a completion or measurement claim is backed by runnable evidence |
| **Outcome** | Operational — migrated from the Athena `verification` skill into standard knowledge; includes review-time checks for a cited hosted CI run, the selected test scope, and the execution environment that the claim requires |

## When to Use

- Before any claim that work is complete, fixed, passing, or ready.
- Whenever a measured value, CI result, benchmark, training loss, or successful-run claim is posted.
- A plan, review, or issue cites a hosted CI run as proof of a property at a commit or
  branch, such as a green gate, a step or case time limit, or a case count.
- A review or completion report quotes test totals from local runs while CI runs a fast
  or smoke selection, excludes the quoted suite, or hides the test count.
- An acceptance criterion requires a real container, service, device, or network path,
  but the cited checks probe a host executable or use a mock, fixture, or synthetic
  launcher.
- For a completion claim, inspect relevant validation evidence. Reuse a prior run when
  its source inputs, command, configuration, and environment still apply; on an active
  branch, also confirm that no newer run of the same workflow supersedes it; otherwise run
  the affected checks or report the coverage gap. A badge or diff alone does not prove success.
- The audit does not automatically reproduce an expensive or side-effecting run; it queries current read-only evidence and may re-execute safe, bounded verification commands.

## Inputs

1. **The claim.** A sentence like "the build passed in 4m12s" or "epoch 1 loss = 0.4123". Quoted verbatim.
2. **The evidence pointer.** A path, URL, or CI run ID. If absent, search available records
   first. Ask for missing information only when it materially affects the claim.

## Verified Workflow

### Quick Reference

```bash
# Read the cited run and compute step seconds from the jobs API (read-only).
gh api repos/<owner>/<repo>/actions/runs/<run-id> \
  --jq '{event, head_branch, head_sha, conclusion, created_at}'
gh api --paginate 'repos/<owner>/<repo>/actions/runs/<run-id>/jobs?per_page=100' \
  --jq '.jobs[] | {name, conclusion, steps: [.steps[] | {name, started_at, completed_at, conclusion}]}'

# List the newest runs of the same workflow on the branch.
gh api 'repos/<owner>/<repo>/actions/workflows/<workflow>.yml/runs?branch=<branch>&per_page=8' \
  --jq '.workflow_runs[] | {id, head_sha, conclusion, created_at}'
```

### Detailed Steps

1. **Classify the claim type.**
   - **Completion/fix claim**: evidence is applicable output from relevant checks, with the tested revision and any reason for reuse stated.
   - **CI gate result** ("all checks pass"): evidence is the `gh pr checks` JSON, not a PR body line.
   - **Measured metric / benchmark**: evidence is a CI-produced artifact or an independently-reproduced log; a file committed into a PR does NOT count.
   - **Training/optimization result**: accepted evidence is a CI-produced artifact or a detached-execution run record bound to the reviewed revision.
   - **Operational status** ("the daemon is running"): `systemctl status` or `podman ps` output.
2. **Locate the evidence.** Use read-only file inspection for workspace evidence. Run read-only commands such as `gh pr checks`, `systemctl status`, or `podman ps` directly when the host grants Bash. Quote user-provided identifiers, reject values beginning with `-`, and prefer structured output. Delegate an independent or long-running check when the host grants subagents. If execution is unavailable, report the evidence gap and a suggested verification command; continue independent work. Never present an unexecuted command as evidence. Use existing task authorization for routine checks. Seek additional authority only when a proposed action exceeds that scope, such as a costly external run.
3. **Apply the evidence audit table.**

   | Claim type | Accepted evidence | Default verdict |
   | ------------ | ------------------- | ----------------- |
   | CI gate result | `gh pr checks <pr> --json name,state` showing the named gate in SUCCESS state | Run `gh pr checks`; report gate state verbatim |
   | Measured metric in PR body | (a) CI-produced artifact URL, OR (b) re-executed run output | NO-GO unless either is present |
   | Committed `epoch*.log` file in PR | n/a | **NEVER** independent evidence |
   | Training result on slow path | detached-execution run record | NO-GO unless a follow-up evidence-collection task has landed |

4. **Check cited hosted run freshness.** When the claim cites a hosted CI run for a
   commit or branch, bind the run to the claimed head, recompute the claimed value from the
   job steps and artifacts, and verify the newest runs of the same workflow and branch. A
   newer run that fails or breaches the limit makes the cited evidence stale. See
   [Cited Hosted Run Freshness](#cited-hosted-run-freshness).
5. **Match suite and environment claims to their evidence face.** For a quoted test
   total, read the CI command and selection rules to confirm that the lane selected the
   named suite. A green fast or smoke lane does not corroborate a suite that it excludes,
   and the gate cannot corroborate a count that its log and artifacts do not expose. For
   an acceptance criterion that names a real environment, check which environment ran the
   cited commands. Host probes, mocks, fixtures, and synthetic launchers are not evidence
   from the named environment. See
   [Suite Scope and Execution Face](#suite-scope-and-execution-face).
6. **Report** the evidence and limits clearly. The format below is optional. An unsupported
   claim needs correction or qualification; it does not require stopping unrelated work.

### Cited Hosted Run Freshness

Use this branch when a plan, review, or issue cites one hosted CI run as proof of a
property that must hold at a branch or commit. Examples are a successful gate, a step or
case time limit, and a case count.

1. **Bind the run to the claim.** Read the run record. Confirm that the event, branch, and
   head SHA match the commit in the claim, and confirm the stated conclusion. A run for
   another head does not support the claim.
2. **Recompute the claimed value from primary records.** Compute step wall time from the
   job step `started_at` and `completed_at` values. Do not trust the summary numbers in the
   claim. For a case-level or shard-level claim, read the run artifacts and parse the
   per-case or per-shard records. Cross-check the totals: the sum of per-shard executed
   counts must equal the number of unique case IDs, and a case ID in two shards shows an
   overlap.
3. **Check the newest runs of the same workflow and branch.** List the workflow runs for
   the branch. Repeat the recomputation on the newest completed runs, including each run
   that is newer than the cited run. A newer run that fails or breaches the limit makes the
   cited run stale evidence: the property is not met at review time, and the claim fails
   for the current branch. Record the newer run identity and the observed value.
4. **Accept only a current result.** If the newer runs also satisfy the property, record
   the newest run identity as the current proof. A cited successful run stays true for
   itself, but it does not prove the property for a later state of the branch.

### Suite Scope and Execution Face

Use this branch when a claim quotes a test count, names a test suite, or says that an
acceptance check ran in a specific environment.

| Claim | Evidence that supports it | If that evidence is absent |
| --- | --- | --- |
| Quoted test count or suite result | The executed command and selection rule cover the named suite, and the run log, report, or artifact exposes the result for that suite | Report the total as author-reported or unverified. A green lane for a different selection does not transfer |
| Acceptance check in a named environment | Command output from that container, service, device, or network path at the claimed revision | Mark the criterion unmet. Host probes, mocks, fixture binaries, and argument-recording engines do not prove the real environment |

Record the command, selection rule, run identity, and evidence face. Keep a claimed local
totals result separate from observed CI output. A source inspection can identify missing
coverage or a defect, but it cannot turn an unobserved execution into a pass.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Repo audit for claims | Running a whole-repository review to verify one claim | Repo audits check repositories, not individual claims | Use this per-claim audit instead |
| Emoji as evidence | Accepting a "✓" in a comment | Anyone can type a checkmark | Only runnable/queryable channels count |
| Re-reading the claim | Re-reading the same PR body line to "find" evidence | The claim is not its own evidence | Query the live gate state or re-run the safe command |
| Trusting the author | "Looks good, it's from a trusted author" | Evidentiary channel matters, not source reputation | Audit the channel every time |
| Cited-run acceptance | Accepted a cited green hosted run as current proof of a branch property and did not list newer runs of the same workflow | A cited run stays green after a newer run on the branch fails or breaches the limit, so the cited evidence is stale | Re-read the cited run, recompute the claimed value from job steps and artifacts, and check the newest runs before you accept the premise |
| Fast-lane count confirmation | Used a green fast or smoke CI lane to confirm quoted totals for a wider suite | The lane selected only a subset, excluded the quoted suite, and hid the test count in its successful log; no artifact exposed the total | Read the CI command and selection rules, then report an unexposed total as author-reported or unverified |
| Host and mock evidence for real acceptance | Treated host executable probes and mocked or fixture-based container tests as proof that a real container passed the acceptance check | The checks never executed the named commands in the target environment and could not detect container-only loader, library, or command failures | Require output from the named environment at the claimed revision, or mark the criterion unmet |

## Results & Parameters

### Cited run checks

```yaml
cited_run_check:
  binding:
    run: <run-id or URL>
    head_sha: <claimed commit>
    workflow: <workflow>.yml
    branch: <branch>
  recompute:
    - step wall seconds from started_at and completed_at
    - per-case or per-shard records from the run artifacts
  cross_check:
    - sum of per-shard executed counts equals the count of unique case IDs
    - a duplicate case ID in two shards shows an overlap
  freshness:
    - newest completed runs of the same workflow and branch
    - the property must hold on each newer run
```

### Claim scope checks

```yaml
claim_scope_check:
  command: <executed command>
  selection:
    config: <selector or marker definition>
    includes_claimed_suite: true | false
  result_channel:
    log_or_artifact: <URL or path>
    exposes_claimed_count: true | false | unknown
  execution_face:
    required: host | container | service | device | network
    observed: <environment that ran the command>
  claim_status: verified | author-reported | unverified | unmet
```

### Expected Output

- A current claim records the newest run identity and the recomputed values.
- A stale claim reports the newer run identity and the breached value, and it fails the
  verdict for the current branch.
- A count that the selected lane does not expose is reported as author-reported or
  unverified.
- An acceptance check that ran only on the host or through a mock is reported as unmet
  when the criterion names a real environment.

### Output contract

```markdown
## Verification verdict for <one-line claim>

| Field | Value |
|-------|-------|
| Claim | <verbatim claim text> |
| Class | CI gate / measured metric / training result / operational |
| Evidence cited | <path, URL, or PR #N> |
| Evidence channel | CI-produced artifact / re-executed run / committed file (NOT EVIDENCE) / none |
| Verdict | GO / CONDITIONAL / NO-GO |
| Action | <one-line "what would change the verdict"> |
| Policy reference | evidence-integrity policy |
```

Then a short paragraph (≤ 4 lines) explaining the verdict.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Athena | Shipped as the `verification` plugin skill; exercised across HomericIntelligence repositories | Migrated 2026-07-16 |
| A Python service monorepo with a 32-shard pull-request test job | Review-time freshness check of a plan that cited a hosted run for a 300-second per-shard limit; the cited run, two neighbor runs, and two newer runs were recomputed from the jobs API and from run JUnit artifacts (about 9000 cases) | [notes](verification-evidence-audit.notes.md) |
| A pull-request review | Exact-head required checks passed, but the fast smoke lane did not cover a quoted delta, and host probes plus mocks did not satisfy a real-container criterion | [notes](verification-evidence-audit.notes.md) |

## References

- Athena evidence-integrity policy: `docs/policies/evidence-integrity.md` in HomericIntelligence/Athena
- Related: [finish-branch-delivery-workflow.md](finish-branch-delivery-workflow.md), [code-review-before-merge-workflow.md](code-review-before-merge-workflow.md)
- Related: [ci-shard-partition-proof.md](ci-shard-partition-proof.md), [ci-required-checks-gate-superseded-run-false-failure.md](ci-required-checks-gate-superseded-run-false-failure.md), [planning-verify-issue-premise-before-implementing.md](planning-verify-issue-premise-before-implementing.md), [ci-release-gate-stricter-than-branch-green-not-transferable.md](ci-release-gate-stricter-than-branch-green-not-transferable.md)

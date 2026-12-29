---
name: issue-plan-review-residual-after-shipped-defect
license: BSD-3-Clause
description: "Review an issue plan whose reported primary defect is already fixed at the bound base, and accept a residual-gaps plan without a requirements reframe when the requirements are unchanged and every acceptance criterion is mapped. Use when: (1) an issue-plan review finds the headline defect was repaired before the issue was filed, (2) a plan proposes only residual steps or missing tests and a party asks whether an authority reframe is required, (3) the plan claims some acceptance criteria are already satisfied at the base, (4) the plan's evidence rests on re-run test counts, reference counts, or hosted-run failure records, or (5) an acceptance criterion needs concurrency that the offline suite cannot produce."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - issue-plan-review
  - review-exchange
  - stale-premise
  - already-shipped
  - residual-gaps
  - requirements-reframe
  - acceptance-criteria
  - forge-dates
  - base-verification
  - rendered-alias
  - reference-count
  - hosted-run-evidence
  - concurrency-proxy
  - plan-verdict
---

# Issue-Plan Review: Residual Plan After a Shipped Defect

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ---------------- |
| **Date** | 2026-12-29 |
| **Objective** | Reach an evidence-bound issue-plan review verdict when the reported defect already shipped at the bound base and the plan proposes only residual work. |
| **Outcome** | Operational. One independent review verified at the base that the primary defect was repaired before issue filing, accepted the residual-gaps plan without a requirements reframe, and published a round-1 GO with one non-blocking nit for two evidence-prose slips. |

An issue body is requirements, not a base-state fact. A plan that reports "the reported defect is
already repaired at the base; only these residual steps remain" is a legitimate plan, and it does
not need a requirements reframe or an authority receipt when the requirements themselves did not
change. The reviewer must verify the satisfied claims instead of trusting them.

## When to Use

- You are the independent reviewer of an issue plan in a bounded plan review exchange, and base
  evidence shows the issue's primary defect was repaired before the issue was filed.
- The plan proposes only residual steps, such as missing behavior tests or a better error message,
  and a party asks whether the exchange needs a requirements reframe before acceptance.
- The plan maps some acceptance criteria as "satisfied at the base" and cites existing tests,
  lines, documents, or hosted runs.
- The plan's evidence rests on re-run test counts, an "all references are reads" count, or a
  hosted-run failure record.
- An acceptance criterion asks for concurrent full launches or deployments that the offline test
  suite cannot produce, and the plan proposes a shared-effect proxy test.
- The plan asks the reviewer to confirm a reading of an acceptance criterion.

## Verified Workflow

### Quick Reference

```text
Reframe rule:
  requirements digest unchanged
  + plan binds that digest
  + every acceptance criterion mapped (satisfied with base evidence, gap with a step, N/A with a
    justification)
  -> accept the residual-gaps plan; do NOT demand a requirements reframe or authority receipt.

Reviewer verification order at the bound base:
  1. forge merge dates vs issue creation date; repair commits are ancestors of the base
  2. cited template, symbol, and line claims read at the base commit in a detached worktree
  3. re-run each claimed test node at the base with the plan's clean environment; remove the
     worktree before publishing prose that says it is removed
  4. reference counts cover rendered and exported aliases, not only the language-level attribute
  5. hosted-run record: the run is the most recent for its workflow; use the aggregate report
     artifact for counts; named evidence tests are absent from the failure set
  6. proxy concurrency test: the exact rendered shared-effect command is the only cross-run
     mutation of a shared path, and the plan states the fidelity boundary
```

### Suggested Approach

1. **Apply the reframe boundary first.** A requirements reframe changes the requirements identity
   and needs a live authority record. An unchanged requirements digest with a plan that maps every
   acceptance criterion does not meet that condition. Accept the residual plan when the plan keeps
   the current requirements, maps every criterion, and marks the non-selected alternative branch
   `not applicable` with its reason. A reframe for a truthful residual plan fabricates a
   requirements change that never occurred.

2. **Verify each "satisfied" criterion at the base.** Do not accept the plan's claim that a
   criterion already holds. Read the cited lines at the base commit. Check the forge dates: a
   repair merged before the issue creation timestamp, and its merge commit is an ancestor of the
   base. Then re-run the claimed test node in a detached worktree at the base with the plan's
   disclosed environment hygiene (unset ambient variables that conflict with rendered test
   environments). Record the command, count, and result.

3. **Check absence claims across rendered aliases.** When the issue or plan counts references to a
   field or attribute to claim "no code path creates or changes X", include every runtime name the
   value is exported to. Templates that render a field into a shell environment variable can create
   or change the path under that exported name in the rendered script. An attribute-level count can
   be complete and still miss the creation. Count both layers before you agree that no creator
   exists.

4. **Re-prove the hosted-run record from the artifact.** Confirm that the cited run is the most
   recent run of its workflow. Bind its head commit as an ancestor of the base. Download the
   aggregate test report artifact and recount failures and errors there; per-shard artifacts or
   prose sums can duplicate rows. Confirm that the named evidence tests are absent from the failure
   set. A small count or attribution drift in hosted-run prose is a non-blocking nit when the
   load-bearing claim (none of the evidence tests failed) holds.

5. **Dispose the pre-existing failures honestly.** Reproduce a disclosed pre-existing failure at
   the base and confirm its first-cause signature and that it also fails in the hosted run. Confirm
   that the plan's validation scope does not select the affected module. Do not require the plan to
   fix an unrelated failure that its own diff cannot reach.

6. **Judge a proxy test for an offline concurrency criterion.** When full concurrent launches need
   a scheduler that the offline suite lacks, verify that the exact rendered command is the only
   mutation of a shared path across concurrent runs (per-run files use unique suffixes). Concurrent
   execution of that exact rendered command is then the minimal behavior proof for the race. Require
   the plan to record the fidelity boundary. Reject a proxy when another shared-path mutation
   exists or when the plan hides the boundary.

7. **Answer the plan's reviewer-confirmation items explicitly.** When the plan asks the reviewer to
   confirm a criterion reading (for example, that a generated ownership row plus a teardown check
   satisfies "removed or has a recorded owner"), state the confirmed reading and its evidence in the
   review. Do not leave a recorded assumption unanswered.

8. **Make operational statements true before publication.** If the review visible content says that
   a worktree was removed, remove it first. Perform and verify the state change, then publish the
   exact prepared comment.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Demand a requirements reframe for a residual plan | Considered requiring changed requirements and an authority record because the issue text still demanded the already-shipped fix | The requirements never changed; a reframe would fabricate a requirements change and force an unnecessary authority receipt | Accept the residual plan when the requirements digest is unchanged and every acceptance criterion is mapped; verify the satisfied criteria instead |
| Trust the plan's claimed test result | Planned to accept the stated pass count from the plan text | A re-run at the base in a detached worktree with the disclosed clean environment proves the count; the plan's environment-hygiene note was necessary for the run to pass | Re-run the claimed node at the base and record the command and count |
| Accept the issue's reference count as complete | Read "N references, all reads, no creation" and treated the claim as proved | The count covered the language-level attribute only; a rendered template exported the field to an environment variable and a shell line created the path under that name | Count rendered and exported aliases as well as the source attribute |
| Count hosted failures from prose or per-shard rows | Reported a quick module failure count that differed from the aggregate report artifact | The count drifted from the aggregate; per-shard rows or prose sums are not the authoritative total | Recount from the aggregate report artifact; classify a small count or attribution slip as a non-blocking nit when the load-bearing claim holds |
| Expect full scheduler concurrency in the offline suite | Acknowledged the criterion could not be tested without two real jobs | Omitting the test leaves the race unproven; requiring a scheduler makes the criterion untestable offline | Accept concurrent execution of the exact rendered shared-effect command when it is the only shared-path mutation, and require a recorded fidelity boundary |
| Publish "worktree removed" before removing it | Wrote the sentence into the prepared review content before cleanup ran | The published statement would have been false at publication time | Perform the cleanup first, then publish the prepared comment |

## Results & Parameters

### Configuration

```yaml
# Decision inputs for the review verdict
requirements_digest: unchanged
plan_binds_current_digest: true
criteria_map_complete: true   # every AC is satisfied-with-evidence, gap-with-step, or N/A-with-reason
reviewer_verifications:
  forge_dates_vs_issue_created: pass
  cited_lines_at_base: pass
  claimed_test_node_rerun: "<command> -> <count>"
  reference_count_layers: [source_attribute, rendered_alias]
  hosted_run: latest_for_workflow, head_ancestor_of_base
  aggregate_report_recount: failed_plus_errors
proxy_test:
  shared_path_mutation_sites: 1
  exact_rendered_command: true
  fidelity_boundary_recorded: true
```

### Expected Output

- One architecture decision, one requirement map with an entry per acceptance criterion, and a
  severity-ranked finding list.
- A GO verdict with no active required finding when every satisfied claim was verified and every
  gap has a concrete step and behavior-first test.
- A non-blocking nit when evidence prose has a small count or attribution drift.
- Confirmed responses for the plan's recorded reviewer-confirmation items.
- A publication receipt from the exchange helper after exact readback.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A deployment system with Python context modules and rendered job-script templates | Independent issue-plan review, round 1 | The reported primary defect (no creator for a declared temporary root) was repaired in two merges before issue filing. The reviewer verified the base templates and strict-path error branch, re-ran the cited evidence node and a disclosed pre-existing failure at the base, recounted the latest nightly aggregate report, and published a GO with one nit for two evidence-prose slips. See [notes](issue-plan-review-residual-after-shipped-defect.notes.md). |

## References

- [planning-check-already-shipped-before-planning](planning-check-already-shipped-before-planning.md) — planner-side check for work that already shipped.
- [stale-plan-already-resolved](stale-plan-already-resolved.md) — verify a stale artifact against current source before acting on it.
- [verify-issue-premise-against-code-before-planning](verify-issue-premise-against-code-before-planning.md) — enumerate every site a premise claim touches.
- [review-exchange-plan-only-requirements-rebind](review-exchange-plan-only-requirements-rebind.md) — requirements digest identity and producer rules.

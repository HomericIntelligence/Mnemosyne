---
name: github-pr-review-head-bound-check-evidence
license: BSD-3-Clause
description: "Bind CI evidence to a selected commit and validation profile when a review, event gate, or promotion reuses a completed check. Use when a branch moves, a repeated pull-request event requests reuse, or a stricter profile shares a check name with ordinary CI."
category: ci-cd
date: 2026-08-02
version: "1.2.0"
user-invocable: false
verification: evidence-bound-review
tags: [ci, review, commit-sha, immutable-evidence, qualification, evidence-reuse, validation-profile, event-matrix]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/github-pr-review-head-bound-check-evidence.history"
history-cleanup-date: "2026-09-20"
---

# Bind Check Evidence to the Selected Commit

## Overview

| Field | Value |
| ------- | ------- |
| Date | 2026-09-18 |
| Objective | Reuse applicable evidence without accepting results for a different source or validation profile. |
| Outcome | Distinguish candidate identity, workflow identity, branch identity, profile eligibility, and every reuse consumer. |

## When to Use

- A review needs proof that required checks passed for a specified commit.
- A branch advances while qualification runs against an immutable source input.
- A manual workflow tests a source commit different from its workflow commit.
- A promotion would repeat a completed qualification without a changed requirement.
- Repeated approval, label, reopen, or ready-for-review events would reuse CI for an unchanged source.
- Ordinary and stricter validation profiles share a check name or result provider.

## Verified Workflow

### Quick Reference

Bind evidence to the selected commit, validation profile, and event contract. A branch move alone does not invalidate that evidence. A matching check name alone does not establish profile compatibility.

| Decision input | Required outcome |
| --- | --- |
| Source changed | Start new applicable validation. |
| Coverage or trust profile changed or unknown | Run the stricter profile; never reuse ordinary evidence for it. |
| Latest completed result is missing, skipped, unsuccessful, or its query fails | Do not publish reused success. Run the applicable validation or fail the reuse operation. |
| Same source, compatible profile, current event permits reuse, and latest completed non-skipped result is success | Reuse through one bounded consumer. |

### Procedure

1. Record the repository, selected source SHA, and applicable required checks.
2. Read provider records for the specified run and attempt. Treat comments and status summaries as discovery links.
3. For ordinary commit checks, verify the provider's source binding against the reviewed commit.
4. For a manual workflow, distinguish the workflow commit from the tested source input.
5. Verify the tested source through the trusted workflow's existing source record. The run's head SHA alone can identify workflow code.
6. Verify the required jobs, their terminal results, trusted publisher, and applicable artifact identities.
7. Require nonempty execution where the contract requires tests. Preparation or collection failure is not successful qualification.
8. Retain successful evidence when only the branch tip advances. Failed evidence remains diagnostic evidence for the same candidate.
9. If the selected candidate changes, obtain applicable evidence for the new candidate.
10. If coverage or execution requirements change, compare compatibility and repeat only the affected validation.
11. Record the workflow revision for traceability. Do not invalidate a run solely because an unrelated workflow revision exists.
12. Before promotion, verify that the authorized source is the qualified candidate. A newer PR head requires its own evidence.
13. Refresh observations of mutable production state at the operation boundary. Source tests do not prove current target health.

Use provider issues for requirements, PR reviews for source review, and Actions records for execution results. Link these records instead of copying their authority into handoff files. A comment can identify a run; it cannot prove that run passed.

Immediately before review publication or a readiness conclusion, read the PR identity, open state, base SHA, head SHA, and effective gate policy again. Reconcile each change with the selected candidate and evidence before proceeding.

Repository policy determines whether prior execution can satisfy a delivery gate. Change that policy through review before removing a required execution.

### Automated event-driven reuse

Apply these additional rules when an event gate skips completed work and publishes an earlier result:

1. Identify source and profile independently. Compare the tested source SHA with the selected commit and record the workflow revision when relevant. Define profile compatibility from actual coverage, base-branch requirements, trust level, and required artifacts. Two profiles can share one check name without being interchangeable.
2. Enumerate the full event matrix: source changes, implementation approval and removal, metadata labels, reopen, ready-for-review, manual dispatch, scheduled runs, ordinary targets, and every stricter target. Include unsupported head forms so their defaults cannot select reuse.
3. Audit every consumer. An early gate can select reuse correctly while a later aggregate still applies an older, broader rule. Approval, aggregation, and publication must use the same source and profile eligibility. If the profile is incompatible, each production path that approves a full run and each no-op concurrency group must select the full-run branch instead of a reuse branch.
4. Read completed, non-skipped results for the exact tested source. Use pagination and completion order to select the newest result, not a name-only rollup. Require the matching trusted publisher and required artifacts. Do not infer compatibility from a check name alone.
5. Keep event-specific failure behavior explicit. A gate can start full validation on missing or failed lookup evidence. A downstream reuse step must not turn missing evidence, an unsuccessful result, a timeout, or an API error into a green result.
6. Classify concurrency by work shape. A no-op reuse event must not cancel a productive full run. An event that requires full validation must join the full-run group; it must not remain in the no-op group and run beside competing work.
7. Verify each branch with raw completed-result fixtures. Include both completion orders, skipped-only and empty results, API failure, each target and head form, and each event that can invoke reuse. Assert every source query and every aggregate outcome, not only the first gate's decision.
8. Prove reuse on the hosted path. First complete the applicable full run at the selected source. Then issue a repeated event without changing that source. Confirm the aggregate completed successfully and records intentional reuse, while heavy jobs are skipped or absent. A green aggregate alone is not sufficient evidence of reuse. Also confirm the trusted branch gate and every required context.

For a refactor that changes workflow-embedded reuse logic, run behavior probes against the exact embedded shell and its actual result filter. A copied decision table can pass while the shipped expression differs.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Trust a green summary | Accepted a rollup without source identity. | The summary could include another commit. | Inspect the provider's immutable binding. |
| Invalidate on branch movement | Called a pinned run stale after the branch advanced. | The tested source had not changed. | Compare selected commits, not branch tips. |
| Use workflow head as tested source | Assumed a manual run tested its workflow revision. | The workflow selected another source SHA. | Verify both identities separately. |
| Guard only a new reuse branch | Added target and source checks to an event gate but left an unrelated-label aggregate unchanged. | The older aggregate could publish ordinary evidence for a stricter target even though production paths selected full validation. | Apply profile eligibility at every event and every consumer, including no-op grouping and aggregate publication. |
| Key reuse by check name | Matched an earlier successful result without identifying its profile. | Ordinary CI and a required stricter run shared one name, so name-only history could satisfy the wrong gate. | Compare coverage, base and trust requirements before accepting a result. |
| Show only a green aggregate after reuse | Reported success without identifying which work ran. | The result did not distinguish intentional reuse from vacuously skipped validation or a reused result from the wrong profile. | Record explicit reuse evidence and skipped heavy work after one compatible full run; prove incompatible targets still run fully. |

## Results & Parameters

Record selected source SHA, workflow revision, validation profile, event kind, run ID, attempt, required job results, publisher, and existing artifact references.

```yaml
reuse_requirements:
  source: exact tested commit, not only branch tip or workflow revision
  profile: compatible coverage, base, trust, and artifact requirements
  result: latest completed non-skipped success from the trusted publisher
  event: explicitly permitted by repository policy
  consumers: gate, aggregate, publisher, and concurrency group all agree

full_validation_required_when:
  - source changed
  - profile is incompatible or unknown
  - result is missing, skipped, unsuccessful, or cannot be queried
  - event policy requires a fresh run
```

Report one result: applicable successful evidence, applicable failed evidence, or missing/incompatible evidence. Report the exact changed input when a rerun is necessary.

For automated reuse, report two runs: the full success at the selected source and the repeated event's intentional reuse. Record the aggregate's successful non-skipped result, skipped or absent heavy jobs, and trusted branch-gate result. For incompatible events, record full execution instead.

## Verified On

A qualification session exposed an incorrect stale-evidence claim after branch movement. The operator confirmed that the candidate was an immutable source input. This supports the identity rule; it does not prove deployment success or a measured reduction in duration.

| Project | Context | Details |
| --- | --- | --- |
| A private repository with event-gated required checks | Repeated approval on an unchanged source repeated completed work; an unrelated-label path could also select ordinary evidence for a stricter target. | The event matrix now excludes incompatible profiles at every consumer. Behavior fixtures cover completion order, skipped and missing results, API errors, target forms, and gate/aggregate failures. Hosted acceptance showed an explicit reuse result after one full run and full validation where required. See the [notes](github-pr-review-head-bound-check-evidence.notes.md). |

## References

- [Check runs API](https://docs.github.com/rest/checks/runs)
- [Workflow runs API](https://docs.github.com/rest/actions/workflow-runs)
- [Required aggregate gate green only because every upstream job was skipped](required-aggregate-gate-green-because-upstream-skipped.md)
- [Label-gated pull-request CI that fails closed](ci-label-gated-pull-request-start-fail-closed.md)

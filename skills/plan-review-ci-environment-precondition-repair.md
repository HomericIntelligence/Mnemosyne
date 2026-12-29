---
name: plan-review-ci-environment-precondition-repair
description: "Review a plan that repairs hosted CI failures by provisioning an environment precondition (for example a system administrator group) in workflow steps instead of changing code. Use when a plan cites hosted test artifacts, a root-cause commit, a manifest-absence closure, a workflow-step insertion, or post-merge hosted proof, and when a production trust check requires a documented identity that the hosted runner lacks."
category: ci-cd
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - plan-review
  - ci-cd
  - hosted-runner
  - environment-precondition
  - workflow-step
  - evidence-verification
  - verified-absence
  - hosted-artifacts
---

# Plan Review: CI Environment Precondition Repair

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide GO or NO-GO on a plan whose repair provisions a missing environment precondition (for example a system group) on hosted CI runners, without changing production or test code. |
| **Outcome** | Operational. One round-1 GO accepted a two-workflow group-provisioning repair after independent artifact, commit, manifest-history, workflow-policy, and harness-identity checks. Two evidence imprecisions (a window-wide duration claim and a drifted line citation) stayed as non-blocking nits. |

## When to Use

- A plan says hosted test failures come from a precondition that the runner lacks (identity, group, path, or package) and proposes a workflow setup step instead of a code or test change.
- The plan cites hosted test artifacts (for example JUnit) for a failure window, a root-cause commit, or a list of facts verified at the start commit.
- An acceptance criterion asks to remove node IDs from a quarantine or exception manifest, and the plan closes it by verified absence.
- The repair inserts a step into existing CI jobs and must not break workflow-structure tests, job names, or required checks.
- The plan defers hosted passing proof to a post-merge run because the failing profile runs only on the default branch or at a promotion boundary.

## Verified Workflow

### Quick Reference

```bash
# 1. Fetch the first, middle, and last failing run artifacts; compare node sets, error text, durations.
gh api repos/<owner>/<repo>/actions/runs/<run>/artifacts --jq '.artifacts[] | select(.name=="<artifact>") | .id'
gh api repos/<owner>/<repo>/actions/artifacts/<artifact-id>/zip > artifact.zip
# 2. Pin the root-cause introduction commit and prove the cited line at both commits.
git log -S'<symbol>' --oneline -- <path>
git show <intro>:<path> | awk 'NR>=<n-5> && NR<=<n+5> {print NR": "$0}'
git show <base>:<path>  | awk 'NR>=<n-5> && NR<=<n+5> {print NR": "$0}'
# 3. Prove manifest absence at the base and in every historical version.
git show <base>:<manifest> | grep -c '<node-id>'
git log --all --format='%H' -- <manifest> | while read c; do git show "$c:<manifest>" | grep -q '<node-id>' && echo "hit $c"; done
# 4. Check workflow-policy assertions on the affected jobs.
grep -n 'identities ==\|steps\[\|step.get("name")' <workflow-policy-test>.py
```

### Suggested Approach

1. **Sample hosted artifacts across the claimed window.** Download the test artifact for the
   first, middle, and last failing runs. For each sample, record the failing node set, the exact
   error text, the case set of the affected module, and the case durations. Confirm that the same
   nodes fail with the same signature in every sample and that out-of-scope sibling cases have the
   status the plan states. Treat a plan aggregate such as a window-wide duration as descriptive:
   it can hold only at the head run. When the failure mode, node set, and repair do not depend on
   the aggregate, record a nit and keep the verdict.
2. **Prove the code-side root cause and its introduction commit.** Use `git log -S` on the emitted
   flag or error text to find the introducing commit, and confirm that it is an ancestor of the
   review base. Read the check at both the introducing commit and the review base. A line number
   in the plan often matches neither commit because the file drifts; record a location nit when
   the file, symbol, and behavior are present nearby and no step depends on the exact line.
3. **Close an absence criterion on history, not on the base only.** A "remove these node IDs from
   the manifest" criterion can be stale when an authority comment on the issue records that the
   node IDs were excluded from the manifest after a related repair merged. Check the manifest at
   the base and in every historical version (`git log --all -- <manifest>` plus
   `git show <commit>:<manifest>`). Accept verified absence with a conditional
   remove-exactly-if-found step when the authority record supersedes the issue body; do not
   require an unnecessary manifest edit.
4. **Check workflow-step insertion against the workflow-policy tests.** Find the tests that assert
   workflow structure. Name-based step lookups and assertions on a named step's `if` or `run`
   survive insertion; exact step-identity lists and positional step indexes break. Check which
   job each structural assertion targets. Also check that privileged-command bans apply only to
   specific jobs (for example a rootless job), that the target job already has a same-image
   privileged precedent (`sudo groupadd` or `sudo apt-get`), and that job names and required
   checks stay unchanged.
5. **Match the provisioning shape to the harness identity source.** Locate where the test harness
   sets the expected identity (for example a default `os.getegid()`) and the equality check in the
   loader that compares it with the provisioned group or user ID. Confirm that "bound to the job
   user's effective GID" satisfies the harness value; a hardcoded harness UID or GID would need a
   matching provisioned ID instead.
6. **Judge the non-code repair by the production check that it preserves.** Provisioning the
   documented production precondition in an ephemeral hosted environment does not weaken
   production controls when the loader or trust check is unchanged, the tests and assertions are
   unchanged, no credential or trust boundary moves, and the documented precondition exists at
   the cited documentation line. Record the architecture decision as aligned and state why.
7. **Require honest hosted-proof staging.** When the failing profile runs only on the default
   branch or at a production-promotion boundary, hosted GREEN is impossible on the repairing pull
   request. Accept a pre-merge container RED-to-GREEN proof on the exact node IDs plus post-merge
   artifact confirmation that each node was collected, ran, and passed (not skipped and not
   absent), with the issue kept open until that evidence exists. Name any operator-controlled
   container workflow that keeps the failure as out of scope.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Trust one head-run artifact for a window-wide claim | The head run showed about eight seconds for each failing case, so the plan stated that duration for the whole window | Intermediate runs failed the same nodes in 0.3 to 0.6 seconds; only the head run showed about eight seconds | Sample first, middle, and last runs; keep the failure signature as the blocker criterion and the aggregate as a nit when no step depends on it |
| Cite the root-cause line from one commit | The plan cited one line number for the unconditional identity lookup | The cited line matched neither the introducing commit nor the review base; the check was a few lines away at both | Prove the cited line at the introducing commit and the base; a nearby match with the same behavior is a nit |
| Edit the manifest because the issue body says so | The stale issue body asked to remove the node IDs from the temporary manifest | The authority correction on the issue recorded that the nodes were excluded after the related repair merged; the manifest history never contained them | Check the authority comment and the manifest history; close on verified absence with a conditional removal step |
| Reject environment provisioning as weakening controls | The plan adds a group on the runner instead of changing the trust check | The production check keeps full strength, the documented precondition is real, and the same image already uses privileged setup steps | Accept the repair when the check, tests, credentials, job names, and required checks are unchanged |
| Assume a workflow step insertion is structurally safe | The plan only ran a YAML syntax hook and expected pull-request CI to pass | Workflow-policy tests can assert exact step lists or step indexes for a job, and those assertions break on insertion | Check which jobs have structural assertions and prefer name-based insertion points that the assertions target |
| Plan hosted GREEN on the repair pull request | The plan was expected to show hosted passing evidence before merge | The failing profile triggers only on the default branch or a production-promotion boundary | Accept container RED-to-GREEN pre-merge plus post-merge artifact confirmation, and keep the issue open until it exists |

## Results & Parameters

### Configuration

```yaml
review_checks:
  hosted_artifacts: [first_run, middle_run, last_run]
  artifact_fields: [failing_node_set, exact_error_text, case_status, duration]
  root_cause: "git log -S<symbol> -- <path>; line at <intro> and <base>"
  absence_closure: "base manifest + every historical version of the manifest"
  workflow_policy:
    exact_list_and_index_assertions: break_on_insertion
    name_based_step_lookups: survive_insertion
  harness_identity: "harness default identity (for example os.getegid()) == provisioned group id"
  hosted_proof: "container RED-to-GREEN pre-merge; post-merge artifact collected/ran/passed"
```

### Expected Output

- The failure signature is confirmed from artifacts at the window edges and middle.
- The root-cause commit and code path are confirmed; imprecise line or aggregate claims are non-blocking nits.
- An absence criterion is closed from manifest history and the authority record.
- The workflow insertion is safe against workflow-policy tests and preserves job names and required checks.
- The provisioning shape matches the harness identity source and leaves the production trust check unchanged.
- Hosted proof is staged honestly: pre-merge container RED-to-GREEN and post-merge artifact confirmation.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private multi-tier Python monorepo | Round-1 independent review of a plan to provision a system administrator group on hosted runners for a set of lifecycle cases | Verified artifacts across six nightly runs, the introducing commit, manifest history, workflow-policy assertions, and the harness effective-GID default; GO with two nit findings. Details in [notes](plan-review-ci-environment-precondition-repair.notes.md). |

## References

- [plan-review-strict-rubric-iteration.md](plan-review-strict-rubric-iteration.md) — locator and claim verification in plan review.
- [container-ci-uid-permissions-rootless.md](container-ci-uid-permissions-rootless.md) — runner identity parity for container CI jobs.
- [ci-failure-triage-and-diagnosis.md](ci-failure-triage-and-diagnosis.md) — CI failure classification.

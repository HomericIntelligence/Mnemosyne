---
name: plan-review-ci-environment-precondition-repair
description: "Review or implement a repair that fixes hosted CI failures by provisioning an environment precondition (for example a system administrator group) in workflow steps instead of changing code. Use when a plan cites hosted test artifacts, a root-cause commit, a manifest-absence closure, a workflow-step insertion, or post-merge hosted proof; when hosted subprocess-starting tests pass locally or at an earlier validated revision but fail only on hosted runners with a missing-group or missing-user refusal from a startup trust check; or when a production trust check requires a documented identity that the hosted runner lacks."
category: ci-cd
date: 2026-12-29
version: "1.1.0"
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
  - group-provisioning
  - idempotent-setup
  - red-green-proof
  - profile-placement
---

# Plan Review and Provisioning: CI Environment Precondition Repair

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Decide GO or NO-GO on a plan, or implement the repair, that provisions a missing environment precondition (for example a system group) on hosted CI runners without changing production or test code. |
| **Outcome** | Operational. One round-1 GO accepted a two-workflow group-provisioning repair after independent artifact, commit, manifest-history, workflow-policy, and harness-identity checks; the author-side diagnosis and provisioning recipe come from the same session. Two evidence imprecisions (a window-wide duration claim and a drifted line citation) stayed as non-blocking nits. |

## When to Use

- A plan says hosted test failures come from a precondition that the runner lacks (identity, group, path, or package) and proposes a workflow setup step instead of a code or test change.
- The plan cites hosted test artifacts (for example JUnit) for a failure window, a root-cause commit, or a list of facts verified at the start commit.
- An acceptance criterion asks to remove node IDs from a quarantine or exception manifest, and the plan closes it by verified absence.
- The repair inserts a step into existing CI jobs and must not break workflow-structure tests, job names, or required checks.
- The plan defers hosted passing proof to a post-merge run because the failing profile runs only on the default branch or at a promotion boundary.
- You must implement the repair: subprocess-starting tests pass locally or at an earlier validated revision but fail only on hosted runners, within seconds, with a missing-group or missing-user refusal before the service starts.
- The failing process resolves the identity by name at startup (for example `grp.getgrnam` or `pwd.getpwnam`) because a rendered or configured flag enables the check, and the check also compares the resolved group ID with the service group ID that the fixture supplies.
- You must add an idempotent provisioning step before the test command on every hosted job path that runs the module, using the test-tier inventory to identify profile membership.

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
# 5. Provision the documented identity, idempotently, bound to the job user's effective GID.
getent group <name> || sudo groupadd --non-unique --gid "$(id -g)" <name>
getent group <name>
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

### Provision the repair (author path)

8. **Diagnose from the artifact and the source, not from the issue narrative.** Classify each
   affected node in the hosted artifact as passed, failed, error, skipped, or absent. A skipped
   node is not a pass, and an absent node means the profile did not select it. Extract the exact
   refusal text, find the unconditional startup lookup and the flag that enables it, and use
   `git log -S` to match the first failing hosted source with the introducing commit. A merged
   fix for an earlier symptom can expose a second cause. A local pass that predates the
   introducing commit proves nothing about the check.
9. **Provision idempotently and bind the resolved ID to the runner.** Create the documented
   identity bound to the job user's effective group ID:
   `getent group <name> || sudo groupadd --non-unique --gid "$(id -g)" <name>`. Resolve the name
   again after creation so the step fails the job when creation or resolution fails. Add the
   step before the test command on every hosted job path that runs the module (the periodic
   default-branch job and the full/promotion profile shards, per the test-tier inventory). Do
   not add it to a pull-request profile that does not select the module. Keep production code,
   the trust check, test assertions, and timeouts unchanged.
10. **Prove the repair RED-to-GREEN before merge.** In a throwaway container that mirrors the
    hosted user space without the identity, run the exact affected node IDs: they must fail with
    the same refusal (RED). Apply the workflow step's exact command and rerun: all must pass
    (GREEN). Record the image identity, source revision, commands, and results, then confirm
    per-node passed in the post-merge scheduled artifact.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | --------------- | ------------- | -------------- |
| Trust one head-run artifact for a window-wide claim | The head run showed about eight seconds for each failing case, so the plan stated that duration for the whole window | Intermediate runs failed the same nodes in 0.3 to 0.6 seconds; only the head run showed about eight seconds | Sample first, middle, and last runs; keep the failure signature as the blocker criterion and the aggregate as a nit when no step depends on it |
| Cite the root-cause line from one commit | The plan cited one line number for the unconditional identity lookup | The cited line matched neither the introducing commit nor the review base; the check was a few lines away at both | Prove the cited line at the introducing commit and the base; a nearby match with the same behavior is a nit |
| Edit the manifest because the issue body says so | The stale issue body asked to remove the node IDs from the temporary manifest | The authority correction on the issue recorded that the nodes were excluded after the related repair merged; the manifest history never contained them | Check the authority comment and the manifest history; close on verified absence with a conditional removal step |
| Reject environment provisioning as weakening controls | The plan adds a group on the runner instead of changing the trust check | The production check keeps full strength, the documented precondition is real, and the same image already uses privileged setup steps | Accept the repair when the check, tests, credentials, job names, and required checks are unchanged |
| Assume a workflow step insertion is structurally safe | The plan only ran a YAML syntax hook and expected pull-request CI to pass | Workflow-policy tests can assert exact step lists or step indexes for a job, and those assertions break on insertion | Check which jobs have structural assertions and prefer name-based insertion points that the assertions target |
| Plan hosted GREEN on the repair pull request | The plan was expected to show hosted passing evidence before merge | The failing profile triggers only on the default branch or a production-promotion boundary | Accept container RED-to-GREEN pre-merge plus post-merge artifact confirmation, and keep the issue open until it exists |
| Trust a green local container validation | Treated a local all-passed run as proof for the hosted behavior | The local run happened before the check existed; it never executed the identity lookup | A local pass proves only the checks present in the tree it ran; re-prove after a commit adds a startup check |
| Create the group with a default system GID | `groupadd --system <name>` assigns an arbitrary GID | The check requires the resolved group ID to equal the service group ID supplied by the fixture | Bind the GID to the runner's effective GID with `--non-unique --gid "$(id -g)"` |
| Provision on the pull-request profile | Added the step to the profile that runs on every pull request | That profile does not select the affected module, so the step adds noise without covering the cases | Provision only on the hosted job paths that execute the module |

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
  provisioning:
    command: 'getent group <name> || sudo groupadd --non-unique --gid "$(id -g)" <name>'
    idempotent: true
    resolve_after_create: true
    gid_binding: "job user effective GID from $(id -g); required when the check compares the resolved group id with the harness service GID"
    placement: "every hosted job path that runs the module (periodic job and full/promotion shards); not a pull-request profile that does not select it"
```

### Expected Output

- The failure signature is confirmed from artifacts at the window edges and middle.
- The root-cause commit and code path are confirmed; imprecise line or aggregate claims are non-blocking nits.
- An absence criterion is closed from manifest history and the authority record.
- The workflow insertion is safe against workflow-policy tests and preserves job names and required checks.
- The provisioning shape matches the harness identity source and leaves the production trust check unchanged.
- The provisioning command is idempotent, resolves the identity after creation, and is placed on every hosted job path that runs the module.
- Hosted proof is staged honestly: pre-merge container RED-to-GREEN and post-merge artifact confirmation.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A private multi-tier Python monorepo | Round-1 independent review of a plan to provision a system administrator group on hosted runners for a set of lifecycle cases | Verified artifacts across six nightly runs, the introducing commit, manifest history, workflow-policy assertions, and the harness effective-GID default; GO with two nit findings. Details in [notes](plan-review-ci-environment-precondition-repair.notes.md). |
| A private multi-tier Python monorepo | Author-side diagnosis and provisioning recipe for the same failure group | Per-node outcomes from hosted JUnit artifacts, source-history correlation of the introducing commit, the harness effective-GID check, and the test-tier profile placement. Repair prepared as a plan and independently reviewed; not executed in that session. Details in [notes](plan-review-ci-environment-precondition-repair.notes.md). |

## References

- [plan-review-strict-rubric-iteration.md](plan-review-strict-rubric-iteration.md) — locator and claim verification in plan review.
- [container-ci-uid-permissions-rootless.md](container-ci-uid-permissions-rootless.md) — runner identity parity for container CI jobs.
- [ci-failure-triage-and-diagnosis.md](ci-failure-triage-and-diagnosis.md) — CI failure classification.
- [local-test-env-guard-divergence.md](local-test-env-guard-divergence.md) — local-versus-CI environment attribution.

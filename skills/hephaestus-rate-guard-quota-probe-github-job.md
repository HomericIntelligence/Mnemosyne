---
name: hephaestus-rate-guard-quota-probe-github-job
license: BSD-3-Clause
description: "Diagnose and repair a Hephaestus automation-loop item that fails closed with `FAIL:quota read returned an invalid result` after its rate-guard quota probe succeeded, when the pending job is a `GitHubJob`; repair the installed tool result check and keep the repair across tool upgrades. Use when: (1) a `--rate-guard` run ends an item with that reason about one second after a `read_rate_budget` claim, (2) the failure repeats at the next `GitHubJob` after a successful agent job, (3) `gh api rate_limit` shows quota remaining and the probe returns valid facts, or (4) a local repair disappeared after a tool upgrade or reinstall."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-live
tags:
  - hephaestus-automation
  - automation-loop
  - rate-guard
  - quota-probe
  - fail-closed
  - github-job
  - installed-tool
  - local-repair
  - tool-upgrade
---

# Hephaestus Rate-Guard Quota Probe False Fail-Closed on GitHubJob

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Recover automation-loop items that fail closed with `quota read returned an invalid result` although the rate-guard quota probe succeeded, and keep the repair effective across tool upgrades. |
| **Outcome** | verified-live: the failure reproduced on two development builds of the installed tool. The one-line type-check repair removed it, and the apply guard re-applied the repair after a later tool upgrade. |

## When to Use

- A run with `--rate-guard` ends an item with
  `FAIL:quota read returned an invalid result` about one second after a
  `worker_claim ... job=GitHubJob ... descr=read_rate_budget` line.
- The failure repeats at a stage that submits a `GitHubJob` after an agent job
  completes (for example, a `pr_review` item after the review agent returns,
  or its reconcile step).
- The quota probe itself returns valid facts: `gh api rate_limit` shows quota
  remaining, and the run does not report a quota exhaustion error.
- A local repair of the installed tool was present in an earlier run and the
  same failure family returned after a tool upgrade or reinstall.

## Verified Workflow

### Quick Reference

```bash
# 1. Confirm the signature: the probe claim and the fail-close are about 1 s apart.
grep -nE "descr=read_rate_budget|quota read returned an invalid result" <run>.log

# 2. Inspect the installed result check (path is in the tool's Python environment).
grep -n "not isinstance(request.job" <tool-env>/lib/python*/site-packages/hephaestus/automation/pipeline/coordinator_execution.py

# 3. Apply the repair when the check accepts only AgentJob:
#    change: not isinstance(request.job, AgentJob)
#    to:     not isinstance(request.job, (AgentJob, GitHubJob))
#    Then compile the module and clear its bytecode cache.

# 4. Call a guard script before every launch. It re-applies the repair when
#    the installed file has the old check.
```

### Suggested Approach

1. **Measure the probe-to-fail interval before you change a throttle or a timeout.**
   - The error string comes from `_complete_rate_budget` in the coordinator
     execution module.
   - It fails closed when the stored pending request is missing or its job has
     an unaccepted type, the probe result is not ok, or the value is not a
     `RateBudgetRead`.
   - The quota probe job is a `GitHubJob` with `descr=read_rate_budget`. The
     probe returns in about one second when the quota is healthy.
   - If an item ends with `quota read returned an invalid result` about one
     second after the probe claim, do not raise `--gh-timeout` and do not
     change the global rate or burst values. The probe returned; the consumer
     rejected its result.

2. **Compare the admission path with the completion path.**
   - `_submit()` sends both `AgentJob` and `GitHubJob` requests through the
     rate-guard probe and stores the original request in
     `_pending_agent_request`.
   - `_complete_rate_budget()` must accept both pending job types. If its test
     accepts `AgentJob` only, every `GitHubJob` that passes its probe then
     fails closed as an invalid result.
   - This branch explains a stage that fails right after an agent job. A review
     agent can finish, apply labels, and push commits; then the next reconcile
     `GitHubJob` fails closed after its probe. The visible work is on the
     branch, so check the remote state before you assume no progress.

3. **Apply the local repair and verify that the module loads.**
   - Edit the installed package file in the tool's Python environment. Change
     the pending-request type test from `AgentJob` to
     `(AgentJob, GitHubJob)`.
   - Run `python -m py_compile <file>` and remove the matching
     `__pycache__/coordinator_execution*.pyc` file.
   - Import the module in a fresh tool interpreter and confirm that the
     function source contains the tuple.
   - Keep a copy of the patched file near the launcher scripts for quick
     re-application after an upgrade.

4. **Add a pre-launch guard so an upgrade cannot silently revert the repair.**
   - A `uv tool upgrade` or a package reinstall replaces `site-packages` and
     removes local edits without a message.
   - Put a small guard script in the launcher. It checks the installed file
     for the old test with `grep` and applies the fix with `sed` when the old
     test is present. It then compiles the file and clears the bytecode.
   - Call the guard at the top of every launcher. If the failure family comes
     back after an upgrade, check the installed version and the module
     modification time first.

5. **Record the defect for the tool owner.**
   - The local repair is a workaround. Report the type-check mismatch between
     the admission path and the completion path, with the run-log signature.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Raised the quota read deadline (`--gh-timeout`) from 600 s to 14400 s | Expected the probe deadline to expire during a queue wait behind long agent jobs | The probe was not expiring: it returned valid facts and the item failed about one second later in the type check | Compare the probe claim time with the fail time first; a one-second gap points at the result consumer, not at a deadline |
| Lowered concurrency and adjusted the global rate and burst | Expected shared token-bucket starvation under concurrent lanes | The failure was deterministic for every `GitHubJob` after a passed probe, at any load | A deterministic fail after a successful probe needs a code-path check, not a throttle change |
| Treated the merged verdict as lost because the item failed closed | Relaunched to re-earn the review work | The review agent had already applied labels or pushed commits; the reconcile `GitHubJob` failed after the probe | Check the PR branch and labels before a relaunch; an item can deliver visible work and still fail closed |
| Applied the patch once and continued with new waves | Edited the installed package file once by hand | A later tool upgrade replaced the package and the failure returned in the next wave | Add a check-and-reapply guard to every launcher; verify the installed module version and time when the error returns |

## Results & Parameters

### Configuration

```python
# coordinator_execution.py, _complete_rate_budget
if (
    not isinstance(request, ct.JobRequest)
    or not isinstance(request.job, (AgentJob, GitHubJob))  # was: AgentJob
    or not result.ok
    or not isinstance(result.value, RateBudgetRead)
):
```

```bash
# ensure_patch.sh — call before each launch
MOD="<tool-env>/lib/python*/site-packages/hephaestus/automation/pipeline/coordinator_execution.py"
for file in $MOD; do
  if grep -q "not isinstance(request.job, AgentJob)" "$file"; then
    sed -i 's/not isinstance(request\.job, AgentJob)/not isinstance(request.job, (AgentJob, GitHubJob))/' "$file"
    python3 -m py_compile "$file"
    find "$(dirname "$file")/__pycache__" -name 'coordinator_execution*' -delete
  fi
done
```

### Expected Output

- Items with a passed quota probe move from the agent job to the next
  `GitHubJob` stage without `FAIL:quota read returned an invalid result`.
- After an upgrade, the guard script finds the old test and re-applies the
  repair before the first lane starts.
- A run log has no `quota read returned an invalid result` lines after the
  repair.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Hephaestus automation loop (tool) | Multi-wave run with `--rate-guard` against a public repository | verified-live: the failure reproduced in two development builds. The repair let `pr_review` and merge-stage items continue, and the guard re-applied the repair after a later upgrade. See [notes](hephaestus-rate-guard-quota-probe-github-job.notes.md). |

## References

- [Hephaestus automation loop branch sync and drive-green](hephaestus-automation-loop-branch-sync-drive-green.md)
- [Hephaestus loop unconfigured host operation](hephaestus-loop-unconfigured-host-operation.md)
- [GitHub shared token lockout rate limit diagnosis](github-shared-token-lockout-rate-limit-diagnosis.md)

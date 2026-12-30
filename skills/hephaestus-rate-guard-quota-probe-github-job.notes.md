---
name: hephaestus-rate-guard-quota-probe-github-job.notes
license: BSD-3-Clause
---

# Notes: Hephaestus Rate-Guard Quota Probe False Fail-Closed on GitHubJob

Supporting evidence for
[hephaestus-rate-guard-quota-probe-github-job](hephaestus-rate-guard-quota-probe-github-job.md).
All project identifiers are generalized. Module paths and class names are
mechanism anchors in the installed automation tool source.

## Mechanism anchors (automation tool source)

- `hephaestus/automation/pipeline/coordinator_execution.py` `_submit()`:
  every request that spends GitHub budget (`AgentJob` and `GitHubJob`) is
  saved to `item.payload["_pending_agent_request"]`, and a
  `GitHubJob(request=ReadRateBudgetRequest(monotonic() + gh_timeout),
  descr="read_rate_budget")` is submitted first.
- Same module, `_complete_rate_budget()`: after the probe job returns, it
  fails the item with `passed=False,
  reason="quota read returned an invalid result"` when the saved request is
  not a `JobRequest`, the job type is not accepted, the result is not ok, or
  the value is not a `RateBudgetRead`.
- The defect: the type test accepted `AgentJob` only while `_submit()`
  admitted both types. A pending `GitHubJob` therefore failed that test after
  its probe succeeded.
- `hephaestus/automation/pipeline_github_jobs.py` `_run_request()`:
  `ReadRateBudgetRequest()` calls `rate_limit_remaining(...)`, which returns
  valid facts or `None`. A `None` remaining value is still an ok
  `RateBudgetRead`, so a probe that cannot read quota does not produce this
  reason.

## Observed run-log signature

A `pr_review` item produced this order:

```text
HH:MM:SS worker_claim: ... item=...#<n> stage=pr_review job=AgentJob ... descr=review
HH:MM:SS worker_claim: ... item=...#<n> stage=pr_review job=GitHubJob ... descr=read_rate_budget
HH:MM:SS worker_claim: ... item=...#<n> stage=pr_review job=AgentJob ... descr=review
HH:MM:SS worker_claim: ... item=...#<n> stage=pr_review job=GitHubJob ... descr=read_rate_budget
HH:MM:SS pipeline.summary: ... item=...#<n> ... FAIL:quota read returned an invalid result
```

The second probe claim and the summary line were about one second apart.
The review agent had already finished and applied its result before the
second probe started.

## Evidence from the waves

- The failure reproduced on two development builds of the installed tool.
  The installed package source in both builds had the `AgentJob`-only test in
  `_complete_rate_budget()`.
- With the repair, the same stage sequences moved past the reconcile
  `GitHubJob`. Run logs after the repair contained no
  `quota read returned an invalid result` lines.
- The `--gh-timeout` increase from 600 s to 14400 s did not change the outcome.
  Probe-to-fail gaps stayed about one second.
- Changing concurrency and `--gh-global-rate`/`--gh-global-burst` did not
  change the outcome.
- A later tool upgrade (run by another process) replaced the package files.
  The next wave reproduced the same failure. A pre-launch guard script
  detected the old test with `grep` and re-applied the repair with `sed`
  before the launcher started the lanes. The guard also ran
  `python -m py_compile` and deleted the matching
  `__pycache__/coordinator_execution*` file.

## Related failure families (do not conflate)

- A comment-journal read that hits the REST API budget reports
  `GitHub API rate limit reached. Reset at epoch 0` and belongs to the REST
  quota family, not to this fail-closed reason.
- `rate_limit_remaining()` reads the `graphql` resource from
  `gh api rate_limit`. Check both the `core` and `graphql` values before you
  classify a quota error.
- `source_workspace_recovery_receipt_invalid` and
  `commit_push_refresh_invalid` are writer-boundary failures; see
  [hephaestus-automation-loop-branch-sync-drive-green](hephaestus-automation-loop-branch-sync-drive-green.md)
  and
  [hephaestus-interrupted-implementation-lane-recovery](hephaestus-interrupted-implementation-lane-recovery.md).

## Guard script used by the launchers

```bash
#!/bin/bash
# Re-apply the _complete_rate_budget GitHubJob repair if an upgrade reverted it.
MOD="<tool-env>/lib/python*/site-packages/hephaestus/automation/pipeline/coordinator_execution.py"
for file in $MOD; do
  if grep -q "not isinstance(request.job, AgentJob)" "$file" 2>/dev/null; then
    sed -i 's/not isinstance(request\.job, AgentJob)/not isinstance(request.job, (AgentJob, GitHubJob))/' "$file"
    python3 -m py_compile "$file"
    find "$(dirname "$file")/__pycache__" -name 'coordinator_execution*' -delete 2>/dev/null
  fi
done
```

## Verification limits

- The repair is a local edit of an installed package. A package upgrade
  replaces it unless the launcher runs the guard.
- The defect is a tool defect. A durable fix belongs in the tool source; the
  local repair only unblocks the run.

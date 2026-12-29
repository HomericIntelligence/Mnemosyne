---
name: automation-loop-random-model-pool-operation
license: BSD-3-Clause
description: "Operate an issue-automation loop whose planner, reviewer, implementer, and fallback models are drawn at random for each run from a pool of served deployments. Use when: (1) role models come from a provider catalog where a listed deployment can be down or cold, (2) the agent CLI can exit 0 even when the provider request fails, so an exit code cannot prove liveness, (3) a resumed item has an in-flight plan-review session whose bound reviewer model must stay stable, or (4) a run admitted zero items after a BLOCKED disposition swapped the issue's seeding label, or (5) a batch of agent spawns starts failing with a 'not in the current serving set' (or equivalent unserved-model) error while the catalog still lists the model as active, or (6) the catalog reports a status value for each entry, such as active or deprecated, and a spawn fails on an entry the catalog calls active while a sibling entry with a deprecated status works, or (7) a shared-gateway load slows a minimal probe beyond a fixed short timeout, so the model must get a load-sized timeout and bounded retries before it is excluded."
category: tooling
date: 2026-12-29
version: "1.3.0"
user-invocable: false
verification: verified-live
tags:
  - automation-loop
  - random-model-draw
  - model-pool
  - health-probe
  - exit-status
  - plan-review-session
  - session-pinning
  - session-reset
  - label-restore
  - seeding-labels
  - hephaestus-automation
  - opencode
  - probe-timeout
  - shared-gateway-load
---

# Random Model Pools for Automation Loops: Probe, Pin, Restore

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-10-24 |
| **Objective** | Run an issue-automation loop (planner, reviewer, implementer jobs) that draws each role's model at random per run, without the draw itself causing agent-job failures or lost review cycles. |
| **Outcome** | Operational. A planning item that had failed four relaunches mechanically reached a recorded GO verdict (3 review rounds, 62 minutes, 5 agent jobs) with a content-verified pool probe, a reset review session, and restored seeding labels. |
| **Verification** | verified-live: evidence comes from supervised live loop runs on a multi-item issue campaign against a self-hosted model gateway. See [notes](automation-loop-random-model-pool-operation.notes.md). |

## When to Use

- A runner draws the planner, reviewer, implementer, or fallback model at random for each run, instead of pinning a fixed model per role.
- The pool comes from a model catalog in which a listed entry can be unserved or cold.
- The agent CLI can exit with status 0 while the provider request failed, so an exit code cannot prove liveness.
- The loop resumes items stopped at a plan-review stage, where the review journal binds the reviewer tool and model.
- A BLOCKED disposition applies a blocked label to the issue, and the loop seeds its work list from a needs-work label.
- A batch of agent spawns partially or fully fails with an unserved-model error between spawns, while the catalog endpoint still reports the model as active.

## Verified Workflow

### Quick Reference

```bash
# Liveness = expected token in the output. Never the exit code.
# Size the timeout to the current load and retry a timeout before exclusion.
PROBE_TIMEOUT=600   # shared-gateway load; 75 is enough when lightly loaded
probe() { timeout "$PROBE_TIMEOUT" <agent-cli> run --model "<provider>/$1" \
  "Reply with exactly: OK" 2>&1 | grep -q OK; }
probe_retry() { local i; for i in 1 2 3; do probe "$1" && return 0; done; return 1; }
POOL=(); for m in model-a model-b model-c; do
  probe_retry "$m" && POOL+=("$m") || echo "EXCLUDED: $m"; done
# Draw every role (planner, implementer, reviewer, fallback) from POOL only.
# If POOL has fewer entries than roles, allow repeats.

# An item that resumes at the plan-review stage:
#   - keep the bound reviewer model for that item's reviewer slot, OR
#   - relaunch with --reset-plan-review-session (fresh cycle; the plan survives).

# Recovery after BLOCKED:review-session-lost:
gh issue edit <n> --remove-label state:plan-blocked --add-label state:needs-plan
```

### Suggested Approach

1. Probe each candidate by output content before the draw. A catalog listing is not liveness: one observed deployment answered every request with `No worker available` while the agent CLI still exited 0. Launch a minimal reply probe with a timeout and require the expected token in the output. Apply the same rule to every health check around the loop: judge by output, never by exit status.
   Size the probe timeout to the current response latency, and retry a timeout a small number of times. Under shared-gateway load, a minimal reply probe took 3–5 minutes; a fixed 75 s timeout expires first and excludes a live model. A timeout is a budget miss, not proof that the model is unserved. Use a longer per-attempt timeout, for example 600 s, with up to three attempts before you exclude the candidate.
2. Keep a review session's reviewer model stable across runs. The review journal fail-closes on a reviewer tool or model change (`review-session-lost`), so a random re-draw almost always breaks a resumed plan-review item. Either constrain that item's reviewer slot to the model recorded in its review record, or pass `--reset-plan-review-session` to start a fresh cycle. Prefer reset at round 0, or when the bound model has left the allowed pool; prefer pinning when the item has review rounds whose NOGO citations the amend cycle must keep.
3. Restore seeding labels after a `BLOCKED:review-session-lost`. The fail-closed path replaces the item's `state:needs-plan` label with `state:plan-blocked`, and the loop seeds candidates from the needs-plan label — the next run then admits zero items and exits cleanly with no jobs, a silent no-op that reads as success in the summary. Remove the blocked label and re-add the needs-plan label together with the reset or pin.
4. Probe the fallback role too. An unprobed fallback fails at the same stage as an unprobed primary, only later in the run, after more agent time is spent.
5. Do not read the catalog as evidence of current serving. Treat a probe as valid only for the moment it ran. The serving set can change between two spawns in the same batch: one spawn succeeds and the next identical spawn fails with a not-in-the-serving-set error, while the catalog still reports the model as active. On that error, probe the preferred model and each policy-allowed fallback again, then re-spawn the failed items on a probed-live model and record the substitution. Do not drop the failed items from the batch: a partial batch that is not re-spawned silently shrinks the work.

6. Treat a catalog status value as neither liveness nor an exclusion order. An active status does not prove that the deployment serves a request, and a deprecated status does not prove that it does not. The two values can invert the real serving set: observed in one session, an entry marked active was unserved and every spawn on it died before its first tool call, while an entry marked deprecated answered a probe and ran the work. Probe each candidate by output and rank the probed pool by what served, not by what the status says. Do not conclude that a working deprecated entry is a mistake to correct. Read a status value as a compatibility warning about future availability, and report it separately from a probe result.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Trust the catalog and exit code | Treated a catalog-listed deployment as drawable; the agent CLI exited 0 on probe-shaped requests | The deployment was down; the CLI prints the provider error and exits 0. The drawn reviewer died with `reviewer error retries exhausted` after real agent jobs had run (≈90 s, 3 jobs) | Require the expected token in probe output; exit status is not a probe signal |
| Fresh draw into a live review | Re-drew all roles on a relaunch; the resumed plan-review item received a different reviewer than its session record | The journal fail-closed with `review-session-lost: reviewer tool or model changed` and the run BLOCKED in under a minute with zero agent jobs. A parallel run without the reset flag reproduced the same block | Pin the reviewer slot to the session's bound model, or relaunch with `--reset-plan-review-session` |
| Re-spawn after the first good probe | Ran a batch of independent agent spawns on one model that had just probed live; three of four later spawns failed with a not-in-the-serving-set error | The serving set changed inside the batch; the catalog still reported the model as active, and the harness has no automatic fallback, so the failures surfaced only as per-spawn errors | Re-probe on that error class and re-spawn the failed items on a policy-allowed live model; never treat a catalog listing as current serving |
| Draw from the catalog by status value | Ranked candidates by the catalog status field and dispatched a four-lane batch to entries marked active | All four spawns failed at admission with an unserved-model error and ran zero work, while an entry marked deprecated answered a probe and completed the work | Probe for liveness before the draw; a status value orders future availability, not current serving, and can invert the real order |
| Relaunch without label restore | Reran the loop after the BLOCKED disposition | The block had swapped `state:needs-plan` for `state:plan-blocked`; seeding selects on the needs-plan label, so the run admitted zero items and exited in seconds with no error | Restore the seeding label as part of the reset, before the next run |
| Use a fixed short probe timeout under load | Kept a 75 s probe timeout during shared-gateway load | A minimal reply probe took 3–5 minutes under that load, so the timeout expires before a live model can answer | Size the timeout to the current latency and retry a timeout; a timeout is a budget miss, not proof that the model is unserved |

## Results & Parameters

### Configuration

```yaml
pool_probe:
  prompt: "Reply with exactly: OK"
  success: expected token in combined output
  timeout_seconds: 75          # 45–90 observed range when lightly loaded
  timeout_seconds_loaded: 600  # 3–5 min observed under shared-gateway load
  attempts_before_exclude: 3   # retry a timeout before exclusion
  draw: every role from the probed pool; allow repeats when pool < roles
  catalog_status: evidence of future availability only; never a draw filter
  rank_by: probed output, then policy
review_session:
  pin_rule: constrain the resumed item's reviewer slot to the bound model
  reset_flag: --reset-plan-review-session   # fresh cycle; published plan is kept
  prefer_reset_when: round 0, or bound model removed from the allowed pool
  prefer_pin_when: review rounds exist whose citations the amend cycle needs
labels:
  after_blocked: remove state:plan-blocked, add state:needs-plan
```

### Expected Output

- The run header classifies each candidate (`probe OK` / `EXCLUDED`) before the draw and records each role's drawn model.
- No role is drawn from the catalog status value alone. A candidate that probed OK is used even when the catalog calls it deprecated, and the status difference is reported apart from the probe result.
- A reset plan-review starts at round 0 with a fresh session id; NOGO rounds cite code locations; a GO applies the done label to the issue.
- A restored item is admitted by the next run instead of a zero-item summary.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| Issue-automation loop with a self-hosted model gateway | Seven supervised relaunches of one planning item behind a randomly drawn two-model pool: four mechanical failures (session mismatch, lost seeding label, dead deployment, operator interrupt), then GO after three review rounds | [notes.md](automation-loop-random-model-pool-operation.notes.md) |
| Issue-automation launch preflight on a shared gateway | Shared-gateway load; minimal reply probe latency 3–5 minutes; preflight uses 600 s per attempt and three attempts | [notes.md](automation-loop-random-model-pool-operation.notes.md) |

## References

- [hephaestus-loop-unconfigured-host-operation](hephaestus-loop-unconfigured-host-operation.md) — canonical layered repair table for the same loop family, including the general probe-before-choosing rule and the session-reset plus label-restore repair; this skill adds the preventive policy for randomly drawn pools.
- [automation-plan-review-journal-bounded-liveness](automation-plan-review-journal-bounded-liveness.md) — review-cycle mechanics (canonical plan/review comments, amendment handling) behind the pin-or-reset decision.

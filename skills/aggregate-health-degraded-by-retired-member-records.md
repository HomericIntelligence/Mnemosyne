---
name: aggregate-health-degraded-by-retired-member-records
license: BSD-3-Clause
description: "Diagnose an aggregate health or telemetry state that stays degraded while every live member reports healthy, and fix the aggregation so state answers from live members only. Use when: (1) an aggregate health, readiness, or status field reports stale or degraded but all live members report fresh, (2) the degraded aggregate carries no failure cause (null last failure) while every live member reports healthy with a recent last-success attestation, (3) a member process crashed and was replaced and the degradation persisted afterwards, (4) you design an aggregator that merges per-member records into one state, (5) a whole group reads down or stale because one live but quiet member has an old timestamp, or (6) you consider restarting a whole component to clear a persistent degradation warning."
category: debugging
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags: [health-aggregation, telemetry, aggregate-state, degraded-state, dead-worker, stale-record, retired-member, live-members-only, missing-members, monotonic-counters, observability, worst-state]
---

# Aggregate Health Degraded by Retired Member Records

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Diagnose and fix an aggregate health or telemetry state that stays degraded while every live member is healthy, without masking a genuinely absent member. |
| **Outcome** | Operational. A multi-worker gateway health route reported a stale key-cache sync state for the lifetime of one generation while every live worker was fresh. Records of dead workers, kept in the parent aggregator and re-emitted each cycle with a forced stale state, poisoned the aggregate. The fix made the aggregate answer from live members only; a genuinely absent member now surfaces through an explicit missing-member count. |

## When to Use

- An aggregate health, readiness, or status field reports a degraded state (`stale`, `degraded`, `failing`) but every live member reports healthy.
- The degraded aggregate carries no failure cause — no error code and no last failure — while every live member reports healthy with a recent last-success attestation rather than an empty or stale one.
- Requests keep being admitted while the aggregate reports degraded.
- A member process crashed or was stopped and a supervisor replaced it inside the same generation, and the degradation started or persisted after that.
- You are about to restart the whole component, roll back a release, or page an operator to clear a persistent degradation warning.
- You design an aggregator that merges per-member telemetry or registry records into one state.
- A status card shows a whole group as down or stale while most members report, because the group's observation time is the oldest member time (`min(last_seen)`) over a lookback window.

## Verified Workflow

### Quick Reference

```bash
# 1. Read the aggregate record and its cause fields.
jq '{state, last_failure, last_success, missing_members}' aggregate-record.json

# 2. List member records whose owning process is gone.
# Member files are named member-telemetry-worker-<pid>.json.
for f in member-telemetry-worker-*.json; do
  pid=$(printf '%s' "$f" | sed -E 's/.*worker-([0-9]+)\.json/\1/')
  kill -0 "$pid" 2>/dev/null || echo "retired member record: $f (mtime $(stat -c %y "$f"))"
done

# 3. Compare one live member's own state against the aggregate.
jq '.key_sync.state' member-telemetry-worker-<live-pid>.json
```

### Suggested Approach

1. Treat the contradiction as evidence about the aggregation layer, not the members. A degraded aggregate with a null failure cause and healthy members cannot come from a member's own loop; a member failure always leaves a cause on that member.
2. Find the aggregate source: the file or computed view that merges per-member records. A health route can read a parent-published aggregate instead of each member's own state. Read the aggregation code before you blame any member.
3. Compare states member by member. If every live member is healthy and the aggregate is degraded, the degradation is inherited from a record that does not belong to a live member.
4. Enumerate retired member records. Check the liveness of each record's process ID; do not infer it from file age alone. Records whose mtime stopped updating while the aggregate keeps being written confirm retention.
5. Read the retention path in the aggregator. Three design points create the poisoning:
   - the aggregator keeps each departed member's last record in memory and re-emits it every cycle;
   - the retirement transform stamps a degraded state on the retained record;
   - the state computation takes the worst state across all records, including retained ones.
   Deleting the on-disk files does not fix this: the in-memory retention re-emits the record every cycle. Trace the emission path, not only the files.
6. Fix the aggregation with three rules:
   - the aggregate state answers for live members only;
   - retained records contribute monotonic counters only (cumulative totals stay monotonic; gauges that die with the process go to zero);
   - absence surfaces through an explicit missing-member count: `missing_members = max(0, expected_members - live_members)`, where expected_members is the configured member count.
7. Mark retired records explicitly in memory so the live/retired split does not depend on list order. Keep the marker off disk: member files are written by the members, and the aggregate payload uses a fixed key set.
8. Verify with two behavior tests:
   - healthy live members plus one retired record: aggregate healthy, ready true, `missing_members` zero, and the rejection or error totals include the retired record's final counter;
   - live members below the expected count: aggregate degraded, ready false, `missing_members` equals expected minus live.
9. Do not drop the retained counters to fix the state. Monotonic totals are an observability contract; dropping them breaks trend lines and alert history.
10. Check the designed states before you blame them. A follower that waits for an explicit handover, or a member that reports a planned transition state, can look degraded and be correct. Read the rule that owns the state before you file it as a fault.

### Quiet members are not retired members

A member can be registered and simply send nothing for a while, for example after a scale-down. Keep group liveness and member staleness apart:

1. Take the group observation time from the newest member (`max(last_seen)`), so the group is down only when no member of a required source is fresh.
2. Count only fresh member rows in sums, maxima, and flags, so that old values do not show as current.
3. Count the stale rows and show the group as degraded with that reason. Never show it as good while a member is stale.
4. Test a fresh member with a quiet one, and a group with only quiet members.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Blame the visible degraded-looking subsystem | Chased a follower authority that reported `waiting_for_handover` as the cause of the stale health answer | The follower state was the designed steady state under its staging rule; the authority was healthy with zero consecutive failures | Read the rule that owns a state before calling it a fault; a designed state and a bug can appear together |
| Prune the retired member files | Planned to delete the dead members' telemetry files as the fix | The aggregator re-emits retained records from its in-memory store every cycle; the files are only the input, so the degraded state returned immediately | Trace the emission path end to end; file cleanup is hygiene, not the state fix |
| Use the oldest member time as the group time | Read group freshness from `min(last_seen)` across the lookback window | One quiet member marked the whole group down until it left the window | Use the newest time for liveness and a separate stale count for degradation |
| Keep one degraded state per record | Left the forced stale state on retained records and filtered it at read time | Every reader of the aggregate would need the same filter; one missed reader keeps the false alarm | Fix the state at the single aggregation seam, where live and retired records split |

## Results & Parameters

### Configuration

```text
expected_members: configured worker/member count   # the pool size, not the record count
live_members:     records whose owning process is alive
missing_members:  max(0, expected_members - live_members)
state_source:     live member records only
retained_source:  counters only (sum of final totals; gauges zeroed)
```

### Expected Output

- A fully staffed pool with retired records reports the live members' state and `missing_members: 0`. The degradation warning stops for the generation lifetime.
- A genuinely absent member (live below expected) reports the degraded state with `missing_members > 0`. Absence is unmasked: counting all records, including retained ones, against the expected count hides a short pool.
- Cumulative rejection or error totals never decrease when a member dies; per-member gauges go to zero with the member.

### Verification

Run the two behavior tests from step 8 at the aggregation function level. On the live system, confirm the aggregate record and the health route agree after one aggregate cycle, and that member records keep updating their own files.
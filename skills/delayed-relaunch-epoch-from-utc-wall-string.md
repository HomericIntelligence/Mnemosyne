---
name: delayed-relaunch-epoch-from-utc-wall-string
description: "Arm a delayed relaunch or scheduled job from a UTC wall-clock string and reject a target that is not in the future. Use when: (1) a launcher must wait until a specified UTC time before it starts an automation loop or job, (2) the fire time is stored or written as an absolute epoch value, (3) a wait loop compares the current clock with a target and the target may be in the past, (4) an operator requests a pause of N hours and then a restart, or (5) a scheduled job started immediately or earlier than its requested time."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags: [scheduler, delayed-launch, epoch, utc, wall-clock, automation-loop, immediate-fire, relaunch, timer]
---

# Delayed Relaunch: Compute the Fire Epoch From a UTC Wall String

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Arm a delayed relaunch or scheduled job so the fire time is correct and a wrong target cannot start the work early. |
| **Outcome** | Operational. A hand-written epoch literal pointed to an earlier date. The wait loop exited at once and the automation loop started immediately. The loop stopped cleanly with zero agent jobs, its durable state was disposed, and the launcher was changed to compute the target from a UTC wall string and cross-check the conversion. |

## When to Use

- A launcher or script waits until a specified UTC time before it starts an automation loop or another job.
- The fire time is stored, copied, or written by hand as an absolute epoch number.
- A wait loop compares the current epoch with a target, so a target in the past exits the loop without waiting.
- An operator requests "pause N hours and restart" or "continue at <UTC time>".
- A scheduled job started at once, or earlier than the time it was given.

## Verified Workflow

### Quick Reference

```bash
# Keep the target as a UTC wall-clock string. Convert it at arm time.
TARGET_AT="2026-10-20 09:34:47 UTC"
TARGET_EPOCH=$(date -u -d "$TARGET_AT" +%s) || { echo "bad target string"; exit 2; }
NOW=$(date -u +%s)
if [ "$TARGET_EPOCH" -le "$NOW" ]; then
  echo "target is not in the future: $TARGET_AT ($TARGET_EPOCH <= $NOW)" >&2
  exit 2
fi
printf 'armed: target=%s epoch=%s remaining=%ss\n' "$TARGET_AT" "$TARGET_EPOCH" "$((TARGET_EPOCH - NOW))"

# Cross-check the conversion with a second tool and a readback before you arm.
python3 -c 'import sys, datetime
print(int(datetime.datetime.strptime(sys.argv[1], "%Y-%m-%d %H:%M:%S UTC")
          .replace(tzinfo=datetime.timezone.utc).timestamp()))' "$TARGET_AT"
date -u -d "@$TARGET_EPOCH"

# Wait with a heartbeat, then run the guarded relaunch.
while [ "$(date -u +%s)" -lt "$TARGET_EPOCH" ]; do
  sleep 300
  echo "$(date -Is) remaining=$(( (TARGET_EPOCH - $(date -u +%s)) / 60 ))m" >> scheduler.log
done
```

### Suggested Approach

1. Keep the fire time as a UTC wall-clock string. Do not type an epoch literal by hand. A literal can point at the wrong month or year, and no reader can see the error.
2. Convert the string at arm time with `date -u -d "$TARGET_AT" +%s`. If the conversion fails, exit with an error and arm nothing.
3. Cross-check the epoch with a second conversion (for example Python) and a readback (`date -u -d "@$TARGET_EPOCH"`). The readback must print the wall time you requested.
4. Require the target to be in the future before you enter the wait loop. When the condition is already false, the loop exits at once and the code after it starts the job now. Fail with an error instead.
5. Write the resolved wall time, the epoch, and the remaining time to the log at arm time. Keep a heartbeat line during the wait. A silent timer cannot be separated from a host that ended the detached process.
6. When a wrong target starts the job at once, stop the job and dispose of its durable records and lanes before you re-arm. An early start leaves state that the next launch must reconcile.
7. When the target time arrives, re-check the live state before the launch: no other loop or sibling job is running, and the shared intake or directory is free.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Hand-written epoch literal | The launcher contained the target epoch as a typed number. | The literal pointed at an earlier date, months in the past. The wait condition was false at once, so the automation loop started immediately. | Keep the target as a UTC wall string and compute the epoch at arm time. |
| Wait loop without a future check | The script compared the current epoch with the target in a `while` loop and ran the job after the loop. | A past target made the loop body run zero times, and the script started the job on the same path. | Reject a past target with an error before the loop. |
| Conversion without a readback | The target was converted once and logged as a number only. | A wrong value has no visible wall time to compare against; the error appears only when the job starts. | Print the epoch, cross-check it with a second tool, and read it back to the requested wall time. |

## Results & Parameters

### Configuration

```yaml
fire_time:
  input_form: UTC wall-clock string        # "YYYY-MM-DD HH:MM:SS UTC"
  conversion: date -u -d "$TARGET_AT" +%s
  cross_check: second conversion plus `date -u -d @<epoch>` readback
  guard: require target_epoch > now before the wait loop
wait:
  sleep_interval_s: 300
  heartbeat_log: timestamped line with remaining minutes
after_fire:
  pre_launch_recheck: no other loop or job is running; shared intake is free
  early_fire_cleanup: stop the job, dispose durable records and lanes, then re-arm
```

### Expected Output

- At arm time the log shows the requested UTC wall time, its epoch, and the remaining time; the target is in the future.
- The wait loop sleeps until the target and writes one heartbeat line per interval.
- A wrong target string or a target in the past fails fast with a message and starts no job.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Self-hosted issue-automation loop and delayed relaunch script | A delayed relaunch was armed for a UTC fire time. The first epoch literal was in the past and fired the loop at once. The loop stopped cleanly with zero agent jobs, the durable state was disposed, and the launcher was changed to compute the target from a UTC wall string and cross-check it (2026-10-19) | Verified: immediate fire from the wrong literal; corrected conversion accepted the future target; the delayed relaunch fired at the target time |

## References

- [detached-launch-survives-harness-restart](detached-launch-survives-harness-restart.md) — keep the job alive apart from the harness process.
- [delayed-operator-request-reverify-unit-and-effect](delayed-operator-request-reverify-unit-and-effect.md) — re-verify unit and live state for a delayed operator request.

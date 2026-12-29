---
name: subprocess-test-fixture-trap-order-and-child-env
description: "Diagnose and repair a subprocess behavior test whose fake child service must ignore a termination signal while a wrapper stops and reaps it. Use when: (1) a kill-and-reap test reaches a short fixture deadline and leaves captured pipes open, (2) the test harness exits early with an empty path variable before cleanup, (3) the fake service writes its PID or readiness marker before it installs its signal trap, or (4) the child process does not receive a path that the harness set only as a plain shell variable."
category: testing
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - testing
  - subprocess
  - fixture
  - signal-trap
  - readiness-marker
  - environment-inheritance
  - deadline
  - process-cleanup
  - kill-and-reap
  - bash
---

# Subprocess Fixture Trap Order and Child Environment

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Repair a subprocess behavior test whose fake child service races signal delivery and does not receive its readiness path, without weakening the strict cleanup assertions or the short deadline. |
| **Outcome** | Operational. Two parameterized kill-and-reap cases failed at a three-second deadline with an early shell exit and an empty path variable. Installing the TERM trap before the PID readiness write and passing the path through the spawned process environment restored both cases with the deadline and assertions unchanged. |
| **Verification** | Verified in a hosted nightly run and in the repair pull request: both parameterized cases passed after the fixture-only change; the strict wait, child-absence probe, and KILL-escalation assertion stayed the same. |

## When to Use

- A behavior test runs a rendered wrapper or supervisor that must stop and reap a fake child service. The fake child ignores TERM and writes its PID file as readiness evidence.
- The test reaches a short subprocess deadline. A trace shows an early shell exit and an empty path variable before cleanup. Captured pipes stay open because the child service keeps running.
- The fake service script writes its PID or readiness marker before it installs its signal disposition.
- The path that the child reads is set only as a plain shell variable in the test harness script, not in the environment of the spawned process.

## Verified Workflow

### Quick Reference

```bash
# Cause A: install the signal disposition before the readiness marker.
#!/bin/bash
trap '' TERM
printf '%s\n' "$$" > "$CHILD_PID_FILE"

# Cause B: pass the path in the spawned process environment, not in a plain shell assignment.
subprocess.run(
    ["bash", "-c", script],
    env={**os.environ, "CHILD_PID_FILE": str(pid_file)},
    timeout=3,
)
```

```text
deadline failure + exit status 2 + empty path variable + live child holding pipes
  -> check trap order and environment inheritance in the fixture
  -> keep the deadline and every strict kill/reap assertion
```

### Suggested Approach

1. **Classify the failure from its trace before you change any bound.** A short deadline expires while the parent waits for a readiness file: `[ -s "$PID_FILE" ] || exit 2` or a similar guard. The parent shell exits with status 2. The child service stays alive and holds the captured output pipes open until the deadline. This signature belongs to fixture readiness, not slow work.
2. **Install the signal disposition before the readiness marker.** A fake service that must ignore TERM installs its trap first, then writes the PID or readiness file. If the marker appears first, the stop sequence can send TERM after the marker is observed but before the trap is installed. The service then takes the default disposition and dies before the wrapper escalates to KILL, so the strict cleanup path never runs.
3. **Deliver the child path through the process environment.** A plain assignment in the harness shell is not inherited by child processes. Put the path in the `env` mapping of the subprocess call, or export it in the shell that starts the child. If the child accepts an explicit positional interface, pass the path as an argument instead (see the linked skill on generated children). Verify that the child sees the value; an empty value fails its redirection and no readiness file appears.
4. **Change only the fixture defect.** Keep the short timeout and every strict assertion: the KILL-escalation outcome, the reaped outcome, the strict wait, and the child-absence probe. Do not raise the deadline or weaken an assertion to make the test pass. The short deadline is the regression guard that exposes this class of race.
5. **Prove both parameterized service cases.** Record the base failure and the candidate pass for each parameterized case. If the repository holds exact test entries in a temporary skip or quarantine manifest, remove only those entries after hosted pass evidence exists.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | ------------- | -------------- |
| Record the cases in a temporary skip or quarantine manifest | The two parameterized cases exceeded the deadline, and the manifest listed their exact node IDs while the cause was unknown | A skip does not show that the cleanup behavior works; the behavior gate stayed absent, and a skip is not a passing result | Use a skip only as an operator-approved temporary bound. Diagnose the fixture cause and restore the exact entries after hosted pass evidence |
| Set the child path as a plain shell variable in the harness | The generated harness script assigned the PID-file path before it started the wrapper | Child processes inherit only exported variables. The fake service saw an empty path, its redirection failed, the readiness file never appeared, the parent exited with status 2, and the live child held pipes to the deadline | Pass a child path through the subprocess `env` mapping or an export, and verify the child receives it |
| Write the PID readiness marker before installing the TERM trap | The fake service wrote its PID file first and ran `trap '' TERM` after it | TERM can arrive after the parent observes readiness and before the trap installs. The service then uses the default disposition and can die before the KILL-escalation check | Install the signal disposition before readiness is visible to the parent |

## Results & Parameters

### Configuration

```yaml
fixture_fix:
  trap_before_readiness: true
  readiness_marker: write after the trap installs
  child_path_handoff: subprocess env mapping or export
  keep_deadline: true
  keep_assertions:
    - strict wait
    - KILL escalation and reaped outcome
    - child absence probe
```

```text
Failure signature: deadline expired; parent exit status 2; empty path variable; child alive and holding pipes.
Root checks: trap order in the fake service; inheritance of the path in the spawned process environment.
```

### Expected Output

- The readiness file becomes non-empty before the wait budget ends, so the parent passes the readiness guard.
- The child ignores TERM until the wrapper escalates. The KILL-escalation and reaped outcome assertions match.
- Both parameterized cases pass under the original short deadline. The strict cleanup checks are unchanged.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An internal service repository | Two parameterized subprocess cleanup cases, 2026-10 | A fixture-only repair changed the trap order and moved the path into the subprocess environment. Both cases passed in hosted nightly JUnit records at two commits. See [notes](subprocess-test-fixture-trap-order-and-child-env.notes.md). |

## References

- [concurrency-and-process-reliability-patterns.md](concurrency-and-process-reliability-patterns.md) — process cleanup, deadlines, and signal handling
- [testing-integration-fake-binary-on-path.md](testing-integration-fake-binary-on-path.md) — fake executables and subprocess environment tests
- [generated-child-explicit-args-not-environment.md](generated-child-explicit-args-not-environment.md) — prefer explicit positional arguments when the child interface accepts them
- [bash-trap-process-group-tree-kill.md](bash-trap-process-group-tree-kill.md) — signal traps and process-group cleanup

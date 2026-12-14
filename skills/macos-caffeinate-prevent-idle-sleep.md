---
name: macos-caffeinate-prevent-idle-sleep
description: "Prevent idle sleep on a Mac workstation for the duration of one task. Use when background agents, builds, or downloads must keep running, or when the screen saver should stay visible without the system going to sleep. Prefer this over changing global power settings, and never close the laptop lid."
category: tooling
date: 2026-12-14
version: "1.0.0"
user-invocable: false
tags:
  - macOS
  - caffeinate
  - sleep-prevention
  - power-management
  - background-tasks
  - screen-saver
---

# Prevent macOS Idle Sleep While Background Work Runs

## Overview

| Field | Value |
| ------ | ----- |
| **Date** | 2026-12-14 |
| **Objective** | Keep the system and, if needed, the display awake for exactly the period background work needs. Do not change persistent power settings. |
| **Outcome** | A scoped, reversible method for every durable use case. Screen saver stays visible when required. |
| **Verification** | verified-local: assertion types and timed release were checked on macOS 26 with `pmset -g assertions`. See [notes](macos-caffeinate-prevent-idle-sleep.notes.md). |

## When to Use

- Background agents, builds, or downloads must keep running while the machine sits unattended.
- The user wants the screen saver on, but the system must not go to sleep.
- A GUI tool or CLI process must stay on an idle machine longer than the battery or power-adapter idle timers allow.
- The requirement is temporary: no global power settings or system preferences changes.

## Verified Workflow

### Quick Reference

Keep the system awake while agents run:

```bash
caffeinate -i
```

Keep the system and the display awake so a screen saver stays visible, and start it without declaring user activity:

```bash
caffeinate -di
```

Keep the machine awake for a bounded time, for example 8 hours:

```bash
caffeinate -di -t 28800
```

Scope the assertion to an already-running CLI process:

```bash
pgrep -x opencode
caffeinate -i -w <PID>
```

Launch a key command under the assertion so the two end together:

```bash
caffeinate -i ./run-long-build.sh
```

### Suggested Approach

1. Always prefer a scoped assertion to a global setting change:
   - use `-t <seconds>` for a bounded duration,
   - prefix the command (`caffeinate -i <command>`) or use `-w <PID>` so the assertion ends with the work.
2. Use `-i` alone when the display may turn off; the screensaver or display sleep does not stop the system running.
3. Add `-d` when the display must stay on. Do not use `-u`: it declares the machine active, which prevents the screen saver from starting.
4. Use `-s` only on AC power; it adds no value on battery.
5. Keep the laptop lid open unless you use clamshell mode with external power and an external display.
6. Stop a running `caffeinate` with Ctrl+C or by allowing its `-t` timer to fire. Leave no stray process behind.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Global change | Disable sleep via system settings | Changes persistent machine behavior for a temporary need; battery drain and loss of unattended work are likely. | Use `caffeinate` to bound the change to the task. |
| Declare activity | Add `-u` to the command | Declares the user active and stops the `idleTime` timer, so the screen saver never appears. | Use `-di` only when the screen saver must be visible. |
| Close the lid | `caffeinate -i` with the laptop closed | macOS sleeps on lid close regardless of the assertion unless external power and an external display are attached. | Keep the lid open, or use clamshell mode properly. |

## Results & Parameters

### Configuration

Command forms for the two key decisions:

```bash
# System awake, display may sleep — the default choice for unattended agents
caffeinate -i

# Screen saver on and visible, system awake — no user activity declared
caffeinate -di
```

### Expected Output

While the assertion is active, `pmset -g assertions` shows an entry for the PID with a `PreventUserIdleSystemSleep` (and, with `-d`, a `PreventUserIdleDisplaySleep`) line. After the `-t` timeout expires, the entry disappears and the count returns to the pre-assertion baseline.

## Verified On

| Platform | Context | Details |
| -------- | ------- | ------- |
| macOS 26.7.3 / Darwin 25.6.0 | Live terminal check | Ran `caffeinate -i -t 4`, re-ran with `-di -t 4`, and read `pmset -g assertions` before and 60 seconds after. See [notes.md](macos-caffeinate-prevent-idle-sleep.notes.md). |

## References

- macOS man page `caffeinate` — assertions for system, display, disk and the `-w`/`-t` mechanics.
- Related skills: none; this is the only macOS sleep-prevention entry in the corpus.

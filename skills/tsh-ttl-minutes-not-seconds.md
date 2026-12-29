---
name: tsh-ttl-minutes-not-seconds
description: "Set a correct Teleport tsh session lifetime from a seconds value, and read a repeated drop at the cap cadence as a silent role TTL clamp. Use when scripting tsh, building a ProxyCommand, adding a --ttl option to tunnel tooling, or diagnosing cadence-based forward drops."
category: tooling
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags: [teleport, tsh, ttl, certificate, proxycommand, ssh, units, duration, clamp, cadence, forward-drop]
---
# tsh --ttl Takes Minutes, Not Seconds or Duration Strings; the Cluster Can Clamp the Request to the Role Cap

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Request the intended Teleport session (certificate) lifetime from tooling that stores the value in seconds, and recognize a silent role-TTL clamp from the drop cadence |
| **Outcome** | The tooling converts seconds to whole minutes at one shared seam, passes a bare integer to `tsh --ttl`, degrades safely on a bad value, and treats a repeated drop cadence that matches the role cap as a clamp, not a network fault |
| **Verification** | verified-local |

## When to Use

- A script or generated ssh `ProxyCommand` passes a lifetime to the `tsh --ttl` global flag or to a subcommand form such as `tsh proxy ssh --ttl`.
- A tool stores the lifetime as seconds (for example, 3 days = 259200) and must translate it for tsh.
- A tsh command rejects a value such as `72h` with a usage error, or sessions live far longer than intended.
- A tunneled forward drops repeatedly at a steady interval that matches the cluster role `max_session_ttl` cap (for example, ~12.3 h apart across several days), while other tsh sessions survive longer.

## Verified Workflow

### Quick Reference

```bash
# tsh --ttl takes a bare integer that means MINUTES.
# 3 days = 259200 seconds = 4320 minutes.
tsh proxy ssh --cluster=CLUSTER --proxy=PROXY:443 --ttl=4320 '%r@%h:%p'
```

### Suggested Approach

1. Convert the seconds value to whole minutes: `minutes = seconds / 60`
   (integer division; clamp to at least 1 for a positive value). Pass only
   the bare integer; tsh rejects duration strings such as `72h` at flag
   parse, before any connection.
2. Put the conversion in one seam that every tsh invocation shares, such
   as one ProxyCommand builder, not at each call site. A generated
   ssh-config block then carries the same value for plain ssh sessions.
3. Canonicalize the stored value before shell arithmetic: reject the
   empty value, non-digits, leading zeros (bash turns them into octal
   math), and values wider than the shell integer. On any miss, fall back
   to a documented default instead of computing a wrong lifetime.
4. Expect the cluster to clamp the request to the role maximum
   (`max_session_ttl`). A request above the cap does not error; it gets
   the cap (for example, a 4320-minute request returned sessions that
   ended ~12.3 h later). This is the *reliable* clamp symptom; some
   clients print no clamp warning at all.
5. Do not request a session lifetime longer than the role cap in long-lived
   tunnel tooling. The clamp silently shortens such sessions to the cap,
   so the drop pattern — same interval, every cycle, independent of the
   requested value — looks like a network fault and is not. Prefer the
   default (no `--ttl`): the profile certificate then carries the session,
   and the session survives past the cap and across profile renewals.
6. Treat an older tsh client that lacks the flag as a loud failure: it
   prints a usage error on connect. That is recoverable by lowering or
   removing the value, so no capability probe is needed before emission.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Attempt 1 | Pass a duration string: `--ttl=72h`. | tsh flag parsing rejects it with a usage error before any connection. | The help text "Minutes to live for a session" is literal; only a bare integer parses. |
| Attempt 2 | Pass the seconds value directly: `--ttl=259200` for 3 days. | tsh reads the number as minutes, so the request meant 180 days. | Convert seconds to minutes at the single seam that builds tsh commands. |
| Attempt 3 | Force base 10 with `$((10#VALUE / 60))` to fix leading zeros. | `10#` fixes the base but not the width: a 20-digit value still wraps modulo the 64-bit integer. | Canonicalize with a case pattern that rejects leading zeros and 8-or-more-digit values before any arithmetic. |
| Attempt 4 | Treat a repeated ~12 h forward drop as a network fault and re-arm the tunnel each cycle. | The drop kept returning on a steady cap cadence while non-`--ttl` sessions survived; network flapping would not hold a fixed interval. | Match the drop cadence to the role `max_session_ttl` cap. Remove the over-cap request; the profile certificate then carries the session. |

## Results & Parameters

### Configuration

```bash
# Flag-parse probe: the rejected format errors before any connection.
tsh --ttl=4320 version     # accepted; bare integer minutes
tsh --ttl=72h version      # usage error
```

### Expected Output

- The emitted ProxyCommand carries `--ttl=<minutes>`, for example
  `--ttl=4320` for a 3-day value.
- New ssh invocations that read a generated ssh-config block pick up the
  flag; sessions that already resolved their ProxyCommand keep the old
  value until they restart.
- An over-cap request yields sessions that end at the cap with no client
  warning: the evidence is the steady drop cadence in the watcher or
  repair log, not an error message.
- Removing the over-cap request makes the session follow the profile
  certificate; a forward armed without `--ttl` survived more than two
  profile-cert windows and more than the cap interval.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Local laptop tooling | Tunnel setup that requests a 3-day session lifetime | Verified against a Teleport v18 client; see [notes.md](../skills/tsh-ttl-minutes-not-seconds.notes.md). |

## References

- Teleport tsh CLI reference: the `--ttl` global flag row, "Minutes to
  live for a session."

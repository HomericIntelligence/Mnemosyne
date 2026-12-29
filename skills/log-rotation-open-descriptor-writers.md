---
name: log-rotation-open-descriptor-writers
license: BSD-3-Clause
description: "Bound the growth and retention of service logs whose writers hold open descriptors without a reopen signal. Use when you add or review host-side log rotation, archive naming, retention limits, pattern coverage, or live-log readers for a growing log tree."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - log-rotation
  - logrotate
  - copytruncate
  - retention
  - open-descriptor
  - dateext
  - live-reader
  - path-classification
  - ops-config
---

# Log Rotation for Writers With Open Descriptors

## Overview

| Field | Value |
| ------- | ----- |
| **Date** | 2026-12-29 |
| **Objective** | Bound the growth and retention of a service log tree whose writers hold open descriptors, without breaking the live path that writers and readers use. |
| **Outcome** | Operational. A daily host rotation contract keeps the live writer attached, bounds archives by count and age, and keeps readers on the live file. |

A long-lived service can write one log file until it fills the disk. The fix is a rotation contract on the host. Three parts fail independently: the rotation mechanism must keep the live writer attached to the same path; the schedule and retention must bound the live file and the archives; and every reader must keep reading the live file after a rotation. A config that passes its syntax check can still match no file, collide on an archive name, or feed rotated records to a diagnostic.

## When to Use

- A process writes a log through an open descriptor and has no signal or interface to reopen it.
- You add or review host-side log rotation, retention limits, archive naming, or a rotation state file.
- A change adds rotated names to a path classifier or ownership manifest.
- A monitor, log selector, or diagnostic command reads a live log that now has rotated siblings.
- A log tree grows without bound and rotation must run as the service account without host privileges.

## Verified Workflow

### Quick Reference

```text
writer holds descriptor, no reopen signal  -> copytruncate; record the copy-window loss risk
more than one rotation per day possible    -> dateext + dateformat -%Y%m%d%H (lexically sortable)
retention bound                            -> rotate N + maxage N; maxsize applies only at a run
scheduler and state                        -> per-user crontab as the service account
state file                                 -> owner-writable; matches no rotation pattern
reader                                     -> exact live path; never a glob over archives
coverage                                   -> enumerate writer sites; a dry run proves syntax only
classifier                                 -> each rotated name matches exactly one row
```

### Suggested Approach

1. **Check the writer contract before you pick a mechanism.** Confirm whether each writer reopens its log on a signal. When a writer holds the descriptor and no reopen signal exists, use `copytruncate`. It copies the live file and truncates it in place, so the descriptor and the path stay valid. A rename-based rotation leaves the writer on the old inode. State the copy-window risk: records written between the copy and the truncate can be lost. A short interval and a size limit bound that window.

2. **Make archive names unique and sortable.** Use `dateext`. If more than one rotation of the same file can occur in one day (a manual run, a size-triggered run, or a denser schedule), include the hour (`dateformat -%Y%m%d%H`). `logrotate` allows only the `strftime` specifiers `%Y %m %d %H %M %S %V %s`, and it requires lexically sortable stamps because `rotate` sorts archive names to select the oldest. A date-only suffix such as `-%Y%m%d` repeats when a second run occurs on the same day.

3. **Bound count, age, and size separately.** Set `rotate N` and `maxage N`. Add `compress`, `missingok`, and `notifempty` as the tree requires. `maxsize` rotates a file at the next run when the file exceeds the size, before the time interval elapses. It does not start an extra run, so the schedule interval still bounds the size of one generation. State the worst-case disk use as retained generations times size per generation.

4. **Keep the schedule and state unprivileged.** Run `logrotate` from the service account's user crontab, not from a root-owned system directory. Put the state file where the service account can write it, and confirm that no rotation pattern matches it. A hidden file at the log root that does not end in the rotated log suffix is safe. A state file inside a rotated glob is not.

5. **Prove pattern coverage from the writer sites.** List every code site that opens a path in the tree: path-helper calls, templates, and shell scripts. Confirm that at least one pattern matches each site. Extra patterns for trees with no current writer are harmless with `missingok`. A writer with no pattern stays unrotated and no check fails. A hardcoded root that differs from the code's root matches no file and stays silent under `missingok`. A `logrotate -d` run proves that the config parses; it does not prove coverage. Use `logrotate -d -s <state> <config>` and treat its debug-mode warning banner as expected output.

6. **Keep readers on the exact live path.** A monitor or diagnostics selector must open the exact live name. Do not use a prefix glob, because it can return a rotated archive. Pin the behavior with a test that writes an archive sibling with distinctive content, writes an incomplete live file, and asserts that the reader reports the live result and not the archive content.

7. **Classify rotated names once.** When a path manifest or policy table lists rotated names, each name must match exactly one row. Verify with the real matcher in both directions: rotated names against live rows, and live names against rotated rows. Check what the dispatcher does with two matches; some raise an ambiguity error and some take the first row. Do not accept a prose claim that a token cannot contain a suffix. A token's character class can include the separator, and a required trailing literal or a full match can still keep the rows disjoint. Give the token a rejection case at its minimum length; a trailing wildcard absorbs extra digits and can hide a token that is too short.

8. **Record the evidence and its limits.** Run the debug parse, the classifier tests, the reader tests, and the generated-schema check. Report each result. A rehearsal rotation on a scratch tree is the only proof that the live file keeps its path and that archives get the expected names and modes. Do not claim that proof from a parse alone.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Rename the live file and rely on a reopen signal | Used rename-based rotation for a process with no reopen contract | The writer holds the old descriptor; the stream goes to the old inode | Use `copytruncate`, or first add a reopen contract to the writer |
| Use a date-only archive suffix with more than one run per day | Set `dateext` with the default day precision | A second run on the same day maps to the same archive name | Add hour precision to `dateformat` |
| Run a system-wide root rotation schedule | Put the config under the host rotation directory | Needs host privileges; the logs and state belong to the service account | Use the service account's user crontab and an owner-writable state file |
| Treat `maxsize` as a continuous size cap | Expected a file to rotate at the size limit without another run | The size is checked only when the rotation job runs | Bound one generation by the schedule interval and state it |
| Match archives with a prefix glob in a reader | Opened `name.log*` from a monitor or selector | The glob returns rotated siblings; diagnostics show stale records | Open the exact live path and pin it with a poisoned-archive test |
| Treat a `logrotate -d` pass as coverage proof | Read exit 0 as proof that every log file matches | A valid config can match no file with a wrong root or a missing pattern | Compare each pattern with the code sites that write paths |
| Conclude disjointness from a token's character class | Argued the model token cannot contain the new suffix separator | The character class included the separator; full-match anchoring was the real reason | Check both directions with the real matcher and the ambiguity branch |
| Test the token minimum with a case that fits a wildcard tail | Used a short numbered suffix as the rejection case | The trailing wildcard absorbs extra characters, so the minimum is untested | Use a rejection case at the token's minimum length |

## Results & Parameters

### Configuration

```text
daily
rotate 14
maxage 14
missingok
notifempty
compress
dateext
dateformat -%Y%m%d%H
maxsize 1G
copytruncate

<log-root>/<service>/*.log
<log-root>/<service>/*/*.log
```

State file: `<log-root>/.rotation.state`, owned by the service account and matched by no pattern.

Crontab: `0 2 * * * /usr/sbin/logrotate -s <log-root>/.rotation.state <config>`.

### Expected Output

- Archive names: `<live-name>-<YYYYMMDDHH>` and, after compression, `<live-name>-<YYYYMMDDHH>.gz`.
- The live path keeps its inode and continues to receive records.
- Reader output contains live content only; the poisoned-archive test fails if a reader opens an archive.
- Classification reports exactly one matching row for each rotated name, and rejects a near-miss suffix.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| A service deployment | Review of a daily log-rotation contract with path-manifest rows and reader tests | The config parsed with `logrotate -d`. Rotated names classified to exactly one row, and a prior review's disjointness rationale was wrong while full-match anchoring kept the rows disjoint. Reader tests proved live-only reads. See [notes](../skills/log-rotation-open-descriptor-writers.notes.md). |

## References

- [doc-claim-drift-liveness-and-provenance-gate](doc-claim-drift-liveness-and-provenance-gate.md) — verify a coverage claim against the writers, and test a token minimum when a wildcard tail follows.
- [architecture-executable-convention-guard-pattern](architecture-executable-convention-guard-pattern.md) — structural anchoring and negative branches for a checker.
- [agents-pr-review-evidence-discipline](agents-pr-review-evidence-discipline.md) — evidence rules for review verdicts and remediation.

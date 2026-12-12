---
name: live-runner-evidence-integrity
description: "Keep the per-row evidence of a live/evidence-bearing runner trustworthy when the environment differs from the planned one. Use when: (1) a matrix, sweep, or probe executes read-only rows and publishes one record file at the end; (2) a run wrapper changes PATH so the wrapper selects a dev-built binary instead of the installed or release client; (3) a record writer is privilege-bounded (for example it re-owns the published file) and the executing account cannot perform the re-own, so the publish stage can fail without the rows having failed."
category: testing
date: 2026-12-12
version: "1.0.0"
user-invocable: false
tags: [evidence-capture, live-runner, record-publish, binary-resolution, PATH, privilege-boundary, wrapper-shadowing]
---

# Live Runner Evidence Integrity

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. The headings and table
columns below preserve corpus compatibility. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-12 |
| **Objective** | Keep the per-row evidence of a live/evidence-bearing runner trustworthy when the environment differs from the planned one. |
| **Outcome** | Operational. Two verified failure modes in one live testing run — a run wrapper shadowed the intended console script, and a privilege-bounded record writer discarded the row evidence — each with a bounded fix that was applied and verified. |

Two assumptions that make runner evidence trustworthy are independent: the
rows must be run against the binary the release docs name, and the rows must
be kept somewhere the record publish cannot lose. Either one can fail on its
own while the other still looks fine.

## When to Use

- An evidence-bearing runner (a command matrix, a sweep, a probe, a
  ledger walk) publishes one record file at the end and computes all row
  verdicts in memory first.
- A run wrapper (a project-environment launcher, a tool-run helper) changes
  `PATH` so the wrapper, not the planned environment, decides which
  console script resolves.
- The record writer must re-own the published file to a group the executing
  account cannot write — a `fchown` to an administrator group, for
  example — so the publish stage can fail without any row having failed.
- A row set ran and the verdicts look incomplete or missing; decide whether
  the rows failed, the publish failed, or the environment was wrong.

## Verified Workflow

### Quick Reference

```bash
# 1. Resolve and identity-check the intended binary before any row runs.
<intended-binary> version          # names the candidate, not "unpublished"
# 2. Keep the per-row verdicts in memory; render the table independent of the
#    privileged record write.
# 3. Report the publish failure as a separate fact, never as a red matrix.
```

### Suggested Approach

1. **Name the intended binary from the release docs, not from the shell.**
   The command docs name the tool the rows run — usually the installed
   client or an operator CLI at a fixed location. Resolve it by absolute
   path or by an explicit `PATH`, never by whatever the wrapper's PATH
   happens to select.
2. **Record the binary identity before any row.** Run its own identity
   output (`<binary> version`, its build manifest, or a smoke identity
   command) and compare it with the candidate the test claims to exercise.
   A dev-built client reports `unpublished`; an installed release client
   names the release commit. If the resolution differs from the intended
   candidate, stop and fix the environment. Do not run rows and claim the
   candidate is the subject.
3. **Run the rows and keep every verdict in memory.** Store each row's
   exit code, its first output line, and its verdict in a structure that
   does not depend on the record file.
4. **Publish the record as a separate, explicit stage.** If the publish
   fails — for example the writer cannot re-own the file to the intended
   group — the rows have still run. Do not relax the ownership check or
   swallow the error. Render the per-row table to stdout or a separate
   channel and report the publish failure with:
   - the exact command and the exact error,
   - the account-boundary fact (the account could not perform the
     ownership transfer), and
   - the verified per-row evidence, labeled as unrecorded.
5. **Report the run honestly.** Rows ran, publish failed, record not
   written — three separate facts. Never collapse a publish failure into
   "the rows failed" or "no evidence", and never fabricate a record to
   make the pass look green.

### Why these two defenses are independent

- Wrapper shadowing decides **which binary ran**. A wrong binary produces
  green or red verdicts for the wrong subject — the failure is silent
  unless the identity is checked.
- Privileged publish decides **whether the evidence survives**. A
  privileged record write failing does not mean the rows failed; it means
  the record was not written. Rows and publish are separate phases with
  separate verdicts.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Default invocation under a run wrapper | `uv run <runner>` — the wrapper prepended the dev checkout to `PATH`, so `which` resolved the repo-built client and `version` printed `unpublished` | The rows ran against the dev build, not the installed candidate; the run's evidence was attributed to the release candidate it did not name | Resolve the intended binary by absolute path or explicit `PATH`; verify its identity against the candidate before any row |
| `--run` through the plain runner | Runner computes all row verdicts in memory, then publishes one record at the end; the record writer re-owns the file to the administrator group; the account could not perform the transfer | The publish stage raised an unhandled `PermissionError` after the rows had run; the table was only rendered after the write, so every row verdict was discarded | Keep the verdict table in memory and render it independently; report the publish failure with the rows as a separate fact |
| In-memory rerun reusing the runner's own helpers | Invoked the runner's own surface/policy/row/record helper functions directly, rendered the table to stdout, skipped only the privileged publish stage | Deferred mutating and option-less rows rendered exactly as the runner reported them | The bounded workaround reuses the shipped code paths and changes nothing about the rows; it satisfies evidence capture without editing or bypassing the writer |

## Results & Parameters

### Configuration

```yaml
binary_identity_check: "<intended-binary> version"   # must name the candidate
PATH_before_run: "<absolute PATH to the intended host or client root>"
rows_in_memory: "one record per row with exit code, first line, verdict"
publish_stage: "separate, explicit, last — a failure there never erases rows"
publish_failure_report: "command + exact error + account boundary + the row table"
```

### Expected Output

- The identity of the running binary, recorded before any verdict.
- A per-row table (command, account, exit code, verdict, first line,
  reason) even when the record publish fails.
- A separate publish-failure statement naming the account boundary — not
  folded into the row verdicts.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Public Comet repository | v0.4.x load matrix and command matrix on production, 2026-12-11, ordinary user account, m2 lane | [notes.md](live-runner-evidence-integrity.notes.md) |

## References

- [Issue #7591 — command matrix record writer crashes for an ordinary user and loses the row evidence](https://github.com/LLM360/comet/issues/7591)
- [Issue #4542 — designed admin-credential refusal that the matrix must not treat as a fail](https://github.com/LLM360/comet/issues/4542)
- [comet-live-readonly-release-status-probe](comet-live-readonly-release-status-probe.md) — read-only probe discipline, sibling skill
- [live-cli-sweep-invariants](live-cli-sweep-invariants.md) — mutation gate and cleanup for live sweeps

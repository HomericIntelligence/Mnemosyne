---
name: credential-store-canonical-reader-rule
license: BSD-3-Clause
description: "Use when a credential-store reader silently falls back to a retired or versioned legacy file when the canonical credentials file is absent or unreadable — reporting a saved-key state that the actual client cannot act on (for example: 'existing credentials: yes' while the client reads no key at all). Read only the canonical credentials file; a retired legacy file is the migration tool's job, never an implicit reader fallback."
category: architecture
date: 2026-12-09
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [credentials, reader-rule, canonical-file, legacy-fallback, migration, architecture]
---

# Credential Store Canonical Reader Rule

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-09 |
| **Objective** | Make every credential-store reader read the canonical credentials file only, and make the migration tool the sole reader of any retired legacy file. |
| **Outcome** | Operational. A reader that silently falls back to a legacy-only store misreports a broken store as valid, funnels the account toward the wrong recovery path, and hides the real defect behind an identity/lane classification. |

## When to Use

Use this skill when any of these conditions applies:

- A reader of a credential store (script, helper, validation probe, health check)
  falls back to a retired, versioned legacy file when the canonical file is
  absent or unreadable.
- A saved-key state is reported from a legacy-only store, and the actual client
  then reads no key at all (no HTTP request sent, or a confusing validation /
  identity error that looks like a lane defect).
- A migration tool sits in the same directory as the reader, and the reader is
  tempted to "fall back" to the legacy file that the migration tool migrates.

Do not use this skill for:

- The migration tool itself — it is the one legitimate reader of the legacy
  file, and it keeps that role.
- Operator-side key administration or key rotation (a different contract).
- Reading, printing, or forwarding credential values. Report structural state
  (existence, readability, schema) only; mask with a single-level filter if a
  structural value is needed.

## Verified Workflow

### Quick Reference

| Situation | Reader rule |
|-----------|-------------|
| Canonical file present and parseable | Read it; report the saved-key state that the canonical file yields |
| Canonical file absent or unreadable | Report the absence; do NOT read any sibling legacy file |
| Migration is needed | Run the migration tool (the sole legacy reader); never inline a legacy read in a reader |

### Suggested Approach

1. Locate the canonical credentials path and the single file the client already
   reads. The client is the ground truth for which file is canonical; the
   script and the helpers must agree with it.
2. Remove every fallback branch that reads a retired, versioned legacy file.
   A sibling file name in the same directory is not a license to read it.
   Keep the canonical-path resolution itself (explicit `--credentials-file`, or
   the default path) unchanged.
3. Keep the migration tool as the sole reader of the legacy file. Make it
   idempotent and safe for both the absent case and the schema-1 case alike.
   Do not drop the migration tool, the migration hint in the client, or the doc
   note that describes the migration — they describe the tool, not a read.
4. Re-enumerate the doc that lists the readers so every reader that touches
   the canonical file is named. An omission in the list hides a stale reader.
5. Add or adjust tests for the canonical-only contract:
   - A legacy-only store must not report "existing credentials".
   - An absent or unreadable canonical file must report no saved key (fail
     closed), not a legacy fallback.
   - When both files exist, the canonical file wins.
6. Keep the failure vocabulary honest: report the state of the canonical file
   (for example `no` / `unreadable` / `canonical`) and never a vocabulary whose
   meaning is silently lost by the migration.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Keep the legacy-file read as a "fallback" | Read `~/.config/comet/credentials.v2` when the canonical file is absent or unreadable, mirroring the client's stored-document shape | A legacy-only store reported "existing credentials: yes" while the actual client read no key at all; the failure surfaced as a lane/identity issue, not the real store state | Read the canonical file only; a resident migration tool in the same directory does not authorize a fallback read |
| Auto-merge the rebase replay and keep the legacy read with the variable dropped | Re-run the query after a conflict-resolution rewrite that removed the `CRED_V2` variable, keeping the python fallback branch that reads it | The saved-key query path crashed at runtime with an undefined-variable error instead of reporting the state of the canonical file | Rewrite the reader to canonical-only and verify the whole flow (syntax, tests, failure signature), not just the hunk that looked edited |
| Report `existing credentials: yes` for a legacy-only store | Treat the v2-only store as a valid saved-key state and continue downstream | The client (the ground truth for the contract) reads only the canonical file, so no HTTP request was sent and the failure was misclassified | Report canonical state only; classify the failure against the actual read |
| Enumerate the docs readers without naming every reader | Enumerate the setup scripts for OpenCode, pi, and Claude | A silent omission hides a reader that still uses the legacy path (for example a credential read in a setup script or a batch helper) | Enumerate all canonical-file readers in the doc; verify the list against the code |
| Replay the rebased test with the retired vocabulary | Assert `existing credentials: yes` after the migration rename renamed the vocabulary | The test passes against the wrong terminal state and the failure path is invisible | Update the assertion to the current vocabulary and re-run the full suite |

## Results & Parameters

### Configuration

| Parameter | Required | Description |
|-----------|----------|-------------|
| Canonical path | yes | The single file the client reads (for example the default credentials path, or an explicit `--credentials-file`). One read, one resolution. |
| Migration tool | yes | The one reader of the legacy file. Never inline that read into a reader. |
| Fail-closed path | yes | Absent or unreadable canonical file reports no saved key and fails closed; it does not fall back. |

### Expected Output

- A reader reports the state of the canonical file only.
- A legacy-only store reports no saved key.
- The migration tool is the only reader of the legacy file.
- The doc enumerates every reader of the canonical file.

## Verified On

- A real mixed-state failure: an account with only a legacy store was reported
  "existing credentials: yes"; the actual client read no key and the failure
  was misclassified as a lane/identity issue.
- The reader fix itself: canonical-only reads across the enrollment script, the
  public `comet` command, the setup scripts, the batch helper, and the
  validation module; a fail-closed test matrix for the state query.
- A rebase where the auto-merge re-surfaced the legacy read while the migration
  commit removed its variable: the fix was verified by re-reading the full
  query path and re-running the suite.

## References

- [comet-user-credential-lifecycle-diagnosis](comet-user-credential-lifecycle-diagnosis.md)
  — how to classify the broken link of a credential lifecycle once a reader
  reports a broken state; use it after the reader reports it.
- [live-evaluator-smoke-evidence](live-evaluator-smoke-evidence.md) — the
  sibling rule in the same enrollment path: a validation step picks a target
  from a served list, and the list order is not a liveness signal.

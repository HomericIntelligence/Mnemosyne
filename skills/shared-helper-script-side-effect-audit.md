---
name: shared-helper-script-side-effect-audit
description: "Audit an environment-provided helper or verifier script for side effects before you run it under a delegated write boundary. Use when: (1) a shared helper directory offers a verify-*, publish-*, or batch-* script that appears to validate your artifact, (2) your task contract limits writes to your own scratch area and specific artifact operations, (3) the helper name suggests a read-only check, and (4) you must decide whether to run the helper, validate the artifact yourself, or report a side effect from a completed run."
category: tooling
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags: [agent-authority, write-boundary, helper-script, side-effects, coordinator, worker, validation, labels]
---

# Shared Helper Script Side-Effect Audit

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Keep a delegated worker inside its write boundary when a shared helper script looks like a read-only validator. |
| **Outcome** | Operational. An accidental helper run stayed safe only because a report shape mismatch stopped it before it could add forge labels and save coordinator state. |

## When to Use

- You work with a delegated write boundary. The boundary permits your own scratch files and specific artifact writes only.
- A shared bin or coordinator directory contains a helper script whose name suggests validation, verification, or batch close-out of your output.
- You intend to run that helper as a final validation step before you report.
- The helper reads your report or artifact and can also write state files, create directories, or change forge metadata.
- You already ran a helper and must report which side effects occurred.

## Verified Workflow

### Quick Reference

Read the helper source before you execute it. Run it only when every write it can make stays inside your write boundary.

```bash
# Inspect a helper for writes and external mutations before execution.
sed -n '1,200p' /path/to/shared/bin/verify_example.py
grep -nE 'mkdir|write_text|open\(|os\.replace|gh |api|label|ledger' /path/to/shared/bin/verify_example.py
```

### Suggested Approach

1. **Read the full helper source first.** List each file, directory, state record, and forge or API object the helper can create, change, or delete. A name that starts with `verify` or `check` is not evidence of a read-only helper.
2. **Compare the helper write set with your delegated authority.** If the helper writes coordinator state, changes forge labels or issue state, or creates paths outside your allowed area, do not execute it.
3. **Validate your artifact without the helper.** Check the artifact against the contract or protocol schema, or use a read-only schema check. State in your report that you did not run the helper and give the reason.
4. **Report a boundary crossing instead of repeating it.** If you already executed a side-effecting helper, list its writes up to the stop: created directories, written state, and API calls. Clean only paths inside your own write boundary.
5. **Report interface mismatches to the owner.** When the helper expects a different artifact shape from the contract output, record the mismatch for the coordinator. Do not reshape your artifact only to satisfy an unowned helper.

Expect a harmless-looking helper to write a coordinator ledger and change forge labels for each successful entry. A schema mismatch can stop it after it creates state directories and before any label call, so a clean outcome from one run does not prove the helper is safe.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Attempt 1 | Ran a shared batch verification helper against the worker report without reading its source. | The helper expected a bare list report and the worker wrote an object wrapper, so it stopped with a type error after it created an empty directory outside the worker scratch area. | Read the helper source before execution. The crash hid the label writes and ledger save that matching entries would have caused. |
| Attempt 2 | Relied on the helper as the schema gate for the batch report. | For valid entries, the helper adds forge state labels and saves a coordinator ledger file, both outside the worker write boundary. | Use read-only contract validation for worker artifacts and report the unperformed helper check to the coordinator. |

## Results & Parameters

### Configuration

```text
Decision before you execute a shared helper:
1. Read the complete helper source.
2. List the writes: files, directories, state records, and API calls.
3. Run the helper only if all writes stay inside your delegated authority.
4. If it changes owner or forge state, skip it and validate the artifact read-only.
5. If you ran it, report the side-effect footprint.
```

### Expected Output

- One side-effect entry for each helper you inspect.
- A read-only schema result for your artifact.
- A report note that names the helper check you did not run and the reason.
- For a completed run: the exact created paths and state changes, with cleanup limited to your own boundary.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private automation swarm (privacy-generalized) | Bounded-authority batch worker validating a per-batch report | A `verify_*` batch helper created a directory outside the worker scratch area, then stopped on a report shape mismatch. Valid entries would have added forge labels and saved a coordinator ledger. See [notes](shared-helper-script-side-effect-audit.notes.md). |

## References

- Related ownership boundary: [coordinator-owned-terminal-review-lanes](coordinator-owned-terminal-review-lanes.md)
- Related least privilege: [automation-agent-tool-scopes-least-privilege](automation-agent-tool-scopes-least-privilege.md)

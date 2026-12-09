---
name: genhtml-unk-category-ignore-errors
description: "Use when a coverage job fails in genhtml with unexpected category UNK after a toolchain or base-image upgrade. Add category only to the genhtml --ignore-errors list. Do not add it to lcov capture, remove, or summary calls: those tools reject category as an unknown --ignore-errors argument."
category: ci-cd
date: 2026-12-08
version: "1.0.0"
user-invocable: false
verification: verified-ci
license: BSD-3-Clause
tags: [lcov, genhtml, geninfo, coverage, ignore-errors, category, unk, ci]
---

# Genhtml UNK Category: Add category Only to Genhtml

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-08 |
| **Objective** | Pass HTML coverage generation when a newer toolchain emits `UNK` line categories, without breaking capture, filtering, or summary |
| **Outcome** | Successful — the coverage job passed after the fix and the change merged |
| **Verification** | verified-ci |

## When to Use

- A coverage job fails at the HTML generation step with `genhtml: ERROR: (category) unexpected category UNK for line <file>:<line>`.
- Capture and filtering completed before the failure; the log shows their summaries, then HTML generation stops.
- One coverage script uses `--ignore-errors` on several calls, and a uniform edit looks tempting.
- A base-image or toolchain upgrade changes the `lcov` package, and the same script worked on the older image.

## Verified Workflow

### Quick Reference

```bash
# Add category to the genhtml call only. Keep the project's existing tokens.
genhtml <filtered>.info --output-directory <html-dir> \
    --ignore-errors inconsistent,format,category

# Do not add category to these calls (example lists; keep existing tokens):
lcov --capture ... --ignore-errors negative,mismatch,source,inconsistent,format
lcov --remove ... --ignore-errors inconsistent,unused,format
lcov --summary ... --ignore-errors inconsistent,format
```

### Suggested Approach

1. **Confirm the failing stage first.** Read the job log around the error. If capture and filtering printed their summaries and HTML generation then stops on `UNK`, the fault is in HTML generation. Do not rework capture.
2. **Confirm which tool defines the error.** The `category` error name exists in the `genhtml` error table. It does not exist in the `lcov`/`geninfo` error table (checked against the installed `lcov` 2.0 sources). The shared parser rejects an unknown name with `unknown argument for --ignore-errors` and stops before any work. Check the installed tool's own error list before you copy a token from one tool to another.
3. **Add `category` only to `genhtml`.** Keep the tokens the project already uses. Add a short comment that names the `UNK` condition and the genhtml-only scope, so a later cleanup does not spread the token to `lcov` calls.
4. **Leave `lcov` capture, remove, and summary lists unchanged.** Those stages already succeeded without `category` in the failing job. A token they do not define cannot help them; it only adds a new failure.
5. **Re-run the coverage job.** Expect HTML generation to complete, the summary parse to run, and the coverage threshold to decide the result. Treat a different genhtml error the same way: confirm the token in the genhtml table, then add only that token to genhtml.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Add `category` to every `--ignore-errors` list | Copied the genhtml hint token into capture, remove, and summary calls | `lcov`/`geninfo` do not define `category`; their parser dies on the unknown argument (lcov 2.0 error tables) | Add a token only to the tool whose error table defines it |
| Treat the `UNK` error as a capture failure | Re-investigated capture flags after HTML generation stopped | Capture and filtering had already completed; genhtml rejected line categories while reading the filtered tracefile | Fix the stage the log names; earlier summaries prove the earlier stages passed |

## Results & Parameters

### Configuration

```bash
# genhtml: add category (keep existing tokens)
--ignore-errors inconsistent,format,category

# lcov --capture / --remove / --summary: unchanged lists, no category token
```

### Expected Output

- `genhtml` completes without the `(category) unexpected category UNK` error.
- The summary step runs and the coverage threshold is judged from its output.
- The coverage job passes when the measured coverage meets the project threshold.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| A C++ coverage job in CI after a base-image upgrade | HTML generation rejected `UNK` line categories; capture and filtering had passed | verified-ci — coverage passed after the genhtml-only fix; supporting detail in [notes](./genhtml-unk-category-ignore-errors.notes.md) |

## References

- [gcovr LCOV region exclusion](./gcovr-lcov-excl-region-exclusion.md) — a different coverage mechanism; do not substitute it for this fix.
- [pytest coverage threshold enforcement](./pytest-coverage-threshold-and-enforcement.md) — `geninfo` collection lists for precisely diagnosed toolchain conditions.

---
name: weekly-report-hand-correction
description: "Turn a pipeline-generated report draft into a published user-facing report. Use when a dated report is assembled by an LLM from collected telemetry and must reach end users, and the draft contains engineering narrative, tracker references, a placeholder table, or negative/maturity framing that the artifact cannot ship with."
category: tooling
date: 2026-12-07
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [weekly-report, publication, hand-correction, user-facing, comparison-table]
---

# Weekly Report: Hand-Correct It Before Publication

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-07 |
| **Objective** | Make a dated, telemetry-fed report read as a user-facing artifact, not as a pipeline output. |
| **Outcome** | Operational. The published artifact was rewritten in place from a pipeline draft into a fixed user-facing structure, with a comparison table, zero tracker references, and every number taken from the collected source. |

## When to Use

- A recurring report (for example a weekly operations report) is generated from a collector and an LLM draft.
- The artifact must reach end users, not an engineering audience.
- The draft names tracker references, maturity labels, or engineering work in prose that a reader should not see.
- The draft's glance table is a placeholder row (`Metric | Value`) and the published report needs this-week-vs-prior-weeks comparisons.
- A release was promoted into production but no release artifact exists, and the report must not imply one.

## Verified Workflow

### Quick Reference

```bash
# 1. Pin the window explicitly on the collect step. Never trust the dated-directory heuristic.
#    See weekly-report-remote-access for the collection side.
# 2. Collect each prior window into its own build/ directory with the same pinned window.
# 3. Hand-correct report.md before any PDF phase. The author owns the file, not the generator.
# 4. Render with the PDF phase only. It re-scans prose, writes report.pdf, leaves report.md untouched.
uv run python <report-driver>.py --only pdf
```

### Suggested Approach

1. Publish from the corrected file. The pipeline writes the draft once and updates it nowhere else. From then on, the author owns `report.md`; a later regeneration would silently drop every hand correction.
2. Rewrite the draft into a fixed user-facing shape: About (window, figure count, denominators) first, then *In this issue*, *Features and limits*, *Usage*, *Comet status*, *What comes next*, and a closing *About this report* footer with the window, the figure count, and the denominator notes.
3. Replace the placeholder glance table with a comparison table. Prior weeks are not in the build/ directory; collect each prior window into its own build/ directory with the same pinned window, then emit the comparison table with the report's emit helper and paste it into the report.
4. Strip tracker references entirely. Zero pull request, issue, milestone, or commit links in the published body. One release link is acceptable. No recovery/restart narrative. No repo-cadence (commits, PRs, issues) content. No internal engineering narrative.
5. Frame what shipped, not what failed. No negative-space framing (for example, "not released", "not adoption evidence"). No maturity labels (BETA or ALPHA) — a release's maturity is not defined by the release record and is not useful in the artifact. A promotion recorded into production without a release artifact is documented as in progress, nothing more.
6. Keep the numbers honest. Every number in the prose and tables comes from the collected build/ artifacts (for example, `usage.json`, `fleet.json`); the PDF phase re-runs the PII scan before each render. See report-metric-consume-before-trusting for the number-trust rule.
7. Verify parity between the figures and the assets. The published report references exactly the PNG files in assets/ (for example, 15 referenced == 15 present). Record the figure-exclusion decision in the report: cadence- or activity-internal figures (for example repository activity or SM activity) do not belong in a user-facing report.
8. Record the honest resting state: the window, the figure count, the validation record, and what was not verified (for example PDF page/image counts when no PDF reader exists).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Ship the generated draft as-is | The generator emitted a 5-section engineering narrative with PR numbers, BETA/ALPHA maturity labels, and a `Metric | Value` placeholder table | The artifact read as internal status prose, not a user-facing report | Hand-correct the draft into the fixed shape before the PDF phase; the author owns the file, not the generator |
| Negative-space promotion framing | Wrote the promotion as "a promotion, not a release: no v0.4.0 tag or release artifact exists" | The reader got an absence-of-work report, not the promotion story | Document the release as in progress, and nothing more |
| Maturity-label framing | Re-announced BETA and ALPHA paths and re-stated them in a new report | The new release defines no maturity labels; the label paragraph had no factual anchor | Remove maturity labels from the published artifact |
| Draft with wrong numbers and links | Publish the LLM draft without verifying every claim against build/ artifacts | The draft's claims did not all survive collection; a wrong number or fabricated reference invalidates the report | Re-derive every number and reference from the collected build/ artifacts |

## Results & Parameters

### Configuration

```yaml
section-order: [about, in-this-issue, features-and-limits, usage, comet-status, what-comes-next, footer]
glance-table: this-week-vs-prior-week(s) replacement for the Metric|Value placeholder
prior-windows: one collected build/ directory per prior window, each with the same pinned window
zero-tracker-refs: zero PR/issue/milestone/commit links in the published body; one release link; optional two user-documentation links
positive-framing: what shipped, not what failed or is missing; in-progress promotion = one line
figures-parity: figures referenced == assets on disk; figure-exclusion decision recorded
pdf-phase: --only pdf reads the corrected file and never rewrites it
```

### Expected Output

- A fixed-shape, verified, user-facing report body.
- A PDF rendered from the corrected file, after the PII scan re-runs.
- A comparison table comparing this window against each prior window, sourced from per-window build/ directories.
- A validation record that states what passed, what was not run, and what remains unverified.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Comet | Weekly operations report | A past published report (previous edition) and a new published report was hand-corrected in place before the PDF phase; both pinned an explicit window and replaced the placeholder glance table. See [notes.md](./weekly-report-hand-correction.notes.md). |

## References

- [weekly-report-remote-access](./weekly-report-remote-access.md) — collection side: pinned window, dial-host override, PII guard, render environment.
- [report-metric-consume-before-trusting](./report-metric-consume-before-trusting.md) — numbers in the prose and tables come from the collector, not memory.
- [llm-prose-citation-identifier-audit](./llm-prose-citation-identifier-audit.md) — adjacent rule for identifiers in prose; a published user-facing report removes them entirely instead of verifying them.

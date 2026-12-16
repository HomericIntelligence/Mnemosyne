---
name: static-analyzer-suppression-semantics
description: "Apply suppressions that a pinned static analyzer actually honors. Use when remediating scan findings with source directives, when a finding points at prose or a runtime-provided import, or when an inserted directive trips the formatter."
category: tooling
date: 2026-12-15
version: "1.0.0"
user-invocable: false
tags:
  - static-analysis
  - suppression
  - directives
  - false-positives
  - linting
  - remediation
---

# Static Analyzer Suppression Semantics

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-15 |
| **Objective** | Write suppressions that the pinned analyzer actually honors, so every in-scope finding is cleared by a verified directive or a correct code fix instead of a guess |
| **Outcome** | Operational |

A line-oriented scanner reports a finding at one line. A suppression covers that line only when it matches the parser's scope and adjacency rules. Those rules live in the tool's source, and documentation can understate them. Verify the semantics before writing suppressions.

## When to Use

- You remediate findings from a pinned local static analyzer that suppresses through in-source directives.
- You must decide where a directive sits so it covers the reported line, or whether a finding is a false positive of the rule's matcher.
- A finding points at prose, such as a docstring sentence, instead of code.
- The analyzer flags an import that a runtime provides, such as an engine-image interpreter or a standard-library root missing from a dependency manifest.
- An inserted directive comment trips the repository formatter's import-sort rule.

## Verified Workflow

### Quick Reference

```bash
# 1. Locate the installed package source of the pinned analyzer.
# 2. Read the suppression parser and each flagged rule's matcher before writing any directive.
# 3. Bind each directive to the line the tool reports.
# 4. Re-run the pinned scan. Require zero unaddressed findings in the in-scope classes.
```

### Suggested Approach

**Verify semantics from the tool source.** Documentation can understate the implementation. Read three things in the installed package:

1. The directive parser: the accepted comment leads, the scopes (for example next-line, line, file), the adjacency rule, and whether a directive line is excluded from other detection, such as comment-block grouping.
2. Each flagged rule's matcher: its anchors and token shape. A matcher can flag more or less than the rule name suggests. For example, an exception pattern can match any `except <Name>:` plus `pass`, not only a bare `except: pass`.
3. The exemption paths, such as an "intentional ignore" name list. Check that an exemption can match the language in scope. Also read what each rule counts as a reference: an unused-import matcher can ignore the repository's suppression markers, so an offered mechanical fix can delete a runtime-required preload. Check an offered fix against runtime consumers before applying it.

**Bind the suppression to the reported line.** The tool attributes a finding to one line: the handler line of an exception, the first line of a comment block, or the import line. A directive covers the line directly below it. Any line between the directive and the reported line breaks coverage. After an edit shifts line numbers, re-check each directive against the line it must now cover.

**Reword prose findings when a directive cannot sit there.** Line-oriented extractors read prose. A docstring line that starts with a statement keyword, such as `import`, becomes a phantom symbol. A directive cannot sit inside a docstring. Reword the sentence so no line starts with the statement keyword, and keep the meaning. Then verify the reworded text cannot match: a mid-sentence occurrence is safe when the matcher anchors at line start.

**Declare a runtime-provided import once, at configuration level.** When every hit of one rule shares a single verified cause — the analyzer maps no declared distribution to the import root, but a runtime provides it — list the root in the analyzer's provided-imports configuration with a reason. Prefix matching covers submodules, so one entry clears every import under that root. The declaration adds no dependency to the project. Do not write per-line directives for a shared cause.

**Accept the formatter's canonical form, then re-verify coverage.** A standalone directive comment between imports can fail the import-sort rule. Run the formatter's fix, which often separates the comment with blank lines. Line numbers shift. Re-verify that each directive still covers its target line, then run both the formatter check and the scan again.

**Give every suppression a reason that states why the pattern is deliberate.** A reason that only says "the code is correct" hides future real defects. State the intended control flow, the runtime contract, or the documentation purpose.

**Do not suppress valid size findings.** Findings about pre-existing size, nesting, parameter count, or dispatch architecture belong in scoped refactor issues, one subsystem per issue. Suppressions are for verified false positives and deliberate patterns, not for architecture debt.

**Verify with a re-scan at the same pinned version.** Re-run the scan after remediation. Require zero unaddressed findings in the in-scope classes. Record the deferred classes and the issue that owns each refactor. A cleanup claim without a re-scan is not delivery.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Insert directive comments between imports as-is | Added one directive line directly above each import inside a single import block | The import-sort rule and the formatter rejected the block; a standalone comment inside an import block is not canonical | Apply the formatter's canonical form first, such as blank-line separation; then re-verify that each directive still covers its target line |

## Results & Parameters

### Configuration

The provided-imports declaration, generalized:

```yaml
imports:
  provided:
    - <import-root provided by an unmodeled runtime>
```

The directive form, generalized:

```text
<comment-lead> <directive-scope> <rule-name>[, <rule-name>] -- <reason the pattern is deliberate>
```

### Expected Output

- The pinned re-scan reports zero unaddressed findings in the in-scope classes.
- Formatter and linter checks stay green on the edited files.
- Every remaining finding is a recorded, owned architecture class, not a suppression candidate.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A Python service monorepo (name withheld) | Full-scan remediation with a pinned npm-distributed directive scanner | Sixteen findings dispositioned across four rule classes; re-scan: zero errors and zero unaddressed in-scope findings; CI green |

## References

- [Code quality audit principles](code-quality-audit-principles.md) — decides which artifacts a finding warrants.
- [Code quality bot ignores noqa](code-quality-bot-ignores-noqa.md) — triages bot review threads; a different trigger.
- [Cyclomatic complexity noqa suppression planning](cyclomatic-complexity-noqa-suppression-planning.md) — ruff C901 threshold planning; a different mechanism.
- [Audit-driven remediation workflow](audit-driven-remediation-workflow.md) — the general audit-to-fix workflow.
- Supporting evidence: [notes](static-analyzer-suppression-semantics.notes.md).
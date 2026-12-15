# Static Analyzer Suppression Semantics — Notes

Supporting evidence for [the main entry](static-analyzer-suppression-semantics.md).

## Verified mechanics (pinned scanner, public npm package, version 0.19.0)

Observed on 2026-12-15 in the tool's bundled source (`dist/cli.js`):

- **Directive parser.** A line matches when a comment lead (`//`, `/*`, `#`, `<!--`, `*`) is followed by the tool's ignore keyword, an optional `-<scope>` suffix, and free text. Known scopes: `next-line`, `line`, `file`. `next-line` covers directive line + 1; `line` covers the directive line; `file` covers the whole file. Rule tokens are the words before the first `--` in the directive text. A short rule name matches when the reported rule ends with `/<name>`, so `swallowed-exception` matches `ai-slop/swallowed-exception`.
- **Directive lines are excluded from comment-block grouping.** The block collector returns no comment prefix for a directive line. A directive placed directly above a multi-line comment therefore covers the block's first line. This behavior is not stated in the tool's documentation.
- **Narrative-comment rule.** A comment block containing a cross-reference phrase (for example "used by") is flagged unless the block also contains a why-marker (for example "because", "issue", "note:").
- **Unused-import extractor.** Matches any line whose trimmed text starts with `import ` or `from <dotted> import `, docstring lines included. It reports the import's own line. It does not honor `noqa` comments.
- **Swallowed-exception pattern (Python).** The pattern is `/except(?:\s+\w+)?:\s*\n\s*pass/`. It matches any single-word exception name plus `pass` on the next line. The reported line is the `except` line. The intentional-ignore name exemption only matches JavaScript-style `catch (...)` parameters, never Python.
- **Provided imports.** The configuration key `imports.provided` lists import roots. A spec matches when it equals a root or starts with `<root>.` (Python) or `<root>/` (JS). One entry covers all submodules. The hallucinated-import rule's help text names `imports.provided` as the fix for a runtime-provided import.
- **Formatter interaction.** A standalone directive comment between imports fails the ruff import-sort rule (I001) and `ruff format --check`. The canonical form separates the comment with blank lines. Directive coverage survives the shift because the directive stays on the line directly above the import.

## Verification record (2026-12-15)

- Baseline full scan of a clean worktree at the delivery base: score 78/100, 949 diagnostics, 11 errors (5 hallucinated-import, 6 swallowed-exception), 938 warnings.
- Remediation: 16 findings dispositioned — 5 through one provided-imports entry, 6 through per-site swallowed-exception directives, 2 through preload directives, 1 through a docstring reword, 2 through narrative-comment directives. No runtime code changed.
- Re-scan at the same pinned version: score 79/100, 0 errors, 0 unaddressed findings in the four in-scope classes; 933 deferred architecture findings unchanged.
- Quality gates at the delivery head: repository linter (format + check), type checker, syntax compile, and the full pre-commit suite passed. CI ran green. The change merged.
- The directive placement above the two `fast_start`-style field comments depended on the comment-block exclusion; the re-scan confirmed the class cleared.

## Limits

- The mechanics were observed in one pinned version of one tool. Other directive-based scanners can differ; verify from that tool's source before reuse.
- The service repository identifier, scan artifact paths, issue identifiers, and the specific file names are withheld under the privacy rules of this corpus.
- The scanner's mechanical-fix suggestions were not run; the unused-import findings were dispositioned from source reading only.
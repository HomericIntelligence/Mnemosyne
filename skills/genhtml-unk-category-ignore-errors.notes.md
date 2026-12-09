# Notes: Genhtml UNK Category Ignore-Errors Scope

Supporting evidence for
[`genhtml-unk-category-ignore-errors`](./genhtml-unk-category-ignore-errors.md).

## Case Index

| Case | Source | Verification | Disposition |
| --- | --- | --- | --- |
| HTML generation rejects UNK after a base-image upgrade (operator session, 2026-12) | this creation | verified-ci | Added the genhtml-only `category` rule; capture, remove, and summary lists unchanged |

## Case Details

### UNK failure at HTML generation only

A CI coverage job failed after a base-image upgrade. The log showed capture completion and a
filtering summary, then stopped during HTML generation with
`genhtml: ERROR: (category) unexpected category UNK for line <file>:<line>` and the hint to use
`genhtml --ignore-errors category`.

The coverage script used separate `--ignore-errors` lists for capture, filtering, HTML
generation, and summary. The fix added `category` only to the HTML generation call and left the
other lists unchanged. The coverage job then passed and the change merged.

Tool-source inspection decided the scope. In the installed `lcov` 2.0 sources, the genhtml
error table contains `category`, mapped to the unknown-category error that the log printed. The
`lcov`/`geninfo` error table contains no `category` entry, and the shared ignore-errors parser
stops with an unknown-argument error for a name outside its table. Copying `category` into an
`lcov` call would therefore replace a late HTML failure with an early parser failure.

## Compaction Disposition

- Kept in main: the genhtml-only rule, the stage-confirmation step, the tool-table check, and the
  failed uniform-copy approach.
- Moved here: the session sequence (upgrade, stage summaries, source inspection, green re-run).
- Archived only: exact log excerpts, percentages, file paths, and commit identifiers.

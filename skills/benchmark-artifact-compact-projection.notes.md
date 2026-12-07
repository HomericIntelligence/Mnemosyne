# Notes for benchmark-artifact-compact-projection

## Evidence pattern

A report that compares two row-oriented evaluation artifacts initially retained complete prompt and completion values for every compared row. The process was terminated before it reached the selection phase. After the workflow emitted a bounded row projection and deferred complete evidence expansion until deterministic selection, the same comparison completed without exhausting the available memory.

## Projection shape

The useful projection retained only:

- task and stable row identity;
- bounded prompt tail and bounded completion text;
- a scalar outcome or correctness signal;
- finish reason and token usage;
- rejection or exclusion markers;
- compact diagnostic records needed for class counting.

Full prompts, complete completions, and source prompts stayed in the immutable source read path.

## Validation binding

The projection is useful only if every published example can resolve back to a source row. Assert row parity, count parity for the selected outcome, and identity uniqueness before the report is admitted. Expansion should occur for the selected rows only, after the selection pass.

## Publication caution

Selected examples often contain tracebacks, paths, or malformed payloads. Before those texts enter a public or review-facing report, normalize host-local paths and bound the excerpt. A report can be technically correct and still fail the publication gate because of a leaked local prefix.

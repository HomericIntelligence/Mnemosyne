---
name: argparse-repeated-multivalue-flag-overwrites
description: "Prevent or diagnose silent loss of all but the last occurrence of a repeatable multi-value CLI option. Use when a wrapper passes the same option once per input, when an argparse option uses nargs='+' without action='append', or when a CI gate processes fewer inputs than the wrapper supplied."
category: tooling
date: 2026-12-21
version: "1.0.0"
user-invocable: false
tags: [argparse, cli, repeatable-option, action-append, manifest, silent-truncation, ci]
---

# Argparse Repeated Multi-Value Options Overwrite Earlier Values

## Overview

| Field | Value |
| ----- | ----- |
| **Date** | 2026-12-21 |
| **Objective** | Prevent or diagnose a CLI parser that keeps only the last occurrence of a repeated option. |
| **Outcome** | Successful — the failure was reproduced locally. The default argparse action kept only the last option group, while the wrapper supplied one option per input. The repair pattern and verification rule are defined. |

## When to Use

- A wrapper builds an argument list by adding the same option and value for each input, for example `--manifest path` once for each shard or artifact.
- A Python argparse parser defines that option with `nargs="+"` or a single value and leaves the default action unchanged.
- A gate, loader, or report processes fewer records than the wrapper supplied, or its result changes when input order changes.
- You design a CLI option that callers can give more than one time.

## Verified Workflow

### Quick Reference

```python
# Wrong for a repeatable option: the default "store" action keeps only the last group.
parser.add_argument("--manifest", type=Path, nargs="+")
# argv: --manifest a --manifest b  ->  args.manifest == [Path("b")]

# Fix A: collect each occurrence.
parser.add_argument("--manifest", type=Path, action="append", default=[])
# argv: --manifest a --manifest b  ->  args.manifest == [Path("a"), Path("b")]

# Fix B: keep one occurrence and put all values after it.
# argv: --manifest a b
```

### Suggested Approach

1. **Inspect the parser action.** Python argparse uses `action="store"` by default. A repeated option replaces the earlier value, and this also occurs with `nargs="+"` or `nargs="*"`: each new occurrence replaces the previous list.
2. **Inspect the wrapper command line.** Expand the loop that builds the option list. If it emits one option flag for each input, the parser must collect repeated occurrences, or the wrapper must pass one flag followed by all values.
3. **Select one input contract.** Use `action="append"` with `default=[]` for a repeatable option. Flatten the list later when `nargs` also uses list values. If the option must occur at most one time, use a custom action or an explicit validation step that rejects a repeat. Do not let a repeat silently overwrite data.
4. **Add a regression test with two occurrences.** Parse an argument list that contains the option twice with different values, and assert that both values remain in input order. A test with one occurrence cannot detect this defect.
5. **Verify the consumed count at runtime.** Compare the number of inputs that the wrapper supplied with the number of inputs that the parser or gate loaded. Report both counts in the log or test evidence.
6. **Repair the input path before triage.** If a gate processed only one input group, a report that names failures can cover only that group. Load all supplied inputs before you classify the full failure set.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | ------------- |
| Use `nargs="+"` for a repeatable option | Added `nargs="+"` and assumed that repeated option occurrences append their values | The default `store` action replaced the previous list with the last occurrence. Only one input group reached the consumer | Set `action="append"` or pass one option followed by all values |
| Pass one option flag per shard from a wrapper | Built an argument list with `--manifest path` in a loop and passed the list to the parser | The parser accepted the command without an error and silently used only the last manifest. The gate reported a subset of records | Check the parsed input count against the supplied input count and test repeated occurrences |
| Treat the partial report as the full failure set | Tried to repair only the cases named in one gate report | The report covered one input group. Other groups contained more affected records and produced a different report on a later run | Fix or confirm input aggregation first, then enumerate the full failure set |
| Test the option only once | The parsing test passed one option and one value | One occurrence cannot show overwrite behavior. The defect appeared only when a loop supplied repeated occurrences | Include a two-occurrence parsing test with distinct values |

## Results & Parameters

### Configuration

```python
# Repeatable option with one value for each occurrence.
parser.add_argument("--manifest", type=Path, action="append", default=[])
# argv: ["--manifest", "a", "--manifest", "b"]
# result: [Path("a"), Path("b")]

# Repeatable option with one or more values for each occurrence.
parser.add_argument("--group", nargs="+", action="append", default=[])
# argv: ["--group", "a", "b", "--group", "c"]
# result: [["a", "b"], ["c"]]
```

### Expected Output

- Every supplied option occurrence reaches the consumer in input order.
- The loaded input count equals the supplied input count.
- A regression test parses at least two occurrences and asserts both values.
- If the option is single-use, a second occurrence fails with a clear usage error instead of replacing the first value.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An isolated checkout | A CI gate parser used `nargs="+"` with the default action while a wrapper repeated the option for each shard manifest. The parser loaded only the last manifest, so the record count matched one shard and the reported failure set changed with input order. A local reproduction confirmed that only the last occurrence remained | [Notes](argparse-repeated-multivalue-flag-overwrites.notes.md) |

## References

- Python `argparse` action documentation.
- [Optional flag with required values](cli-argparse-nargs-optional-required-pattern.md) for option arity, not repeatability.

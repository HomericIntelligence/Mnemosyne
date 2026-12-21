# Notes: Argparse Repeated Multi-Value Option Overwrite

Supporting evidence for the repeated-option rule in the main skill.

## Observed mechanism

- The parser defined a multi-value option with `nargs="+"` and did not set `action`.
- The wrapper built an argument vector with one option flag for each input manifest.
- Python argparse applied the default `store` action. Each later option occurrence replaced the earlier list.
- The gate did not reject the arguments. It loaded only the last manifest in the argument vector.
- The gate's observed record count matched one manifest instead of the full set of manifests. Its reported failures came from that one manifest only.
- On a later run, a different manifest was last in the vector. The reported failure set changed, which exposed that the gate did not evaluate the complete input set.

## Local reproduction

The local check passed all manifests through repeated option flags and recorded the loaded count. The loaded count equaled the last manifest's record count, not the sum of all manifests. Passing the same paths as values after one option flag loaded all records.

A minimal parser check:

```python
import argparse
from pathlib import Path

parser = argparse.ArgumentParser()
parser.add_argument("--manifest", type=Path, nargs="+")
args = parser.parse_args(["--manifest", "a", "--manifest", "b"])
assert args.manifest == [Path("b")]  # only the last occurrence remains

append_parser = argparse.ArgumentParser()
append_parser.add_argument("--manifest", type=Path, action="append", default=[])
append_args = append_parser.parse_args(["--manifest", "a", "--manifest", "b"])
assert append_args.manifest == [Path("a"), Path("b")]
```

## Verification boundary

- The repair was not committed in the session that exposed the defect. The workaround was to evaluate all manifests and repair the complete set of affected tests.
- Before you claim the repair, add a parsing test for two occurrences and confirm that the runtime input count equals the supplied count.
- The defect applies to parsers whose repeated single-value option keeps the last value. Check the parser action or option semantics in other languages and libraries too.

## Cross-reference

- Use [Optional flag with required values](cli-argparse-nargs-optional-required-pattern.md) for `nargs="+"` arity rules.
- Use [Over-budget changed-test integration marker](over-budget-changed-test-integration-marker.md) when a partial execution manifest produced an incomplete changed-test failure report.

# Notes: pytest-repeated-k-filter-last-wins

Supporting evidence for the main entry. Two sources: a review verification slice and a local probe.

## Review verification slice

A verification brief supplied one command for two test files. The command contained two `-k`
options, one for each file:

```bash
python -m pytest -q <file_a> -k "<expr_a>" <file_b> -k "<expr_b>"
```

The command reported `11 passed, 428 deselected` and exit code 0. A collection check used only the
last expression:

```bash
python -m pytest --collect-only -q <file_a> <file_b> -k "<expr_b>"
```

The check listed 11 node IDs across both files. The result was valid by coincidence: the last
expression's token also matched every intended node in the first file. The first `-k` expression
had no effect. A last expression without that shared token would have silently omitted the first
file's intended nodes while the command still exited 0. The review corrected its evidence by
reading the collected node list, not only the pass count.

## Local probe

Two files with four tests in total:

| File | Tests |
| --- | --- |
| test_a.py | test_alpha, test_beta |
| test_b.py | test_gamma, test_delta |

Commands and results:

| Command | Result |
| --- | --- |
| `python -m pytest -q test_a.py -k alpha test_b.py -k gamma` | `1 passed, 3 deselected` |
| `python -m pytest --collect-only -q test_a.py -k alpha test_b.py -k gamma` | `test_b.py::test_gamma` only; 1/4 collected, 3 deselected |
| `python -m pytest -q test_a.py test_b.py -k "alpha or gamma"` | `2 passed, 2 deselected` |

The repeated form never collected `test_a.py::test_alpha`. Pytest exited 0 and printed no warning.

## Boundary

This entry covers test selection by the `-k` option only. Marker, path, and node ID selection have
different rules. For empty selection and exit code 5, see `testing-verification-gate-zero-test-false-pass`.
For selection proof in plan commands, see `plan-verification-commands-are-dry-run-before-approval`.

---
name: tdd-workflow-and-test-coverage-expansion
description: "Design behavior tests and coverage improvements for scripts, subprocesses, and refactors. Use for existing-test audits, red-phase failure classification, stale-consumer sweeps after a seam, message, or declared-value change, correct mock seams, isolated shards, and CI discovery."
category: testing
date: 2026-06-15
version: "2.4.0"
verification: verified-ci
license: BSD-3-Clause
user-invocable: false
tags:
  - tdd
  - pytest
  - coverage
  - mocking
  - subprocess
  - ast
  - import-boundary
  - test-discovery
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/tdd-workflow-and-test-coverage-expansion.history"
history-cleanup-date: "2026-09-20"
---

# TDD Workflow and Test-Coverage Expansion

## Overview

Use this skill to turn a behavior contract or coverage finding into non-duplicative tests and a
verified implementation. It covers test-first work, coverage audits, mock-only tests, parsing bugs,
post-refactor fixture repair, architectural import guards, and multi-branch coverage campaigns.

Verification remains `verified-ci`. Project-specific cases and detailed outcomes are in the
[notes](./tdd-workflow-and-test-coverage-expansion.notes.md); the byte-preserved source and prior
changelog are in [history](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/tdd-workflow-and-test-coverage-expansion.history).

## When to Use

- A behavior change or bug fix needs a failing test before implementation.
- A red-phase test run fails, and you must separate failures that reach the missing-behavior assertion from setup or lifecycle failures that stop before it.
- A script, command handler, or subprocess-heavy module has little or no coverage.
- An issue says “add any missing tests”; determine whether any are actually missing.
- Single-line and multi-line input shapes behave differently.
- A configuration or directory-layout refactor broke fixtures and path discovery.
- A shared seam, flag, or user-facing message changed, and test files beyond the primary one may still drive the old interface or assert the old text.
- A policy or contract newly declares an exact value for a managed property (a path mode, an owner, a digest), and fixtures or helpers that hardcode the retired value can sit in test files you never opened.
- A circular import was fixed and needs an executable architecture boundary.
- New nested tests pass locally but CI or pytest does not discover them.
- Coverage work is large enough to require isolated worktrees or shards.
- Strict typing now rejects unannotated test functions or imprecise fixture types.
- Extracted collaborator methods need exact mocks for return shape, `cwd`, and error boundaries.

## Decision Rules

1. **Audit before writing.** Search all tests for the target symbol, class, behavior, and likely
   sibling filename. Build a requirement-to-test matrix. If every requirement is covered, add only
   a concise coverage mapping when the repository consumes it; do not invent redundant tests.
2. **Sweep every consumer when a seam, a message, or a declared value changes.** A shared seam
   (a context attribute or method, a helper, a flag), user-facing text (a refusal, error, or
   hint), and a value that a policy or contract declares for a managed property (a path mode, an
   owner, a digest) can appear in many test files. After you change one, search the whole test
   tree for the old name, a distinctive fragment of the old text, or the old literal, and update
   every driver, fixture, and stale assertion in the same change. A fixture that hardcodes a
   retired declared value fails at guard entry on the fixed-shape builder, often before any
   assertion runs. Sibling files can stay unopened and still fail CI on the old interface.
3. **Prefer a regression before repair when practical.** An observed failure for the expected
   reason helps show that the test detects the defect. A test that began green does not prove this.
   Before you treat a red run as evidence, classify each failure. An assertion failure on the
   missing behavior supports the red phase. A setup, fixture, or lifecycle guard exception before
   the assertion identifies a setup defect: repair the fixture, then rerun the red phase with the
   behavior assertion unchanged. A failure count alone does not show that every test detects the
   missing behavior. Report each failed assertion with its actual-versus-expected values, not only
   a nonzero exit status or a failure count.
4. **Patch the lookup binding.** Inspect how the target imports the dependency. Patch the consumer
   namespace when `from x import y` binds `y` there; patch a definition module only when the code
   performs the lookup there. Never guess from the dependency’s origin.
5. **Match the real interface.** A two-tuple producer needs a two-tuple mock; an object consumer
   needs attributes such as `.stdout`; a direct boolean return must not be wrapped. Assert keyword
   arguments through `call_args.kwargs`.
6. **Prefer deterministic boundaries.** Use `tmp_path`, module-scoped mocks, and explicit state.
   Do not rely on real subprocesses, curses timing, background threads, or warm `sys.modules`.
7. **Test shape variants.** For line-oriented parsers include single-line, multi-line, unicode,
   quoted, empty, and malformed inputs when material. Assert the desired value and the absence of
   the broken representation.
8. **Make architecture guards cold and complete.** Test both import orders in fresh subprocesses;
   use `ast.walk`, not only `tree.body`, so lazy and function-local imports are caught.
9. **Verify discovery and CI routing.** Mirror nested source layouts under tests, add required
   `__init__.py` files, and inspect workflows that enumerate test files manually.
10. **Isolate broad work.** Give each coverage shard its own branch/worktree and owned files. Base
    the manifest on the current tree, not a stale coverage report.
11. **Keep evidence honest.** Report the focused result, the full-suite result, and coverage scope
    separately. Module coverage with `--no-cov-on-fail` is not proof of repository-wide coverage.
12. **Type tests deliberately.** Add `-> None` to test methods and precise fixture types such as
    `pytest.CaptureFixture[str]`; do not use broad `object` annotations merely to silence mypy.

## Verified Workflow

### 1. Inventory behavior and existing evidence

```bash
rg -n "TargetClass|target_function|expected behavior" tests scripts src
rg -n "old_seam_name|distinctive fragment of the old text" tests  # after a seam or message change: every driver and stale assertion
rg -n "RETIRED_LITERAL" tests  # after a declared-value change: every fixture that hardcodes the retired literal, for example a mode literal such as 0o755
rg --files tests | sort
python3 -m pytest tests/unit/<area> -v --tb=short
```

Read the implementation, imports, fixture layout, configuration, and CI workflow. Record a matrix:

| Requirement | Existing test | Missing boundary | Planned proof |
| --- | --- | --- | --- |
| Happy path | `test_happy_path` | none | retain |
| Missing input | none | error path | new failing test |
| Single-line form | none | whitespace shape | parameterized regression |

For bulk expansion, rank targets by **Testability × Impact** (high=3, medium=2, low=1). Pure,
frequently executed entry points come before obscure subprocess wrappers. A campaign-specific
numeric floor is a planning parameter, not a universal definition of adequate coverage.

### 2. Run red-green-refactor

```bash
python3 -m pytest tests/unit/test_component.py -v  # RED: expected failure on the missing behavior
# implement the smallest behavior change
python3 -m pytest tests/unit/test_component.py -v  # GREEN
# refactor without changing the contract, then rerun
```

Before you start the implementation, inspect each red failure. Separate assertion failures on the
missing behavior from setup or lifecycle guard exceptions that occur before the assertion. Repair
the fixture for each setup failure and rerun the red phase. Report the counts separately. A test
that stops in setup does not show that its behavior assertion fails.

Use Arrange-Act-Assert. Test normal, edge, and error behavior rather than private line structure.
When an audit is already fully covered, avoid duplicate tests. Update the requirement mapping
when it has a consumer, run relevant checks, and continue any remaining requested work.

### 3. Select the correct test seam

- Pure function: call directly.
- Filesystem: build the exact expected hierarchy under `tmp_path`.
- Subprocess: patch `<consumer_module>.subprocess.run`; cover timeout, `OSError`, and nonzero exit.
- Availability: patch `<consumer_module>.shutil.which`.
- CLI: pass realistic arguments, capture constructed config, and exercise continue/error behavior.
- Module constant: `patch("pkg.mod._REPO_ROOT", tmp_path)` and reproduce expected subdirectories.
- Concurrent UI: set the already-running state explicitly rather than racing a thread.
- Multiprocessing manager semantics: use a real managed context when mocks cannot reproduce proxy
  event/dictionary behavior.

```python
from unittest.mock import MagicMock, patch

def test_timeout_is_reported() -> None:
    with patch("pkg.validator.subprocess.run") as run:
        run.side_effect = subprocess.TimeoutExpired(cmd="tool", timeout=5)
        result = Validator().validate()
    assert "timed out" in (result.error_message or "").lower()
```

For extracted session drivers, preserve contract shapes:

```python
module = "pkg.post_merge_processor"
with patch(f"{module}.invoke_session", return_value=("stdout", None)) as invoke:
    result = processor.run_step(issue=1, pr=2)
assert invoke.call_args.kwargs["cwd"] == expected_worktree
assert result is True
```

Use a named helper for exception injection and a dedicated factory for materially different option
sets. Do not mutate an ephemeral `MagicMock` returned by another helper.

### 4. Diagnose parsing and refactor regressions

For line-oriented formats, avoid whole-string trimming when leading characters carry meaning:

```python
# Broken for `git status --porcelain`: removes the significant leading space.
lines = stdout.strip().split("\n")

# Preserves each line’s leading status columns.
lines = stdout.splitlines()
```

If multiple unrelated branches fail after a config refactor:

1. Reproduce on the current base to classify pre-existing versus introduced.
2. Identify the changing commit and compare old/new layouts.
3. Trace every `.parent` and configured root.
4. Recreate the full production-relative tree inside `tmp_path`.
5. Extract one fixture builder and apply it to all affected tests.

### 5. Guard import layers

```python
def _run_import(code: str) -> subprocess.CompletedProcess[str]:
    return subprocess.run([sys.executable, "-c", code], capture_output=True, text=True)

def test_packages_import_in_both_orders() -> None:
    for code in ("import pkg.low, pkg.high", "import pkg.high, pkg.low"):
        result = _run_import(code)
        assert result.returncode == 0, result.stderr

def test_low_layer_does_not_import_high_layer() -> None:
    offenders: list[str] = []
    for path in sorted(LOW_DIR.rglob("*.py")):
        for node in ast.walk(ast.parse(path.read_text(encoding="utf-8"))):
            if isinstance(node, ast.ImportFrom) and (node.module or "").startswith("pkg.high"):
                offenders.append(f"{path}:{node.lineno}")
    assert not offenders, offenders
```

Also handle `ast.Import` aliases. Locate packages through `__file__` so the guard works in editable
and installed layouts.

### 6. Verify discovery, coverage, and CI

```bash
python3 -m pytest tests/unit/<focused-file>.py -v
python3 -m pytest tests/unit/<area> -v --tb=short
<package-manager> run python -m pytest
<package-manager> run python -m pytest tests/unit/<file>.py \
  --cov=pkg.module --cov-report=term-missing --no-cov-on-fail
git diff --check
```

For `scripts/agents/*.py`, mirror `tests/unit/scripts/agents/` and include `__init__.py` when that
repository’s discovery rules require a package. Inspect `.github/workflows/*.yml` for manual test
lists. If new tests require structured docstrings, apply `What:`/`Executes:`/`Why:` only to the new
tests, then use an AST audit rather than prose-string assertions.

## Examples

### Quoted single-line status regression

Parameterize porcelain lines such as ` M "path with spaces/file.py"`, unicode paths, and `??`.
Provide `stdout = line + "\n"`, inspect the staged argv, assert the unquoted path is present, and
assert the quoted form is absent. A multi-line-only fixture will miss the leading-space bug.

### All-covered request

If a hash-coverage issue’s requirements already map to existing equality and shape tests, create
no duplicate test. Record the mapping in the accepted project location, run the focused and full
suites, and close with evidence that the audit found no gap.

### Seam, message, or declared-value change with sibling drivers

A change reshaped a shared test context and rewrote a command’s refusal text. The primary test
file was updated, but two sibling files still built the old context and asserted the retired
text. A search of the whole test tree for the old attribute name and a fragment of the old text
found both before the next push; CI then confirmed that no other consumer remained.

A path policy gained an exact declared mode for a managed root. The primary test module moved its
fixture builders to the declared mode, but sibling modules still built the root at the retired
mode; a fail-closed guard refused each root at open and reported the declared-mode check, so
dozens of tests failed before their assertions ran. A sweep of the whole test tree for the
retired literal found every driver, the fixtures moved to the declared mode, and focused runs of
the affected files passed.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Failure 1 | Write before searching | Duplicates sibling tests and stale issue filenames | Search all tests and build the matrix first |
| Failure 2 | Patch `subprocess.run` globally | Misses or overreaches the consumer binding | Patch the namespace used at runtime |
| Failure 3 | Mock wrong return shape | Unpacking or attribute access fails for the mock, not the product | Mirror tuple/object/direct-return contracts exactly |
| Failure 4 | Assert `cwd` positionally | Keyword-only call data is absent from `args` | Use `call_args.kwargs["cwd"]` |
| Failure 5 | Depend on thread timing | Fast mocks finish before the assertion | Set the running state explicitly |
| Failure 6 | Re-import in-process | `sys.modules` hides cold-import cycles | Spawn a fresh interpreter for each order |
| Failure 7 | Walk only `tree.body` | Misses nested and lazy imports | Use `ast.walk` |
| Failure 8 | Add files only locally | Manual CI shards never execute them | Update the consuming workflow or manifest |
| Failure 9 | Share one checkout across workers | Branch and staging state collide | One worktree and explicit ownership per shard |
| Failure 10 | Apply new docstring rules retroactively | Produces unrelated prose churn | Gate only new tests unless policy says otherwise |
| Failure 11 | Use a generator-throw lambda | Obscures the intended exception boundary | Use a named raising helper |
| Failure 12 | Update only the primary test file after a seam or message change | Sibling test files still drove the old seam or asserted the retired text, and CI failed them | Search the whole test tree for the old name and old text; update every consumer in the same change |
| Failure 13 | Update only the module a policy or contract change names | Sibling fixtures still built the resource at the retired declared value; the fail-closed guard refused them at builder entry with the declared-value check, not at the assertion under test | After a declared-value change, search the whole test tree for the old literal and align or derive every fixture |
| Failure 14 | Treated a nonzero failure count as a complete red-phase result | An all-failed run included one test that stopped in a lifecycle guard because its setup omitted required state, before its behavior assertion ran | Inspect each red failure; separate missing-behavior assertions from setup defects, repair setup, and rerun |
## Results & Parameters

| Parameter | Contract |
| --- | --- |
| Red phase | Each failure must reach the intended assertion for the missing behavior; separate setup failures before the assertion and report the assertion mismatch |
| Patch target | Namespace looked up by the code under test |
| Parser matrix | Include materially distinct line/input shapes |
| Import guard | Fresh interpreter, both orders, recursive AST walk |
| Coverage report | State focused module and repository-wide scope separately |
| Broad campaign | Current-tree manifest, isolated worktrees, explicit CI discovery |
| Historical script floor | Cover at least 50% only when the scoped campaign inherits that target |

## Output Contract

Return the audited requirement matrix, red/green evidence, files changed, exact focused and full
commands, test and coverage results with scope, any CI-discovery update, and remaining unverified
boundaries. Do not claim new coverage when existing tests were merely rediscovered.

## Companions

- [Case notes](./tdd-workflow-and-test-coverage-expansion.notes.md)
- [Version history and superseded snapshot](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/tdd-workflow-and-test-coverage-expansion.history)

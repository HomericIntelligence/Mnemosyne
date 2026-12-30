---
name: library-product-import-boundary-enforcement-test
license: BSD-3-Clause
description: "Test that library imports do not pull product-layer or optional dependencies into the base package. Use isolated import evidence and explicit allowed boundaries. Also use when a module move could leave a boundary guard matching fewer import forms or fewer files than it did, when a guard walks a conformance fixture import closure, when a project import does not resolve, or when a string-literal `getattr` can hide a module attribute."
category: testing
date: 2026-12-30
version: "1.3.0"
user-invocable: false
verification: verified-ci
tags: []
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/library-product-import-boundary-enforcement-test.history"
history-cleanup-date: "2026-09-20"
---

## Overview

When a heavy "product" layer (CLI/automation code with deps like `curses`,
`pydantic`, `fcntl`) is co-located in the same distribution as a lean utility
"library", the base `import pkg` surface must stay cheap. If product modules
leak into the base import path, every consumer of the library pays the cost of
loading the product's dependency tree, and the dependency arrow that an ADR
declares (product → library, never the reverse) silently rots.

This skill captures two complementary regression tests that enforce the
boundary mechanically, the CI install-string guard needed once product
dependencies move out of the base dependency set, plus the hard-won gotchas
that make them correct rather than flaky. It was learned driving
**ProjectHephaestus PR #997 (issue #711)** to green CI — documenting and
gating `hephaestus.automation` as an opt-in product layer behind a
`[automation]` optional extra, with the contract written in
`docs/adr/0001-automation-library-boundary.md` — then amended after
**ProjectHephaestus PR #1730 (issue #1728)** fixed CI collection failures from
pip jobs that did not install that extra.

The 2026-11 amendment adds the gaps that a large module restructure exposes. A
boundary guard can pass while it checks less than before. Three forms escape
the simple recipe: relative imports, files that move into a subdirectory, and
string-denoted module paths.

The fail-closed amendment adds two more ways a guard can lose coverage. A
project import that does not resolve can be skipped instead of reported. A
string-literal `getattr` on a module object can hide the target from import
nodes. Attribute-name substring checks also do not prove that no publisher,
label, or recovery callable is reachable. Use the static import closure as that
evidence.

The two tests:

1. **Import-surface test (subprocess-isolated)** — assert `import pkg` does NOT
   add forbidden modules to `sys.modules`. Runs in a fresh interpreter because
   pytest pre-pollutes `sys.modules`.
2. **Static import check** — walk the library tree and flag every import that
   **resolves** to the product layer, in absolute and relative form. This proves
   the dependency arrow points only one way.

## When to Use

Use this skill when:

- You are gating a heavy product subpackage (`curses`/`pydantic`/`fcntl`-style
  deps) behind an optional extra so the base `import pkg` stays lean.
- You need a test that asserts `import pkg` does not pull forbidden modules into
  `sys.modules`.
- A CI import-surface test gives false failures because **pytest itself**
  preloads the forbidden dependency (e.g. `pydantic`) before your assertion
  runs.
- A dependency such as `pydantic` was intentionally moved from base
  dependencies into a product optional extra, and pip-based CI jobs now fail
  during pytest collection with `ModuleNotFoundError`.
- Workflow tests need to lock down `pip install -e ".[dev,...,automation]"`
  strings so future CI edits do not accidentally test product modules without
  product dependencies.
- You want to enforce a one-way dependency arrow declared in an ADR (product →
  library, never library → product) with a mechanical regression test rather
  than code review vigilance.
- A static guard walks the transitive import closure of a test fixture or
  external driver.
- An imported project module does not resolve to a file, and you must decide
  whether the guard fails closed.
- A module can be accessed through a string-literal `getattr` call, or a test
  claims that no production authority callable is reachable.

## Verified Workflow

The boundary is documented in an ADR (e.g. `docs/adr/0001-...`) and enforced by
two tests placed under the **mirrored** test path
(`tests/unit/validation/`, not `tests/unit/` root) per the
test-tree-mirrors-package convention.

### Quick Reference

| Goal | Technique | Critical detail |
| --- | --- | --- |
| Assert `import pkg` stays lean | Subprocess import-surface test | Run in `sys.executable -c`, parse a printed `LEAKED:` line — never in-process |
| Forbidden modules list | `curses`, `pydantic`/`pydantic.*`, `pkg.product.*` | NEVER include `fcntl` — stdlib `pathlib` loads it transitively on POSIX |
| One-way dependency arrow | AST walk over `LIB_ROOT.rglob("*.py")` | Skip paths whose parts contain the product package name |
| Gate heavy deps | `[project.optional-dependencies] automation = [...]` | Don't duplicate base deps (e.g. `tzdata`) into the extra |
| CI collectors for product tests | `pip install -e ".[dev,schema,automation]"` / `pip install -e ".[dev,automation]"` | Add the product extra to pip jobs that import product modules; do not re-add the dep to base |
| Keep docs honest | ADR / test-docstring / pyproject must agree | Verify enumerated facts (script counts) against the actual codebase |
| Match every import form | `ast.walk` + `importlib.util.resolve_name(base, package)` | A text check such as `line.startswith("from pkg.product")` misses `from .product import x` |
| Keep the population current | `Path.rglob("*.py")` or `git ls-files` | A non-recursive `dir/*.py` glob silently drops files that move into a subdirectory |
| String-denoted module paths | AST check over `patch()` / `setattr()` / `import_module()` literals | Import guards never read them; assert that each target imports before and after a move |
| Unresolved project import | Raise an error or return a finding | Do not skip it; a missing or renamed module must not disappear from the closure |
| String-literal `getattr` on a module | AST scan with local module aliases | Probe `import os; getattr(os, "system")`; a call-name-only list misses it |
| Authority absence evidence | Static import closure | An attribute-name substring test passes for any object whose names avoid the words |

**1. Subprocess-isolated import-surface test.** Run the import in a fresh
interpreter and parse a printed marker. Doing this in-process is meaningless:
pytest already imports `pydantic`, so `sys.modules` is pre-polluted and the
assertion false-passes.

```python
import subprocess
import sys

code = (
    "import sys\n"
    "before = set(sys.modules)\n"
    "import hephaestus  # noqa: F401\n"
    "after = set(sys.modules)\n"
    "new = after - before\n"
    "leaked = sorted(m for m in new if m == 'curses' or m == 'pydantic' "
    "or m.startswith('pydantic.') or m.startswith('hephaestus.automation'))\n"
    "print('LEAKED:' + ','.join(leaked))\n"
)
result = subprocess.run(
    [sys.executable, "-c", code],
    check=True,
    capture_output=True,
    text=True,
)
leaked_line = next(
    line for line in result.stdout.splitlines() if line.startswith("LEAKED:")
)
leaked = [m for m in leaked_line[len("LEAKED:"):].split(",") if m]
assert not leaked, f"import hephaestus leaked forbidden modules: {leaked}"
```

**2. Static import check.** Walk the library tree, skip the product
subpackage itself, and flag every import that resolves to the product layer.
This proves the arrow points only one way (`automation → library`, never the
reverse).

```python
from pathlib import Path
import ast
import importlib.util
import hephaestus

LIB_ROOT = Path(hephaestus.__file__).parent


def package_of(py: Path) -> str:
    """Package name of the importing module (its parent directory)."""
    return ".".join(py.parent.relative_to(LIB_ROOT.parent).parts)


def product_imports(py: Path) -> list[str]:
    """Names that this module imports from the product layer, in any form."""
    hits = []
    tree = ast.parse(py.read_text(encoding="utf-8"))
    for node in ast.walk(tree):
        names: list[str] = []
        if isinstance(node, ast.Import):
            names = [alias.name for alias in node.names]
        elif isinstance(node, ast.ImportFrom):
            base = "." * node.level + (node.module or "")
            names = [importlib.util.resolve_name(base, package_of(py))]
        hits.extend(n for n in names if n.startswith("hephaestus.automation"))
    return hits


violations = []
for py in LIB_ROOT.rglob("*.py"):
    if "automation" in py.relative_to(LIB_ROOT).parts:
        continue  # the product layer may import the library; skip it
    for name in product_imports(py):
        violations.append(f"{py.relative_to(LIB_ROOT)}: {name}")
assert not violations, "library imports product layer:\n" + "\n".join(violations)
```

A text check such as `line.startswith(("from hephaestus.automation", ...))`
misses `from .automation import models`. Resolve each node instead.
`importlib.util.resolve_name` raises on a name that cannot resolve; that is a
defect in the import, so let it raise.

**3. Gate the heavy deps behind an optional extra.** In `pyproject.toml`, the
product layer's dependencies install only via `pkg[automation]`:

```toml
[project.optional-dependencies]
automation = ["pydantic>=2", ...]
```

The base `import pkg` surface stays lean; `pip install pkg[automation]` pulls
the product deps.

**4. The `fcntl` stdlib transitive-load trap (key gotcha).** `fcntl` cannot be
in the forbidden list. Python stdlib `pathlib` transitively loads `fcntl` on
POSIX, so asserting `import pkg` doesn't load `fcntl` gives a
platform-dependent false failure. The contract is about modules the package's
code imports **directly** (`curses`, `pydantic`), not stdlib transitive loads.
Keep the ADR Consequences section and the test docstring consistent — remove
`fcntl` from both so the documentation matches the actual assertion.

**5. Doc / test / config consistency (review findings).**

- ADR enumerated facts must match reality: the ADR listed seven console scripts
  including a non-existent `hephaestus-audit-prs`; the actual count is six.
  Verify enumerated facts against the codebase before claiming them.
- Don't add redundant deps to the optional extra: `tzdata` was already a base
  dependency for library code, so it did not belong in `[automation]`.
- Place the new tests under the mirrored path `tests/unit/validation/`, not
  `tests/unit/` root, per the test-structure-mirrors-package requirement.

**6. Keep pip-based CI collectors in sync with the optional extra.** If pytest
collects product-layer tests, importing those modules during collection is
enough to require the product dependencies. Once a dependency like `pydantic`
has intentionally moved from base into `[automation]`, the fix is to add the
extra to those CI install commands, not to put the dependency back in base.

ProjectHephaestus PR #1730 used these exact workflow strings:

```yaml
# .github/workflows/test.yml unit/matrix jobs
pip install -e ".[dev,schema,automation]"

# .github/workflows/_required.yml unit-tests job
pip install -e ".[dev,schema,automation]"

# .github/workflows/_required.yml integration job
pip install -e ".[dev,automation]"
```

Guard the strings with workflow regression tests so the install contract fails
locally before CI collection fails:

```bash
pixi run pytest tests/unit/ci/test_workflows.py::TestAutomationExtraInstall -v --override-ini=addopts=
```

**7. Re-prove each guard after a file move.** A guard can pass while it
checks less than before. A restructure changes two things at once: the import
forms the guard accepts, and the file set the guard reads. After you move
modules:

- Plant a violation in **relative import form** and in a **nested file**. If
  the guard does not fail, it does not cover the new layout.
- Replace a non-recursive `dir/*.py` glob with `rglob`. A glob that matches
  zero files reports success.
- Check string-denoted module paths (`patch("a.b.c")`,
  `monkeypatch.setattr("a.b.c")`, `importlib.import_module("a.b")`, config
  strings). Import guards do not read them.

The first two gaps below were reproduced with a throwaway package before the
fix was written: the text-prefix check found one product import out of three
(two were relative), and `stages.glob("stages/*.py")` matched zero files after
the move while `stages.rglob("**/*.py")` matched both.

**8. Make the closure guard fail closed.** A closure walk that skips an
unresolved project import loses its guarantee. The guard must raise or return a
finding when a seed module or imported project module does not map to a `.py`
or `__init__.py` file. Add a regression with a nonexistent module name. The
same rule applies to dynamic attribute access:

```python
import ast


def is_module_literal_getattr(node: ast.AST, module_aliases: set[str]) -> bool:
    if not (isinstance(node, ast.Call) and isinstance(node.func, ast.Name)):
        return False
    if node.func.id != "getattr" or len(node.args) < 2:
        return False
    target, attribute = node.args[:2]
    return (
        isinstance(target, ast.Name)
        and target.id in module_aliases
        and isinstance(attribute, ast.Constant)
        and isinstance(attribute.value, str)
    )


tree = ast.parse("import os\ngetattr(os, 'system')\n")
assert any(is_module_literal_getattr(node, {"os"}) for node in ast.walk(tree))
```

Collect module aliases from `import` and `from ... import` nodes. Flag
`getattr(<module or module attribute>, "<literal>")` as a dynamic import form.
Use the static closure to prove that no publisher, label, or recovery callable
is reachable. Do not use attribute-name substrings as that evidence.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| In-process import-surface check | Asserted forbidden modules absent from `sys.modules` inside the pytest process | pytest preloads `pydantic`, so `sys.modules` is already polluted → assertion meaningless / false-passing | Run the check in a fresh interpreter via `subprocess.run([sys.executable, "-c", ...])` and parse a printed marker |
| Forbid `fcntl` in the surface assertion | Added `fcntl` to the leaked-module list | stdlib `pathlib` transitively loads `fcntl` on POSIX → platform-dependent false failure | Only forbid modules the package imports directly (`curses`, `pydantic`); exclude stdlib transitive loads |
| `tzdata` in `[automation]` extra | Listed `tzdata` under the optional automation extra | `tzdata` was already a base dependency for library code → redundant | Don't duplicate base deps into optional extras; audit the base list first |
| Tests at `tests/unit/` root | Placed new boundary tests in `tests/unit/` directly | Project requires the test tree to mirror package structure (`validation/`) | Place enforcement tests under the mirrored subdir, e.g. `tests/unit/validation/` |
| ADR listed seven scripts | ADR enumerated console scripts including non-existent `hephaestus-audit-prs` | Drifted from reality (six scripts) → review caught it | Verify enumerated facts in ADRs against the actual codebase before claiming them |
| CI jobs kept installing only `.[dev,schema]` / `.[dev]` | Main moved `pydantic` out of base into `[automation]`, but unit/matrix jobs still installed `pip install -e ".[dev,schema]"` and integration installed `pip install -e ".[dev]"` | Pytest collection imported `hephaestus.automation.*` and failed with `ModuleNotFoundError: No module named 'pydantic'` | Add the product extra to every pip-based CI job that collects product-layer tests |
| Re-adding `pydantic` to base | Considered treating CI failure as a missing base dependency | That would undo the intentional library/product boundary and make lean base installs pull product deps again | Preserve the boundary; fix the CI environment that exercises product modules |
| Targeted pytest without clearing repo addopts | Ran a partial pytest command without `--override-ini=addopts=` | The repo coverage gate tripped even though the focused workflow test was the intended verification | For focused local verification in this repo, use `--override-ini=addopts=` |
| First pixi run under sandbox DNS limits | `pixi run pytest ...` failed with `curl: (6) Could not resolve host: github.com` | Dependency resolution needed network access outside the sandbox | Re-run the same verification with network approval; do not treat DNS failure as test failure |
| Text-prefix boundary guard | Checked each line with `line.startswith(("from hephaestus.automation", "import hephaestus.automation"))` | Misses `from .automation import x`; a restructure that leans on relative edges passes the guard and ships a silent breach | Walk the AST and resolve each import node with `importlib.util.resolve_name(base, package_of(importing_module))` |
| Non-recursive glob in a path guard | Scoped a stage guard with `stages.glob("stages/*.py")` | After modules move into `stages/<stage>/`, the glob matches only the files that stayed; the guard passes with less coverage | Use `rglob`, and plant a violation in a nested file to prove the guard still fires |
| Auditing string targets by regex | Counted `patch("a.b.c")` literals with a grep to claim "all targets updated" | `patch.object`, `monkeypatch.setattr("a.b.c")`, `importlib.import_module("a.b")`, and config strings are invisible to the pattern | Validate every string-denoted module path with an AST check that asserts the target imports |
| Skipping an unresolved project import | Returned an empty closure for a nonexistent project module with no finding | A future or renamed forbidden module disappears from the guard | Fail closed with an error or finding for every unresolved project import, and add a regression |
| Scanning dynamic imports by call name only | Checked a fixed set of call names and left an attribute name in the set as a no-op | A string-literal `getattr(os, "system")` produced no finding | Collect local module aliases and flag `getattr` with a string-literal attribute on a module object |
| Attribute-name substring as authority evidence | Checked driver attribute names for words such as publisher, label, or recover | Any object whose attribute names avoid those words passes, so the test proves no absence | Use the static import closure and the forbidden-module scan as the authority evidence |

## Results & Parameters

**Outcome:** ProjectHephaestus PR #997 (issue #711) merged green on 2026-06-12.
The `hephaestus.automation` product layer is now documented in
`docs/adr/0001-automation-library-boundary.md`, gated behind the
`[automation]` optional extra, and enforced by two regression tests under
`tests/unit/validation/`. ProjectHephaestus PR #1730 (issue #1728) later
extended the same boundary to CI: pip-based workflow jobs that collect
automation tests install `[automation]`, and workflow regression tests lock the
install strings down.

The fail-closed amendment records a guard that raises on unresolved project
imports, rejects module-literal `getattr`, and uses the static closure for
authority evidence.

**Parameters / knobs:**

| Parameter | Value used | Notes |
| --- | --- | --- |
| Forbidden modules | `curses`, `pydantic`, `pydantic.*`, `pkg.product.*` | Modules the package imports *directly*; never stdlib transitive loads |
| Excluded from forbidden list | `fcntl` | `pathlib` loads it on POSIX — would cause platform-dependent false failure |
| Import-surface isolation | `subprocess.run([sys.executable, "-c", code], check=True, capture_output=True, text=True)` | Fresh interpreter; parse the `LEAKED:` line from stdout |
| Grep skip rule | `"automation" in py.relative_to(LIB_ROOT).parts` | Product layer may import library; skip it |
| Optional extra | `[project.optional-dependencies] automation = [...]` | Heavy deps install only via `pkg[automation]` |
| Test location | `tests/unit/validation/` | Mirror the package structure, not `tests/unit/` root |
| Unit/matrix CI install | `pip install -e ".[dev,schema,automation]"` | Required when unit collection imports automation modules and schema tests still need schema deps |
| Required unit install | `pip install -e ".[dev,schema,automation]"` | Same collection boundary in `_required.yml` |
| Required integration install | `pip install -e ".[dev,automation]"` | Integration jobs import automation but do not need schema extra |
| Unresolved project import | Raise an error or return a finding | Never skip a missing seed or transitive project module |
| Literal `getattr` on a module | Finding when target is an import-bound module alias | Includes module attributes such as `importlib.machinery` |
| Authority evidence | Static import closure with forbidden-module findings | Replaces attribute-name substring checks |

**ProjectHephaestus PR #1730 verification:**

```text
pixi run pytest tests/unit/ci/test_workflows.py::TestAutomationExtraInstall -v --override-ini=addopts=
# 2 passed

pixi run pytest tests/unit/ci/test_workflows.py tests/unit/automation/test_claude_timeouts.py tests/unit/automation/test_timeout_cli_threading.py tests/unit/automation/test_package_imports.py -v --override-ini=addopts=
# 168 passed

gh pr checks 1730
# all checks passed
```

**Two short test bodies (verbatim).** Import-surface check:

```python
code = (
    "import sys\n"
    "before = set(sys.modules)\n"
    "import hephaestus  # noqa: F401\n"
    "after = set(sys.modules)\n"
    "new = after - before\n"
    "leaked = sorted(m for m in new if m == 'curses' or m == 'pydantic' "
    "or m.startswith('pydantic.') or m.startswith('hephaestus.automation'))\n"
    "print('LEAKED:' + ','.join(leaked))\n"
)
result = subprocess.run([sys.executable, "-c", code], check=True, capture_output=True, text=True)
# parse the LEAKED: line, assert empty
```

Static import core (AST form):

```python
LIB_ROOT = Path(hephaestus.__file__).parent
for py in LIB_ROOT.rglob("*.py"):
    if "automation" in py.relative_to(LIB_ROOT).parts:
        continue
    tree = ast.parse(py.read_text(encoding="utf-8"))
    for node in ast.walk(tree):
        if not isinstance(node, ast.ImportFrom):
            continue
        base = "." * node.level + (node.module or "")
        if importlib.util.resolve_name(base, package_of(py)).startswith("hephaestus.automation"):
            violations.append(f"{py.relative_to(LIB_ROOT)}:{node.lineno}")
assert not violations
```

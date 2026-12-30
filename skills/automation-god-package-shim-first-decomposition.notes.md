# Automation God-Package Shim-First Decomposition — Notes

## Case index

| Case | Source | Verification | Disposition |
| --- | --- | --- | --- |
| Consolidate four Claude-agent modules around one canonical owner | [ProjectHephaestus issue #1441](https://github.com/HomericIntelligence/ProjectHephaestus/issues/1441) | `verified-local`: Ruff, mypy, 145 focused tests | Retained explicit re-export and sorted `__all__` guidance |
| Move three state modules into `state/` | [ProjectHephaestus issue #1443](https://github.com/HomericIntelligence/ProjectHephaestus/issues/1443) | `verified-local`: Ruff, mypy, 2,284 automation tests | Retained whole-test-tree patch-seam sweep and selective shim/canonical targets |
| Cross-test patching after symbol moves | [ProjectHephaestus issue #1813](https://github.com/HomericIntelligence/ProjectHephaestus/issues/1813) | `verified-local`: 41-test automation-loop suite | Retained runtime lookup-context rule |
| Proposed 52-file split into eight domains | [ProjectHephaestus issue #1177](https://github.com/HomericIntelligence/ProjectHephaestus/issues/1177) | `unverified`: plan only | Preserved as scale context, not executed evidence |
| Cross-tree batch move with repo-wide compatibility shims (multi-PR) | Session-derived; generalized, no public source | `verified-local`: import smoke with AST binding completeness, graph gate, focused suites; first unit merged after review | Added the reference-form enumeration, shim scan artifact, `-m` invocation, and rebase re-sweep rules |

## Migration inventory

For each moved module, record:

| Field | Required evidence |
| --- | --- |
| Canonical destination | Domain and dependency direction |
| Public exports | Explicit symbol list and `__all__` |
| Old-path shim | Identity smoke result |
| Internal importers | Canonical target or justified shim retention |
| Patch/monkeypatch sites | Runtime lookup target after move |
| Logger/reload/caplog sites | Canonical module identity |
| Optional-extra boundary | Base import remains dependency-light |
| Focused/full checks | Command and observed result |

## Nuance from executed cases

- A flat-path patch remained correct when execution still occurred in the flat shim context; a
  canonical-path patch was required when moved code called its sibling directly.
- Imported-into names were the source of four failures missed by the nearest-module plan.
- Explicit `name as name` shims did not require F401 suppression; adding one would trigger RUF100.
- Ruff's RUF022 sorting takes precedence over visual domain grouping inside `__all__`.
- Boundary tests must be read before updating allowlists; path and direction matter.
- The cross-tree batch move showed that a dotted-path sweep is not a complete sweep: the review
  found one patch string, one provenance string, and four doc references that named the old path.
  The scan-shaped patch failure (a shim attribute patch is inert against a canonical reader) and the
  rglob scan that matches the shim itself were the two failure modes that a test suite caught only
  after the first push.

## Reference-form inventory

For each moved module, sweep every form and record the result. The sweep is a list of exact
word-boundary replacements plus the structural forms below.

| Reference form | Sweep | Failure mode when missed |
| --- | --- | --- |
| Dotted import and string target (`from pkg.mod import X`, `patch("pkg.mod.X")`, `import_module("pkg.mod")`) | Word-boundary regex over source, tests, scripts | Stale import; inert patch |
| Root-package import (`from pkg import <module>`, single, aliased, mixed, parenthesized) | Line-structured rewrite that splits moved names from staying names | Module resolves through the shim; patch on the shim is inert |
| File-path strings in scan or audit data (module lists, per-site classification keys) | Grep for `src/<pkg>/<module>.py` and bare module filenames in expected sets | Source-scan test fails on stale or missing keys |
| Provenance strings (`path:line`) and tool configs that name paths | Grep for the old file path in config and constant tables | Provenance points at a shim; scanner override names a missing file |
| Derived data keys that embed the module name (duration maps keyed by node ID with a module parameter) | Grep for the module name inside data-file keys | Stale data key; duration lookup falls back to a default |
| Module invocation sites (`-m pkg.mod`) in templates, scripts, service definitions | Grep for `-m <old.path>`; move the site to the canonical path | Shim forwards no `__main__`; silent no-op |
| Living documentation | Grep for old dotted and file paths in docs; dated records are excluded | Docs name a path that is a shim |

Binding-completeness check for the shim `__all__`: parse the canonical module, collect every
top-level binding (import, class, function, assignment, annotated assignment), subtract
`__future__` names, and assert each is an attribute of the imported shim. Conditional and
type-checking names are not runtime attributes; do not forward them, because the shim import would
fail at runtime.

## Evidence boundary

The merge, three-module split, and patch corollary are locally verified. The 52-file decomposition
remains a proposal and must be re-inventoried against the current repository before implementation.
The cross-tree batch rules come from one multi-PR migration: the first unit merged after independent
review, and the reference-form failures above were found by that review and by local test runs.

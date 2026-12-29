---
name: deprecated-api-removal-plan-review
license: BSD-3-Clause
description: "Review deprecated-API removal plans against current callers, migration policy, and compatibility evidence. Also use when the removal is operator-facing (environment variables, file locks, fail-closed checks): require the plan to name the policy basis, the operator procedure book, the ordered transition, the rollback to the previous release, and a verification that does not trust the author's own grep terms. Also use when a change retires a rule or decision option from procedure text: require the residue check to cover every artifact that states the rule and every pointer to the retired decision authority, not only the retired option word."
category: architecture
date: 2026-06-26
version: "1.2.0"
user-invocable: false
verification: unverified
tags:
  - planning
  - plan-review
  - deprecated-api
  - api-removal
  - public-api
  - compatibility
  - lazy-imports
  - exports
  - grep-inventory
  - unverified-assumptions
  - migration-docs
  - operator-migration
  - rollback
  - deprecation-policy
  - removal-order
  - self-referential-verification
  - rule-retirement
  - decision-option-retirement
  - residue-check
  - carrier-coverage
  - retired-authority-pointer
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/deprecated-api-removal-plan-review.history"
history-cleanup-date: "2026-09-20"
---

# Deprecated API Removal: Plan Review Risk Capture

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-06-26 |
| **Objective** | Capture how to review plans that remove deprecated public API shims, aliases, or compatibility wrappers, with special focus on caller-inventory risk, public-surface completeness, semver/policy compatibility, and replacing deprecation-warning tests with absence guards plus canonical API coverage. Include the operator-facing case: removing environment variables, file locks, or fail-closed checks from a deployed system. |
| **Outcome** | Planning guidance only. The source plan proposed removing deprecated shims and updating exports, tests, and docs, but the implementation was not executed and no CI result was observed. |
| **Verification** | unverified - produced from an implementation plan, not from an executed implementation or CI result. |

This skill is about the **plan-review risk surface** for removing deprecated APIs. It is not a
general deprecation policy and it is not proof that any specific deprecated symbol is safe to
delete. Treat every caller count, file path, and line number in a removal plan as stale until
the current checkout proves it.

## When to Use

- Reviewing or authoring an implementation plan that deletes deprecated functions, classes,
  constants, shims, aliases, or warning wrappers from a public package.
- The plan claims "zero production callers", "only exports/tests/docs remain", or similar based
  on grep output.
- The change touches package public surfaces: implementation modules, subpackage `__init__.py`
  files, top-level lazy imports, `_LAZY_IMPORTS`, `_LAZY_EXPORTS`, `__all__`, `__getattr__`, or
  generated API docs.
- Deprecation-warning tests are being deleted or rewritten because the symbol should no longer
  exist.
- The plan relies on issue text, remembered session context, previously cited file paths, line
  numbers, docs, or API names without opening the current files in the current run.
- Downstream compatibility matters: CLI users, plugin consumers, integration imports, or external
  packages may import names that do not appear in the obvious in-repo production grep.
- The removal changes the operator contract of a deployed system: it removes environment
  variables, removes file locks, or converts failing-closed checks into logged warnings.
- A plan cites a deprecation policy to argue that no notice window applies to the removed surface.
- The verification of a documentation deliverable is a set of `grep` assertions that the same
  change writes.
- A change retires a rule or a decision option from procedure text, and the plan verifies removal
  with a must-be-absent grep over one document.

## Proposed Workflow

> **Warning:** This workflow has not been validated end-to-end. Treat as a hypothesis until CI confirms.

### Quick Reference

```bash
# Replace OLD_NAME and NEW_NAME with the deprecated and canonical API names.
OLD_NAME="retry_with_jitter"
NEW_NAME="retry_with_backoff"

# 1. Capture an auditable caller inventory. Do not rely on an unscoped grep snippet.
git grep -n "$OLD_NAME" -- '*.py' '*.pyi' 'pyproject.toml' 'docs/**' 'tests/**' 'scripts/**'
git grep -n "from .* import .*${OLD_NAME}\\|import .*${OLD_NAME}" -- '*.py' '*.pyi'

# 2. Check every public surface, not just the implementation module.
git grep -n "$OLD_NAME" -- '*/__init__.py' '**/__init__.py' '*.pyi'
git grep -n "$OLD_NAME" -- '*README*' 'docs/**' 'CHANGELOG*' 'COMPATIBILITY*' 'MIGRATION*'
git grep -n "__all__\\|_LAZY_IMPORTS\\|_LAZY_EXPORTS\\|__getattr__\\|__dir__" -- '*.py'

# 3. After removal, prove the old name is absent from Python surfaces and import paths.
git grep -n "$OLD_NAME" -- '*.py' '*.pyi' 'tests/**' 'docs/**' ':!docs/changelog/**'
python - <<'PY'
import importlib

checks = [
    ("pkg.module", "retry_with_jitter"),
    ("pkg.subpackage", "retry_with_jitter"),
    ("pkg", "retry_with_jitter"),
]
for module_name, attr in checks:
    module = importlib.import_module(module_name)
    assert not hasattr(module, attr), f"{module_name}.{attr} still exists"
PY

# 4. Keep canonical behavior pinned while adding absence guards for removed names.
python -m pytest tests/test_config.py tests/test_retry.py tests/test_package_imports.py
ruff check path/to/touched/files.py tests/test_touched_files.py
python -m pytest
```

### Detailed Steps

1. **Treat grep-only caller inventories as the highest-risk assumption.** A plan that says
   "grep found no production callers" is not review-ready until it states the exact commands,
   root directory, tracked/untracked status, include globs, exclude globs, and whether generated
   files, docs, examples, scripts, tests, integration packages, plugin entry points, and type stubs
   were included. Require the reviewer to see the actual command scope, not a summarized count.

2. **Audit dynamic and lazy public surfaces explicitly.** Deprecated APIs often survive through
   a package surface even after the implementation symbol is removed. Review all of these before
   accepting the plan: implementation module, subpackage `__init__.py`, top-level package
   `__init__.py`, lazy import maps, module `__getattr__`, `__dir__`, `__all__`, `.pyi` stubs,
   integration import tests, and docs that list public symbols.

3. **Separate "removed from implementation" from "removed from public contract."** A name can be
   absent from the old implementation file but still importable through a shim, alias, star export,
   namespace package, compatibility module, or docs-generated import path. The plan should name
   every public import path where the old name used to work and require direct absence assertions
   for each one.

4. **Mark memory-derived details as unverified until refreshed.** If the plan uses file paths,
   line numbers, issue scope, docs state, or API names from memory or earlier session context
   without opening the current files, mark those facts unverified. Require a freshness pass before
   implementation so stale issue text or prior review notes do not become the edit script.

5. **Review semver and policy compatibility before reviewing mechanics.** Deprecated does not
   automatically mean removable. The plan should cite the project's compatibility policy, release
   phase, deprecation window, changelog/migration guidance, and any external promises. If the policy
   does not permit removal yet, the correct review result is NOGO even if the code edit is simple.

6. **Replace warning tests with absence guards plus canonical coverage.** Removing a deprecated
   symbol usually means deprecation-warning tests should not simply disappear. Require tests that
   assert the old name is absent from every public surface, and keep or add canonical API tests for
   the replacement behavior. Otherwise a plan can delete behavior coverage while claiming it only
   deleted compatibility coverage.

7. **Check downstream and operational consumers.** In-repo production imports are not the whole
   audience. Search CLI entry points, plugin examples, generated docs, notebooks, integration tests,
   packaging metadata, and any repo-local compatibility policy. If the project has sibling repos or
   published plugin surfaces, the plan should state whether they were checked or explicitly out of
   scope.

8. **Make verification prove absence and replacement behavior.** A strong plan includes a no-reference
   grep over Python surfaces, direct import/`hasattr` assertions for the removed names across
   module/subpackage/top-level packages, focused tests for affected config/retry/import behavior,
   lint on touched files, and the full suite when feasible.

9. **Check the policy exclusion, not only the policy window.** When a plan says a removal needs no
   notice window, open the policy page and read which surfaces the policy excludes. A plan that
   cites the window rules but omits the excluded-surface list can approve a removal that policy
   never covered. Quote the excluded-surface entries that name the removed surface, such as
   environment variables or deployment contracts. If the surface is excluded, the plan must supply
   another notice channel and must use the policy's own terms, not "no notice is required".

10. **For an operator-facing removal, require four plan parts.** The deliverable is a procedure
    that an operator runs on a live system. Require all four: (a) an ordered transition with one
    command or one file per step and a stop-at-first-failure rule; (b) the answer to "the removed
    setting is still present after the upgrade", which names the effect and the operator action;
    (c) a rollback to the previous release, with the exact stop, re-activation, and setting
    restoration commands; (d) the updates to the operator procedure book and the environment
    reference, named by path. A plan without a rollback path is a NOGO.

11. **Fix the transition order from the read paths of both releases.** Mixed fleets read old and
    new inputs at the same time. Place each assignment so that the previous release can still find
    its input until its last process exits, and the new release finds the new input before it
    starts. Stop the previous release's foreground daemons before any consistency-checked repair
    and before the new start; an allocation stop does not stop a daemon. Keep the pre-migration
    snapshot of the old settings until the last old-release process is gone. Redact secret values
    in the snapshot and store it outside the roots that the change touches.

12. **State what an ignored setting does after removal.** A removed setting with no reader has no
    effect and produces no warning. The plan must say this in plain text, because an operator who
    sees a set variable expects a warning or an error. It must also say that this silence is not a
    fix path: use the new input, or report a bug in the code. Documentation that still names the
    removed setting is a defect in the deliverable, not a supported path.

13. **Do not accept a verification that the change writes for itself.** `grep -q` checks against
    files that the same change creates only prove that the author typed the searched words. They
    cannot fail when the procedure is wrong. Require at least one check that a different actor
    controls: a strict build of the documentation site, a reviewer against a written checklist,
    a step run against a real system, or a check of the previous release's behavior. Record the
    self-authored grep checks as weak evidence, not as acceptance evidence.

14. **Separate the forward change from the rollback cost.** State which state is additive and
    stays after a rollback (logs, applied migrations, new records) and which state a rollback
    restores. A previous release that restores its failing-closed checks turns every warning the
    new release logged into a stop. The plan must name each such check and the evidence that
    resolves it.

15. **For a rule or decision-option retirement, scope the residue check to every carrier and
    every reference form.** A must-be-absent grep over the procedure page can print nothing while
    the old rule still runs. Two gaps cause this:
    - **Pointer form.** A stale line can route an operator to the retired decision authority or
      record. It names the authority and does not contain the retired option word, so a pattern
      built from the option word misses it.
    - **Other carrier.** The same rule can also be stated in another artifact, such as the
      requirements record or issue description that asks for the change. A search limited to the
      operative page does not read it.

    Build the pattern from the retired option word, its inflections, and the retired authority or
    record identifier. Search every artifact that states the rule. Then run a negative control
    with three injected copies: the retired option word, a pointer-only reference to the retired
    authority, and a copy in each other carrier. Require the check to report each one. State the
    expected residue per carrier instead of "no output".

## Verified Workflow

Not applicable. This skill is `verification: unverified` and the executable guidance is intentionally
under **Proposed Workflow**. The heading exists only because the current ProjectMnemosyne validator
requires a literal `## Verified Workflow` section for flat skill files.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Trust a summarized caller grep | Plan stated no production callers beyond exports/tests/docs, without making the exact grep scope and exclusions reviewable | Grep can miss dynamic imports, lazy exports, type stubs, docs-generated import paths, scripts, examples, plugins, or excluded directories | Require exact commands, globs, exclusions, and candidate-surface classification before accepting a removal plan |
| Delete deprecation-warning tests only | Warning tests were replaced conceptually by removal guards, but the risk is that behavior coverage disappears with the deprecated name | A warning test often covers both the compatibility shim and the canonical behavior it delegates to | Convert warning tests into absence guards for the removed name and keep focused canonical API coverage for the replacement |
| Update only the implementation module | Removal plan focused on deleting shim functions and obvious exports | Public importability may persist through subpackage `__init__`, top-level lazy imports, `__all__`, `__getattr__`, `.pyi` stubs, or docs | Treat public API removal as a surface audit, not a function deletion |
| Rely on remembered file paths or line numbers | Plan used issue/session context and prior file locations as if they were current facts | Files, docs, line numbers, and even issue scope drift while planning branches are open | Mark memory-derived facts unverified and require a freshness pass in the current checkout before implementation |
| Treat zero in-repo callers as policy approval | A plan inferred that no callers means removal is semver-safe | External users, CLI/plugin consumers, and documented compatibility windows are not visible in an in-repo grep | Review compatibility policy, release notes, migration docs, and downstream import surfaces separately from caller count |
| Read only the window section of the deprecation policy | A plan cited the notice-window rules and stated that no window applies to the removed settings | The policy listed the removed surface in an excluded-surface section later on the page, so the window rules never applied and the plan had to name another notice channel | Read the whole policy page; quote the excluded-surface entries that name the removed surface |
| Verify a procedure with greps that the same change writes | The plan's acceptance checks searched the new page for words that the page author chose | The checks pass for any text that contains the words, including a wrong or unsafe procedure | Use a reviewer-controlled check, a strict site build, or a live step; report self-authored greps as weak evidence |
| Remove operator settings in one step | The plan moved credentials and removed the old variables at the same stage | The previous release reads its credential from the environment first, so a rollback after removal would start without it | Order the steps from the read paths of both releases; keep the old input until the last old-release process exits |
| Verify a rule retirement with an option-word grep on the procedure page | The pattern listed the retired option word and its inflections and searched one file | A stop-rule bullet that routed to the retired decision authority carried no option word, and the requirements record still offered the option in its own text, so the check reported no output while both survived | Derive the residue pattern from every reference form, add the retired authority identifier, and search every artifact that states the rule |

## Results & Parameters

### Reviewer Acceptance Criteria

```text
Deprecated API removal plan is reviewable only if it answers:

1. Caller inventory:
   - exact grep/search commands
   - tracked file scope and include/exclude globs
   - dynamic/lazy surfaces checked
   - tests/docs/examples/scripts/integration/plugin paths classified

2. Public surfaces:
   - implementation module
   - subpackage __init__.py
   - top-level package __init__.py
   - __all__
   - lazy import/export maps and __getattr__
   - type stubs
   - integration import tests
   - docs and migration/compatibility pages

3. Policy:
   - semver or release-policy basis for removal
   - deprecation window satisfied or explicitly waived
   - downstream or external consumer risk stated

4. Tests:
   - absence guards for removed names on every public path
   - canonical API coverage for the replacement
   - docs no longer promise removed names
   - full or focused suite named with fallback if full suite is infeasible

5. Operator-facing removal (when applicable):
   - policy page read in full, including the excluded-surface entries that name the surface
   - ordered transition with one command or file per step and a stop-at-first-failure rule
   - effect and operator action when the removed setting is still present after the upgrade
   - rollback to the previous release: stop, re-activation, and setting restoration commands
   - additive state that stays and failing-closed checks that return
   - procedure-book and environment-reference updates named by path
   - at least one check that the change does not write for itself

6. Rule or decision-option retirement (when applicable):
   - residue check covers every artifact that states the rule
   - pattern includes the retired option word and pointers to the retired authority or record
   - negative control injects a pointer-only reference and a copy in each carrier
   - expected residue is stated per carrier, not "no output" alone
```

### Verification Command Set

```bash
# No-reference grep after implementation.
git grep -n 'get_config_value\|retry_with_jitter' -- '*.py' '*.pyi' 'tests/**' 'docs/**'

# Rule or decision-option retirement: search every carrier and the retired authority pointer.
grep -rnE '<retired-option-token>|<retired-authority-id>' <procedure-page> <requirements-record>

# Focused behavior and import-surface checks. Adjust filenames to the repo.
python -m pytest \
  tests/test_config.py \
  tests/test_retry.py \
  tests/test_package_imports.py \
  tests/test_import_surface.py

# Direct absence assertions for removed public names.
python - <<'PY'
import importlib

removed = {
    "package.config": ["get_config_value"],
    "package.retry": ["retry_with_jitter"],
    "package": ["get_config_value", "retry_with_jitter"],
}
for module_name, names in removed.items():
    module = importlib.import_module(module_name)
    for name in names:
        assert name not in getattr(module, "__all__", ()), f"{name} still in {module_name}.__all__"
        assert not hasattr(module, name), f"{module_name}.{name} still resolves"
PY

# Lint touched files, then run the full suite when feasible.
ruff check path/to/touched/files.py tests/test_touched_files.py
python -m pytest
```

### Source Context

| Field | Value |
|-------|-------|
| **Source project** | ProjectHephaestus |
| **Source issue** | GitHub issue #1420 implementation plan |
| **Plan topic** | Remove deprecated API shims `get_config_value()` and `retry_with_jitter()` in favor of canonical `get_setting()` and `retry_with_backoff()`; update exports, tests, and docs. |
| **Plan-specific note** | The plan's claim that `retry_with_exponential_backoff` was out of scope because it had zero matches is itself a grep-derived assumption and should be refreshed before implementation. |
| **Verification level** | unverified - this learning came from the plan, not from executed code or CI. |
| **Operator-facing case** | A plan-review round for a documentation deliverable: a migration and rollback page for an accepted decision that removes environment variables, file locks, and fail-closed checks. The reviewer confirmed the plan's policy claim (the policy excludes environment variables from its window) but found the cited lines were offset. The reviewer also reported the self-referential grep verification as weak evidence. No implementation or live run was observed. |
| **Rule-retirement case** | A read-only plan review for a release procedure that retires a decision option. The plan's residue grep matched only the option word over the procedure page. A stop-rule bullet still routed to the retired decision authority, and the requirements record still offered the option in four sentences, two more than the plan edited. No implementation or live run was observed. |

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| ProjectHephaestus | Issue #1420 planning context | Planning-only capture. No implementation, local test run, or CI result was used to validate the workflow. |
| A deployment project with accepted decision records | Plan review of a documentation-only migration and rollback page | Planning-only capture. The reviewer checked every cited anchor against a clean worktree, confirmed the policy exclusion, and gave a positive plan state. The weak-evidence finding was recorded, not resolved. |
| A release-procedure documentation project | Plan review of a rule-retirement change, 2026-11-07 | Planning-only capture. The review compared the residue pattern and edit list with every carrier and returned a NOGO; no implementation followed. |

---
name: check-reverse-dependencies-before-package-removal
description: "Check a package's reverse dependencies before you uninstall or purge it. The package manager reports which installed packages require it: pip shows Required-by, apt uses apt-cache rdepends, Homebrew uses brew uses --installed. Use when a cleanup, purge, or uninstall task targets installed packages, when a bulk removal list is proposed, or when a package manager refuses a removal because other packages depend on it. If dependents exist, stop, report the blocker, and recommend keeping the package or removing it with its dependent; never force the removal or skip the candidate silently."
category: tooling
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - reverse-dependency
  - package-removal
  - uninstall-safety
  - cleanup
  - purge
  - required-by
  - rdepends
  - dependency-guard
  - bulk-removal
---

# Check Reverse Dependencies Before Package Removal

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a cleanup or purge task from removing a package that other installed packages require. |
| **Outcome** | Operational. A cleanup pass on a development host selected a widely used client SDK package for removal. The package manager's metadata showed that a larger locally installed framework required it. The check surfaced the blocker before the uninstall; the package was kept and the blocker was reported. |

A package can be a target of a removal task and still be a dependency of
software you keep. The package manager already knows which packages require
each candidate. Query that knowledge before every removal. If dependents
exist, the correct action is to stop and report, not to remove the package
and not to drop it from the list without a word.

## When to Use

- A cleanup, purge, deprecation, or hygiene task proposes a list of packages
  to remove.
- You are about to run `pip uninstall`, `apt purge` or `apt remove`,
  `npm remove`, or `brew uninstall` on a package you did not install as the
  top-level product.
- A bulk removal request names packages by category ("remove all the SDKs",
  "purge unused telemetry components") rather than by individual verified
  targets.
- A package manager refuses a removal or prints a dependency warning; you
  must decide whether the warning is evidence or noise.

## Verified Workflow

### Quick Reference

```text
for pkg in removal_candidates:
    dependents = package_manager.reverse_deps(pkg)
    # pip:    pip show <pkg>            -> Required-by: field
    # apt:    apt-cache rdepends --installed <pkg>
    # brew:   brew uses --installed <pkg>
    # npm:    no direct global query; list with `npm ls -g --depth=0`
    #         and inspect each global package's dependency lists

    if dependents:
        STOP - do not remove pkg
        report: pkg is required by <dependents>
        recommend: keep pkg, or remove pkg together with its dependents
        record pkg in the final report as "kept - required by <dependents>"
    else:
        remove pkg; record the result

never bypass a dependency guard with --force or an equivalent flag
during a cleanup task
```

### Suggested Approach

1. Query the manager's own reverse-dependency view for each candidate. Do
   not rely on your belief about what uses the package; the manager's
   metadata is the authority for what is installed and what requires what.
2. If the candidate has dependents, stop the removal of that candidate.
   Report the blocker with the dependent names, the impact of removal, and a
   recommendation: keep the package, or remove it as part of removing its
   dependents.
3. Never skip a blocked candidate silently. A cleanup report must account
   for every candidate: removed, or kept with the reason "required by
   <dependents>". A silent skip hides the blocker and invites a later
   repeat.
4. Treat a refusal or a dependency warning from the manager as evidence of
   dependents, not as noise. Do not reach for `--force`, `--nodeps`, or an
   equivalent override to complete a cleanup removal.
5. If the goal is to remove both a package and its dependents, remove the
   dependents first, then the package. Let the manager's orphan or
   autoremove step handle packages that are no longer required.
6. Re-check after the run: confirm the packages you kept are still
   functional and the packages you removed are gone, and report both lists.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Selected a widely used client SDK package for removal in a cleanup pass on a development host | Built a removal list from package names and categories, then moved to uninstall before checking dependents | The package manager metadata showed the package was required by a larger locally installed framework (`Required-by`). The uninstall would have broken that framework. | Query reverse dependencies for every candidate before removal. When a dependent exists, stop, report the blocker, and recommend keep or coordinated removal; never force past the guard and never drop the candidate silently. |

## Results & Parameters

### Decision Rule

```text
verdict = f(reverse dependencies of the candidate)
  no dependents            -> remove; record the result
  dependents exist         -> keep; report "kept - required by <dependents>"
  manager refuses removal  -> treat the refusal as dependents; do not force
  goal covers dependents   -> remove dependents first, then the package
```

### Reverse-Dependency Queries by Manager

| Manager | Query | Notes |
| ------- | ----- | ----- |
| pip | `pip show <pkg>` | Read the `Required-by:` field; also inspect `Requires:` to trace what the candidate itself pulls in. |
| apt / dpkg | `apt-cache rdepends --installed <pkg>` | Shows reverse dependencies among installed packages. |
| Homebrew | `brew uses --installed <formula>` | Lists installed formulas that depend on the formula. |
| npm (global) | `npm ls -g --depth=0`, then inspect each package's dependency lists | No direct global reverse-dependency command; the enumeration is the bounded fallback. |

### Expected Output

- A cleanup report that accounts for every candidate: removed, or kept with
  the reason and the dependent names.
- No removal performed with a force override against a dependency guard.
- Kept packages verified functional after the run.

## References

- `python-sca-pip-audit-update-transitive-lock` — traces `Required-by` to
  remediate a vulnerable version through lockfile updates. THIS skill reads
  the same field for a different decision: whether a removal is safe at
  all.
- `ufw-firewalld-dual-manager-conflict` — uses `apt-cache rdepends` to
  diagnose a firewall-manager conflict. Same query, different purpose:
  diagnosis there, removal safety here.
- `planning-removal-scope-all-expressers` — scopes a code removal by every
  gate that expresses the defect. THIS skill scopes a package removal by
  the installed packages that require it.
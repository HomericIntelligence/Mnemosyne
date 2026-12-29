---
name: pip-audit-policy-file-over-inline-ignores
license: BSD-3-Clause
description: "Record pip-audit exceptions in a policy file when inline ignores obscure rationale and review triggers. Preserve auditable vulnerability disposition. Use also when a wrapper validates pip-audit JSON from a local package the scanner skips, or when a new scanner subprocess must pass an explicit environment."
category: ci-cd
date: 2026-12-29
version: "2.1.0"
user-invocable: false
verification: verified-ci
tags: [pip-audit, uv, suppression-ledger, fail-closed, dependency-scanning, ci-policy, structural-tests, skipped-dependency, explicit-environment]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pip-audit-policy-file-over-inline-ignores.history"
history-cleanup-date: "2026-09-20"
---

# Enforce One Fail-Closed pip-audit Path

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Replace raw, piped, and caller-configurable dependency-audit paths with one uv command, one exact repository-root ledger, and one evidence-verifying wrapper. |
| **Outcome** | Implemented and merged in ProjectHephaestus PR #3573 (issue #2566): canonical scan execution, structured suppression records, exact matching, operational exit code 2, and evidence checks. Follow-up PR #3595 passed an explicit child environment to the scanner subprocess. |
| **Verification** | verified-ci — PR #3573 and PR #3595 merged with green required checks. PR #3573 reports 1412 passed tests in `tests/unit/validation` and `tests/unit/ci`, including 149 in `tests/unit/validation/test_audit.py`. |
| **History** | [changelog](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/pip-audit-policy-file-over-inline-ignores.history) |

## When to Use

- Required CI, scheduled CI, pre-commit, and task-runner recipes do not execute the same dependency-audit command.
- A repository still pipes raw scanner JSON into a filter and relies on shell pipeline status.
- Native scanner ignore flags, bare advisory IDs, caller-selected ignore files, or public suppression parameters can bypass the reviewed ledger.
- The wrapper trusts only the subprocess return code or only the JSON body, allowing contradictory or incomplete evidence.
- Suppression records can outlive the finding they approved, match several duplicate findings, or silently broaden across package versions.
- A guard checks only known configuration files and could miss Python subprocesses, shell scripts, Dockerfiles, Makefiles, package scripts, or shebang-marked files.
- The scanner reports a dependency it cannot audit with a skip reason and no version, for example the local project package that is not on the package index.
- A new scanner subprocess call is added in a repository whose structural tests require an explicit child environment.
- A plan requires repository-wide or documentation test modules, and the repository's current test policy excludes them.

## Verified Workflow

The contract below is implemented in ProjectHephaestus `hephaestus/validation/audit.py`. Its behavior tests are in `tests/unit/validation/test_audit.py`.

### Quick Reference

~~~bash
# Every active audit surface invokes exactly this command.
uv run hephaestus-filter-audit --scan

# Stdin remains an unsuppressed evidence-classification seam.
pip-audit --format json | hephaestus-filter-audit
~~~

Canonical ledger record:

~~~text
advisory=GHSA-abcd-2345-6789 | package=example-package | version=1.2.3 | owner=@security-owner | review=issue:#2566 | expires=2099-12-31 | rationale=Temporary upstream compatibility
~~~

### Detailed Steps

1. **Make the wrapper own scanner execution.** Add one explicit scan mode. Launch the fixed vector consisting of the current interpreter, module pip_audit, JSON format, and disabled progress spinner. Capture stdout/stderr, disable check-on-nonzero, and apply one fixed timeout. External callers still enter through uv, while the scanner runs in that uv-managed interpreter. Pass an explicit child environment to the subprocess. Do not inherit the complete parent mapping. Use the environment builder that the repository defines for Python phases (ProjectHephaestus: `build_python_phase_env(get_repo_root())`). A repository-wide AST invariant over direct `subprocess.run`, `Popen`, `check_call`, `check_output`, and `call` calls fails in the release test job when `env=` is absent. A unit test that replaces `subprocess.run` with a mock does not show this failure.

2. **Resolve one ledger internally.** Compute the repository root and require exactly its .pip-audit-ignore.txt. Before launching the scanner, require that path to exist, be a regular non-symlink file, and resolve strictly to the expected path. Do not accept an ignore-file option or environment override.

3. **Use a closed record grammar.** Split each nonblank, non-comment physical line on the literal delimiter space-pipe-space and require exactly these ordered `name=value` fields: advisory, package, version, owner, review, expires, rationale. Reject inline comments, escaping, unknown or repeated fields, control characters, value whitespace, duplicate advisory/package/version triples, expired records, and noncanonical identifiers. A full-line `#` comment can have leading whitespace.

4. **Normalize evidence before policy.** Require a top-level object containing dependencies and fixes lists. Each dependency needs a canonicalizable nonempty name. An audited dependency also needs a valid PEP 440 version and a `vulns` list. Each vulnerability needs a canonical advisory ID and an optional list of severity objects. Allow unconsumed scanner fields. Reject an incomplete audited dependency.
   A dependency that the scanner cannot audit is an explicit skip record: it has a nonempty `skip_reason` and no `version` or `vulns`. pip-audit emits this record for a local project package that is not on the package index. Treat that record as a named unaudited entry: it carries no finding, it does not block, and it does not change the exit code. Report the name as unaudited. Reject an entry that is both skipped and audited.

5. **Cross-check status and evidence.** Scanner status 0 is valid only with zero vulnerabilities; status 1 is valid only with one or more. Empty, malformed, or incomplete JSON, launch failure, timeout, contradictory status/evidence, and every other status are operational error 2.

6. **Apply suppressions only after validation.** Match normalized advisory/package/version triples. Each ledger record must consume exactly one current finding. An unmatched stale record or ambiguous duplicate evidence is operational error 2. Report matched approvals separately from below-threshold warnings.

7. **Keep the public filter unsuppressed.** The reusable filter API should accept evidence and a severity threshold only. Suppression loading belongs exclusively to the private canonical scan path. Stdin classification therefore cannot acquire a hidden caller-controlled bypass.

8. **Keep verdict semantics independent of rendering.** HIGH, CRITICAL, and UNKNOWN findings block with status 1; LOW and MEDIUM findings warn with status 0; approved exact matches are reported separately. Human and JSON modes must return identical 0, 1, or 2 statuses.

9. **Replace every active surface atomically.** Required workflow, scheduled/manual workflow, manual pre-commit hook, and task-runner recipe each contain exactly one canonical command. Update summaries so an operational scanner failure is not reported as merely a vulnerability finding.

10. **Discover bypasses repository-wide.** Recursively inspect production Python, shell, YAML, TOML, JSON, INI/config, Dockerfile, Makefile, Just, and extensionless shebang files. Exclude only deliberate non-production trees such as .git, generated environments/caches, build, docs, and tests. Permit audit tokens only in the canonical module, package declaration/entry point, and approved configured surfaces. Check the current test tree and test policy before you add a discovery test module. A repository can forbid tests for documentation text, repository configuration, hook wiring, and file layout. In that case, put the discovery guard in product code or report the gap.

11. **Test adversarial trees and boundaries.** Synthetic trees must prove discovery catches raw subprocess calls, underscore spellings, scanner Actions, native ignore flags, alternate wrapper or ledger paths, Docker/Make/Just/package/workflow commands, shell files, and extensionless scripts. Runtime tests must cover ledger grammar, expiry dates, exact matching, stale/ambiguous records, ledger path attacks, subprocess argv/timeout, an explicit subprocess environment, a skipped-dependency record, malformed evidence, and output-mode parity.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Raw scanner piped into a policy filter | Shell pipeline behavior and scanner invocation were split between two processes and multiple call sites. | Scanner status, evidence completeness, and policy could drift or be lost through shell semantics. | Let one wrapper launch the fixed scanner command and validate both status and JSON. |
| Bare advisory-ID ledger | One ID suppressed every matching package/version occurrence and carried no owner, review, expiry, or rationale. | The exception could silently broaden and persist after its justification expired. | Bind approval to an exact normalized triple plus lifecycle metadata. |
| Caller-selected ignore file or public ignore_ids parameter | Tests and callers could choose a different ledger or inject suppressions directly. | The repository-root ledger was not the sole authority. | Keep suppression loading private to canonical scan mode and reject alternate CLI flags. |
| Trust scanner exit code alone | Status 0 could accompany malformed, empty, or contradictory evidence. | An operational failure could be mistaken for a clean scan. | Require the expected JSON shape and status/evidence consistency. |
| Trust JSON alone | Valid vulnerability evidence could arrive with an unexpected operational status. | The wrapper could normalize a scanner failure into a policy verdict. | Treat all status/evidence contradictions as operational error 2. |
| Ignore stale ledger records | Removed or version-changed findings left approvals in place indefinitely. | Policy debt accumulated invisibly and could match a future unrelated recurrence. | Require every record to consume exactly one current finding. |
| Guard only four known files | An alternate command could be added in Python, packaging metadata, Docker, or a shebang script. | The structural test froze current locations, not the repository invariant. | Discover all eligible production executable/configuration surfaces and test synthetic bypasses. |
| Reject every skipped dependency record | Required a version and a `vulns` list on each dependency entry. | pip-audit marks the local, unpublished project package with `skip_reason` and no `version`. Every real self-scan returned operational error 2. | Treat a `skip_reason` entry with no audited fields as a named unaudited item. Reject only a record that is both skipped and audited, or an incomplete audited record. |
| Inherit the parent process environment in the scanner subprocess | Called `subprocess.run` without `env=`. | The repository-wide structural test over direct `subprocess` calls failed in the release workflow test job and blocked publication (#3595). | Pass the explicit child-environment mapping from the repository environment builder. Mocked `subprocess.run` tests do not detect the missing `env=`. |
| Add planned documentation and repository-configuration test modules | The plan named documentation tests and a repository-wide token-scan test module. | The repository removed those modules in its non-core-library test re-scope and forbids tests for documentation text, repository configuration, hook wiring, and file layout. | Check the current test tree and test policy before you commit to structural test modules. Deliver behavior tests and report the deviation from the plan. |

## Results & Parameters

### Canonical Contract

| Parameter | Required value |
| ------- | ------- |
| External command | uv run hephaestus-filter-audit --scan |
| Scanner vector | current Python interpreter, -m pip_audit, --format json, --progress-spinner off |
| Timeout | 300 seconds |
| Ledger | repository-root .pip-audit-ignore.txt only |
| Match key | normalized advisory, package, version |
| Blocking severities | HIGH, CRITICAL, UNKNOWN |
| Operational failure | exit 2 |
| Policy block | exit 1 |
| Clean, warning-only, or fully approved evidence | exit 0 |

### Evidence Edge Cases

| Case | Required handling |
| ------- | ---------------------- |
| Audited dependency | PEP 503 canonical name, valid PEP 440 version, and a `vulns` list. |
| Skipped dependency | Nonempty `skip_reason`, no `version`, and no `vulns`. Report the name as unaudited. It carries no finding and does not change the exit code. |
| Skipped and audited dependency | Reject as operational error 2. |
| Scanner subprocess environment | Explicit mapping from the repository environment builder. Never inherit the complete parent mapping. |

### Ledger Validators

~~~text
advisory: [A-Z][A-Za-z0-9]*(?:-[A-Za-z0-9][A-Za-z0-9._]*)+
package:  PEP 503 canonical name
version:  valid PEP 440 with canonical rendering
owner:    @[A-Za-z0-9](?:[A-Za-z0-9-]{0,37}[A-Za-z0-9])?
review:   issue:#[1-9][0-9]* or pr:#[1-9][0-9]*
expires:  ISO date active through current UTC date
rationale: trimmed, control-free, 1-200 characters
~~~

### Acceptance-Mapped Verification

~~~bash
uv run --locked pytest tests/unit/validation tests/unit/ci --override-ini="addopts="
uv run --locked ruff check hephaestus/ tests/
uv run --locked ruff format --check hephaestus/ tests/
uv run --locked mypy hephaestus/validation/audit.py tests/unit/validation/test_audit.py
~~~

Expected structural result: every configured surface contains exactly one canonical command, and no other production surface can invoke pip-audit, pip_audit, a pip-audit Action, native ignore options, or the wrapper. If the repository test policy excludes repository-configuration tests, report the open discovery gap and put the guard in product code when enforcement is still required.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| ProjectHephaestus | PR #3573 (issue #2566) | Implemented and merged. PR reports 1412 passed tests in `tests/unit/validation` and `tests/unit/ci`, including 149 in `tests/unit/validation/test_audit.py`. |
| ProjectHephaestus | PR #3595 | Added the explicit child environment to the scanner subprocess after the repository structural test failed the release test job. Merged with green checks. |

## References

- [Validate vulnerability-scanner evidence before filtering](vulnerability-scanner-evidence-fail-closed-validation.md)
- [General vulnerability exception governance](scan-vulnerabilities.md)
- ProjectHephaestus ADR-0007 (required dependency-scan gate)
- ProjectHephaestus ADR-0008 (uv-only execution)

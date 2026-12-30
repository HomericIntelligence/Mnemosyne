---
name: architecture-ocp-dip-abc-protocol-planning-risks
license: BSD-3-Clause
description: "Plan or revise Python ABC or Protocol contracts when subclass construction, structural conformance, test doubles, or lazy imports may change."
category: architecture
date: 2026-12-30
version: "2.2.0"
user-invocable: false
verification: verified-ci
tags: ["ocp", "dip", "protocol", "abc", "abstractmethod", "runtime-checkable", "contract-test", "planning", "refactoring"]
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/architecture-ocp-dip-abc-protocol-planning-risks.history"
history-cleanup-date: "2026-09-20"
---

# Safe Python ABC/Protocol Refactoring

## Overview

| Field | Value |
|-------|-------|
| **Date** | 2026-12-30 |
| **Objective** | Introduce or extend ABC and Protocol contracts without inventing APIs, breaking subclasses, or weakening package boundaries |
| **Outcome** | One lifecycle covering planning risks, structural interface design, test-double conformance, and contract-test regression prevention |
| **Verification** | verified-ci for the original ABC/Protocol refactor; verified-local for the protocol-member extension and test-double conformance branch |
| **History** | [absorbed planning and implementation sources](https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/architecture-ocp-dip-abc-protocol-planning-risks.history) |

## When to Use

- Adding `abc.ABC`, `@abstractmethod`, or `typing.Protocol` to an existing Python hierarchy
- A proposed abstract method was inferred from a grep summary rather than direct source inspection
- Some classes need a common interface but do not share an inheritance base
- Existing contract tests contain stub, fake, dummy, or bogus subclasses
- Adding or extending a `typing.Protocol` (especially `@runtime_checkable`) that shared test doubles implement
- A type check reports a test double is missing Protocol members at fixture assignment or context construction sites
- A new interface may tempt an eager export from a lazily loaded package `__init__.py`

## Verified Workflow

### Quick Reference

```bash
# Establish facts before designing the interface.
grep -n "^class\|def run\|def execute\|def __call__" path/to/concrete_subclasses.py
grep -rn "class .*\(TargetBase\)\|TargetBase(" tests/
grep -rn "TargetProtocol\|ProtocolName" path/to/package tests/
sed -n '1,180p' package/__init__.py

# Verify implementation and contract coverage synchronously.
pytest tests/path/to/contract_tests.py -q
pytest tests/path/to/interface_tests.py -q
mypy path/to/interfaces.py path/to/base.py
mypy path/to/package tests/
ruff check tests/path/to/interface_tests.py --select D103
```

### Phase 1 — Verify the proposed contract

1. Read every concrete subclass directly and record its actual entry-point name and signature. Grep is a discovery aid, not proof.
2. Map the inheritance graph, including classes with similar names that are standalone. Do not assume a `Reviewer`-like suffix implies a shared base.
3. Search production and test code for direct construction of the target base and for test-only subclasses. An abstract-method change is a public contract change for both.
4. Inspect the package export mechanism before adding interface imports. Preserve lazy loading and layer boundaries unless a public export is explicitly required.
5. Treat a proposed name absent from all concrete subclasses as a new API, not a rename; budget implementations and migrations for every affected class.

### Phase 2 — Choose the smallest enforcement mechanism

| Need | Mechanism |
|------|-----------|
| Enforce implementation for subclasses of one base | `ABC` plus `@abstractmethod` |
| Verify a behavioral shape across classes with mixed inheritance | `@runtime_checkable Protocol` |
| Cover both conditions | Use both: ABC for inheritors and Protocol for structural conformance |

Keep a protocol in a private interface module when package exports are lazy or importing it would violate a dependency boundary. Do not make an unrelated hierarchy abstract merely because it shares a domain term.

### Phase 3 — Implement and verify safely

1. Add or extend the abstract or Protocol member only after every intended concrete implementer and test double has a compatible implementation.
2. If the branch is behind the default branch, rebase it before you update shared fakes so you resolve the member set against the current contract.
3. Give every test-only subclass and structural test double a minimal implementation of each new abstract or Protocol member that preserves the fake's behavior. Derive values from existing stored state; do not return unexplained placeholders or weaken the Protocol or tests.
4. Add Protocol conformance tests for each required class, including standalone classes that cannot be covered by the ABC.
5. Add required test-function docstrings and run linting before commit when the project enforces them.
6. Run the repository type check across all source and test paths that the commit hook or CI checks. A shared fake can fail at each fixture assignment and context construction site; fix the fake, not each call site with suppressions.
7. Prefer affected contract and interface tests first, then expand verification for the change risk
   and repository requirements. Read background results before claiming they passed.

### Worked Example — Mixed reviewer hierarchy

In ProjectHephaestus, `PRReviewer` and `AddressReviewer` inherit `BaseReviewer`, while
`AuditReviewer` and `PlanReviewer` are standalone. `BaseReviewer(ABC)` with an abstract `run()`
enforces the contract for the two inheritors; a runtime-checkable `ReviewerProtocol` gives all four
classes a common structural contract.

```python
@runtime_checkable
class ReviewerProtocol(Protocol):
    def run(self) -> Any: ...


class BaseReviewer(ABC):
    @abstractmethod
    def run(self) -> Any:
        """Execute the review pipeline."""
```

When an existing contract test defines `class BogusSubclass(BaseReviewer): pass`, add a minimal
`run()` stub. Otherwise ABC construction fails before the test can reach the error path it is
supposed to validate.

### Worked Example — Extending an existing runtime-checkable Protocol

A shared test fake that satisfied `SourceProtocol` stops satisfying it when the
Protocol gains `head()` and `changed_paths()`. A type check reports the fake at
the fixture assignment and at each test context that receives it.

```python
class SourceProtocol(Protocol):
    def head(self, ref: str) -> str | None: ...
    def changed_paths(self, number: int) -> tuple[str, ...] | None: ...


class FakeSource:
    def head(self, ref: str) -> str | None:
        return self._heads.get(ref)

    def changed_paths(self, number: int) -> tuple[str, ...] | None:
        record = self._records.get(number)
        return None if record is None else tuple(record.get("paths", ()))
```

Implement both members on the shared fake from its stored state. Keep the
Protocol and the existing test assertions. A placeholder that always returns
`None` or an empty tuple hides the verification those tests need.

### Worked Example — Do not generalize a missing downloader method

If concrete downloader classes expose `download_<name>()` methods rather than a shared
`download_dataset()`, the latter is a new interface. Either design and implement it across every
concrete class or leave the hierarchy unchanged; an ABC declaration alone is not a refactor.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
|---------|----------------|---------------|----------------|
| Infer entry points from grep | Treated a partial search result as proof that every phase exposed `run()` | Several classes used domain-specific entry points | Read every relevant class before naming an abstract contract |
| Make a base abstract without auditing test stubs | Added an abstract method while contract tests had no-method subclasses | Instantiation raised `TypeError` before tests reached their intended assertions | Audit production and test subclasses together |
| Rely on ABC for a mixed hierarchy | Expected a common base to enforce behavior on standalone classes | Non-inheriting classes are outside ABC enforcement | Pair an ABC with a structural Protocol when the family is mixed |
| Export an interface eagerly | Added imports to a lazy package initializer | It defeated lazy loading or crossed the automation boundary | Keep private interfaces private unless an audited public export is required |
| Verify asynchronously then commit | Started tests in the background and did not inspect their result | A contract regression was committed despite a failing test | Run the final affected suite synchronously and inspect its exit status |
| Suppress or skip failing type-check sites | Added ignores or test exclusions where a shared fake no longer matched the Protocol | Each call site failed for the same missing fake behavior; the suppression hid a contract gap | Implement the missing members once on the shared fake and keep the type check strict |
| Check only changed source files | Ran the type check on the new Protocol and implementation only | Shared fakes in test fixtures failed at multiple assignments and context sites | Run the repository type check over the same source and test paths as the commit hook or CI |
| Return placeholders from new fake members | Implemented new Protocol members with constant or empty values | The fake no longer proved the verification behavior that tests expected | Derive fake return values from the fake's stored state and keep tests strong |

## Results & Parameters

### Completion checklist

- Every method name and concrete signature was read directly.
- Every ABC subclass and structural test double, including shared fixtures, implements every current abstract or Protocol member.
- Protocol tests cover classes outside the ABC hierarchy.
- Lazy exports and import-layer boundaries remain intact.
- Contract tests, interface tests, repository-wide type check, and required lint checks pass.

### Expected verification

| Check | Expected result |
|-------|-----------------|
| Contract tests | Test doubles instantiate and reach their intended assertion paths |
| Protocol tests | Every selected concrete and standalone class conforms structurally |
| Type check | Missing abstract or Protocol implementations are reported at each fake assignment and test call site before CI |
| Lint | Newly added tests meet repository documentation/style rules |

## Verified On

| Project | Context | Details |
|---------|---------|---------|
| ProjectHephaestus | Issue #1193 | ABC/Protocol refactor completed with contract tests, mypy, pre-commit, and CI green. |
| Python automation service | Protocol member extension and shared test-double update | Focused tests and repository-wide mypy passed locally; exact-head CI checks passed. |

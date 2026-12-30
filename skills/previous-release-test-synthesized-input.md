---
name: previous-release-test-synthesized-input
license: BSD-3-Clause
description: "Decide if a failing previous-release or cross-version test shows a real rollback break, current-code defect, peer-code defect, or fixture defect before you report one. Use when: (1) a change renames or reshapes a key in a file, record, or schema, (2) a compatibility test fails and a test helper builds old-format input from current sources, (3) a shared predecessor fixture sets a strict boundary value such as a zero resource budget and sibling tests fail during current-release validation, (4) fixture setup tries to set a read-only or immutable field, (5) pytest.raises reports DID NOT RAISE after a fixture sets a narrower override and expects a broader compatibility write to fail, (6) you are about to report that a rollback fails, or to propose a legacy key or a shim."
category: debugging
date: 2026-12-23
version: "1.2.0"
user-invocable: false
verification: verified-ci
tags:
  - backward-compatibility
  - rollback
  - previous-release
  - test-helper
  - schema-version
  - false-positive
  - shared-fixture
  - failure-attribution
  - boundary-value
  - fixture-baseline
  - configuration-precedence
  - per-entity-override
  - expected-exception
  - did-not-raise
---
# Skill: previous-release test failure attribution

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-23 |
| **Objective** | Report a rollback break or peer defect only when shipped or peer code can produce the failure |
| **Outcome** | Successful. A wrong break report was corrected before a legacy key was added to production files. The repair was in the test helper. Added branches classify current-release validation failures from a shared compatibility fixture whose boundary value invalidates positive sibling operations, and a broader write that is accepted because a narrower override keeps the effective value valid |

## When to Use

- A compatibility test runs an old reader or writer against a new change and fails.
- The test does not read a file that an old release really had. A helper builds
  an old-format document from current files.
- A shared predecessor fixture sets a deliberate strict boundary value, such as a
  zero resource budget, for one scenario. A sibling test reuses the fixture for a
  positive floor, replica, or limit and fails in current-release validation.
- Fixture setup fails while it tries to replace a read-only or immutable field.
- A compatibility test sets a narrower-scope override, then changes a broader
  value and expects a validation error. The write succeeds and `pytest.raises`
  reports `DID NOT RAISE`.
- You are about to write "rollback breaks", "current code regressed", or "peer code
  is defective", or to keep an old key for an old reader.

## Verified Workflow

A failure of such a test shows that the failing component rejects **the input or
state of the test**. It shows a rollback break or peer defect only when that input
can exist where the shipped or peer code reads it.

1. Find the producer of the failing input: a stored old file, a current file, a
   shared fixture helper, or a helper that converts current files to the old format.
2. If a helper makes the input, compare that input with the old format. A renamed
   key that passes through the helper unchanged is a helper defect. The old
   release never had that key.
3. Find what the old release can receive in a rollback. At the shipped tag, not in
   the current tree, find the path that the old release opens and the format versions
   that it accepts. Then find what is at that path after a rollback. A file that ships
   inside a release is replaced by the old copy. A file or record that the new release
   wrote, and that stays on disk or in a database, is not replaced. If the old release
   opens it and rejects its version or a key in it, that is a rollback break. If a
   process of the older release reads the same path while both releases run, do this
   step for that period also.
4. Check the failure stage. A failure before the peer runs, or after the old-peer
   operation succeeds, cannot be a peer-code defect. Compare the shared fixture
   baseline with the validation contract before you call an exception a current-code
   regression.
5. A fixture can set a valid explicit boundary value, such as zero budget, to prove a
   dedicated scenario. That value is not an omitted or unlimited value. A sibling
   test that needs a positive floor, replica, or limit has an invalid baseline when
   it reuses the boundary tree. Keep the current-release validation strict. Give the
   positive-operation tests a valid positive baseline, or limit the edge value to
   its dedicated test.
6. If fixture setup tries to force a read-only or immutable field with
   `object.__setattr__` or a direct assignment, treat it as fixture interface drift.
   Build the fixture with the desired option, root, or replacement value before
   construction. Do not alter production mutability for the fixture.
7. When a local validation write does not raise, list the earlier fixture writes
   that set narrower-scope values for the same entity. Read the production
   resolver precedence. Resolve the effective value after the failing write and
   evaluate every invariant that covers the candidate. If the narrower override
   keeps the effective value valid, the write is valid and the fixture expectation
   is the defect. Remove the narrower override before the broader-write case, or
   set the violating value at the active entity scope. Keep a separate positive
   case for the override rule. Do not make the validator reject a broader write
   from its raw value alone.
8. Classify:

   | Producer or failing stage | Result |
   | --- | --- |
   | A current file or stored record that is still at a path the old release reads after a rollback, including a format version that it does not know | Break. Report the release, the read site, and the key |
   | Production code converts current data to the old format | Break if that converter emits the new key. Check the converter, not the test helper |
   | Only the test helper | Not a rollback break. Repair the helper |
   | Shared compatibility fixture sets a strict edge value that makes a sibling test's positive operation invalid | Not a peer or current-code defect. Use a valid baseline for positive-operation tests and keep validation strict |
   | Fixture setup forces an immutable or read-only field | Not a peer or current-code defect. Repair fixture construction |
   | A narrower override keeps the effective value valid when a broader compatibility write is accepted | Not a peer or current-code defect. Repair the fixture setup and keep effective-value validation |

9. Until steps 3 through 7 are complete, report "a compatibility test fails". Do
   not report "rollback breaks", "current code regressed", or "peer code is
   defective".
10. If you already reported a break or defect and it is wrong, correct it in the
    same place.

### Quick Reference

```bash
# How does the failing test make its input or baseline?
grep -nE "def [a-z0-9_]*(spec|document|payload|legacy|tree|baseline)" <compat-test-file> <test-helper-files>
# Which fixture writes set a narrower override before the expected error?
grep -nE "pytest\.raises|override|effective" <compat-test-file>
# Which format or strict boundary value does the current file declare?
git grep -nE "\"?(schema_)?version\"?[[:space:]]*[:=]|budget|limit|maximum" <current-ref> -- <changed-file>
# Where does the shipped release read it? An empty result is not proof: paths can be
# built from parts, so also search for the loader function.
git grep -nE "<file-name>|<loader-function>" <old-tag> -- <source-dir>
```

A helper repair maps the new name back to the name that the old format has:

```python
section = document.get("section")
if section and "new_name" in section:
    section = dict(section)
    section["old_name"] = section.pop("new_name")
    document["section"] = section
```

For a shared boundary fixture, keep the edge case local and give positive-operation
tests a valid baseline:

```python
def write_tree(root, *, resource_budget=4):
    (root / "policy.json").write_text(json.dumps({"budget": resource_budget}))

# Positive floor and replica operations need a positive budget.
write_tree(root)
# The dedicated zero-budget projection test selects the boundary explicitly.
write_tree(edge_root, resource_budget=0)
```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| 1 | Saw an old strict reader reject a document in a previous-release test, and reported that a rollback to the earlier releases would fail | A test helper built that document from current files. A rollback restores each earlier release with its own files in the older format, so it never gives those releases that document | Trace the failing input to its producer before you report a break |
| 2 | Proposed to keep the old key in the production files and accept it in new code | It added compatibility for a reader that does not exist, and it delayed the change that the requirement asked for | Confirm the reader before you design a shim |
| 3 | Classified an exception from current-release validation as a current-code regression | A shared predecessor fixture set a zero resource budget for one projection test, and sibling tests expected positive floor and replica writes. The zero-budget behavior test passed, so the validation was consistent | Keep validation exact. Give positive-operation sibling tests a valid baseline instead of reusing the edge-case fixture |
| 4 | Tried to force-set a read-only context root after the old-peer write completed | The fixture failed with a property setter error, before the new reader or peer read ran | A fixture interface mismatch is not a peer defect. Construct the fixture with the desired root or option |
| 5 | Read `DID NOT RAISE` from a compatibility write as a missing current-code validator | The fixture set an entity-level elastic floor to 1, then changed the deployment-level floor to 2 and expected a predecessor compatibility error. The resolver kept the entity-level floor, so the effective floor stayed 1 and the stored pair remained valid | Resolve the effective value and its invariant before you blame code. Repair the fixture override |
| 6 | Attribute both parameterized failures to released peer variants | Each case failed in local configuration validation before the test called either released peer | The failure stage before a peer call rules out a peer-code defect |

## Results & Parameters

| Parameter | Value |
| --- | --- |
| Evidence that decides | The producer of the test input, the failure stage, the shared fixture baseline, the effective value after precedence, the read site at the shipped tag, and what is at that path after a rollback |
| Repair for a helper defect | Down-convert the renamed key inside the helper |
| Repair for a reused edge-case fixture | Give positive-operation tests a valid baseline, or apply the edge value only in its dedicated test |
| Repair for a masked expected rejection | Remove the narrower override before the broader-write case, or set the violating value at the active entity scope. Keep effective-value validation |
| Zero boundary value | An explicit valid limit of zero, not an omitted or unlimited setting |
| Repair for forced immutable state | Construct the fixture with the desired input before construction |
| Verification basis | `verified-ci` for the original helper repair; the added shared-fixture, fixture-interface, and effective-override branches are from focused local test runs and source inspection |

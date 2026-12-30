---
name: verification-gate-authoritative-fresh-evidence
description: "Bind a verification gate to an admitted authority, a fresh snapshot, and complete reads. Use when a gate checks that a result or change stays inside an accepted set, when that set is caller-supplied with an empty default, when an external read can fail or cap its listing, or when the verifier re-reads a record and discards the fresh value."
category: testing
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - verification-gate
  - fail-closed
  - reservation
  - provenance
  - fresh-read
  - snapshot
  - capped-listing
  - test-double
  - containment
---

# Verification Gate: Authoritative Scope and Fresh Evidence

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Stop a verification gate from accepting a result because its accepted set was empty, its external read failed or stopped at a cap, or it verified a value from an earlier discarded read. |
| **Outcome** | Operational. The gate derives its accepted set from the admitted record, rejects failed and capped reads, verifies the fresh snapshot, and has focused tests for each rejection and for the accepted path. |

A containment check has one safe form: `reported items` are a subset of an
`accepted set` that comes from the admitted authority, and the reported items
come from a complete, fresh read. A caller-supplied default-empty set, a failed
read that becomes an empty collection, a capped listing, or an earlier record
copy can each make the check pass without evidence.

## When to Use

- A gate checks that changed paths, files, rows, or other reported items stay
  inside an accepted set.
- The accepted set is passed in by the caller and defaults to empty or to
  "no restriction."
- The checked items come from an external command or API that can exit nonzero,
  return no value, cap its list, or change between two reads.
- The verifier re-reads a record before deciding, then uses a field from the
  earlier read.
- A test double collapses an unset field into an empty valid collection, so no
  test can express a failed read.

## Verified Workflow

### Quick Reference

```python
accepted = admitted_scope(authority_record)  # never a caller default
raw = run(command, check=False)
if raw.returncode != 0:
    return None
payload = parse_json(raw.stdout)
if not valid_shape(payload) or len(payload["items"]) != payload["total"]:
    return None

fresh = read_record()
if fresh["status"] == "completed":
    verify_stage_result(fresh["stageResult"])
```

### Suggested Approach

1. **Derive the accepted set from the admitted authority.** Parse the admitted
   record, such as the finalized plan scope, and bind its value at the admission
   boundary. Treat a caller value as a hint only, or bind and document that the
   caller owns the accepted set. An empty admitted scope accepts no item. Name
   the provenance in the operation record and its documentation.
2. **Check process status before parsing output.** A command that runs with
   `check=False` returns a failed process object on a nonzero exit. Test the
   return code first and return the failure sentinel (`None` or raise). Do not
   let empty, missing, or failed output become an empty valid collection.
3. **Fail closed on a capped listing.** When the command caps its returned
   collection, request an independent reported total count and compare it with
   the returned item count. A shorter list cannot prove the complete set. Return
   the failure sentinel when the counts differ or the shape is invalid.
4. **Bind the check to the fresh snapshot.** When a read proves that a record
   exists and a second read obtains its current state, take the verified value
   from the second read. Do not use a field from the discarded first read. If
   the record advanced, verify the fresh value or re-read once and bind every
   digest and external check to that one snapshot.
5. **Keep the failure sentinel distinct from a valid empty result.** An unset
   field, absent record, failed read, or capped response is a failure. An
   explicit empty list returned by a complete successful read is a valid empty
   result. A failed changed-path read must reject the stage.
6. **Make the test double model both states.** Return `None` for an unset read
   and `()` only for an explicit empty list. Let the fake express related
   branches such as "resource exists, child record missing." Add a rejection
   test for a failed read, a test for a stale-versus-fresh record, and a happy
   path for a fresh dispatch that reaches a verified success.
7. **Keep the accepted path visible.** A rejection-only test suite can pass when
   the gate rejects everything. Include the accepted case beside each failure
   case so the verdict is attributable to the intended branch.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Parsed stdout after `check=False` | Took stdout from a failed command and returned an empty tuple when it was empty | The subset check passed with an empty item set, so a failed external read accepted an unverified change | Check the return code before parsing and return a failure sentinel |
| Trusted the capped list as complete | Requested the first item page without an independent total count | The command capped the page, so a path outside the accepted set could be omitted and the gate passed | Compare the item count with the reported total and fail closed on a mismatch |
| Seeded the accepted set from the caller | Built the stage reservation from a caller-supplied field whose default was empty | The check proved only containment in a caller declaration, not in the admitted plan scope | Derive the accepted set from the admitted authority and document its provenance |
| Verified the earlier record copy | Re-read the record for identity, discarded it, and checked the stage result from the first read | If the record advanced between reads, the gate verified an old digest and old external state | Verify the value from the fresh read or bind all checks to one fresh snapshot |
| Collapsed unset to empty in the fake | Returned `()` when the recorded item field was absent | The double mirrored the production fail-open and no test could exercise a failed read | Make unset mean a failed read and add a stage-rejection test |

## Results & Parameters

### Configuration

```yaml
accepted_scope:
  source: admitted_record        # for example, a finalized plan scope
  caller_value: hint_only        # or explicitly documented as caller-owned
  empty_scope: accept_no_items
failed_read:
  return: failure_sentinel       # None or a typed exception
  unset_field: failure
capped_listing:
  total_field: reported_total
  require_equal_count: true
fresh_snapshot:
  verify_source: fresh_read
  bind: digest_and_external_checks
test_double:
  unset: failure_sentinel
  explicit_empty: valid_empty
  required_cases: [failed_read_rejected, fresh_result_verified, fresh_dispatch_success]
```

### Expected Output

- A nonzero exit, unset field, malformed response, or capped listing rejects the
  stage.
- The accepted reservation matches the admitted authority and its provenance is
  documented.
- The gate verifies the digest and external state from the fresh snapshot.
- The fake can express a failed read and an existing parent with a missing
  child record.
- Rejection tests and the accepted happy path both pass.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| An automation pipeline repository | Terminal verification review remediation | Focused fleet and stage tests passed; the fast test selection also passed. See [notes](verification-gate-authoritative-fresh-evidence.notes.md). |

## References

- [Fail-closed JSON result validation for external tools](tooling-subprocess-json-fail-closed-result-validation.md)
- [Derived-artifact gate non-vacuity](derived-artifact-gate-non-vacuity.md)
- [GitHub GraphQL pagination: fail-closed complete reads](github-graphql-pagination-fail-closed-complete-reads.md)
- [Shared checkout unstable ref reads](shared-checkout-unstable-ref-reads.md)
- [Verification gate: zero-test false pass](testing-verification-gate-zero-test-false-pass.md)
- [Negative-scan coverage attestation](negative-scan-coverage-attestation.md)

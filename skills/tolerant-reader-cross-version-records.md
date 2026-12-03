---
name: tolerant-reader-cross-version-records
description: "Choose strict or tolerant parsing or path-level versioning for a record that a writer persists or publishes and a reader of another release parses. Use when a client command fails with a strict-schema error such as extra inputs are not permitted after a service adds one optional field, when a new record removes required fields that deployed readers still expect, when a current reader can select either a predecessor path or a versioned path and must use the versioned record, or when a selected relative path is stored in a generated consumer that later runs from another working directory."
category: architecture
date: 2026-11-04
version: "1.3.0"
user-invocable: false
tags:
  - schema-evolution
  - tolerant-reader
  - extra-forbid
  - extra-ignore
  - pydantic
  - rollout-skew
  - schema-version
  - backward-compatibility
---

# Tolerant Reader for Cross-Version Records

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-04 |
| **Objective** | Stop an additive or breaking record change from breaking older readers, and make current readers select the versioned record while a predecessor projection remains. |
| **Outcome** | Successful. Tolerant parsing handles additive fields. Path-level versioning keeps the predecessor shape at the original path for older strict readers. Every current reader resolves the predecessor path or its alias to the versioned sibling, keeps the predecessor path when no versioned record exists, and anchors a selected path before a deferred consumer stores it. |

## When to Use

- A client command fails to parse a status or metadata record that a newer service wrote. The error is a strict-schema one, for example "Extra inputs are not permitted" from a model with `extra="forbid"`.
- The failure started after a service added one optional field.
- A new writer removes required fields or adds fields that a strict older reader forbids, and that reader is already deployed and cannot be rebuilt before the writer rolls out.
- A current reader accepts the predecessor path, a symlink alias, or a relative name, and both the predecessor projection and the versioned record exist. The reader must resolve to the versioned record before it selects identity, credentials, or endpoint state.
- A selected record path is stored in a generated helper, plugin, refresher, or scheduled job. That consumer can run later from a different working directory.
- You design or review a model that reads a persisted or published record. The writer and the reader ship on different schedules.

Do not use this entry for a record that has one release owner for both sides, or for input from an untrusted caller that must fail closed.

## Verified Workflow

### Quick Reference

```python
class RecordView(BaseModel):          # read side of a cross-version record
    model_config = ConfigDict(extra="ignore")
    ...                               # keep identity and integrity validators
```

```text
predecessor path or alias
  -> resolve one symlink level
  -> prefer a regular versioned sibling beside the target
  -> else keep the predecessor path
  -> anchor the selected path before a deferred consumer stores it
```

### Suggested Approach

1. Find the cause. A closed model (`extra="forbid"`) sits on the read side of a record that other versions share. The writer and the reader roll out separately, so each added field breaks every older reader.
2. Decide by the kind of change:
   - Additive field, existing meaning unchanged: set `extra="ignore"` on the read model.
   - Meaning, type, or unit of an existing field changes: ignoring is not safe. Bump `schema_version` and make the reader reject or branch on versions it does not know.
   - A breaking change meets deployed strict readers that cannot be rebuilt: keep the predecessor shape at the original path, publish the new schema under a distinct versioned path, and make current readers use the new path. Tolerance in a future reader does not repair an older deployed reader. Path-level versioning needs both a writer rule and a reader rule.
3. Keep strict models for writes. Keep strict models for records that have no cross-version reader.
4. Keep the identity and integrity validators on the tolerant model (record identity, digest, required fields, value ranges). Tolerance applies to unknown names only.
5. Add one behavior test: a record with an unknown field parses, and every known field keeps its value. When you use path-level versioning, parse the predecessor projection with a strict older reader and the new record with the current reader. Also publish both records for every current reader, select the predecessor path and its alias, and assert that identity resolution uses the versioned record. Assert that the predecessor bytes do not change. Do not add tests that pin the config value itself.
6. State the rollout limit. A reader that is already deployed keeps failing until it is rebuilt or replaced. The fix protects only later releases.

If the writer owner can delay the new field, that is an optional extra step. It does not replace the read-side fix.

### Reader Path Selection

A writer-side projection is not sufficient. A current reader that still selects the predecessor path reads a record without the current identity fields. The reader then fails, or it selects the wrong credentials.

Apply these rules at every current reader boundary:

1. Treat the predecessor path, its symlink alias, and a bare relative name as selectors for the same logical record.
2. Resolve a selected predecessor path to a regular versioned sibling beside the predecessor target when that sibling exists. Resolve one symlink level without a canonical-path utility that the host may not provide.
3. Keep the selected predecessor path when the versioned sibling is absent. This preserves a predecessor-only deployment.
4. Anchor a selected path that can outlive the reader process. Make it absolute, or resolve it at read time against a stable base. A filename rewrite that keeps a relative path is not a stable canonical value. Generated helpers, plugins, refreshers, and scheduled jobs are deferred consumers.
5. Apply the selection and the anchor before selector conflict checks and after every lazy path assignment, including refresh and fallback writers. Apply the anchor before a deferred consumer stores the path.
6. Compare the resolved paths in conflict guards. Equivalent predecessor and versioned selectors must agree. An unrelated path must still fail before side effects.
7. Do not infer identity from a cluster, environment, status record, or the only available credential profile. Selection changes the path. Identity still comes from the selected record.
8. Test every reader boundary with both records, the alias, a custom name, a predecessor-only deployment, and unchanged predecessor bytes. Execute each generated consumer from a working directory other than the selection directory.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Keep forbid on both sides | Treat the strict error as proof that the writer is wrong. | Every additive field repeats the failure for each older reader. | Strictness belongs on the write side. |
| Ignore on a changed field | Rely on `extra="ignore"` after a field changed meaning. | The old reader parses the value and uses the wrong meaning without an error. | Bump `schema_version` for meaning changes. |
| Expect an immediate cure | Fix the model and assume that all clients recover. | Deployed readers still contain the closed model. | Report the rollout limit and the rebuild need. |
| Publish a breaking record at the original path | Replace the record with a new schema and expect older strict readers to adapt. | Missing required fields and forbidden extra fields make the deployed client fail at startup. | Keep a predecessor projection at the original path and publish the new schema under a versioned path. |
| Writer-side projection only | Keep the predecessor path for old readers and assume current readers will find the versioned path. | Current readers still selected the predecessor path, read a record without the current identity field, and failed with an empty selector. | Path-level versioning needs a reader-side selector that prefers the versioned sibling at every boundary. |
| Resolve only absolute selectors | Canonicalize an absolute predecessor path but leave a symlink alias or a bare relative name unchanged. | A reader that selected the name from the record directory still read the predecessor record and missed the versioned sibling. | Resolve the symlink target and guard the no-directory case. Test the bare relative form. |
| Persist the relative target | Resolve a bare relative predecessor name to the versioned sibling and store that relative path in a generated helper, plugin, or refresher. | The consumer ran later from another directory, could not open the record, and selected an empty identity. | A path selector is not complete until its stored value is stable outside the selecting process's working directory. Anchor the path or resolve it at read time. |

## Results & Parameters

### Configuration

```yaml
read_side_cross_version_record:  {extra: ignore, validators: keep}
write_side_or_single_owner:      {extra: forbid}
existing_field_meaning_changed:  {action: bump schema_version}
breaking_change_with_deployed_strict_reader:
  original_path: predecessor_shape
  new_path: versioned_record
current_reader_selection:
  predecessor_path: resolve_versioned_sibling
  symlink_alias: resolve_target_then_sibling
  bare_relative_name: resolve_then_anchor
  versioned_sibling_absent: keep_predecessor
  deferred_consumer_path: anchor_before_persist
  conflict_check: compare_resolved_paths
  lazy_assignment: resolve_again
```

### Expected Output

- A new optional field in the record no longer breaks a rebuilt reader.
- The unknown-field test passes and known fields are unchanged.
- Every current reader selects the versioned record when it exists, including from the predecessor path, a symlink alias, and a bare relative name.
- A generated consumer that stores the selected path runs correctly from another working directory.
- A predecessor-only deployment keeps the predecessor path.
- The predecessor projection keeps its bytes and remains valid for older strict readers.
- The report names the older readers that still fail.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Anonymized service and client | A client status command rejected a record after one optional field was added. | The read model changed to ignore unknown fields. |
| Anonymized deployed service | A new publisher replaced a discovery record with a schema that removed required fields and added fields forbidden by a deployed strict reader. | The original path kept the predecessor projection and a versioned path carried the new schema. |
| Anonymized multi-reader setup | Dual public records, a root alias, and a schema-2 credential profile keyed by deployment identity. | Current readers selected the predecessor path and failed with an empty identity. The reader-side resolver preferred the versioned sibling at every boundary, including the alias and a bare relative name. The predecessor bytes stayed unchanged. |
| Anonymized generated consumer | A reader selected a bare relative predecessor name at install time and stored the resolved versioned path in a generated helper. | The helper worked from the selection directory but failed from another directory with an empty identity. The observed failure adds the anchor requirement to the reader-side resolver. |

## References

- [Related entry on additive fields and identity digests](descriptor-digest-readmission-additive-fields.md)

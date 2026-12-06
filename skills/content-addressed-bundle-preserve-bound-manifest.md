---
name: content-addressed-bundle-preserve-bound-manifest
description: "Add a new content-addressed execution bundle without changing an earlier preparation record that a receipt binds. Use when a code change needs a new sealed bundle after preparation, and the available root builder regenerates the bound record."
category: architecture
date: 2026-11-30
version: "1.0.0"
user-invocable: false
tags:
  - content-addressed
  - execution-bundle
  - prepared-manifest
  - receipt-binding
  - hash-chain
  - immutability
  - provenance
---

# Add a Bundle Without Rewriting a Bound Preparation Record

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-30 |
| **Objective** | Use a new content-addressed execution bundle while earlier completion receipts remain valid. |
| **Outcome** | Operational. The new bundle was published in its own immutable directory, and every record bound by an earlier receipt stayed byte-identical. |

## When to Use

- A completion or interface receipt records the SHA-256 of a preparation manifest.
- A code change needs a new sealed execution bundle after that preparation.
- The available root builder regenerates the whole root, including the preparation manifest.
- Older interface evidence must stay valid while a new run uses the new bundle.

Do not use this rule when the new bundle changes an input that the preparation manifest must record. In that case, do a new preparation and publish a new receipt.

## Verified Workflow

### Quick Reference

```text
Materialize only the new content-addressed bundle.
Leave every record that an earlier receipt binds byte-identical.
Do not run an aggregate root builder to add the bundle.
```

### Suggested Approach

1. **Find the binding before you write.** Read the downstream receipt. Identify each field that records a file hash or an absolute path. Hash the current files. Record the values.
2. **Inspect the builder path.** If the builder writes the preparation manifest, the interface record, the corpus record, or a protocol record, it is not a bundle-only operation. Do not use it for this change.
3. **Materialize the bundle by itself.** Call the bundle materializer directly. Publish a new `bundle-sha256-<digest>` path. Keep its files immutable. Do not overwrite an earlier bundle.
4. **Verify byte identity for bound records.** Hash each bound record before and after bundle materialization. Require the same bytes and the same SHA-256. Also check that no cache files appeared in the new bundle.
5. **Use the new bundle explicitly.** Pass its full path to the launcher. Record its identity in the new run record. Do not infer the new identity from an old receipt.
6. **Keep the old evidence.** The old receipt stays valid because its bound record did not change. The new run record names the new bundle and explains the difference.

Completion condition: the new bundle exists at its own content address, every earlier bound record is byte-identical, and the new run record names the new bundle identity.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | --------------- |
| Rebuild the root to add a bundle | Ran the full root builder after the interface receipt existed | The builder regenerated the preparation manifest, so its SHA-256 changed and the receipt no longer matched | Separate bundle publication from root preparation |
| Patch the preparation manifest | Edited the manifest to name the new bundle | The record hash changed, and a byte-bound receipt refused it | Do not edit a record that a receipt binds |
| Reuse the old bundle directory | Replaced files under the old content address | Content-addressed paths must not change. Old runs and new runs then shared one mutable identity | Publish a new content address |
| Rely on an old run record | Used the earlier receipt to describe the new run | The old record names the old bundle and cannot prove the new code | Write the new bundle identity into the new run record |

## Results & Parameters

### Configuration

```yaml
bundle_update:
  operation: materialize_only
  destination: new_content_addressed_directory
  overwrite_existing_bundle: false
  bound_records:
    before: record_sha256
    after: record_sha256
    rule: require_byte_identity
  new_run_record:
    required: bundle_sha256
  root_builder:
    allowed: false
    reason: it regenerates receipt_bound_records
```

### Expected Output

- A new immutable bundle directory with a new content address.
- Unchanged bytes and SHA-256 values for every earlier bound record.
- A new run record that names the new bundle.
- An explicit statement that the earlier receipt remains valid for the earlier preparation.

## Verified On

| Project | Context | Details |
| --------- | --------- | ------- |
| Internal research campaign | A sealed execution bundle changed after interface preparation; the earlier completion receipts bound the preparation record by SHA-256 | See [notes](content-addressed-bundle-preserve-bound-manifest.notes.md) |

## References

- [A live hotfix rotates the whole content-addressed identity chain](live-hotfix-content-addressed-identity-rotation.md) — related rule: do not edit a read-only, signature-protected manifest.
- [Sealed receipt runtime revival](sealed-receipt-runtime-revival.md) — rebuild missing sealed artifacts at the pinned paths, and bind substitutes by their own identity.
- [Acceptance check receipt requires explicit success](acceptance-check-receipt-requires-explicit-success.md) — a receipt must show the accepted state, not only the attempted action.
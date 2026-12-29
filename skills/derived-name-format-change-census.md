---
name: derived-name-format-change-census
description: "Change the format of a derived name or identifier that durable records validate and discovery queries match by exact equality. Use when a change adds or removes a discriminator, suffix, or prefix in a derived name; when a record validator compares a stored name with a legacy literal; when a sibling workflow discovers the same submissions by exact name through a scoped query; or when old and new forms must coexist during rollout."
category: architecture
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - derived-name
  - identifier-format
  - legacy-admission
  - coexistence
  - durable-records
  - validator-census
  - discovery
  - compatibility
---

# Derived Name Format Change Census

## Overview

| Field | Value |
| ------- | ------- |
| **Objective** | Change the format of a derived name without breaking record validation, discovery, or sibling workflows. |
| **Outcome** | One derivation function and one coexistence predicate own the name family. New and legacy forms both pass validation and discovery. |
| **Verification** | Plan-stage only: a read-only census at a pinned base and a two-round plan review exchange. No implementation or test run confirmed this rule. |

A derived name usually has one derivation function. The same spelling also appears in inline format
strings, record validators, and exact-name queries. A format change that updates only the derivation
function and its callers passes a symbol search and still breaks at three other sites:

- durable record validators that compare a stored name with the legacy literal;
- discovery queries that list names from an exact set or through an injected queue view;
- sibling workflows that submit through the same path but discover by the old name.

Treat the name as a versioned format with one coexistence predicate and a legacy admission window.

## When to Use

- A change adds or removes a discriminator, suffix, or prefix in a derived name or identifier that
  durable records store and discovery paths match.
- A record model validator compares a stored name with a derived literal spelling.
- A sibling workflow submits through the same path, but lists or cancels items by exact name through
  its own query or an injected queue view.
- Old-form items from a previous release stay live while new-form items start.

## Verified Workflow

### Quick Reference

```bash
# 1. Census by the fixed literal segments and inline templates of the derived
#    spelling, not by the derivation function name.
git grep -n -e '<ns>-<kind>-' -- <source-dir>
git grep -n -E 'f".*-<kind>-\{.*\}"' -- <source-dir>

# 2. Classify each hit by role:
#    derivation | inline rebuild | record validator | exact-name filter | query view
```

### Suggested Approach

1. **Build the census from the format template, not the function name.** Search every fixed literal
   segment of the derived spelling and every inline interpolation that rebuilds it. A symbol search
   for the derivation function finds its callers only. It cannot find a model validator, an
   allowlist, or a helper that rebuilds the spelling with an f-string. Write the census as a table
   with one row per site and its role: derivation, inline rebuild, durable-record validator,
   exact-name filter, or scoped query injection.

2. **Fix durable record validators first.** A validator that compares a stored name with the legacy
   literal rejects the new form at construction and at each reload or revalidation of the record.
   Expect more than one validator on one path: a submission-claim record and a registration record
   can both carry the verified name, and the claim record can fire earlier at submission time.
   Widen only the kind whose name changes. Keep kinds that stay single-instance exact.

3. **Read the stored name. Do not re-derive it.** If a durable record already stores the verified
   name (for example in a fingerprint captured from the first observation), lifecycle checks read
   that stored name. Do not re-derive the expected name from the context and the object key at a
   later check. The derived value cannot contain the per-submission discriminator. This reuses the
   existing durable field and needs no schema change.

4. **Write one coexistence predicate next to the derivation.** The predicate accepts the new form
   and the committed legacy form: the exact legacy spelling, or the legacy prefix plus a token with
   a fixed length and a character set that fits the name grammar. Count the added suffix bytes in
   the name-length guard and in the configuration validator that checks the worst case per model or
   item. Use the same predicate at each record validator, exact-name allowlist, and discovery
   filter.

5. **Select the discriminator with the least new state.** A random per-submission token rendered
   into the name needs no allocator and no new state owner. An item-id-derived token is impossible
   when the name is rendered before submission returns the id. A durable slot-index allocator adds
   a state owner and a claim protocol without a current consumer. Select the random token and
   record the rejected alternatives.

6. **Extend the predicate through sibling workflows. Do not carve out the old name by run mode.**
   When a sibling workflow shares the submission path but discovers its items by exact legacy names
   through its own query or an injected queue view, switch that discovery to the same predicate.
   An exact-name server filter cannot enumerate a random token. Use a bounded full listing plus a
   client-side family filter, and keep the refusal for names outside every admitted family. Reject
   a legacy carve-out: it mints names by run mode, creates a second naming rule that each future
   consumer must know, needs a mode flag through submission and rendering, and leaves the
   uniqueness requirement unmet in that workflow.

7. **State the coexistence window in the plan and in the rollback note.** Old-form items and records
   stay valid until they retire. The previous release's exact-name allowlist and validators reject
   the new form, so a control rollback requires a drain of live new-form items first. Add
   new-form and legacy-form behavior tests for each changed module: derivation, length guard,
   validators, discovery admission and refusal, sibling-workflow convergence, and the
   name-mismatch refusal.

8. **When a review finding cites one missed site, sweep the class and disclose more.** Re-run the
   census from step 1 at the base revision. Fix every site with the same role, including sites that
   the finding did not name. State what the sweep found beyond the finding.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Census by the derivation function name | The plan listed the derivation call sites, rendering, and the discovery callers found by a symbol search. | The plan missed two blocking classes: durable record validators that compare the stored name with the legacy literal, and a sibling workflow that discovers by exact legacy names through an injected queue view. | Inline format strings do not call the derivation function. Search the format template and classify each hit by role. |
| Fix only the validator the finding names | The first repair changed the one validator that the review reported. | A second validator on the same submission path checked the same legacy literal and fires earlier at claim time. | Search every record model for the literal spelling and fix the class. Disclose the extra site. |
| Legacy carve-out by run mode for a sibling workflow | Keep a sibling workflow on legacy names when it shares the submission path but not the discovery predicate. | It mints names by run mode, needs a mode flag through submission and rendering, and leaves the uniqueness requirement unmet in that workflow. | Extend the one canonical predicate through that workflow's discovery path. |
| Re-derive the expected name at lifecycle checks | Compare an observed name with a name derived again from the context and the object key. | The re-derived value is the legacy spelling, so new-form items fail the name comparison. | Read the verified name from the stored record fingerprint. |

## Results & Parameters

### Configuration

```yaml
name_format:
  legacy: "<namespace>-<kind>-<model>"
  new: "<namespace>-<kind>-<model>-<token>"
  token: "fixed length and charset that fit the name grammar; 8 lowercase hex characters in this session"
coexistence_predicate:
  accept: "exact legacy form OR legacy prefix + token with fixed length and charset"
  owners: [record validators, exact-name allowlists, discovery filters, sibling queries]
length_guard:
  worst_case: "the configuration validator formats a sentinel token for each model"
durable_name_source: "stored fingerprint field; no schema change"
rollback_boundary: "drain live new-form items before a control rollback"
```

### Expected Output

- One derivation function and one coexistence predicate own the name family.
- Each literal rebuild of the derived name appears in the census and uses the predicate.
- New-form and legacy-form records, queries, and sibling workflows all pass.
- Wrong-family or malformed names are refused.
- Names stay inside the length limit with the token overhead.

## Verified On

| Project | Context | Details |
| --------- | ---------------- | --------------- |
| A control-plane service | Plan-stage only: read-only census at a pinned base and a two-round plan review exchange. | Review round 1 raised two major findings (a durable-record validator class and a sibling workflow with exact-name discovery) and one line-pin nit. The author round widened the census, found a second validator on the same path, added one coexistence predicate over the legacy and new forms, and the reviewer gave a terminal GO. No implementation or test run confirmed the rule. See [notes](../skills/derived-name-format-change-census.notes.md). |

## References

- [derive-pin-from-source-of-truth-not-hardcoded-literal](derive-pin-from-source-of-truth-not-hardcoded-literal.md) — a copy of a derived value drifts from its owner; read the canonical source.
- [config-entry-removal-repo-wide-identifier-sweep](config-entry-removal-repo-wide-identifier-sweep.md) — search every spelling of an identifier before the first push.
- [planning-removal-scope-all-expressers](planning-removal-scope-all-expressers.md) — scope a change by every site that expresses the behavior.
- [logical-model-family-rename-with-storage-exceptions](logical-model-family-rename-with-storage-exceptions.md) — logical names, recorded names, and physical paths are different classes.

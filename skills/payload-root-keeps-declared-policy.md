---
name: payload-root-keeps-declared-policy
license: BSD-3-Clause
description: "Check the declared path policy on a subtree root before an opaque payload or content-tree classifier takes over. Use when (1) an inventory or conformance scanner splits a tree into declared authority paths and payload subtrees; (2) a glob or prefix classifier matches both a root directory and its contents; (3) declared mode, owner, group, type, or ACL findings do not appear for a payload root; or (4) the root is reported once as a declared path and again as an undeclared payload item."
category: architecture
date: 2026-12-30
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - path-policy
  - manifest
  - conformance
  - inventory
  - payload
  - subtree
  - classification-order
  - acl
  - policy-scope
  - evidence
---

# Keep Declared Policy Checks on Payload Subtree Roots

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Keep declared metadata checks on a subtree root when the scanner treats the contents below that root as opaque payload. |
| **Outcome** | Successful. Declared root policies now produce required findings, and a conforming root keeps its declared result without a second undeclared row. |
| **Verification** | verified-local - focused scanner tests passed for literal roots, wildcard child roots, policy failures, and the conforming root path. |

A payload classifier selects a subtree for content scanning. It does not remove
the manifest contract of the directory that anchors that subtree. Evaluate the
root policy before the classifier short-circuits the authority walk. Emit one
root observation, then scan its contents as payload.

## When to Use

- A scanner partitions a managed tree into declared authority paths and payload
  trees, and it reports metadata findings for both groups.
- A payload matcher uses a prefix or glob pattern. The pattern matches the root
  directory itself and every entry below it.
- A declared mode, owner, group, type, link, or ACL contract applies to the root
  directory, but no declared finding row appears for that directory.
- The scanner reports a conforming payload root as undeclared or unclassified,
  or it emits the root twice: once from the authority walk and once from the
  payload walk.

Do not use this skill for an excluded boundary that the manifest says is not
entered. That boundary is recorded and skipped on purpose. Do not use it for a
content-only scan that declares no policy for the subtree root.

## Verified Workflow

### Quick Reference

```python
for entry in walk_authority(root):
    if is_payload_root(entry.relative_path):
        policy = declared_policy_for(entry.relative_path)
        if policy is not None:
            emit_declared_findings(entry.observation, policy)
        else:
            emit_undeclared_findings(entry.observation)
        if entry.is_same_device_directory:
            queue_payload_scan(entry)
        continue
    # Normal authority path handling.
```

Queue the payload scan for content findings and counts. Do not emit a second
root row in the payload walk.

### Suggested Approach

1. **Separate the root contract from the payload scope.** The payload class
   applies to entries below the matched root. The matched directory remains a
   declared path when the manifest contains a policy for it. Read the policy
   table before the classifier branch, not after it.
2. **Emit declared findings for the matched root.** Check the root's type,
   device, owner, group, mode, link count, setgid rule, and ACL state against
   the declared policy. Generic undeclared invariants do not prove that a
   directory mode is in the declared allowed set, and they can miss owner,
   group, and ACL contracts.
3. **Handle a matched root with no declared policy once.** Apply the generic
   undeclared checks to the root observation and give it the payload path
   class. Do not repeat those checks in the payload phase.
4. **Reuse the root observation.** The payload phase needs the root descriptor
   for bounded traversal and an informational count. It must not re-observe
   the root without its policy, because that replaces a conforming or
   repairable status with an unclassified status and hides the scan result.
5. **Keep both findings.** A declared root failure does not suppress findings
   below the root. Report the root failure and continue the payload scan when
   the entry is a same-device directory. Keep the payload budget separate from
   the authority budget so a payload timeout does not hide authority findings.
6. **Apply the rule to every matcher shape.** Test a literal top-level root, a
   wildcard child root below a declared parent, and a deep wildcard root.
   Include one conforming root arm, one declared policy failure arm for each
   root policy group, and one root with no declared policy. The conforming arm
   must show that no undeclared or unclassified root row appears, while the
   payload content scan still runs.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ---------- | ---------------- | --------------- | ---------------- |
| Check the payload matcher first | Queue the matched root for payload scanning before the policy lookup. | Declared mode, owner, group, and ACL checks never ran on the root. Generic undeclared checks reported only shared-write and generic invariants, so manifest-owned directory policies were unverified. | Resolve the root policy before the payload short-circuit. |
| Re-observe the root in the payload phase | Scan the queued root again with no policy and emit an undeclared row. | A conforming record became an unclassified undeclared payload item. The root had two roles and two different result rows, and the declared result disappeared. | Emit the root once from the authority observation. Use the payload observation only for traversal and counts. |
| Fix only literal root patterns | Add a policy check only when the whole relative path equals a top-level root name. | Wildcard child roots and deep wildcard roots also matched their payload patterns and skipped their own declared directory policies. | Apply the root-policy rule to every payload matcher result. |

## Results & Parameters

### Configuration

```yaml
payload_root_rule:
  policy_lookup: before_payload_short_circuit
  root_emit_count: 1
  declared_root_findings: [type, device, owner, group, mode, link_count, setgid, acl]
  undeclared_root_findings: generic_invariants_once
  payload_phase:
    emit_root_row: false
    use_root_for: [descriptor_traversal, owner_writable_count]
  policy_failure:
    keep_payload_scan: true
    keep_budget_separate: true
```

### Expected Output

- A manifest-owned payload root reports required declared findings when its
  metadata fails policy.
- A conforming payload root reports no undeclared or unclassified root row and
  keeps its payload content count.
- A payload root without a declared policy gets one generic result with the
  payload path class.
- A payload timeout does not hide an authority finding on the root or on
  another authority path.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| An anonymized path-policy scanner | Review-driven correction with focused tests | Local temporary-directory tests covered declared and undeclared roots, wildcard roots, and conforming roots. See [notes](payload-root-keeps-declared-policy.notes.md). |

## References

- [Live-lane consistency scan tolerates writers](live-lane-consistency-scan-tolerates-writers.md) — whole-tree scanning while writers change runtime entries.
- [Negative-scan coverage attestation](negative-scan-coverage-attestation.md) — prove that a scan result covered its intended inputs.
- [Shared filesystem group directory provisioning](shared-fs-group-directory-provisioning.md) — coordinate directory modes with the declared path manifest.

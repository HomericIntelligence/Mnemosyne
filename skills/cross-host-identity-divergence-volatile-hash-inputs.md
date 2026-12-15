---
name: cross-host-identity-divergence-volatile-hash-inputs
license: BSD-3-Clause
description: "Keep a content-derived identity hash free of launch-volatile inputs and of checks that refuse on a per-host stable identity difference, so that every host of a shared filesystem computes the same identity and a route proceeds across hosts. Use when (1) a job rendered on one host fails an identity check after re-resolution on another host while all declared inputs are identical; (2) you design or review a digest or identity that different hosts must compute identically; (3) two resolutions of one logical deployment give different digests with no specification change; (4) a retained intent record stores a hash of the whole environment or gateway record and can never continue after a reload; or (5) a dispatch, route, or identity check refuses a cross-host command on a registry digest difference even when the cluster, deployment, socket path, and schema agree."
category: architecture
date: 2026-10-22
version: "1.3.0"
user-invocable: false
verification: verified-live
tags:
  - content-addressed
  - identity-hash
  - shared-filesystem
  - cross-host
  - mount-metadata
  - st-dev
  - inode
  - render-run-boundary
  - fail-closed
  - persisted-binding
  - recovery-verb
---

# Cross-Host Identity Divergence from Volatile Hash Inputs

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-22 |
| **Objective** | Keep one content-derived identity equal on every host of a shared filesystem, without masking real identity changes. |
| **Outcome** | Successful. Removing the mount-instance fields from the identity payload restored cross-host agreement; a rendered job now verifies after re-resolution on any node; the constancy rule held again in live cross-host probes. The same rule applies to a per-host registry digest: the check proceeds and logs drift instead of refusing the route. |
| **Verification** | verified-live - the defect was proven by cross-host payload diffs and deterministic short-lived job failures, the fix was verified by the same probes on the same hosts, and regression coverage guards the render/verify boundary. |

## When to Use

- A job specified or rendered on one host fails on another host with an identity mismatch. The recomputed value differs from the rendered value, while every declared input (specification, release, paths, principals) is identical.
- Two resolutions of one logical deployment produce different digests with no operator edit.
- A cross-host fingerprint check in a rendered environment, scheduler-retained evidence, or a service record fails closed although the compared artifacts are identical.
- You design or review a content-addressed identity that different hosts must compute identically on a shared or parallel filesystem, or across launcher and mount lifecycles.
- A retained intent or pending-request record stores a hash of the whole environment or configuration record. Each reload changes that hash, the record cannot continue, and no client path rebinds or abandons it.
- A persisted state record (a lifecycle journal, a lock, an intent file) binds a file by its stat fields and a digest. The same user later runs the tool on another node. The tool fails at once with a "record does not match the saved file" error, although the file inode and digest are unchanged. Only the device number differs.
- A dispatch or route check refuses a cross-host admin command on a registered-spec digest difference, even when the cluster, deployment, socket path, and schema are unchanged.

Do not use this skill to plan the live rotation chain after an intentional identity change. Rotation mechanics have their own entry; the rotation here is a one-time consequence of removing bad inputs, not the recurring operation.

## Verified Workflow

### Quick Reference

```text
An identity hash MAY contain only inputs that stay constant on every host
and at every launch of the same logical object:
  - specification or configuration content,
  - release and component identities,
  - agreed path strings, and
  - static binding digests.
An identity hash MUST NOT contain mount-instance metadata:
  - device numbers (st_dev), and
  - inode numbers (st_ino).
Keep the volatile values in a same-host revalidation. On one host they are
consistent, so they still detect a root or path swap inside a live process.
Diagnostic: dump the canonical hash payload on each host and diff every
leaf field. Each differing leaf is evidence for or against removal.
If the second host cannot run probes, re-run the production payload
construction on one host and change exactly the suspect leaf class: an
exact digest match is decisive; a mismatch only removes that hypothesis.

Per-host stable inputs (a digest that differs because the host differs,
for example a registry path that lives on one host) are not volatile
inputs. Do not remove them from the identity. Stop the route refusal
instead: keep the deployment and cluster identity, socket path, and schema
checks fail-closed; log the digest difference; let the request proceed.
The operator already records the digest as drift when it answers.
```

### Persisted binding record (no hash payload)

The constancy rule also applies when no hash is computed on two hosts. A record that is written on one node and compared on another node is a cross-host identity too.

- Compare the content digest as the identity. Compare the inode only as a same-file check, and only if the file is not replaced between writes. Never compare the device number across nodes.
- Keep the device number, if at all, as same-host evidence that a change is not a swap.
- Test the property directly: same inode, same digest, different device number must stay bound. A changed digest must still fail closed.
- Check the state machine for a recovery verb. If a record can reach a state that no command can leave (no abandon, cancel, or restart), a binding defect strands every affected user until someone edits the store by hand. Ship the fix to the comparison and a supported way to abandon the record. Do not make users hand-edit the store.
- Diagnostic that separates this defect from a real swap: compare the stored fields with the current `stat` and digest field by field. If only the device number differs and the digest and inode match, the cause is the node change, not an edit of the file.
- A generation that hashes the complete environment or configuration record is volatile in the same way. Compare the fields that identify the object, or store a stable identity for it. Do not bind a durable record to a value that changes when an unrelated part of the record changes.
- Count the comparison sites before you patch. A generation value is usually compared in several places. A patch that changes one comparison leaves the others strict, and the record still dead-ends. Patch every site, or change the value at its source.
- Keep the interim patch and the upstream fix equal in scope. An interim patch that ignores the whole class everywhere, where the upstream fix ignores it only across a boundary, changes behavior when the release replaces the patch. Record the difference and the retirement condition.

### Per-host stable identity difference (route proceeds, drift logged)

A digest that differs because the HOST differs, not because an input is volatile, needs a different remedy. The digest itself stays in the response: it is release evidence that the operator records and returns, never identity that refuses the route. The route check must tolerate the difference and log it. A foreign deployment, foreign cluster, foreign socket path, broken record schema, or fingerprint failure still refuses. This branch applies when a dispatch, route, or dispatch check compares a registered spec digest from a local registry with the operator-published digest and refuses on a drift difference. Keep the cluster identity, deployment identity, socket path, and schema checks fail-closed; keep the digest difference a log line, never a refusal. Do not drop the digest input from the identity; the operator needs it to record drift.

### Suggested Approach

1. **Apply the constancy rule to every hash input.** An input belongs in a cross-host identity only when a change to that input means a genuinely different logical object. Device numbers are a property of one client's mount instance: on some shared or parallel filesystems, different clients report different values for the same object. Inode numbers change at any directory replacement. Both change with no change to the logical deployment. Exclude the full class, not only the field that failed today.
2. **Keep host-local protections.** The same volatile fields continue to serve a binding or revalidation that compares two resolutions on the SAME host. Those checks still detect a root or path swap within one running process; the fields are invalid only as cross-host identity material.
3. **Expect one controlled rotation.** Identities computed before the correction differ from identities after it. Stored records that pin the old identity fail closed until their owner publishes again. That fail-closed churn is the designed migration path for an identity change; plan for it once.
4. **Diagnose divergence with data, not with payload retyping.** Resolve the canonical payload on the real second host and diff every leaf. A healthy diff is empty. Each differing leaf must be either a real identity difference (path, binding digest) or a volatile value to remove. A manual replay that retypes candidate values into a hand-built copy can diverge from the production payload construction and mislead; see the failed attempts. When the second host cannot execute probes (scheduler queues, drained node, missing permission), use a bounded alternative: on any reachable host, resolve the real object through production code and re-hash the production payload with exactly the suspect leaf class changed. An exact match with the observed second-host digest is decisive. A mismatch only removes that hypothesis; it does not clear other leaf classes, because the replay construction or the hypothesis can still be wrong.
5. **Test the cross-boundary property directly.** Build two mount-instance fixtures that differ in every volatile field and in nothing else. They must give the same identity, and the production verification function must accept the rendered evidence of the first fixture when evaluated after resolution with the second.
6. **Keep the per-host stable digest difference as a drift log, not a refusal.** A host registry resolves its own digest (for example from an absolute registry path that lives on that host). That difference is stable per host and needs no hash-input change. Drop the route-refusal branch, keep the deployment identity, cluster identity, socket path, and schema checks, and let the operator record the difference as drift. Do not remove the digest input from the identity or from the request: it is the release evidence that the operator records. Do not let a per-host stable difference vanish into the same branch as the mount-instance inputs; the remedy is opposite (keep the input, stop the refusal).

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Manual payload replay | Flip the suspect values in a hand-built copy of the payload on one host and compare the digest with the observed second-host digest. | The manual replica did not reproduce the observed digest: its construction diverged from the production payload code (field set and branch handling). | Retype nothing into a hand-built copy. A complete leaf diff between real resolutions is decisive. If second-host execution is unavailable, a re-hash that starts from the production payload object and changes one suspect leaf class is decisive only on an exact digest match. |
| Retry the tool after a binding mismatch | Re-ran the same command on the new node, with and without the rotate option. | The record binds the device number from the old node. Every retry fails at the same prepare step before any request is sent. | A binding mismatch with an equal digest is a durable dead end. Compare the fields; do not retry. |
| Patch only the first binding comparison | Changed one comparison to ignore the volatile field. | The same generation value is compared at several sites, so a later comparison still refused the record. | Count the comparison sites, change the value at its source, or patch every site. |
| Keep inode numbers in the hash | Cross-host probes showed equal inode values, so only device numbers looked unsafe. | The equal inode values were luck of one mount generation, not a contract. Any directory replacement changes inode numbers at the next launch. | Constancy must hold across launches, not only across the mount instances that exist today. Remove the full volatile class in one change. |
| Refuse a route on a per-host stable digest difference | Kept the route-refusal branch even though the only difference was the per-host registry digest. | The check refuses a same-deployment remote command from every node that does not run the operator, leaving no legitimate path; a request cannot proceed at all. | Stop the refusal; keep the deployment, cluster, socket path, and schema checks; log the digest difference and proceed. Do not remove the digest input; the operator needs it to record drift. |

## Results & Parameters

### Configuration

```yaml
identity_payload:
  allowed_inputs:
    - specification_content
    - release_and_component_identities
    - agreed_path_strings
    - static_binding_digest
  excluded_inputs:
    - device_number        # st_dev: client mount-instance property
    - inode_number         # st_ino: changes at any directory replacement
persisted_binding_record:
  compare: [content_digest]       # identity
  compare_if_file_not_replaced: [inode_number]
  never_compare_across_nodes: [device_number]
same_host_revalidation:
  keep_inputs:
    - device_number        # valid and useful within one host
    - inode_number
route_proceeds_branch:      # per-host stable registry digest
  drop_from_refusal:
    - registered_spec_sha256_drift   # release evidence, recorded by the operator
  keep_refusal:
    - cluster_id
    - deployment_id
    - socket_path
    - schema
    - ca_fingerprint
```

### Expected Output

- One identity digest on the control node and on every compute node of the shared filesystem, including nodes whose client reports a different device number.
- A job rendered on the control node passes its in-job identity check at the first attempt on any node.
- Stored identities rotate exactly once when the correction deploys, and then stay stable across nodes and relaunches.
- A cross-host admin request that carries a per-host registry digest proceeds; the drift stays logged and recorded, never refused.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private shared-cluster deployment (identifiers withheld) | Content-derived deployment identity verified through a scheduler-submitted job across login and compute hosts of one parallel filesystem | Cross-host probes and failure shapes in [notes.md](cross-host-identity-divergence-volatile-hash-inputs.notes.md). |
| Private shared-cluster deployment (identifiers withheld) | Cross-host admin transport refuses a route on a per-host registry digest | Route proceeds as drift log after the guard; no digest refusal, no deploy change. |

## References

- Related intent with different scope: live rotation of a content-addressed identity chain after an intentional input change (entry `live-hotfix-content-addressed-identity-rotation`, pending publication at authoring time).
- Public background on `stat` device and inode fields: POSIX `stat(2)` manual page for the host.

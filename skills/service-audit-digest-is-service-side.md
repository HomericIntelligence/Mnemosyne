---
name: service-audit-digest-is-service-side
license: BSD-3-Clause
description: "Verify what context digest a client sent before you diagnose a context or spec digest mismatch. Use when: (1) a service rejects a request with a context or spec digest mismatch, (2) you read a service audit record to prove what the client sent, (3) every audit record shows the same digest although the client computes a different value, or (4) you must separate a client-side context path fault from a request digest fault."
category: debugging
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags: [context-mismatch, digest, audit-record, provenance, client-server, debugging, verification]
---

# A Service Audit Digest Is the Service's Own Context, Not the Request

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Find the source of a context or spec digest mismatch without using a service audit field as proof of the client request value. |
| **Outcome** | Operational. Source reading and live audit records showed that the digest in the service audit record came from the service's bound context. A client-side log line recorded the digest that the client sent. The mismatch was then attributed to the service context, not to a stale client. |

A request can carry a context digest, and the service can write a field with
that same name to its audit record. The two values can come from different
objects. A service often computes its audit context fields from its own bound
context. In that case, the audit record shows the service digest for every
request. It does not show the digest that the client sent.

## When to Use

- A service rejects a request with a context, registered-spec, or spec digest mismatch, and you must prove which side sent or registered which value.
- You compare a digest field in a service audit record with the expected client digest.
- Every audit record from the service shows the same digest, while the client computes a different value.
- You suspect that a client runs stale code because the audit record shows an older digest.
- You design a diagnostic path for a digest mismatch between a client and a control-plane service.

Do not use this skill to decide which context file a client must pass. Use
[stale-install-registry-mismatch](stale-install-registry-mismatch.md) and
[release-context-change-prior-client-before-cutover](release-context-change-prior-client-before-cutover.md)
for registry admission and client-context pairing.

## Verified Workflow

### Quick Reference

```text
1. NAME the three sources: client-resolved context, request payload, and
   service audit/response context.
2. PROVE the sent value in the client process before the call.
3. READ audit outcome fields (request id, phase, ok, error code); do not read
   the context digest as request evidence.
4. INSPECT the audit writer. If the record expands service context evidence,
   its digest field is service-side for every request.
```

```bash
# Before the request: compute the digest from the context the client resolves.
# Use the same helper that the request builder uses, and write the value to the
# client log or a temporary private evidence file.
<client-python> -c '<call the client resolve helper and digest helper; print the digest>'

# After the request: read the outcome fields for that request id from the audit.
<audit-query> <request-id> --fields request-id,phase,ok,error-code,error
```

### Suggested Approach

1. **Separate the digest sources.** The client resolves a context and computes a request digest. The service validates the request against its own bound context and computes a service digest. A response or audit envelope can contain the service digest under the same field name as the request digest.
2. **Prove the client sent value in the client process.** Run the client digest helper with the actual context path and code version. Record the result before the request, for example in the client log or a private evidence file. Do not infer the sent value from the service audit record.
3. **Inspect the service audit writer.** Find the function that composes the audit record. If it expands service context evidence (a helper that returns fields of the bound service context) and not the request fields, the digest in the record is the service digest. A strong tell is one constant digest in every record, including rejected requests, while the client computes another value.
4. **Read the audit fields for the facts they carry.** Use the request id, phase, ok flag, error code, and error text to classify the outcome. Do not use the audit context digest as the value that the client sent.
5. **Compare correct pairs.** Compare the client request digest with the expected digest for the client context version. Compare the service audit digest with the active service context digest. A difference between these two pairs is a context mismatch, not proof that the client sent a wrong value.
6. **Close the diagnosis from both sides.** Use client-side evidence for the sent digest and service-side evidence for the active registered context (startup record, heartbeat, or read-only status query). If one side has no proof, add a client-side diagnostic line before the call. Do not change the audit field to carry request data only for diagnosis.
7. **Report the source of each value.** State where the client digest came from, where the service digest came from, and why the two differ. State any side that lacks evidence as a limit.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Read the audit record as request evidence | Compared the digest field in the service audit record with the expected new digest after a rejected call | The service composed that field from its bound context, so it showed the service digest | Read the audit writer source; the field name does not prove the request source |
| Blame stale client code | Inferred that the client still ran the prior version because the audit showed the prior digest | The client process imported the new code and computed the new digest; only the audit field held the prior value | Verify the client process code and digest on the client side before you blame a stale process |
| Test alternate context selections | Computed per-deployment digests for several context files and compared them with the audit value | None could match, because the audit record did not carry the client value | Inspect the audit writer before a broad hypothesis search |
| Repeat the request from a direct CLI call | Ran the same client command directly and read the audit record again | The audit record showed the same service digest for every call | Repetition cannot fix a provenance mismatch; change the evidence source |

## Results & Parameters

### Configuration

```yaml
digest_sources:
  client_request_digest: computed by the client from its resolved context
  service_audit_digest: computed by the service from its bound context
  proof_of_sent_value: client-side log line or private evidence file written before the call
audit_outcome_fields: [request_id, phase, ok, error_code, error]
comparison_pairs:
  client: request_digest == expected_digest_for_client_context
  service: audit_digest == active_service_context_digest
```

### Expected Output

- The client log shows the exact digest that the client sent before the request.
- The audit record is used only for outcome fields, not as proof of the sent digest.
- The service digest is compared with the service's active context, and the client digest with the client's context.
- The report names the source of each digest and states any missing evidence.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private distributed control-plane deployment | Release cut before a control-plane restart | The client computed the new context digest and the service audit showed its own bound digest on rejected calls. See [notes](service-audit-digest-is-service-side.notes.md). |

## References

- [Cross-host identity divergence from volatile hash inputs](cross-host-identity-divergence-volatile-hash-inputs.md) - registered spec digest as release evidence and drift.
- [Host-bound admin CLI: overlap step and release tree](host-bound-admin-cli-overlap-step-release-tree.md) - read audit phases and outcome fields.
- [Verify another user's access level via the operator audit journal](verify-access-level-via-operator-audit.md) - proof from operator audit entries.
- [Stale-install registry mismatch](stale-install-registry-mismatch.md) - registry admission is data of one installation.
- [Release that changes the registered context: use the prior client before the cutover](release-context-change-prior-client-before-cutover.md) - pair the client and context by release.

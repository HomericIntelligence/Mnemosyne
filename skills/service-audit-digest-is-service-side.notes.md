# Notes: A Service Audit Digest Is the Service's Own Context, Not the Request

Supporting evidence for
[service-audit-digest-is-service-side](service-audit-digest-is-service-side.md).
Product, host, path, release, and digest identifiers are omitted.

## Observed failure shape

During a release cut, a client ran from a clean checkout of the new release and
resolved the new deployment context. The live service was still on the prior
release. The client sent a request that carried the new context digest. The
service rejected it with a context mismatch. This refusal was expected before
the service restart.

The service audit record had a digest field with the same name as the request
field. Every rejected call recorded the prior digest. The client process
computed the new digest. A first diagnosis treated the audit value as proof
that the client still ran the prior code, although the client process imported
the new tree.

## Source reading

The service built its context audit record from a service context evidence
helper. That helper returned fields of the context bound to the running
service. It did not read the request object's digest field. The response
builder used the same service helper. The request parser kept the request
digest in a separate field and compared it with the service digest.

Consequence: the audit digest is the service's registered context digest for
every request, completed or rejected. It cannot prove what the client sent.
The audit record remains useful for its request id, phase, ok flag, error code,
and error text.

## Verification

1. The client wrapper computed the digest from the client's resolved context
   with the same digest helper that the request builder uses. It logged that
   value before the call.
2. The logged client digest equaled the expected digest for the new release
   context.
3. The audit record for the rejected call held the service digest, which equaled
   the digest of the context bound to the live service.
4. The error code was the designed context mismatch refusal. The client had sent
   the expected value; the service was bound to the prior context.

After the service was restarted on the new context, the service audit digest
filled by the same helper equaled the new context digest. That confirmed the
field source from the other side.

## Current source check

A later code revision still composes the context audit record by spreading the
service context evidence helper. The request model keeps its own digest field,
and the service validates the request against its bound context. The field
names remain the same, so the distinction still applies.

## Limits

- The live observation covers rejected context queries, not completed mutation
  requests. The source reading shows the same helper feeds every audit record.
- The check covers one service implementation. In another service, inspect the
  audit writer before you classify the field source.
- No service code changed for the diagnosis. The fix was to record the client
  digest on the client side and compare the right pair of values.

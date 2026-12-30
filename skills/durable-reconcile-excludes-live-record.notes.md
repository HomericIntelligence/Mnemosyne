# Notes: Durable Reconcile Excludes the Live Bound Record

Supporting evidence for [durable-reconcile-excludes-live-record](durable-reconcile-excludes-live-record.md).
The main entry carries the rule. This file carries the observation sequence and the
test shape.

## Observation sequence

1. A durable store kept per-key records with a sequence index. Each record had one
   in-flight state (`requested`), one prepared state, and terminal states
   (`published`, `failed`). The store wrote with compare-and-swap and owner-only
   atomic writes.
2. A crash-reconcile pass converted every in-flight record to `failed` when a fresh
   process opened the store. The pass ran under the same lock as every mutation.
3. The admission path called the reconcile pass before it read its bound record.
   The first run of the admission test terminalized with an invalid-state reason.
   The bound record was the only in-flight record in the store, and the pass had
   written it as `failed`.
4. The repair added an upper bound to the reconcile call. The caller passes the
   index of the record that it binds. The pass converts only records whose index is
   strictly less than that value. The admission path and the worker path both pass
   the bound index.
5. The second repair changed the request path. When a request finds an open record
   for the same key with a different identity, the store writes that record as
   `failed` and appends the new record in one transition. It no longer raises a
   blocking conflict.

## Test shape

| Test | Setup | Assertion |
| --- | --- | --- |
| Live bound record survives | Create one open record in the store. Call the scoped reconcile in the same process with the bound index. | The bound record is still open. |
| Scoped pass converts older records | Create two open records. Call the scoped reconcile with the second index. | The first record is `failed`; the second is still open. |
| Crashed same-key record fails in place | Leave one open record for the key. Request a new record with a different identity. | The old record is `failed`; the new record is appended with the next index. |
| Identical open request dedupes | Request the same identity twice. | The second call returns the existing record and takes no new slot. |
| Terminal state is final | Take a record to `failed`, then try `published`. | The store rejects the transition. |

## Boundary

The reconcile call is safe only when the pass and the bound record belong to the
same locked transition. If another process holds the durable lock, fail closed
instead of reconciling or writing.

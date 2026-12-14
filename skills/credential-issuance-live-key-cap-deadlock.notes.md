# Notes: credential-issuance-live-key-cap-deadlock

Privacy-safe supporting evidence. All project, host, account, and issue
identifiers are generalized away; no key material is retained.

## Source evidence

- A holder held four live keys while the numeric cap was two. The holder's
  local material for all four was lost (the legacy store file was removed
  during unrelated cleanup).
- Every register returned the same conflict: the live-key count check counted
  the four live keys against the cap. The minted key was never inserted.
- A follow-up reconcile of the refused register stayed pending: the reconcile
  reads a durable answer for a request that inserted no row, so no answer ever
  exists. The holder-visible error reported only "the service has not
  answered", never the root conflict.
- A rotate recovery from the conflict restored the prior material, but the
  restore guard demanded an exact one-operation journal; the interrupted run
  had left a read-only follow-up entry beside the root operation, so the
  guard refused and the rotation never started.
- The service's rotate treats an unknown or absent prior key as advisory and
  supersedes every live key of the holder in the scope with a bounded grace;
  after the count check was removed, a fresh register delivered a working key
  and the acknowledge superseded the previous current key with the same grace.
- The duplicate minted key stayed refused, and the one-active-credential
  database index stayed satisfied because the acknowledge supersedes the
  previous current key before the state update.

## Decision delta from adjacent guidance

The lifecycle diagnosis skill classifies which link failed; the canonical
reader rule covers the legacy-file fallback; the smoke-evidence skill covers
live endpoint verification. None records the design rule this entry adds: a
live-key count check in a register dead-ends lost-material holders, and the
duplicate-minted-key refusal plus one-active-key uniqueness are the
protections that matter.

## Verification boundary

The removal shipped with a release that also upgraded the service, so the
mixed-generation window (an older service still enforcing the count) was
closed by the rollout, not by client compatibility. The evidence covers one
holder lifecycle end to end; it does not cover concurrently issued
credentials beyond the count bound.

# Notes: demand-list-is-executor-readability-contract

## Source Shape (Generalized)

- A serving platform on a shared cluster. A node donor runs the launch under an
  ordinary account; the launch record is rendered by the service identity.
- The administrative root held the image, model, overlay, control-venv, and seed
  stores at mode `drwxrws--- root:service-group`. The executor group list did
  not include the service group, so no path under the root was traversable for
  the executor.
- The demand builder iterated the approval inventory of roots and added every
  root unconditionally, plus the control-venv root, regardless of model usage.
  For the model in question, two roots were dead weight: weights resolved to a
  different store, and the model declared no overlays.
- The image resolver returned the pool artifact's recorded image path verbatim.
  A manual relocation of the image to the executor-readable store left the
  record pointing at the administrative root. The resolver precedence, from
  strongest to weakest, was: recorded artifact path, selection pointer, catalog
  pin, engine default. Every fallback was rooted at the administrative root;
  nothing searched the new store.
- The owner ruled out two fixes before implementation: changing the
  administrative root's permissions, and adding the executor to the service
  group.

## Open Question at Capture Time

- Whether the consumer's missing-file error was caused by the traversal denial
  or by the genuinely moved file was not isolated. The rendered record and an
  executor-side bind probe would answer it. The triage rule (walk the chain
  under the executor) resolves the ambiguity without that answer, so the entry
  does not depend on the attribution.

## Delivery Limits

- The knowledge checkout was 108 commits behind the delivery revision at
  discovery time. The duplicate check was re-run against the delivery revision:
  a keyword search over the resolved tree plus a scan of the 300 most recent
  open pull requests (the query cap). Closest merged entries inspected in full:
  rendered-artifact-paths-bind-at-runtime (temporal binding, different intent),
  per-user-writable-path-under-closed-root (design-time reachability proof,
  different intent), sealed-artifact-public-hardlink-projection (one fix class,
  referenced here). Closest open pull requests inspected: a launcher flag path
  form entry and a mount disclosure allowlist entry (different intents).
- The demand-trim implementation was a handoff specification at capture time,
  not merged code. The entry states this in Verified On.
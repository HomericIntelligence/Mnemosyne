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

## Follow-Up Implementation

- A later change in the same serving platform made approved-root mount
  emission usage-driven. The shared container-mount builder kept the complete
  approved root set, including optional roots gated by boolean opt-in flags,
  for permission validation. After validation it emitted only approved roots
  that contained a resolved artifact path or an expanded destination-mount
  source.
- Engine and donor render callers passed their resolved artifact paths to the
  builder. The gateway caller omitted the path argument and kept the full
  approved root set.
- Destination-mount sources were expanded before containment checks and added
  to the candidate set, so an explicit file bind kept its parent approved root
  mounted. Destination mounts stayed unconditional. Host-only image and archive
  paths added no container mount. Non-artifact mounts, such as the control
  environment, optional cache seed, temporary work root, and explicit
  destination mounts, stayed as before.
- Directory creation stayed separate from mount emission. An approved directory
  could remain created for the launch even when no mount used it.
- Existing boolean approval helpers kept their signatures and behavior. The
  new path-candidate extraction was shared only where behavior stayed exact.
  Running step specs kept their existing argv: the step wrapper treated the
  spec mount list as opaque and appended only its local mount.
- Focused tests covered used-root filtering, an empty path list, opt-in gating,
  destination-source containment, host-only exclusion, the artifact-less
  caller default, and old step-spec compatibility. Exact-mount assertions in
  existing tests were updated. The change passed focused tests and CI after one
  timeout-only rerun of a test shard.

## Open Question at Capture Time

- Whether the consumer's missing-file error was caused by the traversal denial
  or by the genuinely moved file was not isolated. The rendered record and an
  executor-side bind probe would answer it. The triage rule (walk the chain
  under the executor) resolves the ambiguity without that answer, so the entry
  does not depend on the attribution.

## Delivery Limits

- This amendment used a local knowledge checkout that was 109 commits behind
  and one commit ahead of the remote default branch. The write-mode resolver
  could not verify or update freshness and reported that the local revision
  was not an ancestor of the upstream revision. The delivery base came from a
  verified remote default-branch ref.
- Duplicate and open-PR discovery ran against the delivery base and the open
  pull request list. Closest merged entries inspected in full:
  rendered-artifact-paths-bind-at-runtime (temporal binding, different intent),
  per-user-writable-path-under-closed-root (design-time reachability proof,
  different intent), sealed-artifact-public-hardlink-projection (one fix class,
  referenced here), and demand-list-is-executor-readability-contract v1.0.0
  (the amended canonical entry). Closest open pull requests inspected included
  a mount disclosure allowlist entry and a lazy default scope entry (different
  intents). No open pull request changed the selected canonical entry.
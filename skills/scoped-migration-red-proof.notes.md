# Scoped Migration RED Proof — Notes

Supporting evidence for the main skill. Source identifiers, repository names, internal
paths, model names, cluster names, and issue references are withheld.

## Source case

- A read-only test agent ran one exact compatibility proof in an isolated migration
  worktree.
- The proof loaded a serving configuration, adopted a fixture image, and selected an old
  pool artifact. It then changed the configuration root for one cluster while keeping the
  recorded artifact available.
- The unchanged assertion required the rendered launch command to keep the recorded pool
  artifact weights path. The assertion failed.
- Captured diagnostics showed the rendered launch following the resolved configuration path
  instead. The weights and tokenizer drift records named the recorded path as expected and
  the resolved path as observed, with `"effect": "continued"`.
- A runtime-contract digest mismatch also remained.
- The checkpoint-manifest diagnostic still appeared. It expected a valid manifest and
  observed a verification error, with a resolution that named the launch verification
  failure and the seal-checkpoint command.
- No product file, launch behavior, test assertion, or expected value changed.

## Decision

- The exact assertion remained the primary evidence.
- Drift and checkpoint warnings were reported as separate diagnostic streams.
- The dependent migration scope stayed blocked because it consumes the affected launch
  authority.
- An independent source-only model scope was not blocked by this result. It was not reported
  as green because its tests did not run.

## Verification limits

- Only the requested scoped test ran.
- No full test suite ran.
- No serving launch ran.
- The source-only scope was not exercised.
- This is one observed case. The reusable rule generalizes the authority split and scope
  mapping, not the specific model, cluster, or repository.

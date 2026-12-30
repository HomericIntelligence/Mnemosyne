# Release Artifact Dual-Surface Publish — Notes

Supporting evidence for the main entry. These notes are not part of normal retrieval.

## Source case (generalized)

A release publish added a tooling bundle to the release. The bundle must reach the public root
of the release context (all lanes) and the published release asset (production only). The
artifact is built from the pinned candidate SHA with the proven release build script.

## Digest evidence

The pinned build was run twice from the same pinned candidate. Both builds produced the same
sha256 and byte count. A probe of the pre-existing builder (`tar -czf` with no mtime pin and no
`gzip -n`) confirmed the inputs that were missing: the mtimes, the entry order, and the gzip
timestamp. The pinned recipe (`--owner=0 --group=0 --mtime=@<epoch> --sort=name -cf - ... |
gzip -n`) is the form that matched across both builds.

## The F1 refusal shape

The published path covers both assets. A published release that lacks the additional asset, or
that carries a mismatched one, refuses with the same next-tag rule as a missing primary asset:
the published version is immutable, so corrected content goes under the next tag. The
observation/check step consults the additional asset when the step expects it; a draft that
carries only the primary asset must not pass.

## The done-marker shape

The step's done marker echoes the two values the receipt records (source SHA and artifact
sha256), read from the receipt file. A generic "step done" marker that carries only a
timestamp cannot tell a rerun whether the publish completed with the same source.

## The rehearsal shape

- A development-lane context with an isolated tmp public root and a stub forge proves the
  build, the publish, the receipt, and the done-marker path.
- The real publish command refuses to run outside the service principal, and the identity check
  runs before any change.
- The rehearsal runs no real publishes.

## Non-goal

The notes do not carry the bundle digest, the candidate SHA, the issue number, or the
repository. Those are case-specific and add no decision value.

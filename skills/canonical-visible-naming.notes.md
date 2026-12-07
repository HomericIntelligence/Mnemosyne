# Canonical visible naming — notes

Supporting evidence for [canonical-visible-naming.md](./canonical-visible-naming.md). Privacy-safe:
no product, project, host, or path identifiers; only counts, mechanics, and decision steps.

## Mechanism evidence and counts

- The derivation rule collapsed every run of non-alphanumeric characters to a hyphen. Version
  dots traveled with that collapse, turning canonical dotted identifiers into hyphenated lookalikes.
  The fix re-scopes the collapse to preserve one additional legal character class and adds
  reject guards for the two degenerate forms of that class (`..`, a leading/trailing occurrence).
- Forward surfaces swept (entire replacement set verbatim of a fixed token pair):
  recipe catalog entries and their file names, deployment lane maps, cluster card, dashboard
  glosses, runbooks scripts, and text fixtures. Fifty-one total files, two of them whole-file
  renames (one recipe, one vendored overlay artifact containing the name in its own header).
- Frozen-history holdouts accepted as-is: migration SQL, the seed data projections with their
  assertion tests, and retrospective run documents. Assertion tests that parse those records
  were reverted after the initial blind sweep flagged them for review; reverting them restored
  green runs over the same assertions.
- Residual inventory check after the sweep: zero occurrences of the retired spelling on forward
  surfaces, exactly one historical-spelling live copy in frozen artifacts and alias/dropdown
  projections.
  - The derived-slot consistency test passes for the renamed recipe and its lane entries.
  - Capacity and registry test families are indifferent to the rename and stay green.
- Full CI carried by the matrix arming path: one initial run fails its gate check at zero seconds
  with the arm label unset (expected pre-arm state); after arming, the matrix executes complete
  with no regression over the prior commit state.

## The place where a guarantee lands

The service-level declaration (deployment context block) requires every allowed entity to carry
both bounds, with the upper bound validated to be at least one. The outcome request ("registered,
perfectly useful, but always zero replicas") violates that validator in both limit dimensions: a
zero cannot be assigned, and absent bounds are also rejected. The lanes declare the unbounded
mode in which resolution reads bounds from the recipe per-cluster section. The verified place for
the guarantee is that section: floor zero, ceiling zero, so the actual pool stays at zero until
a release run raises the ceiling and re-admits the profile, while the declaration block keeps
its minimum-legal face value with a comment that points at the pinning source.

The same resolution discipline superseded a historical floor comment convention: a prior
floor guarantee was carried as a comment in the per-cluster section and was enforced by the
runtime resolving from that section, not from any context block. This new pinning followed the
identical mechanism.

## Alias layering

Two compatibility holders keep the retired spelling working during and after the move:

- The alias and dropdown projections (database-side, seeded from frozen history) keep both
  spellings so old clients and dashboards continue to resolve.
- Filesystem symlinks keep the retired directory and descriptor names pointing at the canonical
  targets for any receiver that still computes the old spelling.

A migration behavior thus also plays the recovery role; it is not an omission when it survives a
rename.

## Delivery notes

- Commit made on the skill branch from a clean checkout at the current default revision; PR
  targets the default branch; nothing on the shared checkout was modified.
- Validation: frontmatter schema and release-contract checks pass on both new artifacts; the
  full schema test module reports green.

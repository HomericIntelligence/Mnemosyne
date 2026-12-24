# Pre-Activation Installed Asset Proof — Notes

## Source Evidence

The source evidence is a publication-verification change for a Python service
package. A projected wheel removed a runtime data directory because an earlier
boundary treated the entire directory as control-only data. A later command read
that installed directory to resolve model recipes. The command reported an empty
available-model set after installation, while source-tree tests and the full
control distribution contained the data.

The same projection modified cluster profiles to remove an administrative root.
A strict installed-tree byte scan rejected any file containing that root. The
restored recipe files legitimately contained model, image, and runtime-overlay
paths below that root. The implementation retained the recipe files, used an
exact-path and file-type predicate for the byte-scan exception, and added an
installed proof before activation selection.

## Generalized Failure Sequence

1. An early publication rule excluded a directory as control-only data.
2. A later shipped feature read that directory from the installed package.
3. Source and full-distribution tests passed because they still had the data.
4. The projected distribution installed successfully and reported no available
   data, which masked the packaging defect as bad input.
5. Removing the exclusion alone would fail the strict byte scan because the data
   carried external runtime paths.
6. A normal CLI proof from the installed launcher needed an activation pointer
   and service snapshot that did not exist before selection.
7. The installed proof therefore called the installed core resolver directly with
   an empty temporary configuration root and asserted source, exact installed
   path, and exact raw bytes.

## Decision Value Added

- New trigger: publication verifies an installed artifact before its activation
  record or selector exists.
- New constraint: valid runtime data conflicts with a strict byte denylist.
- New decision branch: narrow denylist exception by exact installed parent,
  direct filename grammar, and suffix rather than prefix or content matching.
- New verification branch: installed core resolver with an isolated empty
  configuration root, plus explicit provenance, path, and byte assertions.
- New non-vacuity check: require a nonempty valid asset set before proofs and run
  verification against an unselected fresh publication tree.
- New real-artifact check: build, project, extract, and execute the proof against
  the extracted package; mocked subprocess tests alone do not execute assertions.

## Evidence Summary

- Baseline focused packaging, recipe-resolution, and data-path tests: 349 passed.
- Regression-first run selected 9 cases: 5 failed for the missing retention,
  seed proof, guard exception, and empty-seed refusal.
- Post-fix focused suite: 355 passed; no failures or skips.
- Static lint, format, and type checks passed.
- A real wheel was built, projected, extracted, and checked. The projected data
  file matched its source bytes and manifest digest; the installed proof resolved
  it from the extracted package with an empty configuration root.
- Required CI checks passed before merge. Independent plan review initially
  rejected a pre-selection CLI proof because the wrapper required activation
  state; the revised direct installed resolver proof passed review.

## Discovery and Provenance

- Local corpus discovery used the bounded skill selector at the resolved default
  revision.
- Open pull requests were enumerated and diff-scanned for the same intent. No
  open pull request targeted this intent; adjacent packaging, artifact, and gate
  entries did not include pre-activation proof under an exact-path guard.
- Delivery worktree and pull request identifiers are recorded in the delivery
  repository's commit and pull-request records, not in this retrievable entry.

# Notes: Removed Machinery Residue in Live Docs and CLI Surfaces

Supporting evidence for `removed-machinery-live-doc-and-cli-residue.md`. This file is not
part of normal retrieval.

## Source session

Multi-round pull-request review of a change that removed admission and acceptance gate
machinery from a service code base. The change deleted modules, scripts, schemas, data
directories, and CLI options. Four review rounds were needed before the removal stopped
leaving live residue.

## Residue classes found across the rounds

1. **Orphaned tooling directories.** A package with its own pytest suite and a pair of input
   files had zero consumers in the tree and no entry in the change. They still existed at the
   reviewed head, while the change description listed them as removed.

2. **Stale module rows and counts in generated alignment surfaces.** An alignment table kept
   a row for a deleted module. Its companion inventory kept rows for six deleted modules and
   seven more module names the target branch added and this change deleted. Its declared
   counts did not agree with its entry count. A narrative page still reported the pre-removal
   module total.

3. **Live pages that described removed behavior as current.** A reference page had an
   admission part, a license ownership claim, and a catalog part that all read as active. A
   companion page still said a snapshot staged through the removed source path.

4. **A `Retired` label on the heading only.** After the header was marked Retired, the body
   paragraphs stayed in present tense and described a staged source receipt, an accepted
   snapshot that mounted read-only, and catalog admission rules as current. The `Staging`
   state bullet still required a staged receipt.

5. **A state diagram contradicting the corrected prose.** The prose bullet was fixed to say
   no separate source receipt exists, but the mermaid transition edge three lines below still
   read "source staging completes with its staged receipt". The diagram is the normative
   artifact for the state transition.

6. **An Active part that listed a removed field.** A receipts part marked Active listed
   "source receipt" among the minimum bound fields, while no active code produced that field.

7. **Sibling ownership tables and interface catalogs.** An interface contract table named the
   removed source admission as a live cross-component contract. A release-artifacts page
   assigned model source admission and a delivery-gate catalog to a component that no longer
   owned them. A path-ownership page still described a removed inventory checker, its markers,
   and its data directory as Active, while the same change deleted all three.

8. **CLI option residue after a handler signature change.** The service handler dropped three
   policy-selector parameters. The CLI command, its intent model, the option forwarder, and
   the recorded service-cli-help snapshot still exposed the three removed policy-selector
   options (identifier, version, digest). The command silently accepted a meaningless policy
   identity instead of failing closed. The help snapshot test pinned the stale options.

9. **Drifted `file:line` citations.** A constraints page cited four line ranges in a module
   that this change shortened. The deletions shifted the ranges by about 150 lines, so each
   citation resolved to unrelated code. The citations were already slightly stale at the base
   revision.

10. **PR-relative wording in a durable page.** One architecture sentence said "This PR keeps
    them by design". The page should attribute the keep decision to its record instead.

## Gates that stayed green

- Strict documentation build: exit 0.
- Link and navigation checks: pass.
- Documentation structure test: 7 passed. It checks the `**Status**:` header pattern only; it
  does not validate body prose, tables, or diagram labels.
- Schema export check: exit 0.
- Ruff lint: all checks passed.

The passing structure test was the main trap: every round made the header and links correct
while stale body prose remained.

## Useful commands

```bash
# Locate remaining present-tense residue in the page
grep -nE "staged receipt|source receipt|staged source|requires the" <page>

# Confirm whether a listed field has an active producer
grep -rn "<removed-field-name>" src/

# Re-resolve drifted coordinates
grep -n "<stable error string or function name>" <cited-file>
```

## Verification evidence

- After removing the CLI options from the command, the intent, the forwarder, and the help
  snapshot, grep over those four files returned no hit for the three option names.
- `ruff check src tests scripts` exited 0.
- The schema export check exited 0.
- Targeted documentation and context tests: 307 passed.
- A related CLI help contract test also failed on the base revision for an unrelated new
  command, with the same message. That failure predated the change and was not a regression.

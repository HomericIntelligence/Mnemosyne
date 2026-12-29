---
name: removed-machinery-live-doc-and-cli-residue
description: "Remove residue of deleted machinery from live documentation and CLI surfaces. Use when: (1) a change deletes modules, scripts, schemas, data paths, or handler parameters and claims complete removal, (2) a section gets a Retired label or status marker while its body still describes the removed mechanism as current, (3) a CLI command or help snapshot still exposes options that the handler no longer reads, or (4) documentation structure gates pass while live prose contradicts the code."
category: documentation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
tags:
  - removal-completeness
  - stale-documentation
  - retired-machinery
  - live-docs
  - state-diagram
  - cli-option-residue
  - help-snapshot
  - prose-vs-structure-gate
---

# Removed Machinery Residue in Live Docs and CLI Surfaces

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Finish a removal so no live page or public command still presents the removed mechanism as current behavior. |
| **Outcome** | Successful after repeated review rounds. A removal with deleted modules and green structure gates still had stale text in prose, a state diagram, an Active field list, an ownership table, sibling pages, and the CLI option layer. |

A removal change is not complete when the code that implements a mechanism is deleted but a live page or public command still states that the mechanism operates. Readers use the live page and the command help, not the diff. A section-level `Retired` label marks a section but does not change the sentences below it. Structure gates (build, links, navigation, status-header tests) check shape, not truth. Treat a green structural run as a precondition, not proof that the removal is complete.

## When to Use

- A change deletes modules, scripts, schemas, data paths, or handler parameters and states that the machinery is removed.
- A section in a live page has a `Retired` label, status word, or header, and you must check that the body agrees.
- A CLI command, intent model, option forwarder, or help snapshot still names an option that the handler no longer reads.
- A review round found residue after an earlier round added a retirement label.
- Documentation builds, link checks, and header-shape tests pass on the change.
- A live page cites `file:line` coordinates in a file that this change shortened.

## Verified Workflow

### Quick Reference

```bash
# 1. Bind the review to one head commit and list every name the change removed.
git grep -nE '<removed-module>|<removed-script>|<removed-schema>|<removed-flag>' \
  <head> -- docs/ ':!docs/adr' ':!docs/process'

# 2. Sweep for the removed names and for present-tense behavior claims.
git grep -nE '(uses|requires|reads|holds|binds|records|examines|accepts) .*(<removed-term>)' \
  <head> -- docs/

# 3. Compare the handler signature with every layer that still names the dropped parameter.
git grep -n '<dropped-parameter>' -- src/ tests/
```

### Suggested Approach

1. **Define the removed-name set before you sweep.** Include module and file names, schema names, action and command names, CLI flags, environment variables, and key nouns from the removed mechanism. A sweep for only the module name misses prose that describes the same behavior with other words, such as a staged receipt, a sealed source record, or a row file.

2. **Sweep live pages by claim, not by path list.** Search live documentation for each removed name and for present-tense verbs that describe the removed mechanism. Exclude immutable records and process ledgers only when the repository policy explicitly keeps them. Record `file:line` hits at the bound head commit.

3. **A retirement label does not retire the body.** When a part or section is marked Retired, read the whole section and fix each of these locations:
   - body paragraphs that stay in present tense and describe the old mechanism as active;
   - state-diagram edges and labels, for example a transition that still says staging completes with a removed receipt;
   - tables, bullet lists, and minimum-field lists inside a part that is still marked Active;
   - ownership lists and interface tables in sibling pages that assign the removed capability to a component;
   - cross-page sentences such as "the models component owns them" when the component no longer owns the mechanism.
   Convert the body to past tense inside an explicit history statement, or state the replacement mechanism plainly. Check that two lines in the same section do not contradict each other.

4. **Check every surface that names a dropped handler parameter.** When a service or handler function drops parameters but the CLI command, request or intent model, option forwarder, or help snapshot keeps them, the command accepts a meaningless value. That is a silent failure, not a cosmetic issue. Remove the parameter from all layers, including the recorded help snapshot test. A grep for the parameter name across source and tests must show no remaining layer that has no consumer.

5. **Re-solve file coordinates after a deletion.** A change that deletes lines in a cited file shifts all later line numbers. Re-derive each citation with `grep -n '<stable-substring>' <file>` at the head commit and compare the range with the described check. Do not trust numbers copied from the base revision.

6. **Confirm that the structural gate cannot see the defect.** Run the documentation build, link check, and structure tests. If they pass while the live prose is stale, state that in the review so the next reviewer does not rely on them. Tests that check only a status header pattern do not check the body, diagrams, or tables.

7. **Use durable wording in architecture pages.** Do not write "this change" or "this PR" in a durable page. Attribute the removal to its record so the page remains true after the change closes.

8. **Repeat the sweep on every new head.** A rebase or a new documentation correction can add pages from the target branch that still describe the removed mechanism. Re-run the removed-name sweep at the new head before you ask for another review.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| Added a `Retired` label only | Marked the section header and left the present-tense body in place | The body still stated the removed mechanism as active; a reviewer read the body | A label changes no sentence; retire the whole section body |
| Fixed the prose bullet only | Changed the bullet that described staging and left the state diagram unchanged | The diagram edge still required the removed receipt and contradicted the bullet | Sweep diagrams, tables, and lists as separate locations |
| Checked only the handler signature | Confirmed the service dropped the parameters and stopped there | The CLI option, intent model, forwarder, and help snapshot still exposed the removed options | Each layer that names the value is a separate place to remove |
| Trusted green structure gates | Relied on a passing docs build and header-shape test | The gates checked links and headers, not prose or diagrams | Treat structural green as a precondition; sweep the claim text directly |
| Kept file coordinates from the base | Reused `file:line` numbers from before the deletion | The same change shortened the file and shifted every later citation | Re-derive each coordinate at the head commit |

## Results & Parameters

### Configuration

```text
Removed-name set: modules, scripts, schemas, actions, flags, variables, key mechanism nouns
Sweep scope: live documentation, then CLI handler/option/intent/help layers
Check for each retired section: prose tense, diagram edges, Active-part lists, sibling ownership tables
Coordinates: re-derive with grep -n at the head commit after deletions
```

### Expected Output

- A hit list with `file:line` for each residue class, bound to the head commit.
- Remaining hits are only inside explicit retirement or history blocks, or are names the repository keeps by recorded decision.
- No CLI layer exposes a parameter that no handler reads.
- Documentation build and structure tests pass, and the review states that those gates do not check the body.

## Verified On

| Project | Context | Details |
| --- | --- | --- |
| An internal documentation repository | Multi-round review of a change that deleted gate machinery | Four review rounds: a `Retired` label left a diagram edge, an Active field list, a sibling ownership page, and the CLI option layer stale. The sweep closed each class. See [notes](../skills/removed-machinery-live-doc-and-cli-residue.notes.md). |

## References

- [doc-claim-drift-liveness-and-provenance-gate](doc-claim-drift-liveness-and-provenance-gate.md) — claim-liveness classification for documentation drift that survives green structure gates.
- [delegated-policy-field-removal](delegated-policy-field-removal.md) — removal of a configuration field together with generated schemas, templates, docs, and tests.
- [config-entry-removal-repo-wide-identifier-sweep](config-entry-removal-repo-wide-identifier-sweep.md) — repository-wide identifier search before the first push after a removal.
- [audit-doc-consistency-fix-verify-coordinates-on-disk](audit-doc-consistency-fix-verify-coordinates-on-disk.md) — re-derive `file:line` coordinates on disk.
- [documentation-state-machine-consistency-review](documentation-state-machine-consistency-review.md) — state-machine prose and diagram consistency.

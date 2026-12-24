---
name: deployment-config-drift-audit
description: "Decide which deployed config-tree files are worth committing upstream after operational edits, and which are stale copies that a sync must repair. Use when a deployment holds a config tree beside the source repository, an operator has edited the deployed copies under incident pressure, and you must separate deployed-originated content from source-ahead content before any commit or sync. Covers the three-way comparison, the blob-history membership test, the line-origin test, and the rename trap for retired type- or shape-suffixed names."
category: tooling
date: 2026-12-22
version: "1.0.0"
user-invocable: false
tags: [config-drift, deployment-tree, audit, commit-triage, git-history, rename-detection, sync-candidate]
---

# Deployment Config Drift Audit

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-22 |
| **Objective** | Classify each deployed config-tree file as a commit candidate, a sync candidate, or a retired identity, and do not propose the wrong direction for any file. |
| **Outcome** | Operational. A full tree was classified into deployed-originated fixes, stale copies, retired identities, and mixed files that need field-level judgement. |

A deployment can hold an editable copy of a source config tree. Operators change the deployed copy under incident pressure, and the source moves independently. A later audit asks one question per file: does the deployed content belong upstream, or does the deployed copy need a refresh from source? The answer is not in the file path, and it is not in a single diff. It is in three comparisons.

The costly error is direction confusion. A file that looks new in the deployment can be a stale copy of an older source version, a survivor of a renamed canonical file, or genuinely new content. A bulk copy in the wrong direction either re-introduces retired identities or overwrites live fixes.

## When to Use

- A deployment holds a config tree that an operator can edit, and the source repository is the authority for the same files.
- You must list which deployed edits to commit upstream, which deployed files to sync from source, and which files to leave as they are.
- A deployed file has no counterpart on the current default branch, and you consider proposing it as new content.
- A retired or renamed model, service, or identity keeps a deployed file that the source has already removed.
- The source and the deployed tree both changed since the last release, and a release-tree version sits between the two.

## Verified Workflow

### Quick Reference

```text
For each deployed file, compare three versions:
  deployed copy, release-tree copy, current default branch.

1. Blob membership. Hash the deployed file. Search the source history of
   the same path for that blob. A match means "stale deployed copy":
   repair by sync, NOT a commit candidate.
2. Line origin. For a file with no blob match, take each line that is in
   the deployed file but absent from the current default branch, and test
   it against the line sets of recent source revisions of that path.
   A line that never appeared upstream is deployed-originated content.
3. Rename check. For a file absent from the current default branch, use
   rename-aware history before you call it "deploy-only".
4. Direction. Source-ahead files are sync candidates. Deployed-originated
   lines are commit candidates. Mixed files need field-level judgement,
   not a wholesale copy.
```

### Suggested Approach

**Separate the three versions first.** The deployed copy, the release-tree copy, and the current default branch answer different questions. A deployed copy that equals the release tree while the default branch moved is stale, not new. A deployed copy that equals neither can be a survivor of an older source version plus local edits. Compare all three before you assign a direction.

**Run the blob membership test before you read the diff.** A deployed file that is byte-identical to any historical source version of the same path carries no new content, whatever its diff against the current branch suggests. Compute the blob hash and compare it with the set of historical blobs for the path. A match ends the review of that file: schedule a sync, not a commit.

**Run the line-origin test on the files that fail the blob test.** Build the line set of the current default-branch version and of a bounded window of recent source revisions for the path. A deployed line that appears in neither set is deployed-originated. Count the deployed-originated lines and the source-ahead lines per file. The two counts classify the file: about zero on one side means the file is stale or new on the other side; a large count on both sides means mixed.

**Check renames before you call a file deploy-only.** A file absent from the current default branch can be the pre-rename survivor of a canonical file, not new content. Use rename-aware history on the path, and find the last revision where the file had content with a non-deleting change filter. If the source renamed the identity and the deployed tree kept the old name, the deployed file is a stale survivor. The correct action is an identity migration in the deployment, not a commit that re-introduces the old name. A type- or shape-qualified filename (precision, engine, parallelism, role) is a strong signal of this case; a visible name should not carry those qualifiers.

**Judge mixed files field by field.** Some lines are deployed-originated and some are source-ahead. Do not copy the whole file in either direction. List the deployed-originated fields (image binding, memory, replica ceiling, launch flags) and the source-ahead fields (new profiles, engine defaults), and decide each one with the owner. The deployed value can be the correct live value while the source is ahead everywhere else.

**Rank the commit candidates by operational weight.** A recipe that runs a production serving identity and exists only in the deployment is the highest-value gap: a lost deployment root would lose the only copy. A recipe for a retired dynamic identity is the lowest-value gap: the tree keeps it by design, and the source may re-introduce an identity that the policy already retired.

**Prefer the typed sync path for the stale direction.** When the source is already correct, do not edit the deployed file by hand. Use the tool that re-seeds the file from the release tree, then re-pin the affected identity so the runtime re-resolves the file. Confirm the resolution in the runtime record on the next reconcile pass; a running runtime can keep the old pin until then.

**Generalize the check for the next release.** The stale direction repeats at every release cut. Record the sync step for pin-only identities in the release checklist, because a policy seed can remove a pool entry while the deployed recipe keeps the old floor or shape.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Attempt 1 | Classified a deployed file by its diff against the current default branch only. | The deployed copy was an old source version with two local edits. The diff showed the whole file as new, and the two real edits hid in the noise. | Run the blob membership test first. A stale copy with a few edits separates into a historical version plus a short deployed-originated line list. |
| Attempt 2 | Classified a file absent from the default branch as "deploy-only" and proposed to commit it. | The file was a pre-rename survivor of a canonical file. The source had renamed the identity, so the commit would have re-introduced a retired name. | Check rename-aware history and the last living revision before you claim deploy-only. Propose an identity migration, not a re-commit. |
| Attempt 3 | Compared only the deployed copy with the current default branch. | The release tree sat between the two and already carried a fix that the deployed copy lacked. The audit called the deployed copy new when it was stale. | Compare all three versions: deployed, release tree, and default branch. |
| Attempt 4 | Used a blob equality test alone to classify mixed files. | No mixed file equals one historical version, so every mixed file looked like new content, and a large source-ahead share hid inside the count. | Add the line-origin test. Blob equality answers "stale"; only the line-level test separates the two directions in a mixed file. |
| Attempt 5 | Proposed a wholesale copy of a mixed recipe in the deployed-to-source direction. | The copy would have reverted source-only recipe improvements and a pending engine change. | List the deployed-originated fields and the source-ahead fields, and decide each field with the owner. |
| Attempt 6 | Edited the live deployed file to clear a stale floor. | The runtime resolved the floor from its pinned recipe, so the live file edit changed nothing until a re-pin. | Use the typed sync and re-pin path. Read the runtime record on the next pass to prove the resolved value changed. |

## Results & Parameters

### Configuration

```yaml
audit:
  versions: [deployed, release_tree, default_branch]
  blob_test:
    command: git hash-object <deployed> ; git rev-list --all -- <path>
    match: "stale deployed copy -> sync candidate"
  line_origin_test:
    history_window: "last 30 source revisions of the path"
    deployed_originated: "in deployed, absent from default branch and history"
  rename_check:
    commands:
      - git log --follow -- <path>
      - git log --diff-filter=AM -1 --format=%H -- <path>
    rule: "absent from default branch is not deploy-only"
  classification:
    stale_copy: "sync from the release tree, re-pin, verify the runtime record"
    deployed_originated: "commit candidate; rank by operational weight"
    mixed: "field-level owner decision"
```

### Expected Output

- One classification per deployed file: stale copy, deployed-originated content, mixed, or retired identity.
- A short list of commit candidates with the deployed-originated fields named, and a longer list of sync candidates.
- A separate list of retired identities for migration, not for re-commit.
- No bulk copy in either direction.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Production model-serving control plane | A deployment config tree with 52 recipe files audited against the release tree and the source default branch after a release cut | Classification into stale copies, deployed-originated fixes, mixed recipes, and retired identities; one retired identity was a pre-rename survivor. See [notes](deployment-config-drift-audit.notes.md). |

## References

- [Stale deployment record retirement](stale-deployment-record-retirement.md): the removal procedure for stale records of a retired identity.
- [Serving replica floor enablement](serving-replica-floor-enablement.md): the floor layer that a deployed recipe cluster block can keep after a policy change.
- [Canonical visible naming](canonical-visible-naming.md): the rename policy that makes a type- or shape-suffixed file a suspect survivor.
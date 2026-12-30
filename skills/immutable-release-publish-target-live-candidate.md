---
name: immutable-release-publish-target-live-candidate
license: BSD-3-Clause
description: "Stop an immutable release publish (a tag or a published release) from landing on a commit that is not the commit that runs live, and handle a publication that later loses that equality. Use when: (1) a release verb takes its tag target from a promotion pull request's merge commit and not from the source candidate you pass, (2) a release path runs from a commit before the promotion merges (a pipe-clean, a rehearsal, a main-branch commit), (3) the only comparison of tag target and live release is a check after the publish, (4) an immutable tag or release already names an earlier promotion commit while the release branch advances to a newer live candidate, or (5) a source commit and a tag target differ because the tag names a bridge commit, and a guard or receipt must decide whether that difference is a defect."
category: ci-cd
date: 2026-11-18
version: "1.2.0"
user-invocable: false
verification: verified-local
tags: [release, immutable-tag, publish-target, promotion, merge-commit, guard, pipe-clean, hot-swap, source-commit, expected-tag-target, bridge-commit, post-publication, point-release]
---

# Immutable Publish Target Must Equal the Live Candidate

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-11-18 |
| **Objective** | Make sure that the step that creates an immutable object (a tag or a published release) names the commit that the lane serves, and recover correctly when a publication is already behind a newer release branch tip. |
| **Outcome** | Operational. A release path was run at a main-branch commit before its promotion merged. The publish verb would have tagged the merge commit of the older promotion pull request, a commit without the fixes and not live. A guard in the step script stopped it, with nothing created. The release was made after a second promotion produced a merge commit that carried the fixes. In a later case, a publication did name an earlier promotion commit when the release branch advanced to newer fixes. The published tag and asset stayed immutable; corrected content requires the next point-release tag. |

A release driver passes a source candidate commit to every step. That does not mean that every verb uses it. A publish verb can ignore the source candidate and read the merge commit of the promotion pull request. A release identifies three commits, and the source commit can differ from the tag target in a correct release:

- the source commit: the candidate tree that the release publishes;
- the expected tag target: the commit the release should publish, normally the promotion merge commit or the release branch tip;
- the tag target: the commit that the tag or release names. It is normally the promotion merge commit, and it can be a two-parent bridge commit whose tree equals the source tree.

The guard compares the tag target with the expected tag target. It does not compare the tag target with the source commit. A tag target that differs from the source commit is not a defect when its tree equals the source tree and it is the expected target. When the tag target and the expected target differ, the tag points at the wrong commit. A tag is immutable, so the error cannot be repaired. A check that runs after the publish only reports it. Do not try to move or reuse a published tag after the release branch advances. Keep the published object as history and use the next point-release tag for corrected content.

## When to Use

- A release verb creates a tag or a published release, and its inputs include both a source candidate revision and a promotion pull request number.
- The verb documentation says that the revision input is unused, or you do not know where the target comes from.
- You run the release path before the promotion merges, for a pipe-clean or a rehearsal, or after a first promotion that you then replaced.
- The only comparison of tag target and live release is a verification step that runs after the publish.
- An immutable tag or published release already names an earlier promotion commit, and the release branch or live lane later moved to a newer commit.
- A live lane is healthy on a newer source commit while the tag and release describe an older commit.
- A source commit and a tag target differ because the tag names a two-parent bridge commit, and a guard or receipt must decide whether that difference is a defect.

## Verified Workflow

### Quick Reference

```text
Before the first step that can create an immutable object:
  target    = the commit that the verb will tag (read the verb: PR merge commit? source? HEAD?)
  expected  = the commit the release should publish (promotion PR merge commit or release branch tip)
  source    = the source commit from the manifest
  require target == expected; otherwise stop, with nothing created
  if target != source:
    require tree(target) == tree(source)   # a bridge commit has the source tree

After an immutable object exists:
  if the published tag target != the live release branch tip:
    keep the published tag and asset immutable
    publish corrected content under the next point-release tag
    record both published versions separately and validate the tag at the branch tip
```

```bash
# Guard before the first step that can create an object (the PR number and expected tag target come from inputs).
PRM=$(gh pr view "$PROMOTION_PR" --json state,mergeCommit --jq 'if .state == "MERGED" then .mergeCommit.oid else "unmerged" end' 2>/dev/null || echo unknown)
[ "$PRM" = "$EXPECTED_TAG_TARGET" ] || { echo "STOP: the tag target would be $PRM, not the expected $EXPECTED_TAG_TARGET" >&2; exit 1; }
```

### Suggested Approach

1. Read how the publish verb chooses its target. A verb that reads the merge commit of a pull request tags that commit and ignores the source revision argument.
2. Record the three commits before the first create call: the source commit from the manifest, the expected tag target (the promotion PR merge commit or the release branch tip), and the tag target that the verb will use. Compare the tag target with the expected target, not with the source commit. A dry-run mode that creates a draft already creates an object, so put the guard before the dry run. If the tag target is a bridge commit and its ID differs from the source commit, prove `tree(tag target) == tree(source)`; do not require equal commit IDs.
3. Put the guard in the step's own script. A shell driver reads its file while it runs, so an edit of the driver during a run can corrupt that run. A step script is read again when the step starts, so an edit before that step takes effect. In a driver that can run every step in one invocation, also resolve the promotion PR merge commit before the first step. If the PR is not merged, stop before the forge step and run only the steps up to the pre-gate. Keep the publish step's own guard.
4. When the expected target is not the promotion merge commit that the verb will tag, the publish step must not run. A main-branch commit and a merge ref cannot satisfy the guard. Run the steps before the publish for the pipe-clean. Make the release only after a promotion has merged with the fixes, and then take that merge commit as the expected target.
5. Keep the check after the publish (tag, target and asset against the live manifest). It is the second line and does not replace the guard.
6. After a stopped run, read the forge to confirm that no release and no tag ref exist.
7. If a publication already exists on an earlier commit, do not delete or reuse its tag when the owning policy makes the release immutable. Publish corrected content under the next point-release tag. Use the tag delete-and-re-cut procedure only where the repository explicitly allows that action (see [release-tag-drift-recut-on-fixed-commit](release-tag-drift-recut-on-fixed-commit.md)). A published release with a consumed version or asset cannot change.
8. Record the two publications separately. Release notes keep the published tag's commit and date, then add the next point-release row. Release validation must require a version tag at the live production branch tip and compare the tag tree with the live source tree. Do not compare the tag commit ID with the manifest source commit ID; a bridge commit has the source tree and a different ID. A healthy lane or a pass for the older tag does not validate the newer candidate (see [release-validation-running-source-mismatch](release-validation-running-source-mismatch.md)).
9. In a rehearsal receipt, record the planned source commit and the tag target as separate fields. Compare the tag target with the expected tag target, not with the planned source. When the running source is not observed, say so; do not present the planned source as the running source. A source/tag difference is not a finding when the tag target is the expected target and its tree equals the source tree.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Check after the publish | Relied on the verification step that compares the tag target with the live manifest. | It runs after the tag exists. A tag cannot be undone, so the check can only report the error. | Guard before the first create call. |
| Pass the candidate to the verb | Passed the source candidate revision and expected the tag to follow it. | The verb documented the revision as unused and read the merge commit of the promotion pull request. | Read the verb code for the source of the target. |
| Reuse the first promotion number | Kept the number of the first promotion pull request after the candidate moved to a later commit. | The merged pull request still names its own merge commit, which lacked the later fixes. | The pull request number and the expected target must name the same promotion. |
| Edit the driver during a run | Added the guard to the long driver script while a run used it. | A shell reads a script as it runs, so the edit can corrupt the run. | Edit the step script that has not started, or wait for the run to end. |
| Retag or move the published object | Tried to make an immutable tag or release name the newer branch tip after the release branch advanced. | A published tag and release asset are immutable; a new target cannot reuse the consumed version. | Keep the old publication as history and publish corrected content under the next point-release tag. |
| Validate with the old tag while the lane runs newer source | Ran release validation after the branch advanced and cited the pass for the published tag. | The validation describes the older tag commit, not the live source. | Require the tag at the live branch tip and compare the tag tree with the live source tree. |
| Compare the tag target with the source commit | A guard or receipt required the tag target to equal the source commit. | A valid bridge commit has a different ID from the source commit and the same tree. The check reported a false defect. | Compare the tag target with the expected target, not the source commit. Compare the trees when the IDs differ. |
| Check the promotion PR only at the publish step | Ran the whole chain and read the promotion PR merge commit at the publish step. | Earlier steps changed state before the run learned that the PR was unmerged. | Resolve the merge commit before the first step; stop before the forge step when the PR is unmerged. |
| Present the planned source as the running source | The receipt listed the planned source and treated it as the running source. | The running source was not observed; a valid bridge target differed from the planned source and was reported as a mismatch. | Record the planned source and the tag target separately, and say when the running source is not observed. |

## Results & Parameters

```yaml
publish_guard:
  placement: before the first step that can create an immutable object, and in the publish step script
  compare: [tag target, expected tag target (promotion merge commit or release branch tip)]
  source_check: tree(tag target) == tree(source commit) when the commit IDs differ
  on_mismatch: exit non-zero; create no draft and no tag
  skip_when: the step only prints its command (a flag check)
  verify_after_stop: forge shows no release and no tag ref
commits:
  source: the manifest or candidate tree commit
  expected_target: the promotion merge commit or release branch tip
  tag_target: the commit that the tag or release names
pre_merge_candidates:
  allowed_steps: every step before the publish
  publish: refused until a promotion merge commit that carries the fixes is the expected target
  driver: resolve the promotion PR merge commit before the first step; stop before the forge step when the PR is unmerged
post_publication_drift:
  published_tag: keep immutable
  corrected_content_tag: next point-release tag
  release_record: one row per published tag and commit
  release_validation: tag commit == release branch tip; tag tree == live source tree
rehearsal_receipt:
  source_commit: planned source from the manifest
  tag_target: resolved tag target
  running_source: state when observed; say when it is not observed
  comparison: tag target vs expected tag target; tree vs source tree; never source commit ID vs tag commit ID
```

### Expected Output

- A stopped publish that names the tag target and the expected target and says that nothing was created.
- After the correct promotion: the published release, its tag, the expected target and the production branch head all name the same commit. The source commit may differ when the tag target is a bridge commit with the same tree.
- After publication drift: the old publication stays recorded, the corrected content has the next point-release tag, and validation names the tag at the branch tip.
- A rehearsal receipt that records the planned source and the tag target separately and does not report their difference as a defect when the tag target is the expected target and its tree equals the source tree.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A scheduler-managed model-serving deployment | Release run before a second promotion merged, 2026-11 | The guard stopped the tag step once with no object created. After the second promotion merged, the publish, the post check and an independent forge read agreed on one commit. |
| A promotion-based release with immutable tags | Immutable publication named an earlier promotion commit; the release branch later advanced to fixes and the live lane changed to the newer commit, 2026-12 | The published tag and asset could not change. The correction required the next point-release tag, separate release-note rows, and a validation gate that compares the tag commit with the live release branch tip and the tag tree with the live source tree. |
| A rehearsal driver with a bridge-commit tag target | The planned source and the tag target differed; the driver compared the promotion PR merge commit with an explicit expected tag target and logged both, 2026-12 | The difference was by design; the bridge tree equaled the source tree. No defect. |

## References

- [release-activation-with-live-old-release-outage](release-activation-with-live-old-release-outage.md): recovery when an activation leaves the lane ahead of the serving generation.
- [deployed-version-runbook-goal-feasibility](deployed-version-runbook-goal-feasibility.md): check that a terminal step can work on the deployed release.
- [release-tag-drift-recut-on-fixed-commit](release-tag-drift-recut-on-fixed-commit.md): delete and re-cut a tag only where the owning policy authorizes that recovery.
- [release-branch-two-parent-bridge-repair](release-branch-two-parent-bridge-repair.md): repair a release branch with a two-parent bridge commit; the bridge has the source tree and a different commit ID.
- [release-validation-running-source-mismatch](release-validation-running-source-mismatch.md): compare the tag or release that validation observed with the source that the lane runs.

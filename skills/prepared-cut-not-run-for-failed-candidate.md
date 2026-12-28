---
name: prepared-cut-not-run-for-failed-candidate
description: "Keep a production deployment on its published release when a prepared promotion names a frozen candidate whose promotion checks failed or have no fresh evidence. Use when a prepared release run exists, an explicit promote or cut directive is at hand, and the named candidate has known-failed checks, no fresh check evidence, or is not the current default branch tip — while the live lane still serves an older published release."
category: ci-cd
date: 2026-12-27
version: "1.0.0"
user-invocable: false
tags: [release, promotion, prepared-cut, frozen-candidate, failed-checks, divergence, published-release, re-plan, per-lane]
---

# Prepared Cut Is Not Run for a Failed Candidate

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-27 |
| **Objective** | Decide whether a prepared production promotion may start, and keep the live lane on its published release when the candidate cannot ship. |
| **Outcome** | Successful — a prepared promotion named a frozen candidate whose promotion checks failed. The live lane kept its published release, the divergence was reported, and the cut was left un-run pending a re-plan from the current default branch. |

A prepared release run is a plan, not an authorization. It holds a version, a candidate commit, a prior release, and an ordered step list. It does not hold evidence that the candidate passes. A frozen candidate — one that is not the current default branch tip — has no fresh evidence of the checks that matter, because the checks that pass on the default branch describe the default branch, not the frozen candidate. Running the prepared cut anyway spends an operator and an environment on a run that cannot pass, and risks a publish from a candidate that never passed.

## When to Use

- A prepared release run exists for a named candidate, or a directive says to cut, promote, or publish a version at a named commit.
- The candidate is frozen: it is a merge commit or an earlier commit, not the current default branch tip.
- The candidate's promotion checks are known-failed, or the last check evidence predates the candidate, or the check evidence names a different source.
- The live lane serves an older published release, and the deployment branch, the directive, or the plan names a newer candidate.
- A directive says to promote the production lane to a published version, and the live lane already serves that published version.

## Verified Workflow

### Quick Reference

```bash
# The commit the published release names.
git rev-parse <published-tag>^{commit}

# The divergence between the live source and the deployment-branch tip.
git log --oneline <live-source>..<deployment-branch-tip>

# Fresh check evidence: the run's head SHA must equal the named candidate.
<ci-or-test-run-view> --json <run-id>
# record head SHA, conclusion, whether test shards ran, and the failing job
```

A check is fresh evidence for a candidate only when its head SHA is the candidate and the job conclusions are green. A green default branch, a green run at an older source, or a passing release check observed on the published release is not that evidence.

### Suggested Approach

1. Bind the live state exactly. Read the published release's tag and commit, the source the live lane serves, and the candidate the plan or directive names. Terms such as "latest", "current", and the deployment branch tip are not live-state values.
2. Bind the candidate's check state. Read the check evidence for the candidate. Record the head SHA of each run and the conclusion of each shard. A candidate with known-failed shards, or no run at its SHA, has no evidence.
3. Decide at the boundary. If the candidate has known-failed checks or no fresh evidence, do not start the cut. Do not resume a prior run, do not substitute a different candidate, and do not start a fresh run at the frozen candidate either.
4. Keep the live lane on its published release. Do not move the published tag, do not re-tag, do not rewrite the deployment branch, and do not touch the published release. The published release is history; corrected content takes the next point-release tag.
5. Report the divergence and the blocker. State the published version, the live source, the named candidate, and the deployment-branch tip. State the check failure that keeps the candidate unshipped. Record the blocker on the promotion artifact — the pull request, the issue, or the plan file — so the owner sees it.
6. Re-plan from the current default branch. Produce a fresh candidate from the current default branch tip. Run the full check set at that candidate. Only after the checks pass at the fresh candidate may the typed cut start. Do not start the cut from a re-based or lightly rebased candidate without fresh evidence at the new commit.
7. Keep per-lane state separate. One lane may hold an older release while another lane advances. Record the state per lane, per release. Do not copy a publication, a check pass, or a run from one lane to the other.
8. If the directive says to promote the production lane to a version that is already published and live, say so and do not cut. A release that is already published and live is not a candidate.

### Continuing when a step is unavailable

- If the check evidence cannot be read, treat the candidate as having no fresh evidence. That is the same verdict as known-failed.
- If the deployment branch cannot be fetched, record the published release and live source as the only bound evidence and state the missing binding.
- If the directive is ambiguous, report the live state and the candidate state and ask the owner to name the action. Do not pick between "run the prepared cut" and "keep published" for the owner.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Run the prepared cut at the frozen candidate | The plan file, the candidate commit, and the deployment branch tip looked ready; the cut was the natural next step. | The candidate is frozen. Its promotion checks failed in the shard set. A run at that commit can only fail at a later step, or publish a release from a candidate that never passed. | A prepared run is a plan, not an authorization. Start the cut only from a fresh candidate with fresh green evidence. |
| Cite the default branch's green checks as proof | "The default branch is green, so the candidate is ready." | The green check describes the default branch. The frozen candidate is an earlier merge commit, absent from the branch, and its own shards failed. | Require fresh check evidence that names the candidate SHA. Branch-level evidence never transfers to a frozen commit. |
| Move the deployment branch to the published commit | Restore the deployment branch to the published release to end the divergence. | The deployment branch is a protected history. The published tag is immutable. Both are owned through the release path, not by hand. | Report the divergence and let the owner decide. Do not rewrite protected state. |
| Cut the cut anyway because the directive asked | "Promote prod as vY" was taken as an unconditional go. | The directive names a version, not a candidate. The live lane already serves the published version, and the named candidate is frozen with failed checks. | A directive names intent. Verify the live state and the candidate's evidence before the cut, and state what the live lane already runs. |

## Results & Parameters

### Configuration

```yaml
boundary_check:
  live_state:
    published_tag_commit: "<git rev-parse <tag>^{commit}>"
    live_source_commit: "<source the lane serves>"
    deployment_branch_tip: "<git rev-parse <branch-tip>>"
  candidate_check_evidence:
    run_head_sha: "<ci/test run head SHA>"
    conclusion: "success | failure | skipped"
    shards_ran: "true | false"
    failing_job: "<name or path>"
  verdict:
    run: "fresh green evidence at the named candidate"
    keep-published: "known-failed checks or no fresh evidence"
  require: "candidate SHA == run head SHA"
on_failed_candidate:
  keep_live: "published release stays live and immutable"
  report: "published vs live vs candidate vs branch tip"
  replan: "fresh candidate from current default branch + fresh checks"
  record_blocker_on: "the promotion artifact (pull request, issue, plan file)"
per_lane_state: "one record per lane per release; never copy evidence across lanes"
```

### Expected Output

- One statement: the live lane stays on the published release; the published tag, the release, and the live source are unchanged.
- One statement: the named candidate is not releasable on the evidence; the check failure is recorded on the promotion artifact.
- One statement: a fresh candidate from the current default branch is required, with fresh green evidence, before any cut.
- One divergence record: published version, live source, candidate, branch tip, per lane.
- No cut started, no run resumed, no tag moved, no branch rewritten.

## References

- [release-validation-running-source-mismatch](release-validation-running-source-mismatch.md) — compare the running source with the source that validation and test evidence describe.
- [immutable-release-publish-target-live-candidate](immutable-release-publish-target-live-candidate.md) — keep the published release immutable when the branch advances past the publish target.
- [release-outcome-verified-before-lane-close](release-outcome-verified-before-lane-close.md) — verify the release object and the tag ancestry before closing a lane.
- [resume-existing-release-run-not-apply](resume-existing-release-run-not-apply.md) — resume a recorded run through its run id; a prepared cut at a failed candidate is neither a resume nor a fresh apply.
- [defect-disposition-implement-vs-release](defect-disposition-implement-vs-release.md) — disposition a symptom-driven fix before any correction is designed.

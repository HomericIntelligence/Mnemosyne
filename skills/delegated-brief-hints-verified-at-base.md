---
name: delegated-brief-hints-verified-at-base
description: "Treat hints in a delegated task brief as unverified claims bound to a revision and a time, and verify them at the pinned base commit and live sources before citing them. Use when: (1) a parent or coordinator session supplies a brief with expected code anchors, symbols, issue states, labels, comment identifiers, failure counts, or knowledge-lesson versions; (2) a prior failed attempt left staging artifacts that the brief permits you to reuse as hints; (3) a named path or symbol is absent at the base commit, a cited comment identifier does not resolve or does not carry the expected role marker, or a hint contradicts the live forge; (4) a corrected or dropped hint must be reported as an explicit anomaly instead of disappearing."
category: tooling
date: 2026-12-29
version: "1.1.0"
user-invocable: false
tags:
  - delegation
  - task-brief
  - hints
  - verify-at-base
  - pinned-base
  - prior-staging
  - override-report
  - live-forge
  - stale-claims
  - honest-state
  - cited-comment-id
  - stale-pointer
  - comment-not-found
  - snapshot-marker
---

# Delegated Brief Hints: Verify at Base and Report Every Override

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Stop unverified hints from a delegating brief or a prior attempt's staging from entering a canonical artifact or report, and show each corrected hint on the record. |
| **Outcome** | Operational. One resumed planning session re-verified every brief hint at the pinned base commit and the live forge, corrected absent code anchors, stale labels, a wrong count, and version drift, confirmed no drift in the prior staging, and listed each override in the final report. A second review session resolved a brief-cited comment identifier that returned not found by selecting the issue's current marker-qualified plan comment from a fresh snapshot. |
| **Verification** | verified-local. The read-only checks ran in the session and returned the recorded results; the published artifact verified through the issue-exchange helper. |

## When to Use

- A delegating prompt or coordinator brief gives hints: expected code anchors, module or symbol names, assumed issue states or labels, expected failure counts or nightly results, knowledge-lesson versions, or a summary of earlier attempts.
- A prior attempt failed and left staging artifacts (snapshots, pre-fetched comments, build logs) that the brief says you may reuse as hints but must re-verify.
- You will cite the hinted fact in a canonical artifact (plan, review, report) or use it to choose scope, a stop rule, or a template.
- A hinted path or symbol is absent at the pinned base commit, or the live issue state or label differs from the hint.
- A brief, tracker row, or sibling plan cites a specific forge comment identifier (a plan, review, or authority record), and the live comment does not resolve or does not carry the claimed role marker.

## Verified Workflow

### Quick Reference

```bash
# Every hint is a claim bound to a revision and a time. Verify each before use.
git fetch origin <default-branch>                         # confirm the base is an ancestor
git merge-base --is-ancestor <base> origin/<default-branch>
git cat-file -e <base>:<hint-path> || echo "path absent at base"
git grep -n <hint-symbol> <base> -- <scope> || echo "symbol absent at base"
gh api repos/<owner>/<repo>/issues/<n> --jq '.state + " " + ([.labels[].name] | join(","))'
gh api repos/<owner>/<repo>/issues/comments/<cited-id> --jq '.id'   # not found = stale pointer
gh run view <run-id> --json headSha,status,conclusion,jobs
grep -m1 '^version:' <knowledge-checkout>/skills/<lesson>.md
python3 <snapshot-producer> --repo <repo> --number <n>     # compare with the stored snapshot
# On a missing comment ID, select the single comment that carries the role's semantic marker from a fresh snapshot.
# Report honored hints in the evidence base; report corrected hints in an anomaly list.
```

### Suggested Approach

1. **Split the brief into checkable claim surfaces.** Name each hint type separately: named path or symbol, issue state or label, cited comment identifier, count or run result, lesson version, prior-attempt artifact, and absorbed-source location. A general instruction such as "re-verify everything yourself" tells you to check all of them; it does not tell you which hold.
2. **Verify code anchors at the pinned base commit, not in the working tree.** The working tree can lag or lead the base. Use `git cat-file -e <base>:<path>` and `git grep <symbol> <base>` before you cite a hinted path or symbol. When a hinted anchor is absent, replace it with the verified code surface that serves the requirement and record the substitution. Never cite an unverified anchor.
3. **Read live forge state and counts yourself.** Read issue state, labels, and titles from live requests. A label or tracker structure can change between the brief's authoring and execution (a tracker can be decomposed and relabeled). Count matrix or job failures from the live payload instead of repeating a summary from the brief or a sibling artifact.
4. **Resolve each cited comment identifier before you use it.** A comment identifier supplied by a brief, tracker row, or sibling plan is a pointer, not the artifact. Read the live comment or compare it with a fresh issue snapshot. When the identifier does not resolve (not found) or the body does not carry the role's semantic marker, do not conclude that the artifact is absent and do not stop the task: take a fresh snapshot of the target issue, select the single comment whose body carries the plan or review marker, bind your evidence and citations to that live comment identifier, and record "cited identifier -> live identifier" in the anomalies list.
5. **Re-verify pre-fetched and prior-attempt staging before reuse.** Re-fetch comment bodies live and compare the fresh snapshot with the stored snapshot byte-for-byte; re-run the baseline command pinned at the base instead of trusting a stored log. Staging is a shortcut for discovery, not evidence. When the fresh and stored artifacts agree, record that no drift exists; cite the fresh result, not the stored copy.
6. **Read lesson versions and corpus facts from the inspected checkout.** Record the checkout revision and the frontmatter version you read. Do not repeat a version string from a sibling plan or a brief; the corpus can move between sessions.
7. **When a named source path is absent, find its content before you treat it as missing.** Use `git log --all -- <path>` and grep the section heading in the current tree to detect a split, rename, or relocation. Check sibling and closeout issue bodies for a competing absorber. Transcribe from the live location and note the path drift.
8. **Report honored and corrected hints separately.** Put each proved fact in the evidence base with the command or locator that proved it (base commit, run identifier, checkout revision). Put each correction or drop in a short anomalies or deviations list as "hint as supplied -> verified fact and evidence". Do not silently inherit a wrong hint, and do not silently drop a hint that did not verify; the reviewer must be able to tell a considered drop from a miss.
9. **Keep the verification inside the deliverable's record.** State the base commit, the fresh check, and the observed output. Do not edit the brief or the sibling artifact; report the divergence on your own record.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | ---------------- | --------------- | -------------- |
| Cite a hinted code anchor directly | Put a hinted module path and verification symbol into the plan evidence | Neither path nor symbol existed at the pinned base commit; the citations were unverifiable | Check each hinted path and symbol at the base with `git cat-file -e` and `git grep` before citing it; substitute verified anchors and record the correction |
| Use a brief's dependency state as fact | Applied a stop rule from the label named in the brief | The live label had changed after a tracker decomposition, and a child issue that a sibling plan called open was closed | Read live states, labels, and child states; do not carry a brief's or sibling's state claim into a stop rule |
| Quote counts and versions from a stored artifact | Reused a failure count from a sibling plan and lesson versions from an earlier session | The live payload recount gave a different number, and the inspected checkout held a lower lesson version | Recount from the live payload and read the inspected checkout frontmatter; bind the evidence to the observed revision |
| Drop an unverified hint without a note | Removed a hint that did not verify and kept the rest of the plan | A reviewer could not tell an intentional omission from an oversight | List each corrected or dropped hint with the verified fact that replaced it |
| Reuse prior-attempt staging unverified | Read the stored snapshot and build log as if current | Stored artifacts age; only a fresh compare proves no drift | Re-fetch and re-run, compare byte-for-byte, and cite the fresh evidence |
| Trust a brief-cited comment identifier | Read a sibling plan from the comment identifier that the brief named | The comment endpoint returned not found; the live sibling plan was a different comment on the same issue, found by the snapshot marker | Resolve each cited comment identifier; on not found, select the current marker-qualified comment from a fresh snapshot, cite its live identifier, and record the replacement |

## Results & Parameters

### Configuration

```text
claim surfaces = path | symbol | issue state/label | comment identifier | count/run result | lesson version | staged artifact | source path
verification   = git show/grep at <base> | live forge read | fresh snapshot compare | baseline re-run | inspected frontmatter
comment id     = live comment endpoint; on not found, select the single marker-qualified comment from a fresh snapshot and cite its live identifier
record form    = honored facts in the evidence base; corrected or dropped hints in an anomalies list (supplied -> verified)
```

### Expected Output

- A canonical artifact that cites only base-verified anchors and live-read state.
- Each brief hint accounted for: proved and cited, or corrected with the verified fact and its evidence.
- A cited comment identifier that does not resolve is replaced by the live marker-qualified comment identifier and recorded as a correction.
- Prior-attempt staging reused only after a fresh comparison shows no drift.

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Multi-session documentation planning wave | Resumed issue-plan authoring session with a delegating brief, prior-attempt staging, approved sibling plans, and a pinned base commit | [notes](delegated-brief-hints-verified-at-base.notes.md) |
| Documentation review exchange | Independent issue-plan review brief cited a sibling plan comment identifier that returned not found; the live plan comment was selected by the snapshot marker | [notes](delegated-brief-hints-verified-at-base.notes.md) |

## References

- [verify-delegated-agent-claims-run-full-suite](verify-delegated-agent-claims-run-full-suite.md) — verify completed-work claims from delegated agents before pushing.
- [planning-verify-issue-premise-before-implementing](planning-verify-issue-premise-before-implementing.md) — verify issue and plan premises against authoritative sources.
- [plan-identity-rebind-before-review](plan-identity-rebind-before-review.md) — rebind a plan review against the live tracker before you grade it.
- [planning-epic-verify-live-child-state](planning-epic-verify-live-child-state.md) — re-verify live child-issue state before planning.
- [audit-remediation-verify-evidence-before-planning](audit-remediation-verify-evidence-before-planning.md) — verify cited evidence against the live tree before planning.
- [planning-absorb-existing-module-into-unmerged-stage](planning-absorb-existing-module-into-unmerged-stage.md) — distinguish source-side anchors from destination-side anchors.

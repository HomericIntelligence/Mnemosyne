---
name: build-receipt-binds-source-revision
description: "Bind a build receipt to the source revision that the build used before you report it. Use when: (1) a build script clones a repository at a revision read from a committed pin file and builds an image or artifact, (2) the artifact probe and digest pass and you must claim which source revision the artifact contains, or (3) you changed the pin file in your working tree before a build that clones the branch head."
category: ci-cd
date: 2026-12-30
version: "1.0.0"
user-invocable: false
tags:
  - build-receipt
  - source-revision
  - provenance
  - clean-clone
  - uncommitted-edit
  - probe-scope
  - artifact-digest
  - pin-file
  - verification
---

# Build Receipt Binds the Source Revision

**Supporting cases:** [notes](./build-receipt-binds-source-revision.notes.md)

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-30 |
| **Objective** | Prevent a build receipt that reports a passing probe and matching digest for the wrong source revision. |
| **Outcome** | Successful. A build that ran on an uncommitted pin edit was identified from the source revision recorded in the build log, the pin was committed, and the rebuilt artifact's logged source revision matched the intended branch head. |

A build that clones the branch head reads committed files only. A working-tree edit of the pin file does not reach the clone. The build then completes, the artifact probe passes, and the artifact digest is correct for the source revision that the build used. None of these items names that revision. The receipt must bind the artifact to the source revision that you claim.

## When to Use

- A build script clones a repository at a revision read from a committed pin or recipe file, then builds an image or artifact.
- The artifact probe and content digest pass, and you must claim which source revision the artifact contains.
- You changed the pin file in your working tree before a build that clones the branch head.
- The build log records the source revision, and you must compare it with the intended pin before you report the receipt.
- The branch head moved after the build, so the intended pin and the live branch ref can differ.

Do not use this rule to replace a content digest or a probe. The rule adds a source binding; both checks stay.

## Verified Workflow

### Quick Reference

```bash
# Before a clean-clone build: the clone reads committed files only.
git status --porcelain --untracked-files=all          # expect empty
git show HEAD:<pin-file> | grep '^<PIN_KEY>='         # the pin that the clone will read

# Before you report the receipt: bind the artifact to the source revision.
grep -E 'source revision|clone at <PIN_KEY>=|<PIN_KEY>=' build.log
git ls-remote origin refs/heads/<branch>              # the live branch head that you claim
sha256sum <artifact>                                  # compare with the build-log digest
```

### Suggested Approach

1. Commit and push the pin change before the build starts. The build clones the branch head, and a clone reads committed files only. An edit to the pin file in the working tree never reaches the clone. Confirm that `git status --porcelain --untracked-files=all` is empty and that the committed pin (`git show HEAD:<pin-file>`) equals the intended revision.
2. Read the source revision that the build recorded. Find the line in the build log that names the cloned revision, or the pin value in the clone, and compare it with the intended pin. If the build script does not record the source revision, add that line so that every receipt can bind source to artifact.
3. Treat the probe and the digest as artifact evidence, not source evidence. A probe that starts the artifact and imports its modules shows that the artifact runs. A digest that equals the build-log digest shows that the artifact is the file that the log describes. Neither shows the source revision that the build used.
4. Discard a receipt whose logged source revision differs from the intended pin. Rebuild from the committed pin. Do not report the digest or the probe of the wrong revision.
5. Compare the intended pin with the live branch ref again when you publish the receipt. A branch head can move after the build. If it moved, update the pin and rebuild so that the receipt names the revision that the branch now holds.
6. Recompute the artifact digest independently and compare it with the build-log digest. Report the job outcome, the probe result, the source revision, and the digest together.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | -------------- |
| Report the receipt after the probe and digest pass | Accepted the passing probe and the matching digest as proof of the intended source revision | Both were correct for the artifact that the build made, and the build had cloned the previous revision because the pin edit was only in the working tree | Read the logged source revision and compare it with the intended pin before you report the receipt |
| Edit the pin file in the working tree before the build | Changed the pin locally and started the clean-clone build | A clean clone of the branch head reads committed files only; the edit never reached the clone | Commit and push the pin before the build, and confirm the committed pin in the clone |
| Trust the probe as a source check | Treated the successful module and entrypoint probe as proof that the artifact came from the new revision | The probe only starts the artifact and imports its modules; it does not report a source revision | Keep the probe as artifact evidence and add the logged source revision as the source binding |

## Results & Parameters

### Configuration

```yaml
receipt_binding:
  pin_file: "committed file that declares the source revision"
  intended_pin: "the revision that the build must use"
  logged_source_revision: "the revision that the build log records"
  live_branch_head: "git ls-remote origin refs/heads/<branch> at publication"
  artifact_digest: "sha256 recomputed from the built artifact"
  checks:
    - "git status --porcelain --untracked-files=all is empty before the build"
    - "committed pin equals the intended revision"
    - "logged source revision equals the committed pin"
    - "logged source revision equals the live branch head at publication"
    - "recomputed digest equals the build-log digest"
```

### Expected Output

- The build log records a source revision that equals the committed pin and the intended revision.
- The receipt names the job result, the probe result, the source revision, and the artifact digest.
- A build on a different source revision is discarded, not reported.
- A pin edit is committed and pushed before the clean-clone build starts.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A deployment-runtime repository | Image build from a clean clone at a branch head; an uncommitted pin edit made the build use the previous revision while the probe and digest passed | See [notes](./build-receipt-binds-source-revision.notes.md). |

## References

- [Acceptance check receipt requires explicit success](acceptance-check-receipt-requires-explicit-success.md) — a receipt must contain a positive success record, not only the absence of a failure.
- [Experimental foundation image build](experimental-foundation-image-build.md) — verify that the resolved commit matches the pinned revision before any build step.

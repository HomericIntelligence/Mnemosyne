---
name: release-notes-user-task-commands
license: BSD-3-Clause
description: "Rewrite user-facing release notes around user and admin tasks with commands verified against the released client. Use when release notes contain implementation bullets or commit prefixes that users cannot act on, when a reviewer asks for the user or admin command, when the release tag target and the live branch differ, or when non-bug-fix pull requests (PRs) need a separate complete list."
category: documentation
date: 2026-12-29
version: "1.0.0"
user-invocable: false
verification: verified-local
tags:
  - release-notes
  - documentation
  - user-facing
  - commands
  - tasks
  - tag-scope
  - outcomes
  - changelog
---

# Release Notes as User Tasks With Verified Commands

<!-- Use [ASD-STE100](../docs/asd-ste100.md) for prose. -->

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-12-29 |
| **Objective** | Write release notes that a user or administrator can scan and act on, with exact commands and a complete maintainer appendix. |
| **Outcome** | Successful. The first draft used implementation-oriented bullets. The published notes changed to task sections with verified user and admin commands, outcome-based major bug fixes, and a separate complete list of non-bug-fix pull requests. |
| **Verification** | verified-local — commands were checked against the released client's help output and the release page was published and read back. No independent user comprehension check ran. |

A user reads release notes to find a task and the command for that task. A list of internal changes does not tell the user what to do. Keep the user-facing sections small and actionable, and move the complete maintenance inventory to an appendix.

## When to Use

Use this skill when one or more of these conditions applies:

- A release page or changelog must be clear to users or administrators, not only to maintainers.
- The draft groups bullets by commit prefix, PR type, or internal mechanism, and no command tells the reader what to run.
- A reviewer says the notes do not make sense to users or asks for the user or admin command.
- The release tag target differs from the live branch tip, so the tagged change set and the deployed tree can differ.
- A complete list of non-bug-fix PRs must stay available for maintainers without filling the task sections.
- Commands, options, or defaults changed in the release, and the published examples must match the released client.

## Verified Workflow

### Quick Reference

```text
1. Bind scope to the release tag, not the live branch tip.
2. Build the merged-PR inventory for the tag range; split fixes from non-fixes.
3. Write feature sections as user or admin tasks with verified command blocks.
4. State major bug fixes as user-visible outcomes.
5. Put the complete non-bug-fix PR list in a grouped appendix.
6. Publish, read back, and report any tag-to-live-branch difference.
```

```bash
# Scope: the tag commit and the change range it contains.
git rev-parse <release-tag>^{commit}
git log --oneline <previous-tag>..<release-tag>
```

### Suggested Approach

1. **Bind the scope to the release tag.** Resolve the commit that `<release-tag>` points to. Use `git log --oneline <previous-tag>..<release-tag>` and the merged PRs whose commits are in that range as the source set. Do not use the live deployment branch tip as the release scope. If the live branch has later commits, state the difference in a short caveat or report it to the owner. Do not move a published tag to make the notes match the live branch; use [immutable-release-publish-target-live-candidate](immutable-release-publish-target-live-candidate.md) for the tag decision.

2. **Build the inventory before you write.** For each merged PR in the tag range, record the number, title, and merge time. Classify each PR as a bug fix or a non-bug-fix change. Omit promotion PRs from the non-bug-fix appendix. Keep one entry for each remaining non-bug-fix PR so the appendix is complete. A date-window forge query can return PRs outside the tag range; intersect it with the commit range. Do not infer a feature or fix that the range does not contain.

3. **Group features by task, not by PR type.** Use a heading that names what the reader wants to do. Examples are: donate capacity, run and inspect a model, pull an artifact, manage access and keys, operate the gateway, and run a release. Keep the number of sections small. Put one short description and a command block under each section. A change without a user or admin action belongs in the appendix or in one short "also changed" line, not in a task section.

4. **Verify each command against the released client.** Run the command or its `--help` from the installation of the released version. Do not copy command text from the source tree, a newer release, or memory. Use only options that the released client lists. Show the released form when a command changed. Mark required values with placeholders such as `<model>`, `<release-tag>`, or `<release-dir>`. If you cannot verify a command, omit it or label it unverified; do not invent flags.

5. **State major bug fixes as outcomes.** Write one line for each user-visible result: what now happens, or what stops happening. Keep the PR link when the page uses links. Do not use internal mechanism, function name, or test count language in the fix list. If a change has no visible effect for users, omit it from the major-fix section. The feature and fix sections summarize; they are not a complete PR ledger.

6. **Keep the complete non-bug-fix PR appendix.** Put the appendix after the user-facing sections. Group it by type, for example features, tests, documentation, and refactors or chores. Give one link and the title for each PR. This gives maintainers the complete list without putting maintenance work into the task narrative.

7. **Use placeholders for credentials and private values.** Do not put real API keys, allocation keys, tokens, hostnames, or private paths in public notes. Show a placeholder and state where the user gets the value. For a one-time key or secret, state that the user must capture it when the service shows it.

8. **Publish and read back.** Update the release page from a file. Read the page back and check the section order, command blocks, links, and tag target. Record the tag commit, the range, and any difference between the tag and the live branch in the handoff. The notes describe what the tag contains; a later deployed change is outside this release.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Publish implementation bullets as features | The first draft grouped work by subsystem and described internal mechanisms without commands | The owner said the bullets did not make sense to users and required the user or admin command for each feature | A user-facing feature needs a task, the exact command, and a visible outcome |
| Use internal labels for major bug fixes | The fix list used implementation terms such as row projection or drain gates | Readers could not tell what changed for them | State the user-visible result first; keep internal detail out of the fix line |
| Treat the deployed branch as the release set | The live branch had a later promotion commit than the release tag | Publishing from the branch would announce a change that the tag did not contain | Derive the release scope from the tag commit and report the difference separately |

## Results & Parameters

### Configuration

```yaml
scope:
  source: previous_tag..release_tag
  check: tag_commit_matches_release_set
  tag_vs_live_branch: report separately; do not move a published tag
sections:
  order: [features_by_task, major_bug_fixes, non_bug_fix_pull_requests]
  feature_heading: user or admin goal
  feature_body: exact command block verified on the released client
  bug_fix_line: user-visible outcome plus PR link when used
  pr_appendix: grouped by type, one entry per non-bug-fix PR, promotion PRs omitted
examples:
  values: placeholders such as <model>, <release-tag>, <release-dir>, and <key>
  forbidden: live credentials, private paths, internal hosts
```

### Expected Output

- A release page that a user can scan by task.
- Each task section has a command that the released client accepts.
- Major bug fixes read as user-visible outcomes.
- The non-bug-fix PR appendix is complete and grouped by type.
- Any tag-to-live-branch difference appears in the handoff or a short caveat.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| A multi-command CLI release | Release notes rewrite after owner review | The first draft used implementation bullets; the rewrite used task sections with verified user and admin commands, outcome-based major fixes, and a separate non-fix PR appendix. See [notes](release-notes-user-task-commands.notes.md). |

## References

- [communication-deliverable-before-decision-questions](communication-deliverable-before-decision-questions.md) — deliver the release notes artifact before open decisions.
- [weekly-report-hand-correction](weekly-report-hand-correction.md) — rewrite a generated report into a user-facing artifact.
- [immutable-release-publish-target-live-candidate](immutable-release-publish-target-live-candidate.md) — keep a tag target aligned with the live candidate and recover when it drifts.
- [generate-changelog](generate-changelog.md) — parse commit history for a changelog.
- [gate-pass-with-warning-is-not-confirmation](gate-pass-with-warning-is-not-confirmation.md) — do not claim an unconfirmed feature in release notes.

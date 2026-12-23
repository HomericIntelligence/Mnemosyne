---
name: off-release-component-deploy-revision
license: BSD-3-Clause
description: "Select the commit for a deploy of one component between releases, and prove that users get the change. Use when: (1) a merged dashboard, UI, or read-side fix must reach production before the next release, (2) the head of the default branch can need schema migrations that the production database does not have, (3) a component deploy reports success and you must confirm the new content and live data."
category: ci-cd
date: 2026-12-23
version: "1.0.1"
user-invocable: false
verification: verified-live
tags:
  - deploy
  - off-release
  - schema-migration
  - post-deploy-verification
  - dashboard
  - rollback
---
# Skill: off-release component deploy revision

## Overview

| Field | Value |
| --- | --- |
| **Date** | 2026-12-23 |
| **Objective** | Put one merged change into production between releases without a schema change, and prove the result |
| **Outcome** | Successful. An earlier commit than the branch head was deployed, the service served the new content, and each data source wrote new records after the restart |

## When to Use

- One component (for example a dashboard and its ingest service) can be deployed
  apart from the release.
- Unrelated merges after your change can add migrations, dependencies, or code.
- A deploy tool reports "current" and healthy, and you must say what users now get.

## Verified Workflow

A production deploy needs the authority that the project requires. An approval for
one deploy is not a standing approval.

1. Read, without writes, the running revision and the applied migrations.
2. Select the candidate: the merge commit of the newest change that you need. Do
   not select the branch head by default.
3. Confirm that the candidate contains the running revision. A later commit can
   still revert or delete its behavior, so read the diff in step 4. If the check fails
   because releases are cut on another branch, list what is absent with
   `git log --oneline --no-merges <candidate>..<running>`. If a listed commit changes
   the component or its shared code, and the candidate has no equivalent change, stop
   and tell the owner. If not, tell the owner which commits are absent. Confirm that
   each migration in the candidate is in the applied list from step 1. If one is not,
   select an earlier commit, or stop: a migration is a different operation with its
   own authority.
4. List what else moves (component code, shared code, lockfile) and tell the owner.
5. Run the plan mode of the deploy tool. Record the rollback command.
6. Record a baseline: service states, the start time of each service, free disk, and
   the newest record time of each data source.
7. After the deploy, verify what a user gets:
   - Ask the service API for the changed content. A file on disk does not show
     that the service loaded it.
   - Confirm that each service that must restart is `active` and has a start time
     later than the deploy start. If not, it did not restart correctly, and the
     checks below prove nothing.
   - For each data source, require a record **newer than the new process start**.
     A record that is only newer than the baseline can predate the restart. Use the
     write time that the database sets, not a time that the source supplies.
   - If a check fails, report it. Use the recorded rollback command only with the
     authority that a deploy needs.
   - Read errors from the new process start time. Errors just before it can come
     from the old process as it stops.
   - Say what you did not check, for example that no person looked at the page.
8. Record that production is ahead of the last release. A later deploy of a
   revision without your change removes it.

### Quick Reference

```bash
git merge-base --is-ancestor <running> <candidate>                  # exit 0; if not, see step 3
# Run at the repository root. Each file must be applied. An empty list is a wrong path.
git ls-tree -r --name-only <candidate> -- <migrations-dir>
git diff --stat <running> <candidate> -- <component-paths> <shared-paths> <lockfile>
git diff <running> <candidate> -- <component-paths> <shared-paths>    # read it
# New process start. If the value is n/a, use ActiveEnterTimestamp.
systemctl --timestamp=utc show <service> -p ExecMainStartTimestamp --value
```

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --- | --- | --- | --- |
| 1 | Read the newest record time of each source some seconds after the restart | One source showed a record newer than the pre-deploy baseline but older than the restart, so it did not show that the source sent data again | Compare with the process start time, then read again |
| 2 | Counted error lines in a time window that included the restart | All the lines came from the shutdown of the old process | Separate errors by the new process start time |

## Results & Parameters

| Parameter | Value |
| --- | --- |
| Candidate | Newest needed merge commit that contains the running revision and adds no unapplied migration |
| Data pass condition | The process start is later than the deploy start, and the newest record of each source is later than the process start |
| Served-content pass condition | The service API returns the changed content |
| Verification basis | `verified-live`: one production component deploy |

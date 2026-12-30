---
name: github-milestone-gh-cli-release-sweep
license: BSD-3-Clause
description: "Manage GitHub milestones and release-board sweeps with the gh CLI. The gh CLI has no milestone subcommand, so creation and due-date repair go through the REST API; the API normalizes a milestone due_on to midnight UTC on write, so verify due dates by calendar-date component, not by exact timestamp. Use when creating milestones from a script, assigning a large mixed issue and pull-request backlog to milestones, verifying that a release board has zero unassigned items, or listing all issues in a milestone: pass --state all and a high --limit because the defaults are open issues and 30 rows. Use the REST PATCH path when the target milestone is CLOSED: the gh CLI resolves names through an OPEN-only query and reports a closed milestone as not found. Use the REST PATCH path also when `gh issue edit --milestone` fails with a GraphQL 'API rate limit already exceeded' error while `gh api rate_limit` shows remaining quota: the error is false, and retrying the CLI command never succeeds."
category: tooling
date: 2026-10-24
version: "1.4.0"
user-invocable: false
verification: verified-local
tags: [github-cli, gh-api, milestone, release-train, release-board, due-on-timezone, due-on-normalization, batch-assignment, issue-sweep, pr-sweep, tracker-epic, milestone-membership, closed-issues]
---

# GitHub Milestones with the gh CLI and Release-Board Sweeps

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-10-24 |
| **Objective** | Create a full release train of GitHub milestones from automation, sweep every open issue and pull request into the correct milestone, and verify a zero-unassigned end state. |
| **Outcome** | Successful. Thirteen milestones created and date-corrected, approximately 700 open issues and all open pull requests assigned with zero failures, verified by zero-count unassigned queries. |

Three CLI and API facts drive every decision in this skill:

1. The `gh` CLI has **no** `milestone` subcommand. Milestones are managed only
   through the REST API path `repos/{owner}/{repo}/milestones`.
2. The REST API normalizes a milestone `due_on` to midnight UTC on write
   (observed 2026-12): a sent `...T12:00:00Z` value is stored and returned as
   `...T00:00:00Z`. Verify due dates by calendar-date component, never by
   exact-timestamp equality against the sent value.
3. `gh issue list` defaults to `--state open` and to 30 rows. A complete
   milestone membership list must pass `--state all` and an explicit high
   `--limit`.

## When to Use

Use this skill when one or more of these conditions apply:

- A script or agent must create or update GitHub milestones, and
  `gh milestone create ...` returns an "unknown command" usage error.
- A milestone `due_on` write must be verified: the API normalizes the stored
  value to midnight UTC, so an exact-timestamp comparison against the sent
  value fails on a correct write.
- `gh issue edit {n} --milestone "{title}"` fails with
  `GraphQL: API rate limit already exceeded for user ...` while
  `gh api rate_limit` shows remaining core and GraphQL quota, and the target
  milestone is OPEN. The error is false; waiting does not clear it.
- You must assign a large backlog of issues **and** pull requests to
  milestones, and you must prove completeness (zero unassigned).
- You run a release train: one tracker epic per milestone, plus periodic
  re-sweeps as new issues and pull requests arrive between sweeps.
- You must report or export all issues in a milestone, including closed
  members, as a compact list such as comma-separated numbers.

For audit-remediation epic coordination (wave sequencing, verify-and-close of
already-fixed findings), see
[audit-epic-sequencing-milestone-attachment](audit-epic-sequencing-milestone-attachment.md).
That skill shares the milestone API primitives but does not cover the
due-date trap, pull-request assignment, or sweep verification described here.

## Verified Workflow

### Quick Reference

```bash
# 1. Create a milestone. There is NO `gh milestone` subcommand; use the API.
#    Pass the intended calendar date. The API normalizes due_on to midnight
#    UTC on write (observed 2026-12); the stored value is date-only.
gh api repos/{owner}/{repo}/milestones \
  -f title="v1.2.3" \
  -f due_on="2026-11-15T00:00:00Z" \
  -f description="Release plan: issue #epic."

# 2. List milestones with numbers, dates, and live progress counts.
gh api repos/{owner}/{repo}/milestones --paginate \
  --jq '.[] | "\(.number)\t\(.title)\tdue \(.due_on[0:10])\topen=\(.open_issues)\tclosed=\(.closed_issues)"'

# 3. Repair a due date in place (PATCH accepts the same fields). Verify with
#    the date component, not exact-timestamp equality: the stored value is
#    normalized to T00:00:00Z.
gh api -X PATCH repos/{owner}/{repo}/milestones/{number} \
  -f due_on="2026-11-15T00:00:00Z"
gh api repos/{owner}/{repo}/milestones/{number} --jq '.due_on[0:10]'

# 4. Assign matters: milestones apply to issues AND pull requests.
#    These two commands resolve the milestone NAME through a GraphQL query that
#    filters states:[OPEN]. They cannot reach a CLOSED milestone; they report
#    "'<title>' not found". They can also fail with a false "API rate limit
#    already exceeded" error even when quota remains; retrying never succeeds.
#    Use them only for an OPEN milestone, and switch to 4b on either failure.
gh issue edit {n} --milestone "{title}"
gh pr edit {n} --milestone "{title}"

# 4b. Assign by number. This works for either milestone state and is the only
#     reliable path for a CLOSED milestone or after a false rate-limit error.
gh api -X PATCH repos/{owner}/{repo}/issues/{n} -f milestone={number} --jq '.milestone.title'

# 5. Batch sweep with an explicit failure log (tolerate individual errors,
#    never trust the loop's final exit code).
: > sweep-fail.log
assign() {
  local ms="$1"; shift
  for e in "$@"; do
    local kind="${e%%:*}" n="${e##*:}"
    if [ "$kind" = pr ]; then
      gh pr edit "$n" --milestone "$ms" >/dev/null 2>&1
    else
      gh issue edit "$n" --milestone "$ms" >/dev/null 2>&1
    fi || echo "$kind#$n -> $ms" >> sweep-fail.log
  done
}
assign "v1.2.3" issue:101 issue:102 pr:103 pr:104

# 6. Verify the end state. Both counts must be exactly zero.
gh issue list --state open --limit 1000 --json milestone \
  --jq '[.[] | select(.milestone == null)] | length'
gh pr list --state open --limit 500 --json milestone \
  --jq '[.[] | select(.milestone == null)] | length'

# 7. List a milestone's full issue membership, including closed issues.
#    The default --state is open, so --state all is required. The default
#    --limit is 30; compare the row count with the limit and paginate when
#    they match. --jq can format the numbers as one comma-separated line.
gh issue list --milestone "{title}" --state all --limit 1000 \
  --json number --jq '[.[].number] | join(",")'
```

### Suggested Approach

1. **Snapshot the inventory to disk before mutating anything.** Export every
   open issue with `--json number,title,labels,milestone` and every open pull
   request to local JSON files. Classify offline; apply mutations from the
   snapshot. This keeps a multi-hundred-item sweep resumable across agent
   restarts and gives you diff-able before/after evidence. Pass an explicit
   high `--limit`; the default page size silently truncates large backlogs.
2. **Classify by decision rule, then assign.** Order of evidence: linked
   parent issue or epic (a pull request inherits the milestone of the issue it
   closes), then labels, then title theme. Record the rule for each ambiguous
   item next to its assignment so a later re-sweep can be audited.
3. **One tracker epic per milestone.** Create a tracker issue that carries the
   full membership list, deferral notes, and the due date; label it and give
   it the milestone itself. When the board is re-partitioned (a milestone
   split, a rebalance), append a transfer note to the tracker body of every
   affected milestone instead of rewriting history.
4. **Verify due dates by date component, not by timestamp.** The API
   normalizes a stored `due_on` to midnight UTC (observed 2026-12: a sent
   `T12:00:00Z` value was stored and returned as `T00:00:00Z`, three
   consistent observations). Read back `due_on[0:10]` and compare the
   calendar date; an exact-timestamp equality check fails on a correct write.
   An earlier 2026-10 session observed due dates rendering one day early for
   accounts behind UTC and repaired them with a noon-UTC value; under current
   normalization that repair cannot hold a time component, and web-UI
   rendering was not re-verified. If a due date displays early, confirm the
   stored date first and treat any remaining display shift as platform
   rendering behavior; do not chase it with repeated time-component encoding.
5. **Do not chain `gh milestone ... || gh api ...` as a fallback.** The usage
   error and the fallback's success output interleave, so the log cannot show
   which path ran. Select the REST path directly; it is the only supported
   path for milestone mutation.
6. **Decide open or closed from the intent, then select the command.** A sweep
   of *future* work assigns to an OPEN milestone and `gh issue edit` is
   correct. A sweep that records *already shipped* work assigns to a CLOSED
   milestone and must use the REST PATCH by number. A retroactive sweep that
   first closes the milestones it just created will fail on the second pass,
   because the command silently degrades to "not found" for every item. The
   failure looks item-specific; it is not. Test one item against a known
   closed milestone before you trust the loop.
7. **Re-sweeps are normal operation.** New issues and pull requests arrive
   between sweeps with no milestone. Run the two unassigned queries first,
   classify only the unassigned set, assign, and re-verify. A sweep is done
   only when both queries return zero and the failure log is empty.
8. **List membership with an explicit state and limit.** `gh issue list
   --milestone` defaults to open issues and to 30 rows. For a complete
   membership list, pass `--state all` and a high `--limit`. If the row count
   equals the limit, paginate instead of claiming completeness; see
   [github-issue-census-live-state](github-issue-census-live-state.md). For a
   compact report, use `--json number --jq '[.[].number] | join(",")'`. This
   list contains issues only; list pull-request members separately through
   `gh pr list --json milestone`.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| --------- | ---------------- | --------------- | ---------------- |
| Milestone creation via CLI | `gh milestone create --title ... --due-date ...` | The `gh` CLI has no milestone subcommand; it prints a usage error and creates nothing. | Milestone create, update, and list exist only under `gh api repos/{owner}/{repo}/milestones`. |
| Midnight-UTC due dates | `due_on="2026-10-30T00:00:00Z"` on all new milestones | Every milestone rendered one day early in the web UI (viewing account behind UTC). | Historical (2026-10). Superseded 2026-12: the API now normalizes `due_on` to midnight UTC on write; verify by date component instead of encoding the time. |
| Exact-timestamp readback | Verified a due-date PATCH by comparing `due_on` with the sent `T12:00:00Z` value | The API normalized the stored value to `T00:00:00Z`; the equality check failed on a correct write. | Compare the calendar-date component (`due_on[0:10]`), not the exact timestamp. |
| Fallback-chained creation | `gh milestone create ... || gh api ...` | The usage error and fallback output interleaved, making the creation log ambiguous. | Call the supported command directly; a `||` chain hides which branch executed. |
| Issue-only sweep | Assigned all open issues and verified zero unassigned issues | The release board still showed unassigned pull requests; milestone state spans both kinds. | Sweep and verify `gh pr list` separately from `gh issue list`; both counts must be zero. |
| Retroactive sweep by name | Closed the new milestones, then ran `gh issue edit {n} --milestone "<closed title>"` over the backlog | Every item after the first few reported `'<title>' not found`, which reads as a per-item defect. `gh issue edit` and `gh pr edit` resolve names through `milestones(states:[OPEN])` only. Items already placed before the milestones were closed stayed correct, so the failure boundary looked arbitrary. | Assign to a closed milestone with `gh api -X PATCH repos/{owner}/{repo}/issues/{n} -f milestone={number}`. Probe one item against a known closed milestone before running the full loop. |
| False rate-limit failure | `gh issue edit {n} --milestone "{title}"` on an OPEN milestone returned `GraphQL: API rate limit already exceeded for user ...` although `gh api rate_limit` showed remaining core and GraphQL quota | The error is false: quota remains and no wait clears it. Retry, backoff, and a quota-reset wait all run against a limit that was never reached | Switch to `gh api -X PATCH repos/{owner}/{repo}/issues/{n} -f milestone={number}`. Treat a CLI rate-limit error that contradicts `gh api rate_limit` as a CLI defect, not a quota state |
| Default membership list | Listed a milestone with `gh issue list --milestone "{title}"` and no explicit state or limit | `--state` defaults to `open`, so closed members disappear without error; `--limit` defaults to 30, so larger milestones truncate | Pass `--state all` and a high `--limit` for membership reports, then compare the row count with the limit |

## Results & Parameters

### Configuration

| Parameter | Value | Notes |
| --------- | ------- | ------- |
| `due_on` | `YYYY-MM-DDT00:00:00Z` | Date-only intent. The API normalizes any sent time component to midnight UTC (observed 2026-12); verify the date component on readback. |
| `gh issue list --limit` | 1000 | Default page size truncates large backlogs silently. |
| `gh pr list --limit` | 500 | Same reason as above. |
| `gh issue list --state` | `all` for full milestone membership | The default `open` omits closed members without error. |
| `gh issue list --jq` | `'[.[].number] \| join(",")'` | Formats the issue numbers as one comma-separated line. |
| Closed-milestone assignment | `PATCH repos/{owner}/{repo}/issues/{n}` with `milestone={number}` | The only reachable path for a closed milestone, and the only reliable path after a false CLI rate-limit error; the CLI name lookup filters to OPEN milestones. |
| Failure log | one `kind#number -> milestone` line per failed edit | Inspect before any verification claim. |

### Expected Output

- `gh api repos/{owner}/{repo}/milestones` lists each milestone with the
  intended `due_on` calendar date (stored normalized to `T00:00:00Z`) and
  live `open_issues`/`closed_issues` counts.
- Both unassigned queries return `0`.
- The failure log is empty.
- A full membership query returns both open and closed issue numbers, and its
  row count is below the explicit limit or the query paginates.

## Verified On

| Project | Context | Details |
| --------- | --------- | --------- |
| Private multi-service monorepo | 2026-10 release-train setup: 13 milestones, approximately 700 open issues, all open pull requests | Full mechanics and the midnight-UTC observation are in [github-milestone-gh-cli-release-sweep.notes.md](../skills/github-milestone-gh-cli-release-sweep.notes.md). |
| Release-history reconstruction | 2026-11 retroactive sweep: closed shipped-release milestones, then placed ~3,700 closed issues and pull requests by closing commit | Closed-milestone resolution failure and the REST recovery are in [github-milestone-gh-cli-release-sweep.notes.md](../skills/github-milestone-gh-cli-release-sweep.notes.md). |
| Large inference-platform repository | 2026-11 open-milestone re-homing of epics between release milestones: four single-issue moves and two new milestones | False GraphQL rate-limit failure on `gh issue edit --milestone` with remaining quota, and the REST PATCH recovery, are in [github-milestone-gh-cli-release-sweep.notes.md](../skills/github-milestone-gh-cli-release-sweep.notes.md). |
| Private multi-service monorepo | 2026-12 release-train re-date: seven open milestones re-dated by REST PATCH | `due_on` time-component normalization (noon sent; midnight stored and returned, three consistent observations); exact-timestamp readback failed on a correct write; date-component readback passed. Details in [github-milestone-gh-cli-release-sweep.notes.md](../skills/github-milestone-gh-cli-release-sweep.notes.md). |
| Large inference-platform repository | 2026-11 milestone membership report: all issues in one milestone returned as a comma-separated number list | 181 member issues returned with `--state all --limit 1000`; the membership included closed issues, and the default `--state open` would have omitted them. Details in [github-milestone-gh-cli-release-sweep.notes.md](../skills/github-milestone-gh-cli-release-sweep.notes.md). |

## References

- [GitHub REST API: milestones](https://docs.github.com/en/rest/issues/milestones)
- [gh CLI manual: issue edit / pr edit](https://cli.github.com/manual/)
- [Related skill: audit-epic-sequencing-milestone-attachment](audit-epic-sequencing-milestone-attachment.md)
- [Related skill: github-issue-census-live-state](github-issue-census-live-state.md) — complete membership from live reads and the capped-list rule.
- [Related skill: github-accidental-bulk-milestone-undo](github-accidental-bulk-milestone-undo.md) — issue and pull-request membership split for milestone moves.

# Notes: GitHub Milestones with the gh CLI and Release-Board Sweeps

Supporting evidence for `github-milestone-gh-cli-release-sweep`. All
organization, repository, project, and issue identifiers are withheld per the
Mnemosyne privacy rules; the mechanics below are the reusable residue.

## Source session (2026-10-23 to 2026-10-24)

A release-train setup for a private multi-service monorepo:

1. Operator direction set a release calendar spanning one bugfix stream and a
   major release with two release candidates.
2. Initial pass created milestones for the first two releases with
   `due_on="...T00:00:00Z"`. Follow-up queries through
   `gh api repos/{owner}/{repo}/milestones` returned each `due_on` rendered one
   day earlier than the intended calendar date; the viewing account timezone
   is behind UTC.
3. Repair pass ran
   `gh api -X PATCH repos/{owner}/{repo}/milestones/{number} -F due_on="YYYY-MM-DDT12:00:00Z"`
   for each milestone. Subsequent reads returned the intended calendar dates.
   No recreation was required.
4. A later operator correction expanded the calendar to 13 milestones and
   split one overloaded bugfix milestone into three daily cuts, then
   rebalanced two later milestones. Total open issues at sweep time:
   approximately 700 (273 already assigned, remainder bucketed by labels and
   title theme from a disk snapshot of
   `gh issue list --state open --limit 1000 --json number,title,labels,milestone`).
5. Batch assignment used `gh issue edit {n} --milestone "{title}"` per issue,
   with a failure log. First pass: zero failures; verification counts per
   milestone matched the assignment lists.
6. Next-day re-sweep found 7 newly arrived unassigned issues and 11
   unassigned pull requests. Pull requests were assigned with
   `gh pr edit {n} --milestone "{title}"`; classification leaned on linked
   parent issues (a PR inherits the milestone of the issue it closes). One
   mis-assignment was found only by re-reading the parent issue of each PR:
   the PR had been placed in a code-release milestone while its parent issue
   lived in a documentation milestone. Corrected with a second `gh pr edit`.
7. Final verification: both zero-unassigned queries returned `0`, failure log
   empty. Board rendered per-milestone open/closed counts from the milestone
   API (`open_issues`/`closed_issues`), which matches the web UI progress
   bars.

## Observations worth keeping

- The CLI-gap discovery cost real time: `gh milestone create` prints a usage
  error, and a `cmd1 || cmd2` fallback chain made the session log ambiguous
  about which command had executed. Picking the REST path directly avoids the
  ambiguity.
- The `T12:00:00Z` rule has one edge: accounts ahead of UTC by more than 12
  hours do not exist on standard maps (max offset is UTC+14, Line Islands).
  At UTC+13/UTC+14 a noon-UTC timestamp renders as the intended date plus one
  early-morning hour of the *next* day only between 12:00 and 14:00 UTC+13/14
  — practically irrelevant for due-date semantics, and strictly better than
  midnight UTC, which is wrong for every account behind UTC.
- `audit-epic-sequencing-milestone-attachment` predates this lesson and uses
  `due_on="...T00:00:00Z"` in its examples. Under this rule those examples
  render one day early for accounts behind UTC; that skill was left unchanged
  here (single-create disposition), but the discrepancy is recorded for a
  future amendment.
- Tracker-epic bodies were edited by fetching to disk
  (`gh issue view {n} --json body -q .body > body.md`), appending, and
  re-uploading (`gh issue edit {n} --body-file body.md`). Append-only in a
  disk file keeps the operation restart-safe and reviewable before upload.
- Enumeration without an explicit `--limit` truncated the first inventory
  silently; the discrepancy surfaced only because the per-milestone counts
  did not add up. Always reconcile counts before claiming completeness.
- `--limit 5000` is not a way to bypass paging. A
  `gh issue list --state closed --limit 5000 --json number,milestone` snapshot
  returned fewer rows than the REST listing of the same repository state,
  which hid items from an idempotency skip check. When the snapshot decides
  whether to skip an item, read it from
  `gh api 'repos/{owner}/{repo}/issues?state=closed&per_page=100' --paginate`.

## Closed-milestone name resolution (2026-11)

A retroactive sweep rebuilt release history: milestones for already shipped
releases were created, set to `state=closed`, then populated from
approximately 2,200 closed issues and pull requests.

1. The first pass used `gh issue edit {n} --milestone "{title}"`. Items
   placed before the milestones were closed succeeded. Items processed
   afterwards reported `failed to update ...: '<title>' not found`.
2. `GH_DEBUG=api` showed the cause: the command issues
   `RepositoryMilestoneList` with variables `{"states":["OPEN"]}`. Name lookup
   is scoped to open milestones, so a closed milestone is invisible to it.
   `gh pr edit` emits the same query with the same variable.
3. The failure is not item-specific, and that is what misleads. The same item
   succeeds before the milestone closes and fails after. A probe against a
   known closed milestone reproduces it in one command.
4. Recovery: `gh api -X PATCH repos/{owner}/{repo}/issues/{n} -f
   milestone={number}`. The `issues` endpoint accepts issues and pull requests
   and accepts a milestone in either state. Resolve the number with
   `gh api 'repos/{owner}/{repo}/milestones?state=all' --jq '.[] | "\(.number)|\(.title)"'`.
5. The retry assigned the 1,824 remaining items with zero failures after the
   1,825-item first pass. A post-run audit compared every live member against
   its planned target and found zero misplaced items.

The ordering rule that prevents the failure: assign first, close second.
Closing a milestone before its membership is final is the condition that
creates the trap.

```text
First pass : gh issue edit  (OPEN-only name lookup)   1,825 failures
Recovery   : PATCH issues/{n} -f milestone={number}   1,824 assigned, 0 failures
```

Polling or retrying does not help here. A rate-limited run and a
closed-milestone run produce different stderr (`rate limit` compared with
`not found`), so classify the error text before you add a retry. A retry only
affected the rate-limit class.

## 2026-11 False rate-limit failure with remaining quota

A later open-milestone session hit the rate-limit class again, with a
different signature. Four single-issue milestone moves on OPEN milestones,
plus the creation of two new milestones in the same sweep:

1. `gh issue edit {n} --milestone "{title}"` failed with
   `GraphQL: API rate limit already exceeded for user <id>`.
2. `gh api rate_limit` in the same session showed remaining GraphQL and core
   quota, so the error contradicted the live quota state.
3. Retrying the same command in later turns reproduced the same error, so no
   bounded wait could clear it.
4. `gh api -X PATCH repos/{owner}/{repo}/issues/{n} -f milestone={number}`
   succeeded on the first try for every move. Verification queries confirmed
   each assignment and zero unassigned epics after the sweep.

```text
CLI     : gh issue edit --milestone  GraphQL false rate-limit, every try
Recovery: PATCH issues/{n} -f milestone={number}   4/4 moves, 0 failures
```

Recovery rule: when a CLI rate-limit error contradicts `gh api rate_limit`,
treat it as a CLI defect and switch to the REST PATCH by number. Do not add
a retry or a quota-reset wait; both run against a limit that was never
reached.

## Due-date normalization observation (2026-12)

A release-train re-date re-set `due_on` on seven open milestones through
`gh api -X PATCH repos/{owner}/{repo}/milestones/{number}`. Observation
sequence:

1. Each PATCH sent a noon-UTC value (`YYYY-MM-DDT12:00:00Z`), following the
   encoding rule this entry carried at the time.
2. Every PATCH response and every subsequent GET returned the intended
   calendar date at midnight UTC (`YYYY-MM-DDT00:00:00Z`). A repeat PATCH and
   GET confirmed the same result: three consistent observations in one day.
3. A verification written as exact-timestamp equality against the sent noon
   value failed on a correct write; a date-prefix check (the stored `due_on`
   starts with the intended `YYYY-MM-DD`) passed.
4. Milestone membership counts were compared before and after each write and
   were unchanged.

Limits: single repository, single day; web-UI rendering of the normalized
midnight value was not re-verified. The 2026-10 source session above records
the earlier behavior, where a noon-UTC value was stored and read back with
the time component intact. Treat the normalization as current platform
behavior until re-observed otherwise; the safe workflow either way is to
write the intended calendar date and verify the date component. The related
entry `github-release-board-realignment` still phrases the rule as "use
midday UTC; read back the date"; its read-back-the-date guidance remains
correct, and its midday example is harmless because the time component does
not survive the write.

## Milestone membership list state (2026-11)

A membership report asked for all issues in one release milestone as one
comma-separated line. The working command was:

```bash
gh issue list --milestone "<title>" --state all --limit 1000 \
  --json number --jq '[.[].number] | join(",")'
```

The command returned 181 member issue numbers. The milestone membership
contained closed issues. `gh issue list --help` reports `--state` as
`{open|closed|all} (default "open")`, so a membership query without
`--state all` omits closed members without an error. The default row limit
is 30, so the explicit high `--limit` is also necessary; 181 rows exceed the
default page.

Limits: one milestone and one invocation. The row count was below the
1,000-row limit in this observation. A row count equal to the limit still
does not prove completeness. Follow the capped-list rule in
`github-issue-census-live-state`: paginate when the count reaches the limit.
`gh issue list --milestone` does not return pull requests; list pull-request
members separately.

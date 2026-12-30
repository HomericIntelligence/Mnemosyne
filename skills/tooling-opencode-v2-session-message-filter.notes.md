# tooling-opencode-v2-session-message-filter — notes

Supporting evidence from the originating session (2026-10-23). Session
identifiers, user names, internal paths, project names, and issue numbers are
removed; magnitudes are rounded.

## Source tasks

1. "Find all sessions where the last message from the user does not contain a
   given skill invocation; report them."
2. "Send that invocation only to sessions that are marked Done in the title or
   that have no changes today."

## Store observations (live store, read-only)

- Message-type histogram at capture: `assistant` about 70k; `synthetic`,
  `user`, and `idle` in the low thousands each; `compaction`, `system`,
  `model-switched`, `agent-switched`, `shell`, and `location-switched` in the
  low hundreds or less.
- About 50 root sessions out of about 520 total sessions: roughly 90% of the
  store was subagent children. This ratio made `parent_id IS NULL` the
  highest-impact predicate in both tasks.
- Sampled `synthetic` rows all carried `metadata.source = "shell"`
  (background job results). Operator-typed text did not appear in that type.
- The store was live and growing: a WAL of about 28 MB next to a main file of
  about 580 MB. The main-file-only copy used in the first attempt was missing
  exactly those WAL transactions.

## Verified outcomes

- Task 1: the restricted query returned the small expected list. Examining
  the content matches by eye found one false positive: the querying session
  itself, whose request named the skill token as data. Every other match
  started with the token, was a genuine invocation, and a prefix rule
  (`text LIKE '@skill%'`) would have classified it correctly.
- Task 2: composing the content test with `title LIKE 'Done:%'` and a
  midnight staleness boundary selected 15 sessions. Two-snapshot movement
  detection showed all 15 idle. Detached delivery used the batch-send
  workflow; all 15 runs attached and started.
- `REGEXP` failure shape: the query returned no rows and no error text
  reached the terminal through the pipeline. On a large match set, "zero
  rows" can look like "no matches"; that confusion is the real risk.
- `paste` failure shape: `paste -sd"','"` applied its three delimiter
  characters cyclically (`,`, then `'`, then `,`), producing
  `IN ('aaa'bbb'ccc...)`. The SQL parse error pointed at the second value,
  which made the cause visible immediately.

## Evidence limits

- Counts are point-in-time and rounded; the fleet changes continuously, and
  two sessions were actively updated minutes before the snapshot that fed
  the reports.
- Verification used the read store and process state only. No export of an
  actively written session was trusted as evidence.

## Amendment evidence: outage-casualty revival (2026-11-15)

Source task: "find the sessions that the serving-gateway cold cutover
killed, and send each one a continue command." Session identifiers,
repository names, release names, issue numbers, host names, and paths are
removed; magnitudes are rounded.

### Attribution method

- The failure signature was an assistant row whose JSON carried
  `finish = "error"`, an error type in the transport class, and a
  connection-refusal message.
- Grouping that signature by session produced about 1370 dead sessions that
  spanned several months and many past incidents. The time window, not the
  signature alone, separated the current casualties from the old ones.
- The forge held a draft release record for the change. Its creation time
  bounded the window. A forge issue that described the cold cutover path
  confirmed the attribution. The connection-refusal cluster for the current
  incident fell inside that window; the clusters of the earlier incidents
  lined up with their own release dates, which confirmed the method.
- The selection used the last-turn predicate: only root sessions whose last
  assistant row ended in an error inside the window. Sessions that had
  already completed a later turn had recovered and stayed out.

### Selection outcome

- Six root sessions matched the transport-refusal signature in the window.
- One root session matched the unserved-model state (its model entry had no
  live replicas right after the cutover) and stayed in the target list.
- One root session showed a step interrupt that fell exactly at the window
  start; it stayed in the target list and was flagged in the report.
- One root session showed a model-content error (an input shape that the
  model refuses) inside the window. It was excluded: not a casualty.
- Two-snapshot movement detection showed all eight targets idle. Detached
  delivery attached to all eight runs; log growth verified the delivery.
- One unserved-model target then started a real turn, which confirmed that
  its model entry was served again after the cutover.

### Evidence limits

- The last-turn predicate uses only the read store; a session that self-
  continues between the selection and the send can look dead. The batch-send
  workflow re-derives the state at send time and covers that gap.
- The window start came from the release record creation time, not from a
  server-side outage log. A boundary casualty (the step interrupt) was
  adjudicated against the issue that described the cutover, not against a
  gateway log.

## Amendment evidence: invocation prompt forms and restored-counter ordering (2026-12-30)

Source task: "find the `Done:` sessions that still need the skill invocation
after a fleet backfill; audit what remains." Session identifiers, host names,
repository names, paths, and model names are removed; magnitudes are rounded.

### Invocation detection

- An audit that classified root `Done:` sessions by the bare invocation token
  (`text LIKE '@learn%'`) produced 672 candidates for a missing invocation.
- 146 of the candidates had already run the skill. 145 had a full-sentence
  execution prompt as the last user message; that prompt named the skill and
  its identifier but held no bare token. One candidate held the token after
  other text (a complaint sentence that ended with the invocation).
- Separately, 26 root `Done:` sessions had an invocation message in the
  transcript, but the first `idle` row after it reported outcome `failed`.
  These were mostly restarts and provider errors from earlier outages. The
  text match alone reported them as served; they remain re-send candidates.
- Rule recorded in the main file: search every dispatch form (bare token and
  full-sentence prompt), adjudicate mid-message tokens by the following turn,
  and read the `idle` outcome after the invocation to separate completed from
  failed.

### Restored sequence counters and `MAX(seq)`

- In the same fleet, a restored store held per-session sequence counters below
  the stored history maximum: the merge restored the counter table with
  `INSERT OR IGNORE`, so a fresh install's low row could win a primary-key
  conflict while merged history carried high `seq` values. New rows appended
  at low `seq` values underneath older history.
- A `MAX(seq)` selector returned old messages as the newest message and marked
  completed turns as undelivered. A `time_created`-ordered selector on the
  same rows classified them correctly.
- After the counters were raised to `MAX(session_message.seq)` in one
  transaction, new rows landed above the old maximum and both selectors
  agreed.
- The counter invariant, audit SQL, and repair SQL live in
  `tooling-opencode-v2-corrupt-db-recovery` (step 9 and Results & Parameters).
  This entry now selects by `time_created` with `seq` as a tie-breaker and
  links to that repair.

# Notes: OpenCode V2 corrupt database recovery and merge

Companion evidence for [tooling-opencode-v2-corrupt-db-recovery](tooling-opencode-v2-corrupt-db-recovery.md).
Long commands, measurements, and verification detail live here; every rule the
skill needs for operation lives in the main file. Values come from the verified
incidents below: one recovery on OpenCode v2.0.29–v2.0.31 public releases, a
stale-reader misdiagnosis on v2.1.x, and a post-merge sequence-counter defect on
v2.1.x. Identifiers of individual sessions, hosts, and installations are
generalized.

## Timeline of the observed incident

1. Background service reported `previousVersion=undefined`; a second
   `serve --service` process spawned.
2. About 15 s later a CLI `upgrade` ran the installer for the next patch
   version while sessions were draining.
3. About 40 s after the upgrade began, the server log produced the first
   `SQLiteError: database disk image is malformed` on `session_message`
   inserts. The error then repeated about 1,200 times (every session drain)
   until the service was stopped about 2.5 h later.
4. Triage moved data/state/cache directories to `.bak` siblings and a fresh
   install created a new empty database. The configuration directory was never
   affected (a sibling `config.bak` observed on the host predated the incident
   by days and belonged to an older major-version archive). V1-era session
   JSONL files under `~/.opencode/sessions/` also stayed intact because they
   are not V2 paths.

## Stale-reader misdiagnosis (intact file, `malformed` in the log)

A second incident produced the same `malformed` string with an undamaged file.
It is recorded because it changes the first decision of this workflow.

- The live database passed `PRAGMA integrity_check` (`ok`) while the log held
  hundreds of `SQLiteError: database disk image is malformed` entries.
- Every failure used one shape: `select id, session_id, type, seq,
  time_created, time_updated, data from "session_message" ... order by seq`.
  Point reads and history listing worked; only the indexed path failed.
- The version timeline showed an overlap: the first error appeared, an older
  build kept starting for another 14 min, and the next build started 4 min
  after that. Both builds ran against the same database.
- In the retained corrupt snapshot from that window, `integrity_check`
  reported `Child page depth differs` on tree 49. Tree 49 was the
  `(session_time_created, id)` index on `session_message`, not the table.
  Damage limited to the index B-tree is consistent with a reader walking an
  index that another process had already rebuilt, not with torn writes on the
  data pages.
- A controlled test on the same network filesystem (four concurrent writers,
  WAL mode, 1,600 inserts) produced zero errors and an integrity-clean result.
  This removes the filesystem from the cause list for this incident.
- Consequently, a salvage run here would have replaced a healthy database.

## Corruption and salvage measurements

Source: 765 MB `opencode.db`, WAL-checkpointed single file (no `-wal`/`-shm`
siblings by the time of triage).

`PRAGMA integrity_check` (read-only URI) reported B-tree damage across several
trees:

- `Rowid <n> out of order` (multiple trees and pages)
- `invalid page number 168432384`
- `Child page depth differs`
- `2nd reference to page <n>` (cross-tree duplicate)
- `Page <n>: never used`

Expectation counts taken directly on the corrupt file returned
`session_v2=1,764`, `session_message=71,868`, `event=0` — counts succeeded
through intact indexes while row scans failed (`GROUP BY` on `session_id`
aborted with malformed mid-scan).

Salvage run (sqlite3 3.51.1):

```bash
sqlite3 "file:<corrupt>?mode=ro&immutable=1" .recover > recovered.sql   # ~14 s, 718 MB of SQL
sqlite3 recovered.db < recovered.sql                                    # ~21 s, 774 MB
sqlite3 "file:recovered.db?mode=ro" "PRAGMA integrity_check;"           # ok
```

Result: `session_v2=1,709` (55 rows lost), `session_message=71,829` (39 rows
lost), `lost_and_found=2,452`.

## lost_and_found classification method

1. `SELECT rootpgno, count(*), min(nfield), max(nfield) FROM lost_and_found GROUP BY rootpgno ORDER BY 2 DESC;`
2. Join `rootpgno` against `sqlite_master.rootpage` in the recovered file.
   None of the orphaned root pages mapped to a schema object.
3. Sample `c0..cN` values per group. All groups were index-shaped:
   - `nfield=2`: single key plus rowid (message-id index, timestamp index).
   - `nfield=3`: two keys plus rowid.
   - `nfield=4`: three keys plus rowid, for example
     `(session_id, type, seq, rowid)` from a `session_message` lookup index.

Conclusion in this run: zero table-row orphans; all 2,452 rows were index
debris, so nothing was reattached. The 39 lost message rows and 55 lost
session rows were on destroyed data pages and unrecoverable.

## Schema drift observed between database generations

Same OpenCode major version family, different generations of the same table:

- `project`: identical column set, different column order
  (`time_archived` appeared before `sandboxes`/`commands` in one generation,
  after in the other). Every other merged table had identical shape and order.

Table inventory of the source (rows): `project=16`, `worktree=531`,
`session_v2`, `session_message`, `instruction_blob=795`,
`instruction_state=1,764`, `permission=1`, `event_sequence=1,771`, `kv=8`,
`session_inbox=52`, `migration=50`, `account*`/`credential`=0, `event`=0.

Merge policy applied (see main file for rationale):

- Merged: all above except exclusions; `kv` filtered with
  `key NOT LIKE 'job.background/%'` (seven stale background-job records
  excluded; they reference restored message ids and could resume dead work).
- Excluded: `migration` (schema authority is the rebuilt install),
  `session_inbox` (transient execution queue; its later re-drain was the
  visible error cascade), and every empty table.
- Conflict rule: `INSERT OR IGNORE`, so fresh-install rows win primary-key
  collisions. Ordered parents before children (`project` → `session_v2` →
  `session_message` → satellites) inside one `BEGIN IMMEDIATE` transaction.

Messages whose session row was lost stayed orphaned (about 9,500 rows, 13% of
messages): present in the table but unreachable from any restored session.
Left in place; deletion was not authorized by evidence.

## State-file merge results (small files, service stopped)

- `prompt-history.jsonl`: 50 old lines + 2 new lines → 33 after exact-line
  dedup (the old file held internal duplicates).
- `model.json`: recent lists unioned new-first; variant maps merged with live
  keys winning; favorites unioned by `(providerID, modelID)`.
- `session.json`: `pinned` unioned.
- `frecency.jsonl`: concatenated with exact-line dedup.

## Verification record after merge

- Live database `PRAGMA integrity_check` → `ok`.
- Post-restart server log: zero `Failed to drain` / `Failed to publish`
  entries; one unrelated benign CLI help error.
- Through the service (`opencode session list` is per-project): restored
  projects listed hundreds of top-level sessions each (531 and 411 in the two
  largest), including a 975-message session from the corrupt window.
- `snapshot/` (about 410 MB after union), `tool-output/`, `shell/` copied
  no-clobber; artifact trees are only needed for old sessions' undo/tool
  output continuity.
- Online backup produced and `quick_check`-verified immediately after merge
  (775 MB). Backup scripting note: rotation must remove `-wal`/`-shm`
  sidecars together with the main file, and probes showed the host denied
  user crontab (`cron.allow`) with no systemd user bus, so scheduling was
  delivered as a manual command instead of an installed timer.

## Transcript dump (optional archival step, evidence for the main-file rule)

- 1,781 JSONL files (1,726 sessions + 55 orphan groups), 72,566 messages,
  about 700 MB; full pass about 30 s on fast storage, incremental rerun about
  12 s with 1,679 files skipped.
- Orphan-group bug caught by verification: a fixed fallback filename made all
  55 orphan groups overwrite one file. Rule recorded in the main file: derive
  identifiers from the messages, not from missing header rows.
- Dump verification sampled random index records, checked header ids, message
  counts, and last-line JSON validity.

## Post-merge sequence-counter defect (v2.1.x, weeks after the merge)

A later batch of new turns sent to many restored sessions showed three distinct
failure signs. Only the third one is the counter defect; the first two must not
trigger counter repairs.

1. Instant failure with `Location not found` for the session's stored project
   directory: the directory was deleted after the session was stored. This is a
   placement defect. The fix is to re-point the session at an existing directory
   through the session-management API (`session_move`-class tooling); counter
   repairs do not apply.
2. Attach hang with no transcript rows beyond two housekeeping rows
   (`agent-switched`, `system`). Both candidate causes (missing directories and
   low counters) were present in the same window, so this sign alone does not
   identify a cause. Treat it as a prompt to run the audit, not as a diagnosis.
3. Turns that ran to completion with large CLI transcripts (hundreds of
   kilobytes of tool activity) but persisted no assistant rows. Some of these
   sessions did persist the incoming user row and two housekeeping rows — at
   `seq` 0–4, with current timestamps, underneath weeks of older history.

### Bind of the cause

- Every affected session had an `event_sequence` row far below the maximum
  `seq` in its merged `session_message` history. Observed counters ranged from
  single digits to a few thousand against stored maxima in the hundreds to
  thousands.
- The service allocates each new message's `seq` from `event_sequence`. With a
  low counter, appends start near zero: the first rows land at still-unoccupied
  low positions (which is why the user row and housekeeping rows persisted),
  and once allocation reaches occupied values the unique `(session_id, seq)`
  index rejects every further insert. The CLI transcript proves the turn ran;
  the missing rows prove the writes did not persist. No error surfaced through
  the product in the observed runs.
- Sessions with no `event_sequence` row appended correctly at high `seq`
  values: the service rebuilds the counter lazily when the row is absent.
  Absence is safe; present-but-low is the only hazardous state.
- A counter slightly above the stored maximum is benign: it only skips a
  couple of `seq` slots (allocated-but-unpersisted turns). The repair query in
  the main file never lowers such a counter.

### Repair record

- One transaction raised 15 low counters to their sessions' stored maxima
  (`UPDATE ... WHERE seq < MAX(session_message.seq)` per aggregate). The live
  service held no conflicting lock; the write committed without error.
- End-to-end proof on one repaired session: counter moved 4 → 967 (the stored
  maximum); a verification turn then persisted five rows at `seq` 968–972, and
  the counter read 972 afterwards — the healthy invariant restored.
- Re-sending turns to repaired sessions needs one extra check: some restored
  sessions recorded model choices that no longer exist in the installed
  provider list, and the turn fails immediately with `Model unavailable` until
  the send overrides the model.

### Verification method after any restore

- Classify recent activity by `time_created` windows (rows newer than the send
  time), never by `MAX(seq)`: while low rows are still landing, `MAX(seq)`
  reports old history as the newest message and every delivered turn looks
  undelivered.
- Turn outcome lives in the newest `idle` row's `outcome` field within the
  window; the newest assistant row's `finish` and `error` fields give the
  model-side result. A delivered turn with neither assistant rows nor an `idle`
  row in the window is a candidate for the counter audit.
- Store-scale context: a full audit found `event_sequence` rows for only about
  1.6k of about 4.3k sessions. Absence is safe, so exposure concentrates in
  sessions that have a row and were touched by a merge or repair.

## Lost parent rows after a successful restore (v2.2.4)

A restore run on a database that was already large reported success on its own
gates. Those gates were `quick_check: ok`, row counts, and the restored session
time span. Each gate passed. Each gate missed the defect below.

- Live size at triage: about 2 GB database, about 4.8k sessions, about 248k
  messages; `lost_and_found` and `lost_and_found_0` tables present from an
  earlier `.recover` run of the same file.
- `PRAGMA quick_check` and `PRAGMA integrity_check` both returned `ok`.
- `PRAGMA foreign_key_check` returned 1,698 rows: 1,687 on `session_message`
  and 11 on `instruction_state`, all for one missing parent each.
- The 1,687 messages belonged to 11 sessions, two of them still active (rows
  from the same day as the triage). The affected window started two weeks
  before triage, so the loss was not confined to old history.
- All 11 parent `session_v2` rows were present and complete in a peer snapshot
  taken before the restore. The two other recovery sources held none of them.
- 1,683 of the 1,687 message ids also existed in the peer snapshot; the other
  four were housekeeping rows written after the restore, which shows the loss
  is a missing parent and not missing work.

Diagnosis: the parent rows were lost, not the page tree. The restore wrote
messages and session rows in separate phases, so a session row could be absent
while all of its messages were present. A child-only orphan is repairable when
a source holds the parent.

Rehearsal before the live run: copied the database with the SQLite backup API,
then re-inserted the 11 parents with a named column list and `INSERT OR IGNORE`
inside one transaction. Result: 11 rows inserted, `foreign_key_check` clean, and
visible messages equal to the total message count (225,792). Column set and
order matched between the live database and the snapshot, but the script reads
`PRAGMA table_info` instead of assuming it.

Second defect found in the same audit: 7 `event_sequence` counters at 3–4
against stored maxima of 2,177–4,880. A sample showed the documented signature:
new `synthetic`/`system`/`idle` rows at `seq` 0–3 with same-day timestamps,
above an older history that starts at `seq` 4. Those seven sessions accepted a
turn start but cannot persist the rest of it. Repair order that matters: restore
the parents first, then repair counters, then send a verification turn.

Process notes:

- The repair commands were cancelled repeatedly by the harness before their
  first step. A cancelled run left no backup and no write, so the state stayed
  identical; one message for the B-tree check also aborted before output and
  had to be re-run. Re-check live state after a cancelled command instead of
  assuming that any step ran.
- A long inline shell script is a poor vehicle for this repair. Prepare a small
  script, rehearse it on a copy, and run it as one step with its own report.

## Swap-in run on OpenCode v2.2.7 (no fresh install)

Symptom: the server log repeated `Schema validation failed` on session reads
and `Failed query` on `session_message` selects. `PRAGMA quick_check` on the
1.1 GB file reported `Rowid out of order`, `Child page depth differs`,
`btreeInitPage() returns error code 11`, and `2nd reference to page`. The file
lived on shared network storage, with more than one process using it in WAL
mode.

Sequence of the repair and the two false failures:

1. Stopped the server, copied the file once (byte-identical by `cmp`), and ran
   `.recover` into a new file in the background. The rebuild took about 1 minute
   and passed `quick_check` (1,377 of 1,388 sessions; 156,322 messages;
   `lost_and_found` held 761 index-shaped rows, not reattached).
2. Swapped the rebuild in. A supervisor had already respawned the server, so it
   opened the old file and logged the old errors in one burst. That burst was
   not a failure of the rebuild.
3. Killed the server with `pkill -f 'opencode serve'`. The pattern matched the
   caller's own shell and ended it (exit 144). Use `pgrep -x` and `kill <pid>`.
4. The next start failed with `PRAGMA wal_checkpoint(PASSIVE)` -> `malformed`.
   `quick_check` with the leftover `-wal` showed new corruption; with `-wal` and
   `-shm` moved aside, the same file printed `ok`. The leftover WAL came from
   the server that ran against the old file.
5. After a clean start, a resumed session failed an insert with
   `UNIQUE constraint failed: session_message.session_id, session_message.seq`.
   Its counter was 22 against a stored maximum of 16,065. The audit found 99
   sessions with a missing or low counter. Raising low counters to the stored
   maximum in one transaction (service stopped) cleared the error; the log had
   no new errors after the restart. Rows for sessions with no counter were also
   inserted at the stored maximum; this run did not show that those rows were
   necessary.

Unrelated, but easy to confuse with the same log: `no worker available for
model ...; retry when a replica is ready` means the model backend has no ready
replica. It is not a database fault.

## Stale `-shm` checkpoint on shared storage (v2.2.7)

Evidence for step 13 of the main file. Hosts, paths, and identifiers are generalized.

- Setting: WAL-mode `opencode.db` (about 1.2 GB) on a network filesystem that
  several compute hosts mount. A reader had a stale `-shm` that claimed 33 WAL
  frames that were not valid.
- Failure: stopping the service ran its exit checkpoint. The checkpoint wrote
  the stale pages into the main file and destroyed page 1, which holds the
  header and `sqlite_master`. The pre-stop state was not copied first, so the
  damage was not reversible.
- Repair: the old pages still held copies of the schema rows. The rows were
  written back into a copy as a new `sqlite_master`. `.recover` on that copy
  was piped into a new database. The first attempt wrote a 1 GB dump and filled
  the account quota (writes failed for about one minute until the space was
  freed); the piped run made no intermediate file and ended with no errors.
- Result: `integrity_check` ok. Sessions 1,483 of 1,483; `session_message`
  166,028 of 166,394 (366 lost); `event_sequence` 1,423 of 1,497 (74 lost).
  `project` came back empty (22 rows before). The 11 projects that sessions
  use were created from `session_v2.project_id` and the most common session
  directory; names and icons stayed empty. `foreign_key_check` then listed
  1,676 child rows (mostly `session_message`) whose sessions were gone; they
  were left in place.
- Product read: `opencode session list` returned sessions with no new
  `malformed` entry in the log after the swap.
- Process error that this entry now prevents: the service was stopped before
  the three files were copied and before the `-shm` was removed.

## Swap-in run on OpenCode v2.6.3 (remote writer and respawn race)

Evidence for steps 3, 4, and 12 of the main file, and for the backup scheduling block. Hosts, paths, account names, job identifiers, and process identifiers are generalized.

- Setting: WAL-mode `opencode.db` (about 176 MB, 240 sessions, 20,138 messages) on shared network storage mounted by several hosts; the service ran on a compute node inside a scheduler allocation. Onset followed a hot upgrade from the previous minor series while a writer was live.
- Damage: `integrity_check` on the live file reported `Child page depth differs` (page 32) and `invalid page number 218824960` (page 24458). The running service version matched the installed binary, so the stale-reader branch did not apply; the torn-write signature bound the failure class.
- Writer location: `opencode service status` on the managed login node reported `stopped`, while the live registration file (`~/.local/state/opencode/service.json`) named a pid that ran on the compute node. The registered pid changed three times during the recovery window: each reconnecting client invocation started a new service (`background service starting`, `reason=missing`), and a new writer grew the `-wal` between one stop and the next planned move.
- Stop consolidation: the graceful stop deleted `-wal` and `-shm`, moved the main file mtime, and lifted the session count from 239 to 240 — the exit checkpoint folded the newest WAL rows into main. The post-stop main file kept the same torn pages but held newer data, so it became the `.recover` source. `.recover` completed in about 5 s and produced a 152 MB clean file.
- Recovery gates: `integrity_check` ok; `foreign_key_check` empty; counts 240 sessions and 20,138 messages; `event_sequence` audit found 0 low counters and 0 sessions missing a counter.
- `lost_and_found` classification: 28,472 rows. Field-count distribution: 25,974 rows at `nfield=2`, 1,904 at 3, 495 at 4, 46 at 7, 15 at 8, 38 at 37. The 28,373 rows at `nfield` 2–4 were index entries. The 46 `nfield=7` rows matched `session_message` shape: 32 repeated recovered ids. The 14 remaining rows clustered at one `seq` per session (six rows at seq 431, eight at seq 1619) and held truncated payloads of 146–367 bytes — torn-write tails. The affected sessions already held their true maxima in the rebuild (one held 159 messages up to seq 1658), so nothing was reattached and the table was dropped with the rebuild.
- Swap: one staged script on the compute node ran stop, moved the corrupt file set aside as evidence, moved the verified rebuild into place, set mode 600, and re-checked `integrity_check` and counts in place. The single script removed the cross-host race: between an earlier separate stop and move, a client had already respawned a writer.
- Post-swap log: zero `malformed` entries and zero plugin-load failures after the start time. The stale `models-dev:v9:catalog` cache value logged `Invalid JSON in KV entry` once, then the owning plugin refetched a fresh valid catalog (about 836 KB) and the warning stopped. No manual KV edit was needed.
- Backup automation: the host denied user crontab (empty root-owned `cron.allow`) but ran a systemd user bus. A oneshot user service wrapping `.backup` + `quick_check` + prune-to-seven was paired with a timer (`OnCalendar=*-*-* 04:30:00`, `Persistent=true`). `loginctl enable-linger` succeeded (`Linger=no` to `Linger=yes`), so the timer fires without an active login. Three successful backups verified the chain, including one run through systemd itself. `.backup` left empty `-wal`/`-shm` sidecars beside each backup; rotation removes them with the main file.
- Process note: cross-host orchestration through nested remote quoting broke twice. Staging the stop-and-swap script on shared storage and invoking it with `bash <script>` was the reliable pattern.

## Instruction-blob recovery after an integrity-clean swap (v2.6.4)

Evidence for steps 3, 12, and 14 of the main file. Hosts, session identifiers,
paths, and other installation details are generalized.

- The rebuilt database passed `integrity_check`, had no low event counters, and
  served existing history. The first continuation of a restored parent session
  nevertheless failed with `Instruction blob not found`. The initial checks had
  not followed the JSON hash references in `instruction_state`.
- The reference audit found required hashes with no `instruction_blob` row.
  `PRAGMA foreign_key_check` could not find this defect because the references
  are JSON values, not SQLite foreign keys.
- The first candidate validator hashed the raw stored text and then the decoded
  JSON string. It accepted no authentic list or object values. The public V2
  source showed that the key is SHA-256 of canonical JSON. A canonical JSON
  validator then matched every known-good 64-lowercase-hex blob row with zero
  mismatches. This known-good control preceded trust in any recovered value.
- Two-field `lost_and_found*` rows held authentic `(hash, value)` blob records.
  Their values included JSON lists, so field count alone could not classify them
  as index debris. Canonical-hash validation supplied the content check.
- Salvage-row scans did not find every required value. Direct primary-key reads
  against preserved source databases supplied the remaining authentic values
  even though those sources were not safe for unbounded scans. Every installed
  candidate passed the same hash check; no missing value was synthesized.
- The first continuation had already written new messages. The follow-up repair
  therefore used a new stopped copy of the current database rather than the
  older staged rebuild. The replaced database stayed preserved. The installed
  copy passed `integrity_check`, had no missing instruction references and no
  low counters, and retained the new messages. Child rows whose authentic
  parent sessions remained unavailable stayed as a documented recovery limit.
- After restart, one resumed session completed successfully. Other sessions
  advanced through assistant tool calls and then failed with provider transport
  timeouts. The post-restart log had no new missing-blob, `malformed`, missing
  table, or database-lock errors. These results prove the instruction-loading
  repair; they do not prove provider availability or completion of every
  resumed task. Prompt HTTP acceptance alone was not used as the success gate.

## Foreground shell exit with a supervised replacement (v2.6.4)

Evidence for step 4 of the main file. Process, job, host, and installation
identifiers are generalized.

- A foreground command shell that launched the recovered service reported
  completion. This established the end of the observation path, not the end of
  the service.
- The scheduler allocation remained `RUNNING`. The service registration had a
  new modification time and named a different pid. The authenticated
  `/api/info` response matched that pid and reported the expected public
  product version on the same loopback URL.
- Process inspection found one exact `serve --service` writer and one
  supervisor wrapper. Their cgroup records placed both in the allocation's
  durable batch step, not in the completed temporary command step.
- No second start command ran. The single registered writer stayed healthy and
  later read-only checks found no new database or instruction-blob errors.
- The shell notification alone would have supported the wrong restart
  decision. Registration, API identity, exact process shape, and scheduler
  ownership together separated a live supervised replacement from a stopped
  service. These checks do not prove provider availability or session
  completion.

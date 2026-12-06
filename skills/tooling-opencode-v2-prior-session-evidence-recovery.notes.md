# Notes: OpenCode V2 Prior-Session Evidence Recovery

Supporting evidence for `tooling-opencode-v2-prior-session-evidence-recovery`.
Repository, organization, and issue identifiers from the source tasks are
withheld; session ids are instance-local and carry no external meaning.

## Source event (2026-10-24)

A coordinator message arrived in a fresh continuation session: the referenced
task was declared verified-durable "(see tracker)" and a DONE ceremony —
durable learning, session rename, short report — was requested. The message
carried the intended session title but none of the task's content, commands,
or outputs. Options were: ask the user (round-trip), declare no evidence
(false), or recover the record.

Recovery path that worked:

1. `grep` of the interactive shell history for the release keywords → empty.
2. `~/.opencode/sessions/` → only empty year directories; no transcripts.
3. `~/.local/share/opencode/opencode.db` → live SQLite store. Schema was
   introspected with `.tables` and `.schema session_v2`; the evidence tables
   are `session_v2` (identity) and `session_message` (`session_id`, `seq`,
   `type`, `data` JSON, unique on `(session_id, seq)`).
4. Title lookup found exactly three candidate sessions, including the prior
   planning/build session and the current ceremony session itself. The
   planning session's directory (a private monorepo checkout) and user
   messages confirmed the binding.
5. Extraction by `seq` ranges reconstructed the task: operator prompts, the
   milestone-creation commands, the midnight-UTC due-date defect and its
   noon-UTC repair, batch assignment loops, failure logs, and the final
   zero-unassigned verification output. Roughly 30 message rows across five
   `seq` windows were enough for the complete evidence base.
6. The recovered evidence fed normal corpus duplicate analysis and supported
   a durable-learning PR (merged 2026-10-26) plus the session rename — the
   full ceremony with no user round-trip.

## Traps observed in the same flow

- First time filter used a microseconds-scale threshold and returned zero
  rows with no error. Checking `datetime(time_updated/1000,'unixepoch')` on a
  known row exposed the millisecond unit.
- Six days later, `time_updated`-descending listing showed ~40 sessions
  stamped within a single two-minute window — a service-restart or migration
  wave had bulk-touched them. The genuinely newest work was only findable by
  `time_created` and by in-session `seq`.
- `*.poison-*` and `*.bak-*` siblings of the database existed from a past
  incident; the live database passed use as-is, so they were left untouched
  (the corrupt-db-recovery skill covers their provenance and use).

## Verification statements

- `sqlite3` version used: a distribution-default 3.x CLI; `json_extract` was
  not needed for this flow because a Python JSON pass over `data` was clearer
  for nested `content[]` arrays.
- No writes were made to the store. Extraction mattered only for reading;
  durable writes went to the knowledge repository, with live re-verification
  (open-PR listing, corpus revision) before publication.
- The assistant-row `content[]` JSON shape observed: entries with
  `type` in {`text`, `reasoning`, `tool`}; tool entries carry
  `state.input.command` for shell calls, `state.input.code` for runtime
  calls, and `state.output` for results. Truncating each field at ~500
  characters kept single-row output navigable while preserving the decision
  content.

## Source event (2026-11)

A long-running session switched models, streamed a turn, and then reverted it
before persistence. The message store had model-switch rows at both bounds and
zero message or part rows in between. The service log recorded two
`session.revert.stage` events and a `session.revert.commit`; neither removed
message id had a row in `session_message` or `session_part`.

The only copy of the output was a later user paste in a new session. The
extraction kept the quoted region verbatim, recorded char and byte counts and
a SHA-256, and labeled it `recovered`. The paste began mid-word, so the first
character was missing; the notes preserved that limit instead of repairing it.

Three related limits were material:

- The user report named a model identifier that differed from the stored
  identifier. Both were recorded with their sources; neither was normalized.
- Recent assistant rows had `content: []`. The reasoning, text, and tool data
  were in `session_part`. A combined export of both tables was necessary.
- A whole-record scan for template-control markers matched the user paste and
  the report text. The assistant-only scan was the useful detector.

Verification used the live store read-only, the service log, and a hash check
of the recovered copy. The store and the source session were not modified.

## Source event (2026-12)

A durable corruption investigation joined persisted assistant messages with
their parts because the parent assistant rows had empty `content` arrays. The
review retained message and part identity, part ordinal and type, UTC time, and
available generation identity. Each finding pointed to a marker in the exact
text payload rather than to a combined message string.

One assistant message exposed the channel distinction directly: its visible
text acknowledged the earlier stray output and stayed clean, while its
reasoning quoted that earlier corrupt text. A role-only scan or a concatenated
text-plus-reasoning scan would have labeled the clean visible text as another
independent corruption event. The validated finding set used visible assistant
text as positives, linked the reasoning quotation to its original part as
context, and retained clean visible text and non-text channel hits as controls.

Verification rejoined every finding to the source message and part, recomputed
the marker's zero-based character offset, and repeated the offset check against
the exported JSONL payload. Text, reasoning, and tool payloads remained separate
in the export. A repeated deterministic export produced byte-identical content.
The live store stayed read-only. Repository, issue, model, user, session, and
storage identifiers are intentionally omitted from these notes.

# llm-prose-narrative-voice-directive — supporting notes

## Source evidence

- Session trigger: a generated weekly report draft with an intro, four sections,
  and an "At a glance" table. The reader said: "The report is also too robotic,
  lets rewrite it to be more natural" and asked why more data was missing.
- Prompt before: the system directive required short declarative sentences in
  the spirit of ASD-STE100 Simplified Technical English and banned hedging;
  the generation call used temperature 0.3.
- First change: natural engineer voice (varied sentence length, first-person
  plural where it fits, no boilerplate or filler) at temperature 0.5. The
  hard guardrails stayed unchanged (supplied data only, no invented numbers
  or references, no personal data, strict JSON output). Regeneration pinned
  the same window and inputs, so only the wording changed.
- Second revision (same lineage): the prompt asked for a narrative, not a
  fact recital, with a first-person author and "narrative flow beats terse
  recitation". The prompt in the repository on 2026-12-18 still carries this
  rule and adds: when the data does not explain an event, say so plainly.
- Data backfill observation: the first natural rewrite had no telemetry data
  for the fleet and usage sections, and those sections stayed flat one-line
  statements. The telemetry and usage collectors were then run on a host with
  database access, their JSON intermediates were committed, and the report
  was re-rendered. The same voice then produced a full narrative that called
  out unexplained anomalies and linked the fleet, queue, and usage trends.
- A separate parallel rewrite by the reader confirmed the direction: it also
  replaced the controlled-language voice with a narrative style, on the same
  data.

## Verification evidence

- Reference audits after the regenerations: first revision verified 66 of 67
  cited identifiers in-dataset (one outlier confirmed as a real open tracking
  issue); the natural rewrite verified 55 of 58 (three outliers confirmed
  real open issues; two in-dataset references were checked against their real
  titles); the narrative revision verified 104 of 128 in-dataset, and a
  sample of out-of-dataset references was confirmed real through the tracker
  CLI.
- Window pinning: each rerun passed explicit start and end timestamps equal
  to the first collection, so the data set and the citations stayed
  comparable across voice revisions.
- The repository's current prompt on 2026-12-18 still carries
  "narrative flow beats terse recitation", which shows that the direction
  persisted after the session.

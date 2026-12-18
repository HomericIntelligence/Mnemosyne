# weekly-report-hand-correction — supplementary notes

Privacy-safe provenance for the knowledge extracted from the session that
produced the weekly report published on 2026-12-04.

- The published draft was engineering-narrated (PR-number citations, BETA/ALPHA
  maturity labels, a `Metric | Value` placeholder glance table) and was never
  published. The published artifact carried a fixed 5-section structure, a
  this-week-vs-prior-weeks comparison table, and zero tracker references — only
  one release link and optional user-documentation links.
- A promotion into a production deployment was recorded as in progress, not as
  a release, with no claim of an artifact. The release was named and framed by
  what it shipped, with no maturity labels and no negative-space framing.
- The PDF phase was the only renderer the corrected file saw. The file was
  never regenerated after the correction pass.
- Prior-window comparison data was collected into separate build/ directories
  with the same pinned window, then pasted into the report via the emit helper.
- Figure exclusion was recorded in the report and in the report's companion
  exclusion file, and the referenced-figure set equaled the assets on disk.
- A follow-on report used a publication timezone with an eight-hour offset.
  A UTC-midnight window for the report date ended before that day's release
  and traffic in the publication timezone. The corrected window started at
  local midnight and ended at collection time, and every rate, table, figure,
  and sentence was recomputed. The release date uses past tense.

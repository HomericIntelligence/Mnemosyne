# Notes: registry-load-isolate-faults-skip-warn

Supporting evidence for the main entry. Generalized: no repository names,
issue identifiers, hostnames, internal paths, or product names.

## Source defects (one codebase, one review session, 2026-11)

Three instances of the same decision rule were verified in one multi-binary
CLI service at one reviewed revision:

1. **Client deployment registry.** A registry of YAML authority records is
   loaded strictly inside one loop before every public command. One record
   with a single wrong field (a scope value that did not match its own
   deployment identifier) raised out of the load. Every command — status,
   identity, model list, batch list — printed the same three-line library
   validation dump, including a truncated record repr and a documentation
   URL, and exited nonzero. A syntactically broken file in the same
   registry produced eight lines of parser output on every command. Every
   ordinary user on the installation was blocked until an operator edited
   the file. The client load path did not use the loader's tolerant mode,
   and the tolerant mode only ignores fields that a newer release wrote —
   it cannot isolate a broken file.

2. **Administrator paths inventory.** A long inventory record gated a
   session handshake, so one slow or large inventory blocked every
   administrator command. Same shape: one record's fault refused consumers
   that needed other records.

3. **Launch preflight (precedent for the direction).** An advisory
   preflight drift signal was changed to permit well-formed launches
   instead of refusing them. The project owner then asked for the same
   recovery stance for the registry: robust and recovering instead of
   failing closed for simple per-record errors.

## Observed defect shape

- Loader structure: one loop over a manifest of record file names; each
  record validated eagerly; the first failure raised out of the load, so
  the failure mode was all-or-nothing by construction.
- User-visible result: a multi-line library validation dump per command,
  identical for every command, with no per-command difference.
- Recovery available to users: none. The registry files are
  operator-owned; an ordinary user could only report the dump.

## Repair design (reviewed, tracked, not yet merged)

- Split the load loop; catch the per-record fault at the record boundary.
- Collect skipped records with one bounded cause each; warn once per run.
- Continue the load with valid records; set-level validation (uniqueness,
  identity conflicts) runs over the valid set and still refuses on
  ambiguity.
- A request that selects a skipped record refuses with one bounded line.
- Skipped records appear in the status surface operators already read.
- Trust boundaries unchanged: canonical-path and no-follow checks,
  ownership checks, environment prohibitions.
- Tolerant-read semantics stay as-is: they answer release skew, not
  corruption.

## Later evidence: fallback after a skipped selection (2026-11)

A tolerant config-tree reader validated records one at a time and dropped a
malformed selected entry while returning the remaining entries. A consumer
looked up the selected name, found no entry, and used a packaged fallback
copy. The command appeared to succeed with different authority. The skip was
available only as a warning, and the consumer did not check it.

The added rule is: a skip is not an absence. Return the skipped names with
the valid set. A consumer that supports a fallback must check the selected
name against the skipped set and refuse before it uses the fallback. A
behavior test must prove both the skipped-selection refusal and the
absent-selection fallback.

## Verification boundary

- verified-local: both defect shapes were reproduced by command-line
  probes at the reviewed revision; the transcript shapes are in the main
  entry's Expected Output.
- The repair is designed and tracked in the project tracker; it was not
  implemented at the time of this entry. Treat loop-structure details as
  design guidance until the tracked change merges.

## Later evidence: selected file present but unusable (2026-12)

A tolerant deployment configuration tree loaded records one at a time and
dropped malformed entries with a warning. An operator command selected one
named file. When the selected file was present and invalid, the tolerant
lookup returned the packaged fallback path, so the command could start an
action with different configuration than the selected file.

The merged fix added a strict lookup for that operator command only:

- It validates the selected name, checks the configuration root and the
  nested directory for broken links, non-directories, and permission
  errors, and uses `lstat` on the selected path so a valid link to a regular
  file is accepted.
- It probes the current file with a parser check. Invalid YAML,
  non-mapping content, non-UTF-8 bytes, an unreadable file, an oversized
  file, and deeply nested input that raises a recursion error each map to
  one bounded line. A catch-all boundary keeps an unexpected exception
  bounded too.
- It falls back only when the selected path has no entry and no
  intermediate directory is a broken link. A broken selected or parent
  link, a directory or FIFO target, and an unreadable directory are
  present-but-unusable refusals.
- It probes the selected file directly and does not consult the tolerant
  reader's cached degraded paths. Those cached entries can remain after
  the file is fixed or deleted.
- The operator command calls the strict lookup before a tolerant context
  read that would emit a second warning, prints one line with the path and
  cause, exits nonzero, and starts no load or submission. The tolerant
  reader and its other callers stay unchanged.

Tests verified:

- strict lookup: valid file; absent fallback; malformed refusal; last-good
  then malformed; malformed then deleted fallback despite stale degraded
  state; recovery after degraded state with proof that the strict lookup
  does not call the reader; broken selected and parent links; directory and
  FIFO targets with no read; unrelated malformed sibling ignored; partial
  context fallback; tolerant reader still falls back on a malformed
  selected file;
- parser probe: valid, missing, non-mapping, invalid YAML without parser
  dump, non-UTF-8, unreadable with root skip, oversized, deeply nested,
  and no reader-cache mutation;
- caller: exit code 1 with one bounded line containing path and cause, no
  load and no submission; absent fallback path; test helpers bind the real
  strict lookup to a fixture directory with `functools.partial` rather
  than replacing it with a path-returning stub.

Focused suite: 241 passed, 1 existing warning. Formatting, lint, type
check, and repository hooks passed. The change merged with required checks
green.

## Freshness and duplicate discovery (2026-12-30)

- The resolver in read-only and write mode reported checkout revision
  `5967e6fd` with `freshness could not be verified or updated` ("The local
  knowledge revision is not an ancestor of the upstream revision"). Local
  default-branch history had one extra commit over the upstream default
  branch. The upstream default-branch ref was verified at `c0ad8155` by a
  read-only remote listing, and the delivery worktree was based on
  `c0ad8155`.
- Duplicate checks: archived entries include `config-explicit-path-fail-closed`
  (missing explicit path versus discovery), `slurm-explicit-grant-placement-for-shared-work`
  (present-invalid versus absent for cluster placement),
  `edge-discovery-last-good-fallback` (last-good listing cache), and
  `tolerant-reader-cross-version-records` (version skew tolerance). None
  covers the stale skipped-state probe and operator/runtime split for a
  selected configuration file. This entry already owns the
  skip-is-not-absence rule, so it was amended.
- Open pull-request discovery enumerated 217 open pull requests and their
  changed flat skill artifacts. The closest new-entry candidate was an open
  pull request adding a configuration fallback source validation parity
  entry (head `d5ada2a1`); it covers validation parity across configuration
  sources, not refusal for a present-but-unusable selected record. No open
  pull request targets this entry or this intent.

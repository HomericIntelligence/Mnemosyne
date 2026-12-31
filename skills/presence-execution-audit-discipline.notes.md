# Presence and Execution Discipline — Notes

Privacy-safe session detail from the internal read-only audit that supplied
this lesson. Machine-specific identifiers are withheld; the decision value is
the pattern, not the app or the paths.

## Observed patterns in the source audit

- The sweep found dozens of bare "umber" hits in a session-trace dump. Every
  one was inside the word "number" (condition number, line number, numbers).
  The real components never appeared in any file, any cache, or any log.
- Historical OS residue existed on the machine: a system preference file with
  a bundle identifier and an application path, a Spotlight indexing record,
  and a Finder-keyed record referencing the same bundle identifier. The app
  bundle was absent and the live path/cache was absent, so the residue was
  historical presence, not installation.
- A separate unrelated application had documentation-only matches in a session
  history file (component names quoted inside a past prompt, not as code), plus
  instrument-name-like artifacts in the file system. Those were not component hits.
- A redacted session-trace export showed the tool's own usage version and a
  version string, but no component identifier, no `.bin`, no `.asar`, and no
  `.next` timestamp. The source paths of the traces were redacted.
- Historical diagnostics showed that the application and an embedded helper
  ran and had generic outbound network activity. No record named an audited
  component or its channel, so this activity was reported as application-level
  evidence, not component execution.
- The available installer images contained none of the component identifiers.
  The historical runtime executable hash did not match the hash of either
  installer, and the version series did not align, so the build that actually
  ran could not be inspected.

## Limits recorded at audit time

- No full-disk scan was run. Standard application, config, log, cache, and
  trace locations were covered. No new network traffic was generated, no
  payload was executed or instantiated, no grant or key material was captured,
  reused, or tested, and encrypted bodies and unified system logs were not
  opened or queried.
- The live bundle/cache tier was unavailable because the app was absent; the
  scheduling/cache tier for a real install was therefore not exercised.
- Whether components ran while the app was historically installed is
  unknowable without that removed app's data; the OS records do not carry a
  removal timestamp.

## Negative-sweep validation (second source audit)

- The second audit ran over roughly 300 MB compiled native binaries with
  embedded minified JavaScript, and over multi-gigabyte state and log trees on
  shared storage. Identifier-only zeros were treated as untrusted until two
  checks passed in the same target and scope: a control query for strings any
  build of the artifact class must contain was found (hundreds of hits), and
  the scanner's true exit status was captured with stderr visible.
- An early status check read the exit code after a pipe to `head`; the value
  was the pager's, not the scanner's. Re-running with the pipeline status
  captured and stderr unredirected confirmed a clean no-match result before
  the absence verdict was kept.
- The only files on the host that contained the audit's search terms were the
  audit's own shell-capture logs. Their content — the audit's own command
  output quoting the identifiers — identified them as self-referential, and
  they were excluded from evidence.
- The task checklist named paths for two desktop operating systems while the
  host was a headless Linux node. Each check was mapped to the host platform's
  equivalents, the mapping was reported with the verdict, and absence was
  concluded only from the mapped checks.
- The target binary was never executed to obtain its version; version and
  identity came from static install records. No network requests were
  generated, and no key or grant material was read.

## Session-store provenance (third source audit)

- The only content-search hit outside the target locations was in the audit
  tool's live session-store write-ahead log. One exact search identifier
  appeared eight times.
- The analyst first called the hit self-generated from the store's path and
  the audit terms. An independent query for a unique current-audit prompt
  marker returned no match. This negative check did not prove that the store
  lacked current tool records. It showed that the initial provenance claim was
  unverified.
- The report corrected the claim to "session-store hit; investigator
  provenance unverified." It did not count the store as target-native evidence
  because it belonged to the investigator, not the audited application.
  The classification supported no inference about target presence or absence.

## Privacy note

Do not copy machine-specific paths, app names, account details, or trace
contents into this companion file. Keep the decision rules, the pattern list,
and the limits.

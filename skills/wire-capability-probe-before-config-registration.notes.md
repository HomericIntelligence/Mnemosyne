# Notes: wire-capability-probe-before-config-registration

Privacy-safe session evidence. Hostnames, record paths, issue numbers, and
product names are generalized.

## Session source

- A client-installer session, 2026-11. The session wrote installer changes
  that registered a provider-qualified reference form (`<provider>/<model>`)
  for every declared model across three client harnesses.
- The deployed gateway answered a not-found error for every request in the
  new form, on all three public inference routes, while the same requests in
  the plain form answered success.
- Two independent verification passes (fresh contexts) reproduced the probe
  matrix: 12 of 12 live probes consistent — plain form success, prefixed
  form a not-found-class error on each route.
- The deployed error text did not exist anywhere in the current source tree.
  The current tree's equivalents name a retry hint and a serving-set hint;
  the deployed text named neither.
- Source cross-check: the canonicalization that accepts the new form entered
  the source line weeks before the session, and the release tags that
  contain it are newer than the deployed record's version field (0.1.x).
- The record's source digest named a same-day change on the default branch.
  The digest therefore described the record producer's revision, not the
  serving binary's revision.

## Remediation that worked

1. Restore the live client configuration to the last known-good form first.
2. File an upgrade request against the deployment owner, with the probe
   matrix as evidence.
3. Ship an adaptive probe in both installers: one minimal request per form
   against a target with live replicas; decision table as in the main
   skill; inconclusive selects the old form plus a warning.
4. Bake the decided mode into the background monitor and the refresher, so
   neither rewrites the form between user runs.
5. Re-probe on every refresh and on an endpoint move; the mode flips to the
   new form automatically after the deployment upgrades.
6. Contract tests cover both modes, both flip directions, the restore
   round-trip, and the baked-mode honor; a mock endpoint with a
   reject-prefixed knob simulates the old binary.

## Verification evidence

- Full contract test run for the installer suite passed (85 tests), plus the
  neighboring suites (63 tests).
- Isolated end-to-end runs against a local mock endpoint covered: old-binary
  rejection, acceptance, refresh flips in both directions, background
  components honoring the baked mode, and restore round-trips.
- The live machine held the old-form mode until the deployment upgrade; a
  later read-only check confirmed the deployment had not upgraded yet.

## Follow-up: the diagnostic must follow the probe outcome

- A follow-up review found that the final summary keyed only on the selected
  mode. The unsupported and inconclusive outcomes both select the old form.
- When the credential was absent or a probe answered a server error, the
  summary still printed the definite rejection. That contradicted the
  inconclusive warning in the same run.
- Fix: record the probe outcome separately from the mode. Gate the definite
  rejection text on the conclusive unsupported outcome. Print a distinct
  inconclusive message that names the failed evidence.
- Tests: assert the definite rejection text is absent for a missing
  credential and for a non-2xx baseline probe. Assert it is present for a
  plain success plus a prefixed not-found. Run the focused tests on the base
  commit and confirm that they fail for the intended reason.

## Follow-up: the conclusive unsupported fallback must stay quiet

- A later setup-script fix found that the client installer warned each time
  the live gateway answered 404 for the prefixed reference form and served the
  plain form. The final summary also repeated the rejection claim, although
  the plain-form configuration worked.
- Fix: remove the warning for the conclusive 404 fallback and remove the
  summary rejection text. Keep warnings for the inconclusive outcomes: a
  missing credential, a non-404 prefixed response, or no live probe target.
- Contract test: the prefixed-rejection case now asserts that neither the 404
  warning nor the summary rejection text appears, and that the full model
  inventory registers as bare ids.
- Verification: the contract suite passed (135 tests), the focused rerun
  passed (4 tests), and a live run with an isolated temporary client
  configuration exited 0 with the plain mode and no warning.
- A server-side alias change was not necessary and was reverted. The
  client-side fallback alone now keeps the old-form path quiet.

## Follow-up: prove the consumer applies the capability

- A later native-configuration installer used a capability probe that only
  checked that a discovered model ID appeared in a client listing. An
  independent review found that this proved discovery and parsing only. It
  did not prove that the client applied the declared default behavior.
- The stronger probe started a minimal loopback gateway that returned one
  advertised model and its default behavior. It ran a real completion through
  the client, inspected the request that reached the loopback server, and
  required the declared field. A probe that listed the model but did not emit
  the default failed and kept the old fallback.
- The native configuration also set one provider-wide compatibility field that
  applied to every model. Live multi-turn requests passed with a
  reasoning-required model family and a non-reasoning model family before the
  working plugin fallback was removed. A single-class check was not accepted
  as proof for the provider-wide flag.
- Contract tests cover: a native probe that emits the default behavior;
  a client that discovers the model but fails to apply the default, which
  falls back; and unsupported clients that keep the old fallback unchanged.

## Follow-up: a mode flip must stop the previous-generation writer

- A later plan review of the adaptive registration installers (two client
  harnesses: one generated monitor, one generated refresher) found two gaps
  in the plan before implementation started. Both were visible in the source.
- The monitor started once per client session from a generated launcher
  manifest with a watch flag. The installer replaced the plug-in directory and
  rewrote the monitor config, but it stopped a running monitor only in the
  restore path. A monitor started from the previous install kept running the
  old installed code. It re-read the config each interval, ignored the new
  mode key, kept its baked prefix, passed its own picker-ownership check
  against the new cache (the forms matched inside that old process), and
  rewrote the picker and cache to the old form on its next cycle. The new
  component's tolerant read-side validators did not run in that old process.
  The fallback install was reverted within one interval.
- The refresher scheduler started the refresher once per interval, so a
  re-baked refresher took effect on the next tick. A long-lived watch process
  would keep the stale mode in the same way as the monitor.
- The update path called the refresher writer twice: once before the staged
  refresh that publishes the catalog, and again after the endpoint selection.
  The plan said to resolve the mode before the "re-bake", which left the first
  publisher on the default mode. A later step in the same run could also move
  the endpoint after the probe.
- Required fixes: stop the running monitor before replacing the component (the
  installer already had a stop helper, used only by restore); resolve the mode
  before every bake site; re-probe after a step that moves the endpoint.
- Review finding: the plan's older-generation answer named the files and the
  client harness, but not the running monitor process that still wrote those
  files. The review failed the plan until those items were added.

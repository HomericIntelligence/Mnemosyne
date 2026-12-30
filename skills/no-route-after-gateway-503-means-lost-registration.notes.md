# Notes: no-route-after-gateway-503-means-lost-registration

Supporting evidence for the main skill. All identifiers, paths, hostnames,
repository names, issue numbers, process IDs, and model names from the source
session are generalized here.

## Evidence timeline (one session, 2026-12-22)

1. Pre-launch: content probes of every role model passed. The probe contract
   was one minimal agent call per role model with the prompt "Reply with
   exactly: OK"; a probe passed only when the output held the exact token `OK`
   and the exit status was 0.
2. An issue-automation loop launched with a user-pinned role-to-model mapping
   (planner, implementer, reviewer, fallback).
3. During the run, the model gateway returned HTTP 503 with a capacity message
   (`front door capacity exhausted; retry later`). The provider discovery query
   failed for the affected directories, and the provider left each directory's
   provider set.
4. Retries inside the affected directories then failed immediately with
   `provider.no-route: Model unavailable`, even after the gateway began
   answering again.
5. A re-probe of the review models a few minutes later showed the second 503
   flavor: code `serving_set_unavailable` with client-side retries, then `OK`.
   That flavor is the admission branch and is covered by a separate entry; it
   appears here only because both flavors occurred in the same window.
6. Fresh empty directories reproduced the registration condition during the
   outage: 1 of 4 fresh-directory probes failed with `Model unavailable`.
7. Host log evidence showed the provider re-registered for all five affected
   worktree directories between 22:56Z and 23:04Z, before the retry pass was
   armed.
8. Five batch items failed during the window: two plan reviews failed with
   `provider_unavailable`; three planning jobs failed with `Model unavailable`
   on the planner model. None had a task defect.
9. A detached retry watcher was armed: it waited for the main loop to exit,
   then started one retry pass over the same scope with a reduced worker count
   and a separate log. An opt-out marker file cancelled the retry.

## Decision-relevant points

- The no-route errors were a registration symptom, not a serving verdict. The
  same models completed work after re-registration.
- The re-query interval (about 15 minutes) is a host property, not a constant.
  Confirm it from the host log for the deployment in use.
- A probe failure inside the outage window is expected: the discovery query
  itself fails. Only post-window probe results classify the model.
- The user-facing model name can differ from the gateway model ID (in the
  source session, a requested name lacked one version digit present in the
  gateway ID). Resolve the exact gateway ID from the model listing before the
  first probe; a mismatched ID can fail in a way that resembles lost
  registration.

## Verification limits

- Single-session evidence from 2026-12-22. No second host or provider was
  tested.
- The re-query restoration was observed in the host log; the exact timer
  configuration was not read.
- The duplicate and open-PR checks ran against a local knowledge checkout whose
  upstream freshness could not be verified. The delivery base is the remote
  default-branch commit verified with `git ls-remote`.
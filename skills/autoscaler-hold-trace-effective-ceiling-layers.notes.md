# Notes: autoscaler hold and skip diagnosis

## Silent-skip evidence (2026-12-24, verified-local)

- Source review of the deployed revision: the eligibility check returns early for a blocked, paused, drained, or out-of-service pool, and for an active rolling restart or bulk launch. A fixed manual target is checked separately. These paths write no decision line.
- One operational session: a pool with a backlog had no scale-out while a rolling restart was active. The restart could not finish for that replica class. A resume action cleared the restart, and later decision lines showed scale-out again. The skip is inferred from the source and the timing; no log line records it.
- In the same session, a different period was blocked by a capacity hold, which the decision log did name.

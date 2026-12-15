# Notes — cross-lane-issue-closure-ownership

Privacy-safe supporting context for the main entry. No identifiers, paths, or
project names are recorded.

## Observed pattern (source session, 2026-12-15)

- Three delivery lanes plus one closeout lane worked under overlapping issue
  scopes in a single coordination session.
- A documentation lane merged a PR whose body carried a closing keyword for the
  shared issue. The forge auto-closed the issue one second after the merge.
- At that moment a benchmark-campaign lane still had in-flight cluster work and
  an open follow-up issue under the same scope. The campaign lane's own status
  posts said "no closure yet" — posted hours earlier and still true from that
  lane's viewpoint.
- The coordinator caught the collision during final verification and surfaced it
  to the owner, who decided the bookkeeping: leave the issue closed, land the
  remaining record in the open follow-up issue.

## Why the rule is shaped this way

- Closing keywords are forge-wide side effects: any merge that carries them can
  close the issue regardless of which lanes are still working.
- Lanes coordinate through the coordinator, not through each other; closure
  state therefore needs a single owner who broadcasts it.
- Auto-merge increases the risk: the merge can fire on check completion without
  a human or coordinator in the loop at that moment, so the closing-keyword
  check must happen before auto-merge is enabled, not at merge time.

## Related but distinct intents (not covered by this entry)

- Sequencing an auto-merge against a pending review verdict (merge can race the
  review and force a post-merge fix PR).
- Post-merge closeout steps for a drive that resumes after the merge.
- Monitor event design for supervising long-running lanes.
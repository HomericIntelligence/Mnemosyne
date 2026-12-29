# Notes: review-exchange-obsolete-finding-answer-kind

## Origin

Observed in a live author-response round of a schema-v2 pull-request review
exchange. The instruction from the coordinator classified four required
findings as obsolete after a head move and asked for `fix` answers on all of
them. Immutable-source verification at the bound head showed that three causes
were truly gone and one was only partly gone.

## Decision trace (generalized)

- Finding 1 (major, required): anchored on a policy file that a removal commit
  had taken out of the change set, and the base branch had deleted the policy
  mechanism itself. The head tree had no policy file and no fail-closed
  allocation path. Answer: `fix` with absence evidence.
- Finding 2 (major, required): anchored on a pin table that a revert restored
  to the base-branch bytes; the pin mechanism and its enforcing test were
  deleted on the base branch. No pins existed at head. Answer: `fix`.
- Finding 3 (adopted legacy finding, major, required): the anchored workflow
  file and the privileged driver were absent at head; the closure condition
  asked the author to confirm at the current head that no such surface ships.
  Answer: `fix`.
- Finding 4 (adopted legacy finding, minor, required, simplification category):
  anchored on a quoted shell heredoc inside a script that stayed byte-identical
  in the change set. The head move removed only the proposed destination
  module and the test module that split the script on its heredoc delimiter.
  The closure condition offered two routes: coverage by a configured tool, or
  an author contest with tradeoff evidence. The heredoc remained at head with
  no tool coverage, so the truthful answer was `contest` with the removal
  facts as conflicting evidence and the standing tradeoff. The coordinator
  instruction asked for `fix`; the author published `contest` and reported the
  deviation with the exact tree checks.

## Checks that decided the answer kind

```text
git show <head>:<anchored-path>              -> file present (heredoc lines intact)
git show <head>:<proposed-destination-path>  -> absent (removed from change set)
git show <head>:<test-module-path>           -> absent (delimiter loader removed)
grep -n <blamed-mechanism> <head-tree>       -> no fail-closed path at head
```

The changed-path manifest showed three paths; the anchored script was one of
them and matched the previous head byte for byte.

## Outcome

- Reduced state: `phase=awaiting_reviewer`, `round` unchanged, expected finding
  states (`answered_fix` and `contested`).
- One COMMENT author-event review bound to the new head, readback-verified.
- Handoff report recorded the instructed kind, the published kind, the
  immutable evidence, and the finding identity.

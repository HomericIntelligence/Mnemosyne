# Notes: stale-background-bash-tasks-audit

Supporting evidence for the v1.2.0 amendment. Generalized; no repository names, internal paths, hostnames, account identifiers, or issue numbers.

## Source operation

- A background shell poll waited for a CI run to leave the queued state and reach a completed aggregate gate.
- A quoted heredoc wrote the poll script to a scratch file. The script started as a background task. Each iteration ran a CI status query in JSON and piped the output to an inline Python program in the same shell command.
- The loop slept 60 seconds between iterations and had a 90-minute deadline.

## Failure mechanism

- The inline Python program used backslash-escaped double quotes inside an f-string expression. The `python3` interpreter on the script's path rejected the program with a syntax error before it read the input. The same syntax error occurred on each iteration.
- The script captured the extraction output with command substitution. The failed command printed only the syntax error to stderr. The captured value was empty.
- The loop compared the empty value against the success token, found no match, and took the normal path: sleep and repeat. A non-zero extractor exit did not enter a separate branch.
- On deadline expiry the script printed a fixed timeout message that said the gate was still pending. The message did not include a state token or a probe-error line.

## Post-deadline verification

- A direct CI run query after the timeout showed the run still in the queued state. That direct query used the query tool's native JSON filter and returned parsed output on the first attempt.
- The loop produced no observation of the external state during its entire run. The timeout message agreed with the external condition only by accident. From the script's output alone, a probe failure and a pending condition were indistinguishable.

## What changed in the guidance

- A pre-loop validation step requires the exact probe command to exit 0 and print one known token before the loop starts.
- The loop gives a probe error its own branch and stops with a diagnostic.
- The timeout message reports the last valid token. It reports a pending condition only after one valid observation.
- A complex parser goes in a standalone script file or a native filter option, not in an inline one-liner inside a quoted heredoc.

## Verification evidence

- The amended skill passed the repository skill validator and the relevant contract checks in the delivery worktree.
- No production code changed. This entry records an operational failure from a review session.

# Notes: hephaestus-issue-body-dependency-parse

Supporting evidence for
[hephaestus-issue-body-dependency-parse.md](hephaestus-issue-body-dependency-parse.md).

## Evidence summary

Observed during one automation campaign on a documentation issue tree:

- A leaf issue entered the implementation stage after repository preparation completed. It then
  stayed silent: the session store held zero sessions for that intake directory, the item had no
  workspace, and the round ended at its two-hour cap with disposition
  `RESUMABLE at implementation` (elapsed 7183 s). Two earlier launches of the same issue stopped at
  the same point.
- The pipeline log at the interrupt showed
  `Circuit breaker 'github-api' ignoring non-service exception: InterruptedError` and
  `dependency facts could not be read: GraphQLRetryableError`. A live GraphQL budget probe at that
  time showed 3753 of 5000 points remaining, so rate exhaustion was not the block.
- The admission source calls `parse_issue_dependencies(issue_body)` and refuses the agent turn
  while any parsed dependency is pending or its facts cannot be read. The live leaf body ended
  with a line of the shape
  `- Blocked by: nothing. Blocks: every component and sub-component page in #<epic>.`
  Running the parser on the live body returned `[<epic>]`.
- The epic is an open tracker that closes only after all children finish. That made the leaf wait
  for the epic while the epic waits for the leaf: a permanent hold before any model call.
- The campaign rewrote 12 leaf bodies. Each body now has one numeric blocked-by edge per sibling
  that closes through its own PR, or a no-number line for leaves with no gating dependency. Each
  body was parsed and matched the intended list.
- The next launch claimed the implementation stage 14 seconds after repository preparation
  completed (repo prep 19:54:00, `stage=implementation` claim 19:54:14), and the implementer agent
  job started after discovery and rebase steps.

## Parser decision samples

These synthetic inputs were run against the installed `parse_issue_dependencies`:

| Input body fragment | Parser result |
| --- | --- |
| `## Dependencies` / blank / `- Blocked by: nothing. Blocks: every component page in #100.` | `[100]` |
| `## Dependencies` / blank / `- Blocked by: nothing. Downstream pages consume this leaf after it lands.` | `[]` |
| `## Dependencies` / blank / `- Blocked by: #101 — sibling leaf (closes via its PR).` | `[101]` |
| `- Blocked by: #101 — sibling leaf; this leaf is part of #102.` | `[101]` |
| `- Blocked by: #101, part of #102` | `[101]` |
| `This change requires #103 to land first.` | `[103]` |
| `- Blocks: #104` | `[]` |
| `- Dependency: #105` | `[]` |
| `## Dependencies` / blank / `- #106` / `text` / `## Next heading` | `[106]` |

Conclusions from the samples:

- The keyword match on `blocked by` starts a scope that covers the rest of the line. The later
  `Blocks: ... #100` sentence is a clause in that scope and contributes `#100`.
- A `Blocks:` clause alone has no keyword and is ignored, but the same words on a keyword line are
  parsed. Do not depend on the safe-alone shape.
- `dependencies` matches; `dependency` does not match the keyword pattern.

## Verification commands

```bash
# Parse a live issue body with the pipeline's own function:
python3 -c "
import subprocess
from hephaestus.automation.pipeline.admission import parse_issue_dependencies
body = subprocess.run(['gh','issue','view','<issue>','--repo','<owner>/<repo>','--json','body','--jq','.body'],
                      capture_output=True, text=True).stdout
print(parse_issue_dependencies(body))
"

# Confirm the item produced no sessions for the intake directory:
# query the agent session store for sessions created after the run start,
# filtered by the intake directory marker; a count of zero confirms the
# hold happened before any model call.
```

## Template hygiene

The generator that created the 12 leaf bodies repeated the same Dependencies template in every
issue. Patch the generator's template together with the live issues so a regeneration cannot
reintroduce the trap. After an edit, re-read the issue before you compare the parse output;
a read can briefly return the previous body.

## Limits

- Parser behavior was verified against the installed Hephaestus package at observation time. The
  keyword list, clause split, and parent-prose exclusion can change in another version. Re-run the
  live parse check after an upgrade.
- The admission hold was diagnosed from the pipeline log, the parser call, and the session-store
  count. Direct unit-test coverage of the parser path was not part of the campaign.

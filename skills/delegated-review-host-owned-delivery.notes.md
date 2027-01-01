# Notes: delegated-review-host-owned-delivery

Privacy-safe supporting evidence. Repository names, issue numbers, commit
identifiers, and local paths are withheld.

## Case: read-only review prompts that assigned host actions

- A host-owned automation pipeline ran read-only planning and review jobs. Its
  assembled prompts told the reviewer to invoke shared interactive review
  skills and to post reviews, reply to and resolve threads, apply pipeline
  labels, and arm or disable auto-merge. Some prompts added a fallback that
  skipped the forge steps when the sandbox blocked them.
- The read-only job could not run the write actions and reported that it could
  not review. The stage did not receive a usable verdict.
- The fix made planning and review prompts self-contained: review criteria and
  output requirements were stated directly; read-only jobs return findings and
  a structured verdict (for example a JSON object with a comments array and a
  verdict) to the host. The host owns publication, labels, thread decisions,
  and merge.
- Write-capable prompts kept thread replies, thread resolution, labels, and
  auto-merge with the host. Plan-review clarification requested a structured
  verdict instead of a state label.
- Compatibility: the rewrite kept an older reviewer-overlay reference variable
  renderable, removed dead skill-context plumbing, marked an obsolete
  skill-directory option obsolete, and added focused prompt contract tests for
  recovery and write prompts, read-only prohibitions, and verdict parsing.

## Case: shared authority policy and host-owned entry rule

- A shared authority policy changed from "Analysis, review, or planning
  requests remain read-only" to "do not authorize source changes; a delegated
  review returns its report and verdict to the coordinator; the host or an
  authorized coordinator owns publication, labels, thread decisions, and
  merge."
- Shared review skills changed so a delegated run returns one decision or
  report and verdict without publishing, replying, resolving, or labeling.
  Only the authorized delivery owner publishes or manages merge.
- A shared agent contract added a host-owned automation exemption before mode
  selection: a host-owned automation job prompt follows the job prompt and
  repository agent guide, does not select the interactive modes, and does not
  stop for human approval that the job prompt does not require.

## Decision branches

- Read-only delegated review: return findings and verdict only. No forge
  writes, no labels, no thread decisions, no merge, and no source edit.
- Authorized write or delivery owner without a host owner: may publish, reply,
  resolve, label, and control merge.
- Host-owned automation prompt: the host owns Git operations, publication,
  labels, thread decisions, and merge. Follow the job prompt; do not add
  interactive approval gates.
- Shared policy: state who delivers instead of only saying that the review is
  read-only.

## Limits

- One workstream across three repositories. Evidence is the applied prompt and
  policy changes plus prompt contract tests; no controlled comparison across
  multiple harnesses was run.
- The source verification did not include a live end-to-end run for every
  prompt variant.

# Supporting evidence: external release watch automation

## Observed setup (2026-12-22 to 2026-12-30)

- A session created a recurring automation with a model-free code action to
  watch a public model-hub collection for a future model drop. The initial
  interval was 8 hours. When the user later requested an hourly watcher, the
  existing trigger was changed to 1 hour instead of adding a second watcher.
- The code action fetched two endpoints on each run:
  - the scoped collection endpoint
    (`GET https://huggingface.co/api/collections/<owner>/<collection>`), which
    returned `items[]` entries with `id` and `type`. The collection contained
    both `model` and `paper` item types.
  - an organization model search
    (`GET https://huggingface.co/api/models?author=<owner>&search=<family>&limit=50`).
    Manual status checks also used a created-at sorted organization listing.
- The predicate combined both id lists, removed duplicates, and matched the
  target family name without case sensitivity and with optional separators.
  The no-match branch returned nothing.
- The automation stayed active and fired hourly. By 2026-12-28 it had 44 runs
  with no match. One run reported `late` after a service interruption, and
  later runs continued. Manual checks on several dates found the collection
  unchanged and no target model in the organization listing.
- The implementation target was a serving control plane that already had a
  prepublication model scaffold and a blocked activation issue. Checks also
  covered pinned and upstream engine repositories; neither registered the new
  model architecture. The blocked issue stayed blocked. This supports the
  dependency gate in the main entry.

## Failure evidence for session delivery targets

The automation inventory contained older one-shot and recurring prompt
automations that stored a session identifier as the send target. Several
showed `lastOutcome: failed` with output that the target session no longer
existed. Their prompt was not delivered, and the failed send did not commit
state or `done`. This is the evidence for the durable delivery-target rule.

## Verification limits

- The target release did not occur during the task. The live match branch, the
  `done: true` stop, and the handoff send were not exercised.
- The predicate was checked against the live collection item structure (model
  and paper entries) and the empty search response. A positive live match
  remains untested.
- Validation of this skill covered schema, frontmatter, writing policy, PII
  scan, and corpus integrity checks only.

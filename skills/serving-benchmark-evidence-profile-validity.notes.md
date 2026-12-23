# Notes: Serving Benchmark Evidence and Profile Validity

Supporting evidence for the measured-shape, A/B-attribution, execution-mode,
and capacity checks in the main entry. No host, model, account, job, or
organization identifiers.

## Measured shape (2026-12)

- A campaign requested a long input and 1,000 output tokens per request. The
  launch configuration recorded that request, so the configuration alone was
  not evidence of the workload.
- The result blocks recorded input text tokens at about one third to one half
  of the requested count per request, and output at about half of the
  requested count.
- The measured count changed with concurrency: at high concurrency the same
  campaign reported a lower input count per request than at low concurrency.
- The template harness renders each request through a template before
  tokenization. The requested dataset length is therefore not the measured
  text length, and a row is comparable only when the block reports the shape
  of the table.
- A separate run of the same campaign measured about half of the requested
  input at one concurrency level. The run was recorded as non-canonical and
  kept, not deleted.

## A/B attribution (2026-12)

- Two arms were compared on one shape. One arm was labelled as the replay-off
  arm, and its state script also removed the speculative-decoding flags. The
  published delta combined two engine changes, so it does not measure replay
  alone.
- The corrective rule: diff every engine flag in both arms before you name a
  cause. Label a delta that combines changes as a combined effect.

## Execution mode and capacity (2026-12)

- A serving A/B compared a production backend with an alternative fused-kernel
  backend. The alternative path cannot be captured in CUDA graphs because it
  uses a persistent kernel, session state, and a host-side epoch handshake.
- The plan first framed a graphs-on baseline against an eager candidate. The
  campaign instead ran both arms eager for a matched comparison. The published
  page states that the production baseline with graphs enabled was not
  measured, and it makes no production-parity claim from the eager pair.
- Both arms used the same memory fraction. The alternative arm booted with a
  materially smaller KV pool and a lower KV-derived concurrency cap, so the cap
  level ran fewer streams. The cause of the smaller pool was not isolated.
- The corrective rule: name the execution mode of both arms, state any
  unmeasured shipped mode, record each arm's boot KV pool and cap, and treat a
  cap row with unequal caps as a saturation comparison.

## Queue observation (2026-12)

- A long-context serving sweep at the offered concurrency recorded the same
  whole-cell waiting-queue maximum for every arm, one less than the offered
  concurrency, from a server metrics scrape over the full cell.
- An eligibility rule that required the whole-cell queue maximum to be zero
  rejected every arm, including arms whose capacity cap equaled the offered
  concurrency.
- Parsed server batch log lines split the populations. Capacity-clean arms
  reached the offered running concurrency with queue zero on every decode
  sample; the waiting queue reached its maximum during chunked-prefill
  admission. Capacity-capped controls queued during decode with a maximum
  below the offered concurrency.
- The corrective rule: split queue samples into prefill and decode phases, use
  decode-phase queue and achieved running concurrency as capacity evidence, and
  report prefill admission and warmup queue separately. Do not use a whole-cell
  maximum as a clean-capacity failure.

## Verification

- The canonical table kept only rows whose blocks matched its shape. The
  short-context rows moved to their own section, and that section states the
  measured counts, so a reader cannot compare them with the canonical table by
  mistake.
- The third audit page records the eager pair, the unmeasured graphs-on
  baseline, each arm's own cap, and the capacity difference. It does not
  attribute the cap-level delta to the backend alone.
- The fourth audit page records the phase split between prefill admission queue
  and decode queue, so the whole-cell maximum is not read as a clean-capacity
  failure or as proof of no queueing.

# Notes: Serving Benchmark Evidence and Profile Validity

Supporting evidence for the measured-shape and A/B-attribution checks in the
main entry. No host, model, account, job, or organization identifiers.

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

## Verification

- The canonical table kept only rows whose blocks matched its shape. The
  short-context rows moved to their own section, and that section states the
  measured counts, so a reader cannot compare them with the canonical table by
  mistake.

# Notes for generated-markdown-trailing-whitespace-normalization

## Evidence pattern

A generated report was committed in bulk through a pull-request workflow. Strict whitespace validation rejected the change because the emitter preserved trailing spaces from source-derived markdown. Normalizing at the final writer boundary and regenerating all affected committed artifacts removed the observed failure and matched the source content.

## Normalization rule

Use a line-wise strip at the final writer:

```python
text = "\n".join(line.rstrip() for line in text.splitlines()) + "\n"
```

Do not strip leading spaces, collapse quoted lines, or change content to make the check pass. Apply the strip once at the emitter, not only to the artifacts already reported by CI.

## Verification caution

`git diff --check` catches line-ending drift and trailing whitespace; markdown rules catch content issues. Validate both for the full changed set and regenerate rather than trusting a one-file fix. If CI contains pre-existing unrelated failures, report them separately with the head identity instead of labeling the changed set fully clean.

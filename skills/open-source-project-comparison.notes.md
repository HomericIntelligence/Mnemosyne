# Supporting evidence: open-source project comparison

Privacy-safe evidence summary from a read-only comparison:

- The API returned a nested `.github/README.md` through the default README route. Direct root `README.md` retrieval corrected the project scope.
- One repository was days old with a large star count and few contributors. The other was about a year old with many commits and few stars. Raw totals across these repositories did not measure maturity.
- The newer repository documented an open-core boundary and a section that lists where it is behind. The older repository documented a shared utility library and a repository automation pipeline.
- Validation commands for this change:
  - `uv run python scripts/validate_plugins.py`
  - `uv run python scripts/check_pii.py`
  - markdownlint CLI with `.markdownlint.yaml` when available.

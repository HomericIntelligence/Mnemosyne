# Derived Admission Partition Queue Budget — notes

## Evidence

A serving configuration change raised per-replica concurrency and admission
queue minimums across shared lane defaults, cluster overlays, and engine
recipes. Per-model router partitions were derived from a default partition and
changed only the per-replica capacity. Summing the rendered partitions showed
that raising the default partition queue multiplied its size by the number of
derived model partitions and exceeded the global queue budget. The policy-layer
validator summed only declared partitions; the router validates the full
rendered sum at startup.

A model that a production lane could load dynamically had no seeded per-lane
model default. Dynamic registration wrote a record without a per-replica
capacity, so that model fell back to the default partition cap. Adding a
zero-floor shared default and per-cluster overlays with the target capacity
made every context resolve the target concurrency and kept the partition queue
sum within the global budget.

Independent recipe changes landed during the work. Rebasing the change required
preserving both the new recipe flags and the raised concurrency, then
recomputing the launch-command digest and the generated operator reference.

## Limits

- No load test at the new concurrency was run. Memory and execution-envelope
  behavior at the new limit were not measured.
- The evidence is generalized: no source repository, model name, cluster name,
  file path, issue identifier, or operational metric is retained.
- The shared knowledge checkout branch was not synchronized; the delivery
  worktree uses the current remote default-branch commit and open pull
  requests were checked remotely.

## Validation for this entry

- `python3 scripts/validate_plugins.py`: pass.
- `python3 scripts/check_pii.py`: pass, no direct PII patterns found.
- Markdown structure follows the repository skill template and validator rules.

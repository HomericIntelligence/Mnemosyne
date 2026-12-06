# Notes: bounded-discovery-unbounded-reread-toctou

Supporting evidence for the main entry. Source details generalized; no organization, repository, or issue identifiers.

## Source case

A read-only CLI command projects a per-model serving recipe from per-model config records. Discovery reads each record under an explicit size cap (about 4 MiB, enforced by a config-tree reader that refuses larger files). The parse step then delegated to a shared loader that re-opened the path without any cap. The command's two source roots (a live deployment config tree and an installed seed copy) both reached the same uncapped loader.

## Reproduction (hostile swap)

Method: start the command against a valid discovered record; concurrently swap the record's path to an unbounded stream (`/dev/zero`); instrument resident set size.

- RSS grew from about 4 kB to 64 GB in about 25 seconds; the command never returned.
- An adversarial input matrix (deterministic, parametrized cases, one transcript per run, 87 matrix cases plus 9 focused runs) surfaced the defect as two TIMEOUT results before the instrumented run attributed it.
- A large static fixture does not expose the defect; only the swap between discovery and read does.

## Fix shape (merged)

1. The config-tree capture (already capped at discovery) is passed to the parser through an additive keyword-only parameter, so the tree leg never re-opens.
2. The seed leg reads once through a public bounded-read helper (a private capped-read function promoted and renamed); its second read was deleted.
3. Byte-exactness preserved: the `--cookbook`-style echo prints the captured text, so output equals the validated bytes.
4. A routing-guard test requires each resolver assignment to sit within a fixed line window of its parse call; the capture step was placed to keep that window, and the guard's accepted assignment pattern was extended in the same change with a comment citing the reason.

## Companion findings from the same probe (each has its own guidance or entry)

- Free-form config strings interpolated into generated scripts must be shell-quoted at every interpolation site; one unquoted site re-introduces the injection.
- Numeric fields crossing a typed boundary lose domain checks (a bool coerces to int before projection); check at the typed boundary and again at each projection choke point, and name the field in the refusal.
- Path arguments need a name-shaped guard (length and character class) before any join, which also closes traversal through fallback roots.
- Deeply nested structured input can escape an exception tuple that lists only I/O and parse errors; include recursion and memory errors or wrap at the command boundary.
- Echo hostile values with `repr` at display sinks so a newline cannot split the diagnostic panel.
- Locale-dependent text reads are a latent defect; fix the encoding at the shared reader when the bounded-read change touches it anyway.

## Verification evidence

- Before the fix: the swap reproduction grew memory without limit; the matrix produced TIMEOUT on the affected cases.
- After the fix: the same matrix cases end in typed refusals or complete with bounded memory; output byte-identity was checked for all rendered forms; the routing guard and the focused suites passed unchanged in shape.

---
name: code-quality-audit-principles
license: BSD-3-Clause
description: "Use design principles and behavior evidence to assess complexity, duplication, interfaces, test value, proposed audit artifacts, and semantic-preserving cleanup of generated source and fallback code."
category: tooling
date: 2026-07-25
version: "2.3.0"
user-invocable: false
verification: verified-ci
tags:
  - code-quality
  - repository-review
  - pull-request-review
  - kiss
  - yagni
  - tdd
  - dry
  - solid
  - modularity
  - pola
  - behavior-testing
  - cli-contracts
  - durable-artifacts
history-source: "https://github.com/HomericIntelligence/Mnemosyne/blob/1956c91d76867bc2e484eaf573a57051855186f8/skills/code-quality-audit-principles.history"
history-cleanup-date: "2026-09-20"
---

# Code Quality Decisions Through Development Principles

## Overview

| Field | Value |
| ------- | ------- |
| **Date** | 2026-07-25 |
| **Objective** | Apply seven development principles to both product changes and the review process, while adding only behavior-changing or directly useful repository artifacts. |
| **Outcome** | Replaced a report-generating audit recipe with an evidence-first decision method. Athena PR #9 implemented the policy, passed 110 tests with 92% branch coverage, passed every required CI check, and merged. |
| **Verification** | verified-ci |

## When to Use

Use this guidance when:

- reviewing a repository or pull request for unnecessary complexity, duplication, coupling, weak
  tests, surprising interfaces, or unclear module boundaries;
- deciding whether a finding warrants code, a computable regression test, documentation, a tracking
  issue, or no new artifact;
- planning a fix whose proposed scaffolding, compatibility layer, registry, report, or generator may
  cost more to maintain than the product change;
- evaluating a test that asserts prose, headings, counts, snapshots, timing, network state, or an
  implementation detail instead of the behavior that failed.
- reviewing a CLI `--help` regression test that must preserve argument grammar without freezing the
  surrounding explanatory prose; or
- assessing a reported pattern in a code-generation template, exception handler, fallback accessor,
  or sub-process status result and preserving its runtime contract during cleanup.

Use the repository's `repo-review` or `pr-review` workflow for audit coverage, evidence collection,
grading, and verdicts. This lesson supplies decision rules; it does not duplicate those review
rubrics.

## Verified Workflow

### Quick Reference

1. Identify the current requirement, affected consumer, and executable failure.
2. Use the relevant design principles to choose a proportionate remedy.
3. Add an artifact only when it directly implements, verifies, distributes, operates, secures, or
   explains the current product.
4. Prefer a focused regression test for executable defects, then make the smallest useful repair.
5. Select checks that address the changed behavior and applicable repository constraints.
6. Report evidence in the review or PR. Create another persistent artifact only when a demonstrated
   consumer or explicit repository policy requires it.
7. Establish the execution form of each flagged construct before measuring or suppressing it.
8. Identify the contract each change must preserve: results, fallback order, and failure boundaries, not
   only the existing syntax.

### 1. Establish evidence before scoring

Read repository policy, linked requirements, affected code, public contracts, tests, packaging, and
CI configuration. Treat file size, coverage, nesting, and duplication metrics as investigation
signals, not universal pass/fail thresholds. A finding needs a concrete consumer impact, violated
contract, demonstrated risk, or failed executable check.

Do not hide an executable failure behind a grade average. Conversely, do not manufacture work from
an arbitrary metric when the code remains simple, tested, and unsurprising in its actual context.

### 2. Apply the seven principles to the remedy

| Principle | Decision rule |
| --------- | ------------- |
| KISS | Prefer the smallest design that satisfies the demonstrated requirement. Reject scaffolding whose only justification is possible future work. |
| YAGNI | Do not add compatibility layers, generators, registries, reports, extension points, or configuration without a current consumer. |
| TDD | For executable behavior, first reproduce the defect with a focused failing test, make it pass minimally, then refactor under the test. |
| DRY | Keep one authority for each rule or data set. Remove duplicated logic and manually synchronized representations when a single source works. |
| SOLID | Keep responsibilities cohesive, extend through stable seams when extension is required, preserve substitutability, expose focused interfaces, and inject unstable dependencies at boundaries. |
| Modularity | Give independent modules explicit inputs, outputs, ownership, and tests; avoid ambient state and hidden working-directory contracts. |
| POLA | Make defaults, names, failures, side effects, and authority boundaries match a reasonable user's expectations. Fail closed when safety or identity is ambiguous. |

These principles guide the review process too. A quality audit should not create the complexity,
duplication, speculative machinery, or surprising side effects it criticizes.

### 3. Evaluate the value of an artifact

When a new artifact adds maintenance work, consider:

1. Which current product or contributor workflow consumes this artifact?
2. Who or what keeps it correct when the underlying behavior changes?

Add the artifact only when it directly implements, verifies, distributes, operates, secures, or
explains the current product. Prefer an existing repository surface over a parallel representation.

Do not create these by default:

- generated or periodic audit reports;
- manually maintained changelogs when release policy does not require one;
- duplicated or dynamic registries, catalogs, indexes, inventories, or count summaries;
- generated documentation without an existing supported generation pipeline and consumer;
- inline known-issue comments that merely repeat a tracking issue;
- unrelated cleanup files bundled with the requested change.

A repository may legitimately require one of these artifacts. In that case, cite the existing
consumer and update mechanism rather than inferring a generic best practice.

### 4. Test behavior and executable contracts

For a code or automation defect, a regression test is useful when it detects the defect and passes
after the repair. Where practical, observe both outcomes. Assert computable outcomes such as return values, state transitions, parsed
data, exit status, security boundaries, archive membership, schema validity, or filesystem effects.

For CLI help, distinguish public argument grammar from editorial explanation. A stable, copyable
grammar token that a user must supply, such as `--package NAME=VERSION`, is part of the executable
interface. Exercise the real command with `--help`, assert a successful exit, and assert that token.
Do not also pin its rationale or descriptive sentence; rephrasing it does not change the accepted
input contract.

Do not add tests that freeze:

- documentation sentences, headings, paragraphs, word counts, or snapshots;
- README or policy wording used only as prose;
- manually repeated counts or catalog contents;
- private implementation details that are not part of an executable contract;
- real time, external network availability, nondeterministic ordering, or host-specific state when
  a deterministic boundary can be injected.

Use existing Markdown lint and link checks for documentation syntax. A documentation-only change
does not justify a new test harness. Structured documentation may be tested only when a real tool
consumes it as executable data; test the parser or schema contract, not editorial wording.

### 5. Verify proportionally and report in place

Prefer focused regression checks first. Add suite, lint, type, packaging, or CI checks according to
the affected contracts and repository requirements. Record exact commands,
results, revision, and any authorized deferral in the PR or review response.

Create a GitHub issue only for genuinely deferred work that needs ownership and only when the user or
repository workflow authorizes that external write. Do not create an issue for every observation.
Do not create a separate audit document merely to restate the review.

### 6. Prove semantic preservation for generated code and fallbacks

A syntactic match is not a behavior verdict. Before repairing or suppressing a finding, identify the
owner of the construct and the result that a consumer observes. Apply these distinctions to the same
small example when a large metric or broad complaint would otherwise conceal them.

**Separate the execution forms.** A multiline string can contain generated code. Its nested
functions are not host functions. Measure host structure from its AST. Parse and, when safe, exercise
the rendered second-stage program separately. A scanner may compute the rest of the template as one
function body; that does not prove a real function needs decomposition. Suppress a demonstrated parser
limitation only for the matching rule and scope, with the reason recorded. Do not extend that exception
to the host module, to a threshold for every similar file, or to structurally relevant findings in the
generated program.

**Distinguish unknown from successful.** An unobservable process exit, an incomplete identity lookup, an
unavailable measurement, and an empty result are different outcomes from completed success. Keep the
meaning of a running sentinel distinct from a concluded-but-unknown result. Return a documented failure
or indeterminate result and preserve its cause instead of manufacturing success. Normal retries can
continue when a future result is pending; a concluded result cannot be inferred from absence alone.
Useful states to name separately are:

| Condition | Evidence to preserve | Result to avoid |
| --------- | -------------------- | --------------- |
| The process is still running | A liveness probe, not an exit code | Treating it as exited or successful |
| The process ended, but exit status is unavailable | A failed reaping probe and established absence | Returning `0` as if success were observed |
| A collection was enumerated only partially | A storage or lookup failure and an incomplete set | Claiming the incomplete set is complete |
| Optional work failed after starting safely | A caught exception whose class and permitted output are already recorded | Hiding the cause in deleted diagnostics, or starting a required component afterward by force |

When optional recovery fails, retain a warning whose output already reaches the intended operator. Do
not append undifferentiated logging to every cleanup path. When it is a genuine fault, surface the
captured cause through the existing typed rejection or error record rather than replacing a partial
result with a plausible value. This is different from a deliberate fail-open, wait, retry, or diagnostic
boundary that the endpoint contract requires.

**Preserve nested fallback semantics.** Check presence, nullness, empty containers, legal falsy values,
wrong types, and evaluation order separately. They are not one "optional" category.

| Input or operation | Meaning that must not change |
| ------------------ | ---------------------------- |
| A missing outer mapping | An availability default, *only if* the contract defines one |
| A present null marker | An intentional null value, not always an absent mapping |
| An empty mapping or list | A shaped value, not missing content |
| `False`, `0`, or an empty string | Explicit values with type and meaning; they are not interchangeable |
| Object of the wrong type | A shape error, normally at the same boundary and with the same exception class |
| A chained accessor | Its precise short-circuit behavior before a later condition or transformation |

Appending a named intermediate accessor is useful only when the selected fallback is identical.
`get(field, {})` constructs a value; it does not promise that a present value has that shape, nor that a
wrong type should yield the same default. A later guard must not turn a shape error into a less severe
fallback, suppress an exception, or silently replace a required record. If a conditional digest or
version check precedes member access, retain its order: an equal comparison and a mismatched comparison
can legitimately take different error paths. Serialize restores explicitly when type and object identity
matter.

**Separate artifact identity from semantic equivalence.** A digest binds exact content, not equivalence
after comment-only edits. An intended comment change can both change the digest and keep operational
code unchanged. Do not force an old digest onto new emitted bytes. For generated code, use an actual
parse or execution together with an ordered token comparison that ignores only explicitly allowed
non-executable tokens. Do not ignore indentation-sensitive tokens, docstrings, or structured text by
default. Fresh emissions get their new digest. An existing deployment keeps its already-staged artifact
and identity. If a new emission is staged, name whether its identity is freshly computed or inherited
from an existing record, and test that lifecycle explicitly.

Generated schemas and other checked-in outputs are different inputs. A docstring can be a public schema
property consumed by a generator even when it has no runtime effect. If source metadata defines an
exported artifact, regenerate it and run the producer's freshness check. Do not replace generated text
by hand, and do not infer binary identity from source-token equivalence. See
[generated-artifacts-stale-after-input-change-pinned-regeneration](generated-artifacts-stale-after-input-change-pinned-regeneration.md).

**Classify each cleanup before rewriting.** For every reported construct, record (a) the executing
owner, (b) its observable outcome and error boundary, (c) the required or optional state transition,
and (d) how a caller or older reader sees it. Correct an actual bug primarily by changing the code,
rather than by teaching the detector to ignore it. Preserve a correct idiom with explicit resume,
retry, claim-collision, parser-fallback, or best-effort cleanup semantics and add a narrowly scoped
reasoned suppression. Use a repository-wide exclusion only when every hit has the same established
reason and tool limitation. A temporary linting tool's later release may resolve its false positive;
reassess the suppression when that version is adopted.

**Prove the contract at the decisive boundary.** Test the observable result, not just the exam score,
message text, or annotation label. Preserve valid inputs and current failure classes as characterization
where the current code is correct. A new regression for a real bug should fail on the current code for
that bug, then pass after the minimal correction. A behavior-preserving rewrite uses existing
characterization, not an invented failure. Include discriminating negative paths: missing versus null,
empty versus wrong type, and an early validation failure versus a later accessor failure. The
[testing-non-vacuous-regression-guards-behavior-unchanged](testing-non-vacuous-regression-guards-behavior-unchanged.md)
entry explains non-vacuity. The
[tolerant-reader-cross-version-records](tolerant-reader-cross-version-records.md) entry separately
specifies path-level and additive record compatibility; do not treat tolerant parsing as permission to
change nullability, value types, shape, or evaluation order.

Likewise, prove that the ownership of an import lies in the execution environment. A generated helper
may require a dependency provided by a runtime image, not by the host package manifest. Document that
provider and use the scanner's narrowly scoped runtime-provided import allowlist only for it. Do not
remove a necessary dependency, add it to the wrong host, or turn a best-effort warm-up failure into a
mandatory launch refusal.

No finding is fixed by deleting an assertion merely because another upstream check masks it. Preserve
the decision point where the state changes, and give each relevant source branch a failure-defined or
success-defined result. For a lifecycle or availability policy, use the owning contract rather than a
new blanket refusal. In particular, fall back to a degraded or optional outcome only where the owner
permits it; an early safe action does not excuse fabricating a successful outcome.

## Failed Attempts

| Attempt | What Was Tried | Why It Failed | Lesson Learned |
| ------- | -------------- | ------------- | -------------- |
| Mandatory audit artifacts | Required every audit to generate a dated report, inline known-issue comments, many issues, and recurring rating updates | The artifacts had no guaranteed consumer, duplicated live evidence, created maintenance work, and violated KISS and YAGNI | Keep findings in the review or PR unless an existing workflow explicitly requires another durable artifact |
| Prose-string regression tests | Tested documentation wording, headings, counts, and snapshots to prevent drift | Editorial changes broke tests without changing executable behavior, while the tests still could not prove the product contract | Test computable behavior or a real parser/schema contract; lint prose with existing documentation checks |
| CLI help test asserted explanatory copy | Checked both a required argument grammar token and its descriptive sentence | An editorial rewording would fail the test even though the accepted CLI input remained unchanged | Assert successful `--help` execution and only the grammar token users must supply |
| Universal numeric thresholds | Treated file length, function length, nesting, and coverage percentages as correctness grades | Context-free thresholds produced false positives and encouraged metric gaming | Use metrics to locate risk, then require repository-specific impact and evidence |
| Speculative infrastructure | Added generators, registries, compatibility layers, and abstraction seams for hypothetical consumers | The extra machinery increased coupling and update burden before any requirement existed | Add the simplest current solution and extend only when a real consumer appears |
| Issue per observation | Filed external work items for every review note | This created noise, fragmented ownership, and expanded scope without authority | Fix in scope, report non-actionable context, and track only explicitly authorized deferrals |
| Text-based measurement | Counted a generated function body through the end of its multiline string, then prepared a large refactor | The host AST and the rendered program have different structures; raw text is not proof of oversized production logic | Parse the host and rendered forms independently. Limit parser suppressions to the exact false condition, rather than discarding structural findings |
| Semantic replacement for binary identity | Claimed that a generated artifact was unchanged because comment-only code edits left the rendered program equivalent | Its content digest still changed, while older deployments continued using previously staged bytes | Track both semantics and digest. New emissions get a new digest; older deployments keep their own artifact identity where their lifecycle requires it |
| Truthiness as absence | Generalized `get(field, default) or other_default` without separating missing, empty, null, wrong-type, or deliberately falsy inputs | That normalization silently turned meaningful values into defaults or fallback records and hid malformed data | Bind each shape to its old result and error behavior. Do not turn `null`, `[]`, `{}`, `False`, or `0` into one implicit default if those values have meaning |
| Ignore-the-exception cleanup | Suppressed every caught error to quiet findings or removed every optional recovery boundary | An unknown result became success, partial state looked authoritative, and previously diagnosable optional work became silent | Preserve expected recovery and `result-unknown` outcomes explicitly. Repair genuine swallowed faults with a typed error or bounded failure, using the existing error policy, then prove both success and failure paths |
| Over-broad suppression | Disabled all findings for a construct that had only one demonstrated parser or rule limitation | The suppression also concealed real bugs elsewhere in the same module | Bind suppression to a rule and demonstrated cause at the narrowest useful scope, then rescan every hit after the supported change |
| Treating documentation as behavior-free | Changed embedded public metadata without regenerating its artifact | The consumer schema drifted even though runtime tests stayed green | Regenerate and validate the artifact. Semantic checks do not replace a byte-freshness gate |
| Handler types inferred from class family | Reused a catch-all or typed rejection merely because errors had names such as “parse failed” or “path unreadable” | The message or family failed to identify whether a branch was expected, recoverable, partial, or fatal | Classify cause and expected outcome, then retain any existing recovery boundary with its original operator-visible evidence. Use tests to cover the guarded split rather than invented universal remapping |

## Results & Parameters

### Artifact decision matrix

| Proposed change | Default decision | Evidence that can justify it |
| --------------- | ---------------- | ---------------------------- |
| Focused behavior test | Add for an executable defect | Demonstrated RED before the fix and GREEN after it |
| CLI `--help` regression | Assert successful help and copyable argument grammar only | The grammar token is part of the public input contract; explanatory copy is not |
| Documentation edit | Edit the existing canonical page | Current user or contributor need; existing lint/link checks pass |
| New documentation test | Reject | Only justified when a real parser consumes structured data; test its schema, not prose |
| Audit report file | Reject | Existing repository policy names a consumer, owner, location, and update lifecycle |
| Changelog entry | Reject unless required | Release tooling or documented release policy consumes it |
| Registry, catalog, or generated index | Reject unless required | A current runtime or contributor workflow consumes one authority with an automated update path |
| Tracking issue | Use existing authorization; ask only if it is missing | Deferred actionable work needs ownership and external-write authority |

### Semantic-preservation checklist

- Report the execution layer of each claimed defect: host function, generated function, initialization
  helper, deferred callback, persisted record, or runtime-owned optional import.
- Store outcomes with explicit status and meaning: running, completed successfully, completed with
  unknown result within the permitted failure family, degraded, or stopped intentionally.
- Keep nullness, empty structures, and falsy values with explicit meaning distinguished in persisted
  form, not
  just in a truthiness expression.
- Prove short-circuit and error paths separately. A malformed outer object can error before a digest
  or version comparison; a malformed nested record can error only after a matching comparison.
- Compare generated code semantically and artifacts bytewise according to their distinct contracts.
  A changed digest is expected when intentional comments or docstrings change, but older live nodes
  continue consuming their previously staged artifact rather than silently adopting a new identity.
- Apply narrow source-specific suppressions only to demonstrated detector limitations or deliberate
  styles with local proof. Do not teach an analyzer that every nested fallback, broad catch, or
  generated function is safe.
- Use focused observable checks for bugs, unchanged characterization behavior for valid rewrites, and
  regression tests for decisions that are user-visible or load-bearing through old/new readers.


### Evidence recorded from the verified implementation

| Evidence | Result |
| -------- | ------ |
| Focused and full tests | 110 of 110 passed |
| Aggregate branch coverage | 92% |
| Per-executable coverage floor | Every executable script at or above 80% |
| Static and distribution gates | Ruff, formatting, strict mypy, plugin validation, packaging, workflow schema, and Markdown lint passed |
| Required CI | All jobs and the aggregate required-check gate passed on Athena PR #9 head `69e806f` |
| Delivery | Athena PR #9 merged as `9a03d9f` |
| CLI help contract clarification | Inference360 PR #463 retained `--package NAME=VERSION`, removed editorial-copy assertion, and passed focused checks plus all required CI on head `6caab24` |

## Verified On

| Project | Context | Details |
| ------- | ------- | ------- |
| Athena | PR #9, merged 2026-07-15 | Review skills and development policy adopted the seven principles, prohibited brittle prose tests and maintenance-only artifacts, and passed the complete local and required CI gates. |
| Inference360 | PR #463, reviewed 2026-07-25 | The SGLang builder's help contract retained the exact package grammar while its test stopped freezing explanatory wording; focused checks and required CI passed on the reviewed head. |

## References

- [Athena PR #9](https://github.com/HomericIntelligence/Athena/pull/9)
- [Athena development policy](https://github.com/HomericIntelligence/Athena/blob/main/docs/policies/development.md)
- [Inference360 PR #463](https://github.com/LLM360/Inference360/pull/463)
- [Generated artifact regeneration](generated-artifacts-stale-after-input-change-pinned-regeneration.md)
- [Tolerant cross-version records](tolerant-reader-cross-version-records.md)
- [Non-vacuous regression guards](testing-non-vacuous-regression-guards-behavior-unchanged.md)
- [Runtime component checks degrade rather than stop](runtime-component-checks-degrade-not-stop.md)

# Notes: Semantic-preservation evidence for audit and cleanup

These notes support [Code Quality Decisions
Through Development Principles](code-quality-audit-principles.md), version 2.3.0. They describe evidence
that motivated the added decision rules. Project, organization, repository, internal path, issue, host,
secret, and individual identifiers are excluded. Names of public tools and general programming
constructs remain only where their behavior matters.

## Provenance and limits

A large Python service and associated generated artifacts were audited against their own review
instrument and behavior suite rather than accepted metric totals. A principal scan and a later detector
release were read separately; a later release did not remove every structural false positive. Findings,
execution paths, error semantics, generated-code identity, and persisted shapes were then examined
individually. Many independent plans and review lanes explicitly required non-deleting rationalization
for valid constructs and causes for every suppression. Multiple reviewed and accepted merged changes
followed. This is local verification of those cases, not a claim that any repository is defect-free or
that a live older deployment ran during validation.

The source draft never became an unbounded exception allowlist. A narrowly scoped configuration
excluded only demonstrated detector limits, and the remaining structural findings stayed owned by a
separate modularization effort. No result supports a universal ban on long functions, generic catches,
optional dependencies, nested accessors, or compatibility adapters.

## 1. A generated string is not its host function

A lint result reported very large functions throughout a multiline string that renders a second-stage
program. The result assigned those functions the suffix of their enclosing template. Host-language AST
inspection located few real functions there; render-time inspection found many short second-stage
functions. The right response was targeted proof of a parser limitation, not a refactor of dozens of
small functions. The scope did not suppress genuine long functions in the host or in the generated
second stage.

**Decision value:** calculate measurements for the execution form that owns a metric. Do not infer
host structure from source strings. Parsing alone cannot establish whether an imported optional
submodule exists: discover which runtime owns the import before treating a manifest mismatch as a
hallucination. A dependency inside a generated engine image may be optional for one warm stage, while
its start-time import elsewhere remains required.

## 2. Artifact equivalence and artifact identity are different contracts

Renderers emitted source whose comments were edited for hygiene but whose operative grammar retained
the same token sequence when only explicitly non-executable token classes were excluded. In the
rendered bootstraps, these checks included actual compilation and execution suites rather than a test
that merely compared strings or SHA-256 labels.

After those edits, the artifacts' digests changed because digests operate over all bytes, comments
included. Deployed processes retained their already-staged bytes while fresh submissions received the
current emission. Existing registration identity could remain stable for a revival controlled by its
stored fingerprint even though the generation-producing code had not remained byte-identical. This is
not blanket permission to claim every edit is compatible: docstrings and structured metadata can be
runtime-visible or generator inputs.

**Decision value:** preserve both explicit contracts. Use compilation and behavioral tests for current
execution, token-level comparison for the specific intended source-only equivalence, and identity rules
for new versus already-deployed artifacts. If code generates a public schema, regenerate it when
metadata changes and run the source producer's freshness gate; a comment that is non-executable in one
context can be a meaningful metadata input in another.

## 3. Unknown is not a successful terminal result

An adopted child process that could no longer be waited for also produced no process at the liveness
probe. Returning a successful code allowed a normal exit path to report an outcome no observer had
established. The counterexample split these states instead of collapsing them:

- a running sentinel remained appropriate only while liveness was observable;
- a normal or signaled real wait status retained its original meaning;
- absence after a failed reaping probe produced a documented generic failure, not successful exit.

**Decision value:** model "running" and "ended with unknown outcome" separately. A generic permitted
failure category need not be the final actual exit status of the child. Do not fabricate the exact
lowest-level code as though it were known.

A related collection lookup accepted partial enumeration and returned the partial set as complete. The
appropriate repair propagated the lookup failure through the existing typed refusal with its original
cause. Unlike a recoverable optional warm-up or cleanup, the incomplete set was not an acceptable output
for a strict admission check. The same distinction applies to end-of-input completeness versus empty
or unavailable data: no intelligent default substitutes for evidence.

## 4. Expected recoveries and genuine swallowed failures are different

The reviewed exception cases included expected existence probes, claim collisions, parser fallbacks,
and best-effort cleanup for which specific errors select the intended next branch. Elsewhere, optional
work reported its exception class or warning before continuing with independently safe work. These
patterns justify narrow explanatory exceptions instead of unconditional recovery rewrites or blanket
logger introduction. An optional warm-up that intentionally tolerates remote processor import or
injection failure was permitted to fall back to the owner's normal processor loading; it was not made a
required startup refusal.

By contrast, a preflight path caught every exception from a completion probe and moved to another
precheck. This hid the unexpected underlying failure that a second identical probe surfaced later on
the execution path. The smallest repair narrowed the branch to the documented expected refusal type
while preserving unexpected error propagation. A regression test covered both the expected refusal's
continued behavior and the single unexpected error's immediate effect, including that no step ran and
no ledger was created.

**Decision value:** suppressing all broad catches is as incorrect as allowing every one. Validate what
must happen for the allowed failure, and whether subsequent attempts can mask the first cause. Do not
remove a documented recovery, retry, or degraded-mode boundary to hide an unknown outcome. Its state
must preserve observability of that uncertainty. An optional warm-up can still yield initialization to
the established owner rather than force a new startup refusal. A component can reject one query
without being stopped.

## 5. Fallbacks retain nullability, type, and order

The shape examples most relevant to the lessons had four independent cases, not one optional case:

1. An absent intermediate container used a documented availability fallback.
2. A present null or a present empty map was still data, not fallback absence.
3. A present-but-wrong collection hit the previous attribute or nested failure at the same evaluation
   stage instead of quietly receiving a new fallback map.
4. False, zero, and empty containers or strings persisted as their declared non-null JSON types, not
   through a truthiness lens.

Digest-aware access on a runner also separated class and order. Its outer record's accessor executed
before comparing identities for one malformed type. A nested accessor belonged behind the old matching
or mismatching conditions: one branch raised a nested shape error and the other returned the declared
typed rejection. A proposed "simpler" accessor could not exchange those outcomes without changing the
contract. Analyzers cannot validate all those cases solely by reading a getter chain.

**Decision value:** inspect each intermediate level and its rightward conditions without assuming they
share error behavior. Use explicit names and guards that make an existing decision legible. Reject a
helper or abstraction that makes behavior more regular than the input or consumer contracts permit.
Tolerant input for old/new reader versions concerns record projection and unknown top-level names, not
permission to rewrite values, missing sections, or bad types.

## 6. Verification strengths and non-vacuity

The proof used three forms appropriately:

- **Characterization:** already-correct paths remained green when their code shape moved without an
  intended semantic change. That is necessary evidence for preservation, not a reason to invent a RED
  test or weaken an assertion.
- **Regression discovery:** demonstrated defects first failed for the intended cause and then passed
  at the corrected boundary. This applies to unknown-process outcome, swallowed probe errors, wrong
  data-shape handling, and the preflight retry. It is not evidence that each other reported pattern
  had the same fault.
- **Identity and freshness:** AST and token-structure checks separated host and generated code, while
  byte comparisons showed intentional checksum changes. Generator-owned metadata still regenerated.

A case is convincingly validated only through the boundary that chooses its findings. The audit used
focused test suites with real contracts, relevant full pipeline checks, and doctored data where needed
for cross-version behavior. It did not run live old-generation binaries, a real package-manager
comparison for optional image imports, or a claim that a slower-size score became zero.

## Cautions retained

- Limit proof to the analyzed input shapes, current dependencies, and actual readers. The previous
  record writers/readers examples establish persistence decisions, not production rollout completion.
- A document must survive fixture-style structural scan settings without changing meanings merely to
  make a checker quieter. Narrow suppression records still cite a reason.
- A later tool release can silence unrelated strings while keeping structural metrics erroneous.
  Re-evaluate coverage and rule versions independently.
- The lesson is not authority to add a unifying resolver or flatten nested statuses when there is one
  meaning per exception family, projection branch, or serialization shape. Preserve those stable
  differences before consolidating duplication.
- Generalized support for per-file rule overrides belongs to analyzer configuration only after a
  precise detector-limitation proof. An actual behavior improvement should not be replaced by a rule
  exemption unless it is deliberate and still independently checked.

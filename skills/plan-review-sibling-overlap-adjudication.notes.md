# Notes: plan-review-sibling-overlap-adjudication

Supporting evidence for the main entry. One independent plan-review session, two same-wave
plans, one common base commit.

## Case measurements (generalized)

Two plans were bound to one base commit:

- Plan A scope: three paths (a read model, a renderer and route module, and its test module).
  Edit regions: a renderer function signature, a row filter line, a card-render block, a CSS
  rule block, and a route body that runs two queries and wires a map into the renderer.
- Plan B scope: the same renderer and route module and the same test module. It consolidates
  navigation construction across several pages, including one navigation block inside the
  shared renderer function.
- Closest separation: the route body of Plan A starts 4 lines after a navigation block that
  Plan B replaces in a different route. The regions are non-adjacent, so either landing order
  auto-merges.
- Shared-function separation: the card-render block ends 159 lines before the navigation block
  inside the same renderer function.
- Shared test module: Plan A edits four existing tests and adds new presentation tests. Plan B
  adds parameterized renderer and route tests and states that the existing route test stays
  green without edits. Plan A's edit to that route test changes query-shape fixtures and keeps
  the pill and cache-header assertions that Plan B relies on.
- Compatibility controls: Plan A's new renderer parameter is keyword-only with a default, so
  Plan B's renderer test calls stay valid. Plan A's new informational cards add no links, so
  Plan B's destination link-set assertions see the same set.
- Epic order: Plan A is in an earlier wave than Plan B. Neither plan named the other.
- Finding recorded: minor severity, suggestion disposition, non-blocking. The plan should name
  the sibling and the order in one sentence.

## Why the suggestion was not required

The epic plan already recorded the wave order. The edit regions merged cleanly in either
order. No shared assertion was lost. The traceability gap had no unsafe consequence, so the
severity stayed non-blocking.

## Boundary

This entry covers issue-plan review before implementation. For two open pull requests whose
changes may be mutually exclusive, use `sibling-pr-mutually-exclusive-design-conflict`. For a
capstone plan that consumes unmerged sibling interfaces, use
`planning-cross-pr-interface-dependency`. For the evidence check of cited lines at base, use
`audit-remediation-verify-evidence-before-planning`.

# Notes: Parse-Boundary Default Defeats Handler Derivation

Privacy-safe supporting evidence for
[parse-boundary-default-defeats-handler-derivation](parse-boundary-default-defeats-handler-derivation.md).

## Source shape

- Implementation session and follow-up fix for one administrative command
  option in a private service repository.
- The change replaced a literal default value with a derived default: a
  boolean request flag selects between two class-specific default values when
  the option is omitted. An explicit option value stays an override.
- The command is sent through a shared typed command model. A parser validates
  the model, and a dispatcher builds the handler call from every model field.

## Observed sequence

1. The first change set the command option default to null and added the
   derived default to the handler. The caller also resolved the concrete value
   before it built the typed command because the shared model field was a
   required string that rejected null.
2. Review found that the shared typed model still gave the field the legacy
   literal default. A command that omitted the option therefore arrived at the
   handler with an explicit literal value, and the derived default never
   applied.
3. The follow-up commit changed the shared model field to optional with a null
   default. An explicit value still passes through as an override.
4. Parse-level contract tests then asserted that an omitted field parses to
   null and that an explicit value stays intact. Command-level tests asserted
   the derived default for an omitted option and the override for an explicit
   value.

## Verification evidence

- Handler-level and command-level unit tests passed locally for the derived
  default and the explicit override.
- Parse-level contract tests passed locally for the omitted and explicit
  cases.
- The follow-up fix merged with the same change.

## Limits

- verified-local: hosted CI for the cited change was not observed in this
  session.
- The two analyzed rejected alternatives in the main file were reasoned from
  the model type and the dispatcher code. They were not executed as mutations.

# Inline comment body Markdown parity - supporting evidence

## Source context

A terminal pull-request review delivery prepared a review carrier with a visible
content section, an anchor annex, and an inline comment batch. The carrier and the
visible content parsed clean. Carrier extraction succeeded and returned the expected
state digest. The inline comment batch was then handed to the delivery helper.

## Observed failure

The delivery helper rejected the batch during pre-publication validation with:

```text
The Athena review-finding marker is inside an open Markdown block.
```

The rejection names the marker, but the cause was earlier in two bodies. Three comment
bodies contained a generic angle-bracket placeholder, such as a user-home segment or a
session-file name. The Markdown validator read each placeholder as an unclosed inline
HTML tag. Because the block stayed open, the finding marker that followed was not a
top-level line.

## Repair

1. Re-parsed each body with the helper's own validator in isolation. One body passed
   and two failed, which localized the defect.
2. Wrapped each placeholder in inline code spans.
3. Re-parsed every body. All passed.
4. Rebuilt only the comment list. The state envelope, the visible content, the finding
   identifiers, the finding locations, and every digest stayed unchanged.
5. Retried delivery. It succeeded.

The failed attempt made no forge mutation. The forge showed zero reviews and zero
inline comments between attempts.

## Isolated parser behavior

| Body | Result |
| ------ | ------ |
| `See /home/<user> for details.` | Rejected: open HTML block |
| ``See `/home/<user>` for details.`` | Accepted |
| `Example:` followed by an unclosed triple-backtick fence | Rejected: open code fence |
| The same example with a closed fence | Accepted |

## Prevention

Run the per-body parse check as a gate before publication. It costs one local process
and no forge write. It also catches the marker-inside-block class before the helper
reports it.

Do not infer body validity from a carrier extraction. The carrier parser, the visible
content parser, and the inline body validator are separate call sites. Keep them
separate in your checks too. Call the helper's function rather than reimplementing the
rule.

## Issue-plan visible-content rejection (second source)

### Source context

An issue-plan preparation helper validated the visible plan content with the same
strict Markdown parser before it built the comment operation. The content was
long-form Markdown with inline code spans on most lines, including inline HTML
examples wrapped in code spans.

### Observed failure

One bullet wrote a date placeholder with angle brackets. The parser read the
placeholder as an unfinished inline HTML tag. The full-body check rejected the
content before preparation with:

```text
The Markdown body has ambiguous HTML and code-delimiter precedence.
```

Preparation exited with code 1. No operation was prepared and no forge write
occurred. The message named no line.

### Localization

A line-level static scan (balanced backtick count per line, HTML start before the
first backtick on a line) found no defect, because the trigger crosses lines. Feeding
line prefixes to the same preparation command isolated the defect: the first
rejecting prefix ended at the placeholder line. At that prefix the message was
different:

```text
The Markdown body contains an open HTML block.
```

The message changes because the placeholder leaves an unfinished tag; a code
delimiter on a later line then trips the precedence guard. Both messages have the
same cause and the same repair.

### Repair

Wrapped the placeholder in inline code spans. Preparation then returned a ready
result. The visible-content digest changed once, before publication, as the intended
result of the content edit.

### Minimal trigger table

| Body | Result |
| ------ | ------ |
| `Recorded on <YYYY-MM-DD>.` | Rejected: open HTML block |
| `Recorded on <YYYY-MM-DD>.` followed by a line with a code span | Rejected: ambiguous HTML and code-delimiter precedence |
| `Use \`code\` and record on <YYYY-MM-DD>.` | Rejected: open HTML block (the code span is before the placeholder) |
| `Recorded on <YYYY-MM-DD>. Use \`code\`.` | Rejected: ambiguous HTML and code-delimiter precedence |
| ``Recorded on `YYYY-MM-DD`.`` | Accepted |

The trigger rules were re-checked with the current parser: an unfinished tag before a
later or same-line code delimiter gives the precedence message; an unfinished tag with
no following code delimiter gives the open-block message; a leading code span does not
change the open-block message.

### Pre-carrier edit boundary

The issue-plan visible-content rejection occurs before any carrier, state envelope, or
digest binds the draft. A separate session hit the open HTML block message on draft
review content that held two angle-bracket placeholders: a path segment and a prose
phrase. Replacing both placeholders with prose and running the same prepare step
again returned a ready operation with no forge write between attempts.

Apply the "keep the visible content unchanged" rule only after a carrier or a
prepared operation exists. Before that point, editing the draft visible content is the
repair, and the resulting visible-content digest reflects the intended pre-publication
edit.

## Issue-plan review visible content (third source)

### Source context

A review of an issue plan prepared the review visible content with the issue-exchange
`prepare-review` command. The content quoted a branch-name pattern with a bare
angle-bracket placeholder in one bullet. Placeholders elsewhere in the plan prose used
inline code spans and passed.

### Observed failure

`prepare-review` exited 1 before it returned an operation with:

```text
The Markdown body contains an open HTML block.
```

No carrier was rendered and no forge write occurred.

### Repair

Wrapped the placeholder in inline code spans and repeated the prepare against the same
snapshot. The snapshot, the requirements digest, and the precondition were unchanged.
The command returned a ready operation. The review body then published and verified
with no identity drift.

### Pre-check

Call `top_level_markdown_lines(request["content"], require_closed=True)` on the prepare
request JSON before you submit it. The same check covers the plan visible content in
`prepare-plan` and the review visible content in `prepare-review`.

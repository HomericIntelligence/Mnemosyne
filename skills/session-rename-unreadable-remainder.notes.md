# Notes: Session Rename With an Unreadable Remainder

Companion evidence for
[session-rename-unreadable-remainder](session-rename-unreadable-remainder.md).
Incident reconstruction and verification limits. Every rule the skill needs
for operation lives in the main file.

## Incident reconstruction (v1.0.0 source material)

One verified completion protocol on an internal agent harness. A standing
completion convention prescribes a session rename at the end of an assignment:
replace a leading in-progress status prefix with a done prefix and keep the
remainder of the title unchanged.

### Sequence

1. The completion steps ran in order. The learning and report steps
   completed. The rename step remained.
2. The available session tools offered a rename operation but no operation
   that returns the current title. The remainder was unreadable from tools.
3. A user-question call asked for the exact title. The runner cancelled the
   call because the run was non-interactive and returned the instruction:
   continue without an answer, make reasonable assumptions, and state them.
4. Local harness state stores could have contained the title, but the task's
   protected-path directive forbade reading them. The read was rejected.
5. The remainder was reconstructed from the assignment objective that drove
   the session. The rename executed and returned the new title.
6. The completion report stated the assumption explicitly and recorded the
   one-operation correction path: rename again from the true title, at no
   cost beyond the message.

### Observations that shaped the rules

- The cancellation callback of the question tool is itself a reliable
  interactivity signal. It arrived with an explicit continue-with-assumptions
  instruction from the runner.
- The rename operation echoes the applied title, so the result is verifiable
  after the fact even without a title-read operation.
- The correction path is cheap: a rename is idempotent and the title is the
  only affected artifact. That asymmetry justifies proceeding under a stated
  assumption rather than blocking a required completion step.
- The opposite asymmetry forbids fabrication without any durable source: an
  invented remainder permanently discards the true one from the tool-visible
  record.

### Conditional rename case (v1.1.0 source material)

A later completion protocol on an internal agent harness prescribed a
conditional rename: replace a leading in-progress status prefix with a done
prefix, but leave an untitled session unchanged.

1. The protocol message supplied the prefix change and the condition. It did
   not supply the title text.
2. The available session tools exposed a rename operation but no title
   readback. No durable session context stated the current title.
3. The condition depended on the unreadable title. Without a readback, the
   branch "titled prefix present" or "untitled" was undecidable.
4. The run did not rename. It reported the rename as outstanding and made no
   title write.

Observation: a prefix pattern in a protocol message is not a remainder source.
It supplies the transformation only. A rule that tests a property of the
unreadable title also prevents a blind rename, because the run cannot select
the branch.

### Verification limits

- v1.0.0 evidence came from one harness generation and exercised one durable
  source class: the assignment objective. The probe order is portable; the
  specific tool surface is not. Re-probe on each generation.
- v1.1.0 adds one verified-local case. A protocol message gave only the
  prefix pattern and a condition on the unreadable title. This limits the
  v1.0.0 inference that protocol messages and prefix patterns are durable
  remainder sources: they qualify only when they include the full title or
  remainder text. A prefix pattern alone does not qualify.

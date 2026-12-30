# Notes: previous-release phase-gate xfail rebind

- Companion to [previous-release-phase-gate-xfail-rebind](previous-release-phase-gate-xfail-rebind.md).
- Privacy-safe evidence; no internal identifiers.
- Wrong move 1: swap the peer release but leave the xfail mark. The xfail helper raises on the old error shape; the strict check then passes for the wrong reason, or the suite fails XPASS and drowns the real gate.
- Wrong move 2: swap the peer and delete the new value from the shipped file. The test proves the old behavior; the gate becomes vacuous and the new value is silently retired.
- Wrong move 3: swap the peer only. The old strict reader rejects the shipped file for an unrelated reason (for example, required bounds must be set together). The gate test fails with a wrong error, or passes for the wrong reason.
- Correct move: keep the value, sanitize the copy to the reader's strictest unrelated shape (for example, set both required bounds together), drop the xfail, run strict, assert ok, and record the retired gate in the commit.
- The strictest-shape requirement usually appears with a strict model or config loader that validates sibling fields together.
- Record the gate explicitly in the commit (for example, "the gate is retired"). A future reader can tell that the change was deliberate, and git blame retains the evidence.

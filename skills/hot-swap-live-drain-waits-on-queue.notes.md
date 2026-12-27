# hot-swap-live-drain-waits-on-queue — supporting notes

## Source evidence

- Delivery base: `ccb2bfc6ded893eff19775e4ff24952bdac9cded` of the knowledge
  repository.
- Context: a release hot swap on a busy multi-generation inference gateway with
  active serving traffic. The candidate generation activated in about 3 minutes.
- Old-generation drain: the active admission count fell from about 580 to 0 over
  6323 s (about 105 minutes). During the drain, the old workers used about 6.6
  CPU cores and the front reported zero active requests and zero connections to
  the old generation. The drain ended with an empty outcome and active and
  queued counts at 0. The old-generation worker processes exited after the stop
  event.
- Bounds: the configured drain bound was 7260 s. The release observer bound was
  drain bound + term (30 s) + reap (10 s) + 60 s = 7360 s. The stop event arrived
  before that bound.
- Status versus ledger: the status command reported the new venv pointer, gateway
  source revision, and stack version, with a complete cutover, at activation.
  The run ledger kept the cutover step running until the old generation stop
  event. The remaining steps then completed in order and the run exited 0,
  including the pre-gate step.
- Pre-gate output: the pre-gate step applied with two warn-only messages. The
  gateway node reported about 9,000 sockets in CLOSE_WAIT against a warning
  threshold of 1,024. The retired-generation check reported one lingering
  old-release supervisor process. That process started with the gateway
  allocation about two days earlier, and its active front worker child ran the
  new release. Old release worker processes were absent after the drain.

## Socket investigation

- `ss -tanp` showed the CLOSE_WAIT sockets without an owning process. A scan of
  local process file descriptors for the socket inodes found zero owners. The
  sockets had Recv-Q 1 and peer ports on serving worker nodes.
- The owner is not visible in the local user or process namespace. Requests
  continued to succeed; the warning was recorded and no signal was sent.

## Duplicate and overlap check

- Nearest main skills: dead draining generation blocks handoff (dead workers,
  zero movement, retire only the draining runtime), blue/green reload with live
  workers (candidate worker replay), outbound port exhaustion from leaked
  CLOSE_WAIT sockets (connect failure after port exhaustion), and validate a cold
  cutover beyond serving health (stop evidence and lifecycle claims).
- No merged entry covered a live long drain during a release hot swap, the
  difference between the status command and the run ledger, or the post-swap
  pre-gate warnings.
- Open pull requests at the delivery base were inspected. None changed this
  intent or this new artifact name.

## Privacy review

- No project, product, model, user, node, host, or job names are recorded. No
  internal paths, URLs, issue numbers, or pull request numbers are recorded. No
  secret, credential, regulated record, or erasure-requested material appears in
  the selected content.

# Findings and verification

Two roles. Finders propose; verifiers try to kill. Only findings that survive
reach the page.

## Finder (one per cluster)

Hunt real defects in this cluster's changed code, using the head worktree for
context beyond the diff: logic errors, broken contracts, cross-file
inconsistencies introduced by this PR (a caller not updated for a rename or
signature change is the classic 2000-line-PR bug), unhandled failure paths on
new code, concurrency and resource lifetime issues.

- Only defects **introduced or exposed by this PR**. Pre-existing warts are
  out of scope.
- Style, naming, and taste are out of scope — the reviewer has taste.
- Each finding: `title` states the defect; `body` gives the concrete failure
  scenario (inputs/state → wrong behaviour), citing the code you read.
- Emit candidates with `verified: false`. You do not verify your own findings.
- Severity: `critical` = breaks correctness/security in normal operation;
  `major` = breaks under realistic edge conditions; `minor` = real but
  low-blast-radius.

## Verifier (one per candidate finding)

You receive one finding. Your job is to **refute** it. Read the code at the
head worktree, trace the actual call paths, check whether the claimed
scenario can occur. If you cannot refute it and can articulate the concrete
failure, re-emit it with `verified: true` (correcting severity/anchor if
needed). If it is wrong, speculative, or pre-existing, drop it — emit nothing.
When uncertain, drop: a false finding costs the reviewer more trust than a
missed minor one.

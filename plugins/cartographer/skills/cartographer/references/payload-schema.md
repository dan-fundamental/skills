# Fragment schemas (schema_version 1)

All fragments are validated with
`build_review.py validate --kind <kind> --in <file> --parsed parsed.json`.
Line numbers are **file line numbers at the PR head** (new side), not diff
positions. For deleted files use the old side (`"side": "old"`).

## pr meta (WORK/meta.json)

```json
{"id": "owner/repo#123", "number": 123, "title": "…", "author": "…",
 "url": "https://github.com/owner/repo/pull/123",
 "base": "main", "head_sha": "abc1234…", "additions": 480, "deletions": 122}
```

## clusters (WORK/clusters.json)

```json
{"clusters": [
   {"id": "c1", "title": "≤ 40 chars, reads as a chapter heading",
    "narrative": "1–3 sentences of orientation.",
    "order": 1,
    "files": [{"path": "src/api/pricing.py", "tier": "load-bearing", "order": 1}]}
 ],
 "edges": [{"from": "c1", "to": "c2", "kind": "calls"}]}
```

- `tier` ∈ `load-bearing | mechanical | tests | docs | generated`.
- Every `path` must appear in the diff; a path may appear in only one cluster.
- Unassigned files are auto-bucketed into an "Everything else" cluster —
  avoid this; it signals lazy triage.
- `order` sorts clusters and files within a cluster (ints, gaps fine).

## summaries (one file per summariser: WORK/fragments/summaries-<cluster>.json)

```json
{"summaries": [
   {"file": "src/api/pricing.py",
    "anchor": {"start": 120, "end": 168},
    "risk": "high",
    "text": "What changed and why it matters, 1–4 sentences.",
    "cross_refs": ["src/util/rebates.py"]}
 ]}
```

- `anchor` optional — omit for a whole-file summary (binary, rename-only,
  or genuinely file-wide changes). `risk` ∈ `low | medium | high`, optional.
- `cross_refs`: paths of other changed files this range interacts with.

## findings (WORK/fragments/findings-<cluster>.json)

```json
{"findings": [
   {"file": "src/api/pricing.py",
    "anchor": {"start": 130, "end": 134},
    "severity": "critical",
    "title": "≤ 80 chars, states the defect",
    "body": "Concrete failure scenario: inputs/state → wrong behaviour.",
    "verified": true}
 ]}
```

- `severity` ∈ `critical | major | minor`.
- `verified` must be a bool; **build drops anything not `verified: true`**.

## Anchor resolution

`build` maps each anchor to the hunk containing `start`. If no hunk contains
it, the nearest hunk is used and the card is badged "position approximate" —
so a slightly-off anchor degrades, it does not disappear. Anchors on files
with no hunks (binary, mode-only) attach at file level.

# cartographer

A Claude Code skill that turns a 2000-line PR into a guided review
walkthrough: triage tiers, a reading order through logical clusters,
range-anchored summaries, and adversarially verified findings, rendered as a
single self-contained HTML page (nothing leaves your machine unless you pass
`--share`).

```
/cartographer 123
/cartographer https://github.com/acme/shop/pull/123 --no-findings
/cartographer main...feature --share
```

The page: a route rail of waypoints (clusters) in reading order, per-file
reviewed checkboxes that persist in localStorage, diffs collapsed except
load-bearing files, summary cards anchored to line ranges, verified findings
pinned inline, and a small orientation graph. Progress is keyed by file path,
so regenerating the page keeps your ticks; a banner warns when the PR head
moved.

## Pieces

- `SKILL.md` — the pipeline Claude follows
- `scripts/build_review.py` — stdlib-only: `parse` (diff → structure),
  `validate` (agent fragments), `build` (payload + template → HTML)
- `templates/template.html` — the UI, fully inline CSS/JS
- `references/` — schemas and authoring guides subagents are given
- `fixtures/` — sample diff for testing `parse`

## Smoke test

```sh
python3 scripts/build_review.py parse --diff fixtures/sample.diff --out /tmp/parsed.json
```

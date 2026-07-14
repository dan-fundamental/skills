---
name: cartographer
description: >
  Turn a large PR into a guided review walkthrough: triage tiers, a reading
  order through logical clusters, range-anchored summaries, and adversarially
  verified findings, rendered as one self-contained local HTML page.
  Use when the user invokes /cartographer <pr-number|pr-url|ref-range>, or asks
  to "map", "walk me through", or "help me review" a big PR. Flags:
  --share (also publish as a claude.ai Artifact), --no-findings (skip bug hunt).
---

You are building a review *itinerary*, not hunting bugs file-by-file. The
reviewer brings the judgement; you bring triage, order, and orientation.

Let SKILL_DIR be this skill's base directory and WORK be a fresh directory
under the session scratchpad. All intermediates go in WORK.

## 1. Fetch

- Argument forms: a bare number or GitHub PR URL → use `gh` in the current
  repo (`gh pr view N --json number,title,author,url,baseRefName,headRefOid,additions,deletions`).
  A ref-range like `main...feature` → local refs, synthesise the same metadata
  from `git log`/`git diff --shortstat` (id: `<repo>#<range>`).
- Write WORK/meta.json in the payload `pr` shape (see
  `SKILL_DIR/references/payload-schema.md`): `id` is `owner/repo#N`,
  `base` the base branch, `head_sha` from headRefOid.
- `git fetch origin <base>` FIRST — a stale local base silently drags other
  merged PRs' work into the diff. Then `git fetch origin pull/N/head` and
  `git worktree add --detach WORK/head FETCH_HEAD` — subagents read full files
  there, never from the user's checkout.
- Diff: `git diff --no-color -M $(git merge-base origin/<base> FETCH_HEAD) FETCH_HEAD > WORK/pr.diff`.

## 2. Parse

`python3 SKILL_DIR/scripts/build_review.py parse --diff WORK/pr.diff --out WORK/parsed.json`

Sanity check before spending any agent tokens: sum the parsed files'
additions/deletions and compare with `gh pr view`'s additions/deletions. A
mismatch means the diff is wrong (stale base is the usual cause) — stop and
fix the fetch, do not proceed.

## 3. Triage, cluster, and order (do this yourself — do not delegate)

Read the parsed file list (paths, stats, suggested_tier) plus whatever quick
greps of WORK/head you need (imports between changed files, who calls what).
Then write WORK/clusters.json per the schema:

- 3–8 clusters, each a logical unit a reviewer would hold in their head at
  once ("the new API layer", "the rename fallout", "cleanup").
- Reading order across clusters and files within them: contracts/types →
  core logic → call sites → tests/config. Cleanup and generated churn last.
- Tiers: `load-bearing` (must read), `mechanical` (skim), `tests`, `docs`,
  `generated`. Respect `suggested_tier` unless you have reason not to.
- Every cluster gets a 1–3 sentence `narrative` that orients, not describes.
- `edges` between clusters where one depends on or calls into another.

Validate: `python3 SKILL_DIR/scripts/build_review.py validate --kind clusters --in WORK/clusters.json --parsed WORK/parsed.json`

## 4. Summaries and findings (fan out)

Read `SKILL_DIR/references/orchestration.md` and follow it. In short: one
summariser per cluster; unless --no-findings, one finder per cluster and one
adversarial verifier per candidate finding. Prefer the Workflow tool when
available; otherwise parallel Agent-tool calls writing fragments to
WORK/fragments/. Every fragment must pass `validate` (retry a failed agent
once with the validator errors in the prompt). Subagent prompts must include
the relevant authoring reference
(`references/authoring-summaries.md` / `references/findings-verification.md`).

## 5. Build and open

```
python3 SKILL_DIR/scripts/build_review.py build \
  --parsed WORK/parsed.json --meta WORK/meta.json \
  --clusters WORK/clusters.json \
  --summaries WORK/fragments/summaries-*.json \
  --findings WORK/fragments/findings-*.json \
  --template SKILL_DIR/templates/template.html \
  --out ~/.cache/cartographer/<owner>-<repo>-pr<N>/review.html
```

`mkdir -p` the output dir first. On darwin, `open` the file; otherwise print
the path. Progress checkboxes persist in the browser between openings; a
rebuilt page keeps progress (it is keyed by file path) and shows a stale
banner when head_sha moved.

## 6. --share

Re-run build with `--fragment` to a second file and publish that via the
Artifact tool (title: the PR title; favicon 🗺️). The page is fully
self-contained, so the artifact CSP is satisfied. Remind the user this uploads
the diff content.

## 7. Cleanup (always, even after failures)

`git worktree remove --force WORK/head; git worktree prune`

## 8. Report

Tell the user: the output path (and artifact URL if shared), the tier split
("2,014 lines, 380 load-bearing"), the waypoint list, and the count of
verified findings. Do not paste summaries into chat — the page is the
deliverable.

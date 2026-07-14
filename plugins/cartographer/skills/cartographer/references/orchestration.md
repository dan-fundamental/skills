# Orchestrating the fan-out

Inputs at this point: WORK/parsed.json, WORK/clusters.json, WORK/head (worktree).
Goal: WORK/fragments/summaries-<cid>.json per cluster, and (unless
--no-findings) WORK/fragments/findings-<cid>.json per cluster, all passing
`validate`.

## Subagent prompt ingredients (both paths)

Give every subagent:
- Its cluster (title, narrative, file list with tiers) and the relevant slice
  of the diff: extract that cluster's files from WORK/pr.diff (or point it at
  parsed.json and its file ids). Never the whole diff.
- The absolute WORK/head path for full-file context.
- The full text of `references/authoring-summaries.md` (summarisers) or
  `references/findings-verification.md` (finders/verifiers).
- The exact fragment schema and the instruction to return ONLY the JSON.

## Preferred: Workflow tool

Adapt this script (schemas: mirror payload-schema.md as JSON Schema; pass
cluster data via `args`):

```js
export const meta = {
  name: 'cartographer-fanout',
  description: 'Summarise clusters, hunt and verify findings',
  phases: [{ title: 'Summarise' }, { title: 'Find' }, { title: 'Verify' }],
}
// args can arrive JSON-encoded as a string; parse defensively or
// pipeline() throws "expects an array"
const A = typeof args === 'string' ? JSON.parse(args) : args
const results = await pipeline(
  A.clusters,
  c => agent(summariserPrompt(c), { label: 'sum:' + c.id, phase: 'Summarise', schema: SUMMARIES }),
  (sum, c) => A.findings
    ? agent(finderPrompt(c), { label: 'find:' + c.id, phase: 'Find', schema: FINDINGS })
        .then(f => ({ c, sum, cand: f ? f.findings : [] }))
    : { c, sum, cand: [] },
  r => parallel(r.cand.map(f => () =>
    agent(verifierPrompt(f), { label: 'verify:' + f.title.slice(0, 30), phase: 'Verify', schema: VERDICT })))
    .then(vs => ({ cluster: r.c.id, summaries: r.sum,
                   findings: vs.filter(Boolean).flatMap(v => v.findings || []) }))
)
return results.filter(Boolean)
```

Write each result element to WORK/fragments/ afterwards, then run `validate`
on every fragment.

## Fallback: Agent tool

Launch all summarisers (and finders) as parallel Agent calls in one message.
Each agent is told to Write its fragment to
WORK/fragments/<kind>-<cid>.json itself. Then launch one verifier per
candidate finding, again in parallel batches; verifiers rewrite the findings
fragments keeping only survivors with `verified: true`.

## Both paths

- `validate` every fragment; on failure, re-dispatch that one agent once with
  the validator's ERROR lines pasted into the prompt. If it fails twice,
  drop the fragment and note the gap to the user in the final report.
- Cap: with more than 10 clusters, batch agents rather than widening —
  re-clustering is usually the better fix.

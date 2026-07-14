---
name: token-incinerator
description: >
  Alias for /cartographer. Turn a large PR into a guided review walkthrough:
  triage tiers, a reading order through logical clusters, range-anchored
  summaries, and adversarially verified findings, rendered as one
  self-contained local HTML page. Use when the user invokes
  /token-incinerator <pr-number|pr-url|ref-range>. Flags pass through:
  --share, --no-findings.
---

This skill is an alias for `cartographer`. Do not do the work here: invoke the
`cartographer` skill via the Skill tool, passing the arguments through
unchanged, i.e. Skill(skill: "cartographer", args: "$ARGUMENTS"). If the skill
list shows it under a plugin namespace (e.g. `cartographer:cartographer`), use
that exact name. Nothing else.

ARGUMENTS: $ARGUMENTS

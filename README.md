# skills

Dan's personal Claude Code skills. Each top-level directory is one skill,
symlinked into `~/.claude/skills/<name>`:

```sh
ln -s "$(pwd)/<name>" ~/.claude/skills/<name>
```

## Skills

| Skill | What it does |
|---|---|
| [cartographer](cartographer/) | Turns a huge PR into a guided review walkthrough: triage tiers, reading order, range-anchored summaries, verified findings, rendered as a single self-contained HTML page. |

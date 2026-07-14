# skills

Dan's Claude Code skills, packaged as a plugin marketplace.

## Install (recommended)

```
/plugin marketplace add dan-fundamental/skills
/plugin install cartographer@dan-skills
```

Updates arrive via `/plugin` (or `claude plugin update cartographer`).

## Install (manual, symlinks)

Each skill lives under `plugins/<plugin>/skills/<name>` and can be symlinked
straight into `~/.claude/skills`:

```sh
ln -s "$(pwd)/plugins/cartographer/skills/cartographer" ~/.claude/skills/cartographer
ln -s "$(pwd)/plugins/cartographer/skills/token-incinerator" ~/.claude/skills/token-incinerator
```

## Skills

| Skill | Plugin | What it does |
|---|---|---|
| [cartographer](plugins/cartographer/skills/cartographer/) | cartographer | Turns a huge PR into a guided review walkthrough: triage tiers, reading order, range-anchored summaries, verified findings, rendered as a single self-contained HTML page. |
| [token-incinerator](plugins/cartographer/skills/token-incinerator/) | cartographer | Alias for `/cartographer`, in honour of what it does to your usage quota. |

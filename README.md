# fiinos-plugins

Claude Code plugins for solo fleet engineering.

## Install both

If you only have HTTPS GitHub credentials (no SSH key), first tell git to
rewrite SSH URLs to HTTPS — Claude Code's plugin installer prefers SSH
regardless of how the marketplace was added:

```bash
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

Then:

```
/plugin marketplace add hahnsangkim/fiinos-plugins
/plugin install agent-harness
/plugin install agent-orchestrator
```

## After installing agent-orchestrator

The orchestrator is a long-running daemon, not a slash command. After install,
locate the cache path and pip-install it locally so the `orch` CLI is on PATH:

```bash
# Find where Claude Code cached the plugin
ls ~/.claude/plugins/cache/*/agent-orchestrator
pip install -e ~/.claude/plugins/cache/<hash>/agent-orchestrator

# Then use the CLI
orch init
orch doctor
orch start
```

`agent-harness` is invoked from inside a Claude Code session via `/harness`,
`/qa`, or `/status` — no separate install step needed.

## Plugins

| Plugin | What it does |
|--------|--------------|
| **agent-harness** | Per-task quality loop. See [hahnsangkim/agent-harness](https://github.com/hahnsangkim/agent-harness). |
| **agent-orchestrator** | Fleet supervisor for N repos. See [hahnsangkim/agent-orchestrator](https://github.com/hahnsangkim/agent-orchestrator). |

They compose: orchestrator on the outside, harness on the inside.
You can use harness without orchestrator (single-repo, single-task).
You should not use orchestrator without harness — it has nothing to spawn.

## Status

Both plugins ship at v0.1.0. See each repo's HANDOFF.md for build state.

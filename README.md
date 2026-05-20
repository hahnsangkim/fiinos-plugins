# fiinos-plugins

Claude Code plugins for solo fleet engineering.

## Install both

```
/plugin marketplace add hahnsangkim/fiinos-plugins
/plugin install agent-harness
/plugin install agent-orchestrator
```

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

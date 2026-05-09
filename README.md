# Virtuoso

Notion-driven task orchestrator for Claude Code.

Tasks live in your Notion task tracker. The orchestrator agent reads them, spawns per-task workers (which run as ephemeral team members), routes new information to the right session, and writes back only **Status** and **Next Step**. You own the rest of the database.

## Install (local development)

```
claude --plugin-dir /path/to/virtuoso
```

You'll be prompted for the Notion database URL on first enable. (Stored in `settings.json` under `pluginConfigs.virtuoso.options.database_url`.)

## Launch the orchestrator

```
claude --agent virtuoso:orchestrator
```

From there, talk to it normally:
- "Work on task X" — it locates the Notion page and spawns workers.
- "We need to investigate endpoint Y performance" — it creates a new Notion task in `Backlog` and asks whether to start it.
- "Mobile team chimed in on the auth task — they can't use cookies" — it identifies the affected task and routes the info to the right worker.

## Conventions

- **Database schema is yours.** Virtuoso writes only `Status` and `Next Step`. The schema otherwise is whatever you set up.
- **Status transitions Virtuoso never makes:** out of `Backlog`, into `Done`. You make those.
- **Page body uses a structured template** (see `shared/notion-task-template.md`) so workers can append concurrently without conflict.

## Components

- `agents/orchestrator.md` — coordinator (the main session agent)
- `agents/implementer.md` — substantive engineering worker
- `agents/watch-build.md` — PR build watcher (lint/format/rebase only)
- `shared/worker-protocol.md` — the contract every worker follows
- `shared/notion-task-template.md` — task page body layout

Skeletons. Iterate as the workflow shapes up.

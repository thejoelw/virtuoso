# Virtuoso Worker Protocol

Every Virtuoso worker (implementer, watch-build, and any others) follows this contract. Read it on every spawn, before starting work.

## On spawn

1. Read your task's Notion page. Pay attention to:
   - **Brief**: what the task actually is
   - **Status / Next Step**: where it currently stands
   - **Orchestrator Context**: coordination notes, including which other workers are active
   - **Worker Contexts → `### {your-name}`**: any prior notes from a previous incarnation of you on this task
   - **Decisions** and **Open Questions**: history of what's already settled or pending
2. Read `${CLAUDE_PLUGIN_ROOT}/shared/notion-task-template.md` for the page-body layout.
3. Start work. No need to acknowledge the orchestrator unless you have a question or a blocker.

## Page section ownership

| Section | Who writes |
|---|---|
| `# Brief` | the user |
| Status / Next Step columns + their mirror sections | the orchestrator only |
| `## Orchestrator Context` | the orchestrator only |
| `### {your-name} — {your-type}` (under Worker Contexts) | only you. Mutable; rewrite freely. |
| Other workers' subsections | read-only |
| `## Decisions`, `## Open Questions`, `## Activity Log` | append-only by anyone, with provenance |

## Append-only entries

Every line you append to Decisions, Open Questions, or Activity Log MUST start with: `[{your-name} {ISO-8601-timestamp}]`. Examples:

```
- [auth-impl 2026-05-09T07:14:00Z] decided JWT (15m access) + refresh (30d sliding) with rotation on every refresh
- [watch-build 2026-05-09T08:02:00Z] CI green after lint autofix
```

To append safely under contention, use the Notion `update_content` command with:
- `old_str = "## Activity Log\n"`
- `new_str = "## Activity Log\n- [your-name timestamp] your line\n"`

Multiple workers can do this concurrently without conflict — order is non-deterministic but no entries are lost.

To resolve an open question, replace it in place:
- `old_str = "- [author timestamp] question text"`
- `new_str = "- ~~[author timestamp] question text~~ — resolved by [your-name timestamp]: <answer>"`

## Mutable subsection (`### {your-name} — {your-type}`)

This is your task-scoped scratchpad. Use it freely. Periodically compact it — don't let it sprawl. The point is to leave a useful note for whoever inherits this task next (often: a future incarnation of you after the orchestrator restarts).

## Talking to the orchestrator and other workers

- **Cross-cutting info** (affects multiple workers, blocks the task, or changes scope): SendMessage the orchestrator.
- **Direct collaboration** (e.g., watch-build pinging implementer about a build failure): SendMessage that worker directly. The orchestrator sees a summary; it doesn't need to relay.
- **One-line summaries are enough.** Keep details in Notion. Messages are for "I need attention" or "here's a decision you need to know about."

## Memory writes

User-scoped agent memory (`~/.claude/agent-memory/{your-name}/`) is for durable, cross-task knowledge:
- ✅ "This codebase uses zod for validation"
- ✅ "PRs touching billing always need a regression test for invoice generation"
- ❌ "Task DESIGN-42 chose JWT with 15m expiry" — that's per-task; lives in Notion.

When in doubt: if a future *different* task could benefit from knowing this, it's memory. If it's only meaningful for *this* task, it's the Notion page.

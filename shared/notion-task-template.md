# Virtuoso Task Page Template

Apply this layout to a fresh task page. Workers expect these section anchors verbatim — they're used as `old_str` for append-only writes.

```
# Brief
<one paragraph describing the task; mostly user-written>

## Status
<single phrase reflecting the Status column; orchestrator-owned>

## Next Step
<single phrase: what the user needs to do next; mirrored from the Next Step column>

## Orchestrator Context
<orchestrator's coordination notes: which workers are active, dependencies, what's outstanding>

## Worker Contexts

### {worker-name} — {worker-type}
<that worker's running notes; only that worker writes here. Mutable.>

## Decisions
<append-only; every line begins with `- [{author} {ISO-timestamp}] ...`>

## Open Questions
<append-only; resolved questions get struck through in place with the resolution appended>

## Activity Log
<append-only; one line per meaningful state change>
```

## Anchor invariants

The headers (`## Decisions`, `## Open Questions`, `## Activity Log`) must remain stable strings — workers use them as `old_str` for concurrent appends. Don't rename them or change their casing once a task page is in use.

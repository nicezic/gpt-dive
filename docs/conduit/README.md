# Conduit

**Conduit is GPT Dive's conversation and collaboration layer.** It combines:

- **Room** (`src/gpt_dive/conduit/room/`): human-steered USER / SOL / OPUS Git discussion room and Svelte UI (`web/`).
- **Transport** (`src/gpt_dive/conduit/`): `@c` MCP surface (`start`, `sync`, `get`, `cancel`, `dismiss`, `emit`) with Redis Stream fan-out (`conduit:events`, v2 envelopes) and Runtime-backed async Executions.

Room and `@c` are features of one product sharing GPT Dive Runtime (`ExecutionManager`, SQLite `execution_id`, `TrackedTasks`); Room UI and `@c` stream are separate entrypoints. Legacy Council names survive in `refs/council/context/*`, `council_emit`, and `gpt-dive-council` for compatibility.

## Architecture

```text
ChatGPT Web SOL
  ├─ @c Conduit (start/sync/get/cancel/dismiss/emit) ─→ Redis Stream (conduit:events) ─→ gpt-dive-conduit-log (NDJSON)
  ├─ Code Mode council_emit ──────────────────────────→ Conduit Room (Git: init.md, chat.md, refs/council/context/{sol,opus})
  └─ both reuse GPT Dive Runtime (Execution / Task / TrackedTasks / SQLite)
```

## Run and develop

```bash
# Local Conduit conversation/task MCP server (or installed: gpt-dive-conduit)
uv run --locked --no-sync python -m gpt_dive.conduit

# Build the shared room UI (Svelte/Vite)
cd web && pnpm run check && pnpm run build

# Serve a Git-backed room using an existing ChatGPT Web conversation (or: gpt-dive-conduit-room)
uv run --locked --no-sync python -m gpt_dive.conduit.room.server \
  --room-dir /path/to/existing/git-room \
  --sol-url '<exact ChatGPT Web conversation URL>'
```

## Ownership

| Owner | Owns |
|---|---|
| GPT Dive Runtime | Execution, Task, SQLite state, TrackedTasks, deadlines, recovery |
| Conduit transport | `@c` MCP schema/actions, Redis v2 event publication (`RedisEventPublisher`), `gpt-dive-conduit-log` |
| Conduit Room | Shared USER/SOL/OPUS turns, Git transcript, context cursors, Starlette REST + Svelte UI |

## Documentation

- [Room README](room/README.md) — Room commands, Git protocol, invariants
- [Room history](room/history.md) — Council causal origins and design rationale
- [CONTEXT](CONTEXT.md) — Conduit vocabulary
- [ADR 0001](adr/0001-conversation-driven-task-pull.md) — conversation-driven Task awareness
- [Runtime templates](runtime/) — systemd unit and `tunnel-client` profile examples

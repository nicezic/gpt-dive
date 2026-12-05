# Conduit Room

Human-steered shared discussion between USER, Web SOL, and OPUS (`src/gpt_dive/conduit/room/`). Automates relay transport without creating an autonomous AI debate loop.

```text
USER chooses turn
  ├─ SOL  -> input-only Playwright/Edge -> existing ChatGPT Web -> code_mode: council_emit -> Git commit
  └─ OPUS -> invoke_subagent(alias="opus-5-micu")               -> Git commit
```

`init.md` captures why the room exists; `chat.md` is append-only (`# USER`, `# SOL`, `# OPUS` blocks separated by `---`); `refs/council/context/{sol,opus}` track the latest synchronized commit per participant. Browser automation is input-only; Git commit confirms completion.

## Run a room

```bash
cd web && pnpm run build
gpt-dive-conduit-room --room-dir /path/to/existing/git-room \
  --sol-url '<exact existing ChatGPT Web conversation URL>'
```

Exposes `/api/state` (`GET`), `/api/turn` (`POST`), `/api/retry` (`POST`), and built `web/dist` UI on `127.0.0.1:8791` by default (`ConduitRoom` in `conduit/room/server.py`).

**Compatibility:** `gpt-dive-council --council-dir` maps to the same entrypoint; `refs/council/context/*`, `initialize_council`, `CouncilProtocolError`, and `council_emit(council_dir=...)` remain unchanged.

## Invariants

- **Human steering:** USER chooses each turn; no autonomous SOL ↔ OPUS loop.
- **Judgment independence:** participants see shared reasoning without forced agreement.
- **Explicit ownership:** Git owns Room transcript; SQLite owns Runtime Execution/Task lifecycle.
- **SOL stays in ChatGPT Web:** the server does not replace Web SOL with a local model.

## References

- [Conduit](../README.md) — product architecture and `@c` event transport
- [Room history](history.md) — causal origins and design rationale

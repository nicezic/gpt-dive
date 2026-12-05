# Conduit Context

Canonical vocabulary for Conduit (`src/gpt_dive/conduit/`).

- **TrackedTasks**: GPT Dive Runtime-owned compact projection of published, undismissed Tasks surfaced through `@c` (`snapshot()` in `conduit/runtime.py`). Canonical definition: [Runtime CONTEXT](../runtime/CONTEXT.md).
- **Opportunistic Evidence Pickup (OEP)**: Workflow where Web SOL launches Task-backed work without blocking, continues reasoning, notices completion via `TrackedTasks` on later tool calls, and selectively inspects results via `get`.
- **Conduit Room**: Human-steered USER / SOL / OPUS Git-backed discussion (`init.md`, append-only `chat.md`, `refs/council/context/{sol,opus}`).
- **Conduit Action**: Strict `@c` request variant (`start`, `sync`, `get`, `cancel`, `dismiss`, `emit`). Runtime lifecycle actions share `execution_id` directly (`_map_state` maps `completed` -> `done`).

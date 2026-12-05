# GPT Dive (archived)

> **Archived on 2026-12-06.** OpenAI no longer shares a usage pool between ChatGPT Web and Codex, and the OpenAI subscription behind this project has been cancelled. GPT Dive is no longer used, so this repository is kept only as a record.

GPT Dive was a local MCP server that let ChatGPT Web work in the user's WSL2 environment through OpenAI's Secure MCP Tunnel, without tying a job's lifetime to one MCP response. Work ran as durable local Executions: SQLite owned the lifecycle, an isolated Worker ran a typed **Pydantic Monty Code Mode** program, and host access went through registered capabilities.

## How it fit together

~~~text
ChatGPT Web
    │ Secure MCP tunnel
    ▼
GPT Dive MCP (bootstrap / code_mode / task / wsl_exec)
    │
    ├─ bootstrap ───────────► context/ session preload
    ├─ code_mode ───────────► SQLite Execution → isolated Worker → Monty + capabilities
    │                             (files, commands, AI workers, peer review)
    └─ task ────────────────► published Task awareness and result pickup

Conduit ──────────────────► @c transport (Redis events) + Room (USER / SOL / OPUS Git discussion, Svelte UI)
~~~

| Tool | Purpose |
|---|---|
| `bootstrap` | Return the session preload listed in `context/bootstrap/preload.json`. |
| `code_mode` | Run one fresh Monty program with typed local capabilities; `delivery=auto` waits briefly, `delivery=task` publishes a Task. |
| `task` | `list`, `get`, `cancel` or `dismiss` a published Task by `execution_id`. |
| `wsl_exec` | Bounded raw-shell fallback outside the durable lifecycle; needs explicit user approval. |

Every 12 tool calls the server also appends the sections listed in `context/bootstrap/reminder.json`. The `context/` files lived in `~/wiki` until the archive.

## Reviving it

Needs Python 3.14, `uv`, a ChatGPT plan with developer-mode MCP connectors, and OpenAI's `tunnel-client`.

1. `uv sync --python 3.14`
2. Run it over stdio: `uv run --locked --no-sync python -m gpt_dive` (it reads the session context from `context/` in this repository).
3. Connect it to ChatGPT Web through Secure MCP Tunnel: start from `docs/conduit/runtime/tunnel-client.yaml.example` and follow [Developer mode and MCP connectors in ChatGPT](https://help.openai.com/en/articles/12584461-developer-mode-and-full-mcp-connectors-in-chatgpt). Background: `context/reference/openai/secure-mcp-tunnel.md`.
4. AI workers read provider keys from the environment (`docs/pydantic/providers.md`); service restarts and troubleshooting are in `docs/runtime/operations.md`.

Checks: `uv run --locked --no-sync pytest -q tests/`, `ruff check .`, `pyright src`.

## Where things are

| Need | Source |
|---|---|
| Execution / Worker / Task architecture | [docs/runtime/architecture.md](docs/runtime/architecture.md), [CONTEXT](docs/runtime/CONTEXT.md) |
| Timeouts and operations | [timeouts](docs/runtime/timeouts.md), [operations](docs/runtime/operations.md) |
| Code Mode implementation contract | [docs/pydantic/code-mode.md](docs/pydantic/code-mode.md) |
| Code Mode rules the AI followed | [context/workflow/code-mode.md](context/workflow/code-mode.md) |
| Providers and Pydantic AI | [docs/pydantic/providers.md](docs/pydantic/providers.md) |
| Conduit and Room | [docs/conduit/README.md](docs/conduit/README.md), [Room](docs/conduit/room/README.md) |
| Decisions | [docs/ADR.md](docs/ADR.md) |

~~~text
src/gpt_dive/   MCP server, Monty runtime, Conduit transport + Room
context/        session preload, reminders and skills the ChatGPT session read
docs/           runtime, Pydantic/Code Mode and Conduit docs and ADRs
tests/          offline regression and contract tests
web/            Conduit Room frontend (Svelte)
gbrain/         Pydantic docs index tooling
~~~

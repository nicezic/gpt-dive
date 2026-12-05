# GPT Dive — MCP map

ChatGPT Web → GPT-Dive MCP → the user's real WSL2 host. This file owns MCP tool choice, the permission boundary and the Web response budget. Monty syntax, capability use, `auto`/`task` and TrackedTasks belong to `workflow/code-mode.md`.

## Execution boundary

```mermaid
flowchart TB
    AI["ChatGPT AI"] --> DIS["tool dispatcher (JavaScript)"]
    DIS --> T["OpenAI tunnel ↔ tunnel-client"]
    T --> MCP["GPT Dive MCP"]
    MCP --> B["bootstrap() → context/ preload"]
    MCP --> C["code_mode() → SQLite Execution → Worker → Monty"]
    C --> H["registered capabilities → WSL2"]
    MCP --> K["task() → existing Execution"]
    MCP --> X["wsl_exec() → approved raw shell"]
```

The JavaScript in a ChatGPT tool call runs on the ChatGPT side; the Python in `code_mode` runs locally in Monty. `bootstrap` runs no Monty. A call blocked by the caller's safety layer or by the tunnel may never reach GPT Dive, so do not infer success or failure. Lifecycle: `docs/runtime/architecture.md`. Transport errors: `docs/runtime/mcp-stdio-lifecycle.md`.

## MCP tools

| Tool | Purpose |
|---|---|
| `bootstrap` | Session orientation once at start; repeat on context drift or mistakes |
| `code_mode` | Normal local work, always as a durable Execution |
| `task` | `list`/`get`/`cancel`/`dismiss` a published Task by `execution_id` |
| `wsl_exec` | Exceptional raw WSL2 shell; **needs separate explicit user permission** |

Shell work normally goes through `run_command` inside `code_mode`. `wsl_exec` is never a fallback for a Code Mode failure; its `user_authorized` flag only claims the caller had permission and never proves user approval — omitted or `false` is rejected with `POLICY.USER_AUTH_REQUIRED`, and the command is bounded to 600 s. Exact arguments come from the live tool schema.

Windows 11 boundary work: `~/.agents/skills/win11/SKILL.md`.

## ChatGPT Web response budget

Measured 2026-10-10 (`docs/runtime/timeouts.md`): 117 s replies arrived, 124 s failed. **120 s is a GPT-Dive operating assumption, not an OpenAI-confirmed limit.**

| Inside GPT-Dive | Value |
|---|---|
| `code_mode(auto)` inline wait | up to **114 s** |
| Server-side response handling | up to **117 s** |
| Arrival in ChatGPT Web | **not guaranteed** |

An Execution outlives the response connection. A transport failure or a lost reply is not proof the work failed or was cancelled, and a run with side effects must never be re-requested. Deadlines, lifetime and Task transition: `docs/runtime/timeouts.md`, `docs/runtime/CONTEXT.md`.

## Reading a real error

`code_mode` errors carry `category`, `code`, `message`, `detail`, `recovery`, plus `guidance` and `execution_id`. `MCP.SERVER.UNHANDLED` is a server-side tool error; a 502 or timeout with no Code Mode response is a transport-layer event. Tool listing and `bootstrap` are not execution evidence. When a result is unclear, inspect the existing execution and its side effects.

Evidence order: live MCP schema and generated declarations → `docs/runtime/` → these context files. Hands-on Code Mode training: `workflow/code-mode.md`.

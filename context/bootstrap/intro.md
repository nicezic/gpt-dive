# ChatGPT Web / GPT Dive — fresh session orientation

ChatGPT Web reaches the user's real WSL2 machine through the `@dive` MCP server. `~/gpt-dive` is the server source, not a ChatGPT sandbox. The session context the server reads is the `context/` directory inside this repository.

## Start

Call `bootstrap` once in a new session — and again on context drift, tool-usage mistakes, or stale/contradicting instructions. Then check the live tool schema, generated declarations, real files and Git state. Tool arguments or state remembered from an earlier conversation are not current evidence.

The reading order is exactly `bootstrap/preload.json`: **intro → USER_RULES → gpt-dive → code-mode → CAPABILITIES-map → search → code-mode-reminder → skills/INDEX**.

## Code Mode is not CPython

`code_mode` runs its `code` argument in Monty, a restricted Python interpreter, not a CPython process. Local files and shells are reached by awaiting registered capabilities. One `code_mode` call does one capability or one shell job, counting everything inside `code` + `PAYLOAD` + shell; pick the next call after reading the result. Put long source text and shell commands in `PAYLOAD` to keep the Monty code short. Preview every `code_mode` call to the user before making it. Details: `workflow/code-mode.md`.

## Long jobs and polling

A request that runs ~100 s or longer, polls every N seconds, asks for an ETA, or may lose its reply goes through the background-Task handling in `workflow/code-mode.md` before it starts. Check for an existing `execution_id` and for real progress metrics first, and promise only reporting you can actually deliver. Local periodic logs and ChatGPT-side periodic updates are different features; never promise automatic reporting or an ETA you cannot measure.

## Who owns what

| Need | Source |
|---|---|
| Permission, work principles, security | `USER_RULES.md` |
| MCP paths, `wsl_exec`, Web response budget | `workflow/gpt-dive.md` |
| Monty, payload, `auto`/`task`, TrackedTasks | `workflow/code-mode.md` |
| Choosing a capability | `workflow/code-mode-CAPABILITIES-map.md` |
| Code search, other skills | `skills/INDEX.md` |

The live tool schema is the contract; the current source and actual responses are the facts. On an error read `error.category/code/detail/recovery` and check existing executions and side effects before retrying. Prefer the smallest complete change and real verification.

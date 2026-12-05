# Code Mode — AI Usage Guide

This guide covers how to write and operate `code_mode` calls. For the implementation contract, capability registry internals, and filesystem/shell boundaries, see `docs/pydantic/code-mode.md`. For MCP tool selection and `wsl_exec` authorization, see `workflow/gpt-dive.md`. The live **Tool Schema / Generated Declarations** is the authority for exact parameter names and return types.

## 1. Execution Model

`code_mode(label, code, payload?, cwd?, delivery?, dedupe_key?)` creates one always-durable Execution (`execution_id`) and runs `code` inside **Pydantic Monty** (a restricted Python-like runtime, not full CPython). Host access goes through registered capabilities.

```text
ChatGPT Web
   │  code_mode(label, code, payload?, cwd?, delivery?, dedupe_key?)
   ▼
Durable Execution (one execution_id)
   ├─ Monty capability calls ──→ WSL2 host
   ├─ delivery="auto" (default) → wait up to 114 s inline; else publish same Execution as Task
   └─ delivery="task"           → publish Execution as Task immediately (no duplicate run)
```

- **Fresh state per call:** `CWD` (resolved working directory string, not process `chdir`) and `CAPABILITIES` (runtime reflection/fallback) are always injected. `PAYLOAD` exists only when outer `payload` (a string) is supplied.
- **JSON-safe return:** The final expression becomes `result` (`print()` is ignored). Do not guess CPython built-ins, `open()`, `subprocess`, or `asyncio.sleep`.
- **Approvals & previews:** Announce a one-line preview before every `code_mode` call (`USER_RULES.md`). Never invoke `gz64` or top-level `wsl_exec` without explicit user permission in the current conversation; never self-authorize or auto-fallback. Paid/model delegations (`agy_worker`, `subagent_call`, `peer_review`) require explicit approval and user-chosen model (`USER_RULES.md`).

## 2. Writing Calls

### One Call, One Task

Normally run **one capability per call**, and keep `run_command` to **one shell task**. Batching is judged by total operations across `code`, `PAYLOAD`, and shell commands—not code length. Inspect each result before choosing the next call. Use `asyncio.gather(...)` only for independent I/O with a clear speedup.

```json
{
  "label": "Read project README",
  "cwd": "/path/to/repo",
  "code": "text = await read_file(path='README.md', limit=12)\ntext[:500]"
}
```

- **Capability contract:** `await` async capabilities (`deadline_remaining()` is the only sync capability). Read dict results by key (`res["stdout"]`, not `res.stdout`).

### Use `PAYLOAD` for Text and Shell Commands

Put long Markdown, code fences, quoting-sensitive strings, or multi-line shell commands in outer `payload` and read `PAYLOAD` inside short `code`. `payload` is opaque input data—never a way to bypass approvals or `USER_RULES.md`.

```json
{
  "label": "Inspect Markdown payload",
  "payload": "# Notes\n\n```python\nprint('hello')\n```\n",
  "code": "{'chars': len(PAYLOAD), 'has_fence': '```python' in PAYLOAD}"
}
```

### Exact File Edits

`read_file` returns raw text by default (safe for `edit_file` and `json.loads`; pass `line_numbers=True` only for visual inspection). Always read the target text first—never guess `old_text`. Pass large replacements via `PAYLOAD`:

```python
await edit_file(
    path="docs/example.md",
    old_text="exact text verified via read_file",
    new_text=PAYLOAD,
)
```

### Large Result Recovery (`output_truncated=true`)

When `result` exceeds 32 KiB, `output_truncated=true` returns a 3-stage warning with a non-contiguous Head (<= 30 KiB) / Tail (<= 1 KiB) preview. **Never** use that preview as full content or a write/edit anchor. Page through the retained result in a new `code_mode` call using `output_guidance`'s `execution_id` and `offset`, continuing with `next_offset` until `None`—never rerun the original command:

```python
page = await read_execution_result(execution_id="exec_...", offset=0)
page
```

## 3. Delivery (`auto` vs `task`) and `TrackedTasks`

Execution lifetime and response delivery are decoupled (`docs/runtime/CONTEXT.md`, `docs/runtime/timeouts.md`):

- **`delivery="auto"` (default):** Waits up to **114 s** inline (within GPT Dive's **117 s** internal MCP response budget and **120 s** assumed tunnel budget—not guaranteed by OpenAI). If inline wait expires, Runtime publishes the **same** Execution as a Task without restarting it.
- **`delivery="task"`:** Publishes the Task immediately and returns `status="running"` with `execution_id`. Use upfront for work expected to take **>= ~100 s** or when you can do independent work in parallel. Use `dedupe_key` (<= 80 chars) if an operation must not run twice.
- **Work limits:** Execution work cutoff is **43,190 s** (12 h - 10 s; 12 h absolute lifetime). Child policy ceilings: `agy_worker` 360 s, `subagent_call` 600 s, `peer_review` 600 s, `run_command` 43,190 s (9 s cleanup reserve).

```json
{
  "label": "Run test suite",
  "cwd": "/path/to/repo",
  "delivery": "task",
  "payload": "uv run pytest -q",
  "code": "r = await run_command(command=PAYLOAD)\n{'exit_code': r['exit_code'], 'stdout': r['stdout'][-1200:], 'stderr': r['stderr'][-600:], 'truncated': r['truncated']}"
}
```

### Operating Published Tasks

`tracked_tasks` is a compact session snapshot attached to tool replies (`tracked_tasks_guidance` refreshes on change and every 9 calls), not a live push notification. Top-level MCP `task` (`list`, `get`, `cancel`, `dismiss`) is **not** a Monty capability.

1. **Before launch:** Check if the same work already has an `execution_id` or side effects; identify real progress metrics if available.
2. **Polling promises:** Separate `N`-second local logging, `N`-second `task(get)`, and `N`-second ChatGPT chat updates. Never promise automatic background chat messages after a turn ends, and never substitute `sleep N` + PID/CPU logs for chat polling.
3. **Evidence-based ETA:** Report progress/ETA only from measured completed vs. total units over timed intervals (include timestamp, assumptions, error factors). If only PID, CPU, empty stderr, or `elapsed_seconds` are known, report progress/ETA as unverified.
4. **While running:** Report `execution_id` and state, continue independent work, and check with `task(action="get", execution_id=...)` (~100 s cadence unless the user sets another).
5. **Pickup & verification:** On terminal state (`completed`/`failed`/`cancelled`/`lost`), fetch via `task(get)`. Because `status="completed"` means only that Monty finished, inspect `run_command` dict keys (`["exit_code"]`, `["stderr"]`, `["truncated"]`) and output artifacts. Dismiss with `task(dismiss)` only after handling results; never use `cancel` for cleanup.

## 4. Error Recovery and Safety Blocks

Inspect live `error.category`, `error.code`, `error.message`, `error.detail`, `error.recovery` (`correct_input`, `inspect_first`, `no_retry`, `ask_user`), and `guidance`:

| Error / Symptom | Required Action |
|---|---|
| `invalid_request` (no `execution_id`) | Rejected before acceptance; fix request fields. |
| `MontyTypingError` | Rejected before execution; fix `code`/args using `diagnostics[]` (`CoroutineType` = missing `await`). |
| `execution_error` / `non_json_result` | Inspect `detail`, upstream exception, and prior side effects before retrying. |
| Top-level timeout / 502 / lost reply | Execution outcome is unverified; inspect `task(list)` and prior side effects before any rerun. |

Runtime evidence lives in `~/.local/state/gpt-dive/runtime.sqlite3` and `executions/<execution_id>/` (5-day retention; `/tmp` 48 h; `docs/runtime/operations.md`). Query SQL aggregates or small samples—never dump full logs or DBs into context.

**Upstream safety check block:** (1) rerun `bootstrap()`, (2) compare `code`, `PAYLOAD`, and shell commands against `USER_RULES.md`, (3) report the violated rule, actual error, and fix to the user, (4) repair the call and continue.

## Map

- MCP tools, `wsl_exec` policy, 120 s assumption -> `workflow/gpt-dive.md`
- Capability selection (16 capabilities) -> `workflow/code-mode-CAPABILITIES-map.md`
- Code search -> `skills/INDEX.md` -> `workflow/search.md`
- Runtime lifecycle, deadlines, operations -> `docs/runtime/CONTEXT.md`, `docs/runtime/timeouts.md`, `docs/runtime/operations.md`
- Implementation contract -> `docs/pydantic/code-mode.md`

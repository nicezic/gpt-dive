# Code Mode — AI Usage Guide

How to write and operate `code_mode` calls. Implementation contract, capability registry internals and filesystem/shell boundaries: `docs/pydantic/code-mode.md`. MCP tool choice and `wsl_exec` authorization: `workflow/gpt-dive.md`. The live **Tool Schema / Generated Declarations** is the authority for exact parameter names and return types.

## 1. Execution model

`code_mode(label, code, payload?, cwd?, delivery?, dedupe_key?)` creates one always-durable Execution (`execution_id`) and runs `code` inside **Pydantic Monty**, a restricted Python-like runtime, not full CPython. Host access goes through registered capabilities.

- **Fresh state per call:** `CWD` (resolved working directory string, not process `chdir`) and `CAPABILITIES` (runtime reflection) are always injected. `PAYLOAD` exists only when outer `payload` (a string) is supplied.
- **JSON-safe return:** the final expression becomes `result` (`print()` is ignored). Do not guess CPython built-ins, `open()`, `subprocess` or `asyncio.sleep`.
- **Approvals and previews:** one-line preview before every call; `gz64`, top-level `wsl_exec` and paid/model delegations (`agy_worker`, `subagent_call`, `peer_review`) need explicit user permission, never a self-authorized fallback (`USER_RULES.md`).

## 2. Writing calls

Normally run **one capability per call**, and keep `run_command` to **one shell task**. Batching is judged by total operations across `code`, `PAYLOAD` and shell commands, not code length. Inspect each result before choosing the next call. Use `asyncio.gather(...)` only for independent I/O with a clear speedup.

```json
{
  "label": "Read project README",
  "cwd": "/path/to/repo",
  "code": "text = await read_file(path='README.md', limit=12)\ntext[:500]"
}
```

`await` async capabilities — `deadline_remaining()` is the only sync one — and read dict results by key (`res["stdout"]`, not `res.stdout`).

### PAYLOAD for text and shell commands

Put long Markdown, code fences, quoting-sensitive strings or multi-line shell commands in outer `payload` and read `PAYLOAD` inside short `code`. `payload` is opaque input data, never a way to bypass approvals or `USER_RULES.md`.

### Exact file edits

`read_file` returns raw text by default (safe for `edit_file` and `json.loads`; pass `line_numbers=True` only for visual inspection). Always read the target text first — never guess `old_text`. Pass large replacements via `PAYLOAD`:

```python
await edit_file(path="docs/example.md", old_text="exact text verified via read_file", new_text=PAYLOAD)
```

### Large result recovery (`output_truncated=true`)

A `result` over 32 KiB returns `output_truncated=true` with a non-contiguous head (<= 30 KiB) / tail (<= 1 KiB) preview. **Never** use that preview as full content or as a write/edit anchor. Page the retained result in a new call with `output_guidance`'s `execution_id` and `offset`, continuing until `next_offset` is `None` — never rerun the original command:

```python
page = await read_execution_result(execution_id="exec_...", offset=0)
page
```

## 3. Delivery and TrackedTasks

- **`delivery="auto"` (default):** waits up to 114 s inline; when that expires, Runtime publishes the **same** Execution as a Task without restarting it.
- **`delivery="task"`:** publishes the Task immediately and returns `status="running"` with `execution_id`. Use it upfront for work expected to take **>= ~100 s**, or when you can do independent work in parallel. Use `dedupe_key` (<= 80 chars) if an operation must not run twice.
- **Work limits:** Execution work cutoff **43,190 s** (12 h - 10 s, leaving a 10 s cleanup reserve; a `run_command` refuses to start with <= 9 s left). Child policy ceilings: `agy_worker` 360 s, `subagent_call` 600 s, `peer_review` 600 s, `run_command` 43,190 s.

```json
{
  "label": "Run test suite",
  "cwd": "/path/to/repo",
  "delivery": "task",
  "payload": "uv run pytest -q",
  "code": "r = await run_command(command=PAYLOAD)\n{'exit_code': r['exit_code'], 'stdout': r['stdout'][-1200:], 'stderr': r['stderr'][-600:], 'truncated': r['truncated']}"
}
```

`tracked_tasks` is a compact session snapshot attached to tool replies (`tracked_tasks_guidance` refreshes on change and every 9 calls), not a push notification. Top-level `task` (`list`, `get`, `cancel`, `dismiss`) is **not** a Monty capability.

1. **Before launch:** check whether the same work already has an `execution_id` or side effects, and identify real progress metrics.
2. **Polling promises:** separate `N`-second local logging, `N`-second `task(get)` and `N`-second chat updates. Never promise automatic messages after a turn ends, and never substitute `sleep N` plus PID/CPU logs for chat polling.
3. **Evidence-based ETA:** report progress only from measured completed versus total units over timed intervals. If only PID, CPU, empty stderr or `elapsed_seconds` are known, call progress and ETA unverified.
4. **While running:** report `execution_id` and state, continue independent work, and check with `task(action="get", execution_id=...)` (~100 s cadence unless the user sets another).
5. **Pickup and verification:** on terminal state (`completed`/`failed`/`cancelled`/`lost`) fetch with `task(get)`. `status="completed"` only means Monty finished, so inspect `run_command` keys (`exit_code`, `stderr`, `truncated`) and output artifacts. Dismiss with `task(dismiss)` only after handling results; never use `cancel` for cleanup.

## 4. Error recovery and safety blocks

Read live `error.category`, `error.code`, `error.message`, `error.detail`, `error.recovery` (`correct_input`, `inspect_first`, `no_retry`, `ask_user`) and `guidance`:

| Error / symptom | Required action |
|---|---|
| `invalid_request` (no `execution_id`) | Rejected before acceptance; fix request fields. |
| `MontyTypingError` | Rejected before execution; fix `code`/args using `diagnostics[]` (`CoroutineType` = missing `await`). |
| `execution_error` / `non_json_result` | Inspect `detail`, the upstream exception and prior side effects before retrying. |
| Top-level timeout, 502, lost reply | Outcome unverified; inspect `task(list)` and prior side effects before any rerun. |

Runtime evidence lives in `~/.local/state/gpt-dive/runtime.sqlite3` and `executions/<execution_id>/` (5-day retention; `/tmp` 48 h; `docs/runtime/operations.md`). Query aggregates or small samples — never dump full logs or databases into context.

**Upstream safety check block:** (1) rerun `bootstrap()`, (2) compare `code`, `PAYLOAD` and shell commands against `USER_RULES.md`, (3) report the violated rule, the actual error and the fix, (4) repair the call and continue.

## Map

- MCP tools, `wsl_exec` policy, response budget -> `workflow/gpt-dive.md`
- Capability selection (16 capabilities) -> `workflow/code-mode-CAPABILITIES-map.md`
- Code search -> `skills/INDEX.md` -> `workflow/search.md`
- Runtime lifecycle, deadlines, operations -> `docs/runtime/CONTEXT.md`, `docs/runtime/timeouts.md`, `docs/runtime/operations.md`
- Implementation contract -> `docs/pydantic/code-mode.md`
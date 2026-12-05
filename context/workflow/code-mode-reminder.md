# Code Mode — Reminder

Schema / Generated Declarations and `workflow/code-mode.md` govern.

- **One call, one task:** One capability (or one `run_command` task) across `code`, `PAYLOAD`, and shell; inspect first. `asyncio.gather` only for independent I/O with clear gain.
- **Preview & approvals:** One-line preview before each `code_mode` call. Never run `gz64` or `wsl_exec` without explicit user permission; `agy_worker`/`subagent_call`/`peer_review` need explicit approval + user-chosen model.
- **Monty & PAYLOAD:** Not CPython: `await` capabilities (`deadline_remaining()` is sync); JSON-safe final expr (`print()` ignored); `r["stdout"]`. Put long/quoted text or commands in `payload`/`PAYLOAD`. Read `old_text` before `edit_file`.
- **Tasks (114/117 s):** `auto` waits 114 s inline (117 s budget); use `delivery="task"` for >= ~100 s work and keep `execution_id`. `tracked_tasks` is a snapshot. Poll via `task(get)`; ETA only from measured rate/total. Check `exit_code`/`stderr`/`truncated`/artifacts before `task(dismiss)`.
- **Truncated:** On `output_truncated=true`, never use preview as source/edit anchor; page via `read_execution_result` until `next_offset` is `None`; never rerun.

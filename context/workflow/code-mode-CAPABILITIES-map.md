# Code Mode — Capability Map

Use this table only to pick a capability. Check the live `code_mode` Tool Description (**Generated Declarations**) for exact parameters and return types; `CAPABILITIES` provides runtime reflection. All capabilities require `await` except `deadline_remaining()`. Usage, `PAYLOAD`, and Task rules: `workflow/code-mode.md`.

| Purpose | Capability | Notes |
|---|---|---|
| Read / write / exact edit | `read_file`, `write_file`, `edit_file` | `read_file` returns raw text by default (`line_numbers=True` for numbered view; rejects >= 1 GB) |
| Page retained Code Mode output | `read_execution_result` | Read-only UTF-8 paging (`execution_id`, `offset`, `limit<=24576`); follow `next_offset` until `None` |
| Directory / file metadata & search | `list_directory`, `file_info`, `find_files`, `create_directory` | `find_files` rejects broad roots `/` and `/mnt/c` |
| Regex content search | `search_files` | Rejects broad roots `/` and `/mnt/c` |
| Local shell command | `run_command` | Returns `{exit_code, stdout, stderr, duration_ms, truncated}` |
| Semantic / call-graph code search | `run_command` (`probe`, `codegraph`) | Follow `workflow/search.md` |
| Delegated worker / subagent / review | `agy_worker`, `subagent_call`, `peer_review` | Explicit user approval & user-chosen model required (`USER_RULES.md`) |
| Conduit room response / remaining budget | `council_emit`, `deadline_remaining` | `deadline_remaining()` is sync (no `await`); returns remaining work seconds |
| Compressed shell execution | `gz64` | **USER-RESTRICTED**: explicit current-turn user permission only; requires exact `user_permission` string (`USER_RULES.md`) |

Top-level `task` (`list`, `get`, `cancel`, `dismiss`) and `wsl_exec` (forbidden without explicit user permission) are outer MCP tools, not Monty capabilities.

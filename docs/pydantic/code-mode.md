# Code Mode × Pydantic Monty

> Repository implementation contract. Runtime lifecycle and deadline ownership are in `docs/runtime/`; AI usage rules belong in `context/workflow/code-mode.md`.

## Execution flow

```text
code_mode(label, code, payload?, cwd?, delivery?, dedupe_key?)
  -> always-durable Execution
  -> code_mode_worker
  -> fresh AsyncMonty runtime + fresh CallableRegistry (16 capabilities)
```

Durability and Task lifecycle (`task`) stay outside Monty; there are no Task capabilities or `BACKGROUND` flag inside the registry.

`build_code_registry(default_cwd, *, record)` constructs one registry per Execution with `effective_cwd = Path(default_cwd).expanduser().resolve()` (or `Path.home().resolve()`). `code_mode_worker.py` reconstructs the registry after `execution_worker.py` wins the `accepted -> running` CAS claim.

The Monty environment receives:
- `CWD`: resolved default working directory string;
- `CAPABILITIES`: runtime signature/docstring metadata (`registry.describe()`);
- `PAYLOAD`: string, injected only when outer `payload` is provided.

`print()` output is discarded (`print_callback` no-op); the final JSON-safe expression is returned as `result`.

## Capability registry (16)

```text
FileSystem (8)
├─ read_file(path, offset?, limit?, line_numbers?, raw?)
├─ write_file(path, content, expected_hash?)
├─ edit_file(path, old_text, new_text, expected_hash?)
├─ list_directory(path?) / search_files(pattern, path?, include_glob?) / find_files(pattern, path?)
└─ create_directory(path) / file_info(path)

Execution result (1)
└─ read_execution_result(execution_id, offset?, limit?)

Agent and model (3)
├─ agy_worker(task, model?, cwd?, conversation_id?)
├─ subagent_call(alias, task, output_tokens_limit?, cwd?)
└─ peer_review(alias, prompt, cwd?)

Other (4)
├─ council_emit(council_dir, message, expected_head?)
├─ run_command(command)
├─ gz64(payload, user_permission)
└─ deadline_remaining()
```

The three agent/model capabilities accept no caller `timeout`; Runtime passes each worker `min(policy, remaining work budget)`.

## Static checking and single authority

`CapabilityDefinition.from_callable` wraps each capability with Pydantic AI's `Tool` and feeds four surfaces from one definition:

- outer `code_mode` tool description (`model_catalog()`);
- Monty `type_check_stubs()` (`skip_type_check=False`, `type_check_format="json"`);
- runtime argument (`validate_arguments`) and return (`validate_return`) validation;
- in-Monty `CAPABILITIES` reflection.

There are no argument aliases or silent repairs; invalid types or unknown parameters fail in Monty type-checking or host validation.

## Filesystem boundary

GPT Dive binds `pydantic_ai_harness.FileSystem(root_dir="/", ...)` with `CWD` resolution for relative paths:

- reads/writes follow OS permissions except `filesystem_policy.py` secret/credential denies;
- `search_files` and `find_files` reject `/` and `/mnt/c` as too broad;
- `read_file` returns exact raw UTF-8 text by default (`line_numbers=False`, `raw=None`), rejects files `>= 1_000_000_000` bytes, NUL bytes, and invalid UTF-8, and exposes `line_numbers=True` (or `raw=False`) for Harness numbered view;
- `write_file` / `edit_file` keep `expected_hash` optimistic concurrency checks;
- `HostFileSystemOS` applies the same secret-path denial to direct Monty `Path` primitives.

## Direct command capability

`run_command(command)` runs one `/bin/bash -lc` subprocess under the owning Execution:

- `cwd`: Execution `CWD`; `PATH`: `guard-bin` then mise shims, user bins, and inherited `PATH`;
- stripped provider/API secrets (`DENIED_MODEL_ENV_PATTERNS`);
- timeout: `min(43190s, remaining work budget) - 9s` cleanup reserve (`SIGTERM` 4s -> `SIGKILL` 4s -> reap);
- streams spooled privately under `/tmp/gpt-dive-run-command/<execution_id>/<ordinal>/` (`0600`, <= 8 MiB per stream);
- returns full spooled `{exit_code, stdout, stderr, duration_ms, truncated}` into Monty (outer MCP `CodeModeCompleted` response is separately capped at 32 KiB in `mcp_models.py`);
- attempts to persist `run_command_evidence` in SQLite without returning private paths or replacing the result on DB failure.

`systemd-run --user` sibling units intentionally leave GPT Dive Runtime and its Execution/Task/deadline guarantees.

## Subagent workspace bundle

`subagent_call` spawns `gpt_dive.subagent_worker` with:

```text
LocalWorkspace(workspace)
FileSystem(root_dir=workspace)
Shell(env=..., denied_env_patterns=..., default_timeout=60.0, max_output_chars=50_000)
RepoContext(nested_traversal=True)
ToolOutputLimits(Band(over=8_000, action=Spill(then=Truncate())), store=LocalFileStore(cleanup_after=48h))
```

## References

- `src/gpt_dive/code_runtime.py`, `src/gpt_dive/code_capabilities.py`, `src/gpt_dive/code_file_read.py`
- `src/gpt_dive/command_runtime.py`, `src/gpt_dive/filesystem_policy.py`, `src/gpt_dive/subagent_worker.py`
- [Runtime architecture](../runtime/architecture.md), [Runtime timeouts](../runtime/timeouts.md)

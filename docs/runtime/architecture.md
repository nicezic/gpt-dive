# GPT Dive Runtime Architecture

> 현재 구현 지도. Domain language는 [CONTEXT.md](CONTEXT.md), 결정 근거는 [ADR 0004](adr/0004-always-durable-code-mode-runtime.md), 정확한 clock 산식은 [timeouts.md](timeouts.md)가 소유한다.

## 목적

GPT Dive는 ChatGPT Web이 사용자의 WSL2 환경을 다루되 단일 MCP 응답 수명에 작업을 묶지 않도록, 로컬 durable Execution과 bounded Task awareness를 분리한다.

```text
ChatGPT Web
      │ MCP
      ▼
bootstrap      code_mode / task                 wsl_exec
                     │                             └─ bounded raw shell (600s)
                     ▼
SQLite Execution control plane ───────────────┐
      │ accepted                              │ published Task
      ▼                                       ▼
Worker claim CAS                         TrackedTasks
      │                                       │
      ▼                                       └─ list / get / cancel / dismiss
Monty + 16 capabilities
      │
      ▼
local WSL2 + retained artifacts
```

## Web MCP surface

- `bootstrap()`: `context/bootstrap/preload.json` 기반 fresh-session preload 로드 (`context/bootstrap/reminder.json`은 12 tool call마다 부가).
- `code_mode(label, code, payload?, cwd?, delivery=auto|task, dedupe_key?)`: durable Execution 생성. `auto`는 bounded inline wait 뒤 result 또는 Task 반환, `task`는 즉시 publish.
- `task(request)`: `list`, `get`(비파괴 조회), `cancel`(명시적 취소), `dismiss`(terminal awareness 제거).
- `wsl_exec(command, cwd?, user_authorized)`: 비상용 raw shell (`user_authorized=true` 없으면 `POLICY.USER_AUTH_REQUIRED`, 600s 제한).

모든 입력 모델은 `extra="forbid"`로 알 수 없는 property를 거부한다. `code_mode` 출력은 `status=completed|running|failed` discriminated union이다.

## 수락과 실행

```text
request/input artifact 원자 기록 → SQLite accepted row commit → Execution Worker spawn
  → accepted → running CAS
       ├─ 거부 → 사용자 code 없이 종료
       └─ 성공 → request 적재 후 command spawn → stdout/stderr + outcome.json + terminal SQLite transition
```

SQLite(`runtime.sqlite3`)가 lifecycle 권위다. 정상 backend는 `KillMode=control-group`을 적용한 transient `systemd --user` unit(`gpt-dive-execution-<id>.service`)이며, user systemd 부재 시 Popen + Linux `PR_SET_CHILD_SUBREAPER` backend로 descendant를 containment한다.

## Lifecycle과 복구

```text
Execution state: accepted → running → {completed, failed(reason), cancelled, lost}
Task awareness : unpublished → published → dismissed
```

두 축은 독립적이다. Runtime 시작 및 조회 시 non-terminal row를 Worker/outcome 증거와 대조(reconcile)한다:

- claim되지 않은 stale `accepted`(launch grace 30s 경과) → `failed(reason=launch_interrupted)`
- claim 이후 Worker와 outcome 확정 불가 → `lost`
- 어떤 state에서도 자동 replay/retry 없음

## Code Mode

각 Execution은 fresh `AsyncMonty` 프로그램을 실행한다. 환경에는 `CWD`, live `CAPABILITIES` metadata, caller 제공 시 `PAYLOAD`가 주입된다. `CallableRegistry`는 Pydantic AI `Tool` API로 입력 스키마·검증·Monty 타입 스텁·선언문을 단일 정의에서 생성한다.

```text
FileSystem (8)        : read_file / write_file / edit_file / list_directory / search_files / find_files / create_directory / file_info
Execution result (1)  : read_execution_result
Agent and model (3)   : agy_worker / subagent_call / peer_review
Other (4)             : council_emit / run_command / gz64 / deadline_remaining
```

`agy_worker`, `subagent_call`, `peer_review`에는 caller `timeout` 인자가 없으며 Runtime이 `min(policy, 남은 work budget)`을 전달한다.

### Filesystem 경계

- Relative path는 `cwd` 기준이며, FileSystem과 Monty `HostFileSystemOS`가 동일 secret/credential deny 패턴을 적용한다.
- `search_files`/`find_files`는 `/`와 `/mnt/c` 루트 검색을 거부한다.
- `read_file`은 기본 raw UTF-8 텍스트(`line_numbers=False`)를 반환하며 1 GB(`1_000_000_000` bytes) 이상, NUL, 잘못된 UTF-8을 거부한다(ADR 0011). 줄번호 보기는 `line_numbers=True`(또는 `raw=False`)를 사용한다.
- `write_file`/`edit_file`은 Harness `expected_hash` 낙관적 잠금을 유지한다.
- Monty 내부 데이터는 잘리지 않으며, 최종 MCP 응답만 32 KiB(`mcp_models.py`)로 제한된다.

### Direct command 경계 (`run_command`)

`run_command(command)`는 Execution `cwd`, secret이 제거된 환경(`DENIED_MODEL_ENV_PATTERNS`), shared `PATH`(`guard-bin` → `~/.local/share/mise/shims` → `~/.local/bin` → `~/.cargo/bin` → inherited `PATH`), 남은 work budget을 상속한다. stdout/stderr는 `/tmp/gpt-dive-run-command/`에 stream별 8 MiB까지 spool한 뒤 전체 spooled 내용을 Monty dict(`exit_code`, `stdout`, `stderr`, `duration_ms`, `truncated`)로 반환하고 SQLite `run_command_evidence`에 저장을 시도한다.

## Error Handling

오류는 최초 발생 지점에서 `category`, `code`, `message`, `detail`, `recovery`로 정규화되어 Worker → `ExecutionManager` → MCP 응답으로 그대로 전달된다.

- `MontyTypingError`는 `type_check_format="json"` 기반 `diagnostics[]`(공개 최대 8건, 전체 `diagnostics_total`)를 보존한다.
- `runtime.sqlite3`의 `error_events`는 Execution당 최초 오류 1행(`execution_id UNIQUE`)을 저장하며, 민감한 원문 대신 분류·진단 코드만 보관해 artifact 만료 후에도 유지한다.
- Capability `ok=false`나 셸 종료 코드만으로 Code Mode Execution 실패로 간주하지 않는다.
- 전송 경계는 [mcp-stdio-lifecycle.md](mcp-stdio-lifecycle.md), 통계 SQL은 [operations.md](operations.md)를 참고한다.

## Runtime 밖 위임과 Conduit

- `systemd-run --user --unit=gd-detached-<name> --collect ...`는 GPT Dive Runtime 밖 sibling unit을 생성하며 Execution/Task/deadline 보장을 받지 않는다.
- [Conduit](../conduit/README.md)(`@c` 및 `conduit/room/`)는 동일한 `ExecutionManager`와 `TrackedTasks` projection을 공유하며, Redis는 lifecycle 권위가 아닌 event fan-out 계층이다.

## Source map

```text
src/gpt_dive/
├─ app.py                 MCP tools, strict schemas, inline delivery, TrackedTasks, middleware
├─ wiki_bootstrap.py      context/ preload and periodic reminder loader
├─ model_registry.py      aliases and Pydantic AI provider routes
├─ worker_subprocess.py   credentialed worker launch, JSON envelope, process-group cleanup
├─ execution_store.py     SQLite lifecycle, Task awareness, run_command_evidence, error_events
├─ execution_manager.py   launch, observe, cancel, recover, retention cleanup, error projection
├─ execution_worker.py    claim-before-code, subreaper process-tree containment
├─ code_mode_worker.py    Monty diagnostics, durable worker envelope
├─ mcp_models.py          public Pydantic models, 32 KiB output bounding, diagnostics cap
├─ code_mode_errors.py    error categories and recovery guidance
├─ code_mode_protocol.py  worker envelope protocol version constant
├─ code_runtime.py        AsyncMonty runtime, CallableRegistry, async task tracking
├─ code_capabilities.py   16 Code Mode capabilities
├─ code_file_read.py      raw UTF-8 read adapter
├─ filesystem_policy.py   secret-path denies and HostFileSystemOS
├─ command_runtime.py     run_command and wsl_exec process/spool runtime
├─ agy_worker.py          agy CLI worker
├─ subagent_runtime.py / subagent_worker.py
├─ model_call.py / model_call_worker.py
├─ runtime_diagnostics.py / runtime_env.py / process_identity.py
└─ conduit/               @c transport and Git-backed Room
```

## 참고 문서

- [ADR 0004](adr/0004-always-durable-code-mode-runtime.md), [ADR 0005](adr/0005-code-mode-output-contract.md)
- [timeouts.md](timeouts.md), [operations.md](operations.md), [code-mode.md](../pydantic/code-mode.md)

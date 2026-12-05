# GPT Dive Runtime Deadline

> 현재 clock ownership과 containment 계약. `app.py`, `execution_manager.py`, `execution_worker.py`, `command_runtime.py`, `code_capabilities.py`가 구현한다.

## Clock 구조

2026-10-10 `wsl_exec` 실측에서 117초 응답은 도착했고 124초는 실패했다. OpenAI의 실제 `response_timeout`은 미확인이며, **120초는 GPT Dive가 운영상 가정한 응답 예산**이지 보장 한도가 아니다. Durable work lifetime은 이 전송 예산과 독립적이다.

```text
t=0       accepted Execution commit
├─ 114s   delivery=auto inline wait 종료 → cutoff 이후 완료돼도 같은 Execution을 Task로 publish
├─ 117s   GPT Dive 내부 MCP response deadline (인수·관측·shaping 한도)
├─ 43190s Execution work cutoff (12h - 10s) → TERM → KILL → drain/reap → failed(deadline_exceeded)
└─ 43200s absolute Execution lifetime (12h; systemd RuntimeMaxSec=43200s, TimeoutStopSec=10s)
```

`delivery=task`는 launch 시 즉시 publish해 `status="running"`을 반환한다. Transport loss나 waiter 취소가 감지돼도 Execution은 계속 실행되며 Task가 publish된다.

## Execution lifetime과 복구

모든 Execution은 `accepted` commit 시 `work_deadline_at = accepted_at + 43190s`, `absolute_deadline_at = accepted_at + 43200s`를 고정 기록한다. Work cutoff 도달 시 `state="failed"`, `reason="deadline_exceeded"`로 종료된다.

Restart recovery는 wall-clock deadline을 재설정하지 않는다.

- 미claim `accepted`(30초 launch grace 경과) → `failed(reason=launch_interrupted)`
- claim 후 Worker/outcome 미확인 → `lost` (replay/retry 없음)

## Child capability budget

모델은 `agy_worker`, `subagent_call`, `peer_review`, `run_command`에 `timeout`을 넘길 수 없으며, Runtime이 `min(capability policy, 남은 Execution work budget)`을 전달한다.

| Capability | Policy 상한 | 비고 |
|---|---:|---|
| `agy_worker` | 360초 | |
| `subagent_call` | 600초 | |
| `peer_review` | 600초 | |
| `run_command` | 43,190초 | 자체 cleanup 9초 예약 (`command wait = budget - 9s`; `SIGTERM 4s → SIGKILL 4s → reap`) |

`deadline_remaining()`은 남은 work budget(초)을 read-only로 반환한다. `run_command`는 남은 시간이 9초 이하면 시작을 거부한다.

## Retention clock

- Execution terminal artifact와 SQLite `run_command_evidence`: **5일** 보존.
- `/tmp/gpt-dive-run-command/` working evidence: `accepted_at` 기준 **48시간** 후 cleanup.
- Cleanup은 Runtime 시작 시와 이후 새 Execution 시작 시 하루 최대 1회 실행한다.
- 아직 dismiss하지 않은 Task의 artifact가 만료되면 row를 지우지 않고 `lost(reason=retention_expired)`로 남긴다.

## Boundary 진단

- ~114초에 Task 반환: 정상 inline delivery cutoff.
- 최상위 timeout / 502: 실행 실패로 단정하지 말고 `task(list)`와 로그(`operations.md`, `mcp-stdio-lifecycle.md`)를 먼저 확인한다.
- `failed(reason=deadline_exceeded)`: 43,190s work cutoff 도달.

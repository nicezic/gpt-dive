# GPT Dive Runtime Context

GPT Dive Runtime은 inline MCP 응답이 유실돼도 안전한 durable Code Mode execution 수명과 bounded awareness projection을 소유한다.

## Mental model

```text
code_mode request
      │
      ▼
Execution을 durable하게 수락                         one execution_id
      │
      ▼
Worker가 Execution을 claim한 뒤 사용자 code 실행     구현 세부사항
      │
      ├─ inline wait 안에 result 전달 ─────────────→ Task 없음
      ├─ 즉시 awareness 요청 ─────────────────────→ Task publish
      └─ inline wait / transport가 먼저 종료 ─────→ Task publish
                                                        │
                                                        ▼
                                              TrackedTasks projection
                                                        │
                                                        ▼
                                                 명시적 dismiss
```

Publication은 기존 Execution을 드러내는 방식만 바꾸며, 작업을 이동·재실행·재시작하지 않는다.

## 용어

### Execution

수락된 Code Mode 실행마다 생성되는 durable runtime record다. 수락, lifecycle state(`accepted`, `running`, `completed`, `failed`, `cancelled`, `lost`), deadline, cancellation, 결과/artifact retention, 단일 공개 `execution_id`를 소유한다.

### Worker

하나의 Execution을 수행하는 OS process 또는 transient systemd unit이다. `accepted` Execution을 원자적으로 claim한 뒤에만 사용자 code를 실행한다. 공개 identity가 아닌 구현 세부사항이다.

### Task

결과가 inline으로 전달되지 않는 Execution을 위한 공개 awareness object다. `delivery="task"` 요청 시 또는 결과 전달 전 inline wait/transport 종료 시 publish되며, terminal state 뒤에도 명시적 dismiss 전까지 유지된다.

### Task publication

Execution을 Task lifecycle과 `TrackedTasks`에 보이게 만드는 delivery 결정이다. Failure, retry, execution-state 전이가 아니다.

### Inline wait

`code_mode(delivery="auto")`가 결과를 직접 반환하기 위해 기다리는 bounded wait다. 만료돼도 Execution은 취소되지 않는다.

### TrackedTasks

Publish됐고 아직 dismiss되지 않은 Task의 session-scoped compact projection(`TrackedTaskView`)이다. 활성 Task가 있을 때만 `tracked_tasks`가 포함되며, `tracked_tasks_guidance`는 Task 집합·상태가 바뀔 때와 이후 9회 호출마다 재출력된다.

### CodeModeOutput

`code_mode`와 `task(get)`이 반환하는 `status` 기반 discriminated union이다.

- `status="completed"`: `result`에 최종 JSON 표현식 전달. MCP 공개 결과가 32 KiB를 초과하면 `output_truncated=true`, `output_guidance`, 경고(🚨 1/3, 2/3, 3/3)가 포함된 Head(최대 30 KiB)/Tail(최대 1 KiB) 미리보기만 반환한다. 원본은 새 Code Mode에서 `read_execution_result(execution_id, offset, limit)`로 이어 읽는다.
- `status="running"`: `state`, `elapsed_seconds`, `guidance` 제공.
- `status="failed"`: `error: {category, code, message, detail?, recovery?, http_status?, diagnostics?, diagnostics_total?}`와 `guidance` 제공. 수락 전 거절(`invalid_request`)은 `execution_id`가 없다.

오류는 최초 발생 지점에서 `category`, `code`, `recovery`(`correct_input` | `inspect_first` | `no_retry` | `ask_user`)를 정규화해 그대로 전달한다. `MontyTypingError`의 `diagnostics[]`는 최대 8건과 `diagnostics_total`을 포함한다. `model`은 Pydantic AI 하위 Worker 오류 영역이며 확인된 경우에만 `http_status`를 싣는다. `print()`만 사용한 정상 Monty 결과 `null`은 실패가 아니다.

운영 로그는 `CODEMODE outcome=… execution_id=… request=…` 및 `TASK publish|cancel|dismiss execution_id=…` 형식으로 남기며 원본 코드와 Payload는 기록하지 않는다.

### Lost

실행이 시작된 뒤 Runtime이 backing Worker나 retained result를 더는 관찰할 수 없는 terminal Execution state다. Lost 작업은 추측·replay·retry하지 않는다.

## 불변조건

1. 수락된 모든 Code Mode run은 사용자 code보다 먼저 durable Execution을 가진다.
2. `execution_id`만 공개 lifecycle identity다. Task는 별도 ID를 만들지 않는다.
3. Publication과 dismissal은 execution state를 바꾸지 않는다.
4. Worker는 `accepted → running` CAS에 성공한 뒤에만 사용자 code를 실행한다.
5. Runtime은 사용자 code를 자동 replay/retry하지 않는다.
6. Transport loss는 cancellation이 아니다. 명시적 `task(cancel)`만 Execution을 취소한다.
7. `task(get)`은 비파괴 조회며, 명시적 `task(dismiss)`만 Task awareness를 제거한다.
8. SQLite가 control-plane state의 권위다. Filesystem artifact는 보조 증거일 뿐 별도 lifecycle truth가 아니다.

## 경계

`systemd-run --user`로 명시적으로 위임한 sibling unit은 자체 supervisor lifecycle을 가지며 GPT Dive의 Execution, Task, TrackedTasks, retention, deadline 보장을 받지 않는다.

## 참고 문서

- [ADR 0004](adr/0004-always-durable-code-mode-runtime.md), [ADR 0005](adr/0005-code-mode-output-contract.md)
- [architecture.md](architecture.md), [timeouts.md](timeouts.md), [operations.md](operations.md)
- `src/gpt_dive/app.py`, `src/gpt_dive/execution_manager.py`, `src/gpt_dive/mcp_models.py`

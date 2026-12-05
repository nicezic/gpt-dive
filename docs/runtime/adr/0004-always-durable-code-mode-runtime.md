---
title: ADR 0004 — Durable Execution and Task Lifecycle
created: 2026-08-27
updated: 2026-10-20
type: decision
status: accepted
---

# ADR 0004 — Durable Execution and Task Lifecycle

## Decision

모든 `code_mode` 요청은 사용자 코드를 시작하기 전에 SQLite에 단일 `Execution`으로 수락한다. MCP 응답의 유실이나 timeout은 그 수명을 소유하지 않는다. `Worker`는 claim CAS 이후 실행하고, `Task`는 필요할 때 같은 `execution_id`를 공개하는 인지 객체일 뿐 독립 작업이 아니다.

~~~text
code_mode(label, code, delivery=auto|task)
  → SQLite Execution (accepted) → Worker claim → Monty
                   ├─ inline 완료 → completed
                   └─ Task 공개  → task(list/get/cancel/dismiss) (같은 execution_id)
~~~

- `delivery=auto|task`는 실행 종류가 아니라 결과 전달/Task 공개 방식이다.
- SQLite가 lifecycle의 유일한 권위이며 파일과 로그는 증거다.
- `task(get)`은 비파괴 조회, `task(dismiss)`는 terminal Task 인지를 정리한다.
- 응답 손실이나 불확실한 부작용을 이유로 자동 replay/retry하지 않는다.
- `run_command`는 부모 Execution의 예산·취소 경계 안에서 실행한다. 명시적으로 위임한 외부 `systemd-run --user` sibling unit은 이 보장 밖이다.
- `bootstrap`, `task`, `wsl_exec`는 Monty Capability가 아니라 top-level MCP 도구다.

## Why

실행 수락 전 코드 시작은 crash window를 만들고, 별도 `task_id`와 파일/DB 이중 권위는 상태를 갈라놓으며, 네트워크 오류 뒤 자동 재시도는 부작용을 중복시킬 수 있다.

## Rejected

- timeout 후 foreground를 detach하거나 `nohup`으로 자동 이관
- 별도 Task DB/ID 또는 항상 Task 발행
- `failed`/`lost` 자동 재시도
- 모델이 서버 deadline을 선택하거나 Task lifecycle을 Monty 안에 구현

## Ownership

시간/cleanup은 [timeouts](../timeouts.md), 상태/복구는 [CONTEXT](../CONTEXT.md)·[operations](../operations.md), 출력 계약은 [ADR 0005](0005-code-mode-output-contract.md), 수동 polling 없는 인지는 [ADR 0006](0006-tracked-tasks-connector-projection.md)을 따른다.

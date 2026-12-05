---
title: ADR 0001 — Conversation-Driven Task Awareness
created: 2026-08-16
updated: 2026-10-20
type: decision
status: accepted
---

# ADR 0001 — Conversation-Driven Task Awareness

## Decision

ChatGPT Web의 사용자 대화와 일반 도구 호출을 **Task 상태를 다시 보는 자연스러운 기회**로 사용한다. 별도 서버 push나 매번 명시적인 polling 호출을 강제하지 않는다.

~~~text
Task를 가진 Execution 시작 → SOL은 다른 일 진행
    → 후속 정상 도구 호출에 compact TrackedTasks snapshot
    → 필요할 때 기존 execution_id로 결과 조회(get)
    → terminal 상태에서 명시적 dismiss
~~~

- Task/Execution 상태와 ID는 **GPT Dive Runtime의 SQLite**가 소유한다([Runtime ADR 0004](../../runtime/adr/0004-always-durable-code-mode-runtime.md)).
- Conduit는 `@c` 대화/이벤트 프로토콜과 Room 화면을 소유하며, 별도 `TaskStore`나 `task_id`를 만들지 않는다.
- `get`은 비파괴 조회며, 의도한 정리만 `dismiss`한다.
- Passive awareness의 실제 carrier와 생략 규칙은 [Runtime ADR 0006](../../runtime/adr/0006-tracked-tasks-connector-projection.md)이 소유한다.
- Opportunistic Evidence Pickup(OEP)은 알림을 받은 AI가 근거를 검토·활용하는 운영 원칙이지 별도 자동 수집 서비스가 아니다.

## Why

Web 대화가 계속되는 동안 장시간 작업을 기다리느라 멈추지 않으면서, 모델에 실제로 보이는 structured tool result 경로(`TrackedTasks`)를 통해 비파괴적으로 결과를 회수하기 위함이다.

## Rejected

- 서버 push 또는 주기적 polling 의무화
- Conduit 전용 durable 작업 DB·두 번째 Task ID
- 이질적 worker를 전부 통합하는 새 실행 프레임워크
- Task 대량 발생을 가정한 queue·cap·dedupe 체계 선제 도입

## Ownership

현재 Conduit 구현: [README](../README.md), [Context](../CONTEXT.md).

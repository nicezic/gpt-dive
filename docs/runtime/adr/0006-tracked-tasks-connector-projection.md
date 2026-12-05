---
title: ADR 0006 — Passive TrackedTasks Awareness
created: 2026-08-30
updated: 2026-10-20
type: decision
status: accepted
---

# ADR 0006 — Passive TrackedTasks Awareness

**Decision:** AI가 `task(list)` polling을 기억하지 않아도 일반 GPT Dive 도구 호출 중 미처리 Task를 발견하도록 Runtime-owned `TrackedTasks`를 `CodeModeOutput` 및 `WslExecWorkOutput`의 형제 필드(`tracked_tasks`)로 공개한다. 수명/identity는 [ADR 0004](0004-always-durable-code-mode-runtime.md), 출력 계약은 [ADR 0005](0005-code-mode-output-contract.md)가 소유한다.

~~~text
background Execution → Task published → 후속 tool result.tracked_tasks → task(get) → explicit task(dismiss)
~~~

## Why

MCP `CallToolResult.content[]`에 텍스트를 덧붙이는 방식은 ChatGPT connector에서 모델에 안정적으로 노출되지 않았으므로, 모델이 읽는 structured response의 형제 필드로 투영한다.

## Invariants

- `tracked_tasks`는 `result` 내부가 아닌 출력의 형제 필드이며, 활성 Task가 없으면 생략된다(`src/gpt_dive/app.py`, `mcp_models.py`).
- SQLite Task publication이 유일한 awareness authority다. Conduit도 같은 projection을 소비한다.
- Task는 드물게 발생하므로 상한 큐나 복잡한 관리 로직을 두지 않는다(YAGNI).
- `task(list)`는 상세 조회용이며 주기적 polling을 강제하지 않는다.
- `task(get)`은 비파괴 조회, `task(dismiss)`만 awareness를 제거한다.

**Rejected:** `CallToolResult.content[]` 텍스트 주입, 별도 TrackedTasks queue/DB, polling 의무화, 빈 배열 상시 전송, 자동 result 삭제.

## Reference

- [Conduit ADR 0001](../../conduit/adr/0001-conversation-driven-task-pull.md), [architecture](../architecture.md), `src/gpt_dive/app.py`

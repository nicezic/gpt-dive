---
title: ADR 0005 — Monty Data and MCP Output Boundary
created: 2026-08-29
updated: 2026-10-20
type: decision
status: accepted
---

# ADR 0005 — Monty Data and MCP Output Boundary

## Decision

**Monty 내부의 Capability 결과는 AI에게 자동 출력하지 않고 중간 데이터로 온전하게 보존하며, 크기 제한은 최종 MCP 응답 경계에만 적용한다.**

~~~text
Capability 결과(내부 데이터, 자동 절단 금지)
   → Monty 분석·선별·조합 → 마지막 expression = result
   → MCP 최종 응답: 출력 상한(32 KiB)과 불완전성 안내
~~~

- `status=completed`는 실행 완료이지 응답이 전부 전달됐다는 보장이 아니다. 상한 초과 시 `output_truncated=true`, `output_guidance`, 경고 미리보기를 반환한다([CONTEXT](../CONTEXT.md), `src/gpt_dive/mcp_models.py`).
- 잘린 미리보기를 완전한 원문/JSON이나 덮어쓰기 입력으로 사용해서는 안 된다.
- `task(get)`도 같은 최종 전송 제한을 받으며, 원본 구간 재조회는 Code Mode `read_execution_result(execution_id, offset, limit)`의 `next_offset`을 사용한다.
- `print()`는 최종 결과로 전달하지 않고, `run_command`의 stdout/stderr와 최종 Monty `result`는 분리한다.
- 공개 어휘는 `status`, `result`, `error`로 일관되게 쓰며 `tracked_tasks`는 형제 인지 필드다.

## Why

Capability 결과·print·최종 값을 중복 중계하면 컨텍스트를 낭비하고, 내부 데이터를 AI 출력 상한보다 먼저 자르면 잘린 데이터가 전체 파일로 오인되어 쓰기 손상을 유발한다.

## Rejected

- 모든 Capability 반환값을 Web 컨텍스트 크기에 맞게 조기 절단
- 모든 stdout/print를 최종 `result`에 재주입
- 별도 transcript·spill 프레임워크 선제 도입
- Task 상태와 프로그램 결과를 한 객체로 혼합

## Ownership

파일 원문 읽기는 [ADR 0011](0011-read-file-raw-default-and-monty-alignment.md), 실행 수명은 [ADR 0004](0004-always-durable-code-mode-runtime.md), 현재 경계는 [architecture](../architecture.md)가 소유한다.

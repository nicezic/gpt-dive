---
title: ADR 0007 — Capability Contract and Minimal Model Guidance
created: 2026-08-30
updated: 2026-10-20
type: decision
status: accepted
---

# ADR 0007 — Capability Contract and Minimal Model Guidance

## Decision

**모델이 첫 `code_mode` 호출을 작성하기 전에, 등록된 Capability의 실제 이름·인자·반환 필드가 보이게 한다.** 하나의 등록 정의(`CapabilityDefinition`)에서 공개 generated declaration, Monty 타입 검사, 호스트 검증, `CAPABILITIES` reflection을 파생한다.

~~~text
CapabilityDefinition (single authority)
  ├─ MCP code_mode description: generated declarations (첫 호출 전)
  ├─ Monty type-check stubs (skip_type_check=False)
  ├─ runtime argument/result validation
  └─ CAPABILITIES reflection (실행 중 확인/보조)
~~~

`bootstrap` 컨텍스트(`context/workflow/code-mode.md`)에는 안전·승인·짧은 운영 원칙만 두고 시그니처를 수동 복제하지 않는다.

## Why

첫 호출 전에 Capability 시그니처를 몰라 오타·추정 인자로 실패한 뒤 `CAPABILITIES`로 재발견하던 낭비를 없애고, 수동 문서 표와 코드 계약이 어긋나는 drift를 막는다.

## Rejected

- 수동 함수 선언·타입 표·Wiki 목록 이중 유지
- 런타임 탐색(`CAPABILITIES`)을 거쳐야 첫 호출이 성공하는 구조
- 대형 CPython 호환 룰북이나 speculative fallback
- JavaScript 실행기·deferred loading 이식

## Ownership

구현: `src/gpt_dive/code_capabilities.py`, `code_runtime.py`, `app.py`. AI 사용 안내: [context/workflow/code-mode.md](../../../context/workflow/code-mode.md).

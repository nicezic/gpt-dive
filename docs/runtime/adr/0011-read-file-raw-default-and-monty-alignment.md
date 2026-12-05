---
title: ADR 0011 — Lossless Raw File Read for Monty
created: 2026-09-06
updated: 2026-10-20
type: decision
status: accepted
---

# ADR 0011 — Lossless Raw File Read for Monty

## Decision

`read_file(path)` 기본 모드는 **줄번호·헤더·잘림 안내가 섞이지 않은 원문 UTF-8 텍스트**를 Monty 내부에 전달한다(`json.loads`, 파싱, `edit_file(old_text=...)` 직접 입력용). AI-facing MCP 출력 제한은 이 내부 문자열에 적용하지 않는다([ADR 0005](0005-code-mode-output-contract.md)).

- `offset=0` 시작, `offset`/`limit`은 **0-based 줄 오프셋 / 줄 수** 기준이다.
- `line_numbers=True` 또는 `raw=False`는 Harness의 줄번호·메타데이터 **표시용 뷰**다.
- Raw 읽기는 NUL 바이트와 잘못된 UTF-8을 대체 문자(`U+FFFD`)나 안내 문자열로 변형하지 않고 오류로 거부한다.
- 1 GB(`1_000_000_000` bytes) 이상 파일은 메모리 보호를 위해 읽기 전에 거부한다.
- `write_file`/`edit_file`의 `expected_hash` 충돌 검사는 Pydantic Harness를 재사용한다.

## Why

줄번호 뷰나 조기 256 KiB 절단·안내 문구가 반환되면 파싱·편집 앵커가 깨지고, 잘린 문자열이 완전한 파일로 오인되어 쓰기 손상이 발생할 수 있다. 잘못된 인코딩이나 바이너리의 묵시적 치환 역시 데이터 오인 위험을 만든다.

## Rejected

- Harness 줄번호 뷰를 raw 기본값으로 사용
- 내부 raw 값에 출력용 cap/preview 문자열 삽입
- 별도 바이너리 형식 감지 라이브러리 도입
- 잘못된 인코딩 추측·자동 수정

## Ownership

구현: `src/gpt_dive/code_capabilities.py`, `src/gpt_dive/code_file_read.py`, [architecture](../architecture.md). 테스트: `tests/test_code_runtime.py`.

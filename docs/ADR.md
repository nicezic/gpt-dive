# Architecture Decisions — GPT Dive

**ADR은 장기적으로 유지할 `Decision + Why + Rejected`만 소유한다.** 현재 구현 상태와 수치는 소스·테스트 및 각 도메인의 `architecture.md`, `CONTEXT.md`, `operations.md`가 우선한다. Web AI 실행 규칙은 [context/workflow/](../context/workflow/)가 소유한다.

| 경계 / 단일 책임 | ADR | 상태 |
|---|---|---|
| 수락부터 durable한 Execution, Task 수명·동일 ID | [Runtime 0004](runtime/adr/0004-always-durable-code-mode-runtime.md) | Accepted |
| 온전한 Monty 중간 데이터, MCP 최종 출력 경계 | [Runtime 0005](runtime/adr/0005-code-mode-output-contract.md) | Accepted |
| Runtime-owned passive TrackedTasks 노출 | [Runtime 0006](runtime/adr/0006-tracked-tasks-connector-projection.md) | Accepted |
| 첫 호출 전 generated capability 계약과 최소 AI 안내 | [Runtime 0007](runtime/adr/0007-capability-contract-and-model-guidance.md) | Accepted |
| 원문 무결성, UTF-8와 바이너리·읽기 역할 구분 | [Runtime 0011](runtime/adr/0011-read-file-raw-default-and-monty-alignment.md) | Accepted |
| 대화 중심 Task 발견과 OEP (Conduit 관점) | [Conduit 0001](conduit/adr/0001-conversation-driven-task-pull.md) | Accepted |
| 호스트 파일시스템 접근·secret 경계 | [Pydantic 0004](pydantic/adr/0004-code-mode-host-filesystem-policy.md) | Accepted |

번호는 역사적 ID로 도메인 디렉터리로 구분한다.

# GPT Dive Runtime 운영 가이드

## 로컬 검증

```bash
uv sync --python 3.14
uv run ruff check .
uv run pyright
uv run --locked --no-sync pytest -q tests/
git diff --check
```

생성된 MCP tool contract(`bootstrap`, `code_mode`, `task`, `wsl_exec`) 확인:

```bash
uv run python - <<'PY'
import asyncio
from gpt_dive.app import mcp

for tool in asyncio.run(mcp.list_tools()):
    print(tool.name, tool.input_schema)
PY
```

## MCP 운영 로그

서버 시작점(`gpt-dive` / `python -m gpt_dive`)은 `RotatingFileHandler`로 `~/gpt-dive/logs/gpt-dive.log`(5 MiB + `.1`~`.3` 백업, `0600`)에 기록한다.

- 환경변수: `GPT_DIVE_LOG_LEVEL=DEBUG|INFO|WARNING|ERROR|CRITICAL` (기본 `INFO`).
- 내용: 서버 시작/종료, MCP 요청, `CODEMODE` 결과·ID, `TASK` 전이, 예외 추적(코드 본문·Payload는 기록하지 않음).

## Runtime state

```text
~/.local/state/gpt-dive/
├─ runtime.sqlite3          lifecycle + Task awareness + run_command_evidence + error_events
└─ executions/<id>/         request.json (claim 시 삭제), stdout.log, stderr.log, outcome.json, input.json

/tmp/gpt-dive-run-command/<execution_id>/<run_ordinal>/
├─ stdout                   private 0600, ≤ 8 MiB
└─ stderr                   private 0600, ≤ 8 MiB
```

SQLite가 상태 권위이며 transient systemd unit 이름은 `gpt-dive-execution-<execution_id>.service`다.

```bash
uv run python - <<'PY'
from gpt_dive.execution_store import ExecutionStore

for row in ExecutionStore().list_executions():
    print(row['execution_id'], row['label'], row['state'], row['reason'], 'published' if row['published_at'] else 'inline-only')
PY
```

## 안전한 MCP service reload

ChatGPT Web은 conversation에 tool schema를 cache하므로 schema 변경 확인은 fresh session에서 한다. `run_command` 안에서 재시작할 때는 sibling unit으로 위임해 initiating 응답이 빠져나갈 시간을 둔다.

```bash
systemd-run --user --collect --unit=gd-mcp-restart \
  bash -lc 'sleep 3; sudo systemctl restart gpt-dive-tunnel.service'
```

## Failure 진단

```text
call 실패
├─ GPT Dive request-entry log 없음 → tunnel/stdio 경계 (mcp-stdio-lifecycle.md)
├─ failed: launch_interrupted / deadline_exceeded (43190s) / worker_error / exit_code_<n>
├─ cancelled: 명시적 task(cancel)
└─ lost: worker_disappeared / outcome_marker_invalid / retained_result_missing / cleanup_unconfirmed / retention_expired
```

## Error 통계 (`error_events`)

Execution당 최초 오류 1행(`execution_id UNIQUE`; 수락 전 거절은 `execution_id=NULL`)을 분류 코드만 담아 저장한다.

```sql
SELECT json_extract(error_json, '$.category') category,
       json_extract(error_json, '$.code') code, COUNT(*) executions
FROM error_events GROUP BY 1, 2 ORDER BY 3 DESC;

SELECT json_extract(d.value, '$.code') diagnostic, COUNT(*) occurrences
FROM error_events e, json_each(e.error_json, '$.diagnostics') d
GROUP BY 1 ORDER BY 2 DESC;
```

## Runtime 밖 sibling 작업

```bash
systemd-run --user --unit=gd-detached-<name> --collect bash -lc '<long command>'
```

이 unit은 Execution row, Task, retention, Runtime deadline 보장이 없으며 `systemctl --user` / `journalctl --user-unit`으로 관찰·중지한다.

## 참고

- [architecture.md](architecture.md), [timeouts.md](timeouts.md), [ADR 0004](adr/0004-always-durable-code-mode-runtime.md)

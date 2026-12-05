# MCP stdio lifecycle and diagnostics

Operational reference for diagnosing the `tunnel-client -> GPT Dive` stdio boundary.

## Runtime contract

```text
ChatGPT Web -> tunnel-client -> GPT Dive MCP server (MCP Python SDK / AnyIO)
GPT Dive stdout -> MCP JSON-RPC transport only
GPT Dive stderr -> systemd user service -> journald diagnostics
```

- Never write runtime debug/error logs to `stdout`; Python logging and `stderr` feed journald (`runtime_diagnostics.py`).
- `ExceptionGroup: unhandled errors in a TaskGroup` is a wrapper; inspect inner tracebacks in journald before diagnosing.

## Synthesized 502 semantics

`tunnel-client` emits HTTP `502 Bad Gateway` as a synthetic outer status when downstream MCP forwarding fails before delivering a response. Inspect `tunnel_failure` JSON-RPC data:

- `source=target_http` + `upstream_response_received=true`: actual HTTP status in `upstream_status`.
- `source=transport_closed|timeout|dns|tls|connect|protocol`: tunnel transport/protocol failure.
- `source=client_internal` + `upstream_response_received=false`: downstream cause not established by 502 alone.
- If GPT Dive logged no `MCP REQUEST START`, the call failed before reaching `code_mode`.

## Server-owned model-visible failures

- `POLICY.USER_AUTH_REQUIRED`: `error.category=policy`; `wsl_exec` rejected when `user_authorized` is omitted/false.
- `CodeModeFailed`: `error.category` + `error.code` + `error.detail` from Code Mode / Worker.
- `MCP.SERVER.UNHANDLED`: `error.category=mcp_server`; `normalize_tool_error_middleware` rewrites MCP SDK's generic `Error executing tool <name>` into JSON carrying `request_id`, `tool`, and `recovery=inspect_first` while preserving the exception in server logs.

## Triage

```bash
journalctl --user -u chatgpt-wsl2-mcp.service --since '-10 min' --no-pager \
  | grep -Ei -C 8 'exception|error|traceback|taskgroup|cancel|closed|stdio|failed|exit|ttl'
```

1. Check journald for the underlying exception and `MCP REQUEST START/CANCEL/ERROR` ordering.
2. Trace the first failing boundary: `tunnel -> GPT Dive server -> MCP SDK/AnyIO -> Pydantic/Harness`.
3. `CallableRegistry` tracks and cancels/reaps active async host-capability tasks during runtime cleanup (`code_runtime.py`).

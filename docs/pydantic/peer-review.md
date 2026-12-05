# GPT Dive Peer Review

> Implementation contract. Workflow policy belongs in [context/skills/web/peer-review.md](../../context/skills/web/peer-review.md); design rationale in [peer-review-adr.md](../../context/skills/web/peer-review-adr.md).

## Execution path

```text
code_capabilities.peer_review(alias, prompt, cwd?)
  -> model_call.invoke_model_call(peer_review=True, timeout=child_budget(..., 600s))
  -> credentialed subprocess: python -m gpt_dive.model_call_worker --worker
  -> model_call._run_worker -> pydantic_ai.Agent
```

`invoke_model_call(..., peer_review=False)` remains available internally as a tool-less model call primitive.

## Implementation ownership

- `src/gpt_dive/code_capabilities.py` — `peer_review(...)` capability registration and 600s policy ceiling
- `src/gpt_dive/model_call.py` — `_PEER_REVIEW_INSTRUCTIONS`, scoped capabilities, cache-break splitting, subprocess invocation
- `src/gpt_dive/model_call_worker.py` — worker stdin/stdout JSON entrypoint and `AgentRunError` / `ModelHTTPError` error shaping
- `src/gpt_dive/model_registry.py` — `PROVIDER_ROUTES`, `MODEL_ALIASES`, `/v1/models` soft-check

## Reviewer runtime

Peer-review mode attaches scoped capabilities rooted at `workspace_dir` (defaulting to Code Mode `CWD`):

```text
LocalWorkspace(workspace)
FileSystem(root_dir=workspace, denied_patterns=..., max_read_chars=256*1024, max_read_lines=256*1024)
CodeMode()
```

Instructions direct the model to treat the supplied prompt packet as primary evidence, return the full review in its final response (persisted host-side by Code Mode), and use file tools only when a material gap blocks judgment.

## Routing, tokens, and cache

- `alias` accepts a `MODEL_ALIASES` entry, `provider:model`, `provider/model`, or a `PROVIDER_ROUTES` name for its `default_model` (`openai-codex` requires an explicit model).
- Explicit Anthropic-compatible routes soft-check `/v1/models` via `verify_provider_model` before `Agent.run`; if checked and missing, the worker returns `ok=False` with `available_models`.
- `peer_review` sets no `max_tokens` or `UsageLimits.output_tokens_limit`; `finish_reason == "length"` sets `ok=False` and `truncated=True`.
- For `micu` / `micu-opus` with `claude-opus-5`, prompts containing `\n<!-- GPT_DIVE_PEER_CACHE_BREAK -->\n` split into `[stable_base, CachePoint(ttl="5m"), round_delta]`.
- No provider/model fallback or retry exists on failure; secret/credential paths stay denied.

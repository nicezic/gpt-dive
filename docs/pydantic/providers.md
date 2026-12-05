# GPT Dive Pydantic Providers

Records GPT Dive provider/model routing in `src/gpt_dive/model_registry.py` and `src/gpt_dive/agy_worker.py`.

## Registered aliases (`MODEL_ALIASES`)

| Alias | Provider route | Exact model | Credential env / auth |
|---|---|---|---|
| `astra6` | `openai-codex` | `gpt-6-astra` | Codex subscription |
| `sol6` | `openai-codex` | `gpt-6.1-sol` | Codex subscription |
| `terra5` | `openai-codex` | `gpt-5.6-terra` | Codex subscription |
| `luna6` | `openai-codex` | `gpt-6-luna` | Codex subscription |
| `opus-5-micu` | `micu` | `claude-opus-5` | `MICU_OPUS_API_KEY` |
| `ds` | `micu-ds` | `deepseek-v4-pro-0813` | `MICU_DS_API_KEY` |
| `kimi` | `micu-kimi` | `kimi-k3` | `MICU_KIMI_API_KEY` |
| `glm` | `micu-glm` | `glm-5.3` | `MICU_GLM_API_KEY` |
| `grok` | `micu-grok` | `grok-4.6` | `MICU_GROK_API_KEY` |
| `vip4` | `micu-vip4` | `deepseek-v4-pro-0813` | `MICU_VIP4_API_KEY` |
| `m3` | `minimax` | `MiniMax-M3` | `MINIMAX_API_KEY` |
| `muse-free` | `opencode-zen` | `muse-spark-1.3-contributor-free` | `OPENCODE_GO_API_KEY` |

`PROVIDER_ROUTES` also registers `micu-opus` (alias of `micu`). `agy_worker` runs separately via `~/.local/bin/agy` (`DEFAULT_MODEL = "gemini-3.8-flash-high"`).

## Transports and credentials

- `micu*` (`https://www.micuapi.ai`) and `minimax` (`https://api.minimax.io/anthropic`) use Pydantic AI's `AnthropicModel` / `AnthropicProvider` (`anthropic-compatible`); exact-model peer review soft-checks `/v1/models`.
- `opencode-zen` (`https://opencode.ai/zen/v1`) uses `OpenAIResponsesModel` / `OpenAIProvider` (`openai-responses-compatible`) and reads legacy env name `OPENCODE_GO_API_KEY`.
- `openai-codex` uses `pydantic_ai.models.openai_codex.OpenAICodexModel` (`codex-subscription`, default `gpt-5.6-terra`).
- `pydantic-ai-slim` ModelProfile and request defaults govern token settings unless a caller explicitly passes `output_tokens_limit` to `UsageLimits`.
- Workers receive credentials via `worker_subprocess.credentialed_python_worker` (e.g. `creds run ai -- ...` when set); `run_command` and `subagent_worker` shell environments strip `LLM_API_KEY_ENV_PATTERNS`, `MINIMAX_*`, `MICU_*`, and `OPENCODE_*`.

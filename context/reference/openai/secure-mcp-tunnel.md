
# OpenAI Secure MCP Tunnel

## Official purpose

OpenAI documents that ChatGPT does not connect directly to a local MCP server. When an MCP server runs on a private network, on-premises environment, or developer machine, Secure MCP Tunnel is the supported mechanism for connecting that private MCP server to supported OpenAI products without exposing it to the public internet.

This is the key capability that turns a local WSL2 MCP server into a tool reachable from ChatGPT Web.

## AI Orchestra deployment

Current verified local path:

ChatGPT Web SOL → Secure MCP Tunnel → custom `wsl2` MCP → `wsl2_exec` → unrestricted WSL2 shell

The custom MCP also exposes `bootstrap`, which loads the trusted Wiki session packet.

This removes the old copy/paste boundary between Web SOL and local development work. Web SOL can directly inspect repositories, run Git/GitHub CLI, call Hermes/M3, run tests, read logs, and review actual local state through the MCP bridge.

## Why this matters for usage strategy

Before the tunnel, abundant Web Chat reasoning was difficult to use as a practical local-code conductor because local files, shell commands, diffs, tests, and worker invocations had to be manually copied between the browser and the machine.

With the tunnel, Web SOL can remain the reasoning/review conductor while obtaining direct local evidence and delegating high-volume execution to Hermes/M3. This is the central leverage of the current AI Orchestra architecture.

## Account-verified usage-pool behavior

The user directly checked ChatGPT/Codex usage counters after substantial tunnel-driven Web SOL work. As of 2026-08-08, this workflow is observed to consume the Web/ChatGPT usage side rather than the Codex/shared-agentic weekly allowance.

This matters strategically: the tunnel unlocks local shell/repository/tool access for the otherwise browser-bound Web SOL surface while preserving the separate Codex/agentic allowance for native agentic workloads.

Treat this as account-specific empirical behavior, not a universal product guarantee.

## Plan/rollout caveat

There is a mismatch between current public OpenAI Help Center plan language and this account's observed behavior:

- Public documentation reviewed 2026-08-08 describes full MCP write/modify support as rolling out to Business, Enterprise, and Edu, and describes Pro more narrowly for MCP access.
- This user's actual ChatGPT Plus account currently exposes and successfully executes the custom Secure MCP Tunnel actions `wsl2_exec` and `bootstrap`, including local shell execution.

Treat the local verified behavior as account-specific observed capability, not as a general claim that all Plus accounts officially include full MCP write support. Re-verify after ChatGPT/MCP product updates.

## Schema refresh behavior

When MCP tool definitions change, ChatGPT Settings may need a connector/action refresh. An already-open chat can retain its prior tool schema; validate newly added actions in a fresh chat session when needed.

## Official source checked 2026-08-08

- OpenAI Help Center — Developer mode and MCP apps in ChatGPT
  https://help.openai.com/en/articles/12584461-developer-mode-and-full-mcp-connectors-in-chatgpt

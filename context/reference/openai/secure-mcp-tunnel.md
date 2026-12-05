# OpenAI Secure MCP Tunnel — background

ChatGPT does not connect to an MCP server on a private network or a developer machine directly. OpenAI's **Secure MCP Tunnel** is the supported way to expose that local server to ChatGPT Web without publishing it to the internet. That tunnel is what made a local WSL2 MCP server usable as a ChatGPT tool at all.

## How GPT Dive used it

```text
ChatGPT Web
  -> Secure MCP tunnel (OpenAI)
      -> tunnel-client running on the WSL2 host
          -> GPT Dive MCP over stdio (`python -m gpt_dive`)
              -> bootstrap / code_mode / task / wsl_exec
```

The local side was `tunnel-client` with a profile like `docs/conduit/runtime/tunnel-client.yaml.example`, which launches the MCP process from this repository's virtualenv. Before the tunnel, local files, shells, diffs and test output had to be copied between browser and machine by hand; afterwards ChatGPT Web could inspect repos, run commands and read real state through the MCP tools.

stdio is the MCP transport, so stdout carries JSON-RPC only and diagnostics go to stderr/journald (`docs/runtime/mcp-stdio-lifecycle.md`).

## Caveats when reviving

- Tool definitions are read at connector setup: after changing the MCP server's tools, refresh or recreate the connector, and validate new actions in a fresh chat — an open chat can keep the old schema.
- Tunnel, connector and plan availability are OpenAI product behaviour that changes; the verified local path above is not a guarantee for any other account or plan. Re-verify before relying on it.
- Official reference: [Developer mode and MCP connectors in ChatGPT](https://help.openai.com/en/articles/12584461-developer-mode-and-full-mcp-connectors-in-chatgpt).
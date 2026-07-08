# Vonage MCP

Vonage provides two first-party MCP (Model Context Protocol) servers. They complement each other: one provides **documentation knowledge** (search, reference, code generation), the other provides **tooling** — access to Vonage's setup and configuration APIs (Applications, Numbers, balance, reports) plus simple test sends.

> **Config files:** [`../mcp.json`](../mcp.json) is the plugin's MCP file in the [Agent Plugins](https://agent-plugins.org/plugin-authors/mcp-servers) format. It wires only the credential-free Documentation server, and Kiro, Codex, and Cursor read it when they load this repo as a plugin. Don't copy it into an IDE config, because the `$schema` key and `streamable-http` type are plugin-only. [`../mcp.example.json`](../mcp.example.json) is an IDE-style example wiring **both** servers with commented credential stubs for the tooling server. Copy it and fill in credentials when you want the agent to provision resources directly.

---

## 1. Vonage Documentation MCP Server (hosted)

Semantic search over Vonage documentation, code generation, API reference lookup, and troubleshooting.

**Endpoint:**

```
https://documentation-mcp.vonage.dev/mcp
```

Transport: streamable HTTP. No authentication required.

| Tool | Purpose |
|------|---------|
| `vonage_docs_search` | Search Vonage developer documentation |
| `vonage_code_generator` | Generate code snippets for Vonage APIs |
| `vonage_api_reference` | Look up API reference details |
| `vonage_sdk_info` | SDK package and usage information |
| `vonage_troubleshooter` | Debug common integration problems |
| `vonage_tutorial_finder` | Find relevant tutorials |
| `vonage_use_case_examples` | Example architectures per use case |

This server also indexes the maintained **dashboard documentation** ([developer.vonage.com/en/dashboard/overview](https://developer.vonage.com/en/dashboard/overview)) — so agents can fetch current, correct steps for dashboard-only tasks (billing, regulatory number purchases, the signature secret, WhatsApp onboarding) instead of reciting stale menu paths. This is the preferred source; the URL is the fallback when the MCP isn't connected. See the *Dashboard-only tasks* convention in `skills/vonage-account-setup`.

Source: [github.com/Vonage/vonage-mcp-server-documentation](https://github.com/Vonage/vonage-mcp-server-documentation)

> Every skill in this repo also declares this server as a tool dependency in its
> `agents/openai.yaml` (`dependencies.tools`), so OpenAI surfaces (Codex CLI, ChatGPT
> desktop app) can wire it up automatically when a skill is used.

## 2. Vonage Tooling MCP Server (API bindings — local)

Runs locally via `npx` (stdio transport) and provides tooling over Vonage's setup and configuration APIs: check balance, manage applications, search/buy/link numbers, and fetch records reports — plus simple test sends (SMS/WhatsApp/RCS with failover variants, TTS voice messages) for verifying your setup end to end.

**Package:** [`@vonage/vonage-mcp-server-api-bindings`](https://github.com/Vonage-Community/vonage-mcp-server-api-bindings)

```json
{
  "mcpServers": {
    "vonage-api": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@vonage/vonage-mcp-server-api-bindings"],
      "env": {
        "VONAGE_API_KEY": "<your API key>",
        "VONAGE_API_SECRET": "<your API secret>",
        "VONAGE_APPLICATION_ID": "<application ID>",
        "VONAGE_PRIVATE_KEY64": "<base64-encoded private key>",
        "VONAGE_VIRTUAL_NUMBER": "<your Vonage number>",
        "VONAGE_WHATSAPP_NUMBER": "<your WhatsApp sender>",
        "RCS_SENDER_ID": "<your RCS agent ID>"
      }
    }
  }
}
```

Notes:

- Provide only the env vars for the tools you'll use — `VONAGE_API_KEY`/`VONAGE_API_SECRET` alone is enough for account tools like `balance`.
- `VONAGE_PRIVATE_KEY64` is your application's private key **base64-encoded** (needed for JWT-authenticated actions like sending messages).

---

## Setup by IDE (documentation server)

### Claude Code

```bash
# Option 1: install the plugin (includes Skills + MCP)
/plugin marketplace add Vonage/vonage-skills
/plugin install vonage-developer-kit@vonage

# Option 2: add the MCP server directly
claude mcp add --transport http vonage-documentation https://documentation-mcp.vonage.dev/mcp
```

### Cursor

Add to `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "vonage-documentation": {
      "url": "https://documentation-mcp.vonage.dev/mcp"
    }
  }
}
```

### Codex (OpenAI)

```bash
codex mcp add vonage-documentation --url https://documentation-mcp.vonage.dev/mcp
```

### Kiro (AWS)

Install the **Vonage API Power** from [kiro.dev/powers](https://kiro.dev/powers) — it bundles both MCP servers with one click. To get the Skills as well, import this repo as a custom power (see the [main README](../README.md#kiro-aws)); it brings the Documentation server through `mcp.json`.

### Other MCP-compatible tools

Any tool supporting MCP streamable HTTP transport can connect directly to `https://documentation-mcp.vonage.dev/mcp`. No API key required.

---

## Feedback

- Vonage developer community: [developer.vonage.com/community](https://developer.vonage.com/en/community)
- Issues: [GitHub Issues](https://github.com/Vonage/vonage-skills/issues)

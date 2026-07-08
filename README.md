# Vonage for AI

Official Vonage Skills and MCP for AI coding agents. Works across Claude Code, Cursor, Codex, Kiro, and any tool supporting the [Agent Skills](https://agentskills.io) standard.

---

## Vonage MCP

Two first-party MCP servers connect your agent to Vonage:

| Server | What it does | How it runs |
|--------|-------------|-------------|
| **Documentation MCP** | Semantic search over Vonage docs, code generation, API reference, troubleshooting (7 tools) | Hosted: `https://documentation-mcp.vonage.dev/mcp` (streamable HTTP, no auth) |
| **Tooling MCP** (API bindings) | Setup and configuration via Vonage APIs: balance, applications, number search/buy/link, reports — plus test sends (SMS/WhatsApp/RCS, TTS calls) (14 tools) | Local: `npx -y @vonage/vonage-mcp-server-api-bindings` (stdio, uses your credentials) |

See [`mcp/README.md`](mcp/README.md) for setup across all supported IDEs.

## Vonage Skills

Skills are structured packages of procedural knowledge for AI coding agents. They follow a progressive disclosure architecture: your agent sees lightweight metadata for all available skills, loads the relevant skill when a task matches, and drills into detail on demand — deep Vonage expertise without polluting the context window.

### What the Skills help with

- **Product selection:** "I need to verify users" — the agent reasons through Verify v2 vs. silent authentication vs. Identity Insights SIM-swap checks before writing code
- **The auth split:** Vonage APIs divide between account key/secret and Application private-key JWTs — the #1 source of 401 confusion. The skills carry the verified per-API matrix
- **Legacy traps:** agents trained on old data reach for Nexmo packages, the legacy SMS API, OpenTok credentials, or Number Insight (sunset 2027). A dedicated migration skill plus per-skill warnings keep them on the current platform
- **What to avoid:** every product skill has an explicit `CANNOT` section documenting hard constraints

### Skill categories

| Type | Purpose | Examples |
|------|---------|----------|
| **Setup** | Account, auth, applications, numbers, tooling | `vonage-account-setup`, `vonage-auth`, `vonage-application-setup` |
| **Planner** | Use-case qualification and product selection | `vonage-messaging-channel-advisor`, `vonage-verification-advisor` |
| **Product** | How to use one Vonage API correctly | `vonage-messages-send`, `vonage-verify-otp`, `vonage-voice-websockets` |
| **Guardrail** | Operational patterns preventing failures | `vonage-webhook-security`, `vonage-error-handling` |

Covers: Messages (SMS, MMS, RCS, WhatsApp, Viber, Messenger, Email), Voice (calls, NCCOs, WebSocket audio for AI voice agents), Video (sessions, recording, broadcasts, Audio Connector), Verify (OTP + silent auth), Identity Insights (validation, carrier, SIM swap, KYC), Application, Numbers, and Reports. Full catalog: [`skills/README.md`](skills/README.md).

### Install

#### Claude Code

```bash
# Add the Vonage marketplace and install the plugin (includes Skills + MCP)
/plugin marketplace add Vonage/vonage-skills
/plugin install vonage-developer-kit@vonage
```

Skills activate automatically when your prompt matches a covered use case. You can also invoke them directly:

```
/vonage-messages-send
/vonage-verify-otp
```

#### Cursor

Skills follow the open [Agent Skills](https://agentskills.io) standard. Cursor auto-discovers them from `.agents/skills/` in your workspace:

```bash
git clone https://github.com/Vonage/vonage-skills.git .vonage-ai
mkdir -p .agents/skills
cp -r .vonage-ai/skills/. .agents/skills/
```

Add the MCP server to `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "vonage-documentation": {
      "url": "https://documentation-mcp.vonage.dev/mcp"
    }
  }
}
```

#### Codex (OpenAI)

This repo is a plugin marketplace for Codex and ChatGPT (`.agents/plugins/marketplace.json`). Add it, then install **Vonage Developer Kit** from the Plugins Directory:

```bash
codex plugin marketplace add Vonage/vonage-skills
```

Or add the pieces by hand:

```bash
# Add MCP server
codex mcp add vonage-documentation --url https://documentation-mcp.vonage.dev/mcp

# Add Skills (user-level, available across all projects)
git clone https://github.com/Vonage/vonage-skills.git
mkdir -p ~/.agents/skills
cp -r vonage-skills/skills/. ~/.agents/skills/
```

#### Kiro (AWS)

This repo is a Kiro power in the [Agent Plugins](https://agent-plugins.org) format (`plugin.json` + `skills/` + `mcp.json`). In the Powers panel choose **Add Custom Power**, then **Import power from a repository URL**, and enter `https://github.com/Vonage/vonage-skills`. From a local clone, use **Import power from a folder**, or run `kiro-cli powers install <path-to-clone>`.

The separate **Vonage API Power** on [kiro.dev/powers](https://kiro.dev/powers) bundles the Documentation and API MCP servers without these Skills.

#### Other tools (GitHub Copilot, Gemini CLI, JetBrains, etc.)

Vonage Skills use the open [Agent Skills](https://agentskills.io) standard (`SKILL.md` format). Any tool supporting the standard can load them from this repo's `skills/` directory. Tools that support [Agent Plugins](https://agent-plugins.org) can load the whole repo as one plugin from the root `plugin.json`. For MCP, use the streamable HTTP endpoint: `https://documentation-mcp.vonage.dev/mcp`.

---

## Verify it's working

After setup, ask your agent:

> "How do I send a WhatsApp message with SMS failover using Vonage?"

It should recommend the Messages API v1 with a `failover` array, JWT authentication via a Vonage Application, and status webhooks — rather than reaching for legacy Nexmo packages or the old Dispatch API.

---

## Feedback

- Vonage developer community: [developer.vonage.com/community](https://developer.vonage.com/en/community)
- Issues: [GitHub Issues](https://github.com/Vonage/vonage-skills/issues)

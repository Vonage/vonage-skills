---
name: vonage-sdks-and-tools
description: >
  Map of the Vonage developer ecosystem: official server SDKs (Node, Python,
  Java, .NET, PHP, Ruby, Kotlin) with package names, the two Vonage MCP servers,
  where OpenAPI specs live. Use when picking an SDK/language, wiring a Vonage
  MCP server, or when code references old nexmo/opentok packages.
---

## Overview

Vonage ships first-party SDKs for seven languages, a CLI, two MCP servers, per-API OpenAPI specs, and a serverless runtime. The single most important thing to know: **anything named `nexmo` is deprecated**, and several currently-published legacy packages are traps for agents trained on old data (see `vonage-legacy-migration`).

---

## Server SDKs (all actively maintained)

| Language | Package | Major | Legacy (do NOT use) |
|----------|---------|-------|---------------------|
| Node.js | `@vonage/server-sdk` | v3 | `nexmo` |
| Python | `vonage` | v4 | `nexmo` |
| Java | `com.vonage:server-sdk` | v9 | `com.nexmo:client`, `com.vonage:client` |
| .NET | `Vonage` (NuGet) | v8 | `Nexmo.Csharp.Client` |
| PHP | `vonage/client` | v4 | `nexmo/client` |
| Ruby | `vonage` (gem) | v7 | `nexmo` |
| Kotlin | `com.vonage:server-sdk-kotlin` (wraps the Java SDK) | v2 | — |

**No official Go SDK** — the community `Vonage/vonage-go-sdk` is archived (read-only since 2024). Use raw REST for Go.

**Scoped packages:** Node and Python are monorepos — you can install just what you need (`@vonage/messages`, `@vonage/voice`, `@vonage/video`, `@vonage/verify2`, `@vonage/jwt`, `@vonage/auth`, `@vonage/numbers`, `@vonage/identity-insights`…; Python equivalents `vonage-messages`, `vonage-voice`, `vonage-video`, `vonage-verify`, `vonage-jwt`, `vonage-identity-insights`…). The umbrella packages re-export everything.

### Initialization (the pattern is identical everywhere)

Every SDK takes API key/secret and/or Application credentials in one client — see `vonage-auth` for which APIs need which:

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');
const { Auth } = require('@vonage/auth');
const vonage = new Vonage(new Auth({
  apiKey, apiSecret,                    // Basic-auth APIs (Numbers, Account…)
  applicationId, privateKey,            // JWT APIs (Voice, Video, Messages…)
}));
```

**Python**
```python
from vonage import Vonage, Auth
client = Vonage(auth=Auth(api_key=..., api_secret=..., application_id=..., private_key=...))
```

**Java** `VonageClient.builder().apiKey(K).apiSecret(S).applicationId(ID).privateKeyPath(P).build()`
**.NET** `new VonageClient(Credentials.FromAppIdAndPrivateKeyPath(id, "private.key"))`
**PHP** `new Vonage\Client(new Vonage\Client\Credentials\Keypair(file_get_contents($path), $appId))` (or `Credentials\Basic`)
**Ruby** `Vonage::Client.new(application_id: ..., private_key: ...)` (or `api_key:`/`api_secret:`)
**Kotlin** `Vonage { apiKey(K); apiSecret(S); applicationId(ID); privateKeyPath(P) }`

## Client SDKs (browser / mobile)

| Package | Purpose |
|---------|---------|
| `@vonage/client-sdk-video` | Video API in the browser (OpenTok.js lineage, global `OT`) — see `vonage-video-sessions`. Native: Android `com.vonage:client-sdk-video`, iOS SPM `VonageClientSDKVideo`, React Native `@vonage/client-sdk-video-react-native` |
| `@vonage/client-sdk` | In-app voice (WebRTC ↔ Voice API) and Conversation events. Android: `com.vonage:client-sdk-voice` (voice-only) / `com.vonage:client-sdk` (combined). **Note:** the in-app *messaging* portion sunsets 2026-04-30; voice remains |

Legacy `@opentok/client` targets the old TokBox environment only — see `vonage-legacy-migration`.

---

## Vonage MCP servers (for AI agents)

Two first-party servers; they compose well together:

### 1. Documentation MCP server (hosted, no credentials required)

Docs search, code generation, API reference lookup, troubleshooting — 7 tools (`vonage_docs_search`, `vonage_code_generator`, `vonage_api_reference`, `vonage_sdk_info`, `vonage_troubleshooter`, `vonage_tutorial_finder`, `vonage_use_case_examples`).

```json
{
  "mcpServers": {
    "vonage-documentation": {
      "url": "https://documentation-mcp.vonage.dev/mcp",
      "transport": "streamable-http"
    }
  }
}
```

### 2. Tooling MCP server (API bindings — local stdio)

`@vonage/vonage-mcp-server-api-bindings` (npm; Vonage-Community/DevRel-maintained under the official npm scope). Tooling for setup and configuration via the Vonage APIs — 14 tools including `balance`, `list-applications`, `create-application`, `list-purchased-numbers`, `search-available-numbers`, `link-number-to-vonage-application`, `get-records-report`, `make-chart`, plus test sends: `SMS`, `whatsapp-send-text` and `rcs-send-text` (each of those two with an SMS-failover variant), `outbound-voice-message`.

```json
{
  "mcpServers": {
    "vonage-api": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@vonage/vonage-mcp-server-api-bindings"],
      "env": {
        "VONAGE_API_KEY": "...",
        "VONAGE_API_SECRET": "...",
        "VONAGE_APPLICATION_ID": "...",
        "VONAGE_PRIVATE_KEY64": "<base64-encoded private key>",
        "VONAGE_VIRTUAL_NUMBER": "...",
        "VONAGE_WHATSAPP_NUMBER": "...",
        "RCS_SENDER_ID": "..."
      }
    }
  }
}
```

Only the env vars for the tools you'll use are needed (e.g. key/secret alone is enough for `balance`). Note `VONAGE_PRIVATE_KEY64` is the private key **base64-encoded**.

---

## OpenAPI specs

Every API reference page at `developer.vonage.com/en/api/<product>` has a **"Download OpenAPI Specification"** button (YAML/JSON). That per-page button is the reliable public channel — there is no usable public GitHub spec monorepo, and the stale public repo `Vonage/api-specification-v1` contains outdated specs (its Messages spec predates RCS). Prefer the download buttons or the Documentation MCP server.

---

## Platform reference card

| Thing | Value |
|-------|-------|
| Developer portal | developer.vonage.com |
| Dashboard | dashboard.vonage.com (legacy: dashboard.nexmo.com) |
| Dashboard docs (user-facing steps) | developer.vonage.com/en/dashboard/overview — maintained walkthroughs for dashboard-only tasks; fetch current steps here or via the Documentation MCP (the *Dashboard-only tasks* convention in `vonage-account-setup`) |
| Core API hosts | `api.nexmo.com` (most APIs), `rest.nexmo.com` (legacy SMS, Numbers, Account), `video.api.vonage.com` (Video), `api-{eu,us,ap}.vonage.com` / `{api,api-eu,api-us,api-ap}.nexmo.com` (regional), `messages-sandbox.nexmo.com` (sandbox) |
| Status page | vonageapi.statuspage.io |
| Support | api.support.vonage.com · support@api.vonage.com · Vonage Community Slack |
| GitHub | github.com/Vonage · github.com/Vonage-Community |
| Local webhook dev | ngrok (officially documented) — see `vonage-webhook-security` |

**Do not IP-pin `api.nexmo.com`/`rest.nexmo.com`** for outbound calls — they're CDN-served; published IP ranges exist only for allowlisting Vonage's *inbound* webhooks/SIP/RTP.

**Vonage Cloud Runtime (VCR):** Vonage's serverless hosting for communications apps — deploy from Code Hub templates or CLI, with built-in providers (Voice, Messages, State, Queue, Scheduler, Assets) and public HTTPS endpoints (no tunnel needed for webhooks).

**AI Studio:** low/no-code drag-and-drop builder for conversational agents on Telephony, WhatsApp, SMS, and HTTP channels — an alternative to hand-coding bot flows.

---

## CANNOT

- **Cannot use any `nexmo`-named package** — npm `nexmo`, PyPI `nexmo`, gem `nexmo`, `nexmo/client`, `Nexmo.Csharp.Client`, `com.nexmo:client`, `nexmo-cli`: all deprecated.
- **Cannot use an official Go SDK** — none exists; the community one is archived.
- **Cannot bulk-clone Vonage's OpenAPI specs from a public GitHub repo** — use the per-API download buttons.
- **Cannot build new in-app messaging on `@vonage/client-sdk`** — that capability sunsets 2026-04-30.
- **Cannot assume the API-bindings MCP server takes a raw PEM key** — `VONAGE_PRIVATE_KEY64` must be base64-encoded.

---

## Next Steps

- **Credentials and the auth matrix:** `vonage-auth`
- **Terminal-first provisioning:** `vonage-cli-reference`
- **Legacy package/name mapping:** `vonage-legacy-migration`
- **Start building:** `vonage-messages-send`, `vonage-voice-calls`, `vonage-video-sessions`, `vonage-verify-otp`

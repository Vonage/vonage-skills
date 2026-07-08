---
name: vonage-cli-reference
description: >
  Vonage CLI (@vonage/cli v3) for managing resources from the terminal: install,
  credentials, applications, number search/purchase/linking, JWT generation,
  balance. Use for "set this up", "run a command", the CLI/terminal. Covers
  current v3 CLI (nexmo-cli and apps:create are deprecated).
---

## Overview

The Vonage CLI (`@vonage/cli`, **v3** — yargs-based, space-separated commands) manages applications, numbers, JWTs, and account settings from the terminal. For AI agents it is the fastest way to provision resources (create an application, buy and link a number, mint a JWT) without writing code.

**Install** (requires Node.js ≥ 18):

```bash
npm install -g @vonage/cli
vonage --help
```

> Two older CLIs appear in old docs and training data: `nexmo-cli` (the `nexmo` command — support ended October 2022), and earlier `@vonage/cli` releases whose tutorials show **colon** syntax (`vonage apps:create`). v3 uses **spaces**: `vonage apps create`. See `vonage-legacy-migration`.

---

## Authentication & Configuration

```bash
# Store credentials (global: ~/.vonage/config.json)
vonage auth set --api-key='your-api-key' --api-secret='your-api-secret' \
  --app-id='your-application-id' --private-key=/path/to/private.key

vonage auth check            # verify the stored credentials work
vonage auth show [--show-all]
```

**Precedence:** command-line flags (`--api-key`, `--api-secret`, `--app-id`, `--private-key`) > local `.vonagerc` (per-project) > global `$HOME/.vonage/config.json`.

Use a `.vonagerc` in each project directory to work with multiple accounts/apps.

**Global flags:** `--json` / `--yaml` (machine-readable output — use these when driving the CLI from an agent), `--verbose`, `--debug`, `--no-color`.

---

## Applications

```bash
vonage apps list
vonage apps create 'My App'          # generates a keypair; SAVE the private key — one-time
vonage apps show <APP_ID>
vonage apps update <APP_ID> --name="New Name"
vonage apps delete <APP_ID>
vonage apps capabilities <action> <APP_ID> <capability> [flags]   # manage voice/messages/etc. config

# Number linking (inbound routing)
vonage apps numbers list <APP_ID>
vonage apps numbers link <APP_ID> <MSISDN>
vonage apps numbers unlink <APP_ID> <MSISDN>
```

See `vonage-application-setup` for what applications and capabilities are.

---

## Numbers

```bash
vonage numbers list                  # numbers you own
vonage numbers search US             # search inventory (filters via flags — see --help)
vonage numbers buy US <NUMBER>
vonage numbers cancel <NUMBER>
vonage numbers update <NUMBER> ...   # webhooks / app linking
```

Some countries block CLI/API purchase (address/documentation requirements) and return an error directing you to the dashboard. See `vonage-numbers`.

---

## JWTs

```bash
# Mint a JWT for curl / manual API calls (Voice, Video, Messages...)
vonage jwt create --app-id='<APP_ID>' --private-key=./private.key
```

Combine with curl:

```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)
curl -H "Authorization: Bearer $JWT" https://api.nexmo.com/v1/calls
```

See `vonage-auth` for claims, expiry, and ACL scoping.

---

## Account & Utilities

```bash
vonage balance                       # account balance
```

Other command groups: `vonage conversations`, `vonage users`, `vonage members` (Conversation API / Client SDK resources); `vonage apps` also has `init` and `validate`; and an undocumented `vonage tunnel ngrok` (spawns an ngrok tunnel) — check `--help`.

There is **no `mock` command** — for offline local mocking use **Prism** (`vonage-sandbox-testing`), which Vonage documents as the local-mock approach. Confirm any command with `vonage --help`.

Discover exact flags with `vonage <group> --help` — subcommand flags occasionally change between v3 minor versions, so trust `--help` over memorized syntax.

---

## What the CLI does NOT cover

| Task | Use instead |
|------|-------------|
| Sending messages (SMS/WhatsApp/RCS) | Messages API / SDK — `vonage-messages-send` (or the tooling MCP server's test-send tools, `vonage-sdks-and-tools`) |
| Placing calls | Voice API — `vonage-voice-calls` |
| Video sessions | Video API — `vonage-video-sessions` |
| Verify requests | Verify API — `vonage-verify-otp` |
| Reports / CDRs | Reports API via curl — `vonage-reports` |

---

## CANNOT

- **Cannot use colon syntax** (`vonage apps:create`) — that's the earlier CLI generation. v3 is space-separated.
- **Cannot use `nexmo` commands** — `nexmo-cli` is dead since 2022.
- **Cannot send a WhatsApp/RCS/SMS message from the current CLI** — no send command group; use the SDK/API or MCP tools.
- **Cannot recover a private key printed at `vonage apps create`** after the fact — capture it immediately.
- **Cannot rely on memorized subcommand flags** — v3 flag names are kebab-case and evolve; `vonage <group> --help` is authoritative.

---

## Next Steps

- **Account + credentials first:** `vonage-account-setup`, `vonage-auth`
- **What applications/capabilities mean:** `vonage-application-setup`
- **Number management in depth:** `vonage-numbers`
- **The rest of the tooling (SDKs, MCP servers, OpenAPI):** `vonage-sdks-and-tools`

---
name: vonage-application-setup
description: >
  Create and manage Vonage Applications (Application API v2, CLI, or dashboard)
  — the container every JWT-based API uses, holding the RSA keypair and per-
  capability webhooks. Use when setting up Voice/Video/Messages/Verify webhooks,
  generating a private key, or asking "what is a Vonage application".
---

## Overview

A **Vonage Application** is a configuration + security container: an `application_id`, an RSA public/private keypair (for JWT auth — see `vonage-auth`), and a `capabilities` object holding webhook URLs per product. It is *not* your app's code — create one per environment (dev/staging/prod).

Applications matter for three reasons:

1. **Auth** — Voice, Video, and Identity Insights only accept JWTs minted from an Application's private key; Messages and Verify v2 recommend them.
2. **Webhooks** — inbound calls/messages and status events are delivered to the webhook URLs configured on the Application's capabilities.
3. **Number routing** — linking a purchased number to an Application routes that number's inbound traffic to the Application's webhooks.

Everything below can be done three ways — **the CLI is the recommended path for agents and scripted setup** (`vonage apps ...`), the dashboard (Applications section), or the REST API (`https://api.nexmo.com/v2/applications`, **Basic auth** with your account key/secret). If the Vonage **tooling MCP server** is connected, prefer its `create-application` and `link-number-to-vonage-application` tools — they do this with no code (see `vonage-sdks-and-tools`).

---

## Prerequisites

- `VONAGE_API_KEY` / `VONAGE_API_SECRET` — see `vonage-account-setup`
- CLI (**recommended** — the default path below): install if missing with `npm ls -g @vonage/cli >/dev/null 2>&1 || npm install -g @vonage/cli` — see `vonage-cli-reference`

---

## Quickstart

### CLI (recommended — fastest)

```bash
vonage apps create 'My Voice App'
# Prints the application ID and writes the generated private key.
# Keep private.key safe — it cannot be downloaded again.

vonage apps numbers link <APPLICATION_ID> <MSISDN>   # route a number's inbound traffic to it
vonage jwt create --app-id=<APPLICATION_ID> --private-key=./private.key
```

### REST API

```bash
curl -X POST https://api.nexmo.com/v2/applications \
  -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "My App",
    "capabilities": {
      "voice": {
        "webhooks": {
          "answer_url": { "address": "https://example.com/answer", "http_method": "GET" },
          "event_url":  { "address": "https://example.com/event",  "http_method": "POST" }
        }
      },
      "messages": {
        "webhooks": {
          "inbound_url": { "address": "https://example.com/inbound", "http_method": "POST" },
          "status_url":  { "address": "https://example.com/status",  "http_method": "POST" }
        }
      }
    }
  }'
```

The response includes `keys.private_key` — **this is the only time the API returns it**. Store it immediately.

**SDKs** — Node exposes application CRUD via the `@vonage/applications` module (through `vonage.applications` on the umbrella client) and Python via the `vonage-application` sub-package (`client.application.*`); their request models mirror the JSON above. The JSON shapes in the curl example are the source of truth — check each SDK's README for exact method names, and when in doubt create via CLI or curl and manage configuration in the dashboard.

---

## Key Patterns

### The capabilities object (verified field reference)

| Capability | Webhooks | Extra settings |
|------------|----------|----------------|
| `voice` | `answer_url`, `fallback_answer_url`, `event_url` — each `{address, http_method (GET/POST), connect_timeout (300–1000 ms), socket_timeout (1000–5000 ms; event_url up to 10000 ms)}` | `signed_callbacks` (bool), `conversations_ttl` (hours, 1–9000), `leg_persistence_time` (days, 1–31), `region` (`na-east`, `na-west`, `eu-east`, `eu-west`, `apac-sng`, `apac-australia`) |
| `messages` | `inbound_url`, `status_url` — `{address, http_method: "POST"}` | — |
| `rtc` | `event_url` | `signed_callbacks` (bool); rtc events relate to Client SDK / Conversation usage |
| `verify` | `status_url` (POST) | Verify v2 event/summary webhooks |
| `video` | Per-event callbacks, each `{address, http_method: "POST", active}` for: `archive_status`, `connection_created`, `connection_destroyed`, `session_created`, `session_destroyed`, `session_notification`, `stream_created`, `stream_destroyed`, `render_status`, `captions_status`, `broadcast_status`, `sip_call_created`, `sip_call_updated`, `sip_call_destroyed`, `sip_call_mute_forced` | `server_side_encryption`, `end_to_end_encryption`, `cloud_storage` (bools) |
| `network_apis` | — | `network_application_id`, `redirect_uri` (Network Registry flows) |
| `vbc` | — | Empty object `{}` |

Field names are exact — note `connect_timeout` (not `connection_timeout`), and `http_method` values `GET`/`POST`.

Set `signed_callbacks: true` on `voice`/`rtc` so webhooks arrive JWT-signed (newer applications default to signed callbacks; older ones may not) — validate them per `vonage-webhook-security`.

### Keypair management

- **Vonage-generated (default):** omit `keys` on create; the response (or dashboard download) contains `private.key`. Not retrievable later.
- **Bring your own:** generate an RSA keypair yourself and supply only the **public key** (`keys.public_key`) on create/update — Vonage never sees your private key.
- **Rotation:** regenerating the keypair (dashboard or `PUT` with a new `public_key`) invalidates the old private key immediately.

### Link numbers (inbound routing)

Linking happens via the **Numbers API**, not the Application API:

```bash
curl -X POST https://rest.nexmo.com/number/update \
  -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  -d "country=GB&msisdn=447700900000&app_id=$VONAGE_APPLICATION_ID"
```

or `vonage apps numbers link <id> <msisdn>`. Once linked, inbound calls hit the Application's `answer_url` and inbound messages its `inbound_url`. WhatsApp senders must also be linked to the Application to send. See `vonage-numbers`.

### List / inspect / update / delete

```
GET    /v2/applications?page_size=25&page=1     # HAL-style: _embedded.applications[], total_items, total_pages
GET    /v2/applications/:id
PUT    /v2/applications/:id                      # full update — send the complete desired config
DELETE /v2/applications/:id
```

CLI: `vonage apps list`, `vonage apps show <id>`, `vonage apps update <id> --name="..."`, `vonage apps delete <id>`, `vonage apps capabilities <action> <id> ...`.

### Infrastructure-as-code pattern

Applications are plain JSON — keep the desired capabilities object in your repo and idempotently `PUT` it on deploy, with per-environment webhook hostnames. This plus `vonage numbers` gives fully scripted environment setup; the Vonage tooling MCP server also exposes `create-application` and `link-number-to-vonage-application` tools (see `vonage-sdks-and-tools`).

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 on `/v2/applications` | Wrong key/secret, or not using Basic auth (the documented method) | Use Basic auth with account key/secret |
| JWT 401s after key regeneration | Old private key invalidated | Mint JWTs with the new key everywhere |
| Inbound calls/messages not arriving | Number not linked to the application | Link via `number/update` `app_id` or CLI |
| Webhook config rejected | Out-of-range timeouts (connect 300–1000 ms, socket 1000–5000 ms) or bad `http_method` | Fix values to the ranges above |

---

## CANNOT

- **Cannot re-download a private key.** Returned once at creation/regeneration; if lost, regenerate (which breaks existing JWT minting until rolled out).
- **Cannot link numbers through the Application API** — linking is a Numbers API operation (`app_id` on `POST /number/update`).
- **Cannot use a `meetings` capability** — the Meetings API is sunset (service ended 2025-06-30); use the Video API instead.
- **Cannot assume partial updates** — the update operation is a `PUT`; send the complete desired configuration.
- **Cannot authenticate other JWT APIs with the *account* key/secret by putting them in a JWT** — application JWTs are signed with the Application's private key only.

---

## Next Steps

- **Auth model + minting JWTs:** `vonage-auth`
- **Buy the number you'll link:** `vonage-numbers`
- **Wire up and validate webhooks:** `vonage-webhook-security`, `vonage-messages-webhooks`
- **Start building:** `vonage-voice-calls`, `vonage-messages-send`, `vonage-video-sessions`, `vonage-verify-otp`
- **Script it from the terminal:** `vonage-cli-reference`

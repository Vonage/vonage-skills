---
name: vonage-sip
description: >
  Connect Vonage Voice API calls to/from SIP: inbound Programmable SIP domains
  (SIP -> your answer_url), outbound NCCO connect to a sip endpoint, and the
  Domain Service (psip) API — ACL/Digest auth, TLS/SRTP. Use for "SIP trunk",
  "SIP domain", "PBX/Asterisk to Vonage", "BYOC". Self-service.
---

## Overview

Vonage's **Programmable SIP** connects the Voice API to SIP endpoints in both directions. There are two related surfaces, both on the developer platform and both **self-service** (no sales gate):

1. **Programmable SIP (Voice API)** — inbound calls arrive at a Vonage **SIP domain** and are routed to your Vonage Application's `answer_url` (NCCO); outbound calls reach a SIP endpoint via the NCCO **`connect`** action with a `sip` endpoint.
2. **SIP Dashboard** — a one-click UI to create and manage a **SIP trunk** (add numbers, manage SIP URIs, inbound + outbound), backed by the **Domain Service / Programmable SIP API** (`psip`).

> This is the **API-platform** SIP product. The enterprise **VBC/UCaaS SIP trunking** product is a *separate*, sales-gated offering and is out of scope here.

---

## Prerequisites

- A **Voice-enabled Vonage Application** with an Application ID (`vonage-application-setup`) — required before you can provision a SIP domain.
- `VONAGE_API_KEY` / `VONAGE_API_SECRET` — the provisioning API uses **Basic auth** (`vonage-auth`).
- For **outbound** SIP that dials the PSTN, a purchased Vonage number (`vonage-numbers`).

---

## Quickstart

### Inbound — provision a SIP domain (Domain Service / `psip`)

Host `api.nexmo.com/v1/psip`, **Basic auth**.

```bash
curl -X POST -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/v1/psip" \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "mycompany",
    "application_id": "'"$VONAGE_APPLICATION_ID"'",
    "acl": ["180.180.180.180/30", "190.190.190.190"],
    "digest_auth": true,
    "tls": "optional",
    "srtp": "optional"
  }'
```

The body also accepts `domain_type` (`app` default, or `trunk`). Manage domains with `GET`/`PUT`/`DELETE https://api.nexmo.com/v1/psip/{domain}`.

Inbound calls then hit the domain and route to your Application's `answer_url`:

```
sip:<number>@mycompany.sip-us.vonage.com     # USA
sip:<number>@mycompany.sip-eu.vonage.com     # Europe
sip:<number>@mycompany.sip-ap.vonage.com     # Asia Pacific
```

### Outbound — NCCO `connect` to a SIP endpoint

Return this NCCO from your `answer_url` (see `vonage-voice-ncco`):

```json
[
  {
    "action": "connect",
    "endpoint": [
      {
        "type": "sip",
        "uri": "sip:rebekka@sip.example.com;transport=tls;media=srtp",
        "headers": { "location": "New York City" },
        "standardHeaders": { "User-to-User": "342342ef34;encoding=hex" }
      }
    ]
  }
]
```

- `uri` (or mutually-exclusive `user` + `domain`).
- `headers` → sent as custom `X-<key>` SIP headers.
- `standardHeaders` → currently just `User-to-User` (UUI, RFC 7433) — **not** `X-` prefixed.
- **TLS / SRTP** → append URI modifiers with `;`: `;transport=tls` and/or `;media=srtp`.

---

## Key Patterns

### Authenticating inbound SIP

Two mechanisms (use either or both):
- **ACL / IP allowlist** — CIDR or single IPs on the domain (`acl` array above).
- **Digest Authentication** (`digest_auth: true`) — supports up to **200 users**; credentials are auto-generated in the SIP Dashboard or created via the `psip` users endpoint. **Password rules: 12–64 chars, ≥1 digit, 1 lowercase, 1 uppercase**.

### Custom inbound headers

SIP headers prefixed **`X-`** are forwarded to your `answer_url` with a **`SipHeader_`** prefix. Headers starting with **`X-Nexmo` are excluded**.

### Ports & transport

- **UDP 5060**, **TCP 5060**, **TLS 5061** (TLS **1.2 required** — older versions disabled).
- Trunk health checks use SIP **OPTIONS**; session timers per RFC 4028 are supported.

### Media & codecs

- Media: **RTP or SRTP**; a **single crypto suite** only: `AES_CM_128_HMAC_SHA1_80`.
- Codecs: PCMA (G711a), PCMU (G711u), iLBC, **G729 (annexb/annexd NOT supported)**, G722, Speex16.
- **DTMF**: out-of-band, RFC 4733.
- Numbers must be **E.164** (both dialed number and From-header CLI).
- **STIR/SHAKEN**: optional pass-through for US customers (needs a valid Identity header); US outbound custom signatures are feature-request-gated.

### IP allowlisting (for your firewall)

If you allowlist Vonage's SIP-signaling and RTP/media subnets on your side, **don't hardcode ranges from memory** — Vonage publishes them in the Knowledge Base and recommends allowing the primary subnets to survive future changes. Pull the current ranges from the Documentation MCP or the Vonage KB (a dashboard-only lookup — see `vonage-account-setup` → *Dashboard-only tasks*).

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Inbound SIP rejected | Source IP not in the domain ACL, or Digest auth failing | Add the IP/CIDR to `acl`; check digest credentials |
| 401 on `/v1/psip` | JWT used instead of Basic | Use Basic auth with account key/secret |
| Domain provisioning fails | No Voice-enabled Application, or bad domain name | Create the Application first; name = letters/digits/dashes, 5–32 chars |
| Custom header not arriving | Header not `X-` prefixed, or is `X-Nexmo…` | Prefix with `X-`; `X-Nexmo` is stripped |
| No audio / media fails | Unsupported codec/crypto, or IPv6 | Use a supported codec + `AES_CM_128_HMAC_SHA1_80`; **IPv6 is not supported** |

---

## CANNOT

- **Cannot provision a SIP domain without a Voice-enabled Application.**
- **Cannot use IPv6** for SIP endpoints.
- **Cannot use JWT** on the `psip` provisioning API — Basic auth only; host `api.nexmo.com`.
- **Cannot use G729 annexb/annexd**, or a crypto suite other than `AES_CM_128_HMAC_SHA1_80`.
- **Cannot forward `X-Nexmo…` headers** to your app — they're excluded.
- **Cannot hardcode Vonage SIP/RTP IP ranges** — pull the current list from the KB.
- **Cannot use this for VBC/UCaaS enterprise SIP trunking** — that's a separate, sales-gated product.

---

## Next Steps

- **The Application that SIP routes to:** `vonage-application-setup`
- **NCCO `connect` and other actions:** `vonage-voice-ncco`
- **Placing/receiving calls generally:** `vonage-voice-calls`
- **Numbers for outbound PSTN:** `vonage-numbers`
- **Webhook signature validation:** `vonage-webhook-security`

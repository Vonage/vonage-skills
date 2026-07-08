---
name: vonage-messages-send
description: >
  Send messages with the Vonage Messages API (v1) — one endpoint for SMS, MMS,
  RCS, WhatsApp, Messenger, Viber, and Email: text, media, templates, multi-
  channel failover. Use for "send SMS", "text message", "WhatsApp message",
  "MMS". Replaces the legacy SMS API — don't use that for new builds.
---

## Overview

**One call to `POST https://api.nexmo.com/v1/messages` sends on any channel.** The `channel` field selects the network; `message_type` selects the content shape. Success is **HTTP 202** with a `message_uuid` — delivery is asynchronous, tracked via the status webhook (`vonage-messages-webhooks`).

| `channel` | `from` | `to` | Outbound `message_type`s | Notes |
|-----------|--------|------|--------------------------|-------|
| `sms` | Your number or alphanumeric sender (locality-dependent) | E.164 digits, **no leading `+`** | `text` | 1000-char limit, unicode auto-detected |
| `mms` | US short code, 10DLC, or verified toll-free number | E.164 digits | `text`, `image`, `audio`, `video`, `vcard`, `file`, `content` | **US & Canada only** |
| `rcs` | Your registered RBM agent ID (e.g. `MyBrand`) | E.164 digits | `text`, `image`, `video`, `file`, `card`, `carousel`, `custom` | Managed accounts; see `vonage-messages-rcs` |
| `whatsapp` | Your WABA-linked number | Phone number or BSUID | `text`, `image`, `audio`, `video`, `file`, `template`, `sticker`, `reaction`, `custom` | 24-h window rules; see `vonage-messages-whatsapp` |
| `messenger` | Your Facebook Page ID | User's PSID | `text`, `image`, `audio`, `video`, `file` | User must message you first |
| `viber_service` | Your Viber service ID (numeric, not a phone number) | Phone number | `text`, `image`, `video`, `file` | Viber-approved businesses only |
| `email` (beta) | Verified sending domain | Email address | `text`, `html`, `content` | Requires `email.subject`; see `vonage-messages-email` |

**Host:** `api.nexmo.com` (regional: `api-eu` / `api-us` / `api-ap` `.nexmo.com`). The Messages API does **not** live on `api.vonage.com` — don't emit that host.

**Auth:** JWT from a Vonage Application (recommended — required for application webhooks and ACLs) or Basic auth (fine for a first test). Never both in one request. See `vonage-auth`.

---

## Prerequisites

- Vonage account (`vonage-account-setup`) and, for JWT auth, an Application with the `messages` capability (`vonage-application-setup`). Link your number to the Application — required for WhatsApp sending and for inbound/status webhooks to reach the Application's URLs
- Env vars: `VONAGE_APPLICATION_ID`, private key (or `VONAGE_API_KEY`/`VONAGE_API_SECRET` for Basic)
- SDK: `npm install @vonage/server-sdk` / `pip install vonage`
- A channel-appropriate sender (see table above; buy numbers via `vonage-numbers`)

---

## Quickstart

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');
const { Auth } = require('@vonage/auth');
const { SMS } = require('@vonage/messages');

const vonage = new Vonage(new Auth({
  applicationId: process.env.VONAGE_APPLICATION_ID,
  privateKey: process.env.VONAGE_PRIVATE_KEY_PATH,
}));

// SMS — channel classes are exported for every channel/type
const { messageUUID } = await vonage.messages.send(new SMS({
  to: '447700900001',
  from: '447700900000',
  text: 'Your order has shipped.',
}));

// WhatsApp image — plain objects work too (camelCase keys)
await vonage.messages.send({
  channel: 'whatsapp',
  messageType: 'image',
  to: '447700900001',
  from: process.env.WHATSAPP_NUMBER,
  image: { url: 'https://example.com/receipt.jpg', caption: 'Your receipt' },
});
```

**Python**
```python
import os
from vonage import Vonage, Auth
from vonage_messages import Sms

client = Vonage(Auth(
    application_id=os.environ["VONAGE_APPLICATION_ID"],
    private_key=os.environ["VONAGE_PRIVATE_KEY_PATH"],
))

# SMS — note from_ with trailing underscore
response = client.messages.send(Sms(
    to="447700900001",
    from_="447700900000",
    text="Your order has shipped.",
))
print(response.message_uuid)
```

**curl**
```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)

curl -X POST https://api.nexmo.com/v1/messages \
  -H "Authorization: Bearer $JWT" \
  -H 'Content-Type: application/json' \
  -d '{
    "channel": "sms",
    "message_type": "text",
    "to": "447700900001",
    "from": "447700900000",
    "text": "Your order has shipped."
  }'
```

Response: `202` + `{"message_uuid": "aaaaaaaa-bbbb-4ccc-8ddd-0123456789ab"}`.

---

## Key Patterns

### Multi-channel failover (native — no separate API)

Add a top-level `failover` array; each entry is a complete message object on any channel. Vonage sends the next entry if the previous one is `rejected`:

```json
{
  "channel": "whatsapp",
  "message_type": "text",
  "to": "447700900001",
  "from": "14155550100",
  "text": "Your code is 123456",
  "failover": [
    {
      "channel": "sms",
      "message_type": "text",
      "to": "447700900001",
      "from": "447700900000",
      "text": "Your code is 123456"
    }
  ]
}
```

The 202 response gains a `workflow_id`, and every status webhook gains `workflow {workflow_id, items_number, items_total}` so you can tell which leg delivered. (The old **Dispatch API** is closed to new users since 2025-08-31 — do not use it.)

### Send media

Media messages take a content object per type: `image: {url, caption}`, `file: {url, name, caption}`, etc. Channel limits differ — WhatsApp images are `.jpg/.jpeg/.png` with 3000-char captions; MMS images `.jpg/.png/.gif/.bmp` ≤600 KB for widest carrier support (1 MB only on IMI short codes); RCS media up to 100 MB. The URL must be publicly fetchable — error 1380 means Vonage couldn't retrieve it.

### Useful top-level options (all channels)

| Field | Purpose |
|-------|---------|
| `client_ref` (≤100 chars) | Your correlation ID, echoed in every status webhook |
| `webhook_url` | Per-message status-webhook override (beats application- and account-level settings) |
| `webhook_version` | `v1` (use this) or legacy `v0.1` webhook format |
| `ttl` | Delivery attempt window, per channel (SMS 20–604800 s; MMS 300–259200 s; RCS 20–259200 s) |
| `failover` | Array of fallback messages (above) |

SMS extras: `sms.encoding_type` (`auto` default), `sms.content_id`/`sms.entity_id` (India DLT and similar regulatory fields), `sms.pool_id` (number pools). MMS extra: `mms.participants` (group MMS).

### Delivery statuses

`submitted` → `delivered` (or `rejected` / `undeliverable`). `read` exists **only** on RCS, WhatsApp, Messenger, Viber, and Email — never SMS/MMS. Handle statuses via `vonage-messages-webhooks`.

### Mark read / typing indicator / revoke (PATCH)

`PATCH https://api.nexmo.com/v1/messages/:message_uuid` (JWT only): mark inbound WhatsApp/RCS `read`, show a WhatsApp `replying_indicator`, or set an outbound RCS message to `revoked`. SDK helpers: `client.messages.mark_whatsapp_message_read(uuid)` / `client.messages.revoke_rcs_message(uuid)` (Python).

### US compliance in one paragraph

Sending SMS/MMS from US 10-digit numbers requires **10DLC registration** (brand + campaign, via dashboard or the 10DLC API — unregistered traffic gets blocked or hits error 1460). No sandbox bypasses 10DLC — there is no SMS sandbox. Registration is on the user's side and takes time, but the build isn't blocked: have the user start 10DLC while you build the send flow against Prism (request/response shape) or a trial number, then send live once the brand/campaign is approved (`vonage-sandbox-testing` → *Don't down tools while the gate clears*). Toll-free numbers require verification (~30 MPS once verified). STOP/HELP opt-out handling is mandatory for US traffic — error **1240** means the recipient texted STOP; do not retry. Vonage's Opt-Out Assist can manage keywords and block lists for you — see `vonage-opt-out-assist` (must be enabled by an account manager/support; US/Canada only).

---

## Common Errors

RFC 7807-shaped bodies with a numeric code in the `type` URL (`.../api-errors/messages#1120`); 422 adds `invalid_parameters`.

| Code | Meaning | Fix |
|------|---------|-----|
| 1000 | Throttled — over your rate limit (default 75 req/s per API key) | Back off and retry; ask your account manager for more |
| 1010 / 1020 | Missing / invalid params | Check `invalid_parameters` in the body |
| 1022 | Invalid template | WhatsApp template not in your namespace, or name/locale wrong |
| 1120 | Invalid sender | `from` wrong for the channel (see channel table) |
| 1160 | Non-whitelisted destination | Trial account — allowlist the number or top up (`vonage-account-setup`) |
| 1240 | Illegal number | Recipient opted out (STOP) — do not retry |
| 1340 | Outside allowed window | WhatsApp 24-h window / Messenger window closed — use a template |
| 1380 / 1381 / 1382 | Media unreachable / too large / unsupported | Fix the media URL, size, or type |
| 1460 | Daily limit exceeded | US 10DLC unregistered — register brand + campaign |
| 402 (HTTP) | Low balance | Top up |

Full catalog: developer.vonage.com/en/api-errors/messages

---

## CANNOT

- **Cannot send cross-channel in one message body** — one `channel` per message; use `failover` for multi-channel sequencing.
- **Cannot send WhatsApp free-form outside the 24-hour window** — template (`message_type: template`) required. See `vonage-messages-whatsapp`.
- **Cannot send MMS outside the US/Canada.** International rich media → WhatsApp or RCS.
- **Cannot use a leading `+` or `00` in `to`/`from`** — normalize to E.164 **digits only**: strip `+`, spaces, dashes, and any leading national `0`, then prepend the country code (`447700900001`, not `+447700900001` or `07700900001`). Responses return the `+`-prefixed form — don't feed that value back as input.
- **Cannot get a `read` status on SMS or MMS.**
- **Cannot use the legacy SMS API body fields here** (`type=unicode`, `status-report-req`…) — different API (`rest.nexmo.com/sms/json`). The legacy API remains only for niches it exclusively serves (HIPAA capability, per-segment DLRs, >500 msg/s throughput); everything else belongs on Messages. See `vonage-legacy-migration`.
- **Cannot use the Dispatch API for failover** — closed to new users; use the native `failover` array.
- **Cannot rely on synchronous delivery confirmation** — 202 means accepted, not delivered; wire up status webhooks.

---

## Next Steps

- **Pick the right channel first:** `vonage-messaging-channel-advisor`
- **Receive messages + delivery statuses:** `vonage-messages-webhooks`
- **WhatsApp specifics (WABA, templates, 24-h window, sandbox):** `vonage-messages-whatsapp`
- **RCS specifics (agents, rich cards, revocation):** `vonage-messages-rcs`
- **OTP flows — don't hand-roll on raw SMS:** `vonage-verify-otp`
- **Buy/configure sender numbers:** `vonage-numbers`
- **Auth model:** `vonage-auth`

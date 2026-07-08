---
name: vonage-messages-whatsapp
description: >
  WhatsApp Business messaging via the Vonage Messages API: WABA onboarding
  (Embedded Sign-up), the 24-hour window, message templates, interactive
  messages, and the free Sandbox. Use for "send a WhatsApp message", "WhatsApp
  template", "WABA", "sandbox" — after vonage-messages-send.
---

## Overview

WhatsApp on Vonage is `channel: "whatsapp"` on `POST https://api.nexmo.com/v1/messages` (see `vonage-messages-send` for the base shape). What makes WhatsApp different from every other channel:

1. **You need a WhatsApp Business Account (WABA)** with a number provisioned through Vonage, and that number must be **linked to a Vonage Application** to send.
2. **The 24-hour customer care window** governs what you may send: free-form messages only within 24 hours of the user's last message; outside it, only pre-approved **templates**.
3. **Templates are Meta-approved content** with numbered placeholders, sent with `message_type: "template"` plus a mandatory `whatsapp.locale`.

For development, skip onboarding entirely and use the **Messages API Sandbox** (below).

---

## Prerequisites

- Application + JWT auth (`vonage-application-setup`, `vonage-auth`) — the WhatsApp number must be linked to the Application
- For production: a WABA onboarded via the Vonage dashboard's **Embedded Sign-up** (or the partner Hosted Embedded Sign-up flow via the Channel Manager API); Meta business verification and an approved display name
- For development: sandbox allowlisting (dashboard > Messages API Sandbox — send the QR-code/keyword message from your phone to allowlist it)

---

## Quickstart

### Sandbox (no WABA needed)

Same body as production, different host:

```bash
curl -X POST https://messages-sandbox.nexmo.com/v1/messages \
  -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  -H 'Content-Type: application/json' \
  -d '{
    "channel": "whatsapp",
    "message_type": "text",
    "to": "447700900001",
    "from": "'$SANDBOX_WHATSAPP_NUMBER'",
    "text": "Hello from the sandbox!"
  }'
```

(The sandbox WhatsApp number is shown on the dashboard's Messages API Sandbox page.)

Sandbox limits: WhatsApp/Viber/Messenger (+ Instagram Early Access) only, ~100 messages/month, 1 msg/s, recipients must be allowlisted, own webhook settings in the dashboard. The 24-hour window rules still apply — it's a faithful simulator. For the full sandbox picture (this, the Network Registry Playground, and Prism local mocking), see `vonage-sandbox-testing`.

WABA / Meta review is on the user's side and can take days. Don't wait for it to start building: have the user begin the review while you build the integration against this sandbox (or Prism for pure request/response shape), then swap to the production WhatsApp sender once the WABA is approved. See `vonage-sandbox-testing` → *Don't down tools while the gate clears*.

### Production free-form text (inside the 24-h window)

**Node.js**
```javascript
await vonage.messages.send({
  channel: 'whatsapp',
  messageType: 'text',
  to: '447700900001',
  from: process.env.WHATSAPP_NUMBER,
  text: 'Thanks for reaching out — how can we help?',
});
```

**Python**
```python
import os
from vonage_messages import WhatsappText

client.messages.send(WhatsappText(   # client built as in vonage-messages-send
    to="447700900001",
    from_=os.environ["WHATSAPP_NUMBER"],
    text="Thanks for reaching out — how can we help?",
))
```

### Template (required outside the 24-h window / first contact)

```bash
curl -X POST https://api.nexmo.com/v1/messages \
  -H "Authorization: Bearer $JWT" \
  -H 'Content-Type: application/json' \
  -d '{
    "channel": "whatsapp",
    "message_type": "template",
    "to": "447700900001",
    "from": "14155550100",
    "template": {
      "name": "your_namespace_template_name",
      "parameters": ["Sarah", "ORDER-12345"]
    },
    "whatsapp": {
      "policy": "deterministic",
      "locale": "en_US"
    }
  }'
```

`parameters` map positionally to `{{1}}`, `{{2}}`… in the approved template. `whatsapp.locale` (WhatsApp/Meta language code, e.g. `en_US` — underscore, **not** BCP-47's `en-US`) is **required**; `policy` is always `deterministic`.

---

## Key Patterns

### The 24-hour customer care window

- Opens when the user messages you, or replies to your template.
- Inside: any message type. How each message is priced is reported back on the status webhook (`pricing.type` values like `regular` or `free_customer_service`, `pricing.category` like `service`).
- Outside (or first-ever contact): **template only** — anything else fails with error **1340 "Outside of the allowed window"**.
- Architecture: store the timestamp of the last inbound user message per conversation; branch template-vs-freeform on `now - last_inbound < 24h`.

### Message types beyond text

| `message_type` | Content | Notes |
|-----------------|---------|-------|
| `image` / `audio` / `video` / `file` | `{url, caption?, name?}` | image `.jpg/.jpeg/.png`; audio `.aac/.m4a/.amr/.mp3/.opus`; video `.mp4/.3gpp` (H.264+AAC only) |
| `sticker` | `{url}` — `.webp` | |
| `reaction` | `{action: "react", emoji}` or `{action: "unreact"}` | **Requires `context.message_uuid`** of the message being reacted to |
| `template` | Above | Only templates from **your own namespace** (else error 1022) |
| `custom` | Raw Meta payload passed through | Interactive list messages, reply buttons, product messages — anything the Meta Cloud API supports that Vonage hasn't modeled natively |

`context: {message_uuid}` also quotes/replies to a specific earlier message. `to` may be a phone number or a WhatsApp **Business-Scoped User ID** (BSUID, e.g. `US.13491208655302741918`).

### Interactive messages via `custom`

```json
{
  "channel": "whatsapp",
  "message_type": "custom",
  "to": "447700900001",
  "from": "14155550100",
  "custom": {
    "type": "interactive",
    "interactive": {
      "type": "button",
      "body": { "text": "Confirm your appointment for Tuesday 10:00?" },
      "action": {
        "buttons": [
          { "type": "reply", "reply": { "id": "yes", "title": "Confirm" } },
          { "type": "reply", "reply": { "id": "no", "title": "Reschedule" } }
        ]
      }
    }
  }
}
```

The user's tap arrives on your inbound webhook as a reply/button payload.

### Read receipts and typing indicator

- Status webhooks include `read` for WhatsApp (in addition to submitted/delivered/rejected/undeliverable).
- Mark **inbound** messages read / show typing via `PATCH /v1/messages/:message_uuid` (JWT): `{"status": "read"}` or `{"replying_indicator": {"show": true, "type": "text"}}` (auto-dismisses after ~25 s). Python helper: `client.messages.mark_whatsapp_message_read(uuid)`.

### Pricing signals (Per-Message Pricing since 2025-07-01)

Status webhooks carry `whatsapp.pricing`: `pricing_model` (`PMP`/`CBP`), `type` (`regular`, `free_customer_service`, `free_entry_point`) and `category` (`authentication`, `authentication_international`, `marketing`, `marketing_lite`, `utility`, `service`, `referral_conversion`). Template *category* is set at template-approval time and drives cost — pick `utility`/`authentication` over `marketing` where truthful.

### Onboarding and limits

WABA onboarding runs through the Vonage dashboard (Embedded Sign-up) — a dashboard-only flow; walk the user through it with current steps (the *Dashboard-only tasks* convention in `vonage-account-setup`), not recited from memory. For ISVs, the **Hosted Embedded Sign-up** flow of the Channel Manager API applies instead; the resulting number is then linked to your Vonage Application (dashboard or External Accounts API). Until the display name is approved, business-initiated conversations are capped (~250/24 h); afterwards Meta's quality-based messaging tiers govern volume. Manage templates via the WhatsApp Template Management API (`developer.vonage.com/en/api/whatsapp-template-management`).

---

## Common Errors

| Code | Meaning | Fix |
|------|---------|-----|
| 1340 | Outside the allowed window | Send a template instead of free-form |
| 1022 | Invalid template | Template not in your namespace / wrong name / not approved |
| 1120 | Invalid sender | `from` isn't your WABA-linked number (or sandbox number when using the sandbox host) |
| 1000 | Throttled | Meta tier limits or Vonage rate limit — back off |
| 429 on sandbox | Sandbox fair-use exceeded (100/month, 1 msg/s) | Wait / move to production |

---

## CANNOT

- **Cannot send free-form outside the 24-hour window** — templates only.
- **Cannot use another namespace's template** — error 1022.
- **Cannot omit `whatsapp.locale` on template sends.**
- **Cannot send SMS/MMS/RCS through the sandbox** — it's WhatsApp/Viber/Messenger (+ Instagram EA) only.
- **Cannot send from a number that isn't linked to your Vonage Application.**
- **Cannot exceed Meta's messaging tier** for business-initiated conversations — that ceiling is Meta's, not Vonage's; quality rating earns upgrades.
- **Cannot send `reaction` without `context.message_uuid`.**

---

## Next Steps

- **Base send shapes and failover to SMS:** `vonage-messages-send`
- **Inbound messages, statuses, signed webhooks:** `vonage-messages-webhooks`
- **WhatsApp OTP without building it yourself:** `vonage-verify-otp` (has a whatsapp channel)
- **Channel selection rationale:** `vonage-messaging-channel-advisor`

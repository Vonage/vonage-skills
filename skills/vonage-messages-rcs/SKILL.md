---
name: vonage-messages-rcs
description: >
  RCS Business Messaging (RBM) via the Vonage Messages API: rich cards,
  carousels, suggested replies and actions, RBM agent onboarding, revocation,
  read receipts, SMS failover. Use for "RCS message", "rich card", "carousel",
  "RBM agent" — after vonage-messages-send covers the basic send.
---

## Overview

RCS on Vonage is `channel: "rcs"` on `POST https://api.nexmo.com/v1/messages`. It delivers branded, interactive messages (cards, carousels, tappable suggestions) natively in the default messaging app on supported devices.

Two facts shape every RCS project:

1. **Onboarding is account-managed.** You need an **RBM agent** (created through onboarding; Developer Mode activation, verification, and launch all go through your Vonage account manager). RCS is available to **managed accounts only**, in a growing but limited set of countries (the UK and Germany among the first, plus others across EMEA and the Americas) — country availability changes, so check the [RCS docs](https://developer.vonage.com/en/messages/concepts/rcs) or your account manager for the current list rather than assuming.
2. **`from` is your agent ID, not a phone number** — the exact alphanumeric Sender ID registered at onboarding (e.g. `MyBrand`).

Because not every recipient device/carrier supports RCS, production sends should carry an SMS `failover` (see `vonage-messages-send`).

---

## Prerequisites

- Managed Vonage account with a provisioned RBM agent (via account manager)
- Application + JWT auth (`vonage-application-setup`, `vonage-auth`)
- `RCS_SENDER_ID` — your registered agent ID

---

## Quickstart

**Text with SMS failover**

```bash
curl -X POST https://api.nexmo.com/v1/messages \
  -H "Authorization: Bearer $JWT" \
  -H 'Content-Type: application/json' \
  -d '{
    "channel": "rcs",
    "message_type": "text",
    "to": "447700900001",
    "from": "MyBrand",
    "text": "Your table for two is confirmed for 19:30 tonight.",
    "failover": [{
      "channel": "sms",
      "message_type": "text",
      "to": "447700900001",
      "from": "447700900000",
      "text": "Your table for two is confirmed for 19:30 tonight."
    }]
  }'
```

**Node.js**
```javascript
await vonage.messages.send({
  channel: 'rcs',
  messageType: 'text',
  to: '447700900001',
  from: process.env.RCS_SENDER_ID,
  text: 'Your table for two is confirmed for 19:30 tonight.',
});
```

**Python**
```python
import os
from vonage_messages import RcsText

client.messages.send(RcsText(   # client built as in vonage-messages-send
    to="447700900001",
    from_=os.environ["RCS_SENDER_ID"],
    text="Your table for two is confirmed for 19:30 tonight.",
))
```

---

## Key Patterns

### Suggested replies and actions (up to 11 per message, 4 per card)

Attach a `suggestions` array to text/media messages (or to individual cards). Suggestion `type` values: `reply`, and actions `dial`, `view_location`, `share_location`, `open_url`, `open_url_in_webview`, `create_calendar_event`. Every suggestion carries `text` (the chip label) and `postback_data` (returned to your webhook on tap):

```json
{
  "channel": "rcs",
  "message_type": "text",
  "to": "447700900001",
  "from": "MyBrand",
  "text": "Your delivery arrives tomorrow between 9:00–12:00.",
  "suggestions": [
    { "type": "reply", "text": "Reschedule", "postback_data": "reschedule" },
    { "type": "dial", "text": "Call support", "postback_data": "call", "phone_number": "+447700900000" },
    { "type": "open_url", "text": "Track parcel", "postback_data": "track", "url": "https://example.com/track/123" }
  ]
}
```

User taps arrive on your inbound webhook: a `reply` suggestion comes back as a `message_type: "reply"` payload (`reply.id` = your `postback_data`); action taps as `message_type: "button"` (`button.payload`). Wire those to your handler (`vonage-messages-webhooks`).

### Rich card

```json
{
  "channel": "rcs",
  "message_type": "card",
  "to": "447700900001",
  "from": "MyBrand",
  "card": {
    "title": "Weekend sale",
    "text": "20% off everything until Sunday.",
    "media_url": "https://example.com/sale.jpg",
    "media_height": "MEDIUM"
  },
  "rcs": { "card_orientation": "VERTICAL" }
}
```

Card fields: `title` (≤200 chars), `text` (≤2000), `media_url` (public URL — image, video, or PDF) are **required**; `media_height` (`SHORT`|`MEDIUM`|`TALL`) is required for `VERTICAL` orientation; optional `media_description` (accessibility), `thumbnail_url`, `media_force_refresh` (RCS caches media up to 60 days), and per-card `suggestions` (≤4). `rcs.card_orientation`: `VERTICAL` | `HORIZONTAL` (HORIZONTAL requires `rcs.image_alignment`: `LEFT`|`RIGHT`).

### Carousel

`message_type: "carousel"` with `carousel.cards` — an array of **2–10** card objects (same shape as above; carousel cards are always `VERTICAL`); `rcs.card_width`: `SMALL` | `MEDIUM`.

### Categories, TTL, and revocation

- `rcs.category` — required for compliance in some countries (e.g. France): `authentication`, `transaction`, `promotion`, `service-request`, `acknowledgement`.
- `ttl`: 20–259200 s (default 259200 = 72 h). If undelivered at expiry you get a status webhook and can trigger your own fallback (or just use `failover`).
- **Revoke an outbound message:** `PATCH /v1/messages/:message_uuid` with `{"status": "revoked"}` revokes it *if possible* (Python: `client.messages.revoke_rcs_message(uuid)`).

### Limits worth remembering

Text ≤ 3000 UTF-8 chars (Vonage's limit; 3072 is Google's raw RBM cap); media up to 100 MB; total payload ≤ 250 KB stringified JSON; `read` status supported (unlike SMS). Non-US conversational RCS records in the Reports API can lag up to 48 h (`vonage-reports`).

---

## Common Errors

| Code | Meaning | Fix |
|------|---------|-----|
| 1120 | Invalid sender | `from` must exactly match your registered agent ID |
| 1170 / 1260 | Invalid recipient / unreachable | Device or carrier not RCS-capable — use SMS failover |
| 1360 | TTL expired | Undelivered within `ttl` — fallback |
| 1020 | Invalid params | Check card/carousel required fields, orientation/alignment pairing |

---

## CANNOT

- **Cannot self-serve RCS onboarding** — RBM agent creation, developer mode, verification, and launch go through your Vonage account manager; managed accounts only.
- **Cannot use a phone number as `from`** — agent ID only.
- **Cannot reach every handset** — RCS availability depends on device + carrier + country; always plan SMS failover for critical traffic.
- **Cannot exceed 11 suggestions per message (4 per card), or 2–10 cards per carousel.**
- **Cannot guarantee revocation** — the PATCH revokes the message "if possible."
- **Cannot send RCS via the Messages API Sandbox** — sandbox covers WhatsApp/Viber/Messenger (+ Instagram Early Access) only.

---

## Next Steps

- **Base send + failover mechanics:** `vonage-messages-send`
- **Handle taps, inbound messages, statuses:** `vonage-messages-webhooks`
- **Channel strategy (RCS vs WhatsApp vs SMS):** `vonage-messaging-channel-advisor`
- **RCS as an OTP channel:** `vonage-verify-otp`

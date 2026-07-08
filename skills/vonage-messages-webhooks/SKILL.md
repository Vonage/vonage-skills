---
name: vonage-messages-webhooks
description: >
  Receive inbound messages and delivery status callbacks from the Vonage
  Messages API: webhook config levels, inbound/status payloads per channel, JWT
  signature validation. Use for "receive SMS", "inbound WhatsApp", "delivery
  receipt", "DLR", "status callback", or when webhooks fail validation.
---

## Overview

The Messages API delivers two webhook types, both `POST` JSON:

| Webhook | Fires when | You respond |
|---------|-----------|-------------|
| **Inbound** (`inbound_url`) | A user messages your number/agent/WABA | `200` (or `204`) quickly |
| **Status** (`status_url`) | A sent message changes state: `submitted` → `delivered` / `rejected` / `undeliverable` (+ `read` on RCS/WhatsApp/Messenger/Viber/Email) | `200` (or `204`) |

**Configuration precedence (highest wins):**

1. Per-message `webhook_url` + `webhook_version` on the send call
2. **Application-level** — the `messages` capability's `inbound_url`/`status_url` (recommended; requires the number linked to the application — see `vonage-application-setup`)
3. **Account-level** — dashboard settings (also where the default API version v1 vs legacy v0.1 is chosen)

Use webhook format **v1**. The v0.1 nested format (`to: {type, number}`, `message: {content: …}`) is legacy — see `vonage-legacy-migration`.

---

## Prerequisites

- Application with `messages` capability + linked number (`vonage-application-setup`)
- Public HTTPS endpoint (ngrok for local dev — `vonage-webhook-security`)
- Your **signature secret** from the dashboard (for validating signed webhooks), and `npm install @vonage/jwt` / `pip install pyjwt`

---

## Quickstart

Receive an inbound message and validate the signature before trusting it.

**Node.js (Express)**
```javascript
const express = require('express');
const crypto = require('crypto');
const { verifySignature } = require('@vonage/jwt');

const app = express();
app.use(express.json({
  verify: (req, res, buf) => { req.rawBody = buf; },   // keep raw bytes for payload_hash
}));

function isValidWebhook(req) {
  const token = (req.headers.authorization || '').split(' ')[1];
  if (!token || !verifySignature(token, process.env.VONAGE_SIGNATURE_SECRET)) return false;
  const claims = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString());
  const bodyHash = crypto.createHash('sha256').update(req.rawBody).digest('hex');
  return claims.payload_hash === bodyHash;   // proves the body wasn't tampered with
}

app.post('/webhooks/inbound', (req, res) => {
  if (!isValidWebhook(req)) return res.status(401).end();
  const { channel, message_uuid, from, text } = req.body;
  console.log(`[${channel}] ${from}: ${text}`);
  res.status(200).end();   // respond fast; process async
});

app.post('/webhooks/status', (req, res) => {
  if (!isValidWebhook(req)) return res.status(401).end();   // status webhooks are signed too — validate them
  const { message_uuid, status, error, client_ref } = req.body;
  if (status === 'rejected' || status === 'undeliverable') {
    console.error(`Message ${message_uuid} (${client_ref}) failed:`, error);
  }
  res.status(200).end();
});

app.listen(3000);
```

**Python (Flask)** — validate the JWT with the signature secret (HS256) and check the payload hash:
```python
import os, hashlib, jwt
from flask import Flask, request

app = Flask(__name__)
SIGNATURE_SECRET = os.environ["VONAGE_SIGNATURE_SECRET"]

def is_valid_webhook(req) -> bool:
    auth = req.headers.get("Authorization", "")
    if not auth.startswith("Bearer "):
        return False
    try:
        claims = jwt.decode(auth[7:], SIGNATURE_SECRET, algorithms=["HS256"])
    except jwt.InvalidTokenError:
        return False
    body_hash = hashlib.sha256(req.get_data()).hexdigest()
    return claims.get("payload_hash") == body_hash

@app.post("/webhooks/inbound")
def inbound():
    if not is_valid_webhook(request):
        return "", 401
    data = request.get_json()
    print(f"[{data['channel']}] {data['from']}: {data.get('text')}")
    return "", 200

@app.post("/webhooks/status")
def status():
    if not is_valid_webhook(request):   # status webhooks are signed too — validate them
        return "", 401
    data = request.get_json()
    if data["status"] in ("rejected", "undeliverable"):
        print(f"{data['message_uuid']} failed: {data.get('error')}")
    return "", 200
```

---

## Key Patterns

### Signed webhooks (always validate)

Messages webhooks arrive with `Authorization: Bearer <JWT>`, signed **HS256 with your account signature secret** (dashboard settings; the SMS "signature method" dropdown does *not* affect this — Messages webhooks always use SHA-256). Validation is two steps:

1. Verify the JWT with the signature secret (the `api_key` claim tells you which secret, if you rotate).
2. Compare `sha256(raw_body)` with the JWT's `payload_hash` claim — this proves the body wasn't tampered with. **Use the raw bytes**, not a re-serialized JSON object.

Full cross-product guidance: `vonage-webhook-security`.

### Status payload (what to store)

```json
{
  "message_uuid": "aaaaaaaa-bbbb-4ccc-8ddd-0123456789ab",
  "to": "447700900001",
  "from": "447700900000",
  "channel": "sms",
  "timestamp": "2026-07-11T12:00:00Z",
  "status": "delivered",
  "client_ref": "order-12345",
  "usage": { "currency": "EUR", "price": "0.0333" },
  "destination": { "network_code": "23410" },
  "sms": { "count_total": "2" }
}
```

- `client_ref` echoes what you sent — key your delivery tracking on it plus `message_uuid`.
- Failures carry an `error {type, title, detail, instance}` object — the numeric code in `type` maps to the catalog in `vonage-messages-send`.
- WhatsApp `delivered`/`read` statuses add the `whatsapp` object (pricing category, conversation info); failover sends add `workflow {workflow_id, items_number, items_total}` telling you which leg this status belongs to.
- Statuses are **per message, not ordered-guaranteed** — treat handlers as idempotent on (`message_uuid`, `status`).

### Inbound payload per channel

Common: `channel`, `message_uuid`, `to`, `from`, `timestamp`, plus a content node matching `message_type` (`text`, `image {url, name, caption}`, …). Channel extras:

- **SMS:** `sms.num_messages` (concatenated segments), `sms.keyword` (first word, useful for STOP/HELP/keyword routing), `usage`, `origin.network_code`
- **WhatsApp:** `profile.name`, `context` (which message they replied to), order/contacts payloads for commerce, `reply`/`button` for interactive taps
- **RCS:** `reply` / `button` message types deliver `postback_data` from suggested replies/actions; also `location`, media types
- **MMS/RCS/WhatsApp media:** inbound media URLs point at Vonage media servers (e.g. `https://api-eu.nexmo.com/v3/media/<uuid>`) — download and persist promptly; don't hot-link them to end users

### Retries

If your endpoint fails, Vonage retries with increasing backoff (documented for the sandbox as 5, 10, 20, 40, 80, 160, 320, 640 s, then every 900 s for 24 h; production cadence is not published — design for at-least-once delivery either way). Respond `200` in well under a few seconds: do real work on a queue, not in the handler.

### Test locally

`ngrok http 3000`, set the ngrok HTTPS URL on the application's messages capability (or the sandbox webhook settings while using the sandbox). The sandbox is the easiest way to exercise inbound WhatsApp/Viber/Messenger flows.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| No webhooks at all | Number not linked to the application; or account-level URLs empty and no app config | Link the number; set `inbound_url`/`status_url` on the messages capability |
| Payloads look unexpectedly nested (`message.content.text`) | Endpoint receiving **v0.1** format | Set API version to v1 in dashboard settings / `webhook_version: "v1"` |
| 401s in your own validation | Comparing `payload_hash` against re-serialized JSON | Hash the **raw request body bytes** |
| Signature valid but wrong secret after rotation | Two signature secrets in play | Use the JWT's `api_key` claim to select the right secret |
| Duplicate statuses | Retries (at-least-once) | Idempotency key: `message_uuid` + `status` |

---

## CANNOT

- **Cannot receive webhooks when sending with Basic auth-only setups and no configured URLs** — Basic auth "does not support webhooks"; use an Application + JWT and configure the capability URLs.
- **Cannot get `read` statuses on SMS/MMS.**
- **Cannot rely on webhook ordering or exactly-once delivery.**
- **Cannot validate signatures with your API secret** — it's the **signature secret** (a different value, in dashboard settings).
- **Cannot leave inbound media on Vonage's media URLs indefinitely** — download what you need to keep.
- **Cannot point production webhooks at plain HTTP** — HTTPS only.

---

## Next Steps

- **Cross-product webhook security (signatures, ngrok, hardening):** `vonage-webhook-security`
- **Send-side options that shape webhooks (`client_ref`, `webhook_url`, failover):** `vonage-messages-send`
- **WhatsApp interactive replies:** `vonage-messages-whatsapp`
- **RCS suggestion postbacks:** `vonage-messages-rcs`
- **Application capability configuration:** `vonage-application-setup`

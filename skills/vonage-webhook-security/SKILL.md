---
name: vonage-webhook-security
description: >
  Secure and operate Vonage webhook endpoints across all products: JWT signature
  validation with the signature secret (payload_hash check), ngrok for local
  dev, replay defense. Use when building or debugging an endpoint that receives
  Vonage callbacks, or "how do I validate Vonage webhooks".
---

## Overview

Vonage delivers events by POSTing (voice answer webhooks: GET by default) to URLs you configure — mostly on a **Vonage Application's capabilities** (`vonage-application-setup`), sometimes at account level or per-request. Two security mechanisms exist, and they use **different secrets**:

1. **Signed webhooks (JWT)** — most products: the request carries `Authorization: Bearer <JWT>`, signed with your account's **signature secret** (dashboard settings — *not* your API secret, *not* an application private key) using SHA-256; validate it as HS256 (the algorithm Vonage documents explicitly for Video's signed callbacks, and what `verifySignature` implements). The JWT's `payload_hash` claim is the SHA-256 of the raw body.
2. **Legacy SMS `sig`** — the old SMS API signs inbound webhooks with hash/HMAC params instead (only relevant if you still run the legacy SMS API).

Signing is **enabled by default for Messages, Dispatch, Verify, and Voice** (older Voice apps may need `signed_callbacks: true` on the application's voice/rtc capability). Video uses the same JWT pattern with a per-application signature secret you set on the Video capability (traffic from `216.147.0.0/18`).

---

## Prerequisites

- Your **signature secret** from the dashboard settings — a dashboard-only lookup (the *Dashboard-only tasks* convention in `vonage-account-setup`: relay current steps, don't recite from memory).
- `npm install @vonage/jwt` / `pip install pyjwt`
- Public HTTPS endpoint (ngrok locally)

---

## Quickstart — validate any signed Vonage webhook

Three checks: (1) the JWT verifies against your signature secret; (2) the body hash matches `payload_hash`; (3) the token is fresh (`iat` within tolerance) and not a replay (`jti` unseen).

**Node.js (Express)**
```javascript
const crypto = require('crypto');
const express = require('express');
const { verifySignature } = require('@vonage/jwt');

const app = express();
app.use(express.json({
  verify: (req, res, buf) => { req.rawBody = buf; },   // keep raw bytes for hashing
}));

async function isValidVonageWebhook(req) {
  const token = (req.headers.authorization || '').split(' ')[1];
  if (!token) return false;
  if (!verifySignature(token, process.env.VONAGE_SIGNATURE_SECRET)) return false;

  const claims = JSON.parse(Buffer.from(token.split('.')[1], 'base64url').toString());
  const bodyHash = crypto.createHash('sha256').update(req.rawBody).digest('hex');
  if (claims.payload_hash !== bodyHash) return false;

  // Replay defense: reject stale tokens (iat) and duplicates (jti)
  if (Math.abs(Date.now() / 1000 - claims.iat) > 300) return false;   // token > 5 min old
  return await firstSeenJti(claims.jti);   // app-supplied helper — see note below
}

app.post('/webhooks/*', async (req, res) => {
  if (!await isValidVonageWebhook(req)) return res.status(401).end();
  // enqueue req.body for processing; respond immediately
  res.status(200).end();
});
```

**Python (Flask)**
```python
import os, time, hashlib, jwt
from flask import Flask, request

app = Flask(__name__)
SECRET = os.environ["VONAGE_SIGNATURE_SECRET"]

def is_valid_vonage_webhook(req) -> bool:
    auth = req.headers.get("Authorization", "")
    if not auth.startswith("Bearer "):
        return False
    try:
        claims = jwt.decode(auth[7:], SECRET, algorithms=["HS256"])
    except jwt.InvalidTokenError:
        return False
    if claims.get("payload_hash") != hashlib.sha256(req.get_data()).hexdigest():
        return False
    # Replay defense: reject stale tokens (iat) and duplicates (jti)
    if abs(time.time() - claims.get("iat", 0)) > 300:      # token > 5 min old
        return False
    return first_seen_jti(claims.get("jti"))               # app-supplied helper — see note below

@app.post("/webhooks/<path:_>")
def webhook(_):
    if not is_valid_vonage_webhook(request):
        return "", 401
    return "", 200
```

> `firstSeenJti` / `first_seen_jti` are **application-supplied** — implement an atomic check-and-record so a replayed `jti` is rejected exactly once (e.g. Redis `SET <jti> 1 NX EX 900`, which returns nil if the key already existed). It's async in Node (hence `await` and the `async` handler); a synchronous store is fine in Python.

The JWT also carries an `api_key` claim — if you rotate signature secrets, it identifies which secret signed this request.

---

## Key Patterns

### Where webhooks are configured

| Product | Where | Skill |
|---------|-------|-------|
| Messages (inbound + status) | Application `messages` capability; account-level fallback; per-message `webhook_url` | `vonage-messages-webhooks` |
| Voice (answer/event/fallback) | Application `voice` capability; per-call `event_url` | `vonage-voice-calls` |
| Verify (events/summary) | Application `verify` capability `status_url` | `vonage-verify-otp` |
| Video (6 callback types) | Application `video` capability (dashboard) | `vonage-video-sessions` |
| RTC / Client SDK | Application `rtc` capability | — |

### Timeouts and retries differ per product — design for the strictest

- **Voice:** TCP connect ≤ 3 s, response ≤ 5 s. NCCO-needing webhooks: 2 retries, then 2 attempts at `fallback_answer_url`, then the call may be terminated. This is the tightest budget on the platform — answer handlers must be fast.
- **Messages:** retries with increasing backoff (sandbox documents 5→900 s over 24 h; treat production as at-least-once over a long window).
- **General:** "If a webhook fails, Vonage will retry the request once" is the platform-level baseline; return 200/204 quickly and do real work on a queue.

### Idempotency

Retries mean duplicates. Key handlers on the natural ID + state: (`message_uuid`, `status`) for Messages, (`uuid`, `status`) for Voice events, `request_id` + event type for Verify. Never assume ordering.

### Local development

```bash
ngrok http 3000
# use the https://….ngrok URL in your application's webhook config
```

ngrok is what Vonage's own docs recommend (inspect/replay at `127.0.0.1:4040`; free-tier URLs change per restart — update the application config each time). Alternatives: deploy the webhook code to Vonage Cloud Runtime for a stable public HTTPS endpoint, or mock the API offline with Prism (see `vonage-sandbox-testing`).

### Hardening checklist

- HTTPS only; reject non-validated requests with 401 (do not process-then-reject).
- Validate the **raw body bytes** — re-serializing JSON changes the hash.
- **Reject replays:** check the JWT `iat` is within a tolerance window (e.g. 5 min) and dedupe on `jti` — a captured signed callback is otherwise replayable.
- Keep the signature secret out of code; rotate it in the dashboard periodically (the JWT `api_key` claim supports two-secret rotation windows).
- **Don't IP-allowlist general Vonage webhooks as your only control** — validate signatures. (Exception: Video secure callbacks document `216.147.0.0/18`; published Vonage IP ranges exist for *inbound* traffic allow-listing, but signatures are the durable control.)
- Rare edge: on internal errors Vonage may send an **unsigned** callback — decide policy (reject and rely on retry is the safe default).
- Log the `payload_hash` mismatches separately from JWT failures — the former suggests tampering/proxy rewriting (e.g. body-modifying middleware), the latter config errors.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Every request 401s in your validation | Using API secret or app private key instead of the **signature secret** | Get the signature secret from dashboard settings |
| `payload_hash` never matches | Hashing parsed/re-stringified JSON, or middleware rewrote the body | Hash raw bytes; disable body-transforming proxies |
| Voice calls die at answer | Handler exceeds 3 s/5 s budgets | Precompute NCCOs; move logic to event handlers |
| Webhooks stop after secret rotation | Old secret invalidated | Use the JWT `api_key` claim to select secrets during rollover |
| No signature on old Voice app | `signed_callbacks` off | Enable it on the voice capability |
| Duplicated processing | Retries without idempotency | Idempotency keys as above |

---

## CANNOT

- **Cannot validate signed webhooks with your API secret or an application private key** — only the signature secret works.
- **Cannot skip raw-body preservation** — frameworks that consume/re-encode the body break `payload_hash` checking.
- **Cannot expect exactly-once or ordered delivery.**
- **Cannot take >5 s on Voice webhooks** without losing calls.
- **Cannot use plain HTTP endpoints in production.**
- **Cannot assume every callback is signed** — rare internal-error callbacks may be unsigned; default-deny.

---

## Next Steps

- **Product payloads:** `vonage-messages-webhooks`, `vonage-voice-ncco` (webhook contract), `vonage-verify-otp`, `vonage-video-sessions`
- **Configure the URLs:** `vonage-application-setup`
- **Secrets model:** `vonage-auth`
- **Failure-handling strategy platform-wide:** `vonage-error-handling`

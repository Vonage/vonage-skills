---
name: vonage-verify-otp
description: >
  User verification with the Vonage Verify API v2 (not the legacy v1): OTP and
  passwordless checks over SMS, WhatsApp, Voice, Email, RCS, and Silent
  Authentication (SIM-based, no user input). Use for "OTP", "2FA", "verify a
  phone number", "passwordless login", "silent auth".
---

## Overview

Verify v2 (`https://api.nexmo.com/v2/verify`) runs the whole verification loop for you: it generates the code, delivers it over an ordered **workflow** of up to 3 channels with automatic fallback, enforces attempt limits and expiry, applies network-level fraud protection, and reports results via webhooks. You make two calls:

1. **Start:** `POST /v2/verify` with a `brand` and a `workflow` → `202` + `request_id`
2. **Check:** `POST /v2/verify/{request_id}` with the user's `code` → `status: "completed"`

**Channels:** `sms`, `voice`, `whatsapp` (requires your WABA `from`), `email`, `rcs` (requires your agent `from`), and `silent_auth` — a SIM-based check with **zero user input** (must be first in the workflow). `whatsapp_interactive` was **removed** from the API — don't emit it.

**Auth:** Basic works for synchronous start/check, but **JWT (Application) is recommended and required for silent auth and webhooks** (`vonage-auth`). **Billing:** the Verify Conversion model charges per *successful* verification (plus normal message/call carrier fees per attempt) — one reason not to hand-roll OTP. (A **Verify Success** pricing model is the other option.) Current rates: the [Verify pricing page](https://www.vonage.com/communications-apis/verify/pricing/).

---

## Prerequisites

- Application with Verify v2 enabled + `status_url` webhook configured (for events), and its private key (`vonage-application-setup`)
- SDK: `npm install @vonage/server-sdk @vonage/verify2` / `pip install vonage`
- Channel senders where required: WABA number for WhatsApp, RCS agent ID, support-enabled `from` for email

---

## Quickstart

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');
const { Channels } = require('@vonage/verify2');

const vonage = new Vonage({
  applicationId: process.env.VONAGE_APPLICATION_ID,
  privateKey: process.env.VONAGE_PRIVATE_KEY_PATH,
});

// Start
const { requestId } = await vonage.verify2.newRequest({
  brand: 'AcmeApp',
  workflow: [{ channel: Channels.SMS, to: '447700900001' }],
});

// Check (when the user submits the code)
const status = await vonage.verify2.checkCode(requestId, '1234');
```

**Python**
```python
import os
from vonage import Vonage, Auth
from vonage_verify import VerifyRequest, SmsChannel

client = Vonage(Auth(
    application_id=os.environ["VONAGE_APPLICATION_ID"],
    private_key=os.environ["VONAGE_PRIVATE_KEY_PATH"],
))

response = client.verify.start_verification(VerifyRequest(
    brand="AcmeApp",
    workflow=[SmsChannel(to="447700900001")],
))
# later:
check = client.verify.check_code(request_id=response.request_id, code="1234")
```

Note: in the Python v4 SDK, `client.verify` **is v2**; v1 is `client.verify_legacy`. In Node, v2 is `vonage.verify2` (`@vonage/verify2`); `@vonage/verify` is the legacy v1 client.

**curl**
```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)

curl -X POST https://api.nexmo.com/v2/verify \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"brand": "AcmeApp", "workflow": [{"channel": "sms", "to": "447700900001"}]}'
# → 202 {"request_id": "c11236f4-..."}

curl -X POST https://api.nexmo.com/v2/verify/c11236f4-... \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"code": "1234"}'
# → 200 {"request_id": "...", "status": "completed"}
```

---

## Key Patterns

### Fallback workflows (the headline feature)

```json
{
  "brand": "AcmeApp",
  "workflow": [
    { "channel": "silent_auth", "to": "447700900001", "redirect_url": "https://acme.com/sa" },
    { "channel": "whatsapp", "to": "447700900001", "from": "14155550100" },
    { "channel": "sms", "to": "447700900001" }
  ]
}
```

Up to 3 ordered steps; if a step fails or its `channel_timeout` (default 180 s, range 15–900; fixed 60 s for silent auth) expires, the next fires automatically. `POST /v2/verify/{request_id}/next_workflow` skips ahead manually (e.g. a "resend by voice instead" button) — note the spec uses the underscore form `next_workflow`, though the migration guide renders it hyphenated. Cancel with `DELETE /v2/verify/{request_id}` (allowed ≥30 s after start, before the second event).

### Request options

| Field | Default | Notes |
|-------|---------|-------|
| `brand` | required | ≤18 chars; appears in the message; rejects `/{}:$` characters |
| `code_length` | 4 | 4–10, applies to all channels |
| `locale` | `en-us` | Message language |
| `client_ref` | — | 1–40 alphanumeric, echoed in webhooks |
| `code` | — | Bring-your-own code (Conversion pricing model only) — then you *must* still call `/check` |
| `template_id` | — | Custom template (SMS/RCS) |
| SMS: `from`, `app_hash`, `entity_id`/`content_id` | — | Sender override; Android auto-read hash; India DLT |
| WhatsApp: `from` (required), `mode: zero_tap` | `otp_code` | Zero-tap = automatic Android verification (requires provisioning) |
| Per-step `reuse_code` | false | Same PIN across channels in one workflow |

### Silent Authentication (no user input)

SIM-based possession check via the carrier — the user never types anything:

1. Start with `silent_auth` **first** in the workflow (JWT auth mandatory) → response includes a `check_url`.
2. The **device** (your app) fetches `check_url` **over cellular data** (fails on Wi-Fi) → redirect chain through the carrier → terminal JSON with a one-shot `code` (or your `redirect_url` gets it as a fragment).
3. Your server checks that `code` (once only) against `POST /v2/verify/{request_id}`. Compare the returned `request_id` with the original to block MITM.

Coverage is per country/carrier; production requires **Network Registry** registration (the Playground / Virtual Operator for testing — `vonage-sandbox-testing`). Set `coverage_check: false` to always get a `check_url` and handle unsupported networks via webhooks + fallback channels; default `true` fails fast with 412. `mode: "advanced"` checks with a `token` instead of a `code`.

### Webhooks (JWT-signed, to the application's status URL)

- `type: "event"` — per-channel result: `completed`, `failed`, `expired`, `user_rejected` (3 wrong codes), `blocked` (fraud/velocity rules), `cancelled`, silent-auth `action_pending` (carries the `check_url`).
- `type: "summary"` — whole-request outcome with a per-step `workflow[]` status array (`unused`, `completed`, `failed`, `expired`, `user_rejected`).
Validate signatures per `vonage-webhook-security`.

### Custom templates (Beta, gated)

`GET/POST /v2/verify/templates` (+ per-locale/channel `template_fragments`) customize the message text with required `${code}` plus `${brand}`, `${time-limit}` variables. Reading is open; **writing requires support enablement**; max 10 templates. Sender identity is separate: SMS `from` defaults to `brand`.

### Fraud protection

Verify blocks traffic to networks with detected fraud (webhook `status: "blocked"`; WhatsApp/Email bypass network blocks — another reason for multi-channel workflows). The **Network Unblock API** lifts blocks you've confirmed legitimate; **Fraud Defender** adds account-level AIT/SMS-pumping rules (`vonage-fraud-defender`). Treat the `fraud_check` request flag's default and semantics as account-specific — confirm the behavior on your own account before relying on it.

---

## Common Errors

| HTTP / slug | Meaning | Fix |
|-------------|---------|-----|
| 409 `concurrent` | A verification for this number is already in flight | Wait for expiry/completion or cancel; don't fire duplicates on retry clicks |
| 400 `invalid-code` | Wrong code | Let the user retry (3 attempts max) |
| 410 `expired` | Too many wrong codes — workflow terminated | Start a new request |
| 404 `request-not-found` | Expired or wrong `request_id` | Start fresh |
| 422 `invalid-params` | e.g. missing `brand`, bad channel fields | Check `invalid_parameters` |
| 412 (silent auth) | Network unsupported / cannot initiate | Fallback channel; or `coverage_check: false` |
| 429 `throttled` | Account rate limit (~30 req/s default, per Vonage support) | Back off |
| 402 `low-balance` | Top up | |

All errors are RFC 7807 `application/problem+json`.

---

## CANNOT

- **Cannot check a code more than 3 times** (silent auth: exactly once) — then the request dies (`user_rejected`/`expired`).
- **Cannot run two concurrent verifications for one number** (409).
- **Cannot use `whatsapp_interactive`** — removed from the API.
- **Cannot use silent auth with Basic auth, over Wi-Fi, anywhere but workflow position 1, or in production without Network Registry approval.**
- **Cannot use v1 conventions**: form-encoded `POST /verify/json`, `workflow_id` 1–7, `pin_expiry`, status-`0`-in-a-200 error style, Verify Search — all legacy (`vonage-legacy-migration`).
- **Cannot cancel within the first 30 seconds** or after the second workflow event.
- **Cannot write custom templates without support enablement** (10 max).

---

## Next Steps

- **Should you even use Verify vs alternatives:** `vonage-verification-advisor`
- **Pre-validate numbers / SIM-swap-gate resets:** `vonage-identity-insights`
- **Application + webhook setup:** `vonage-application-setup`, `vonage-webhook-security`
- **WhatsApp/RCS sender onboarding:** `vonage-messages-whatsapp`, `vonage-messages-rcs`

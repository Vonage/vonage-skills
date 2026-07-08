---
name: vonage-numbers
description: >
  Manage virtual phone numbers with the Vonage Numbers API: search by
  country/type/features, buy/cancel, configure inbound webhooks, link to
  Applications, regulatory-restricted countries. Use for "buy a number",
  "virtual number", "LVN". An OLDER-style API — rest.nexmo.com, form-encoded,
  Basic auth.
---

## Overview

The Numbers API manages your virtual numbers (LVNs). It is one of Vonage's **legacy-style** APIs, and its conventions differ from the newer APIs — getting these wrong is the main failure mode:

- **Host: `https://rest.nexmo.com`** (not `api.nexmo.com`, not `api.vonage.com`)
- **Auth: Basic** (API key/secret) — no JWT (`vonage-auth`)
- **POST bodies are form-encoded** (`application/x-www-form-urlencoded`) — JSON bodies fail
- **Errors use hyphenated fields** — even success is `{"error-code": "200", "error-code-label": "success"}`; always check the body

| Operation | Endpoint |
|-----------|----------|
| Search inventory | `GET /number/search` |
| Buy | `POST /number/buy` |
| Cancel | `POST /number/cancel` |
| Configure / link | `POST /number/update` |
| List owned | `GET /account/numbers` |

---

## Prerequisites

- `VONAGE_API_KEY` / `VONAGE_API_SECRET` (`vonage-account-setup`) — with credit on the account for purchases
- The **CLI** (recommended for buying/linking — install if missing: `npm ls -g @vonage/cli >/dev/null 2>&1 || npm install -g @vonage/cli`), or an SDK (`npm install @vonage/server-sdk` / `pip install vonage`) — see `vonage-cli-reference`

---

## Quickstart — search, buy, link

**Three ways to provision — pick by context:** for one-off setup the **CLI is recommended** (`vonage numbers ...`, shown at the end of this section); if the Vonage **tooling MCP server** is connected, its `search-available-numbers` and `link-number-to-vonage-application` tools do this with no code; use the SDK/curl calls below when buying or linking numbers *from application code*.

**curl**
```bash
# Search: UK mobile numbers with SMS + voice
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://rest.nexmo.com/number/search?country=GB&type=mobile-lvn&features=SMS,VOICE&size=10"

# Buy one
curl -X POST -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://rest.nexmo.com/number/buy" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "country=GB&msisdn=447700900000"

# Route its inbound traffic to your Application
curl -X POST -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://rest.nexmo.com/number/update" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "country=GB&msisdn=447700900000&app_id=$VONAGE_APPLICATION_ID"
```

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');
const vonage = new Vonage({ apiKey: process.env.VONAGE_API_KEY, apiSecret: process.env.VONAGE_API_SECRET });

const available = await vonage.numbers.getAvailableNumbers({
  country: 'GB', type: 'mobile-lvn', features: 'SMS,VOICE',
});
await vonage.numbers.buyNumber({ country: 'GB', msisdn: available.numbers[0].msisdn });
// Link to your application via the curl/update call above, the Python example below,
// or the CLI: vonage apps numbers link <APP_ID> <MSISDN>
```

**Python**
```python
import os
from vonage import Vonage, Auth
from vonage_numbers import SearchAvailableNumbersFilter, NumberParams, UpdateNumberParams

client = Vonage(Auth(api_key=..., api_secret=...))

numbers, count, next_page = client.numbers.search_available_numbers(
    SearchAvailableNumbersFilter(country="GB", type="mobile-lvn", features="SMS,VOICE"))
client.numbers.buy_number(params=NumberParams(country="GB", msisdn=numbers[0].msisdn))
client.numbers.update_number(UpdateNumberParams(
    country="GB", msisdn=numbers[0].msisdn, app_id=os.environ["VONAGE_APPLICATION_ID"]))
```

CLI: `vonage numbers search GB --features=SMS,VOICE` → `vonage numbers buy GB <MSISDN>` → `vonage apps numbers link <APP_ID> <MSISDN>`.

---

## Key Patterns

### Picking a country for testing (the friction map)

Purchase friction and *send* friction are different gates — a number can buy instantly and still not deliver SMS:

- **Quick default: `GB` `mobile-lvn` with `features=SMS,VOICE`** (as in the Quickstart — it's also what Vonage's own docs examples use). Buys instantly via API/CLI with no documentation, current UK mobile ranges carry both SMS and voice, and no post-purchase registration is documented before outbound SMS works. Caveat: a GB number cannot A2P-message **US** handsets.
- **Testing against US phones:** a US number also buys instantly and is immediately usable for **voice and inbound SMS** (per Vonage's compliance guidance, inbound-only or voice-only use needs no registration) — but **outbound SMS to US handsets won't deliver until 10DLC brand + campaign registration completes** (human review; US/CA-based individuals can use the sole-proprietor low-volume path). US/CA toll-free numbers likewise need messaging verification before SMS.
- **Documentation-gated countries** (examples: Germany, Hong Kong, Singapore) require identity/address proof — API purchase returns HTTP 420 and directs you to the dashboard.
- The full per-country feature/requirement matrix lives in the [Vonage API Knowledge Base](https://api.support.vonage.com) and changes — check it before committing to a country for production.

### Search parameters

| Param | Values |
|-------|--------|
| `country` | **required**, ISO alpha-2 (`GB`, `US`, `DE`…) |
| `type` | `landline`, `mobile-lvn`, `landline-toll-free` |
| `features` | comma combos of `SMS`, `VOICE`, `MMS` (MMS is US-only) (e.g. `SMS,VOICE`) |
| `pattern` + `search_pattern` | `0` starts-with (E.164 — includes country code), `1` contains, `2` ends-with |
| `size` / `index` | Page size (default 10, **max 100**) / page number (from 1) |

Results include `msisdn`, `initialPrice` (one-off) and `cost` (monthly) — **both in EUR** — plus `features` and any `limitations`.

### Configure a number (`POST /number/update`)

| Field | Purpose |
|-------|---------|
| `app_id` | **The modern option:** route inbound calls/messages to a Vonage Application's webhooks (`vonage-application-setup`) |
| `moHttpUrl` | Account-level inbound-SMS webhook for setups without Applications. **Vonage GETs the URL and requires a 200 before accepting it**; empty string removes it |
| `voiceCallbackType` (`sip`/`tel`) + `voiceCallbackValue` | Forward voice directly to SIP/PSTN — overrides the Application's voice capability. (`app` value is deprecated) |
| `voiceStatusCallback` | URL Vonage calls when a call ends |
| `messagesCallbackType`/`Value` | **Deprecated** — use `app_id` |

### Subaccounts

`POST /number/buy` and `/number/cancel` accept `target_api_key` to act for a subaccount from the primary account. `GET /account/numbers` supports `application_id` and `has_application` filters to audit linking.

### Regulatory countries and number lifecycle

Some countries require a local address/documentation — the API returns **HTTP 420** with a message directing you to buy via the dashboard; walk the user through it with current steps (the *Dashboard-only tasks* convention in `vonage-account-setup`), not recited from memory. Keep credit on the account: **numbers are released for resale if your balance hits zero** (enable auto-reload).

### US compliance registration (separate APIs)

- **10DLC** (US long codes): register a Brand, then Campaign, then link numbers — dashboard or the 10DLC API at `https://api-eu.vonage.com/v1/10dlc/...` (brands, campaigns, number linking, vetting, throughputs).
- **Toll-free** (US/CA): TFN Registration API at `https://api.nexmo.com/tfn/v1/registrations`.
Unregistered US traffic gets filtered/limited — see the compliance paragraph in `vonage-messages-send`.

---

## Common Errors

| Signal | Meaning | Fix |
|--------|---------|-----|
| HTTP 401, `error-code: "401"` | Bad key/secret | Check credentials; this API takes Basic auth only |
| HTTP 420, `error-code: "420"` | "Method failed": regulatory country (buy via dashboard), number already owned, insufficient funds | Read `error-code-label` — it says which |
| HTTP 200 but `error-code` ≠ "200" | Old-style body error | Always check the body, not just the HTTP status |
| Update rejected on `moHttpUrl` | Webhook didn't answer the validation GET with 200 | Make the endpoint live first |
| JSON body ignored / 4xx | Sent JSON to a form-encoded endpoint | Use `application/x-www-form-urlencoded` |

Rate limits aren't published on the developer portal (support KB indicates roughly 3 req/s, 1 req/s for `/account/numbers`) — pace bulk operations gently.

---

## CANNOT

- **Cannot use JWT auth or JSON bodies** on this API.
- **Cannot buy regulatory-restricted countries via API** — HTTP 420, dashboard only.
- **Cannot keep numbers on a zero-balance account** — they're released for resale.
- **Cannot search more than 100 results per page.**
- **Cannot rely on HTTP 200 alone** — check `error-code` in the body.
- **Cannot use `voiceCallbackType=app` or `messagesCallbackType`** — deprecated; use `app_id`.
- **Cannot assume prices are in your account currency** — search prices are EUR.

---

## Next Steps

- **What linking to an Application does:** `vonage-application-setup`
- **Use the number:** `vonage-messages-send`, `vonage-voice-calls`
- **Buy/manage from the terminal:** `vonage-cli-reference`
- **First-time account setup:** `vonage-account-setup`

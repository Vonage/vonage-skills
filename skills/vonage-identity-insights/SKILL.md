---
name: vonage-identity-insights
description: >
  Phone-number and subscriber intelligence with the Vonage Identity Insights API
  (not the legacy Number Insight API, sunset 2027-02-04): number validation,
  carrier lookup, SIM swap detection, subscriber match (KYC). Use for "validate
  a phone number", "SIM swap check", "line type", "HLR lookup".
---

## Overview

Identity Insights is **one endpoint** returning any combination of nine insights about a phone number in a single **synchronous** call:

```
POST https://api-eu.vonage.com/identity-insights/v1/requests    (or api-us)
```

| Insight | Needs Network Registry approval | Maturity |
|---------|--------------------------------|----------|
| `format` (validity, country, national/international form) | No | Not flagged |
| `original_carrier` / `current_carrier` (name, type, network code) | No | Not flagged |
| `sim_swap` (swapped within N hours?) | **Yes** | Not flagged |
| `subscriber_match` (match user-supplied identity vs operator KYC data) | **Yes** | Beta |
| `location_verification`, `roaming`, `reachability` | **Yes** | Developer Preview |
| `device_swap` (SIM/device-change signal) | **Yes** | Unlabeled in the reference — treat as unconfirmed |

*Maturity per the API reference's per-insight flags: it marks only `subscriber_match` (Beta) and `location_verification`/`roaming`/`reachability` (Developer Preview). "Not flagged" = the reference assigns no maturity label to that insight — don't assume a confirmed GA badge.*

It **replaces the legacy Number Insight API** (Basic/Standard/Advanced at `api.nexmo.com/ni/...`), which is **sunset effective 2027-02-04**, and supersedes Number Insight v2 and the standalone SIM Swap API. Two things old NI code expects that do **not** exist here: a `fraud_score` and CNAM/caller-name.

**Auth: JWT only** (Application + private key — `vonage-auth`). No key/secret mode.

---

## Prerequisites

- Application + private key (`vonage-application-setup`)
- For network-backed insights (SIM swap, subscriber match, …): **Network Registry** registration — approval is per-country, per-operator (Business Profile → Network Application Profile with your use-case purpose → connect to your Vonage Application). Test without approval via the Network Registry Playground / Virtual Operator — see `vonage-sandbox-testing`.
- SDK: `npm install @vonage/identity-insights` / `pip install vonage`

---

## Quickstart

**curl**
```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)

curl -X POST https://api-eu.vonage.com/identity-insights/v1/requests \
  -H "Authorization: Bearer $JWT" \
  -H 'Content-Type: application/json' \
  -d '{
    "phone_number": "14040000000",
    "purpose": "FraudPreventionAndDetection",
    "insights": {
      "format": {},
      "current_carrier": {},
      "sim_swap": { "period": 240 }
    }
  }'
```

Note: `insights` is an **object keyed by insight name** (not an array), each value holding that insight's options (`{}` when none). `purpose` must match your Network Registry registration for gated insights.

**Response** — each insight carries its **own status**; HTTP 200 does not mean every insight succeeded:
```json
{
  "request_id": "c2cc7a65-9b10-493f-9c0a-1c86751a91c4",
  "insights": {
    "format": {
      "country_code": "US", "number_international": "+14040000000",
      "is_format_valid": true, "status": { "code": "OK", "message": "Success" }
    },
    "current_carrier": {
      "name": "Verizon", "network_type": "MOBILE", "country_code": "US",
      "network_code": "310004", "status": { "code": "OK", "message": "Success" }
    },
    "sim_swap": {
      "latest_sim_swap_at": "2024-07-08T09:30:27.504Z", "is_swapped": true,
      "status": { "code": "OK", "message": "Success" }
    }
  }
}
```

**Node.js** (SDK uses camelCase; wire format is snake_case)
```javascript
const { Auth } = require('@vonage/auth');
const { IdentityInsights } = require('@vonage/identity-insights');

const client = new IdentityInsights(new Auth({
  applicationId: process.env.VONAGE_APPLICATION_ID,
  privateKey: process.env.VONAGE_PRIVATE_KEY_PATH,
}), {});

const resp = await client.getIdentityInsights({
  phoneNumber: '14040000000',
  purpose: 'FraudPreventionAndDetection',
  insights: { format: {}, currentCarrier: {}, simSwap: { period: 240 } },
});
```

**Python**
```python
import os
from vonage import Vonage, Auth
from vonage_http_client import HttpClientOptions
from vonage_identity_insights import (
    IdentityInsightsRequest, InsightsRequest, EmptyInsight, SimSwapInsight,
)

client = Vonage(
    auth=Auth(
        application_id=os.environ["VONAGE_APPLICATION_ID"],
        private_key=os.environ["VONAGE_PRIVATE_KEY_PATH"],
    ),
    http_client_options=HttpClientOptions(api_host="api-eu.vonage.com"),  # or api-us
)

response = client.identity_insights.get_insights(IdentityInsightsRequest(
    phone_number="14040000000",
    purpose="FraudPreventionAndDetection",
    insights=InsightsRequest(format=EmptyInsight(), sim_swap=SimSwapInsight(period=240)),
))
```

---

## Key Patterns

### Check per-insight status — always

Status codes per insight: `OK`, `INVALID_NUMBER_FORMAT`, `UNSUPPORTED_NETWORK_TYPE`, `NO_COVERAGE` (country/network not supported), `NOT_FOUND`, `UNAUTHORIZED` (Network Registry missing/pending for that country), `INVALID_PURPOSE`, `SUPPLIER_ERROR`, `INTERNAL_ERROR` (+ `SUBSCRIBER_MATCH.*` variants). Code that only checks the HTTP status silently misses failed insights.

### SIM-swap-gate sensitive actions

Before password resets, payout changes, or OTP to a "trusted" number: request `sim_swap` with a `period` (hours, 1–2400, default 240) and treat `is_swapped: true` as a step-up-auth trigger. (Coverage is per country/operator — check `status`/`NO_COVERAGE` per response rather than assuming a fixed carrier list.)

### Pre-validate before sending OTP/SMS

`format` + `current_carrier` are approval-free and answer: is the number valid, is it mobile (`network_type`), which country/network — cheap gating before `vonage-verify-otp` or bulk messaging spend.

### Subscriber Match for KYC

Send the user-claimed identity attributes (`given_name`, `family_name`, address fields, `birthdate`, `id_document`) and get per-attribute match levels (e.g. `EXACT | HIGH | PARTIAL | LOW | NONE | DATA_UNAVAILABLE` — confirm the exact enum against the current reference) — verified against mobile-operator KYC data. Beta; Network Registry required.

### Cost awareness

Billing is usage-based **per insight parameter** — each insight you request is a billable unit, so request only what the decision needs. Rates vary by country and usage: see the [Identity Insights pricing page](https://www.vonage.com/communications-apis/identity-insights/pricing/) for current pricing.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 (whole request) | Basic auth attempted, or bad JWT | JWT from the right application (`vonage-auth`) |
| Insight `UNAUTHORIZED` | Network Registry not approved for that insight/country | Register / wait for `ACCEPTED`; test in Playground meanwhile |
| Insight `NO_COVERAGE` | Operator/country not supported | Handle gracefully; don't retry blindly |
| Insight `INVALID_PURPOSE` | `purpose` doesn't match your registration | Use the registered purpose string (e.g. `FraudPreventionAndDetection`) |
| 404 on the path | Old beta path `/v0.1/identity-insights` | Use `/identity-insights/v1/requests` |

---

## CANNOT

- **Cannot use API key + secret** — JWT only.
- **Cannot use the legacy Number Insight API for new builds** — `api.nexmo.com/ni/{basic,standard,advanced}/json` is sunset effective 2027-02-04; old SDK calls (`numberInsights.basicLookup`, `client.number_insight.*`, `@vonage/number-insight-v2`) target it. See `vonage-legacy-migration`.
- **Cannot get a `fraud_score` or CNAM/caller-name** — no such insights exist here (NI v2's fraud score has no direct replacement).
- **Cannot receive results by webhook** — no async/callback mode is documented; all documented usage is a single synchronous call (unlike legacy NI Advanced Async).
- **Cannot use network-backed insights in production without per-country operator approval** via the Network Registry.
- **Cannot treat HTTP 200 as success** — check each insight's `status.code`.

---

## Next Steps

- **Use these signals in a verification flow:** `vonage-verify-otp`, `vonage-verification-advisor`
- **JWT setup:** `vonage-auth`, `vonage-application-setup`
- **Migrating Number Insight code:** `vonage-legacy-migration`

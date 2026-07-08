---
name: vonage-sandbox-testing
description: >
  Test Vonage APIs before onboarding completes, with the right sandbox: Prism
  (offline OpenAPI mock), the Messages API Sandbox (WhatsApp/Viber/Messenger
  without WABA), and the Network Registry Playground (SIM Swap/Silent Auth
  without carrier approval). Use for "mock the Vonage API", "sandbox".
---

## Overview

Many Vonage capabilities can't be exercised live until a regulatory or onboarding gate is cleared (WhatsApp WABA/Meta review, US 10DLC registration, Network Registry approval for SIM Swap / Silent Authentication, number verification). **Sandboxes let you build and test around those gates.** Before you tell a user "you can't test this until X is approved," check whether a sandbox covers it.

**Don't down tools while the gate clears.** These approvals are on the user's side and can take days. The build is not blocked in the meantime: the user starts the paperwork (WABA, 10DLC, Network Registry), and you build the full integration now against a sandbox — Prism for the request/response shape of any API, or, for the products that have one, a hosted sandbox (the Messages API Sandbox or the Network Registry Playground) that gives real allowlisted delivery. When the gate clears, point the base URL back at the live host and verify. Only the final "it really delivers" check waits on the approval; the code doesn't.

There are **two families**:

- **Prism (local mock).** A Stoplight mock server that returns example responses from a Vonage **OpenAPI spec** — fully offline, no account, no cost, any API. Great for wiring up and shaping code; it returns fake data and has no real behavior.
- **Hosted dashboard sandboxes.** Real Vonage-hosted test environments you enable in the dashboard: the **Messages API Sandbox** and the **Network Registry Playground**. These run against Vonage infrastructure with real (allowlisted) delivery, minus the onboarding.

---

## Prerequisites

- Prism: Node.js and `npm` — nothing else (no Vonage account needed).
- Dashboard sandboxes: a Vonage account (`vonage-account-setup`) and, for most, an **Application** (JWT auth — `vonage-application-setup`).

---

## Which sandbox for which goal

| You want to… | Use |
|--------------|-----|
| Wire up code / test request+response shape offline, any API, no account or cost | **Prism** |
| Test WhatsApp / Viber / Messenger flows without WABA / Meta onboarding | **Messages API Sandbox** |
| Test SIM Swap or Silent Authentication without carrier/CSP approval | **Network Registry Playground** |
| Test the SMS sending path | **No sandbox exists** — use a trial account (send to up to ~5 self-verified numbers); 10DLC is still required for production. Prism can mock the API shape only |
| Test the Verify OTP flow | **No sandbox** — it sends a real PIN and consumes credit. Test the *Silent Authentication* path via the Network Registry Playground |
| Test Voice / Video | **No hosted sandbox** — use trial-account numbers; Prism for API shape |
| Test RCS | **Developer Mode** — activated by your account manager, with allowlisted recipients (gated; see `vonage-account-setup` → *Premium / account-manager-gated features*) |

---

## Prism — local mock (offline, any API)

```bash
npm install -g @stoplight/prism-cli
prism --version

# Download the OpenAPI spec from the API's doc page ("Download OpenAPI Specification")
# or fetch it via the Documentation MCP, then mock it:
prism mock number-insight.yml
# → Prism is listening on http://127.0.0.1:4010
```

Point your SDK's **base URL** (every official SDK supports overriding it — see its README) or your curl host at `http://127.0.0.1:4010`. To force a **specific example or error response**, add the `__example` query parameter (Prism returns the named example from the spec) — the way to exercise edge cases and error handling.

**Limits:** Prism returns only the **example data in the spec** — no real message delivery, no stateful behavior, and it does **not** validate your credentials or account. It proves your code's request/response handling, not that the live call will succeed.

Where the specs live: each API reference page at `developer.vonage.com/en/api/<product>` has a **Download OpenAPI Specification** button — see `vonage-sdks-and-tools`.

---

## Messages API Sandbox (dashboard-enabled)

A hosted sandbox for **WhatsApp, Viber, Facebook Messenger, and Instagram** (Instagram Early Access) — **not** SMS, MMS, or RCS, and **templates are disabled**. It skips WhatsApp WABA / Meta Business verification and the other providers' business onboarding.

- **Enable + allowlist** on the dashboard's **Messages API Sandbox** page: allowlist your test device by scanning the **QR code**, via **email**, or by **sending the shown phrase** from the channel to the sandbox number.
- **Host:** `https://messages-sandbox.nexmo.com/v1/messages` · **Auth:** JWT (Application) or Basic (API key/secret) — both work; JWT is the production-aligned choice.
- **Limits:** **1 message/second**, **100 messages/month** (HTTP 429 beyond).

Full walkthrough and payloads: `vonage-messages-whatsapp`. Inbound flows over the sandbox: `vonage-messages-webhooks`.

---

## Network Registry Playground (dashboard-enabled)

A safe environment to test network-backed checks — **SIM Swap** (`vonage-identity-insights`) and **Silent Authentication** (`vonage-verify-otp`) — **without CSP/operator approval** while production access is pending.

- **Enable:** dashboard → **Applications** → new application → enable the **Network Registry / Network features** capability → choose **Playground** access. Managed under the *Network Registry Playground* tab. Auth is JWT.
- **Two modes:**
  - **Live data (allowlist):** add up to **5 phone numbers** per application, each SMS-verified; numbers **expire after 30 days or 200 requests** (re-validate to renew).
  - **Virtual CSP (fake, deterministic data):** no country/CSP restriction; test numbers use the **`+990`** prefix. For **SIM Swap**, `/check` returns `true` when `maxAge` is **> 500**; trigger error scenarios with a number **ending in `99`**.

This is the sandbox behind the Silent Authentication testing path referenced from `vonage-verify-otp` and the number-intelligence checks in `vonage-identity-insights`.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Sandbox send rejected — recipient not allowed | Number not allowlisted | Allowlist it (QR/email/direct for Messages; 5-number allowlist for the Playground) |
| HTTP 429 on Messages Sandbox | Over 1 msg/s or 100/month | Pace sends; move to production for volume |
| Playground number stops working | Expired (30 days / 200 requests) | Re-validate the number |
| Prism call "succeeds" but real call fails | Prism returns spec examples, not live behavior | Use Prism for shape only; verify against a trial/sandbox before shipping |
| SMS still blocked despite "using a sandbox" | There is **no SMS sandbox** | Trial account (≤5 verified numbers); complete 10DLC for production |

---

## CANNOT

- **Cannot test SMS/MMS/RCS through the Messages API Sandbox** — WhatsApp/Viber/Messenger/Instagram only.
- **Cannot use WhatsApp templates in the sandbox** — disabled there.
- **Cannot bypass US 10DLC registration with any sandbox** — no SMS sandbox exists; 10DLC remains a production requirement (`vonage-numbers`).
- **Cannot get real delivery or stateful behavior from Prism** — it serves OpenAPI example data only and doesn't validate credentials.
- **Cannot exceed sandbox caps** — Messages: 100/month, 1 msg/s; the Playground: 5 numbers, 30 days / 200 requests.
- **Cannot self-serve an RCS sandbox** — RCS testing needs Developer Mode enabled by an account manager.

---

## Next Steps

- **WhatsApp sandbox in depth:** `vonage-messages-whatsapp`
- **Network Registry checks the Playground covers:** `vonage-identity-insights`, `vonage-verify-otp` (Silent Authentication)
- **Where the OpenAPI specs Prism needs come from:** `vonage-sdks-and-tools`
- **Why SMS can't be sandboxed (10DLC):** `vonage-numbers`, `vonage-messages-send`
- **Gated test modes (RCS Developer Mode):** `vonage-account-setup` → *Premium / account-manager-gated features*

---
name: vonage-account-setup
description: >
  Set up a Vonage API account from scratch: signup, API Dashboard, API key +
  secret, free trial credit, demo-mode limits, allowlisting test numbers,
  subaccounts. Use before any other Vonage skill with no credentials yet, or for
  "getting started with Vonage", "trial account", "demo mode".
---

## Overview

Two facts orient all Vonage setup work:

1. **The web console is the Vonage API Dashboard** at [dashboard.vonage.com](https://dashboard.vonage.com) (older accounts may still see `dashboard.nexmo.com` — same dashboard; Vonage was formerly Nexmo, see `vonage-legacy-migration`).
2. **Vonage has two credential systems.** Your account-level **API key + secret** (from the dashboard) authenticates account/management APIs, and **Applications** (an ID + RSA private key) authenticate JWT-based APIs such as Voice, Video, and Messages. This skill gets you the API key + secret; see `vonage-auth` for the full picture and `vonage-application-setup` to create an Application.

---

## Prerequisites

None — this is the starting point for every other Vonage skill.

---

## Quickstart

1. Sign up for a free account at [dashboard.vonage.com](https://dashboard.vonage.com) — new accounts receive a small amount of free test credit and start in **demo mode**.
2. Verify your email and your personal phone number. Your own number is automatically added as a verified **test number** — in demo mode you can only message/call test numbers.
3. Get your **API key** and **API secret** from the dashboard (API Settings, shown at the top of the dashboard home page).

```bash
export VONAGE_API_KEY=abcd1234
export VONAGE_API_SECRET=your_api_secret
```

4. Install a server SDK:

```bash
npm install @vonage/server-sdk     # Node.js
pip install vonage                 # Python
```

5. Send your first SMS via the **Messages API** (Basic auth works to get started; production should use an Application + JWT — see `vonage-auth`):

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');
const { Auth } = require('@vonage/auth');
const { SMS } = require('@vonage/messages');

const vonage = new Vonage(new Auth({
  apiKey: process.env.VONAGE_API_KEY,
  apiSecret: process.env.VONAGE_API_SECRET,
}));

const { messageUUID } = await vonage.messages.send(new SMS({
  to: '447700900001',      // must be a verified test number while in demo mode
  from: 'Vonage',          // alphanumeric senders work only in certain localities — a purchased number is safer
  text: 'Hello from Vonage!',
}));
console.log(`Message UUID: ${messageUUID}`);
```

**Python**
```python
import os
from vonage import Vonage, Auth
from vonage_messages import Sms

client = Vonage(auth=Auth(
    api_key=os.environ["VONAGE_API_KEY"],
    api_secret=os.environ["VONAGE_API_SECRET"],
))

response = client.messages.send(Sms(
    to="447700900001",   # must be a verified test number while in demo mode
    from_="Vonage",      # note the trailing underscore in Python
    text="Hello from Vonage!",
))
print(response)
```

**curl**
```bash
curl -X POST https://api.nexmo.com/v1/messages \
  -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  -H 'Content-Type: application/json' \
  -d '{
    "channel": "sms",
    "message_type": "text",
    "to": "447700900001",
    "from": "Vonage",
    "text": "Hello from Vonage!"
  }'
```

In demo mode the SMS arrives with **"[FREE SMS DEMO, TEST MESSAGE]"** prepended. That prefix and the recipient restriction disappear when you add a payment method / top up.

---

## Key Patterns

### Add verified test numbers (demo mode)

While in demo mode you can only send to allowlisted numbers. Add up to a handful of extra numbers (roughly 4 beyond your signup number) in the dashboard — each is verified with an SMS or voice PIN. If a send fails with a "non-whitelisted destination" style rejection, this is why.

### Exit demo mode

Top up / add payment details in the dashboard (Billing). Your remaining trial credit stays usable; the SMS demo prefix and test-number restriction are removed.

### Dashboard-only tasks — give the user precise, current steps

Some tasks can't be done from the CLI, the Numbers/Application API, or the tooling MCP — the user must act in the **dashboard**. Examples: topping up / billing (above), regulatory number purchases (HTTP 420 — `vonage-numbers`), the webhook **signature secret** (`vonage-webhook-security`), and WhatsApp sender onboarding (`vonage-messages-whatsapp`). When you reach one:

1. **Don't recite menu paths from memory** — the dashboard UI changes and stale click-paths waste the user's time.
2. **Pull the current steps.** Prefer the Vonage **Documentation MCP server** (`vonage_docs_search` / `vonage_api_reference`) — it indexes the maintained dashboard guides. If the MCP isn't connected, use the dashboard documentation hub at **https://developer.vonage.com/en/dashboard/overview** (getting started, API settings, applications, phone numbers, billing, logs, subaccounts).
3. **Relay explicit, numbered steps** for the user's specific task — don't just hand over the link.

(Reference the stable hub URL only — don't hardcode deeper sub-page paths, which move.)

### Premium / account-manager-gated features — check before you build

Not every Vonage feature is available on a **self-service** account (signed up at the dashboard with a card, no sales contact). Some need an **account manager**, a support request, a paid tier, or committed use. An agent that builds against a gated feature without warning wastes the user's time — so **before committing to one, tell the user it must be enabled and how to request it.**

**Known gating (verify against current docs — this list moves):**

| Feature | Availability |
|---------|--------------|
| Programmable SIP / SIP Dashboard (`vonage-sip`) | **Self-service** |
| Fraud Defender — Standard: traffic rules, volumetric alerts (`vonage-fraud-defender`) | **Self-service** |
| Fraud Defender — Advanced (AIT / SMS-burst) & Premium (custom alerts, trusted numbers) | **Account-manager / opt-in form** |
| Opt-Out Assist (`vonage-opt-out-assist`) | **Account manager (managed) or support (non-managed) to enable** |
| Email sending channel — Beta (`vonage-messages-email`) | **Account manager to verify a sending domain** |
| Subaccounts API (below) | **Restricted availability — account manager** (Vonage Partners get it automatically) |
| Verify anti-fraud / Network Unblock (`vonage-verify-otp`) | **Contact support to enable** |
| Throughput / rate-limit increases (SMS/Voice/Verify — default ~30 req/s) | **Account manager, case-by-case** |
| US dedicated short codes | **Account manager** (managed application process) |

**Recognizing gating in the docs** — these phrases mean *not plain self-service*; treat each as a signal to warn the user rather than assume access:
- "contact your account manager" / "contact sales"
- "restricted availability" · "needs to be manually enabled" · "request that [feature] be enabled"
- "we will review on a case-by-case basis" (throughput)
- "only available in certain markets" (geo/data gating)

When unsure, check the Documentation MCP or the feature's docs page rather than assuming availability — and never quote prices. Skills for gated features flag their gating up front and link back here.

### Install the SDK for your language

| Language | Install | Package / artifact | Legacy name (do NOT use) |
|----------|---------|--------------------|--------------------------|
| Node.js | `npm install @vonage/server-sdk` | `@vonage/server-sdk` v3 | `nexmo` |
| Python | `pip install vonage` | `vonage` v4 | `nexmo` |
| Java | Maven/Gradle | `com.vonage:server-sdk` | `com.nexmo:client`, `com.vonage:client` |
| .NET | `dotnet add package Vonage` | `Vonage` | `Nexmo.Csharp.Client` |
| PHP | `composer require vonage/client` | `vonage/client` | `nexmo/client` |
| Ruby | `gem install vonage` | `vonage` | `nexmo` |
| Kotlin | Maven/Gradle | `com.vonage:server-sdk-kotlin` | — |

There is **no official Go SDK** (the community `vonage-go-sdk` is archived). For unsupported languages, call the REST APIs directly — see `vonage-sdks-and-tools` for the full ecosystem.

### Initialize the client with both credential types

Most real projects need the API key/secret **and** an Application (for Voice/Video/Messages JWT auth). The SDKs accept both at once:

**Node.js**
```javascript
const vonage = new Vonage(new Auth({
  apiKey: process.env.VONAGE_API_KEY,
  apiSecret: process.env.VONAGE_API_SECRET,
  applicationId: process.env.VONAGE_APPLICATION_ID,
  privateKey: process.env.VONAGE_PRIVATE_KEY_PATH, // path, key contents, or Buffer
}));
```

**Python**
```python
import os
from vonage import Vonage, Auth

client = Vonage(auth=Auth(
    api_key=os.environ["VONAGE_API_KEY"],
    api_secret=os.environ["VONAGE_API_SECRET"],
    application_id=os.environ["VONAGE_APPLICATION_ID"],
    private_key=os.environ["VONAGE_PRIVATE_KEY_PATH"],
))
```

See `vonage-application-setup` to create the Application and get the private key.

### Buy a phone number

Search and buy three ways — **the CLI is the recommended path** (`vonage numbers search`, `vonage numbers buy`), the dashboard (Numbers > Buy numbers), or the Numbers API. If the Vonage tooling MCP server is connected, its `search-available-numbers` tool works too. Some countries require a local address or documentation and force the purchase through the dashboard; for a friction-free testing default (GB mobile with SMS+voice, no paperwork — vs. US numbers whose *outbound* SMS needs 10DLC registration first) see the country-picking guidance in `vonage-numbers`.

### Set up the CLI

The CLI is the recommended way for an agent to provision resources (create applications, buy/link numbers, mint JWTs) — prefer it over dashboard click-throughs. Install once, then reuse:

```bash
npm ls -g @vonage/cli >/dev/null 2>&1 || npm install -g @vonage/cli   # install only if missing
vonage auth set --api-key="$VONAGE_API_KEY" --api-secret="$VONAGE_API_SECRET"
vonage balance
```

See `vonage-cli-reference` for the full command set.

### Subaccounts (multi-tenant / per-customer isolation)

**Gated:** the Subaccounts API is *restricted availability* — the docs say "contact your account manager" to get access (Vonage Partners get it automatically). Flag this to the user before building on it (see *Premium / account-manager-gated features* above). Once enabled, the Subaccounts API (`POST https://api.nexmo.com/accounts/:api_key/subaccounts`, Basic auth with the **primary** account's credentials) creates child accounts, each with its **own API key and secret** (secret returned only at creation). Subaccounts share the primary balance by default; creating one with `use_primary_account_balance: false` gives it a separate balance — **that choice is irreversible**. Numbers move between accounts via `target_api_key` on the Numbers API. Balance transfers only flow primary ↔ subaccount, never subaccount ↔ subaccount.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 Unauthorized | Wrong/missing key or secret; or the API needs JWT auth instead | Check dashboard API settings; see the auth matrix in `vonage-auth` |
| Send rejected in trial | Recipient not an allowlisted test number | Add the number as a verified test number, or top up to exit demo mode |
| "[FREE SMS DEMO...]" prefix on SMS | Account still in demo mode | Top up / add payment method |
| 402 Payment Required / low balance | Trial credit exhausted | Top up in the dashboard |
| Alphanumeric sender fails | Alphanumeric senders are only allowed in certain localities | Use a purchased number as `from` — see `vonage-numbers` |

---

## CANNOT

- **Cannot send to arbitrary numbers in demo mode** — only verified test numbers until you top up.
- **Cannot remove the "[FREE SMS DEMO, TEST MESSAGE]" prefix in demo mode** — upgrading is the only way.
- **Cannot retrieve a subaccount's API secret after creation** — it is returned once; store it securely.
- **Cannot reverse `use_primary_account_balance: false`** on a subaccount.
- **Cannot use the `nexmo` packages** (`npm nexmo`, PyPI `nexmo`, gem `nexmo`, `nexmo/client`, `Nexmo.Csharp.Client`, `com.nexmo:client`) — all deprecated years ago. Use the `vonage`/`@vonage/*` packages above. See `vonage-legacy-migration`.
- **Cannot call Voice, Video, or Identity Insights with API key + secret** — those APIs are JWT-only. Create an Application first: `vonage-application-setup`.

---

## Next Steps

- **Understand the two credential systems (key/secret vs Application JWT):** `vonage-auth`
- **Create an Application (required for Voice, Video, Messages webhooks):** `vonage-application-setup`
- **Buy and configure numbers:** `vonage-numbers`
- **Send messages properly (channels, production auth):** `vonage-messages-send`
- **Do it all from the terminal:** `vonage-cli-reference`
- **Full SDK / tooling ecosystem (MCP server, OpenAPI specs):** `vonage-sdks-and-tools`
- **Coming from Nexmo-era code or docs:** `vonage-legacy-migration`

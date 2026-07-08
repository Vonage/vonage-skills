---
name: vonage-messages-email
description: >
  Send transactional email via the Vonage Messages API `email` channel (Open
  Beta): verify a sending domain (DKIM/SPF/DMARC), send text/HTML/multipart,
  handle delivery and open (`read`) webhooks. Use for "send email", "Vonage
  Email API", "sending domain". Beta; account-manager onboarding.
---

## Overview

The Vonage **Messages API `email` channel** sends transactional email through the same Application, auth, and webhooks as every other Messages channel — "Vonage Email API" is just the product name for this channel. It's in **Open Beta**: sending-domain verification (onboarding) is handled by your **account manager**, and several capabilities (attachments, inbound, templates, self-serve onboarding) are not available in Beta.

> Verify v2 also has an `email` OTP channel (`vonage-verify-otp`) — that's a *separate* feature for one-time codes, not this sending channel.

---

## Prerequisites

- A **Vonage Application** with the **Messages** capability + private key → JWT (`vonage-application-setup`, `vonage-auth`).
- A **verified sending domain** (account-manager-driven — see below).
- A verification **region** — US, EU, or APAC; **one only during Beta**. Send to the matching regional host.
- Beta access enabled by your account manager (`vonage-account-setup` → *Premium / account-manager-gated features*).

---

## Quickstart

Host: region-matching `api-{eu|us|ap}.nexmo.com/v1/messages`; **JWT** auth; success is `202 Accepted` + `{ "message_uuid": "…" }`.

**curl — plain text**
```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)
curl -X POST https://api-eu.nexmo.com/v1/messages \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{
    "channel": "email",
    "from": "sender@yourdomain.com",
    "to": "recipient@example.com",
    "message_type": "text",
    "text": "Your order has been confirmed.",
    "email": { "subject": "Order Confirmation" }
  }'
```

**curl — HTML** (`message_type: "html"`, body under `html.body`):
```bash
  -d '{ "channel": "email", "from": "sender@yourdomain.com", "to": "recipient@example.com",
        "message_type": "html", "html": { "body": "<h1>Order Confirmed</h1><p>Thank you.</p>" },
        "email": { "subject": "Order Confirmation" } }'
```

**curl — content** (multipart text + HTML in one message):
```bash
  -d '{ "channel": "email", "from": "sender@yourdomain.com", "to": "recipient@example.com",
        "message_type": "content",
        "content": [ { "type": "text", "text": "Plain-text body." },
                     { "type": "html", "body": "<p>The <strong>HTML</strong> body.</p>" } ],
        "email": { "subject": "Order Confirmation" } }'
```

> **SDK support — use REST for now.** The **published** SDKs have **no typed Email model yet**: `@vonage/messages` (Node) exports no Email class or `email` channel type, and `vonage_messages` (Python) has no Email model — and its `messages.send()` requires a typed model, not a raw dict. So the **REST calls above are the supported anchor.** (Node's generic `messages.send({ channel: 'email', … })` may work as an *untyped, undocumented* runtime path — Vonage's own Email guide demonstrates REST, not SDK models.)

---

## Key Patterns

### Verify your sending domain (required first)

During Beta the flow is account-manager-driven:

1. Give your AM: your Vonage API key, the sending domain(s), and your region (US / EU / APAC — one only).
2. Vonage returns a set of DNS records — add them to your domain's DNS:

| Purpose | Type | Host | Value (pattern) |
|---------|------|------|-----------------|
| DKIM ×3 | CNAME | `<key>._domainkey.<your_domain>` | `<value>.dkim.…` |
| SPF | TXT | `<your_domain>` | `v=spf1 include:… ~all` |
| DMARC | TXT | `_dmarc.<your_domain>` | `v=DMARC1; p=none;` |

3. Confirm with your AM; propagation can take **up to 72 h**. This SPF/DKIM/DMARC set **is** your deliverability — Gmail/Microsoft/Yahoo rely on it to accept vs. spam-filter your mail.

### Message types & fields

- `text` → `text`; `html` → `html.body`; `content` → a `content[]` array of `{ "type": "text", "text": … }` and/or `{ "type": "html", "body": … }` (multipart in one send).
- **`email.subject` is required.** `from` must be your **verified domain**.
- Standard Messages params apply: `client_ref`, `webhook_url`, `webhook_version`. Email also works as a **Dispatch** `workflow` failover channel.

### Region pinning

Send to the host matching your domain's verification region (`api-eu` / `api-us` / `api-ap.nexmo.com`). A host for a different region won't send for a domain verified elsewhere.

### Status webhooks

Delivery updates POST to your Application's **Status URL**: `submitted` → `delivered` → `read` (the recipient **opened** the email) or `rejected` / `undeliverable` (check the error). Validate them (`vonage-messages-webhooks`, `vonage-webhook-security`).

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Send rejected — domain not verified | Domain not verified, or wrong region host | Complete AM verification; use the matching regional host |
| 401 Unauthorized | Wrong/expired credentials | Use a valid Application JWT (the method the Email guide shows; the Messages API also accepts Basic) |
| Request rejected — too large | Email body > 100 KB (or payload > 200 KB) | Keep body ≤ 100 KB, total payload ≤ 200 KB |
| No `read` status | Recipient didn't open / blocked images | `read` = open-tracking; its absence isn't a failure |

---

## CANNOT

- **Cannot self-serve onboard** — sending-domain verification is account-manager-gated in Beta.
- **Cannot send attachments** — not supported in Beta.
- **Cannot receive inbound email** — not supported in Beta.
- **Cannot use email templates or dynamic personalization** — not supported in Beta.
- **Cannot set `cc`, `bcc`, or `reply_to`** — not in the documented field set; don't emit them.
- **Cannot verify a domain in more than one region during Beta**, and cannot send from an unverified domain.
- **Cannot exceed 100 KB email body / 200 KB total payload.**
- **Cannot rely on distinct bounce / complaint / click / unsubscribe webhook events** — hard failures surface only as `rejected` / `undeliverable`; only `submitted` / `delivered` / `read` are otherwise confirmed.
---

## Next Steps

- **Send basics + the other channels:** `vonage-messages-send`
- **Receiving and validating webhooks:** `vonage-messages-webhooks`, `vonage-webhook-security`
- **The Application + JWT this channel needs:** `vonage-application-setup`, `vonage-auth`
- **Beta access / account-manager gating:** `vonage-account-setup` → *Premium / account-manager-gated features*
- **Email OTP (a separate feature):** `vonage-verify-otp`

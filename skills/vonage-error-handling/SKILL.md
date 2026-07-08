---
name: vonage-error-handling
description: >
  Error handling and reliability for Vonage APIs: two error formats (RFC 7807
  problem+json vs legacy shapes), per-API rate limits and 429 handling,
  retry/backoff. Use when handling Vonage errors, seeing 401/402/409/422/429,
  building retry logic, or asking "is Vonage down".
---

## Overview

Vonage's APIs span a decade of conventions, so error handling starts with knowing **which format you're parsing**:

| Family | Error style | APIs |
|--------|------------|------|
| **Modern** | **RFC 7807** `problem+json`-shaped: `{type, title, detail, instance}` + `invalid_parameters[]` on validation errors. The `type` URL points into developer.vonage.com/en/api-errors and often carries the specific code (e.g. `…/messages#1120`) | Messages, Voice, Verify v2 (documented). Video and Identity Insights don't publish full error-body formats — Identity Insights reports **per-insight** `status.code` values inside HTTP 200 responses |
| **Legacy** | Product-specific: Numbers returns hyphenated `{"error-code": "…", "error-code-label": "…"}` (even for success, and historically inside HTTP 200); legacy SMS returns a `status` code per message inside a 200 | Numbers, Account, legacy SMS, Verify v1 |

`instance` in modern errors is a trace ID — log it and quote it to Vonage support.

---

## Key Patterns

### Rate limits (verified per API) and 429 handling

| API | Default limit |
|-----|---------------|
| Messages | 75 req/s per API key (portal figure; the SMS support KB cites 30 req/s for outbound SMS — scope unclear, likely the legacy SMS path) |
| Voice | **3 call creations/s** (REST + NCCO `connect` combined); 15 req/s other REST |
| Verify v2 | ~30 req/s per account (support KB figure) |
| Reports | 10 req/s sync / 5 req/s async |
| Numbers | Unpublished (~3 req/s per support KB) — pace bulk jobs |
| Video REST | Unpublished |

On **429** (`throttled`): back off exponentially with jitter and **reduce send rate** — limits are per-second, so hammering after a 429 just keeps you throttled. For steady high volume, request raises via your account manager rather than retrying around limits. Remember carriers add their own ceilings below Vonage's (e.g. US 10DLC campaign MPS, WhatsApp/Meta tiers).

### Retryable vs terminal — don't retry the unretryable

**Retry (with backoff):** 429, 500, network timeouts, Messages 1030 (internal), 1230 (temporary network failure), 1220 (handset busy), 1180 (destination temporarily unavailable).

**Never retry:**
- 401 — fix credentials/auth type (`vonage-auth`), retrying locks nothing
- 402 — top up the balance
- 422 / validation — fix the request; it will fail identically forever
- 409 (Verify `concurrent`) — a request is already in flight for that number
- Messages **1240 (user opted out)** — retrying is a compliance violation
- 1340 (outside WhatsApp/Messenger window) — send a template instead
- 1160 (non-whitelisted trial destination), 1460 (10DLC unregistered) — fix the account/compliance state

**Idempotency caution:** a timeout after `POST /v1/messages` or `/v1/calls` may still have succeeded — blind re-POSTs duplicate messages/calls. Use `client_ref` (Messages) to detect duplicates via status webhooks, and prefer designing user-visible retries around delivery-status feedback rather than HTTP retries alone.

### Async failure is the real error channel

For Messages and Voice, the HTTP 202/201 only means "accepted." The failures that matter (`rejected`, `undeliverable`, `failed` call legs) arrive on **webhooks** — an integration without status-webhook handling is silently dropping errors. See `vonage-messages-webhooks`, `vonage-voice-calls`.

### Handle per-item statuses on batchy APIs

Identity Insights returns HTTP 200 with **per-insight** `status.code` (`NO_COVERAGE`, `UNAUTHORIZED`…); Reports async jobs end in `FAILED`/`TRUNCATED`; Numbers can put failure detail in a 200 body. Always check the body-level status, not just HTTP.

### Operational monitoring

- **Status page:** vonageapi.statuspage.io (subscribe via email/Slack/webhook) — check before debugging sudden platform-wide failures.
- **Reports API** for after-the-fact auditing of failures at volume (`vonage-reports`); status webhooks for real time.
- Alert on: 401 spikes (secret/key rotation broke something), 429 sustained (growth or a runaway loop), per-error-code deltas (e.g. surge of 1210 spam rejections = content/reputation issue; 1470-series = Fraud Defender rules firing).
- **Balance:** 402s are self-inflicted outages — monitor `vonage balance` / the Account API and enable auto-reload (a zero balance also releases your numbers, `vonage-numbers`).

### Production readiness checklist

1. Status webhooks wired and validated (`vonage-webhook-security`) with idempotent handlers
2. Backoff-with-jitter on 429/5xx; hard-stop lists for terminal codes (esp. opt-outs)
3. `client_ref` on every message; correlation IDs logged with `instance` from errors
4. Rate limiter in front of Vonage calls matching your account's limits (esp. Voice's 3 calls/s)
5. Balance alerting + auto-reload; secret rotation procedure tested (`vonage-auth`)
6. Compliance state green before volume: 10DLC/toll-free (US), WABA quality tier, RCS agent status

---

## Common Errors

| HTTP | Typical meaning | First move |
|------|-----------------|-----------|
| 401 | Wrong auth *type* for the API as often as wrong credentials | Check the auth matrix in `vonage-auth` |
| 402 | Low balance | Top up / auto-reload |
| 404 | Wrong host or path (e.g. `api.vonage.com` for Messages — not a documented host) | Verify the exact host/path in the product skill |
| 409 | Concurrency conflict (Verify) / state conflict | Wait or cancel; don't loop |
| 420 | Numbers API "method failed" | Read `error-code-label` |
| 422 | Validation — see `invalid_parameters` | Fix fields; don't retry |
| 429 | Rate limit | Backoff + reduce rate |
| 5xx | Vonage-side | Retry with backoff; check status page |

---

## CANNOT

- **Cannot parse all Vonage errors with one shape** — modern problem+json vs legacy formats (Numbers' hyphenated fields, SMS's in-200 statuses).
- **Cannot treat HTTP 2xx as delivered** — 202 is acceptance; delivery truth arrives via webhooks.
- **Cannot safely blind-retry timed-out sends** — duplicates are possible; use `client_ref` correlation.
- **Cannot retry opt-outs (1240), validation errors, or auth failures into success.**
- **Cannot exceed carrier/channel ceilings by raising Vonage limits** — 10DLC/WhatsApp tiers bind independently.
- **Cannot rely on error-code stability across API versions** — v1 vs v2 products (Verify, Messages v0.1) use entirely different schemes; see `vonage-legacy-migration`.

---

## Next Steps

- **Auth failures specifically:** `vonage-auth`
- **Webhook-side reliability:** `vonage-webhook-security`
- **Per-product error catalogs:** `vonage-messages-send`, `vonage-voice-calls`, `vonage-verify-otp`, `vonage-numbers`
- **Failure auditing at volume:** `vonage-reports`

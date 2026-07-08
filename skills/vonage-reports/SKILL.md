---
name: vonage-reports
description: >
  Export usage records (CDRs) with the Vonage Reports API: synchronous record
  queries and async CSV reports across SMS, Messages, Voice, Verify, Video — for
  billing reconciliation. Use for "usage report", "CDR", "export message
  history", "reconcile my invoice". No SDK/CLI — curl/REST, Basic auth.
---

## Overview

The Reports API exports the records behind your Vonage usage. One API, two modes:

| Mode | Endpoint | Returns | Use when |
|------|----------|---------|----------|
| **Synchronous** | `GET https://api.nexmo.com/v2/reports/records` | JSON records, cursor-paginated | Small/frequent queries (up to ~10k records), lookups by record ID |
| **Asynchronous** | `POST https://api.nexmo.com/v2/reports` → poll → download | CSV in a ZIP | Bulk exports (up to ~7M records / 1 GB) |

Key facts to know up front:

- **Paid product** with tiered pricing (current rates: [Vonage pricing pages](https://www.vonage.com/communications-apis/pricing/)).
- **Basic auth only** (`vonage-auth`); host `api.nexmo.com`, no regional variants. There is no "Reports v3" — the download URL living under `/v3/media/...` is the Media API path.
- **No SDK or CLI support** — the official code snippets are curl-only; the Node and Python SDKs and `@vonage/cli` have no reports module (other SDKs unverified). Call it with your HTTP client.
- Products: `SMS`, `MESSAGES`, `VOICE-CALL`, `VOICE-FAILED`, `VOICE-TTS`, `IN-APP-VOICE`, `WEBSOCKET-CALL`, `ASR`, `AMD`, `VERIFY-API`, `VERIFY-V2`, `NUMBER-INSIGHT`, `CONVERSATION-EVENT`, `CONVERSATION-MESSAGE`, `VIDEO-API`, `NETWORK-API-EVENT`, `SMS-TRAFFIC-CONTROL`, `REPORTS-USAGE`.

---

## Prerequisites

- `VONAGE_API_KEY` / `VONAGE_API_SECRET`; Reports enabled on the account (it's a paid product — check with your account manager if calls 403)

---

## Quickstart

### Synchronous records (JSON)

```bash
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/v2/reports/records?product=SMS&account_id=$VONAGE_API_KEY&direction=outbound&date_start=2026-06-01T00:00:00Z&date_end=2026-07-01T00:00:00Z"
```

- `product` and `account_id` are required. **`direction` is required for `SMS` and `MESSAGES`.**
- `date_start` is **inclusive**, `date_end` is **exclusive**; omitted dates default to the last 7 days.
- Response envelope: `request_status` (`SUCCESS`/`TRUNCATED`), `items_count`, `records[]`, and — when more pages exist — `_links.next.href` plus `cursor` + `iv`. **Pass both `cursor` and `iv` back** to page (or just follow `_links.next.href`).

**Lookup by ID (sync-only):** `?product=SMS&account_id=...&direction=outbound&id=<uuid1>,<uuid2>` — max **20** UUIDs; misses come back in `ids_not_found`.

### Asynchronous CSV report

```bash
# 1. Create
curl -X POST "https://api.nexmo.com/v2/reports" \
  -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" -H 'Content-Type: application/json' \
  -d '{
    "account_id": "'$VONAGE_API_KEY'",
    "product": "MESSAGES",
    "direction": "outbound",
    "date_start": "2026-06-01T00:00:00Z",
    "date_end": "2026-07-01T00:00:00Z",
    "callback_url": "https://example.com/report-done"
  }'
# → {"request_id": "...", "request_status": "PENDING", ...}

# 2. Poll (or wait for the callback_url POST)
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" "https://api.nexmo.com/v2/reports/$REQUEST_ID"
# → request_status: PENDING | PROCESSING | SUCCESS | FAILED | TRUNCATED | ABORTED
#   on SUCCESS: _links.download_report.href = https://api.nexmo.com/v3/media/<file_id>

# 3. Download the ZIP (CSV inside) — link valid 72 hours
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" -o report.zip "$DOWNLOAD_URL"
```

Async extras: `include_subaccounts: true` (bulk across subaccounts) and `callback_url` (completion webhook). Abort a PENDING/PROCESSING report with `DELETE /v2/reports/{id}`.

---

## Key Patterns

### Choosing filters

Product-scoped filters include `status`, `from`, `to`, `country`, `network`, `include_message` (adds message bodies, SMS/MESSAGES), `show_concatenated` (per-segment SMS rows), `provider` (MESSAGES channel: `whatsapp|sms|mms|rcs|messenger|viber_service_msg|email|instagram`), `account_ref` (SMS), `client_ref` (async SMS reports), `call_id` (voice products), `channel`/`parent_request_id` (VERIFY-V2), `session_id` (VIDEO-API).

### Record-field details from the spec

- **`VOICE-CALL` records always have `status: ANSWERED`** — failed calls are a separate product, `VOICE-FAILED`. Query both for full call accounting.
- SMS records: `currency` is always an empty string; `total_price` is still populated.
- MESSAGES/WhatsApp: `session_type`/`session_id` (Meta pricing category/conversation) appear only on delivered/read records; conversation-priced traffic puts the whole conversation's price on the first message.
- RCS conversational records (non-US) can lag up to **48 hours**.
- Failover sends carry `workflow_id` / `workflow_items_number` / `workflow_items_total` — join these to reconstruct multi-channel delivery chains.
- `tier_volume` shows which pricing tier the record billed under.

### Reconciliation pipeline shape

Nightly async report per product → store CSV → join on `message_id`/`call_id` with your `client_ref` → compare `total_price` sums against the invoice. Data is queryable for the **last 13 months** (per the best-practices page); report metadata expires after **4 days** and download files after **72 hours**, so fetch promptly and re-create if missed.

---

## Common Errors

| Signal | Cause | Fix |
|--------|-------|-----|
| 422 on SMS/MESSAGES query | Missing `direction` | Add it — required for those products |
| 403 | May indicate Reports isn't enabled for the account, or an `account_id` you can't access | Account manager; check `account_id` |
| 429 | Rate limit: **10 req/s sync, 5 req/s async** | Back off |
| Pagination misbehaves | `cursor` re-sent without its `iv` | Always send both (or follow `_links.next.href`) |
| Download 404s later | 72-hour link / 4-day metadata expiry | Re-create the report |
| TRUNCATED status | Result set too large | Narrow the date range (async guidance: ≤ ~7M records / 1 GB) |

---

## CANNOT

- **Cannot use the Node/Python SDKs or the CLI** — no reports module exists in them (other SDKs unverified); call it via REST.
- **Cannot use JWT auth** — Basic only.
- **Cannot omit `direction` for SMS/MESSAGES.**
- **Cannot fetch by ID asynchronously or more than 20 IDs at once.**
- **Cannot query further back than the retention window** (13 months per the best-practices page).
- **Cannot re-download after expiry** (72 h file / 4 day metadata) — re-create instead.
- **Cannot use `GET /v2/reports` (list)** for new work — deprecated.
- **Cannot find failed calls under `VOICE-CALL`** — they're in `VOICE-FAILED`.

---

## Next Steps

- **Real-time alternatives** (don't poll Reports for live status): `vonage-messages-webhooks`, `vonage-voice-calls` events
- **Subaccount structure for per-customer reporting:** `vonage-account-setup`
- **Error-code meanings inside records:** `vonage-messages-send`, `vonage-error-handling`

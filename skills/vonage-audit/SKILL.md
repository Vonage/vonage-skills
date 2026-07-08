---
name: vonage-audit
description: >
  Query the Vonage Audit API (Beta) for a trail of account changes — app CRUD,
  number assign/link/release, user logins, secret and IP-allowlist changes. Use
  for "audit log", "account activity", "who changed this application/number",
  "compliance audit trail". Basic auth.
---

## Overview

The **Audit API** returns a trail of events generated automatically as users interact with a Vonage account — through either the APIs or the Dashboard. It answers "who changed what, and when": application CRUD, number linking, user logins, secret rotation, IP allowlist edits, autoreload changes.

> **This API is in Beta.** The path is literally `/beta/audit/events`; Vonage limits Beta support to Monday–Friday and states it "may expand the capabilities," so the event schema is **not frozen**. Treat it as usable-but-evolving, and don't hardcode the event-type list (fetch it live — see below).

---

## Prerequisites

- `VONAGE_API_KEY` / `VONAGE_API_SECRET` (`vonage-account-setup`) — the Audit API uses **Basic auth**, not JWT (`vonage-auth`).

---

## Quickstart

The API lives on the legacy host `api.nexmo.com` under a `/beta/` prefix.

**curl**
```bash
# List recent events (Basic auth), filtered to a date range and type
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/beta/audit/events?event_type=APP_CREATE&date_from=2026-07-01T00:00:00Z&size=50"

# Retrieve one event by ID
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/beta/audit/events/aaaaaaaa-bbbb-cccc-dddd-0123456789ab"

# Get the CURRENT list of supported event types (authoritative — the list changes)
curl -X OPTIONS -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/beta/audit/events"
```

**Node.js** — the `@vonage/audit` module exposes this on the umbrella client (`vonage.audit`); its request model mirrors the query params above. The curl wire format is the source of truth — check the module README for exact method names.

---

## Key Patterns

### Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/beta/audit/events` | List events (filter + paginate) |
| `GET` | `/beta/audit/events/:id` | One event by ID |
| `OPTIONS` | `/beta/audit/events` | The live, authoritative list of supported event types |

### Filtering & pagination (on `GET /events`)

| Param | Meaning |
|-------|---------|
| `event_type` | One (or more) event type(s) to include |
| `date_from` / `date_to` | ISO-8601 time range |
| `search_text` | Matches against event JSON attribute values |
| `page` | Page number, starts at **1** |
| `size` | Page size, **1–100**, default **30** |

### Event types (categories — use `OPTIONS` for the current full set)

- **User:** `USER_STATUS`, `USER_UPDATE`, `USER_BILLING_UPDATE`, `USER_CREATE`, `USER_LOGIN`, `USER_LOGOUT`, `USER_PRODUCT_SEARCH`, `USER_API_KEYS_UPDATE`
- **Account:** `ACCOUNT_SECRET_DELETE`, `ACCOUNT_SECRET_CREATE`, `ACCOUNT_UPDATE_SPAMMER`, `ACCOUNT_UPDATE_SETTINGS_API`
- **Number:** `NUMBER_ASSIGN`, `NUMBER_UPDATED`, `NUMBER_RELEASE`, `NUMBER_LINKED`, `NUMBER_UNLINKED`
- **App:** `APP_CREATE`, `APP_UPDATE`, `APP_DELETE`, `APP_DISABLE`, `APP_ENABLE`
- **Security / Autoreload:** `IP_WHITELIST_CREATE`, `IP_WHITELIST_DELETE`, `AUTORELOAD_ENABLE`, `AUTORELOAD_UPDATE`, `AUTORELOAD_DISABLE`

> **`USER_LOGIN` and `USER_LOGOUT` are Premium-Support only** — those two event types are unavailable unless the account has Premium Support (a gated tier — see *Premium / account-manager-gated features* in `vonage-account-setup`).

### After-the-fact vs. real-time

The Audit API is a **pull** model for reviewing past account-management activity. For real-time reaction to *communications* events (message/call status) use webhooks (`vonage-messages-webhooks`), and for usage/CDR auditing at volume use the Reports API (`vonage-reports`) — the Audit API is about *account changes*, not traffic.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 Unauthorized | Using JWT, or wrong key/secret | Use **Basic auth** with account key/secret |
| Expected event type missing | Hardcoded an outdated type list | Call `OPTIONS /beta/audit/events` for the live set |
| No `USER_LOGIN`/`USER_LOGOUT` events | Those are Premium-Support only | Confirm the account's support tier |
| Wrong host (404 / connection) | Used `api.vonage.com` | Host is the legacy `api.nexmo.com` |

---

## CANNOT

- **Cannot use JWT auth** — Basic auth only.
- **Cannot rely on a hardcoded event-type list** — it's Beta and changes; use `OPTIONS`.
- **Cannot get `USER_LOGIN`/`USER_LOGOUT`** without Premium Support.
- **Cannot assume a documented data-retention window or rate limit** — neither is stated on the official Audit pages (unverified); don't promise a retention period.
- **Cannot treat this as GA** — it's Beta with weekday-only support and an unfrozen schema.

---

## Next Steps

- **Auth (why Basic, not JWT):** `vonage-auth`
- **Which features need enabling / a support tier:** `vonage-account-setup` → *Premium / account-manager-gated features*
- **Usage/CDR auditing (traffic, not account changes):** `vonage-reports`
- **Real-time event reaction:** `vonage-messages-webhooks`, `vonage-webhook-security`

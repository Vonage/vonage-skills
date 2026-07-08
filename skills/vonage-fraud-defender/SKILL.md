---
name: vonage-fraud-defender
description: >
  Protect Vonage SMS and Voice from fraud with Fraud Defender:
  prefix/destination blocking (Traffic Rules), AIT (Artificially Inflated
  Traffic) and SMS-burst protection. Use for "SMS pumping", "AIT", "block a
  country/prefix", "toll fraud". Base tier self-service; advanced needs an
  account manager.
---

## Overview

**Fraud Defender** monitors your SMS and Voice traffic and lets you block or alert on fraudulent patterns — most importantly **SMS pumping / AIT (Artificially Inflated Traffic)**, where an attacker drives huge volumes of messages (often OTPs) to premium destinations to collect a cut of the termination fees.

It is **both a dashboard product and a REST API** — rules, protections, and alerts you set in the dashboard are also drivable via the API. It is configured **separately per API key**.

> **Tiered availability — know this up front.** The base tier is self-service; the fraud-*prevention* features that actively stop AIT are enabled through your account manager. See the table under *Tiers* and *Premium / account-manager-gated features* in `vonage-account-setup`.

---

## Prerequisites

- `VONAGE_API_KEY` / `VONAGE_API_SECRET` (`vonage-account-setup`) — Fraud Defender uses **Basic auth** (`vonage-auth`).
- Fraud Notifications are enabled in the dashboard (Notifications tab) by the **primary account user** — a dashboard-only, primary-user-only step (`vonage-account-setup` → *Dashboard-only tasks*).

---

## Tiers (what's self-service vs. gated)

| Tier | Features | Availability |
|------|----------|--------------|
| **Standard** | Traffic Rules (block/allow by prefix/destination), Volumetric alerts | **Self-service** ("at no additional cost") |
| **Advanced** | **AIT Protection** (SMS-only), **SMS Burst Protection** | **Gated** — "fill out this form or contact your Account Manager" |
| **Premium** | Custom Fraud Alerts, Trusted Numbers | **Gated** — "request an upgrade" |

**So:** an agent can wire up prefix blocking and volumetric alerting itself, but **must warn the user** that AIT/burst/custom-alert protection needs provisioning before it can be enabled.

---

## Quickstart

Host: `api.nexmo.com/v1/fraud-defender`, **Basic auth**.

**curl — a Traffic Rule blocking SMS to a country prefix (Standard, self-service):**
```bash
curl -X POST -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/v1/fraud-defender/rules" \
  -H 'Content-Type: application/json' \
  -d '{
    "product": "sms",
    "prefix": "880",
    "reason": "Block high-risk prefix",
    "action": "block"
  }'

# List current rules
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/v1/fraud-defender/rules"
```

Field names/shapes vary across API versions (v0.1/v1/v2 all appear in the reference) — confirm the exact body against the current API reference or the Documentation MCP before relying on it.

---

## Key Patterns

### Endpoint groups

| Capability | Endpoints (under `/v1/fraud-defender`) | Tier |
|------------|----------------------------------------|------|
| **Traffic Rules** | `POST`/`GET /rules`, `GET`/`PATCH`/`DELETE /rules/:id` | Standard |
| **AIT Protection** | `GET`/`PUT /configurations/protections/ait/:product` — levels `high` / `standard` / `none`, global or per-country | Advanced (gated) |
| **SMS Burst Protection** | `GET`/`POST /protection-configuration/absolute-burst`, `GET`/`PUT`/`DELETE /protection-configuration/absolute-burst/:id` — messages allowed per 10-minute window | Advanced (gated) |
| **Custom Fraud Alerts** | `POST`/`GET`/`PUT`/`DELETE /configuration/custom-rules…` — thresholds over intervals (1, 5, 10, 15, 30, 45, 60, 360, 720, 1440 min) | Premium (gated) |

### Network & country blocking (v2)

A separate **v2 API** — `https://api.nexmo.com/v2/fraud-defender`, **Basic auth** — blocks whole **mobile networks** (by PLMN) with an auto-expiring timer, and manages country rules:

| Capability | Endpoints (under `/v2/fraud-defender`) |
|------------|----------------------------------------|
| Networks | `GET /networks` (list); `GET`/`POST /rules/networks`, `PATCH`/`DELETE /rules/networks/:id` |
| Countries | `GET /countries`; `GET`/`PUT /rules/countries` |

```bash
curl -X POST -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  "https://api.nexmo.com/v2/fraud-defender/rules/networks" \
  -H 'Content-Type: application/json' \
  -d '{ "product": "SMS", "plmn": "23410", "reason": "AIT spike on this network", "ttl": "6h" }'
```

Network-rule body: `product` (`SMS`|`VOICE`), `plmn` (MCC+MNC, no separator), `reason`, and a **required** `ttl` — one of `PERMANENT`, `1d`, `12h`, `6h`, `3h`, `2h`, `1h`. The TTL auto-lifts the block when it expires — a targeted response to an AIT spike on a specific network.

### AIT protection is SMS-only

AIT Protection covers **SMS**, not Voice. For voice toll-fraud, rely on Traffic Rules (prefix blocking) plus volumetric alerts.

### Per-API-key configuration

Fraud Defender does **not** span keys — if you manage several API keys, set it up on each one individually.

### Not the same as Verify's anti-fraud

Verify has its **own, separate** anti-fraud system (temporary network blocks, webhook callbacks, a **Network Unblock API**, and per-request `fraud_check=false` bypass) — different product, different endpoints, and **also gated** ("contact customer support to request this"). Don't conflate the two. See `vonage-verify-otp`. For number-level risk scoring (SIM-swap, carrier data) use Identity Insights (`vonage-identity-insights`).

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 Unauthorized | JWT used, or wrong key/secret | Use **Basic auth** with account key/secret |
| 403 / "not enabled" on AIT or burst config | Advanced tier not provisioned | Request Advanced via the opt-in form / account manager |
| Rules apply to one key only | Per-key configuration | Configure each API key separately |
| Wrong host | Used `api.vonage.com` | Host is legacy `api.nexmo.com` |

---

## CANNOT

- **Cannot enable AIT / SMS-burst / custom-alert protection self-service** — Advanced/Premium require an opt-in form or account manager.
- **Cannot use AIT Protection for Voice** — it's SMS-only.
- **Cannot configure Fraud Defender once for all keys** — it's per-API-key.
- **Cannot enable Fraud Notifications from the API** — that toggle is dashboard-only and primary-user-only.
- **Cannot use JWT auth** — Basic auth only; host is `api.nexmo.com`.
- **Cannot substitute Fraud Defender for Verify's anti-fraud / Network Unblock** — separate systems.

---

## Next Steps

- **Which tiers need an account manager:** `vonage-account-setup` → *Premium / account-manager-gated features*
- **Verify's separate anti-fraud + Network Unblock:** `vonage-verify-otp`
- **Number risk / SIM-swap intelligence:** `vonage-identity-insights`
- **US SMS compliance (10DLC, opt-outs) that reduces fraud surface:** `vonage-numbers`, `vonage-opt-out-assist`
- **Auth model:** `vonage-auth`

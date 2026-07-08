---
name: vonage-opt-out-assist
description: >
  Have Vonage manage mandatory US/Canada SMS opt-out compliance: Opt-Out Assist
  auto-handles STOP/HELP/START keywords, sends required replies, maintains the
  block list for 10DLC and short codes. Use for "STOP/HELP handling", "opt-out
  management", or error 1240 / DLR err-code 9. US + Canada only.
---

## Overview

**Opt-Out Assist** is a Vonage-managed keyword service that offloads mandatory US/Canada SMS opt-out compliance. When enabled, Vonage detects inbound **STOP / HELP / START** keywords, sends the required auto-replies, and maintains the per-number **block list** — so you don't have to build that yourself.

- **Covers:** 10DLC SMS, and US/Canada **short code** SMS + MMS. Works via both the SMS API and the Messages API (`vonage-messages-send`).
- **Region:** **USA and Canada only.**
- **Status:** generally available.

> **Gated — not self-service.** Opt-Out Assist must be **manually enabled by Vonage**: managed accounts contact their **Account Manager**; non-managed accounts contact **Vonage support**. Warn the user of this before relying on it (see `vonage-account-setup` → *Premium / account-manager-gated features*).

> **Distinct from RCS Opt-out Assist** (a separate Channel Manager feature) — don't conflate them.

---

## Prerequisites

- US/Canada messaging set up: **10DLC** brand + campaign, or a US/Canada **short code** (`vonage-numbers`).
- Opt-Out Assist **enabled** for the account (Account Manager for managed accounts; Vonage support otherwise). Enablement scope: **10DLC** → per brand's `primary_account_id` (all its campaigns); **short codes** → per short code.

---

## Key Patterns

### What it automates

On a matching inbound keyword, Vonage:
- **Opt-out (STOP…):** sends the auto-reply, **adds the number to the block list**, and forwards the inbound to your webhook.
- **Re-opt-in (START/JOIN):** sends the auto-reply, **removes the number from the block list**, forwards to your webhook.
- **Help (HELP):** sends the auto-reply, forwards to your webhook.

You still **receive** these inbounds on your webhook (`vonage-messages-webhooks`) — Opt-Out Assist handles the reply and list, not your event stream.

### Keyword customization differs by number type

| Number type | Keywords / replies |
|-------------|--------------------|
| **Short codes** | **Fixed, non-customizable.** Opt-out: `STOP, END, QUIT, CANCEL, UNSUBSCRIBE, REVOKE, OPT OUT`; opt-in: `START, JOIN`; help: `HELP` |
| **10DLC** | **Fully customizable** — set during campaign setup in the dashboard or via the **10DLC API**: `opt_in_keywords`, `opt_out_keywords`, `help_keywords`, `opt_in_message`, `opt_out_message`, `help_message` |

### Scope is per-number, not pool-wide

A STOP blocks only the **specific number** the user texted. If you send from a **pool** of numbers, you must manage blocks/allow-lists across the other numbers yourself.

### How you learn a number is opted out

There's **no API to query or manage the block list** — you find out **reactively** when a send is rejected:
- **Messages API:** status webhook `"status": "rejected"`, **error `1240`** ("user has already sent a STOP") — see `vonage-error-handling`.
- **SMS API:** accepted (HTTP 200 / `status: 0`), then the **delivery-receipt** webhook returns `"status": "failed"`, `"err-code": "9"`.

In both cases: **stop retrying** to that number and record the opt-out on your side.

### Toll-free is different

US **toll-free** numbers do **not** use Opt-Out Assist — TFN opt-out is enforced automatically at the carrier/network level, no enablement needed.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Sends rejected with 1240 / DLR err-code 9 | Recipient is on the opt-out block list | Don't retry; honor the opt-out |
| STOP not auto-handled | Opt-Out Assist not enabled for the account/number | Request enablement (Account Manager / support) |
| Custom keywords ignored on a short code | Short-code keywords are fixed | Only 10DLC keywords are customizable |
| Other pool numbers still send to an opted-out user | Per-number scope | Maintain cross-pool suppression yourself |

---

## CANNOT

- **Cannot enable Opt-Out Assist self-service** — always Account Manager (managed) or Vonage support (non-managed).
- **Cannot use it outside the USA and Canada.**
- **Cannot customize short-code keywords** — fixed; only 10DLC is customizable.
- **Cannot query or edit the opt-out block list via an API** — you learn of opt-outs only via the rejection webhook (1240 / err-code 9).
- **Cannot rely on a single STOP to block a whole number pool** — it's per-number.
- **Cannot use it for toll-free** — TFN opt-out is network-enforced separately.

---

## Next Steps

- **Which features need an account manager:** `vonage-account-setup` → *Premium / account-manager-gated features*
- **Sending US SMS, 10DLC registration:** `vonage-messages-send`, `vonage-numbers`
- **Receiving the forwarded inbounds:** `vonage-messages-webhooks`
- **Handling 1240 / err-code 9 correctly:** `vonage-error-handling`

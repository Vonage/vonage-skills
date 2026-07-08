---
name: vonage-legacy-migration
description: >
  The old-to-new map for the Vonage platform (formerly Nexmo; Video was
  formerly OpenTok/TokBox). Maps every legacy name, host, API, package, and
  CLI to its modern equivalent — Nexmo→Vonage, SMS API→Messages, Number
  Insight→Identity Insights, OpenTok→Video, nexmo/opentok packages→@vonage.
  Use whenever a prompt or codebase mentions Nexmo, TokBox, OpenTok,
  nexmo.com, the nexmo npm/pip/gem packages, Number Insight, the old SMS
  API, or video auth with an apiKey.
---

## Overview

Vonage's platform grew out of **Nexmo** (acquired 2016; brand phased out ~2020) and **TokBox/OpenTok** (the video platform, now unified into Vonage). Vonage itself has been an Ericsson subsidiary since 2022. The old names survive in hosts, packages, and — critically — in AI training data and old tutorials. This skill is the translation table; each product skill carries its own warnings.

**Rule of thumb:** `*.nexmo.com` *hosts* are still correct for many current APIs (that's just infrastructure), but anything else named `nexmo`/`opentok` — packages, CLIs, docs sites, API products — is legacy.

---

## Product / API translations

| Legacy (do NOT use for new builds) | Current | Notes |
|------------------------------------|---------|-------|
| **SMS API** `rest.nexmo.com/sms/json` | **Messages API** `api.nexmo.com/v1/messages` — `vonage-messages-send` | Legacy API still exists for niches (HIPAA capability, per-segment DLRs, >500 msg/s); different body fields, different error style |
| Messages **v0.1** (`/v0.1/messages`, nested `to:{type,number}`) | Messages **v1** (flat fields) | Webhook format chosen by dashboard setting / `webhook_version` |
| **Dispatch API** (`/v0.1/dispatch`) | Native `failover` array on Messages v1 | Dispatch closed to new users 2025-08-31 |
| **Verify v1** (`/verify/json`, `workflow_id` 1–7, `pin_expiry`, status-`0`-in-200 errors, Verify Search) | **Verify v2** (`/v2/verify`, workflow array, problem+json, webhooks) — `vonage-verify-otp` | v1 "being sunset", no published date; `whatsapp_interactive` channel removed from v2 |
| **Number Insight** Basic/Standard/Advanced (`api.nexmo.com/ni/...`), **NI v2** (`/v2/ni`, `fraud_score`), standalone SIM Swap | **Identity Insights** (`api-{eu,us}.vonage.com/identity-insights/v1/requests`, JWT-only, synchronous) — `vonage-identity-insights` | NI sunset **effective 2027-02-04**. No `fraud_score`/CNAM equivalents exist |
| **OpenTok / TokBox**: `api.opentok.com`, `X-OPENTOK-AUTH`, Projects, apiKey+secret, `T1==` tokens, tokbox.com docs & portal | **Unified Video API**: `video.api.vonage.com`, Bearer JWT, Applications, `applicationId`+privateKey, JWT client tokens — `vonage-video-sessions` | Official transition guides per SDK exist; tokens got longer (watch DB column widths) |
| **Meetings API** | Video API | Fully sunset 2025-06-30 |
| **Old TTS API** (`api.nexmo.com/tts/json`) | Voice API `talk` NCCO / `PUT /v1/calls/{uuid}/talk` | Dead |
| NCCO `pay` action (removed); `voice_name` TTS param (deprecated) | Use `language`+`style` for TTS; no `pay` replacement | `vonage-voice-ncco` |
| **In-App Messaging** (Client SDK chat) | — (sunsets 2026-04-30); in-app *voice* remains | |

## Package / SDK translations

| Legacy | Current |
|--------|---------|
| npm `nexmo` | `@vonage/server-sdk` (v3) |
| npm `opentok`, `@opentok/client` | `@vonage/video` (server) / `@vonage/client-sdk-video` (web) |
| PyPI `nexmo` | `vonage` (v4) |
| gem `nexmo` | `vonage` |
| `nexmo/client` (PHP) | `vonage/client` |
| `com.nexmo:client`, `com.vonage:client` (Java) | `com.vonage:server-sdk` |
| `Nexmo.Csharp.Client` | `Vonage` (NuGet) |
| iOS pod `OpenTok`, Android `com.opentok.android:opentok-android-sdk` | SPM `VonageClientSDKVideo` / `com.vonage:client-sdk-video` |
| `nexmo-cli` (`nexmo` command, `nexmo jwt:generate`) and `@vonage/cli` v1/v2 colon syntax (`vonage apps:create`) | `@vonage/cli` v3, space-separated (`vonage apps create`, `vonage jwt create`) |

## Code-pattern translations (what old training data writes)

| Old pattern | Current |
|-------------|---------|
| `nexmo.message.sendSms(from, to, text)` | `vonage.messages.send({channel: 'sms', messageType: 'text', ...})` |
| `vonage.calls.create(...)` (Node SDK v2) | `vonage.voice.createOutboundCall(...)` |
| Python `vonage.Client(key=..., secret=...)` + dict payloads (SDK v3) | `Vonage(Auth(...))` + typed models; `from_` with trailing underscore (SDK v4) |
| `client.verify.start_verification(number=..., brand=...)` v1-style | Python v4: `client.verify` **is v2**; v1 moved to `client.verify_legacy` |
| `nexmo.numberInsight.get(...)`, `numberInsights.advancedLookup(...)` | `@vonage/identity-insights` `getIdentityInsights(...)` / `client.identity_insights.get_insights(...)` |
| `opentok.createSession` / `opentok.generateToken(sessionId)` | `vonage.video.createSession()` / `generateClientToken(sessionId)`; also renames: `listArchives`→`searchArchives`, `forceDisconnect`→`disconnectClient`, `signal`→`sendSignal` |
| `OT.initSession(apiKey, sessionId)` | `OT.initSession(applicationId, sessionId)` from `@vonage/client-sdk-video` |
| `api_key`/`api_secret` query params | Basic auth header (legacy APIs) or Application JWT (modern) — `vonage-auth` |

## Hosts and docs

- **Still-current nexmo hosts:** `api.nexmo.com` (Voice, Messages, Verify, Application…), `rest.nexmo.com` (Numbers, Account, legacy SMS), `messages-sandbox.nexmo.com`, `dashboard.nexmo.com` (redirect-era dashboard URL). Don't "fix" these to `api.vonage.com` — for Messages that host isn't documented and may not work.
- **Legacy docs to distrust:** `docs.nexmo.com` (dead-era), `tokbox.com/developer` (legacy Video environment only), old `developer.nexmo.com` error URLs. Current truth lives at **developer.vonage.com**.
- TokBox portal credentials ≠ Vonage dashboard credentials — the two Video environments are separate; migrating means moving to a Vonage Application.

## Migration quick-paths

- **SMS API → Messages:** swap endpoint + body (`text` stays, `type=unicode` → `sms.encoding_type`, DLR webhooks → status webhooks), move to JWT/Application, expect different status enums. `vonage-messages-send`.
- **Verify v1 → v2:** map `number`→`to` inside a `workflow` step, `pin_expiry`→`channel_timeout`, `workflow_id` → explicit channel array; replace Search polling with webhooks. `vonage-verify-otp`.
- **Number Insight → Identity Insights:** Basic→`format`, Standard/Advanced carrier fields→`original_carrier`/`current_carrier`, async Advanced→synchronous call with per-insight statuses; auth becomes JWT; some old fields have no equivalent (fraud_score, CNAM; there's no explicit `ported` field — the transition guide says portability data is folded into Current Carrier). `vonage-identity-insights`.
- **OpenTok → Video:** either updated OpenTok server SDKs with Vonage credentials (fastest) or full move to Vonage SDKs (all new features); client: swap package + first `initSession` arg; re-configure callbacks on the Application. Official per-SDK transition guides exist under developer.vonage.com/en/video/transition-guides. `vonage-video-sessions`.

---

## CANNOT

- **Cannot install anything named `nexmo` or `opentok` for new work** — all deprecated (npm `nexmo` support ended 2021, `nexmo-cli` 2022).
- **Cannot use legacy Number Insight past its sunset (effective 2027-02-04)** — and shouldn't for new builds now.
- **Cannot mix environments in Video** — TokBox project credentials don't work on `video.api.vonage.com` and vice versa.
- **Cannot assume nexmo-hosted URLs are wrong** — many are current; judge by API, not host.
- **Cannot use Meetings, the TTS API, NCCO `pay`, or `whatsapp_interactive`** — removed products; and **cannot adopt Dispatch for new work** (closed to new users since 2025-08-31; existing users remain supported).

---

## Next Steps

- **Modern equivalents:** `vonage-messages-send`, `vonage-verify-otp`, `vonage-identity-insights`, `vonage-video-sessions`, `vonage-voice-calls`
- **Auth model (the biggest migration change):** `vonage-auth`
- **Current packages/tooling:** `vonage-sdks-and-tools`, `vonage-cli-reference`
- **Platform orientation:** `vonage-platform-overview`

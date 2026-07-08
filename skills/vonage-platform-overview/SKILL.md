---
name: vonage-platform-overview
description: >
  Orientation map of the Vonage API platform: which API does what (Messages,
  Voice, Video, Verify, Identity Insights, Numbers, Reports), how they fit
  together, the two credential systems, base hosts. Use at project start, or for
  "what Vonage API should I use for X", "how do Vonage APIs fit together".
---

## Role

You are the entry point for building on Vonage (the communications API platform, formerly Nexmo — legacy naming survives in hosts like `api.nexmo.com`; see `vonage-legacy-migration` for the full old→new map). Orient the developer, then hand off to the right product skill.

---

## The API map

| Need | API | Skill |
|------|-----|-------|
| Send/receive SMS, MMS, RCS, WhatsApp, Viber, Messenger | **Messages** (one API, all channels, native failover) | `vonage-messages-send` |
| Phone calls: IVR, outbound, conferencing, AI voice agents | **Voice** (+ NCCO call flows, WebSocket audio) | `vonage-voice-calls`, `vonage-voice-ncco`, `vonage-voice-websockets` |
| Multi-party video, recording, live streaming | **Video** (unified — the ex-OpenTok platform) | `vonage-video-sessions`, `vonage-video-recording` |
| OTP / user verification / silent SIM auth | **Verify v2** | `vonage-verify-otp` |
| Number intelligence: validation, carrier, SIM swap, KYC | **Identity Insights** (replaces Number Insight) | `vonage-identity-insights` |
| Config container + keypairs + webhook URLs | **Application** | `vonage-application-setup` |
| Buy/configure virtual numbers | **Numbers** | `vonage-numbers` |
| Usage records / CDRs / reconciliation | **Reports** | `vonage-reports` |

Planner skills when the choice isn't obvious: `vonage-messaging-channel-advisor` (which channel), `vonage-verification-advisor` (which verification stack).

## How a Vonage build fits together

Almost every project follows the same skeleton:

1. **Account** → API key + secret from the dashboard (`vonage-account-setup`)
2. **Application** → the per-project container holding an RSA keypair (for JWT auth) and webhook URLs per capability (`vonage-application-setup`)
3. **Number** → bought via the Numbers API, **linked to the Application** so inbound traffic reaches your webhooks (`vonage-numbers`)
4. **Build** → call the product API (SDK or REST) using the correct auth for that API (`vonage-auth`)
5. **Receive** → handle signed webhooks for inbound events and delivery statuses (`vonage-webhook-security`)
6. **Operate** → error handling, rate limits, monitoring (`vonage-error-handling`); usage export (`vonage-reports`)

## The two credential systems (get this right first)

- **API key + secret** (account-level, Basic auth): Numbers, Reports, Account, Application API, legacy SMS.
- **Application ID + private-key JWT**: Voice, Video, Identity Insights (JWT-only); Messages and Verify v2 (JWT recommended).

If a 401 makes no sense, the auth *type* is wrong for that API — full matrix in `vonage-auth`.

## Hosts cheat sheet

`api.nexmo.com` (the current host for most core APIs — the nexmo.com domain is correct here, not a legacy artifact; don't "modernize" it) · `rest.nexmo.com` (Numbers, Account, legacy SMS) · `video.api.vonage.com` (Video) · `api-{eu,us,ap}.vonage.com` (regional Voice hosts; Identity Insights on `eu`/`us`; 10DLC on `api-eu` only) · `messages-sandbox.nexmo.com` (sandbox) · dashboard at `dashboard.vonage.com`. Never invent `api.vonage.com/v1/messages` — the Messages API is not documented on that host.

## Tooling around the APIs

- **Server SDKs** in 7 languages (`@vonage/server-sdk`, `vonage` on PyPI, …) — `vonage-sdks-and-tools`
- **CLI** `@vonage/cli` v3 — provision apps/numbers/JWTs from the terminal — `vonage-cli-reference`
- **MCP servers** — hosted docs-search MCP + an API-action MCP for agents — `vonage-sdks-and-tools`
- **Dashboard docs** — maintained walkthroughs for tasks only the dashboard can do (billing, regulatory number buys, signature secret, WhatsApp onboarding) — fetch via the Documentation MCP or developer.vonage.com/en/dashboard/overview; see the *Dashboard-only tasks* convention in `vonage-account-setup`
- **Vonage Cloud Runtime (VCR)** — serverless hosting with public webhook endpoints
- **AI Studio** — low-code conversational-agent builder (Telephony/WhatsApp/SMS/HTTP)

## Output Format

When orienting a developer: name the product(s) that fit, the auth each needs, whether an Application + linked number is required, and the next skill(s) to load. Flag legacy traps early if their vocabulary suggests old docs (Nexmo, OpenTok, TokBox, Number Insight, SMS API — `vonage-legacy-migration`).

---

## Next Steps

- **Start:** `vonage-account-setup` → `vonage-auth` → `vonage-application-setup`
- **Choose channels/verification:** `vonage-messaging-channel-advisor`, `vonage-verification-advisor`
- **Build:** product skills per the map above
- **Harden:** `vonage-webhook-security`, `vonage-error-handling`

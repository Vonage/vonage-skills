---
name: vonage-voice-calls
description: >
  Make, receive, and control phone calls with the Vonage Voice API: outbound
  (POST /v1/calls), inbound via linked numbers, in-call control (transfer,
  hangup, mute), machine detection, recording. Use for "make a call", "outbound
  call", "IVR". Call-flow logic lives in NCCOs (vonage-voice-ncco).
---

## Overview

The Voice API lives at `https://api.nexmo.com/v1/calls` and is **JWT-only** — there is no API-key/secret mode (see `vonage-auth`). Everything hangs off a Vonage Application with the `voice` capability (`vonage-application-setup`):

- **Outbound:** `POST /v1/calls` with the call flow supplied as an inline `ncco` array or an `answer_url` that returns one.
- **Inbound:** link a Vonage number to the Application; incoming calls hit the Application's `answer_url`, which returns an NCCO. Events stream to `event_url` for the call's life.
- **Control:** a live call leg (`uuid`) can be transferred, hung up, muted, earmuffed, or fed TTS/audio/DTMF via `PUT` endpoints.

A call **leg** has a `uuid`; the **conversation** it belongs to has a `conversation_uuid` (`CON-…`). In-call control endpoints take the *leg* uuid.

> Do not "upgrade" to `POST /v2/calls` — v2 is beta and only creates IP calls. v1 is the production API.

---

## Prerequisites

- Application with `voice` capability, its private key, and a linked Vonage number (`vonage-application-setup`, `vonage-numbers`)
- SDK: `npm install @vonage/server-sdk` / `pip install vonage`
- Public HTTPS webhook endpoints for `answer_url`/`event_url` (ngrok for dev — `vonage-webhook-security`)

---

## Quickstart — outbound TTS call

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');

const vonage = new Vonage({
  applicationId: process.env.VONAGE_APPLICATION_ID,
  privateKey: process.env.VONAGE_PRIVATE_KEY_PATH,
});

const resp = await vonage.voice.createOutboundCall({
  to: [{ type: 'phone', number: '447700900001' }],
  from: { type: 'phone', number: process.env.VONAGE_VIRTUAL_NUMBER },
  ncco: [{ action: 'talk', text: 'Hello, this is a call from Vonage.' }],
});
console.log(resp.uuid, resp.status); // e.g. "started"
```

**Python**
```python
import os
from vonage import Vonage, Auth
from vonage_voice import CreateCallRequest, Phone, ToPhone

client = Vonage(Auth(
    application_id=os.environ["VONAGE_APPLICATION_ID"],
    private_key=os.environ["VONAGE_PRIVATE_KEY_PATH"],
))

response = client.voice.create_call(CreateCallRequest(
    to=[ToPhone(number="447700900001")],
    from_=Phone(number=os.environ["VONAGE_VIRTUAL_NUMBER"]),
    ncco=[{"action": "talk", "text": "Hello, this is a call from Vonage."}],
))
print(response.uuid)
```

**curl**
```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)

curl -X POST https://api.nexmo.com/v1/calls \
  -H "Authorization: Bearer $JWT" \
  -H 'Content-Type: application/json' \
  -d '{
    "to":   [{"type": "phone", "number": "447700900001"}],
    "from": {"type": "phone", "number": "'$VONAGE_VIRTUAL_NUMBER'"},
    "ncco": [{"action": "talk", "text": "Hello, this is a call from Vonage."}]
  }'
```

Response `201`: `{"uuid": "...", "status": "started", "direction": "outbound", "conversation_uuid": "CON-..."}`.

---

## Key Patterns

### Choose `ncco` vs `answer_url`

- **Inline `ncco`** — static flows (announcements, simple OTP calls). No web server needed.
- **`answer_url`** (array of one URL, `answer_method` GET by default) — dynamic flows; Vonage fetches the NCCO when the callee answers, so you can branch on webhook parameters (`to`, `from`, `uuid`).

### Create-call options that matter

| Field | Default | Notes |
|-------|---------|-------|
| `from` | — | A Vonage number you own — or `random_from_number: true` (mutually exclusive) |
| `ringing_timer` | 60 s (1–120) | How long to ring |
| `length_timer` | **7200 s** (1–86400) | Calls hang up after 2 h unless you raise this |
| `machine_detection` | — | `continue` (you get a `human`/`machine` event) or `hangup` |
| `advanced_machine_detection` | — | `{behavior, mode: default\|detect\|detect_beep, beep_timeout: 30–120}` — leave voicemail after the beep with `detect_beep` |
| `event_url` / `event_method` | app config | Per-call event webhook override |

### Handle inbound calls

Link the number (`vonage apps numbers link <APP_ID> <MSISDN>`), then serve the answer webhook:

```javascript
app.get('/answer', (req, res) => {
  const { from, to, uuid, conversation_uuid, region_url } = req.query;
  res.json([
    { action: 'talk', text: `Welcome. You are calling from ${from.split('').join(' ')}.` },
  ]);
});

app.post('/event', (req, res) => {
  console.log(req.body.status, req.body.uuid);
  res.status(200).end();
});
```

### Call lifecycle events (to `event_url`)

`started` → `ringing` → `answered` → `completed`, with failure branches `busy`, `cancelled`, `unanswered` (detail: `timeout`/`unavailable`), `rejected` (detail: `invalid_number`/`restricted`/`declined`), `failed` (detail: `cannot_route`/`number_out_of_service`/`internal_error`), `timeout`, `disconnected`, and machine-detection results `human`/`machine`. `completed` carries `duration`, `rate`, `price`, `start_time`/`end_time`, `disconnected_by`. Failure events include `sip_code`.

### Control a live call

```bash
# Transfer to a new flow
curl -X PUT https://api.nexmo.com/v1/calls/$UUID \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"action": "transfer", "destination": {"type": "ncco", "url": ["https://example.com/new-ncco.json"]}}'

# Also: {"action": "hangup" | "mute" | "unmute" | "earmuff" | "unearmuff"}
```

Earmuff = participant can't *hear* (but can be heard); mute = can't be *heard*. Node: `transferCallWithURL`, `earmuffCall`, `playTTS`; Python: `transfer_call_ncco`, `hangup`, `mute`, `play_tts_into_call`, etc.

Play media into a live call: `PUT /v1/calls/{uuid}/talk` (`{"text", "language", "style"}`), `/stream` (`{"stream_url": ["…mp3"]}`), `/dtmf` (`{"digits": "1234"}`); `DELETE` on `/talk`/`/stream` stops playback.

### Recording

Record via the `record` NCCO action or `record: true` on a `conversation` (see `vonage-voice-ncco`). When done, your `eventUrl` receives `recording_url` (`https://api.nexmo.com/v1/files/<uuid>`). **Download it with a JWT from the same application** — recordings are deleted after **30 days**. Formats: MP3 (default), WAV, OGG; `split: "conversation"` for stereo (caller left / callee right), up to 32 channels. Optional paid transcription with sentiment analysis.

### Regions

Regional hosts: `api-us`, `api-eu`, `api-ap` (`.vonage.com`, plus `-3`/`-4` variants for specific DCs). `api.nexmo.com` lands in Virginia. Inbound region is set on the Application (voice capability `region`); **use the `region_url` from the answer webhook for in-call control** of that call. Calls from different geo regions cannot be merged into one conversation.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 | Bad JWT — classically a mismatched `application_id`/private key after key regeneration | Re-mint with the right pair; see `vonage-auth` |
| 429 | > 3 call creations/sec or > 15 REST req/sec | Queue and pace call creation |
| Call drops ~2 h in | Default `length_timer` 7200 | Raise `length_timer` |
| "Syntax error in NCCO" event | Invalid NCCO returned | Validate the JSON array — see `vonage-voice-ncco` |
| Answer webhook never fires (inbound) | Number not linked to the application | `vonage apps numbers link` |
| Webhook timeouts | Vonage requires TCP connect ≤ 3 s, response ≤ 5 s; then retries ×2 and falls back to `fallback_answer_url` | Make answer handlers fast and static-ish |

Errors are RFC 7807 `application/problem+json`.

---

## CANNOT

- **Cannot authenticate with API key + secret** — Voice is JWT-only.
- **Cannot use an arbitrary `from` number** — a Vonage number you own, or `random_from_number`.
- **Cannot retrieve recordings after 30 days** or without a JWT from the recording application.
- **Cannot exceed 3 new calls/second** (REST + `connect` combined).
- **Cannot merge calls established in different geographic regions.**
- **Cannot use the removed `pay` NCCO action, the legacy TTS API (`api.nexmo.com/tts/json`), or `voice_name`** — see `vonage-legacy-migration`.
- **Cannot manage v2-created calls outside v1** — and v2 is beta/IP-only; stay on v1.

---

## Next Steps

- **Call flow actions (talk, input, connect, conference…):** `vonage-voice-ncco`
- **AI voice agents over WebSocket audio:** `vonage-voice-websockets`
- **Application + number wiring:** `vonage-application-setup`, `vonage-numbers`
- **Webhook validation and hardening:** `vonage-webhook-security`
- **Call records for billing/reconciliation:** `vonage-reports`

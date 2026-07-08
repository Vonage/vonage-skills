---
name: vonage-voice-ncco
description: >
  NCCO (Call Control Object) reference for the Vonage Voice API — the JSON
  arrays defining a call's flow. Actions (talk, stream, input, record, connect,
  conversation), TTS voices/SSML, speech recognition (ASR). Use for IVRs,
  voicemail, conferences, TTS/DTMF/speech menus. NCCOs are JSON, not XML.
---

## Overview

An **NCCO** is a JSON **array of action objects executed in order**, returned by your `answer_url` (or passed inline as `ncco` on call creation — `vonage-voice-calls`). Some actions block until finished (`talk` without `bargeIn`), others run async (`record` without end conditions).

Current actions: **`talk`, `stream`, `input`, `record`, `connect`, `conversation`, `notify`**. The `pay` action was **removed** from the API — never emit it.

```json
[
  { "action": "talk", "text": "Welcome to Acme support." },
  { "action": "input", "type": ["dtmf"], "dtmf": { "maxDigits": 1 },
    "eventUrl": ["https://example.com/menu"] }
]
```

---

## Action Reference

### talk — text-to-speech

| Param | Default | Notes |
|-------|---------|-------|
| `text` | — | Supports SSML (not every style) |
| `language` | `en-US` | BCP-47; 80+ languages |
| `style` | — | Integer voice-style ID per language (per-language tables in the TTS docs) |
| `premium` | false | AI-enhanced voices (chargeable) |
| `bargeIn` | false | Let caller interrupt with input |
| `loop` | 1 | 0 = repeat forever |
| `level` | 0 | Volume −1…1 |

Premier (beta) generative voices use `provider`/`providerOptions` instead of language/style:
```json
{ "action": "talk", "text": "Thanks for calling.",
  "provider": "google",
  "providerOptions": { "name": "en-US-Chirp3-HD-Charon", "language_code": "en-US" } }
```
`voice_name` is deprecated — use `language` + `style`.

### stream — play an audio file

```json
{ "action": "stream", "streamUrl": ["https://example.com/hold-music.mp3"], "loop": 1, "bargeIn": false, "level": 0 }
```

### input — DTMF and/or speech (ASR)

```json
{ "action": "input", "type": ["dtmf", "speech"],
  "dtmf":   { "maxDigits": 1, "timeOut": 3, "submitOnHash": false },
  "speech": { "context": ["sales", "support"], "endOnSilence": 2.0, "language": "en-US" },
  "eventUrl": ["https://example.com/menu"] }
```

- **dtmf:** `timeOut` (3, ≤10), `maxDigits` (4, ≤20), `submitOnHash` (false)
- **speech:** `endOnSilence` (2.0 s, 0.4–10), `startTimeout` (10 s, 1–60), `maxDuration` (60 s max), `sensitivity` (90, 10–100), `context` (hint phrases — dramatically improves menus), `saveAudio` (false; adds `recording_url` to the result), `uuid` (which leg to listen to), `language` (100+), optional `provider: "google"` + `providerOptions` (models: `latest_long`, `latest_short`, `phone_call`, `telephony`, `command_and_search`, …). ASR is chargeable and **single-utterance** — for continuous conversation use WebSockets (`vonage-voice-websockets`).

Result POSTed to `eventUrl` — respond with the **next NCCO**:
```json
{ "dtmf": { "digits": "1", "timed_out": false },
  "speech": { "timeout_reason": "end_on_silence_timeout",
              "results": [{ "text": "sales", "confidence": "0.94" }] } }
```

### record

```json
{ "action": "record", "format": "mp3", "endOnKey": "#", "beepStart": true,
  "eventUrl": ["https://example.com/recordings"] }
```

`format` mp3 (default) | wav | ogg; `split: "conversation"` (stereo) + `channels` (≤32); `endOnSilence` (3–10 s), `endOnKey`, `timeOut`; optional `transcription` (paid: `{language, eventUrl, sentimentAnalysis}`, ≤2 h). With end conditions the action is synchronous (webhook, then next action); without them it records until the call ends. Download `recording_url` with an application JWT within 30 days (`vonage-voice-calls`).

### connect — bridge the call to another endpoint

```json
{ "action": "connect", "from": "447700900000", "eventType": "synchronous",
  "timeout": 20, "eventUrl": ["https://example.com/connect-events"],
  "endpoint": [{ "type": "phone", "number": "447700900001" }] }
```

One endpoint per connect. Options: `machineDetection`/`advancedMachineDetection`, `limit` (≤7200 s), `ringbackTone`, `randomFromNumber`.

| Endpoint `type` | Fields | Use |
|-----------------|--------|-----|
| `phone` | `number`, `dtmfAnswer`, `onAnswer {url, ringbackTone}`, `shaken` | PSTN forwarding |
| `app` | `user` | Ring a Client SDK user in your web/mobile app |
| `websocket` | `uri` (wss), `content-type` (`audio/l16;rate=16000`…), `headers` | AI agents / audio processing — `vonage-voice-websockets` |
| `sip` | `uri` (or `user`+`domain`), `headers` (X-…), `standardHeaders` (User-to-User) | SIP trunks/PBX — full inbound/outbound SIP in `vonage-sip` |
| `vbc` | `extension` | Vonage Business Communications extension |

### conversation — conference rooms

```json
{ "action": "conversation", "name": "support-room-42",
  "startOnEnter": true, "endOnExit": false, "record": true,
  "musicOnHoldUrl": ["https://example.com/hold.mp3"] }
```

Every leg that executes a `conversation` with the same `name` joins the same room. Moderation pattern: participants get `startOnEnter: false` (hear hold music until the moderator arrives); the moderator gets `startOnEnter: true, endOnExit: true`. `canSpeak`/`canHear` (arrays of leg UUIDs) build selective audio paths — including feeding only chosen legs to a websocket. `mute` mutes the leg on entry.

### notify — mid-flow callback

```json
{ "action": "notify", "payload": { "checkpoint": "menu-done" },
  "eventUrl": ["https://example.com/notify"] }
```

POSTs your payload when reached; your response may return a new NCCO to replace the rest of the flow.

---

## Webhook Contract

- **Answer webhook** (GET by default): query params `to`, `from` (absent for app callers; then `from_user`), `uuid`, `conversation_uuid`, `endpoint_type`, `region_url`, `custom_data`, `SipHeader_*`. **Respond with an NCCO array**, `Content-Type: application/json`.
- **Event webhook** (POST default): statuses per `vonage-voice-calls`; also `input` results, `recording_url` payloads, transfer events, and error events (`"reason": "Syntax error in NCCO…"`).
- **Failure handling:** NCCO-needing webhooks get 2 retries, then 2 tries at `fallback_answer_url`, then the call is terminated (answer phase). Budgets: TCP connect ≤ 3 s, response ≤ 5 s — keep answer handlers fast.
- Voice supports **signed callbacks** (`signed_callbacks: true` on the application) — validate per `vonage-webhook-security`.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| "Syntax error in NCCO" event + hangup | Not an array, bad action name, wrong value type | NCCO must be a JSON **array**; check enums/defaults above |
| `talk` ignored mid-flow | Previous blocking action never ends | Add end conditions (`endOnSilence`, `timeOut`, `maxDigits`) |
| Speech results empty | Wrong `language`, low `sensitivity` fit, no `context` hints | Set language; add context phrases; tune `endOnSilence` |
| Connect never rings | `from` not a Vonage number; endpoint schema wrong | Use an owned number; one endpoint object in the array |
| Flow replaced unexpectedly | Your `input`/`notify` `eventUrl` handler returned an NCCO | Return an empty 200 body unless you intend to supply the next NCCO |

---

## CANNOT

- **Cannot emit XML** — NCCOs are JSON arrays. (Agents sometimes produce XML markup from other platforms' habits; Vonage has no XML call language.)
- **Cannot use `pay`** — removed from the API.
- **Cannot put multiple endpoints in one `connect`.**
- **Cannot do continuous streaming ASR with `input`** — single utterance only; use `vonage-voice-websockets`.
- **Cannot exceed 20 DTMF digits, 60 s speech `maxDuration`, or 32 record channels.**
- **Cannot serve the answer webhook slowly** — >3 s connect / >5 s response triggers retries/fallback and can kill the call.

---

## Next Steps

- **Create/control the calls that run these NCCOs:** `vonage-voice-calls`
- **WebSocket audio for AI voice agents:** `vonage-voice-websockets`
- **Webhook signing + local tunnels:** `vonage-webhook-security`
- **Configure `answer_url`/`event_url`:** `vonage-application-setup`

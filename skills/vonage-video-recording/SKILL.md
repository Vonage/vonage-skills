---
name: vonage-video-recording
description: >
  Recording and media output for the Vonage Video API: archives (composed MP4 or
  per-stream), S3/Azure storage, live broadcasts (HLS/RTMP), Audio Connector
  (WebSocket audio out — the AI hook). Use for "record a video session",
  "archive", "live stream to RTMP", "pipe call audio to my AI". ROUTED only.
---

## Overview

Everything here runs on the Vonage Media Router, so it **requires a routed session** (`p2p.preference=disabled` at creation — `vonage-video-sessions`). All REST calls: host `https://video.api.vonage.com`, paths under `/v2/project/:application_id/…`, `Authorization: Bearer <JWT>` (`vonage-auth`).

| Feature | What it produces | Endpoint root |
|---------|-----------------|---------------|
| **Archive** | MP4 (composed) or per-stream ZIP (individual) | `…/archive` |
| **Broadcast** | HLS URL and/or RTMP pushes | `…/broadcast` |
| **Live Captions** | Real-time captions to subscribed clients | `…/captions`* |
| **Experience Composer** | A rendered web page published as a stream | `…/render` |
| **Audio Connector** | Session audio to your WebSocket (PCM or base64/JSON) | `…/connect` |
| **SIP Interconnect** | A SIP endpoint as a session participant | `…/dial` |

\* Captions start/stop paths follow the `POST …/captions` / `POST …/captions/:captionsId/stop` shape — confirm exact paths against the current API reference before hardcoding.

---

## Prerequisites

- A **routed** session (`vonage-video-sessions`) — none of these features work on relayed sessions
- Application with the Video capability + private key for JWTs (`vonage-application-setup`, `vonage-auth`)
- For production archiving: an S3 or Azure storage target configured on the application
- Callback URLs configured on the Video capability for archive/broadcast/render/captions status events

---

## Key Patterns

### Archives (recording)

**Start / stop / manage:**
```bash
# Start a composed archive
curl -X POST "https://video.api.vonage.com/v2/project/$APP_ID/archive" \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"sessionId": "'$SESSION_ID'", "name": "support-call-42", "resolution": "1280x720"}'

# Stop
curl -X POST "https://video.api.vonage.com/v2/project/$APP_ID/archive/$ARCHIVE_ID/stop" \
  -H "Authorization: Bearer $JWT"
```

Node: `vonage.video.startArchive(sessionId, opts)` / `stopArchive(archiveId)` / `searchArchives(...)` (note: the legacy method names `listArchives`, `setArchiveLayout` were renamed — `vonage-legacy-migration`). Python: `client.video.*` equivalents.

- **Composed** (default): one MP4 (H.264/AAC), up to 16 video + 50 audio streams, resolutions from 640x480 to 1920x1080 (portrait variants too), layouts `bestFit` / `pip` / `custom` (CSS), changeable live via `PUT …/archive/:id/layout`.
- **Individual** (`outputMode: "individual"`): ZIP of per-stream files + JSON manifest (up to 50 streams) — for your own post-production.
- **Durations:** max 4 h of recorded streaming (12 h wall clock including pauses); auto-timeout on inactivity.
- **Automatic:** create the session with `archiveMode=always` — archives start with the first client and roll every 4 h.
- **Manual stream selection:** `streamMode: "manual"` + `PATCH …/archive/:id/streams` to add/remove streams.

**Storage:** configure an upload target — Amazon S3 (or S3-compatible incl. GCS interop) or Azure — on the application. Without (or on upload failure), the **Vonage fallback keeps archives only 72 hours**, with pre-signed download URLs that expire after 10 minutes. Production = configure S3/Azure, treat fallback as a safety net.

**Lifecycle** (to your archive-status callback): `started` → (`paused`) → `stopped` → `uploaded`/`available` → `expired`, or `failed`; `streamAdded`/`streamRemoved` in manual mode.

### Broadcasts (HLS / RTMP)

```bash
curl -X POST "https://video.api.vonage.com/v2/project/$APP_ID/broadcast" \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{
    "sessionId": "'$SESSION_ID'",
    "layout": { "type": "bestFit" },
    "outputs": {
      "hls": { "lowLatency": true },
      "rtmp": [{ "serverUrl": "rtmp://a.rtmp.youtube.com/live2", "streamName": "xxxx" }]
    },
    "resolution": "1280x720",
    "maxDuration": 7200
  }'
```

Composes up to 16 video / 50 audio streams. HLS latency ~15–20 s (less with `lowLatency`, `dvr` available); RTMP ~5 s + provider. HLS viewers effectively unlimited — for up to 15,000 *interactive* participants see the interactive-broadcast guide instead. Auto-stops 60 s after the last client leaves or at `maxDuration` (≤10 h). Broadcast status callbacks require signed callbacks to be enabled on the application.

### Live Captions

Start via REST with `{sessionId, token, languageCode: "en-US", partialCaptions: true, maxDuration, statusCallbackUrl}` (45 languages; ≤50 audio streams; ≤4 h). Publishers opt in with `publishCaptions: true`; subscribers call `subscribeToCaptions(true)` and receive `captionReceived` events (Web SDK: `{caption, streamId, isFinal}`; some wrappers expose `text`). (Node SDK helpers: `enableCaptions`/`disableCaptions` — confirm the REST path shape before hardcoding.) Enabled by default, usage-billed.

### Experience Composer

A cloud headless browser that **captures any public web page and publishes it into the session as a stream** — the way to get pixel-perfect custom layouts into archives/broadcasts, or to cascade one session into others:

```bash
curl -X POST "https://video.api.vonage.com/v2/project/$APP_ID/render" \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com/room/42?layout=tv", "sessionId": "'$SESSION_ID'",
       "token": "'$TOKEN'", "resolution": "1280x720", "properties": {"name": "Composed view"}}'
```

Stop with `DELETE …/render/:render_id`. Status callbacks: `started`/`stopped`/`failed` + `reason`. No GPU in the renderer — keep pages light.

### Audio Connector (the AI hook)

Streams session audio to **your WebSocket server** — transcription, translation, sentiment, voice AI:

```bash
curl -X POST "https://video.api.vonage.com/v2/project/$APP_ID/connect" \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{
    "sessionId": "'$SESSION_ID'",
    "token": "'$TOKEN'",
    "websocket": {
      "uri": "wss://example.com/socket",
      "headers": { "session": "42" },
      "audioRate": 16000
    }
  }'
```

- Audio: linear **PCM16**, 50 frames/s (320/640/960 bytes at 8/16/24 kHz; default 16000).
- `websocket.streams`: subset of stream IDs (omit = mixed/all, ≤50 audio streams).
- `audioTransport`: binary PCM (default) or **JSON/base64 mode** — built for realtime AI APIs that speak base64 audio JSON (e.g. OpenAI Realtime).
- `bidirectional: true` publishes your returned audio back into the session (voice-bot participant).
- Your socket must accept the connection within 6 s; max 6 h. Returns `{id, connectionId}`.

The phone-call equivalent is `vonage-voice-websockets` — same architecture, different API.

### SIP Interconnect

`POST …/dial` with `{sessionId, token, sip: {uri: "sip:ops@pbx.example.com;transport=tls", auth: {...}, secure: true, video: false, observeForceMute: true}}` — dials a SIP endpoint in as a participant (mixed session audio; optional 480p composed video). Ends on SIP BYE, force-disconnect of its `connectionId`, 5 min of inactivity, or 6 h. DTMF via the play-dtmf endpoints.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Archive/broadcast start rejected | Relayed session | Recreate the session routed — not switchable |
| Archive `failed` → nothing retrievable | No storage target and fallback disabled/expired (72 h) | Configure S3/Azure; download promptly |
| Download URL stopped working | Pre-signed fallback URLs expire in 10 min | Re-fetch the archive object for a fresh URL |
| Broadcast callbacks silent | Signed callbacks not enabled | Enable the signature secret on the application |
| Audio Connector never connects | Socket unreachable / >6 s to accept | Public `wss://`, fast accept |
| Only some streams recorded | `streamMode: manual` without PATCHing streams | Add streams or use auto mode |

---

## CANNOT

- **Cannot use any of this on relayed sessions** — routed only, decided at session creation.
- **Cannot compose more than 16 video / 50 audio streams** into an archive or broadcast.
- **Cannot record more than 4 h per archive** (auto-archiving rolls files every 4 h).
- **Cannot rely on Vonage storage** — 72-hour fallback with 10-minute download URLs; bring S3/Azure.
- **Cannot run Audio Connector or a SIP leg longer than 6 hours.**
- **Cannot give Experience Composer a page behind auth** — it captures publicly reachable URLs.

---

## Next Steps

- **Sessions, tokens, clients:** `vonage-video-sessions`
- **Configure video webhooks + signed callbacks:** `vonage-application-setup`, `vonage-webhook-security`
- **Phone-call audio streaming (same AI pattern):** `vonage-voice-websockets`
- **Usage records:** `vonage-reports`

---
name: vonage-video-sessions
description: >
  Real-time video with the Vonage Video API (unified platform, successor to
  OpenTok/TokBox): sessions, client tokens (role JWTs), routed vs relayed media.
  Use for "video call", "WebRTC", "OpenTok", "TokBox", "generate a video token".
  Legacy apiKey code -> video.api.vonage.com + JWT.
---

## Overview

The Vonage Video API hosts multi-party WebRTC **sessions** ("rooms") in the Vonage cloud. Your **server** creates sessions and mints **client tokens**; your **clients** (browser/mobile SDKs) connect with those tokens, publish their streams, and subscribe to others'.

**This is the unified platform** — the OpenTok platform integrated into Vonage:

| | Legacy OpenTok | Unified Vonage Video (use this) |
|---|---|---|
| Credentials | Project API key + secret | **Application ID + private key** (`vonage-application-setup`) |
| REST | `api.opentok.com`, `X-OPENTOK-AUTH` | **`https://video.api.vonage.com`**, `Authorization: Bearer <JWT>` |
| Tokens | `T1==…` HMAC strings via `generateToken` | **RS256 JWTs** via `generateClientToken` |
| Web SDK | `@opentok/client` | **`@vonage/client-sdk-video`** (still exposes global `OT`) |
| Client init | `OT.initSession(apiKey, sessionId)` | `OT.initSession(applicationId, sessionId)` |
| Dashboard | tokbox.com portal | Vonage dashboard (Video capability on the Application) |

tokbox.com docs still rank high in search results — they describe the legacy environment. Current docs: developer.vonage.com/en/video. Full trap list: `vonage-legacy-migration`.

**Media mode is a create-time decision:** `routed` (through Vonage's Media Router — **required** for archiving, broadcast, SIP, captions, Experience Composer, Audio Connector, and force-mute) vs `relayed` (attempted peer-to-peer, lower latency for small calls). REST parameter: `p2p.preference=disabled` (= routed, default) / `enabled`.

---

## Prerequisites

- Vonage Application with the **Video capability** enabled, plus its private key (`vonage-application-setup`)
- Server SDK: `npm install @vonage/server-sdk` / `pip install vonage`
- Web client: `npm install @vonage/client-sdk-video`

---

## Quickstart

### Server: create a session + token

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');
const { MediaMode } = require('@vonage/video');

const vonage = new Vonage({
  applicationId: process.env.VONAGE_APPLICATION_ID,
  privateKey: process.env.VONAGE_PRIVATE_KEY_PATH,
});

const session = await vonage.video.createSession({ mediaMode: MediaMode.ROUTED });
const token = await vonage.video.generateClientToken(session.sessionId);
// hand { applicationId, sessionId, token } to the client
```

**Python**
```python
import os
from vonage import Vonage, Auth
from vonage_video.models import SessionOptions, TokenOptions

client = Vonage(Auth(
    application_id=os.environ["VONAGE_APPLICATION_ID"],
    private_key=os.environ["VONAGE_PRIVATE_KEY_PATH"],
))

session = client.video.create_session(SessionOptions(media_mode="routed"))
token = client.video.generate_client_token(TokenOptions(
    session_id=session.session_id, role="publisher"))
```

**curl**
```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)

curl -X POST https://video.api.vonage.com/session/create \
  -H "Authorization: Bearer $JWT" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Accept: application/json" \
  -d "archiveMode=manual&p2p.preference=disabled"
# → [{"session_id": "...", "application_id": "...", ...}]   (note: a JSON ARRAY)
```

### Client: join, publish, subscribe (browser)

Install `@vonage/client-sdk-video` (or include its `dist/js/opentok.min.js`); the SDK provides the `OT` global:

```javascript
const session = OT.initSession(applicationId, sessionId);  // applicationId, NOT an apiKey

session.on('streamCreated', (event) => {
  session.subscribe(event.stream);
});

session.connect(token, (error) => {
  if (error) return console.error(error.name, error.message);
  const publisher = OT.initPublisher();   // camera + mic
  session.publish(publisher);
});
```

Native SDKs follow the same pattern: Android `com.vonage:client-sdk-video`, iOS SPM `VonageClientSDKVideo`, React Native `@vonage/client-sdk-video-react-native`. (No official Flutter SDK.)

---

## Key Patterns

### Client tokens: roles, expiry, metadata

A client token is a JWT signed with your application's private key, claims including `sub: "video"`, `scope: "session.connect"`, `session_id`, `role`, optional `data` and `initial_layout_class_list`:

| Role | Can |
|------|-----|
| `subscriber` | Receive streams only |
| `publisher` | Publish + subscribe (default) |
| `publisheronly` | Publish, but not subscribe to other clients' streams |
| `moderator` | Everything + force mute / disconnect |

Default expiry **24 hours**, maximum **30 days**. `data` (≤1000 chars) attaches connection metadata visible to other participants — never put secrets/PII there. Generate per-user tokens server-side at join time; never mint tokens in the browser (that requires shipping your private key).

### Server-side session control (REST, Bearer JWT)

All under `/v2/project/:application_id/…` (the path says `project` but takes your **application ID**):

- Streams: `GET …/session/:session_id/stream[/:stream_id]`, layout classes via `PUT …/stream`
- Connections: `GET …/session/:session_id/connection`
- **Moderation:** force-disconnect `DELETE …/connection/:connection_id`; force-mute one stream `POST …/stream/:stream_id/mute`; mute all `POST …/session/:session_id/mute` (with `excludedStreamIds`)
- **Signaling** (chat/cues, works in routed *and* relayed): `POST …/session/:session_id/signal` (everyone) or `…/connection/:connection_id/signal` (one) with `{type, data}` — historically `type` is a short restricted-charset string (≤128 bytes) and `data` up to 8 KB (confirm the current limits in the signaling guide); per-sender ordering preserved, delivery not strictly guaranteed. Clients: `session.signal(...)` + `signal` events.

### Session monitoring webhooks

Enable callbacks on the Application's Video capability (dashboard): `sessionCreated/Destroyed`, `connectionCreated/Destroyed`, `streamCreated/Destroyed` — the server-side source of truth for presence/billing. Enable **signed callbacks** (HS256 JWT in the Authorization header, secret 1–50 chars; traffic from 216.147.0.0/18); config changes take up to ~30 min to apply. Validate per `vonage-webhook-security`.

### Scale limits

Per Vonage's support docs: hard limit **3,000 simultaneously connected clients** (and 3,000 streams) per session; **interactive broadcast sessions** raise that to 15,000. Practical fully-meshed publish/subscribe ceiling is ~55 participants (device decode limits) — beyond that, design with selective subscription or broadcasts (`vonage-video-recording`). Optional `location` (an IP address) hints media-server placement; otherwise the first client's location decides.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 on REST | Basic auth attempted, or JWT from the wrong application | Video is JWT-only; `application_id` must match the app owning the session |
| Client connect fails with auth error | Token minted for a different session/application, or expired | Regenerate; check `session_id` claim |
| `OT.initSession` fails oddly | Passing a legacy numeric API key | First arg is the application UUID |
| Archive/broadcast/captions call rejected | Session is relayed | Recreate session routed (`p2p.preference=disabled`) — cannot be changed later |
| "Connection limit exceeded" | >3,000 clients | Interactive broadcast mode / rearchitect |
| Token string truncated in your DB | Assuming legacy `T1==` token length | Unified tokens are JWTs — longer; widen the column |

---

## CANNOT

- **Cannot use API key + secret** — unified Video is Application + JWT only. Code with `apiKey`/`apiSecret`/`X-OPENTOK-AUTH`/`api.opentok.com` is legacy (`vonage-legacy-migration`).
- **Cannot change media mode after creation** — routed vs relayed is fixed per session.
- **Cannot archive/broadcast/SIP/caption/force-mute a relayed session.**
- **Cannot mint client tokens in the browser** without exposing your private key.
- **Cannot exceed 3,000 connections per session** (15,000 for interactive broadcast sessions).
- **Cannot put >1000 chars (or anything sensitive) in token `data`.**
- **Cannot use the `opentok` npm package or `@opentok/client` for the unified environment.**

---

## Next Steps

- **Record, broadcast, captions, Experience Composer, Audio Connector (AI):** `vonage-video-recording`
- **Application + Video capability setup:** `vonage-application-setup`
- **JWT mechanics:** `vonage-auth`
- **Webhook validation:** `vonage-webhook-security`
- **Migrating OpenTok code:** `vonage-legacy-migration`

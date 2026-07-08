---
name: vonage-voice-websockets
description: >
  Stream live phone-call audio over WebSockets with the Vonage Voice API — the
  core primitive for AI voice agents and voice bots. Covers the connect-to-
  websocket NCCO, the audio wire protocol, and barge-in. Use for "AI voice
  agent", "voice bot", "connect a call to my LLM", "barge-in".
---

## Overview

The `connect` NCCO action with a `websocket` endpoint bridges a phone call's audio to your server in real time — **Vonage is the WebSocket client; your server is the WebSocket server.** Your code sits between the caller and anything you like: ASR → LLM → TTS pipelines, realtime speech-to-speech models, recording/analysis systems.

```json
[
  { "action": "talk", "text": "Connecting you to our assistant." },
  { "action": "connect",
    "endpoint": [{
      "type": "websocket",
      "uri": "wss://example.com/socket",
      "content-type": "audio/l16;rate=16000",
      "headers": { "caller": "447700900001", "session": "abc123" }
    }] }
]
```

Audio is **raw 16-bit linear PCM (L16)**, both directions, at the rate set by `content-type`: `audio/l16;rate=8000`, `rate=16000` (recommended for speech recognition), or `rate=24000`.

---

## Prerequisites

- Working Voice setup: application, linked number, answer webhook (`vonage-voice-calls`, `vonage-application-setup`)
- A WebSocket server reachable via **`wss://`** (TLS) in production; ngrok works for dev
- Your AI stack (ASR/TTS or a realtime speech model) consuming/producing PCM at the negotiated rate

---

## The Wire Protocol

Once the call connects, your server receives:

1. **First message — text (JSON):**
   ```json
   { "event": "websocket:connected", "content-type": "audio/l16;rate=16000",
     "caller": "447700900001", "session": "abc123" }
   ```
   Your NCCO `headers` properties are merged into this message — use them to pass caller/session context to the bot.
2. **Then binary messages:** raw PCM frames from the call, each ~20 ms of audio, continuously.

To **play audio to the caller**, send binary PCM frames (same format/rate). Vonage buffers what you send and plays it in order — the buffer holds 3072 packets (~60 s of audio).

**Control messages (text, JSON) you can send:**

| You send | Vonage replies / effect |
|----------|------------------------|
| `{"action": "clear"}` | Flushes the playback buffer; ack `{"event": "websocket:cleared"}` — **this is barge-in** |
| `{"action": "notify", "payload": {...}}` between audio chunks | `{"event": "websocket:notify", "payload": {...}}` arrives when the audio queued *before* it finishes playing — playback-position markers |

**Events Vonage sends you:**

| Event | Meaning |
|-------|---------|
| `websocket:connected` | Handshake (first message) |
| `websocket:cleared` | Buffer flush completed |
| `websocket:notify` | Your marker's audio finished playing |
| `websocket:dtmf` | Caller pressed a key: `{"event": "websocket:dtmf", "digit": "5", "duration": 260}` |

---

## Quickstart — minimal echo server

**Node.js (`ws`)**
```javascript
const { WebSocketServer } = require('ws');
const wss = new WebSocketServer({ port: 3000 });

wss.on('connection', (ws) => {
  ws.on('message', (data, isBinary) => {
    if (!isBinary) {
      const msg = JSON.parse(data.toString());
      console.log('event:', msg.event, msg);
      return;
    }
    ws.send(data);   // binary PCM frame in → echo back out (you hear yourself)
  });
});
```

**Python (`websockets`)**
```python
import asyncio, json, websockets

async def handler(ws):
    async for message in ws:
        if isinstance(message, str):
            print("event:", json.loads(message))
        else:
            await ws.send(message)   # echo PCM back to the caller

asyncio.run(websockets.serve(handler, "0.0.0.0", 3000).wait_closed())
```

Point the NCCO at `wss://<your-tunnel>/socket`, call your number, talk, hear yourself.

---

## Key Patterns

### The AI voice agent loop

```
caller audio  ── binary frames ──▶  your server ──▶ streaming ASR ──▶ LLM
caller ears   ◀── binary frames ──  your server ◀── streaming TTS ◀──┘
```

- Feed inbound frames to a streaming ASR (or a realtime speech-to-speech model that takes 16 kHz PCM directly).
- Stream TTS output back as PCM frames as soon as synthesis starts — don't wait for full utterances.
- **Barge-in:** when ASR detects the caller speaking during playback, send `{"action": "clear"}` to cut the bot off mid-sentence, then process the new utterance. Without this the bot talks over users for up to 60 s of buffered audio.
- **Turn tracking:** send `{"action": "notify", "payload": {"utterance_id": N}}` after each response's audio; the `websocket:notify` echo tells you exactly when the bot finished speaking — the correct moment to re-open the mic / update state.
- **DTMF as an escape hatch:** `websocket:dtmf` events let users press 0 for a human even mid-conversation.

### Greeting before connecting

Put a `talk` action before `connect` (as in the Overview NCCO) so callers hear something during model cold-start.

### Multi-party and coaching scenarios

A websocket leg can join a `conversation` (conference) instead of a direct connect. Use `canHear`/`canSpeak` arrays of leg UUIDs on the conversation action to control routing — e.g. the websocket hears everyone but speaks to nobody (silent transcription), or speaks only to the agent leg (whisper coaching). See `vonage-voice-ncco`.

### Handling disconnects

If your socket closes unexpectedly, watch the call's event webhook for the leg ending and decide: reconnect via transfer (`PUT /v1/calls/{uuid}` with a fresh connect NCCO), forward to a human, or hang up gracefully. Design the bot server stateless enough to resume from your own session store keyed by the `headers` you passed.

### Audio-format details to get right

- Frames are **headerless raw 16-bit PCM** — no WAV header, no base64 encoding.
- Sample rate must match `content-type` exactly; resample your TTS output if the model emits 22.05/44.1 kHz.
- ~20 ms frames in; pace your outbound frames roughly in real time — dumping minutes of audio at once fills the 60 s buffer and `clear` becomes your only recourse.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| Connect fails instantly | `ws://` in production, TLS issues, or unreachable URI | Use valid `wss://`; test the socket separately |
| Garbled/chipmunk audio | Sample-rate mismatch | Match `content-type` rate on both directions |
| Bot ignores interruptions | No `clear` on barge-in | Implement the clear pattern above |
| Long silences then bursts | Outbound frames not paced | Stream in near-real-time chunks |
| No caller context | Didn't set NCCO `headers` | Pass session data in `headers`; read it from `websocket:connected` |

---

## CANNOT

- **Cannot make Vonage the WebSocket server** — your side must accept the connection.
- **Cannot use compressed codecs** — L16 PCM at 8/16/24 kHz only.
- **Cannot buffer more than ~60 s of playback** (3072 packets); excess needs pacing.
- **Cannot assume keypad input shows up in your ASR results** — handle `websocket:dtmf` events for DTMF (design menus around the events).
- **Cannot count on the socket surviving the whole call** — handle reconnection via transfer.

---

## Next Steps

- **NCCO/connect details, conversations, `canHear`/`canSpeak`:** `vonage-voice-ncco`
- **Creating/controlling the surrounding call:** `vonage-voice-calls`
- **Single-utterance ASR (simpler IVRs, no socket needed):** `vonage-voice-ncco` `input`
- **Video-side realtime audio (Audio Connector):** `vonage-video-recording`

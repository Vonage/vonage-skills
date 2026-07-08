---
name: vonage-auth
description: >
  Authentication for every Vonage API — the first thing to get right. Two
  credential systems (API key + secret vs Application ID + private-key JWT), the
  per-API auth matrix, and minting/scoping JWTs in code, CLI, and curl. Use on
  any 401, "which credentials do I use", JWTs, private keys, bearer tokens.
---

## Overview

Vonage has **two credential systems**, and every API accepts exactly one or both:

| Credential | What it is | Where it comes from | Used as |
|------------|-----------|---------------------|---------|
| **API key + secret** | Account-level credentials | Dashboard > API Settings | `Authorization: Basic base64(key:secret)` |
| **Application ID + private key** | Per-Application RSA keypair | Created with an Application (`vonage-application-setup`) | Short-lived **RS256 JWT** sent as `Authorization: Bearer <JWT>` |

**Verified auth matrix** — which auth each API takes:

| API | Basic (key:secret) | JWT (Application) | Notes |
|-----|--------------------|-------------------|-------|
| Messages | Yes | Yes — **recommended** | Basic auth "does not support advanced features" (e.g. ACLs). Use one or the other, never both in one request. |
| Voice | No | **JWT only** | |
| Video | No | **JWT only** | Host `video.api.vonage.com` |
| Verify v2 | Yes (synchronous calls) | Yes — required for silent auth & webhooks | |
| Identity Insights | No | **JWT only** | |
| Application API | Yes (documented method) | — | `api.nexmo.com/v2/applications` |
| Numbers | Yes (only) | No | Host `rest.nexmo.com` |
| Reports | Yes (only) | No | |
| Account / Secret Mgmt / Subaccounts | Yes (only) | No | |
| SMS API (legacy) | Yes | No | Also supports `api_key` + `sig` signature auth. Prefer the Messages API — see `vonage-messages-send`. |

The most common agent mistake on Vonage: trying key/secret against Voice, Video, or Identity Insights (guaranteed 401), or hunting for a "Voice API key". **Voice has no key/secret mode — create an Application.**

---

## Prerequisites

- `VONAGE_API_KEY` / `VONAGE_API_SECRET` — see `vonage-account-setup`
- For JWT APIs: `VONAGE_APPLICATION_ID` and the Application's `private.key` — see `vonage-application-setup`

---

## Quickstart

### Basic auth (Numbers, Reports, Account, Application API…)

```bash
curl -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" https://rest.nexmo.com/account/numbers
```

### JWT auth (Voice, Video, Identity Insights; recommended for Messages)

**In the SDKs you never mint JWTs manually** — pass the application credentials and the SDK signs every request:

**Node.js**
```javascript
const { Vonage } = require('@vonage/server-sdk');
const { Auth } = require('@vonage/auth');

const vonage = new Vonage(new Auth({
  applicationId: process.env.VONAGE_APPLICATION_ID,
  privateKey: process.env.VONAGE_PRIVATE_KEY_PATH, // path, key contents, or Buffer
}));
```

**Python**
```python
import os
from vonage import Vonage, Auth

client = Vonage(auth=Auth(
    application_id=os.environ["VONAGE_APPLICATION_ID"],
    private_key=os.environ["VONAGE_PRIVATE_KEY_PATH"],
))
```

**For curl / manual calls**, mint a JWT with the CLI or `@vonage/jwt`:

```bash
JWT=$(vonage jwt create --app-id="$VONAGE_APPLICATION_ID" --private-key=./private.key)
curl -H "Authorization: Bearer $JWT" https://api.nexmo.com/v1/calls
```

**Node.js (manual minting)**
```javascript
const { tokenGenerate } = require('@vonage/jwt');
const jwt = tokenGenerate(process.env.VONAGE_APPLICATION_ID, privateKeyContents);
```

---

## Key Patterns

### JWT claims

Vonage application JWTs are **RS256**, signed with the Application's private key, validated by Vonage against the stored public key.

| Claim | Required | Notes |
|-------|----------|-------|
| `application_id` | Required | The Application's UUID |
| `iat` | Required | Issue time (UNIX, UTC) |
| `jti` | Required | Unique ID for this JWT (SDK generators fill this in) |
| `exp` | Optional | **Default 15 minutes**; minimum 30 s, maximum 24 h |
| `nbf` | Optional | Not-before time |
| `sub` | SDK-specific | Client SDK: username. Video client tokens: `"video"` |
| `acl` | SDK-specific | Path/method allowlist (below) |

### Scope JWTs with ACLs (least privilege)

```json
{
  "acl": {
    "paths": {
      "/*/conversations/**": { "methods": ["GET"] }
    }
  }
}
```

```javascript
const jwt = tokenGenerate(applicationId, privateKey, {
  exp: Math.floor(Date.now() / 1000) + 300,       // 5 minutes
  acl: { paths: { '/*/sessions/**': {} } },
});
```

Known ACL path roots include `/*/sessions/**`, `/*/conversations/**`, `/*/users/**`, `/*/devices/**`, `/*/legs/**`, `/*/rtc/**`, `/*/knocking/**`. Prefer granular paths over `/**` wildcards, and short expiries over the 24-hour maximum — especially for tokens that reach a browser or mobile client.

### Keep credentials out of code

- API key/secret and Application private key belong in environment variables or a secrets manager, never in source.
- The private key is multi-line PEM; when passing via env var, either base64-encode it or preserve newlines, and pass the *contents* (or a file path — both Node and Python SDKs accept either).

### Rotate an API secret with zero downtime

Your account can hold **two secrets simultaneously** (Secret Management API, Basic auth):

```bash
# 1. Create the new secret (8–25 chars, ≥1 lower, ≥1 upper, ≥1 digit)
curl -X POST "https://api.nexmo.com/accounts/$VONAGE_API_KEY/secrets" \
  -u "$VONAGE_API_KEY:$VONAGE_API_SECRET" \
  -H 'Content-Type: application/json' \
  -d '{"secret": "NewSecret123"}'

# 2. Roll your servers over to the new secret, verify, then delete the old one
curl -X DELETE "https://api.nexmo.com/accounts/$VONAGE_API_KEY/secrets/{secret_id}" \
  -u "$VONAGE_API_KEY:NewSecret123"
```

(Note: some renderings of the Account API reference show these endpoints on `rest.nexmo.com` — if `api.nexmo.com` rejects the path, try `rest.nexmo.com`.)

### Rotate an Application keypair

Generate a new keypair (dashboard "Generate public and private key", or supply your own `keys.public_key` via the Application API). Regenerating **invalidates the old private key immediately** — coordinate deployment. See `vonage-application-setup`.

### Legacy signature auth (`sig`) — SMS API only

The legacy SMS API supports signed requests: `api_key` + `timestamp` + `sig` (hash/HMAC over the sorted params with your **signature secret**; MD5 hash is the default, MD5/SHA-1/SHA-256/SHA-512 HMAC selectable in the dashboard). Rules: a signed request must NOT include `api_secret` and must NOT set an Authorization header. You will meet this mostly in old code — new builds use the Messages API with JWT. The signature secret is *also* what signs Vonage's webhooks to you — see `vonage-webhook-security`.

---

## Common Errors

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 on Voice/Video/Identity Insights | Sent Basic auth to a JWT-only API | Create an Application, authenticate with its JWT |
| 401 with a JWT | Wrong `application_id`/private-key pairing (classic after key regeneration), or expired token | Re-download nothing — regenerate the keypair or fix the pairing; check `exp` |
| 401 on Messages with both header styles | Sent Basic *and* Bearer | Use exactly one |
| 400/401 on legacy SMS with `sig` | `api_secret` included alongside `sig`, or Authorization header set | Remove them; recompute `sig` |
| JWT works, specific call 403s | ACL paths exclude the endpoint | Broaden the `acl` paths |

---

## CANNOT

- **Cannot call Voice, Video, or Identity Insights with API key + secret.** JWT only.
- **Cannot retrieve an Application's private key after creation** — Vonage doesn't store it. Lost key = regenerate keypair (old JWTs/key invalidated).
- **Cannot mint a JWT valid longer than 24 hours** (default is 15 minutes).
- **Cannot combine Basic and Bearer auth in one request** to the Messages API.
- **Cannot delete your only API secret**, and new secrets must be 8–25 chars with mixed case + digit.
- **Cannot authenticate the Numbers, Reports, or Account APIs with a JWT.**

---

## Next Steps

- **Create the Application + keypair:** `vonage-application-setup`
- **Validate Vonage's signed webhooks to you:** `vonage-webhook-security`
- **Mint JWTs / manage secrets from the terminal:** `vonage-cli-reference`
- **First-time account setup:** `vonage-account-setup`
- **Client tokens for the Video API:** `vonage-video-sessions`

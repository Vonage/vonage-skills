# Vonage Skills

Procedural knowledge for AI coding agents building on Vonage. Each skill is a `SKILL.md` file following the open [Agent Skills](https://agentskills.io) standard — compatible with Claude Code, Cursor, Codex, GitHub Copilot, Gemini CLI, and other tools supporting the format.

## Skill Types

| Type | Purpose | When your agent uses it |
|------|---------|------------------------|
| **Setup** | Account, auth, applications, numbers, tooling | First-time Vonage setup, credential questions, provisioning |
| **Planner** | Use-case qualification and product selection | "I need to build X" — before any code gets written |
| **Product** | How to use one Vonage API correctly | Implementation — endpoints, auth, code examples, edge cases |
| **Guardrail** | Operational patterns preventing failures | Webhook validation, error handling, rate limits, production readiness |

## The Catalog (30 skills)

**Setup:** `vonage-account-setup` · `vonage-auth` · `vonage-application-setup` · `vonage-cli-reference` · `vonage-sdks-and-tools` · `vonage-sandbox-testing`

**Planner:** `vonage-platform-overview` · `vonage-messaging-channel-advisor` · `vonage-verification-advisor` · `vonage-legacy-migration`

**Product:** `vonage-messages-send` · `vonage-messages-whatsapp` · `vonage-messages-rcs` · `vonage-messages-email` · `vonage-messages-webhooks` · `vonage-voice-calls` · `vonage-voice-ncco` · `vonage-voice-websockets` · `vonage-sip` · `vonage-video-sessions` · `vonage-video-recording` · `vonage-verify-otp` · `vonage-identity-insights` · `vonage-numbers` · `vonage-reports` · `vonage-audit`

**Guardrail:** `vonage-webhook-security` · `vonage-error-handling` · `vonage-fraud-defender` · `vonage-opt-out-assist`

## Design Notes

- **Modern APIs only:** Messages API (not the legacy SMS API), Verify v2, Identity Insights (not Number Insight), and the unified Video API (not OpenTok). `vonage-legacy-migration` maps every old name/package/API to its current equivalent, and each product skill warns about its own legacy trap.
- **Auth is a first-class topic:** Vonage splits authentication between account API key/secret and Application private-key JWTs, per API. `vonage-auth` carries the verified matrix; every product skill leads with the correct auth for its API.
- **Examples in Node.js, Python, and curl.** The curl examples document the exact wire format — useful where SDK coverage lags. Agents translate these anchors to other SDK languages reliably; package names for all seven official SDKs are in `vonage-sdks-and-tools`.
- **`CANNOT` sections** state hard constraints explicitly to reduce hallucination.
- **Availability is a first-class topic.** Many operational features aren't on self-service accounts. `vonage-account-setup` carries a shared *Premium / account-manager-gated features* convention (and the doc phrases that signal gating), and each gated skill — Opt-Out Assist, Fraud Defender's Advanced/Premium tiers, Subaccounts — flags its gating up front so agents warn users before building.
- **Non-GA APIs are labeled, not hidden.** Where a current API is still Beta (e.g. `vonage-audit`), the skill states so plainly. APIs on a *removal* path (e.g. the Redact API, being dropped from the SDKs) are excluded entirely.

## Format

```markdown
---
name: skill-name
description: >
  What this skill does and when to use it (trigger vocabulary).
---

## Overview
## Prerequisites
## Quickstart
## Key Patterns
## Common Errors
## CANNOT
## Next Steps
```

Planner skills use `## Role`, `## Output Format`, and — where the use case calls for them — `## Qualifying Questions` and `## When to Push Back` instead. Two reference-style skills (`vonage-cli-reference`, `vonage-legacy-migration`) use custom sections suited to lookup tables.

## Install

See the [main README](../README.md) for per-platform installation instructions.

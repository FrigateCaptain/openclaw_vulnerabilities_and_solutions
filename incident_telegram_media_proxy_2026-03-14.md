# Incident: Telegram Media Download Failure (MediaFetchError)

**Date:** March 14, 2026  
**Platform version:** OpenClaw v2026.3.2  
**Status:** Resolved

---

## Symptoms

- Voice/audio messages failed with: `Failed to download media. Please try again.`
- Gateway logs: `MediaFetchError: Failed to fetch media from https://api.telegram.org/file/bot... TypeError: fetch failed`
- Text messages and Telegram polling continued to work
- Media files did not appear in `~/.openclaw/media/inbound/`

---

## Root Cause

Outbound HTTPS from the VPS to `api.telegram.org:443` completed TCP connect but stalled during TLS handshake (timeout after Server Hello / Encrypted Extensions).

This blocked **media file download**, which uses a separate HTTPS fetch path. Long-polling for text updates could still appear healthy.

Possible contributors (exact cause not pinned to one): DPI/filtering on the datacenter path; misrouted traffic through an unstable proxy; transient routing issues. Other HTTPS destinations from the same VPS worked without a proxy.

---

## Fix

Set a dedicated HTTP proxy for the Telegram channel (independent of gateway `HTTPS_PROXY` used for LLM providers):

```json
{
  "channels": {
    "telegram": {
      "proxy": "http://127.0.0.1:8118"
    }
  }
}
```

Use a local HTTP proxy that already forwards HTTPS around the blocked path (for example Privoxy wrapping a working SOCKS upstream). OpenClaw applied the change via config hot-reload and restarted the Telegram provider.

**Verification:** voice messages transcribed successfully after reload.

---

## Architectural Lesson

OpenClaw has **two distinct outbound paths** that must both work:

| Path | Typical config | Failure mode |
|------|----------------|--------------|
| LLM / OpenRouter | `HTTPS_PROXY` / `HTTP_PROXY` on the gateway process | Models return 403/timeout; chat may fail |
| Telegram **media** download | `channels.telegram.proxy` | Text polling may still work; media fails with `MediaFetchError` |

Configuring only the LLM proxy does **not** fix Telegram media downloads.

---

## Diagnostics (sanitized)

```bash
# Direct HTTPS to Telegram API — TLS may hang
curl -v --max-time 10 https://api.telegram.org/

# Same request via local HTTP proxy — should succeed
curl --proxy http://127.0.0.1:8118 --max-time 8 https://api.telegram.org/
```

---

## Related

- Deployment plan Stage 12 — separate LLM proxy vs Telegram channel proxy
- Incident 2026-04-10 — after reboot, a wrong Privoxy upstream broke Telegram again while the gateway process looked “up”

---

*Sanitized for public release. Hostnames, bot tokens, provider names, and personal identifiers removed.*

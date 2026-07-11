# Incident: OOM from Sandbox Chromium — VPS Unreachable

**Date:** April 10, 2026  
**Platform version:** OpenClaw v2026.3.2  
**Status:** Resolved (operational recovery); memory limits still recommended as follow-up

---

## Symptoms

- Agent stopped responding in Telegram
- SSH to the VPS hung at banner exchange
- Resource-monitor alerts reported high load before the outage
- Recovery required provider console / VNC (SSH was unusable)

---

## Root Cause

Multiple Playwright/Chromium processes inside Docker sandbox containers consumed available RAM. Kernel OOM killer terminated `chrome`, then `openclaw-gateway`, then other processes including those needed for SSH responsiveness.

Contributing conditions observed in this deployment:

- VPS with ~3 GB RAM and **no swap**
- **Two** OpenClaw agents on the same host, both with sandbox `mode=all` and browser automation
- Sandbox containers launched **without** Docker memory limits (`--memory` / `--memory-swap`)
- Individual Chromium processes reported very large virtual memory footprints (~1.4 GB `total-vm` each)

No active interactive chat session was required for the OOM to occur — idle/orphaned browser processes were enough.

---

## Secondary Failure After Reboot

After reboot the gateway process started, but Telegram still failed:

1. A disabled-looking proxy/VPN service reclaimed the local SOCKS port used by the working tunnel
2. The HTTP proxy (Privoxy) still forwarded to a **dead** upstream instead of the working SOCKS port
3. Telegram API calls through the proxy returned forwarding failures; the channel looped on webhook/polling errors

Lesson: “gateway is running” ≠ “Telegram path works”. After reboot, verify the full proxy chain.

---

## Recovery (high level)

1. Reboot VPS via provider console when SSH is dead
2. Free the SOCKS port / stop conflicting local proxy services
3. Point Privoxy `forward-socks5t` at the **working** SOCKS upstream
4. Restart Privoxy and `openclaw-gateway`
5. Confirm: `openclaw channels status` → `running, mode:polling`, and a media or text round-trip succeeds

---

## Mitigations to Apply

| Mitigation | Why |
|------------|-----|
| Set Docker memory limits on sandbox containers | Prevents one Chromium flock from taking the whole host |
| Avoid multiple browser-enabled agents on ≤4 GB without limits | Two agents × Chromium ≈ OOM on small VPS |
| Add swap (1–2 GB) as a buffer | Buys time for graceful failure; does not replace limits |
| Post-reboot checklist | SOCKS port ownership, Privoxy upstream, Telegram media path, LLM `HTTPS_PROXY` |

Exact OpenClaw config keys for sandbox `docker run` memory flags depend on platform version — inspect with `openclaw sandbox explain` / current docs before assuming a field name.

---

## Architectural Lesson

Sandbox isolation (`mode=all`) protects the **host filesystem and privileges**. It does **not** by itself protect the host from **memory exhaustion**. Without cgroup memory limits, Chromium inside sandbox containers can still OOM the VPS and take SSH with it.

---

## Related

- Deployment plan Stages 8–10 — browser automation, multi-agent, monitoring
- Incident 2026-03-14 — Telegram media path via `channels.telegram.proxy`

---

*Sanitized for public release. Hostnames, usernames, provider panel details, and personal identifiers removed.*

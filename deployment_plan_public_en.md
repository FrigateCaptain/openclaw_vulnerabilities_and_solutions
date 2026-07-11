# OpenClaw — VPS Deployment Plan

## Table of contents

- [Initial requirements](#initial-requirements)
- [API access decision](#api-access-decision)
- [Architecture](#architecture)
- [Deployment stages](#deployment-stages)
- [Important findings](#important-findings)
- [Deferred tasks](#deferred-tasks)
- [Incidents (public post-mortems)](#incidents-public-post-mortems)

---

## Initial requirements

- **VPS**: 2 CPU 3.0 GHz, ≥4 GB RAM recommended (~3 GB with no swap and no sandbox memory limits → OOM risk), 60 GB NVMe
- **OS**: Ubuntu 24.04 LTS
- **AI providers**: OpenRouter (API aggregator — Claude, GPT, DeepSeek, Gemini, Llama and 300+ models via one key)
- **Access**: CLI (SSH), Web UI (browser via SSH tunnel), Telegram bot (mobile)
- **Remote access to gateway/Web UI**: SSH only (gateway binds to localhost; do not expose OpenClaw ports)
- **Multi-agent**: configurable; on a small VPS with Chromium — only with sandbox memory limits
- **Browser automation**: required from day one
- **Users**: 1 now, 1–2 later
- **Monitoring**: security + load + LLM e2e + shell audit when runtime is enabled
- **Backup**: GPG-encrypted, daily
- **Priority**: maximum security

---

## API access decision

### AI API provider

**Provider**: OpenRouter (openrouter.ai)

**Why**:
- Direct Anthropic/OpenAI access may be geo-restricted
- Cards from sanctioned regions may be rejected by vendors
- OpenRouter aggregates 300+ models with native OpenClaw integration
- Automatic fallback across providers
- No direct contract with a single model vendor

**Start**: free models that support tool calling (required by OpenClaw)

**Risks**:
- OpenRouter account ban: **low**
- Per-model geo denial: **medium**
- Future sanction tightening: **unknown**

**Mitigation**: switch models; outbound HTTP proxy for LLM (Stage 12) when the datacenter IP is blocked

```bash
openclaw onboard --auth-choice apiKey --token-provider openrouter --token "$OPENROUTER_API_KEY" --install-daemon
```

**Suggested models**: Claude Sonnet 4.5 (orchestration), DeepSeek R1 free (routine), GPT-4o (code), Gemini 2.0 Flash free (drafts)

---

## Architecture

```
Public Internet
  Telegram Bot API  ←── outbound HTTPS ──  VPS OpenClaw
  OpenRouter API    ←── HTTPS (via local HTTP proxy if needed)

VPS
  UFW: SSH :22 key-only (only inbound service)
  OpenClaw Gateway :18789 on 127.0.0.1 only
  Web UI :18790 localhost
  Telegram channel (+ optional channels.telegram.proxy)
  Headless Chromium in Docker sandbox WITH memory limits
  Local HTTP proxy (e.g. Privoxy :8118) → SOCKS upstream (WARP / SSH-SOCKS / …)

Admin laptop ── ssh -L … ──→ localhost Web UI / CLI
```

### Key decisions

1. **OpenClaw is not a public service**: bind gateway/Web UI to `127.0.0.1`. Only SSH is open. Use an SSH tunnel for admin UI/CLI.
2. **Telegram** is the mobile channel (outbound long polling). No inbound ports for Telegram.
3. **Two outbound proxy paths** (commonly confused):
   - LLM / OpenRouter: gateway `HTTPS_PROXY`
   - Telegram **media** download: `channels.telegram.proxy`  
   See [incident_telegram_media_proxy_2026-03-14.md](incident_telegram_media_proxy_2026-03-14.md).
4. **Docker sandbox `mode=all`** isolates privileges/FS. It does **not** replace cgroup memory limits — Chromium can still OOM the host. See [incident_sandbox_oom_2026-04-10.md](incident_sandbox_oom_2026-04-10.md).
5. **OpenRouter** as the single model entry point.
6. **`group:runtime` (exec/bash)** denied by default. Conditional unlock only with working sandbox + `tools.sandbox.tools.allow` + AGENTS.md safety rules + hourly command audit.

### Capacity

**2 CPU / 4 GB** is a reasonable start for **one** agent without heavy parallel Chromium.

Scale up or tighten limits when: RAM > 85% sustained, load > 80%, two+ browser-enabled agents without Docker memory limits, or OOM killer hits `chrome` / `openclaw-gateway`.

---

## Deployment stages

### Stage 0. Prep (before VPS work)

- Order VPS (Ubuntu 24.04, prefer ≥4 GB RAM)
- Create Telegram bot via @BotFather
- Optional DNS A record for the VPS host
- Create OpenRouter API key

### Stage 1. Harden VPS

Update OS; non-root user; SSH keys only / no root login; UFW allow SSH only; fail2ban; unattended-upgrades; logrotate.

### Stage 2. Docker

Install Docker Engine from Docker’s repo; add user to `docker`; harden daemon logging; do not publish container ports on `0.0.0.0`; plan sandbox memory limits.

### Stage 3. Node.js

Install Node.js 22 LTS; verify `node` / `npm`.

### Stage 4. Remote access to Web UI / CLI (SSH tunnel)

```bash
ssh -L 18789:127.0.0.1:18789 -L 18790:127.0.0.1:18790 <user>@<vps-host>
```

Open `http://127.0.0.1:18790` locally. Do not open 18789/18790 in UFW. Do not bind gateway to `0.0.0.0`.

### Stage 5. Install OpenClaw

Pin version (`npm install -g openclaw@<VERSION>`). Onboard with OpenRouter; skip messengers for now; verify systemd user unit; CLI smoke test.

### Stage 6. Secure OpenClaw config

1. `host: "127.0.0.1"`
2. Auth token (`openssl rand -hex 32`)
3. API key in `~/.openclaw/.env` (`chmod 600`); `${OPENROUTER_API_KEY}` in config where supported; real key in `auth-profiles.json`; never leave keys in `.bak` files
4. Restrictive permissions on `~/.openclaw/`
5. Sandbox `mode=all` **with memory limits**
6. Deny-by-default tool policy
7. **`group:runtime`**: deny by default; conditional unlock requires **both** clearing deny **and** adding `group:runtime` to `tools.sandbox.tools.allow`, plus AGENTS.md Bash Safety and hourly command audit
8. Browser headless on localhost
9–12. Spending limit, key/token rotation, supply-chain pinning

### Stage 7. Telegram chat bot

Separate bot from alerts bot; `allowFrom` / pairing; if media fails with `MediaFetchError` while text still works — set `channels.telegram.proxy` (Stage 12). Test text **and** voice.

### Stage 8. Browser automation

Playwright Chromium + system deps; `noSandbox: true` on headless VPS; enforce sandbox memory limits.

### Stage 9. Multi-agent

Tool-calling paid model; subagent model; fallbacks; `sessions_send` allowed; before a second agent on the same host — recalculate RAM and set limits/swap/upgrade.

### Stage 10. Monitoring

- Every 5 min: resources, gateway, Docker, permissions, ports, key leak → Telegram
- Telegram selfheal calibrated to idle `stale-socket` rate (v2026.3.2: `WINDOW_MINUTES=20`, `THRESHOLD=3`) — see selfheal incident
- LLM e2e check (e.g. every 30 min)
- Hourly shell-command audit if `group:runtime` is unlocked
- logrotate; weekly `docker system prune`; monthly key-rotation reminder
- **Post-reboot checklist**: who owns the local SOCKS port; Privoxy `forward-socks5t` target; `channels.telegram.proxy` and gateway `HTTPS_PROXY`; `openclaw channels status` + text/media test

### Stage 11. Backup

GPG encrypt daily `~/.openclaw/` (+ package list / docker images); pull backups off-box; snapshot before upgrades; keep the private GPG key **off** the VPS.

### Stage 12. Outbound proxies (LLM and Telegram media)

#### A. LLM / OpenRouter

SOCKS upstream on localhost → HTTP wrapper (Privoxy). Node undici does not support `socks5h://` in `HTTPS_PROXY`. Set `HTTPS_PROXY`/`HTTP_PROXY` on the gateway unit. Point Privoxy at a **live** SOCKS port.

#### B. Telegram media

```json
{
  "channels": {
    "telegram": {
      "proxy": "http://127.0.0.1:8118"
    }
  }
}
```

See [incident_telegram_media_proxy_2026-03-14.md](incident_telegram_media_proxy_2026-03-14.md).

#### C. Port conflicts after reboot

A local VPN/proxy service may steal the SOCKS port; Privoxy keeps forwarding to a dead upstream → gateway “up”, Telegram “down”. See [incident_sandbox_oom_2026-04-10.md](incident_sandbox_oom_2026-04-10.md).

---

## Suggested order

```
0 → 1 → 2 → 3 → 4 → 5 → 6 → 10 → 11 → 7 → 8 → 9 → 12 (if needed)
```

Security and observability before features.

---

## Important findings

### Tool calling required

Models without tool/function calling fail silently in OpenClaw.

### OpenRouter geo blocks

Anthropic/OpenAI may return 403 by datacenter IP; Gemini/open-source often work; proxy with a clean egress IP removes the block.

### `openclaw config set` side effect

Inlines `${OPENROUTER_API_KEY}` and resets `openclaw.json` mode to `664`. Prefer `jq` + `chmod 600`.

### Two config places for `group:runtime`

Empty `tools.deny` is not enough — also add `group:runtime` to `tools.sandbox.tools.allow`.

### `write` + `encoding: "base64"`

Observed behavior: stores base64 as text; does not decode to binary. Decode via runtime `base64 -d` if allowed.

### Telegram selfheal

Idle `stale-socket` ~every 35 minutes on v2026.3.2 is normal. Wide windows + low THRESHOLD cause false restart+flush loops.

---

## Deferred tasks

1. MCP integrations research
2. Ollama on a separate host (8+ GB RAM)
3. Richer monitoring (e.g. Uptime Kuma)
4. Multi-user access
5. Public Web UI via SSL/nginx (not recommended by default)
6. Split daemon user vs SSH user
7. Wrapper around `openclaw config set`
8. Hard Docker memory limits for sandbox if not built-in
9. Swap or RAM upgrade for 2+ Chromium agents
10. Upgrade past stale-socket-during-LLM issue after a stable release (track PR #43252)

---

## Incidents (public post-mortems)

| Date | File | Summary |
|------|------|---------|
| 2026-03-11 | [incident_telegram_selfheal_2026-03-11.md](incident_telegram_selfheal_2026-03-11.md) | Misconfigured selfheal → 3h Telegram downtime |
| 2026-03-14 | [incident_telegram_media_proxy_2026-03-14.md](incident_telegram_media_proxy_2026-03-14.md) | MediaFetchError; need `channels.telegram.proxy` |
| 2026-04-10 | [incident_sandbox_oom_2026-04-10.md](incident_sandbox_oom_2026-04-10.md) | Chromium sandbox OOM; SSH dead; proxy check after reboot |

# Incident: OpenClaw Telegram Channel Freeze

**Date:** March 11, 2026 (~3 hours downtime)  
**Platform version:** OpenClaw v2026.3.2  
**Status:** Resolved

---

## Symptoms

- Agent stopped responding to Telegram messages
- Web UI continued working normally
- `openclaw channels status` showed `running, mode:polling` — channel appeared healthy externally

---

## Timeline

| Time (relative) | Event |
|-----------------|-------|
| T+0:00 | Last outgoing message sent |
| T+0:01–T+0:11 | Silence — no incoming or outgoing messages |
| T+0:11 | health-monitor: `restarting (reason: stale-socket)` |
| T+0:46 | Another `stale-socket`, restart |
| T+1:21 | Another `stale-socket`, restart |
| T+1:56 | Another `stale-socket`, restart |
| T+2:55 | Manual `openclaw gateway restart` — no effect |
| T+2:57 | Deleted offset file `~/.openclaw/telegram/update-offset-default.json` — no effect |
| T+3:00 | **Flush Telegram queue** (`getUpdates?offset=N+1`) + `gateway restart` — **resolved** |

---

## Root Cause

### Initial assumption (wrong)

The audio transcription script (`transcribe_audio.py`) was suspected to hang on HTTP requests, causing Telegram polling to block.

### Actual cause (discovered March 12, 2026)

**The transcription script is not the problem.** It completes in 1.3–1.5 seconds.

**Real cause:** The selfheal script was misconfigured.

The selfheal script (`telegram_selfheal.sh`) monitors gateway logs for `stale-socket` restart events and triggers flush + restart if threshold is exceeded within a time window.

At idle, OpenClaw produces a normal periodic `stale-socket` event approximately every 35 minutes. This is expected behavior from the health-monitor (`DEFAULT_STALE_EVENT_THRESHOLD_MS = 30 min`, hardcoded in v2026.3.2 source).

With `WINDOW_MINUTES=60` (original config), two normal idle stale-socket events fit within the window → selfheal triggered → every 10 minutes the gateway was restarted → Telegram queue was flushed → messages were lost.

### Event chain (reconstructed)

1. User sent an audio file via Telegram
2. Gateway downloaded the file, called `transcribe_audio.py` — completed in ~1.5s
3. Gateway started an LLM call (this takes longer)
4. Health-monitor detected stale-socket (normal 35-min idle event) and restarted the Telegram provider mid-LLM-call
5. Within the 60-min window, selfheal counted 2+ stale-socket events → triggered flush + gateway restart
6. Audio update was flushed from Telegram queue → lost

---

## Why `gateway restart` Alone Didn't Help

- `gateway restart` resets the gateway process and sessions
- But Telegram polling offset is persisted in `~/.openclaw/telegram/update-offset-default.json`
- On startup, gateway resumes polling from the saved offset → receives the same stuck update → same loop
- Deleting the offset file also doesn't help: Telegram stores unread updates for ~24 hours; without an offset, gateway fetches all pending updates including the problematic one

**The only fix:** advance the offset past the stuck update using Telegram API directly.

---

## Recovery Procedure

```bash
# 1. Find the last update_id in the Telegram queue
curl -s "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates?offset=0&limit=100" | python3 -c "
import sys, json
d = json.load(sys.stdin)
updates = d.get('result', [])
if updates:
    last = updates[-1]['update_id']
    print(f'Last update_id: {last}  →  flush with offset={last+1}')
"

# 2. Flush — mark all pending updates as processed
curl -s "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates?offset=<LAST_ID+1>&limit=1"

# 3. Restart the gateway
openclaw gateway restart
```

**Note:** Messages sent during the downtime will be lost (flushed). Notify the user.

---

## Fix Applied

### v1 — WINDOW_MINUTES: 60 → 20

At normal idle: one stale-socket every 35 min → within a 20-min window, two events never accumulate. Selfheal stops false-triggering.

At real hang (stale-socket loop every 1–5 min): within 20 min, 2+ events accumulate → selfheal triggers correctly.

### v2 — THRESHOLD: 2 → 3

After v1, a pattern was discovered: stale-socket events arrive in **pairs 35 minutes apart** (two events from the same idle cycle). With THRESHOLD=2 and a sliding window, these pairs still triggered selfheal.

With THRESHOLD=3: selfheal only fires if 3+ events occur within 20 minutes — impossible at normal idle (35-min interval), but guaranteed during a real storm (1–5 min intervals).

**Final config:** `WINDOW_MINUTES=20`, `THRESHOLD=3`

---

## Known Issue: Audio Loss During Selfheal

When selfheal flushes the Telegram queue, all pending updates — including audio files — are marked as processed and lost. The user is not notified.

Options under consideration:
1. Save the audio file before flushing (download by `file_id` from Telegram API, store in workspace)
2. Skip flush if recently-downloaded files are present in `media/inbound/`
3. Investigate why OpenClaw health-monitor restarts the Telegram provider even when an update handler is active (tracked as PR #43252, expected fix in a future release)

---

## Key Takeaways

1. **`gateway restart` without flushing the Telegram queue does not recover from a stuck update.** Always flush first.
2. **Selfheal window and threshold must account for normal idle stale-socket frequency.** Measure the actual idle interval before setting the window. For OpenClaw v2026.3.2: idle stale-socket every ~35 min → use `WINDOW_MINUTES=20`, `THRESHOLD=3`.
3. **The selfheal script itself can cause message loss** if misconfigured. An overly aggressive window turns the cure into the disease.
4. **Check actual idle stale-socket interval** before deploying selfheal: run `grep stale-socket ~/.openclaw/logs/gateway.log | tail -20` and measure the pattern.

---

*Created: March 11, 2026*  
*Updated: March 12–13, 2026*

# Changelog / Журнал изменений

EN: Notable changes to this documentation repository.  
RU: Существенные изменения в этом репозитории документации.

**Version tags / Теги версий:** `vMAJOR.MINOR` (пример: `v1.0`).  
- **MINOR** — добавлены документы или существенно переписаны разделы / documents added or substantially revised.  
- **MAJOR** — сменилось назначение или структура репозитория / repository purpose or structure changed.

---

## [v1.2] — 2026-09-04

### Added / Добавлено

- `LICENSE` — MIT, copyright FrigateCaptain 2026 / MIT, copyright FrigateCaptain 2026

---

## [v1.1] — 2026-07-11

### Added / Добавлено

- `incident_telegram_media_proxy_2026-03-14.md` — EN: Telegram media download failure (`MediaFetchError`); separate `channels.telegram.proxy` from LLM `HTTPS_PROXY` / RU: сбой скачивания media в Telegram (`MediaFetchError`); `channels.telegram.proxy` отдельно от LLM `HTTPS_PROXY`
- `incident_sandbox_oom_2026-04-10.md` — EN: Chromium sandbox OOM taking down host/SSH; memory limits; post-reboot proxy checklist / RU: OOM Chromium в sandbox → падение хоста/SSH; лимиты памяти; чеклист прокси после reboot
- `CHANGELOG.md` — EN: version history for readers and GitHub Releases / RU: история версий для читателей и GitHub Releases

### Changed / Изменено

- **Architecture / Архитектура** (RU/EN deployment plans): EN: Tailscale removed from recommended setup; admin access via SSH tunnel; gateway/Web UI on `127.0.0.1` / RU: Tailscale убран из рекомендованной схемы; админ-доступ через SSH-туннель; gateway/Web UI на `127.0.0.1`
- **Architecture / Архитектура**: EN: two outbound proxy paths (LLM vs Telegram media); Docker sandbox memory limits; conditional `group:runtime` unlock / RU: два исходящих прокси-пути; memory limits sandbox; условная разблокировка `group:runtime`
- **Monitoring / Мониторинг** (Stage 10): EN: selfheal calibration, LLM e2e, shell-command audit, post-reboot checklist / RU: калибровка selfheal, e2e LLM, аудит shell-команд, чеклист после reboot
- **Security section / Раздел безопасности** (RU/EN overviews): EN: rewritten CVE/Issue table; Issue #9627 residual risk via `openclaw config set` on v2026.3.2; non-CVE ops risks / RU: переписана таблица CVE/Issue; остаточный риск #9627 через `openclaw config set` на v2026.3.2; не-CVE эксплуатационные риски
- **README**: EN: descriptive intro, version pointer, changelog link / RU: описательная часть, указатель версии, ссылка на changelog

### Removed from recommended configuration / Убрано из рекомендованной конфигурации

- EN: Tailscale / mesh VPN as the primary remote-access path for gateway and Web UI  
- RU: Tailscale / mesh VPN как основной канал доступа к gateway и Web UI

---

## [v1.0] — 2026-02-22

### Added / Добавлено

- EN: Initial public release — platform overview (RU/EN), deployment plan (RU/EN), sanitized README  
- RU: Первая публичная версия — обзор платформы (RU/EN), план развёртывания (RU/EN), санитизированный README
- GitHub Release: “Initial release — security audit and deployment guide”

### Later note (same line) / Позже в той же линии версий

- 2026-03-13: EN: `incident_telegram_selfheal_2026-03-11.md` added on `main` (not tagged as a separate version)  
- RU: на `main` добавлен `incident_telegram_selfheal_2026-03-11.md` (отдельный тег версии тогда не ставился)

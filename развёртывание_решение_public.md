# OpenClaw — Решение по развёртыванию на VPS

## Оглавление

- [Исходные данные](#исходные-данные)
- [Решение по API-доступу](#решение-по-api-доступу)
- [Архитектурное решение](#архитектурное-решение)
- [Этапы развёртывания](#этапы-развёртывания)
- [Важные находки](#важные-находки)
- [Отложенные задачи](#отложенные-задачи)
- [Инциденты (публичные разборы)](#инциденты-публичные-разборы)

---

## Исходные данные

- **VPS**: 2 CPU 3.0 ГГц, ≥4 GB RAM рекомендуется (на ~3 GB без swap и без memory limits sandbox — риск OOM), 60 GB NVMe
- **ОС**: Ubuntu 24.04 LTS
- **AI-провайдеры**: OpenRouter (API-агрегатор — доступ к Claude, GPT, DeepSeek, Gemini, Llama и 300+ моделям через единый ключ)
- **Доступ**: CLI (SSH), Web UI (браузер через SSH-туннель), Telegram-бот (мобильный доступ)
- **Удалённый доступ к gateway/Web UI**: только SSH (gateway слушает localhost; порты OpenClaw не открывать наружу)
- **Мульти-агент**: 5-10 параллельных агентов возможны по конфигу; на малом VPS с Chromium — только с лимитами памяти sandbox
- **Браузерная автоматизация**: обязательна с первого дня
- **Пользователи**: 1 сейчас, 1-2 в будущем
- **Мониторинг**: базовый (безопасность + нагрузка + e2e LLM + audit shell при runtime)
- **Бэкап**: GPG-шифрование, ежедневно
- **Приоритет**: максимальная безопасность

---

## Решение по API-доступу

### Выбор провайдера AI API

**Провайдер**: OpenRouter (openrouter.ai)

**Причина выбора**:
- Прямой доступ к Anthropic/OpenAI может быть ограничен по геолокации
- Банковские карты из санкционных регионов не принимаются напрямую
- OpenRouter — API-агрегатор с нативной интеграцией в OpenClaw
- Доступ к 300+ моделям через один API-ключ
- Автоматический fallback при падении провайдера
- Нет прямого контракта с провайдером — ниже риск бана по геолокации

**Старт**: бесплатные модели с поддержкой tool calling (обязательно для OpenClaw)

**Риски**:
- Блокировка аккаунта OpenRouter: **низкий** (нет гео-ограничений в ToS)
- Отказ отдельных моделей по геолокации: **средний** (секция 5.7 ToS — передача страны провайдерам)
- Будущее ужесточение санкций: **неизвестно**

**Смягчение**:
- При отказе одной модели — переключение на другую
- OpenRouter — агрегатор, не зависим от одного провайдера
- Исходящий HTTP-прокси для LLM (этап 12), если провайдер режет IP дата-центра

**Конфигурация в OpenClaw**:

```bash
openclaw onboard --auth-choice apiKey --token-provider openrouter --token "$OPENROUTER_API_KEY" --install-daemon
```

**Рекомендованные модели**:
- **Для оркестрации**: Claude Sonnet 4.5
- **Для рутины**: DeepSeek R1 (бесплатно)
- **Для кода/анализа**: GPT-4o — баланс цена/качество
- **Для драфтов**: Gemini 2.0 Flash (бесплатно)

---

## Архитектурное решение

```
┌──────────────────────────────────────────────────────────────┐
│                     Публичный интернет                       │
│  ┌────────────────┐          ┌──────────────────────────┐    │
│  │ Telegram Bot   │          │ OpenRouter API aggregator │   │
│  │ API            │          │                          │   │
│  └────────────────┘          └──────────────────────────┘    │
└──────────┬──────────────────────────────┬───────────────────┘
           │ outbound HTTPS               │ HTTPS (через HTTP-прокси при необходимости)
           │                              │
┌──────────┼──────────────────────────────┼───────────────────┐
│          │           VPS                │                   │
│  ┌───────▼──────────────────────────────▼──────────┐        │
│  │ UFW Firewall                                    │        │
│  │ └─ SSH :22 (key-only) — единственный вход       │        │
│  └─────────────────────────────────────────────────┘        │
│                       │                                      │
│  ┌────────────────────▼───────────────────────────┐         │
│  │          OpenClaw Stack                        │         │
│  │  ┌─────────────────────────────────────────┐   │         │
│  │  │ Gateway :18789 (127.0.0.1 only)         │   │         │
│  │  └──┬──────────────────────────────────┬───┘   │         │
│  │     │                                  │       │         │
│  │  ┌──▼────────┐  ┌────────────┐  ┌─────▼─────┐ │         │
│  │  │ Web UI    │  │ Telegram   │  │ Headless  │ │         │
│  │  │ :18790    │  │ channel    │  │ Chromium  │ │         │
│  │  │(localhost)│  │ (+ optional│  │ (sandbox) │ │         │
│  │  └───────────┘  │  .proxy)   │  └───────────┘ │         │
│  │                  └────────────┘                │         │
│  │  ┌──────────────────────────────────────────┐ │         │
│  │  │ Docker Sandbox (mode=all) + memory limits│ │         │
│  │  └──────────────────────────────────────────┘ │         │
│  │  ┌──────────────────────────────────────────┐ │         │
│  │  │ Local HTTP proxy (e.g. Privoxy :8118)    │ │         │
│  │  │  → SOCKS upstream (WARP / SSH-SOCKS / …) │ │         │
│  │  └──────────────────────────────────────────┘ │         │
│  └────────────────────────────────────────────────┘         │
│                                                              │
│  Admin laptop ── SSH -L … ──→ localhost Web UI / CLI         │
│                                                              │
│  Security: fail2ban, UFW deny-all-incoming, auth token,      │
│  .env chmod 600, spending limit, key rotation, npm pin       │
│  Monitoring: cron 5min + selfheal + e2e LLM + shell audit    │
└──────────────────────────────────────────────────────────────┘
```

### Ключевые архитектурные решения

1. **OpenClaw НЕ выходит в публичный интернет как сервис**: gateway и Web UI слушают только `127.0.0.1`. Открыт только SSH. Доступ к Web UI/CLI с ноутбука — через SSH-туннель.

2. **Telegram** — основной канал мобильного доступа. Бот подключается к Telegram Bot API outbound (long polling). Входящих соединений на VPS для Telegram не требуется.

3. **Два независимых исходящих прокси-пути** (часто путают):
   - LLM / OpenRouter: `HTTPS_PROXY` на процессе gateway
   - Telegram **media** download: `channels.telegram.proxy`  
   См. [incident_telegram_media_proxy_2026-03-14.md](incident_telegram_media_proxy_2026-03-14.md).

4. **Docker sandbox mode "all"** — изоляция привилегий и ФС. **Не заменяет** cgroup memory limits; без лимитов Chromium может OOM-ить хост. См. [incident_sandbox_oom_2026-04-10.md](incident_sandbox_oom_2026-04-10.md).

5. **OpenRouter** — единая точка доступа к AI-моделям.

6. **`group:runtime` (exec/bash)** — по умолчанию запрещён. Условная разблокировка только при работающем sandbox + явный allow в `tools.sandbox.tools.allow` + правила Safety в AGENTS.md + hourly audit логов команд.

### Ресурсная оценка

**2 CPU, 4 GB** — разумный старт для **одного** агента:
- 1–3 сессии без тяжёлого параллельного Chromium
- Облачные LLM (OpenRouter)

**Сигналы для масштабирования** (больше CPU/RAM) или ужесточения лимитов:
- RAM > 85% постоянно (5+ минут)
- CPU load average > 80% (1 min avg)
- Два и более агента с browser automation на одном хосте без Docker memory limits
- OOM killer в `dmesg` по процессам `chrome` / `openclaw-gateway`

---

## Этапы развёртывания

### Этап 0. Подготовка (до VPS)

**Что делаем:**
- Заказать VPS, Ubuntu 24.04 LTS (≥4 GB RAM предпочтительно)
- Создать Telegram-бота через @BotFather, получить bot token
- Прописать DNS: A-запись домена → IP VPS (если домен нужен для SSH/почты; для OpenClaw не обязателен)
- Зарегистрироваться на openrouter.ai, получить API-ключ

**Результат:** VPS доступен по SSH, Telegram-бот готов, API-ключ OpenRouter получен.

### Этап 1. Hardening VPS (безопасность ОС)

**Что делаем:**
1. Обновить систему: `apt update && apt upgrade -y`
2. Создать рабочего пользователя (не root)
3. Настроить SSH:
   - Только key-based аутентификация (отключить пароли)
   - Отключить root login
   - Изменить порт SSH (опционально, снижает шум в логах)
4. Установить и настроить UFW:
   - `default deny incoming`, `default allow outgoing`
   - Разрешить только SSH
5. Установить fail2ban (защита от brute-force SSH)
6. Включить автообновления безопасности: `unattended-upgrades`
7. Настроить logrotate для системных логов

**Результат:** VPS принимает только SSH по ключу. Всё остальное — закрыто.

### Этап 2. Docker

**Что делаем:**
1. Установить Docker Engine (из официального репозитория Docker, не `docker.io` из Ubuntu)
2. Добавить рабочего пользователя в группу `docker`
3. Настроить Docker daemon:
   - Отключить userland-proxy
   - Ограничить логи контейнеров (max-size, max-file)
   - Не привязывать порты контейнеров к `0.0.0.0`
4. Заранее продумать memory limits для sandbox-контейнеров OpenClaw (применить после включения sandbox)

**Результат:** Docker готов, настроен безопасно.

### Этап 3. Node.js

**Что делаем:**
1. Установить Node.js 22 LTS через NodeSource
2. Проверить версию: `node -v`, `npm -v`

**Результат:** Runtime готов.

### Этап 4. Удалённый доступ к Web UI / CLI (SSH-туннель)

**Что делаем:**
1. Убедиться, что gateway будет слушать только `127.0.0.1` (этап 6)
2. С ноутбука открыть туннель, например:
   ```bash
   ssh -L 18789:127.0.0.1:18789 -L 18790:127.0.0.1:18790 <user>@<vps-host>
   ```
3. Открыть Web UI на `http://127.0.0.1:18790` на ноутбуке
4. Не публиковать порты 18789/18790 в UFW и не биндить gateway на `0.0.0.0`

**Результат:** Админ-доступ к gateway/Web UI только через SSH. Мобильный чат — через Telegram (этап 7), без открытия портов OpenClaw.

### Этап 5. Установка OpenClaw

**Что делаем:**

1. `npm install -g openclaw@<VERSION>` (фиксированная версия — не `@latest`)
2. Запустить onboarding с OpenRouter:
   ```bash
   openclaw onboard --auth-choice apiKey --token-provider openrouter --token "$OPENROUTER_API_KEY" --install-daemon
   ```
   - Пропустить настройку мессенджеров (Telegram подключим позже)
3. Проверить, что systemd user unit создан и gateway стартует
4. Тест: отправить запрос через CLI к бесплатной модели

**Результат:** OpenClaw установлен, daemon работает, подключён к OpenRouter.

### Этап 6. Безопасная конфигурация OpenClaw

**Что делаем:**

1. **Привязка только к localhost**: в `~/.openclaw/openclaw.json` указать `host: "127.0.0.1"` (не `0.0.0.0`, не публичный IP)
2. **Auth token**: сгенерировать (`openssl rand -hex 32`), указать в конфиге
3. **API-ключ OpenRouter**:
   - Создать `~/.openclaw/.env` с ключом: `OPENROUTER_API_KEY=sk-or-v1-...`
   - `chmod 600 ~/.openclaw/.env`
   - В `openclaw.json` секция `env` — ссылка `${OPENROUTER_API_KEY}` (поддерживается)
   - В `auth-profiles.json` — **реальный ключ** (подстановка переменных НЕ поддерживается)
   - Ключ в `credentials.openrouter`, НЕ в `skills.entries`
   - **Не хранить ключ в `.bak` файлах** — удалять бэкапы конфигов, содержащие ключи
4. **Права на файлы**:
   - `chmod 700 ~/.openclaw/`
   - `chmod 700 ~/.openclaw/agents/main/agent/`
   - `chmod 600 ~/.openclaw/openclaw.json`
   - `chmod 600 ~/.openclaw/.env`
   - `chmod 600 ~/.openclaw/agents/main/agent/auth-profiles.json`
5. **Docker sandbox mode "all"**: все операции внутри контейнеров; задать memory limits на sandbox
6. **Политика доступа**: `denyByDefault: true`, whitelist конкретных инструментов
7. **`group:runtime` (exec, bash)**:
   - **По умолчанию запретить** (`tools.deny` включает `group:runtime`)
   - **Условная разблокировка** (если агенту нужен shell):
     1. Убедиться, что sandbox реально работает (`openclaw sandbox explain` / `docker ps`)
     2. Убрать `group:runtime` из `tools.deny` **и** добавить `group:runtime` в `tools.sandbox.tools.allow` — нужны **оба** места, иначе агент не видит bash/exec
     3. Добавить секцию Bash/Shell Safety в `AGENTS.md` workspace
     4. Включить hourly-скрипт аудита команд агента (паттерны `rm -rf`, `curl|sh`, запись в `/etc/` и т.п.) → Telegram-алерт
8. **Browser config**: `headless: true`, порт на localhost
9. **Spending limit на API-ключе OpenRouter**
10. **Ротация API-ключа** (раз в 30 дней или при подозрении на утечку)
11. **Ротация auth token gateway** (раз в 30 дней)
12. **Supply chain**: pin версии OpenClaw, `npm audit`, снапшот VPS перед обновлением, фиксированные теги Docker-образов

**Результат:** OpenClaw на localhost, auth token, ключ в `.env`, sandbox с лимитами памяти, runtime по умолчанию закрыт.

### Этап 7. Telegram-бот (чат с агентом)

**Что делаем:**
1. Создать **отдельного** Telegram-бота через @BotFather (НЕ тот, что для алертов)
2. Настроить в OpenClaw канал Telegram: указать `botToken` в `channels.telegram`
3. Настроить `allowFrom` — только ваш Telegram ID (формат: `tg:ЧИСЛО`)
4. Настроить `dmPolicy: "pairing"` — бот отвечает только в личных сообщениях
5. Если скачивание voice/file падает с `MediaFetchError`, а текст ещё ходит — задать `channels.telegram.proxy` на локальный HTTP-прокси (этап 12). Не путать с `HTTPS_PROXY` для LLM.
6. Проверить: текст **и** голосовое сообщение

**Два Telegram-бота:**
- **Бот алертов** — односторонние уведомления от cron-скриптов
- **Бот чата** — двусторонний чат с агентом через OpenClaw

**Результат:** Мобильный доступ к OpenClaw через Telegram.

### Этап 8. Браузерная автоматизация

**Что делаем:**

1. Установить Chromium через Playwright (`npx playwright install chromium`) в пользовательское пространство
2. Установить системные зависимости (`sudo apt install` — libatk, libcups, libgbm, libcairo, libpango, libasound и др.)
3. Конфигурация в `openclaw.json`:
   ```json
   {
     "browser": {
       "executablePath": "<PATH_TO_PLAYWRIGHT_CHROMIUM>",
       "headless": true,
       "noSandbox": true,
       "defaultProfile": "openclaw"
     }
   }
   ```
4. Тест: `openclaw browser open https://example.com` + `openclaw browser screenshot`
5. Убедиться, что sandbox-контейнеры с Chromium имеют memory limits (см. OOM-инцидент)

⚠️ **Важно**: `noSandbox: true` обязателен для headless VPS без графической среды.

**Результат:** Браузерная автоматизация работает без риска съесть всю RAM хоста при корректных лимитах.

### Этап 9. Мульти-агент

**Что делаем:**

1. Переключить на платную модель с поддержкой tool calling
2. Настроить модель субагентов (`agents.defaults.subagents.model`)
3. Настроить fallback-модели
4. Профиль инструментов: `coding`; `group:runtime` — по политике этапа 6
5. Убрать `sessions_send` из deny-списка (нужен для мульти-агента)
6. Тест: spawn субагентов параллельно
7. **Перед вторым агентом на том же VPS**: пересчитать RAM (Chromium × N) и выставить memory limits / swap / апгрейд

**Результат:** Мульти-агентная работа настроена без скрытого OOM-риска.

### Этап 10. Мониторинг

**Что делаем:**

1. Скрипт мониторинга каждые 5 мин: RAM, CPU, swap, диск, gateway, Docker, sandbox, permissions, ports, key leak → Telegram-алерт
2. Self-heal Telegram при storm `stale-socket`: калибровка под idle-частоту платформы (для v2026.3.2: `WINDOW_MINUTES=20`, `THRESHOLD=3`) — см. [incident_telegram_selfheal_2026-03-11.md](incident_telegram_selfheal_2026-03-11.md)
3. E2E-проверка LLM API (например каждые 30 мин) → алерт при сбое OpenRouter/прокси
4. При разблокированном `group:runtime` — hourly audit shell-команд агента
5. logrotate; `docker system prune` еженедельно
6. Cron-напоминание о ротации ключей (ежемесячно)
7. **Чеклист после перезагрузки VPS**:
   - кто слушает локальный SOCKS-порт прокси-цепочки
   - куда Privoxy (или аналог) делает `forward-socks5t`
   - `channels.telegram.proxy` и `HTTPS_PROXY` gateway
   - `openclaw channels status` + тест текста и media

**Результат:** Мониторинг с активным оповещением и проверкой всей цепочки, не только «процесс gateway жив».

### Этап 11. Бэкап

**Что делаем:**

1. GPG-ключевая пара (RSA 4096): приватный ключ — локально, публичный — на VPS
2. Скрипт бэкапа: `tar` → `gpg --encrypt` → `~/backups/`, ротация 7 дней, Telegram-уведомление
3. Бэкапить `~/.openclaw/` (конфиг, ключи, агенты, workspace) + `dpkg --get-selections` + `docker images`
4. Cron ежедневно
5. Скрипт pull-загрузки бэкапов на локальную машину через scp
6. Снапшоты VPS перед каждым обновлением OpenClaw
7. Хранить приватный GPG-ключ бэкапа **вне** VPS (иначе бэкапы невосстановимы)

**Результат:** Ежедневный автоматический бэкап с шифрованием.

### Этап 12. Исходящие прокси (LLM и Telegram media)

**Задача:** два независимых исходящих пути.

#### A. Прокси для LLM / OpenRouter

Нужен, если дата-центр режет Anthropic/OpenAI по IP.

1. SOCKS5 upstream на localhost (Cloudflare WARP, SSH-SOCKS на VPS в другом регионе и т.п.)
2. HTTP-прокси (Privoxy `127.0.0.1:8118`) как обёртка: Node.js undici **не** поддерживает `socks5h://` в `HTTPS_PROXY` (crash: `Invalid URL protocol`)
3. В systemd unit gateway:
   ```ini
   Environment=HTTPS_PROXY=http://127.0.0.1:8118
   Environment=HTTP_PROXY=http://127.0.0.1:8118
   Environment=NO_PROXY=localhost,127.0.0.1,::1
   ```
4. Privoxy: `forward-socks5t / 127.0.0.1:<SOCKS_PORT> .` — порт должен указывать на **живой** upstream
5. Fallback: Gemini / open-source модели без прокси, если SOCKS нестабилен

#### B. Прокси для Telegram media

Отдельно от A:

```json
{
  "channels": {
    "telegram": {
      "proxy": "http://127.0.0.1:8118"
    }
  }
}
```

См. [incident_telegram_media_proxy_2026-03-14.md](incident_telegram_media_proxy_2026-03-14.md).

#### C. Конфликт портов после reboot

Локальные VPN/прокси-сервисы могут перехватить SOCKS-порт; Privoxy продолжит слать трафик в мёртвый upstream → gateway «up», Telegram «down». Проверять владельца порта и forward-target после каждой перезагрузки. См. [incident_sandbox_oom_2026-04-10.md](incident_sandbox_oom_2026-04-10.md).

**Результат:** LLM и Telegram media ходят через рабочие исходящие пути.

---

## Порядок этапов

```
Этап 0  Подготовка
Этап 1  Hardening VPS
Этап 2  Docker
Этап 3  Node.js
Этап 4  SSH-туннель для Web UI (проверка доступа)
Этап 5  Установка OpenClaw
Этап 6  Безопасная конфигурация
    ↓
Этап 10 Мониторинг + алерты
    ↓
Этап 11 Бэкап
    ↓
Этап 7  Telegram-бот (чат с агентом)
    ↓
Этап 8  Браузерная автоматизация
    ↓
Этап 9  Мульти-агент
    ↓
Этап 12 Прокси LLM + Telegram media (если нужны)
```

**Логика**: сначала безопасность и наблюдаемость, затем функции. Без мониторинга атаки и OOM не видны вовремя; без бэкапа восстановление невозможно.

---

## Важные находки

### Требование tool calling

**OpenClaw требует от модели поддержки tool/function calling.** Модели без этой возможности молча не работают — агент завершается без вывода и без ошибки в TUI.

Перед сменой модели проверять поддержку tools через curl-тест с параметром `"tools"`.

### Геоблокировка провайдеров через OpenRouter

При размещении VPS в регионах с санкционными ограничениями:
- Anthropic и OpenAI могут возвращать 403 через OpenRouter
- Google (Gemini) и open-source модели работают без ограничений
- Прокси с IP из незаблокированного региона снимает блокировку
- Блокировка привязана к IP входящего запроса, не к аккаунту OpenRouter

### Побочный эффект `openclaw config set`

При каждом вызове `openclaw config set`:
- Переменная `${OPENROUTER_API_KEY}` в секции `env` заменяется на реальное значение ключа
- Права `openclaw.json` сбрасываются с `600` на `664`

Решение: использовать `jq` для изменения конфига вместо `openclaw config set`, затем `chmod 600`.

### Два места конфига для `group:runtime`

Пустой `tools.deny` недостаточен: нужен также `tools.sandbox.tools.allow` с `group:runtime`, иначе агент не видит bash/exec при живом sandbox.

### `write` + `encoding: "base64"`

В проверенной версии OpenClaw инструмент `write` с `encoding: "base64"` сохраняет строку как текст и **не** декодирует в бинарный файл. Обход: записать base64 текстом, затем `base64 -d` через runtime (если разрешён).

### Selfheal Telegram

Idle `stale-socket` ~каждые 35 мин на v2026.3.2 — норма. Окно selfheal шире этого интервала при низком THRESHOLD → ложные restart+flush. Калибровка: см. инцидент 11.03.2026.

---

## Отложенные задачи

1. **Разведка MCP-интеграций**
2. **Ollama на отдельном сервере** (8+ GB RAM)
3. **Расширенный мониторинг** (Uptime Kuma и др.)
4. **Многопользовательский доступ** — `allowedUsers`, отдельные auth token, роли
5. **SSL-сертификат и nginx** — только если когда-либо понадобится публичный Web UI (сейчас не рекомендуется)
6. **Разделение пользователей** — gateway от отдельного системного пользователя, API-ключ изолирован
7. **Обёртка над `openclaw config set`** — восстановление `${VAR}` и `chmod 600`
8. **Жёсткие Docker memory limits для sandbox** — если платформа не задаёт их из коробки
9. **Swap или апгрейд RAM** при 2+ агентах с Chromium
10. **Фикс stale-socket при активном LLM** — обновление OpenClaw после стабильного релиза с фиксом (отслеживание PR #43252)

---

## Инциденты (публичные разборы)

| Дата | Файл | Суть |
|------|------|------|
| 2026-03-11 | [incident_telegram_selfheal_2026-03-11.md](incident_telegram_selfheal_2026-03-11.md) | Selfheal + stale-socket → 3 ч даунтайма Telegram |
| 2026-03-14 | [incident_telegram_media_proxy_2026-03-14.md](incident_telegram_media_proxy_2026-03-14.md) | MediaFetchError; нужен `channels.telegram.proxy` |
| 2026-04-10 | [incident_sandbox_oom_2026-04-10.md](incident_sandbox_oom_2026-04-10.md) | OOM Chromium в sandbox; SSH мёртв; проверка proxy после reboot |

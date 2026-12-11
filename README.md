# USAS Assignment Notifier (USAS DueBot)

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)
![PTB](https://img.shields.io/badge/python--telegram--bot-v22.5-2AABEE)
![aiohttp](https://img.shields.io/badge/aiohttp-Async%20HTTP-005571)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-red)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)

<div align="center">
  <img src="assets/preview.png" alt="USAS Assignment Notifier Preview" width="200">
</div>

[**Try it live on Telegram**](https://t.me/usas_duebot) | [**Video tutorial on YouTube**](https://www.youtube.com/watch?v=Szl-VaEdc08&pp=ygULdXNhcyBkdWVib3Q%3D)

A secure async Telegram bot for USAS students that monitors LMS assignments and sends deadline reminders at 3 days, 2 days, and within 24 hours.

> [!NOTE]
> **Security-first design**: LMS credentials and session cookies are encrypted with Fernet before storage, and plaintext credentials are only used in-memory during login. Inactive accounts are deleted after 90 days. See [PRIVACY.md](PRIVACY.md).

## Core Features & Capabilities

<p align="center">
  <img src="./assets/features-overview.png" alt="USAS DueBot feature overview" width="100%">
</p>

- Async event-driven polling with `python-telegram-bot`, `asyncio`, and `aiohttp`.
- Secure LMS account linking:
  - LMS credential validation during registration.
  - Encrypted credential storage (`FERNET_KEY`).
  - Session cookie reuse with self-healing re-login.
- Smart assignment notifications:
  - New assignment alerts.
  - Countdown reminders at 3 days, 2 days, and within 24 hours.
  - Deduped notifications (no repeated stage spam).
  - Real submission-status check from assignment pages (reminders stop once submitted).
- Manual scan via `/check` (or **Check Now** button).
- Admin tools:
  - User stats/list, poll-all-now, maintenance mode, ban/unban, DB backup.
  - Daily activity log report auto-send.

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/zis3c/USAS-Assignment-Notifier.git
   cd USAS-Assignment-Notifier
   ```

2. **Create and activate virtual environment**

   ```bash
   python -m venv .venv
   # Windows PowerShell
   .\.venv\Scripts\Activate.ps1
   # Linux/macOS
   # source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment**

   ```bash
   copy .env.example .env   # Windows
   # cp .env.example .env   # Linux/macOS
   ```

5. **Generate `FERNET_KEY`**

   ```bash
   python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
   ```

   Paste that value into `.env`.

6. **Run bot**

   ```bash
   python bot.py
   ```

   or:

   ```powershell
   .\run.ps1
   ```

## Environment Variables

Core:

- `BOT_TOKEN` - Telegram bot token from [@BotFather](https://t.me/BotFather)
- `FERNET_KEY` - Encryption key for LMS credentials/cookies
- `LMS_BASE_URL` - Default: `https://lms.usas.edu.my` (can be pointed to another compatible Moodle instance)
- `LMS_ALLOW_INSECURE_SSL` - Default `false` (keep TLS verification ON in production)
- `LMS_CA_BUNDLE` - Optional custom CA bundle path for LMS TLS verification

Polling and reminders:

- `POLL_INTERVAL_SECONDS` - Auto scan interval (default `3600`)
- `MAX_CONCURRENCY` - Concurrent user polling limit
- `POLL_BATCH_SIZE` - Max due users claimed per poll tick
- `POLL_TICK_SECONDS` - Scheduler tick interval for due-user claiming
- `POLL_JITTER_SECONDS` - Random spread for `next_poll_at` scheduling
- `POLL_LOCK_TTL_SECONDS` - Claim lock timeout for worker safety
- `POLL_FAILURE_BACKOFF_MAX_SECONDS` - Max retry backoff after repeated failures
- `EVENT_HORIZON_DAYS` - LMS event horizon window
- `REMINDER_INTERVAL_SECONDS` - Generic reminder cooldown
- `REGISTER_MAX_ATTEMPTS` - Failed registration-login attempts before lockout
- `REGISTER_LOCKOUT_SECONDS` - Lockout duration after too many failed attempts
- `INACTIVE_USER_RETENTION_DAYS` - Days before an inactive account is deleted (default `90`)

Admin and logs:

- `ADMIN_ID` - Telegram numeric user ID of admin
- `DAILY_LOG_HOUR` / `DAILY_LOG_MINUTE` - Daily activity report time (Asia/Kuala_Lumpur)
- `LOG_FILE_PATH` - Bot runtime log path
- `ACTIVITY_LOG_PATH` - User activity log path

Database:

- `DB_PATH` - SQLite path for local mode
- `DATABASE_URL` - PostgreSQL URL (uses asyncpg dialect automatically)
- `MIGRATION_BATCH_SIZE` - Batch size for SQLite -> PostgreSQL migration script

Server runtime:

- `PORT` - Local health endpoint port (default `10000`)
- `PUBLIC_BASE_URL` - Optional public URL for health self-ping

## Self-Hosting and Deployment

You can self-host this bot on any VPS or container platform using polling mode:

### Option 1: Docker

```bash
docker build -t usas-assignment-notifier .
docker run -d --name assignment-notifier --env-file .env -v $(pwd)/data:/app/data -v $(pwd)/logs:/app/logs usas-assignment-notifier
```

### Option 2: Linux VPS (`systemd`)

1. Clone the repo on your server and install dependencies in a virtual environment.
2. Create `.env` from `.env.example` (never commit secrets).
3. Keep `PUBLIC_BASE_URL` empty for polling mode.
4. Create a `systemd` service pointing to your repo path and `.venv/bin/python bot.py`, then enable it:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now assignment-notifier
   ```

For automated SSH deployment via GitHub Actions (`.github/workflows/deploy-tencent.yml`), see [AUTO_DEPLOY.md](AUTO_DEPLOY.md).

## Project Structure

```text
USAS-Assignment-Notifier/
|- bot.py                    # Application entrypoint, handlers, scheduler bootstrap
|- run.ps1                   # Windows launcher
|- requirements.txt          # Python dependencies
|- Dockerfile                # Container build config
|- .env.example              # Environment template
|- data/                     # SQLite database (local)
|- logs/                     # Runtime and activity logs
`- src/
   |- config.py              # Environment loading and runtime constants
   |- crypto.py              # Fernet encryption/decryption helpers
   |- database.py            # Async SQLAlchemy engine + migrations
   |- models.py              # ORM models (users, user_events, settings)
   |- handlers.py            # Telegram command/button/conversation handlers
   |- jobs.py                # Polling jobs, reminders, daily logs
   |- lms_client.py          # LMS login/session/events/submission checks
   |- keyboards.py           # Reply/inline keyboard layouts
   |- strings.py             # User-facing text constants
   `- logging_utils.py       # Activity logging
```

## Commands

| Command | Description |
| :-------- | :------------ |
| `/start` | Open main menu |
| `/register` | Link LMS account |
| `/status` | Show linked account and last scan |
| `/check` | Trigger immediate LMS scan |
| `/help` | Show usage guide |
| `/logout` | Logout and disable account |
| `/unregister` | Alias of `/logout` |

### Admin Commands

| Command | Description |
| :-------- | :------------ |
| `/admin` | Open admin dashboard |
| `/logs` | Download activity log file |

## How It Works

1. User registers with matric number and LMS password.
2. Bot verifies LMS login before saving credentials.
3. Credentials are encrypted and stored; session cookie is reused when possible.
4. Scheduler ticks frequently and claims due users from DB queue state (`next_poll_at`).
5. Bot sends:
   - New assignment alerts
   - Countdown reminders (3d/2d/within 24h)
   - Manual pending reminders on **Check Now**
6. Before sending pending reminders, bot checks assignment page status to skip already submitted work.

Logout behavior:

- `/logout` removes the user record and linked assignment metadata from the database.

## Troubleshooting

- **No auto daily logs**
  - Ensure `ADMIN_ID` is set correctly.
  - Ensure `ACTIVITY_LOG_PATH` exists and has content.
- **LMS login fails**
  - Recheck matric/password and LMS accessibility.
- **Windows dependency issues**
  - Use Python 3.10 or 3.11 virtual environment.

## Additional Docs

- [AUTO_DEPLOY.md](AUTO_DEPLOY.md)
- [MIGRATION_RUNBOOK.md](MIGRATION_RUNBOOK.md)
- [INSTALLATION.md](INSTALLATION.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [SECURITY.md](SECURITY.md)
- [PRIVACY.md](PRIVACY.md)
- [LICENSE](LICENSE)

<center>Built with 🔥 by <b>@zis3c</b></center>

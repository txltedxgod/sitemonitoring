# Site Monitor

[English](README.md) · [Українська](README.uk.md)

A self-hosted site uptime monitoring service built with **FastAPI**, **APScheduler**, **SQLAlchemy 2.0 (async)**, **SQLite**, and **httpx**. It checks configured URLs on schedule, records check history, computes uptime statistics, and sends Telegram alerts on status transitions.

## Features

- **Scheduled HTTP checks**: Background APScheduler ticks validate configured URLs and expected HTTP status codes.
- **Uptime & history**: Tracks 24h, 7d, and all-time uptime, average response time, and check logs.
- **Web dashboard**: Server-rendered UI with light-default / dark theme toggle and English / Ukrainian localization (`localStorage`).
- **Telegram alerts**: Sends status change notifications when `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are set.
- **Health endpoint**: `GET /health` returns service liveness status and version.

## Quick start

Requires Python 3.11+.

```bash
cp .env.example .env
docker compose up --build
```

Or run locally:

```bash
cp .env.example .env
python -m venv .venv
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open `http://localhost:8000/` for the dashboard or `http://localhost:8000/health` for the health check.

## Testing

```bash
pip install -r requirements-dev.txt
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)

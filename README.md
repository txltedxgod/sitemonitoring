# Site Monitor

[English](README.md) · [Українська](README.uk.md)

A self-hosted site uptime monitoring service built with **FastAPI**, **APScheduler**, **SQLAlchemy 2.0 (async)**, **SQLite**, and **httpx**. It checks configured URLs on schedule, records check history, computes uptime statistics, and sends Telegram alerts on status transitions.

## Quick start

```bash
cp .env.example .env
docker compose up --build
```

Or run locally:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## License

[MIT](LICENSE)

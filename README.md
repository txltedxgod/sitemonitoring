# sitemonitoring

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/sitemonitoring/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/sitemonitoring/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

A self-hosted site uptime monitoring service built with **FastAPI**, **APScheduler**, **SQLAlchemy 2.0 (async)**, **SQLite**, and **httpx**. It checks configured URLs on schedule, records check history, computes uptime statistics, and sends Telegram alerts on status transitions.

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `6` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
app/ (__init__.py, config.py, database.py, main.py...)
data/
docker-compose.yml
docs/
pyproject.toml
requirements-dev.txt
requirements.txt
tests/ (test_app_flows.py, test_monitor_engine.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `GET /`
- `POST /sites`
- `GET /sites/{site_id}`
- `POST /sites/{site_id}/check-now`
- `POST /sites/{site_id}/delete`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)

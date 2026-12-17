# sitemonitoring

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/sitemonitoring/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/sitemonitoring/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Self-hosted сервіс моніторингу доступності сайтів на базі **FastAPI**, **APScheduler**, **SQLAlchemy 2.0 (async)**, **SQLite** та **httpx**. Перевіряє вказані URL за розкладом, веде історію перевірок, рахує статистику аптайму й надсилає сповіщення в Telegram при зміні статусу.

## Ключові особливості

- **Чітка структура на Python** — основні компоненти зосереджені в `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.
- **HTTP API** — надає `6` маршрутів, зокрема `GET /health`.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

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

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Ендпоїнти API

- `GET /health`
- `GET /`
- `POST /sites`
- `GET /sites/{site_id}`
- `POST /sites/{site_id}/check-now`
- `POST /sites/{site_id}/delete`

## Тестування

```bash
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)

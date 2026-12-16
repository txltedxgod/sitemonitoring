# Site Monitor

[English](README.md) · [Українська](README.uk.md)

Self-hosted сервіс моніторингу доступності сайтів на базі **FastAPI**, **APScheduler**, **SQLAlchemy 2.0 (async)**, **SQLite** та **httpx**. Перевіряє вказані URL за розкладом, веде історію перевірок, рахує аптайм і надсилає сповіщення в Telegram при зміні статусу.

## Швидкий старт

```bash
cp .env.example .env
docker compose up --build
```

Або локально:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Ліцензія

[MIT](LICENSE)

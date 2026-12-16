# Site Monitor

[English](README.md) · [Українська](README.uk.md)

Self-hosted сервіс моніторингу доступності сайтів на базі **FastAPI**, **APScheduler**, **SQLAlchemy 2.0 (async)**, **SQLite** та **httpx**. Перевіряє вказані URL за розкладом, веде історію перевірок, рахує статистику аптайму й надсилає сповіщення в Telegram при зміні статусу.

## Можливості

- **Періодичні HTTP-перевірки**: Фоновий планувальник APScheduler перевіряє вказані URL та очікувані HTTP-коди відповіді.
- **Аптайм та історія**: Підраховує аптайм за 24 год, 7 дн. і весь час, середній час відповіді та журнал перевірок.
- **Вебдашборд**: Серверний інтерфейс зі світлою темою за замовчуванням, перемикачем темної теми та локалізацією EN / UK (`localStorage`).
- **Telegram-сповіщення**: Надсилає алерти про зміну статусу, якщо вказано `TELEGRAM_BOT_TOKEN` і `TELEGRAM_CHAT_ID`.
- **Healthcheck**: `GET /health` повертає статус сервісу та версію.

## Швидкий старт

Потрібен Python 3.11+.

```bash
cp .env.example .env
docker compose up --build
```

Або локально:

```bash
cp .env.example .env
python -m venv .venv
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Відкрийте `http://localhost:8000/` для дашборду або `http://localhost:8000/health` для перевірки стану.

## Тестування

```bash
pip install -r requirements-dev.txt
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)

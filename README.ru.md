[English](README.md) | **Русский** | [Deutsch](README.de.md)

# Асинхронный сервис обработки платежей

Учебный сервис на FastAPI, PostgreSQL и RabbitMQ. API принимает платёж и сразу отвечает `202 Accepted`; фоновый consumer эмулирует шлюз, сохраняет результат и отправляет webhook.

## Возможности

- FastAPI API, авторизация `X-API-Key` и Idempotency-Key.
- Transactional outbox и подтверждённые persistent-сообщения RabbitMQ.
- Сохранённое состояние повторов, webhook с backoff и dead-letter очередь.
- Миграции Alembic и Docker Compose.

## Архитектура

Одна кодовая база запускается отдельными процессами API, outbox publisher и consumer. PostgreSQL хранит состояние, RabbitMQ доставляет события.

```mermaid
flowchart LR
    Client[Клиент] --> API[FastAPI API]
    API -->|одна транзакция| DB[(PostgreSQL payments + outbox)]
    DB --> Outbox[Публикатор outbox]
    Outbox -->|подтверждённое сообщение payments.new| MQ[(RabbitMQ)]
    MQ --> Consumer[Payment consumer]
    Consumer --> Gateway[Эмулятор шлюза]
    Consumer -->|результат| DB
    Consumer -->|HTTP POST| Webhook[Webhook клиента]
    Consumer -->|после 3 технических ошибок| DLQ[(payments.dlq)]
```

API сохраняет платёж и outbox-событие одной транзакцией. Публикатор отмечает событие после подтверждения брокера. Consumer проверяет состояние перед повторным вызовом шлюза, а результат записывается до webhook.

## Запуск

```bash
cp .env.example .env
docker-compose up -d --build --wait --wait-timeout 120
docker-compose logs -f api outbox consumer
docker-compose down
```

Укажите непустой `API_KEY` в `.env`. API и Swagger доступны по адресам <http://127.0.0.1:8000> и <http://127.0.0.1:8000/docs>.

## Тесты

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest payment_service/tests -q
```

Интеграционные тесты требуют отдельные PostgreSQL и RabbitMQ и переменные `TEST_DATABASE_URL` и `TEST_RABBITMQ_URL`; не используйте production-подключения.

## Ограничения

Это учебный сервис с эмулятором шлюза. Используется at-least-once, а не exactly-once доставка. Для production нужны идемпотентность провайдера, аутентификация webhook, SSRF-защита, наблюдаемость и процедура повторной обработки DLQ.

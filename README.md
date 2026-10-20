**English** | [Русский](README.ru.md) | [Deutsch](README.de.md)

# Asynchronous Payment Service

An educational payment-processing service using FastAPI, PostgreSQL and RabbitMQ. The API accepts a payment request and returns `202 Accepted`; a background consumer emulates a gateway, stores the result and sends a webhook.

## Features

- FastAPI create/read endpoints and `X-API-Key` authentication.
- Idempotency keys for safe retries and conflict detection.
- Transactional outbox with confirmed persistent RabbitMQ messages.
- Durable retry state, webhook backoff and an explicit dead-letter queue.
- Alembic migrations and Docker Compose.

## Architecture

The codebase runs as separate API, outbox and consumer processes. PostgreSQL stores payment state; RabbitMQ transports events.

```mermaid
flowchart LR
    Client[Client] --> API[FastAPI API]
    API -->|transaction| DB[(PostgreSQL payments + outbox)]
    DB --> Outbox[Outbox publisher]
    Outbox -->|confirmed message payments.new| MQ[(RabbitMQ)]
    MQ --> Consumer[Payment consumer]
    Consumer --> Gateway[Mock gateway]
    Consumer -->|result| DB
    Consumer -->|HTTP POST| Webhook[Client webhook]
    Consumer -->|after 3 technical failures| DLQ[(payments.dlq)]
```

The API writes the payment and outbox event in one transaction. The publisher marks it after broker confirmation. The consumer checks durable state before repeating gateway work. The result is stored before webhook delivery.

## Stack

Python 3.11+ · FastAPI · Pydantic v2 · SQLAlchemy 2 async · PostgreSQL · RabbitMQ · FastStream · Alembic · Docker Compose · pytest

## Run

```bash
cp .env.example .env
docker-compose up -d --build --wait --wait-timeout 120
docker-compose logs -f api outbox consumer
docker-compose down
```

Set a non-empty `API_KEY` in `.env`. API and Swagger: <http://127.0.0.1:8000> and <http://127.0.0.1:8000/docs>.

## API example

Use `POST /api/v1/payments` with `X-API-Key` and `Idempotency-Key`; the response is `202 Accepted`. The same request returns the existing payment, while different data with the same key returns `409`. Use `GET /api/v1/payments/<payment_id>` to read a payment.

## Tests

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest payment_service/tests -q
```

Integration tests require dedicated PostgreSQL and RabbitMQ services and the variables `TEST_DATABASE_URL` and `TEST_RABBITMQ_URL`.

## Limitations

This is an educational service with a mock gateway. It uses at-least-once delivery, not exactly-once delivery. Production use would require provider idempotency, webhook authentication, SSRF protection, observability and an operational DLQ replay procedure.

[English](README.md) | [Русский](README.ru.md) | **Deutsch**

# Asynchroner Zahlungsdienst

Ein Lernprojekt mit FastAPI, PostgreSQL und RabbitMQ. Die API nimmt eine Zahlung an und antwortet mit `202 Accepted`; ein Hintergrund-Consumer simuliert das Gateway, speichert das Ergebnis und sendet einen Webhook.

## Funktionen

- FastAPI API mit `X-API-Key` und Idempotency-Key.
- Transactional Outbox und bestätigte, dauerhafte RabbitMQ-Nachrichten.
- Persistenter Wiederholungsstatus, Webhook-Backoff und Dead-Letter-Queue.
- Alembic-Migrationen und Docker Compose.

## Architektur

Eine Codebasis läuft als getrennte Prozesse für API, Outbox-Publisher und Consumer. PostgreSQL speichert den Zahlungsstatus; RabbitMQ transportiert Ereignisse.

```mermaid
flowchart LR
    Client[Kunde] --> API[FastAPI API]
    API -->|eine Transaktion| DB[(PostgreSQL payments + outbox)]
    DB --> Outbox[Outbox-Publisher]
    Outbox -->|bestätigte Nachricht payments.new| MQ[(RabbitMQ)]
    MQ --> Consumer[Payment-Consumer]
    Consumer --> Gateway[Simuliertes Gateway]
    Consumer -->|Ergebnis| DB
    Consumer -->|HTTP POST| Webhook[Webhook des Kunden]
    Consumer -->|nach 3 technischen Fehlern| DLQ[(payments.dlq)]
```

Die API speichert Zahlung und Outbox-Ereignis in einer Transaktion. Der Publisher markiert das Ereignis erst nach der Broker-Bestätigung. Der Consumer prüft den gespeicherten Zustand vor einer Wiederholung; das Ergebnis wird vor dem Webhook gespeichert.

## Start

```bash
cp .env.example .env
docker-compose up -d --build --wait --wait-timeout 120
docker-compose logs -f api outbox consumer
docker-compose down
```

Setzen Sie einen nicht leeren `API_KEY` in `.env`. API und Swagger: <http://127.0.0.1:8000> und <http://127.0.0.1:8000/docs>.

## Tests

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest payment_service/tests -q
```

Integrationstests benötigen eine separate PostgreSQL-Datenbank und einen separaten RabbitMQ-Broker. Verwenden Sie dafür `TEST_DATABASE_URL` und `TEST_RABBITMQ_URL`.

## Einschränkungen

Dies ist ein Lernprojekt mit einem simulierten Gateway. Es verwendet At-least-once- statt Exactly-once-Zustellung. Für den produktiven Einsatz wären Provider-Idempotenz, Webhook-Authentifizierung, SSRF-Schutz, Observability und ein DLQ-Wiederholungsverfahren erforderlich.

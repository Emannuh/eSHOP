# Duka Architecture

Duka is a mobile-first Django 5 store for Kenyan merchants. Pages are server-rendered and made interactive with HTMX, checkout is paid with M-Pesa STK Push, and slow work runs on Celery.

---

## System overview

```mermaid
flowchart LR
    SH["Shopper<br/>browser, mobile-first"] --> NG["Nginx 1.27<br/>static, media, proxy"]
    NG --> WEB["Django 5.1 + Gunicorn<br/>templates, Tailwind, HTMX"]

    WEB --> PG[("PostgreSQL 16")]
    WEB --> RD[("Redis 7")]
    WEB --> DAR["Safaricom Daraja<br/>STK Push, STK Query"]
    DAR -. "POST /payments/callback/" .-> NG

    RD -- "broker" --> CW["Celery worker"]
    BEAT["Celery Beat<br/>DatabaseScheduler"] --> RD
    CW --> PG
    CW --> DAR
    CW --> SMS["Africa's Talking<br/>SMS"]
    CW --> MAIL["Email backend"]
```

| Container | Image / command | Role |
|---|---|---|
| `nginx` | `nginx:1.27-alpine`, `docker/nginx/default.conf` | Serves `/static/` and `/media/`, proxies everything else to Django |
| `web` | `docker/Dockerfile`, Gunicorn | Django app |
| `celery` | `celery -A config.celery worker` | Background tasks |
| `celery-beat` | `celery -A config.celery beat` with `django_celery_beat` | Periodic tasks stored in the database |
| `db` | `postgres:16-alpine` | Orders, products, transactions |
| `redis` | `redis:7-alpine` | Celery broker and results, Django cache (including the cached Daraja OAuth token) |

## Application layer

| App | Responsibility |
|---|---|
| `catalog` | Products, categories, navigation, sitemap, seed command |
| `cart` | Session cart and its context processor |
| `orders` | Checkout, waiting page, status polling, confirmation |
| `payments` | `DarajaService` (OAuth, STK Push, STK Query), `MpesaTransaction`, callback view, pending-payment sweeper |
| `notifications` | Pluggable SMS backends (Africa's Talking, console), order confirmation email and SMS |

Settings are split into `config/settings/base.py`, `local.py` and `production.py`. Production turns on HTTPS redirect and one-year HSTS with preload.

## Checkout and payment flow

```mermaid
sequenceDiagram
    autonumber
    actor S as Shopper
    participant W as Django
    participant D as Daraja
    participant P as Phone
    participant Q as Celery

    S->>W: POST /orders/checkout/
    W->>W: Create order + pending MpesaTransaction
    W->>D: STK Push (OAuth token from Redis cache)
    D->>P: PIN prompt
    W-->>S: /orders/pk/waiting/ (HTMX polls /status/ every 3 s)
    P->>D: PIN entered
    D-->>W: POST /payments/callback/
    W->>W: Row lock: transaction SUCCESS, order PAID, stock reduced
    W->>Q: send_payment_confirmation.delay(order)
    Q-->>S: SMS + email confirmation
    S->>W: /orders/pk/confirmation/

    Note over Q,D: Safety net: Celery Beat runs check_pending_payments,<br/>which queries Daraja for transactions still pending after 60 s
```

## CI pipeline

Defined in [`.github/workflows/ci.yml`](../.github/workflows/ci.yml). Runs on pushes to `main` and `develop` and on pull requests to `main`.

```mermaid
flowchart LR
    EV["push main / develop<br/>PR to main"] --> LINT
    EV --> TEST

    subgraph LINT["Job · Lint"]
        L1["ruff 0.8.4<br/>ruff check ."]
    end

    subgraph TEST["Job · Tests"]
        direction TB
        T0["Service containers<br/>postgres:16, redis:7"]
        T1["Python 3.12 + Node 20"]
        T2["pip install requirements/local.txt"]
        T3["npm run css:build<br/>Tailwind"]
        T4["manage.py migrate"]
        T5["pytest tests/"]
        T0 --> T1 --> T2 --> T3 --> T4 --> T5
    end

    LINT --> BUILD
    TEST --> BUILD

    subgraph BUILD["Job · Build Docker image (main only)"]
        B1["docker build -f docker/Dockerfile"]
    end
```

The pipeline proves the image builds on `main`. It does not push the image or deploy, so releases are done by running the Docker Compose stack on the target host (see the Production Go-Live Checklist in the README).

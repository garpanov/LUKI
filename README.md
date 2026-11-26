<div align="center">

# LUKI

### Crypto portfolio tracking and automated Spot Grid trading in one web app

LUKI is a full-stack service I built for working with a Binance Spot account.
It shows the current portfolio and its history, runs a configurable grid
strategy, keeps a detailed record of every order, and gives an operator the
tools needed to control a closed beta.

[Live application](https://app.garpanov.tech) · Source code is kept in private repositories

[![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Binance](https://img.shields.io/badge/Binance-Spot-F0B90B?logo=binance&logoColor=black)](https://www.binance.com/)

</div>

## What is already working

### Portfolio

- Google OAuth login with server-side sessions and session revocation.
- A Binance Spot connection with encrypted API credentials.
- Current wallet value, asset balances, and daily portfolio change.
- Daily snapshots with week, month, six-month, and one-year history.
- Grid profit charts and paginated trade history.

### Spot Grid trading

- BTC, ETH, SOL, and BNB pairs quoted in USDT or USDC.
- Manual price steps or an automatic step calculated for every new lot.
- Fixed lot sizes and a user-defined limit for open positions.
- A separate worker that reads Binance `bookTicker` data over WebSocket.
- Market buys and take-profit sells with fill and commission accounting.
- Accumulation and later sale of small remainders that cannot be included in a
  normal market order.
- Stop, edit, and restart flows without losing the trading history.

### Operations

- An admin panel for reviewing strategy applications and inspecting users.
- Approval, rejection, and reset actions with an audit trail.
- Prometheus metrics for the API and the grid worker.
- Grafana dashboards for request rate, error rate, latency, worker heartbeat,
  market stream status, and active subscriptions.
- Separate CI pipelines for the backend, frontend, and infrastructure.
- Versioned production deployments, health checks, rollback, and encrypted
  off-server backups.

## The part I spent the most time on

Placing an order is easy when everything works. The harder part is knowing what
happened when Binance times out, the worker restarts, or a response is lost.

Before LUKI sends an order, it saves an execution intent in PostgreSQL and gives
the exchange order a deterministic client ID. A timeout is stored as an unknown
result, not treated as a failed order. The worker then asks Binance for that
exact client ID and reconciles the local state. This prevents a blind retry from
creating a second order.

The same execution path handles normal processing and recovery after a restart.
Database constraints and row locks protect the main state transitions, while
the order, fills, fees, and realized result stay available for audit.

## Checks before an order

The worker takes a fresh order book snapshot immediately before execution. It
rejects or postpones the order when:

- the price signal is stale;
- the market moved back across the grid boundary;
- the spread is too wide;
- top-of-book liquidity is too low;
- the step does not cover fees, estimated slippage, and the minimum profit
  buffer;
- the Spot balance is insufficient;
- the API key has unsafe permissions;
- the required BNB fee reserve is unavailable;
- the global trading switch is off.

Financial calculations use `Decimal`, and monetary columns use PostgreSQL
`NUMERIC`. Exchange values are returned to the frontend as decimal strings, so
JavaScript does not silently change their precision.

## Architecture

```mermaid
flowchart LR
    U[User] --> C[Cloudflare]
    C --> N[Nginx]
    N --> F[Next.js]
    N --> A[FastAPI]
    A --> P[(PostgreSQL)]
    A --> R[(Redis)]
    A --> B[Binance REST API]
    W[Grid worker] --> P
    W --> R
    W --> B
    B -->|bookTicker WebSocket| W
    S[Snapshot worker] --> B
    S --> P
    A --> M[Prometheus]
    W --> M
    M --> G[Grafana]
```

The application is split into three private repositories:

```text
LUKI
├── frontend        Next.js, React, TypeScript, Tailwind CSS, Recharts
├── backend         FastAPI, SQLAlchemy, Alembic, PostgreSQL, Redis
└── infrastructure  Docker Compose, Nginx, CI/CD, monitoring, backups
```

The backend follows one dependency direction:

```text
API -> service -> repository -> database
```

Routes deal with HTTP and authorization. Services own the business rules.
Repositories contain database queries. Workers use the same models and
persistence layer, so trading state stays in one place.

PostgreSQL is the source of truth for users, subscriptions, trading state,
orders, fills, portfolio snapshots, and audit events. Redis is used for
sessions, short-lived portfolio caching, distributed API limits, and a shared
Binance request-weight limiter.

## Security decisions

- Binance secrets are encrypted with authenticated encryption before storage.
- The encryption key lives outside the repository and is mounted read-only in
  production.
- API keys with withdrawals, transfers, margin, futures, or options enabled are
  rejected.
- Secrets are not returned by the API and are kept out of logs and admin pages.
- Sessions use secure HTTP-only cookies. OAuth uses state, PKCE, and trusted
  redirect validation.
- User-owned queries are scoped by the authenticated user ID.
- Admin permissions cannot be granted through a public endpoint.
- PostgreSQL, Redis, Prometheus, Grafana, and worker metrics have no public
  ports.
- API and Binance request limits are shared between processes through Redis and
  fail closed if the limiter is unavailable.

## Production and delivery

Backend CI runs more than 250 tests, checks Python syntax and the Alembic graph,
then builds the production image. Frontend CI runs ESLint, TypeScript checks, a
production Next.js build, and a container build. Infrastructure CI validates
Compose, Prometheus, both Nginx configurations, deployment scripts, and the
restricted SSH command used by GitHub Actions.

A release names explicit backend and frontend versions. The server checks that
both tags belong to `main`, builds or reuses versioned images, applies database
migrations, waits for every service health check, and verifies the public HTTPS
page. A deployment lock prevents two releases from changing the server at the
same time. If the application does not become healthy, the script restores the
previous code, image versions, and environment configuration.

Production backups contain a validated PostgreSQL dump, the encrypted-credential
key, release metadata, and the production configuration. Restic encrypts the
payload before it is stored off-server. Backup jobs and deployments share a
lock, so they cannot change the same data at the same time.

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS, TanStack Query, React Hook Form, Zod, Recharts, next-intl |
| Backend | Python 3.13, FastAPI, Pydantic, async SQLAlchemy, Alembic, PostgreSQL, Redis |
| Exchange | Binance Spot REST API and public WebSocket market data |
| Infrastructure | Docker Compose, Nginx, Cloudflare, Let's Encrypt, GitHub Actions |
| Observability | Prometheus, Grafana, structured logs, request IDs, liveness and readiness checks |
| Backups | PostgreSQL custom dumps, Restic, S3-compatible off-server storage, systemd timers |

## What I built myself

I took LUKI from the first database model to a deployed service. My work covers
the product flow, UI, API, data model, Binance integration, trading worker,
recovery logic, security checks, tests, monitoring, backups, and deployment.

The source is private because the project contains the full trading and
operations implementation. This repository is the technical overview I use to
show the decisions behind it.

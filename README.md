# QueueLess — Smart Appointment Booking & Live Virtual Queue Platform

[![CI](https://github.com/Navneet06dhoni/Queueless/actions/workflows/ci.yml/badge.svg)](https://github.com/Navneet06dhoni/Queueless/actions/workflows/ci.yml)

QueueLess is a full-stack appointment booking and live virtual queue platform designed for local businesses in India—clinics, salons, banks, and spas—to eliminate physical waiting lines. Built to demonstrate clean **Strangler Fig** evolution, the platform supports both a **Modular Monolith** deployment and a **Microservices** deployment behind an Nginx API Gateway, complete with transactional outbox messaging, Prometheus/Grafana observability, and k6 comparative benchmarks.

---

## 🎯 Problem Statement & Objectives

Local service businesses commonly suffer from overlapping bookings, opaque walk-in wait times, and crowded physical lobbies. QueueLess addresses this with:
- **Zero Double-Bookings:** PostgreSQL row-level locking (`SELECT ... FOR UPDATE`) and partial unique indexes guarantee strict slot exclusivity under concurrent contention.
- **Hybrid Virtual Queueing:** Scheduled appointment check-ins and walk-in arrivals are interleaved fairly in Redis Sorted Sets with live Socket.io position updates.
- **Architectural Evolvability:** Core domain modules (`auth`, `business`, `booking`, `analytics`, `admin`) run alongside extracted `queue-service` and `notification-service` microservices, with feature-flag rollback (`QUEUE_MODE`, `NOTIFICATIONS_MODE`, `SOCKET_MODE`) to run as a single monolith.
- **Production Observability & Fault Isolation:** Internal `/metrics` endpoints, Prometheus alert rules, Grafana dashboards, and fast-fail gateway timeouts (`<1s`) isolate subsystem outages cleanly.

---

## ✨ Platform Features

### Customer
- Browse and filter approved businesses by category, city, and keyword search (`GET /api/businesses`).
- Book, cancel (with configurable cutoff window), and reschedule time-slot appointments.
- Join live virtual queues, check in for upcoming appointments within the check-in window, view real-time queue position and estimated wait time, and receive audio/visual turn alerts (`queue:called`).
- View in-app notifications and receive transactional emails (via MailHog in dev/demo).

### Business Owner
- Register business profile, configure 7-day working hours, define services, and idempotently generate date-range slots in `Asia/Kolkata` (IST).
- Operate the Live Queue Desk (`/owner`): toggle queue open/closed, add walk-in customers, call next (`N` shortcut), complete, or skip/requeue tickets.
- View daily appointments and business analytics (KPI cards, daily traffic trends, 24-hour peak breakdown, CSV export) with fail-soft degradation if `queue-service` is temporarily unavailable.

### Platform Admin
- Approve or reject pending business registrations.
- Search and block/unblock users (blocking emits `user.blocked`, immediately invalidating active tokens via gateway `auth_request`, cancelling bookings, and evicting active queue entries/sockets).
- Inspect admin audit logs and failed email deliveries (`/api/admin/notifications`).

---

## 🏛️ Architecture & Strangler Fig Evolution

QueueLess evolved incrementally from a **Modular Monolith (`v1.0-monolith`)** to a **Microservices Architecture (`v2.0-microservices`)** using the **Strangler Fig Pattern**:

1. **Modular Monolith (`v1.0-monolith`):** Strict module boundaries, isolated repositories, and an in-process event bus.
2. **Shared Packages (`packages/*`):** Extracted `@queueless/contracts` (Zod event & error schemas), `@queueless/common` (Pino logger, `X-Request-Id`, `ApiError`, health probes, Prometheus metrics helper), and `@queueless/messaging` (RabbitMQ client & transactional `OutboxRelay`).
3. **API Gateway (`gateway/`):** Nginx reverse proxy (`:8080`) enforcing rate limits, header sanitization (stripping spoofed `X-User-*` and `X-Internal-Token`), `auth_request` token verification, and fast-fail `502 UPSTREAM_UNAVAILABLE` JSON responses.
4. **Notification Service Extraction (`v1.4-notification-service`):** Isolated database (`notification_db`), RabbitMQ consumer (`notification.q` + `queueless.dlq`), SMTP dispatch with retries, and transactional outbox (`notification.created`).
5. **Queue Service Extraction (`v1.6-queue-service`):** Isolated database (`queue_db`), Redis DB 2 sorted-set engine, Socket.io + `@socket.io/redis-adapter`, circuit-breaker core client with stale-if-error caching, and automatic queue rebuild from PostgreSQL on Redis flush.

### Independently Deployable Services

| Service | Container / Port | Responsibilities | Data Store |
| :--- | :--- | :--- | :--- |
| **Core (`backend`)** | `queueless_core` (`:5000`, internal) | Auth (`/internal/auth/verify`), Businesses, Slots, Bookings, Analytics, Admin | `queueless` (PostgreSQL) + Redis |
| **Queue Service** | `queueless_queue_service` (`:3003`, internal) | Virtual queue state, hybrid check-in, Socket.io real-time broadcasts | `queue_db` (PostgreSQL) + Redis DB 2 |
| **Notification Service** | `queueless_notification_service` (`:3004`, internal) | In-app notifications, email templates, SMTP retries, DLQ monitoring | `notification_db` (PostgreSQL) + MailHog |

### Nginx API Gateway & Trust Boundaries
- Only **port `8080`** (`gateway`) is exposed on `0.0.0.0`. Application services (`core:5000`, `queue-service:3003`, `notification-service:3004`), `nginx-exporter:9113`, and `rabbitmq:15692` exist only on the internal `queueless_backend` network.
- External `/internal/*`, `/metrics`, `/stub_status`, `/prometheus`, and `/grafana` requests to `:8080` return `404` JSON (`NOT_FOUND`).
- Monitoring UIs (`prometheus:9090`, `grafana:3000`) and backing stores (`postgres:5432`, `redis:6379`, `rabbitmq:5672/15672`, `mailhog:1025/8025`) bind strictly to **`127.0.0.1`**.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Services** | Node.js 22 LTS, TypeScript 5.7, Express 4, Zod, Luxon (`Asia/Kolkata`) |
| **Databases & Messaging** | PostgreSQL 16 (`pg` + raw SQL migrations), Redis 7 (`ioredis`), RabbitMQ 3 (`amqplib`), Transactional Outbox |
| **Real-Time & API Docs** | Socket.io 4 + `@socket.io/redis-adapter`, `@asteasolutions/zod-to-openapi`, Swagger UI |
| **Frontend SPA** | React 18, Vite, TypeScript, Tailwind CSS, React Router v6, TanStack React Query v5, Recharts |
| **Gateway & Containers** | Nginx `1.26-alpine` (`auth_request`, `limit_req`, `stub_status`), multi-stage Dockerfiles, Docker Compose |
| **Observability** | `prom-client`, `pino`, Prometheus (`v2.55.1`), Grafana (`11.3.1`), `nginx-prometheus-exporter` (`1.4.1`), `rabbitmq_prometheus` |
| **Testing & Security** | Jest, Supertest, Vitest, React Testing Library, `axe-core`, k6, Gitleaks, Trivy |

---

## 📁 Project Folder Structure

```text
QueueLess/
├── backend/                     # Core API / Monolith (auth, business, booking, analytics, admin)
├── frontend/                    # React + Vite SPA
├── packages/
│   ├── contracts/               # @queueless/contracts (Zod event & REST error schemas)
│   ├── common/                  # @queueless/common (logger, config, health, prom-client metrics)
│   └── messaging/               # @queueless/messaging (RabbitMQ client, OutboxRepository, OutboxRelay)
├── services/
│   ├── queue-service/           # Extracted Queue & Socket.io microservice
│   └── notification-service/    # Extracted Notification & Email microservice
├── gateway/                     # Nginx config & envsubst templates (:8080 public, :8081 stub_status)
├── monitoring/
│   ├── prometheus/              # prometheus.yml and rules/alerts.yml
│   ├── grafana/                 # Provisioned datasource & 3 dashboard JSONs
│   └── k6/                      # Anonymous demo-load.js script
├── bench/                       # k6 benchmark suite, clean-state reset, report generator
├── docker/                      # Migration Dockerfile, init-service-dbs.sh, RabbitMQ enabled_plugins
├── docs/                        # ARCHITECTURE.md, BENCHMARKS.md, SOCKET_EVENTS.md, openapi.json
├── proof/                       # Raw verification, CI, security, alert, and benchmark evidence logs
├── scripts/                     # E2E suites, outage demos, gateway smoke, env & secret checks
├── docker-compose.yml           # Default Microservices + Monitoring stack
├── docker-compose.monolith.yml  # Monolith override (embedded queue, socket, notifications)
├── docker-compose.monolith-x3.yml # 3-replica Monolith override with sticky Socket.io sessions
└── package.json                 # Monorepo workspaces & root scripts
```

---

## 🚀 Prerequisites & Step-by-Step Setup

### Prerequisites
- **Node.js** `>= 22.0.0` and **npm** `>= 10.0.0`
- **Docker** & **Docker Compose** (v2)
- **Git**

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/Navneet06dhoni/Queueless.git
cd QueueLess
npm install
```

### 2. Generate Environment Configuration
Generate `.env` from `.env.example` with cryptographically random 32+ character secrets (never overwrites existing `.env` unless `--force` is passed):
```bash
npm run gen:env
```
*(Template files committed in Git: [.env.example](./.env.example), [.env.services.example](./.env.services.example), `backend/.env.example`, `frontend/.env.example`, `services/*/.env.example`.)*

### 3. Start the Stack & Seed the Database

#### Variant A: Microservices + Monitoring Stack (Default)
```bash
docker compose up -d --build
docker compose --profile seed run --rm seed
```

#### Variant B: Modular Monolith Stack
```bash
docker compose -f docker-compose.yml -f docker-compose.monolith.yml up -d --build
docker compose --profile seed run --rm seed
```
*(A 3-replica monolith variant is also available via `docker-compose.monolith-x3.yml`.)*

### 4. Access Endpoints
- **Web App & API Gateway:** `http://localhost:8080`
- **MailHog (Email UI):** `http://127.0.0.1:8025`
- **RabbitMQ Management:** `http://127.0.0.1:15672` (`guest` / `guest`)
- **Prometheus:** `http://127.0.0.1:9090`
- **Grafana:** `http://127.0.0.1:3000` (username `admin`, password from `GRAFANA_ADMIN_PASSWORD` in `.env`, anonymous access disabled)

---

## 👥 Verified Demo Accounts (`backend/src/db/seed.ts`)

| Role | Email | Password | Seeded Entities |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@queueless.local` | `Admin@QueueLess123` | Platform oversight & business approvals |
| **Owner 1** | `owner1@clinic.in` | `OwnerPassword123` | *Arogya Health Clinic* (Approved), *Janata Urban Bank Branch* (Approved) |
| **Owner 2** | `owner2@salon.in` | `OwnerPassword123` | *Bliss Unisex Salon* (Approved), *Glow Ayurveda Spa* (Pending) |
| **Customers** | `customer1@example.com` .. `customer5@example.com` | `CustomerPassword123` | Customer accounts for booking & queue demos |

---

## 🏷️ Git Milestone Tags

| Tag | Milestone |
| :--- | :--- |
| `v1.0-monolith` | Modular Monolith baseline |
| `v1.1-monolith-documented` | OpenAPI contract & architecture documentation |
| `v1.2-decoupled` | Shared packages (`contracts`, `common`, `messaging`) & transactional outbox |
| `v1.3-gateway` | Nginx API Gateway, `auth_request`, and rate limiting |
| `v1.4-notification-service` | Notification microservice extraction |
| `v1.5-queue-service-code` | Queue microservice implementation |
| `v1.6-queue-service` | Queue microservice deployed & core switched over |
| `v1.9-containerised` | Multi-stage Dockerfiles & full Compose stack |
| `v2.0-microservices` | Production-ready Microservices platform |

---

## 🧪 Automated Testing & CI/CD

### Local Verification Results (292 Total Tests Passing)
Run the full local verification suite:
```bash
npm run verify
```

| Workspace / Suite | Suites / Files | Tests Passed |
| :--- | :---: | :---: |
| `backend` (Core Monolith) | 20 suites | **153** |
| `services/notification-service` | 1 suite | **30** |
| `services/queue-service` | 1 suite | **26** |
| `frontend` (Vitest + RTL + `axe-core`) | 13 files | **56** |
| `packages/contracts` | 1 suite | **5** |
| `packages/common` | 3 suites | **17** |
| `packages/messaging` | 1 suite | **5** |
| **Total** | **40 suites/files** | **292** |

Additional containerized integration & security checks:
```bash
npm run test:gateway         # Gateway proxy, header stripping, 413/429/502 checks
npm run e2e:queue            # End-to-end queue, Socket.io privacy, and eviction
npm run e2e:notification     # End-to-end booking -> outbox -> RabbitMQ -> MailHog
npm run demo:queue-outage    # Three-way outage & resilience verification
npm run check:secrets        # Gitleaks working-tree secret scan
```

### GitHub Actions Workflows
1. **CI ([.github/workflows/ci.yml](./.github/workflows/ci.yml)):**
   - `lint-and-unit`: Frontend ESLint and DB-free unit tests (`contracts`, `common`, `messaging`, `frontend`).
   - `integration`: Starts `postgres:16-alpine`, `redis:7-alpine`, and `rabbitmq:3-management`, runs `db:create-service-dbs` + all migrations, and executes `notification-service`, `queue-service`, and `backend` integration suites against isolated `*_test` databases.
   - `gateway-lint`: Validates Nginx template substitution (`envsubst`) and `nginx -t` using `nginx:1.26-alpine`.
   - `build`: Compiles all shared packages, backend TypeScript, and frontend Vite bundle.
   - `docker`: Builds all 4 OCI images with Buildx and scans them with **Trivy** (`aquasecurity/trivy-action` `v0.36.0`, `--severity HIGH,CRITICAL`, `--ignore-unfixed`, `--exit-code 1`). *Limitation:* `--ignore-unfixed` skips OS/library CVEs that do not yet have an upstream patch.
2. **Nightly & On-Demand E2E ([.github/workflows/e2e.yml](./.github/workflows/e2e.yml)):** Spins up the Compose stack, seeds the database, runs `test:gateway`, `e2e:queue`, `e2e:notification`, and `demo:queue-outage`, and uploads `proof/` logs.
3. **Release Images ([.github/workflows/release.yml](./.github/workflows/release.yml)):** On `v*` tags, pushes multi-stage images to `ghcr.io` with SBOM and SLSA provenance.
4. **Dependabot ([.github/dependabot.yml](./.github/dependabot.yml)):** Configured on a **monthly** schedule for `github-actions` (limit: 3 open PRs).

---

## 📊 Monitoring & Performance Benchmarks

### Prometheus & Grafana Monitoring
- **Prometheus (`127.0.0.1:9090`):** Scrapes `core`, `queue-service`, `notification-service`, `rabbitmq` (`:15692`), and `nginx-exporter` (`:9113` via internal `:8081/stub_status`) every 15s (2-day retention), evaluating 6 alert rules in [alerts.yml](./monitoring/prometheus/rules/alerts.yml).
- **Grafana (`127.0.0.1:3000`):** Auto-provisions 3 dashboards (`QueueLess - Overview`, `QueueLess - Queue`, `QueueLess - Messaging`).
- **Demo Load Generator:** `npm run demo:load` runs a pinned `grafana/k6` container (20 VUs, 60s, anonymous `GET` traffic only) to populate live dashboards without creating test data.

### Benchmark Summary ([docs/BENCHMARKS.md](./docs/BENCHMARKS.md))
Measured with equal total app-tier resource caps (**3.0 CPUs, 1536 MB RAM**) across 3 runs per scenario with 30s cooldowns:

| Scenario | Monolith RPS Mean (Min–Max) | Microservices RPS Mean (Min–Max) | Monolith p95 Mean | Microservices p95 Mean | Status |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **browse** | `221.98` (`221.03–222.77`) | `261.98` (`258.73–268`) | `502.28 ms` | `64.29 ms` | Conclusive |
| **booking-race** | `151.27` (`140.03–171.96`) | `125.41` (`100.67–140.85`) | `1209.56 ms` | `1484.18 ms` | ⚠️ Inconclusive (`32%` Micro variance) |
| **queue-flow** | `123.43` (`123.01–123.85`) | `137.93` (`136.27–140.22`) | `1287.52 ms` | `124.31 ms` | Conclusive |
| **mixed** | `172.26` (`41.47–238.08`) | `235.16` (`226.76–240.17`) | `617.37 ms` | `529.68 ms` | ⚠️ Inconclusive (`114.1%` Monolith variance) |

- **Correctness:** Both deployments confirmed exactly **20/20** slots (`201 Created`) and rejected **180** conflicts (`409 Conflict`) across all `booking-race` runs, with zero queue consistency violations.
- **Memory Footprint (`mixed`):** Monolith peak total RAM **396.24 MB** vs. Microservices peak total RAM **501.09 MB**.
- **Experimental Limitations:** Scenarios with `>25%` run-to-run RPS variance (`booking-race` on Microservices, `mixed` on Monolith) are marked **inconclusive**. The `monolith-x3` variant was interrupted at 11/12 runs and excluded from comparative tables to prevent partial-data bias.

---

## 📚 Documentation & Specifications

- [Architecture & Domain Boundaries](./docs/ARCHITECTURE.md) — Module boundaries, gateway trust model, microservices transition, networks/ports table, metrics & alert catalogues, and dashboard guide
- [Benchmark Report](./docs/BENCHMARKS.md) — Full k6 methodology, resource sampling, failure matrix, and results
- [OpenAPI 3.0 Specification](./docs/openapi.json) — Auto-generated from Zod schemas and enforced via contract tests
- [Socket.io Event Protocol](./docs/SOCKET_EVENTS.md) — Room isolation and real-time event payloads

---

## ⚠️ Current Limitations & Future Scope

- **Core as Auth Single Point of Failure:** Authenticated gateway routes rely on `auth_request /internal/auth/verify` routed to `core`. Extracting a dedicated **Auth & Identity Service** (or stateless JWKS verification at the gateway) is the next planned decomposition step.
- **Horizontal Queue Scaling:** Gateway currently uses dynamic DNS resolution (`resolver 127.0.0.11`) for single-instance `queue-service`; scaling `queue-service` to multiple replicas requires re-enabling sticky sessions (`ip_hash`) for Socket.io handshakes.
- **Alert Delivery:** Prometheus evaluates alert rules locally without an Alertmanager webhook/Slack/PagerDuty integration.

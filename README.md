# Tag Me

**Put a QR code on your car. Anyone who scans it can message you, without either side seeing the other's phone number.**

Someone blocks your driveway, leaves their lights on, or parks badly. Today you leave a note or hunt for the owner. With Tag Me, the owner sticks a QR code on the vehicle; a scanner opens a web page, sends a message or asks for a reminder, and the owner is notified. Abuse limits keep the channel from becoming a spam vector.

[**API Reference**](https://www.carissafarry.dev/docs/tag-me) · [Project write-up](https://www.carissafarry.dev/work/tag-me-qr-vehicle-communication-platform) · Worker: [tag-me-worker](https://github.com/carissafarry/tag-me-worker)

> **Status: in active development (MVP).** The scanner flow, reminders, OTP auth and vehicle/QR management work end to end on the API. Owner-side replies and the owner web UI are in progress — see [Status](#status).

<p align="center">
  <img src="docs/screenshots/tagme-scan.png" width="260" alt="Scanner opens a QR code: plate number, preset messages and send options">
  &nbsp;&nbsp;
  <img src="docs/screenshots/tagme-conversation.png" width="260" alt="After sending: the message is relayed and the scanner can follow up while the owner stays anonymous">
</p>
<p align="center"><sub>Scanner flow on a phone: scan → pick a message → relayed to the owner, no contact details exchanged.</sub></p>

---

## Architecture

```mermaid
flowchart LR
    S[Scanner<br/>phone browser] -->|scan QR| W[Web<br/>Next.js 16]
    O[Vehicle owner] --> W
    W -->|REST| A[API<br/>Go · Gin]
    A -->|pgxpool| P[(PostgreSQL)]
    A -->|sessions · OTP · cooldowns<br/>rate limits| R[(Redis)]
    A -->|HTTP enqueue| K[tag-me-worker<br/>Node · BullMQ]
    K -->|jobs · idempotency keys| R
    K -->|notify owner| N[Notification<br/>channel]
```

| Part | Stack | Repo |
|---|---|---|
| API | Go, Gin, pgx (`pgxpool`), Redis | `apps/api` |
| Web | Next.js 16, React 19, TypeScript, Tailwind | `apps/web` |
| Worker | Node.js, BullMQ, ioredis | [tag-me-worker](https://github.com/carissafarry/tag-me-worker) |
| Local infra | Docker Compose (Prometheus + Grafana provisioned) | `docker-compose.yml` |

The API never sends notifications itself. It enqueues a job over HTTP and returns, so a slow or failing notification provider can't slow down a scanner's request.

## Engineering decisions worth a look

**Abuse control is layered, and each layer lives in its own Redis key.**
OTP request rate, the OTP value, and failed-verify counts use separate keys (`otp_request:*`, `otp_verify:*`, request counters). An early version shared state between them, and resetting one counter cleared another. Tests caught it; splitting the keys fixed it. Rate-limited responses return `429` with a `Retry-After` header so clients can back off correctly. Repeated failed verifications lock an existing account (`403`).
→ `apps/api/internal/repository/otp.go`, `apps/api/internal/handlers/auth.go`

**Scanner conversations are tied to an anonymous session, not an account.**
Scanners don't sign up. A session middleware identifies them, so one scanner has one active conversation per QR code and comes back to it on rescan. Conversation creation has its own cooldown guard, and messages per session per QR have a daily cap (`429 daily_limit_exceeded`).
→ `apps/api/internal/middleware/session.go`, `apps/api/internal/repository/conversation_creation_guard.go`

**Reminders have independent limits.**
A per-user cooldown, a maximum number of attempts, and a per-IP-per-QR window counted atomically with a Redis Lua script. A reminder that was already sent is detected and reported, not sent twice. The worker call runs under a 2-second timeout, so a slow worker never holds up the scanner's response.
→ `apps/api/internal/services/reminder_service.go`, `apps/api/internal/repository/ip_rate_limit.go`

**The worker is safe to retry.**
Jobs retry with exponential backoff. A job is marked processed in Redis (24h TTL) only *after* it succeeds, so a retry that arrives after success is skipped instead of notifying the owner twice. Terminal failures go to a dead-letter queue with the original payload.
→ [tag-me-worker `docs/RETRY_STRATEGY.md`](https://github.com/carissafarry/tag-me-worker/blob/main/docs/RETRY_STRATEGY.md)

**Indexes follow the queries.**
For example, `conversations(owner_id, status)` backs the owner's inbox filter and `conversations(owner_id, expires_at)` backs expiry checks.
→ `apps/api/internal/database/schema.sql`

## API at a glance

Full reference with request/response examples: **[carissafarry.dev/docs/tag-me](https://www.carissafarry.dev/docs/tag-me)**

[![Tag Me API reference](docs/screenshots/tagme-api-docs.png)](https://www.carissafarry.dev/docs/tag-me)

| | Endpoint | Who |
|---|---|---|
| `POST` | `/auth/request-otp`, `/auth/verify-otp` | Owner sign-in (OTP → JWT) |
| `GET` | `/api/scan` | Scanner opens a QR code |
| `POST` | `/api/messages` | Scanner sends a message |
| `GET` | `/api/conversations/:id/status` | Scanner checks status |
| `POST` | `/api/conversations/:id/reminder` | Scanner asks for a reminder |
| `GET` | `/api/v1/conversations`, `/api/v1/conversations/:id` | Owner inbox (JWT) |
| `GET POST DELETE` | `/api/v1/objects[/:id]` | Owner's vehicles (JWT) |
| `POST GET` | `/api/v1/qrcode/generate`, `/:object_id`, `/image/:token` | QR codes (JWT) |
| `GET` | `/health` | Liveness |

## Run it locally

Prerequisites: Go 1.20+, Node.js 18+, PostgreSQL 14+, Redis 6+, Make, [Air](https://github.com/air-verse/air) for hot reload.

```bash
git clone https://github.com/carissafarry/tag-me && cd tag-me

# Postgres + Redis in containers
docker run -d --name tagme-pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=tag_me -p 5432:5432 postgres:16-alpine
docker run -d --name tagme-redis -p 6379:6379 redis:7-alpine

# schema
psql "postgres://postgres:postgres@localhost:5432/tag_me" -f apps/api/internal/database/schema.sql

# configure: edit apps/api/.env (DATABASE_URL, REDIS_URL, JWT_SECRET_KEY, limits)

make api-dev   # API with hot reload on :8080
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api make fe-dev   # web on http://localhost:3000
```

Then open `http://localhost:3000/scan?token=<qr_token>` with a `qr_token` from the `qr_codes` table.

Ready-made requests for every flow are in [`requests/`](requests/) (`.http` files and Postman collections).
For notifications, run [tag-me-worker](https://github.com/carissafarry/tag-me-worker) alongside.

## Tests and quality gate

```bash
make api-test         # Go tests
make api-coverage     # coverage report
make pr-gate          # fails below 70% total coverage
```

`scripts/pr_gate.sh` runs the whole Go suite with `-coverpkg=./...` and fails the PR when total coverage is under the threshold (70% by default). Work is tracked one Linear issue per PR; merged PRs reference the issue key (`TAG-xx`).

## Status

| Area | State |
|---|---|
| Vehicle + QR code management | ✅ Done |
| Scanner: scan, message, status | ✅ Done |
| Reminders with cooldown, attempt and per-IP limits | ✅ Done |
| OTP auth with rate limiting and account lock | ✅ Done |
| Async notifications via worker (retry, idempotency, DLQ) | ✅ Done |
| Owner updates conversation status / replies to scanner | 🚧 In progress |
| Owner login and management UI in the web app | 🚧 In progress |
| Real SMS / email delivery | ⏳ Out of MVP scope |
| Metrics exported to the provisioned Prometheus/Grafana | ⏳ Planned |

## Repository layout

```
apps/api/            Go API: handlers → services → repository, middleware, config
  internal/database/ schema.sql, seed.sql
  tests/             integration tests per feature
apps/web/            Next.js app: scan page, conversation, follow-up
deployment/          Prometheus + Grafana provisioning
docs/                local dev guide, MVP breakdown, Redis key inventory
requests/            .http files and Postman collections
scripts/pr_gate.sh   coverage gate
```

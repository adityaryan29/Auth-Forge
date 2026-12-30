# AuthForge

A production-style Authentication-as-a-Service backend written in Go —
password auth, OAuth2, MFA, RBAC/multi-tenancy, API keys, rate limiting,
background jobs, webhooks, and audit logging, built on PostgreSQL and Redis.

## Features

- **Password auth** — signup, email verification, login, password reset, all
  with generic error responses and dummy-hash timing to resist user
  enumeration.
- **Tokens & sessions** — short-lived JWT access tokens; opaque refresh
  tokens with automatic **rotation and reuse/theft detection** (a stolen,
  already-rotated token being replayed revokes its entire session family).
  Per-device session listing and revocation.
- **OAuth2** — Google and GitHub login, with CSRF-safe state handling and
  account linking by email.
- **MFA** — TOTP (RFC 6238, implemented from stdlib crypto, no library) with
  recovery codes; login returns a short-lived pending token when a second
  factor is required.
- **RBAC + organizations** — owner/admin/member roles scoped per
  organization, with last-owner protection.
- **API keys** — hashed at rest, scoped, shown once at creation.
- **Rate limiting** — Redis-backed, atomic (Lua script), fixed-window,
  fails open on Redis outage.
- **Background jobs** — Postgres-backed queue (`SELECT ... FOR UPDATE SKIP
  LOCKED`), exponential backoff, dead-lettering. Powers async email delivery
  and webhook dispatch.
- **Webhooks** — HMAC-SHA256 signed, delivered with automatic retries.
- **Audit log** — append-only record of security-relevant events (login,
  signup, refresh-token reuse detection, password reset, etc).
- **Observability** — structured JSON request logging, `/healthz`
  (liveness) and `/readyz` (readiness, pings the DB).
- **Admin dashboard** — minimal server-rendered pages (no JS framework) to
  browse users and the audit log.
- **Go SDK** — a small client (`sdk/`) for other Go programs to integrate
  against the API.

## Tech stack

Go 1.23+, PostgreSQL, Redis. Dependencies are deliberately minimal:
`pgx` (Postgres driver), `golang-jwt` (JWT), `golang.org/x/crypto` (bcrypt),
`golang.org/x/oauth2` (OAuth2), `go-redis` (Redis client), `google/uuid`.
Routing uses the stdlib `net/http` `ServeMux` (Go 1.22+ method+path
patterns) — no router framework.

## Getting started

```bash
cp .env.example .env
# edit .env — at minimum set AUTHFORGE_JWT_SECRET

docker compose up
```

This starts Postgres, Redis, and the API on `:8080`. Database migrations run
automatically on startup.

To run natively instead (needs a reachable Postgres):

```bash
go run ./cmd/api
```

### Configuration

See `.env.example` for the full list. Everything except
`AUTHFORGE_DATABASE_URL` and `AUTHFORGE_JWT_SECRET` is optional and degrades
gracefully if unset:

| Unset variable | Effect |
|---|---|
| `AUTHFORGE_REDIS_URL` | Rate limiting is disabled (logged at startup) |
| `AUTHFORGE_OAUTH_*` | OAuth login routes exist but fail at the provider-config step |
| `AUTHFORGE_SMTP_HOST` | Emails are logged to stdout instead of sent |

## API overview

Core auth:
```
POST /auth/signup
POST /auth/login
POST /auth/mfa/verify
POST /auth/refresh
POST /auth/logout
POST /auth/logout-all
POST /auth/verify-email
POST /auth/resend-verification
POST /auth/password-reset/request
POST /auth/password-reset/confirm
GET  /me
GET  /sessions
DELETE /sessions/{id}
```

OAuth, MFA enrollment, API keys, organizations, webhooks, admin, and
health/readiness endpoints are also exposed — read
`cmd/api/main.go` where every subsystem is wired in.

## Development

```bash
go build ./...
go vet ./...
gofmt -l .
go test ./...
```

CI (`.github/workflows/ci.yml`) runs the same checks plus `go test -race`
against real Postgres and Redis service containers.

## Project layout

```
cmd/api/            entrypoint: config → DB → migrate → wire subsystems → serve
internal/authcrypt/ password hashing, opaque tokens, JWT — every secret-touching primitive
internal/service/   core auth business logic (signup/login/refresh/reset)
internal/httpapi/   core auth HTTP handlers, routing, middleware
internal/oauth/     Google/GitHub OAuth2
internal/mfa/       TOTP + recovery codes
internal/apikey/    API key issuance, hashing, scopes
internal/org/       RBAC + organizations
internal/ratelimit/ Redis-backed rate limiting
internal/jobs/      Postgres-backed background job queue
internal/webhook/   webhook registration + signed delivery
internal/audit/     append-only audit log
internal/admin/     minimal server-rendered admin views
internal/repo/      Postgres data access
internal/db/        connection pool + embedded SQL migrations
sdk/                minimal Go client
```

Each subsystem package is self-contained and exposes
`RegisterRoutes(mux, handlers, requireAuth)` — `cmd/api/main.go` is the only
place that wires everything onto one shared router.



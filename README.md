# Hi, I'm Matheus Takeuchi 👋

**Senior Full Stack Developer** with 11+ years building web, backend and mobile products —
from the database schema to the pixel on the screen.

I work mostly with **TypeScript** (React, Next.js, Node.js, NestJS) and **Rust**, and I care about
clean architecture, automated tests, security by default and software that is easy to run.

🌐 Résumé: [mhxtecnologia.github.io](https://mhxtecnologia.github.io)

## Tech stack

| Area | Tools |
|---|---|
| **Frontend** | React · Next.js · Redux · Tailwind CSS · Vitest · Testing Library |
| **Backend** | Node.js · NestJS · Java (Spring Boot) · Rust (Axum, Tokio) · Go (gRPC) · REST · WebSocket · OpenAPI |
| **Data** | PostgreSQL · Prisma · sqlx · Redis · BullMQ |
| **Mobile** | Android · Kotlin · Jetpack Compose · Room |
| **DevOps** | Docker · GitHub Actions · Linux · Caddy · Nginx |
| **Practices** | Clean Architecture · SOLID · DDD · TDD · CI/CD |

## Portfolio

Every project below was written from scratch as a showcase: one-command setup,
real tests and a green CI pipeline.

| Project | What it shows | Stack | CI |
|---|---|---|---|
| [**recurring-billing-api**](https://github.com/mhxtecnologia/recurring-billing-api) | Subscription billing with Pix charges, background jobs and idempotent HMAC-signed webhooks | NestJS · PostgreSQL · Prisma · BullMQ | [![CI](https://github.com/mhxtecnologia/recurring-billing-api/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/recurring-billing-api/actions/workflows/ci.yml) |
| [**solid-shop-api**](https://github.com/mhxtecnologia/solid-shop-api) | E-commerce backend in Clean Architecture: catalog, JWT auth and a cart with money in cents | NestJS · TypeScript · PostgreSQL · Docker | [![CI](https://github.com/mhxtecnologia/solid-shop-api/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/solid-shop-api/actions/workflows/ci.yml) |
| [**solid-shop-web**](https://github.com/mhxtecnologia/solid-shop-web) | Storefront for Solid Shop with a BFF that keeps the token in an HttpOnly cookie | Next.js 15 · React · Redux · Vitest | [![CI](https://github.com/mhxtecnologia/solid-shop-web/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/solid-shop-web/actions/workflows/ci.yml) |
| [**dupfind**](https://github.com/mhxtecnologia/dupfind) | Cross-platform CLI that finds duplicate files: size pre-filter, partial hash, then parallel BLAKE3; release binaries for Linux, Windows and macOS | Rust · rayon · BLAKE3 · clap | [![CI](https://github.com/mhxtecnologia/dupfind/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/dupfind/actions/workflows/ci.yml) |
| [**axum-auth-service**](https://github.com/mhxtecnologia/axum-auth-service) | Authentication service: Argon2id passwords, Ed25519-signed JWTs published as JWKS, rotating refresh tokens with reuse detection and a Redis login rate limit | Rust · Axum · sqlx · PostgreSQL · Redis · OpenAPI | [![CI](https://github.com/mhxtecnologia/axum-auth-service/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/axum-auth-service/actions/workflows/ci.yml) |
| [**realtime-metrics-dashboard**](https://github.com/mhxtecnologia/realtime-metrics-dashboard) | Live dashboard fed by a WebSocket server: backoff reconnection, zod-validated messages, a bounded Zustand window and WCAG 2.2 AA verified by axe in light and dark themes | Next.js 15 · TypeScript · WebSocket · Zustand · Recharts · Playwright | [![CI](https://github.com/mhxtecnologia/realtime-metrics-dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/realtime-metrics-dashboard/actions/workflows/ci.yml) |
| [**compose-notes-offline**](https://github.com/mhxtecnologia/compose-notes-offline) | Offline-first Android notes app: stateless Compose screens with unidirectional data flow, a Room migration proven on an emulator in CI, modular build with convention plugins and accessible UI tests | Kotlin · Jetpack Compose · Material 3 · Hilt · Room · Turbine | [![CI](https://github.com/mhxtecnologia/compose-notes-offline/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/compose-notes-offline/actions/workflows/ci.yml) |
| [**fastapi-job-queue**](https://github.com/mhxtecnologia/fastapi-job-queue) | Async job queue API: background workers with exponential-backoff retries, idempotency keys safe under concurrency, live progress over SSE and a Redis rate limit, tested against real PostgreSQL and Redis | Python · FastAPI · SQLAlchemy 2 · arq · Redis · testcontainers | [![CI](https://github.com/mhxtecnologia/fastapi-job-queue/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/fastapi-job-queue/actions/workflows/ci.yml) |
| [**go-grpc-orders**](https://github.com/mhxtecnologia/go-grpc-orders) | Order service with gRPC and REST from one contract, a transactional outbox to NATS JetStream with deduplication, EdDSA JWT auth scoped per customer and OpenTelemetry traces from the HTTP call to the published event | Go · gRPC · grpc-gateway · PostgreSQL · sqlc · NATS · OpenTelemetry | [![CI](https://github.com/mhxtecnologia/go-grpc-orders/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/go-grpc-orders/actions/workflows/ci.yml) |
| [**infra-as-code-k8s**](https://github.com/mhxtecnologia/infra-as-code-k8s) | Terraform modules with remote state provisioning a kind cluster, Argo CD GitOps (app of apps) and a hardened Helm chart; CI brings the cluster up and proves Pod Security restricted, NetworkPolicy, HPA scale-out and self-heal on every push | Terraform · Kubernetes · kind · Helm · Argo CD · tflint · checkov · kubeconform | [![CI](https://github.com/mhxtecnologia/infra-as-code-k8s/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/infra-as-code-k8s/actions/workflows/ci.yml) |
| [**spring-boot-ledger**](https://github.com/mhxtecnologia/spring-boot-ledger) | Double-entry ledger: idempotent postings, optimistic locking with retries proven under concurrency, an append-only history enforced by PostgreSQL triggers and OAuth 2.0 scopes per operation | Java 25 · Spring Boot 4 · PostgreSQL · Flyway · Keycloak · Testcontainers · ArchUnit | [![CI](https://github.com/mhxtecnologia/spring-boot-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/mhxtecnologia/spring-boot-ledger/actions/workflows/ci.yml) |

# Shafikul Islam

## Senior Backend & Cloud Infrastructure Engineer

Backend and Cloud Infrastructure Engineer with 4+ years of production experience building multi-tenant SaaS backends, optimizing PostgreSQL and Redis performance, and operating Kubernetes infrastructure.

Started self-taught on a second-hand computer with 2GB of RAM before moving into production backend and infrastructure engineering across remote international teams. Based in Dhaka, Bangladesh (UTC+6) with daily EU, UK, APAC, and US East morning overlap.

[**Portfolio & Case Studies**](https://shafiktanbir.com) | [**Resume (PDF)**](https://shafiktanbir.com/resume.pdf) | [**LinkedIn**](https://www.linkedin.com/in/shafiktanbir/) | [**Book a 20-Minute Call**](https://shafiktanbir.com/book) | [**Technical Blog**](https://shafiktanbir.com/blog)

---

## Core Engineering Focus

- **High-Performance Backend APIs:** REST and real-time WebSocket/GTFS services in **Node.js (TypeScript)**, **Go (Golang)**, **Rust (Axum)**, and **Python** built for predictable P95/P99 latency.
- **PostgreSQL & Redis Optimization:** Composite B-Tree indexing, query plan diagnostics (`pg_stat_statements`, `EXPLAIN ANALYZE`), N+1 elimination, PgBouncer pooling, Row-Level Security (RLS), and Redis caching / Lua atomic scripts.
- **Multi-Tenant & Regulated SaaS:** Tenant subdomain isolation, FusionAuth SSO, RBAC, cryptographic SHA-256 note sealing, HL7 v3 workflows, and rollback-safe TOAST JSONB migrations for **HIPAA / PIPEDA** healthcare workloads.
- **Kubernetes & GitOps Infrastructure:** Multi-node **K3s**, **Ansible**, **ArgoCD**, **Helm**, **Traefik**, **Kyverno**, **NetworkPolicies**, **WireGuard** node mesh, **Trivy** CVE gates, and **Prometheus / Grafana / Alertmanager**.

---

## Production Engineering Experience (4+ Years)

### Infrastructure & Cloud Team Lead — Cansoft Technologies (Oct 2025 – Present · Canada, Remote)
**Product:** [`emmai.ca`](https://emmai.ca) (HIPAA / PIPEDA Multi-Tenant Healthcare Clinic OS)
- **Multi-Tenant Isolation & Compliance:** Implemented PostgreSQL Row-Level Security (RLS) (`set_clinic_context`), dynamic subdomain routing (`*.emmai.ca`), FusionAuth SSO, HttpOnly refresh-token rotation, dynamic RBAC overrides, and cryptographic SHA-256 clinical note sealing (HTTP 403 post-sign immutability).
- **Zero-Downtime Data Migration:** Engineered streaming Jane App medical record migrations handling PostgreSQL TOAST JSONB payloads, 3-tier deduplication, and 72-hour rollback checkpoints.
- **Billing & Claims State Machines:** Built multi-payer split billing flows and TELUS Health HL7 v3 eClaims adjudication state machines backed by transactional SQL locking.
- **Kubernetes & GitOps Automation:** Automated multi-node K3s clusters with Ansible, ArgoCD GitOps, Helm, Traefik ingress, Kyverno admission policies, NetworkPolicies, WireGuard mesh, Trivy CVE gates, and Prometheus/Grafana/Alertmanager observability.

### Backend Developer — Digital Gregg (Jan 2025 – Sep 2025 · New York, Remote)
**Products:** [`ridebustang.com`](https://ridebustang.com) · [`keepthepartysafe.org`](https://keepthepartysafe.org)
- **Real-Time Transit Telemetry:** Built Node.js REST APIs and GTFS-Realtime / WebSocket vehicle telemetry endpoints serving Colorado's statewide intercity bus network.
- **P95 API Latency Optimization:** Resolved database bottlenecks with composite PostgreSQL indexes, N+1 query elimination, and Redis caching, achieving a reported **45% reduction in P95 API latency**.
- **Delivery & API Security:** Standardized multi-stage Docker workflows, GitHub Actions CI/CD pipelines, and OAuth2/JWT role-based access control.

### Full-Stack Developer — Tunnel (Jul 2024 – Dec 2024 · New York, Remote)
- Built Node.js and Express backend services with structured REST validation across React client applications.
- Optimized SQL and MongoDB queries and standardized local engineering environments with Docker Compose.
- Investigated live production defects via structured logs and shipped validated API fixes.

### Independent Backend Developer — Freelancer.com / Remote Contract (Jan 2023 – Jul 2024 · Remote)
- Built, shipped, and transferred an autonomous micro-SaaS platform alongside custom Node.js and Go backend APIs deployed on AWS and Linux VPS Docker environments.
- Implemented Go + Redis Lua atomic reservation flows, JWT/RBAC authentication, and Redis caching to prevent concurrency race conditions.

### Assistant Technical Trainer — Pc Plus Computer Center (Feb 2022 – Jul 2023 · Dhaka/Noakhali, Bangladesh)
- Designed and taught practical backend curricula covering Python, Django, REST API contracts, and relational SQL schema modeling.
- Mentored junior developers through Linux VPS administration, Docker containerization, and foundational API deployment.

---

## Upstream Open-Source Contributions (12 Peer-Reviewed Merged Code PRs)

Peer-reviewed production fixes merged by maintainers across global developer tools and SDKs:

| Project | PR | Engineering Fix |
|:---|:---|:---|
| **Upstash (`qstash-js`)** | [`#296`](https://github.com/upstash/qstash-js/pull/296) | Reject empty request URLs and missing body claims in JWT webhook signature verification |
| **Upstash (`qstash-py`)** | [`#61`](https://github.com/upstash/qstash-py/pull/61) | Reject empty URLs and non-string body claims in Python receiver signature verification |
| **Upstash (`vector-js`)** | [`#76`](https://github.com/upstash/vector-js/pull/76) | Prevent mutating caller `fetch` options objects when reading vector namespace headers |
| **Upstash (`vector-py`)** | [`#53`](https://github.com/upstash/vector-py/pull/53) | Reject mixed vector and data queries cleanly regardless of batch ordering |
| **Checkly (`checkly-cli`)** | [`#1574`](https://github.com/checkly/checkly-cli/pull/1574) | Fix CLI parser edge case where empty inline flags (`--config=`) consumed positional args |
| **Checkly (`checkly-cli`)** | [`#1566`](https://github.com/checkly/checkly-cli/pull/1566) | Fix reporter accuracy to surface retry counts for unfinished checks on `--max-failures` |
| **Restate (`sdk-typescript`)** | [`#814`](https://github.com/restatedev/sdk-typescript/pull/814) | Forward per-call headers cleanly inside `doWorkflowHandleCall` ingress calls |
| **Restate (`sdk-typescript`)** | [`#810`](https://github.com/restatedev/sdk-typescript/pull/810) | Preserve `RestateError.code` across `RetryableError.from()` and `PauseError.from()` |
| **OpenStatus (`openstatus`)** | [`#3003`](https://github.com/openstatusHQ/openstatus/pull/3003) | Order status page reports deterministically by latest update in `getLight` with Vitest tests |
| **OpenStatus (`openstatus`)** | [`#2988`](https://github.com/openstatusHQ/openstatus/pull/2988) | Sort monitoring timing phases chronologically in `mapTimingPhases` with Vitest coverage |
| **Resend (`resend-rust`)** | [`#148`](https://github.com/resend/resend-rust/pull/148) | Percent-encode event identifiers safely in Rust SDK request paths |
| **Jitsu (`jitsu`)** | [`#1592`](https://github.com/jitsucom/jitsu/pull/1592) | Enable `prepareSource` mirror preflight in `retl-runner` to accept `objectMappings` |

---

## Independent Engineering Benchmarks & Reference Labs (Non-Employer)

Reproducible personal systems built to stress-test concurrency, locking, retry topologies, and cluster hardening:

| Repository | Stack & Pattern | Measured Verification | Code |
|:---|:---|:---|:---|
| **`rust-ecommerce-backend`** | Rust, Axum 0.7, Tokio, SQLx pessimistic `FOR UPDATE` locking, multi-stage `cargo-chef` non-root Docker | **4,665 RPS @ 28.4ms P95** across 307k requests on 4-node Hetzner (`cargo test` passing) | [Repository](https://github.com/shafiktanbir/rust-ecommerce-backend) |
| **`Sneaker-Drop-System`** | Go, Redis Lua (`EVALSHA`, 60s TTL), WebSockets, k6 | **0.00% oversell** under `go test -race` and 2,000-VU k6 stress tests | [Repository](https://github.com/shafiktanbir/Sneaker-Drop-System) |
| **`K8s-Infra-Hardening`** | Kubernetes, Helm, Argo Rollouts canary delivery, Kyverno zero-trust policies, Go Pod Hygiene CLI | Go tests passing; `helm lint` and security CI checks green | [Repository](https://github.com/shafiktanbir/K8s-Infra-Hardening) |
| **`rabbitmq-event-driven-architecture`** | Node.js, RabbitMQ progressive DLX backoff (`10s` -> `60s` -> poison DLQ), publisher confirms, LRU dedup | **26/26 automated tests passing** | [Repository](https://github.com/shafiktanbir/rabbitmq-event-driven-architecture) |
| **`node-microservices-blueprint`** | TypeScript, Node.js, RabbitMQ Event-Carried State Transfer, Zod validation, isolated MongoDBs | **48/48 Jest tests passing** | [Repository](https://github.com/shafiktanbir/node-microservices-blueprint) |

---

## Verified 2026 Certifications

- **Ubuntu Linux Professional Certificate by Canonical** (2026)
- **Docker Foundations Professional Certificate** (2026)
- **DevOps Professional Certificate by PagerDuty and LinkedIn** (2026)

---

## Featured Technical Case Studies

- [**Zero-Downtime Medical Data Migration: Streaming PostgreSQL TOAST JSONB & 72h Rollbacks (`emmai.ca`)**](https://shafiktanbir.com/blog/zero-downtime-medical-data-migration-postgresql-toast-jsonb)
- [**Real-Time GPS Transit API Latency: PostgreSQL Composite Indexing & Redis Caching (`ridebustang.com`)**](https://shafiktanbir.com/blog/real-time-gps-transit-api-latency-redis-postgresql-ridebustang)
- [**Production Systems Dispatch (LinkedIn Newsletter)**](https://www.linkedin.com/newsletters/production-systems-dispatch-7521154793416040448/)

---

## Work With Me

- **Full-Time Remote Teams:** Backend, Platform, and Cloud Infrastructure Engineering, including international employment via **Deel** or **Remote.com** EOR.
- **Startup Founders & Direct B2B Contracts:** End-to-end backend engineering, multi-tenant isolation, billing integrations, database optimization, and production infrastructure ownership.
- **Technical Consulting:** Backend architecture reviews, PostgreSQL & API performance audits, Kubernetes/GitOps hardening, and production reliability.

Target industries: **HealthTech, FinTech, SaaS, and regulated software.**

[**Portfolio**](https://shafiktanbir.com) | [**Resume (PDF)**](https://shafiktanbir.com/resume.pdf) | [**Book a 20-Minute Call**](https://shafiktanbir.com/book) | [**Read Technical Blog**](https://shafiktanbir.com/blog)

Index:

- [ADR-001: Backend technology stack and architecture style](#adr-001-backend-technology-stack-and-architecture-style)
- [ADR-002: Authentication and authorization](#adr-002-authentication-and-authorization)
- [ADR-003: Unified error response format](#adr-003-unified-error-response-format)
- [ADR-004: Audit trail and handling of changes](#adr-004-audit-trail-and-handling-of-changes)
- [ADR-005: Population records - validation, provenance and conflicts](#adr-005-population-records---validation-provenance-and-conflicts)
- [ADR-006: External geocoding integration](#adr-006-external-geocoding-integration)
- [ADR-007: Alternative names and geographic relations](#adr-007-alternative-names-and-geographic-relations)
- [ADR-008: One generic service for village-owned content](#adr-008-one-generic-service-for-village-owned-content)
- [ADR-009: Testing strategy](#adr-009-testing-strategy)
- [ADR-010: Per-IP API Rate Limiting](#adr-010-per-ip-api-rate-limiting)
- [ADR-011: Structured JSON Request Logging](#adr-011-structured-json-request-logging)
- [ADR-012: Run the API with several worker processes](#adr-012-run-the-api-with-several-worker-processes)

Short Architecture Decision Records (context, decision, consequences). Source files: [docs/adr](https://github.com/basmalahd/Qaryati_Project/tree/main/docs/adr).

## ADR-001: Backend technology stack and architecture style

### Status
Accepted

### Context
The specification requires a relational database with an ORM (plus selected native SQL cases),
versioned REST APIs, authentication and authorization, Docker, load testing and documentation. The
team has three developers, a short timeline and no user interface. The quality attributes we rank
highest are **testability, maintainability and security**, then **development efficiency**.
**Scalability** matters moderately: the data is read-heavy and can be scaled with more worker
processes or replicas.

### Decision
**Stack:** FastAPI with Pydantic, SQLAlchemy 2.0 (synchronous), Alembic, PostgreSQL 16, Docker
Compose, pytest and k6.

**Architecture:** a layered modular monolith, `API -> Services -> Repositories -> Models`. External
providers (geocoding) sit behind a port, so the port/adapter idea is applied only where the
specification asks for replaceability.

### Stack alternatives considered
| Option | Maintainability | Security | Testability | Scalability | Development efficiency | Verdict |
|---|---|---|---|---|---|---|
| **FastAPI + SQLAlchemy** | Typed schemas and explicit layers | Standard JWT and password libraries; validation at the edge | `Depends` lets tests replace the DB session and authentication | Stateless, scale by workers or replicas | OpenAPI generated from type hints, little boilerplate | **Chosen** |
| Spring Boot (Java) | Strong typing, mature ecosystem | Spring Security is very complete | Very good | Very good under heavy load | More boilerplate and a longer build/run cycle for a small team on a short timeline | Rejected: cost not justified by our load |
| NestJS / Express (Node) | Nest gives structure; plain Express leaves structure to us | Depends on the libraries we assemble | Good | Good | With Express we would assemble validation, ORM, OpenAPI and structure ourselves | Rejected: more decisions to assemble |
| Django REST Framework | Batteries included, strong conventions | Mature built-in auth | Good | Good | Fast to start | Rejected: the ORM and serializers pull business rules toward models and views, and OpenAPI needs an extra package |

PostgreSQL was chosen for integrity constraints (CHECK, unique, foreign keys) and window functions
used by the native SQL cases.

### Architecture alternatives considered
| Style | Advantages | Disadvantages for this project | Verdict |
|---|---|---|---|
| **Layered modular monolith** | One deployable unit; one database transaction covers a change and its audit entry (ADR-004); simple to test | Layer boundaries are kept by convention and review, not by tooling | **Chosen** |
| Full hexagonal / clean architecture | Domain fully independent of the ORM | Extra entity, ORM and DTO mapping for a mostly CRUD domain with modest business rules | Partly adopted (ports for external providers only) |
| Microservices | Independent deployment and scaling | Distributed transactions would break the atomic audit trail; operational overhead is not justified for one small bounded domain | Rejected |
| CQRS / event sourcing | Complete event history | High complexity; our `audit_logs` table and historical population records already give the needed history | Rejected |

### Consequences
+ Fast development, built-in OpenAPI documentation, typed request and response validation.
+ Business rules live in services, so most of them are tested without HTTP or a database.
- Synchronous SQLAlchemy keeps the code simple, but a worker is busy while it waits for the
  database. k6 showed requests queueing behind one worker; running 4 workers fixed it (ADR-012).
- Python is slower per request than the JVM (about 15 ms per request for one user in our
  measurements), which is acceptable for this workload.
- In-memory rate limiting is per process (ADR-010).
- Revisit when an asynchronous stack, a shared cache or several replicas become necessary.

---

## ADR-002: Authentication and authorization

### Status
Accepted

### Context
The API must be authenticated and authorized, with different permissions for
creating, editing, verifying and deleting village data.

### Decision
- Stateless JWT: short-lived access token (15 min) + longer refresh token (7 days),
  distinguished by a `type` claim so one cannot be used as the other.
- Passwords hashed with Argon2id (argon2-cffi). Never stored or logged in clear text.
- Four roles stored on the user: `admin`, `editor`, `verifier`, `viewer`.
  Public registration always yields `viewer`; only an admin can change roles.
- Authorization via a `require_roles(...)` dependency, so rules are declared at the route.
- The first admin is created with a CLI script, not through a public endpoint.
- Login returns the same error for unknown email and wrong password (no user enumeration).

### Consequences
+ No server-side session state; easy to scale horizontally.
+ Role checks are explicit and easy to test.
- Tokens cannot be revoked before they expire (a `jti` claim is included so a
  deny-list can be added later if needed).
- A role change takes effect for access tokens only after they expire or are refreshed
  (role is read from the DB on every request, so in practice it applies immediately).

---

## ADR-003: Unified error response format

### Status
Accepted

### Context
Clients and tests need one predictable error shape across the whole API.

### Decision
Every error (business, validation, auth, unknown route, unexpected) returns:

```json
{
  "timestamp": "2026-11-20T16:00:00+00:00",
  "status": 409,
  "code": "CONFLICT",
  "message": "A user with this email already exists",
  "details": [{"field": "email", "message": "..."}],
  "traceId": "9f1c..."
}
```

Services raise typed `AppError` subclasses (no HTTP knowledge in business logic);
global handlers translate them. Unexpected errors return a generic 500 and the
details are logged server-side only. `traceId` is the `X-Request-ID` (client-supplied
or generated) and is echoed in the response header for log correlation.

### Consequences
+ One format to document and test; no internals leak to clients.
+ Business layer stays independent of the web framework.
- Every new error type must subclass `AppError` to get the format.

---

## ADR-004: Audit trail and handling of changes

### Status
Accepted

### Context
Historical and demographic data is sensitive: the project requires that important
changes are auditable (who, when) and that data is never silently overwritten.

### Decision
- A single `audit_logs` table stores `user_id`, `action` (create/update/delete),
  `entity_type`, `entity_id`, a JSON `changes` payload (`before`/`after` of the
  fields that really changed) and a server-side timestamp.
- The audit row is written in the **same transaction** as the change (service layer
  commits once), so a change can never exist without its audit entry or vice versa.
- A PATCH that changes nothing writes nothing (no audit noise).
- Deletes are hard deletes; the full previous state is kept in the audit entry.
- The audit trail is readable only by admins (`GET /api/v1/audit-logs`).

### Consequences
+ Full accountability with one generic mechanism reusable for every entity.
+ Atomicity guaranteed by the transaction boundary.
- Hard delete loses referential history in the live tables (kept only in the audit log);
  soft delete could be added later if "restore" becomes a requirement.
- `user_id` becomes NULL if a user is ever deleted (history is kept).

---

## ADR-005: Population records - validation, provenance and conflicts

### Status
Accepted

### Context
Population is historical and comes from different references that may disagree.
The project requires source/reference metadata, explicit validation and consistency
rules, and a strategy for conflicting data instead of silent overwriting.

### Decision
Rules enforced in `PopulationService` (and mirrored by DB constraints where possible):
1. A record always has a `source_id` (NOT NULL, FK with RESTRICT: sources cannot be deleted while used).
2. `population >= 0`, `1800 <= reference_year <= current year` (DB: 1800..2100).
3. One record per (village, year, source) - UNIQUE constraint + friendly 409.
4. **Conflicts are kept, not resolved automatically**: different sources may report
   different values for the same year; both stay, and reads expose `has_conflict`.
5. Verification workflow: `pending -> verified | disputed`. Only `verifier`/`admin`
   change status; only `editor`/`admin` change values (separation of duties).
6. **Verified records are locked.** To correct one, a verifier first marks it `disputed`.
   Any edit returns the record to `pending` so changed data is never shown as verified.
7. Every create/update/status change/delete is written to the audit log in the same transaction.

### Consequences
+ Provenance and review state are part of the data model, not an afterthought.
+ No silent overwrite; history of who changed what is preserved.
- Consumers must handle several records per year (they decide which source to trust).
- A verifier can verify any record, including one they created in another role
  (a "four-eyes" check would need a `created_by` column - possible future work).

---

## ADR-006: External geocoding integration

### Status
Accepted

### Context
The project requires at least one external API that improves village data, integrated
robustly: timeouts and failures must not crash the system, retries and rate limits must be
considered, caching used when useful, and the provider must be replaceable.

### Decision
- **Provider:** Nominatim (OpenStreetMap): free, no API key (no secret to leak), good coverage
  of place names. Restricted to `countrycodes=ps`.
- **Port & adapter:** the app depends only on the `GeocodingProvider` protocol
  (`search(query, limit, country_code) -> list[GeoLocation]`). `NominatimGeocoder` is one
  adapter; `CachingGeocoder` is a decorator. Switching provider = one new class + one line
  in `build_geocoder`.
- **Timeouts:** 5 s total, 2 s connect.
- **Retries:** timeouts, network errors, HTTP 429 and 5xx are retried (max 2 retries) with
  exponential backoff 0.5 s, 1 s (capped at 5 s) and a small `Retry-After` is honoured.
  4xx responses are **not** retried: repeating an invalid request cannot succeed.
- **Rate limit:** calls are serialized and spaced >= 1.1 s (provider policy is 1 req/s) and
  requests carry an identifying `User-Agent`.
- **Cache:** in-memory TTL cache (24 h for hits, 1 h for empty results, 1000 entries, query
  normalised). **Failures are never cached.** The `TTLCache` interface (get/set) lets Redis
  replace it when running several instances.
- **Failure mapping:** exhausted retries -> `503 GEOCODING_UNAVAILABLE`; unusable response ->
  `502 GEOCODING_BAD_RESPONSE`, both in the standard error format with no internal details.
  The rest of the API is unaffected.
- **No silent overwrite:** `GET /villages/{id}/location-suggestions` only *suggests*
  candidates (with distance from the current coordinates). A human applies one through the
  normal audited `PATCH /villages/{id}`.
- Access limited to `editor`/`admin` so the shared provider quota can't be burned by anyone.

### Consequences
+ Provider outages degrade one feature only; behaviour is covered by offline tests
  (mock transport, fake clock), no real network needed in CI.
+ Replaceable provider, bounded outbound traffic, no secrets.
- The in-memory cache and throttle are per process (fine for one instance).
- Retries/throttle use blocking sleeps in a worker thread; acceptable at this scale,
  an async client would be the next step under heavy load.
- A public Nominatim instance has no SLA; production use should self-host or use a paid provider.

---

## ADR-007: Alternative names and geographic relations

### Status
Accepted

### Context
Villages have several names (spellings, transliterations, former/historical names) and
geographic relationships to neighbouring villages and to cities that are not modelled.

### Decision
- **Names** live in `village_names` with a controlled `name_type`, optional language, period
  note and source. One row per (village, name, type) (UNIQUE) and a name may not repeat the
  village's *current* Arabic/English name. Alternative names are also searched by `GET /villages?q=`.
- **Relations** live in `nearby_places`: the target is *either* another village
  (`related_village_id`) *or* a free-text `place_name`, enforced by a CHECK constraint
  (exactly one), plus "not itself" and "distance >= 0" checks. Two partial unique indexes
  prevent duplicates for each kind of target (a plain UNIQUE would not, because NULLs are distinct).
- Relations are **directional and never mirrored automatically**: a hidden second write would
  complicate audit and consistency. If a symmetric link is wanted, both sides are added explicitly.
- Rows pointing to a deleted village are removed by `ON DELETE CASCADE` at database level.
- `elevation_m` (-500..3000) and `area_km2` (> 0) are optional columns with CHECK constraints,
  because the data is only modelled "when reliable data is available".
- All writes are audited (`village_name`, `nearby_place`), and every fact may cite a source.

### Consequences
+ Integrity is enforced by the database, not only by application code.
+ Provenance and audit work the same way as for population records.
- Symmetric relations need two explicit entries.
- Free-text places are not normalised (two spellings of one city are two places).

---

## ADR-008: One generic service for village-owned content

### Status
Accepted

### Context
Events, landmarks, heritage items, economic items and facilities all follow the same rules:
the village must exist, a cited source must exist, duplicates are rejected, every write is audited
in the same transaction, and reads are eager-loaded. Writing five copies would violate the
"avoid repeated logic" requirement and multiply the places a rule can be forgotten.

### Decision
- `VillageChildRepository` (data access) and `VillageChildService` (rules + transaction + audit)
  implement the shared behaviour once. A subclass declares only what is specific: model,
  `unique_keys`, `ordering()`, an optional `validate_state()` and its filtered `list()`.
- `VillageChildMixin` gives the tables the same columns (`village_id` CASCADE, `source_id` SET NULL).
- Routers share one `_mount_write_routes()` for POST/PATCH/DELETE; each resource keeps its own GET
  because its filters differ (category, type, year range).
- Resources with genuinely different rules keep their own services (population records have a
  verification workflow, nearby places have a target rule).

### Consequences
+ A new content type = one model + schemas + a ~10-line service subclass; rules and audit come for free.
+ One set of behaviour to test; a parametrized test suite covers all five resources.
- A small amount of indirection (hooks) to understand; deliberate trade-off against duplication.
- If a resource's rules diverge a lot, it should leave the generic base rather than bend it.

---

## ADR-009: Testing strategy

### Status
Accepted

### Context
The project asks for a testing structure, test-data strategy, mocking decisions and a division
between unit and integration tests. The suite must be fast enough to run before every commit
and reliable enough to run in CI.

### Decision
- Two folders decide the level and the marker: `tests/unit` (fakes, no DB, no network) and
  `tests/integration` (real app + in-memory SQLite). `conftest.py` rejects tests outside both.
- Services are unit-tested against fake repositories and a fake session, asserting rules and the
  order `insert -> audit -> commit`. The HTTP contract, SQL and constraints are tested end to end.
- The database is **not** mocked in integration tests; external providers are replaced through
  dependency overrides or `httpx.MockTransport`; time is faked. Tests never use the real network.
- SQLite (foreign keys on) for speed locally; the same suite runs against PostgreSQL in CI.
- Coverage is measured with branch coverage and gated at 90%.

### Consequences
+ Fast feedback (`pytest -m unit` in seconds) and independent, order-free tests.
+ Layer wiring and database constraints are really exercised.
- SQLite is not PostgreSQL: dialect differences can slip through locally; CI on PostgreSQL and
  manual migration checks on the real container are the safety nets.
- Faking repositories couples unit tests to the services' collaborators; acceptable because the
  integration level catches real wiring errors.

---

## ADR-010: Per-IP API Rate Limiting

**Status:** Accepted
### Context

Qaryati needs to limit accidental overload and repeated login/register attempts. API errors already have a common response shape and request trace ID.

### Decision
Use a 60-second per-IP, per-category in-memory fixed window, with separate buckets for login (5/min), register (3/min), and other API requests (120/min). Return HTTP 429, `Retry-After` (seconds), and the existing common error JSON (`RATE_LIMITED`). Disable with `RATE_LIMIT_ENABLED=false` for controlled load tests. Do not trust client-supplied forwarded IP headers. Exempt OPTIONS preflight requests.

### Consequences
Simple, dependency-free and testable, but counters are **per Python process** and reset on restart; this does not enforce a shared quota across workers or replicas. Fixed windows allow bursts around boundaries. For multi-instance production, use a shared Redis-backed limiter and configure trusted reverse-proxy client IP handling. These limits are starting defaults and should be tuned from traffic data.

---

## ADR-011: Structured JSON Request Logging

**Status:** Accepted

### Context
Qaryati needs searchable, consistent request diagnostics correlated with its `X-Request-ID` error trace IDs.

### Decision
Emit one JSON access log per request with UTC timestamp, level, logger, request ID, HTTP method, path (without query string), status, and elapsed milliseconds. Configure log level via `LOG_LEVEL` (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`). Do not include Authorization headers, cookies, request or response bodies, query parameters, passwords, or tokens. Preserve existing log handlers; install a managed JSON handler once.

### Consequences
Access logs can be indexed and correlated with error responses. Sensitive path
parameters must be normalized to route templates or redacted before logging.
Exception logs and third-party logger output require a separate audit and
centralized redaction policy to prevent exposure of passwords, tokens, personal
data, or other sensitive information. Log retention and access control must be
configured by deployment operators.

---

## ADR-012: Run the API with several worker processes

### Status
Accepted

### Context
k6 measurements (see `docs/performance.md`) showed that a request needs about 15 ms to be
processed with one concurrent user but 113 ms on average with 20 users. PostgreSQL executes the
search in about 1 to 2 ms, so the delay was not in the database. The API ran as a single
uvicorn process with `--reload` (the development command in the `Dockerfile`), so concurrent
requests waited for each other.

### Decision
- Run uvicorn **without `--reload` and with 4 workers** when benchmarking and in any
  production-like run. The override lives in `performance/docker-compose.perf.yml`
  (`docker compose -f docker-compose.yml -f performance/docker-compose.perf.yml up -d --force-recreate api`).
- The development `Dockerfile` command is unchanged here; the production container setup is
  handled in the Docker/production task.

### Alternatives considered
- **`pg_trgm` GIN index on village names.** Rejected: `EXPLAIN ANALYZE` showed the search takes
  1.2 ms and the count 1.9 ms, so an index cannot remove the observed latency.
- **Caching read responses.** Not needed to remove this bottleneck; would add invalidation
  complexity (audit log, verification status) for no measured gain.

### Consequences
+ With 4 workers: read avg 113 -> 47 ms (-59 %), p95 207 -> 133 ms, throughput +40 %; write avg
  90 -> 37 ms (-59 %), p95 194 -> 78 ms, throughput +27 %. Error rate stayed at 0 %.
+ 8 workers were also tested: reads about the same as 4 (avg 44 ms), writes slower than 4
  (avg 55 ms). 4 is kept; the difference may be noise because each figure is a single run.
- **Rate limiting is per process** (`app/core/rate_limit.py` keeps counters in memory), so with
  4 workers the effective limit is up to 4 times the configured value. A shared store (for
  example Redis) is required for exact limits.
- **The geocoding cache and throttle are per process** (`get_geocoder` is cached per process),
  so each worker has its own cache and external-provider throttle.
- Database connections multiply: each worker has its own SQLAlchemy pool (default 5 plus 10
  overflow), so up to 60 connections with 4 workers; this must stay below PostgreSQL's
  `max_connections` (default 100).
- Without `--reload`, code changes need a container restart.
- Latency under load (47 ms) is still above single-user latency (16 ms); we did not find out why.

---

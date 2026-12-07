# Qaryati: Palestinian Villages Knowledge Platform

![Qaryati](https://github.com/basmalahd/Qaryati_Project/wiki/cover.png)

**Advanced Software Engineering, Fall 2026** · Course project · Dr. Amjad AbuHassan


---

## Overview

Qaryati is an API-centric backend for structured, source-backed information about Palestinian villages: identity and names, geography, historical population records, history and heritage, agriculture and facilities.

Data quality is part of the domain: every population value cites a source, conflicting values are kept and flagged (not overwritten), and every change is audited.

- Repository: https://github.com/basmalahd/Qaryati_Project
- Repository: https://github.com/basmalahd/Qaryati_Project
- Public API documentation: https://r0tnsbivb3.apidog.io
- Run locally (development only): `http://localhost:8000/docs`

---

## Scope

| Area | What the API supports |
|---|---|
| Identity and names | Current and alternative names, name origin, governorate, nearby villages and cities |
| Geography | Coordinates, elevation, area, geocoding suggestions from an external provider |
| Population | Historical records with year and source; conflict detection; verification workflow |
| History and heritage | Overview, timeline events, landmarks, heritage items |
| Economy and community | Agriculture, crafts, industries, public facilities (supporting context only) |
| Data quality | Sources, roles (viewer, editor, verifier, admin), audit log with before/after values |

Out of scope: user interface, municipal complaint or service management.

## Tech stack

| Concern | Choice |
|---|---|
| Language and framework | Python 3.12, FastAPI |
| Database and ORM | PostgreSQL 16, SQLAlchemy 2.0, Alembic migrations (native SQL for selected queries) |
| Security | JWT (access and refresh tokens), Argon2 password hashing, role-based access, CORS, per-IP rate limiting |
| Operations | Docker Compose (development and production files), structured JSON logs with request IDs |
| Quality | pytest (unit and integration), Ruff, GitHub Actions CI with PostgreSQL |
| Performance | k6 load tests |

Reasoning for the stack: [Architecture Decision Records](Architecture-Decision-Records) (ADR-001).

## Documentation map

| Page | Content |
|---|---|
| [Architecture](Architecture) | Layers, components, dependency direction, diagram |
| [Database Schema](Database-Schema) | ERD and modelling decisions |
| [API Design](API-Design) | Conventions, authentication flow, roles, error model, endpoint index |
| [Security and Deployment](Security-and-Deployment) | CORS, rate limiting, logging, production Docker, deployment steps |
| [External API Integration](External-API-Integration) | Geocoding provider behind a port: timeout, retry, cache |
| [Performance Testing](Performance-Testing) | k6 scenarios, results, bottleneck analysis, optimisation |
| [Testing Strategy](Testing-Strategy) | Unit vs integration tests, fakes, coverage gate |
| [Engineering Decisions](Engineering-Decisions) | Register of internal engineering decisions |
| [Architecture Decision Records](Architecture-Decision-Records) | ADR-001 to ADR-012 |

## Quick start

```bash
git clone https://github.com/basmalahd/Qaryati_Project.git
cd Qaryati_Project
cp .env.example .env          # set JWT_SECRET_KEY (32+ characters)
docker compose up --build
docker compose exec api alembic upgrade head
docker compose exec api python -m app.scripts.create_admin --email you@example.com --name "Your Name"
```

Then open `http://localhost:8000/docs`.

Optional seed data:

```bash
# Demo data: 8 real villages with illustrative (not official) population values
docker compose exec api python -m app.scripts.seed_demo_data

# Bulk synthetic data for performance runs (k6)
docker compose exec api python -m app.scripts.seed_performance_data
```

Demo rows use the slug prefix `demo-village-` and performance rows use `seed-village-`, so the two datasets never overlap. Each script has a `--clean` option that removes only its own rows.

## Highlights

- **Population as history, not one number:** each record has a year and a source; conflicting values from different sources are kept and flagged.
- **Audit trail:** who changed what and when, in the same transaction as the change.
- **Resilient integration:** the geocoding provider can fail or time out without affecting the API.
- **Evidence-based optimisation:** measured with k6; an index was rejected because the database was about 2% of request time, and the real bottleneck (one worker process) was fixed.
- **Quality gates:** Ruff and 245 tests (about 99% coverage) run on every pull request.

### Testing metrics clarification

The figures below refer to two different runs and are not contradictory:

- **245 tests, about 99% coverage:** the full suite (unit and integration) run with `pytest --cov=app`, and the same suite that runs in CI on every pull request.
- **92 tests:** a selected subset of backend tests executed inside Docker during the local production validation of November 27, 2026, as recorded in the [Production Validation Report](https://github.com/basmalahd/Qaryati_Project/blob/main/docs/production-validation-report.md). That report covers a local Docker run only; it does not claim these results for GitHub Actions or for a public deployment.

## Team

| Member | Branch |
|---|---|
| Basmalah Dwekat | `basmalah` |
| Shaimaa Ghanim | `shimaa` |
| Hanaa Atallah | `hanaa` |

Work was done on feature branches and merged through reviewed pull requests ([CONTRIBUTING](https://github.com/basmalahd/Qaryati_Project/blob/main/CONTRIBUTING.md)).
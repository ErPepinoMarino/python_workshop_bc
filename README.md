<a id="top"></a>

# Python Backend Bootcamp

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/uv-package%20manager-DE5FE9)](https://docs.astral.sh/uv/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Uvicorn](https://img.shields.io/badge/Uvicorn-ASGI-499848)](https://www.uvicorn.org/)
[![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2-D71F00?logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Alembic](https://img.shields.io/badge/Alembic-migrations-6BA539)](https://alembic.sqlalchemy.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![ARQ](https://img.shields.io/badge/ARQ-jobs-000000)](https://arq-docs.helpmanual.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![structlog](https://img.shields.io/badge/structlog-JSON%20logs-4B8BBE)](https://www.structlog.org/)
[![Ruff](https://img.shields.io/badge/Ruff-linter-D7FF64?logo=ruff&logoColor=black)](https://docs.astral.sh/ruff/)
[![mypy](https://img.shields.io/badge/mypy-strict-2A6DB2)](https://mypy-lang.org/)
[![pytest](https://img.shields.io/badge/pytest-tested-0A9EDC?logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

**[Español](#espanol)** · **[English](#english)**

---

<a id="espanol"></a>

# Español

Repositorio de formación en Python backend para desarrolladores con experiencia previa en otros lenguajes. Cinco módulos independientes, cada uno con sus dependencias, pruebas y comando de ejecución, que convergen al final en una aplicación integrada ejecutable con Docker Compose.

## Módulos

| Módulo | Contenido | Comando |
|---|---|---|
| [`01_core_validation`](modules/01_core_validation) | Validación de dominio con Pydantic v2 | `uv run pytest tests/` |
| [`02_api_layer`](modules/02_api_layer) | API REST con FastAPI, DI y OpenAPI | `uv run uvicorn main:app --reload --port 8010` |
| [`03_persistence`](modules/03_persistence) | PostgreSQL, SQLAlchemy 2 async y Alembic | `uv run alembic upgrade head && uv run pytest tests/` |
| [`04_background_jobs`](modules/04_background_jobs) | Redis, worker ARQ, reintentos, idempotencia y DLQ | `uv run arq background_jobs.worker.WorkerSettings` |
| [`05_integrated_app`](modules/05_integrated_app) | App integrada: API + worker + PostgreSQL + Redis en Docker Compose | `docker compose -f modules/05_integrated_app/docker-compose.yml up --build` |

Cada módulo documenta en su propio `README.md` el arranque, el uso y las decisiones de diseño.

## Requisitos

- Python 3.12 o posterior.
- [uv](https://docs.astral.sh/uv/) para dependencias y ejecución.
- Docker con el daemon iniciado, para los módulos con PostgreSQL o Redis.

## Arranque rápido

Todo el sistema integrado, desde la raíz del repositorio:

```powershell
docker compose -f modules/05_integrated_app/docker-compose.yml up --build -d
```

La API queda en `http://127.0.0.1:8020`, con Swagger UI en `/docs` y readiness en `/ready`.

Un módulo suelto, por ejemplo:

```powershell
cd modules/01_core_validation
uv sync --locked
uv run pytest tests/
```

## Calidad

Cada módulo pasa Ruff, mypy estricto y pytest. La CI de GitHub Actions ejecuta un job por módulo, más un job end-to-end que levanta el stack completo con Docker Compose. `main` está protegida: requiere pull request y checks en verde.

## Estructura

```text
modules/
  01_core_validation/
  02_api_layer/
  03_persistence/
  04_background_jobs/
  05_integrated_app/
.github/workflows/ci.yml
```

---

<a id="english"></a>

# English

Python backend training repository for developers with prior experience in other languages. Five independent modules, each with its own dependencies, tests and run command, converging at the end into an integrated application runnable with Docker Compose.

## Modules

| Module | Content | Command |
|---|---|---|
| [`01_core_validation`](modules/01_core_validation) | Domain validation with Pydantic v2 | `uv run pytest tests/` |
| [`02_api_layer`](modules/02_api_layer) | REST API with FastAPI, DI and OpenAPI | `uv run uvicorn main:app --reload --port 8010` |
| [`03_persistence`](modules/03_persistence) | PostgreSQL, SQLAlchemy 2 async and Alembic | `uv run alembic upgrade head && uv run pytest tests/` |
| [`04_background_jobs`](modules/04_background_jobs) | Redis, ARQ worker, retries, idempotency and DLQ | `uv run arq background_jobs.worker.WorkerSettings` |
| [`05_integrated_app`](modules/05_integrated_app) | Integrated app: API + worker + PostgreSQL + Redis on Docker Compose | `docker compose -f modules/05_integrated_app/docker-compose.yml up --build` |

Each module documents startup, usage and design decisions in its own `README.md`.

## Requirements

- Python 3.12 or later.
- [uv](https://docs.astral.sh/uv/) for dependencies and execution.
- Docker with the daemon running, for modules that need PostgreSQL or Redis.

## Quick start

The whole integrated system, from the repository root:

```powershell
docker compose -f modules/05_integrated_app/docker-compose.yml up --build -d
```

The API is served at `http://127.0.0.1:8020`, with Swagger UI at `/docs` and readiness at `/ready`.

A single module, for example:

```powershell
cd modules/01_core_validation
uv sync --locked
uv run pytest tests/
```

## Quality

Every module passes Ruff, strict mypy and pytest. GitHub Actions CI runs one job per module plus an end-to-end job that brings up the full Docker Compose stack. `main` is protected: pull request and green checks required.

## Structure

```text
modules/
  01_core_validation/
  02_api_layer/
  03_persistence/
  04_background_jobs/
  05_integrated_app/
.github/workflows/ci.yml
```

[Back to top](#top)

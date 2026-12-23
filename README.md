# Realmile Logistics

A last-mile logistics and SLA tracking system. Staff scan parcels in from delivery partners, dispatch them to riders, track every status change, and watch delivery SLAs from a dashboard..

This repo holds the two application tiers of the 3-tier app:

| Tier     | Folder                   | Stack                                                   |
| -------- | ------------------------ | ------------------------------------------------------- |
| Frontend | [`frontend/`](frontend/) | Next.js, React, Tailwind CSS, shadcn/ui                 |
| API      | [`app/`](app/)           | FastAPI, SQLAlchemy (async), asyncpg, Alembic           |
| Database | external                 | PostgreSQL (a managed Postgres in deployed environments) |

## Features

- **Parcel scan-in** by waybill number, with the partner detected from the waybill prefix
- **Dispatch** parcels to riders and foot couriers
- **Status tracking** with a full timeline of tracking events per parcel
- **SLA tracking**: 5-day delivery deadline and 5-day return deadline, with an overdue list
- **Dashboard stats**: counts by status, SLA breaches, rider workload, efficiency score
- **Role-based access**: `admin`, `accountant`, `marketing`, `ops_staff`, `rider`, `foot_courier`
- **Auth**: Argon2 password hashing and JWT bearer tokens
- **Observability**: Prometheus metrics at `/metrics`, DB-aware health check at `/health`

## Project layout

```
.
├── app/
│   ├── main.py          # FastAPI app, CORS, metrics, /health, router wiring
│   ├── migrate.py       # Applies Alembic migrations, then exits
│   ├── api/             # Routes and auth dependencies
│   ├── core/            # Settings (env vars) and security helpers
│   ├── db/              # Async engine and session
│   ├── models/          # SQLAlchemy models: User, Partner, Parcel, TrackingEvent
│   ├── schemas/         # Pydantic request/response models
│   └── services/        # Business logic
├── alembic/             # Migrations (configured in code, no alembic.ini)
├── tests/
│   ├── unit/            # No database needed
│   └── integration/     # Real Postgres, opt-in
├── frontend/            # Next.js web app
├── Dockerfile           # API image
├── docker-compose.yml   # migrate + api + web
└── .github/workflows/ci.yml
```

## API

All routes are under `/api/v1`. Interactive docs are at `/api/docs` (Swagger) and `/api/redoc`.

| Method | Path                               | Access              | Purpose                                |
| ------ | ---------------------------------- | ------------------- | -------------------------------------- |
| POST   | `/auth/signup`                     | Open once           | Creates the first user as admin, then closes |
| POST   | `/auth/login`                      | Public              | Returns a JWT (form fields `username`, `password`) |
| GET    | `/users/me`                        | Any user            | Current user                           |
| GET    | `/users/`                          | Admin               | List users                             |
| POST   | `/users/`                          | Admin               | Create a user                          |
| DELETE | `/users/{user_id}`                 | Admin               | Delete a user                          |
| GET    | `/users/team/{role}`               | Admin, ops staff    | Users with a given role                |
| GET    | `/users/operations/riders`         | Any user            | Riders and foot couriers               |
| POST   | `/partners/`                       | Admin               | Create a delivery partner              |
| GET    | `/partners/`                       | Any user            | List partners                          |
| POST   | `/parcels/scan-in`                 | Admin, ops staff    | Scan a waybill into the system         |
| GET    | `/parcels/`                        | Any user            | All parcels with history               |
| GET    | `/parcels/overdue-delivery`        | Any user            | Parcels past the delivery SLA          |
| PATCH  | `/parcels/dispatch`                | Any user            | Assign a parcel to a rider             |
| PATCH  | `/parcels/update-status`           | Any user            | Change a parcel's status               |
| GET    | `/dashboard/stats`                 | Any user            | Dashboard numbers                      |

Outside `/api/v1`: `GET /health` (200 when the database is reachable, 503 otherwise) and `GET /metrics` (Prometheus).

## Configuration

Settings are read from environment variables or a `.env` file. Copy [`.env.example`](.env.example) to `.env` and fill it in. **Never commit `.env`.**

| Variable                      | Required | Default                 | Description                                   |
| ----------------------------- | :------: | ----------------------- | --------------------------------------------- |
| `DATABASE_URL`                | ✅       |                         | `postgresql+asyncpg://<user>:<password>@<host>/<db>` (no `?sslmode=` query) |
| `DATABASE_SSL`                |          | `true`                  | Set `false` for a local Postgres without SSL  |
| `SECRET_KEY`                  | ✅       |                         | JWT signing key — generate with `openssl rand -hex 32` |
| `ALGORITHM`                   | ✅       |                         | JWT algorithm, e.g. `HS256`                   |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | ✅       |                         | Token lifetime in minutes                     |
| `CORS_ORIGINS`                |          | `http://localhost:3000` | Comma-separated allowed frontend origins      |
| `DEBUG`                       |          | `false`                 | Log every SQL statement                       |
| `NEXT_PUBLIC_API_URL`         |          | `http://localhost:8000/api/v1` | API URL the browser uses; baked into the frontend at **build** time |

## Running locally

### With Docker Compose (recommended)

```bash
cp .env.example .env   # then edit the values
docker compose up --build
```

This starts three services in order:

1. `migrate` — applies Alembic migrations, then exits
2. `api` — FastAPI on <http://localhost:8000>, health-checked via `/health`
3. `web` — Next.js on <http://localhost:3000>, started once the API is healthy

### Without Docker

Requires Python 3.14, [uv](https://docs.astral.sh/uv/) and Node.js 22.

```bash
# API
uv sync
uv run python -m app.migrate
uv run uvicorn app.main:app --reload --port 8000

# Frontend (separate terminal)
cd frontend
cp .env.example .env.local
npm ci
npm run dev
```

### First login

Create the first admin by calling `POST /api/v1/auth/signup` once (e.g. from `/api/docs`). After that, signup is closed and the admin creates all other users through `POST /api/v1/users/`.

## Database migrations

Migrations live in [`alembic/versions/`](alembic/versions/). Alembic is configured in code, so there is no `alembic.ini`.

```bash
uv run python -m app.migrate     # apply all pending migrations
```

In Kubernetes and Compose, migrations run as a separate one-off job before the API starts.

## Tests

```bash
# Unit tests — no database needed (tests/conftest.py supplies dummy settings)
uv run pytest tests/unit

# Integration tests — need a throwaway local Postgres with migrations applied
export RUN_INTEGRATION_TESTS=1
export DATABASE_URL=postgresql+asyncpg://<user>:<password>@localhost:5432/<test-db>
export DATABASE_SSL=false
export SECRET_KEY=<any-test-value> ALGORITHM=HS256 ACCESS_TOKEN_EXPIRE_MINUTES=60
uv run python -m app.migrate
uv run pytest tests/integration --cov=app
```

> ⚠️ Integration tests **truncate every table** before each test. As a safeguard they only run when `RUN_INTEGRATION_TESTS=1` is set **and** the database host is local (`localhost`, `127.0.0.1`, `postgres` or `db`).

## Docker images

| Image | Dockerfile                                     | Port | Notes |
| ----- | ---------------------------------------------- | ---- | ----- |
| API   | [`Dockerfile`](Dockerfile)                     | 8000 | `python:3.14-slim`, deps installed with uv, pip/setuptools removed |
| Web   | [`frontend/Dockerfile`](frontend/Dockerfile)   | 3000 | Multi-stage `node:22-alpine`, Next.js standalone output, npm removed! |

The web image needs `NEXT_PUBLIC_API_URL` as a build arg:

```bash
docker build -t <registry>/<api-image>:<tag> .
docker build -t <registry>/<web-image>:<tag> \
  --build-arg NEXT_PUBLIC_API_URL=<public-api-url> ./frontend
```

## CI/CD

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on pull requests and pushes to `main`:

1. **unit-tests** — `pytest tests/unit`
2. **integration-tests** — spins up a Postgres service, applies migrations, runs unit + integration tests with coverage
3. **sast** — SonarQube Cloud scan with the coverage report; waits for the quality gate
4. **build-tag-images** — builds the API and web images, scans them with Trivy (fails on HIGH/CRITICAL), and pushes them to Docker Hub tagged with the commit SHA and `latest` (push skipped on PRs)
5. **update-gitops** — on `main` only, bumps the image tags in the GitOps repo so Argo CD deploys the new version
6. **notify-team** — always runs; posts the job results to Slack

Required GitHub settings:

| Kind     | Name                  | Purpose                                     |
| -------- | --------------------- | ------------------------------------------- |
| Variable | `organization`        | SonarQube Cloud organization                |
| Variable | `project`             | SonarQube Cloud project key                 |
| Variable | `DOCKERHUB_USERNAME`  | Docker Hub namespace                        |
| Variable | `API_IMAGE`           | API image name                              |
| Variable | `WEB_IMAGE`           | Web image name                              |
| Variable | `NEXT_PUBLIC_API_URL` | Public API URL baked into the web image     |
| Secret   | `SONAR_TOKEN`         | SonarQube Cloud token                       |
| Secret   | `DOCKERHUB_TOKEN`     | Docker Hub access token                     |
| Secret   | `GITOPS_DEPLOY_KEY`   | SSH deploy key with **write** access to the GitOps repo |
| Secret   | `SLACK_WEBHOOK_URL`   | Slack workflow webhook                      |

## Deployment

The images run on the EKS cluster provisioned by the Terraform in `infra/`. Argo CD watches the GitOps repo; when CI bumps an image tag there, Argo CD rolls out the new version. The Kubernetes manifests (namespace, API, frontend, ingress) live in the separate config/GitOps repo.

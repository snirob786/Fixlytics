# Fixlytics

**Business website discovery and lead intelligence**, built with Next.js, NestJS, PostgreSQL and Redis.

Fixlytics helps a developer or business researcher narrow a search by keyword, area and platform, review discovered businesses, and save leads for further analysis. Its design separates discovery, storage and scoring so search results can be reused instead of repeatedly calling an external provider.

> **Status:** development prototype. Search integration, persistence and the dashboard foundation are implemented; the Explore workspace uses deterministic sample website scores. Real website auditing, end-to-end enrichment and personalized outreach are not presented as production-ready features.

## What the code supports

- **Business discovery:** Google Custom Search integration, query normalization and platform filtering.
- **Search caching:** a normalized query hash, database-backed result freshness and Redis-backed provider quota tracking.
- **Structured data:** search results linked to normalized domains, with models for businesses, contacts and social profiles.
- **Explore workspace:** preview sample SEO, performance and design scores, then save selected leads; saved-search, lead and analysis records persist through Prisma.
- **Authentication:** registration, login, refresh and logout using HttpOnly cookies, hashed refresh tokens and protected API endpoints.
- **Pipeline foundation:** BullMQ search and enrichment workers, configuration validation and a scoring service. The workers exist in the codebase, while the current search endpoint performs its discovery synchronously.

The sample Explore scores are not measurements of live websites. The enrichment workers and future analysis integrations are part of the ongoing roadmap, not a verified live outreach service.

## Architecture

```mermaid
flowchart LR
    UI["Next.js dashboard"] --> API["NestJS REST API /api/v1"]
    API --> Auth["Authentication and session handling"]
    API --> Search["Search and Explore services"]
    Search --> Adapter["Search provider adapter"]
    Adapter --> Google["Google Custom Search API"]
    Adapter --> Redis[("Redis quota tracking")]
    Search --> DB[("PostgreSQL / Prisma")]
    Auth --> DB
    Redis -.-> Workers["BullMQ pipeline workers"]
    Workers -.-> DB
```

Dashed connections represent the worker pipeline foundation rather than the current synchronous search request path.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript, Redux Toolkit, Tailwind CSS 4 |
| Backend | NestJS 10, REST, TypeScript, Passport/JWT, class-validator, Zod |
| Data | PostgreSQL 16, Prisma 6, Redis 7 |
| Jobs | BullMQ 5 |
| Development | pnpm workspace, Docker Compose, Jest |

## Repository layout

| Path | Purpose |
| --- | --- |
| `apps/frontend` | Next.js application |
| `apps/backend` | REST API, auth, discovery, domain and lead modules |
| `apps/backend/prisma` | Database schema and migrations |
| `packages/types` | Shared TypeScript types |
| `packages/utils` | Shared helpers |
| `infra/docker` | Docker development and deployment configuration |
| `docs/EXECUTION_PLAN.md` | Phased engineering roadmap |

## Run locally

### Prerequisites

- Node.js 20 or later and pnpm 9 (the repository declares pnpm 9.15.4).
- Docker with Compose, or a locally running PostgreSQL and Redis instance.
- A Google Custom Search API key and Programmable Search Engine ID with access to the provider.

### Configure

From the repository root:

```bash
cp apps/backend/.env.example apps/backend/.env
cp apps/frontend/.env.example apps/frontend/.env.local
```

Add or configure these values in the **backend** `.env` (the required Google settings may not appear in the backend example file):

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection string |
| `GOOGLE_API_KEY` | Server-side search provider key |
| `GOOGLE_CSE_ID` | Programmable Search Engine ID |
| `JWT_SECRET` | Random secret, at least 32 characters for production |
| `FRONTEND_ORIGIN` | Frontend origin, default `http://localhost:3000` |
| `SEARCH_CACHE_TTL_DAYS` | Cache freshness window; default 7 |
| `SEARCH_DAILY_LIMIT` | Application provider-request limit; default 90 |
| `SCRAPER_MODE` | Fixture mode is the development default for the legacy analysis path |

For the frontend, set `NEXT_PUBLIC_API_URL=http://localhost:4000/api/v1` in `.env.local`. Keep tokens and server-side API keys out of frontend bundles and version control.

### Option A: Docker Compose

```bash
pnpm dev
```

This starts the development stack (PostgreSQL, Redis, API and frontend), applies migrations and runs the app with development watchers. The Compose configuration supplies container-to-container PostgreSQL/Redis URLs, so the backend env file still needs the search credentials. Use `pnpm docker:up` for the separate compiled Compose stack, and `pnpm docker:ps`, `pnpm docker:logs`, or `pnpm docker:down` to manage that stack.

### Option B: local app processes

Make sure PostgreSQL and Redis are running and the connection strings point to them:

```bash
pnpm install
pnpm --filter @fixlytics/backend db:generate
pnpm --filter @fixlytics/backend db:migrate
pnpm --filter @fixlytics/backend dev
```

In another terminal:

```bash
pnpm --filter @fixlytics/frontend dev
```

- Web app: http://localhost:3000
- API base: http://localhost:4000/api/v1

The backend development script compiles TypeScript and runs nodemon to avoid stale incremental builds.

### API overview

All paths below are relative to `/api/v1`.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | API health check |
| POST | `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` | Session operations |
| GET | `/auth/me` | Current authenticated user |
| POST | `/search` | Business search |
| GET | `/search/:hash` | Read cached search results/status |
| GET | `/explore/config` | Explore configuration |
| POST | `/explore/search`, `/explore/save` | Sample-score discovery and selection |
| GET, POST | `/searches` | Saved searches |
| GET | `/searches/:id/leads`, `/leads`, `/leads/:id` | Lead access |

Try the public health endpoint once the API starts:

```bash
curl http://localhost:4000/api/v1/health
```

### Quality checks

```bash
pnpm test
pnpm lint
pnpm build
```

These are the repository's available checks, not a claim that a production deployment or all tests have been verified.

## Engineering focus

- Modular API design, separation of external provider access from domain logic, and a relational schema for reusable search data.
- Cache reuse and configurable provider-request budgets to manage recurring API usage.
- Frontend/backend type sharing, cookie-based authentication, validation, throttling and repeatable container development.
- Explicitly distinguishing demo scoring and pipeline foundations from production capabilities.

See the [execution plan](docs/EXECUTION_PLAN.md) for remaining implementation and hardening work.

Built by [Saifur Rahman Nirob](https://github.com/snirob786).

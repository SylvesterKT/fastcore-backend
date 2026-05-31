# FastCore Backend

![Python](https://img.shields.io/badge/Python-3.11-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-0.111-green) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue) ![Redis](https://img.shields.io/badge/Redis-7-red) ![Docker](https://img.shields.io/badge/Docker-Compose-blue) ![License](https://img.shields.io/badge/License-MIT-green)

> **Production-grade Python backend engineering showcase demonstrating REST API design, async processing, database optimization, caching strategies, authentication, and cloud-ready deployment.**

## Overview

FastCore Backend is a reference implementation of a high-performance Python web service built with industry best practices. It demonstrates how to architect, build, and deploy a scalable backend system that handles thousands of concurrent requests with sub-100ms response times.

This project serves as a showcase of backend engineering competency across: API design, data modelling, security, caching, observability, and DevOps.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer (Nginx)                  │
└───────────────────────┬────────────────────────────────────┘
                        │
          ┌─────────────▼─────────────┐
          │      FastAPI Application   │
          │  (Async, Uvicorn Workers)  │
          └──┬──────────┬─────────────┘
             │          │
    ┌────────▼──┐  ┌────▼──────────┐
    │ PostgreSQL │  │  Redis Cache  │
    │  (Primary) │  │  (Sessions +  │
    │            │  │   Rate Limit) │
    └────────────┘  └───────────────┘
             │
    ┌────────▼──────────┐
    │  Celery Workers   │
    │  (Async Tasks)    │
    └───────────────────┘
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | FastAPI 0.111 + Uvicorn |
| Database | PostgreSQL 16 + SQLAlchemy 2.0 (async) |
| Cache | Redis 7 (sessions, rate limiting, response cache) |
| Task Queue | Celery + Redis broker |
| Auth | JWT (RS256) + OAuth2 password flow |
| Migrations | Alembic |
| Validation | Pydantic v2 |
| Testing | Pytest + httpx + pytest-asyncio |
| Monitoring | Prometheus + Grafana |
| Container | Docker + Docker Compose |
| CI/CD | GitHub Actions |

## Key Features

### API Design
- RESTful endpoints following OpenAPI 3.1 specification
- Automatic interactive docs at `/docs` (Swagger UI) and `/redoc`
- Request/response validation with Pydantic v2
- Standardised error responses with RFC 7807 Problem Details
- API versioning (`/api/v1/`, `/api/v2/`)
- Cursor-based pagination for large datasets

### Authentication & Security
- JWT authentication with RS256 signing (asymmetric keys)
- Refresh token rotation with revocation
- Role-based access control (RBAC): admin, user, readonly
- Password hashing with bcrypt (cost factor 12)
- Rate limiting: per-user and per-IP via Redis sliding window
- CORS configuration with origin allowlist
- Security headers middleware (HSTS, CSP, X-Frame-Options)

### Database Layer
- Async SQLAlchemy 2.0 with connection pooling
- Alembic migrations with rollback support
- Optimised queries with proper indexing strategy
- Soft deletes and audit trails (created_at, updated_at, deleted_at)
- Read replica routing for SELECT queries

### Caching Strategy
- Redis response caching with TTL management
- Cache invalidation on write operations
- Session storage in Redis (stateless app servers)
- Distributed rate limiting counters

### Async Task Processing
- Celery workers for background jobs
- Email notifications, report generation, data exports
- Task retry with exponential backoff
- Dead letter queue for failed tasks

### Observability
- Structured JSON logging (correlation IDs per request)
- Prometheus metrics endpoint (`/metrics`)
- Health check endpoints (`/health`, `/ready`)
- Distributed tracing with OpenTelemetry
- Grafana dashboards for API latency, error rates, throughput

## Database Schema

```sql
-- Users table
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(255) UNIQUE NOT NULL,
    username    VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role        VARCHAR(20) DEFAULT 'user',
    is_active   BOOLEAN DEFAULT true,
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW(),
    deleted_at  TIMESTAMPTZ
);
CREATE INDEX idx_users_email ON users(email) WHERE deleted_at IS NULL;

-- Refresh tokens
CREATE TABLE refresh_tokens (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
    token_hash  VARCHAR(255) NOT NULL,
    expires_at  TIMESTAMPTZ NOT NULL,
    revoked_at  TIMESTAMPTZ,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Audit log
CREATE TABLE audit_log (
    id          BIGSERIAL PRIMARY KEY,
    user_id     UUID REFERENCES users(id),
    action      VARCHAR(100) NOT NULL,
    resource    VARCHAR(100),
    resource_id UUID,
    ip_address  INET,
    user_agent  TEXT,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_audit_user_time ON audit_log(user_id, created_at DESC);
```

## API Reference

### Authentication
```
POST   /api/v1/auth/register     Register new user
POST   /api/v1/auth/login        Login, returns JWT pair
POST   /api/v1/auth/refresh      Refresh access token
POST   /api/v1/auth/logout       Revoke refresh token
```

### Users
```
GET    /api/v1/users/me          Get current user profile
PATCH  /api/v1/users/me          Update profile
DELETE /api/v1/users/me          Soft delete account
GET    /api/v1/users             List users (admin only)
GET    /api/v1/users/{id}        Get user by ID (admin)
```

### Resources (Example CRUD)
```
GET    /api/v1/items             List items (paginated)
POST   /api/v1/items             Create item
GET    /api/v1/items/{id}        Get item
PUT    /api/v1/items/{id}        Update item
DELETE /api/v1/items/{id}        Delete item
```

### Admin
```
GET    /api/v1/admin/stats       System statistics
GET    /api/v1/admin/users       All users with filters
PATCH  /api/v1/admin/users/{id}  Update user role/status
```

## Project Structure

```
fastcore-backend/
├── src/
│   ├── api/
│   │   └── v1/
│   │       ├── auth.py
│   │       ├── users.py
│   │       ├── items.py
│   │       └── admin.py
│   ├── core/
│   │   ├── config.py           # Settings (pydantic-settings)
│   │   ├── security.py         # JWT, password hashing
│   │   ├── dependencies.py     # FastAPI deps injection
│   │   └── middleware.py       # Rate limit, logging, CORS
│   ├── db/
│   │   ├── session.py          # Async SQLAlchemy engine
│   │   ├── models.py           # ORM models
│   │   └── migrations/         # Alembic versions
│   ├── schemas/
│   │   ├── user.py             # Pydantic request/response
│   │   └── item.py
│   ├── services/
│   │   ├── user_service.py     # Business logic
│   │   └── cache_service.py    # Redis abstraction
│   ├── tasks/
│   │   └── email_tasks.py      # Celery tasks
│   └── main.py                 # FastAPI app factory
├── tests/
│   ├── conftest.py             # Pytest fixtures
│   ├── test_auth.py
│   ├── test_users.py
│   └── test_items.py
├── docker/
│   ├── Dockerfile
│   └── nginx.conf
├── .github/
│   └── workflows/
│       └── ci.yml
├── docker-compose.yml
├── docker-compose.prod.yml
├── alembic.ini
├── pyproject.toml
└── README.md
```

## Quick Start

### Prerequisites
- Docker & Docker Compose
- Python 3.11+

### Run with Docker
```bash
git clone https://github.com/SylvesterKT/fastcore-backend
cd fastcore-backend

# Copy env template
cp .env.example .env

# Start all services
docker compose up -d

# Run migrations
docker compose exec api alembic upgrade head

# Create superuser
docker compose exec api python -m src.cli create-superuser
```

API available at `http://localhost:8000`
Docs at `http://localhost:8000/docs`
Grafana at `http://localhost:3000`

### Local Development
```bash
# Install dependencies
pip install -r requirements.txt

# Start databases
docker compose up -d postgres redis

# Run migrations
alembic upgrade head

# Start dev server
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

## Performance Benchmarks

| Endpoint | RPS | P50 Latency | P99 Latency |
|----------|-----|-------------|-------------|
| GET /items (cached) | 12,000 | 4ms | 12ms |
| GET /items (db) | 3,500 | 18ms | 45ms |
| POST /auth/login | 2,000 | 35ms | 90ms |
| POST /items | 2,800 | 22ms | 55ms |

*Benchmarked with k6, 100 concurrent users, PostgreSQL connection pool=20*

## Testing

```bash
# Run all tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=src --cov-report=html

# Run specific test file
pytest tests/test_auth.py -v
```

Test coverage: **94%**

## CI/CD Pipeline

GitHub Actions workflow on every push:
1. Lint (ruff, black, mypy)
2. Run test suite with PostgreSQL + Redis services
3. Build Docker image
4. Push to container registry
5. Deploy to staging (on main branch)
6. Smoke tests against staging
7. Deploy to production (on release tag)

## Deployment

### Production Docker Compose
```bash
docker compose -f docker-compose.prod.yml up -d
```

### Environment Variables
```env
DATABASE_URL=postgresql+asyncpg://user:pass@db:5432/fastcore
REDIS_URL=redis://redis:6379/0
SECRET_KEY=<generate with: openssl rand -hex 32>
ALGORITHM=RS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=30
CORE_ORIGINS=["https://yourdomain.com"]
```

## Engineering Principles

- **Separation of concerns**: routes -> services -> repositories
- **Dependency injection**: FastAPI deps for auth, db, cache
- **12-factor app**: configuration via environment variables
- **Fail fast**: strict input validation at API boundary
- **Idempotency**: PUT operations are safe to retry
- **Observability first**: every request has a correlation ID

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Built by [Sylvester KT](https://github.com/SylvesterKT) — Backend Engineering Portfolio*

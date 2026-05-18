# CLAUDE.md — Project Instructions

> Place this file at `./CLAUDE.md` or `./.claude/CLAUDE.md` in your project root.
> This file is committed to source control and shared with your team.

---

## Project Overview

This is a **FastAPI + PostgreSQL** REST API for [your project name].
The frontend is a React SPA in `client/`.

---

## Repository Layout

```
src/
  api/          # FastAPI routers (one file per resource)
  models/       # SQLAlchemy ORM models
  schemas/      # Pydantic request/response schemas
  services/     # Business logic (no DB access in routers)
  db/           # Database session + migrations (Alembic)
client/
  src/
    components/
    hooks/
    pages/
tests/
  unit/         # pytest unit tests (no DB)
  integration/  # pytest tests with a real test DB
```

---

## Build & Run Commands

```bash
# Backend dev server
uvicorn src.main:app --reload --port 8000

# Run all tests
pytest

# Run only unit tests (fast)
pytest tests/unit/

# Run migrations
alembic upgrade head

# Generate a new migration
alembic revision --autogenerate -m "describe change"

# Frontend dev server
cd client && npm run dev
```

---

## Coding Standards

- **Python**: Follow PEP 8. Max line length 100. Use type hints everywhere.
- **No `print()` statements** — use `src/logger.py` (`from src.logger import logger`)
- **Never commit secrets** — use environment variables from `.env` (see `.env.example`)
- **Test coverage**: New features require unit tests. Bug fixes require a regression test.
- **Imports**: Use absolute imports (e.g., `from src.models.user import User`)

---

## Architecture Rules

- Routers call services. **Never** put business logic directly in a router.
- Services call the DB. **Never** import `Session` in a router.
- Schemas live in `src/schemas/` — one file per resource matching the router file.
- All DB models must have `created_at` and `updated_at` timestamps.

---

## Git Conventions

- Branch naming: `feat/short-description`, `fix/short-description`, `chore/short-description`
- Commit format: conventional commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`)
- Never commit directly to `main` — always use a branch + PR
- Squash merge PRs into `main`

---

## Do Not Touch

- `src/db/migrations/` — never edit migration files by hand
- `client/dist/` — build artifacts, not tracked in git
- `.env` — never commit this file

# Job Application Tracker

Track job applications: company, role, status, date applied, link, notes.
Filter by status and show summary stats.

## Stack
- Backend: Python 3.12, FastAPI, SQLModel, PostgreSQL 16 (Docker), psycopg, Alembic, pytest, ruff
- Frontend: React + TypeScript (strict), Vite, Vitest + React Testing Library, ESLint
- Infra: Docker Compose for Postgres only; GitHub Actions CI

## Structure
- docker-compose.yml — Postgres service
- backend/app/main.py — FastAPI app, router registration
- backend/app/config.py — settings from environment (.env)
- backend/app/db.py — engine + session dependency
- backend/app/models.py — SQLModel tables and request/response schemas
- backend/app/routers/ — one file per resource
- backend/alembic/ — migrations
- backend/tests/ — pytest
- frontend/src/api/ — typed API client (the only place that calls fetch)
- frontend/src/types/ — shared TS types
- frontend/src/components/ — UI components
- docs/ — decisions and notes

## Commands
Database (from repo root):
- Start: docker compose up -d
- Stop: docker compose down
Backend (from backend/):
- Create venv (first time): python3.12 -m venv .venv
- Activate: source .venv/bin/activate
- Run: uvicorn app.main:app --reload --port 8000
- Test: pytest
- Lint: ruff check . && ruff format --check .
- Migrate: alembic upgrade head
Frontend (from frontend/):
- Run: npm run dev   (port 5173, proxies /api to :8000)
- Test: npm test
- Lint/types: npm run lint && npx tsc --noEmit

## Conventions
- All API routes are under /api
- Backend: type hints everywhere; separate Create/Update/Read schemas from the table model
- Schema changes only through Alembic migrations, never create_all in app code
- Return proper HTTP codes (201 create, 204 delete, 404 not found, 422 validation)
- Tests use a separate test database, never the dev database
- Frontend: function components + hooks; no `any`; all API calls go through src/api/
- Tests required for every endpoint and every component with logic
- Never commit secrets; config comes from .env (example values in .env.example)

## Rules
- Propose a plan before making changes; wait for approval
- Do not add dependencies without asking first
- Do not modify files outside the scope of the task
- Never weaken or delete tests to make them pass
- Before finishing: run tests and lint for every part you changed, and fix failures

## Learning mode: the developer is new to Python. After every task:
  1. For every code and config file added or changed, write or update an explanation file next to it, named after the file plus .md (main.py -> main.py.md). Start with one sentence on what the file is for. Then go through every line in order: line number, the exact code, what it does, how it works (including Python syntax), and where useful when it runs and what uses it. End with "Order of events": the order in which the lines run. Skip generated files (.venv, lock files, caches).
  2. Keep line numbers and code in the explanation identical to the code file; update both in the same task.
  3. Update docs/learn/README.md, the reading guide: list every code and config file in the order to read them, so each file only uses ideas explained in files listed before it. For each file link the code and its explanation, and give one sentence on what it does, what to understand from it, which earlier files it depends on, and the step that added it. Mark files from the latest step as new.
  Do not write one long learn doc per step. Keep code comments short; put explanations in the .md files.

# Phase 1 Checklist: Foundation

Source: `docs/lucy-architecture.md`, section 9, Phase 1. State checked against the code on 2026-12-02.

## Decisions to make first

- [ ] App authentication: API keys (architecture doc) or OAuth2 client credentials (`CLAUDE.md`, backlog, ROADMAP)
- [ ] Scope: keep JWT register, login and app CRUD in Phase 1 (architecture doc), or manage apps through the Django admin or a command (ROADMAP revision 2)
- [ ] Package manager: move to uv or keep pip

## Pending before Phase 1

- [ ] Fix `projects.lucy` imports in `apps/users/models.py`, `apps/core/apps.py`, `config/celery.py`, `config/urls.py`
- [ ] `config/celery.py` imports `Celery` from `celery`
- [ ] `docker-compose up --build` starts api, postgres, redis, celery_worker and celery_beat
- [ ] Migrations run
- [ ] `/health/` returns 200

## Setup

- [ ] Initialize the project with uv (`uv.lock` committed), if chosen
- [ ] PostgreSQL connection verified from the api container
- [ ] Redis connection verified from the api and worker containers
- [x] Docker Compose for local development

## Models

- [x] `User` model
- [ ] `Application` model and migration
- [ ] `Provider` model and migration
- [ ] `Message` model and migration
- [ ] Admin registration for the new models

## Authentication

- [ ] JWT login endpoint
- [ ] JWT refresh endpoint
- [ ] App credential issuing (API key or OAuth2 client, per the decision above)
- [ ] API requests authenticated with app credentials
- [ ] Switch `OAUTH2_BACKEND_CLASS` to `OAuthLibCore`, if OAuth2 is chosen

## API endpoints

- [ ] Register user
- [ ] Login
- [ ] Create app
- [ ] List apps
- [ ] Retrieve app
- [ ] Update app
- [ ] Delete app

## Testing

- [ ] `conftest.py` and test settings, running inside the container against PostgreSQL
- [ ] Health check test
- [ ] Registration tests (success, invalid input, duplicate email)
- [ ] Login tests (success, wrong password)
- [ ] App creation tests
- [ ] App credential authentication tests (valid, invalid, missing)
- [ ] Coverage at 80% or higher

## Documentation

- [ ] README quickstart verified from a clean clone
- [ ] `.env.example` lists every variable the settings read

## Success criteria

- [ ] Can create user accounts
- [ ] Can create apps with API keys
- [ ] Can authenticate API requests
- [ ] All tests passing

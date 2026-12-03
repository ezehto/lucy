# Lucy Implementation Backlog

**Artifact:** E of the career plan. Written 2026-10-26 from `career-roadmap/plan/ROADMAP.md` sections 5 to 9 and 13 (approved), checked against the repository as it stands.
**Audience:** the single developer building Lucy by hand, and any reviewer judging whether a milestone is done.
**Status:** planning document. Nothing here is implemented. Where this file and ROADMAP disagree, ROADMAP wins; disagreements and gaps are listed in [Ambiguities](#ambiguities-and-gaps-in-the-roadmap).

## Table of Contents

- [How to read this backlog](#how-to-read-this-backlog)
- [Current state of the repository](#current-state-of-the-repository)
- [v0.1 MVP, weeks 1 to 4](#v01-mvp-weeks-1-to-4)
- [v0.2 Async, idempotent, reliable, weeks 5 to 6](#v02-async-idempotent-reliable-weeks-5-to-6)
- [v0.3 Hardened, week 7](#v03-hardened-week-7)
- [v0.4 Deployed, weeks 8 to 11](#v04-deployed-weeks-8-to-11)
- [v0.5 Observable, measured, resilient, weeks 12 to 13](#v05-observable-measured-resilient-weeks-12-to-13)
- [v1.0 Portfolio release, weeks 14 to 16](#v10-portfolio-release-weeks-14-to-16)
- [Could](#could)
- [Explicitly out of scope](#explicitly-out-of-scope)
- [Ambiguities and gaps in the roadmap](#ambiguities-and-gaps-in-the-roadmap)

## How to read this backlog

| Milestone | Tag week | Date (ROADMAP section 9) | Items | MUST | SHOULD |
|---|---|---|---|---|---|
| v0.1 MVP | 4 | 2026-11-29 (M2) | LUC-001 to 028 | 24 | 4 |
| v0.2 | 6 | 2026-12-13 (M3) | LUC-029 to 043 | 12 | 3 |
| v0.3 | 7 | 2026-12-20 (M4) | LUC-044 to 049 | 5 | 1 |
| v0.4 | 11 | 2027-01-17 (M6) | LUC-050 to 060 | 10 | 1 |
| v0.5 | 13 | 2027-01-31 (M7) | LUC-061 to 069 | 9 | 0 |
| v1.0 | 16 | 2027-02-21 (M9) | LUC-070 to 077 | 7 | 1 |

- **Priority** is MoSCoW. A MUST that is not done slides to the next week and that week's SHOULD items are dropped; a MUST is never cut (ROADMAP section 10). COULD items are cut first.
- **Week** is the planned week. Weeks 8 and 9 are minimum viable weeks: only LUC-050 is planned in them.
- **Tests** name the test types and the key tests by their intended function name. Names are fixed here so the dashboard (D4) can find them with `pytest -k`. Test types: unit, API (DRF client), integration (real Postgres or Redis), concurrency, failure injection, doc check.
- **Test baseline for every item:** pytest and pytest-django, running against PostgreSQL (not SQLite), so constraints and locking behave as in production. New behaviour needs a happy path, an error path and a boundary case (CLAUDE.md validation checklist).
- The week 1 items repair and verify what already exists; they sit under v0.1 because the first tagged milestone is v0.1.
- Write all code by hand (ROADMAP section 11 rule 2). `projects/demo/v2` is a reference design only.

## Current state of the repository

Verified by reading `projects/lucy` on 2026-10-26. Items below assume exactly this.

| Area | Fact | Where |
|---|---|---|
| Models | Only `User` (email login, UUID and timestamp mixins) exists. `applications`, `messages`, `platforms`, `webhooks` models files hold a comment only. | `apps/users/models.py`, `apps/*/models.py` |
| Migrations | Migration folders exist for `core` and `users` only. | `apps/core/migrations`, `apps/users/migrations` |
| API | `api/urls.py` has an empty `urlpatterns`. The only view is the health check. | `apps/api/urls.py`, `apps/api/views.py` |
| Tasks | `send_message_task`, `process_incoming_message_task` and `deliver_webhook_task` have bodies of `pass`. Queues named `outbound`, `inbound`, `webhooks`. | `apps/messages/tasks.py`, `apps/webhooks/tasks.py` |
| Broken imports | Committed: `apps/users/models.py:11` imports from `projects.lucy.`. Uncommitted edits did the same in `apps/core/apps.py`, `config/celery.py` (imports itself) and `config/urls.py`. Lucy does not start. | files named |
| OAuth backend | `OAUTH2_PROVIDER["OAUTH2_BACKEND_CLASS"]` is `JSONOAuthLibCore`; must become `OAuthLibCore`. | `config/settings/base.py` |
| Authentication | Default classes list `JWTAuthentication` first, then `OAuth2Authentication`. No JWT login endpoint exists. | `config/settings/base.py` |
| Pagination | `PageNumberPagination`, page size 50, is already the DRF default. | `config/settings/base.py` |
| Errors | `custom_exception_handler` wraps errors as `{"errors": ..., "status_code": ...}`. DOT's token endpoint does not use it. | `apps/api/exceptions.py` |
| Logging | `django_structlog.middlewares.RequestMiddleware` is installed; nothing binds a correlation ID to Celery tasks. | `config/settings/base.py` |
| Celery | `acks_late`, `reject_on_worker_lost`, prefetch 1, JSON only, time limits 240 s soft and 300 s hard. Beat runs with `DatabaseScheduler` but no schedule is defined, so nothing is scheduled today. | `config/celery.py`, `docker-compose.yml` |
| Production settings | `SECURE_SSL_REDIRECT = True`, HSTS and secure cookies are on. | `config/settings/production.py` |
| Image | Dockerfile installs `.[dev]` as editable and compose runs `runserver`; no production command. | `Dockerfile`, `docker-compose.yml` |
| CI | No `.github/` directory. | repository root |
| Tests | No test files; pytest is configured (`testpaths = ["apps"]`, coverage in `addopts`). | `pyproject.toml` |
| Design reference | `docs/lucy-architecture.md` (4594 lines) describes a larger system: Redis Streams, a `read` status, templates, JWT. Its idempotency example (section 7.3) checks then creates, which is racy. The roadmap overrides it. | `docs/lucy-architecture.md` |

## v0.1 MVP, weeks 1 to 4

Exit: ROADMAP section 8 phases 1 and 2. Tag `v0.1` on 2026-11-29.

**LUC-001 Repair imports** · W1 · MUST · Depends: none
Accept: `grep -rn "projects\.lucy" --include=*.py .` returns nothing; `config/celery.py` imports `Celery` from `celery`; `python manage.py check` passes.
Tests: smoke (`manage.py check`, worker boots with no import error in logs).

**LUC-002 Environment file and clean-clone startup** · W1 · MUST · Depends: 001
Accept: `.env.example` lists every variable the settings read (`SECRET_KEY` is required) with placeholders only; README quickstart has the `cp .env.example .env` step; `docker compose up --build` starts api, worker and beat; migrations run; `/health/` returns 200.
Tests: clean-clone run recorded in the weekly review (manual, evidence required).

**LUC-003 Test harness and first tests** · W1 · MUST · Depends: 002
Accept: `conftest.py` exists; tests run inside the container.
Tests: `test_health_returns_200` (API); `test_user_can_be_created_and_read_back` (integration, first database test).

**LUC-004 Ban the `projects` import prefix** · W1 · SHOULD · Depends: 001
Accept: ruff `TID` selected with a banned-api entry for `projects`; dropped first under the week 1 slip rule.
Tests: `ruff check` fails on a fixture file that imports from `projects`.

**LUC-005 CI workflow** · W1 (may slip to W2) · MUST · Depends: 003
Accept: GitHub Actions on push and pull request runs ruff, `makemigrations --check --dry-run`, `migrate` and pytest against Postgres and Redis service containers; no real secret in the file; green on `main`.
Tests: the run itself; open a throwaway PR with a missing migration and confirm CI fails (proves the check is wired).

**LUC-006 Test configuration** · W4 · MUST · Depends: 005
Accept: tests use Postgres; a documented way to run Celery eagerly for API tests and to capture `transaction.on_commit` callbacks; `factory-boy` factories for tenant, token and message; coverage report does not break CI.
Tests: one test proving an `on_commit` callback is captured, one proving a rollback runs none. Scheduled in `weeks/week-04.md` (Tuesday, fixtures and factories) and `weeks/week-05.md` (L1, on-commit dispatch).

**LUC-007 Requirements baseline** · W1 to W2 · MUST · Depends: none
Accept: `docs/requirements.md` has at least 6 functional and 4 non-functional requirements, tenancy options, the scope boundary copied from ROADMAP section 6, elicitation-interview notes and open questions; latency and throughput targets are written as hypotheses to measure in W13.
Tests: doc check against the week 1 acceptance list.

**LUC-008 ADR-0001 tenancy model** · W2 · MUST · Depends: 007
Accept: merged before any model migration; states context, decision, consequences and the option not taken (candidates: app as tenant vs organisation owning apps; scoped manager vs view filtering vs PostgreSQL row-level security).
Tests: doc check (option not taken present).

**LUC-009 Tenant model and migration** · W2 Sunday to W3 · MUST · Depends: 008
Accept: tenant model per ADR-0001, linked to `oauth2_provider.Application` so a token resolves to exactly one tenant; migration applies and reverses cleanly; `makemigrations --check` is clean.
Tests: integration (migrate forward and back); unit (one tenant per OAuth application, uniqueness).

**LUC-010 Provider configuration model** · W3 · MUST · Depends: 009
Accept: a provider row per tenant and platform, unique on (tenant, platform); platform choices are `mock` now; credentials field exists but is never returned by a serializer or shown in the admin list.
Tests: unit (uniqueness); API (credentials absent from any response).

**LUC-011 Switch to `OAuthLibCore`** · W3 · MUST · Depends: 009
Accept: `OAUTH2_BACKEND_CLASS` is `oauth2_provider.oauth2_backends.OAuthLibCore`; a form-encoded `client_credentials` token request returns 200 with an access token and the granted scope.
Tests: API `test_token_form_encoded_client_credentials_succeeds`; `test_token_request_with_wrong_secret_is_rejected`.

**LUC-012 Client credentials only** · W3 · MUST · Depends: 011
Accept: only the client-credentials grant is usable; `JWTAuthentication` is removed from the default classes (JWT login is post-MVP); a request with no token gets 401.
Tests: API `test_jwt_bearer_is_rejected`; `test_password_grant_is_rejected`; `test_missing_token_returns_401`.

**LUC-013 Tenant provisioning command** · W3 · MUST · Depends: 009, 010
Accept: `manage.py create_app` creates tenant, OAuth application and a mock provider; prints client ID and secret once; documented how DOT stores the secret.
Tests: unit (command creates all three, second run with same name fails clearly); integration (printed credentials obtain a token).

**LUC-014 Django admin registration** · W4 · SHOULD · Depends: 009, 017
Accept: tenants and providers editable; messages and delivery events read-only; credentials hidden.
Tests: admin smoke tests (changelist loads, add forbidden for events, credential not rendered).

**LUC-015 Scope enforcement** · W3 to W4 · MUST · Depends: 012
Accept: `messages:send` required to send, `messages:read` to read; a token lacking it gets 403.
Tests: API `test_send_without_send_scope_returns_403`; `test_read_without_read_scope_returns_403`.

**LUC-016 Tenant-scoped data access** · W3 · MUST · Depends: 009, 017
Accept: the tenant comes only from the token, never from body or query; message access goes through one scoped manager or queryset, enforced per ADR-0001; an unscoped query is hard to write by accident. The cross-tenant API test in W3 runs against the read-only `GET /api/v1/messages/{uid}` (LUC-022).
Tests: unit `test_message_queryset_requires_tenant`; `test_tenant_cannot_be_overridden_by_request_body`.

**LUC-017 Message and DeliveryEvent models** · W3 · MUST · Depends: 009, 010
Accept: `Message` has tenant, provider, recipient, content, status (accepted, queued, sent, delivered, failed), error and timestamps; `DeliveryEvent` is append-only; indexes support listing by tenant and creation time. No idempotency field yet (LUC-029).
Tests: unit `test_delivery_event_cannot_be_updated`; `test_delivery_event_cannot_be_deleted_directly`; migration check.

**LUC-018 Status transition service** · W3 to W4 · MUST · Depends: 017
Accept: one function changes status and writes the event in the same transaction; invalid transitions raise; no other code sets `status`.
Tests: unit, parametrised over every (from, to) pair: `test_only_valid_transitions_are_allowed`; `test_event_and_status_commit_together` (rollback leaves neither).

**LUC-019 Adapter contract and registry** · W4 · MUST · Depends: 010
Accept: `BaseAdapter` defines send, normalise inbound and verify signature; registry keyed by platform; unknown platform is a clean error that the API maps to 400.
Tests: unit `test_registry_returns_registered_adapter`; `test_unknown_platform_raises`; `test_base_adapter_cannot_be_instantiated`; a contract test run against every registered adapter.

**LUC-020 Mock adapter, success and permanent failure** · W4 · MUST · Depends: 019
Accept: deterministic; behaviour selectable by documented configuration (no randomness); permanent failure returns a typed error.
Tests: unit `test_mock_success_returns_platform_message_id`; `test_mock_permanent_failure_is_permanent`.

**LUC-021 Send endpoint, 202 response** · W4 · MUST · Depends: 015, 016, 018, 020
Accept: `POST /api/v1/messages` validates, persists and returns 202 with the message uid and its state at acceptance (`accepted` or `queued`); the response serializes the status captured at creation (`accepted`) before the inline call, and the test asserts `accepted`; in W4 processing runs inline in the same process through the mock adapter, and the outcome is read with LUC-022; permanent mock failure ends in `failed`. W5 (LUC-031, LUC-032) moves processing to Celery dispatched on commit with no contract change.
Tests: API `test_send_returns_202_with_accepted_or_queued_state`; `test_send_success_ends_sent` (read back by GET); `test_permanent_failure_ends_failed`; `test_invalid_payload_returns_400_with_documented_shape`; `test_unsupported_platform_returns_400`.

**LUC-022 Message detail with history** · W3 to W4 · MUST · Depends: 016, 017 (history also needs 018 and 021)
Accept: W3 adds the read-only `GET /api/v1/messages/{uid}` for the caller's tenant only, so the cross-tenant 404 test exercises a real endpoint; W4 adds the ordered delivery events.
Tests: API `test_cross_tenant_message_access_returns_404` (second app's token on first app's message, also for the history), `test_unknown_uid_returns_404` (same body, so existence is not leaked).

**LUC-023 Message list** · W4 · MUST · Depends: 021
Accept: `GET /api/v1/messages` lists the caller's tenant's messages, newest first, stable order.
Tests: API `test_list_contains_only_own_tenant_messages`.

**LUC-024 List pagination** · W4 · SHOULD · Depends: 023
Accept: page size limit and next/previous links; a client cannot request an unbounded page.
Tests: API `test_pagination_respects_max_page_size`; `test_pages_do_not_leak_other_tenant_rows`.

**LUC-025 Consistent error shape** · W4 · MUST · Depends: 021
Accept: one documented shape for 400, 401, 403, 404; extends the existing handler in `apps/api/exceptions.py`; the OAuth token endpoint's own error format is documented as an exception.
Tests: API, parametrised over each status: `test_error_response_has_documented_shape`.

**LUC-026 OpenAPI schema validated in CI** · W4 · MUST · Depends: 021, 022, 023, 005
Accept: `manage.py spectacular --validate --fail-on-warn` passes in CI; every endpoint, security scheme and error response documented; `SPECTACULAR_SETTINGS` version and tags match what is built (they currently name webhooks and platforms).
Tests: CI step; `test_schema_contains_message_paths`.

**LUC-027 Mock delivery receipt** · W4 · SHOULD · Depends: 019, 018
Accept: a documented path moves a message `sent` to `delivered` using the adapter's inbound-normalise function, reachable from a test helper or management command only (no public endpoint).
Tests: unit `test_delivery_receipt_moves_sent_to_delivered`; `test_receipt_for_failed_message_is_rejected`.

**LUC-028 MVP acceptance and tag v0.1** · W4 · MUST · Depends: 001 to 026
Accept: every ROADMAP section 8 phase 2 criterion is true; CI green on `main`; release notes list what v0.1 does and what it does not.
Tests: end-to-end API `test_mvp_flow_token_send_status_cross_tenant_404` (create app by command, obtain form-encoded token, send, read status, second tenant gets 404, permanent failure shows `failed`).

## v0.2 Async, idempotent, reliable, weeks 5 to 6

Exit: ROADMAP section 8 phase 3. Idempotency (W5) comes before retries (W6). Tag `v0.2` on 2026-12-13.

**LUC-029 Idempotency key** · W5 · MUST · Depends: 028, 030
Accept: `Idempotency-Key` header; uniqueness enforced by a database constraint on (tenant, key), not by a cache or a read-then-write; the same key and payload returns the original message; the same key with a different payload returns a conflict error (code per ADR-0002); the same key under two tenants is independent.
Tests: concurrency (real Postgres, `transaction=True`): `test_concurrent_duplicate_idempotency_key_creates_one_message` (N parallel requests, exactly one row, all responses name the same uid, no 500); API `test_same_key_different_payload_returns_conflict`; `test_same_key_other_tenant_creates_separate_message`; `test_request_without_key_creates_new_message_each_time`.

**LUC-030 ADR-0002 idempotency** · W5 · MUST · Depends: 028
Accept: merged before LUC-029; option not taken recorded (for example a Redis lock or cache-first check; the design doc's section 7.3 approach and why the constraint beats it); key lifetime and conflict semantics stated.
Tests: doc check.

**LUC-031 Dispatch after commit** · W5 · MUST · Depends: 029
Accept: the request path records the message and enqueues the task only through `transaction.on_commit`; the API returns without waiting for the provider.
Tests: integration `test_task_not_enqueued_when_transaction_rolls_back`; `test_task_enqueued_only_after_commit`.

**LUC-032 Outbound worker task** · W5 · MUST · Depends: 031, 018
Accept: `send_message_task` loads the message, skips it if it is already terminal, calls the adapter, records `sent` or `failed`; safe to run twice; routing to `outbound` is covered by the existing route pattern in `config/celery.py`.
Tests: unit `test_running_task_twice_calls_provider_once`; `test_task_ignores_unknown_message`; `test_task_marks_failed_on_permanent_error`.

**LUC-033 Correlation-ID logging** · W5 · MUST · Depends: 031
Accept: an incoming `X-Correlation-ID` (or a generated one) is echoed in the response and appears on every log line of the request, including the worker's logs for the task it triggered.
Tests: API `test_correlation_id_echoed_in_response`; integration `test_view_service_and_task_logs_share_correlation_id` (capture structlog output across the eager task).

**LUC-034 Real-broker smoke test** · W5 · SHOULD · Depends: 032
Accept: one test or CI job sends a message through Redis and a running worker.
Tests: integration, marked so it can be skipped locally.

**LUC-035 Failure classes** · W6 · MUST · Depends: 032
Accept: adapters raise `TransientError` or `PermanentError`; timeouts are transient; unknown exceptions are treated as transient but logged with their type.
Tests: unit, one case per class.

**LUC-036 Mock transient and timeout modes** · W6 · MUST · Depends: 020, 035
Accept: transient mode fails the first N attempts then succeeds; timeout mode exceeds the provider timeout; both deterministic.
Tests: unit `test_mock_transient_fails_n_times_then_succeeds`; `test_mock_timeout_mode_exceeds_timeout`.

**LUC-037 Retries with backoff and jitter** · W6 · MUST · Depends: 035, 036, 040
Accept: delay is exponential with a cap and random jitter; maximum attempts configurable; permanent errors are never retried; each attempt writes a delivery event.
Tests: unit `test_backoff_delay_grows_and_stays_within_jitter_bounds` (seeded); integration `test_transient_failure_retries_then_succeeds`; `test_permanent_failure_is_not_retried`; `test_retry_stops_at_max_attempts_and_marks_dead_letter`.

**LUC-038 Dead-letter state** · W6 · MUST · Depends: 037
Accept: a message whose retries are exhausted reaches a terminal dead-letter state (representation per ADR-0003, see ambiguity 2) with the attempt count and last error recorded; no later transition; visible in the admin and in the API as a failure without provider internals.
Tests: unit `test_dead_letter_is_terminal`; API `test_dead_letter_status_visible_without_provider_details`.

**LUC-039 Bounded provider timeout** · W6 · MUST · Depends: 035
Accept: every adapter call has an explicit connect and read timeout, shorter than the Celery soft limit; exceeding it is a transient failure.
Tests: unit `test_provider_timeout_is_bounded` (the call returns within the limit plus a small margin); `test_timeout_is_classified_transient`.

**LUC-040 ADR-0003 retry and failure policy** · W6 · MUST · Depends: 035
Accept: states failure classes, backoff parameters, at-least-once semantics, dead-letter representation and the option not taken.
Tests: doc check.

**LUC-041 Telegram outbound adapter** · W6 · SHOULD, gated on a bot token · Depends: 019, 035
Accept: sends text via the Bot API with `httpx`; HTTP 429 and 5xx are transient, other 4xx permanent; token never logged; credential storage approach written down (ambiguity 11).
Tests: unit against recorded HTTP fixtures (no network in CI); `test_telegram_429_is_transient`; `test_telegram_token_not_in_logs`; one manual live smoke script, excluded from CI by a marker.

**LUC-042 Telegram inbound** · W7 · SHOULD, gated on a bot token · Depends: 041
Accept: scheduled in W7, so it ships with v0.3 rather than at the v0.2 tag; updates arrive by `getUpdates` polling command or a local tunnel, not an AWS-hosted webhook; the secret header is verified in constant time; an update stored once even if delivered twice; `process_incoming_message_task` implemented.
Tests: unit `test_bad_secret_is_rejected`; `test_duplicate_update_stored_once`; `test_update_is_normalised_to_inbound_message`.

**LUC-043 Release v0.2** · W6 · MUST · Depends: 029 to 040
Accept: ROADMAP section 8 phase 3 criteria true, CI green, release notes.
Tests: full suite; ADR-0002 and ADR-0003 merged.

## v0.3 Hardened, week 7

Exit: ROADMAP section 8 phase 4, first half. Tag `v0.3` on 2026-12-20.

**LUC-044 Per-app scoped throttles** · W7 · MUST · Depends: 043
Accept: DRF scoped throttles keyed by the tenant, not the IP; separate scopes for send and read; rates in settings; exceeding returns 429 with `Retry-After`; the cache backend is the Redis cache already configured.
Tests: API `test_throttle_returns_429_with_retry_after`; `test_throttle_is_per_app` (app A exhausted, app B unaffected); `test_throttle_resets_after_window`. Known limit to record: DRF throttling is not atomic under concurrency.

**LUC-045 Tenant isolation sweep** · W7 · MUST · Depends: 044
Accept: every endpoint registered under `/api/v1/` is covered by a cross-tenant check.
Tests: API `test_every_v1_endpoint_denies_cross_tenant_access` (iterates the URL resolver, so a new endpoint without a case fails the suite).

**LUC-046 OWASP API Top 10 checklist** · W7 · MUST · Depends: 044, 045
Accept: `docs/security/owasp-api-top-10.md` has a finding or "n/a with reason" for each of the ten items; each mitigation names the test or file that enforces it.
Tests: doc check, plus a script confirming each cited test name exists.

**LUC-047 Secret handling** · W7 · MUST · Depends: 043
Accept: no secret in git or in CI files; `.env` ignored, `.env.example` placeholders only; settings fail to start with an insecure `SECRET_KEY` outside development; provider credentials never in logs, responses or admin lists.
Tests: unit `test_startup_fails_with_insecure_secret_key`; `test_provider_credentials_not_in_log_output`; a secret scan run once over history, result recorded.

**LUC-048 Input limits** · W7 · SHOULD · Depends: 021
Accept: maximum body size, text length and recipient length enforced with 400 or 413.
Tests: API boundary tests at limit and limit plus one.

**LUC-049 Release v0.3** · W7 · MUST · Depends: 044 to 047
Accept: phase 4 throttle and OWASP criteria true; SD 2 is outside this backlog.
Tests: full suite green in CI.

## v0.4 Deployed, weeks 8 to 11

Exit: ROADMAP section 8 phases 4 (deployment ADR) and 5. No `terraform apply` before LUC-050 is merged (dependency 6). Tag `v0.4` on 2027-01-17.

**LUC-050 ADR-0004 deployment topology and cost** · W8 · MUST · Depends: 049
Accept: compares (a) one EC2 instance and (b) ECS Fargate with the smallest RDS, no NAT gateway, Redis as a container; gives cost per hour and per month if left up for both, labelled as estimates and checked with the AWS Pricing Calculator; records public subnets, Redis without persistence, no custom domain or TLS certificate; states the option not taken.
Tests: doc check.

**LUC-051 Production image** · W10 · MUST · Depends: 050
Accept: runs as non-root, no dev dependencies, started with gunicorn (already a dependency), static files handled for the admin (ambiguity 13); built in CI; `/health/` returns 200 from the built image.
Tests: CI builds the image; container smoke test (`docker run` with compose services, health 200).

**LUC-052 Production settings without TLS** · W10 · MUST · Depends: 051
Accept: `production.py` forces HTTPS today; this must be controlled by an environment flag so the HTTP-only deployment in ADR-0004 starts; the resulting `check --deploy` warnings are listed and justified; ADR-0004 states that traffic is unencrypted and that only throwaway credentials are used.
Tests: unit `test_production_settings_load_with_tls_flag_off`; `test_https_redirect_on_when_flag_on`.

**LUC-053 Terraform foundation and budget alarms** · W10 · MUST · Depends: 050
Accept: network with public subnets and no NAT gateway, IAM least privilege, security groups, and budget alarms in a separate state that `destroy` does not remove; alarms exist before the first compute `apply`; all resources tagged; `docs/cost-log.md` is created with the teardown and cost tooling (columns in `weeks/week-10.md` task L8).
Tests: `terraform fmt -check` and `terraform validate`; `test_plan_contains_no_nat_gateway` (parse `terraform show -json` of the plan).

**LUC-054 Compute and data per ADR-0004** · W11 · MUST · Depends: 053, 051
Accept: the chosen option is created by Terraform from a clean state; migrations run as part of deploy; secrets come from the mechanism named in the ADR, not from the repository; Redis has no persistence.
Tests: `terraform apply` from clean state succeeds; LUC-055 passes against it.

**LUC-055 Smoke test script** · W11 · MUST · Depends: 054
Accept: one command obtains a token, sends a message, reads its status and checks a second tenant gets 404; non-zero exit on any failure; runs against local compose and against the public endpoint.
Tests: runs green locally in CI and against AWS; `test_smoke_fails_when_endpoint_unreachable`.

**LUC-056 Runbook** · W11 · MUST · Depends: 054
Accept: covers deploy, rollback, teardown, cost check and the failure cases met during the first deploy; every command in it was run once.
Tests: doc check; teardown performed by following it.

**LUC-057 Teardown verified** · W11 · MUST · Depends: 054
Accept: `terraform destroy` removes the stack; a tag-based resource query returns nothing for the project; budget alarms remain.
Tests: post-destroy resource query output recorded.

**LUC-058 Deployment evidence** · W11 · MUST · Depends: 054, 057
Accept: apply and destroy timestamps, instance sizes and smoke-test output are saved, so the ADR-0004 cost estimate can be compared with the bill in W13.
Tests: n/a, evidence file reviewed.

**LUC-059 Continuous deployment from GitHub Actions** · W11 · SHOULD · Depends: 057
Accept: manually triggered workflow; AWS access by OIDC, no stored access keys; plan output visible before apply.
Tests: workflow lint; a `plan`-only run.

**LUC-060 Release v0.4** · W11 · MUST · Depends: 051 to 058
Accept: ROADMAP section 8 phase 5 criteria true (mock 1 and 2 are outside this backlog).
Tests: smoke test output attached to the release.

## v0.5 Observable, measured, resilient, weeks 12 to 13

Exit: ROADMAP section 8 phase 6. Tag `v0.5` on 2027-01-31.

**LUC-061 ADR-0005 observability approach** · W12 · MUST · Depends: 060
Accept: chosen metrics and tracing approach, where each is viewed, cost and the option not taken.
Tests: doc check.

**LUC-062 Metrics** · W12 · MUST · Depends: 061
Accept: request count and latency by route and status; task outcomes and retries; messages by status; the metrics endpoint is not reachable by tenants; no unbounded label such as message uid.
Tests: API `test_metrics_endpoint_requires_operator_access`; `test_sending_a_message_increments_counters`; `test_metric_labels_exclude_message_uid`.

**LUC-063 One end-to-end trace** · W12 · MUST · Depends: 061, 033
Accept: one trace spans API request, worker task and provider call, joined through Celery headers; the correlation ID is a span attribute; viewable locally.
Tests: integration with an in-memory span exporter `test_api_task_and_provider_spans_share_trace_id`.

**LUC-064 Locust load test** · W13 · MUST · Depends: 060, 062
Accept: scripts in the repo; run at 3 load levels against a deployed or production-like stack using the mock provider; report states throughput, p95 latency and error rate per level.
Tests: report reviewed; a short Locust run in CI as a smoke check (COULD).

**LUC-065 Query tuning** · W13 · MUST · Depends: 064
Accept: one bottleneck found with `EXPLAIN ANALYZE`; the fix is measured before and after in the report.
Tests: API `test_list_messages_query_count_is_constant`; migration check for any new index.

**LUC-066 Stuck-message recovery** · W13 · MUST · Depends: 032
Accept: a scheduled task finds messages left in `queued` longer than a threshold (and in `accepted`, if ADR-0002 has the worker set `queued`) and re-dispatches them; the schedule is actually registered (beat has none today); bounded batch size; safe to run twice.
Tests: integration `test_stuck_queued_message_is_recovered`; `test_recent_queued_message_is_left_alone`; `test_recovery_twice_sends_once`; `test_recovery_task_is_registered_in_beat_schedule`.

**LUC-067 Worker-killed failure injection** · W13 · MUST · Depends: 066
Accept: a worker killed mid-task (SIGKILL) loses and duplicates no message: after restart and recovery the message is `sent` once, with one `sent` event and one provider-side delivery for its uid (meaning of "duplicate": ambiguity 9); runnable with one documented command.
Tests: failure injection `test_worker_killed_mid_task_loses_no_message`; `test_worker_killed_mid_task_duplicates_no_message`.

**LUC-068 Second deployment and cost check** · W13 · MUST · Depends: 060, 058
Accept: deploy again from clean state for the load test, tear down, and compare the ADR-0004 estimate with the actual bill; difference within ±25% or explained (ambiguity 4).
Tests: evidence file; comparison recorded in ADR-0004.

**LUC-069 Release v0.5** · W13 · MUST · Depends: 062 to 068
Accept: ROADMAP section 8 phase 6 criteria true.
Tests: full suite and failure-injection run green.

## v1.0 Portfolio release, weeks 14 to 16

Exit: ROADMAP section 8 phases 7 and 8. Tag `v1.0` on 2027-02-21. No new features.

**LUC-070 Architecture document with C4** · W14 · MUST · Depends: 069
Accept: `docs/architecture.md` is concise and current; C4 context and container diagrams; every container drawn exists in compose or Terraform; the original `docs/lucy-architecture.md` is kept and marked as the design reference.
Tests: doc check by tracing each box to a file.

**LUC-071 ADR index** · W14 · MUST · Depends: 069
Accept: lists every ADR with status and its option not taken; at least 5 merged (0001 to 0005).
Tests: script that every file in `docs/adr/` appears in the index.

**LUC-072 README** · W14 · MUST · Depends: 070
Accept: a reviewer can run Lucy locally in 10 minutes or less from a clean clone (timed); states how AI was used; links to architecture, ADRs, backlog, runbook, load-test report.
Tests: timed clean-clone run.

**LUC-073 Walkthrough** · W14 · MUST · Depends: 072
Accept: 5-minute recorded walkthrough; script stored in `docs/`.
Tests: recording exists.

**LUC-074 Limitations and out-of-scope record** · W16 · MUST · Depends: 069
Accept: lists known limits (at-least-once delivery, approximate throttling, HTTP-only demo) and each out-of-scope item below with its reason. Scheduled in `weeks/week-16.md` (L2, backlog; L3, release notes).
Tests: doc check against this file.

**LUC-075 Refinements from mock fix list** · W14 to W15 · SHOULD · Depends: 070
Accept: each change traces to a recorded mock finding; no feature work.
Tests: existing suite stays green.

**LUC-076 Release candidate** · W15 · MUST · Depends: 070 to 074
Accept: full suite, OpenAPI validation and image build green; the fix list from mocks is triaged.
Tests: CI on the release-candidate commit.

**LUC-077 Release v1.0** · W16 · MUST · Depends: 076
Accept: tag `v1.0` with release notes; every MVP item in ROADMAP section 6 accepted; CI green on `main`; key tests (cross-tenant, idempotency race, retry, stuck-message, worker-killed) present and passing.
Tests: `pytest -k "cross_tenant or concurrent_duplicate or retry_stops or stuck_queued or worker_killed"`.

## Could

Cut first when time is short.

| ID | Item | Week | Accept |
|---|---|---|---|
| LUC-078 | Coverage gate in CI | W5 | CI fails below a threshold chosen after the first measurement |
| LUC-079 | `mypy` in CI (already configured in `pyproject.toml`) | W6 | Clean run on `apps/` |
| LUC-080 | `pip-audit` in CI | W7 | No unreviewed high findings |
| LUC-081 | Pre-commit hooks mirrored in CI (`.pre-commit-config.yaml` exists) | W2 | Same checks locally and in CI |
| LUC-082 | Short Locust run in CI | W13 | Fails on error rate above a stated bound |

## Explicitly out of scope

From ROADMAP section 6. Each has a reason and is recorded so the next-stage plan can pick it up.

| Item | Reason |
|---|---|
| Viber and Facebook Messenger adapters | Need business accounts, app review or consent and policy approval the project cannot control in the window |
| JWT user login and app-management API endpoints (registration, app CRUD, credential rotation over the API) | Post-MVP backlog, unscheduled; apps are managed by admin or command (LUC-013) |
| Microservices, Kubernetes, Kafka | One-off requirements in the market sample; cost exceeds return in 16 weeks |
| Managed Redis, NAT gateway | Cost against the US$10 to 30 monthly cap |
| Custom domain and ACM certificate on AWS; AWS-hosted inbound webhook | Needs a domain and certificate; Telegram inbound uses a tunnel or polling |
| Separate API gateway product | Lucy is the gateway; no second layer |
| Message templates | No requirement behind it |
| Admin UI beyond the Django admin; any frontend | Outside both target roles' core |
| Multi-region | Not needed for the goals |
| LLM features | Out of scope in ROADMAP section 4 |
| Client webhook delivery (`apps/webhooks`, `deliver_webhook_task`) | Not in the MVP or progressive lists; "later" in the week 1 plan; unscheduled (ambiguity 10) |
| Prometheus and Grafana stack, Sentry, circuit breaker, horizontal scaling, `read` status | Previous plan, superseded by ROADMAP section 6; LUC-062 and LUC-063 cover the observability that is in scope |

## Ambiguities and gaps in the roadmap

Nothing above contradicts ROADMAP sections 6 to 8. These points are unclear or inconsistent in it; each shows the choice made here.

1. **v0.2a has no tag.** Resolved: ROADMAP section 6 no longer carries the label; weeks 5 and 6 form v0.2, tagged in week 6.
2. **Dead-letter representation.** Section 6 gives five statuses and separately a "dead-letter state". Whether that is a sixth status or a flag on `failed` is open. Left to ADR-0003 (LUC-040).
3. **Cross-tenant test timing.** Section 13 dates the cross-tenant test to W3, but the send endpoint arrives in W4. Resolved by the week 3 plan: W3 adds a read-only `GET /api/v1/messages/{uid}` (LUC-022), so the unit-level test (LUC-016) and the API-level 404 both land in W3, and W4 adds the history and the send endpoint.
4. **Second AWS deployment.** Resolved: ROADMAP §7 W13 lists the second clean-state deploy (LUC-068).
5. **List endpoint.** Section 6 names pagination as a SHOULD but never names a list endpoint; the week 1 plan mentions listing. Here the list is a MUST and pagination a SHOULD (the DRF default pagination is already configured).
6. **`delivered` has no source.** The status exists in section 6, but no delivery-receipt mechanism is in scope. LUC-027 adds a minimal SHOULD; without it `delivered` is unreachable code.
7. **Response code of the send endpoint.** Resolved: 202 from week 4, with the message in `accepted` or `queued` state; week 4 may process inline through the mock adapter, and week 5 moves processing to Celery with no contract change (LUC-021).
8. **Where `queued` is set.** If the request transaction sets it, a crash between commit and enqueue leaves a stuck `queued` message, which is what LUC-066 recovers. If the worker sets it, recovery must also cover `accepted`. Decided in ADR-0002; no other file fixes it.
9. **"No duplicate visible to the client" vs at-least-once.** A killed worker can send twice to a real provider. LUC-067 defines no duplicate as one delivery per message uid at the mock provider, which deduplicates on the uid passed by the adapter. Confirm this definition.
10. **Client webhooks.** The `webhooks` app, its task and the `webhooks` queue exist but appear in neither the in-scope nor the out-of-scope list. Treated as unscheduled.
11. **Credential storage.** Section 6 says nothing about encrypting Telegram tokens at rest. The mock needs none, so it is deferred to LUC-041; not decided.
12. **HTTPS vs no TLS.** Production settings force HTTPS, section 6 forbids a certificate. Resolved by LUC-052.
13. **Admin on AWS.** Whether the Django admin is exposed on the deployed stack, and how its static files are served, is not stated. LUC-051 must decide.
14. **Readiness of week 1 items.** Week 1 repair work is not a milestone in section 9 beyond M0; it is grouped under v0.1 here.

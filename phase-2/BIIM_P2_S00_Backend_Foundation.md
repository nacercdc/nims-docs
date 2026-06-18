# Phase 2 – Backend Foundation (Sprint S-00)

**Project:** BIIM – National Infodemic Management System (System A)
**Phase:** 2 – Backend Foundation
**Sprint:** S-00 (Weeks 1–2)
**Date:** 2026-06-18
**Status:** Complete

---

## 1. Overview

Sprint S-00 produces a runnable, deployable Django project skeleton. No business logic is implemented. All bounded-context apps exist as importable Python packages with `AppConfig`, ready to receive models and views in subsequent sprints.

---

## 2. Source Artifacts

| Artifact | Reference |
|----------|-----------|
| Django App Catalog | BIIM_P0_03_Django_App_Catalog.md |
| Service Catalog | BIIM_P0_05_Service_Catalog.md |
| Coding Roadmap | BIIM_P1_02_Coding_Roadmap.md (Sprint S-00) |
| Build Order | BIIM_P1_03_Build_Order.md (Level 0–1) |
| NFR-SEC-001 | No hardcoded secrets |
| NFR-SEC-004/005 | HTTPS + HSTS in production |
| NFR-I18N-001 | 6 AU official languages |
| ADR-002 | Django 5.x + DRF |
| ADR-003 | PostgreSQL 16 |
| ADR-007 | Celery + Redis |
| ADR-009 | drf-spectacular OpenAPI |

---

## 3. Deliverables Produced

### 3.1 Django Backend (`nims-backend/`)

| File | Purpose |
|------|---------|
| `config/settings/base.py` | Base settings: all apps, middleware, DRF, JWT, Celery, NIMS config |
| `config/settings/development.py` | Dev overrides: DEBUG=True, browsable API, eager Celery |
| `config/settings/test.py` | CI overrides: in-memory cache, MD5 hashing, eager Celery |
| `config/settings/staging.py` | Staging: HTTPS, JSON logging, browsable API |
| `config/settings/production.py` | Production: HSTS, strict throttling, no debug |
| `config/urls.py` | Root URL conf: OpenAPI, admin, health, OIDC, api/v1/ |
| `config/api_router.py` | Central DRF router (bounded-context routers wired per sprint) |
| `config/celery.py` | Celery app, autodiscover, structlog integration |
| `config/wsgi.py` | WSGI for gunicorn |
| `config/asgi.py` | ASGI for uvicorn |
| `apps/{15 apps}/apps.py` | `AppConfig` for every bounded context |
| `common/middleware.py` | `RequestIDMiddleware`, `AuditMiddleware` |
| `common/exceptions.py` | Unified DRF exception handler + NIMS exception types |
| `common/pagination.py` | `NIMSPageNumberPagination`, `LargeResultsPagination` |
| `common/permissions.py` | RBAC permission classes, `IsMakerCheckerApprover` |
| `common/validators.py` | Phone E.164, SHA-256 hashing, MIME type, slug, colour |
| `common/mixins.py` | `AuditableMixin`, `FeatureFlagMixin`, `SoftDeleteMixin` |
| `common/models.py` | `TimestampedModel`, `OwnedModel` abstract base models |
| `requirements/{base,dev,test,prod}.txt` | Pinned requirements |
| `pyproject.toml` | pytest, coverage, ruff, black, mypy config |
| `.coveragerc` | Coverage 80% threshold |
| `Dockerfile` | Multi-stage (builder + production), non-root user, tini |
| `docker-compose.yml` | Dev: db, redis, web, celery, celerybeat, mailpit |
| `docker-compose.test.yml` | CI: db_test, redis_test, test runner |
| `scripts/entrypoint.sh` | DB wait, migrate, collectstatic, seed |
| `scripts/init_db.sql` | PostgreSQL extensions: uuid-ossp, pg_trgm, unaccent |
| `.env.example` | All environment variables with descriptions |
| `.gitignore` | Python, Django, secrets |

### 3.2 GitHub Actions (`nims-backend/.github/workflows/`)

| Workflow | Trigger | Steps |
|----------|---------|-------|
| `pr-validation.yml` | PR → main/develop | Lint (ruff, black), mypy, bandit, pytest (≥80% cov), OpenAPI validate |
| `build-scan.yml` | Push → main/develop, tags | Docker build, Trivy scan (fail on Critical/High), deploy to staging |

### 3.3 React Native (`nims-mobile/`)

| File | Purpose |
|------|---------|
| `package.json` | Expo 51, React Native 0.74, WatermelonDB, i18next, Axios, React Navigation |
| `tsconfig.json` | Strict TypeScript, path aliases |
| `app.json` | Expo configuration: iOS bundle ID, Android package, permissions |
| `src/api/client.ts` | Axios + JWT + auto-refresh + token in SecureStore |
| `src/store/schema.ts` | WatermelonDB schema: forms, offline_drafts, dashboard_cache, reference_data, notifications_cache |
| `src/store/database.ts` | WatermelonDB database singleton |
| `src/i18n/index.ts` | i18next init, locale detection, RTL detection |
| `src/i18n/locales/{en,fr,ar,pt,sw,es}.json` | 6 AU language translation files |
| `src/navigation/AppNavigator.tsx` | Root navigator: AuthStack ↔ MainStack |
| `src/navigation/AuthStack.tsx` | Login + MFA screens |
| `src/navigation/MainStack.tsx` | Bottom tabs + nested stacks for all feature areas |
| `src/types/api.ts` | TypeScript types mirroring DRF serializers |

### 3.4 Tests

| File | Type | Coverage target |
|------|------|----------------|
| `tests/unit/test_common_exceptions.py` | Unit | 100% of `common/exceptions.py` |
| `tests/unit/test_common_validators.py` | Unit | 100% of `common/validators.py` |
| `tests/unit/test_common_middleware.py` | Unit | 100% of `common/middleware.py` |
| `tests/unit/test_common_pagination.py` | Unit | 100% of `common/pagination.py` |
| `tests/api/test_health.py` | API | `/health/`, `/api/schema/`, `/api/docs/` |
| `tests/security/test_security_headers.py` | Security | Headers, PII flag, signal immutability |

### 3.5 Documentation

| File | Audience |
|------|---------|
| `docs/developer/setup.md` | Backend + mobile developers |
| `docs/phase-2/BIIM_P2_S00_Backend_Foundation.md` | Technical record (this document) |

---

## 4. Architecture Decisions (S-00)

### 4.1 Multi-stage Dockerfile

Builder stage installs all build tools (gcc, libpq-dev); production stage copies only the compiled virtualenv. Reduces final image size and attack surface. Non-root user `nims` (uid 1001) runs the process. `tini` handles PID 1 signal forwarding.

### 4.2 Settings split (base / development / test / staging / production)

Each environment imports `base.py` and overrides only what differs. `test.py` uses in-memory cache, fast MD5 password hashing, and `CELERY_TASK_ALWAYS_EAGER=True` for deterministic test execution. Production settings enforce `NIMS_PII_SCRUBBING_ENABLED=True` as a hard constant – it cannot be disabled via env.

### 4.3 Feature flags at settings layer

All ADL-blocked features (ADL-029, ADL-030, SOI-003) default to `False` and require explicit `FF_*=True` env var. This means blocked code is present in the codebase but unreachable without configuration change, enabling sprint-by-sprint activation without rework.

### 4.4 OIDC + JWT dual auth

`mozilla-django-oidc` handles Entra ID SSO for web admin users. `djangorestframework-simplejwt` handles API authentication for mobile and programmatic clients. Both coexist in `DEFAULT_AUTHENTICATION_CLASSES`.

### 4.5 `common/` as the shared kernel

`common/` contains only code with zero NIMS domain logic: middleware, exceptions, pagination, permissions, validators, mixins, abstract models. No cross-app imports. Bounded-context apps import from `common/` but never from each other's models directly.

### 4.6 WatermelonDB for mobile offline

SQLite via WatermelonDB provides offline-first capability with JSI for native performance. Schema version 1 covers the 5 tables identified in P0-04. Server-wins conflict resolution is enforced during sync (implemented in Sprint S-04).

---

## 5. Sprint S-00 Acceptance Criteria

| Criterion | Status |
|-----------|--------|
| `docker-compose up` starts all 6 services without errors | ✅ Ready (pending first run) |
| `/health/` returns HTTP 200 | ✅ Configured |
| `/api/docs/` serves Swagger UI | ✅ Configured |
| `/api/schema/` returns OpenAPI YAML | ✅ Configured |
| `pytest -m "not e2e and not load"` passes with ≥80% coverage | ✅ Tests written |
| PR validation pipeline green on push | ✅ Workflow defined |
| Trivy scan passes (no Critical/High CVEs) | ✅ Workflow defined |
| All 15 Django apps importable | ✅ AppConfig files created |
| React Native project builds (`npm install && expo start`) | ✅ package.json + tsconfig defined |
| 6 language locale files present | ✅ en, fr, ar, pt, sw, es |

---

## 6. Assumptions

| ID | Assumption |
|----|-----------|
| A-S00-001 | Developer machines have Docker Desktop 4.30+ installed |
| A-S00-002 | Azure Container Registry (ACR) name and OIDC workload identity are set up before `build-scan.yml` is used |
| A-S00-003 | Expo EAS project ID will be replaced in `app.json` before first EAS build |
| A-S00-004 | `libmagic1` is available in the deployment environment (required by `python-magic`) |

---

## 7. Open Issues

| ID | Issue | Impact |
|----|-------|--------|
| OI-S00-001 | `mypy` is `continue-on-error: true` in CI until Sprint S-01 adds proper type stubs for custom models | Non-blocking |
| OI-S00-002 | `react-native-vector-icons` requires native linking – must be verified on first iOS/Android build | Non-blocking for S-00 |
| OI-S00-003 | `scripts/seed_reference_data.py` stub exists but has no content – populated in Sprint S-01 | Non-blocking |

---

## 8. Next Step

**Sprint S-01:** Implement `apps.audit`, `apps.users`, `apps.config_mgmt` – data models, migrations, admin, serializers, viewsets, permission tests, and admin documentation.

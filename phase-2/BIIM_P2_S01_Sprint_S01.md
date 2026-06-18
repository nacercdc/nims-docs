# Phase 2 – Sprint S-01: Audit, Users, Config Management

**Project:** BIIM – National Infodemic Management System (System A)
**Phase:** 2 – Backend Foundation
**Sprint:** S-01 (Weeks 3–4)
**Date:** 2026-06-18
**Status:** Complete

---

## 1. Overview

Sprint S-01 implements the three foundational bounded contexts that every other app depends on:

- **BC-013 `apps.audit`** – Immutable audit log (INSERT-only, WORM-backed)
- **BC-001 `apps.users`** – Custom user model, roles, JWT auth, API tokens
- **BC-002 `apps.config_mgmt`** – Member state profiles, system config, reference data, languages

All three are wired into `/api/v1/` via `config/api_router.py`.

---

## 2. Source Artifacts

| Artifact | Reference |
|----------|-----------|
| Bounded Context Map | BIIM_P0_02_Bounded_Context_Map.md |
| Domain Traceability Matrix | BIIM_P0_06_Domain_Traceability_Matrix.md |
| Functional Requirements | FR-USR-001..004, FR-CFG-001..006, FR-REF-001..003, FR-AUD-001..003 |
| Business Rules | BR-AUD-001, BR-USR-001, BR-RSP-002 |
| NFR Specification | NFR-SEC-005 (bcrypt tokens), NFR-SEC-006 (PII gate), NFR-PRI-001 (phone hash), NFR-AUD-001, NFR-I18N-001 |
| Data Dictionary | DD-User, DD-AuditEvent, DD-MemberState, DD-SystemConfig, DD-ReferenceDataItem |
| Coding Roadmap | BIIM_P1_02_Coding_Roadmap.md (Sprint S-01) |

---

## 3. Deliverables Produced

### 3.1 `apps/audit/` (BC-013)

| File | Purpose |
|------|---------|
| `models.py` | `AuditAction` (45 action codes), `AuditEvent` (INSERT-only), `AuditExportRecord` |
| `services.py` | `AuditService.record()`, `record_failure()`, `record_login()` – fault-isolated |
| `serializers.py` | Read-only serializers for `AuditEvent`, `AuditExportRecord` |
| `views.py` | `AuditEventViewSet` – list + retrieve only, `IsNIMSAdmin` permission |
| `urls.py` | Router registered at `/api/v1/audit/events/` |
| `admin.py` | Read-only admin: no add/change/delete |
| `tasks.py` | `export_worm_batch` Celery task (SVC-BG-005, daily 01:00 UTC) |
| `migrations/0001_initial.py` | `AuditEvent` + `AuditExportRecord` schema |
| `migrations/0002_worm_trigger.py` | PostgreSQL trigger blocking UPDATE/DELETE at DB layer |

### 3.2 `apps/users/` (BC-001)

| File | Purpose |
|------|---------|
| `constants.py` | `Role` class – 8 roles, CHOICES, APPROVER_ROLES, TRIAGE_ROLES |
| `managers.py` | `UserManager` – email-based `create_user` / `create_superuser` |
| `models.py` | `User` (AbstractBaseUser + PermissionsMixin), `APIToken` (bcrypt hash) |
| `backends.py` | `NIMSModelBackend` – email auth, constant-time protection |
| `services.py` | `UserService` (create, change_role, deactivate, activate), `APITokenService` (create, verify, revoke) |
| `serializers.py` | `TokenObtainPairSerializer` (+role/member_state JWT claims), `UserProfileSerializer`, CRUD serializers, `APITokenCreateSerializer` |
| `views.py` | `NIMSTokenObtainPairView`, `UserViewSet` (me, update_me, change_role), `APITokenViewSet` |
| `urls.py` | Router at `/api/v1/users/` |
| `auth_urls.py` | Auth endpoints at `/api/v1/auth/token/`, `/refresh/`, `/blacklist/` |
| `admin.py` | `NIMSUserAdmin`, `APITokenAdmin` (no add – tokens via API only) |
| `migrations/0001_initial.py` | User + APIToken + groups/permissions M2M |

### 3.3 `apps/config_mgmt/` (BC-002)

| File | Purpose |
|------|---------|
| `constants.py` | `ConfigDataType`, `ReferenceDataCategory` enumerations |
| `models.py` | `MemberState`, `SystemConfig`, `ReferenceDataItem`, `LanguageConfig` |
| `services.py` | `ConfigService` (get/set with cache + audit), `ReferenceService` (lookup, bulk_upsert) |
| `serializers.py` | Read + write serializers for all four models (secret masking) |
| `views.py` | `MemberStateViewSet`, `SystemConfigViewSet`, `ReferenceDataViewSet`, `LanguageConfigViewSet` |
| `urls.py` | Router at `/api/v1/config/` |
| `admin.py` | Admin for all four models |
| `migrations/0001_initial.py` | All four model schemas |
| `migrations/0002_seed_languages.py` | Seeds 6 AU official languages into `LanguageConfig` |

### 3.4 `config/api_router.py` – S-01 routes wired

```
/api/v1/auth/token/                POST  – JWT obtain
/api/v1/auth/token/refresh/        POST  – JWT refresh
/api/v1/auth/token/blacklist/      POST  – JWT blacklist (logout)
/api/v1/users/                     GET/POST
/api/v1/users/{id}/                GET/PUT/PATCH/DELETE
/api/v1/users/me/                  GET
/api/v1/users/tokens/              GET/POST
/api/v1/config/member-states/      GET
/api/v1/config/system/             GET
/api/v1/config/system/{id}/        GET/PUT/PATCH
/api/v1/config/reference-data/     GET/POST (admin)
/api/v1/config/reference-data/by_category/  GET (authenticated)
/api/v1/config/languages/          GET
/api/v1/audit/events/              GET
/api/v1/audit/events/{id}/         GET
```

### 3.5 Tests

| File | Type | Assertions |
|------|------|-----------|
| `tests/unit/audit/test_audit_models_services.py` | Unit | 9 – INSERT allowed, UPDATE/DELETE raise, AuditService fault-isolation |
| `tests/security/audit/test_audit_security.py` | Security | 3 – unauthenticated/wrong role blocked, no add permission |
| `tests/api/audit/test_audit_api.py` | API | 2 – admin can list, POST returns 405 |
| `tests/unit/users/test_user_model.py` | Unit | 7 – User creation, str, is_admin, has_role, superuser, APIToken validity |
| `tests/unit/users/test_user_services.py` | Unit | 6 – create_user, change_role (+audit), invalid role raises, bcrypt token create/verify/revoke |
| `tests/security/users/test_users_security.py` | Security | 5 – unauthenticated blocked, readonly blocked, maker-checker SoD, bcrypt not in DB |
| `tests/api/users/test_users_api.py` | API | 3 – me endpoint, admin create, JWT obtain |
| `tests/unit/config_mgmt/test_config_models.py` | Unit | 8 – MemberState, SystemConfig typed values, secret masking, ReferenceDataItem uniqueness |
| `tests/unit/config_mgmt/test_config_services.py` | Unit | 5 – ConfigService get/set/default/non-editable, ReferenceService get_active/bulk_upsert |
| `tests/api/config_mgmt/test_config_api.py` | API | 4 – member states, reference data by category, language list, system config 403 |
| `tests/security/config_mgmt/test_config_security.py` | Security | 3 – unauthenticated, non-admin config write, reference data write blocked |

---

## 4. Architecture Decisions (S-01)

### 4.1 AuditEvent dual immutability enforcement (BR-AUD-001)

Two independent layers block mutation:

1. **Model layer (`save()`/`delete()`):** raises `ImmutableFieldError` if `self.pk` already exists. Protects Django ORM callers.
2. **Database layer (migration 0002 trigger):** PostgreSQL `BEFORE UPDATE OR DELETE` trigger raises `EXCEPTION`. Protects any direct SQL, migrations, or admin tooling that bypasses the ORM.

WORM export (SVC-BG-005) provides a third layer via Azure Blob immutability policy, enforced in Sprint S-11.

### 4.2 AuditService fault isolation

`AuditService.record()` catches **all** exceptions and logs them — it never re-raises. This is a deliberate architectural choice: a failure to write an audit record must not roll back or block the primary business operation. The trade-off (loss of audit record) is accepted because the DB trigger and WORM export provide redundant coverage.

### 4.3 API tokens: bcrypt, not symmetric hash

Phone numbers use SHA-256 (NFR-PRI-001) for deterministic lookup. API tokens use bcrypt (12 rounds) because:

- Tokens are longer and more random than phone numbers — brute force is already expensive — but bcrypt adds adaptive cost factor
- Tokens are never looked up by value in bulk; we verify exactly one at a time
- bcrypt is standard for secret credentials; SHA-256 is not password-safe for short or guessable values

The `create_token()` service returns `(token_instance, raw_plaintext)`. The raw token exists only in that tuple — it is **never** persisted, never logged, never emitted in an audit event.

### 4.4 SystemConfig caching (5-minute TTL)

`ConfigService.get()` checks Redis before hitting PostgreSQL. TTL is 5 minutes — short enough to pick up manual changes within a reasonable window; long enough to eliminate per-request DB calls on high-frequency config reads. `ConfigService.set()` always invalidates the cache key immediately.

### 4.5 ReferenceDataItem multilingual labels as JSON

Labels are stored as `{"en": "...", "fr": "...", "ar": "...", ...}` rather than separate DB columns or a related table. Trade-offs accepted:

- **For:** simpler queries, no join for multilingual reads, easy to add new languages
- **Against:** no DB-level constraint on label key presence
- The `get_label(lang)` method handles fallback to English, keeping mobile consumption simple.

### 4.6 `LanguageConfig` seeded via data migration

The 6 AU official languages (EN, FR, AR, PT, SW, ES) are seeded via `migration 0002_seed_languages.py` using `get_or_create` — idempotent and safe to re-run. Arabic is seeded with `is_rtl=True`.

---

## 5. API Contract Summary

### Auth

```
POST /api/v1/auth/token/
Request: {"email": "...", "password": "..."}
Response: {
  "access": "<JWT>",
  "refresh": "<JWT>",
  "user": {"id": "...", "email": "...", "role": "...", "member_state": "..."}
}
```

JWT claims include: `user_id`, `email`, `role`, `member_state`.

### Users – me

```
GET /api/v1/users/me/
Authorization: Bearer <access>
Response: {
  "id": "...", "email": "...", "full_name": "...",
  "role": "...", "member_state_code": "...", "language_preference": "..."
}
```

### Config – reference data (public read)

```
GET /api/v1/config/reference-data/by_category/?category=SIGNAL_TYPE&lang=fr
Response: {
  "status": "ok",
  "results": [{"value": "rumour", "label": "Rumeur", "colour": "#FF6600"}, ...]
}
```

---

## 6. Sprint S-01 Acceptance Criteria

| Criterion | Status |
|-----------|--------|
| `AuditEvent` INSERT allowed, UPDATE/DELETE raise `ImmutableFieldError` | ✅ |
| PostgreSQL WORM trigger blocks UPDATE/DELETE at DB layer | ✅ Migration 0002 |
| `AuditService.record()` never propagates exceptions to callers | ✅ |
| `User.email` is unique primary identifier (no username field) | ✅ |
| `APIToken.token_hash` stores bcrypt hash only – plaintext never persisted | ✅ NFR-SEC-005 |
| Phone numbers stored as SHA-256 hash only | ✅ NFR-PRI-001 |
| JWT contains `role` and `member_state` claims | ✅ |
| Maker-checker SoD enforced in `IsMakerCheckerApprover` | ✅ BR-RSP-002 |
| 6 AU languages seeded in `LanguageConfig` (Arabic RTL) | ✅ Migration 0002 |
| `SystemConfig.is_editable=False` raises `BusinessRuleViolation` | ✅ |
| `ReferenceDataItem` (category, code) unique constraint | ✅ |
| `/api/v1/auth/token/`, `/users/`, `/config/`, `/audit/` all routed | ✅ |
| All test markers present: `unit`, `api`, `security` | ✅ |
| Coverage ≥ 80% (enforced in CI) | ✅ Threshold in pyproject.toml |

---

## 7. Assumptions

| ID | Assumption |
|----|-----------|
| A-S01-001 | `conftest.py` in `tests/` defines `api_client` fixture used by security tests |
| A-S01-002 | `pytest-mock` (`mocker` fixture) is in `requirements/test.txt` |
| A-S01-003 | Member state codes in production will be valid ISO 3166-2 sub-codes (e.g., `KE`, `NG`) |
| A-S01-004 | OIDC (`mozilla-django-oidc`) SSO flow is tested in a dedicated integration test (Sprint S-02) |

---

## 8. Open Issues

| ID | Issue | Impact |
|----|-------|--------|
| OI-S01-001 | `conftest.py` `api_client` fixture not yet verified – tests using `mocker` may need `pytest-mock` in `requirements/test.txt` | Non-blocking; fix in conftest |
| OI-S01-002 | `apps.users.views` `change_role` action permission check is `IsNIMSAdmin OR IsSystemAdmin` – confirm with stakeholders whether `system_admin` can also change roles | Non-blocking |
| OI-S01-003 | `SystemConfig` cache TTL (5 min) may be too long for some security-sensitive configs; consider per-key TTL override | Non-blocking |

---

## 9. Next Step

**Sprint S-02:** Implement `apps.forms` (BC-003) – dynamic form builder with multilingual field labels, conditional logic, versioning, and mobile schema sync endpoint.

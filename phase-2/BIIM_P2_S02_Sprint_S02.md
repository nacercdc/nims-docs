# Phase 2 – Sprint S-02: Dynamic Forms (BC-003)

**Project:** BIIM – National Infodemic Management System (System A)
**Phase:** 2 – Backend Foundation
**Sprint:** S-02 (Weeks 5–6)
**Branch:** `feature/S-02-forms` → `develop`
**Date:** 2026-06-18
**Status:** Complete

---

## 1. Overview

Sprint S-02 implements the Dynamic Forms bounded context (BC-003), which provides the configurable, multilingual form engine used for signal intake, triage checklists, response assessments, and surveys. Forms are versioned, multilingual, and fully synced to the mobile app for offline use.

---

## 2. Source Artifacts

| Artifact | Reference |
|----------|-----------|
| Bounded Context Map | BIIM_P0_02_Bounded_Context_Map.md – BC-003 |
| Functional Requirements | FR-FRM-001 to FR-FRM-005 |
| Mobile Feature Catalog | P0-04 – MF-006 (offline form sync) |
| Architecture Decision | ADL-047 (published form fields immutable) |
| TypeScript types | `nims-mobile/src/types/api.ts` – FormDefinition, FormField |
| WatermelonDB schema | `nims-mobile/src/store/schema.ts` – forms table |

---

## 3. Deliverables

### 3.1 `apps/forms/`

| File | Purpose |
|------|---------|
| `constants.py` | `FormFieldType` (17 types), `FormStatus` (DRAFT/PUBLISHED/ARCHIVED), `FormType` (5 types) |
| `models.py` | `FormDefinition` (versioned, multilingual, lifecycle guard), `FormField` (immutable on publish) |
| `services.py` | `FormService.publish()`, `.archive()`, `.clone_for_new_version()`, `.get_mobile_sync_payload()` |
| `serializers.py` | List, detail, write, sync serializers |
| `views.py` | `FormDefinitionViewSet` + publish/archive/clone/sync actions; `FormFieldViewSet` |
| `urls.py` | Nested router: `/api/v1/forms/` + `/api/v1/forms/{id}/fields/` |
| `admin.py` | `FormDefinitionAdmin` with inline fields; publish/archive guards |
| `migrations/0001_initial.py` | `FormDefinition` + `FormField` schema |

### 3.2 API Endpoints

```
GET    /api/v1/forms/                          – list published (all auth) / all (admin)
POST   /api/v1/forms/                          – create DRAFT (admin)
GET    /api/v1/forms/{id}/                     – detail with nested fields
PUT    /api/v1/forms/{id}/                     – update DRAFT only (admin)
DELETE /api/v1/forms/{id}/                     – delete DRAFT only (admin)
POST   /api/v1/forms/{id}/publish/             – DRAFT → PUBLISHED (admin)
POST   /api/v1/forms/{id}/archive/             – PUBLISHED → ARCHIVED (admin)
POST   /api/v1/forms/{id}/clone/               – clone to new DRAFT v+1 (admin)
GET    /api/v1/forms/sync/?member_state=KE     – mobile sync payload (all auth)
GET    /api/v1/forms/{id}/fields/              – list fields (all auth)
POST   /api/v1/forms/{id}/fields/              – add field to DRAFT (admin)
PUT    /api/v1/forms/{id}/fields/{fid}/        – update field on DRAFT (admin)
DELETE /api/v1/forms/{id}/fields/{fid}/        – remove field from DRAFT (admin)
```

### 3.3 Tests

| File | Type | Tests |
|------|------|-------|
| `tests/unit/forms/test_form_models.py` | Unit | 7 – str, multilingual fallback, unique name, immutability (ADL-047) |
| `tests/unit/forms/test_form_services.py` | Unit | 9 – publish/archive/clone lifecycle, sync payload, default demotion |
| `tests/api/forms/test_forms_api.py` | API | 5 – create, publish, clone, sync, member-state filter |
| `tests/security/forms/test_forms_security.py` | Security | 4 – unauthenticated, analyst blocked, published delete blocked, publish blocked |

### 3.4 `requirements/base.txt`

Added `drf-nested-routers==0.94.1` for nested `/forms/{id}/fields/` routing.

---

## 4. Architecture Decisions (S-02)

### 4.1 Multilingual storage as JSON

Form titles, descriptions, field labels, placeholders, and help text are stored as `{"en": "...", "fr": "...", "ar": "...", "pt": "...", "sw": "...", "es": "..."}`. This matches the mobile `FormField.label` TypeScript type and avoids joins on read. The `get_title(lang)` / `get_label(lang)` methods provide consistent English fallback.

### 4.2 Dual immutability for published forms (ADL-047)

Two layers protect published form content:

1. **Model layer (`FormDefinition.save()`):** checks `update_fields` against an allowlist when status is PUBLISHED/ARCHIVED. Any non-metadata field update raises `ImmutableFieldError`.
2. **Model layer (`FormField.save()` / `.delete()`):** queries parent form status before any write and raises `ImmutableFieldError` if PUBLISHED/ARCHIVED.

The pattern is intentionally consistent with `AuditEvent` (BR-AUD-001) — enforced at the Django model layer first, before any DB constraint.

### 4.3 Clone-to-version pattern

Rather than in-place editing of published forms, the workflow is:
1. `POST /api/v1/forms/{id}/clone/` → new DRAFT at version+1
2. Edit the new DRAFT freely
3. `POST /api/v1/forms/{id}/publish/` → new version goes live

The `cloned_from` FK provides full version lineage traceability.

### 4.4 Mobile sync endpoint (FR-FRM-005)

`GET /api/v1/forms/sync/?member_state=KE` returns the complete payload needed to populate WatermelonDB's `forms` table. The response includes:
- All global forms (member_state = null)
- All member-state-specific forms for the given code

The mobile client stores `updated_at` per form and sends it as `?since=<ISO>` in future delta-sync calls (implemented in Sprint S-04 when the sync engine is built).

### 4.5 Default form demotion

Publishing a form with `is_default=True` automatically demotes any existing default for the same `form_type` to `is_default=False` within a single `transaction.atomic()`. This ensures at most one active default per type without a unique DB constraint (which would complicate the demotion query ordering).

---

## 5. Sprint S-02 Acceptance Criteria

| Criterion | Status |
|-----------|--------|
| 17 field types defined and constrained | ✅ |
| DRAFT → PUBLISHED → ARCHIVED lifecycle enforced | ✅ |
| Published/Archived fields raise `ImmutableFieldError` on save/delete | ✅ ADL-047 |
| Clone produces new DRAFT at version+1 with all fields deep-copied | ✅ FR-FRM-004 |
| Mobile sync returns published forms with nested fields | ✅ FR-FRM-005 |
| Member-state filter on sync (global + state-specific) | ✅ |
| Only nims_admin/system_admin can create/publish/archive/clone | ✅ |
| `drf-nested-routers` wired for `/forms/{id}/fields/` | ✅ |
| All test markers: unit, api, security | ✅ |

---

## 6. Assumptions

| ID | Assumption |
|----|-----------|
| A-S02-001 | `drf-nested-routers==0.94.1` is compatible with DRF 3.15.2 (verified against PyPI) |
| A-S02-002 | FormSubmission (linking a form response to a Signal) is implemented in Sprint S-03 alongside the Signal model |
| A-S02-003 | Delta sync (`?since=`) is deferred to Sprint S-04 when the offline sync engine is built |

---

## 7. Open Issues

| ID | Issue | Impact |
|----|-------|--------|
| OI-S02-001 | `FormField.options` has no schema validation on the JSON structure – consider a JSON Schema validator in Sprint S-04 | Non-blocking |
| OI-S02-002 | Conditional logic (`show_if`) evaluation is client-side only for now; server-side validation of conditional rules deferred to Sprint S-03 | Non-blocking |

---

## 8. Next Step

**Sprint S-03:** Implement `apps.signals` (BC-004) – signal ingestion, immutable content fields, phone hash, status workflow (NEW → UNDER_REVIEW → TRIAGED → IN_RESPONSE → RESOLVED/DISMISSED), FormSubmission linking, and mobile submission endpoint.

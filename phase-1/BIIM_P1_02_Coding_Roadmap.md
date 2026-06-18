# BIIM NIMS — Coding Roadmap

**Document ID:** BIIM-P1-02  
**Phase:** Phase 1 — Solution-to-Code Mapping  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_P0_03_Django_App_Catalog.md
- BIIM_P0_04_ReactNative_Feature_Catalog.md
- BIIM_P1_01_Implementation_Traceability_Matrix.md

---

## 1. Purpose

This roadmap defines the sprint-by-sprint delivery plan for NIMS. It establishes what is built when, the dependencies between sprints, the acceptance criteria for each sprint, and the gate conditions that must pass before the next sprint begins.

---

## 2. Principles

- **Foundation first:** shared and cross-cutting apps (`audit`, `users`, `config_mgmt`) before domain apps
- **Backend before frontend:** API endpoints completed and tested before UI is built against them
- **Mobile mirrors backend:** React Native features are built in the sprint following their backend API
- **Tests ship with code:** no feature is complete without its test suite at ≥80% coverage
- **Documentation ships with code:** technical and user documentation updated in the same sprint as the code
- **Blocked features are scaffolded:** DHIS2, WhatsApp/SMS, social media features are scaffolded with feature toggles and blocked by runtime config — not excluded from build

---

## 3. Sprint Overview

| Sprint | Duration | Theme | Apps / Features |
|---|---|---|---|
| S-00 | Week 1–2 | Backend foundation | Project scaffold, Docker, CI/CD, settings, OpenAPI |
| S-01 | Week 3–4 | Identity & Config | `audit`, `users`, `config_mgmt` — backend |
| S-02 | Week 5–6 | Auth frontend + Mobile shell | Auth UI, mobile navigation shell, MFA, governance |
| S-03 | Week 7–8 | Forms & Signal backbone | `forms`, `signals` — backend |
| S-04 | Week 9–10 | Signal collection frontend | Web signal submission, mobile signal submission, offline drafts |
| S-05 | Week 11–12 | Inbound channels | `channels` — WhatsApp chatbot, SMS, IVR, anonymous web |
| S-06 | Week 13–14 | AI pipeline | `ai_pipeline` — PII scrubber, sentiment, translation, misinformation |
| S-07 | Week 15–16 | Triage & classification | `triage` — backend + web + mobile triage queue |
| S-08 | Week 17–18 | Response management | `response` — backend + web + mobile response workflow |
| S-09 | Week 19–20 | Reporting & indicators | `reporting` — KPI engine, dashboards, report generation |
| S-10 | Week 21–22 | Documents & media scanner | `documents`, `media_scanner` |
| S-11 | Week 23–24 | Integrations | `integrations` — BIIM-CAP sync, DHIS2 scaffold, API token mgmt |
| S-12 | Week 25–26 | Notifications & backup | `notifications`, `backup` |
| S-13 | Week 27–28 | Hardening, load tests, E2E | Full test pass, load tests, security audit, Playwright E2E |
| S-14 | Week 29–30 | Pre-production | Staging deployment, DAST, penetration test prep, documentation sign-off |

---

## 4. Sprint Specifications

---

### Sprint S-00 — Backend Foundation (Weeks 1–2)

**Objective:** A runnable, deployable Django project skeleton with CI/CD, Docker, settings, and OpenAPI. No business logic yet.

#### Deliverables

**Backend:**
- `nims-backend/` project directory created
- `config/settings/base.py`, `development.py`, `staging.py`, `production.py`
- Environment variable management via `python-decouple` or `django-environ`
- PostgreSQL connection configured and verified
- Redis connection configured and verified
- Celery configured with Azure Service Bus broker
- `docker-compose.yml` for local development (Django, PostgreSQL, Redis, Celery worker, Celery beat)
- `docker-compose.test.yml` for isolated test runs
- `Dockerfile` (multi-stage: builder + production)
- `.env.example` with all required variables documented
- `drf-spectacular` configured; `/api/schema/` and `/api/docs/` working
- CORS configured
- `common/` utilities: `exceptions.py`, `pagination.py`, `permissions.py`, `renderers.py`
- `manage.py check` passes with zero errors
- `pytest` configured; `pytest-cov` threshold set to 80%

**Mobile:**
- `nims-mobile/` project directory created (Expo bare workflow, TypeScript)
- Navigation shell: `AppNavigator`, `AuthStack`, `MainStack` stubs
- `axios` client with JWT interceptor stub
- `i18next` configured; all 6 language files created with placeholder strings
- `WatermelonDB` schema defined: `forms`, `offline_drafts`, `dashboard_cache`, `reference_data`
- `eas.json` build configuration

**DevSecOps:**
- GitHub Actions workflow: PR Validation (lint, type-check, unit tests, CodeQL)
- GitHub Actions workflow: Build and Scan (Docker build, Trivy CVE scan)
- Coverage badge in README

#### Acceptance Criteria
- [ ] `docker-compose up` starts all services with zero errors
- [ ] `pytest` runs and reports coverage (0 tests but pipeline passes)
- [ ] `/api/docs/` returns Swagger UI
- [ ] PR validation pipeline runs green on a test PR
- [ ] Trivy scan passes (no Critical/High CVEs in base images)

---

### Sprint S-01 — Identity & Config (Weeks 3–4)

**Objective:** Working authentication, RBAC, MFA, governance document acceptance, and system configuration.

#### Deliverables

**`audit` app (must come first):**
- `AuditEvent` model (INSERT-only; DB trigger blocks UPDATE/DELETE)
- `PIIDeletionRequest` model
- `AuditService.record()` — called by all subsequent apps
- `AuditQueryService.query()` and `AuditExportService.export()`
- API: `GET /api/v1/audit/events/`, `POST /api/v1/audit/events/export/`
- `WORMExportService` (scheduled task scaffold)
- Tests: `tests/unit/audit/`, `tests/security/audit/test_audit_immutability.py`

**`users` app:**
- `User`, `Role`, `OrgProfile`, `GovernanceAcceptance`, `MFACredential`, `UserSession` models
- `UserService`, `AuthService`, `MFAService`, `RBACService`, `GovernanceService`
- JWT authentication via `djangorestframework-simplejwt`
- Entra ID OIDC integration via `mozilla-django-oidc` (stub for local dev; full integration in staging)
- TOTP via `pyotp`
- All auth and user management API endpoints
- RBAC permission classes in `common/permissions.py`
- Tests: `tests/unit/users/`, `tests/api/users/`, `tests/security/users/`

**`config_mgmt` app:**
- All models: `SystemSetting`, `ReferenceList`, `ReferenceItem`, `NotificationTemplate`, `SLAThreshold`, `FeatureToggle`, `BrandingProfile`
- `ConfigService`, `ReferenceDataService`, `FeatureToggleService`
- Reference data seed script: `scripts/seed_reference_data.py`
- All config API endpoints
- Tests: `tests/unit/config/`, `tests/api/config/`

**Documentation:**
- `docs/technical/users.md`, `docs/technical/audit.md`, `docs/technical/config_mgmt.md`
- `docs/admin/user_management.md`, `docs/admin/system_configuration.md`
- `docs/user/login_and_mfa.md`

#### Acceptance Criteria
- [ ] `POST /api/v1/auth/login/` returns JWT
- [ ] `POST /api/v1/auth/mfa/verify/` validates TOTP correctly
- [ ] Role-restricted endpoints return 403 for wrong roles
- [ ] Every model save generates an `AuditEvent` (verified by integration test)
- [ ] Audit `UPDATE` attempted directly → `PermissionError` raised
- [ ] Test coverage ≥80% on `users`, `audit`, `config_mgmt`

---

### Sprint S-02 — Auth Frontend + Mobile Shell (Weeks 5–6)

**Objective:** Working login, MFA, governance acceptance in both web SPA and React Native.

#### Deliverables

**Web SPA:**
- `screens/auth/LoginScreen` (Entra ID OIDC redirect + local fallback)
- `screens/auth/MFASetupScreen` (QR code, TOTP verification)
- `screens/auth/MFAVerifyScreen`
- `screens/auth/GovernanceScreen` (scrollable PDF, accept button)
- `screens/profile/ProfileScreen`
- JWT interceptor in `api/client.ts` (refresh on 401)
- Language selector component

**Mobile:**
- `src/screens/auth/LoginScreen.tsx`
- `src/screens/auth/MFASetupScreen.tsx`
- `src/screens/auth/MFAVerifyScreen.tsx`
- `src/screens/auth/GovernanceAcceptanceScreen.tsx`
- JWT stored in `expo-secure-store`; token refresh flow complete
- All 6 language strings populated for auth screens
- RTL layout verified for Arabic

**Tests:**
- `tests/e2e/users/test_user_management.py` (Playwright: login, MFA enrollment)
- `tests/unit/mobile/test_auth_service.ts`
- `tests/unit/mobile/test_governance_acceptance.ts`

#### Acceptance Criteria
- [ ] Can log in via web (OIDC and local) and receive JWT
- [ ] MFA TOTP enrollment works end-to-end (web + mobile)
- [ ] Governance document must be scrolled to bottom before acceptance button enables
- [ ] Arabic login screen displays RTL correctly
- [ ] Mobile app stores JWT in Keychain (not AsyncStorage) — verified by security test

---

### Sprint S-03 — Forms & Signal Backbone (Weeks 7–8)

**Objective:** Form builder backend and signal ingestion pipeline.

#### Deliverables

**`forms` app:**
- All models: `Form`, `FormVersion`, `FormAssignment`
- `FormBuilderService`, `FormDistributionService`, `FormImportService`
- All form API endpoints
- Africa CDC starter form bank JSON file in `scripts/form_bank/`
- Tests: `tests/unit/forms/`, `tests/api/forms/`

**`signals` app:**
- All models: `Signal`, `SignalNote`, `SignalAttachment`, `SignalDuplicate`, `OfflineDraft`
- `SignalIngestionService`, `SignalSearchService`, `DeduplicationService`, `OfflineSyncService`, `SignalStateMachine`, `SignalExportService`
- All signal API endpoints including anonymous submission and offline drafts
- Azure Blob Storage integration for attachments (pre-signed URL generation)
- Tests: `tests/unit/signals/`, `tests/api/signals/`, `tests/security/signals/test_immutability.py`

**Documentation:**
- `docs/technical/forms.md`, `docs/technical/signals.md`
- `docs/user/form_builder.md`, `docs/user/signal_submission.md`
- `docs/admin/form_management.md`

#### Acceptance Criteria
- [ ] Form can be created, versioned, approved, and assigned via API
- [ ] Signal can be submitted and retrieved; content fields are immutable after write (tamper test passes)
- [ ] Anonymous submission endpoint requires no auth and is CAPTCHA-validated (APIM stub)
- [ ] Signal status machine rejects invalid transitions
- [ ] Offline draft API: save draft, retrieve draft, sync draft to signal
- [ ] Test coverage ≥80% on `forms`, `signals`

---

### Sprint S-04 — Signal Collection Frontend (Weeks 9–10)

**Objective:** Web and mobile signal submission UIs, including offline draft mode.

#### Deliverables

**Web SPA:**
- `screens/signals/SignalListScreen` (paginated, search, filter)
- `screens/signals/SignalDetailScreen` (tabbed: Summary | Notes | Attachments)
- `screens/signals/SignalSubmissionScreen` (dynamic form renderer)
- `screens/forms/FormBuilderScreen` (no-code builder UI)
- `screens/forms/FormAssignmentScreen`

**Mobile:**
- `src/screens/forms/FormsListScreen.tsx` (assigned forms + sync status)
- `src/screens/signals/SignalSubmissionScreen.tsx` (dynamic form renderer, all 18 field types)
- `src/screens/signals/SignalListScreen.tsx`
- `src/screens/signals/SignalDetailScreen.tsx`
- `src/screens/drafts/DraftsListScreen.tsx`
- `src/screens/drafts/DraftDetailScreen.tsx`
- `src/screens/profile/StorageStatusScreen.tsx`
- WatermelonDB sync complete: form download on connect, draft preservation on disconnect
- Storage monitor: 400 MB warning, 500 MB block

**Tests:**
- `tests/e2e/signals/test_signal_submission.py` (Playwright web)
- `tests/e2e/signals/test_web_submission.py` (Playwright web)
- `tests/unit/mobile/test_offline_sync.ts`
- `tests/unit/mobile/test_storage_monitor.ts`
- `tests/load/signals/test_concurrent_submissions.py` (500 concurrent)
- `tests/load/signals/test_signal_list_pagination.py` (10,000 records ≤3s)

#### Acceptance Criteria
- [ ] Dynamic form renderer correctly renders all 18 field types including GPS and photo
- [ ] Draft saved offline; synced on reconnect; server-wins conflict resolution
- [ ] Storage warning shows at 400 MB; submission blocked at 500 MB
- [ ] Signal list with 10,000 records loads ≤3s (server-side pagination)
- [ ] 500 concurrent signal submissions — no data loss, no 5xx errors

---

### Sprint S-05 — Inbound Channels (Weeks 11–12)

**Objective:** WhatsApp chatbot, SMS gateway, IVR webhook, and anonymous web submission.

#### Deliverables

**`channels` app:**
- All models: `InboundMessage`, `ChannelSession`, `ChannelAcknowledgement`
- `WhatsAppAdapterService` — HMAC validation, 5-step menu state machine (Redis session)
- `SMSAdapterService` — Africa's Talking webhook handler
- `IVRAdapterService` — call centre webhook, IP whitelist validation
- `AnonymousSubmissionService` — CAPTCHA validation
- `SenderHashingService` — SHA-256 hash; no plaintext storage
- `ChannelAcknowledgementService`
- All webhook API endpoints
- Feature toggle: `WHATSAPP_ENABLED`, `SMS_ENABLED` — default `false` (blocked pending credentials)
- Tests: `tests/unit/channels/`, `tests/security/channels/`, `tests/integration/channels/`

**Web SPA:**
- `screens/admin/ChannelMonitoringScreen` (inbound message log, status per channel)
- `screens/public/AnonymousSubmissionScreen`

**Documentation:**
- `docs/technical/channels.md`
- `docs/admin/channel_configuration.md`
- `docs/user/anonymous_submission.md`

#### Acceptance Criteria
- [ ] WhatsApp webhook validates HMAC signature; rejects invalid signatures
- [ ] 5-step menu session stored in Redis; completes end-to-end (mocked Meta API)
- [ ] Sender phone number is SHA-256 hashed; plaintext never appears in DB or logs
- [ ] IVR webhook rejects requests from non-whitelisted IPs
- [ ] Feature toggle disables WhatsApp/SMS endpoints at runtime without code change
- [ ] Test coverage ≥80% on `channels`

---

### Sprint S-06 — AI Pipeline (Weeks 13–14)

**Objective:** PII scrubbing gate, all AI inference services, AI assistant.

#### Deliverables

**`ai_pipeline` app:**
- All models: `AICallLog`, `PIIScrubberLog`, `AIAssistantSession`
- `PIIScrubberService` — NER-based scrubbing (spaCy or equivalent for all 6 AU languages)
- `SentimentClassificationService`
- `TopicClusteringService`
- `TranslationService`
- `MisinformationFlaggingService`
- `AIAssistantService`
- `AIGracefulDegradationService` — returns `null` + `ai_unavailable=True` flag when Azure AI Foundry unreachable
- `AICallLogService`
- All AI API endpoints
- Azure AI Foundry client configured via Managed Identity (local dev: API key from `.env`)
- Indicator formula seed script: `scripts/seed_indicator_formulae.py`
- Feature toggle: `AI_PIPELINE_ENABLED` — default `true`; disable to test graceful degradation
- Tests: `tests/unit/ai_pipeline/`, `tests/security/ai_pipeline/`

**Web SPA:**
- `screens/dashboard/AIAssistantPanel` (conversational query widget)
- `screens/admin/AIGovernanceScreen` (AI call log, override history)

**Documentation:**
- `docs/technical/ai_pipeline.md`
- `docs/admin/ai_configuration.md`

#### Acceptance Criteria
- [ ] PII scrubber detects phone numbers, names, emails, and location identifiers in all 6 AU languages (verified by language-specific test fixtures)
- [ ] AI call is blocked (returns `null`) if PII scrubbing fails — no data reaches Azure AI Foundry
- [ ] `ai_unavailable=True` returned when AI Foundry mocked as unreachable; core triage features continue normally
- [ ] Every AI call produces an `AICallLog` entry with SHA-256 hash of scrubbed input
- [ ] AI assistant responds in ≤10s for standard queries (load test)
- [ ] Test coverage ≥80% on `ai_pipeline`

---

### Sprint S-07 — Triage & Classification (Weeks 15–16)

**Objective:** Full triage queue, risk classification, SLA clock, escalation workflow.

#### Deliverables

**`triage` app:**
- All models: `TriageRecord`, `EscalationRecord`, `ClarificationRequest`
- `TriageQueueService`, `TriageDecisionService`, `SLAClockService`, `EscalationService`, `SignalMergeService`
- SVC-BG-001: SLA monitor Celery task (every 5 minutes)
- All triage API endpoints
- Tests: `tests/unit/triage/`, `tests/api/triage/`, `tests/integration/triage/`

**Web SPA:**
- `screens/triage/TriageQueueScreen` (SLA countdown, filters, AI suggestion panel)
- `screens/triage/TriageDecisionScreen`
- `screens/triage/SLADashboardScreen`

**Mobile:**
- `src/screens/triage/TriageQueueScreen.tsx`
- `src/screens/triage/TriageDecisionScreen.tsx`

**Documentation:**
- `docs/technical/triage.md`
- `docs/user/triage_workflow.md`
- `docs/admin/sla_configuration.md`

#### Acceptance Criteria
- [ ] SLA clock correctly computes 48-hour deadline using `SLAThreshold` config
- [ ] `SLAWarning` event fired at 75% elapsed; `SLABreached` event at 100%
- [ ] District Officer cannot see signals outside their district (RBAC scope test)
- [ ] Triage queue with 10,000 signals loads ≤3s (paginated)
- [ ] AI suggestion displayed in triage UI; override logged with audit trail
- [ ] Test coverage ≥80% on `triage`

---

### Sprint S-08 — Response Management (Weeks 17–18)

**Objective:** Response action recording, maker-checker approval, evidence uploads, complaints.

#### Deliverables

**`response` app:**
- All models: `ResponseAction`, `ResponseEvidence`, `ResponsePlaybook`, `Complaint`
- `ResponseActionService`, `SoDEnforcementService`, `EvidenceUploadService`, `PlaybookService`, `ComplaintService`
- All response API endpoints
- Azure Blob integration for evidence files
- Tests: `tests/unit/response/`, `tests/api/response/`, `tests/security/response/`, `tests/integration/response/`

**Web SPA:**
- `screens/response/ResponseActionScreen`
- `screens/response/ResponseApprovalScreen`
- `screens/response/EvidenceUploadScreen`
- `screens/response/ComplaintScreen`
- `screens/response/PlaybookScreen`

**Mobile:**
- `src/screens/response/ResponseActionScreen.tsx`
- `src/screens/response/ResponseApprovalScreen.tsx`
- `src/screens/response/EvidenceUploadScreen.tsx`

**Documentation:**
- `docs/technical/response.md`
- `docs/user/response_workflow.md`
- `docs/user/response_playbooks.md`

#### Acceptance Criteria
- [ ] Maker cannot approve their own ResponseAction (SoD test — blocked at both service and API layer)
- [ ] Signal closure updates signal status to `CLOSED` via state machine
- [ ] Evidence upload generates pre-signed Azure Blob URL; file stored securely
- [ ] Complaint SLA is 5 business days (verified by test with mocked date)
- [ ] Close-the-loop notification dispatched on signal closure (integration test with mocked notification service)
- [ ] Test coverage ≥80% on `response`

---

### Sprint S-09 — Reporting & Indicators (Weeks 19–20)

**Objective:** 13 BIIM indicators, dashboards, async report generation, data exports.

#### Deliverables

**`reporting` app:**
- All models: `IndicatorFormula`, `IndicatorResult`, `Report`, `Dashboard`, `ExportJob`
- `IndicatorComputationService` (all 13 formulae)
- `DashboardCacheService` (15-minute refresh; stakeholder view)
- `ReportGenerationService` (PDF via WeasyPrint; XLSX via openpyxl)
- `ExportService` (sync ≤5,000; async beyond)
- `GeographicDataService`
- SVC-BG-002: weekly indicator computation Celery task
- SVC-BG-003: async report generation Celery task
- SVC-BG-008: bulk export Celery task
- All reporting API endpoints
- `scripts/seed_indicator_formulae.py` — seeds all 13 BIIM formulae
- Tests: `tests/unit/reporting/`, `tests/api/reporting/`, `tests/load/reporting/`

**Web SPA:**
- `screens/dashboard/NationalDashboardScreen`
- `screens/dashboard/TrendsScreen`
- `screens/dashboard/GeographicMapScreen`
- `screens/dashboard/StakeholderDashboardScreen`
- `screens/dashboard/AIAssistantPanel` (wired to `ai_pipeline`)
- `screens/reporting/ReportGenerationScreen`
- `screens/reporting/IndicatorScreen`
- `screens/reporting/SLAReportScreen`
- `screens/reporting/ExportScreen`

**Mobile:**
- `src/screens/dashboard/DashboardScreen.tsx` (KPI cards + sparklines)

**Documentation:**
- `docs/technical/reporting.md`
- `docs/user/dashboards.md`
- `docs/user/reports.md`
- `docs/user/biim_indicators.md`

#### Acceptance Criteria
- [ ] All 13 BIIM indicator formulae produce correct results verified against known test datasets
- [ ] Weekly indicator batch completes in ≤10 minutes for a dataset of 100,000 signals (load test)
- [ ] Insight report PDF generated in ≤3 minutes for 10,000 signals
- [ ] Dashboard loads ≤5s from pre-aggregated cache (load test)
- [ ] Stakeholder dashboard is read-only (security test — no write operations possible)
- [ ] Data export ≤5,000 records synchronous; >5,000 records queued and polled
- [ ] Test coverage ≥80% on `reporting`

---

### Sprint S-10 — Documents & Media Scanner (Weeks 21–22)

**Objective:** Document management and media monitoring.

#### Deliverables

**`documents` app:**
- All models; all services; all API endpoints
- PostgreSQL `tsvector` full-text search index
- Pre-signed Azure Blob URL generation
- Tests: `tests/unit/documents/`, `tests/api/documents/`, `tests/security/documents/`

**`media_scanner` app:**
- All models; all services; all API endpoints
- SVC-BG-007: scheduled scan Celery task
- SSRF prevention in `MonitoringSource` URL validation
- Rate-limit handler for 403/429 (WF-EX-002)
- Feature toggle: `SOCIAL_MEDIA_SCANNER_ENABLED` — default `false` (Phase 1.5)
- Tests: `tests/unit/media_scanner/`, `tests/api/media_scanner/`, `tests/security/media_scanner/`

**Web SPA:**
- `screens/documents/DocumentListScreen`
- `screens/documents/DocumentUploadScreen`
- `screens/media/SourceConfigScreen`
- `screens/media/ScanJobsScreen`
- `screens/media/ScanResultDetailScreen`

**Documentation:**
- `docs/technical/documents.md`, `docs/technical/media_scanner.md`
- `docs/user/document_management.md`, `docs/user/media_monitoring.md`

#### Acceptance Criteria
- [ ] Document upload stores file in Azure Blob; pre-signed download URL works and expires
- [ ] Document full-text search returns results in ≤1s for 10,000 documents
- [ ] SSRF: `MonitoringSource` with internal IP address (10.x.x.x, 192.168.x.x) is rejected at validation
- [ ] Rate-limit handler: mocked 429 response → scan job marked degraded; no crash; retry next cycle
- [ ] Test coverage ≥80% on `documents`, `media_scanner`

---

### Sprint S-11 — Integrations (Weeks 23–24)

**Objective:** BIIM-CAP daily sync, DHIS2 scaffolding, API token lifecycle.

#### Deliverables

**`integrations` app:**
- All models; all services; all API endpoints
- `BIIMCAPSyncService` — anonymisation pipeline verified (no individual records, no PII)
- `DHIS2OrgUnitImportService` — DHIS2 import wizard (mocked DHIS2 API for local dev)
- `DHIS2IndicatorPushService` — deployed but returns `503` until ADL-029 resolved
- `APITokenService` — hash-only storage verified (bcrypt); no plaintext ever persisted
- SVC-BG-004: daily BIIM-CAP sync Celery task
- IP whitelist enforcement at APIM (test with mock APIM client)
- Feature toggle: `DHIS2_PUSH_ENABLED` — default `false` (blocked)
- Tests: `tests/unit/integrations/`, `tests/api/integrations/`, `tests/security/integrations/`, `tests/load/integrations/`

**Web SPA:**
- `screens/admin/IntegrationStatusScreen`
- `screens/admin/TokenManagementScreen`
- `screens/admin/DHIS2ConfigScreen`
- `screens/admin/DHIS2OrgUnitImportScreen`

**Documentation:**
- `docs/technical/integrations.md`
- `docs/admin/biimcap_integration.md`
- `docs/admin/dhis2_integration.md`
- `docs/admin/api_token_management.md`

#### Acceptance Criteria
- [ ] BIIM-CAP sync output contains zero individual signal records (verified by data inspection test)
- [ ] BIIM-CAP sync output contains zero PII fields (verified by field-level inspection test)
- [ ] API token: plaintext never stored in DB — only bcrypt hash present after creation
- [ ] Token revoked → subsequent API call with same token returns 401
- [ ] DHIS2 push endpoint returns 503 with clear message when `DHIS2_PUSH_ENABLED=false`
- [ ] BIIM-CAP sync completes ≤5 min for 500,000 aggregated records (load test)
- [ ] Test coverage ≥80% on `integrations`

---

### Sprint S-12 — Notifications & Backup (Weeks 25–26)

**Objective:** Full notification dispatch and automated backup pipeline.

#### Deliverables

**`notifications` app:**
- All models; all services; all API endpoints
- `NotificationDispatchService` — all 10 event types routed
- `EmailService` — Azure Communication Services SDK
- `SMSService` — Africa's Talking (feature-toggled; stub for MVP)
- `PushNotificationService` — Expo push tokens
- `TemplateRenderingService` — all 6 AU languages; RTL Arabic
- Service Bus consumer for `notification-dispatch` topic
- Tests: `tests/unit/notifications/`, `tests/integration/notifications/`

**`backup` app:**
- All models; all services; all API endpoints
- SVC-BG-006: daily backup Celery task (02:00 UTC)
- Encrypted backup upload to Azure Backup Vault
- `BackupValidationService` — checksum verification
- SVC-BG-005: nightly audit WORM export (01:00 UTC)
- Tests: `tests/unit/backup/`, `tests/security/backup/`

**Web SPA:**
- `screens/admin/BackupScreen`
- `screens/admin/ConfigBackupScreen`
- `screens/profile/NotificationPreferencesScreen`

**Mobile:**
- `src/screens/profile/NotificationPreferencesScreen.tsx`

**Documentation:**
- `docs/technical/notifications.md`, `docs/technical/backup.md`
- `docs/admin/notifications.md`, `docs/admin/backup_recovery.md`
- `docs/user/notification_preferences.md`

#### Acceptance Criteria
- [ ] SLA breach event → email dispatched within 60 seconds (integration test)
- [ ] Notification templates render correctly in all 6 AU languages
- [ ] Daily backup job runs, encrypts output, validates checksum, records in `BackupRecord`
- [ ] Backup encryption verified: encrypted file differs from plaintext and cannot be opened without key
- [ ] Nightly WORM export produces correct JSONL file; `archived=true` set on exported records
- [ ] Test coverage ≥80% on `notifications`, `backup`

---

### Sprint S-13 — Hardening (Weeks 27–28)

**Objective:** Full test suite pass, load tests, security audit, E2E Playwright tests.

#### Deliverables

- Complete Playwright E2E suite:
  - `tests/e2e/users/test_user_management.py`
  - `tests/e2e/signals/test_signal_submission.py`
  - `tests/e2e/triage/test_triage_workflow.py`
  - `tests/e2e/response/test_response_workflow.py`
  - `tests/e2e/reporting/test_dashboard.py`
  - `tests/e2e/forms/test_form_builder.py`

- Complete load test suite:
  - `tests/load/signals/test_concurrent_submissions.py` (500 concurrent)
  - `tests/load/triage/test_queue_pagination.py` (10,000 signals ≤3s)
  - `tests/load/reporting/test_dashboard_cache.py` (≤5s)
  - `tests/load/reporting/test_report_generation_time.py` (≤3 min)
  - `tests/load/reporting/test_indicator_batch_time.py` (≤10 min)
  - `tests/load/integrations/test_sync_performance.py` (≤5 min / 500k records)
  - `tests/load/ai_pipeline/test_ai_assistant_latency.py` (≤10s)

- Security audit checklist:
  - OWASP Top 10 review against all endpoints
  - RBAC boundary tests for all 10 actors
  - PII leakage tests across all data outputs
  - Audit log completeness verification (all 15 apps)
  - SoD enforcement verification (all 10 SoD controls)

- Coverage report: ≥80% confirmed across all 15 apps
- All `BLOCKED` features confirmed feature-toggled off with clear operator messages
- All OpenAPI schema published and valid

#### Acceptance Criteria
- [ ] All Playwright E2E tests pass
- [ ] All load tests meet NFR performance targets
- [ ] Coverage ≥80% on all 15 Django apps
- [ ] Zero Critical/High CVEs in Trivy scan
- [ ] OWASP Top 10 — no untreated findings
- [ ] All blocked features return clear 503/toggle-off messages

---

### Sprint S-14 — Pre-Production (Weeks 29–30)

**Objective:** Staging deployment, DAST, documentation sign-off, penetration test preparation.

#### Deliverables

- Terraform IaC complete for all Azure resources (per `nims-platform-iac` repository)
- Staging deployment pipeline (Stage 5 in DevSecOps architecture) validated
- Conditional Access policy testing with Entra ID guest user (SOI-004)
- DAST scan on staging environment
- All documentation reviewed and signed off:
  - Technical documentation complete for all 15 apps
  - Developer guide complete
  - Admin guide complete
  - User guide complete
- Penetration test scoping document prepared (for external tester)
- Security findings from staging DAST — all Critical/High resolved

#### Acceptance Criteria
- [ ] Terraform `apply` produces clean Azure environment with all required resources
- [ ] Staging deployment passes all Stage 5 pipeline gates
- [ ] DAST — no Critical/High findings unresolved
- [ ] All documentation published to `docs/` folder with version tags
- [ ] Production deployment checklist signed off by: Africa CDC IT + Country SYS-ADM

---

## 5. Sprint Dependency Graph

```
S-00 (Foundation)
  └──► S-01 (Identity + Config)
         └──► S-02 (Auth Frontend + Mobile)
                └──► S-03 (Forms + Signal Backbone)
                       ├──► S-04 (Signal Collection Frontend)
                       ├──► S-05 (Inbound Channels)
                       └──► S-06 (AI Pipeline)
                              └──► S-07 (Triage)
                                     └──► S-08 (Response)
                                            ├──► S-09 (Reporting)
                                            ├──► S-10 (Docs + Media Scanner)
                                            └──► S-11 (Integrations)
                                                    └──► S-12 (Notifications + Backup)
                                                           └──► S-13 (Hardening)
                                                                  └──► S-14 (Pre-Production)
```

---

## 6. Documentation Delivery Schedule

| Documentation | Delivered Sprint |
|---|---|
| `docs/technical/` — all 15 apps | Same sprint as app code |
| `docs/developer/` — setup, architecture, contributing | S-00 |
| `docs/admin/` — all admin guides | Same sprint as relevant feature |
| `docs/user/` — all user guides | Same sprint as relevant feature |
| API reference (auto-generated OpenAPI) | S-00 (scaffold); updated per sprint |
| `docs/user/biim_indicators.md` | S-09 |
| Full documentation review | S-14 |

---

## 7. Blocked Feature Activation Schedule

These features are implemented and feature-toggled off. They activate when blockers are resolved:

| Feature | Toggle | Activates When |
|---|---|---|
| WhatsApp/SMS ingestion | `WHATSAPP_ENABLED`, `SMS_ENABLED` | Africa's Talking + WhatsApp credentials obtained (ADL-030) |
| DHIS2 indicator push | `DHIS2_PUSH_ENABLED` | DHIS2 indicator mapping completed (ADL-029) |
| Social media scanning | `SOCIAL_MEDIA_SCANNER_ENABLED` | Platform API credentials obtained (OQ-015) — Phase 1.5 |
| AI pipeline | `AI_PIPELINE_ENABLED` | PII NER model validated for all 6 languages (SOI-003) |

---

*Next: BIIM-P1-03 Build Order*

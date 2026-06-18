# BIIM NIMS — Build Order

**Document ID:** BIIM-P1-03  
**Phase:** Phase 1 — Solution-to-Code Mapping  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_P0_02_Bounded_Context_Map.md
- BIIM_P0_03_Django_App_Catalog.md
- BIIM_P1_02_Coding_Roadmap.md

---

## 1. Purpose

This document defines the exact build order for every code artifact in NIMS: the sequence in which Django apps, models, services, API endpoints, React Native features, and test suites must be built. It is the day-to-day reference for development sequencing within each sprint.

---

## 2. Build Order Principles

1. **Infrastructure before application.** Docker, CI/CD, and project scaffolding must exist before any application code.
2. **Audit app before all others.** `audit` is a dependency of every other app; it must be fully initialised first.
3. **Models before services.** Within an app, define and migrate models before writing service logic.
4. **Services before views.** Views are thin; they delegate to services. Services must be testable independently of views.
5. **Backend endpoint before frontend screen.** Frontend is built against a working, tested API.
6. **Tests alongside code.** Every service class has a unit test file written before or during implementation (test-first where practical).
7. **Migrations after every model change.** Never leave unmigrated model changes; CI enforces this.
8. **Documentation on completion.** Technical documentation updated as the last step of each artifact build.

---

## 3. Django App Build Sequence

### Level 0 — Infrastructure (no app dependencies)

```
1. Project scaffold (config/, pyproject.toml, manage.py, .env.example)
2. Docker (Dockerfile, docker-compose.yml, docker-compose.test.yml)
3. CI/CD (GitHub Actions: PR validation, build+scan, deploy pipelines)
4. settings/ (base, development, staging, production)
5. common/ utilities (exceptions, pagination, permissions, renderers, validators, mixins)
6. Database connection (PostgreSQL) + Redis connection + Celery + Service Bus config
7. drf-spectacular OpenAPI setup
8. pytest + pytest-cov + pytest-django setup
9. React Native project (Expo bare, TypeScript, navigation shell, WatermelonDB schema)
```

### Level 1 — Shared Foundation (no domain dependencies)

```
10. apps/audit/
    10a. AuditEvent model + migration
    10b. DB trigger: BEFORE UPDATE/DELETE → raise exception
    10c. PIIDeletionRequest model + migration
    10d. AuditService.record()
    10e. AuditQueryService.query() + AuditExportService.export()
    10f. WORMExportService (Celery task stub)
    10g. Audit API viewsets + URLs
    10h. tests/unit/audit/ + tests/security/audit/test_audit_immutability.py

11. apps/users/
    11a. User model (custom AbstractBaseUser) + migration
    11b. Role + Permission models + migration
    11c. OrgProfile model + migration
    11d. GovernanceAcceptance model + migration
    11e. MFACredential model + migration
    11f. UserSession model + migration
    11g. AuthService (JWT, OIDC stub, session management)
    11h. MFAService (TOTP enrollment + verification)
    11i. UserService (CRUD, deactivate, bulk import)
    11j. RBACService (assign, revoke, check permissions)
    11k. GovernanceService (acceptance recording, version check)
    11l. Permission classes in common/permissions.py
    11m. User/Auth/MFA/Role/Governance API viewsets + URLs
    11n. tests/unit/users/ + tests/api/users/ + tests/security/users/

12. apps/config_mgmt/
    12a. SystemSetting model + migration
    12b. ReferenceList + ReferenceItem models + migration
    12c. NotificationTemplate model + migration
    12d. SLAThreshold model + migration
    12e. FeatureToggle model + migration
    12f. BrandingProfile model + migration
    12g. ConfigService + ReferenceDataService + FeatureToggleService
    12h. Config API viewsets + URLs
    12i. scripts/seed_reference_data.py
    12j. tests/unit/config/ + tests/api/config/
```

### Level 2 — Core Domain Foundation

```
13. apps/forms/
    13a. Form model + migration
    13b. FormVersion model + migration
    13c. FormAssignment model + migration
    13d. FormBuilderService (create, version, publish, archive)
    13e. FormDistributionService (assign, get assigned forms)
    13f. FormImportService (import from form bank JSON)
    13g. Form API viewsets + URLs
    13h. scripts/form_bank/ (Africa CDC starter forms JSON)
    13i. tests/unit/forms/ + tests/api/forms/

14. apps/signals/
    14a. Signal model + migration (content fields immutable)
    14b. DB constraint: content fields immutable after INSERT
    14c. SignalNote model + migration
    14d. SignalAttachment model + migration
    14e. SignalDuplicate model + migration
    14f. OfflineDraft model + migration
    14g. SignalStateMachine (all states + transition validation)
    14h. SignalIngestionService
    14i. SignalSearchService (full-text + filter)
    14j. DeduplicationService
    14k. OfflineSyncService
    14l. SignalExportService (sync + async)
    14m. Azure Blob pre-signed URL utility in common/
    14n. Signal API viewsets + URLs
    14o. tests/unit/signals/ + tests/api/signals/ + tests/security/signals/
```

### Level 3 — Channel Adapters

```
15. apps/channels/
    15a. InboundMessage model + migration
    15b. ChannelSession entity (Redis-backed, not PostgreSQL)
    15c. ChannelAcknowledgement model + migration
    15d. SenderHashingService (SHA-256 hash on intake)
    15e. WhatsAppAdapterService (HMAC validation, 5-step menu state machine)
    15f. SMSAdapterService (Africa's Talking)
    15g. IVRAdapterService (IP whitelist)
    15h. AnonymousSubmissionService (CAPTCHA)
    15i. ChannelAcknowledgementService
    15j. Webhook + anonymous submission API views + URLs
    15k. Feature toggles: WHATSAPP_ENABLED, SMS_ENABLED
    15l. tests/unit/channels/ + tests/security/channels/ + tests/integration/channels/
```

### Level 4 — AI Pipeline

```
16. apps/ai_pipeline/
    16a. AICallLog model + migration
    16b. PIIScrubberLog model + migration
    16c. AIAssistantSession model + migration
    16d. PIIScrubberService (NER-based; all 6 AU languages)
    16e. SentimentClassificationService
    16f. TopicClusteringService
    16g. TranslationService
    16h. MisinformationFlaggingService
    16i. AIAssistantService
    16j. AIGracefulDegradationService
    16k. AICallLogService
    16l. Azure AI Foundry client (Managed Identity; dev: API key)
    16m. AI Pipeline API viewsets + URLs
    16n. Feature toggle: AI_PIPELINE_ENABLED
    16o. tests/unit/ai_pipeline/ + tests/security/ai_pipeline/
```

### Level 5 — Triage

```
17. apps/triage/
    17a. TriageRecord model + migration
    17b. EscalationRecord model + migration
    17c. ClarificationRequest model + migration
    17d. TriageQueueService
    17e. TriageDecisionService (integrates with ai_pipeline for suggestions)
    17f. SLAClockService (deadline computation, breach detection)
    17g. EscalationService
    17h. SignalMergeService
    17i. SVC-BG-001: SLA monitor Celery task (every 5 min)
    17j. Triage API viewsets + URLs
    17k. tests/unit/triage/ + tests/api/triage/ + tests/integration/triage/
    17l. tests/load/triage/test_queue_pagination.py
```

### Level 6 — Response

```
18. apps/response/
    18a. ResponseAction model + migration
    18b. ResponseEvidence model + migration
    18c. ResponsePlaybook model + migration
    18d. Complaint model + migration
    18e. ResponseActionService (create, approve, reject, close)
    18f. SoDEnforcementService (maker-checker; raises error on self-approval)
    18g. EvidenceUploadService (Azure Blob)
    18h. PlaybookService
    18i. ComplaintService
    18j. Response API viewsets + URLs
    18k. tests/unit/response/ + tests/api/response/ + tests/security/response/ + tests/integration/response/
```

### Level 7 — Reporting

```
19. apps/reporting/
    19a. IndicatorFormula model + migration
    19b. IndicatorResult model + migration
    19c. Report model + migration
    19d. Dashboard model + migration
    19e. ExportJob model + migration
    19f. IndicatorComputationService (all 13 formulae)
    19g. DashboardCacheService (Redis; 15-min refresh)
    19h. ReportGenerationService (WeasyPrint PDF + openpyxl XLSX)
    19i. ExportService (sync + async)
    19j. GeographicDataService
    19k. SVC-BG-002: weekly indicator computation Celery task
    19l. SVC-BG-003: async report generation Celery task
    19m. SVC-BG-008: bulk export Celery task
    19n. Reporting API viewsets + URLs
    19o. scripts/seed_indicator_formulae.py
    19p. tests/unit/reporting/ + tests/api/reporting/ + tests/load/reporting/
```

### Level 8 — Documents + Media Scanner

```
20. apps/documents/
    20a. Document + DocumentVersion models + migration
    20b. PostgreSQL tsvector index on title + description
    20c. DocumentStorageService + DocumentAccessService + DocumentSearchService + DocumentExpiryService
    20d. Document API viewsets + URLs
    20e. tests/unit/documents/ + tests/api/documents/ + tests/security/documents/

21. apps/media_scanner/
    21a. MonitoringSource + KeywordGroup + MediaScanJob + MediaScanResult + ScanResultOverride models + migration
    21b. ScanOrchestrationService
    21c. NewsScraperService (HTTP/RSS; SSRF prevention)
    21d. ScanResultClassificationService (calls ai_pipeline)
    21e. ScanResultPromotionService (promotes to signals)
    21f. RateLimitHandler (WF-EX-002)
    21g. SVC-BG-007: scheduled scan Celery task
    21h. Media scanner API viewsets + URLs
    21i. Feature toggle: SOCIAL_MEDIA_SCANNER_ENABLED
    21j. tests/unit/media_scanner/ + tests/api/media_scanner/ + tests/security/media_scanner/
```

### Level 9 — Integrations

```
22. apps/integrations/
    22a. APIToken model + migration (bcrypt hash; plaintext never stored)
    22b. DHISConfig model + migration
    22c. BIIMCAPConfig model + migration
    22d. IntegrationSyncLog model + migration
    22e. OrgUnit model + migration (self-referencing parent)
    22f. APITokenService (create → hash, revoke, rotate, validate)
    22g. BIIMCAPSyncService (anonymisation pipeline)
    22h. DHIS2OrgUnitImportService (import wizard)
    22i. DHIS2IndicatorPushService (deployed; blocked at runtime by toggle)
    22j. IPWhitelistService
    22k. SVC-BG-004: daily BIIM-CAP sync Celery task
    22l. Integration API viewsets + URLs
    22m. BIIM-CAP outbound API endpoint (token + IP auth)
    22n. Feature toggle: DHIS2_PUSH_ENABLED
    22o. tests/unit/integrations/ + tests/api/integrations/ + tests/security/integrations/ + tests/load/integrations/
```

### Level 10 — Notifications + Backup

```
23. apps/notifications/
    23a. NotificationLog model + migration
    23b. UserNotificationPreference model + migration
    23c. TemplateRenderingService (Jinja2; all 6 AU languages + RTL Arabic)
    23d. EmailService (Azure Communication Services)
    23e. SMSService (Africa's Talking; feature-toggled)
    23f. PushNotificationService (Expo push tokens)
    23g. NotificationDispatchService (Service Bus consumer; all 10 event types)
    23h. NotificationPreferenceService
    23i. Service Bus consumer worker for notification-dispatch topic
    23j. Notification API viewsets + URLs
    23k. tests/unit/notifications/ + tests/integration/notifications/

24. apps/backup/
    24a. BackupRecord model + migration
    24b. PostgreSQLBackupService (pg_dump + AES-256 encryption)
    24c. BlobBackupService
    24d. BackupValidationService (SHA-256 checksum)
    24e. ConfigExportService + ConfigImportService
    24f. BackupSchedulerService (Celery beat; 02:00 UTC)
    24g. SVC-BG-005: nightly audit WORM export (Celery beat; 01:00 UTC)
    24h. Backup API viewsets + URLs
    24i. tests/unit/backup/ + tests/security/backup/
```

---

## 4. React Native Build Sequence

React Native features are built after the corresponding backend sprint completes.

```
RN-01. Project scaffold + navigation shell (S-00)
       AppNavigator, AuthStack stubs, MainStack stubs
       WatermelonDB schema, i18next setup (all 6 languages)

RN-02. Auth screens (after S-01 backend)
       LoginScreen, MFASetupScreen, MFAVerifyScreen, GovernanceAcceptanceScreen
       expo-secure-store JWT storage, TOTP, RTL verification

RN-03. Signal submission (after S-03 backend)
       FormsListScreen (WatermelonDB sync)
       DynamicFormRenderer (all 18 field types)
       SignalSubmissionScreen, OfflineDraftScreen, DraftDetailScreen
       StorageStatusScreen (WF-EX-001)
       Offline sync service, NetInfo listener, storage monitor

RN-04. Signal list + detail (after S-03 backend)
       SignalListScreen (paginated, filter, search)
       SignalDetailScreen (tabbed)

RN-05. Triage mobile (after S-07 backend)
       TriageQueueScreen (SLA countdown)
       TriageDecisionScreen (AI suggestion + override)

RN-06. Response mobile (after S-08 backend)
       ResponseActionScreen
       ResponseApprovalScreen
       EvidenceUploadScreen

RN-07. Dashboard mobile (after S-09 backend)
       DashboardScreen (KPI cards + sparklines)

RN-08. Profile + notifications (after S-12 backend)
       ProfileScreen
       NotificationPreferencesScreen
       Push notification hooks (useNotifications.ts)
```

---

## 5. Test Build Sequence

Tests are written concurrently with their target code. The following sequence defines the minimum order:

```
T-01. Unit tests for each service class (written during service implementation)
T-02. API tests for each viewset (written during viewset implementation)
T-03. Security tests per module:
      T-03a. JWT tamper + MFA bypass (S-01)
      T-03b. Signal immutability (S-03)
      T-03c. WhatsApp HMAC, sender hash (S-05)
      T-03d. PII bypass prevention + all-6-languages (S-06)
      T-03e. SoD self-approval block (S-08)
      T-03f. Audit immutability (S-01)
      T-03g. API token hash-only + BIIM-CAP no-PII (S-11)
      T-03h. Document RBAC + pre-signed URL expiry (S-10)
      T-03i. SSRF prevention (S-10)
T-04. Integration tests per cross-app workflow (written during the later sprint of each pair)
T-05. Load tests (S-13):
      T-05a. 500 concurrent submissions
      T-05b. 10,000 signal list ≤3s
      T-05c. Dashboard cache ≤5s
      T-05d. Report generation ≤3 min
      T-05e. Indicator batch ≤10 min
      T-05f. BIIM-CAP sync ≤5 min / 500k records
      T-05g. AI assistant ≤10s
T-06. E2E Playwright tests (S-13):
      T-06a. Login + MFA enrollment
      T-06b. Signal submission (web + mobile)
      T-06c. Full triage workflow
      T-06d. Response workflow (create → approve → close)
      T-06e. KPI dashboard
      T-06f. Form builder (create → publish → assign)
```

---

## 6. Migration Build Order

Migrations must be created and committed in this order. No migration may reference a model from an app that hasn't been migrated yet.

```
Migration batch 1 (S-01):
  audit 0001_initial
  users 0001_initial
  config_mgmt 0001_initial

Migration batch 2 (S-03):
  forms 0001_initial
  signals 0001_initial → signals 0002_add_immutability_constraint

Migration batch 3 (S-05):
  channels 0001_initial

Migration batch 4 (S-06):
  ai_pipeline 0001_initial

Migration batch 5 (S-07):
  triage 0001_initial

Migration batch 6 (S-08):
  response 0001_initial

Migration batch 7 (S-09):
  reporting 0001_initial

Migration batch 8 (S-10):
  documents 0001_initial
  media_scanner 0001_initial

Migration batch 9 (S-11):
  integrations 0001_initial

Migration batch 10 (S-12):
  notifications 0001_initial
  backup 0001_initial
```

CI enforces: `python manage.py migrate --check` passes on every PR. Unmigrated model changes fail the PR gate.

---

## 7. Dependency Matrix

The following matrix shows which apps depend on which others. An arrow A → B means "A depends on B" (B must be built first).

| App | Depends On |
|---|---|
| `audit` | _(none — foundation)_ |
| `users` | `audit` |
| `config_mgmt` | `audit`, `users` |
| `forms` | `audit`, `users`, `config_mgmt` |
| `signals` | `audit`, `users`, `config_mgmt`, `forms` |
| `channels` | `audit`, `users`, `config_mgmt`, `signals` |
| `ai_pipeline` | `audit`, `users`, `config_mgmt` |
| `triage` | `audit`, `users`, `config_mgmt`, `signals`, `ai_pipeline` |
| `response` | `audit`, `users`, `config_mgmt`, `signals`, `triage` |
| `reporting` | `audit`, `users`, `config_mgmt`, `signals`, `triage`, `response`, `ai_pipeline` |
| `documents` | `audit`, `users` |
| `media_scanner` | `audit`, `users`, `config_mgmt`, `signals`, `ai_pipeline` |
| `integrations` | `audit`, `users`, `config_mgmt`, `reporting` |
| `notifications` | `audit`, `users`, `config_mgmt` |
| `backup` | `audit`, `config_mgmt` |

---

## 8. Critical Path

The critical path through the build — the sequence of dependencies that determines the earliest possible completion date:

```
Project Scaffold (S-00, 2 weeks)
  → audit + users + config_mgmt (S-01, 2 weeks)
    → forms + signals (S-03, 2 weeks)
      → ai_pipeline (S-06, 2 weeks)
        → triage (S-07, 2 weeks)
          → response (S-08, 2 weeks)
            → reporting (S-09, 2 weeks)
              → integrations (S-11, 2 weeks)
                → notifications + backup (S-12, 2 weeks)
                  → hardening (S-13, 2 weeks)
                    → pre-production (S-14, 2 weeks)

Critical path: 20 weeks to a deployable system
Total roadmap: 30 weeks (with parallel tracks for frontend, channels, docs, media scanner)
```

---

## 9. Parallel Tracks

These tracks run in parallel with the critical path and do not block it:

| Track | Sprints | Depends On |
|---|---|---|
| Auth Frontend + Mobile Shell | S-02 | S-01 |
| Signal Collection Frontend | S-04 | S-03 |
| Inbound Channels | S-05 | S-03 |
| Documents | S-10 (parallel with integrations) | S-01 |
| Media Scanner | S-10 (parallel with integrations) | S-06 (ai_pipeline) |
| Mobile: Triage + Response + Dashboard | RN-05, RN-06, RN-07 | Respective backend sprints |

---

## 10. Go/No-Go Gates

Before proceeding from each sprint, the following gates must pass:

| Gate | Condition |
|---|---|
| Exit S-00 | Docker starts clean; CI pipeline green; coverage baseline set |
| Exit S-01 | Auth end-to-end working; audit immutability verified; coverage ≥80% |
| Exit S-03 | Signal immutability verified; offline sync API working; coverage ≥80% |
| Exit S-06 | PII scrubber blocks AI call on failure; graceful degradation verified; coverage ≥80% |
| Exit S-07 | SLA clock accurate; district scope RBAC enforced; coverage ≥80% |
| Exit S-08 | SoD self-approval blocked at service + API layer; signal closure working; coverage ≥80% |
| Exit S-09 | All 13 indicator formulas produce correct values; dashboard ≤5s; coverage ≥80% |
| Exit S-11 | BIIM-CAP sync contains zero PII; API token hash-only verified; coverage ≥80% |
| Exit S-13 | All load tests pass NFR targets; all E2E Playwright tests pass; coverage ≥80% all apps; zero Critical CVEs |
| Exit S-14 | Staging deployment clean; DAST no Critical/High; all documentation signed off |

---

*Phase 1 complete. Proceed to Phase 2 — Backend Foundation.*

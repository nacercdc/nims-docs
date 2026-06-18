# BIIM NIMS — Django App Catalog

**Document ID:** BIIM-P0-03  
**Phase:** Phase 0 — Domain Modeling and Implementation Architecture  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_P0_01_Domain_Architecture.md
- BIIM_P0_02_Bounded_Context_Map.md
- BIIM_AAS_Application_Architecture_Spec.docx

---

## 1. Purpose

This document defines the exact set of Django applications that will be created for NIMS, derived from the bounded contexts in BIIM-P0-02. It specifies the app name, Python module path, key models, key service classes, and their role in the overall Django project.

**Derivation rule:** One bounded context = one Django application. Apps are never derived from screens, menus, or reports.

---

## 2. Project Structure

```
nims-backend/
├── config/                          # Django project configuration
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   ├── staging.py
│   │   └── production.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── apps/
│   ├── users/                       # BC-001 Identity & Access
│   ├── config_mgmt/                 # BC-002 System Configuration
│   ├── forms/                       # BC-003 Form Management
│   ├── signals/                     # BC-004 Signal Collection
│   ├── channels/                    # BC-005 Inbound Channel Adapters
│   ├── media_scanner/               # BC-006 Media Scanner
│   ├── triage/                      # BC-007 Triage & Classification
│   ├── ai_pipeline/                 # BC-008 AI Pipeline
│   ├── response/                    # BC-009 Response Management
│   ├── reporting/                   # BC-010 Reporting & Indicators
│   ├── documents/                   # BC-011 Document Management
│   ├── integrations/                # BC-012 Integration Services
│   ├── audit/                       # BC-013 Audit & Compliance
│   ├── notifications/               # BC-014 Notification Service
│   └── backup/                      # BC-015 Backup & Recovery
├── common/                          # Shared utilities (no domain logic)
│   ├── exceptions.py
│   ├── pagination.py
│   ├── permissions.py
│   ├── renderers.py
│   ├── validators.py
│   └── mixins.py
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── api/
│   ├── security/
│   ├── load/
│   └── e2e/                         # Playwright tests
├── requirements/
│   ├── base.txt
│   ├── development.txt
│   ├── production.txt
│   └── test.txt
├── scripts/
│   ├── entrypoint.sh
│   ├── seed_reference_data.py
│   └── seed_indicator_formulae.py
├── docs/                            # Technical documentation (kept in sync with code)
├── Dockerfile
├── docker-compose.yml
├── docker-compose.test.yml
├── .env.example
├── manage.py
└── pyproject.toml
```

**Note on naming:** The `config` name is reserved by Django project conventions, so the System Configuration app is named `config_mgmt`.

---

## 3. Django App Specifications

---

### APP-001 — `users`

**Bounded Context:** BC-001 Identity & Access  
**Python path:** `apps.users`  
**Django label:** `users`  
**Priority:** MVP | Critical (all other apps depend on this)

#### Purpose
Single source of truth for user identity, authentication, RBAC, MFA, session management, and governance document acceptance.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `User` | ✅ | Extends `AbstractBaseUser`; email as username; roles M2M |
| `Role` | — | Named role with permission set |
| `OrgProfile` | ✅ | Country organisation profile |
| `GovernanceAcceptance` | — | DSA and policy acceptance records |
| `MFACredential` | — | TOTP/OTP credential; encrypted |
| `UserSession` | — | JWT jti tracking; revocation |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `UserService` | User lifecycle: create, deactivate, suspend, bulk import |
| `AuthService` | JWT issuance, validation, refresh, revocation |
| `MFAService` | TOTP/OTP enrollment and verification |
| `RBACService` | Permission resolution; role assignment approval |
| `GovernanceService` | Document acceptance recording and version checking |

#### Key Views / ViewSets
`UserViewSet`, `AuthViewSet`, `MFAViewSet`, `RoleViewSet`, `GovernanceViewSet`, `OrgProfileView`

#### Test Requirements
- Unit: `UserService`, `MFAService`, `RBACService`, `GovernanceService`
- Integration: Entra ID OIDC flow (mocked)
- API: All endpoints with each role; 401/403 boundary tests
- Security: MFA bypass attempts; JWT tampering; role escalation attempts
- Playwright: Login flow, MFA enrollment, user management UI

#### Dependencies
- `django-auth-adfs` or `mozilla-django-oidc` (Entra ID OIDC)
- `djangorestframework-simplejwt` (JWT)
- `pyotp` (TOTP)
- `audit` app (AuditService — all state changes)

---

### APP-002 — `config_mgmt`

**Bounded Context:** BC-002 System Configuration  
**Python path:** `apps.config_mgmt`  
**Django label:** `config_mgmt`  
**Priority:** MVP | Critical

#### Purpose
Centralised management of system-wide configuration: branding, reference data, SLA thresholds, notification templates, feature toggles.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `SystemSetting` | — | Key-value store; encrypted for sensitive values |
| `ReferenceList` | ✅ | Named lists (disease categories, reporter types, etc.) |
| `ReferenceItem` | — | Code, multilingual label, sort order |
| `NotificationTemplate` | — | Per event type and language |
| `SLAThreshold` | — | Per risk level, hours, escalation roles |
| `FeatureToggle` | — | Key, enabled, notes |
| `BrandingProfile` | — | Logo URL, primary colour, country name |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `ConfigService` | Read/write system settings; cache management |
| `ReferenceDataService` | CRUD for reference lists and items |
| `FeatureToggleService` | Feature flag evaluation; toggle updates |

#### Test Requirements
- Unit: `ConfigService`, `ReferenceDataService`, `FeatureToggleService`
- API: Settings CRUD (admin-only access enforcement)
- Security: Ensure non-admin roles cannot modify configuration

---

### APP-003 — `forms`

**Bounded Context:** BC-003 Form Management  
**Python path:** `apps.forms`  
**Django label:** `forms`  
**Priority:** MVP | High

#### Purpose
No-code form builder. Provides form definitions consumed by the mobile app and web portal for signal collection.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `Form` | ✅ | Title, description, status, current_version FK |
| `FormVersion` | — | Version number, field definitions (JSONB), status, approved_by |
| `FormAssignment` | — | Form version, assigned to user/role/district, active date range |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `FormBuilderService` | Create, edit, version, approve, archive forms |
| `FormDistributionService` | Assign forms; compute available forms for a user |
| `FormImportService` | Import from Africa CDC starter form bank |

#### Test Requirements
- Unit: `FormBuilderService` (field validation, version immutability), `FormDistributionService`
- API: Form lifecycle (Draft → Pending Approval → Published → Archived); assignment
- Integration: Mobile offline form sync endpoint
- Security: Only authorised roles can publish/archive

---

### APP-004 — `signals`

**Bounded Context:** BC-004 Signal Collection  
**Python path:** `apps.signals` — **Note:** Django's built-in signals module is `django.db.models.signals`; this app is named `signals` at the app level but the Python package is `apps.signals` to avoid collision  
**Django label:** `nims_signals`  
**Priority:** MVP | Critical (central data domain)

#### Purpose
Central record-keeping for all infodemic signals. Owns the Signal aggregate and its lifecycle state machine.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `Signal` | ✅ | All content fields; immutable after first write; status state machine; form_version FK; district FK |
| `SignalNote` | — | Post-submission notes; not immutable |
| `SignalAttachment` | — | Azure Blob file reference |
| `SignalDuplicate` | — | Links duplicate signals |
| `OfflineDraft` | — | Mobile draft pending sync; device_id, submitted_by |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `SignalIngestionService` | Validate and persist new signals; enforce immutability |
| `SignalSearchService` | Full-text search, filtering, pagination |
| `DeduplicationService` | Detect potential duplicates on ingestion |
| `OfflineSyncService` | Process draft sync from mobile clients |
| `SignalExportService` | Bulk export (sync ≤5,000; async for larger) |
| `SignalStateMachine` | Enforce valid status transitions |

#### Test Requirements
- Unit: `SignalStateMachine` (all valid and invalid transitions), `DeduplicationService`, `SignalIngestionService` (immutability enforcement)
- API: Signal CRUD; anonymous submission; offline sync; bulk export
- Integration: Attachment upload to Azure Blob (mocked in test)
- Security: RBAC on signal access; district scope enforcement; immutability tamper test
- Load: 500 concurrent submissions; signal list with 10,000 records ≤3s
- Playwright: Signal submission flow (mobile and web)

---

### APP-005 — `channels`

**Bounded Context:** BC-005 Inbound Channel Adapters  
**Python path:** `apps.channels`  
**Django label:** `channels`  
**Priority:** MVP | High (Note: WhatsApp/SMS blocked on credentials ADL-030)

#### Purpose
Protocol adapters converting raw inbound messages (WhatsApp, SMS, IVR, anonymous web) into canonical Signal records.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `InboundMessage` | ✅ | Channel type, sender_hash (SHA-256), raw_payload (encrypted at rest), status |
| `ChannelAcknowledgement` | — | Record of automated reply |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `WhatsAppAdapterService` | Webhook validation (Meta HMAC), 5-step menu state machine (Redis session), normalise to Signal |
| `SMSAdapterService` | Africa's Talking webhook; normalise to Signal |
| `IVRAdapterService` | Call centre JSON webhook; IP whitelist validation |
| `AnonymousSubmissionService` | Public web form; CAPTCHA validation |
| `SenderHashingService` | SHA-256 hash of sender phone before persistence |
| `ChannelAcknowledgementService` | Send automated replies via correct gateway |

#### Test Requirements
- Unit: `SenderHashingService` (no plain-text leakage), `WhatsAppAdapterService` (HMAC validation, session state machine)
- API: Webhook endpoints with valid/invalid payloads; rate limiting
- Security: HMAC bypass attempts; payload injection; PII leakage tests
- Integration: End-to-end WhatsApp webhook → Signal creation (with mocked Meta API)

---

### APP-006 — `media_scanner`

**Bounded Context:** BC-006 Media Scanner  
**Python path:** `apps.media_scanner`  
**Django label:** `media_scanner`  
**Priority:** MVP | Medium (social media scanning deferred to Phase 1.5)

#### Purpose
Scheduled scanning of news and web sources for health-related content matching keyword watchlists.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `MonitoringSource` | ✅ | URL, source type, scan frequency, active |
| `KeywordGroup` | ✅ | Name, keywords (array), negative keywords, active |
| `MediaScanJob` | — | Trigger type, status, results count, timing |
| `MediaScanResult` | ✅ | Content snippet (≤500 chars), sentiment, topics, misinformation flag, model version; 90-day retention |
| `ScanResultOverride` | — | Manual PM override; audit trail |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `ScanOrchestrationService` | Schedule and execute scan jobs |
| `NewsScraperService` | HTTP/RSS scraping with rate-limit handling |
| `ScanResultClassificationService` | Pipe results through BC-008 AI Pipeline |
| `ScanResultPromotionService` | Convert MediaScanResult → Signal |
| `RateLimitHandler` | WF-EX-002: graceful degradation on 403/429 |

#### Test Requirements
- Unit: `RateLimitHandler` (WF-EX-002), `ScanResultClassificationService`, `NewsScraperService`
- API: Source CRUD, keyword group CRUD, manual scan trigger, result override
- Integration: Scan job → classification → promotion to signal
- Security: SSRF prevention in MonitoringSource URL validation

---

### APP-007 — `triage`

**Bounded Context:** BC-007 Triage & Classification  
**Python path:** `apps.triage`  
**Django label:** `triage`  
**Priority:** MVP | Critical

#### Purpose
Triage queue management, risk classification, SLA clock, and escalation workflow.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `TriageRecord` | ✅ | Signal FK, triage_by, risk_level, concern_category, assigned_to, sla_deadline, status |
| `EscalationRecord` | — | Escalated_by, escalated_to, reason, timestamp |
| `ClarificationRequest` | — | Question, response, resolved_at |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `TriageQueueService` | Paginated triage queue with filters |
| `TriageDecisionService` | Record triage outcome; update signal status |
| `SLAClockService` | Compute SLA deadline; detect breaches; emit events |
| `EscalationService` | Escalation workflow; notify NATL-RCCE on breach |
| `SignalMergeService` | Merge duplicate signals (updates state machine) |

#### Test Requirements
- Unit: `SLAClockService` (breach detection at exactly 48h, and configurable thresholds), `TriageDecisionService` (valid/invalid risk levels and categories)
- API: Full triage workflow; escalation; merge; SLA dashboard
- Integration: SLA breach → notification dispatch (via BC-014)
- Load: Triage queue with 10,000 signals ≤3s
- Security: District scope enforcement (District Officer cannot see outside their district)

---

### APP-008 — `ai_pipeline`

**Bounded Context:** BC-008 AI Pipeline  
**Python path:** `apps.ai_pipeline`  
**Django label:** `ai_pipeline`  
**Priority:** MVP | High (required for core signal analysis)

#### Purpose
Mandatory PII scrubbing gate and AI inference pipeline. All AI calls route through this app.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `AICallLog` | ✅ | Input_hash (SHA-256), model_version, call_type, confidence, result, override_flag; 7-year retention |
| `PIIScrubberLog` | — | Record reference, pii_found, fields_scrubbed, scrubber_version |
| `AIAssistantSession` | — | Session ID, user, conversation_history (scrubbed), TTL |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `PIIScrubberService` | NER-based scrubbing; blocks AI call if scrubbing fails; logs every run |
| `SentimentClassificationService` | Call Azure AI Foundry; return sentiment |
| `TopicClusteringService` | Call Azure AI Foundry; return topic clusters |
| `TranslationService` | Language detection + translation; 6 AU languages |
| `MisinformationFlaggingService` | Detect health misinformation |
| `AIAssistantService` | Conversational NL query against dashboard data |
| `AIGracefulDegradationService` | Handle AI provider unavailability; log and return null result |
| `AICallLogService` | Record every AI call with hash, model version, confidence |

#### Test Requirements
- Unit: `PIIScrubberService` (phone, email, name, location detection for all 6 AU languages), `AIGracefulDegradationService` (core features unaffected when AI down)
- API: Classify, translate, AI assistant query
- Security: PII bypass attempts; verify raw text never reaches AI provider in all code paths
- Integration: End-to-end signal → PII scrub → AI classify → store enrichment result (with mocked Azure AI Foundry)
- Load: AI assistant ≤10s response; 200 concurrent WhatsApp chatbot sessions ≤8s

---

### APP-009 — `response`

**Bounded Context:** BC-009 Response Management  
**Python path:** `apps.response`  
**Django label:** `response`  
**Priority:** MVP | Critical

#### Purpose
Records, approves, and tracks response actions. Enforces maker-checker SoD.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `ResponseAction` | ✅ | Signal FK, action_type, status (PENDING_APPROVAL/APPROVED/REJECTED/CLOSED), maker, approver |
| `ResponseEvidence` | — | File reference, Azure Blob; uploaded_by |
| `ResponsePlaybook` | ✅ | Concern category, version, content (JSONB), status |
| `Complaint` | ✅ | Type, description, linked_signal, assigned_to, resolution, SLA (5 business days) |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `ResponseActionService` | Create, approve, reject, close; enforce maker-checker |
| `SoDEnforcementService` | Block self-approval; raise audit event on violation attempt |
| `EvidenceUploadService` | Upload evidence to Azure Blob; generate pre-signed URL |
| `PlaybookService` | CRUD for response playbooks; versioning |
| `ComplaintService` | Complaint lifecycle; 5-business-day SLA |

#### Test Requirements
- Unit: `SoDEnforcementService` (maker cannot approve own action), `ResponseActionService` (valid status transitions)
- API: Full response workflow; approval; evidence upload; complaint resolution
- Security: SoD bypass attempts (same user trying to approve own action)
- Integration: Signal closure → signal status update → close-the-loop notification

---

### APP-010 — `reporting`

**Bounded Context:** BC-010 Reporting & Indicators  
**Python path:** `apps.reporting`  
**Django label:** `reporting`  
**Priority:** MVP | High

#### Purpose
KPI engine, dashboards, async report generation, and data exports.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `IndicatorFormula` | ✅ | 13 BIIM formulae as metadata; seeded at deployment |
| `IndicatorResult` | — | Indicator ID, period, district, value, computed_at |
| `Report` | ✅ | Type, period, status (PENDING/GENERATING/READY/FAILED), file_reference, version |
| `Dashboard` | — | Type, owner, widget_config (JSONB), last_refreshed |
| `ExportJob` | — | Query params, status, file_reference, requested_by |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `IndicatorComputationService` | Compute 13 BIIM indicators using formula metadata; batch within 10 min; terminate at 15 min |
| `DashboardCacheService` | Pre-aggregate dashboard data; 15-minute cache refresh |
| `ReportGenerationService` | Async PDF/XLSX generation via Celery task; ≤3 min for 10,000 signals |
| `ExportService` | Sync export ≤5,000 records; async for larger |
| `GeographicDataService` | Heatmap data aggregation by district |

#### Test Requirements
- Unit: `IndicatorComputationService` (all 13 formulas with known datasets and expected values), `DashboardCacheService`
- API: Dashboard, indicators, report generation (async polling), export
- Load: Report generation ≤3 min for 10,000 signals; dashboard load ≤5s; indicator batch ≤10 min
- Integration: Indicator computation → BIIM-CAP sync via BC-012

---

### APP-011 — `documents`

**Bounded Context:** BC-011 Document Management  
**Python path:** `apps.documents`  
**Django label:** `documents`  
**Priority:** MVP | Medium

#### Purpose
Operational document storage: playbooks, field checklists, SOPs, templates.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `Document` | ✅ | Title, category, version, file_reference (Azure Blob), access_roles, expiry_date, status |
| `DocumentVersion` | — | Version number, file_reference, uploaded_by |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `DocumentStorageService` | Upload to Azure Blob; generate pre-signed download URLs |
| `DocumentAccessService` | RBAC enforcement on document access |
| `DocumentSearchService` | Full-text search (PostgreSQL `tsvector`) |
| `DocumentExpiryService` | Detect and notify on expired documents |

#### Test Requirements
- Unit: `DocumentAccessService` (RBAC enforcement per role), `DocumentExpiryService`
- API: Upload, download (pre-signed URL), search, version history
- Security: Pre-signed URL expiry; role-based access enforcement

---

### APP-012 — `integrations`

**Bounded Context:** BC-012 Integration Services  
**Python path:** `apps.integrations`  
**Django label:** `integrations`  
**Priority:** MVP | High (DHIS2 blocked; BIIM-CAP active)

#### Purpose
BIIM-CAP daily sync, DHIS2 integration, and API token lifecycle.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `APIToken` | ✅ | token_hash (bcrypt), scopes, ip_whitelist, expires_at, status; plaintext NEVER stored |
| `DHISConfig` | — | Connection config, org unit/indicator mapping |
| `BIIMCAPConfig` | — | Endpoint, ip_whitelist, sync schedule |
| `IntegrationSyncLog` | — | Type, status, records sent, errors, timing |
| `OrgUnit` | — | DHIS2 org unit tree; self-referencing parent |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `APITokenService` | Create (return plaintext once, hash immediately), revoke, rotate, validate |
| `BIIMCAPSyncService` | Daily aggregated sync; data anonymisation enforcement |
| `DHIS2OrgUnitImportService` | Import wizard; sole authoritative path (ADL-044) |
| `DHIS2IndicatorPushService` | Push 13 BIIM indicators to DHIS2 (BLOCKED: ADL-029) |
| `IPWhitelistService` | Validate BIIM-CAP API request IP |

#### Test Requirements
- Unit: `APITokenService` (hash-only storage; plaintext never persisted; revocation), `BIIMCAPSyncService` (no individual records or PII in output)
- API: Token lifecycle; BIIM-CAP sync trigger; DHIS2 import; BIIM-CAP outbound API
- Security: API token replay after revocation; IP whitelist bypass; PII in sync output
- Integration: DHIS2 org unit import → OrgUnit records created (with mocked DHIS2)

---

### APP-013 — `audit`

**Bounded Context:** BC-013 Audit & Compliance  
**Python path:** `apps.audit`  
**Django label:** `audit`  
**Priority:** MVP | Critical (must be initialised before all other apps)

#### Purpose
Immutable append-only audit log for all state-changing operations. The terminal consumer of events from all other apps.

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `AuditEvent` | ✅ | INSERT-only enforced at model `save()` and DB constraint; event_type, actor_id, target_record_type, target_record_id, old_values (JSONB), new_values (JSONB), timestamp_utc, ip_address, session_id, archived |
| `PIIDeletionRequest` | — | Target record, reason, approved_by, executed_at |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `AuditService` | Append-only event write; called by all other apps |
| `AuditQueryService` | Paginated query; 12-month hot window ≤5s |
| `AuditExportService` | CSV/JSON export |
| `PIIDeletionService` | Approve and execute PII deletion with full audit trail |
| `WORMExportService` | Nightly export of AuditEvents to Azure Blob WORM container |

**Critical constraint:** `AuditEvent.save()` raises `PermissionError` on any UPDATE or DELETE attempt. A database-level `BEFORE UPDATE/DELETE` trigger provides a second enforcement layer.

#### Test Requirements
- Unit: `AuditService` (immutability — verify UPDATE/DELETE are rejected at both model and DB layers), `WORMExportService`
- API: Audit log query (admin only); PII deletion workflow
- Security: Attempt to UPDATE/DELETE audit events via any code path; verify rejection; verify no audit event contains plaintext PII
- Integration: Verify every state-changing operation in every other app generates an AuditEvent

---

### APP-014 — `notifications`

**Bounded Context:** BC-014 Notification Service  
**Python path:** `apps.notifications`  
**Django label:** `notifications`  
**Priority:** MVP | High

#### Purpose
Receives domain events, renders templated messages, and dispatches via email (Azure Communication Services) or SMS (Africa's Talking).

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `NotificationLog` | ✅ | Event_type, recipient, channel, status (SENT/FAILED/RETRY), sent_at, error_message |
| `UserNotificationPreference` | — | User, event_type, channel, enabled |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `NotificationDispatchService` | Route event to correct channel; render template |
| `EmailService` | Azure Communication Services; retry with exponential backoff |
| `SMSService` | Africa's Talking gateway; retry |
| `TemplateRenderingService` | Jinja2-based template rendering with locale support |
| `NotificationPreferenceService` | Read/write user preferences |

#### Test Requirements
- Unit: `TemplateRenderingService` (all 6 AU languages; RTL Arabic), `NotificationDispatchService` (routing logic)
- API: Preference management; notification log
- Integration: SLA breach event → notification dispatched (mocked Azure Communication Services)
- Security: No PII in notification log; no plaintext phone numbers

---

### APP-015 — `backup`

**Bounded Context:** BC-015 Backup & Recovery  
**Python path:** `apps.backup`  
**Django label:** `backup`  
**Priority:** MVP | High

#### Purpose
Automated daily backups and recovery procedures (RTO 4h, RPO 24h).

#### Key Models
| Model | Aggregate Root | Notes |
|---|---|---|
| `BackupRecord` | ✅ | Job ID, type (postgres/blob/redis/config), status, file_name, size_bytes, checksum (SHA-256), destination, retention_until, timestamp |

#### Key Service Classes
| Class | Responsibility |
|---|---|
| `PostgreSQLBackupService` | pg_dump execution; encrypted upload to Backup Vault |
| `BlobBackupService` | Azure Blob container backup |
| `BackupValidationService` | Checksum verification after backup |
| `ConfigExportService` | Export system configuration as JSON |
| `ConfigImportService` | Import and validate configuration from JSON |
| `BackupSchedulerService` | Celery beat schedule; daily 02:00 UTC |

#### Test Requirements
- Unit: `BackupValidationService` (checksum verification), `BackupSchedulerService` (schedule trigger)
- API: Backup history; manual trigger; config export/import
- Integration: Backup → validate checksum → record in BackupRecord
- Security: Verify backup files are AES-256 encrypted; verify no plaintext credentials in backup config

---

## 4. App Initialisation Order

Apps must be added to `INSTALLED_APPS` in this order to respect dependency constraints:

```python
INSTALLED_APPS = [
    # Django core
    "django.contrib.contenttypes",
    "django.contrib.auth",
    "django.contrib.sessions",
    "django.contrib.staticfiles",

    # Third-party
    "rest_framework",
    "django_filters",
    "corsheaders",
    "drf_spectacular",
    "celery",
    "django_celery_beat",
    "django_celery_results",

    # NIMS apps — ORDER MATTERS
    "apps.audit",           # BC-013 — must come first (all others depend on it)
    "apps.users",           # BC-001
    "apps.config_mgmt",     # BC-002
    "apps.forms",           # BC-003
    "apps.signals",         # BC-004
    "apps.channels",        # BC-005
    "apps.media_scanner",   # BC-006
    "apps.triage",          # BC-007
    "apps.ai_pipeline",     # BC-008
    "apps.response",        # BC-009
    "apps.reporting",       # BC-010
    "apps.documents",       # BC-011
    "apps.integrations",    # BC-012
    "apps.notifications",   # BC-014
    "apps.backup",          # BC-015
]
```

---

## 5. Shared Dependencies Summary

| Package | Version | Used By |
|---|---|---|
| `django` | 5.1.x | All |
| `djangorestframework` | 3.15.x | All |
| `djangorestframework-simplejwt` | 5.x | `users` |
| `mozilla-django-oidc` | 4.x | `users` (Entra ID) |
| `pyotp` | 2.x | `users` (TOTP) |
| `celery` | 5.x | `reporting`, `backup`, `integrations`, `notifications` |
| `django-celery-beat` | 2.x | `backup`, `reporting` |
| `redis` | 5.x | `channels` (WhatsApp session), `reporting` (cache) |
| `psycopg2-binary` | 2.9.x | All (PostgreSQL adapter) |
| `drf-spectacular` | 0.27.x | All (OpenAPI 3.0 generation) |
| `django-filter` | 23.x | `signals`, `triage`, `reporting`, `audit` |
| `pillow` | 10.x | `documents`, `signals` (image attachments) |
| `azure-storage-blob` | 12.x | `signals`, `documents`, `reporting`, `audit`, `backup` |
| `azure-servicebus` | 7.x | `reporting`, `notifications`, `integrations` |
| `azure-identity` | 1.x | All Azure SDK clients |
| `azure-keyvault-secrets` | 4.x | `users`, `channels`, `integrations` |
| `openai` | 1.x | `ai_pipeline` (Azure AI Foundry) |
| `cryptography` | 42.x | `channels` (HMAC), `integrations` (token hashing) |
| `bcrypt` | 4.x | `integrations` (API token hashing) |
| `requests` | 2.x | `channels`, `media_scanner`, `integrations` |
| `jinja2` | 3.x | `notifications` (template rendering) |
| `weasyprint` | 62.x | `reporting` (PDF generation) |
| `openpyxl` | 3.x | `reporting` (Excel export) |
| `django-cors-headers` | 4.x | All (CORS for SPA) |
| `sentry-sdk` | 1.x | All (error tracking) |

---

## 6. Testing Infrastructure Requirements

All apps must achieve **minimum 80% test coverage** as validated by `pytest-cov` in the CI/CD pipeline.

| Test Type | Tool | Scope |
|---|---|---|
| Unit tests | `pytest` + `pytest-django` | Every service class method |
| Integration tests | `pytest` + `pytest-django` + `factory_boy` | Cross-app workflows |
| API tests | `pytest` + DRF `APIClient` | Every endpoint × every role |
| Security tests | `pytest` + custom security fixtures | Auth bypass, injection, RBAC |
| Load tests | `locust` | Signal ingestion, triage queue, report generation |
| UI / E2E tests | `playwright` + `pytest-playwright` | Critical user journeys |
| Contract tests | `pytest` | BIIM-CAP and DHIS2 API contracts |

Test coverage is enforced in the CI/CD Stage 1 (PR Validation) pipeline. PRs below 80% coverage are rejected.

---

## 7. Documentation Requirements

Each app must maintain the following documentation in sync with its code:

| Document Type | Location | Owner |
|---|---|---|
| Technical spec | `docs/technical/{app_name}.md` | Lead engineer |
| API reference | Auto-generated from `drf-spectacular` | Auto |
| Developer guide | `docs/developer/{app_name}.md` | Lead engineer |
| Admin guide | `docs/admin/{app_name}.md` | Lead engineer |
| User guide | `docs/user/{feature_name}.md` | Lead engineer |

---

## 8. Open Issues

| ID | Issue | Impact |
|---|---|---|
| OI-001 | WhatsApp/SMS credentials not yet available (ADL-030) | BC-005 `channels` deployed but feature-toggled off until credentials available |
| OI-002 | DHIS2 indicator mapping not complete (ADL-029) | BC-012 DHIS2 push service deployed but blocked at runtime |
| OI-003 | PII scrubbing NER model not validated for all 6 AU languages (SOI-003) | BC-008 `ai_pipeline` cannot go live until validation complete |

---

*Next: BIIM-P0-04 React Native Feature Catalog*

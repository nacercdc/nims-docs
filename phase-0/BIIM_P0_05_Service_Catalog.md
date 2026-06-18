# BIIM NIMS — Service Catalog

**Document ID:** BIIM-P0-05  
**Phase:** Phase 0 — Domain Modeling and Implementation Architecture  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_P0_02_Bounded_Context_Map.md
- BIIM_P0_03_Django_App_Catalog.md
- BIIM_AAS_Application_Architecture_Spec.docx
- BIIM_DAS_Data_Architecture_Spec.docx
- BIIM_IAS_Integration_Architecture_Spec.docx
- BIIM_DSO_DevSecOps_Architecture.docx

---

## 1. Purpose

This catalog defines every service in the NIMS system: REST API services, background services, event handlers, notification services, integration services, and reporting services. It is the definitive reference for what services exist, what they do, how they are triggered, and what they depend on.

---

## 2. Service Categories

| Category | Count | Description |
|---|---|---|
| REST API Services | 15 | DRF ViewSets and APIViews per bounded context |
| Background Services | 8 | Celery tasks and beat schedules |
| Event Handlers | 12 | Django signal handlers and Service Bus consumers |
| Notification Services | 4 | Dispatch, email, SMS, and preference services |
| Integration Services | 4 | BIIM-CAP, DHIS2, AI provider, SMS/WhatsApp gateway |
| Reporting Services | 3 | Indicator computation, report generation, export |

---

## 3. REST API Services

Each bounded context exposes a REST API service. All APIs:

- Require JWT Bearer authentication (except `/api/v1/submit/` and `/api/v1/webhooks/*`)
- Enforce RBAC at the view layer
- Return `application/json`
- Are documented via OpenAPI 3.0 (`drf-spectacular`)
- Enforce TLS 1.2 minimum at Azure API Management

| Service ID | Service Name | App | Base Path | Auth |
|---|---|---|---|---|
| SVC-API-001 | Auth & Identity API | `users` | `/api/v1/auth/`, `/api/v1/users/`, `/api/v1/roles/` | JWT / OIDC |
| SVC-API-002 | System Config API | `config_mgmt` | `/api/v1/config/` | JWT; SYS-ADM only |
| SVC-API-003 | Form Management API | `forms` | `/api/v1/forms/` | JWT |
| SVC-API-004 | Signal Collection API | `signals` | `/api/v1/signals/` | JWT (anon for `/submit/`) |
| SVC-API-005 | Inbound Channel Webhook API | `channels` | `/api/v1/webhooks/`, `/api/v1/submit/` | HMAC / IP whitelist / CAPTCHA |
| SVC-API-006 | Media Scanner API | `media_scanner` | `/api/v1/media-scanner/` | JWT |
| SVC-API-007 | Triage & Classification API | `triage` | `/api/v1/triage/` | JWT |
| SVC-API-008 | AI Pipeline API | `ai_pipeline` | `/api/v1/ai/` | JWT; internal calls only for classify/translate |
| SVC-API-009 | Response Management API | `response` | `/api/v1/responses/`, `/api/v1/playbooks/`, `/api/v1/complaints/` | JWT |
| SVC-API-010 | Reporting & Indicators API | `reporting` | `/api/v1/reporting/` | JWT |
| SVC-API-011 | Document Management API | `documents` | `/api/v1/documents/` | JWT |
| SVC-API-012 | Integration Services API | `integrations` | `/api/v1/integrations/`, `/api/v1/biimcap/` | JWT (internal); Bearer + IP (BIIM-CAP outbound) |
| SVC-API-013 | Audit & Compliance API | `audit` | `/api/v1/audit/` | JWT; SYS-ADM only |
| SVC-API-014 | Notifications API | `notifications` | `/api/v1/notifications/` | JWT |
| SVC-API-015 | Backup & Recovery API | `backup` | `/api/v1/backup/` | JWT; SYS-ADM only |

---

## 4. Background Services (Celery Tasks)

All background tasks run in Celery workers connected to Azure Service Bus (Standard SKU) as the message broker. Beat scheduler (`django-celery-beat`) manages periodic tasks.

---

### SVC-BG-001 — SLA Monitor Task

**App:** `triage`  
**Trigger:** Celery beat — every 5 minutes  
**Queue:** `sla-monitoring`

**Purpose:** Scan all open signals with status `IN_TRIAGE` or `ASSIGNED` or `IN_RESPONSE`. Identify signals where SLA deadline is:
- At 75% elapsed → publish `SLAWarning` event
- At or past 100% elapsed → publish `SLABreached` event; update `TriageRecord.escalation_history`

**Performance requirement:** Completes in under 60 seconds for up to 50,000 open signals.

**Error handling:** On failure, logs to Sentry; retries up to 3 times; alerts SYS-ADM via notification on persistent failure.

---

### SVC-BG-002 — Indicator Computation Task

**App:** `reporting`  
**Trigger:** Celery beat — weekly (configurable; default Monday 06:00 UTC) + manual trigger via API  
**Queue:** `report-jobs`

**Purpose:** Compute all 13 BIIM indicators using formula metadata (ADL-051) for the preceding reporting period at national and district level. Store results in `IndicatorResult`. Publish `IndicatorsComputed` event on completion.

**Performance requirement:** Batch completes within 10 minutes; auto-terminate at 15 minutes (NFR-PER-008).

**Error handling:** On timeout, mark computation as `FAILED`; preserve partial results; alert SYS-ADM.

---

### SVC-BG-003 — Report Generation Task

**App:** `reporting`  
**Trigger:** API call → publishes job to `report-jobs` Service Bus queue → Celery consumer picks up  
**Queue:** `report-jobs`

**Purpose:** Generate PDF and/or XLSX insight reports asynchronously. Uses `WeasyPrint` (PDF) and `openpyxl` (XLSX). AI-assisted executive summary fetched from BC-008 (PII-scrubbed). Report stored in Azure Blob. `Report.status` updated to `READY` on completion; consumer notified via `ReportGenerated` event.

**Performance requirement:** ≤3 minutes for reports covering up to 10,000 signals; async for larger datasets.

---

### SVC-BG-004 — BIIM-CAP Daily Sync Task

**App:** `integrations`  
**Trigger:** Celery beat — daily 03:00 UTC + manual trigger via API  
**Queue:** `biimcap-sync`

**Purpose:** Aggregate anonymised indicator data (13 BIIM indicators + signal volume statistics — no individual records, no PII) and POST to BIIM-CAP REST API using Bearer token + IP whitelist. Log sync result in `IntegrationSyncLog`. Publish `BIIMCAPSyncCompleted` event.

**Performance requirement:** ≤5 minutes for 500,000 records (NFR-PER-005).

**Security:** Data anonymisation pipeline runs before every sync; audit event generated.

---

### SVC-BG-005 — Audit WORM Export Task

**App:** `audit`  
**Trigger:** Celery beat — daily 01:00 UTC  
**Queue:** `default`

**Purpose:** Export all `AuditEvent` records with `archived = false` and timestamp > 90 days old to Azure Blob WORM container as JSONL file (`audit/{YYYY}/{MM}/{DD}/auditevents.jsonl`). Set `archived = true` on exported records in PostgreSQL. Validate checksum of exported file before marking complete.

---

### SVC-BG-006 — Backup Task

**App:** `backup`  
**Trigger:** Celery beat — daily 02:00 UTC  
**Queue:** `default`

**Purpose:** Execute full daily backup: PostgreSQL (`pg_dump` → encrypted), Azure Blob containers (Azure Backup snapshot), Redis RDB. Store in Azure Backup Vault with AES-256 encryption. Validate checksum. Record in `BackupRecord`. Publish `BackupCompleted` or `BackupFailed` event.

---

### SVC-BG-007 — Media Scan Task

**App:** `media_scanner`  
**Trigger:** Celery beat — configurable per `MonitoringSource.scan_frequency`; default hourly  
**Queue:** `media-scan`

**Purpose:** Execute scheduled keyword scans against configured news/RSS sources. For each result, pipe through SVC-INT-003 (AI classification). Store as `MediaScanResult`. Handle 403/429 rate-limit errors via `RateLimitHandler` (WF-EX-002: back off and retry next cycle). Publish `MediaScanCompleted` event.

---

### SVC-BG-008 — Bulk Signal Export Task

**App:** `signals`  
**Trigger:** API call for exports >5,000 records → publishes job to `report-jobs` queue  
**Queue:** `report-jobs`

**Purpose:** Generate CSV/Excel export of signals matching query criteria. Store file in Azure Blob. Update `ExportJob.status` to `READY`. Notify user via `ReportGenerated` event when complete.

---

## 5. Event Handlers

Django signals (in-process synchronous) and Azure Service Bus consumers (asynchronous, out-of-process).

### 5.1 Django Signal Handlers (synchronous, in-process)

| Handler ID | Event | Handler App | Action |
|---|---|---|---|
| EVT-001 | `post_save` on any model | `audit` | `AuditService.record()` — create AuditEvent |
| EVT-002 | `SignalCreated` | `triage` | Create `TriageRecord`; set SLA deadline |
| EVT-003 | `SignalStatusChanged` | `audit` | Additional audit entry with old/new status |
| EVT-004 | `UserDeactivated` | `users` | Revoke all active sessions; notify SYS-ADM |
| EVT-005 | `ResponseActionCreated` | `audit` | Audit entry + notify approver via `notifications` |
| EVT-006 | `DocumentExpired` | `notifications` | Notify document owner |
| EVT-007 | `BackupFailed` | `notifications` | Alert SYS-ADM and NATL-IT |
| EVT-008 | `PIIScrubberFailed` | `audit` | Log failure; block AI call; alert SYS-ADM if persistent |

### 5.2 Azure Service Bus Consumers (asynchronous, out-of-process)

| Consumer ID | Topic / Queue | Consumer App | Action |
|---|---|---|---|
| EVT-009 | `notification-dispatch` | `notifications` | Route and dispatch notification via email or SMS |
| EVT-010 | `sla-monitoring` | `triage` | Process SLA events; update escalation records |
| EVT-011 | `report-jobs` | `reporting` | Execute report generation task (SVC-BG-003) |
| EVT-012 | `biimcap-sync` | `integrations` | Execute BIIM-CAP sync (SVC-BG-004) |

---

## 6. Notification Services

### SVC-NOT-001 — Notification Dispatch Service

**App:** `notifications`  
**Triggered by:** Domain events on `notification-dispatch` Service Bus topic  
**Purpose:** Route inbound events to the correct outbound channel (email or SMS) based on event type and user preferences. Render message from template. Retry on failure with exponential backoff (3 retries; dead-letter after 3rd failure).

**Events handled:**
- `SLABreached` → email + SMS to Programme Manager and National RCCE Coordinator
- `SLAWarning` → email to assigned Programme Manager
- `SignalAssigned` → email to assignee
- `SignalEscalated` → email + SMS to National RCCE Coordinator
- `ResponseActionCreated` → email to approver
- `ResponseActionApproved` → email to maker
- `SignalClosed` → close-the-loop notification (if source has contact and consent)
- `ReportGenerated` → email to requester with download link
- `APITokenRevoked` → email + SMS to SYS-ADM and NATL-IT
- `BackupFailed` → email + SMS to SYS-ADM and NATL-IT

---

### SVC-NOT-002 — Email Service

**App:** `notifications`  
**Depends on:** Azure Communication Services  
**Purpose:** Render and send email notifications using Azure Communication Services SDK. Use managed identity for authentication. Log every attempt in `NotificationLog`.

**Performance:** Delivery within 60 seconds for standard notifications.

---

### SVC-NOT-003 — SMS Service

**App:** `notifications`  
**Depends on:** Africa's Talking gateway  
**Purpose:** Send SMS notifications via Africa's Talking HTTP API. Credentials stored in Azure Key Vault. Log every attempt in `NotificationLog`.

**Note:** BLOCKED for WhatsApp/SMS message sending pending pilot credentials (ADL-030). Email-only for MVP until credentials obtained.

---

### SVC-NOT-004 — Push Notification Service (Mobile)

**App:** `notifications`  
**Depends on:** Azure Notification Hub + Expo Push Notifications  
**Purpose:** Send push notifications to registered mobile devices for SLA warnings, assignments, and escalations. Push tokens registered per device on mobile app login.

---

## 7. Integration Services

### SVC-INT-001 — BIIM-CAP Sync Service

**App:** `integrations`  
**Protocol:** HTTPS REST  
**Auth:** Bearer token + IP whitelist (validated at Azure APIM)  
**Schedule:** Daily 03:00 UTC (SVC-BG-004)

**Purpose:** Aggregate 13 BIIM indicator results (no individual records, no PII) and POST to BIIM-CAP REST endpoint. Requires signed DSA and active API token.

**Data contract:**
- Output: aggregated BIIM indicator values per period per national scope
- NO individual signal records
- NO personal identifiers
- NO geographic data below national level

**Error handling:** On BIIM-CAP API failure, retry 3× with exponential backoff; log in `IntegrationSyncLog`; alert SYS-ADM after 3 consecutive daily failures.

---

### SVC-INT-002 — DHIS2 Integration Service

**App:** `integrations`  
**Protocol:** HTTPS REST (DHIS2 Web API v2.36+)  
**Status:** BLOCKED (ADL-029 — indicator mapping not complete)

**Sub-services:**
- **DHIS2 Org Unit Import**: Import org unit hierarchy from DHIS2 into NIMS `OrgUnit` table via import wizard (ADL-044 — sole authoritative path)
- **DHIS2 Indicator Push**: Push 13 BIIM indicator results to DHIS2 data elements (BLOCKED until indicator mapping resolves)

---

### SVC-INT-003 — AI Inference Service

**App:** `ai_pipeline`  
**Protocol:** HTTPS via Azure private endpoint  
**Auth:** Azure Managed Identity  
**Provider:** Azure AI Foundry / DeepSeek v4 (configurable via environment variable per NFR-INT-003)

**Sub-services:**

| Service | Input | Output |
|---|---|---|
| Sentiment Classification | PII-scrubbed signal text | Sentiment: positive/negative/neutral/mixed + confidence score |
| Topic Clustering | PII-scrubbed batch of signal texts | Topic cluster labels + top keywords |
| Language Detection & Translation | Raw text | Detected language code + translated text (target: 6 AU languages) |
| Misinformation Flagging | PII-scrubbed text + context | Boolean flag + confidence + evidence snippet |
| AI Assistant Query | Natural language question + dashboard context | Structured natural language answer |

**PII Scrubbing Gate:** Every call to SVC-INT-003 MUST pass through `PIIScrubberService` first. If scrubbing fails, the AI call is blocked, the failure is logged, and `null` is returned. This is a non-bypassable infrastructure constraint (NFR-SEC-006).

**Graceful degradation:** If Azure AI Foundry is unavailable, SVC-INT-003 returns `null` with `ai_unavailable=True`. Core NIMS features continue normally without AI enrichment (NFR-AVL-004).

---

### SVC-INT-004 — SMS/WhatsApp Gateway Service

**App:** `channels`  
**Protocol:** HTTPS  
**Status:** BLOCKED pending credentials (ADL-030)

**Sub-services:**
- **WhatsApp Inbound Adapter**: Receive Meta webhook; validate HMAC; manage 5-step menu session (Redis); normalise to Signal; send acknowledgement
- **SMS Inbound Adapter**: Receive Africa's Talking webhook; normalise to Signal; send automated reply
- **Outbound Acknowledgement**: Send automated confirmation to signal submitter (WhatsApp or SMS)

---

## 8. Reporting Services

### SVC-RPT-001 — KPI Indicator Computation Service

**App:** `reporting`  
**Trigger:** Weekly batch (SVC-BG-002) + manual API trigger  
**Input:** Signal, TriageRecord, ResponseAction data from last reporting period  
**Output:** 13 `IndicatorResult` records per period per district + national rollup

**13 BIIM Indicators:**

| ID | Name | Category |
|---|---|---|
| BIIM-I-01 | Signal Volume Index | Input |
| BIIM-I-02 | Community Engagement Breadth | Input |
| BIIM-I-03 | Channel Diversity Index | Input |
| BIIM-I-04 | Concern Category Coverage | Input |
| BIIM-R-01 | Response Coverage Rate | Response |
| BIIM-R-02 | Mean Time to Response (MTTR) | Response |
| BIIM-R-03 | SLA Compliance Rate | Response |
| BIIM-O-01 | Signal Resolution Rate | Outcome |
| BIIM-O-02 | Response Effectiveness Index | Outcome |
| BIIM-S-01 | Signal Data Completeness | System Health |
| BIIM-S-02 | Active User Engagement Rate | System Health |
| BIIM-S-03 | AI Utilisation Rate | System Health |
| BIIM-S-04 | DHIS2 Sync Success Rate | System Health |

Formulae are stored as structured metadata (`IndicatorFormula` model) and evaluated at computation time, not hardcoded.

---

### SVC-RPT-002 — Report Generation Service

**App:** `reporting`  
**Trigger:** API request → Service Bus queue → Celery task  
**Output formats:** PDF (WeasyPrint), XLSX (openpyxl)

**Report types:**
- Weekly national insight report
- Monthly national insight report
- SLA compliance report
- AI performance report
- Custom date-range report

**Sections of a standard insight report:**
1. Executive summary (AI-assisted, PM-reviewed)
2. Signal volume by channel, district, concern category
3. 13 BIIM indicator results for the period
4. Response summary (actions taken, effectiveness ratings)
5. SLA compliance statistics
6. Geographic distribution (heatmap data)
7. Appendix: raw signal list (exportable)

---

### SVC-RPT-003 — Data Export Service

**App:** `reporting`  
**Trigger:** API request  

**Modes:**
- **Synchronous:** ≤5,000 records → immediate CSV/Excel response
- **Asynchronous:** >5,000 records → job queued → polling via `ExportJob` status endpoint → download pre-signed URL when ready

**Export formats:** CSV, XLSX  
**Access control:** Signal-level RBAC enforced; District Officers can only export their district's signals.

---

## 9. Service Bus Topology

```
Azure Service Bus Namespace: sb-afcdc-nims-{country}-{env}-weu
Standard SKU

Queues:
┌─────────────────────────────┬──────────────────────────┬───────────────────────┐
│ Queue Name                  │ Producer                 │ Consumer              │
├─────────────────────────────┼──────────────────────────┼───────────────────────┤
│ inbound-retry               │ channels app             │ channels app          │
│ sla-monitoring              │ triage (SLA monitor)     │ triage (EVT-010)      │
│ report-jobs                 │ reporting, signals       │ reporting (SVC-BG-003)│
│ biimcap-sync                │ Celery beat (SVC-BG-004) │ integrations          │
│ media-scan                  │ Celery beat (SVC-BG-007) │ media_scanner         │
│ default                     │ audit, backup            │ audit, backup         │

Topics (fan-out):
┌─────────────────────────────┬──────────────────────────┬───────────────────────┐
│ Topic Name                  │ Publisher                │ Subscriber Apps       │
├─────────────────────────────┼──────────────────────────┼───────────────────────┤
│ notification-dispatch       │ All domain apps          │ notifications (EVT-009)│
```

---

## 10. Service Health & Monitoring

Each service exposes health indicators to Azure Monitor + Application Insights:

| Service | Health Check | Alert Threshold |
|---|---|---|
| REST APIs | `/api/v1/health/` (liveness + readiness) | Response time >3s; error rate >1% over 5 min |
| SLA Monitor | `sla_monitor_last_run` metric | Last run >10 min ago |
| Indicator Computation | `indicator_batch_status` metric | Batch duration >15 min |
| Report Generation | `report_queue_depth` metric | Queue depth >50 jobs |
| BIIM-CAP Sync | `biimcap_sync_status` metric | Consecutive failures >3 |
| AI Service | `ai_pipeline_availability` metric | Unavailability >5 min |
| Backup | `backup_last_success_age` metric | Last success >26h ago |
| PII Scrubber | `pii_scrubber_health` metric | Failure rate >0% → block all AI calls |

---

## 11. OpenAPI Documentation

All REST API services are documented via `drf-spectacular`. The OpenAPI 3.0 schema is:

- Auto-generated at build time
- Published to `/api/schema/` (JSON) and `/api/docs/` (Swagger UI)
- Versioned in the repository
- Used as the contract test basis for BIIM-CAP and DHIS2 integration tests

---

## 12. Assumptions

| ID | Assumption |
|---|---|
| A-001 | Azure Service Bus Standard SKU is sufficient for startup phase; Premium may be needed for higher throughput in mature state |
| A-002 | Celery workers are deployed as separate Azure Container Apps replicas from the main API |
| A-003 | All background tasks are idempotent; retry on failure will not produce duplicate records |
| A-004 | DHIS2 indicator push service is deployed but returns a `503 Service Unavailable` response until ADL-029 is resolved |

---

*Next: BIIM-P0-06 Domain Traceability Matrix*

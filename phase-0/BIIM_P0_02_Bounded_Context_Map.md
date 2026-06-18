# BIIM NIMS — Bounded Context Map

**Document ID:** BIIM-P0-02  
**Phase:** Phase 0 — Domain Modeling and Implementation Architecture  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_P0_01_Domain_Architecture.md
- BIIM_AAS_Application_Architecture_Spec.docx
- BIIM_DAS_Data_Architecture_Spec.docx
- BIIM_Functional_Requirements.xlsx
- BIIM_Workflow_Catalog.xlsx

---

## 1. Purpose

This document defines the fifteen Bounded Contexts of NIMS. Each bounded context maps one-to-one to a Django application. It specifies:

- **Purpose** — what the context is responsible for
- **Responsibilities** — what it owns and what it does
- **Owned Data** — the aggregate roots and entities that belong to this context
- **Owned APIs** — the API endpoints this context exposes
- **Domain Events** — events this context publishes and/or consumes
- **Dependencies** — other bounded contexts and external systems it depends on

No cross-bounded-context direct database queries are permitted. Cross-context communication uses either service calls via the application service layer or domain events via Django signals / Azure Service Bus.

---

## 2. Bounded Context Index

| ID | Bounded Context | Django App | Classification |
|---|---|---|---|
| BC-001 | Identity & Access | `users` | Shared |
| BC-002 | System Configuration | `config` | Shared |
| BC-003 | Form Management | `forms` | Supporting |
| BC-004 | Signal Collection | `signals` | Core |
| BC-005 | Inbound Channel Adapters | `channels` | Core |
| BC-006 | Media Scanner | `media_scanner` | Core |
| BC-007 | Triage & Classification | `triage` | Core |
| BC-008 | AI Pipeline | `ai_pipeline` | Core |
| BC-009 | Response Management | `response` | Core |
| BC-010 | Reporting & Indicators | `reporting` | Supporting |
| BC-011 | Document Management | `documents` | Supporting |
| BC-012 | Integration Services | `integrations` | Supporting |
| BC-013 | Audit & Compliance | `audit` | Shared |
| BC-014 | Notification Service | `notifications` | Shared |
| BC-015 | Backup & Recovery | `backup` | Shared |

---

## 3. Bounded Context Specifications

---

### BC-001 — Identity & Access

**Django App:** `users`  
**Domain:** Shared  
**Capabilities:** CAP-001, CAP-002, CAP-003, CAP-004  
**Requirements:** FR-UAM-001 to FR-UAM-012

#### Purpose
Single source of truth for user identity, authentication, authorisation, and governance document acceptance. All other bounded contexts delegate identity decisions here.

#### Responsibilities
- User account lifecycle (create, deactivate, suspend, delete, bulk import)
- Role assignment and approval workflow (NATL-RCCE approves PM-level and above)
- RBAC enforcement; permission matrix management
- MFA (email OTP or TOTP); 7-day grace period via Conditional Access
- Session management (JWT issuance, refresh, revocation, timeout)
- Governance document acceptance tracking (DSA, API Access Policy, National Data Governance SOP)
- Microsoft Entra ID (OIDC) integration; guest user model
- Organisation profile management (country name, ministry, IT focal, deployment date)
- Terms of Use re-acceptance on version update (FR-UAM-011)
- Role delegation (FR-UAM-012)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `UserAccount` | Aggregate Root | Full name, email (unique), phone, role(s), district scope, MFA method, ToU acceptance history, status |
| `Role` | Entity | Named role with permission set |
| `Permission` | Value Object | Fine-grained permission string |
| `OrgProfile` | Aggregate Root | Country, ministry, IT focal person, deployment date, status |
| `GovernanceAcceptance` | Entity | Document type, version, accepted_by, timestamp, IP |
| `MFACredential` | Entity | TOTP secret or OTP preference; stored encrypted |
| `Session` | Entity | JWT jti, user, issued_at, expires_at, revoked |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/auth/login/` | POST | Initiate Entra ID OIDC flow / local login |
| `/api/v1/auth/token/refresh/` | POST | Refresh JWT |
| `/api/v1/auth/logout/` | POST | Revoke session |
| `/api/v1/auth/mfa/setup/` | POST | Enroll MFA |
| `/api/v1/auth/mfa/verify/` | POST | Verify MFA code |
| `/api/v1/users/` | GET, POST | List / create users |
| `/api/v1/users/{id}/` | GET, PUT, PATCH, DELETE | User detail |
| `/api/v1/users/{id}/activate/` | POST | Activate user |
| `/api/v1/users/{id}/deactivate/` | POST | Deactivate user |
| `/api/v1/users/bulk-import/` | POST | Bulk user import (FR-UAM-009) |
| `/api/v1/roles/` | GET, POST | List / create roles |
| `/api/v1/roles/{id}/` | GET, PUT, DELETE | Role detail |
| `/api/v1/governance/accept/` | POST | Accept governance document |
| `/api/v1/org-profile/` | GET, PUT | Organisation profile |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `UserDeactivated` | Published | User account deactivated |
| `RoleAssigned` | Published | Role assigned to user |
| `GovernanceAccepted` | Published | Governance document accepted |
| `MFAEnrolled` | Published | MFA successfully enrolled |

#### Dependencies
- **External:** Microsoft Entra ID (OIDC); Azure Key Vault (MFA secrets)
- **Internal:** BC-013 (Audit) — every state change produces an audit event

---

### BC-002 — System Configuration

**Django App:** `config`  
**Domain:** Shared  
**Capabilities:** CAP-005, CAP-006, CAP-008, CAP-009  
**Requirements:** FR-CFG-001 to FR-CFG-009

#### Purpose
Centralised management of all system-wide configuration: country branding, reference data, SLA thresholds, notification templates, language/locale settings, channel credentials, and module feature toggles.

#### Responsibilities
- Country branding (logo, primary colour, country name, language)
- Reference data management (concern categories, signal types, reporter types, age groups, gender options, language codes, source types)
- SLA threshold configuration (default 48h; configurable per risk level)
- Notification template management (per event type and language)
- Language and locale settings (6 AU official languages; RTL for Arabic)
- Email/SMS gateway credential configuration
- Module feature toggles (enable/disable Phase 1.5 features without code deployment)
- Time zone configuration
- PII scrubber configuration (keyword lists, NER model selection)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `SystemSetting` | Entity | Key-value pairs; encrypted for sensitive values |
| `ReferenceList` | Aggregate Root | List name, items, active flag |
| `ReferenceItem` | Entity | Code, label (multilingual), sort order |
| `NotificationTemplate` | Entity | Event type, language, subject, body, variables |
| `SLAThreshold` | Entity | Risk level, hours, escalation roles |
| `FeatureToggle` | Entity | Feature key, enabled, notes |
| `BrandingProfile` | Entity | Logo URL, primary colour, country name |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/config/settings/` | GET, PUT | System settings |
| `/api/v1/config/branding/` | GET, PUT | Country branding |
| `/api/v1/config/reference-lists/` | GET, POST | Reference lists |
| `/api/v1/config/reference-lists/{id}/items/` | GET, POST | List items |
| `/api/v1/config/notification-templates/` | GET, POST, PUT | Notification templates |
| `/api/v1/config/sla-thresholds/` | GET, PUT | SLA configuration |
| `/api/v1/config/feature-toggles/` | GET, PUT | Module toggles |

#### Domain Events
_(none published; consumed by all contexts at startup)_

#### Dependencies
- **Internal:** BC-013 (Audit); BC-001 (Identity — admin-only access)

---

### BC-003 — Form Management

**Django App:** `forms`  
**Domain:** Supporting  
**Capabilities:** CAP-018, CAP-019, CAP-020  
**Requirements:** FR-FRM-001 to FR-FRM-007

#### Purpose
No-code form builder for defining signal collection instruments. Forms are versioned, approved, assigned to users/districts, and rendered offline by the mobile application.

#### Responsibilities
- Create and edit survey form definitions (up to 50 fields, 18+ field types, skip logic)
- Import Africa CDC starter form bank
- Form approval workflow (Draft → Pending Approval → Published → Archived)
- Form versioning and history (published forms are immutable)
- Assign published forms to users, roles, or districts
- Expose form definitions via API for mobile offline download
- Form preview mode (FR-FRM-007)
- Media attachment support in forms (FR-FRM-006)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `Form` | Aggregate Root | Title, description, status, current version, created_by |
| `FormVersion` | Entity | Version number, field definitions (JSON), status, approved_by, published_at |
| `FormField` | Value Object | Field type, label, required, validation rules, skip logic, options |
| `FormAssignment` | Entity | Form version, assigned to (user/role/district), active date range |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/forms/` | GET, POST | List / create forms |
| `/api/v1/forms/{id}/` | GET, PUT, PATCH | Form detail |
| `/api/v1/forms/{id}/versions/` | GET | Version history |
| `/api/v1/forms/{id}/publish/` | POST | Publish current draft |
| `/api/v1/forms/{id}/archive/` | POST | Archive form |
| `/api/v1/forms/{id}/assign/` | POST | Assign form to users/districts |
| `/api/v1/forms/import/` | POST | Import from form bank |
| `/api/v1/forms/assigned/` | GET | Assigned forms for current user (mobile) |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `FormPublished` | Published | Form version published |
| `FormArchived` | Published | Form archived |

#### Dependencies
- **Internal:** BC-001 (Identity — author, approver); BC-004 (Signal Collection — consumes form definitions); BC-013 (Audit)

---

### BC-004 — Signal Collection

**Django App:** `signals`  
**Domain:** Core  
**Capabilities:** CAP-010, CAP-011, CAP-013  
**Requirements:** FR-SIG-001 to FR-SIG-009

#### Purpose
Central record-keeping for all infodemic signals. Receives signals from all inbound channels, owns the signal lifecycle state machine, and enforces data integrity rules including content immutability after write.

#### Responsibilities
- Accept and persist signal records from all channels (mobile app, web portal, inbound adapters)
- Signal deduplication detection (FR-SIG-004)
- Signal search and filtering (FR-SIG-005)
- Signal status lifecycle management: `SUBMITTED → IN_TRIAGE → ASSIGNED → IN_RESPONSE → RESPONDED → CLOSED` (also `MERGED`, `REJECTED`)
- Anonymous signal submission handling (FR-SIG-008)
- Internal notes (post-submission corrections, separate from content fields) (FR-SIG-009)
- Bulk signal export (FR-SIG-007)
- Offline draft management and sync (FR-SIG-003)
- GPS metadata and precision management

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `Signal` | Aggregate Root | Immutable content fields after first write (ADL-047); status, risk_level, source_channel, district, form_version, observations, photos, gps_coordinates, sla_deadline, ai_enrichment_data, test_mode_flag |
| `SignalNote` | Entity | Post-submission corrections; not part of immutable content; fully audited |
| `SignalDuplicate` | Entity | Links duplicate signals; resolved via Merge |
| `SignalAttachment` | Entity | File reference in Azure Blob |
| `OfflineDraft` | Entity | Mobile-only; pending sync; purged on successful sync |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/signals/` | GET, POST | List / create signals |
| `/api/v1/signals/{id}/` | GET, PATCH | Signal detail (PATCH for non-content fields only) |
| `/api/v1/signals/{id}/notes/` | GET, POST | Internal notes |
| `/api/v1/signals/{id}/attachments/` | POST | Upload attachment |
| `/api/v1/signals/{id}/merge/` | POST | Merge duplicate signals |
| `/api/v1/signals/export/` | POST | Bulk export (async) |
| `/api/v1/signals/anonymous/` | POST | Anonymous submission (no auth required) |
| `/api/v1/signals/drafts/` | GET, POST | Offline draft management |
| `/api/v1/signals/drafts/{id}/sync/` | POST | Sync draft to signal |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `SignalCreated` | Published | New signal persisted |
| `SignalStatusChanged` | Published | Status machine transition |
| `SignalMerged` | Published | Duplicate resolved |
| `SignalSLABreached` | Published | SLA deadline passed without closure |

#### Dependencies
- **Internal:** BC-001 (Identity — submitter, reviewer); BC-003 (Forms — form version reference); BC-007 (Triage — consumes signals); BC-013 (Audit); BC-011 (Documents — attachments)
- **External:** Azure Blob Storage (attachments)

---

### BC-005 — Inbound Channel Adapters

**Django App:** `channels`  
**Domain:** Core  
**Capabilities:** CAP-012, CAP-015  
**Requirements:** FR-INB-001 to FR-INB-007

#### Purpose
Adapts raw inbound messages from external channels (WhatsApp, SMS, IVR, anonymous web form) into canonical Signal records. Handles protocol-specific acknowledgements and rate limiting.

#### Responsibilities
- WhatsApp Business API webhook handler (5-step structured menu chatbot; free-text ingestion deferred to Phase 1.5)
- SMS gateway ingest (Africa's Talking)
- Call centre / IVR webhook endpoint (structured JSON payload)
- Anonymous public web submission endpoint (CAPTCHA-gated at APIM)
- Language detection and translation pre-processing (FR-INB-004)
- Automated sender acknowledgement (FR-INB-003)
- Inbound rate limiting (FR-INB-007)
- WhatsApp session state management (Redis, 24h TTL, keyed by hashed sender ID)
- Sender phone number SHA-256 hashing before persistence (NFR-PRI-001)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `InboundMessage` | Aggregate Root | Raw inbound payload; channel type; sender_hash; status (RECEIVED, PROCESSED, FAILED); raw_payload (encrypted) |
| `ChannelSession` | Entity | WhatsApp session state; session_key (hashed sender), step, context; stored in Redis |
| `ChannelAcknowledgement` | Entity | Record of automated reply sent to sender |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/webhooks/whatsapp/` | POST | WhatsApp Business API webhook |
| `/api/v1/webhooks/sms/` | POST | SMS gateway webhook (Africa's Talking) |
| `/api/v1/webhooks/ivr/` | POST | Call centre IVR webhook |
| `/api/v1/submit/` | POST | Anonymous public web form (CAPTCHA required) |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `InboundMessageReceived` | Published | Raw message validated and normalised |
| `InboundMessageFailed` | Published | Parsing or validation failure |

#### Dependencies
- **Internal:** BC-004 (Signal Collection — creates signals from normalised messages); BC-013 (Audit); BC-014 (Notifications — acknowledgements)
- **External:** WhatsApp Business API (Meta); Africa's Talking (SMS); Azure Cache for Redis (session state)

---

### BC-006 — Media Scanner

**Django App:** `media_scanner`  
**Domain:** Core  
**Capabilities:** CAP-021, CAP-022, CAP-023  
**Requirements:** FR-MED-001 to FR-MED-007

#### Purpose
Scheduled scanning of news and web sources for health-related content matching configured keyword watchlists. Social media scanning is architecturally complete but deferred to Phase 1.5 pending platform credentials.

#### Responsibilities
- Configure monitoring sources (news sites, RSS feeds; Phase 1.5: social media)
- Manage keyword and topic group watchlists (max 500 keywords per group, max 20 groups, negative keywords supported)
- Execute scheduled keyword scans
- AI-assisted sentiment and topic classification of scan results
- Misinformation flagging
- Manual override of AI classification (FR-MED-005)
- Promote scan result to Signal (FR-MED-007)
- Handle platform rate-limit errors (WF-EX-002: 403/429 response — graceful degradation)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `MonitoringSource` | Aggregate Root | URL/API endpoint, source type, active, scan frequency |
| `KeywordGroup` | Aggregate Root | Name, keywords (max 500), negative keywords, active |
| `MediaScanJob` | Entity | Trigger (scheduled/manual), start_time, end_time, status, results_count |
| `MediaScanResult` | Aggregate Root | URL, platform_type, content_snippet (max 500 chars), keywords_matched, risk_level, sentiment, topic_tags, misinformation_flag, model_version; retained 90 days |
| `ScanResultOverride` | Entity | Manual override by Programme Manager; audit trail |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/media-scanner/sources/` | GET, POST | Monitoring sources |
| `/api/v1/media-scanner/sources/{id}/` | GET, PUT, DELETE | Source detail |
| `/api/v1/media-scanner/keyword-groups/` | GET, POST | Keyword groups |
| `/api/v1/media-scanner/keyword-groups/{id}/` | GET, PUT, DELETE | Group detail |
| `/api/v1/media-scanner/results/` | GET | Scan results |
| `/api/v1/media-scanner/results/{id}/override/` | POST | Manual AI override |
| `/api/v1/media-scanner/results/{id}/promote/` | POST | Promote to Signal |
| `/api/v1/media-scanner/jobs/` | GET | Scan job history |
| `/api/v1/media-scanner/jobs/trigger/` | POST | Manual scan trigger |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `MediaScanCompleted` | Published | Scan job finishes |
| `MediaScanResultPromoted` | Published | Result promoted to Signal |

#### Dependencies
- **Internal:** BC-004 (Signal Collection — receives promoted signals); BC-008 (AI Pipeline — classification); BC-013 (Audit)
- **External:** News/RSS feeds (HTTP/HTTPS); Phase 1.5: social media platform APIs

---

### BC-007 — Triage & Classification

**Django App:** `triage`  
**Domain:** Core  
**Capabilities:** CAP-024, CAP-025, CAP-026  
**Requirements:** FR-TRG-001 to FR-TRG-009

#### Purpose
Manages the triage queue: triaging incoming signals, assigning risk levels and concern categories, driving the signal state machine, managing escalation, and enforcing SLA clocks.

#### Responsibilities
- Triage queue management (FR-TRG-001) — all signals in `SUBMITTED` or `IN_TRIAGE` status
- Risk level assignment: High / Medium / Low / Irrelevant (FR-TRG-002)
- Signal categorisation by concern category (FR-TRG-003)
- Signal escalation and assignment to Programme Manager or District Officer (FR-TRG-004)
- SLA clock management: 48-hour default; breach detection; breach notifications (FR-TRG-005)
- Display AI classification suggestions during triage (FR-TRG-006)
- Signal merge for duplicate resolution (FR-TRG-007)
- Triage clarification request workflow (FR-TRG-008)
- Multi-district signal scope management (FR-TRG-009)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `TriageRecord` | Aggregate Root | Signal reference, triage_by, triage_at, risk_level, concern_category, assigned_to, sla_deadline, escalation_history |
| `EscalationRecord` | Entity | Escalated_by, escalated_to, reason, timestamp |
| `ClarificationRequest` | Entity | Requested_by, requested_to, question, response, resolved_at |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/triage/queue/` | GET | Triage queue (paginated) |
| `/api/v1/triage/{signal_id}/` | GET, POST | Triage a signal |
| `/api/v1/triage/{signal_id}/assign/` | POST | Assign to user |
| `/api/v1/triage/{signal_id}/escalate/` | POST | Escalate signal |
| `/api/v1/triage/{signal_id}/clarify/` | POST | Request clarification |
| `/api/v1/triage/{signal_id}/merge/` | POST | Merge duplicate |
| `/api/v1/triage/sla-dashboard/` | GET | SLA status overview |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `SignalTriaged` | Published | Triage record completed |
| `SignalAssigned` | Published | Signal assigned to user |
| `SignalEscalated` | Published | Escalation raised |
| `SLABreached` | Published | SLA deadline exceeded |
| `SLAWarning` | Published | SLA at 75% elapsed |

#### Dependencies
- **Internal:** BC-004 (Signal Collection — reads signals); BC-008 (AI Pipeline — consumes AI suggestions); BC-014 (Notifications — breach/assignment alerts); BC-013 (Audit)

---

### BC-008 — AI Pipeline

**Django App:** `ai_pipeline`  
**Domain:** Core  
**Capabilities:** CAP-027, CAP-028, CAP-029, CAP-030, CAP-031, CAP-032  
**Requirements:** FR-AI-001 to FR-AI-007

#### Purpose
Mandatory PII scrubbing gate and AI inference pipeline. Every AI call routes through this context. Raw un-scrubbed text never reaches the AI provider or leaves the VNet.

#### Responsibilities
- PII scrubbing (NER for persons, phone numbers, email addresses, location identifiers) — non-bypassable gate (NFR-SEC-006)
- Sentiment classification (positive/negative/neutral/mixed)
- Topic clustering
- Language detection and translation (6 AU official languages)
- Misinformation flagging
- AI Assistant — conversational natural language queries against the dashboard (FR-AI-001)
- AI model governance: log every AI call with input hash, model version, confidence score, override flag (FR-AI-006)
- AI confidence threshold configuration (FR-AI-007)
- Graceful degradation when AI service unavailable (NFR-AVL-004)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `AICallLog` | Aggregate Root | Signal/record reference, call_type, input_hash (SHA-256 of scrubbed text), model_version, confidence, result, override_flag, timestamp; retained 7 years |
| `PIIScrubberLog` | Entity | Record reference, scrubber_version, pii_found (boolean), fields_scrubbed, timestamp |
| `AIAssistantSession` | Entity | Session ID, user, conversation_history (scrubbed), created_at, last_active_at |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/ai/classify/` | POST | Classify signal (sentiment + topic + misinformation) |
| `/api/v1/ai/translate/` | POST | Translate text |
| `/api/v1/ai/assistant/query/` | POST | AI Assistant natural language query |
| `/api/v1/ai/assistant/sessions/` | GET, POST | Manage assistant sessions |
| `/api/v1/ai/logs/` | GET | AI call log (admin only) |
| `/api/v1/ai/config/` | GET, PUT | AI thresholds and model config |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `AIClassificationCompleted` | Published | Classification result available |
| `PIIScrubberFailed` | Published | PII scrubbing failure — AI call blocked |
| `AIServiceUnavailable` | Published | AI provider unreachable — degraded mode |

#### Dependencies
- **External:** Azure AI Foundry / DeepSeek v4 (private endpoint, Managed Identity); Azure Key Vault (AI endpoint keys)
- **Internal:** BC-013 (Audit); BC-004 (Signal — consumes enrichment); BC-006 (Media Scanner — classification)

---

### BC-009 — Response Management

**Django App:** `response`  
**Domain:** Core  
**Capabilities:** CAP-039, CAP-040, CAP-041, CAP-042  
**Requirements:** FR-RSP-001 to FR-RSP-006

#### Purpose
Records, approves, and tracks response actions taken against triaged signals. Enforces maker-checker segregation of duties and SLA compliance.

#### Responsibilities
- Create response actions (type, target districts, assigned actor, timeline, description)
- Evidence upload (files, photos, links)
- Maker-checker approval: PENDING_APPROVAL → APPROVED / REJECTED
- Signal closure recording
- Response playbook management (versioned guidance by concern category)
- Complaint submission and resolution workflow (FR-RSP-005)
- Close-the-loop notification to original signal source where applicable (FR-RSP-006)
- Response effectiveness rating (1–5)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `ResponseAction` | Aggregate Root | Signal reference, action_type, target_districts, assigned_to, status (PENDING_APPROVAL / APPROVED / REJECTED / CLOSED), description, evidence, effectiveness_rating |
| `ResponseEvidence` | Entity | File reference, URL, description, uploaded_by |
| `ResponsePlaybook` | Aggregate Root | Concern category, version, content, status (Draft/Published/Archived) |
| `Complaint` | Aggregate Root | Type, description, contact (optional), linked_signal, assigned_to, resolution, resolution_date |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/responses/` | GET, POST | List / create response actions |
| `/api/v1/responses/{id}/` | GET, PUT, PATCH | Response detail |
| `/api/v1/responses/{id}/approve/` | POST | Approve response action |
| `/api/v1/responses/{id}/reject/` | POST | Reject response action |
| `/api/v1/responses/{id}/close/` | POST | Close signal via response |
| `/api/v1/responses/{id}/evidence/` | POST | Upload evidence |
| `/api/v1/playbooks/` | GET, POST | Response playbooks |
| `/api/v1/playbooks/{id}/` | GET, PUT | Playbook detail |
| `/api/v1/complaints/` | GET, POST | Complaints |
| `/api/v1/complaints/{id}/resolve/` | POST | Resolve complaint |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `ResponseActionCreated` | Published | New response action created |
| `ResponseActionApproved` | Published | Response action approved |
| `SignalClosed` | Published | Signal closed after approved response |
| `ComplaintSubmitted` | Published | New complaint recorded |

#### Dependencies
- **Internal:** BC-004 (Signal Collection — updates signal status); BC-007 (Triage — reads triage record); BC-014 (Notifications — close-the-loop, assignment); BC-013 (Audit); BC-011 (Documents — evidence files)
- **External:** Azure Blob Storage (evidence files)

---

### BC-010 — Reporting & Indicators

**Django App:** `reporting`  
**Domain:** Supporting  
**Capabilities:** CAP-034 to CAP-038, CAP-043 to CAP-045  
**Requirements:** FR-RPT-001 to FR-RPT-010

#### Purpose
Computes the 13 BIIM minimum indicators, generates insight reports, powers dashboards, and provides data exports. All computation uses formula-as-metadata (ADL-051).

#### Responsibilities
- Weekly computation of 13 BIIM indicators (BIIM-I-01 to BIIM-S-04); batch completes within 10 minutes
- National KPI dashboard (pre-aggregated, 15-minute cache refresh)
- Dynamic dashboard builder
- Geographic heatmap (FR-RPT-006)
- Read-only stakeholder dashboard (FR-RPT-010)
- AI-assisted executive summary for insight reports (via BC-008)
- Async PDF/XLSX insight report generation (queued via Service Bus; ≤3 min for 10,000 signals)
- Synchronous data export ≤5,000 records; async for larger sets
- SLA compliance report (FR-RPT-005)
- AI performance report (FR-RPT-008)
- Report storage, versioning, and distribution (FR-RPT-009)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `IndicatorFormula` | Aggregate Root | Indicator ID, formula (metadata), seeded by Africa CDC config package |
| `IndicatorResult` | Entity | Indicator ID, period, district, value, computed_at |
| `Report` | Aggregate Root | Type, period, status (PENDING/GENERATING/READY/FAILED), file_reference, version |
| `Dashboard` | Entity | Type, owner, widget_config (JSON), last_refreshed |
| `ExportJob` | Entity | Query params, status, file_reference, requested_by |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/reporting/dashboard/` | GET | National KPI dashboard |
| `/api/v1/reporting/indicators/` | GET | Indicator results |
| `/api/v1/reporting/indicators/compute/` | POST | Trigger manual computation |
| `/api/v1/reporting/reports/` | GET, POST | List / generate reports |
| `/api/v1/reporting/reports/{id}/` | GET | Report status and download URL |
| `/api/v1/reporting/exports/` | POST | Request data export |
| `/api/v1/reporting/exports/{id}/` | GET | Export job status |
| `/api/v1/reporting/geographic/` | GET | Geographic heatmap data |
| `/api/v1/reporting/stakeholder/` | GET | Stakeholder read-only dashboard |
| `/api/v1/reporting/sla/` | GET | SLA compliance report |
| `/api/v1/reporting/custom-dashboards/` | GET, POST, PUT | Dynamic dashboard builder |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `ReportGenerated` | Published | PDF/XLSX report ready |
| `IndicatorsComputed` | Published | Weekly batch computation complete |

#### Dependencies
- **Internal:** BC-004 (Signal — data source); BC-009 (Response — data source); BC-007 (Triage — SLA data); BC-008 (AI Pipeline — executive summary); BC-011 (Documents — report storage); BC-013 (Audit)
- **External:** Azure Service Bus (async report jobs); Azure Blob Storage (report files)

---

### BC-011 — Document Management

**Django App:** `documents`  
**Domain:** Supporting  
**Capabilities:** CAP-046  
**Requirements:** FR-DOC-001 to FR-DOC-003

#### Purpose
Operational document storage for playbooks, field checklists, SOPs, insight brief templates, and other programme documents.

#### Responsibilities
- Document upload and metadata management
- Version control and expiry date management
- Role-based access control for documents
- Document search and retrieval
- Pre-signed Azure Blob URL generation for secure downloads

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `Document` | Aggregate Root | Title, description, category, version, file_reference, access_roles, expiry_date, status |
| `DocumentVersion` | Entity | Version number, file_reference, uploaded_by, upload_date |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/documents/` | GET, POST | List / upload documents |
| `/api/v1/documents/{id}/` | GET, PUT, DELETE | Document detail |
| `/api/v1/documents/{id}/download/` | GET | Pre-signed download URL |
| `/api/v1/documents/{id}/versions/` | GET | Version history |
| `/api/v1/documents/search/` | GET | Full-text search |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `DocumentUploaded` | Published | New document or version uploaded |
| `DocumentExpired` | Published | Document passed expiry date |

#### Dependencies
- **Internal:** BC-001 (Identity — access control); BC-013 (Audit)
- **External:** Azure Blob Storage (file storage); pre-signed URLs

---

### BC-012 — Integration Services

**Django App:** `integrations`  
**Domain:** Supporting  
**Capabilities:** CAP-016, CAP-047, CAP-048, CAP-049  
**Requirements:** FR-API-001 to FR-API-006

#### Purpose
Manages all outbound integrations: BIIM-CAP daily sync, DHIS2 org unit import and indicator push, and API token lifecycle for external consumers.

#### Responsibilities
- BIIM-CAP outbound daily sync (aggregated anonymised data only; no individual records or PII; gated on signed DSA)
- API token lifecycle: create, rotate, revoke (tokens stored as bcrypt hashes only — never plaintext)
- Emergency API token revocation (WF-EX-003)
- DHIS2 org unit import wizard (FR-API-005; sole authoritative import path per ADL-044)
- DHIS2 aggregated indicator push (FR-API-004; BLOCKED pending ADL-029)
- API access logging (CAP-049)
- IP whitelist management for BIIM-CAP API access

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `APIToken` | Aggregate Root | Name, token_hash (bcrypt), scopes, ip_whitelist, expires_at, issued_to, status, revoked_at, revoked_by |
| `DHISConfig` | Entity | DHIS2 base URL, org unit mapping, indicator mapping, last_sync_at |
| `BIIMCAPConfig` | Entity | Endpoint URL, current_token_id, ip_whitelist, last_sync_at, sync_enabled |
| `IntegrationSyncLog` | Entity | Integration type, status, started_at, completed_at, records_sent, errors |
| `OrgUnit` | Entity | DHIS2 org unit tree (imported via wizard); self-referencing parent |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/integrations/tokens/` | GET, POST | List / create API tokens |
| `/api/v1/integrations/tokens/{id}/revoke/` | POST | Revoke token |
| `/api/v1/integrations/tokens/{id}/rotate/` | POST | Rotate token |
| `/api/v1/integrations/dhis2/config/` | GET, PUT | DHIS2 connection config |
| `/api/v1/integrations/dhis2/import-org-units/` | POST | Import DHIS2 org unit tree |
| `/api/v1/integrations/dhis2/push-indicators/` | POST | Push BIIM indicators to DHIS2 |
| `/api/v1/integrations/biimcap/config/` | GET, PUT | BIIM-CAP config |
| `/api/v1/integrations/biimcap/sync/` | POST | Trigger manual BIIM-CAP sync |
| `/api/v1/integrations/logs/` | GET | Integration sync logs |

**BIIM-CAP Outbound API (consumed by System B):**

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/biimcap/indicators/` | GET | Aggregated BIIM indicators (token + IP auth) |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `DHISSyncCompleted` | Published | DHIS2 sync job finished |
| `BIIMCAPSyncCompleted` | Published | BIIM-CAP sync job finished |
| `APITokenRevoked` | Published | Token revoked (triggers emergency notification) |

#### Dependencies
- **Internal:** BC-010 (Reporting — indicator data source for BIIM-CAP sync); BC-013 (Audit); BC-014 (Notifications — sync failure alerts)
- **External:** BIIM-CAP Platform (System B); DHIS2 Web API v2.36+; Azure Service Bus (daily sync trigger)

---

### BC-013 — Audit & Compliance

**Django App:** `audit`  
**Domain:** Shared  
**Capabilities:** CAP-050, CAP-051  
**Requirements:** FR-AUD-001 to FR-AUD-005

#### Purpose
Immutable append-only audit log for all state-changing operations across the entire system. Manages data retention, PII deletion, and WORM archival.

#### Responsibilities
- Record every state-changing operation system-wide (INSERT-only; no UPDATE or DELETE ever)
- Every audit event includes: event_type, actor_id, target_record_type, target_record_id, old_values (JSON), new_values (JSON), timestamp_utc, ip_address, session_id
- 12-month hot query window returning results within 5 seconds (NFR-AUD-002)
- CSV/JSON audit log export (NFR-AUD-003)
- 90-day hot tier in PostgreSQL; nightly WORM export to Azure Blob cold tier; 7-year retention
- PII deletion requests (right to erasure; soft-delete with retention flag)
- Read-access logging for high-risk signals (FR-AUD-005)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `AuditEvent` | Aggregate Root | INSERT-only; all fields from above; `archived` boolean; index on (actor_id, timestamp_utc, target_record_type) |
| `PIIDeletionRequest` | Entity | Requested_by, target_record, reason, approved_by, executed_at |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/audit/events/` | GET | Audit log query (admin only; paginated) |
| `/api/v1/audit/events/export/` | POST | Export audit log (CSV/JSON) |
| `/api/v1/audit/pii-deletion/` | POST | Request PII deletion |
| `/api/v1/audit/pii-deletion/{id}/approve/` | POST | Approve PII deletion |

#### Domain Events
_(None published — this is the terminal consumer of all events)_

#### Dependencies
- **All other bounded contexts** publish audit events to this context
- **External:** Azure Blob Storage (WORM archival container)

---

### BC-014 — Notification Service

**Django App:** `notifications`  
**Domain:** Shared  
**Capabilities:** CAP-008, CAP-009  
**Requirements:** FR-NOT-001 to FR-NOT-005

#### Purpose
Routes and dispatches notifications across email and SMS channels. Consumes domain events from other bounded contexts and translates them into templated messages.

#### Responsibilities
- Subscribe to domain events: SLA breach, assignment, escalation, system health, signal volume surge, close-the-loop
- Route notifications to appropriate channel (email via Azure Communication Services, SMS via Africa's Talking)
- Template rendering per event type and recipient language (6 AU official languages)
- User notification preferences (FR-NOT-004)
- Notification log for audit
- Retry on delivery failure (via Azure Service Bus dead-letter queue)

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `NotificationLog` | Aggregate Root | Event_type, recipient_id, channel, status, sent_at, error_message |
| `UserNotificationPreference` | Entity | User, event_type, channel_preference, enabled |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/notifications/preferences/` | GET, PUT | Notification preferences |
| `/api/v1/notifications/log/` | GET | Notification history |

#### Domain Events

| Event | Consumed From |
|---|---|
| `SLABreached` | BC-007 (Triage) |
| `SignalAssigned` | BC-007 (Triage) |
| `SignalEscalated` | BC-007 (Triage) |
| `ResponseActionApproved` | BC-009 (Response) |
| `SignalClosed` | BC-009 (Response) |
| `ReportGenerated` | BC-010 (Reporting) |
| `APITokenRevoked` | BC-012 (Integrations) |
| `BIIMCAPSyncCompleted` | BC-012 (Integrations) |

#### Dependencies
- **External:** Azure Communication Services (email); Africa's Talking (SMS); Azure Service Bus (`notification-dispatch` topic)
- **Internal:** BC-002 (Config — notification templates); BC-013 (Audit)

---

### BC-015 — Backup & Recovery

**Django App:** `backup`  
**Domain:** Shared  
**Capabilities:** CAP-007  
**Requirements:** FR-BAK-001 to FR-BAK-003

#### Purpose
Orchestrates automated daily backups and provides recovery procedures within the 4-hour RTO and 24-hour RPO objectives.

#### Responsibilities
- Schedule daily backup at 02:00 UTC
- Backup PostgreSQL (pg_dump), Azure Blob containers (Azure Backup), Redis RDB
- Store encrypted backups in Azure Backup Vault (AES-256; same-region per ADL-042)
- Validate backup integrity after creation
- System configuration export/import (FR-BAK-003)
- Recovery procedure execution within RTO 4h

#### Owned Data

| Entity | Type | Notes |
|---|---|---|
| `BackupRecord` | Aggregate Root | Job ID, type, status, file_name, size_bytes, checksum, destination, retention_until, timestamp |

#### Owned APIs

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/v1/backup/records/` | GET | Backup history |
| `/api/v1/backup/trigger/` | POST | Manual backup trigger (admin only) |
| `/api/v1/backup/config/export/` | GET | System configuration export |
| `/api/v1/backup/config/import/` | POST | System configuration import |

#### Domain Events

| Event | Direction | Trigger |
|---|---|---|
| `BackupCompleted` | Published | Daily backup succeeds |
| `BackupFailed` | Published | Backup failure — triggers alert |

#### Dependencies
- **External:** Azure Backup Vault; Azure Blob Storage; PostgreSQL
- **Internal:** BC-013 (Audit); BC-014 (Notifications — backup failure alerts)

---

## 4. Context Relationship Diagram

```
                           ┌──────────────────────┐
                           │   BC-001 USERS       │
                           │   Identity & Access   │
                           └──────────┬───────────┘
                                      │ auth
                    ┌─────────────────┼─────────────────┐
                    │                 │                  │
          ┌─────────▼──────┐  ┌───────▼──────┐  ┌──────▼──────────┐
          │ BC-003 FORMS   │  │ BC-002 CONFIG │  │ BC-015 BACKUP   │
          └─────────┬──────┘  └──────────────┘  └─────────────────┘
                    │ form definitions
          ┌─────────▼────────────────────────────────────┐
          │              BC-004 SIGNALS                  │
          │              Signal Collection               │
          └───┬──────────────────────────────────────────┘
              │ ▲ inbound normalised messages
     ┌────────┘ └──────────────────────────────────┐
     │                                              │
┌────▼──────────┐   ┌──────────────┐   ┌───────────▼──────┐
│ BC-005        │   │ BC-006       │   │ BC-007 TRIAGE     │
│ CHANNELS      │   │ MEDIA SCAN   │   │ Triage &          │
│ (WhatsApp,    │   │              │   │ Classification    │
│  SMS, IVR)    │   └──────┬───────┘   └───────┬──────────┘
└───────────────┘          │                   │
                           │ classify           │ AI suggestions
                           ▼                   ▼
                   ┌────────────────────────────────────┐
                   │    BC-008 AI PIPELINE              │
                   │    PII Scrubber + AI Inference     │
                   └────────────────────────────────────┘
                                     │
                           ┌─────────▼──────────┐
                           │  BC-009 RESPONSE   │
                           │  Response Mgmt     │
                           └─────────┬──────────┘
                                     │
                           ┌─────────▼──────────┐
                           │  BC-010 REPORTING  │
                           │  KPIs & Reports    │
                           └─────────┬──────────┘
                                     │ indicators
                           ┌─────────▼──────────┐
                           │  BC-012 INTEGRATIONS│
                           │  DHIS2 + BIIM-CAP  │
                           └────────────────────┘

    Cross-cutting (consumed by all):
    BC-011 Documents | BC-013 Audit | BC-014 Notifications
```

---

## 5. Assumptions

| ID | Assumption |
|---|---|
| A-001 | Each bounded context maps to exactly one Django application |
| A-002 | No direct cross-application model imports; cross-context data access via service layer or events |
| A-003 | Django signals (Python) are used for synchronous in-process event propagation; Azure Service Bus for asynchronous and out-of-process |
| A-004 | The `audit` context is a dependency of all other contexts; it must be initialised first |

---

*Next: BIIM-P0-03 Django App Catalog*

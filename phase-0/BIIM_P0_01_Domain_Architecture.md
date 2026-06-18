# BIIM NIMS — Domain Architecture Document

**Document ID:** BIIM-P0-01  
**Phase:** Phase 0 — Domain Modeling and Implementation Architecture  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_Capability_Map_Scope_Matrix.xlsx
- BIIM_Functional_Requirements.xlsx
- BIIM_Workflow_Catalog.xlsx
- BIIM_AAS_Application_Architecture_Spec.docx
- BIIM_DAS_Data_Architecture_Spec.docx
- BIIM_SBP_Solution_Blueprint.docx

---

## 1. Purpose

This document defines the Domain Architecture for the BIIM NIMS (National Infodemic Management System). It identifies the business domains, classifies them by strategic importance, and establishes the domain boundaries that govern all subsequent implementation decisions.

No code may be generated before this document is approved.

---

## 2. System Context

NIMS is the member-state-facing platform of the BIIM (Behavioural Insights and Infodemic Management) initiative, led by Africa CDC's RCCE and SBC Directorate. It enables national programme teams to:

- Collect infodemic signals from communities, media, and partner systems
- Triage, classify, and analyse signals using AI assistance
- Coordinate and record national responses
- Generate structured insight reports and compute the 13 BIIM minimum indicators
- Share aggregated anonymised data with the continental BIIM-CAP platform and national DHIS2 instances

**Deployment model:** Single-tenant per member state. Each member state receives its own isolated Azure subscription.

**Architecture pattern:** Containerised modular monolith (startup phase), with module boundaries designed for future microservice decomposition.

**Backend stack:** Django 5.x + Django REST Framework + PostgreSQL 16  
**Mobile stack:** React Native (Expo bare workflow) + TypeScript + WatermelonDB  
**Infrastructure:** Azure Container Apps, Azure AI Foundry (DeepSeek v4), Azure Service Bus, Azure Blob Storage

---

## 3. Domain Classification

Domains are classified using Domain-Driven Design (DDD) strategic patterns:

| Classification | Meaning |
|---|---|
| **Core Domain** | Primary business differentiator; highest investment, owned fully by NIMS |
| **Supporting Domain** | Enables core; important but not the primary differentiator |
| **Shared Domain** | Cross-cutting concerns used by multiple domains |
| **External Domain** | Outside NIMS boundary; accessed via integration contracts |

---

## 4. Core Domains

Core domains represent the primary business value of NIMS. They are where the system's differentiation lies and receive the highest design investment.

### 4.1 Signal Intelligence Domain

**Strategic classification:** Core  
**Capabilities:** CAP-010 to CAP-016, CAP-021 to CAP-031  
**Workflows:** WF-006, WF-007, WF-008, WF-009, WF-010, WF-011, WF-012

This domain covers the full lifecycle of an infodemic signal — from first capture through AI-assisted analysis to triage outcome. It is the heart of NIMS's mission.

**Subdomains:**

| Subdomain | Responsibility |
|---|---|
| Signal Intake | Receiving, validating, deduplicating, and persisting signals from all channels |
| Inbound Channel Adapters | Adapting raw input (WhatsApp, SMS, IVR, web, anonymous submission) into canonical Signal records |
| Media Scanning | Scheduled scanning of news sources and (Phase 1.5) social media platforms |
| AI Analysis Pipeline | PII scrubbing gate + AI calls for sentiment, topic clustering, translation, misinformation flagging, and AI assistant queries |
| Triage & Classification | Assigning risk level and concern category; managing signal state machine; SLA clock management |

**Aggregate Roots:** `Signal`, `MediaScanResult`  
**Key invariants:**
- Signal content fields are immutable after initial write (ADL-047)
- Every AI call is gated by mandatory PII scrubbing (NFR-SEC-006); if scrubbing fails, the AI call is blocked
- Signal status machine is the single source of truth for signal lifecycle

### 4.2 Response Management Domain

**Strategic classification:** Core  
**Capabilities:** CAP-039 to CAP-042  
**Workflows:** WF-013, WF-014

This domain governs how NIMS programme teams record, approve, and track responses to triaged signals. It enforces maker-checker segregation of duties and 48-hour SLA compliance.

**Subdomains:**

| Subdomain | Responsibility |
|---|---|
| Response Action Management | Creating, approving, and recording response actions with evidence uploads |
| SLA Monitoring | Tracking 48-hour SLA deadlines, detecting breaches, triggering escalations |
| Playbook Management | Versioned operational guidance linked to concern categories and risk levels |
| Feedback Loop Closure | Tracking signal closure after effective response; close-the-loop notifications |

**Aggregate Roots:** `ResponseAction`, `ResponsePlaybook`  
**Key invariants:**
- Maker-checker: the actor who creates a ResponseAction cannot also approve it (SoD control)
- SLA breach automatically triggers escalation to National RCCE Coordinator
- Signal can only be closed if an approved ResponseAction exists

---

## 5. Supporting Domains

Supporting domains enable core domain operations but are not primary differentiators.

### 5.1 Form Management Domain

**Strategic classification:** Supporting  
**Capabilities:** CAP-018, CAP-019, CAP-020  
**Workflows:** WF-005  
**Functional Requirements:** FR-FRM-001 to FR-FRM-007

This domain provides the no-code form builder used to define signal collection instruments. Forms are versioned, assigned to users/districts, and rendered offline in the mobile app.

**Subdomains:**

| Subdomain | Responsibility |
|---|---|
| Form Definition | Creating and editing survey forms with up to 50 fields and 18+ field types |
| Form Versioning | Maintaining form history; published forms are immutable; new versions create new drafts |
| Form Distribution | Assigning forms to users, roles, or districts; making forms available offline |

**Aggregate Root:** `Form`, `FormVersion`  
**Key invariants:**
- Published forms cannot be edited; changes create a new version
- A form must be approved before it can be assigned to field users

### 5.2 Reporting & Indicators Domain

**Strategic classification:** Supporting  
**Capabilities:** CAP-034 to CAP-038, CAP-043 to CAP-045  
**Workflows:** WF-015  
**Functional Requirements:** FR-RPT-001 to FR-RPT-010

This domain computes the 13 BIIM minimum indicators, generates insight reports, and provides dashboards at national and district level.

**Subdomains:**

| Subdomain | Responsibility |
|---|---|
| KPI Engine | Weekly computation of the 13 BIIM indicators using formula-as-metadata (ADL-051) |
| Dashboard Builder | National dashboard, dynamic dashboard builder, geographic map view, stakeholder read-only view |
| Report Generation | Async PDF/XLSX insight report generation with AI-assisted executive summary |
| Data Export | Synchronous CSV/Excel export (≤5,000 records); async for larger datasets via Service Bus |

**Aggregate Root:** `Report`, `IndicatorResult`  
**Key invariants:**
- Indicator formulae are stored as structured metadata, not hardcoded; evaluated at generation time
- Reports are versioned and stored; once generated they are immutable
- Stakeholder dashboard renders from pre-aggregated cache (15-minute refresh)

---

## 6. Shared Domains

Shared domains provide cross-cutting capabilities used by all other domains.

### 6.1 Identity & Access Domain

**Strategic classification:** Shared  
**Capabilities:** CAP-001 to CAP-004  
**Workflows:** WF-003  
**Functional Requirements:** FR-UAM-001 to FR-UAM-012

Manages user accounts, roles, RBAC enforcement, MFA, session management, and governance document acceptance. Integrates with Microsoft Entra ID (Africa CDC tenant) for authentication.

**Aggregate Root:** `UserAccount`, `GovernanceAcceptance`  
**Key invariants:**
- MFA is mandatory from day one; a 7-day grace period is enforced via Conditional Access
- Role assignments are non-delegatable; users cannot grant their own role to others
- Governance document (DSA, API Access Policy, National Data Governance SOP) acceptance is recorded with version, timestamp, and IP address

### 6.2 System Configuration Domain

**Strategic classification:** Shared  
**Capabilities:** CAP-005 to CAP-009  
**Workflows:** WF-004  
**Functional Requirements:** FR-CFG-001 to FR-CFG-009

Manages system-wide settings: country branding, reference data (disease categories, concern types, reporter types, language codes, gender, age groups), SLA thresholds, notification templates, language/locale, and module feature toggles.

**Aggregate Root:** `SystemConfig`, `ReferenceList`  
**Key invariants:**
- All configurable parameters are changeable via admin UI or environment variables without code deployment
- Feature toggles control module availability per deployment

### 6.3 Audit & Compliance Domain

**Strategic classification:** Shared  
**Capabilities:** CAP-050, CAP-051  
**Functional Requirements:** FR-AUD-001 to FR-AUD-005

Maintains the immutable append-only audit log covering all state-changing operations across the entire system. Manages PII deletion requests and data retention enforcement.

**Aggregate Root:** `AuditEvent`  
**Key invariants:**
- AuditEvent is INSERT-only; no UPDATE or DELETE is permitted at any layer
- Every state-changing action must produce an AuditEvent before the operation is committed
- 90-day hot tier in PostgreSQL; cold archival to Azure Blob WORM container; minimum 7-year retention

### 6.4 Notification Domain

**Strategic classification:** Shared  
**Capabilities:** CAP-008, CAP-009  
**Functional Requirements:** FR-NOT-001 to FR-NOT-005

Dispatches notifications (email, SMS) across multiple channels. Subscribes to the `notification-dispatch` Service Bus topic; routes messages to Azure Communication Services (email) or Africa's Talking (SMS).

**Aggregate Root:** `NotificationLog`  
**Key invariants:**
- Every dispatched notification is logged in NotificationLog for audit
- Notification templates are configurable per event type and per language (6 AU official languages)

---

## 7. External Domains

External domains are outside the NIMS boundary. NIMS interacts with them via defined integration contracts.

| External Domain | System | Direction | Contract |
|---|---|---|---|
| Continental Analytics | BIIM-CAP (System B) | Outbound (daily sync) | REST API, Bearer token + IP whitelist; aggregated anonymised data only; gated on signed DSA |
| National Health Information | DHIS2 | Bidirectional | DHIS2 Web API v2.36+; inbound org unit import; outbound aggregated indicator push; BLOCKED (ADL-029) |
| AI Inference | Azure AI Foundry / DeepSeek v4 | Outbound (internal VNet) | Private endpoint; Managed Identity; PII scrubbing mandatory gate |
| Communication Gateway | WhatsApp Business API (Meta) | Inbound webhook | HTTPS webhook; Meta API access token in Key Vault |
| Communication Gateway | Africa's Talking (SMS) | Bidirectional | HTTPS; credentials in Key Vault; BLOCKED pending pilot credentials (ADL-030) |
| Communication Gateway | Azure Communication Services | Outbound (email) | Managed Identity |

---

## 8. Domain Interaction Map

```
┌─────────────────────────────────────────────────────────────────┐
│                         EXTERNAL DOMAINS                        │
│  WhatsApp API │ SMS Gateway │ IVR System │ Anonymous Web Form   │
└───────────────────────────┬─────────────────────────────────────┘
                            │ inbound signals
                            ▼
┌───────────────────────────────────────────────────────┐
│              SIGNAL INTELLIGENCE DOMAIN (Core)        │
│  Inbound Channel Adapters → Signal Intake → Triage    │
│  Media Scanner → AI Analysis Pipeline                 │
└───────────────────────┬───────────────────────────────┘
                        │ triaged signals
                        ▼
┌───────────────────────────────────────────────────────┐
│            RESPONSE MANAGEMENT DOMAIN (Core)          │
│  Response Actions → SLA Monitoring → Playbooks        │
└───────────────────────┬───────────────────────────────┘
                        │ closed/responded signals
                        ▼
┌───────────────────────────────────────────────────────┐
│         REPORTING & INDICATORS DOMAIN (Supporting)    │
│  KPI Engine → Dashboards → Reports → Data Export      │
└───────────────────────┬───────────────────────────────┘
                        │ aggregated indicators
                        ▼
┌───────────────────────────────────────────────────────┐
│               EXTERNAL DOMAINS                        │
│  BIIM-CAP │ DHIS2 │ Azure AI Foundry                  │
└───────────────────────────────────────────────────────┘

       ┌──────────────────────────────────────┐
       │         SHARED DOMAINS               │
       │  Identity & Access                   │
       │  System Configuration                │
       │  Audit & Compliance (cross-cutting)  │
       │  Notification                        │
       └──────────────────────────────────────┘
       (consumed by all domains above)

       ┌──────────────────────────────────────┐
       │         SUPPORTING DOMAIN            │
       │  Form Management                     │
       │  (feeds Signal Intake)               │
       └──────────────────────────────────────┘
```

---

## 9. Domain-to-Capability Coverage

| Domain | Capabilities Covered | FR Modules Covered |
|---|---|---|
| Signal Intelligence | CAP-010–016, CAP-021–031 | SIG, INB, MED, TRG, AI |
| Response Management | CAP-039–042 | RSP |
| Form Management | CAP-018–020 | FRM |
| Reporting & Indicators | CAP-034–038, CAP-043–045 | RPT |
| Identity & Access | CAP-001–004 | UAM |
| System Configuration | CAP-005–009 | CFG |
| Audit & Compliance | CAP-050–051 | AUD, BAK |
| Notification | CAP-008–009 | NOT |

**Out of MVP (tracked for Phase 1.5):**
- CAP-012 (WhatsApp/SMS free-text ingestion — architecture complete; blocked pending credentials ADL-030)
- CAP-014 (Community Radio — Phase 1.5)
- CAP-017 (Partner API Feeds — Phase 1.5)
- CAP-033 (Vaccine Safety Sentiment Model — Phase 2)

---

## 10. Architecture Principles Confirmed

| Principle | Decision | Source |
|---|---|---|
| One bounded context per Django application | No cross-app direct model access | DDD |
| Signal immutability after write | INSERT-only content fields | ADL-047 |
| PII scrubbing is a hard gate | No configuration can bypass it | NFR-SEC-006 |
| Audit log is INSERT-only | No UPDATE/DELETE on AuditEvent ever | FR-AUD-001 |
| Indicator formulae as metadata | Not hardcoded; evaluated at generation time | ADL-051 |
| Feature toggles for Phase 1.5 capabilities | Modules deployable but toggled off | CAD-008 |
| One Django app = one bounded context | Derived from domain, not from screens | DDD |

---

## 11. Assumptions

| ID | Assumption |
|---|---|
| A-001 | Backend language is Django/DRF (Python) as mandated by project instructions, overriding Node.js/TypeScript reference in the Engineering Handover Pack |
| A-002 | Microsoft Entra ID integration will be implemented via `django-auth-adfs` or equivalent OIDC library |
| A-003 | WhatsApp Business API credentials will be provided per member state before channel activation |
| A-004 | DHIS2 indicator mapping (ADL-029) will be resolved before the DHIS2 integration is activated |
| A-005 | The 13 BIIM indicator formulae will be seeded from a configuration package provided by Africa CDC |

---

## 12. Open Issues

| ID | Issue | Impact | Owner |
|---|---|---|---|
| OI-001 | Social media API credentials not obtained (OQ-015) | Phase 1.5 Media Scanner cannot be activated | Africa CDC |
| OI-002 | DHIS2 indicator mapping not complete (ADL-029) | FR-API-004 and FR-API-005 cannot be activated | Africa CDC + Member State |
| OI-003 | Azure subscription vending and IPAM allocation (SOI-001/SOI-011) | Deployment cannot begin without this | Africa CDC IT |
| OI-004 | PII scrubbing NER model validation for 6 AU languages (SOI-003) | AI pipeline cannot go live | Africa CDC AI Team |

---

## 13. Generated Artifacts Summary

| Artifact | ID | Status |
|---|---|---|
| Domain Architecture Document | BIIM-P0-01 | ✅ Complete |
| Bounded Context Map | BIIM-P0-02 | Pending |
| Django App Catalog | BIIM-P0-03 | Pending |
| React Native Feature Catalog | BIIM-P0-04 | Pending |
| Service Catalog | BIIM-P0-05 | Pending |
| Domain Traceability Matrix | BIIM-P0-06 | Pending |

---

*Next: BIIM-P0-02 Bounded Context Map*

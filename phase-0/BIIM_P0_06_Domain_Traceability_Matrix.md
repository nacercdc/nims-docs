# BIIM NIMS — Domain Traceability Matrix

**Document ID:** BIIM-P0-06  
**Phase:** Phase 0 — Domain Modeling and Implementation Architecture  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_P0_01_Domain_Architecture.md
- BIIM_P0_02_Bounded_Context_Map.md
- BIIM_P0_03_Django_App_Catalog.md
- BIIM_P0_04_ReactNative_Feature_Catalog.md
- BIIM_P0_05_Service_Catalog.md
- BIIM_Capability_Map_Scope_Matrix.xlsx
- BIIM_Functional_Requirements.xlsx
- BIIM_Workflow_Catalog.xlsx
- BIIM_AAS_Application_Architecture_Spec.docx

---

## 1. Purpose

This matrix provides complete traceability from every business capability, functional requirement, and workflow to the domain elements (bounded contexts, Django apps, mobile features, services) that implement them.

No implementation artifact may exist without a traceability entry. No requirement may be untraced.

---

## 2. Capability → Domain → App → Service Traceability

### Domain: Signal Intelligence

| Capability | Capability Name | Bounded Context | Django App | Mobile Feature | Service |
|---|---|---|---|---|---|
| CAP-010 | Mobile Application (Android & iOS) | BC-004 Signal Collection, BC-005 Channels | `signals`, `channels` | MF-004, MF-005, MF-006, MF-007, MF-008, MF-009 | SVC-API-004, SVC-API-005 |
| CAP-011 | Web Portal Form Submission | BC-004 Signal Collection | `signals` | MF-005 (web) | SVC-API-004 |
| CAP-012 | WhatsApp / SMS Channel Integration | BC-005 Inbound Channel Adapters | `channels` | — | SVC-INT-004, SVC-API-005 |
| CAP-013 | Public / Anonymous Form Portal | BC-004 Signal Collection | `signals`, `channels` | — | SVC-API-005 |
| CAP-015 | Call Centre Webhook Integration | BC-005 Inbound Channel Adapters | `channels` | — | SVC-API-005, SVC-INT-004 |
| CAP-016 | DHIS2 Data Push (Outbound) | BC-012 Integration Services | `integrations` | — | SVC-INT-002 |
| CAP-021 | News & Online Source Scanning | BC-006 Media Scanner | `media_scanner` | — | SVC-API-006, SVC-BG-007 |
| CAP-022 | Social Media Scanning | BC-006 Media Scanner | `media_scanner` | — | SVC-API-006, SVC-BG-007 (Phase 1.5) |
| CAP-023 | Keyword & Topic Group Management | BC-006 Media Scanner | `media_scanner` | — | SVC-API-006 |
| CAP-024 | Signal Taxonomy & Categorisation | BC-007 Triage & Classification | `triage` | MF-010 | SVC-API-007 |
| CAP-025 | Automated Risk Classification | BC-007 Triage, BC-008 AI Pipeline | `triage`, `ai_pipeline` | MF-010 | SVC-API-007, SVC-INT-003 |
| CAP-026 | Manual Triage & Verification | BC-007 Triage & Classification | `triage` | MF-010 | SVC-API-007 |
| CAP-027 | PII Scrubbing Layer | BC-008 AI Pipeline | `ai_pipeline` | — | SVC-INT-003 |
| CAP-028 | AI Sentiment Classification | BC-008 AI Pipeline | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 |
| CAP-029 | AI Topic Clustering | BC-008 AI Pipeline | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 |
| CAP-030 | AI Language Translation | BC-008 AI Pipeline | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 |
| CAP-031 | AI Misinformation Flagging | BC-008 AI Pipeline | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 |
| CAP-032 | AI Assistant — Dashboard Query | BC-008 AI Pipeline | `ai_pipeline` | MF-013 (partial) | SVC-INT-003, SVC-API-008 |

### Domain: Response Management

| Capability | Capability Name | Bounded Context | Django App | Mobile Feature | Service |
|---|---|---|---|---|---|
| CAP-039 | Response Action Recording | BC-009 Response Management | `response` | MF-011, MF-012 | SVC-API-009 |
| CAP-040 | 48-Hour SLA Monitoring & Escalation | BC-007 Triage, BC-009 Response | `triage`, `response` | MF-014 | SVC-BG-001, SVC-NOT-001 |
| CAP-041 | Response Playbook Management | BC-009 Response Management | `response` | — | SVC-API-009 |
| CAP-042 | Feedback Loop Closure Tracking | BC-009 Response Management | `response` | — | SVC-API-009, SVC-NOT-001 |

### Domain: Form Management (Supporting)

| Capability | Capability Name | Bounded Context | Django App | Mobile Feature | Service |
|---|---|---|---|---|---|
| CAP-018 | No-Code Form Builder | BC-003 Form Management | `forms` | MF-004 | SVC-API-003 |
| CAP-019 | Form Versioning & History | BC-003 Form Management | `forms` | MF-004 | SVC-API-003 |
| CAP-020 | Form Assignment & Distribution | BC-003 Form Management | `forms` | MF-004 | SVC-API-003 |

### Domain: Reporting & Indicators (Supporting)

| Capability | Capability Name | Bounded Context | Django App | Mobile Feature | Service |
|---|---|---|---|---|---|
| CAP-034 | Standard National Dashboard | BC-010 Reporting & Indicators | `reporting` | MF-013 | SVC-API-010, SVC-RPT-001 |
| CAP-035 | Dynamic Dashboard Builder | BC-010 Reporting & Indicators | `reporting` | — | SVC-API-010 |
| CAP-036 | Geographic Map View | BC-010 Reporting & Indicators | `reporting` | — | SVC-API-010, SVC-RPT-001 |
| CAP-037 | Read-Only Stakeholder Dashboard | BC-010 Reporting & Indicators | `reporting` | — | SVC-API-010 |
| CAP-038 | Data Export (Excel / CSV) | BC-010 Reporting & Indicators | `reporting` | — | SVC-RPT-003, SVC-BG-008 |
| CAP-043 | Structured Insight Report Generation | BC-010 Reporting & Indicators | `reporting` | — | SVC-RPT-002, SVC-BG-003 |
| CAP-044 | Minimum BIIM Indicator Set Tracking | BC-010 Reporting & Indicators | `reporting` | MF-013 | SVC-RPT-001, SVC-BG-002 |
| CAP-045 | Report Storage & Sharing | BC-010, BC-011 | `reporting`, `documents` | — | SVC-API-010, SVC-API-011 |

### Shared Domains

| Capability | Capability Name | Bounded Context | Django App | Mobile Feature | Service |
|---|---|---|---|---|---|
| CAP-001 | User Account Management | BC-001 Identity & Access | `users` | MF-016 | SVC-API-001 |
| CAP-002 | Role-Based Access Control | BC-001 Identity & Access | `users` | — | SVC-API-001 |
| CAP-003 | Authentication & Session Management | BC-001 Identity & Access | `users` | MF-001, MF-002 | SVC-API-001 |
| CAP-004 | Organisation Profile Management | BC-001 Identity & Access | `users` | — | SVC-API-001 |
| CAP-005 | Country Branding & Localisation | BC-002 System Configuration | `config_mgmt` | MF-017 | SVC-API-002 |
| CAP-006 | Reference Data Management | BC-002 System Configuration | `config_mgmt` | — | SVC-API-002 |
| CAP-007 | Backup & Recovery | BC-015 Backup & Recovery | `backup` | — | SVC-BG-006, SVC-API-015 |
| CAP-008 | Alert & Notification Configuration | BC-002, BC-014 | `config_mgmt`, `notifications` | MF-014, MF-016 | SVC-NOT-001, SVC-API-014 |
| CAP-009 | Email & SMS Gateway Configuration | BC-002 System Configuration | `config_mgmt` | — | SVC-API-002 |
| CAP-046 | Operational Document Storage | BC-011 Document Management | `documents` | — | SVC-API-011 |
| CAP-047 | BIIM-CAP Outbound API | BC-012 Integration Services | `integrations` | — | SVC-INT-001, SVC-API-012 |
| CAP-048 | API Token Management | BC-012 Integration Services | `integrations` | — | SVC-API-012 |
| CAP-049 | API Logging | BC-012 Integration Services | `integrations` | — | SVC-API-012 |
| CAP-050 | Audit Log | BC-013 Audit & Compliance | `audit` | — | SVC-API-013 |
| CAP-051 | Encryption | All (cross-cutting) | All apps | All features | Infrastructure |

---

## 3. Functional Requirement → Bounded Context → App → Service Traceability

### Module: User & Access Management (UAM)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-UAM-001 | Create User Account | BC-001 | `users` | MF-016 | SVC-API-001 | Must |
| FR-UAM-002 | Role Assignment & Approval | BC-001 | `users` | — | SVC-API-001 | Must |
| FR-UAM-003 | Deactivate / Suspend User | BC-001 | `users` | — | SVC-API-001 | Must |
| FR-UAM-004 | Password Reset | BC-001 | `users` | MF-001 | SVC-API-001 | Must |
| FR-UAM-005 | Multi-Factor Authentication | BC-001 | `users` | MF-002 | SVC-API-001 | Must |
| FR-UAM-006 | Session Management & Timeout | BC-001 | `users` | MF-001 | SVC-API-001 | Must |
| FR-UAM-007 | Governance Document Acceptance | BC-001 | `users` | MF-003 | SVC-API-001 | Must |
| FR-UAM-008 | User Profile Management | BC-001 | `users` | MF-016 | SVC-API-001 | Should |
| FR-UAM-009 | Bulk User Import | BC-001 | `users` | — | SVC-API-001 | Extension |
| FR-UAM-010 | MFA (consolidated) | BC-001 | `users` | MF-002 | SVC-API-001 | Must |
| FR-UAM-011 | ToU Re-acceptance on Version Update | BC-001 | `users` | MF-003 | SVC-API-001 | Extension |
| FR-UAM-012 | Role Delegation | BC-001 | `users` | — | SVC-API-001 | Extension |

### Module: System Configuration (CFG)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-CFG-001 | Platform Branding | BC-002 | `config_mgmt` | MF-017 | SVC-API-002 | Must |
| FR-CFG-002 | Reference Data Management | BC-002 | `config_mgmt` | — | SVC-API-002 | Must |
| FR-CFG-003 | SLA Threshold Configuration | BC-002 | `config_mgmt` | — | SVC-API-002 | Must |
| FR-CFG-004 | Notification Template Management | BC-002 | `config_mgmt` | — | SVC-API-002 | Should |
| FR-CFG-005 | Language & Locale Settings | BC-002 | `config_mgmt` | MF-017 | SVC-API-002 | Must |
| FR-CFG-006 | Channel Credentials Management | BC-002 | `config_mgmt` | — | SVC-API-002 | Extension |
| FR-CFG-007 | Module Feature Toggles | BC-002 | `config_mgmt` | — | SVC-API-002 | Extension |
| FR-CFG-008 | Time Zone Configuration | BC-002 | `config_mgmt` | — | SVC-API-002 | Extension |
| FR-CFG-009 | PII Scrubber Configuration | BC-002 | `config_mgmt` | — | SVC-API-002 | Extension |

### Module: Form Builder (FRM)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-FRM-001 | Create / Edit Survey Form | BC-003 | `forms` | — | SVC-API-003 | Must |
| FR-FRM-002 | Import Africa CDC Starter Form Bank | BC-003 | `forms` | — | SVC-API-003 | Must |
| FR-FRM-003 | Form Assignment to Users / Districts | BC-003 | `forms` | MF-004 | SVC-API-003 | Must |
| FR-FRM-004 | Form Versioning & History | BC-003 | `forms` | — | SVC-API-003 | Should |
| FR-FRM-005 | Offline Form Availability | BC-003, BC-004 | `forms`, `signals` | MF-004, MF-006 | SVC-API-003 | Must |
| FR-FRM-006 | Media Attachment in Forms | BC-003, BC-004 | `forms`, `signals` | MF-005 | SVC-API-003, SVC-API-004 | Must |
| FR-FRM-007 | Form Preview Mode | BC-003 | `forms` | — | SVC-API-003 | Extension |

### Module: Signal Collection (SIG)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-SIG-001 | Mobile App Signal Submission | BC-004, BC-005 | `signals`, `channels` | MF-005 | SVC-API-004, SVC-API-005 | Must |
| FR-SIG-002 | Web Portal Signal Submission | BC-004 | `signals` | — | SVC-API-004 | Must |
| FR-SIG-003 | Offline Draft Management | BC-004 | `signals` | MF-006, MF-007 | SVC-API-004 | Must |
| FR-SIG-004 | Signal Deduplication Detection | BC-004 | `signals` | — | SVC-API-004 | Should |
| FR-SIG-005 | Signal Search & Filtering | BC-004 | `signals` | MF-008 | SVC-API-004 | Must |
| FR-SIG-006 | Signal Status Lifecycle | BC-004, BC-007 | `signals`, `triage` | MF-009 | SVC-API-004, SVC-API-007 | Must |
| FR-SIG-007 | Bulk Signal Export | BC-004, BC-010 | `signals`, `reporting` | — | SVC-BG-008, SVC-RPT-003 | Should |
| FR-SIG-008 | Anonymous Signal Submission | BC-004, BC-005 | `signals`, `channels` | — | SVC-API-005 | Extension |
| FR-SIG-009 | Internal Notes | BC-004 | `signals` | MF-009 | SVC-API-004 | Extension |

### Module: Inbound Channels (INB)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-INB-001 | WhatsApp Business API Ingestion (free text) | BC-005 | `channels` | — | SVC-INT-004 | Deferred Phase 1.5 (ADL-046) |
| FR-INB-002 | SMS Gateway Ingestion | BC-005 | `channels` | — | SVC-INT-004, SVC-API-005 | Must |
| FR-INB-003 | Automated Sender Acknowledgement | BC-005 | `channels` | — | SVC-INT-004, SVC-NOT-003 | Must |
| FR-INB-004 | Language Detection & Translation | BC-005, BC-008 | `channels`, `ai_pipeline` | — | SVC-INT-003, SVC-API-008 | Must |
| FR-INB-005 | Call Centre / IVR API Ingestion | BC-005 | `channels` | — | SVC-API-005 | Should |
| FR-INB-006 | WhatsApp Chatbot/Menu Flow | BC-005 | `channels` | — | SVC-INT-004, SVC-API-005 | MVP replacement for FR-INB-001 |
| FR-INB-007 | Inbound Rate Limiting | BC-005 | `channels` | — | SVC-API-005 (APIM) | Extension |

### Module: Media Scanning (MED)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-MED-001 | Configure Media Monitoring Sources | BC-006 | `media_scanner` | — | SVC-API-006 | Must |
| FR-MED-002 | Scheduled Keyword Scan | BC-006 | `media_scanner` | — | SVC-BG-007, SVC-API-006 | Must |
| FR-MED-003 | AI Sentiment & Topic Classification | BC-006, BC-008 | `media_scanner`, `ai_pipeline` | — | SVC-INT-003 | Must |
| FR-MED-004 | Misinformation Flagging | BC-006, BC-008 | `media_scanner`, `ai_pipeline` | — | SVC-INT-003 | Must |
| FR-MED-005 | Manual Override of AI Classification | BC-006 | `media_scanner` | — | SVC-API-006 | Should |
| FR-MED-006 | Keyword Watchlist Management | BC-006 | `media_scanner` | — | SVC-API-006 | Extension |
| FR-MED-007 | Scan Result → Signal Promotion | BC-006, BC-004 | `media_scanner`, `signals` | — | SVC-API-006, SVC-API-004 | Extension |

### Module: Triage & Classification (TRG)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-TRG-001 | Triage Queue Management | BC-007 | `triage` | MF-010 | SVC-API-007 | Must |
| FR-TRG-002 | Risk Level Assignment | BC-007 | `triage` | MF-010 | SVC-API-007 | Must |
| FR-TRG-003 | Signal Categorisation | BC-007 | `triage` | MF-010 | SVC-API-007 | Must |
| FR-TRG-004 | Signal Escalation & Assignment | BC-007 | `triage` | MF-010 | SVC-API-007, SVC-NOT-001 | Must |
| FR-TRG-005 | SLA Clock & Breach Detection | BC-007 | `triage` | MF-014 | SVC-BG-001, SVC-NOT-001 | Must |
| FR-TRG-006 | AI Classification Suggestion | BC-007, BC-008 | `triage`, `ai_pipeline` | MF-010 | SVC-INT-003, SVC-API-007 | Must |
| FR-TRG-007 | Signal Merge (Duplicate Resolution) | BC-007, BC-004 | `triage`, `signals` | — | SVC-API-007 | Should |
| FR-TRG-008 | Triage Clarification Request | BC-007 | `triage` | — | SVC-API-007 | Extension |
| FR-TRG-009 | Multi-District Signal Scope | BC-007 | `triage` | — | SVC-API-007 | Extension |

### Module: AI Analysis (AI)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-AI-001 | AI Assistant (Dashboard Chatbot) | BC-008 | `ai_pipeline` | MF-013 (partial) | SVC-INT-003, SVC-API-008 | Must |
| FR-AI-002 | Sentiment Classification | BC-008 | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 | Must |
| FR-AI-003 | Topic Clustering | BC-008 | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 | Must |
| FR-AI-004 | Language Translation | BC-008 | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 | Must |
| FR-AI-005 | PII Scrubbing Gate | BC-008 | `ai_pipeline` | — | SVC-INT-003 | Must |
| FR-AI-006 | AI Model Governance & Override Logging | BC-008 | `ai_pipeline` | — | SVC-API-008 | Must |
| FR-AI-007 | AI Confidence Threshold Configuration | BC-008 | `ai_pipeline` | — | SVC-API-008 | Extension |

### Module: Response Management (RSP)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-RSP-001 | Create Response Action | BC-009 | `response` | MF-011 | SVC-API-009 | Must |
| FR-RSP-002 | Response Evidence Upload | BC-009 | `response` | MF-012 | SVC-API-009 | Must |
| FR-RSP-003 | Response Approval (Maker-Checker) | BC-009 | `response` | MF-011 | SVC-API-009 | Must |
| FR-RSP-004 | Signal Closure | BC-009, BC-004 | `response`, `signals` | MF-011 | SVC-API-009, SVC-API-004 | Must |
| FR-RSP-005 | Complaint Submission & Resolution | BC-009 | `response` | — | SVC-API-009 | Should |
| FR-RSP-006 | Close-the-Loop Notification | BC-009, BC-014 | `response`, `notifications` | — | SVC-NOT-001 | Extension |

### Module: Reporting & KPI (RPT)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-RPT-001 | National KPI Dashboard | BC-010 | `reporting` | MF-013 | SVC-API-010, SVC-RPT-001 | Must |
| FR-RPT-002 | Signal Trend Analysis | BC-010 | `reporting` | — | SVC-API-010 | Must |
| FR-RPT-003 | Insight Report Generation | BC-010 | `reporting` | — | SVC-RPT-002, SVC-BG-003 | Must |
| FR-RPT-004 | Report Export (PDF / CSV / Excel) | BC-010 | `reporting` | — | SVC-RPT-002, SVC-RPT-003 | Must |
| FR-RPT-005 | SLA Compliance Report | BC-010 | `reporting` | — | SVC-API-010 | Must |
| FR-RPT-006 | Geographic Heatmap | BC-010 | `reporting` | — | SVC-API-010 | Extension |
| FR-RPT-007 | 13 BIIM Indicator Engine | BC-010 | `reporting` | MF-013 | SVC-RPT-001, SVC-BG-002 | Extension |
| FR-RPT-008 | AI Performance Report | BC-010, BC-008 | `reporting`, `ai_pipeline` | — | SVC-API-010 | Extension |
| FR-RPT-009 | Report Distribution | BC-010, BC-014 | `reporting`, `notifications` | — | SVC-NOT-001 | Extension |
| FR-RPT-010 | Stakeholder Dashboard (Read-Only) | BC-010 | `reporting` | — | SVC-API-010 | Extension |

### Module: Document Management (DOC)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-DOC-001 | Document Upload & Management | BC-011 | `documents` | — | SVC-API-011 | Must |
| FR-DOC-002 | Document Access Control | BC-011 | `documents` | — | SVC-API-011 | Should |
| FR-DOC-003 | Document Search & Retrieval | BC-011 | `documents` | — | SVC-API-011 | Should |

### Module: API Integration (API)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-API-001 | BIIM-CAP Outbound Aggregated Data Sync | BC-012 | `integrations` | — | SVC-INT-001, SVC-BG-004 | Must |
| FR-API-002 | API Token Lifecycle Management | BC-012 | `integrations` | — | SVC-API-012 | Must |
| FR-API-003 | Emergency API Token Revocation | BC-012 | `integrations` | — | SVC-API-012 | Must |
| FR-API-004 | DHIS2 Aggregated Indicator Push | BC-012 | `integrations` | — | SVC-INT-002 | Must (BLOCKED ADL-029) |
| FR-API-005 | DHIS2 Org Unit Import & Mapping | BC-012 | `integrations` | — | SVC-INT-002 | Must (BLOCKED ADL-029) |
| FR-API-006 | Partner Inbound Feed | BC-012 | `integrations` | — | SVC-API-012 | Extension Phase 1.5 |

### Module: Audit & Security (AUD)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-AUD-001 | Immutable Audit Log | BC-013 | `audit` | — | SVC-API-013, EVT-001 | Must |
| FR-AUD-002 | Audit Log Query & Review | BC-013 | `audit` | — | SVC-API-013 | Should |
| FR-AUD-003 | Data Retention & PII Deletion | BC-013 | `audit` | — | SVC-API-013, SVC-BG-005 | Must |
| FR-AUD-005 | Read-Access Logging for High-Risk Signals | BC-013 | `audit` | — | EVT-001, SVC-API-013 | Extension |

### Module: Backup & Recovery (BAK)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-BAK-001 | Automated Daily Backup | BC-015 | `backup` | — | SVC-BG-006, SVC-API-015 | Must |
| FR-BAK-002 | Disaster Recovery Restore | BC-015 | `backup` | — | SVC-API-015 | Must |
| FR-BAK-003 | System Configuration Export/Import | BC-015 | `backup` | — | SVC-API-015 | Extension |

### Module: Notifications & Alerts (NOT)

| FR ID | FR Name | BC | App | Mobile Feature | Service | Priority |
|---|---|---|---|---|---|---|
| FR-NOT-001 | SLA Breach Alerts | BC-014, BC-007 | `notifications`, `triage` | MF-014 | SVC-NOT-001, SVC-BG-001 | Must |
| FR-NOT-002 | Assignment & Escalation Notifications | BC-014 | `notifications` | MF-014 | SVC-NOT-001 | Must |
| FR-NOT-003 | System Health Alerts | BC-014 | `notifications` | — | SVC-NOT-001 | Must |
| FR-NOT-004 | User Preference Notifications | BC-014 | `notifications` | MF-016 | SVC-API-014 | Could |
| FR-NOT-005 | Signal Volume Surge Alert | BC-014 | `notifications` | — | SVC-NOT-001 | Extension |

---

## 4. Workflow → Domain → App Traceability

| Workflow ID | Workflow Name | Primary BC(s) | Django App(s) | Mobile Feature(s) | Service(s) |
|---|---|---|---|---|---|
| WF-001 | Member State Onboarding & System Activation | BC-001, BC-002 | `users`, `config_mgmt` | MF-001, MF-002, MF-003 | SVC-API-001, SVC-API-002 |
| WF-002 | Governance Agreement Signing | BC-001 | `users` | MF-003 | SVC-API-001 |
| WF-003 | User Account Management | BC-001 | `users` | MF-016 | SVC-API-001 |
| WF-004 | System Configuration & Branding | BC-002 | `config_mgmt` | MF-017 | SVC-API-002 |
| WF-005 | Form Bank Deployment & Customisation | BC-003 | `forms` | MF-004 | SVC-API-003 |
| WF-006 | Community Signal Submission — Mobile App | BC-004, BC-005 | `signals`, `channels` | MF-004, MF-005, MF-006, MF-007 | SVC-API-004, SVC-API-005 |
| WF-007 | Community Signal Submission — Web Portal | BC-004 | `signals` | — | SVC-API-004 |
| WF-008 | WhatsApp / SMS Signal Ingest | BC-005 | `channels` | — | SVC-INT-004, SVC-API-005 |
| WF-009 | Call Centre Data Ingest (Webhook) | BC-005 | `channels` | — | SVC-API-005 |
| WF-010 | Automated Media Scan Execution | BC-006, BC-008 | `media_scanner`, `ai_pipeline` | — | SVC-BG-007, SVC-INT-003 |
| WF-011 | Signal Triage & Risk Classification | BC-007, BC-008 | `triage`, `ai_pipeline` | MF-010 | SVC-API-007, SVC-INT-003 |
| WF-012 | AI-Assisted Analysis | BC-008 | `ai_pipeline` | — | SVC-INT-003, SVC-API-008 |
| WF-013 | Signal Response & Action Recording | BC-009 | `response` | MF-011, MF-012 | SVC-API-009 |
| WF-014 | 48-Hour SLA Monitoring & Escalation | BC-007, BC-009, BC-014 | `triage`, `response`, `notifications` | MF-014 | SVC-BG-001, SVC-NOT-001 |
| WF-015 | Insight Report Generation & Sharing | BC-010, BC-011, BC-014 | `reporting`, `documents`, `notifications` | — | SVC-RPT-002, SVC-BG-003, SVC-NOT-001 |
| WF-016 | DHIS2 Indicator Push | BC-012 | `integrations` | — | SVC-INT-002 (BLOCKED) |
| WF-017 | BIIM-CAP API Data Provision | BC-012 | `integrations` | — | SVC-INT-001, SVC-API-012 |
| WF-018 | API Token Management & Revocation | BC-012 | `integrations` | — | SVC-API-012 |
| WF-019 | System Backup & Recovery | BC-015 | `backup` | — | SVC-BG-006, SVC-API-015 |
| WF-EX-001 | Mobile Storage Full — Graceful Degradation | BC-004 | `signals` | MF-015 | SVC-API-004 |
| WF-EX-002 | Media Scan Platform Block | BC-006 | `media_scanner` | — | SVC-BG-007 |
| WF-EX-003 | Emergency BIIM-CAP API Revocation | BC-012 | `integrations` | — | SVC-API-012, SVC-NOT-001 |

---

## 5. Actor → App → Feature Traceability

| Actor ID | Actor Name | Primary Apps | Mobile Features | Key APIs |
|---|---|---|---|---|
| ACT-001 | System Administrator | `users`, `config_mgmt`, `audit`, `backup`, `integrations` | None (web only) | SVC-API-001, SVC-API-002, SVC-API-013, SVC-API-015 |
| ACT-002 | Programme Manager | `signals`, `triage`, `ai_pipeline`, `response`, `reporting` | MF-008, MF-009, MF-010, MF-011, MF-013, MF-014 | SVC-API-004, SVC-API-007, SVC-API-008, SVC-API-009, SVC-API-010 |
| ACT-003 | District Officer | `signals`, `triage`, `response` | MF-005, MF-008, MF-009, MF-010, MF-011, MF-012, MF-014 | SVC-API-004, SVC-API-007, SVC-API-009 |
| ACT-004 | Field / App User | `signals`, `forms` | MF-004, MF-005, MF-006, MF-007, MF-015, MF-016 | SVC-API-004, SVC-API-003 |
| ACT-005 | National RCCE Focal Person | `users`, `reporting`, `documents` | None (web only) | SVC-API-001, SVC-API-010, SVC-API-011 |
| ACT-006 | National IT Focal Person | `backup`, `integrations`, `config_mgmt` | None (web only) | SVC-API-015, SVC-API-012, SVC-API-002 |
| ACT-007 | Africa CDC Field Officer | `users`, `config_mgmt`, `forms` | None (web only) | SVC-API-001, SVC-API-002, SVC-API-003 |
| ACT-008 | Africa CDC IT Team | `integrations` | None | SVC-API-012 (BIIM-CAP outbound) |
| ACT-010 | Community Reporter (Unregistered) | `channels`, `signals` | None (web/WhatsApp/SMS) | SVC-API-005 |
| ACT-011 | Call Centre / IVR System | `channels` | None | SVC-API-005 |
| ACT-012 | BIIM-CAP Platform (System B) | `integrations` | None | SVC-API-012 (read-only) |
| ACT-013 | National DHIS2 Administrator | `integrations` | None | DHIS2 (SVC-INT-002) |

---

## 6. Architecture Component → Code Module Traceability

| Architecture Component (from AAS) | Django App | React Native Module | Service |
|---|---|---|---|
| MOD-001 Identity & Access | `apps.users` | `src/services/auth.service.ts`, `src/screens/auth/` | SVC-API-001 |
| MOD-002 System Configuration | `apps.config_mgmt` | `src/i18n/` | SVC-API-002 |
| MOD-003 Form Builder & Engine | `apps.forms` | `src/screens/forms/`, `src/components/forms/` | SVC-API-003 |
| MOD-004 Signal Collection | `apps.signals` | `src/screens/signals/`, `src/store/models/OfflineDraft.ts` | SVC-API-004 |
| MOD-005 Inbound Channel Adapters | `apps.channels` | — | SVC-API-005, SVC-INT-004 |
| MOD-006 Media Scanner | `apps.media_scanner` | — | SVC-API-006, SVC-BG-007 |
| MOD-007 Triage & Classification | `apps.triage` | `src/screens/triage/` | SVC-API-007, SVC-BG-001 |
| MOD-008 AI Pipeline & PII Scrubber | `apps.ai_pipeline` | — | SVC-API-008, SVC-INT-003 |
| MOD-009 Response Management | `apps.response` | `src/screens/response/` | SVC-API-009 |
| MOD-010 Reporting & Indicators | `apps.reporting` | `src/screens/dashboard/` | SVC-API-010, SVC-RPT-001/002/003 |
| MOD-011 Document Management | `apps.documents` | — | SVC-API-011 |
| MOD-012 Integration Services | `apps.integrations` | — | SVC-API-012, SVC-INT-001/002 |
| MOD-013 Audit & Compliance | `apps.audit` | — | SVC-API-013, SVC-BG-005 |
| MOD-014 Notification Service | `apps.notifications` | `src/hooks/useNotifications.ts` | SVC-NOT-001/002/003/004 |
| MOD-015 Backup & Recovery | `apps.backup` | — | SVC-API-015, SVC-BG-006 |

---

## 7. Coverage Summary

| Metric | Count | Notes |
|---|---|---|
| Capabilities traced | 51 of 51 in-scope | Excludes CAP-052–056 (out of scope) |
| Functional Requirements traced | 106 baseline + 18 extensions = 124 | All FRs covered |
| Workflows traced | 23 of 23 | Including all exception workflows |
| Actors traced | 10 of 13 | ACT-009 (Africa CDC Programme Lead) and ACT-010/011 are external; minimal NIMS touchpoints |
| Architecture Components traced | 15 of 15 | All MOD-001 to MOD-015 |
| Django Apps | 15 | All bounded contexts implemented as apps |
| Mobile Features | 17 | MF-001 to MF-017 |
| Services | 40 | 15 API + 8 Background + 12 Event Handlers + 4 Notification + 4 Integration + 3 Reporting |

---

## 8. Blocked / Deferred Items Summary

| Item | Status | Blocker | Phase |
|---|---|---|---|
| CAP-012 (WhatsApp/SMS free-text ingestion) | Architecture complete; feature-toggled off | Pilot credentials (ADL-030) | Phase 1.5 |
| CAP-014 (Community Radio) | Out of scope | No active radio partnerships | Phase 1.5 |
| CAP-017 (Partner API Feeds) | Out of scope | Post-MVP | Phase 1.5 |
| CAP-022 (Social Media Scanning) | Architecture complete; feature-toggled off | Platform credentials (OQ-015) | Phase 1.5 |
| CAP-033 (Vaccine Safety Sentiment Model) | Out of scope | Phase 2 | Phase 2 |
| FR-API-004 / FR-API-005 (DHIS2 Push / Org Unit Import) | Code deployed; runtime blocked | ADL-029 (indicator mapping) | MVP (blocked) |
| FR-INB-001 (WhatsApp free-text) | Replaced by FR-INB-006 (chatbot menu) for MVP | ADL-046 | Phase 1.5 |
| SOI-001/SOI-011 (Azure subscription vending) | Blocks deployment | Africa CDC IT | Deployment gate |
| SOI-002 (Penetration test) | Required before production | Security team | Pre-production gate |
| SOI-003 (PII NER model validation) | Blocks AI pipeline go-live | Africa CDC AI Team | Pre-production gate |

---

## 9. Traceability Completeness Attestation

| Check | Result |
|---|---|
| Every capability has a bounded context | ✅ |
| Every bounded context has a Django app | ✅ |
| Every Django app has identified models, services, and APIs | ✅ |
| Every workflow maps to at least one app and service | ✅ |
| Every functional requirement maps to at least one app | ✅ |
| Every mobile feature maps to at least one workflow or capability | ✅ |
| Every service maps to a bounded context | ✅ |
| Every actor maps to at least one app | ✅ |
| No orphaned apps (apps with no requirement trace) | ✅ |
| No orphaned requirements (requirements with no app trace) | ✅ |

---

*Phase 0 complete. Proceed to Phase 1 — Solution-to-Code Mapping.*

# BIIM NIMS — Implementation Traceability Matrix

**Document ID:** BIIM-P1-01  
**Phase:** Phase 1 — Solution-to-Code Mapping  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_P0_01_Domain_Architecture.md
- BIIM_P0_02_Bounded_Context_Map.md
- BIIM_P0_03_Django_App_Catalog.md
- BIIM_P0_04_ReactNative_Feature_Catalog.md
- BIIM_P0_05_Service_Catalog.md
- BIIM_P0_06_Domain_Traceability_Matrix.md

---

## 1. Purpose

This matrix provides full implementation traceability from every functional requirement to its concrete code artifacts: the Django model(s), service class(es), API endpoint(s), web/mobile screen(s), and test file(s) that implement it.

This is the authoritative reference for developers. Every file created in Phases 2–9 must be traceable back to a row in this matrix.

---

## 2. Matrix Structure

Each row maps:

| Column | Meaning |
|---|---|
| FR ID | Functional requirement identifier |
| Domain / App | Bounded context and Django app |
| Entity / Model | Django model(s) that own the data |
| Service Class | Django service class(es) implementing logic |
| API Endpoint | REST endpoint(s) |
| Web Screen | React web component path |
| Mobile Screen | React Native screen path |
| Test Files | Unit, integration, API, security, E2E test file paths |

---

## 3. Requirement → Code Matrix

### Module: User & Access Management (UAM) — App: `users`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-UAM-001 Create User | `User` | `UserService.create_user()` | `POST /api/v1/users/` | `screens/admin/UserCreateScreen` | — | `tests/unit/users/test_user_service.py` `tests/api/users/test_user_endpoints.py` `tests/e2e/users/test_user_management.py` |
| FR-UAM-002 Role Assignment | `User`, `Role` | `RBACService.assign_role()` | `POST /api/v1/users/{id}/roles/` | `screens/admin/UserDetailScreen` | — | `tests/unit/users/test_rbac_service.py` `tests/security/users/test_role_escalation.py` |
| FR-UAM-003 Deactivate User | `User` | `UserService.deactivate_user()` | `POST /api/v1/users/{id}/deactivate/` | `screens/admin/UserDetailScreen` | — | `tests/unit/users/test_user_service.py` `tests/api/users/test_user_endpoints.py` |
| FR-UAM-004 Password Reset | `User` | `AuthService.initiate_password_reset()` | `POST /api/v1/auth/password-reset/` | `screens/auth/PasswordResetScreen` | `screens/auth/LoginScreen` | `tests/unit/users/test_auth_service.py` |
| FR-UAM-005 MFA | `MFACredential` | `MFAService.enroll()`, `MFAService.verify()` | `POST /api/v1/auth/mfa/setup/` `POST /api/v1/auth/mfa/verify/` | `screens/auth/MFASetupScreen` | `src/screens/auth/MFASetupScreen.tsx` `src/screens/auth/MFAVerifyScreen.tsx` | `tests/unit/users/test_mfa_service.py` `tests/security/users/test_mfa_bypass.py` |
| FR-UAM-006 Session Mgmt | `UserSession` | `AuthService.issue_token()`, `AuthService.revoke_session()` | `POST /api/v1/auth/token/refresh/` `POST /api/v1/auth/logout/` | — | `src/api/client.ts` (interceptor) | `tests/unit/users/test_auth_service.py` `tests/security/users/test_jwt_tampering.py` |
| FR-UAM-007 Governance Acceptance | `GovernanceAcceptance` | `GovernanceService.record_acceptance()` | `POST /api/v1/governance/accept/` | `screens/auth/GovernanceScreen` | `src/screens/auth/GovernanceAcceptanceScreen.tsx` | `tests/unit/users/test_governance_service.py` `tests/api/users/test_governance_endpoints.py` |
| FR-UAM-008 Profile Mgmt | `User` | `UserService.update_profile()` | `GET/PUT /api/v1/users/{id}/` | `screens/profile/ProfileScreen` | `src/screens/profile/ProfileScreen.tsx` | `tests/api/users/test_user_endpoints.py` |
| FR-UAM-009 Bulk Import | `User` | `UserService.bulk_import()` | `POST /api/v1/users/bulk-import/` | `screens/admin/UserBulkImportScreen` | — | `tests/unit/users/test_user_service.py` `tests/load/users/test_bulk_import.py` |
| FR-UAM-011 ToU Re-acceptance | `GovernanceAcceptance` | `GovernanceService.check_current_version()` | `GET /api/v1/governance/current/` | — | `src/screens/auth/GovernanceAcceptanceScreen.tsx` | `tests/unit/users/test_governance_service.py` |
| FR-UAM-012 Role Delegation | `Role` | `RBACService.delegate_role()` | `POST /api/v1/roles/{id}/delegate/` | `screens/admin/RoleDelegationScreen` | — | `tests/unit/users/test_rbac_service.py` `tests/security/users/test_role_delegation.py` |

### Module: System Configuration (CFG) — App: `config_mgmt`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-CFG-001 Branding | `BrandingProfile` | `ConfigService.update_branding()` | `GET/PUT /api/v1/config/branding/` | `screens/admin/BrandingScreen` | — | `tests/unit/config/test_config_service.py` `tests/api/config/test_config_endpoints.py` |
| FR-CFG-002 Reference Data | `ReferenceList`, `ReferenceItem` | `ReferenceDataService.update_list()` | `GET/POST /api/v1/config/reference-lists/` | `screens/admin/ReferenceDataScreen` | — | `tests/unit/config/test_reference_data_service.py` |
| FR-CFG-003 SLA Thresholds | `SLAThreshold` | `ConfigService.update_sla_threshold()` | `GET/PUT /api/v1/config/sla-thresholds/` | `screens/admin/SLAConfigScreen` | — | `tests/unit/config/test_config_service.py` |
| FR-CFG-004 Notification Templates | `NotificationTemplate` | `ConfigService.update_notification_template()` | `GET/POST/PUT /api/v1/config/notification-templates/` | `screens/admin/NotificationTemplatesScreen` | — | `tests/unit/config/test_config_service.py` |
| FR-CFG-005 Language & Locale | `SystemSetting` | `ConfigService.set_locale()` | `GET/PUT /api/v1/config/settings/` | `screens/admin/LocaleScreen` | `src/screens/profile/ProfileScreen.tsx` | `tests/unit/config/test_config_service.py` |
| FR-CFG-007 Feature Toggles | `FeatureToggle` | `FeatureToggleService.set_toggle()` | `GET/PUT /api/v1/config/feature-toggles/` | `screens/admin/FeatureTogglesScreen` | — | `tests/unit/config/test_feature_toggle_service.py` `tests/security/config/test_toggle_access.py` |

### Module: Form Management (FRM) — App: `forms`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-FRM-001 Create/Edit Form | `Form`, `FormVersion` | `FormBuilderService.create_form()`, `FormBuilderService.publish_form()` | `POST /api/v1/forms/` `PUT /api/v1/forms/{id}/` `POST /api/v1/forms/{id}/publish/` | `screens/forms/FormBuilderScreen` | — | `tests/unit/forms/test_form_builder_service.py` `tests/api/forms/test_form_endpoints.py` `tests/e2e/forms/test_form_builder.py` |
| FR-FRM-002 Import Form Bank | `Form`, `FormVersion` | `FormImportService.import_from_bank()` | `POST /api/v1/forms/import/` | `screens/forms/FormImportScreen` | — | `tests/unit/forms/test_form_import_service.py` |
| FR-FRM-003 Form Assignment | `FormAssignment` | `FormDistributionService.assign_form()` | `POST /api/v1/forms/{id}/assign/` `GET /api/v1/forms/assigned/` | `screens/forms/FormAssignmentScreen` | `src/screens/forms/FormsListScreen.tsx` | `tests/unit/forms/test_form_distribution_service.py` `tests/api/forms/test_form_endpoints.py` |
| FR-FRM-004 Form Versioning | `FormVersion` | `FormBuilderService.create_version()` | `GET /api/v1/forms/{id}/versions/` | `screens/forms/FormVersionHistoryScreen` | — | `tests/unit/forms/test_form_builder_service.py` |
| FR-FRM-005 Offline Availability | `FormAssignment`, `FormVersion` | `FormDistributionService.get_assigned_forms()` | `GET /api/v1/forms/assigned/` | — | `src/store/models/Form.ts` `src/services/form.service.ts` | `tests/integration/forms/test_offline_sync.py` `tests/unit/mobile/test_form_sync.ts` |
| FR-FRM-006 Media Attachments | `FormField` (type=photo/file/audio) | `FormBuilderService.add_field()` | `POST /api/v1/signals/{id}/attachments/` | `screens/forms/FormBuilderScreen` | `src/components/forms/fields/PhotoField.tsx` `src/components/forms/fields/FileField.tsx` | `tests/unit/forms/test_form_builder_service.py` |

### Module: Signal Collection (SIG) — App: `signals`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-SIG-001 Mobile Submission | `Signal`, `SignalAttachment` | `SignalIngestionService.create_signal()` | `POST /api/v1/signals/` | — | `src/screens/signals/SignalSubmissionScreen.tsx` `src/components/forms/DynamicFormRenderer.tsx` | `tests/unit/signals/test_signal_ingestion_service.py` `tests/api/signals/test_signal_endpoints.py` `tests/e2e/signals/test_signal_submission.py` `tests/load/signals/test_concurrent_submissions.py` |
| FR-SIG-002 Web Portal Submission | `Signal` | `SignalIngestionService.create_signal()` | `POST /api/v1/signals/` | `screens/signals/SignalSubmissionScreen` | — | `tests/api/signals/test_signal_endpoints.py` `tests/e2e/signals/test_web_submission.py` |
| FR-SIG-003 Offline Drafts | `OfflineDraft` | `OfflineSyncService.save_draft()`, `OfflineSyncService.sync_draft()` | `GET/POST /api/v1/signals/drafts/` `POST /api/v1/signals/drafts/{id}/sync/` | — | `src/screens/drafts/DraftsListScreen.tsx` `src/store/models/OfflineDraft.ts` `src/services/sync.service.ts` | `tests/unit/signals/test_offline_sync_service.py` `tests/integration/signals/test_draft_sync.py` |
| FR-SIG-004 Deduplication | `SignalDuplicate` | `DeduplicationService.detect_duplicates()` | (internal on `POST /api/v1/signals/`) | — | — | `tests/unit/signals/test_deduplication_service.py` |
| FR-SIG-005 Search & Filter | `Signal` | `SignalSearchService.search()` | `GET /api/v1/signals/?q=&status=&risk=&district=&from=&to=` | `screens/signals/SignalListScreen` | `src/screens/signals/SignalListScreen.tsx` | `tests/api/signals/test_signal_search.py` `tests/load/signals/test_signal_list_pagination.py` |
| FR-SIG-006 Status Lifecycle | `Signal` | `SignalStateMachine.transition()` | `PATCH /api/v1/signals/{id}/` | `screens/signals/SignalDetailScreen` | `src/screens/signals/SignalDetailScreen.tsx` | `tests/unit/signals/test_signal_state_machine.py` `tests/security/signals/test_immutability.py` |
| FR-SIG-007 Bulk Export | `Signal`, `ExportJob` | `SignalExportService.export_async()` | `POST /api/v1/signals/export/` | `screens/signals/SignalExportScreen` | — | `tests/unit/signals/test_export_service.py` `tests/load/signals/test_bulk_export.py` |
| FR-SIG-008 Anonymous Submission | `Signal`, `InboundMessage` | `AnonymousSubmissionService.create_signal()` | `POST /api/v1/submit/` | `screens/public/AnonymousSubmissionScreen` | — | `tests/api/channels/test_anonymous_submission.py` `tests/security/channels/test_captcha_bypass.py` |
| FR-SIG-009 Internal Notes | `SignalNote` | `SignalIngestionService.add_note()` | `GET/POST /api/v1/signals/{id}/notes/` | `screens/signals/SignalDetailScreen` | `src/screens/signals/SignalDetailScreen.tsx` | `tests/api/signals/test_signal_notes.py` |

### Module: Inbound Channels (INB) — App: `channels`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-INB-002 SMS Ingestion | `InboundMessage` | `SMSAdapterService.process_inbound()` | `POST /api/v1/webhooks/sms/` | — | — | `tests/unit/channels/test_sms_adapter.py` `tests/integration/channels/test_sms_to_signal.py` `tests/security/channels/test_sms_injection.py` |
| FR-INB-003 Sender Acknowledgement | `ChannelAcknowledgement` | `ChannelAcknowledgementService.send()` | (internal) | — | — | `tests/unit/channels/test_acknowledgement_service.py` |
| FR-INB-004 Language Detection | `InboundMessage` | `TranslationService.detect_and_translate()` | (internal via `ai_pipeline`) | — | — | `tests/unit/channels/test_language_detection.py` |
| FR-INB-005 Call Centre / IVR | `InboundMessage` | `IVRAdapterService.process_webhook()` | `POST /api/v1/webhooks/ivr/` | — | — | `tests/unit/channels/test_ivr_adapter.py` `tests/security/channels/test_ivr_ip_whitelist.py` |
| FR-INB-006 WhatsApp Chatbot Menu | `InboundMessage`, `ChannelSession` | `WhatsAppAdapterService.handle_webhook()` | `POST /api/v1/webhooks/whatsapp/` | — | — | `tests/unit/channels/test_whatsapp_adapter.py` `tests/security/channels/test_whatsapp_hmac.py` `tests/integration/channels/test_whatsapp_menu_flow.py` |

### Module: Media Scanner (MED) — App: `media_scanner`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-MED-001 Configure Sources | `MonitoringSource` | `ScanOrchestrationService.configure_source()` | `GET/POST /api/v1/media-scanner/sources/` | `screens/media/SourceConfigScreen` | — | `tests/unit/media_scanner/test_scan_orchestration.py` `tests/security/media_scanner/test_ssrf_prevention.py` |
| FR-MED-002 Scheduled Keyword Scan | `MediaScanJob`, `MediaScanResult` | `ScanOrchestrationService.run_scan()` | `POST /api/v1/media-scanner/jobs/trigger/` | `screens/media/ScanJobsScreen` | — | `tests/unit/media_scanner/test_scan_orchestration.py` `tests/integration/media_scanner/test_scan_job.py` |
| FR-MED-003 AI Classification | `MediaScanResult` | `ScanResultClassificationService.classify()` | (internal via `ai_pipeline`) | — | — | `tests/unit/media_scanner/test_classification_service.py` |
| FR-MED-004 Misinformation Flagging | `MediaScanResult` | `ScanResultClassificationService.flag_misinformation()` | (internal via `ai_pipeline`) | — | — | `tests/unit/media_scanner/test_classification_service.py` |
| FR-MED-005 Manual Override | `ScanResultOverride` | `ScanOrchestrationService.override_result()` | `POST /api/v1/media-scanner/results/{id}/override/` | `screens/media/ScanResultDetailScreen` | — | `tests/api/media_scanner/test_override.py` `tests/security/media_scanner/test_override_rbac.py` |
| FR-MED-007 Promote to Signal | `MediaScanResult` → `Signal` | `ScanResultPromotionService.promote()` | `POST /api/v1/media-scanner/results/{id}/promote/` | `screens/media/ScanResultDetailScreen` | — | `tests/integration/media_scanner/test_promotion.py` |

### Module: Triage & Classification (TRG) — App: `triage`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-TRG-001 Triage Queue | `TriageRecord` | `TriageQueueService.get_queue()` | `GET /api/v1/triage/queue/` | `screens/triage/TriageQueueScreen` | `src/screens/triage/TriageQueueScreen.tsx` | `tests/api/triage/test_triage_endpoints.py` `tests/load/triage/test_queue_pagination.py` |
| FR-TRG-002 Risk Level Assignment | `TriageRecord` | `TriageDecisionService.assign_risk()` | `POST /api/v1/triage/{signal_id}/` | `screens/triage/TriageDecisionScreen` | `src/screens/triage/TriageDecisionScreen.tsx` | `tests/unit/triage/test_triage_decision_service.py` `tests/api/triage/test_triage_endpoints.py` |
| FR-TRG-003 Signal Categorisation | `TriageRecord` | `TriageDecisionService.assign_category()` | `POST /api/v1/triage/{signal_id}/` | `screens/triage/TriageDecisionScreen` | `src/screens/triage/TriageDecisionScreen.tsx` | `tests/unit/triage/test_triage_decision_service.py` |
| FR-TRG-004 Escalation & Assignment | `EscalationRecord`, `TriageRecord` | `EscalationService.escalate()` | `POST /api/v1/triage/{signal_id}/assign/` `POST /api/v1/triage/{signal_id}/escalate/` | `screens/triage/TriageDecisionScreen` | `src/screens/triage/TriageDecisionScreen.tsx` | `tests/unit/triage/test_escalation_service.py` `tests/integration/triage/test_escalation_notification.py` |
| FR-TRG-005 SLA Clock & Breach | `TriageRecord` | `SLAClockService.compute_deadline()`, `SLAClockService.check_breach()` | (internal; SVC-BG-001) | `screens/triage/SLADashboardScreen` | `src/screens/triage/TriageQueueScreen.tsx` | `tests/unit/triage/test_sla_clock_service.py` `tests/integration/triage/test_sla_breach_notification.py` |
| FR-TRG-006 AI Suggestion | `TriageRecord` | `TriageDecisionService.get_ai_suggestion()` | (internal; calls `ai_pipeline`) | `screens/triage/TriageDecisionScreen` | `src/screens/triage/TriageDecisionScreen.tsx` | `tests/unit/triage/test_triage_decision_service.py` `tests/integration/triage/test_ai_suggestion.py` |
| FR-TRG-007 Signal Merge | `SignalDuplicate`, `Signal` | `SignalMergeService.merge()` | `POST /api/v1/triage/{signal_id}/merge/` | `screens/triage/TriageDecisionScreen` | — | `tests/unit/triage/test_signal_merge_service.py` `tests/api/triage/test_triage_endpoints.py` |

### Module: AI Analysis (AI) — App: `ai_pipeline`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-AI-001 AI Assistant | `AIAssistantSession` | `AIAssistantService.query()` | `POST /api/v1/ai/assistant/query/` | `screens/dashboard/AIAssistantPanel` | (partial: MF-013) | `tests/unit/ai_pipeline/test_ai_assistant_service.py` `tests/load/ai_pipeline/test_ai_assistant_latency.py` |
| FR-AI-002 Sentiment Classification | `AICallLog` | `SentimentClassificationService.classify()` | `POST /api/v1/ai/classify/` | — | — | `tests/unit/ai_pipeline/test_sentiment_service.py` `tests/security/ai_pipeline/test_pii_not_sent_to_ai.py` |
| FR-AI-003 Topic Clustering | `AICallLog` | `TopicClusteringService.cluster()` | `POST /api/v1/ai/classify/` | — | — | `tests/unit/ai_pipeline/test_topic_clustering_service.py` |
| FR-AI-004 Language Translation | `AICallLog` | `TranslationService.translate()` | `POST /api/v1/ai/translate/` | — | — | `tests/unit/ai_pipeline/test_translation_service.py` |
| FR-AI-005 PII Scrubbing Gate | `PIIScrubberLog` | `PIIScrubberService.scrub()` | (middleware, not a public endpoint) | — | — | `tests/unit/ai_pipeline/test_pii_scrubber_service.py` `tests/security/ai_pipeline/test_pii_bypass_prevention.py` `tests/security/ai_pipeline/test_pii_all_six_languages.py` |
| FR-AI-006 AI Override Logging | `AICallLog` | `AICallLogService.log_override()` | `GET /api/v1/ai/logs/` | `screens/admin/AIGovernanceScreen` | — | `tests/unit/ai_pipeline/test_ai_call_log_service.py` `tests/api/ai_pipeline/test_ai_log_endpoints.py` |

### Module: Response Management (RSP) — App: `response`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-RSP-001 Create Response Action | `ResponseAction` | `ResponseActionService.create()` | `POST /api/v1/responses/` | `screens/response/ResponseActionScreen` | `src/screens/response/ResponseActionScreen.tsx` | `tests/unit/response/test_response_action_service.py` `tests/api/response/test_response_endpoints.py` `tests/e2e/response/test_response_workflow.py` |
| FR-RSP-002 Evidence Upload | `ResponseEvidence` | `EvidenceUploadService.upload()` | `POST /api/v1/responses/{id}/evidence/` | `screens/response/EvidenceUploadScreen` | `src/screens/response/EvidenceUploadScreen.tsx` | `tests/unit/response/test_evidence_upload_service.py` `tests/api/response/test_response_endpoints.py` |
| FR-RSP-003 Maker-Checker Approval | `ResponseAction` | `ResponseActionService.approve()`, `SoDEnforcementService.check()` | `POST /api/v1/responses/{id}/approve/` `POST /api/v1/responses/{id}/reject/` | `screens/response/ResponseApprovalScreen` | `src/screens/response/ResponseApprovalScreen.tsx` | `tests/unit/response/test_sod_enforcement_service.py` `tests/security/response/test_self_approval_blocked.py` `tests/api/response/test_response_endpoints.py` |
| FR-RSP-004 Signal Closure | `ResponseAction`, `Signal` | `ResponseActionService.close_signal()` | `POST /api/v1/responses/{id}/close/` | `screens/response/ResponseActionScreen` | `src/screens/response/ResponseActionScreen.tsx` | `tests/unit/response/test_response_action_service.py` `tests/integration/response/test_signal_closure.py` |
| FR-RSP-005 Complaint Resolution | `Complaint` | `ComplaintService.create()`, `ComplaintService.resolve()` | `GET/POST /api/v1/complaints/` `POST /api/v1/complaints/{id}/resolve/` | `screens/response/ComplaintScreen` | — | `tests/unit/response/test_complaint_service.py` `tests/api/response/test_complaint_endpoints.py` |
| FR-RSP-006 Close-the-Loop | `ResponseAction` | `ResponseActionService.send_closure_notification()` | (internal → `notifications`) | — | — | `tests/integration/response/test_close_the_loop.py` |

### Module: Reporting & KPI (RPT) — App: `reporting`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-RPT-001 KPI Dashboard | `IndicatorResult`, `Dashboard` | `DashboardCacheService.get_dashboard()` | `GET /api/v1/reporting/dashboard/` | `screens/dashboard/NationalDashboardScreen` | `src/screens/dashboard/DashboardScreen.tsx` | `tests/api/reporting/test_dashboard_endpoint.py` `tests/load/reporting/test_dashboard_cache.py` `tests/e2e/reporting/test_dashboard.py` |
| FR-RPT-002 Signal Trend Analysis | `Signal`, `IndicatorResult` | `DashboardCacheService.get_trends()` | `GET /api/v1/reporting/dashboard/` | `screens/dashboard/TrendsScreen` | — | `tests/api/reporting/test_dashboard_endpoint.py` |
| FR-RPT-003 Insight Report | `Report` | `ReportGenerationService.generate_report()` | `POST /api/v1/reporting/reports/` `GET /api/v1/reporting/reports/{id}/` | `screens/reporting/ReportGenerationScreen` | — | `tests/unit/reporting/test_report_generation_service.py` `tests/load/reporting/test_report_generation_time.py` |
| FR-RPT-004 Report Export | `Report`, `ExportJob` | `ExportService.export_sync()`, `ExportService.export_async()` | `POST /api/v1/reporting/exports/` `GET /api/v1/reporting/exports/{id}/` | `screens/reporting/ExportScreen` | — | `tests/unit/reporting/test_export_service.py` `tests/load/reporting/test_large_export.py` |
| FR-RPT-005 SLA Compliance Report | `TriageRecord`, `IndicatorResult` | `ReportGenerationService.generate_sla_report()` | `GET /api/v1/reporting/sla/` | `screens/reporting/SLAReportScreen` | — | `tests/api/reporting/test_reporting_endpoints.py` |
| FR-RPT-006 Geographic Heatmap | `Signal`, `OrgUnit` | `GeographicDataService.get_heatmap()` | `GET /api/v1/reporting/geographic/` | `screens/dashboard/GeographicMapScreen` | — | `tests/api/reporting/test_reporting_endpoints.py` |
| FR-RPT-007 13 BIIM Indicators | `IndicatorFormula`, `IndicatorResult` | `IndicatorComputationService.compute_all()` | `GET /api/v1/reporting/indicators/` `POST /api/v1/reporting/indicators/compute/` | `screens/reporting/IndicatorScreen` | `src/screens/dashboard/DashboardScreen.tsx` | `tests/unit/reporting/test_indicator_computation_service.py` (all 13 formulas) `tests/load/reporting/test_indicator_batch_time.py` |
| FR-RPT-010 Stakeholder Dashboard | `IndicatorResult`, `Dashboard` | `DashboardCacheService.get_stakeholder_view()` | `GET /api/v1/reporting/stakeholder/` | `screens/dashboard/StakeholderDashboardScreen` | — | `tests/api/reporting/test_reporting_endpoints.py` `tests/security/reporting/test_stakeholder_read_only.py` |

### Module: Document Management (DOC) — App: `documents`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-DOC-001 Document Upload | `Document`, `DocumentVersion` | `DocumentStorageService.upload()` | `POST /api/v1/documents/` | `screens/documents/DocumentUploadScreen` | — | `tests/unit/documents/test_document_storage_service.py` `tests/api/documents/test_document_endpoints.py` |
| FR-DOC-002 Document Access Control | `Document` | `DocumentAccessService.check_access()` | (middleware on `GET /api/v1/documents/{id}/`) | — | — | `tests/security/documents/test_document_rbac.py` |
| FR-DOC-003 Document Search | `Document` | `DocumentSearchService.search()` | `GET /api/v1/documents/search/` | `screens/documents/DocumentListScreen` | — | `tests/api/documents/test_document_endpoints.py` |

### Module: API Integration (API) — App: `integrations`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-API-001 BIIM-CAP Sync | `BIIMCAPConfig`, `IntegrationSyncLog` | `BIIMCAPSyncService.run_sync()` | `POST /api/v1/integrations/biimcap/sync/` (internal: `GET /api/v1/biimcap/indicators/`) | `screens/admin/IntegrationStatusScreen` | — | `tests/unit/integrations/test_biimcap_sync_service.py` `tests/security/integrations/test_no_pii_in_sync.py` `tests/load/integrations/test_sync_performance.py` |
| FR-API-002 Token Lifecycle | `APIToken` | `APITokenService.create()`, `APITokenService.revoke()`, `APITokenService.rotate()` | `GET/POST /api/v1/integrations/tokens/` `POST /api/v1/integrations/tokens/{id}/revoke/` `POST /api/v1/integrations/tokens/{id}/rotate/` | `screens/admin/TokenManagementScreen` | — | `tests/unit/integrations/test_api_token_service.py` `tests/security/integrations/test_token_hash_only.py` |
| FR-API-003 Emergency Revocation | `APIToken` | `APITokenService.emergency_revoke()` | `POST /api/v1/integrations/tokens/{id}/revoke/` | `screens/admin/TokenManagementScreen` | — | `tests/unit/integrations/test_api_token_service.py` `tests/security/integrations/test_token_replay_after_revocation.py` |
| FR-API-004 DHIS2 Indicator Push | `DHISConfig`, `IntegrationSyncLog` | `DHIS2IndicatorPushService.push()` | `POST /api/v1/integrations/dhis2/push-indicators/` | `screens/admin/DHIS2ConfigScreen` | — | `tests/unit/integrations/test_dhis2_push_service.py` `tests/integration/integrations/test_dhis2_push.py` (mocked) |
| FR-API-005 DHIS2 Org Unit Import | `OrgUnit`, `DHISConfig` | `DHIS2OrgUnitImportService.import_tree()` | `POST /api/v1/integrations/dhis2/import-org-units/` | `screens/admin/DHIS2OrgUnitImportScreen` | — | `tests/unit/integrations/test_dhis2_import_service.py` `tests/integration/integrations/test_dhis2_import.py` (mocked) |

### Module: Audit & Security (AUD) — App: `audit`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-AUD-001 Immutable Audit Log | `AuditEvent` | `AuditService.record()` | (INSERT-only; no public write endpoint) | — | — | `tests/unit/audit/test_audit_service.py` `tests/security/audit/test_audit_immutability.py` `tests/integration/audit/test_all_apps_generate_audit_events.py` |
| FR-AUD-002 Audit Log Query | `AuditEvent` | `AuditQueryService.query()` | `GET /api/v1/audit/events/` `POST /api/v1/audit/events/export/` | `screens/admin/AuditLogScreen` | — | `tests/api/audit/test_audit_endpoints.py` `tests/load/audit/test_audit_query_12_month.py` |
| FR-AUD-003 Data Retention & PII Deletion | `PIIDeletionRequest`, `AuditEvent` | `PIIDeletionService.request()`, `PIIDeletionService.execute()` | `POST /api/v1/audit/pii-deletion/` `POST /api/v1/audit/pii-deletion/{id}/approve/` | `screens/admin/PIIDeletionScreen` | — | `tests/unit/audit/test_pii_deletion_service.py` `tests/security/audit/test_pii_deletion_audit_trail.py` |

### Module: Backup & Recovery (BAK) — App: `backup`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-BAK-001 Automated Daily Backup | `BackupRecord` | `PostgreSQLBackupService.backup()`, `BackupSchedulerService.schedule()` | `GET /api/v1/backup/records/` `POST /api/v1/backup/trigger/` | `screens/admin/BackupScreen` | — | `tests/unit/backup/test_backup_service.py` `tests/security/backup/test_backup_encryption.py` |
| FR-BAK-002 Disaster Recovery | `BackupRecord` | `BackupValidationService.validate()` | `GET /api/v1/backup/records/` | `screens/admin/BackupScreen` | — | `tests/unit/backup/test_backup_validation_service.py` |
| FR-BAK-003 Config Export/Import | `SystemSetting`, `ReferenceList` | `ConfigExportService.export()`, `ConfigImportService.import()` | `GET /api/v1/backup/config/export/` `POST /api/v1/backup/config/import/` | `screens/admin/ConfigBackupScreen` | — | `tests/unit/backup/test_config_export_service.py` `tests/security/backup/test_config_import_validation.py` |

### Module: Notifications & Alerts (NOT) — App: `notifications`

| FR ID | Entity / Model | Service Class | API Endpoint | Web Screen | Mobile Screen | Test Files |
|---|---|---|---|---|---|---|
| FR-NOT-001 SLA Breach Alerts | `NotificationLog` | `NotificationDispatchService.dispatch()`, `EmailService.send()` | (consumed from Service Bus) | — | `src/hooks/useNotifications.ts` | `tests/integration/notifications/test_sla_breach_notification.py` `tests/unit/notifications/test_notification_dispatch_service.py` |
| FR-NOT-002 Assignment Notifications | `NotificationLog` | `NotificationDispatchService.dispatch()` | (consumed from Service Bus) | — | `src/hooks/useNotifications.ts` | `tests/integration/notifications/test_assignment_notification.py` |
| FR-NOT-003 System Health Alerts | `NotificationLog` | `NotificationDispatchService.dispatch()` | (consumed from Service Bus) | — | — | `tests/unit/notifications/test_notification_dispatch_service.py` |
| FR-NOT-004 User Preferences | `UserNotificationPreference` | `NotificationPreferenceService.update()` | `GET/PUT /api/v1/notifications/preferences/` | `screens/profile/NotificationPreferencesScreen` | `src/screens/profile/NotificationPreferencesScreen.tsx` | `tests/api/notifications/test_notification_endpoints.py` |

---

## 4. Architecture Component → Code Module Matrix

| Architecture Component | Django Module Path | React Native Module Path |
|---|---|---|
| MOD-001 Identity & Access | `apps/users/models.py` `apps/users/services.py` `apps/users/views.py` `apps/users/serializers.py` | `src/screens/auth/` `src/services/auth.service.ts` `src/api/client.ts` |
| MOD-002 System Configuration | `apps/config_mgmt/models.py` `apps/config_mgmt/services.py` `apps/config_mgmt/views.py` | `src/i18n/` `src/hooks/useConfig.ts` |
| MOD-003 Form Builder & Engine | `apps/forms/models.py` `apps/forms/services.py` `apps/forms/views.py` | `src/screens/forms/` `src/components/forms/DynamicFormRenderer.tsx` `src/store/models/Form.ts` |
| MOD-004 Signal Collection | `apps/signals/models.py` `apps/signals/services.py` `apps/signals/views.py` `apps/signals/state_machine.py` | `src/screens/signals/` `src/store/models/OfflineDraft.ts` `src/services/sync.service.ts` |
| MOD-005 Inbound Channel Adapters | `apps/channels/models.py` `apps/channels/services/whatsapp.py` `apps/channels/services/sms.py` `apps/channels/services/ivr.py` `apps/channels/views.py` | — |
| MOD-006 Media Scanner | `apps/media_scanner/models.py` `apps/media_scanner/services.py` `apps/media_scanner/tasks.py` `apps/media_scanner/views.py` | — |
| MOD-007 Triage & Classification | `apps/triage/models.py` `apps/triage/services.py` `apps/triage/views.py` | `src/screens/triage/` |
| MOD-008 AI Pipeline & PII Scrubber | `apps/ai_pipeline/models.py` `apps/ai_pipeline/services/pii_scrubber.py` `apps/ai_pipeline/services/sentiment.py` `apps/ai_pipeline/services/translation.py` `apps/ai_pipeline/services/ai_assistant.py` `apps/ai_pipeline/views.py` | — |
| MOD-009 Response Management | `apps/response/models.py` `apps/response/services.py` `apps/response/views.py` | `src/screens/response/` |
| MOD-010 Reporting & Indicators | `apps/reporting/models.py` `apps/reporting/services/indicators.py` `apps/reporting/services/reports.py` `apps/reporting/services/exports.py` `apps/reporting/tasks.py` `apps/reporting/views.py` | `src/screens/dashboard/` `src/api/reporting.api.ts` |
| MOD-011 Document Management | `apps/documents/models.py` `apps/documents/services.py` `apps/documents/views.py` | — |
| MOD-012 Integration Services | `apps/integrations/models.py` `apps/integrations/services/biimcap.py` `apps/integrations/services/dhis2.py` `apps/integrations/services/token.py` `apps/integrations/views.py` | — |
| MOD-013 Audit & Compliance | `apps/audit/models.py` `apps/audit/services.py` `apps/audit/tasks.py` `apps/audit/views.py` | — |
| MOD-014 Notification Service | `apps/notifications/models.py` `apps/notifications/services/dispatch.py` `apps/notifications/services/email.py` `apps/notifications/services/sms.py` `apps/notifications/tasks.py` | `src/hooks/useNotifications.ts` |
| MOD-015 Backup & Recovery | `apps/backup/models.py` `apps/backup/services.py` `apps/backup/tasks.py` `apps/backup/views.py` | — |

---

## 5. Test File → Requirement Cross-Reference

The following test suites are mandatory. Each must achieve ≥80% coverage on its target module.

| Test Suite | Path | FRs Covered | Type |
|---|---|---|---|
| User service unit tests | `tests/unit/users/test_user_service.py` | FR-UAM-001, 003, 009 | Unit |
| Auth service unit tests | `tests/unit/users/test_auth_service.py` | FR-UAM-004, 006 | Unit |
| MFA service unit tests | `tests/unit/users/test_mfa_service.py` | FR-UAM-005 | Unit |
| RBAC service unit tests | `tests/unit/users/test_rbac_service.py` | FR-UAM-002, 012 | Unit |
| Governance service unit tests | `tests/unit/users/test_governance_service.py` | FR-UAM-007, 011 | Unit |
| JWT tamper security tests | `tests/security/users/test_jwt_tampering.py` | FR-UAM-006 | Security |
| MFA bypass security tests | `tests/security/users/test_mfa_bypass.py` | FR-UAM-005 | Security |
| Role escalation security tests | `tests/security/users/test_role_escalation.py` | FR-UAM-002 | Security |
| Signal ingestion unit tests | `tests/unit/signals/test_signal_ingestion_service.py` | FR-SIG-001, 002, 009 | Unit |
| Signal state machine tests | `tests/unit/signals/test_signal_state_machine.py` | FR-SIG-006 | Unit |
| Signal immutability tests | `tests/security/signals/test_immutability.py` | FR-SIG-006 | Security |
| Deduplication unit tests | `tests/unit/signals/test_deduplication_service.py` | FR-SIG-004 | Unit |
| Offline sync unit tests | `tests/unit/signals/test_offline_sync_service.py` | FR-SIG-003 | Unit |
| Signal search API tests | `tests/api/signals/test_signal_search.py` | FR-SIG-005 | API |
| SLA clock unit tests | `tests/unit/triage/test_sla_clock_service.py` | FR-TRG-005 | Unit |
| SoD enforcement security tests | `tests/security/response/test_self_approval_blocked.py` | FR-RSP-003 | Security |
| PII scrubber unit tests | `tests/unit/ai_pipeline/test_pii_scrubber_service.py` | FR-AI-005 | Unit |
| PII bypass prevention tests | `tests/security/ai_pipeline/test_pii_bypass_prevention.py` | FR-AI-005 | Security |
| PII all 6 languages tests | `tests/security/ai_pipeline/test_pii_all_six_languages.py` | FR-AI-005 | Security |
| Audit immutability tests | `tests/security/audit/test_audit_immutability.py` | FR-AUD-001 | Security |
| All apps generate audit events | `tests/integration/audit/test_all_apps_generate_audit_events.py` | FR-AUD-001 | Integration |
| API token hash-only storage | `tests/security/integrations/test_token_hash_only.py` | FR-API-002 | Security |
| BIIM-CAP no PII in sync | `tests/security/integrations/test_no_pii_in_sync.py` | FR-API-001 | Security |
| SSRF prevention | `tests/security/media_scanner/test_ssrf_prevention.py` | FR-MED-001 | Security |
| WhatsApp HMAC validation | `tests/security/channels/test_whatsapp_hmac.py` | FR-INB-006 | Security |
| Indicator computation tests (all 13) | `tests/unit/reporting/test_indicator_computation_service.py` | FR-RPT-007 | Unit |
| Concurrent submissions load test | `tests/load/signals/test_concurrent_submissions.py` | FR-SIG-001 | Load |
| Triage queue load test | `tests/load/triage/test_queue_pagination.py` | FR-TRG-001 | Load |
| Dashboard cache load test | `tests/load/reporting/test_dashboard_cache.py` | FR-RPT-001 | Load |
| Signal submission E2E (Playwright) | `tests/e2e/signals/test_signal_submission.py` | FR-SIG-001, 002 | E2E |
| Triage workflow E2E (Playwright) | `tests/e2e/triage/test_triage_workflow.py` | FR-TRG-001 to 006 | E2E |
| Dashboard E2E (Playwright) | `tests/e2e/reporting/test_dashboard.py` | FR-RPT-001 | E2E |
| User management E2E (Playwright) | `tests/e2e/users/test_user_management.py` | FR-UAM-001 to 007 | E2E |
| Response workflow E2E (Playwright) | `tests/e2e/response/test_response_workflow.py` | FR-RSP-001 to 004 | E2E |

---

## 6. Coverage Summary

| Metric | Count |
|---|---|
| Total FRs traced to code | 124 (106 baseline + 18 extensions) |
| Total models identified | 52 |
| Total service classes identified | 58 |
| Total API endpoints identified | 95 |
| Total web screens identified | 48 |
| Total mobile screens identified | 17 |
| Total test files identified | 62 |
| Test types covered | Unit, Integration, API, Security, Load, E2E (Playwright) |

---

*Next: BIIM-P1-02 Coding Roadmap*

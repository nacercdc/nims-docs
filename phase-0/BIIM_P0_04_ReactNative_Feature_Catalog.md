# BIIM NIMS — React Native Feature Catalog

**Document ID:** BIIM-P0-04  
**Phase:** Phase 0 — Domain Modeling and Implementation Architecture  
**Version:** 1.0.0  
**Date:** 2026-06-17  
**Status:** Approved for Implementation  

**Source Artifacts:**
- BIIM_Capability_Map_Scope_Matrix.xlsx (CAP-010)
- BIIM_Workflow_Catalog.xlsx (WF-006, WF-EX-001)
- BIIM_Roles_Permissions_RACI.xlsx (ACT-003, ACT-004)
- BIIM_Functional_Requirements.xlsx (FR-FRM-005, FR-SIG-001, FR-SIG-003)
- BIIM_AAS_Application_Architecture_Spec.docx (CAD-003)
- BIIM_NFR_Controls_Compliance.xlsx (NFR-AVL-003, NFR-PER, NFR-USA)

---

## 1. Purpose

This document defines the features, screens, navigation structure, and technical architecture of the BIIM NIMS React Native mobile application. Features are derived exclusively from capabilities, workflows, and actor responsibilities — not from a UI wireframe or screen list.

---

## 2. Technology Stack

| Layer | Technology | Decision |
|---|---|---|
| Framework | React Native (Expo bare workflow) | CAD-003 |
| Language | TypeScript | Project mandate |
| Offline storage | WatermelonDB (SQLite wrapper) | CAD-003; ADL-043 |
| Conflict resolution | Server-wins | CAD-003 |
| API client | Axios + React Query | — |
| State management | React Context + React Query | — |
| Navigation | React Navigation v6 | — |
| Secure storage | `expo-secure-store` (Keychain / Keystore) | — |
| Local file handling | `expo-file-system` | — |
| Camera / media | `expo-camera`, `expo-image-picker` | — |
| GPS | `expo-location` | — |
| Biometric / MFA | `expo-local-authentication` + TOTP | — |
| Push notifications | `expo-notifications` + Azure Notification Hub | — |
| Localisation | `i18next` + `react-i18next` | NFR-L10N |
| RTL | `I18nManager.forceRTL()` for Arabic | NFR-L10N-002 |
| Storage monitoring | Custom hook | ADL-043 (500 MB limit) |
| Testing | Jest + React Native Testing Library + Playwright (E2E) | Project mandate |
| Build | EAS Build (Expo Application Services) | — |

**Platform:** Android primary (field deployment context). iOS secondary.  
**Minimum Android SDK:** API 26 (Android 8.0)  
**Minimum iOS:** iOS 14

---

## 3. Feature Index

| ID | Feature | Actors | Workflows | Capabilities | MVP |
|---|---|---|---|---|---|
| MF-001 | Authentication & Session | All | WF-003 | CAP-003 | ✅ |
| MF-002 | MFA Enrollment & Verification | All | WF-003 | CAP-003 | ✅ |
| MF-003 | Governance Document Acceptance | ACT-004, ACT-003 | WF-002 | CAP-004 | ✅ |
| MF-004 | Form Download & Offline Access | ACT-004, ACT-003 | WF-006 | CAP-010, CAP-019, CAP-020 | ✅ |
| MF-005 | Signal Submission (Online) | ACT-004, ACT-003 | WF-006 | CAP-010, CAP-011 | ✅ |
| MF-006 | Signal Submission (Offline Draft) | ACT-004 | WF-006, WF-EX-001 | CAP-010 | ✅ |
| MF-007 | Offline Draft Management | ACT-004 | WF-006, WF-EX-001 | CAP-010 | ✅ |
| MF-008 | Signal List & Search | ACT-003, ACT-002 | WF-011 | CAP-010 | ✅ |
| MF-009 | Signal Detail View | ACT-003, ACT-002 | WF-011 | CAP-010 | ✅ |
| MF-010 | Triage & Classification (Mobile) | ACT-002, ACT-003 | WF-011 | CAP-026 | ✅ |
| MF-011 | Response Action Recording | ACT-003, ACT-002 | WF-013 | CAP-039 | ✅ |
| MF-012 | Response Evidence Upload | ACT-003, ACT-002 | WF-013 | CAP-039 | ✅ |
| MF-013 | KPI Dashboard (Mobile) | ACT-002 | WF-015 | CAP-034 | ✅ |
| MF-014 | SLA Alerts & Notifications | ACT-002, ACT-003 | WF-014 | CAP-040 | ✅ |
| MF-015 | Storage Management | ACT-004 | WF-EX-001 | CAP-010 | ✅ |
| MF-016 | User Profile & Settings | All | — | CAP-001, CAP-003 | ✅ |
| MF-017 | Language & Locale Switch | All | — | CAP-005 | ✅ |

---

## 4. Feature Specifications

---

### MF-001 — Authentication & Session

**Actors:** All users  
**Capabilities:** CAP-003  
**Requirements:** FR-UAM-003, FR-UAM-006  

#### Description
JWT-based authentication via Entra ID OIDC. Tokens are stored in `expo-secure-store` (Keychain on iOS, Keystore on Android). Session auto-refresh with 1-minute pre-expiry renewal. Configurable session timeout (default 30 minutes of inactivity). On timeout, user is returned to login screen with unsaved drafts preserved.

#### Screens
- `LoginScreen` — email input → OIDC redirect or password flow
- `SessionTimeoutScreen` — displayed on timeout; re-authenticate without losing context

#### Technical Notes
- JWT access token + refresh token stored in `expo-secure-store`
- On offline launch: validate cached JWT expiry; if expired within 24h, allow offline access with degraded mode (read-only); if expired >24h, require online re-authentication
- Entra ID guest user model: login redirects to Africa CDC Entra ID tenant

---

### MF-002 — MFA Enrollment & Verification

**Actors:** All users  
**Capabilities:** CAP-003  
**Requirements:** FR-UAM-005, FR-UAM-010  

#### Description
TOTP (time-based OTP) and email OTP support. 7-day grace period on first login. TOTP setup via QR code. Biometric authentication (fingerprint/face) as a convenience layer for TOTP confirmation on subsequent logins.

#### Screens
- `MFASetupScreen` — QR code display, verification step
- `MFAVerifyScreen` — 6-digit code entry; shown on every login after grace period

#### Technical Notes
- TOTP generated via `otpauth` library
- QR code rendered via `react-native-qrcode-svg`
- Biometric shortcut via `expo-local-authentication` (stores TOTP secret in Keychain)

---

### MF-003 — Governance Document Acceptance

**Actors:** ACT-004, ACT-003, ACT-005  
**Capabilities:** CAP-004  
**Requirements:** FR-UAM-007, FR-UAM-011  

#### Description
On first login and on new version of governance documents (DSA, National Data Governance SOP, API Access Policy), users must read and accept the document before accessing any feature. Acceptance is recorded server-side with timestamp and device information.

#### Screens
- `GovernanceAcceptanceScreen` — scrollable document; Accept button only enabled after scrolling to bottom

#### Technical Notes
- PDF rendered via `react-native-pdf`
- Acceptance POST sent online; cached locally to avoid re-showing on offline restart
- Version check on every app launch (when online)

---

### MF-004 — Form Download & Offline Access

**Actors:** ACT-004, ACT-003  
**Capabilities:** CAP-010, CAP-019, CAP-020  
**Requirements:** FR-FRM-005, FR-SIG-001  

#### Description
Published forms assigned to the user are automatically synced to the device when online. Form definitions are stored in WatermelonDB. On offline launch, previously synced forms are available for signal submission.

#### Screens
- `FormsListScreen` — list of assigned forms with sync status
- `FormSyncProgressScreen` — sync progress indicator

#### Technical Notes
- Background sync via `expo-background-fetch` or `expo-task-manager`
- Form definitions stored in `WatermelonDB` `forms` table with version hash
- Outdated local versions purged on successful sync
- User warned at 400 MB local storage; submission blocked at 500 MB (ADL-043)

---

### MF-005 — Signal Submission (Online)

**Actors:** ACT-004, ACT-003  
**Capabilities:** CAP-010, CAP-011  
**Requirements:** FR-SIG-001, FR-FRM-006  
**Workflow:** WF-006  

#### Description
Full signal submission using a dynamically rendered form. Supports skip logic, GPS capture, photo/media attachment, and observer metadata. On successful submission, confirmation is shown and signal ID is recorded.

#### Screens
- `SignalSubmissionScreen` — dynamic form renderer; all 18+ field types
- `SignalSubmissionSuccessScreen` — confirmation with signal reference ID

#### Technical Notes
- Dynamic form renderer driven by `FormVersion.field_definitions` (JSON schema)
- Field types: text, number, date, time, datetime, select, multi-select, boolean, gps, photo, audio, file, rating, barcode, signature, section_header, instruction, calculated
- GPS capture via `expo-location` with configurable precision tiers (country/district/exact)
- Photo attachment via `expo-image-picker` or `expo-camera`; compressed before upload
- Files uploaded to Azure Blob via pre-signed URL from API
- POST to `/api/v1/signals/` when online

---

### MF-006 — Signal Submission (Offline Draft)

**Actors:** ACT-004  
**Capabilities:** CAP-010  
**Requirements:** FR-SIG-003, FR-SIG-001  
**Workflow:** WF-006, WF-EX-001  

#### Description
When network is unavailable, completed signal forms are saved as offline drafts in WatermelonDB. Drafts include all form data, GPS coordinates, and media references (stored locally). On network restore, drafts are synced automatically and submitted to the server.

#### Technical Notes
- Draft stored in WatermelonDB `offline_drafts` table
- Media files stored in `expo-file-system` app document directory
- Sync triggered by `NetInfo` `isConnected` state change
- Conflict resolution: server-wins; if server rejects, draft is preserved with error status and user is notified
- WF-EX-001: when device storage reaches 80% (400 MB), user is warned; at 500 MB, new submissions are blocked; existing drafts are preserved

---

### MF-007 — Offline Draft Management

**Actors:** ACT-004  
**Capabilities:** CAP-010  
**Requirements:** FR-SIG-003  

#### Description
Users can view, edit, and delete their pending offline drafts. Sync status (pending, syncing, synced, failed) is shown per draft.

#### Screens
- `DraftsListScreen` — list of drafts with status badges
- `DraftDetailScreen` — view/edit draft; retry failed sync

---

### MF-008 — Signal List & Search

**Actors:** ACT-003, ACT-002  
**Capabilities:** CAP-010  
**Requirements:** FR-SIG-005  

#### Description
Paginated list of signals with filtering and search. District Officers see only their district's signals. Programme Managers see all national signals.

#### Screens
- `SignalListScreen` — paginated list; filter by status, risk level, date range, district; full-text search

#### Technical Notes
- Server-side pagination; `React Query` for caching and background refresh
- Filters persisted in local device state across sessions
- Pull-to-refresh

---

### MF-009 — Signal Detail View

**Actors:** ACT-003, ACT-002  
**Capabilities:** CAP-010  

#### Description
Full signal detail: observations, metadata, AI enrichment (sentiment, topic, misinformation flag, translation), triage record, response actions, and notes.

#### Screens
- `SignalDetailScreen` — tabbed: Summary | AI Analysis | Triage | Response | Notes | Attachments

---

### MF-010 — Triage & Classification (Mobile)

**Actors:** ACT-002, ACT-003  
**Capabilities:** CAP-026  
**Requirements:** FR-TRG-001, FR-TRG-002, FR-TRG-003, FR-TRG-004, FR-TRG-005  
**Workflow:** WF-011  

#### Description
Mobile triage workflow for Programme Managers and District Officers. Displays AI classification suggestion. Allows triage outcome entry (risk level, concern category, assignment).

#### Screens
- `TriageQueueScreen` — filtered triage queue; SLA clock countdown per signal
- `TriageDecisionScreen` — AI suggestion panel + manual override fields

#### Technical Notes
- SLA countdown timer using local time offset from server-provided `sla_deadline` (UTC)
- AI suggestion displayed with confidence score; overridable
- SLA breach visual indicator (red border, badge)

---

### MF-011 — Response Action Recording

**Actors:** ACT-003, ACT-002  
**Capabilities:** CAP-039  
**Requirements:** FR-RSP-001, FR-RSP-003  
**Workflow:** WF-013  

#### Description
Create and submit response actions against triaged signals. Maker-checker: the creator submits for approval; a separate Programme Manager approves.

#### Screens
- `ResponseActionScreen` — action type, description, target districts, timeline
- `ResponseApprovalScreen` — approve / reject with comment

#### Technical Notes
- Maker-checker enforced: submitter's user ID compared against approver's on submit; server rejects same-user approval

---

### MF-012 — Response Evidence Upload

**Actors:** ACT-003, ACT-002  
**Capabilities:** CAP-039  
**Requirements:** FR-RSP-002  

#### Description
Upload photos, documents, or links as evidence for a response action.

#### Screens
- `EvidenceUploadScreen` — file picker, camera capture, or URL; type label; notes

#### Technical Notes
- Files uploaded to Azure Blob via pre-signed URL from `/api/v1/responses/{id}/evidence/`
- Compressed images before upload (`expo-image-manipulator`)

---

### MF-013 — KPI Dashboard (Mobile)

**Actors:** ACT-002  
**Capabilities:** CAP-034  
**Requirements:** FR-RPT-001  

#### Description
Mobile-optimised view of the national KPI dashboard: signal volume, SLA compliance rate, top concern categories, response coverage. Read from pre-aggregated cache (15-minute refresh).

#### Screens
- `DashboardScreen` — summary cards + sparkline charts; pull-to-refresh

#### Technical Notes
- Read from `/api/v1/reporting/dashboard/`
- Charts via `react-native-gifted-charts` or `victory-native`
- Cached locally for offline viewing (last successful fetch)

---

### MF-014 — SLA Alerts & Notifications

**Actors:** ACT-002, ACT-003  
**Capabilities:** CAP-040  
**Requirements:** FR-NOT-001, FR-NOT-002  
**Workflow:** WF-014  

#### Description
Push notifications for SLA warnings (75% elapsed), SLA breaches, signal assignments, and escalations. Notifications deep-link to the relevant signal detail or triage queue.

#### Technical Notes
- Push tokens registered via `expo-notifications` on login; stored server-side
- Deep linking via React Navigation `linking` config
- Notifications shown as banners when app is in foreground; handled via `addNotificationReceivedListener`
- Notification preferences respected (MF-016)

---

### MF-015 — Storage Management

**Actors:** ACT-004  
**Capabilities:** CAP-010  
**Workflow:** WF-EX-001  

#### Description
Monitor local device storage usage. Display warning at 400 MB; block new submissions at 500 MB. Guide user to sync pending drafts and free space.

#### Screens
- `StorageStatusScreen` — current usage bar; drafts pending count; sync button; clear synced data button

#### Technical Notes
- Storage calculated from WatermelonDB + `expo-file-system` media directory
- Warning toast shown at 400 MB on app launch
- Submission form disabled at 500 MB with clear guidance message

---

### MF-016 — User Profile & Settings

**Actors:** All  
**Capabilities:** CAP-001, CAP-003  
**Requirements:** FR-UAM-008  

#### Screens
- `ProfileScreen` — display name, email, role, district, MFA status, notification preferences
- `NotificationPreferencesScreen` — per event type toggle

---

### MF-017 — Language & Locale Switch

**Actors:** All  
**Capabilities:** CAP-005  
**Requirements:** FR-CFG-005  

#### Description
Switch the app interface language from the 6 supported AU official languages. Switching to Arabic triggers RTL layout mode.

#### Technical Notes
- `i18next` with JSON translation files per language code
- RTL via `I18nManager.forceRTL(true)` + app restart prompt
- Language preference stored in `expo-secure-store`

---

## 5. Navigation Structure

```
AppNavigator (Stack)
├── AuthStack (Stack) — unauthenticated only
│   ├── LoginScreen
│   ├── MFASetupScreen
│   ├── MFAVerifyScreen
│   └── GovernanceAcceptanceScreen
│
└── MainStack (Stack) — authenticated only
    ├── BottomTabNavigator
    │   ├── [Tab] HomeTab → DashboardScreen (ACT-002) | SignalListScreen (ACT-003/004)
    │   ├── [Tab] SubmitTab → FormsListScreen → SignalSubmissionScreen
    │   ├── [Tab] TriageTab → TriageQueueScreen (ACT-002/003)
    │   ├── [Tab] DraftsTab → DraftsListScreen (ACT-004)
    │   └── [Tab] ProfileTab → ProfileScreen
    │
    ├── SignalDetailScreen (from SignalListScreen)
    ├── TriageDecisionScreen (from TriageQueueScreen)
    ├── ResponseActionScreen (from SignalDetailScreen)
    ├── ResponseApprovalScreen (from SignalDetailScreen)
    ├── EvidenceUploadScreen (from ResponseActionScreen)
    ├── DraftDetailScreen (from DraftsListScreen)
    ├── StorageStatusScreen (from ProfileScreen or storage warning)
    └── NotificationPreferencesScreen (from ProfileScreen)
```

**Role-based tab visibility:**
- `SubmitTab`: ACT-004 (Field/App User), ACT-003 (District Officer)
- `TriageTab`: ACT-002 (Programme Manager), ACT-003 (District Officer)
- `DraftsTab`: ACT-004 (Field/App User)
- `HomeTab`: all roles, but renders different default screen by role

---

## 6. Offline Architecture

```
┌──────────────────────────────────────────────────┐
│              React Native App                    │
│                                                  │
│  UI Layer (React components)                     │
│       │                                          │
│  React Query (API cache + sync state)            │
│       │                    │                     │
│  Online path:         Offline path:              │
│  Axios → API          WatermelonDB (SQLite)       │
│       │                    │                     │
│  Server responses     Local forms, drafts,        │
│  streamed to DB       dashboard cache            │
│                                                  │
│  NetInfo listener: triggers sync on reconnect    │
│  Storage monitor: warns at 400MB, blocks at 500MB│
└──────────────────────────────────────────────────┘
```

**WatermelonDB Tables:**
- `forms` — form definitions (synced from server)
- `offline_drafts` — signal drafts pending sync
- `dashboard_cache` — last KPI dashboard payload
- `reference_data` — reference lists for form dropdowns
- `notifications_cache` — recent notifications for offline viewing

**Sync strategy:**
- Incremental: only changed records since `last_sync_at`
- Server-wins: server data overwrites local on conflict
- Draft preservation: failed syncs are marked `failed` and preserved; user can retry

---

## 7. Security Requirements

| Requirement | Implementation |
|---|---|
| JWT storage | `expo-secure-store` only; never AsyncStorage |
| TOTP secret storage | `expo-secure-store` (Keychain/Keystore) |
| No plaintext PII on device | Signal content scrubbed of sender PII before local storage |
| Certificate pinning | `axios-https-pinning` for production API calls |
| Root/jailbreak detection | `expo-device` + `jail-monkey` at app launch |
| Biometric lock | App lock after configurable inactivity (configurable, default 5 minutes) |
| Secure media storage | `expo-file-system` app-private directory; not in public storage |

---

## 8. Accessibility Requirements

| Requirement | Implementation |
|---|---|
| Touch targets ≥ 44×44 px | NFR-USA-002; enforced in StyleSheet |
| One-handed operation | Navigation thumb zone; FAB for primary action |
| WCAG 2.1 Level AA colour contrast | Verified per theme | NFR-USA-003 |
| Screen reader support | All components have `accessibilityLabel` |
| RTL layout (Arabic) | `I18nManager.forceRTL()` + RTL-aware StyleSheet |
| Error messages in plain language | No HTTP codes or stack traces shown to users |

---

## 9. Testing Requirements

| Type | Tool | Scope |
|---|---|---|
| Unit | Jest + React Native Testing Library | All service hooks, form renderer, state machine |
| Component | Jest + React Native Testing Library | Every screen component |
| Integration | Jest + mocked API | Offline draft sync, form download, signal submission |
| E2E | Playwright (via detox or Maestro on device; Playwright for web companion) | Critical journeys: login→submit→sync, triage workflow, MFA enrollment |
| Security | Jest + custom fixtures | JWT storage, certificate pinning, biometric lock |
| Offline | Jest with NetInfo mock | Draft creation, sync on reconnect, storage limit enforcement |
| Accessibility | `@testing-library/jest-native` axe-core | WCAG 2.1 AA on key screens |

Minimum test coverage: **80%** (enforced in CI pipeline).

---

## 10. App Structure (File System)

```
nims-mobile/
├── src/
│   ├── navigation/
│   │   ├── AppNavigator.tsx
│   │   ├── AuthStack.tsx
│   │   └── MainStack.tsx
│   ├── screens/
│   │   ├── auth/
│   │   │   ├── LoginScreen.tsx
│   │   │   ├── MFASetupScreen.tsx
│   │   │   ├── MFAVerifyScreen.tsx
│   │   │   └── GovernanceAcceptanceScreen.tsx
│   │   ├── signals/
│   │   │   ├── SignalListScreen.tsx
│   │   │   ├── SignalDetailScreen.tsx
│   │   │   └── SignalSubmissionScreen.tsx
│   │   ├── forms/
│   │   │   └── FormsListScreen.tsx
│   │   ├── triage/
│   │   │   ├── TriageQueueScreen.tsx
│   │   │   └── TriageDecisionScreen.tsx
│   │   ├── response/
│   │   │   ├── ResponseActionScreen.tsx
│   │   │   ├── ResponseApprovalScreen.tsx
│   │   │   └── EvidenceUploadScreen.tsx
│   │   ├── drafts/
│   │   │   ├── DraftsListScreen.tsx
│   │   │   └── DraftDetailScreen.tsx
│   │   ├── dashboard/
│   │   │   └── DashboardScreen.tsx
│   │   └── profile/
│   │       ├── ProfileScreen.tsx
│   │       ├── NotificationPreferencesScreen.tsx
│   │       └── StorageStatusScreen.tsx
│   ├── components/
│   │   ├── forms/
│   │   │   ├── DynamicFormRenderer.tsx
│   │   │   └── fields/              # One component per field type
│   │   ├── signals/
│   │   ├── triage/
│   │   ├── dashboard/
│   │   └── common/
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── signal.service.ts
│   │   ├── form.service.ts
│   │   ├── triage.service.ts
│   │   ├── response.service.ts
│   │   ├── sync.service.ts
│   │   ├── storage.service.ts
│   │   └── notification.service.ts
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useSignals.ts
│   │   ├── useOfflineSync.ts
│   │   ├── useStorageMonitor.ts
│   │   └── useNotifications.ts
│   ├── store/
│   │   ├── database.ts              # WatermelonDB initialisation
│   │   ├── models/
│   │   │   ├── Form.ts
│   │   │   ├── OfflineDraft.ts
│   │   │   └── DashboardCache.ts
│   │   └── schema.ts
│   ├── api/
│   │   ├── client.ts                # Axios instance; interceptors; JWT refresh
│   │   ├── signals.api.ts
│   │   ├── forms.api.ts
│   │   ├── triage.api.ts
│   │   ├── response.api.ts
│   │   └── reporting.api.ts
│   ├── i18n/
│   │   ├── index.ts
│   │   └── locales/
│   │       ├── en.json
│   │       ├── fr.json
│   │       ├── ar.json              # RTL
│   │       ├── pt.json
│   │       ├── sw.json              # Kiswahili
│   │       └── es.json
│   ├── constants/
│   ├── types/
│   └── utils/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/                         # Playwright / Maestro tests
├── docs/
│   ├── user/
│   └── developer/
├── app.json
├── package.json
├── tsconfig.json
├── jest.config.ts
└── eas.json
```

---

## 11. Assumptions

| ID | Assumption |
|---|---|
| A-001 | All 6 AU language translations will be provided by Africa CDC before app release |
| A-002 | WhatsApp Business API and SMS gateway credentials will be provided per member state for the `channels` backend; mobile app does not directly call WhatsApp |
| A-003 | Push notification infrastructure (Azure Notification Hub) will be provisioned as part of Azure deployment |
| A-004 | EAS Build will be used for generating signed APK/IPA for distribution to field users |
| A-005 | Field users operate Android devices meeting minimum API 26 requirements |

---

*Next: BIIM-P0-05 Service Catalog*

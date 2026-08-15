MySociety Development Roadmap & Implementation Plan

Approved Roadmap Amendment — Platform Super Admin Control Plane (2026-08-14)

This amendment adds an implementation phase for the MySociety internal team. It is blocked until the current tenant regression runner teardown is fixed and the existing full suite establishes a clean baseline. The amendment is approved scope but not an implemented feature claim.

Locked delivery sequence

Baseline gate: Fix Activity Feed regression teardown; complete the current full tenant regression suite without changing business behavior.

Schema migration: Add platform enums/tables and society lifecycle fields. Backfill existing societies to ACTIVE and prove no tenant lockout.

Platform auth: Implement separate platform credentials, mandatory MFA, token audience/type, rotating refresh sessions, CORS/rate limits, logout, and platform RBAC.

Provisioning: Implement transactional Society → Blocks → Wings → Units → founding Admin invitation flow.

Admin activation: Implement single-use/expiring activation, user link/create, approved Admin membership, lifecycle transition, and audit.

Platform society operations: Implement list/detail, Society Admin assignment/change, suspend/reactivate/archive, and read-only record projections.

Platform staff/audit: Implement staff invitation/status rules and immutable audit search.

Separate web panel: Build /platform-admin login/MFA/dashboard/society/staff/audit route tree. Do not merge it into the tenant Admin UI.

Security regression: Prove platform/tenant token separation, cross-society visibility boundaries, prohibited tenant writes, session revocation, no impersonation, immutable audit, concurrency, and existing regression preservation.

Contract/handover: Freeze OpenAPI/validators, update frontend handover, and mark the feature implemented only after all gates pass.

Backend work packages

Schema/migration: platform.ts, existing societies lifecycle fields, indexes/constraints/backfill.

Middleware/config: platform auth/RBAC, distinct token configuration, MFA, stricter limits, platform web CORS/cookie policy, redaction.

Modules: platform-auth, platform-dashboard, platform-societies, platform-staff, platform-audit.

Tests: platform-admin-regression.ts plus master-runner inclusion and all existing tenant regressions.

Scope boundary

Platform Super Admin creates societies and assigns/replaces Society Admins; Society Admin manages Residents/Guards and daily society operations. Platform cross-society operational views are read-only. No platform impersonation, private-chat access, secret/token/OTP display, daily tenant mutation, payment-status override, or hard delete is implemented by this phase.

Approved Roadmap Amendment — Row Houses and Buildings (2026-07-26)

This amendment supersedes the old 26-table/74-API/JSONB-only structure sequence.

Locked implementation decision

Layout types: ROW_HOUSE, BUILDING, MIXED.

New normalized tables: society_blocks, society_wings, society_units.

society_members.unit_id replaces free-text unit_identifier.

Table inventory: 29 core/domain tables, plus the existing auth_sessions infrastructure table (30 physical PostgreSQL tables total).

API inventory: 84 APIs after adding the 10 society-structure endpoints defined in TRD2.md.

structure_config remains temporary compatibility/display metadata, not the structure source of truth.

Revised dependency order

Preserve completed foundation, Auth, session, and Society work.

Update all eight source documents.

Add layout/unit enums and Drizzle schemas.

Generate and review the migration.

Migrate in order: societies → society_blocks → society_wings → society_units → society_members.

Backfill existing structure and membership mappings; stop on ambiguity.

Implement society-structure using routes.ts, validator.ts, and service.ts.

Update assisted onboarding to create structure in its existing transaction.

Runtime-test Row House, Building, Mixed, duplicate Unit, invalid placement, own-tenant 200, cross-tenant 403, and referenced-delete conflict.

Start onboarding-requests only after structure tests pass.

Integrate downstream maintenance, resident, vehicle, rental, complaint, visitor, SOS, and reporting workflows through unitId.

Non-regression gate

Before committing this phase, rerun all existing Auth and Society checks: type-check, build, login, membership selection, access-token issue, refresh-session behavior, own-society 200, and cross-society 403. No authentication, tenant isolation, queue, realtime, logging, i18n, or error-contract change is authorized by this amendment.

Status: Derived strictly from six source documents — PRD.md, TRD2.md, RULES2.md, User-Flow-Navigation.md, BackendArchitectures.md, DatabaseDesign2__1_.md. No feature, API, table, module, user role, or technology has been invented beyond what these documents state. Every point the source documents leave open is marked "Not specified in the provided project documents." This document does not redesign the backend architecture, does not redesign the database, and does not modify business rules — it sequences and operationalizes what those five documents already define.

SECTION 0 — Project Foundation

Project Overview: MySociety (formerly "IN-OUT") is a Society Management SaaS application that digitizes the daily operations of Indian residential societies — replacing informal, paper-based coordination between Secretaries/Admins, Residents (Owner-Resident, Non-Resident Owner/Landlord, Tenant-Resident), and Security Guards with a structured digital workflow.

Business Goal: Give every society three role-specific, senior-citizen-friendly dashboards (Admin, Resident, Guard) that solve four documented friction points — (1) admins/residents wasting time tracking each other down for approvals, dues, and complaints; (2) poor visibility over who is residing in rented premises; (3) gate congestion/security risk on move-in/move-out days; (4) lack of transparency in financial ledger, billing, and amenity-booking transparency.

Why this product exists: The competitive set (MyGate, NoBrokerHood, ApnaComplex, ADDA — per RULES2.md Section 1) already validates the market; MySociety differentiates on Gujarati-language support, frictionless onboarding (no mandatory legal-document uploads), and server-enforced resident sub-role separation (Owner-Resident / Landlord / Tenant-Resident) rather than a single generic "resident" role.

SaaS Architecture: Multi-tenant, where one society = one tenant, enforced via a society_id column present and checked on every business table and every query (RULES2.md Section 5; DatabaseDesign2 Section 10). Backend is a layered Node.js/Express REST API (TypeScript, strict mode) with PostgreSQL via Drizzle ORM, Redis + BullMQ for async work, and Socket.IO/ws for realtime events.

High-Level System Overview:

Mobile/Web Client (3 role-specific UIs: Admin, Resident, Guard — i18n: en/hi/gu)
        │
        ▼
Express REST API  →  Auth/Tenant Middleware  →  Zod Validation  →  Service Layer
        │                                                              │
        ▼                                                              ▼
  Socket.IO / ws (realtime: guest-approval popups,          PostgreSQL via Drizzle ORM
  live activity feed, chat, SOS)                             (29 documented tables,
        │                                                     society_id-scoped)
        ▼
  BullMQ / Redis (async: notifications, WhatsApp/email, PDF receipts/invoices)
        │
        ▼
  External services: Razorpay (payments), S3-compatible storage (files),
  WhatsApp Business API/Gupshup/Twilio, nodemailer/Resend/SendGrid

SECTION 1 — Source of Truth

Every development decision in this roadmap comes only from the following six documents. Where they are silent, this roadmap says so explicitly rather than filling the gap with an assumption:

#

Document

Role

1

PRD.md

Product Requirement Document — features, roles, resident sub-role matrix

2

TRD2.md

Technical Requirement Document — API inventory, business/technical constraints, traceability matrix, open questions

3

RULES2.md

Business Rules — tech stack, what to do/avoid, error handling, AI boundaries, compliance

4

User-Flow-Navigation.md

Complete application & web flow — screen hierarchy, navigation, role-wise journeys

5

BackendArchitectures.md

Backend architecture — folder structure, layered pattern, 21-module API architecture

6

DatabaseDesign2__1_.md

Final database design — 29 core tables, relationships, constraints, indexes

No backend developer, frontend developer, QA engineer, DevOps engineer, or AI coding assistant should introduce a feature, API, table, or business rule that cannot be traced to one of these six documents. If a gap is found, it is escalated per Section 15 (Pre-Implementation Decisions Register), not resolved by guessing.

SECTION 2 — Project Rules (Non-Negotiable)

Only rules already defined in the six documents. No new rule has been added.

Category

Rule

Source

Tenant Scoping

Every business table carries society_id; every query is scoped by it — no cross-tenant leaks, ever

RULES2 §5; DatabaseDesign2 §10

Architecture Pattern

route → validate → service → respond; routes are thin, business logic lives in services; no separate controller or repository layer — data access is owned inside each module's service

RULES2 §5; BackendArchitectures §3, §5

Database

PostgreSQL, multi-tenant, one society = one tenant scope

RULES2 §4

ORM

Drizzle ORM — query builder by default; raw SQL only for migrations or proven performance cases

RULES2 §4

Validation

Zod — every request body/query/params parsed through a schema before touching a service

RULES2 §4

Async/Jobs

Redis + BullMQ for all notification/receipt/PDF/WhatsApp/email work — HTTP response never waits on these

RULES2 §5

Realtime

Socket.IO or native ws (either/or, unresolved) — guest-approval popups, live activity feed, chat, SOS pings

RULES2 §4

Transactions

DB transactions required for any operation writing to more than one table

RULES2 §5

Auth

Phone/password; 5-minute Selection JWT; 15-minute Access JWT; 30-day opaque rotating refresh session; verified membership/role/Society context

Locked Auth decision

Payments

Razorpay SDK only; raw card/bank data is never touched or stored

RULES2 §4, §9

i18n

English, Hindi, Gujarati from day one via i18next; no hardcoded UI strings

RULES2 §4, §10

Error Handling

Central Express error middleware; typed error classes (NotFoundError, ValidationError, UnauthorizedError, ConflictError); uniform JSON error shape { error: { code, message } }; no stack traces leaked to clients

RULES2 §7

Naming/UUIDs

Every table uses a server-generated UUID primary key

DatabaseDesign2 §4

QR Codes

Never static/reusable — signed, single-use, time-boxed tokens for guest QR, amenity QR, move-pass QR alike

RULES2 §6

Onboarding

No mandatory legal-document uploads (Lease Agreements, Police Verification Certificates) for tenant/landlord onboarding

RULES2 §2, §6, §9; PRD preamble

Environment Rules

dotenv + Zod-validated env schema at boot; app refuses to start if a required var is missing

RULES2 §4

Compliance

DPDP Act 2023 considerations (consent, minimization, secure storage, right to erasure); gate logs retained 90 days then deleted; all log searches/exports/access audited; financial edits produce immutable versioned audit history

RULES2 §9

AI-Assisted Development

Never invent features/APIs/tables/roles; never change schema/auth/tenancy without explicit confirmation; never skip ahead in the phase plan; ask before deleting/overwriting files or migrations

RULES2 §8

Working Rules

Confirm a phase is complete and tested before starting the next ("NEXT" convention); prefer incremental, testable commits

RULES2 §12

SECTION 3 — Dependency Graph

Module dependency order, derived from the FK relationships in DatabaseDesign2__1_.md §5 and the module responsibilities in BackendArchitectures.md §9:

Authentication (auth)
  ↓
Society (society)                      [creates societies + first admin society_member]
  ↓
Society Structure (society-structure)  [creates Blocks/Wings/Units]
  ↓
Onboarding Requests (onboarding-requests)   [residents/guards join a society]
  ↓
User Management (user-management)      [admin invites/manages roster]
  ↓
   ├── Financial Ledger (financial-ledger)
   ├── Complaints (complaints)
   ├── Notices & Polls (notices-polls)
   ├── Chat (chat)
   ├── Family Management (family-management)   [family_members, vehicles]
   ├── Emergency Directory (emergency-directory)
   └── Guest Management (guest-management)     [guest_approval_requests, guests]
              ↓
        Activity Feed (activity-feed)          [gate_activity_logs — depends on guests + guest_approval_requests]
  ↓
Invoices (invoices)                            [depends on society_members]
  ↓
Payments (payments)                            [depends on invoices]
  ↓
Dues (dues)                                    [reads invoices + payments]
  ↓
SOS (sos)                                      [depends on society_members]
  ↓
Notifications (notifications)                  [cross-cutting; depends on society_members, fired by nearly every module above]
  ↓
Tenancy Governance (tenancy-governance)         [new module — depends on society_members / onboarding]
  ↓
Move-In/Move-Out (move-in-move-out)             [new module — depends on society_members, invoices/dues for NOC clearance]
  ↓
Amenity Rental (amenity-rental)                 [new module — depends on society_members]

Reading the graph: auth → society → society-structure → onboarding-requests → user-management is a strict linear chain (each module's rows cannot exist without the previous module's rows). From user-management onward, financial-ledger, complaints, notices-polls, chat, family-management, emergency-directory, and guest-management can be built in parallel by independent workstreams because none of them depend on each other — they only depend on an approved society_members row existing. activity-feed depends on guest-management (its FK targets are guests/guest_approval_requests). invoices → payments → dues is a strict chain. sos and notifications depend only on society_members but are placed late because notifications is fired by nearly every other module and is easiest to build once those triggers exist. The three PRD-revision modules (tenancy-governance, move-in-move-out, amenity-rental) come last because their database tables are not specified in the provided project documents (BackendArchitectures §9.18–9.20) and require a schema-design pass before implementation.

SECTION 4 — Implementation Roadmap (High-Level Phases)

Phase

Name

Objective

Key Deliverables

Dependencies

Completion Criteria

0

Initialization

Establish repo, tooling, and project conventions

Git repo, TypeScript strict config, linting, .env.example, README

None

Repo builds/lints clean with zero source files

1

Project Setup

Stand up the skeleton every module will plug into

src/config, src/db, src/middleware, src/errors, src/locales, src/lib, src/jobs, src/realtime folders (per BackendArchitectures §4)

Phase 0

App boots, refuses to start on missing env var, health-check route responds

2

Database

Implement all 29 documented core tables via Drizzle migrations

Full schema, FKs, constraints, indexes (Section 6 below)

Phase 1

All 29 core tables migrate cleanly on a fresh database; rollback verified

3

Authentication

Login + role selection + tenant/role middleware

auth module, auth/tenant middleware

Phase 2 (users, society_members)

Login issues a valid session/token carrying role + society_id (mechanism per Section 15, Decision #1)

4

Core Backend

Build the 21 documented modules in dependency order (Section 5)

All module routes/services/validators per Section 4A

Phase 3

Every module's happy-path + failure-path tests pass

5

Frontend

Build the 3 role-specific UI trees in navigation order (Section 8)

Auth/onboarding screens → 3 dashboards → feature screens

Phase 4 APIs available

Every screen in User-Flow-Navigation.md is implemented and wired to its API

6

Integration

Wire realtime (Socket.IO/ws) and async (BullMQ) paths end-to-end

Guest-approval popup, live activity feed, chat, SOS realtime; notification/WhatsApp/email/PDF job queues

Phases 4–5

Realtime events and queued jobs verified in a staging environment

7

Testing

Full regression across backend + frontend

Unit, integration, and role-based authorization test suites (Section 12)

Phase 6

All documented test categories pass; no P0/P1 defects open

8

Deployment

Environment preparation, migration run, monitoring

Deployment plan executed (Section 13)

Phase 7

App running in target environment; logging/monitoring active

9

Production Release

Go-live

Production cutover

Phase 8

Product live; Section 15 decisions register reviewed and closed or explicitly accepted as open

SECTION 4A — Backend Execution Blueprint (Most Important)

This is the primary working guide for backend developers. It is scoped to the architecture actually documented in BackendArchitectures.md: there is no separate controller.ts or repository.ts file — the request pipeline is routes.ts → middleware → validator.ts → service.ts → Drizzle/db, with the service layer owning all data access directly (BackendArchitectures §5: "Repositories: Not specified in source documents as a distinct named layer"). Every module below follows this exact pattern; nothing beyond it is invented.

4A.0 — Standard Templates (apply to every module below)

Standard File Set per Module (src/modules/<module-name>/):

File

Purpose

routes.ts

Maps HTTP verb + path to the module's service functions; delegates immediately, contains no business logic

validator.ts

Zod schemas for every request body/query/params this module accepts

service.ts

All business logic, all Drizzle queries/transactions, all realtime/job triggers for this module

types.ts

Module-local TypeScript types/interfaces (where the module's shape isn't already covered by db/schema)

Any additional per-module file (a separate controller.ts, repository.ts, dto.ts, etc.) is not specified in source documents as part of the architecture and should not be introduced without the explicit confirmation RULES2 §8 requires for architecture changes.

Standard 13-Step Implementation Order (apply verbatim to every module, module-specific detail noted where it varies):

Create the module folder under src/modules/<module-name>/.

Confirm the Drizzle schema for every table this module touches already exists in src/db/schema/ (built in Phase 2 / Section 6 — do not create tables from inside a module).

Write types.ts for any module-local shapes not already covered by the Drizzle schema types.

Write validator.ts — one Zod schema per request body/query/params combination this module's API list requires.

Write service.ts skeleton — one exported function per API this module owns, each wrapped so multi-table writes use a Drizzle transaction (RULES2 §5).

Implement each service function's business logic against the constraints documented for that module (Section 4A per-module blocks below).

Wire any BullMQ job enqueue calls (notifications, WhatsApp/email, PDF) inside the service function — never inline/synchronous.

Wire any Socket.IO/ws emit calls inside the service function for modules that are realtime per BackendArchitectures §2 (guest-management, activity-feed, chat, sos).

Write routes.ts — attach the auth/tenant middleware, the module's validator.ts schema, then call the matching service.ts function; no logic in the route handler itself.

Register the module's router in the app's route mount (app.ts/server.ts).

Test the API per Section "Testing" below for this module (positive, negative, authorization, validation, edge cases, DB verification).

Review the diff against the module's block in Section 4A and against the API Inventory (TRD2 §3) — confirm no endpoint was added or dropped.

Commit per the Git Workflow below, then move to the next module in the Section 5 order.

Standard Completion Checklist (verify before leaving any module):
✓ APIs match TRD2 §3 exactly · ✓ Zod validation covers every field in TRD2 §4/§7 · ✓ Database writes match DatabaseDesign2 §2/§6 · ✓ Authorization matches BackendArchitectures §8 role table · ✓ Errors use the typed classes → uniform JSON shape · ✓ pino logs include society ID, user ID, route (RULES2 §5) · ✓ Happy-path + failure-path tests pass · ✓ This document's module block updated if any documented gap was resolved via Section 15

Standard Git Workflow:

Commit at the end of each numbered step above that produces a working, testable unit (not one giant commit per module).

Commit message convention: <module>: <what> (e.g. financial-ledger: add maker-checker approval to ledger entry service) — RULES2 §5 requires meaningful, scoped commit messages.

Push after each module's Completion Checklist is fully green.

Open a PR per module (not per phase); merge only after the module's tests pass and, for payment/auth code specifically, after human line-by-line review (RULES2 §8).

Do not start the next module's PR until the current module's PR is merged, per the "NEXT" convention (RULES2 §12).

Standard Next-Phase Entry Criteria: A module is NOT READY FOR NEXT PHASE unless every item in the Standard Completion Checklist is checked and any module-specific "Blocking Decisions" listed below are either resolved or explicitly accepted as deferred by the product owner.

4A.1 auth

Phase Objective: Establish login and post-login role selection — the entry point every other module's auth/tenant middleware depends on.

Prerequisites: Phase 1 skeleton complete; users and society_members tables migrated (Section 6, steps 1 and 3).

Files to Create: src/modules/auth/routes.ts, validator.ts, service.ts, types.ts; src/middleware/auth.ts (JWT/session verification, extracts role + society_id); src/middleware/asyncHandler.ts.

Database Work: Reads users on login; reads/writes society_members on role selection (initial pending-row context). No new tables.

API Implementation: POST /auth/login accepts phone/password and issues a Selection JWT; POST /auth/select-role re-verifies the selected membership and issues the Access JWT plus opaque refresh session.

Dependencies: society, onboarding-requests, and every other module's middleware depend on auth.ts being complete. society and onboarding-requests cannot be tested end-to-end without this module.

Testing: Positive — valid login issues a token/session; negative — invalid credentials return UnauthorizedError; edge — auth payload must be able to carry role + society_id once established (RULES2 §4), verify this holds after select-role.

Blocking Decisions: Auth mechanism (JWT vs. session), request/response body shapes — see Section 15, Decisions #1–#2.

4A.2 society

Phase Objective: Provision a society from the Platform Super Admin control plane and let tenant roles read their own society settings — the tenant root every other table's society_id points at.

Prerequisites: Platform auth/MFA and audit modules complete; societies, normalized structure, and society_admin_invites tables migrated.

Files to Create: src/modules/platform/societies/routes.ts, validator.ts, service.ts; tenant read route remains in src/modules/society.

Database Work: POST /platform/societies inserts the society, normalized structure, lifecycle history, platform audit record, and hashed founding-Admin invitation in one Drizzle transaction. The approved Admin membership is created only when the invitation is consumed.

API Implementation: POST /platform/societies (Platform Super Admin only), founding-Admin activation endpoint, and GET /society/:societyId (Admin, Resident, Guard — own society only). Tenant POST /society is disabled after migration.

Dependencies: Every subsequent tenant module depends on an active societies row and an approved Admin membership.

Testing: Positive — provisioning and later activation complete atomically; negative — invalid structure/invite data rejected; authorization — tenant Admin cannot create a society; rollback — no partial society/structure/invite remains after failure.

4A.3 onboarding-requests

Phase Objective: Let Residents and Guards request to join an existing society, and let Admins approve/reject those requests.

Prerequisites: society module complete.

Files to Create: src/modules/onboarding-requests/routes.ts, validator.ts, service.ts.

Database Work: Inserts society_members (status=pending); approval is a transaction (status update + dashboard-access grant); rejection is a status update only, history stays visible (BackendArchitectures §9.3).

API Implementation: POST /onboarding/resident-request, POST /onboarding/guard-request, GET /onboarding/requests, POST /onboarding/approve, POST /onboarding/reject. Resident requests accept a same-tenant unitId; partial UNIQUE (society_id, user_id, unit_id) prevents duplicate resident requests, while partial UNIQUE (society_id, user_id, role) covers Admin/Guard.

Business Constraints: No mandatory legal-document uploads (RULES2 §2, §6, §9); approval depends on cross-checking self-entered data, duplicate-flat prevention, and audit logging (PRD.md §5).

Dependencies: user-management and every resident/guard-facing module depend on approved society_members rows from here.

Testing: Positive — duplicate-unit request rejected by the composite UNIQUE constraint; negative — unapproved member cannot access any resident/guard API; DB verification — approval and rejection both preserve full history (no hard delete).

4A.4 user-management

Phase Objective: Let Admins invite and manage the society roster directly (as opposed to self-serve join requests).

Prerequisites: onboarding-requests complete; invites table migrated.

Files to Create: src/modules/user-management/routes.ts, validator.ts, service.ts.

Database Work: invites, society_members, users.

API Implementation: POST /users/invite, GET /users/members, POST /users/invite/:inviteId/revoke — Admin only.

Dependencies: None new beyond onboarding-requests; this is the last "chain" module before the parallel workstream in Section 4A.5–4A.11 opens up.

Testing: Authorization — every route must reject non-Admin callers; positive — invite → accept flow produces an approved society_members row.

From this point, financial-ledger, complaints, notices-polls, chat, family-management, emergency-directory, and guest-management (4A.5–4A.11) have no dependency on each other and can be assigned to parallel workstreams. activity-feed (4A.12) must follow guest-management.

4A.5 financial-ledger

Phase Objective: Level 4.8A delivers an Admin-only income/expense ledger with immutable audit history. Level 4.8B adds optional private receipt/bill attachments. Maker-checker is deferred from MVP by the product-owner decision dated 2026-07-28.

Prerequisites: user-management and Level 4.8A complete; financial_ledger_entries, audit_logs, and the Level 4.8B attachments metadata migration applied.

Files to Create: src/modules/financial-ledger/ledger-attachment.controller.ts, ledger-attachment.service.ts, ledger-attachment.validator.ts; src/lib/object-storage.ts; src/jobs/notifyLedgerEntry.ts (BullMQ job).

Database Work: Level 4.8A uses financial_ledger_entries and append-only audit_logs. Level 4.8B adds storage_key, original_file_name, mime_type, size_bytes, created_at, and deleted_at to the polymorphic attachments table; file bytes are never stored in PostgreSQL.

Receipt Attachment (Level 4.8B): Optional JPG/PNG/PDF only, default maximum 5 MiB. The API issues a five-minute S3-compatible presigned upload URL, verifies the stored object metadata before confirming the row, and issues short-lived download URLs. Production files are private and never written to local disk.

API Implementation: Level 4.8A — POST /finance/ledger, GET /finance/ledger, GET /finance/ledger/:entryId, PATCH /finance/ledger/:entryId, DELETE /finance/ledger/:entryId. Level 4.8B — POST /finance/ledger/:entryId/attachments/upload-url, POST /finance/ledger/:entryId/attachments/confirm, GET /finance/ledger/:entryId/attachments/:attachmentId/download-url, DELETE /finance/ledger/:entryId/attachments/:attachmentId. Admin only.

Business Logic: Every ledger create/edit/delete and attachment add/delete appends an immutable audit record. Tenant identity comes from the verified Access Token. Notification jobs carry MySociety company-logo/deep-link metadata and never expose a private receipt on the lock screen. Maker-checker is not simulated with missing fields; a future implementation must add an explicit schema/API decision, prevent self-approval, require a rejection reason, and define the single-Admin fallback.

Testing: Level 4.8A regression verifies CRUD, authorization, tenant isolation, audit history, and soft-delete. Level 4.8B must reject unsupported MIME types, oversized files, cross-tenant keys, unconfirmed uploads, and deleted attachments; full upload/download verification requires a configured S3-compatible test bucket.

4A.6 complaints

Phase Objective: Complaint/ticket raising and Kanban-style status tracking.

Prerequisites: user-management complete; complaints, complaint_status_history tables migrated.

Files to Create: src/modules/complaints/routes.ts, validator.ts, service.ts.

Database Work: complaints, complaint_status_history (FK complaint_id, CASCADE).

API Implementation: POST /complaints, GET /complaints, GET /complaints/:complaintId, PATCH /complaints/:complaintId/status. Create/read — Resident; read-all/status-update — Admin.

Business Logic: Only Admin changes status; every status change is appended immutably to complaint_status_history, never overwritten.

Testing: Authorization — non-Admin cannot call the status-update route; DB verification — status history is append-only.

4A.7 notices-polls

Phase Objective: Digital circulars/notices and opinion/voting polls with attachments, view-count analytics, and results.

Prerequisites: user-management complete; notices, poll_options, poll_votes, notice_views, attachments tables migrated.

Files to Create: src/modules/notices-polls/routes.ts, validator.ts, service.ts; src/jobs/notifyNewNotice.ts.

Database Work: notices (CHECK kind='poll' OR poll_closes_at IS NULL), poll_options (CASCADE from notices), poll_votes, notice_views (CASCADE from notices), attachments.

API Implementation: POST /notices, GET /notices, GET /notices/:noticeId, POST /notices/:noticeId/view, POST /notices/:noticeId/vote. Create — Admin only; vote — resident sub-role gated (AGM/binding excludes Tenant-Resident).

Business Logic: A poll must have ≥2 options — enforced at the service layer in one transaction creating the notice + options, since a DB CHECK cannot enforce a minimum child-row count. One-vote-per-resident-per-poll is flagged as not cleanly enforceable at the DB level today (service-layer enforced until the poll_votes.notice_id denormalization from Section 15, Decision #10 is confirmed).

Testing: Positive — poll creation with 2+ options succeeds atomically; negative — poll creation with <2 options rolls back entirely; authorization — Tenant-Resident blocked from AGM (binding) voting but allowed on non-binding polls.

4A.8 chat

Phase Objective: Society Square (open community chat) and Official Broadcast (Admin-only one-way channel).

Prerequisites: user-management complete; chat_channels, chat_messages tables migrated; realtime layer scaffolded.

Files to Create: src/modules/chat/routes.ts, validator.ts, service.ts; src/realtime/chat.ts (Socket.IO/ws handlers).

Database Work: chat_channels (composite UNIQUE (society_id, channel_type)), chat_messages (CASCADE from chat_channels).

API Implementation: GET /chat/channels, GET /chat/channels/:channelId/messages, POST /chat/channels/:channelId/messages. Realtime delivery via Socket.IO/ws.

Business Logic: If channel_type='admin_broadcast', sender's role must be Admin (service-layer check). Landlord (Non-Resident Owner) is read-only/broadcast-only in Society Square.

Testing: Authorization — non-Admin posting to admin_broadcast rejected; Landlord posting to Society Square rejected; realtime — message delivery verified over the socket connection.

4A.9 family-management

Phase Objective: Household & Vehicle Directory — family/domestic-help profiles and vehicle registration for parking/guard reference.

Prerequisites: user-management complete; family_members, vehicles tables migrated.

Files to Create: src/modules/family-management/routes.ts, validator.ts, service.ts.

Database Work: family_members (CASCADE from society_members, CHECK age 0–120), vehicles (CASCADE from society_members).

API Implementation: POST/GET/PATCH/DELETE /family/members, POST/GET/PATCH/DELETE /family/vehicles. CRUD — Resident (own); read — Guard (plate lookup only).

Business Logic: Guard plate-number lookup needs a denormalized society_id on vehicles — recommended but not yet applied (DatabaseDesign2 §11); enforce cross-society plate scoping at the service layer until that column is added.

Testing: Validation — age outside 0–120 rejected; authorization — Guard can only read (plate lookup), never write.

4A.10 emergency-directory

Phase Objective: Local Emergency Directory reference data (hospitals, police, fire, pharmacies) feeding SOS and the Guard's offline escalation manual.

Prerequisites: user-management complete; emergency_contacts table migrated.

Files to Create: src/modules/emergency-directory/routes.ts, validator.ts, service.ts.

Database Work: emergency_contacts (society_id nullable — allows platform-wide default contacts alongside per-society ones).

API Implementation: GET /emergency-contacts. Admin, Resident, Guard. Non-Resident Owner (Landlord) is not eligible.

Testing: Authorization — Landlord blocked; positive — platform-wide contacts (society_id IS NULL) returned alongside society-specific ones.

4A.11 guest-management

Phase Objective: Real-Time Visitor Verification, Pre-Approved Guest QR Generator, and Guard visitor logging/scanning — the module activity-feed depends on.

Prerequisites: user-management complete; guest_approval_requests, guests tables migrated; realtime layer scaffolded.

Files to Create: src/modules/guest-management/routes.ts, validator.ts, service.ts; src/realtime/guestApproval.ts; src/lib/qr.ts (sign/verify helper).

Database Work: guest_approval_requests (FK societies, society_members requesting-guard), guests (FK society_members), each with a version column for optimistic concurrency.

API Implementation: POST /guests/approval-requests, PATCH /guests/approval-requests/:requestId, POST /guests/pre-register, GET /guests/pre-register, POST /guests/scan.

Business Logic: "One Decision Rule" — atomic, locked after submission; optimistic concurrency via version resolves simultaneous decisions; duplicate guard requests within 5 minutes return the cached result. QR codes are signed, single-use, time-boxed (valid_until > valid_from); expired scans fail at the read path; used_at set on first successful scan.

Testing: Concurrency — two simultaneous decisions on one request resolve via version without a double-write; QR — expired token scan fails cleanly; duplicate-request caching verified within the 5-minute window.

4A.12 activity-feed

Phase Objective: Real-time chronological Gate Activity Monitor / Daily Gate Activity Log, guard-scoped with 90-day retention.

Prerequisites: guest-management complete (FK targets guests/guest_approval_requests); gate_activity_logs table migrated.

Files to Create: src/modules/activity-feed/routes.ts, validator.ts, service.ts; src/realtime/activityFeed.ts; src/jobs/purgeExpiredGateLogs.ts (90-day retention job).

Database Work: gate_activity_logs — CHECK exactly one of guest_id/approval_request_id non-null; index (society_id, occurred_at).

API Implementation: GET /activity-feed (naming per TRD2 API list, module truncated in source excerpt — endpoint scope: view activity feed). Guard access limited to assigned gate + current operational window; Admin/Landlord may view broader activity reports.

Business Logic: Logs retained 90 days then deleted; all searches, exports, and access to logs are audited (PRD.md §4A.VI, §4-Guard.III).

Testing: Authorization — Guard cannot query outside assigned gate/window; scheduled job — logs older than 90 days are purged and the purge itself is audited.

4A.13 invoices

Phase Objective: Automated/ad-hoc maintenance bill generation with split-billing and routing (utilities → Tenant, repairs → Landlord).

Prerequisites: user-management complete; invoices, invoice_line_items tables migrated.

Files to Create: src/modules/invoices/routes.ts, validator.ts, service.ts; src/jobs/generateInvoicePdf.ts.

Database Work: invoices (FK societies, society_members), invoice_line_items (CASCADE from invoices); line-item sum must equal total_amount (service/trigger-enforced per DatabaseDesign2 §11).

API Implementation: Create/List/Get Invoice. Create — Admin only; Read — Admin sees all, Resident sees own.

Testing: DB verification — line-item sum always equals total_amount after every write; edge — ad-hoc single-user invoice against the monthly (society_member_id, billing_period) UNIQUE constraint is flagged for product-owner decision (Section 15, Decision #9) before this path ships.

4A.14 payments

Phase Objective: Razorpay-backed Payment Portal, webhook handling, and the Admin's strict Payment Edit & Audit Trail.

Prerequisites: invoices complete; payments, audit_logs tables migrated.

Files to Create: src/modules/payments/routes.ts, validator.ts, service.ts; src/lib/razorpay.ts; src/jobs/generateReceiptAndNotify.ts.

Database Work: payments (FK invoices, UNIQUE razorpay_order_id/idempotency_key), audit_logs.

API Implementation: POST /payments/:invoiceId/pay, POST /payments/webhook, GET /payments/:paymentId, PATCH /payments/:paymentId/correct. Pay — Resident; Correct — Admin only.

Business Logic: Webhook signature-verified; handles payment failure, signature mismatch, duplicate delivery (idempotency_key). Corrections follow only Pending → Paid, Paid → Corrected, Corrected → Paid; original logs immutable; every correction is a new, timestamped, reason-carrying audit record; corrected amounts sync receipt/dues/completed-dues; prior receipt marked Deprecated, new receipt generated and sent.

Testing: Idempotency — duplicate webhook delivery does not double-process a payment; correction — an illegal transition (e.g. Pending → Corrected) is rejected; DB verification — original payment row is never overwritten.

4A.15 dues

Phase Objective: Dues & Ledger History — Pending vs. Completed dues split with downloadable statements.

Prerequisites: payments complete.

Files to Create: src/modules/dues/routes.ts, validator.ts, service.ts.

Database Work: Reads only — invoices, payments. No new tables.

API Implementation: GET /dues/pending, GET /dues/completed. Resident, own dues only.

Testing: Positive — a payment correction (from payments) is reflected correctly in both pending and completed views without a separate write path.

4A.16 sos

Phase Objective: SOS panic trigger/resolution and the Guard's Two-Way broadcast.

Prerequisites: user-management complete; realtime layer scaffolded; sos_alerts table migrated.

Files to Create: src/modules/sos/routes.ts, validator.ts, service.ts; src/realtime/sos.ts.

Database Work: sos_alerts (never hard-deleted — safety audit record).

API Implementation: POST /sos, GET /sos, PATCH /sos/:alertId, POST /sos/broadcast. Trigger — Resident/Guard; acknowledge/resolve — Admin/Guard. Non-Resident Owner (Landlord) not eligible.

Business Logic: Guard's manual campus-wide/block-specific broadcast is distinct from a resident-triggered alert; the database representation of that distinction is not specified in the provided project documents — flag before building POST /sos/broadcast (Section 15, Decision #16).

Testing: Realtime — SOS ping reaches Guard dashboard, Admin, and resident emergency contacts simultaneously; authorization — Landlord blocked from triggering/viewing.

4A.17 notifications

Phase Objective: Cross-cutting Notification Hub aggregating events fired by every other module.

Prerequisites: All modules that enqueue notifications (financial-ledger, notices-polls, guest-management, payments, sos, etc.) should already exist so their job payloads can be tested end-to-end; notifications table migrated.

Files to Create: src/modules/notifications/routes.ts, validator.ts, service.ts; src/jobs/notificationQueue.ts (shared consumer for all module-fired notification jobs).

Database Work: notifications (composite index (society_member_id, read_at, created_at) for "unread-first, newest-first").

API Implementation: GET /notifications, PATCH /notifications/:notificationId/read. Own notifications only.

Testing: Deep-link — tapping a notification payload resolves to the correct module/resource; ordering — unread-first-newest-first index verified under load.

4A.18 tenancy-governance (new module — schema not specified)

Phase Objective: Tenant Governance Dashboard, Digital Rental Onboarding, and Remote Property Tax & NOC Vault.

Prerequisites: onboarding-requests/user-management complete. Blocking: database tables for this module are not specified in the provided project documents (BackendArchitectures §9.18) — a schema-design pass must be completed and confirmed (RULES2 §8) before Step 2 of the Standard Implementation Order can proceed.

Files to Create: src/modules/tenancy-governance/routes.ts, validator.ts, service.ts (service functions can be scaffolded now; database calls remain blocked).

API Implementation: POST /tenancy/link, GET /tenancy/link/:linkId, PATCH /tenancy/link/:linkId/terminate, POST /tenancy/rental-onboarding, POST /tenancy/noc-vault, GET /tenancy/noc-vault, POST /tenancy/noc-vault/:documentId/approve.

Business Logic: Unlink/lease-termination is a stateful transition with effective date, explicit landlord approval, authenticated action logging, and preserved historical linkage (superseded, never deleted). Rental onboarding requires no legal-document uploads. NOC approvals/co-signing require explicit authenticated approval; all downloads/vault accesses audited; vault access boundaries enforced.

Status: PENDING PRODUCT OWNER DECISION (Section 15, Decision #14) until table names/fields are confirmed. Do not scaffold Drizzle schema speculatively.

4A.19 move-in-move-out (new module — schema not specified)

Phase Objective: Move-In/Move-Out (NOC) Management — gate-pass request, Admin/Landlord approval, Guard scan.

Prerequisites: dues complete (NOC approval requires clearing pending maintenance dues). Blocking: database tables not specified in the provided project documents (BackendArchitectures §9.19).

Files to Create: src/modules/move-in-move-out/routes.ts, validator.ts, service.ts.

API Implementation: POST /move-pass, GET /move-pass, GET /move-pass/:passId, PATCH /move-pass/:passId/decision, POST /move-pass/scan.

Business Logic: No furniture may move out without clearing pending dues and obtaining a digital NOC; approval generates a QR for the moving truck; Guard's scan indicates NOC-Approved status.

Status: PENDING PRODUCT OWNER DECISION (Section 15, Decision #14) until schema is confirmed.

4A.20 amenity-rental (new module — schema not specified)

Phase Objective: Amenity Rental Manager — bookable society assets (Clubhouse, Guest Rooms, Party Lawn, Tennis Courts) with rates/deposits/usage rules.

Prerequisites: user-management complete. Blocking: database tables not specified in the provided project documents (BackendArchitectures §9.20).

Files to Create: src/modules/amenity-rental/routes.ts, validator.ts, service.ts.

API Implementation: POST /amenities, GET /amenities, POST /amenities/:amenityId/bookings, GET /amenities/:amenityId/bookings, GET /amenities/bookings/:bookingId.

Business Logic: Create — Admin only. Book — Owner-Resident, Tenant-Resident. Non-Resident Owner (Landlord) explicitly not eligible.

Status: PENDING PRODUCT OWNER DECISION (Section 15, Decision #14) until schema is confirmed.

4A.21 — Backend Daily Execution Plan

A day is treated as one focused implementation session. Estimated hours assume one backend developer following the Standard 13-Step Implementation Order per module. Modules 4A.5–4A.11 can be parallelized across developers; the plan below sequences them for a single-developer baseline — a team should compress the "parallel workstream" block accordingly.

Day

Phase / Module

Today's Goal

Files to Create

Est. Hours

Testing

Expected Output

Git Commit

Ready for Next Day?

1

Phase 0 — Init

Repo, TS strict config, lint, .env.example

package.json, tsconfig.json, .eslintrc, .env.example, README.md

4–6

N/A (tooling)

Repo builds/lints with zero source files

chore: initialize repo and tooling

Yes

2

Phase 1 — Setup

Config + error + logging skeleton

src/config/env.ts, src/errors/*.ts, src/lib/logger.ts

6

App refuses to boot on missing env var

Zod-validated env schema working

chore: add config, error classes, logger

Yes

3

Phase 1 — Setup

DB connection + middleware skeleton

src/db/index.ts, src/middleware/error.ts, src/middleware/asyncHandler.ts

6

Central error middleware returns uniform JSON shape

App connects to Postgres; health route responds

chore: add db connection and error middleware

Yes

4

Phase 1 — Setup

i18n + jobs + realtime skeleton

src/locales/en.json, hi.json, gu.json, src/jobs/index.ts, src/realtime/index.ts

6

Locale fallback verified

BullMQ connects to Redis; Socket.IO server boots

chore: add i18n, jobs, realtime skeleton

Yes

5–9

Phase 2 — Database

Migrate all 29 core tables in dependency order (Section 6)

src/db/schema/*.ts + Drizzle migration files

6/day (30 total)

Fresh-DB migration + rollback verified

Full schema live on a fresh database

db: migrate <table-group> (one commit per table group)

Yes, after rollback test passes

10–11

Phase 3 — Auth

auth module + auth/tenant middleware

Section 4A.1 files

6/day

Login issues valid session/token carrying role+society_id

Auth module complete

auth: implement login and role selection

Yes

12

Phase 4 — society

Platform society provisioning + tenant settings

Section 4A.2 files

6

Provisioning/invite transaction and tenant-create rejection verified

society module complete

society: implement platform provisioning and settings

Yes

13

Phase 4 — society-structure

Blocks/Wings/Units CRUD + tenant isolation

Approved amendment files

6

Placement, duplicate, own-tenant 200, cross-tenant 403, referenced-delete tests

Module complete

society-structure: implement normalized units

Yes

14

Phase 4 — onboarding-requests

Join requests + approval

Section 4A.3 files

6

Partial UNIQUE prevents duplicate unit requests

Module complete

onboarding-requests: implement join/approve/reject

Yes

14A

Phase 4 — user-management

Invite/manage roster

Section 4A.4 files

5

Authorization tests for Admin-only routes

Module complete

user-management: implement invite and roster

Yes

15–16

Phase 4 — financial-ledger

Level 4.8A Ledger CRUD + immutable audit; Level 4.8B optional receipt later; maker-checker deferred

Section 4A.5 files

6/day

Tenant/auth checks, audit append, soft delete, and notification scheduling verified

Level 4.8A complete; 4.8B blocked by Decision #19

financial-ledger: implement ledger with audit trail

Yes for 4.8A

17

Phase 4 — complaints

Complaint CRUD + status history

Section 4A.6 files

6

Status history append-only verified

Module complete

complaints: implement ticket management

Yes

18–19

Phase 4 — notices-polls

Notices + polls + voting

Section 4A.7 files

6/day

Atomic 2+-option poll creation verified

Module complete

notices-polls: implement notices and polling

Yes

20

Phase 4 — chat

Society Square + broadcast

Section 4A.8 files

6

Broadcast-channel Admin-only check

Module complete

chat: implement channels and messaging

Yes

21

Phase 4 — family-management

Family + vehicle CRUD

Section 4A.9 files

5

Age CHECK 0–120 verified

Module complete

family-management: implement household and vehicle directory

Yes

22

Phase 4 — emergency-directory

Emergency contacts read API

Section 4A.10 files

3

Landlord-blocked authorization test

Module complete

emergency-directory: implement contacts listing

Yes

23–25

Phase 4 — guest-management

Guest approval + pre-register + scan

Section 4A.11 files

6/day

Concurrency + QR-expiry tests

Module complete

guest-management: implement approval, pre-register, scan

Yes

26–27

Phase 4 — activity-feed

Gate activity monitor + retention job

Section 4A.12 files

6/day

Guard scope + 90-day purge job verified

Module complete

activity-feed: implement gate log and retention

Yes

28–29

Phase 4 — invoices

Invoice + line items

Section 4A.13 files

6/day

Line-item sum vs. total_amount check

Module complete

invoices: implement billing and line items

Yes

30–31

Phase 4 — payments

Razorpay + webhook + correction trail

Section 4A.14 files

6/day

Idempotency + illegal-transition tests

Module complete

payments: implement checkout, webhook, audit trail

Yes

32

Phase 4 — dues

Pending/completed views

Section 4A.15 files

3

Correction reflected without new write path

Module complete

dues: implement pending and completed views

Yes

33

Phase 4 — sos

SOS trigger/resolve + broadcast

Section 4A.16 files

6

Realtime multi-target delivery test

Module complete (pending Decision #16)

sos: implement trigger, resolve, broadcast

Conditional — flag Decision #16

34

Phase 4 — notifications

Notification hub

Section 4A.17 files

5

Unread-first-newest-first ordering under load

Module complete

notifications: implement hub and read tracking

Yes

35+

Phase 4 — new modules

tenancy-governance, move-in-move-out, amenity-rental

Scaffolded routes/validators only

—

N/A until schema confirmed

NOT READY FOR NEXT PHASE

wip: scaffold new-PRD modules pending schema

No — PENDING PRODUCT OWNER DECISION #14

36–40

Phase 5 — Frontend

Auth/onboarding screens → 3 dashboards (Section 8 order)

Per User-Flow-Navigation.md screen list

6–8/day

Screen-to-API wiring verified per screen

Frontend skeleton live against real APIs

frontend: implement <screen-group>

Yes

41–43

Phase 6 — Integration

Realtime + BullMQ end-to-end wiring

Cross-module realtime/job verification

6/day

Guest popup, live feed, chat, SOS, and all queued jobs verified in staging

Integration complete

integration: wire realtime and async paths

Yes

44–46

Phase 7 — Testing

Full regression

Test suites per Section 12

6/day

All categories in Section 12

Zero open P0/P1

test: full regression pass

Yes

47

Phase 8 — Deployment

Environment prep + migration run

Per Section 13

6

Migration dry-run on staging

Staging live

deploy: staging cutover

Yes

48

Phase 9 — Release

Production go-live

—

4

Production smoke test

Product live

release: production go-live

Final

SECTION 5 — Module Implementation Order

(Same order as Section 3/4A, restated as a flat list with the "why".)

Order

Module

Why It Comes After the Previous Module

1

auth

Every other module's middleware needs login + role selection to exist first

2

society

Needs an authenticated Admin; every tenant-scoped table needs a societies row to point at

3

society-structure

Needs a Society tenant; produces the Units that resident membership references

4

onboarding-requests

Needs a society and normalized Unit to join; produces the society_members rows every downstream module authorizes against

5

user-management

Needs approved membership flows to exist before an Admin can invite/manage a roster

6–12

financial-ledger, complaints, notices-polls, chat, family-management, emergency-directory, guest-management

Each depends only on an approved society_members row; no dependency on each other, so buildable in parallel

13

activity-feed

Its FK targets (guests, guest_approval_requests) are created by guest-management

14

invoices

Needs society_members; independent of modules 6–13 but sequenced before payments

15

payments

Needs invoices rows to pay against

16

dues

Read-only aggregation of invoices + payments; needs both to exist

17

sos

Needs society_members; realtime-heavy, benefits from the realtime layer already proven in chat/guest-management

18

notifications

Cross-cutting — easiest to build once the modules that fire notifications already exist, so job payloads can be tested against real triggers

19

tenancy-governance

New PRD module; requires a schema-design pass before implementation

20

move-in-move-out

Depends on dues (NOC requires clearing pending dues) and requires a schema-design pass

21

amenity-rental

New PRD module; requires a schema-design pass; no other module depends on it

SECTION 6 — Database Implementation Order

Migration order is derived directly from the foreign-key relationships documented in DatabaseDesign2__1_.md §5 — parent tables before child tables. The approved inventory is 29 core tables, including Blocks, Wings, and Units.

Step

Table

Depends On

Reason

1

users

—

No FK; global identity table

2

societies

—

No FK; tenant root

3

society_blocks

societies

Optional tenant-scoped building/tower/block

4

society_wings

society_blocks

Optional Wing; composite FK enforces the same Society and Block

5

society_units

societies, optional society_blocks, optional society_wings

Mandatory addressable row house or flat

6

society_members

users, societies, society_units, self (decided_by)

Junction between identity, tenant, and Unit; self-reference for approving Admin

7

auth_sessions

societies, society_members

Opaque refresh-token session scoped to selected membership/platform

8

invites

societies, society_members

Admin invitations scoped to a society

9

attachments

— (polymorphic, no DB FK)

No FK dependency at the database level; service-layer-enforced against supported entities

10

financial_ledger_entries

societies

Ledger scoped to a society

11

complaints

societies

Complaint scoped to a society

12

complaint_status_history

complaints (CASCADE)

Weak entity — history rows die with the complaint

13

notices

societies

Notice scoped to a society

14

poll_options

notices (CASCADE)

Weak entity of a poll-type notice

15

poll_votes

poll_options, society_members

Vote references both the option and the voter

16

notice_views

notices (CASCADE), society_members

View-tracking row per notice per member

17

chat_channels

societies

Channel scoped to a society

18

chat_messages

chat_channels (CASCADE), society_members

Weak entity of a channel

19

guest_approval_requests

societies, society_members

Must exist before gate_activity_logs can reference it

20

guests

society_members

Must exist before gate_activity_logs can reference it

21

gate_activity_logs

societies, guests (nullable), guest_approval_requests (nullable)

Requires exactly one of the two nullable FKs

22

invoices

societies, society_members

Billing scoped to a society and a member

23

invoice_line_items

invoices (CASCADE)

Weak entity of an invoice

24

payments

invoices

Payment against a specific invoice

25

sos_alerts

societies

Alert scoped to a society

26

audit_logs

societies

Audit record scoped to a society

27

family_members

society_members (CASCADE)

Weak entity of a household

28

vehicles

society_members (CASCADE)

Weak entity of a household

29

notifications

society_members

Notification target

30

emergency_contacts

societies (nullable)

Nullable — platform-wide defaults can migrate independent of any society existing

Rollback Strategy: Not specified in the provided project documents beyond Drizzle's standard migration tooling and the rule that AI-assisted work must ask before deleting/overwriting existing migrations (RULES2 §8; DatabaseDesign2 §8). Seed Data: Not specified in the provided project documents.

SECTION 7 — API Implementation Order

Full 84-API inventory is enumerated in TRD2.md §3, including APIs #75–84 for society-structure. Implementation sequence follows the Module Implementation Order (Section 5).

Sequence Block

APIs

Module

Auth Required

Depends On

1

Login, Select Role

auth

No / Yes

—

2

Create Society via /platform/societies, founding-Admin activation, Get Society Settings

platform/societies, society

Yes

platform-auth, auth

2A

APIs #75–84: structure read and Blocks/Wings/Units management

society-structure

Yes

society

3

Resident Join Request, Guard Join Request, List Pending Requests, Approve Request, Reject Request

onboarding-requests

Yes

society-structure

4

Invite User, and roster APIs

user-management

Yes

onboarding-requests

5

All financial-ledger APIs

financial-ledger

Yes

user-management

6

All complaints APIs

complaints

Yes

user-management

7

All notices-polls APIs

notices-polls

Yes

user-management

8

All chat APIs

chat

Yes

user-management

9

All family-management APIs

family-management

Yes

user-management

10

List Emergency Contacts

emergency-directory

Yes

user-management

11

All guest-management APIs

guest-management

Yes

user-management

12

Activity feed listing API

activity-feed

Yes

guest-management

13

All invoices APIs

invoices

Yes

user-management

14

All payments APIs

payments

Yes

invoices

15

List Pending/Completed Dues

dues

Yes

payments

16

All sos APIs

sos

Yes

user-management

17

List/Mark Read Notification

notifications

Yes

(fired by modules 5–16)

18

APIs #59–65

tenancy-governance

Yes

user-management + schema confirmation

19

APIs #66–69

move-in-move-out

Yes

dues + schema confirmation

20

APIs #70–74

amenity-rental

Yes

user-management + schema confirmation

SECTION 8 — Frontend Implementation Order

Per User-Flow-Navigation.md and PRD.md §5 role routing.

Platform Web: MFA Login → Create Society + Structure → Send Founding-Admin Invitation

Tenant Auth / Login Screen
  ↓
Role Selection (Admin / Resident / Guard)
  ↓
Role-Specific Onboarding
  ├── Admin: Activate Platform Invitation → Assigned Admin Membership
  ├── Resident: Society Selection → Unit → Occupancy Status (Owner/Tenant) → Pending-Approval screen
  └── Guard: Society Selection → Gate Assignment → Pending-Approval screen
  ↓
Role-Specific Dashboard (post-approval)
  ├── Admin Dashboard   — single-tap primary action buttons per PRD.md §5A (I–XI)
  ├── Resident Dashboard — adapts by sub-role (Owner-Resident / Landlord / Tenant-Resident), Universal features first (PRD.md §5B)
  └── Guard Dashboard    — high-speed, simplified, utilitarian (PRD.md §5C)
  ↓
Feature Screens (built per dashboard, in the module order of Section 5):
  User & Tenancy Approval → Financial Ledger → Complaints → Notices/Polls → Chat →
  Household/Vehicle → Emergency/SOS → Guest Verification/QR → Gate Activity →
  Invoices/Billing → Payments/Receipts → Dues → Move-In/Move-Out → Amenity Rental →
  Tenancy Governance / NOC Vault

Each dashboard is a separate route/component tree rather than one shared component branching heavily on role, per RULES2 §6 ("don't build a single shared dashboard component that branches heavily on role inside — prefer role-specific route/component trees that share smaller primitives"). All screens route user-facing text through the i18n layer (en/hi/gu) from the first screen built, per RULES2 §6, §10.

SECTION 9 — Traceability Matrix

Condensed from the full matrix already established in TRD2.md §20 — mapping each major requirement to Module / API / Table / Business Rule. Consult TRD2.md §20 for the complete 34-row matrix; representative rows below.

Requirement

Module

API(s)

Table(s)

Business Rule

3 tenant roles, 3 tenant dashboards

auth, society, onboarding-requests

Select Role, activate Admin invitation

society_members, societies, society_admin_invites

Role determines dashboard/features; platform staff use a separate control plane

Financial ledger, admin-only, notifies residents

financial-ledger

Ledger CRUD

Level 4.8A: financial_ledger_entries, audit_logs; Level 4.8B: attachments

Admin-only CRUD; immutable audit; auto-notify on new entry; maker-checker deferred

Payment edit/correction

payments

Edit/Correct Payment

payments, invoices, audit_logs

Fixed transition set; immutable original; audit record

Multi-tenant isolation

All modules

All APIs

All 29 core tables

society_id on every business table, enforced every query

Gate Activity Monitor — guard scope + 90-day retention

activity-feed

List Activity Feed

gate_activity_logs, audit_logs

Guard limited to assigned gate/window; 90-day deletion; audited access

Move-In/Move-Out (NOC) Management

move-in-move-out

Request/Approve/Scan Move Gate Pass

Not specified in the provided project documents

Dues must clear before NOC; QR on approval

Amenity Rental Manager

amenity-rental

Create/List/Book Amenity

Not specified in the provided project documents

Landlord not eligible; rates/deposits set by Admin

Tenant Governance Dashboard

tenancy-governance

Link/Unlink Tenant

Not specified in the provided project documents

Stateful transition, effective date, approval, audit, history preserved

SECTION 10 — Risk Analysis

Only risks already identified in the supplied documents; mitigation shown only where documented.

Risk

Source

Documented Mitigation

Auth mechanism

Locked: phone/password, Selection JWT, Access JWT, opaque rotating refresh session

Realtime transport (Socket.IO vs. ws) left as either/or, unresolved

RULES2 §4; TRD2 §1

Not specified — pick one before chat/guest-management/sos implementation

One-vote-per-poll not cleanly enforceable at the DB level

TRD2 §20; DatabaseDesign2 §11

Service-layer enforcement until poll_votes.notice_id denormalization is confirmed (Section 15, Decision #10)

Cross-society vehicle plate lookup lacks a denormalized society_id on vehicles

DatabaseDesign2 §11

Recommended but not yet applied; service-layer scoping until added (Section 15, Decision #10)

Money-related bugs (payment flows) called out as highest-cost bugs in the app

RULES2 §7

Explicit failure/webhook/idempotency handling required; payment code must be reviewed line-by-line by a human, not merged on AI output alone (RULES2 §8)

Guest/visitor data retention window (90 days) is a placeholder, not confirmed DPDP-compliant

TRD2 §19 Q7

Flagged as an open question (Section 15, Decision #7)

Three new PRD modules (tenancy-governance, move-in-move-out, amenity-rental) have no database schema

BackendArchitectures §9.18–9.20; TRD2 §3

Explicitly blocked pending a schema-design pass (Section 15, Decision #14)

Async jobs (WhatsApp/email/PDF) could fail silently without a dead-letter log

RULES2 §7

BullMQ jobs require their own retry/backoff strategy and a dead-letter/failure log

Over-engineering ahead of the current phase

RULES2 §6

Explicit rule against building future-phase functionality early (e.g. multi-society billing analytics during Phase 1 auth)

SECTION 11 — Dependency Analysis

Only external dependencies documented in the source set (RULES2 §4; BackendArchitectures §2).

Category

Dependency

Purpose

External Payment Service

Razorpay SDK

Hosted checkout/order flow; webhook-driven payment confirmation

External Messaging

WhatsApp Business API (or Gupshup/Twilio)

Sending receipts, gate-pass QR codes, notifications

External Email

nodemailer or Resend/SendGrid

Transactional email (receipts, notifications)

File/Object Storage

S3-compatible bucket (AWS S3 or Cloudflare R2)

Receipts, notice attachments, NOC vault documents — never stored on local disk in production

Queue/Jobs

Redis + BullMQ

All async/notification work

Realtime

Socket.IO or native ws

Guest-approval popups, live activity feed, chat, SOS pings

Cache (recommended)

Redis

Low-change, read-heavy data (emergency_contacts, structure_config, active chat_channels) — financial/gate-activity data must not be cached (BackendArchitectures §2)

SECTION 12 — Testing Strategy

Only testing approaches mentioned in the documents (RULES2 §4; and the per-module "Testing" fields already established in Section 4A above).

Phase

Testing Approach

Notes

Every module

Unit testing (vitest or jest)

Every service function/route needs at least a happy-path and one failure-path test (RULES2 §4)

Every module

Integration testing (supertest)

Route → validate → service → respond pipeline tested end-to-end

Every module

Authorization testing

Verify the role table in BackendArchitectures.md §8 for every endpoint

Every module

Validation testing

Every Zod schema tested against valid and invalid payloads

Financial/payment modules

Edge-case testing

Idempotency, webhook signature mismatch, duplicate delivery, illegal correction transitions (RULES2 §7)

Full backend

Regression testing (Phase 7)

Full suite re-run after Phase 6 integration

Full application

Smoke testing

Not detailed beyond being expected before production release; exact scope not specified in the provided project documents

UAT

User Acceptance Testing

Not specified in the provided project documents beyond being a standard phase-gate expectation

SECTION 13 — Deployment Plan

Only what is documented; most operational specifics are explicitly unresolved.

Step

Description

Source

Environment Preparation

dotenv + Zod-validated env schema; app refuses to start if a required var is missing

RULES2 §4

Database Migration

Drizzle ORM migration tooling; schema tracked in source control under db/; additive by default, destructive changes need explicit confirmation

DatabaseDesign2 §8; RULES2 §8

Configuration

Environment variables only for secrets/API keys (Razorpay, etc.) — never committed to the repo

RULES2 §6

Logging

pino structured JSON logs in production; error context includes society ID, user ID, route

RULES2 §5, §7

Monitoring

Not specified in the provided project documents

Rollback

Not specified in the provided project documents beyond standard Drizzle migration tooling

Backup/Restore

Not specified in the provided project documents (DatabaseDesign2 §9)

Hosting/Cloud Provider

Not specified in the provided project documents

CI/CD Pipeline

Not specified in the provided project documents

SECTION 14 — Checklists

Backend Team

route → validate → service → respond pipeline followed on every endpoint, no logic in routes

Every request body/query/params passes through a Zod schema

Every multi-table write wrapped in a Drizzle transaction

Every business table scoped by society_id on every query

All async work (notifications, WhatsApp/email, PDF) pushed through BullMQ, never inline

Typed error classes used; no empty catch blocks

pino logs include society ID, user ID, route

No raw SQL string concatenation

No secrets/API keys committed to the repo

Frontend Team

Role-specific route/component trees (not one branching shared dashboard)

Every user-facing string routed through i18n (en/hi/gu) — no hardcoded strings

Senior-citizen-friendly UI: high-contrast typography, large iconography, zero nested menus

Every screen in User-Flow-Navigation.md implemented and wired to its documented API

QR codes rendered as time-boxed/single-use, never static

QA Team

Happy-path + failure-path test per service function/route

Authorization test per role/sub-role table (BackendArchitectures.md §8)

Validation test per Zod schema (valid + invalid payloads)

Payment idempotency/webhook edge cases explicitly tested

Full regression suite run before Phase 8 (Deployment)

DevOps Team

Zod-validated env schema enforced at boot in every environment

Migration run verified on a fresh database with rollback tested

Logging (pino) confirmed active in target environment

Redis (BullMQ + optional cache) provisioned and reachable

S3-compatible storage provisioned; no local-disk file storage in production

Release Team

Section 15 Pre-Implementation Decisions Register reviewed — every open item resolved or explicitly accepted as deferred

Every module's Standard Completion Checklist (Section 4A.0) green

Production smoke test executed post-cutover

SECTION 15 — Pre-Implementation Decisions Register

Every open decision explicitly mentioned in the documents. Documented here, not answered — consistent with TRD2.md §19 "Open Questions."

#

Open Decision

Source

1

Auth mechanism: JWT (access+refresh) vs. session+Redis — "pick one, don't mix"

RULES2 §4; TRD2 §1

2

Resolved: /auth/login uses phone/password; /auth/select-role consumes Selection JWT and selected membership context

Locked Auth implementation

3

Realtime transport: Socket.IO vs. native ws

RULES2 §4

4

PDF generation library: pdfkit vs. puppeteer

RULES2 §4

5

Success-response envelope shape (error shape is fixed; success shape is not)

TRD2 §19 Q12; BackendArchitectures §3

6

Exact API endpoint paths beyond the handful given verbatim — current paths are a reasonable convention, not a documented literal spec

TRD2 §3

7

DPDP-compliant retention window for guest/visitor data — is 90 days the confirmed number?

TRD2 §19 Q7

8

Who may hard-delete a complaint/notice/ledger entry, if ever (vs. assumed soft-delete-only, Admin-restricted)

TRD2 §19 Q8

9

How an ad-hoc single-user invoice coexists with the monthly (society_member_id, billing_period) UNIQUE constraint

TRD2 §19 Q9

10

Should vehicles.society_id and poll_votes.notice_id (recommended denormalizations) be added before Phase 2 migrations are written

DatabaseDesign2 §11; TRD2 §19 Q10

11

File upload limits/allowed types for attachments

TRD2 §19 Q11

12

Vendor directory and staff attendance — planned for a future phase?

RULES2 §11; TRD2 §19 Q13

13

Resident sub-role storage: new column/enum on society_members? Requires explicit schema-change confirmation

RULES2 §8; TRD2 §19 Q15

14

Database tables/fields for tenancy-governance, move-in-move-out, amenity-rental — no schema pass has been done for these three modules

BackendArchitectures §9.18–9.20; TRD2 §19 Q14

15

Does Guard's SOS broadcast reuse sos_alerts, and what distinguishes a broadcast from a resident-triggered alert at the data level

TRD2 §19 Q16

16

Does the Universal QR Scanner's Amenity Booking validation reuse guests.qr_token, or does amenity-rental need its own QR/token scheme

TRD2 §19 Q17

17

Backup schedule, retention period, restore-testing process

DatabaseDesign2 §9

18

Monitoring, rollback tooling, hosting/cloud provider, CI/CD pipeline

Section 13 above

19

Partially resolved 2026-07-28: Level 4.8A ships Admin-only ledger CRUD, immutable audit history, soft delete, and async resident notification. Maker-checker is deferred. Optional JPG/PNG/PDF receipt upload moves to Level 4.8B until storage metadata/provider and maximum size are confirmed.

Product-owner decision; TRD2 §4.5/§19

SECTION 16 — AI Development Boundaries

Directly from RULES2.md §8, restated as strict AI rules for this project:

AI must never invent features not in PRD.md. If something seems missing or unclear, it must be flagged (Section 15), not silently added as scope.

AI must never invent new APIs beyond TRD2.md §3's 84-API inventory.

AI must never invent new database tables beyond the 29 core tables documented in DatabaseDesign2__1_.md.

AI must never invent new modules beyond the 21 documented in BackendArchitectures.md §9.

AI must never invent new user roles beyond Admin/Secretary, Owner-Resident, Non-Resident Owner (Landlord), Tenant-Resident, and Guard.

AI must never redesign the backend architecture (e.g. must not introduce a repository.ts/controller.ts layer that BackendArchitectures.md explicitly says is not part of this project's layering).

AI must never redesign the database (table shapes, relationships, or constraints).

AI must never change business rules described in RULES2.md or PRD.md.

AI must never change the application flow described in User-Flow-Navigation.md.

AI must never add assumptions where a document is silent — it must write "Not specified in the provided project documents."

AI must never auto-install new libraries/dependencies without flagging them first — stick to the stack in Section 2 unless there is a clear, documented gap.

AI must never generate placeholder/fake data that looks production-real (real-looking phone numbers, fake Razorpay keys resembling real ones).

AI must always show the diff/plan before large refactors — no silent rewrites of working modules.

Payment and auth code must be reviewed line-by-line by a human before merge, never merged on AI output alone.

AI must ask before deleting or overwriting existing files or migrations — additive changes are the default.

AI must never skip ahead in the phase plan (Section 4A) — even when scaffolding future modules is tempting mid-file, work stays scoped to the current "NEXT" step.

AI must always follow PRD.md, TRD2.md, RULES2.md, User-Flow-Navigation.md, BackendArchitectures.md, and DatabaseDesign2__1_.md as the sole source of truth.

AI must ask for clarification (via Section 15, Pre-Implementation Decisions Register) whenever information is missing, rather than resolving it by assumption.

Whenever a blocker exists (e.g. the three new-PRD modules with no schema), AI must stop and mark the work "PENDING PRODUCT OWNER DECISION" instead of proceeding.

End of MySociety Development Roadmap & Implementation Plan. Every section above traces to one or more of the six source documents; unresolved items are called out inline per Section 15 rather than resolved by assumption.
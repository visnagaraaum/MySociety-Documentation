BackendArchitecture.md

Approved Architecture Amendment — Platform Super Admin Security Domain (2026-08-14)

This amendment adds a separate platform-control plane for the internal MySociety team while preserving the existing tenant data plane for Society Admin, Resident, and Guard.

Trust-boundary architecture

Platform Admin Web
  → /api/v1/platform
  → Platform Auth + MFA + Platform RBAC
  → Platform Services
  → Platform Tables + explicitly scoped tenant read models

Tenant Web/Mobile
  → /api/v1 tenant routes
  → Selection/Access JWT + Membership/Tenant RBAC
  → Existing Tenant Services
  → society_id-scoped tenant tables

Platform and tenant tokens use distinct token type/audience/signing configuration and are never interchangeable. Platform staff are not represented through society_members and existing member_role remains admin | resident | guard.

New backend structure

src/
├── db/schema/platform.ts
├── middleware/platform-auth.middleware.ts
├── modules/platform-auth/
├── modules/platform-dashboard/
├── modules/platform-societies/
├── modules/platform-staff/
└── modules/platform-audit/

All new modules preserve route → validate → service → respond, central typed errors, request IDs, Pino redaction, Drizzle parameterization, and transaction boundaries. /api/v1/platform has a dedicated web origin/CORS policy and stricter auth/rate-limit policy.

Platform-owned writes and tenant reads

Platform services own society provisioning/lifecycle, Society Admin assignment, platform staff, and platform audit.

Cross-society operational reads use explicit platform query services and projection DTOs; they do not mount platform tokens onto existing tenant routes or spoof society_id/role.

Read models exclude private chat bodies, authentication secrets, raw QR/token material, payment credentials, and unrestricted bulk personal-data export.

Platform services cannot call tenant mutation services for notices/polls/votes, complaints, finance/payments, guest/QR/gate operations, amenities/move passes, SOS, or Resident/Guard onboarding.

Provisioning lifecycle

POST /api/v1/platform/societies creates the Society, normalized Blocks/Wings/Units, and hashed founding-Admin invitation inside one transaction. The society begins SETUP_PENDING, becomes ACTIVE when the invitation is consumed and the approved Admin membership exists, may transition ACTIVE ↔ SUSPENDED, and may transition to ARCHIVED. Hard delete is unavailable.

Suspension revokes tenant refresh sessions and blocks membership selection/protected access. Reactivation does not revive revoked sessions. Platform lifecycle/audit writes use concurrency protection and immutable audit records.

Operational deployment boundary

Platform web configuration, CORS origin, token keys/secrets, MFA settings, cookie path, session TTL, and rate limits are separate environment variables validated at boot. Logs and analytics redact platform credentials/MFA/activation tokens in addition to existing tenant/payment secrets. This amendment is planned architecture until migrations, APIs, and security regressions pass.

Approved Architecture Amendment — Flexible Society Structure (2026-07-26)

This amendment adds normalized society structure without redesigning the working backend.

Preserved architecture

Node.js + Express + strict TypeScript.

PostgreSQL + Drizzle ORM.

route → validate → service → respond; no controller or repository layer.

One society = one tenant; every structure table and query is scoped by society_id.

Existing phone/password Auth, selection/access JWTs, opaque refresh sessions, role/tenant middleware, Society module, Redis/BullMQ, Socket.IO, Pino, i18n, and error handling are unchanged.

Added bounded context

Add src/modules/society-structure/ containing only:

routes.ts
validator.ts
service.ts

The module owns society_blocks, society_wings, and society_units. The existing society module continues to own the Society profile. societies.structure_config remains only compatibility/display metadata and is not the normalized structure source of truth.

Model

Society (ROW_HOUSE | BUILDING | MIXED)
├── direct Unit (row_house)
└── Block / Building / Tower
    ├── direct Unit (flat)
    └── optional Wing
        └── Unit (flat)

Blocks and Wings are optional. Unit is mandatory. unitIdentifier remains a tenant-unique display label; domain relationships use immutable unitId.

Dependencies and transaction boundaries

Module order: auth → society → society-structure → onboarding-requests → downstream modules.

Assisted onboarding transaction: Society → Blocks → Wings → Units → first Admin → approved Admin membership.

Resident approval reads society_units and writes society_members.unit_id.

Maintenance/invoices, payments, user management, family/vehicles, complaints, rental/tenancy, move-in/out, visitors, SOS location targeting, and reports consume unitId.

Structure deletion uses RESTRICT; the service returns conflict when dependent rows exist.

Cross-tenant structure access returns 403 before any mutation.

Project: MySociety (formerly "IN-OUT") — Society Management SaaS
Source documents: PRD.md, Rules.md, TRD.md, User Flow & Navigation Document
Status: Derived strictly from the four source documents. No feature, workflow, table, or technology has been invented. Wherever the source documents do not specify a detail, this document states: "Not specified in source documents."

1. Document Objective

This document defines the backend architecture for MySociety, a Society Management SaaS platform that digitizes society management for Indian residential societies — replacing manual, paper-based coordination between Admins/Secretaries, Residents (Owner-Resident, Non-Resident Owner/Landlord, Tenant-Resident), and Security Guards.

The backend exists to power three role-specific dashboards (Secretary/Admin, Resident, Security Guard) with a multi-tenant REST API, where every tenant is a society (society_id), covering: onboarding and approval workflows, financial ledger and invoicing/payments, complaints, notices/polls, community chat, gate activity monitoring, guest/visitor management, Move-In/Move-Out (NOC) gate passes, amenity rentals, landlord tenant-governance and NOC vault, SOS/emergency alerts, and a cross-cutting notification hub.

This architecture is implementation-ready and is built exclusively from what PRD.md, Rules.md, TRD.md, and the User Flow & Navigation Document state. Any point on which those documents are silent, ambiguous, or explicitly flagged as an open question is marked accordingly rather than filled in with an assumption.

2. Technology Stack

Category

Technology

Notes

Language

TypeScript (strict mode)

No implicit any; no // @ts-ignore without an explaining comment

Runtime / Framework

Node.js + Express

Route handlers stay thin; business logic lives in services

Database

PostgreSQL

Multi-tenant — one society = one tenant scope, via society_id

ORM

Drizzle ORM

Query builder used directly; raw SQL only for migrations or proven performance cases

Validation

Zod

Every request body/query/params parsed through a Zod schema before reaching a service

Authentication

Phone/password + 5-minute Selection JWT + 15-minute Access JWT + 30-day opaque rotating refresh session

Locked implementation; refresh-token hash only is stored in auth_sessions

Authorization

Service-layer RBAC keyed off role + society_id

Postgres Row-Level Security recommended as defense-in-depth, not mandated

Background Jobs / Queue

Redis + BullMQ

All async work: notifications, SMS/email/WhatsApp sends, PDF generation

Realtime Communication

Socket.IO or native ws

Either/or, not resolved. Used for guest-approval popups, live activity feed, chat, SOS pings

Payment Integration

Razorpay SDK

Hosted checkout/order flow only; raw card/bank data is never touched or stored

Cloud/File Storage

S3-compatible bucket (e.g., AWS S3, Cloudflare R2)

Uploaded receipts/documents must never be stored on local disk in production

PDF Generation

pdfkit or puppeteer (headless)

Either/or, not resolved. Used for invoices/receipts

QR Codes

qrcode (generate) + html5-qrcode or a native scanner (scan)

QR payload is a signed/short-lived token, not raw guest data

Notification Services (WhatsApp/Email)

WhatsApp Business API (or Gupshup/Twilio) + nodemailer or Resend/SendGrid

Always queued — never sent synchronously in the request path

Logging

pino

Structured JSON logs, not console.log, in production code

Environment Variables

dotenv + Zod-validated env schema at boot

App refuses to start if a required env var is missing

API Standard

REST (Express routes)

route → validate → service → respond (verbatim, Rules.md Section 5)

Package Manager

Not specified in source documents



Testing

vitest or jest + supertest

Every service function/route needs at least a happy-path and one failure-path test

i18n

i18next (or equivalent)

English/Hindi/Gujarati string catalogs from day one

Security

Helmet, CORS, rate limiting, CSRF, XSS headers

Not specified in source documents (see Section 7)

Cache

Redis

Recommended for low-change, read-heavy data (emergency_contacts, society structure_config, active chat_channels); financial/gate-activity data must not be cached

Deployment

Not specified in source documents



3. Backend Architecture Overview

MySociety's backend is a layered, modular Express application. Every request follows a fixed pipeline, and every business table is scoped by society_id to guarantee tenant isolation.

Request Flow (Rules.md Section 5, verbatim: route → validate → service → respond; expanded per TRD.md Section 2):

Client
  ↓
Routes            (thin — no business logic)
  ↓
Auth/Tenant Middleware   (verifies JWT/session; extracts role + society_id)
  ↓
Validation         (Zod schema on body/query/params)
  ↓
Controller/Service       (business logic; DB transactions for multi-table writes)
  ↓
Database           (PostgreSQL via Drizzle, every query scoped by society_id)
  ↓
Response           (success shape: not specified; error shape: { error: { code, message } })

Layer responsibilities:

Layer

Responsibility

Routes

Define endpoint paths and HTTP methods; delegate immediately to middleware/controller — no logic

Auth/Tenant Middleware

Verifies JWT/session; extracts and enforces role + society_id; rejects unauthenticated/out-of-scope requests

Validation

Every request body/query/params parsed through a Zod schema before touching a service

Controller/Service

All business logic; DB transactions for any operation writing to more than one table

Database

PostgreSQL accessed via Drizzle ORM; every business-table query scoped by society_id

Response

Success shape: not specified in source documents. Error shape: fixed uniform JSON { error: { code, message } }

Async work (notifications, WhatsApp/email sends, PDF/receipt generation) is never performed inline — it is pushed to BullMQ queues so the HTTP response never waits on it (Rules.md Section 5).

4. Folder Structure (Production Ready)

The following structure is derived from TRD.md Section 2 ("Layer Architecture / Folder Responsibilities") and Rules.md Section 4–5. Only folders explicitly required by the source documents are included; a distinct "repository"/data-access layer is not specified in source documents — database access via Drizzle is treated as owned inside each module's service layer.

src/
├── config/          # Zod-validated env schema loaded at boot; app refuses to start
│                     # if a required env var is missing
├── db/               # Drizzle ORM schema, migrations, tenant (society_id) convention
├── modules/          # One folder per feature/domain — routes, controller/service,
│                     # validation scoped per module (see Section 9 for the module list)
├── middleware/       # Auth (JWT/session + role + society-ID check), central error
│                     # handler, async-handler wrapper
├── jobs/             # BullMQ queues/workers for anything that must not block the
│                     # HTTP response (notifications, WhatsApp/email, PDF generation)
├── realtime/         # Socket.IO/`ws` handlers — guest-approval popups, live activity
│                     # feed, chat, SOS pings
├── errors/           # Typed error classes: NotFoundError, ValidationError,
│                     # UnauthorizedError, ConflictError
├── locales/          # en, hi, gu i18next string catalogs
└── lib/              # Shared SDK wrappers: Razorpay client, S3 client, QR sign/verify
                       # helper, PDF util, pino logger

Folder

Purpose

Responsibilities

Interactions

config/

Boot-time configuration

Loads and validates all environment variables via a Zod schema; refuses to start the app if a required variable is missing

Read by every other layer at startup

db/

Data layer definition

Holds the Drizzle ORM schema and migrations; enforces the society_id tenancy convention on every business table

Used by module services for all persistence

modules/

Feature/domain isolation

One folder per feature/domain (see Section 9); routes, controller/service, and validation scoped per module

Called by routes, calls into db/, jobs/, realtime/

middleware/

Cross-cutting request handling

Verifies auth (JWT/session), extracts role + society_id, centralizes error handling, wraps async route handlers

Sits between routes and modules in the request pipeline

jobs/

Asynchronous work

Hosts BullMQ queues/workers for notifications, WhatsApp/email sends, PDF/receipt generation, so the HTTP response is never blocked

Enqueued by module services; needs its own retry/backoff strategy and dead-letter/failure log

realtime/

Live event delivery

Socket.IO/ws handlers for guest-approval popups, the live activity feed, chat, and SOS pings

Invoked by module services when a realtime event must be pushed

errors/

Typed error taxonomy

Defines NotFoundError, ValidationError, UnauthorizedError, ConflictError, mapped by the central error-handling middleware to consistent HTTP status codes and the uniform JSON error shape

Thrown by services, caught by middleware/

locales/

Internationalization

en, hi, gu string catalogs — no hardcoded UI strings, built in from day one

Used by anything that returns user-facing text

lib/

Shared integrations

Wrappers for Razorpay, S3, QR sign/verify, PDF generation, pino logging

Used by module services and jobs/

Any folder or subfolder beyond the above (e.g. routes/, controllers/, services/, repositories/, migrations/, seed/, utils/, constants/, types/, interfaces/, helpers/, storage/, uploads/, workers/, logs/, tests/, docs/ as standalone top-level folders) is not specified in source documents as a distinct structure — the source documents describe the nine folders above as the complete layer architecture. routes, controllers, and services are described as concerns within modules/ rather than as separate top-level folders.

5. MVC / Layered Architecture

Concern

Description

Routes

Defined per module inside modules/<name>/; map HTTP verb + path to a controller/service call; contain no business logic (Rules.md Section 5)

Controllers

Not named as a distinct architectural layer separate from "service" in source documents; the request pipeline names the layer directly after validation as "service" (TRD.md Section 2)

Services

Hold all business logic; wrap multi-table writes in database transactions; the only layer that talks to db/

Repositories

Not specified in source documents as a distinct named layer — database access via Drizzle is treated as owned inside each module's service layer

Database

PostgreSQL via Drizzle ORM; every query scoped by society_id; parameterized queries only — no raw SQL string concatenation (Rules.md Section 6)

Utilities

Shared SDK wrappers live in lib/ (Razorpay, S3, QR sign/verify, PDF, logger)

Validation

Zod schemas parse every request body/query/params before a service is invoked (Rules.md Section 4)

Middlewares

Auth/tenant verification, central error handling, async-handler wrapping (middleware/)

Configuration

Zod-validated env schema loaded at boot in config/; app refuses to start on a missing required variable

Response Format

Success shape: not specified in source documents. Error shape: { error: { code, message } } (Rules.md Section 7)

Error Flow

All thrown errors funnel through the central error-handling middleware; no per-route ad hoc error formatting; typed error classes map to consistent HTTP status codes; stack traces/internal details are never leaked to the client in production, only logged server-side via pino

6. Dependency Management

Only packages explicitly named or unambiguously implied by the source documents (Rules.md Section 4) are listed. Package purposes are described directly from the source documents; where a document states an either/or choice, both options are listed with that status preserved.

Production Dependencies

Package

Purpose

express

Node.js web framework — routes, middleware pipeline

drizzle-orm

ORM / query builder for PostgreSQL

zod

Request body/query/param validation

bullmq

Background job/queue processing (async notifications, PDF generation, etc.)

ioredis or equivalent Redis client

Backing store for BullMQ and (recommended) caching — exact package name not specified in source documents

razorpay (Razorpay SDK)

Payment gateway integration (hosted checkout/order flow)

qrcode

Server-side QR code generation

pdfkit or puppeteer

PDF generation for invoices/receipts (either/or, unresolved)

nodemailer or a transactional email SDK (Resend/SendGrid)

Email sending (either/or, unresolved)

WhatsApp Business API client (or Gupshup/Twilio SDK)

WhatsApp message sending

pino

Structured JSON logging

dotenv

Loads environment variables from .env

i18next (or equivalent)

Internationalization (English/Hindi/Gujarati)

express-async-handler (or equivalent)

Wraps async route handlers so rejected promises are always caught

Authentication

Package

Purpose

JWT signing/verifying library

Signs/verifies separate Selection and Access JWTs; exact installed package is defined by backend package.json

Cryptographic hashing/random-token support

Generates opaque refresh tokens and stores only their hashes in auth_sessions

Validation

Package

Purpose

zod

Schema-based validation for every request body/query/param

Database / ORM

Package

Purpose

drizzle-orm

Query builder and schema definition

Drizzle migration tooling (e.g. drizzle-kit)

Migrations — exact package name not specified in source documents

pg (or equivalent PostgreSQL driver)

Underlying PostgreSQL client — exact package name not specified in source documents

Logging

Package

Purpose

pino

Structured JSON application/error logs

Security

Package

Purpose

Helmet, CORS, rate-limiting middleware

Named categories in the requested BackendArchitecture template, but not specified in source documents as adopted packages — see Section 7

Password hashing library (bcrypt/argon2)

Hashing users.password_hash — never reversible

Development Dependencies

Package

Purpose

typescript

Strict-mode TypeScript compilation

vitest or jest

Test runner (either/or, unresolved)

supertest

HTTP-level integration testing of Express routes

Utilities

Package

Purpose

html5-qrcode (client) or a native scanner

QR scanning on the client/guard device

Package versions and any package not explicitly named or unambiguously implied above are not specified in source documents.

7. Security Architecture

Only security measures explicitly documented in the source materials are described (TRD.md Section 13; Rules.md Sections 4, 6, 9).

Area

Description

Authentication

Phone/password; 5-minute Selection JWT; 15-minute Access JWT; 30-day opaque rotating refresh session

Authorization / RBAC

Service-layer RBAC keyed off role + society_id extracted from the auth payload; Postgres Row-Level Security is recommended as defense-in-depth but not mandated

Password Hashing

users.password_hash hashed with bcrypt/argon2, never reversible; never selected in general queries

Password Policy

Minimum 8 characters, 1 number, 1 special character — flagged as a business rule pending confirmation of whether password auth is even used

Input Validation

All input validated and sanitized at the API boundary via Zod before it reaches business logic

SQL Injection Prevention

No raw SQL string concatenation; Drizzle parameterizes all queries; raw SQL only for migrations or proven performance cases, handled carefully

Environment Variables

Secrets/API keys/Razorpay keys are never stored in code or the repo — env vars only; .env is never committed

Token Expiration

QR tokens (guests.qr_token) are signed/short-lived, single-use, and expire (valid_until); a scan after expiry fails at the read path

Refresh Tokens

Referenced only as part of the JWT option ("access + refresh") — exact refresh mechanics not specified in source documents

Sensitive Column Handling

payments.razorpay_signature / razorpay_order_id / razorpay_payment_id never logged in plaintext; guests.qr_token never logged in full (truncated in logs); users.phone, family/vehicle details, and guest name/phone are DPDP-sensitive, and admin reads of resident data are logged via audit_logs

Encryption

Passwords hashed (bcrypt/argon2), never encrypted-and-reversible. At-rest encryption relies on Postgres/infra; in-transit relies on TLS (both infrastructure concerns, not schema-level). No column-level application encryption is recommended for MVP scope

Payment Data

Must flow entirely through Razorpay's hosted checkout/order flow; the app never touches or stores raw card/bank details

NOC Vault Access Boundaries

The Landlord's Remote Property Tax & NOC Vault enforces access boundaries; all downloads and vault accesses are audited. Exact boundary/audit mechanics are not specified in source documents

Gate Activity Log Access

Guard access is limited to the assigned gate and current operational window only; Admin/Landlord have broader-report access; logs retained 90 days then deleted; all searches, exports, and access are audited

CSRF, XSS, Secure Headers, Rate Limiting, Secure Cookies

Not specified in source documents

8. Authentication & Authorization

Authentication Flow

After phone/password login (POST /auth/login), the server issues a 5-minute Selection JWT. The user selects an active society membership through POST /auth/select-role; the server re-verifies membership/role and issues a 15-minute Access JWT plus a 30-day opaque rotating refresh token.

Token Generation

Role and society ID must be present in every auth payload once role/society context is established (Rules.md Section 4). Exact token/session field names are not specified in source documents.

Protected APIs

All routes except /auth/login and /payments/webhook (which is signature-verified rather than user-authenticated) require authentication.

Role Validation / Permission Flow

Enforced at the service layer, keyed off role + society_id from the auth payload. Postgres Row-Level Security is recommended as defense-in-depth but not mandated.

Session Management

Selection and Access JWT signing secrets are separate. The Selection JWT cannot access protected business APIs. Web refresh tokens use an HttpOnly cookie; mobile refresh tokens are returned in the response for secure device storage. Refresh reuse/rotation is enforced through hashed auth_sessions records.

Role-by-Role Access (per PRD.md Section 4 Resident Sub-Role Dashboard Matrix and TRD.md Section 6 Authorization Matrix)

Role

Access Summary

Admin/Secretary

Full CRUD on society-scoped resources across all modules; sole role for financial ledger CRUD (split into ledger-entry vs. bank-account admin, maker-checker approval), notice/poll creation, complaint status changes, amenity creation, Move-In/Move-Out NOC approval, audit-log reads

Owner-Resident

Read own society/flat data; pay dues; visitor log visibility for own flat + society visitor events; QR gate pass generation for own flat visitors; AGM voting (binding) and opinion polls (non-binding); amenity rentals; community chat (read/write); emergency directory & SOS

Non-Resident Owner (Landlord)

Visitor log visibility for owned property; QR gate pass generation when landlord-authorized; can pay or track tenant payments; tenant onboarding & profile linking (approve/link); move-out gate pass approval for tenant; AGM voting and opinion polls allowed; community chat is read-only/broadcast-only; not eligible for amenity rentals or SOS/emergency directory

Tenant-Resident

Visitor log visibility for own flat; QR gate pass generation subject to landlord/Admin approval; payments allowed if routed by landlord; submits basic tenancy details (not eligible for tenant onboarding as the linking party); requests move-in/move-out gate pass; opinion polls allowed; not eligible for AGM voting (binding); amenity rentals and SOS/emergency directory allowed; community chat allowed

Guard

Society/gate selection at onboarding, gated behind Admin approval; visitor entry logging; gate activity log limited to assigned gate + current operational window; universal QR scanning; move-in/move-out truck scanning; two-way SOS (acknowledge + broadcast); emergency services manual

Only the roles above are present in the source documents; no additional roles (e.g. Committee as a distinct role beyond "Admin/Secretary (Society Management Committee)" or Visitor as an authenticated role) are defined.

9. API Module Architecture

The approved backend contains 21 modules. The original 20 modules remain unchanged, with society-structure inserted after society and before onboarding-requests: auth, society, society-structure, onboarding-requests, user-management, financial-ledger, complaints, notices-polls, chat, activity-feed, invoices, sos, payments, dues, family-management, guest-management, notifications, emergency-directory, tenancy-governance, move-in-move-out, amenity-rental.

For tenancy-governance, move-in-move-out, and amenity-rental, TRD.md explicitly notes: no Database Design/Backend Architecture update accompanied the PRD revision that introduced them, so their internal folder/file breakdown and database tables are "Not specified in the provided documentation." They are listed below following the same one-module-per-domain convention as the other modules, without inventing internal structure beyond that convention.

9.1 auth

Purpose: Login and post-login role selection.

Routes: POST /auth/login, POST /auth/select-role.

Database Tables: users, society_members.

Request Flow: Client → Route → (no auth middleware on /login) → Validation → Service → users read → Response. /select-role requires auth.

Authorization: /auth/login is public; /auth/select-role requires any authenticated user without a finalized role/society context.

9.2 society

Purpose: Tenant-scoped society profile/settings viewing; society creation belongs to the separate Platform Super Admin control plane.

Routes: GET /society/:societyId; legacy tenant POST /society is disabled after the platform migration.

Database Tables: societies, society_members; platform provisioning additionally uses normalized structure, society_admin_invites, lifecycle history, and platform audit tables.

Request Flow: POST /platform/societies transactionally inserts the society, structure, lifecycle/audit rows, and hashed founding-Admin invitation. Invitation activation later creates/links the approved Admin membership.

Validation: pincode matches ^[0-9]{6}$; structure_config must be a JSON object.

Authorization: Create — Platform Super Admin only through /api/v1/platform. Read — Admin, Resident, Guard (own society only); Platform Super Admin uses audited read projections.

9.3 onboarding-requests

Purpose: Resident and Guard join requests, and Admin approval/rejection.

Routes: POST /onboarding/resident-request, POST /onboarding/guard-request, GET /onboarding/requests, POST /onboarding/approve, POST /onboarding/reject.

Database Tables: society_members.

Request Flow: Insert society_members (status=pending) → Admin lists pending → Admin approves (transaction: updates status + creates dashboard access) or rejects (status update only, history stays visible).

Validation: Resident requests require a same-tenant unit_id. Partial UNIQUE (society_id, user_id, unit_id) where unit_id IS NOT NULL prevents duplicate resident requests for the same Unit; partial UNIQUE (society_id, user_id, role) where unit_id IS NULL prevents duplicate Admin/Guard memberships.

Authorization: Resident/Guard self-submit; Admin approves/rejects.

9.4 user-management

Purpose: Admin invites and manages the society roster.

Routes: POST /users/invite, GET /users/members, POST /users/invite/:inviteId/revoke.

Database Tables: invites, society_members, users.

Authorization: Admin only.

9.5 financial-ledger

Purpose: Income/expense ledger management, separated from bank-account administration, with maker-checker approval.

Routes: POST /finance/ledger, GET /finance/ledger, GET /finance/ledger/:entryId, PATCH /finance/ledger/:entryId, DELETE /finance/ledger/:entryId (soft delete).

Database Tables: financial_ledger_entries, attachments.

Validation: amount > 0.

Business Logic: Residents auto-notified (via BullMQ) on every new entry; every edit/correction produces an immutable audit history with versioned correction records.

Authorization: Admin only — residents have no access.

9.6 complaints

Purpose: Complaint/ticket raising and Kanban-style status tracking.

Routes: POST /complaints, GET /complaints, GET /complaints/:complaintId, PATCH /complaints/:complaintId/status.

Database Tables: complaints, complaint_status_history.

Business Logic: Only Admin changes status; every change is recorded immutably (append-only) in complaint_status_history.

Authorization: Create/read — Resident. Read all/update status — Admin.

9.7 notices-polls

Purpose: Digital circulars, notices, and opinion/voting polls with attachments, view counts, and results.

Routes: POST /notices, GET /notices, GET /notices/:noticeId, POST /notices/:noticeId/view, POST /notices/:noticeId/vote.

Database Tables: notices, poll_options, poll_votes, notice_views, attachments.

Validation: kind = 'poll' OR poll_closes_at IS NULL; poll_closes_at must be future at creation.

Business Logic: A poll must have ≥2 options, enforced atomically at the service layer (one transaction creating the notice + options) since a DB CHECK cannot enforce a minimum child-row count. One vote per resident per poll is flagged as not cleanly enforceable at the DB level today (service-layer enforced until a schema change is confirmed). AGM voting (binding) excludes Tenant-Resident; non-binding polls are open to all resident sub-roles.

Authorization: Create — Admin only. Vote — Resident (sub-role gated per Section 8).

9.8 chat

Purpose: Society Square (open community chat) and Official Broadcast (Admin-only one-way channel).

Routes: GET /chat/channels, GET /chat/channels/:channelId/messages, POST /chat/channels/:channelId/messages.

Database Tables: chat_channels, chat_messages.

Business Logic: Composite UNIQUE (society_id, channel_type) guarantees exactly one community and one broadcast channel per society. If channel_type = admin_broadcast, the sender's role must be admin (service-layer check). Landlord (Non-Resident Owner) is read-only/broadcast-only in Society Square.

Realtime: Delivered via Socket.IO/ws.

9.9 activity-feed

Purpose: Gate Activity Monitor / Daily Gate Activity Log.

Routes: GET /activity.

Database Tables: gate_activity_logs.

Business Logic: Guard access limited to the assigned gate and current operational window only; Admin/Landlord view broader activity reports; logs retained 90 days then deleted; all searches, exports, and access are audited.

Performance: Cursor-based (keyset) pagination on occurred_at/created_at + id, not OFFSET.

9.10 invoices

Purpose: Billing & Invoice Generator — automated or ad-hoc maintenance bills for the whole society, wings, or individual flats, with bill splitting and routing.

Routes: POST /invoices, GET /invoices, GET /invoices/:invoiceId.

Database Tables: invoices, invoice_line_items.

Validation: total_amount > 0.

Business Logic: Line-item sum must equal invoices.total_amount (service-layer/trigger, not a plain CHECK). UNIQUE (society_member_id, billing_period) enforces one maintenance invoice per unit per month — flagged as potentially conflicting with ad-hoc "specific user" invoicing, unresolved. Invoice PDF generation queued via BullMQ.

Authorization: Create — Admin only. Read — Admin sees all, Resident sees own.

9.11 sos

Purpose: SOS panic trigger and resolution, plus Guard's Two-Way broadcast.

Routes: POST /sos, GET /sos, PATCH /sos/:alertId, POST /sos/broadcast.

Database Tables: sos_alerts.

Business Logic: SOS never hard-deleted (safety audit record). Resident/Guard trigger; Admin/Guard acknowledge/resolve. Guard's broadcast is a manual campus-wide/block-specific alarm to all resident dashboards, distinct from a resident-triggered alert — database operations for the broadcast are not specified in source documents (whether it reuses sos_alerts with a source/scope distinction or a separate table is not given).

Realtime: SOS ping/broadcast events via Socket.IO/ws.

Authorization: Non-Resident Owner (Landlord) is not eligible for SOS/Emergency Directory.

9.12 payments

Purpose: Payment Portal, Razorpay webhook handling, and Admin's Payment Edit & Audit Trail.

Routes: POST /payments/:invoiceId/pay, POST /payments/webhook, GET /payments/:paymentId, PATCH /payments/:paymentId/correct.

Database Tables: payments, invoices, audit_logs.

Business Logic: Payments flow entirely through Razorpay's hosted checkout — no raw card data touched. Webhook is signature-verified, must handle payment failure, signature mismatch, and duplicate delivery via idempotency_key. Payment corrections follow only the transitions Pending → Paid, Paid → Corrected, Corrected → Paid; original transaction logs are immutable; every correction generates a timestamped audit record (actor, reason) without overwriting the original; corrected amounts sync the receipt/dues/completed-dues tables; the prior receipt is marked Deprecated and a new replacement receipt is generated and emailed/WhatsApped.

Authorization: Pay — Resident. Correct — Admin only.

9.13 dues

Purpose: Dues & Ledger History (Pending vs. Completed).

Routes: GET /dues/pending, GET /dues/completed.

Database Tables: invoices, payments.

Authorization: Resident (own dues only).

9.14 family-management

Purpose: Household & Vehicle Directory.

Routes: POST /family/members, GET /family/members, PATCH /family/members/:memberId, DELETE /family/members/:memberId, POST /family/vehicles, GET /family/vehicles, PATCH /family/vehicles/:vehicleId, DELETE /family/vehicles/:vehicleId.

Database Tables: family_members, vehicles.

Validation: family_members.age must be 0–120.

Business Logic: Guard can look up vehicles by plate number at the gate; the cross-table plate-number uniqueness across societies needs a denormalized society_id column on vehicles, "recommended but not yet applied" — enforced at the service layer until added.

Authorization: CRUD — Resident (own). Read — Guard (plate lookup only).

9.15 guest-management

Purpose: Real-Time Visitor Verification, Pre-Approved Guest QR Generator, Guard visitor logging and scanning.

Routes: POST /guests/approval-requests, PATCH /guests/approval-requests/:requestId, POST /guests/pre-register, GET /guests/pre-register, POST /guests/scan.

Database Tables: guest_approval_requests, guests, gate_activity_logs.

Business Logic: "One Decision Rule" — atomic, locked after submission; optimistic concurrency via a version column resolves simultaneous decisions on the same request; duplicate requests from the same guard within 5 minutes return the cached result. QR codes are never static/reusable — signed, single-use, time-boxed (valid_until > valid_from); a scan after expiry fails at the read path; used_at is set on first successful scan. gate_activity_logs requires exactly one of guest_id / approval_request_id non-null.

Authorization: Guard logs arrivals and scans; only the role-verified target resident can respond to a guest-approval popup (blocked for guards and guests); resident pre-registers own guests; Landlord's QR gate pass generation requires landlord authorization; Tenant's QR gate pass generation is subject to landlord/Admin approval.

9.16 notifications

Purpose: Cross-cutting Notification Hub.

Routes: GET /notifications, PATCH /notifications/:notificationId/read.

Database Tables: notifications.

Business Logic: Tapping a notification deep-links to the relevant module. Composite index (society_member_id, read_at, created_at) supports "unread-first, newest-first."

Authorization: Admin, Resident, Guard — own notifications only.

9.17 emergency-directory

Purpose: Local Emergency Directory & SOS reference data.

Routes: GET /emergency-contacts.

Database Tables: emergency_contacts.

Business Logic: society_id nullable to allow platform-wide default contacts alongside per-society ones.

Authorization: Admin, Resident, Guard. Non-Resident Owner (Landlord) is not eligible.

9.18 tenancy-governance

New module required by the PRD revision. Database schema is not specified in source documents.

Purpose: Tenant Governance Dashboard, Digital Rental Onboarding, and Remote Property Tax & NOC Vault.

Routes: POST /tenancy/link, GET /tenancy/link/:linkId, PATCH /tenancy/link/:linkId/terminate, POST /tenancy/rental-onboarding, POST /tenancy/noc-vault, GET /tenancy/noc-vault, POST /tenancy/noc-vault/:documentId/approve.

Database Tables: Not specified in source documents.

Business Logic: Tenant unlinking/lease termination is a stateful transition requiring an effective date, explicit landlord approval, authenticated action logging, and preserved historical linkage records (prior link is superseded, never deleted). Digital Rental Onboarding requires no legal document uploads. Remote NOC approvals and Move-Out Gate Pass co-signing require explicit authenticated approval; all downloads and vault accesses are audited; vault access boundaries are enforced.

Authorization: Non-Resident Owner (Landlord) — link/unlink tenant, NOC vault. Tenant-Resident — rental onboarding only; not eligible as the linking party.

9.19 move-in-move-out

New module required by the PRD revision. Database schema is not specified in source documents.

Purpose: Move-In/Move-Out (NOC) Management and Gate Pass request/scan.

Routes: POST /move-pass, GET /move-pass, GET /move-pass/:passId, PATCH /move-pass/:passId/decision, POST /move-pass/scan.

Database Tables: Not specified in source documents.

Business Logic: No tenant or owner may move large furniture out without clearing pending maintenance dues and obtaining a digital NOC. Once approved, a QR code is generated for the moving truck. Guard's scan clearly indicates whether the Admin NOC is Approved.

Authorization: Request — Owner-Resident, Tenant-Resident. Approve — Admin (and Landlord, for tenant move-out specifically). Scan — Guard.

9.20 amenity-rental

New module required by the PRD revision. Database schema is not specified in source documents.

Purpose: Amenity Rental Manager — bookable society assets (Clubhouse, Guest Rooms, Party Lawn, Tennis Courts).

Routes: POST /amenities, GET /amenities, POST /amenities/:amenityId/bookings, GET /amenities/:amenityId/bookings, GET /amenities/bookings/:bookingId.

Database Tables: Not specified in source documents.

Business Logic: Admin defines hourly/daily rates, cleaning deposits, and usage rules.

Authorization: Create — Admin only. Book — Owner-Resident, Tenant-Resident. Non-Resident Owner (Landlord) is explicitly not eligible.

Out of scope (explicitly noted, no feature detail given): Vendor directory and Staff attendance appear only in Rules.md Section 11 "Known Gaps to Track" with zero feature/field/table detail, and are not built into any module above.

10. Third-Party Integrations

Integration

Purpose

Trigger

Data Flow

Failure Handling

Razorpay (Payment Gateway)

Process resident maintenance/dues payments

Resident pays a pending invoice (POST /payments/:invoiceId/pay)

App creates a Razorpay order → Razorpay hosted checkout → webhook callback updates payments/invoices

Explicit handling required for payment failure, webhook signature mismatch, and duplicate webhook delivery (idempotency_key) — flagged as the highest-cost bug category in the app

WhatsApp Business API (or Gupshup/Twilio)

Share QR codes, receipts, corrected receipts

Guest pre-registration; payment receipt issuance; payment correction

Queued via BullMQ; never sent synchronously

Failed sends need retry/backoff and a dead-letter/failure log so they don't vanish silently

Email (nodemailer or Resend/SendGrid)

Payment receipts, payment correction notices

Payment completion; payment correction

Queued via BullMQ

Same dead-letter/retry requirement as above

S3-compatible Cloud Storage (AWS S3, Cloudflare R2)

Store uploaded receipts/documents, notice attachments, NOC vault documents

Any file upload flow (ledger receipts, notice attachments, NOC vault documents)

Files referenced via a single polymorphic attachments table (owner_type/owner_id) rather than duplicated file columns per entity

Not specified in source documents beyond "never store on local disk in production"

Push Notifications

Deep-link notifications for maintenance alerts, visitor arrivals, notices, payment reminders

New ledger entry, new notice/poll, guest arrival, payment correction, SOS trigger/broadcast

Delivered via the cross-cutting notifications module + realtime layer

Not specified in source documents

Realtime (Socket.IO or ws)

Guest-approval popups, live activity feed, chat, SOS pings

Guest arrival, resident decision, chat message, SOS trigger/broadcast

Delivered directly to connected clients

Not specified in source documents

Maps and other integrations are not specified in source documents.

11. Validation Strategy

Every request body/query/param is parsed through a Zod schema before it reaches a service (Rules.md Section 4) — described as "the main defense against bad data reaching Postgres," never to be skipped "just this once" (Rules.md Section 6).

Common Validation Rules (TRD.md Section 7, exact source rules — nothing invented)

Field/Table

Rule

societies.pincode

Regex ^[0-9]{6}$

societies.structure_config

Must be a JSON object

users.phone

E.164-style format

users.email

RFC-5322-lite format, optional

users.password_hash (if password auth used)

Min 8 chars, 1 number, 1 special char

society_members

(role = 'resident' AND unit_id IS NOT NULL) OR (role <> 'resident' AND unit_id IS NULL)

family_members.age

0–120

financial_ledger_entries.amount

> 0

invoices.total_amount

> 0

invoice_line_items sum

Must equal invoices.total_amount (service-layer/trigger)

notices

kind = 'poll' OR poll_closes_at IS NULL

notices.poll_closes_at

Must be in the future at creation time

poll_options

At least 2 options per poll (service-layer transaction)

gate_activity_logs

Exactly one of guest_id / approval_request_id non-null

guests

valid_until > valid_from

Enum fields (all)

Value must be in the declared ENUM set

Dates (due_date, entry_date, etc.)

Not absurdly in the past/future (service-layer sanity check)

UUID keys

All primary/foreign keys are UUID v4, server-generated

Schema Organization

Not specified in source documents beyond "scoped per module" (Section 4/9 above).

Error Messages

Validation failures raise a ValidationError, mapped by the central error handler into the uniform { error: { code, message } } shape. Exact message copy is not specified in source documents.

12. Error Handling Strategy

Central Error Handler: All thrown errors funnel through Express central error-handling middleware; no per-route ad hoc error formatting.

Typed Error Classes (verbatim, Rules.md Section 7): NotFoundError, ValidationError, UnauthorizedError, ConflictError — mapped by the middleware to consistent HTTP status codes and the uniform JSON error shape.

Validation Errors: Raised when a Zod schema rejects a body/query/param.

Authentication Errors: UnauthorizedError for invalid/missing credentials.

Authorization Errors: Role/society_id mismatch against the resource being accessed.

Database Errors: Never leaked to the client; logged server-side via pino with enough context (society ID, user ID, route) to debug without reproducing.

Unknown/Unexpected Errors: Rejected promises in async handlers are always caught (e.g. via express-async-handler), never left to crash the process.

BullMQ Job Failures: Need their own retry/backoff strategy and a dead-letter/failure log — a failed WhatsApp send or invoice generation must not vanish silently.

Payment-Specific Errors: Explicit handling required for payment failure, webhook signature mismatch, and duplicate webhook delivery via idempotency keys.

HTTP Status Codes: Exact class → numeric status code mapping is not specified in source documents.

Response Structure: { error: { code, message } } (fixed, Rules.md Section 7). Success response shape is not specified in source documents.

Logging Strategy: See Section 17.

13. Database Strategy

Design Philosophy: Multi-tenant PostgreSQL — one society = one tenant scope. Every business table carries a society_id column, enforced in every query (Rules.md Section 5). All primary/foreign keys are server-generated UUID v4, not natural keys.

Connection Pooling: Not specified in source documents beyond the general use of PostgreSQL via Drizzle.

Transactions: Required for any operation writing to more than one table (Rules.md Section 5), explicitly including: approving a resident (status update + dashboard-access creation), logging a payment + updating dues, platform society provisioning (society + normalized structure + lifecycle/audit + founding-Admin invitation), founding-Admin activation (user/member + invite consumption + lifecycle/audit), notice/poll creation (notice + ≥2 poll options), invoice generation (invoice + line items), payment correction (audit record + synced receipt/dues state), and (by description, though exact tables are unspecified) Move Gate Pass approval and tenant unlink/termination.

Indexes: Every table with society_id gets a B-tree index (every query is tenant-scoped first). See Section 19 for the full composite/covering index list.

Foreign Keys: 30 named FK relationships plus one polymorphic relationship (attachments.owner_id, service-layer enforced, no DB-level FK). RESTRICT is the default for anything financial/safety/audit; CASCADE only for true weak entities. Self-referencing FK: society_members.decided_by → society_members.id (SET NULL on delete). ON UPDATE rule: not specified in source documents.

Constraints: See the validation table in Section 11 for CHECK constraints; unique constraints listed below.

Constraint

Table(s)

Detail

Unique

users.phone

Full unique

Unique (partial)

users.email

WHERE email IS NOT NULL

Unique

payments.razorpay_order_id, payments.idempotency_key

Webhook dedup

Unique

guests.qr_token

O(1) scan validation

Unique

invites.token

One-time acceptance token

Composite unique

chat_channels(society_id, channel_type)

One channel of each type per society

Composite unique

invoices(society_member_id, billing_period)

One maintenance invoice per unit per month (flagged unresolved for ad-hoc invoices)

Composite unique

notice_views(notice_id, society_member_id)

One view record per resident per notice

Unique (partial)

society_members(society_id, user_id, unit_id) WHERE unit_id IS NOT NULL

Prevents duplicate resident join request per Unit

Unique (partial)

society_members(society_id, user_id, role) WHERE unit_id IS NULL

Prevents duplicate Admin/Guard membership

Cascade Rules: CASCADE — society_members→family_members, society_members→vehicles, invoices→invoice_line_items, complaints→complaint_status_history, notices→poll_options, poll_options→poll_votes, notices→notice_views, chat_channels→chat_messages. RESTRICT elsewhere.

Soft Delete: Default and only delete mechanism for societies, users, family_members, vehicles, financial_ledger_entries, complaints, notices, chat_messages, emergency_contacts, notifications — via deleted_at.

No Delete (Immutable/Audit): payments, audit_logs, complaint_status_history, gate_activity_logs, sos_alerts, poll_votes, notice_views. Hard delete is not used anywhere in this design.

Migration Strategy: Drizzle ORM migrations (db/); exact tooling/process is not further specified in source documents.

Seed Strategy: Not specified in source documents.

Backup Strategy: Not specified in source documents.

14. Request Lifecycle

Frontend Request
       │
       ▼
     Route              (thin — path/method mapping only)
       │
       ▼
   Middleware            (async-handler wrap)
       │
       ▼
 Authentication          (JWT/session verification)
       │
       ▼
  Authorization          (role + society_id check, service-layer RBAC)
       │
       ▼
    Validation           (Zod schema on body/query/params)
       │
       ▼
    Controller/Service    (business logic)
       │
       ▼
     Service              (DB transaction if multi-table write)
       │
       ▼
    Database              (PostgreSQL via Drizzle, society_id-scoped)
       │
       ▼
     Response             (success: not specified; error: { error: { code, message } })

15. API Response Standard

Case

Shape

Success

Not specified in source documents

Error

{ error: { code, message } } (fixed, Rules.md Section 7)

Validation Failure

Routed through the same fixed error shape via ValidationError

Authentication Failure

Routed through the same fixed error shape via UnauthorizedError

Server Failure

Routed through the same fixed error shape; internal details/stack traces never included, only logged server-side via pino

16. Environment Configuration

.env Variables: Loaded via dotenv; validated against a Zod schema at boot. The app refuses to start if a required environment variable is missing.

Configuration Loading: Centralized in config/.

Secrets: Never stored in code or the repository; env vars only; .env is never committed.

Environment Separation: Not specified in source documents (e.g., no explicit dev/staging/prod variable-naming convention is given).

Exact variable names: Not specified in source documents.

17. Logging Strategy

Application Logs: Structured JSON via pino, not console.log, in production code.

Error Logs: Errors logged with enough context (society ID, user ID, route) to debug without needing to reproduce; internal error details/stack traces are logged server-side only, never returned to the client.

API Logs: Not specified in source documents beyond the general pino structured-logging rule.

Database Logs: Not specified in source documents.

Sensitive Value Handling: qr_token and Razorpay identifiers must never be logged in full/plaintext.

Audit Logging (distinct from application logging): Admin reads of DPDP-sensitive resident data are logged via audit_logs. All downloads/accesses to the Landlord's NOC Vault are audited. All searches, exports, and access to the Gate Activity Monitor are audited.

Job Failure Logging: BullMQ job failures need a dead-letter/failure log so async work doesn't vanish silently.

18. Deployment Considerations

Not specified in source documents. No source document describes hosting provider, containerization, CI/CD pipeline, or environment topology.

19. Scalability Considerations

Connection Pooling: Not specified in source documents beyond the general PostgreSQL/Drizzle usage.

Transactions: Per Section 13 above.

Stateless APIs: Not explicitly stated in source documents; implied by JWT-based auth if that option is chosen, though this is not resolved.

Caching: Redis recommended for low-change, read-heavy data (emergency_contacts, societies.structure_config, active chat_channels) — financial and gate-activity data must not be cached (correctness over speed).

Queues: Redis + BullMQ for all async/notification work (SMS, email, WhatsApp share, invoice PDF generation) — the HTTP response never waits on this work.

Pagination: Cursor-based (keyset), not OFFSET, for feed-style reads (notifications, chat, activity log) once tables reach six-figure row counts.

Indexing: Every table with society_id indexed (B-tree); every FK gets a supporting index (Postgres doesn't auto-index the FK side).

Table

Index

Reason

society_members

Partial UNIQUE on (society_id, user_id, unit_id) for residents; partial UNIQUE on (society_id, user_id, role) for Admin/Guard

Auth resolution, duplicate-request check

users

Unique phone; unique partial email

Login lookup

invoices

(society_member_id, billing_period) UNIQUE; (society_id, status)

Resident dues screen; admin overdue screen

payments

Unique razorpay_order_id; unique idempotency_key

Webhook dedup

gate_activity_logs

(society_id, occurred_at DESC)

Activity feed pagination

chat_messages

(channel_id, created_at DESC)

Chat pagination

notifications

(society_member_id, read_at, created_at DESC)

Unread-first hub query

complaints

(society_id, status)

Admin status filtering

notices

(society_id, kind, created_at DESC)

Feed + poll filtering

guests

Unique qr_token

O(1) scan validation

vehicles

plate_number (+ recommended denormalized society_id, not yet applied)

Guard plate lookup

sos_alerts

(society_id, status)

Active-alerts dashboard

audit_logs

(society_id, created_at DESC), (entity_type, entity_id)

Compliance lookups

Batch Operations: Not specified beyond invoice generation "for all the members," which implies a bulk-insert path for invoices/invoice_line_items.

Archiving/Partitioning: gate_activity_logs and chat_messages older than a defined window (e.g. 12 months, tentative) are candidates for cold storage; range partitioning by month is recommended on gate_activity_logs and audit_logs once volume warrants it — not needed at MVP scale.

Horizontal Scaling: Not specified in source documents.

20. Development Guidelines

(Directly from Rules.md Sections 5–8.)

Folder / File Naming: Not specified in source documents beyond the module-per-domain convention (Section 4/9).

API Naming: REST convention, module-per-domain endpoint grouping (see Section 9); no explicit path-naming standard beyond that is given.

What To Do:

Design every table with a society_id (tenant) column and enforce it in every query — no cross-tenant data leaks, ever.

Validate and sanitize all input at the API boundary before it reaches business logic.

Keep controllers/routes thin: route → validate → service → respond. Business logic belongs in services, not route handlers.

Push all notifications, receipts, PDF generation, and WhatsApp/email sends through BullMQ — the HTTP response should never wait on these.

Use database transactions for any operation that writes to more than one table.

Enforce resident sub-role permissions as server-enforced authorization rules, not UI-only labels.

Write meaningful commit messages and keep each commit scoped to one phase/feature.

Confirm a phase is complete (and tested) before starting the next one, following the "NEXT" convention already in place.

Log errors with enough context (society ID, user ID, route) to debug without needing to reproduce.

Keep the schema aligned with the already-generated full schema prompt; any deviation gets flagged and discussed first.

What To Avoid:

Don't use raw SQL string concatenation — always parameterize.

Don't store secrets, API keys, or Razorpay keys in code or in the repo — env vars only, and never commit .env.

Don't build a single shared dashboard component that branches heavily on role — prefer role-specific route/component trees that share smaller primitives.

Don't skip the Zod validation layer "just this once."

Don't make QR codes static/reusable — they must expire and be single-use.

Don't require mandatory legal document uploads as part of tenant/landlord approval or onboarding.

Don't block the event loop with synchronous heavy work (PDF generation, image processing) — offload to a worker/queue.

Don't hardcode English strings directly — always route through the i18n layer.

Don't over-engineer ahead of the current phase.

Don't silently swallow errors (empty catch blocks) — always log or rethrow with context.

Don't let payment ledger corrections overwrite original transaction logs — corrections are additive audit records only.

Don't grant Guard access beyond the assigned gate/current operational window, or beyond the 90-day gate log retention window.

Layer Responsibilities: As defined in Sections 3–5 above.

Boundaries for AI-Assisted Development (Rules.md Section 8):

Don't invent features not in the PRD — flag/ask instead of silently adding scope.

Don't change the schema, auth model, or tenancy design without explicit confirmation.

Don't skip ahead in the phase plan.

Don't auto-install new libraries/dependencies without flagging them first.

Don't generate placeholder/fake data that looks production-real.

Always show the diff/plan before large refactors.

Payment and auth code should be reviewed line-by-line by a human, not merged on AI output alone.

AI should ask before deleting or overwriting existing files/migrations.

21. Backend Request Flow Diagram

                ┌─────────────┐
                │   Client    │
                └──────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │   Routes    │  (thin, no logic)
                └──────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │ Middleware  │  (auth: JWT/session → role + society_id)
                └──────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │ Validation  │  (Zod schema)
                └──────┬──────┘
                       │
                       ▼
                ┌─────────────┐
                │  Service    │  (business logic, transactions)
                └──────┬──────┘
                       │
              ┌────────┴────────┐
              ▼                 ▼
      ┌───────────────┐  ┌──────────────┐
      │   Database    │  │  BullMQ Jobs │  (notifications, PDF, WhatsApp/email)
      │ (PostgreSQL)  │  └──────────────┘
      └───────┬───────┘
              │
              ▼
        ┌───────────┐
        │ Response  │  (success: not specified; error: { error: { code, message } })
        └───────────┘

22. Module Communication Diagram

                         ┌───────────────────┐
                         │       auth        │
                         └─────────┬─────────┘
                                   │ role + society_id
                                   ▼
                         ┌───────────────────┐
                         │      society      │
                         └─────────┬─────────┘
                                   │
                 ┌─────────────────┼──────────────────────┐
                 ▼                 ▼                      ▼
     ┌─────────────────────┐ ┌───────────────────┐ ┌────────────────────┐
     │ onboarding-requests  │ │  user-management   │ │ family-management  │
     └──────────┬───────────┘ └─────────┬──────────┘ └──────────┬─────────┘
                │                       │                       │
                ▼                       ▼                       ▼
     ┌──────────────────────────────────────────────────────────────────┐
     │                       notifications  ◄──────────────────────────┐│
     └──────────┬─────────────────────────────────────────────┬───────┘│
                │                                              │        │
   ┌────────────┼─────────────┬─────────────┬──────────────────┴───┐   │
   ▼            ▼             ▼             ▼                      ▼   │
┌────────┐ ┌───────────┐ ┌──────────┐ ┌───────────────┐   ┌──────────────┐
│finance │ │complaints │ │notices-  │ │guest-management│   │   payments   │
│-ledger │ │           │ │polls     │ │                │   │              │
└───┬────┘ └────┬──────┘ └────┬─────┘ └───────┬────────┘   └──────┬───────┘
    │           │             │               │                    │
    └───────────┴──────┬──────┴───────────────┴────────────────────┘
                        ▼
              ┌────────────────────┐          ┌──────────────────────┐
              │  activity-feed     │◄─────────┤  move-in-move-out    │
              └────────────────────┘          └──────────────────────┘
                        ▲                                │
                        │                                ▼
              ┌────────────────────┐          ┌──────────────────────┐
              │       chat         │          │  tenancy-governance  │
              └────────────────────┘          └──────────────────────┘
                        ▲
                        │
              ┌────────────────────┐          ┌──────────────────────┐
              │        sos         │          │   amenity-rental     │
              └────────────────────┘          └──────────────────────┘
                        ▲
                        │
              ┌────────────────────┐          ┌──────────────────────┐
              │ emergency-directory│          │    dues / invoices    │
              └────────────────────┘          └──────────────────────┘

All module-to-module communication is mediated through the `notifications` module
(cross-cutting) and, where noted per module in Section 9, the `realtime/` layer
(Socket.IO/ws) for guest-approval popups, live activity feed, chat, and SOS pings.

23. Final Backend Architecture Summary

Aspect

Summary

Architecture Pattern

Layered Express REST API — Routes → Middleware (auth/tenant) → Validation (Zod) → Service (business logic + transactions) → Database (PostgreSQL/Drizzle) → Response

Multi-Tenancy

Every business table scoped by society_id; enforced in every query at the service layer

Security

Phone/password login, Selection/Access JWTs, opaque rotating refresh sessions, role + society_id tenant context, service-layer RBAC, Zod input validation, parameterized queries only, secrets in env vars only, Razorpay for payment data, DPDP-aware handling

Modules

21 modules: auth, society, society-structure, onboarding-requests, user-management, financial-ledger, complaints, notices-polls, chat, activity-feed, invoices, sos, payments, dues, family-management, guest-management, notifications, emergency-directory, tenancy-governance, move-in-move-out, amenity-rental

Database

PostgreSQL via Drizzle ORM; 29 core/domain tables including society_blocks, society_wings, and society_units, plus the already-approved auth_sessions infrastructure table (30 physical tables total); UUID PKs; soft delete for standard entities, no-delete for audit/safety entities; keyset pagination for feed-style reads

Integrations

Razorpay (payments), WhatsApp Business API/Gupshup/Twilio + email (nodemailer/Resend/SendGrid), S3-compatible storage, Socket.IO/ws (realtime), BullMQ (async jobs)

Scalability

Redis caching for low-change data, BullMQ queues for all async work, keyset pagination, society_id-first indexing, recommended partitioning for high-volume audit/activity tables at scale

Validation

Universal Zod validation at the API boundary; documented CHECK constraints and service-layer business rules (poll option minimums, one-vote-per-poll, plate uniqueness)

Maintainability

Typed error classes with a central handler; structured pino logging; i18n from day one (English/Hindi/Gujarati); strict TypeScript; AI-assisted development boundaries (no scope invention, schema changes need explicit confirmation, payment/auth code human-reviewed)

Open/Unresolved Items

PDF library (pdfkit vs. puppeteer), database schema for tenancy-governance/move-in-move-out/amenity-rental, rate limiting, file upload limits, and deployment topology remain open; Auth and Socket.IO choices are already locked

This document maps every stated architectural decision back to PRD.md, Rules.md, TRD.md, or the User Flow & Navigation Document. Any point those documents leave open is marked "Not specified in source documents" rather than filled in with an assumption, per the strict source-of-truth instruction.
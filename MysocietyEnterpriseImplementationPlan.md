# MySociety — Enterprise Implementation Plan Document (IPD)

**Document type:** Implementation Roadmap (WHAT / WHEN / WHY / dependencies / phase-exit criteria)
**Project:** MySociety (formerly "IN-OUT") — Society Management SaaS for Indian residential societies
**Prepared for:** Development, QA, DevOps, and Product teams
**Status:** Draft for team sign-off — contains open items that require product-owner decisions before Phase 1 migrations are written (see Section 15)

---

## 0. Source of Truth & Governing Rules

This IPD is derived **exclusively** from eight source documents. No feature, screen, API, table, workflow, role, validation, or technology has been added beyond what these documents state:

| # | Document | Role in this IPD |
|---|---|---|
| 1 | `RULES.md` | Tech stack, coding rules, error-handling model, compliance rules, AI-assisted-development boundaries |
| 2 | `PRD.md` | Feature scope, three roles, onboarding narrative |
| 3 | `MysocietyPostgresqlDrizzleSchema.md` | Drizzle/PostgreSQL table cross-reference, enums, constraints |
| 4 | `MysocietyDatabaseDesign.md` | 26-table schema, relationships, indexes, permissions matrix, performance/scalability design |
| 5 | `MysocietyBackendArchitecture.md` | Folder structure, module boundaries, NPM packages, dependency mapping, project tree |
| 6 | `TRD.md` | 58-endpoint API inventory, validation rules, business constraints, transactions, notification flow |
| 7 | `MysocietyAppWebFlowDocument.md` | Screen-by-screen flow, navigation rules, role permissions, end-to-end journeys |
| 8 | `Design.md` | Visual identity, component behavior (buttons, forms, guest-approval modal), accessibility rules |

**Governing rule carried forward from every source document:** wherever a detail is missing from all eight documents, this IPD states exactly **"Not specified in the provided documentation."** rather than inventing it. Every open item flagged by the source documents (RULES §8's "ask, don't invent" clause; Database Design §14; TRD §18–19; Backend Architecture Appendix) is carried into this plan's **Section 15 (Pre-Implementation Decisions Register)** and is **not resolved here**.

This document adds only what the eight source documents do not already contain: **sequencing, phasing, dependency ordering, and checklists.** Ordering a documented module before another documented module is a planning decision, not an invented feature — every ordering choice below cites the dependency evidence it's based on.

---

## 1. Project Overview

**What it is:** A multi-tenant (`society_id`-scoped) Node.js/Express + PostgreSQL/Drizzle backend and a role-specific frontend, serving three dashboards — Secretary/Admin, Resident, Security/Guard — for Indian residential societies (PRD §1–2; RULES §1).

**Why it's being built:** Traditional societies coordinate informally (admin/resident "finding each other" for every operation), causing miss-management. MySociety replaces this with structured digital workflows for onboarding, finance, complaints, notices/polls, chat, gate/visitor management, invoicing, payments, SOS, and notifications (PRD §2; RULES §1).

**Competitive frame:** MyGate, NoBrokerHood, ApnaComplex, ADDA (RULES §1) — named for context only; no feature comparison is specified.

**Non-negotiable cross-cutting requirements that shape every phase below:**
1. Every business table carries `society_id`; every query is tenant-scoped — enforced from Phase 2 onward (RULES §5; Database Design §10.1).
2. `route → validate → service → respond`; controllers stay thin (RULES §5; Backend Architecture §6).
3. Every multi-table write is a transaction (RULES §5; TRD §11).
4. Notifications, receipts, PDF generation, WhatsApp/email sends are **never** synchronous — BullMQ only (RULES §5).
5. Central error middleware, typed error classes, uniform `{ error: { code, message } }` shape (RULES §7; TRD §12).
6. Three-language i18n (English/Hindi/Gujarati) from day one, no hardcoded UI strings (RULES §10; PRD §4).
7. Role-specific route/component trees — **no single branching dashboard component** (RULES §6).
8. DPDP Act 2023 compliance: consent, minimization, secure storage, right to erasure, defined retention window for guest/visitor data (RULES §9).

---

## 2. Development Strategy

**Methodology:** Phase-gated, incremental delivery. Each phase must be completed and tested — with an explicit "NEXT" confirmation — before the following phase starts (RULES §5, §12: *"Confirm a phase is complete (and tested) before starting the next one — follow the 'NEXT' convention already in place"*).

**Sequencing principle:** Build in strict dependency order — a module is scheduled only after every module it reads from or writes to (per Backend Architecture §9's Dependency Mapping and the FK graph in Database Design §5) is in place. Where the source documents leave a technology choice open (auth mechanism, realtime library, PDF library — Backend Architecture Appendix items 1–3), that decision is scheduled as a **required output of Phase 0**, not deferred silently into a later phase.

**Scope discipline (RULES §8, verbatim rules carried into every phase's Definition of Done):**
- Don't invent features, screens, APIs, tables, workflows, or permissions not in the eight source documents.
- Don't change schema, auth model, or tenancy design without explicit confirmation.
- Don't skip ahead in the phase plan, even if scaffolding future phases looks convenient.
- Don't auto-install dependencies outside RULES §4's stack without flagging them first.
- Payment and auth code require line-by-line human review, not AI-output merge.
- Additive changes are the default; destructive changes (deleting files/migrations) need explicit confirmation.

**Out of scope for this entire roadmap (explicitly, per RULES §11 and Database Design §14.7):** Vendor directory, Staff attendance. These appear only in the "Known Gaps to Track" list with zero feature detail anywhere in the PRD and are **not scheduled into any phase below**. If prioritized later, they require their own PRD/design pass first (TRD §19 Q13).


---

## 3. Module Dependency Graph

Derived from Backend Architecture §9 ("Dependency Mapping"), the FK graph in Database Design §5, and the onboarding sequence in RULES §2 / Web Flow §3 & §8.

```
auth
  └─▶ society (onboarding: admin creates society)
         └─▶ onboarding-requests (resident/guard join a society)
                └─▶ user-management (admin approves → grants dashboard access)
                       │
                       ├─▶ financial-ledger ──▶ notifications
                       ├─▶ complaints
                       ├─▶ notices-polls ──▶ notifications
                       ├─▶ chat
                       ├─▶ family-management
                       ├─▶ invoices ──▶ payments ──▶ dues
                       │                    └────────▶ notifications
                       ├─▶ guest-management ──▶ activity-feed
                       │         └───────────▶ notifications
                       ├─▶ sos ──▶ notifications
                       └─▶ emergency-directory
```

**Why this order (traceable to source evidence):**
- `auth` is first: every other module's routes require an authenticated request carrying role + `society_id` (RULES §4; Backend Architecture §6).
- `society` before `onboarding-requests`: a join request needs a target society to reference (Backend Architecture §9, first line).
- `onboarding-requests` before `user-management`'s approval flow: approval **is** the transition of a `society_members` row from `pending` to `approved`, and that approval is the explicit transactional example in RULES §5 ("approving a resident + creating their dashboard access").
- `user-management` (approved membership) before every feature module: every feature-module permission check in the Authorization Matrix (TRD §6) is keyed off an **approved** `society_members` row.
- `financial-ledger`, `notices-polls`, `guest-management`, `payments`, `sos` all point to `notifications` because each is an explicitly documented notification trigger (TRD §15) — `notifications` (the generic hub) must exist before any of these modules can complete their "notify on X" business rule, but its own table has no upstream dependency, so it is built early (Phase 4, Module Group 1) and consumed by the rest.
- `invoices → payments → dues`: `payments` records reference `invoices.id` (Database Design §4.11 FK); `dues` reads `invoices`/`payments` (Database Design §2, Traceability Matrix row "Dues tracking").
- `guest-management → activity-feed`: `gate_activity_logs` rows are inserted by both the guard-initiated approval flow and the QR-scan flow (Database Design §4.22); the activity feed is a read-surface over that table, so it is scheduled once guest-management can produce rows.

---

## 4. Implementation Roadmap — Phase-by-Phase


### Phase 0 — Project Initialization

**Objectives:** Resolve every either/or technology choice the source documents leave open, so Phase 1 begins on a single, unambiguous stack. Nothing here is a schema/feature decision — RULES §8 forbids inventing scope, but a build cannot start with three unresolved either/or infrastructure choices.

**Deliverables:**
- Signed-off decision record for each Backend Architecture Appendix item:
  1. Auth mechanism: JWT (access+refresh) **or** session + Redis (RULES §4; TRD §19 Q1).
  2. Login credential mechanism: password vs. OTP-only, which fixes `users.password_hash` nullability (Database Design §4.2, §14.6; TRD §19 Q2).
  3. Realtime library: Socket.IO **or** native `ws` (RULES §4; TRD §19 Q3).
  4. PDF library: `pdfkit` **or** `puppeteer` (RULES §4; TRD §19 Q4).
- Product-owner sign-off on the seven Database Design open items (§14) and thirteen TRD open questions (§19) that affect schema shape — see this IPD's Section 15 register. At minimum, Phase 0 must close items directly gating Phase 2 migrations: multi-society-per-user (§14.2), multi-unit-per-resident (§14.4), delete policy for complaints/notices/ledger (§14.1), guest-data retention window (§14.3), ad-hoc invoice vs. monthly `billing_period` UNIQUE conflict (§14.5), and the two "recommended but not applied" denormalized columns (`vehicles.society_id`, `poll_votes.notice_id`) (§14 item 3 / TRD §19 Q10).
- Repository created; access granted to the team.
- Project management board reflecting this phase plan, with the "NEXT" convention (RULES §5) as the phase-gate mechanism.

**Dependencies:** None — this is the entry phase.

**Checklist:**
- [ ] Auth mechanism decided and documented.
- [ ] Login credential mechanism decided.
- [ ] Realtime library decided.
- [ ] PDF library decided.
- [ ] All six Phase-2-blocking open items from Database Design §14 resolved and signed off.
- [ ] Decisions recorded in a versioned decision log (not silently assumed by any engineer).

**Acceptance Criteria:** Every "either/or, not resolved" and every schema-blocking open item listed in Backend Architecture Appendix, Database Design §14, and TRD §18–19 has a single, written answer with an owner's sign-off. No Phase 1 work begins while any of the six Phase-2-blocking items remains open.

**Estimated Complexity:** Low effort, high leverage — this is a decision-gathering phase, not a build phase, but every downstream phase is blocked without it.

--------------------------------------------------------

### Phase 1 — Project Setup

**Objectives:** Stand up the codebase skeleton exactly as specified in Backend Architecture §1, §10, with the tech stack from RULES §4, ready for schema and module work.

**Repository:** Single repository (monorepo assumption not contradicted by any source document; a separate frontend/backend repo split is **not specified in the provided documentation** — proceed with whatever structure the team already uses, since Backend Architecture §10's Final Project Tree describes a single `mysociety-backend/` root).

**Folder Structure (verbatim from Backend Architecture §1, §10):**
```
mysociety-backend/
├── src/
│   ├── config/        ├── db/            ├── modules/
│   ├── middleware/     ├── jobs/          ├── realtime/
│   ├── errors/         ├── locales/       ├── lib/
│   ├── app.ts          └── server.ts
├── tests/
├── .env                # never committed
├── package.json
└── tsconfig.json
```

**Environment:** `dotenv` + a Zod-validated env schema loaded in `config/env.ts`; **the app must refuse to start if a required env var is missing** (RULES §4, §5). Exact variable names are **not specified in the provided documentation** (Backend Architecture §5) — the team defines them now, scoped to: DB connection, Redis connection, JWT/session secret (per Phase 0 decision), Razorpay keys, S3-compatible bucket credentials, WhatsApp/email provider credentials, and app port/env name.

**Configuration:** `config/db.config.ts`, `config/redis.config.ts`, `config/i18n.config.ts` (Backend Architecture §10).

**Coding Standards (RULES §4, §6, verbatim):**
- TypeScript strict mode; no implicit `any`; no `// @ts-ignore` without an explanatory comment.
- No raw SQL string concatenation; Drizzle query builder only, raw SQL reserved for migrations/proven perf cases.
- No secrets in code or repo.
- No single shared, role-branching dashboard/controller pattern.
- No hardcoded English UI strings.

**Documentation:** README describing the phase-gate ("NEXT") workflow; this IPD itself serves as the master plan reference.

**Checklist:**
- [ ] Repository scaffolded with the exact folder tree above.
- [ ] TypeScript strict mode enabled; base `tsconfig.json` committed.
- [ ] `dotenv` + Zod env schema wired; app fails fast on a missing var.
- [ ] `pino` logger instance created in `lib/logger.ts`.
- [ ] `i18next` (or the team's chosen equivalent, per RULES §4 "or equivalent") initialized with empty `en`/`hi`/`gu` catalogs in `locales/`.
- [ ] `vitest`/`jest` + `supertest` installed and a smoke test passes.
- [ ] `.env.example` committed; `.env` gitignored.

**Acceptance Criteria:** `npm install && npm test` runs a passing smoke suite on a clean checkout; the app refuses to boot with a required env var removed; no module-specific code has been written yet (scope discipline, RULES §8).

--------------------------------------------------------

### Phase 2 — Database Implementation

**Objectives:** Implement the full 26-table schema exactly as specified in Database Design §4 / Drizzle Schema §1, with every relationship, constraint, and index from Database Design §5, §7, §12 and Drizzle Schema §2–§5 — no deviation without the flagged sign-off from Phase 0.

**Database Setup:** PostgreSQL, one database, multi-tenant via `society_id` on every business table (RULES §5; Database Design §10.1). Drizzle ORM as the query builder (RULES §4).

**Schema — build order** (dependency-ordered from Database Design §5's relationship table and the FK graph; a table is only migrated after every table its FKs reference already exists):

| Group | Tables | Why this group is first/next |
|---|---|---|
| 1. Root tenant | `societies` | No FK dependencies — the tenant root (Database Design §4.1) |
| 2. Identity | `users`, `society_members`, `invites` | `society_members` FKs → `societies`, `users`; `society_members.decided_by` self-references (Database Design §4.3–§4.4) |
| 3. Family & assets | `family_members`, `vehicles` | FK → `society_members` (Database Design §4.5–§4.6) |
| 4. Shared | `attachments` | FK → `society_members` (`uploaded_by`); polymorphic `owner_id` has no DB-level FK (Database Design §4.7) |
| 5. Finance | `financial_ledger_entries`, `invoices`, `invoice_line_items`, `payments` | FK chain → `society_members` → `invoices` → `invoice_line_items`/`payments` (Database Design §4.8–§4.11) |
| 6. Complaints | `complaints`, `complaint_status_history` | FK → `society_members`; history FK → `complaints` (Database Design §4.12–§4.13) |
| 7. Notices & polls | `notices`, `poll_options`, `poll_votes`, `notice_views` | FK chain `notices` → `poll_options` → `poll_votes`; `notice_views` → `notices` (Database Design §4.14–§4.17) |
| 8. Communication | `chat_channels`, `chat_messages` | `chat_messages` FK → `chat_channels` (Database Design §4.18–§4.19) |
| 9. Gate & visitor | `guests`, `guest_approval_requests`, `gate_activity_logs` | `gate_activity_logs` FK is nullable-either-or against both `guests` and `guest_approval_requests` (Database Design §4.20–§4.22) |
| 10. Safety | `sos_alerts`, `emergency_contacts` | FK → `society_members`; `emergency_contacts.society_id` nullable for platform defaults (Database Design §4.23–§4.24) |
| 11. Notifications | `notifications` | FK → `society_members`; consumed by every module above, but has no upstream FK dependency itself so it can be migrated any time after `society_members` — grouped last here only to mirror the module build order in Phase 4 (Database Design §4.25) |
| 12. Audit | `audit_logs` | FK → `societies` (nullable), `society_members` (nullable) — insert-only, no downstream dependents (Database Design §4.26) |

**Relations:** Implement exactly as listed in Database Design §5 (cardinality, optional/mandatory, delete behavior, update behavior) and mapped into Drizzle relations per Drizzle Schema §6.

**Constraints:** All CHECK constraints from Database Design §4/§9/§7 and Drizzle Schema §3 — e.g., `societies.pincode` regex, `financial_ledger_entries.amount > 0`, `notices` kind/poll_closes_at CHECK, `gate_activity_logs` exactly-one-of CHECK, `guests.valid_until > valid_from`. Service-layer-only constraints (poll minimum 2 options, one-vote-per-poll, invoice line-item sum) are **not** DB CHECKs — flagged explicitly in Database Design §1.6/§4.15–§4.16 and must be implemented in the Phase 4 service layer, not skipped because "the DB doesn't enforce it."

**Indexes:** Every table's `society_id` gets a B-tree index; the composite/covering indexes from Database Design §12 (e.g., `gate_activity_logs (society_id, occurred_at DESC)`, `notifications (society_member_id, read_at, created_at DESC)`, `invoices (society_member_id, billing_period)` UNIQUE) are created alongside their table, not deferred.

**Migrations:** Drizzle migration files, one logical migration per table group above; raw SQL only for the migration files themselves or proven-perf cases (RULES §4, §6).

**Seed Data:** Not specified in the provided documentation beyond the general testing requirement (RULES §4). At minimum, seed `emergency_contacts` platform-wide defaults (`society_id IS NULL` rows) since Database Design §4.24 explicitly describes this as a system-seeded pattern.

**Checklist:**
- [ ] All 26 tables migrated in the group order above.
- [ ] Every FK, CHECK, and UNIQUE constraint from Database Design §4/§7/§9 present.
- [ ] Every index from Database Design §12 present.
- [ ] Phase-0-resolved denormalized columns (`vehicles.society_id`, `poll_votes.notice_id`) included if the product owner approved them in Phase 0.
- [ ] Migration rollback tested on a scratch database.
- [ ] Seed script for `emergency_contacts` defaults runs cleanly.

**Acceptance Criteria:** A clean database migrates to the full 26-table schema in one command; every constraint from the schema documents is present and independently verifiable via `\d+ table_name`; no table lacks a `society_id` index (except the intentionally global `emergency_contacts` default rows, which are `society_id IS NULL` by design).

--------------------------------------------------------

### Phase 3 — Authentication & Authorization

**Objectives:** Implement the `auth` module and the cross-cutting auth/tenant middleware, using the Phase 0 decision on JWT-vs-session and password-vs-OTP.

**Authentication:** Login (`POST /auth/login`) and post-login role selection (`POST /auth/select-role`) — the only two auth APIs the documents name explicitly (Backend Architecture §2.1; TRD §3 #1–2, §4.1). Every auth payload must carry role + `society_id` once established (RULES §4).

**Authorization:** Service-layer RBAC keyed off role + `society_id` (Database Design §10.1; TRD §6's Authorization Matrix — reproduced in this IPD's Section 8 for reference). Postgres RLS is *recommended as defense-in-depth but not mandated* by any source document — flagged, not decided, in this phase (Database Design §10.1).

**Roles:** `admin`, `resident`, `guard` — fixed ENUM on `society_members.role` (Database Design §4.3). No other roles exist anywhere in the source documents.

**Middleware:**
- Auth middleware: verifies JWT/session (per Phase 0 choice), extracts role + `society_id`.
- Central error-handling middleware: typed error classes (`NotFoundError`, `ValidationError`, `UnauthorizedError`, `ConflictError`) → uniform `{ error: { code, message } }` (RULES §7).
- Async-handler wrapper so rejected promises never crash the process (RULES §7).

**Security:**
- `users.password_hash` never selected in general queries; bcrypt/argon2, one-way only (Database Design §10.2) — applicable only if Phase 0 confirms password-based auth.
- Payment/QR sensitive columns (`razorpay_signature`, `qr_token`) never logged in full (Database Design §10.2; RULES §6) — enforced from this phase onward across all modules, since the logger instance is shared.

**Checklist:**
- [ ] `POST /auth/login` implemented per the Phase 0 credential mechanism.
- [ ] `POST /auth/select-role` implemented, branching correctly toward `society` (new admin), `onboarding-requests` (new resident/guard), or directly to a dashboard (existing member) — per Web Flow §5.2, §8.
- [ ] Auth middleware attaches role + `society_id` to every downstream request.
- [ ] Error middleware wired; all four typed error classes implemented; uniform error shape verified end-to-end.
- [ ] `UnauthorizedError` returned for invalid/missing credentials (TRD §5).
- [ ] Public routes confirmed as exactly `/auth/login` (and later, `/payments/webhook`, which is signature-verified rather than user-authenticated).

**Acceptance Criteria:** An unauthenticated request to any non-public route returns a uniform 401-class error; a valid login issues a token/session that downstream middleware correctly decodes into role + `society_id`; no route beyond `/auth/login` is reachable without authentication.


### Phase 4 — Core Backend Modules

Built strictly in the dependency order established in Section 3. Every module below follows `route → validate → service → respond` (RULES §5); every multi-table write listed as "Yes" in the Transactions column uses a database transaction (TRD §11).

#### 4.1 `society` + `onboarding-requests` + `user-management` (Onboarding Group)

- **Purpose:** New-admin society setup; resident/guard join-by-name requests; admin approval that grants dashboard access (PRD §4; RULES §2).
- **Dependencies:** Phase 3 (`auth`), Phase 2 (`societies`, `society_members`, `invites`).
- **Database Tables:** `societies`, `society_members`, `invites`.
- **APIs (TRD §3, #3–12):** `POST /society`, `GET /society/:societyId`, `POST /onboarding/resident-request`, `POST /onboarding/guard-request`, `GET /onboarding/requests`, `POST /onboarding/approve`, `POST /onboarding/reject`, `POST /users/invite`, `GET /users/members`, `POST /users/invite/:inviteId/revoke`.
- **Business Rules:** New-admin submission generates society settings and the founding admin's `society_members` row in one transaction (PRD §4; Database Design §4.1 note). Resident/guard join requests create a `pending` `society_members` row; approval is transactional because it grants dashboard access (RULES §5, explicit example). Rejected requests remain visible to admin in history (Database Design §1.6).
- **Validation:** `pincode` regex `^[0-9]{6}$`; `structure_config` must be a JSON object (Database Design §4.1).
- **Constraints:** Composite UNIQUE (`society_id`, `user_id`, `unit_identifier`) prevents duplicate pending requests for the same unit (Database Design §4.3) — surfaces as `ConflictError` (TRD §12).
- **Completion Checklist:** [ ] `POST /society` creates society + founding admin in one transaction. [ ] Both join-request endpoints enforce the composite UNIQUE. [ ] Approve/reject endpoints are transactional and update `decided_at`/`decided_by`. [ ] Duplicate pending request returns `ConflictError`.
- **Acceptance Criteria:** A new admin can create a society and land on the Admin Dashboard in one flow; a resident/guard join request is blocked from duplicating on the same unit; an approved request results in the user reaching their role's dashboard on next session refresh (Web Flow §5.5, §8).

#### 4.2 `notifications` (Core Hub — built early, consumed by every module below)

- **Purpose:** Cross-cutting notification hub feeding every triggering module (TRD §15).
- **Dependencies:** 4.1 (`society_members` must exist as the recipient FK target).
- **Database Tables:** `notifications`.
- **APIs:** `GET /notifications`, `PATCH /notifications/:notificationId/read` (TRD §3 #56–57).
- **Business Rules:** Tapping/opening a notification deep-links to its relevant page (PRD §4-Resident.I, §4-Guard.I).
- **Constraints:** Composite index `(society_member_id, read_at, created_at DESC)` for the "unread first, newest first" query (Database Design §12).
- **Completion Checklist:** [ ] Insert/list/mark-read all functioning. [ ] `type` ENUM (`finance`,`complaint`,`notice`,`poll`,`guest`,`sos`,`chat`,`system`) drives `deep_link`.
- **Acceptance Criteria:** Any module that later calls the shared "create notification" helper produces a row queryable via `GET /notifications` with correct deep-link metadata.

#### 4.3 `financial-ledger`

- **Purpose:** Admin-only income/expense ledger with receipt attachment; auto-notifies residents on every entry (PRD §4A.II).
- **Dependencies:** 4.1, 4.2 (notification on create), `attachments` table (Phase 2, Group 4).
- **Database Tables:** `financial_ledger_entries`, `attachments`, `notifications`.
- **APIs (TRD §3 #13–17):** Create/List/Get/Update/Delete Ledger Entry.
- **Business Rules:** Every new entry auto-notifies residents with its description, via BullMQ, never synchronously (PRD §4A.II; RULES §5).
- **Validation:** `amount > 0` (Database Design §4.8).
- **Constraints:** Admin-only CRUD; residents have **no access** to the ledger itself, only to the resulting notification (TRD §6 Authorization Matrix). Soft delete only (`deleted_at`).
- **Completion Checklist:** [ ] `amount <= 0` rejected with `ValidationError`. [ ] Resident role receives `403`-class error on all ledger endpoints. [ ] New-entry notification job enqueued, not awaited.
- **Acceptance Criteria:** An admin can create/edit/soft-delete a ledger entry with an optional receipt; residents cannot read `/finance/ledger` at all; a notification appears in the resident's hub within one queue cycle of entry creation.

#### 4.4 `complaints`

- **Purpose:** Resident raises complaints; admin/resident view all; only admin changes status; immutable status history (PRD §4A.III, §4-Resident.VI).
- **Dependencies:** 4.1.
- **Database Tables:** `complaints`, `complaint_status_history`.
- **APIs (TRD §3 #18–21):** Raise/List/Get/Update Status Complaint.
- **Business Rules:** Every status change is an immutable, insert-only `complaint_status_history` row (Database Design §4.13). Whether a status change auto-notifies the resident is **not specified in the provided documentation** (Web Flow §6) — do not implement a notification here unless a later product decision adds it (do not invent).
- **Constraints:** Status changes restricted to Admin (TRD §6, §8 item 7).
- **Completion Checklist:** [ ] Status change always inserts a history row before/within the same transaction as the status update. [ ] Resident-only fields (raise, view) vs. admin-only fields (status update) enforced.
- **Acceptance Criteria:** A resident can raise and view all society complaints; an admin can change status and the complaint's full history is retrievable via `GET /complaints/:complaintId`.

#### 4.5 `notices-polls`

- **Purpose:** Admin creates notices/polls with attachments; residents view, vote, and are tracked for engagement (PRD §4A.IV).
- **Dependencies:** 4.1, 4.2, `attachments`.
- **Database Tables:** `notices`, `poll_options`, `poll_votes`, `notice_views`, `attachments`, `notifications`.
- **APIs (TRD §3 #22–26):** Create/List/Get Notice, Mark Viewed, Cast Poll Vote.
- **Business Rules:** New notice/poll pushed to resident app via BullMQ notification (TRD §15). Poll creation with its options is one atomic transaction (Database Design §1.6/§4.15 — DB cannot enforce "≥2 options," so this is a service-layer transactional guarantee, not optional).
- **Validation:** `kind = 'poll' OR poll_closes_at IS NULL`; `poll_closes_at` must be in the future at creation (Database Design §4.14; §9).
- **Constraints:** One vote per resident per poll is a **service-layer-only** constraint — Database Design §4.16 flags this as an unresolved DB gap; the service layer must enforce it explicitly (do not assume the schema catches it).
- **Completion Checklist:** [ ] Poll creation is atomic with ≥2 options or the whole creation fails. [ ] Duplicate vote from the same resident on the same poll is rejected at the service layer. [ ] `notice_views` records first view only, not every re-open.
- **Acceptance Criteria:** A notice or poll created by admin is visible to residents and triggers a notification; a poll cannot exist with 0–1 options; a resident cannot vote twice on the same poll.

#### 4.6 `chat`

- **Purpose:** All-member community channel + admin-only broadcast channel (all other members read-only) (PRD §4A.V, RULES §3).
- **Dependencies:** 4.1. Channels are system-created on society creation (Database Design §4.18) — so this module's channel bootstrap must hook into 4.1's `society` creation flow.
- **Database Tables:** `chat_channels`, `chat_messages`.
- **APIs (TRD §3 #27–29):** List Channels, Get Messages, Send Message.
- **Business Rules:** Service-layer constraint — if `channel_type = admin_broadcast`, `sender_id`'s role must be `admin` (Database Design §4.19).
- **Constraints:** Composite UNIQUE (`society_id`, `channel_type`) — exactly one of each channel per society.
- **Completion Checklist:** [ ] Both channels auto-created when a society is created. [ ] Non-admin `POST` to broadcast channel rejected. [ ] Chat pagination uses `(channel_id, created_at DESC)` index, cursor-based per Database Design §11.
- **Acceptance Criteria:** All roles can read/write the community channel (guard access is "if included as member" — TRD §6, a conditional documented as-is, not resolved further); only admin can post to the broadcast channel; both channels exist for every society automatically.

#### 4.7 `family-management`

- **Purpose:** Resident manages family members and vehicles (PRD §4-Resident.III).
- **Dependencies:** 4.1.
- **Database Tables:** `family_members`, `vehicles`.
- **APIs (TRD §3 #43–50):** Family/Vehicle CRUD.
- **Validation:** `age` 0–120 (Database Design §4.5).
- **Constraints:** Resident-owned CRUD; guard can look up vehicles by plate for gate purposes (TRD §6). Plate-number cross-table uniqueness needs the flagged denormalized `vehicles.society_id` column from Phase 0/2 (Database Design §4.6) — if that column wasn't added in Phase 0, this uniqueness is enforced at the service layer only, and this must be documented as a known limitation, not silently skipped.
- **Completion Checklist:** [ ] Age validation enforced. [ ] Soft delete on family members/vehicles. [ ] Guard plate lookup endpoint functions independent of the owning resident's session.
- **Acceptance Criteria:** A resident can add/edit/remove family members and vehicles; a guard can resolve a plate number to a resident/unit.

#### 4.8 `invoices` + `payments` + `dues`

- **Purpose:** Admin generates invoices (incl. split maintenance bills); resident pays via Razorpay; admin edits/corrects payments; resident tracks dues (PRD §4A.VII, §4A.IX, §4-Resident.II/V).
- **Dependencies:** 4.1, 4.2. This group is scheduled after the simpler CRUD modules (4.3–4.7) because it is the highest-risk group — RULES §8 explicitly calls out payment code for line-by-line human review, and RULES §7 dedicates a distinct error-handling subsection to payments alone.
- **Database Tables:** `invoices`, `invoice_line_items`, `payments`, `audit_logs`, `notifications`.
- **APIs (TRD §3 #31–42):** Generate/List/Get Invoice; Create Payment Order, Razorpay Webhook, Get Payment/Receipt, Edit/Correct Payment; List Pending/Completed Dues.
- **Business Rules:**
  - Line-item sum must equal `invoices.total_amount` — service-layer/trigger enforced, not a plain CHECK (Database Design §4.10).
  - Payments flow entirely through Razorpay hosted checkout/order flow; **never** touch raw card data (RULES §4, §9).
  - Payment correction transitions are a **fixed set only**: `pending→paid`, `paid→corrected`, `corrected→paid` (PRD §4A.IX). Original transaction data is immutable — every edit creates an audit record (actor, timestamp, reason) in `audit_logs`, never mutating the original `payments` row.
  - Corrected amounts must sync receipt, dues, and completed-dues records; the prior receipt is marked deprecated and a replacement is generated and shared via email/WhatsApp (PRD §4A.IX).
  - Residents notified of corrections via in-app + email (PRD §4A.IX; TRD §15).
- **Validation:** `invoices.total_amount > 0` (Database Design §4.9).
- **Constraints:** UNIQUE `razorpay_order_id`; UNIQUE `idempotency_key` on `payments` — prevents duplicate webhook processing (RULES §7; Database Design §4.11). UNIQUE (`society_member_id`, `billing_period`) on `invoices` for the standard monthly cycle — **flagged as unresolved** for ad-hoc "specific user" invoices (Database Design §4.9, §14.5; TRD §19 Q9) — this must be resolved in Phase 0 before this module's invoice-generation logic branches on invoice type.
- **Error Handling (RULES §7, dedicated subsection):** Explicit handling required for payment failure, webhook signature mismatch, and duplicate webhook delivery (idempotency key).
- **Completion Checklist:** [ ] Invoice generation (bulk + specific-member) both function per the Phase-0-resolved billing-period rule. [ ] Line-item sum enforced against invoice total. [ ] Razorpay order creation never touches raw card data. [ ] Webhook signature verified; duplicate delivery is a no-op via idempotency key. [ ] Correction endpoint enforces the fixed transition set and writes an audit record without mutating the original row. [ ] Dues/receipt sync on correction confirmed. [ ] Payment and auth code reviewed line-by-line by a human (RULES §8).
- **Acceptance Criteria:** A resident can view and pay a pending invoice through Razorpay, get a receipt via download/WhatsApp/email; an admin can correct a payment only along the allowed transitions, with the original row untouched and a full audit trail; dues screens correctly reflect pending vs. completed.

#### 4.9 `guest-management` + `activity-feed`

- **Purpose:** Guard-initiated real-time guest approval (with resident popup); resident pre-registered guest QR (single-use, time-boxed); guard QR scan; visitor entry/exit activity feed (PRD §4-Resident.VII/VIII, §4-Guard.II/III/IV; Design.md "Pop for Guest Approval").
- **Dependencies:** 4.1, 4.2 (realtime notification on request), `realtime/` (Socket.IO/`ws`, per Phase 0).
- **Database Tables:** `guests`, `guest_approval_requests`, `gate_activity_logs`, `notifications`.
- **APIs (TRD §3 #51–55):** Guard Log Guest Arrival, Resident Respond, Pre-Register Guest, List Pre-Registered Guests, Scan Guest QR.
- **Business Rules (Design.md, extensively):**
  - The approval popup is visible **only** to the role-verified target resident — blocked for guards and guests.
  - **One Decision Rule:** atomic approval/rejection, locked after submission; duplicate requests from the same guard within 5 minutes return the cached result rather than opening a new decision.
  - Buttons disable on first click (duplicate-click prevention); pending → spinner "Processing…"; success → checkmark, auto-dismiss 2s, guard notified in real-time; failure → inline error + timestamp + Retry.
  - Focus management: modal receives focus on open, traps focus, restores to trigger element on close; Escape closes without submitting; Enter activates the focused button; Tab order defaults to "Approve" (primary action).
  - Guard is notified immediately of the resident's decision, either direction (PRD §4-Resident.VII).
  - Two simultaneous decisions on the same request resolve via optimistic concurrency (`version` column), not last-write-wins (Database Design §1.6, §4.21).
  - QR codes are single-use, time-boxed, signed tokens — never static/reusable (RULES §6). Expiry is checked at the **read path** (scan time), not assumed from client-side state (Database Design §1.6).
- **Validation:** `guests.valid_until > valid_from` (Database Design §4.20).
- **Constraints:** UNIQUE `qr_token`; `gate_activity_logs` CHECK exactly one of `guest_id`/`approval_request_id` non-null (Database Design §4.22).
- **Completion Checklist:** [ ] Guard-initiated request creates a realtime popup event only for the correct resident. [ ] `version` column drives optimistic-concurrency conflict handling on double-decision. [ ] 5-minute duplicate-request cache implemented server-side (not just client debounced). [ ] QR scan rejects an expired/used token at read time. [ ] Every accepted flow (popup accept, QR scan) inserts exactly one `gate_activity_logs` row satisfying the CHECK constraint.
- **Acceptance Criteria:** A guard-initiated request reaches only the correct resident in real time; the resident's decision reaches the guard in real time; a QR code cannot be reused or used past expiry; the activity feed reflects both flows correctly for admin/guard/resident (own-visitors) views.

#### 4.10 `sos` + `emergency-directory`

- **Purpose:** SOS trigger from resident/guard with realtime alert to admin/guard; emergency services directory (society + platform-wide defaults) (PRD §4A.VIII, §4-Resident.IV, §4-Guard.V/VI).
- **Dependencies:** 4.1, 4.2, `realtime/`.
- **Database Tables:** `sos_alerts`, `emergency_contacts`, `notifications`.
- **APIs (TRD §3 #34–36, #58):** Trigger/List/Resolve SOS; List Emergency Contacts.
- **Business Rules:** SOS alerts are never hard-deleted — permanent safety audit record (Database Design §10.5).
- **Constraints:** Composite index `(society_id, status)` for the active-alerts dashboard (Database Design §12).
- **Completion Checklist:** [ ] SOS trigger fires a realtime ping to admin/guard. [ ] Resolve/acknowledge updates `status`, `resolved_by`, `resolved_at` without ever deleting the row. [ ] Emergency contacts list merges society-specific + platform-default (`society_id IS NULL`) rows correctly.
- **Acceptance Criteria:** Any resident or guard can trigger SOS and it's visible/actionable in real time to admin/guard; the emergency directory always returns at least the platform defaults even for a brand-new society with no custom entries.

**Phase 4 overall Developer Checklist:** [ ] All ten module groups above pass their individual completion checklists. [ ] Every API in TRD §3's 58-row inventory is implemented. [ ] Every business constraint in TRD §8's 21-item list is verifiably enforced. [ ] No module was built out of the dependency order in Section 3 without a documented reason.

**Phase 4 overall QA Checklist:** [ ] Happy-path + one failure-path test exists per service function/route (RULES §4). [ ] Multi-tenant isolation spot-checked: a request scoped to Society A cannot read/write Society B's rows on any of the ten module groups. [ ] BullMQ job failures produce a dead-letter/failure log entry, not silent loss (RULES §7).

**Phase 4 Acceptance Criteria:** Every module group's individual acceptance criteria pass; the Traceability Matrix (TRD §20 / Web Flow §24, reproduced in this IPD's Section 9) can be walked end-to-end with no gaps between a PRD requirement and its implemented API/table/rule.


### Phase 5 — Frontend Implementation

**Objectives:** Implement screens exactly per Design.md and Web Flow.md — no invented screens beyond what's named or clearly required by a named feature/API (Web Flow §5 governing rule).

**Implementation order (dependency-based, mirrors backend Phase 3–4 availability):**

| Order | Screen(s) | Depends On | Required APIs | Notes |
|---|---|---|---|---|
| 1 | Login | Phase 3 auth | `POST /auth/login` | Public, entry point (Web Flow §5.1) |
| 2 | Select Role | Login | `POST /auth/select-role` | Branches three ways (Web Flow §5.2) |
| 3 | New Society Setup | Select Role (Admin) | `POST /society` | Admin-only (Web Flow §5.3) |
| 4 | Society Name Entry / Join Request | Select Role (Resident/Guard) | `POST /onboarding/*-request` | (Web Flow §5.4) |
| 5 | Admin — Pending Requests | 4.1 backend module | `GET /onboarding/requests`, approve/reject | (Web Flow §5.5) |
| 6 | Admin Dashboard, Resident Dashboard, Guard Dashboard | Role-specific approval | All role-specific module APIs | **Three separate route/component trees — not one branching component** (RULES §6; Web Flow §5.6–5.8) |
| 7 | Financial Ledger | Dashboard (Admin) | Ledger CRUD APIs | Admin-only (Web Flow §5.9) |
| 8 | Complaint screens | Dashboard | Complaint APIs | Admin + Resident |
| 9 | Notices/Polls screens | Dashboard | Notices APIs | Admin creates, Resident views/votes |
| 10 | Chat / Community | Dashboard | Chat APIs | Community + broadcast views |
| 11 | Activity Feed | Guest-management backend | Activity API | |
| 12 | Invoice + Payment Portal + Dues screens | Dashboard, Phase 4.8 backend | Invoice/Payment/Dues APIs | Highest scrutiny — Razorpay hosted checkout only |
| 13 | Family Management screens | Dashboard | Family/Vehicle APIs | Resident |
| 14 | Guest Approval Popup (Design.md) | Realtime layer | `PATCH /guests/approval-requests/:id` | See detailed state-machine below |
| 15 | Pre-Register Guest + QR display | Dashboard | Pre-register API | Resident |
| 16 | Guard: Guest Entry Logging, QR Scanner | Dashboard | Guard guest APIs | |
| 17 | SOS control + alert views | Dashboard, realtime | SOS APIs | All roles per their permissions |
| 18 | Emergency/Security Directory | Dashboard | Emergency contacts API | All roles |
| 19 | Notification Hub | Dashboard, notifications backend | Notification APIs | All roles |
| 20 | Profile | Dashboard | Not specified in the provided documentation beyond its existence as a top-bar entry point | Content/behavior beyond entry point: **Not specified in the provided documentation** |

**Reusable Components (Design.md §2–3, applied across every screen above):**
- Buttons: 6px border radius; visible hover/active/`:focus-visible`; disabled = 50% opacity, no hover, `cursor: not-allowed`.
- Form inputs: inline validation errors below the field, error icon + text (non-color-only cue), red as a supplementary cue; `aria-describedby`/`aria-invalid="true"`; focus moves to first invalid field on submit failure, announced to screen readers.
- Persistent top bar (every screen, every role): Home, Profile, Notification, Chat/Community (Design.md §3).
- Back button: previous screen/flow context by default; Dashboard only where explicitly the right destination (task completion, session expiry) — Design.md §3; Web Flow §4.

**Guest Approval Popup — full implementation spec (Design.md, this is the single most detailed UI component in the source documents and must be built exactly as follows):**
- Authorization: only the role-verified target resident can interact; blocked entirely for guards and guests.
- Content: guest name, arrival time, destination, requesting guard ID.
- States: Initial (Approve/Reject enabled) → Pending (both disabled, spinner, "Processing…") → Success (checkmark, auto-dismiss 2s, guard notified realtime) / Failure (error + Retry, original buttons re-enable on retry success).
- Duplicate-click prevention: disable immediately on first click; not re-submittable until response/error.
- Keyboard: Tab defaults to Approve; Escape closes without submitting; Enter activates the focused button.
- Focus management: modal receives focus on open, traps focus inside, restores to the triggering notification element on close.
- One Decision Rule: atomic, locked after submission; duplicate requests from the same guard within 5 minutes show the cached result.

**Forms:** Every form across every screen follows the Design.md §3 inline-validation pattern above — this is a single shared form-validation primitive, not re-implemented per screen (consistent with RULES §6's "share smaller primitives" guidance).

**API Integration:** One-to-one with the TRD §3 API inventory; no frontend screen calls an endpoint not in that inventory.

**Navigation:** Governed by Web Flow §3–§4, §8 (Global App Flow, Navigation Flow, Onboarding Flow) — reproduced in this IPD's Section 3 dependency graph for the backend-equivalent view.

**Localization:** Every screen's strings route through `i18next` catalogs (`en`/`hi`/`gu`) from first implementation — not retrofitted (RULES §10). Gujarati is called out as a key regional differentiator (RULES §10) and must not lag English/Hindi in coverage.

**Senior-citizen-friendly requirement (PRD §4, applies to every screen, especially Dashboards):** minimal, functional, large-enough tap targets and clear iconography — exact pixel/size specifications beyond Design.md §2's type scale are **not specified in the provided documentation**.

**Checklist:**
- [ ] Screens built in the dependency order above; no screen skipped ahead of its dependency.
- [ ] Three separate dashboard route/component trees confirmed (not one branching component).
- [ ] Guest Approval Popup matches every state/keyboard/focus rule in Design.md verbatim.
- [ ] All form inputs use the shared inline-validation primitive with `aria-describedby`/`aria-invalid`.
- [ ] Every UI string is routed through i18next; zero hardcoded strings in any component.
- [ ] Persistent top bar present on every authenticated screen.

**Acceptance Criteria:** Every screen in Web Flow §5 is implemented and reachable via its documented entry points; the guest-approval popup passes a full accessibility and state-machine walkthrough; switching the app's language to Gujarati changes 100% of user-facing strings.

--------------------------------------------------------

### Phase 6 — Integration Phase

**Objectives:** Wire the Phase 5 frontend to the Phase 3–4 backend end-to-end; verify every screen's API Integration column resolves correctly against a live backend.

**Backend + Frontend Integration:** Each screen from the Phase 5 table is connected to its Required APIs; the three End-to-End User Journeys in Web Flow §23 (Admin, Resident, Guard) are the baseline integration test scripts.

**API Testing:** Every one of the 58 APIs in TRD §3 exercised against the real backend from the real frontend (not mocked) at least once.

**State Handling:** Loading, empty, and error states for every list/detail screen — exact state-machine detail beyond the Guest Approval Popup (Design.md) is **not specified in the provided documentation** for other screens; apply the same inline-error/loading pattern established there as the house style, consistent with RULES §6's shared-primitives guidance.

**Loading States:** Spinner-and-disable pattern established by the Guest Approval Popup extends to all async actions site-wide (payment submission, invoice generation, etc.) as the consistent pattern, since no other loading-state spec exists in the documents.

**Error Handling:** Every API error surfaces the uniform `{ error: { code, message } }` shape (RULES §7) mapped to a user-facing message; stack traces/internal details never reach the client.

**Realtime Integration:** Socket.IO/`ws` events (Phase 0 choice) verified live for: guest-approval popups, live activity feed, chat, SOS pings (RULES §4).

**Checklist:**
- [ ] Admin, Resident, Guard end-to-end journeys (Web Flow §23) pass manually and are captured as integration tests.
- [ ] All 58 APIs called successfully from their intended screen(s).
- [ ] Realtime events (guest popup, activity feed, chat, SOS) verified across two simultaneous sessions (e.g., guard + resident).
- [ ] Error responses render the uniform error shape correctly in the UI, in all three languages.

**Acceptance Criteria:** A tester can walk all three role journeys from login to logout equivalent (Web Flow §23 explicitly notes logout flow itself is "not specified in the provided documentation" — so the journey ends at task completion, not a logout screen) without a backend/frontend contract mismatch.

--------------------------------------------------------

### Phase 7 — Testing

**Objectives:** Confirm quality against RULES §4's explicit testing requirement — every service function and route needs at least a happy-path + one failure-path test.

**Unit Testing:** `vitest`/`jest`, one happy-path + one failure-path per service function across all ten Phase-4 module groups.

**Integration Testing:** `supertest` at the route level; the transaction-required operations in TRD §11 (society creation, approval, ledger + notification, invoice + line items, payment correction + audit, guest response + activity log, QR scan + activity log) get explicit rollback-on-failure tests.

**System Testing:** The three end-to-end journeys (Web Flow §23) executed against a fully integrated stack (Phase 6 output).

**User Acceptance Testing:** Walk every row of the Traceability Matrix (TRD §20 / Web Flow §24) against the live system with a non-engineer reviewer, confirming each PRD requirement is met by its mapped API/table/rule.

**Edge Cases (explicitly named across the source documents — do not skip these):**
- Guard/resident join request rejected — history stays visible to admin (Database Design §1.6).
- Pre-registered guest QR scanned after expiry — fails at read path (Database Design §1.6).
- Resident soft-delete — family/vehicles/invoices/payments must not vanish (Database Design §1.6).
- Two simultaneous guest-approval decisions — optimistic concurrency resolves to one status (Database Design §1.6).
- Poll with zero/one options — blocked atomically at creation (Database Design §1.6).
- Duplicate Razorpay webhook delivery — idempotency key prevents double-processing (RULES §7).
- Payment correction attempted outside the fixed transition set — rejected (PRD §4A.IX).
- Missing required env var at boot — app refuses to start (RULES §5).

**Checklist:**
- [ ] Every service function has ≥1 happy-path + ≥1 failure-path test.
- [ ] Every named edge case above has a dedicated test.
- [ ] Multi-tenant isolation test suite: cross-`society_id` access attempts on every module return the correct authorization error.
- [ ] Three-language UI smoke test (EN/HI/GU) across every Phase 5 screen.

**Developer Checklist:** [ ] CI runs the full unit + integration suite on every PR. [ ] No PR merges with a failing test.
**QA Checklist:** [ ] All Phase 7 edge cases independently verified by QA, not just by the implementing engineer. [ ] Accessibility pass on the Guest Approval Popup and all form inputs (Design.md §3 rules).
**Acceptance Criteria:** All tests pass in CI; the Traceability Matrix walkthrough finds zero gaps; QA sign-off recorded before Phase 8 begins.
**Ready For Next Phase:** Explicit team sign-off per the "NEXT" convention (RULES §5, §12).

--------------------------------------------------------

### Phase 8 — Deployment

**Objectives:** Ship the tested system to a production environment. Exact hosting provider, CI/CD tooling, and infrastructure-as-code approach are **not specified in the provided documentation** — this phase covers only what the source documents constrain.

**Environment Variables:** Every var from Phase 1's schema present in the production environment; app refuses to boot otherwise (RULES §5) — this is the deployment-time enforcement of the same Phase-1 rule.

**Production Build:** TypeScript compiled/strict-checked; no `// @ts-ignore` without a comment (RULES §4) — enforced as a build-time gate, not just a lint suggestion.

**Database Migration:** Phase 2's migrations applied to the production database in the same dependency order established there; rollback plan tested (mirrors the Phase 2 checklist item, now at production scale).

**Server Deployment:** Not specified in the provided documentation beyond the stack itself (Node.js + Express, PostgreSQL, Redis for BullMQ/session store).

**Monitoring:** Not specified in the provided documentation beyond the logging requirement below feeding into whatever monitoring stack the team chooses.

**Logging:** `pino` structured JSON logs in production, never `console.log` (RULES §4); errors logged with society ID, user ID, route context (RULES §6); sensitive values (`qr_token`, Razorpay identifiers) never logged in full (Database Design §10.2).

**Secrets:** Razorpay keys, DB credentials, etc. — env vars only, never committed, never in code (RULES §6, §9).

**Checklist:**
- [ ] Production env schema validated; boot-time check confirmed working in the real environment.
- [ ] Migrations applied in dependency order; rollback plan documented.
- [ ] `pino` output confirmed structured JSON in production, with no sensitive-value leakage.
- [ ] Razorpay keys and all third-party credentials confirmed as env-only, not in the repo.
- [ ] BullMQ workers deployed and confirmed processing queued jobs (notifications, WhatsApp/email, PDF generation) without blocking the API process.

**Acceptance Criteria:** The production system boots cleanly, migrations apply cleanly, no secret appears in the repo or in logs, and BullMQ jobs process successfully in the production environment.

--------------------------------------------------------

### Phase 9 — Final Release

**Objectives:** Confirm production-readiness and formally close the implementation roadmap.

**Smoke Testing:** Re-run the three end-to-end journeys (Web Flow §23) directly against production.

**Bug Fixes:** Any defect found in smoke testing is triaged and fixed before public release; scope discipline still applies — a bug fix is not license to add unrequested features (RULES §8).

**Production Validation:** Confirm multi-tenant isolation, payment flow (against Razorpay's real/live or verified sandbox mode per the team's Razorpay account setup), and the three-language UI, all in the production environment.

**Release Checklist:**
- [ ] All three role journeys pass in production.
- [ ] Payment flow validated against Razorpay's live/verified environment.
- [ ] Multi-tenant isolation spot-checked in production with two real society records.
- [ ] All three languages verified end-to-end in production.
- [ ] Monitoring/logging confirmed receiving production traffic data.
- [ ] Release notes reference this IPD's phase history for traceability.

**Acceptance Criteria:** Production system is live, stable, and every acceptance criterion from Phases 0–8 holds true under real production conditions.


---

## 5. Module Implementation Order (Summary)

| Order | Module | Depends On | Why (evidence) |
|---|---|---|---|
| 1 | `auth` | — | Every route needs role + `society_id` from an authenticated payload (RULES §4) |
| 2 | `society` | `auth` | Join requests need a target society (Backend Architecture §9) |
| 3 | `onboarding-requests` | `society` | Requests reference a society by name (PRD §4) |
| 4 | `user-management` | `onboarding-requests` | Approval is the transition granting dashboard access (RULES §5) |
| 5 | `notifications` | `user-management` | Recipient FK is a `society_members` row; consumed by modules 6–13 |
| 6 | `financial-ledger` | `user-management`, `notifications` | Auto-notifies residents on entry (PRD §4A.II) |
| 7 | `complaints` | `user-management` | No further module dependency |
| 8 | `notices-polls` | `user-management`, `notifications` | Pushes notifications on creation (TRD §15) |
| 9 | `chat` | `user-management` | Channels bootstrap on society creation |
| 10 | `family-management` | `user-management` | No further module dependency |
| 11 | `invoices` → `payments` → `dues` | `user-management`, `notifications` | `payments` FK → `invoices`; `dues` reads both (Database Design §4.9–§4.11) |
| 12 | `guest-management` → `activity-feed` | `user-management`, `notifications`, `realtime/` | Approval popup and activity log both stem from guest-management (Design.md) |
| 13 | `sos` + `emergency-directory` | `user-management`, `notifications`, `realtime/` | Realtime ping; directory has no dependency but is grouped for dashboard parity |

*(Vendor directory and staff attendance intentionally excluded — see Section 2, "Out of scope.")*

---

## 6. API Implementation Order

Follows the module order in Section 5. The 58-endpoint inventory (TRD §3) is implemented in this sequence; each row states the DB table(s) it needs (already migrated per Phase 2) and its auth requirement.

| Sequence | APIs | DB Tables | Auth |
|---|---|---|---|
| 1 | `POST /auth/login`, `POST /auth/select-role` | `users`, `society_members` | Login: none. Select-role: required |
| 2 | `POST /society`, `GET /society/:societyId` | `societies`, `society_members` | Required |
| 3 | `POST /onboarding/resident-request`, `POST /onboarding/guard-request`, `GET /onboarding/requests`, `POST /onboarding/approve`, `POST /onboarding/reject` | `society_members` | Required |
| 4 | `POST /users/invite`, `GET /users/members`, `POST /users/invite/:inviteId/revoke` | `invites`, `society_members`, `users` | Required |
| 5 | `GET /notifications`, `PATCH /notifications/:notificationId/read` | `notifications` | Required |
| 6 | `POST/GET/GET-one/PATCH/DELETE /finance/ledger[/:entryId]` | `financial_ledger_entries`, `attachments` | Required (Admin) |
| 7 | `POST /complaints`, `GET /complaints`, `GET /complaints/:complaintId`, `PATCH /complaints/:complaintId/status` | `complaints`, `complaint_status_history` | Required |
| 8 | `POST /notices`, `GET /notices`, `GET /notices/:noticeId`, `POST /notices/:noticeId/view`, `POST /notices/:noticeId/vote` | `notices`, `poll_options`, `poll_votes`, `notice_views`, `attachments` | Required |
| 9 | `GET /chat/channels`, `GET /chat/channels/:channelId/messages`, `POST /chat/channels/:channelId/messages` | `chat_channels`, `chat_messages` | Required |
| 10 | `POST /family/members`, `GET /family/members`, `PATCH /family/members/:memberId`, `DELETE /family/members/:memberId`, `POST /family/vehicles`, `GET /family/vehicles`, `PATCH /family/vehicles/:vehicleId`, `DELETE /family/vehicles/:vehicleId` | `family_members`, `vehicles` | Required |
| 11 | `POST /invoices`, `GET /invoices`, `GET /invoices/:invoiceId` | `invoices`, `invoice_line_items` | Required (Admin generate; Resident/Admin read) |
| 12 | `POST /payments/:invoiceId/pay`, `POST /payments/webhook`, `GET /payments/:paymentId`, `PATCH /payments/:paymentId/correct` | `payments`, `invoices`, `audit_logs` | Pay/Get/Correct: required. Webhook: signature-verified, not user-authenticated |
| 13 | `GET /dues/pending`, `GET /dues/completed` | `invoices`, `payments` | Required |
| 14 | `POST /guests/approval-requests`, `PATCH /guests/approval-requests/:requestId`, `POST /guests/pre-register`, `GET /guests/pre-register`, `POST /guests/scan` | `guest_approval_requests`, `guests`, `gate_activity_logs` | Required |
| 15 | `GET /activity` | `gate_activity_logs` | Required |
| 16 | `POST /sos`, `GET /sos`, `PATCH /sos/:alertId` | `sos_alerts` | Required |
| 17 | `GET /emergency-contacts` | `emergency_contacts` | Required |

**Why this exact API sequence, not a different one:** it mirrors Section 5's module order one-for-one, and within each module the CRUD order follows Create → Read (list) → Read (detail) → Update → Delete wherever the module has all five (e.g., ledger, complaints), since a Read endpoint's tests are more useful once a Create endpoint exists to produce fixture data — a standard, low-risk implementation convenience, not a documented rule.

---

## 7. Database Implementation Order

Reproduced from Phase 2 for cross-reference (full detail there):

**Tables:** `societies` → `users`/`society_members`/`invites` → `family_members`/`vehicles` → `attachments` → `financial_ledger_entries`/`invoices`/`invoice_line_items`/`payments` → `complaints`/`complaint_status_history` → `notices`/`poll_options`/`poll_votes`/`notice_views` → `chat_channels`/`chat_messages` → `guests`/`guest_approval_requests`/`gate_activity_logs` → `sos_alerts`/`emergency_contacts` → `notifications` → `audit_logs`.

**Relations:** All 1:N and self-referencing (`society_members.decided_by`) relations from Database Design §5, applied in the same table order.

**Constraints:** DB-level CHECKs applied per-table at migration time (Database Design §4/§9); service-layer-only constraints (poll ≥2 options, one-vote-per-poll, invoice line-item sum) implemented in Phase 4, flagged explicitly so no engineer assumes the DB already enforces them.

**Indexes:** Every `society_id` B-tree index created with its table; composite indexes from Database Design §12 created alongside their table, not retrofitted later.

**Foreign Keys:** Every FK from Database Design §5 applied at migration time in the dependency-respecting table order above (a table is never migrated before a table it FKs to).

**Transactions:** Not a schema-time concern — enforced in Phase 4's service layer per the multi-table-write list in TRD §11 (society + founding admin, approval + access grant, ledger + attachment, invoice + line items, payment correction + audit, guest response + activity log, QR scan + activity log).

---

## 8. Frontend Implementation Order

Reproduced from Phase 5's table (Section "Phase 5 — Frontend Implementation") for the "Frontend Development Order" deliverable this document's meta-instructions require as its own section: Login → Select Role → New Society Setup / Society Name Entry → Admin Pending Requests → three Dashboards → Financial Ledger → Complaints → Notices/Polls → Chat → Activity Feed → Invoices/Payments/Dues → Family Management → Guest Approval Popup → Pre-Register Guest/QR → Guard Guest Entry/Scanner → SOS → Emergency Directory → Notification Hub → Profile.

Each screen's Depends On / Required APIs / Navigation / Validation / Business Rules are fully detailed in Phase 5 above and in Web Flow §5 (the per-screen source table); this section is a pointer, not a duplicate, to avoid drift between two copies of the same ordering.

---

## 9. Traceability Matrix (Reproduced for This IPD's Use)

*Reproduced verbatim from TRD §20 / Web Flow §24 — every requirement traced to its API(s), database table(s), business rule(s), and constraint(s). This IPD does not alter this matrix; it uses it as the Phase 4/7 acceptance-walkthrough artifact (see Phase 4's overall Acceptance Criteria and Phase 7's UAT description).*

| Requirement (PRD/RULES) | API(s) | Database Table(s) | Business Rule(s) | Constraint(s) |
|---|---|---|---|---|
| 3 roles, 3 dashboards (PRD §4) | Select Role, Create Society, onboarding-requests APIs | `society_members`, `societies` | Role determines dashboard/features | `role` ENUM check |
| Admin invites/approves users (PRD §4A.I) | Invite User, Approve/Reject Request | `invites`, `society_members` | Approval creates dashboard access (transaction) | Composite UNIQUE on `society_members` |
| Financial ledger, admin-only, notifies residents (PRD §4A.II) | Ledger CRUD | `financial_ledger_entries`, `attachments`, `notifications` | Admin-only CRUD; auto-notify on new entry | `amount > 0` CHECK |
| Complaint management (PRD §4A.III, §4-Resident.VI) | Raise/List/Get/Update Status Complaint | `complaints`, `complaint_status_history` | Only admin changes status; immutable history | FK CASCADE `complaint_id` |
| Notices & polls (PRD §4A.IV) | Create/List/Get/View/Vote Notice | `notices`, `poll_options`, `poll_votes`, `notice_views`, `attachments` | ≥2 poll options (service-layer); one vote per resident (service-layer) | `kind`/`poll_closes_at` CHECK |
| Community + admin-broadcast chat (PRD §4A.V) | List Channels, Get/Send Messages | `chat_channels`, `chat_messages` | Broadcast channel = admin-only sender | Composite UNIQUE `(society_id, channel_type)` |
| Visitor entry/exit activity feed (PRD §4A.VI) | List Activity Feed | `gate_activity_logs` | Guard logs, admin/resident view | `(society_id, occurred_at)` index |
| Invoice generation, split bills (PRD §4A.VII) | Generate/List/Get Invoice | `invoices`, `invoice_line_items` | Line-item sum = total (service/trigger) | UNIQUE `(society_member_id, billing_period)` (flagged unresolved for ad-hoc) |
| SOS + emergency directory (PRD §4A.VIII, §4-Resident.IV, §4-Guard.V/VI) | Trigger/List/Resolve SOS, List Emergency Contacts | `sos_alerts`, `emergency_contacts` | Never hard-deleted | `(society_id, status)` index |
| Payment edit/correction (PRD §4A.IX) | Edit/Correct Payment | `payments`, `invoices`, `audit_logs` | Fixed transition set; immutable original; audit record; receipt/dues sync | UNIQUE `razorpay_order_id`/`idempotency_key` |
| Notification hub (PRD §4-Resident.I, §4-Guard.I) | List/Mark Read Notification | `notifications` | Deep-link on tap | `(society_member_id, read_at, created_at)` index |
| Payment portal + receipt (PRD §4-Resident.II) | Create Payment Order, Webhook, Get Payment | `payments`, `invoices` | Razorpay-only, no raw card data | Idempotency key UNIQUE |
| Family/vehicle management (PRD §4-Resident.III) | Family/Vehicle CRUD APIs | `family_members`, `vehicles` | Resident-owned, guard plate lookup | `age` CHECK 0–120 |
| Dues tracking (PRD §4-Resident.V) | List Pending/Completed Dues | `invoices`, `payments` | Pending vs. completed split | `(society_id, status)` index |
| Guest approval popup (PRD §4-Resident.VII; Design.md) | Guard Log Guest Arrival, Resident Respond | `guest_approval_requests`, `gate_activity_logs` | Role-verified resident only; one-decision rule; 5-min duplicate cache; optimistic concurrency | `version` column, CHECK on `gate_activity_logs` |
| Pre-registered guest QR (PRD §4-Resident.VIII) | Pre-Register Guest, Scan Guest QR | `guests`, `gate_activity_logs` | Single-use, time-boxed, signed token | UNIQUE `qr_token`; CHECK `valid_until > valid_from` |
| Guard guest logging + directory (PRD §4-Guard.II/III) | Guard Log Guest Arrival, List Activity Feed | `guest_approval_requests`, `gate_activity_logs` | Triggers resident notification | `(society_id, occurred_at)` index |
| Guard QR scanner (PRD §4-Guard.IV) | Scan Guest QR | `guests`, `gate_activity_logs` | Expiry checked at read path | UNIQUE `qr_token` |
| Multi-tenant isolation (RULES §5) | All APIs | All 26 tables | `society_id` on every business table, enforced every query | B-tree index on `society_id` everywhere |
| Async work never blocks response (RULES §5) | Finance, Notices, Payments, Guest-management APIs | — | Notifications/receipts/PDF/WhatsApp/email via BullMQ | — |
| Central error handling (RULES §7) | All APIs | — | Typed error classes → uniform JSON error shape | `{ error: { code, message } }` |
| DPDP compliance (RULES §9) | Family/vehicle, guest-management APIs | `family_members`, `vehicles`, `guests` | Retention window for guest/visitor data (unresolved — see Section 15) | — |
| Three-language support (PRD §4, RULES §10) | All UI-facing endpoints | — | EN/HI/GU string catalogs, no hardcoded strings | — |
| Senior-citizen-friendly, minimal dashboards (PRD §4) | Dashboard-serving endpoints | — | Role-specific, non-branching dashboard components | — |


---

## 10. Risk Analysis

*Only risks explicitly flagged in the source documents — no speculative risk categories added.*

| Risk | Source | Phase It Threatens | Mitigation Called For by the Documents |
|---|---|---|---|
| Auth mechanism left unresolved into Phase 3 | Backend Architecture Appendix #1; RULES §4 | Phase 3 | Resolve in Phase 0 (Section 4, Phase 0 Deliverables) |
| Login credential mechanism (password vs. OTP) unresolved, `password_hash` nullability ambiguous | Database Design §4.2, §14.6 | Phase 2 (migration), Phase 3 | Resolve in Phase 0 before Phase 2 migrations |
| Realtime library unresolved | Backend Architecture Appendix #2 | Phase 4.9, 4.10, Phase 6 | Resolve in Phase 0 |
| PDF library unresolved | Backend Architecture Appendix #3 | Phase 4.8 | Resolve in Phase 0 |
| `invoices` monthly UNIQUE constraint may conflict with ad-hoc "specific user" invoices | Database Design §4.9, §14.5; TRD §19 Q9 | Phase 4.8 | Resolve in Phase 0 before invoice-generation logic is written |
| Polymorphic `attachments.owner_id` has no DB-level referential integrity | Database Design §4.7, §15 | Phase 2, Phase 4 (any module using attachments) | Service-layer check + periodic orphan-sweep job (Database Design §7, §15 recommendation) |
| `poll_votes` one-vote-per-poll not enforceable at DB level with current schema | Database Design §4.16, §7 | Phase 4.5 | Service-layer enforcement mandatory; recommended denormalized `notice_id` column (Phase 0 decision) closes the gap |
| `vehicles` plate-number cross-table uniqueness not enforceable without denormalized `society_id` | Database Design §4.6, §7 | Phase 4.7 | Same — Phase 0 decision on the denormalized column |
| Guest/visitor data retention window undefined (DPDP) | RULES §9; Database Design §1.5, §14.3 | Phase 2 (schema), ongoing compliance | Resolve in Phase 0; a 90-day figure is proposed only as a placeholder, not a decision |
| Payment correction logic is the highest financial-risk code path in the app | RULES §7 (dedicated payment error-handling subsection); RULES §8 (mandatory human line-by-line review) | Phase 4.8 | Line-by-line human review before merge; explicit idempotency/webhook-signature handling |
| Two simultaneous guest-approval decisions could produce inconsistent state without optimistic concurrency | Database Design §1.6, §4.21 | Phase 4.9 | `version` column enforced at the service layer, tested explicitly in Phase 7 |
| Postgres RLS recommended but not mandated — service-layer-only RBAC is a single point of failure if a service method forgets a `society_id` filter | Database Design §10.1 | All of Phase 4, ongoing | Flagged for a team decision (not resolved by this IPD); Phase 7's multi-tenant isolation test suite is the compensating control if RLS is not adopted |
| BullMQ job failures (WhatsApp/email/PDF/notification) could silently vanish without a dead-letter log | RULES §7 | Phase 4, Phase 8 | Dead-letter/failure log mandatory per RULES §7; checked in Phase 4 QA checklist |
| Vendor directory / staff attendance scope creep — no feature detail exists, but they're listed as "known gaps" and could tempt AI-assisted scope expansion | RULES §8, §11; Backend Architecture §2.18 | Any phase | Explicitly out of scope for this entire roadmap (Section 2); any future work needs its own PRD/design pass first |

---

## 11. Dependency Analysis

**Cross-phase dependency rule:** No phase begins until its prerequisite phase's Acceptance Criteria are met and an explicit "NEXT" sign-off is recorded (RULES §5, §12).

**Cross-module dependency rule (within Phase 4):** A module is only started once every module in its "Depends On" column (Section 5) has passed its own Completion Checklist — this is stricter than "started," it requires **completion**, because several modules (e.g., `financial-ledger`, `notices-polls`, `guest-management`, `sos`) call the shared notification-creation path built in module 5 (`notifications`), and a half-built notifications module would produce silently-lost notifications rather than a visible failure.

**External dependency rule:** Razorpay, the S3-compatible bucket, WhatsApp Business API/provider, and the transactional email provider (Backend Architecture §4) must have working credentials and a verified sandbox/test mode available before Phase 4.8 (`invoices`/`payments`/`dues`) and Phase 4.3/4.5 (attachment uploads) begin — these are infrastructure dependencies the source documents name but do not provide exact environment-variable names for (Backend Architecture §5), so provisioning them is a Phase 0/1 action item even though the variable-naming itself is undocumented.

**Technology-choice dependency rule:** The four Phase 0 either/or decisions (auth, credentials, realtime, PDF) each gate a specific downstream phase as mapped in the Risk table above — none of Phase 3, 4.8, 4.9, or 4.10 can begin cleanly without its corresponding Phase 0 decision closed.

---

## 12. Testing Plan (Cross-Reference)

Covered in full in Phase 7 above. Summary for this section's completeness per the required Final Output list: Unit (vitest/jest, happy+failure path per service function — RULES §4) → Integration (supertest at route level, transaction rollback tests per TRD §11) → System (three end-to-end journeys, Web Flow §23) → UAT (Traceability Matrix walkthrough, Section 9 of this IPD) → named Edge Cases (Phase 7 list, drawn from Database Design §1.6 and RULES §7).

---

## 13. Deployment Plan (Cross-Reference)

Covered in full in Phase 8 above. Summary: environment variables validated at boot (RULES §5) → production build (TypeScript strict) → database migration (Phase 2 order, at production scale) → server deployment (stack per RULES §4; hosting/orchestration details not specified in the provided documentation) → monitoring (not specified beyond the logging requirement) → structured `pino` logging with sensitive-value redaction (Database Design §10.2).

---

## 14. Acceptance Criteria, Developer/QA/Release Checklists (Consolidated)

Every phase above (Section 4) carries its own Checklist and Acceptance Criteria inline; this section is the single consolidated pointer required by the "Final Output" specification, to avoid a second, potentially drifting copy:

- **Developer Checklists:** Phase 1 (setup), Phase 2 (schema), Phase 3 (auth), Phase 4 (per-module-group + overall), Phase 5 (frontend), Phase 7 (testing), Phase 8 (deployment).
- **QA Checklists:** Phase 4 (overall QA), Phase 6 (integration), Phase 7 (QA-specific edge-case verification).
- **Acceptance Criteria:** Stated per-phase and per-module-group throughout Section 4; the master cross-phase acceptance instrument is the Traceability Matrix in Section 9, which must show zero gaps before Phase 9's Final Release Checklist is signed off.
- **Final Release Checklist:** Phase 9 above (production journeys, payment validation, tenant isolation, three-language verification, monitoring confirmation).

---

## 15. Pre-Implementation Decisions Register (Must Be Closed Before/During Phase 0)

*This register does not resolve any item — per RULES §8, decisions are the product owner's, not this document's. Every row is carried forward verbatim from its source document's own open-question section.*

| # | Open Item | Source | Blocks |
|---|---|---|---|
| 1 | JWT (access+refresh) vs. session+Redis | RULES §4; TRD §19 Q1 | Phase 3 |
| 2 | Password-based vs. OTP-only login | Database Design §4.2, §14.6; TRD §19 Q2 | Phase 2, Phase 3 |
| 3 | Socket.IO vs. native `ws` | RULES §4; TRD §19 Q3 | Phase 4.9, 4.10, Phase 6 |
| 4 | `pdfkit` vs. `puppeteer` | RULES §4; TRD §19 Q4 | Phase 4.8 |
| 5 | Can one user hold membership in more than one society? | Database Design §1.5, §14.6; TRD §19 Q5 | Phase 2 (`society_members` composite key) |
| 6 | Can a resident hold more than one unit in the same society? | Database Design §1.5, §14.7; TRD §19 Q6 | Phase 2 |
| 7 | DPDP-compliant retention window for guest/visitor data — is the proposed 90-day placeholder acceptable? | RULES §9; Database Design §1.5, §14.3; TRD §19 Q7 | Phase 2 (retention job design), ongoing compliance |
| 8 | Who can delete a complaint, notice, or ledger entry — is deletion ever hard, not just soft? | Database Design §1.5, §14.1; TRD §19 Q8 | Phase 4.3, 4.4, 4.5 |
| 9 | How does an ad-hoc "specific user" invoice coexist with the monthly `(society_member_id, billing_period)` UNIQUE constraint? | Database Design §14.5; TRD §19 Q9 | Phase 4.8 |
| 10 | Should the recommended denormalized columns (`vehicles.society_id`, `poll_votes.notice_id`) be added before Phase 1 migrations? | Database Design §14; TRD §19 Q10 | Phase 2 |
| 11 | Actual file upload limits/allowed types for attachments | TRD §16, §19 Q11 | Phase 4.3, 4.5 |
| 12 | Uniform success-response envelope shape (only the error shape is specified) | TRD §18.2, §19 Q12 | Phase 3 onward (every API response) |
| 13 | Are vendor directory and staff attendance planned for a future phase? | RULES §11; TRD §19 Q13 | Out of scope for this roadmap unless/until answered |
| 14 | Exact environment variable names | Backend Architecture §5; TRD §18.1 | Phase 1 |
| 15 | Exact HTTP status code mapping per typed error class | TRD §12, §18.16 | Phase 3 |
| 16 | Rate limiting requirements | TRD §18.13 | Phase 3 onward |
| 17 | Search/sort/filter query-param contract for list APIs | TRD §18.14 | Phase 4 (any list endpoint) |
| 18 | Required HTTP headers (auth token header name, API version header) | TRD §18.15 | Phase 3 |
| 19 | Does a complaint status change notify the raising resident? | Web Flow §22 | Phase 4.4 (do not implement a notification here unless answered "yes") |
| 20 | Does invoice generation itself notify residents (as distinct from payment correction, which explicitly does)? | Web Flow §6 | Phase 4.8 (do not implement unless answered "yes") |

**Handling rule for this register:** any engineer who encounters one of these twenty items during implementation must **stop and flag it**, not silently pick an answer — this is the direct carry-forward of RULES §8's "Don't invent features not in the PRD. If something seems missing or unclear, ask/flag it rather than silently adding scope."

---

## 16. Boundaries for AI-Assisted Development (Carried Forward Verbatim, RULES §8)

Applies to every phase of this roadmap without exception:
- Don't invent features not in the PRD — flag, don't silently add scope.
- Don't change the schema, auth model, or tenancy design without explicit confirmation.
- Don't skip ahead in the phase plan, even if scaffolding future phases looks convenient mid-file.
- Don't auto-install new libraries/dependencies outside RULES §4's stack without flagging them first.
- Don't generate placeholder/fake data that looks production-real.
- Always show the diff/plan before large refactors — no silent rewrites of working modules.
- Payment and auth code must be reviewed line-by-line by a human, not merged on AI output alone.
- AI should ask before deleting or overwriting existing files/migrations — additive changes are default.

---

## 17. Closing Statement

This Implementation Plan Document sequences, phases, and cross-references every feature, screen, table, API, constraint, and business rule already fully specified across the eight source documents. It introduces no new feature, screen, API, table, workflow, role, permission, or technology. Every phase's Definition of Done routes back to the Traceability Matrix (Section 9) and the Pre-Implementation Decisions Register (Section 15), so that a development team can execute this roadmap without needing to guess at scope — and so that every open question the source documents already surfaced is answered by the product owner exactly once, in Phase 0, rather than being re-litigated ad hoc inside a later sprint.

*End of Implementation Plan Document.*
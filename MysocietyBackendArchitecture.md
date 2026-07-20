# MySociety — Backend Architecture Document

*Derived strictly from the four provided source files: `PRD.md`, `RULES.md`, `Design.md`, and the Backend Architecture Analysis Prompt. Where the files do not specify something, this document states "Not specified in the provided files" rather than inventing it.*

---

## 1. Backend Folder Structure

```
src/
├── config/
├── db/
├── modules/
├── middleware/
├── jobs/
├── realtime/
├── errors/
├── locales/
├── lib/
├── app.ts
└── server.ts
tests/
```

| Folder | Purpose | Responsibility | What Goes Inside | Why It Exists |
|---|---|---|---|---|
| `config/` | Centralize configuration | Load and validate environment variables via Zod before boot; hold DB/Redis/i18n config objects | Zod env schema, DB connection config, Redis config, i18n init config | RULES.md: "Env management: `dotenv` + a Zod-validated env schema at boot… App should refuse to start if a required env var is missing" |
| `db/` | Own the database schema | Drizzle ORM schema definitions, migrations, and the tenant (`society_id`) column convention | Drizzle table schemas, migration files, seed scripts | RULES.md: "Design every table with a `society_id` (tenant) column and enforce it in every query" and "ORM: Drizzle ORM… raw SQL only for migrations or proven perf cases" |
| `modules/` | Own business/domain logic, one folder per feature area | Each module holds its own route, validation, controller/service files scoped to that domain | See Section 2 | RULES.md: "Keep controllers/routes thin… Business logic belongs in services, not route handlers" and the explicit instruction against one shared dashboard component that branches on role — implying role/feature-scoped module boundaries |
| `middleware/` | Cross-cutting request handling | Auth (JWT/session + role + society-ID check), request validation wiring, central error handler | Auth middleware, error-handling middleware, async-handler wrapper | RULES.md: "role (admin/resident/guard) + society ID must be in every auth payload"; "Central error-handling middleware in Express — all thrown errors funnel through it" |
| `jobs/` | Own all asynchronous/background work | Queue definitions and workers for anything that must not block the HTTP response | BullMQ queues/workers for notifications, WhatsApp/email sends, invoice/receipt PDF generation | RULES.md: "Push all notifications, receipts, PDF generation, and WhatsApp/email sends through BullMQ — the HTTP response should never wait on these" |
| `realtime/` | Own live/socket communication | Socket.IO (or `ws`) event handlers | Guest-approval popup events, live activity feed events, chat events, SOS pings | Design.md: guest popup is "guard notified in real-time"; RULES.md: "Realtime: Socket.IO (or native `ws`) — For guest-approval popups, live activity feed, chat, SOS pings" |
| `errors/` | Own typed error vocabulary | Define the fixed set of error classes the central middleware maps to HTTP codes | `NotFoundError`, `ValidationError`, `UnauthorizedError`, `ConflictError` | RULES.md: "Use a small set of typed error classes… that the middleware maps to consistent HTTP status codes and a uniform JSON error shape" |
| `locales/` | Own translated strings | i18next string catalogs | English, Hindi, Gujarati translation files | PRD.md: "three language options primarily English, Hindi, and Gujarati"; RULES.md: "i18n: `i18next`… English/Hindi/Gujarati string catalogs from day one — no hardcoded UI strings" |
| `lib/` | Shared, cross-module utilities | Wrap third-party SDKs and helpers used by more than one module | Razorpay client wrapper, S3 client wrapper, QR sign/verify helper, PDF generation helper (`pdfkit`/`puppeteer`), `pino` logger instance | RULES.md Section 4 tech stack table (payments, storage, QR, PDF, logging) |
| `tests/` | Own automated tests | Happy-path + failure-path test per service/route | `vitest`/`jest` + `supertest` test files | RULES.md: "Testing: `vitest` or `jest` + `supertest` — Every service function and route needs at least a happy-path + one failure-path test" |

**Note:** RULES.md's documented request flow is `route → validate → service → respond` (Section 5). A distinct "repository" or "data-access" layer name is **not specified in the provided files**; database access via Drizzle ORM is treated in this document as owned inside the `service` layer of each module (see Section 6).

---

## 2. Module Structure

Only modules whose features are explicitly named in `PRD.md` / `RULES.md` are listed.

### 2.1 `auth`
- **Internal structure:** `auth.routes.ts`, `auth.controller.ts`, `auth.service.ts`, `auth.validation.ts`, `auth.types.ts`
- **Responsibilities:** Login; post-login role selection ("After login, every user picks a role" — RULES.md Section 2)
- **Related routes:** `/auth/login`, `/auth/select-role`
- **Related controllers/services:** Issue JWT/session containing role + society ID
- **Related validations:** Login payload (Zod)
- **Related DB entities:** User (credentials/role fields — exact schema not specified in the provided files)

### 2.2 `society` (Onboarding — Admin/Secretary)
- **Internal structure:** `society.routes.ts`, `society.controller.ts`, `society.service.ts`, `society.validation.ts`
- **Responsibilities:** New-society setup — address, structure, etc. — generating society settings (PRD.md Section 4A)
- **Related DB entities:** Society/tenant entity, scoped by `society_id`

### 2.3 `onboarding-requests` (Resident / Guard join flow)
- **Internal structure:** `onboarding-requests.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:** Resident enters society name → request sent to admin/secretary → on approval, enters dashboard; Guard enters society name → request sent to admin/secretary (PRD.md Section 4, RULES.md Section 2)
- **Related routes:** `/onboarding/resident-request`, `/onboarding/guard-request`, `/onboarding/approve`
- **Related DB entities:** Join-request entity (resident/guard, status, society reference)

### 2.4 `user-management` (Admin/Secretary)
- **Internal structure:** `user-management.routes.ts`, `.controller.ts`, `.service.ts`
- **Responsibilities:** Invite new users / accept resident join requests (PRD.md Section 4A.I)

### 2.5 `financial-ledger` (Admin/Secretary)
- **Internal structure:** `financial-ledger.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:** View/edit society financial accounts (admin/secretary only); add income/expense entries with description or receipt; notify residents of every new entry (PRD.md Section 4A.II)
- **Related jobs:** Resident-notification job on new entry (via BullMQ)

### 2.6 `complaints`
- **Internal structure:** `complaints.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:** Admin/secretary views all complaints (open/in-progress/solved); resident views society complaints and raises new ones (PRD.md Sections 4A.III, 4-Resident.VI)

### 2.7 `notices-polls`
- **Internal structure:** `notices-polls.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:** Create notices/polls with document attachment or description; view activity/results and history; push to resident app (PRD.md Section 4A.IV)
- **Related jobs:** Push-notification job to residents

### 2.8 `chat` (Community)
- **Internal structure:** `chat.routes.ts`, `.controller.ts`, `.service.ts`
- **Responsibilities:** All-member community chat; separate admin-only broadcast channel that all other members join (read-only for non-admins) (PRD.md Section 4A.V, RULES.md Section 3)
- **Related realtime:** Socket.IO chat events

### 2.9 `activity-feed`
- **Internal structure:** `activity-feed.routes.ts`, `.controller.ts`, `.service.ts`
- **Responsibilities:** New activities visible — visitor entry, exit, etc. (PRD.md Section 4A.VI); guard's daily directory/activity page (PRD.md Section 4-Guard.III)
- **Related realtime:** Live activity feed events

### 2.10 `invoices`
- **Internal structure:** `invoices.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:** Generate invoices for all members or a specific user; split maintenance bills (PRD.md Section 4A.VII)
- **Related jobs:** PDF generation job (invoice)

### 2.11 `sos`
- **Internal structure:** `sos.routes.ts`, `.controller.ts`, `.service.ts`
- **Responsibilities:** SOS alert trigger (resident/guard); security directory of local emergency services (PRD.md Sections 4A.VIII, 4-Resident.IV, 4-Guard.V/VI)
- **Related realtime:** SOS ping events

### 2.12 `payments` (Resident portal + Admin edit/correction)
- **Internal structure:** `payments.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:**
  - Resident: pay pending bills via payment portal; receive receipt (downloadable, WhatsApp/email) (PRD.md Section 4-Resident.II)
  - Admin/Secretary: edit/correct payments with role-based authorization; allowed transitions `pending→paid`, `paid→corrected`, `corrected→paid`; original transaction immutable; every edit creates an audit record (actor, timestamp, reason); residents notified via in-app + email; corrected amounts sync receipt/dues/completed-dues; prior receipt marked deprecated with a replacement receipt generated and shared via email/WhatsApp (PRD.md Section 4A.IX)
- **Related jobs:** Receipt generation (PDF), WhatsApp/email send, notification job
- **Related DB entities:** Payment/transaction records, audit records, receipts, dues

### 2.13 `dues`
- **Internal structure:** `dues.routes.ts`, `.controller.ts`, `.service.ts`
- **Responsibilities:** Resident views pending vs. completed dues (PRD.md Section 4-Resident.V); dues sync on corrected payments (PRD.md Section 4A.IX)

### 2.14 `family-management`
- **Internal structure:** `family.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:** Resident adds details about family members and their vehicles (PRD.md Section 4-Resident.III)

### 2.15 `guest-management`
- **Internal structure:** `guest.routes.ts`, `.controller.ts`, `.service.ts`, `.validation.ts`
- **Responsibilities:**
  - Guard logs new guest arrival + destination → triggers resident notification/approval popup → on allow, guest added to directory (PRD.md Section 4-Guard.II, Design.md "Pop for Guest Approval")
  - Resident accept/reject popup; guard notified immediately either way (PRD.md Section 4-Resident.VII)
  - Resident pre-registers an upcoming guest → app generates a QR code (valid until a resident-defined expiry tied to stay duration) shareable with the guest (PRD.md Section 4-Resident.VIII)
  - Guard scans the guest's QR code; if valid, guest is entered (PRD.md Section 4-Guard.IV)
- **Related realtime:** Guest-approval popup socket events (Design.md real-time notification requirement)
- **Related jobs:** QR generation is described as immediate/synchronous in the PRD; no async requirement stated for it specifically, though notification dispatch on approval/rejection should route through the notification job per RULES.md Section 5
- **Related DB entities:** Guest-request entity, pre-registered-guest/QR entity (signed/short-lived token per RULES.md Section 4: "QR payload should be a signed/short-lived token, not raw guest data")

### 2.16 `notifications`
- **Internal structure:** `notifications.routes.ts`, `.controller.ts`, `.service.ts`
- **Responsibilities:** Notification hub for resident and guard (role-specific); tapping a notification deep-links to the relevant page (PRD.md Sections 4-Resident.I, 4-Guard.I)

### 2.17 `emergency-directory`
- **Internal structure:** `emergency-directory.routes.ts`, `.controller.ts`, `.service.ts`
- **Responsibilities:** Nearest emergency services directory, referenced by admin/secretary, resident, and guard (PRD.md Sections 4A.VIII, 4-Resident.IV, 4-Guard.VI)

### 2.18 Modules referenced only as future/UI gaps (not specified as backend feature scope)
RULES.md Section 11 ("Known Gaps to Track") lists screens still to be designed, including **vendor directory** and **staff attendance**. These two are **not described anywhere in `PRD.md`'s feature list** — they appear only in the gap-tracking list, with no fields, flows, or roles defined. Per the file conflict-reporting rule: **this is a scope gap, not a conflict**, and no module structure can be derived for them beyond "Not specified in the provided files."

---

## 3. Complete NPM Packages

| Package Name | Dependency Type | Why It Is Needed | Which Module Uses It |
|---|---|---|---|
| `typescript` | Dev Dependency | Strict-mode TypeScript across the codebase (RULES.md Section 4) | All modules |
| `express` | Dependency | HTTP server / routing framework (RULES.md Section 4) | All modules |
| `drizzle-orm` | Dependency | ORM / query builder for PostgreSQL (RULES.md Section 4) | All modules with DB access |
| `zod` | Dependency | Request body/query/param validation before service logic; env-schema validation at boot (RULES.md Sections 4 & 5) | All modules, `config/` |
| `redis` (or a Redis client — exact package name not specified) | Dependency | Backing store for BullMQ and/or session store | `jobs/`, `auth` (if session-based) |
| `bullmq` | Dependency | Queue/worker for async notification, email/WhatsApp, PDF generation (RULES.md Section 4) | `jobs/`, `notices-polls`, `payments`, `invoices`, `guest-management` |
| `jsonwebtoken` (if JWT chosen) | Dependency | JWT-based auth carrying role + society ID | `auth`, `middleware/` |
| `express-session` (if session-based chosen instead of JWT) | Dependency | Session-based auth via Redis store | `auth`, `middleware/` |
| Razorpay SDK (exact package name not specified) | Dependency | Hosted checkout/order flow — never touch raw card data (RULES.md Section 4) | `payments` |
| `socket.io` (or `ws`) | Dependency | Realtime guest-approval popups, live activity feed, chat, SOS pings (RULES.md Section 4) | `realtime/`, `guest-management`, `activity-feed`, `chat`, `sos` |
| S3-compatible storage SDK (exact package name not specified — e.g., AWS SDK) | Dependency | Storing uploaded receipts/documents, not on local disk (RULES.md Section 4) | `financial-ledger`, `payments`, `notices-polls` |
| `pdfkit` **or** `puppeteer` (headless) | Dependency | Invoice/receipt PDF generation (RULES.md Section 4) | `invoices`, `payments` |
| `qrcode` | Dependency | Generate QR codes server-side (RULES.md Section 4) | `guest-management` |
| `html5-qrcode` (if web client) | Dependency | Client-side QR scanning (RULES.md Section 4 — client-side, listed for completeness) | `guest-management` (guard scan flow) |
| WhatsApp Business API SDK or provider (Gupshup/Twilio — exact package not specified) | Dependency | Sending receipts/notices/QR via WhatsApp | `payments`, `notices-polls`, `guest-management`, `jobs/` |
| `nodemailer` **or** a transactional email provider SDK (Resend/SendGrid) | Dependency | Sending receipts/notifications via email | `payments`, `notices-polls`, `jobs/` |
| `pino` | Dependency | Structured JSON logging in production (RULES.md Sections 4 & 7) | All modules, `errors/`, `middleware/` |
| `vitest` **or** `jest` | Dev Dependency | Test runner — happy-path + failure-path tests (RULES.md Section 4) | `tests/`, all modules |
| `supertest` | Dev Dependency | HTTP-level route testing | `tests/`, all modules |
| `dotenv` | Dependency | Load `.env` variables | `config/` |
| `i18next` (or equivalent — exact alternative not specified) | Dependency | English/Hindi/Gujarati string catalogs (RULES.md Sections 4 & 10) | `locales/`, all UI-facing modules |
| `express-async-handler` (or an equivalent async-wrapping helper — exact package not specified beyond "a helper like") | Dependency | Ensures rejected promises in async route handlers are always caught (RULES.md Section 7) | `middleware/` |

**Note:** Several rows above have "exact package name not specified" because `RULES.md` names the *category/choice* (e.g., "Razorpay SDK," "an S3-compatible bucket," "a Redis client") without pinning an exact npm package string; this document does not invent a specific package name where the file only names the vendor/service.

---

## 4. Third-Party Services / APIs

| Service/API Name | Purpose | Where It Is Used | Required Environment Variables |
|---|---|---|---|
| Razorpay | Payment processing via hosted checkout/order flow; no raw card data touches the app | `payments` module | Not specified in the provided files (RULES.md names the service but no specific env var names) |
| S3-compatible bucket (e.g., AWS S3, Cloudflare R2 — either named as an example) | Storage for uploaded receipts/documents (never local disk in production) | `financial-ledger`, `payments`, `notices-polls` | Not specified in the provided files |
| WhatsApp Business API (or a provider like Gupshup/Twilio) | Sending receipts, QR codes, and notices via WhatsApp | `payments`, `notices-polls`, `guest-management` | Not specified in the provided files |
| Transactional email provider (Resend/SendGrid) or `nodemailer`-based SMTP | Sending receipts and notifications via email | `payments`, `notices-polls` | Not specified in the provided files |

---

## 5. Environment Variables

`RULES.md` establishes the *principle* — "Env management: `dotenv` + a Zod-validated env schema at boot… App should refuse to start if a required env var is missing" — but **does not list any specific variable names**.

**Not specified in the provided files.**

---

## 6. Backend Flow

`RULES.md` Section 5 states the flow explicitly as:

```
route → validate → service → respond
```

Expanded with the other layers explicitly named elsewhere in the files (central error middleware in Section 7; tenant/auth enforcement in Sections 2, 4, 5):

```
Client
  ↓
Route (Express route/controller — kept thin)
  ↓
Auth/Tenant Middleware (verifies JWT/session; role + society ID from auth payload; enforces society_id scoping)
  ↓
Validation (Zod schema on body/query/params)
  ↓
Service (business logic; database transactions for any multi-table write)
  ↓
Database (PostgreSQL via Drizzle ORM, every query scoped by society_id)
  ↓
Response (uniform success shape not specified in the provided files; error shape is { error: { code, message } })
```

Async side effects (notifications, receipts, PDF generation, WhatsApp/email sends) are explicitly required to be **queued via BullMQ rather than awaited in this flow**: "the HTTP response should never wait on these" (RULES.md Section 5).

Errors at any layer are funneled to the **central error-handling middleware** (RULES.md Section 7), which maps typed error classes to HTTP status codes and the uniform JSON error shape, logging full details via `pino` server-side only.

A distinct "Repository" layer (as shown in the analysis-prompt's example flow) is **not specified in the provided files** — RULES.md's own flow diagram stops at `service → respond` with the database interaction implied inside the service layer via Drizzle.

---

## 7. Folder Responsibilities

| Folder | Responsibility | Ownership | Belongs Inside | Should Never Be Placed Inside |
|---|---|---|---|---|
| `modules/*/routes` | Wire HTTP paths to controllers | Module owner | Route definitions only | Business logic, DB queries (RULES.md: "Keep controllers/routes thin") |
| `modules/*/service` | Business logic and DB access | Module owner | Domain logic, transactions, Drizzle queries | Route/HTTP-specific code |
| `modules/*/validation` | Input shape enforcement | Module owner | Zod schemas | Business logic |
| `middleware/` | Cross-cutting concerns | Platform/shared | Auth check, error handler, async wrapper | Domain-specific business logic |
| `jobs/` | Async work | Platform/shared | BullMQ queue + worker definitions | Synchronous request-path code (RULES.md: "Don't block the event loop with synchronous heavy work") |
| `db/` | Schema and migrations | Platform/shared | Drizzle schema, migrations | Business logic, ad hoc raw SQL outside migrations/proven perf cases |
| `errors/` | Typed error vocabulary | Platform/shared | The fixed error classes | Route- or module-specific one-off error types |
| `locales/` | Translated UI strings | Platform/shared | `en`, `hi`, `gu` catalogs | Hardcoded English strings in components (explicitly disallowed, RULES.md Section 6) |
| `lib/` | Shared SDK wrappers/utilities | Platform/shared | Razorpay/S3/QR/PDF/logger wrappers | Module-specific business rules |

---

## 8. Naming Conventions

`RULES.md` and `Design.md` do not define an explicit naming-convention style guide (e.g., camelCase vs. kebab-case for files, PascalCase for classes). The only conventions that can be derived are structural, not lexical:

- **Folders:** One folder per module/domain (Section 2), named after the feature (e.g., `payments`, `guest-management`) — inferred from the modular, non-branching-dashboard requirement (RULES.md Section 6: "Don't build a single shared dashboard component that branches heavily on role").
- **Error classes:** Named for the condition they represent — `NotFoundError`, `ValidationError`, `UnauthorizedError`, `ConflictError` (RULES.md Section 7, verbatim).
- **Commit messages:** "Meaningful," scoped to one phase/feature (RULES.md Section 5) — no specific message-format convention given.
- **Files, Controllers, Services, Repositories, Routes, Validators, DTOs, Schemas, Constants, Types:** **Not specified in the provided files.**

---

## 9. Dependency Mapping

The files describe feature relationships but do not provide an explicit module dependency graph. The following dependencies are those that can be directly inferred from stated data/notification flows:

```
onboarding-requests → society          (join request needs a target society)
onboarding-requests → user-management  (approval grants dashboard access — PRD.md: "approving a resident + creating their dashboard access" example in RULES.md Section 5)
financial-ledger → notifications       (new entry auto-notifies residents)
notices-polls → notifications          (new notice/poll pushed to resident app)
payments → dues                        (corrected payment syncs dues/completed-dues records)
payments → notifications               (corrections notify residents in-app + email)
payments → invoices                    (corrected payment syncs receipt records; invoices feed payments)
guest-management → notifications       (guest request triggers resident notification/approval popup)
guest-management → activity-feed       (approved/entered guest appears in visitor entry/exit activity)
sos → notifications                    (SOS alert to resident/guard)
```

Beyond these explicitly traceable flows, further cross-module dependencies are **not specified in the provided files**.

---

## 10. Final Project Tree

```
mysociety-backend/
├── src/
│   ├── config/
│   │   ├── env.ts                     # Zod-validated env schema, boot-time check
│   │   ├── db.config.ts
│   │   ├── redis.config.ts
│   │   └── i18n.config.ts
│   ├── db/
│   │   ├── schema/                    # Drizzle table definitions (society_id on every table)
│   │   ├── migrations/
│   │   └── seed.ts
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.routes.ts
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   └── auth.validation.ts
│   │   ├── society/
│   │   ├── onboarding-requests/
│   │   ├── user-management/
│   │   ├── financial-ledger/
│   │   ├── complaints/
│   │   ├── notices-polls/
│   │   ├── chat/
│   │   ├── activity-feed/
│   │   ├── invoices/
│   │   ├── sos/
│   │   ├── payments/
│   │   ├── dues/
│   │   ├── family-management/
│   │   ├── guest-management/
│   │   ├── notifications/
│   │   └── emergency-directory/
│   ├── middleware/
│   │   ├── auth.middleware.ts          # role + society_id from JWT/session payload
│   │   ├── error.middleware.ts         # central error handler
│   │   └── async-handler.ts
│   ├── jobs/
│   │   ├── queues/
│   │   │   ├── notification.queue.ts
│   │   │   ├── whatsapp-email.queue.ts
│   │   │   └── pdf-generation.queue.ts
│   │   └── workers/
│   ├── realtime/
│   │   ├── socket.server.ts
│   │   ├── guest-approval.events.ts
│   │   ├── activity-feed.events.ts
│   │   ├── chat.events.ts
│   │   └── sos.events.ts
│   ├── errors/
│   │   ├── NotFoundError.ts
│   │   ├── ValidationError.ts
│   │   ├── UnauthorizedError.ts
│   │   └── ConflictError.ts
│   ├── locales/
│   │   ├── en/
│   │   ├── hi/
│   │   └── gu/
│   ├── lib/
│   │   ├── razorpay.client.ts
│   │   ├── s3.client.ts
│   │   ├── qrcode.util.ts              # signed/short-lived token generation & verification
│   │   ├── pdf.util.ts
│   │   └── logger.ts                   # pino instance
│   ├── app.ts
│   └── server.ts
├── tests/
│   ├── auth/
│   ├── society/
│   ├── onboarding-requests/
│   ├── financial-ledger/
│   ├── complaints/
│   ├── notices-polls/
│   ├── chat/
│   ├── activity-feed/
│   ├── invoices/
│   ├── sos/
│   ├── payments/
│   ├── dues/
│   ├── family-management/
│   ├── guest-management/
│   ├── notifications/
│   └── emergency-directory/
├── .env                                 # never committed
├── package.json
└── tsconfig.json
```

---

## Appendix — Explicit Conflicts / Gaps Found in the Source Files

1. **Auth mechanism is a stated either/or, not a fixed choice.** RULES.md Section 4 lists "JWT (access + refresh) **or** session-based via `express-session` + Redis store — Pick one, don't mix." No other file resolves which one is chosen. Flagged rather than assumed.
2. **Realtime library is a stated either/or.** "Socket.IO (or native `ws`)" — RULES.md Section 4. Not resolved elsewhere.
3. **PDF generation library is a stated either/or.** "`pdfkit` or `puppeteer` (headless)" — RULES.md Section 4. Not resolved elsewhere.
4. **Vendor directory and staff attendance** appear only in RULES.md's "Known Gaps to Track" list (Section 11) with zero feature detail anywhere in `PRD.md`. They cannot be scoped into modules beyond their names.
5. **No environment variable names, uniform success-response shape, or file/class naming convention** are given anywhere in the four files.

6. hello world bro 
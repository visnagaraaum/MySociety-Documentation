Project Rules — MySociety (Society Management SaaS)

Approved Rule Amendment — Platform Super Admin Boundary (2026-08-14)

These rules supersede conflicting wording that permits a tenant Society Admin to create societies or treats MySociety platform staff as a fourth society_members.role.

Platform ownership: Only authenticated MySociety Platform Super Admin staff may create a society, provision its normalized structure, and assign/replace/deactivate its Society Admin.

Tenant roles unchanged: society_members.role remains admin | resident | guard. Platform staff are never inserted into society_members merely to gain cross-society access.

Handover boundary: Platform Super Admin creates the society and founding-Admin activation invitation. After activation, the Society Admin manages Residents, Guards, and all ordinary society workflows. A Society Admin cannot grant another user the Society Admin role.

Separate authentication domain: Platform auth uses separate routes, token type/audience, refresh sessions, middleware, rate limits, and mandatory MFA. Platform tokens are rejected by tenant APIs; tenant tokens are rejected by platform APIs.

Platform-table exception: The rule requiring society_id applies to every tenant business table. Platform-owned tables such as platform_staff, platform_auth_sessions, and platform_audit_logs intentionally have no tenant owner. A platform table that targets a society stores an explicit target society_id only for attribution/filtering.

Cross-society visibility: Platform Super Admin may read approved operational records across societies through platform read APIs. Platform queries must never reuse a client-supplied tenant role or bypass services with raw database access.

Allowed platform writes: Society creation/lifecycle, founding or replacement Society Admin assignment, platform staff management, and platform configuration only.

Daily tenant writes prohibited: Platform Super Admin cannot perform notices/polls/votes, complaints, ledger/invoice/payment mutations, guest approvals, QR scans, gate operations, amenities, move-pass decisions, SOS actions, or ordinary Resident/Guard onboarding.

No impersonation: Platform staff cannot silently log in or act as any Society Admin, Resident, or Guard. Future support impersonation/access requires a separate approved design; it is not implicitly authorized.

Sensitive-data prohibition: No panel/API may reveal plaintext passwords, password hashes, OTPs, JWTs, refresh tokens, cookies, raw QR tokens, webhook/provider secrets, raw payment credentials, or storage keys.

Privacy: Cross-society visibility does not include private chat content or unrestricted personal-data export by default. Exceptional legal/support access, if later approved, must be purpose-bound, time-bound, least-privilege, and audit-logged.

Audit: Every platform login security event and every create/assign/suspend/reactivate/archive/staff mutation produces an immutable platform audit record with actor, action, target, reason where applicable, request ID, and timestamp.

No hard delete: Platform Admin cannot hard-delete a society or immutable tenant/platform audit, financial, payment, safety, or gate records. Society lifecycle is SETUP_PENDING → ACTIVE ↔ SUSPENDED → ARCHIVED.

Suspension enforcement: Suspending a society revokes its active tenant refresh sessions and blocks new tenant access. Reactivation never restores revoked sessions; users authenticate again.

Current implementation status: This is an approved documentation amendment, not proof of implementation. Existing tenant behavior remains authoritative until the Platform Super Admin migration and regression suite pass.

Approved Rule Amendment — Society Structure (2026-07-26)

These rules supersede conflicting structure_config, flat-string, or flat-only wording elsewhere in this document.

Every society declares exactly one layout type: ROW_HOUSE, BUILDING, or MIXED.

society_blocks represents an optional building/tower/block; society_wings represents an optional wing; society_units is mandatory and represents either a row_house or flat.

Row-house Units may have block_id = NULL and wing_id = NULL. Flat Units must belong to a block/building; their wing is optional.

societies.structure_config is not the source of truth for blocks, wings, or Units. It is retained only for backward-compatible, non-relational display/settings metadata during migration.

society_members.unit_identifier must be replaced by society_members.unit_id, a tenant-safe foreign key to society_units.

unit_id is required for resident memberships and must be null for Admin/Guard memberships unless a future approved rule explicitly changes that.

All structure queries and mutations must verify access-token societyId, URL societyId, and record society_id equality. Cross-society access returns 403.

Admin can create/update/delete structure records. Resident and Guard may read only the structure required for their authorized workflow.

A Block/Wing/Unit referenced by a child record, membership, invoice, payment, vehicle, rental, complaint, or audit-sensitive record cannot be destructively deleted; database RESTRICT and service validation apply.

Unique constraints are tenant-scoped: Unit identifiers are unique within one society, block codes within one society, and wing codes within one block.

Resident onboarding accepts a valid unitId; arbitrary house/flat strings must be rejected.

The existing backend architecture remains route → validate → service → respond; do not add controller or repository layers for this module.

Existing phone/password auth, selection JWT, access JWT, opaque refresh-token rotation, tenant middleware, roles, Redis/BullMQ, Socket.IO, logging, and i18n rules remain unchanged.

1. Project Overview

MySociety (formerly "IN-OUT") is a Society Management SaaS application that digitizes society management, bridging the gap between traditional paper-based methods and modern, automated workflows for Indian residential societies.

Target audience: Residential societies currently relying on traditional, manual methods for managing daily operations, specifically tailored to the legal, cultural, and operational environment of Indian housing societies (competitors: MyGate, NoBrokerHood, ApnaComplex, ADDA).

Problem being solved:

Admins and residents waste time tracking each other down for approvals, maintenance dues, and daily complaints.

Uncoordinated tenant onboarding leads to poor visibility over who is residing in rented premises, causing confusion at the security gate.

Move-in and move-out days create gate congestion and security risks without standardized digital gate passes.

Lack of transparency in financial ledger accounting, maintenance bill tracking, and shared amenity bookings.

Three primary user archetypes, three dashboards, with specialized sub-routing for residents:

Secretary / Admin (Society Management Committee)

Resident

Owner-Resident: Property owner residing in the society.

Non-Resident Owner (Landlord): Property owner residing elsewhere; focused on property oversight, financials, and tenant governance.

Tenant-Resident: Active resident renting the property; focused on daily operational amenities and gate security.

Security Guard (Gate & Patrol Staff)

Each role gets its own dashboard. All dashboards must be minimal, functional, and easy to understand for senior citizens. The app supports English, Hindi, and Gujarati.

Resident sub-role permissions are server-enforced authorization rules, not UI-only labels. The following matrix defines what each resident sub-role can access:

Capability

Owner-Resident

Non-Resident Owner (Landlord)

Tenant-Resident

Visitor Log Visibility

Own flat + society visitor events

Own property visitor events

Own flat visitor events

QR Gate Pass Generation

Own flat visitors

When landlord-authorized for owned property

Own flat visitors, subject to landlord/Admin approval

Society Maintenance Payments

Allowed

Allowed (pay or track tenant payments)

Allowed (if routed by landlord)

Tenant Onboarding & Profile Linking

Not eligible

Allowed (approve/link tenant data)

Allowed (submit basic tenancy details)

Move-In / Move-Out Gate Pass (NOC)

Allowed

Allowed (approve tenant move-out)

Allowed (request pass for moving day)

Community Chat

Allowed

Read-only / broadcast-only

Allowed

AGM Voting (Binding)

Allowed

Allowed

Not eligible

Opinion Polls (Non-Binding)

Allowed

Allowed

Allowed

Amenity Rentals (Clubhouse, etc.)

Allowed

Not eligible

Allowed

Local Emergency Directory & SOS

Allowed

Not eligible

Allowed

2. Onboarding Flow (Must-Have)

General UI/UX guidelines governing onboarding and all dashboards:

Senior-Citizen Friendly: high-contrast typography, large iconography, clear button affordances, zero nested menus.

Minimal & Functional: clean design language prioritizing immediate action over aesthetic clutter.

Dynamic Role Routing: upon initial login, users select their role.

Admin/Secretary (new): Activates a hashed, expiring, one-time invitation issued through the Platform Super Admin provisioning flow. The Admin does not create the society and cannot assign another Society Admin.

Resident: Prompted for society selection, flat number, and occupancy status (Owner vs. Tenant).

The registration creates a pending resident request that must reference a valid invitation or a verified flat assignment within the selected society.

Requests are not granted access until Admin verifies identity, ownership/tenancy linkage, and flat assignment.

Approval depends on cross-checking self-entered data against existing society records, duplicate-flat prevention, and audit logging.

No mandatory legal document uploads (e.g. Lease Agreements, Police Verification Certificates) are required as part of this approval workflow — onboarding must stay fast and frictionless for tenants and landlords while still preserving role separation between Admin, Resident, and Guard.

Guard: Prompted for society selection and assignment gate.

Guard requests must reference a verified gate assignment within the selected society.

Requires Admin approval before activating the dashboard.

3. Feature Scope (from PRD)

Secretary / Admin

A centralized command dashboard where every core management module is accessible via a dedicated, single-tap primary action button.

User & Tenancy Approval Engine: Accept, reject, or invite new homeowners and tenants. Access approvals depend on alternate verification controls — identity verification, ownership/tenancy validation, duplicate-flat prevention, and audit logging — instead of relying solely on self-entered role, flat, or tenancy data. Pending applicants remain restricted until verification completes, while role separation is preserved between Admin, Resident, and Guard workflows.

Financial & Accounting Ledger: Ledger-entry management is separated from bank-account administration. Ledger editors may create and submit income/expense entries with receipt/invoice attachments, while bank-account administrators manage account linkage and authorization settings. Define least-privilege roles and maker-checker approval for financial changes; every edit and correction must produce an immutable audit history and maintain versioned correction records. Automated push notifications are sent to residents when new general expenses are logged.

Complaint & Ticket Management: A Kanban-style or categorized feed of all resident complaints. Admins can update statuses (New, In-Progress, Resolved), assign internal staff (plumbers, electricians), and add resolution notes.

Notice Board & Polling Booth: Create digital circulars, notices, and opinion/voting polls with document attachments (PDFs, images). Includes analytics to track resident view counts and poll results in real-time. Automatically triggers push notifications to resident devices.

Community Communication Hub: Two distinct communication channels — Society Square (open community chat for all approved residents) and Official Broadcast (one-way announcement channel where only Admins can post).

Gate Activity Monitor: Real-time chronological feed of all gate events (guest entries/exits, cab arrivals, delivery personnel, and service staff). Guard access is limited to the assigned gate and current operational window only. Administrators and landlords may view broader activity reports, while access rules enforce least privilege. Gate logs are retained for 90 days and deleted afterward; all searches, exports, and access to logs are audited.

Billing & Invoice Generator: Generate automated or ad-hoc maintenance bills for the entire society, specific wings, or individual flats. Supports bill splitting and routing (e.g. routing utility bills to Tenants and major repair funds to Landlords).

Emergency & SOS Administration: Manage the society's localized emergency directory (nearest hospitals, police stations, fire stations, and local pharmacies) and receive real-time alerts when a resident triggers an SOS.

Payment Edit & Audit Trail (Strict Role-Based Authorization): Admins can correct payment ledger discrepancies.

Allowed transitions: Pending → Paid, Paid → Corrected, Corrected → Paid.

Data Integrity: Original transaction logs are immutable. All edits generate a timestamped audit record capturing the actor, timestamp, and mandatory correction reason without overwriting original entries.

Synchronization: Corrected amounts automatically update the user's digital receipt, pending dues, and completed dues tables. The prior receipt is marked Deprecated, and a new replacement receipt is generated and emailed/WhatsApped to the resident.

Move-In / Move-Out (NOC) Management: Review and approve digital "Gate Passes" requested by shifting residents. Ensures no tenant or owner can move large furniture out of the premises without clearing pending maintenance dues and obtaining a digital No Objection Certificate (NOC).

Amenity Rental Manager: Create bookable society assets (Clubhouse, Guest Rooms, Party Lawn, Tennis Courts). Define hourly/daily rental rates, cleaning deposits, and usage rules.

Resident

The resident interface adapts dynamically based on whether the user is an Owner-Resident, a Non-Resident Owner, or a Tenant.

Universal Resident Features (available to all residents living on campus):

Notification Hub: Centralized feed for maintenance alerts, visitor arrivals, notices, and payment reminders. Tapping a notification deep-links directly to the relevant module.

Payment Portal & Receipt Archive: View pending maintenance or water bills, pay digitally via UPI/Cards/NetBanking, and instantly download or share official payment receipts via WhatsApp or email.

Household & Vehicle Directory: Manage profiles for residing family members, live-in domestic help, and register vehicle numbers (for parking sticker verification and guard reference).

Emergency Directory & SOS Trigger: One-tap SOS panic button that simultaneously sounds an alarm on the Guard dashboard, alerts the Admin, and notifies emergency family contacts. Direct phone dialing for local emergency services.

Dues & Ledger History: Clean, tabbed interface showing Pending Dues and Completed Dues with downloadable historical statements.

Helpdesk & Complaint Logging: Raise private tracking tickets for flat-specific issues or common area grievances, complete with photo attachments and status tracking.

Real-Time Visitor Verification: Interactive popup notifications when a guest or delivery person arrives at the gate. One-tap "Accept" or "Reject" buttons that instantly transmit the decision to the guard's device.

Pre-Approved Guest QR Generator: Form to pre-register expected visitors, cabs, or service personnel by setting a valid date and time window. Generates a shareable, time-bound QR code (via WhatsApp/SMS) that allows guests seamless entry at the guard gate without calling the resident.

Specialized Landlord (Non-Resident Owner) Features:

Tenant Governance Dashboard: Link a registered Tenant to their flat. View tenant basic contact info and lease duration. Tenant unlinking and lease termination are stateful transitions with effective dates, explicit landlord approval, authenticated action logging, and preservation of historical tenant linkage records.

Remote Property Tax & NOC Vault: Secure storage for property deeds, society share certificates, and tax receipts. Remote NOC approvals and Move-Out Gate Pass co-signing require explicit authenticated approval, preserve historical gate-pass records, and enforce vault access boundaries. All downloads and vault accesses are audited.

Specialized Tenant Features:

Digital Rental Onboarding: Dedicated workflow during setup to input basic tenancy details and link their profile to the Landlord's account for rapid verification and immediate access without legal document uploading hurdles.

Move-In / Move-Out Gate Pass Request: Request a digital Gate Pass for packer-and-mover trucks by specifying the date, moving company details, and vehicle number. Once approved by Admin/Landlord, generates a QR code for the moving truck.

Guard / Security

A high-speed, simplified, utilitarian interface optimized for rapid data entry and visual verification on handheld mobile devices or tablets at the society gate.

Security Notification Center: Real-time feed of resident approvals, SOS alerts, and admin security directives.

Visitor Entry Logging: Simplified input form to log walk-in guests, delivery agents, or cabs (Name, Purpose, Vehicle Number, Target Flat). Automatically triggers an approval prompt on the target resident's phone; updates to "Approved/Green" or "Denied/Red" based on resident response.

Daily Gate Activity Log: A searchable, chronological directory of everyone who entered and exited the society on a given day. Guard access is limited to the assigned gate and current operational window only; administrators and landlords may view broader activity summaries. Gate logs are retained for 90 days and deleted afterward; all searches, exports, and access events are recorded for audit purposes.

Universal QR Access Scanner: In-built camera scanner to read resident-generated Pre-Approved Guest QR codes and Amenity Booking passes. Instantly validates the timestamp and logs the entry without requiring phone calls.

Move-In / Move-Out Truck Scanner: Dedicated scanner mode to verify shifting vehicles. Scans the tenant/owner's Move-In/Out Gate Pass QR; clearly indicates if the Admin NOC is Approved, preventing unauthorized shifting or property damage.

Two-Way SOS Alert System: Visual and audible alarm when a resident triggers an SOS. Guards can also manually broadcast a campus-wide or block-specific emergency alarm (e.g. fire, security breach) to all resident dashboards.

Emergency Services Manual: Quick-access directory of local police, fire, ambulance, and society admin contacts for immediate offline escalation.

4. Tech Stack & Libraries

Layer

Choice

Notes

Language

TypeScript (strict mode)

No implicit any, no // @ts-ignore without a comment explaining why

Runtime/Framework

Node.js + Express

Keep route handlers thin — logic lives in services

Database

PostgreSQL

Multi-tenant, one society = one tenant scope

ORM

Drizzle ORM

Use the query builder; raw SQL only for migrations or proven perf cases

Validation

Zod

Every request body/query/params parsed through a Zod schema before touching a service

Queue/Jobs

Redis + BullMQ

All async/notification work (SMS, email, WhatsApp share, invoice PDF generation)

Auth

Phone/password → 5-minute Selection JWT → verified membership selection → 15-minute Access JWT + 30-day opaque rotating refresh token

Selection and Access secrets are separate; Selection JWT cannot access business APIs; refresh hashes only are stored

Payments

Razorpay SDK

Never touch raw card data — use Razorpay's hosted checkout/order flow

Realtime

Socket.IO (or native ws)

For guest-approval popups, live activity feed, chat, SOS pings

File/Receipt storage

S3-compatible bucket (e.g. AWS S3, Cloudflare R2)

Don't store uploaded receipts/documents on local disk in production

PDF generation

pdfkit or puppeteer (headless)

For invoices/receipts

QR codes

qrcode (generate) + a scanning lib on the client (e.g. html5-qrcode if web, or a native scanner if mobile)

QR payload should be a signed/short-lived token, not raw guest data

WhatsApp/Email

WhatsApp Business API (or a provider like Gupshup/Twilio) + nodemailer or a transactional email provider (Resend/SendGrid)

Queue these, never send synchronously in the request path

Logging

pino

Structured JSON logs, not console.log in production code

Testing

vitest or jest + supertest

Every service function and route needs at least a happy-path + one failure-path test

Env management

dotenv + a Zod-validated env schema at boot

App should refuse to start if a required env var is missing

i18n

i18next (or equivalent)

English/Hindi/Gujarati string catalogs from day one — no hardcoded UI strings

5. What To Do

Design every table with a society_id (tenant) column and enforce it in every query — no cross-tenant data leaks, ever.

Validate and sanitize all input at the API boundary before it reaches business logic.

Keep controllers/routes thin: route → validate → service → respond. Business logic belongs in services, not route handlers.

Push all notifications, receipts, PDF generation, and WhatsApp/email sends through BullMQ — the HTTP response should never wait on these.

Use database transactions for any operation that writes to more than one table (e.g. approving a resident + creating their dashboard access, or logging a payment + updating dues).

Enforce resident sub-role permissions (Owner-Resident, Non-Resident Owner/Landlord, Tenant-Resident) as server-enforced authorization rules, not UI-only labels.

Write meaningful commit messages and keep each commit scoped to one phase/feature.

Confirm a phase is complete (and tested) before starting the next one — follow the "NEXT" convention already in place.

Log errors with enough context (society ID, user ID, route) to debug without needing to reproduce.

Keep the schema aligned with the already-generated full schema prompt; any deviation gets flagged and discussed first.

6. What To Avoid

Don't use raw SQL string concatenation — always parameterize (Drizzle handles this, but be careful in any raw-query fallback).

Don't store secrets, API keys, or Razorpay keys in code or in the repo — env vars only, and never commit .env.

Don't build a single shared dashboard component that branches heavily on role inside — prefer role-specific route/component trees that share smaller primitives. Keeps senior-citizen-friendly simplicity intact.

Don't skip the Zod validation layer "just this once" — it's the main defense against bad data reaching Postgres.

Don't make QR codes static/reusable — they must expire and be single-use per the PRD (applies to Pre-Approved Guest QR codes, Amenity Booking passes, and Move-In/Move-Out Gate Pass QR codes alike).

Don't require mandatory legal document uploads (e.g. Lease Agreements, Police Verification Certificates) as part of the tenant/landlord approval or onboarding workflow — these have been explicitly removed to keep onboarding fast and frictionless while still preserving role separation.

Don't block the event loop with synchronous heavy work (PDF generation, image processing) — offload to a worker/queue.

Don't hardcode English strings directly in components — always route through the i18n layer.

Don't over-engineer ahead of the current phase (e.g. don't build multi-society billing analytics while still on Phase 1 auth) — stay scoped to what's next.

Don't silently swallow errors (empty catch blocks) — always log or rethrow with context.

Don't let payment ledger corrections overwrite original transaction logs — original entries are immutable; corrections are additive audit records only.

Don't grant Guard access beyond the assigned gate and current operational window, or beyond the 90-day gate log retention window.

7. Error Handling

Central error-handling middleware in Express — all thrown errors funnel through it; no per-route ad hoc error formatting.

Use a small set of typed error classes (e.g. NotFoundError, ValidationError, UnauthorizedError, ConflictError) that the middleware maps to consistent HTTP status codes and a uniform JSON error shape: { error: { code, message } }.

Never leak stack traces or internal error details to the client in production — log them server-side (via pino), return a generic message + error code to the client.

Wrap all async route handlers (or use a helper like express-async-handler) so rejected promises are always caught, not left to crash the process.

BullMQ jobs need their own retry/backoff strategy and a dead-letter/failure log — a failed WhatsApp send or invoice generation shouldn't vanish silently.

Payment flows (Razorpay) need explicit handling for: payment failure, webhook signature mismatch, and duplicate webhook delivery (idempotency keys) — money-related bugs are the highest-cost bugs in this app.

8. Boundaries for AI-Assisted Development

When an AI assistant (Claude Code, Cursor, Copilot, etc.) is used to help build this project:

Don't invent features not in the PRD. If something seems missing or unclear, ask/flag it rather than silently adding scope.

Don't change the schema, auth model, or tenancy design without explicit confirmation — these are foundational and expensive to unwind later.

Don't skip ahead in the phase plan. AI-generated code should stay scoped to the current "NEXT" step, even if it's tempting to scaffold future phases while in the file.

Don't auto-install new libraries/dependencies without flagging them first — stick to the stack in Section 4 unless there's a clear gap.

Don't generate placeholder/fake data that looks production-real (e.g. real-looking phone numbers, fake Razorpay keys that resemble real ones) — use obviously-fake test values.

Always show the diff/plan before large refactors — no silent rewrites of working modules.

Payment and auth code should be reviewed line-by-line by a human, not merged on AI output alone.

AI should ask before deleting or overwriting existing files/migrations — additive changes are default; destructive ones need confirmation.

9. Compliance & Data Handling

All personal data handling must consider DPDP Act 2023 compliance (consent, data minimization, secure storage, right to erasure where applicable).

Payment data flows must go entirely through Razorpay — never store raw card/bank details.

Guest and visitor data (a sensitive category — third parties who never opted into the platform) has a defined retention window: gate logs are retained for 90 days and deleted afterward, not kept indefinitely.

All searches, exports, and access to gate activity logs must be audited.

Financial ledger edits and corrections must produce an immutable audit history with versioned correction records; original transaction logs are never overwritten.

All downloads and accesses to the Landlord's Remote Property Tax & NOC Vault are audited.

Mandatory legal document uploads (Lease Agreements, Police Verification Certificates) are not required for tenant/landlord onboarding or approval, in favor of faster, frictionless onboarding while still maintaining proper role separation.

10. Localization

Three languages: English, Hindi, Gujarati — build i18n into the UI layer from the start rather than retrofitting.

Gujarati support is a key regional differentiator, especially for smaller societies.

11. Known Gaps to Track

Screens/flows still missing from the UI kit and to be designed/built as needed:

Auth/onboarding flows

Notice board

Poll voting

QR scan

Profile edit

Vendor directory

Staff attendance

Complaint tracking

12. General Working Rules

Confirm phase completion explicitly before moving to "NEXT".

Keep schema changes consistent with the already-generated full schema prompt — flag and discuss before deviating.

Prefer incremental, testable changes over large multi-feature commits.
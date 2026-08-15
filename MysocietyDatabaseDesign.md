Database Design

Approved Schema Amendment — Platform Super Admin (2026-08-14)

This amendment adds a platform-control schema that is separate from tenant membership. It adds five platform tables and extends societies; previous aggregate table-count statements are no longer authoritative for migration validation. The implementation migration must reconcile against the current Drizzle schema rather than delete/reshape tables to match an obsolete count.

Enum additions

platform_staff_role: platform_owner | platform_admin | platform_viewer

platform_staff_status: invited | active | disabled

society_lifecycle_status: SETUP_PENDING | ACTIVE | SUSPENDED | ARCHIVED

society_admin_invite_status: pending | consumed | expired | revoked

The existing tenant member_role remains exactly admin | resident | guard.

Changed societies

Add:

Column

Rule

lifecycle_status

Required enum; defaults to SETUP_PENDING for new platform-provisioned societies

created_by_platform_staff_id

Required FK to platform_staff.id for new societies

activated_at

Nullable timestamp; set when founding Admin activation completes

suspended_at

Nullable timestamp

suspension_reason

Nullable text; required by service when status becomes SUSPENDED

archived_at

Nullable timestamp

Existing society rows are migration-backfilled to ACTIVE; existing working tenants must not be locked out. deleted_at is not used by the Platform Super Admin UI as a hard-delete mechanism.

New table: platform_staff

Stores MySociety team identities independently from tenant users/society_members: UUID id, normalized unique email/phone login identifier, password hash, role, status, MFA configuration/reference, invitation/activation timestamps, created/updated timestamps, and disabled timestamp. Plaintext credentials/MFA secrets/recovery codes are never selected or returned; recovery codes are hashed and provider-managed secrets encrypted where applicable.

New table: platform_auth_sessions

Stores hashed rotating refresh tokens for platform staff: UUID id, staff FK, refresh-token hash (unique), created/expiry/rotation/revocation timestamps, and security metadata required by policy. No society_id is present because this is a platform session. Tenant auth_sessions remains unchanged.

New table: society_admin_invites

Stores founding/additional Society Admin activation invitations issued by platform staff: UUID id, target society FK, invited phone/email, token hash (unique), status, expiry, consumed/revoked timestamps, creator platform-staff FK, and created timestamp. Raw tokens and temporary passwords are never stored. At most one active invitation for the same target society/contact is allowed.

New table: society_status_history

Immutable lifecycle history: UUID id, society FK, previous status, new status, platform-staff actor FK, required reason for suspend/archive, request ID, version/concurrency marker where used, and created timestamp. No row update/delete API exists.

New table: platform_audit_logs

Immutable platform audit: UUID id, actor staff FK (nullable only for documented system/security events), action, target type/id, optional target society FK, safe metadata JSON, request ID, IP/user-agent security metadata according to privacy policy, and created timestamp. Secrets/tokens/OTPs/QR/payment credentials are never logged. Index (created_at DESC), (actor_staff_id, created_at DESC), and (target_society_id, created_at DESC).

Transaction and relationship rules

Society + Blocks/Wings/Units + founding Admin invite are one transaction.

Consuming an Admin invite atomically creates/links the user, creates approved society_members(role=admin, unit_id=NULL), consumes the invite, writes lifecycle/audit history, and activates the society.

Suspension atomically updates lifecycle/history/audit and revokes all active tenant refresh sessions for the society.

Platform tables without society_id are explicit exceptions to the tenant-business-table scoping rule. Platform queries targeting tenant data still require an explicit authorized target society and use read-only projection services.

Platform staff cannot hard-delete societies or immutable platform/tenant audit, payment, safety, or gate records.

Approved Schema Amendment — Normalized Society Structure (2026-07-26)

This amendment is approved source-of-truth and supersedes the earlier decision to keep wings, blocks, and flats only in societies.structure_config. The domain-table count changes from 26 to 29. The already-approved auth_sessions infrastructure table remains unchanged, producing 30 physical PostgreSQL tables after the amendment.

Changed societies

Add layout_type enum: ROW_HOUSE | BUILDING | MIXED (NOT NULL).

Retain structure_config only as backward-compatible non-relational display/settings metadata. It is no longer authoritative for physical Units.

New table: society_blocks

Column

Rule

id

UUID primary key, server-generated

society_id

UUID, not null, FK to societies.id, tenant scoped

code

Text, not null

name

Text, not null

created_at, updated_at

Timestamp with timezone, not null

Constraints/indexes: UNIQUE (society_id, code), UNIQUE (society_id, id), B-tree index on society_id. “Block” is the normalized backend term for a building, tower, or block.

New table: society_wings

Column

Rule

id

UUID primary key, server-generated

society_id

UUID, not null

block_id

UUID, not null

code

Text, not null

name

Text, not null

created_at, updated_at

Timestamp with timezone, not null

Constraints/indexes: tenant-safe composite FK (society_id, block_id) → society_blocks(society_id, id); UNIQUE (block_id, code); UNIQUE (society_id, block_id, id); indexes on society_id and block_id.

New table: society_units

Column

Rule

id

UUID primary key, server-generated

society_id

UUID, not null

block_id

UUID, nullable

wing_id

UUID, nullable

unit_type

Enum `row_house

flat`, not null

unit_identifier

Text, not null; display value such as House-12 or A-101

created_at, updated_at

Timestamp with timezone, not null

Constraints/indexes:

FK society_id → societies.id.

Tenant-safe FK for block_id; when wing_id is present, it must reference a Wing belonging to the same society and block.

UNIQUE (society_id, unit_identifier) and UNIQUE (society_id, id).

CHECK: row_house requires both block_id and wing_id null.

CHECK: flat requires block_id not null; wing_id is optional.

Indexes on society_id, block_id, and wing_id.

Changed society_members

Replace free-text unit_identifier with nullable UUID unit_id.

Add tenant-safe composite FK (society_id, unit_id) → society_units(society_id, id).

CHECK: resident membership requires unit_id; Admin/Guard membership has unit_id null.

Replace the old composite uniqueness with:

partial UNIQUE (society_id, user_id, unit_id) where unit_id IS NOT NULL;

partial UNIQUE (society_id, user_id, role) where unit_id IS NULL.
This avoids PostgreSQL nullable-UNIQUE gaps for Admin/Guard memberships.

Delete and migration rules

All structure relationships use RESTRICT; referenced structure is never cascade-deleted.

Migration order: societies → society_blocks → society_wings → society_units → society_members.

Existing structure JSON is parsed and backfilled into normalized tables before old membership strings are removed.

Existing membership unit_identifier values are mapped within the same society_id; ambiguous or missing mappings block migration for manual correction.

Existing societies with no trustworthy structure data require an explicit layout_type and Unit import; the migration must not guess.

structure_config is retained during compatibility rollout and may be removed only by a separate approved migration.

Existing Auth/session tables and token flows are unchanged.

Project: MySociety (formerly "IN-OUH") — Society Management SaaS
Source documents: PRD.md, TRD.md, Rules.md, AppWebFlow.md (User Flow & Navigation Document), BackendArchitecture.md
Scope note: Every table, column, relationship, and constraint below is drawn directly from the five source documents. Where a document does not specify a detail, this document states: "Not specified in the provided project documents."

1. Database Overview

Why PostgreSQL:
The backend is explicitly documented as a multi-tenant system where every society is a tenant, scoped by a society_id column enforced on every business table and every query (Rules.md Section 5; TRD.md Section 9). PostgreSQL is the relational database named across all source documents (TRD.md Section 1; BackendArchitecture.md Section 2) to support this tenant-scoped relational model, along with UUID primary keys, foreign-key relationships, CHECK constraints, and composite unique constraints described throughout the TRD.

Why Drizzle ORM:
Drizzle ORM is the ORM named in the source documents for accessing PostgreSQL from the Node.js/Express backend (Rules.md Section 4; TRD.md Section 1). The documents specify that the query builder is used directly, with raw SQL reserved only for migrations or proven performance cases — never raw string concatenation, to avoid SQL injection (Rules.md Section 6). Database access via Drizzle is treated as owned inside each module's service layer; a distinct "repository" layer is not specified in the provided project documents.

Database Goals (as stated across the source documents):

Strict multi-tenant isolation — no cross-tenant data leaks, ever (Rules.md Section 5).

Data integrity for financial, safety, and audit records — several tables are documented as immutable (no delete), and payment/ledger corrections must never overwrite original entries (PRD.md Section 4A.IX; TRD.md Sections 8, 9).

Support for role-based and resident-sub-role-based authorization enforced at the server, not the UI (PRD.md Section 4; TRD.md Section 6).

Support for asynchronous, queued work (notifications, receipts, PDFs) so the database is never blocked by synchronous heavy operations (Rules.md Section 5).

Predictable performance at scale via keyset pagination and targeted indexing (TRD.md Section 17).

2. Core Tables

Every table, column, and note below is derived from TRD.md Sections 2–17 (API Inventory, API Details, Validation Rules, Business Constraints, Technical Constraints, Performance Constraints) and cross-referenced against PRD.md, Rules.md, the User Flow document, and BackendArchitecture.md. The approved Society Structure amendment adds society_blocks, society_wings, and society_units, bringing the documented schema to 29 core tables. Three additional feature modules introduced by the revised PRD (tenancy-governance, move-in-move-out, amenity-rental) still have no accompanying table/column detail and remain separately flagged rather than invented.

Societies

Purpose: Stores each society (tenant) provisioned by Platform Super Admin — address, lifecycle, and structural layout.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

address_line1

Text

Required

Society address

address_line2

Text

Optional

Society address (secondary line)

city

Text

Required

Society city

state

Text

Required

Society state

pincode

Text

Required

Must match pattern ^[0-9]{6}$

layout_type

Enum

Required

ROW_HOUSE, BUILDING, or MIXED

structure_config

JSON/JSONB

Required during compatibility rollout

Non-relational display/settings metadata; must be a JSON object and is not the structure source of truth

default_language

Text

Not specified

Default of English/Hindi/Gujarati for the society — presence implied by onboarding flow, exact field optionality not specified in the provided project documents

deleted_at

Timestamp

Optional

Soft-delete marker

Note: societies has no created_by column — the founding Admin is captured via the first society_members row instead (TRD.md Section 4.2).

Users

Purpose: Stores registered users who authenticate into the platform, before role/society context is established.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

phone

Text

Required

E.164-style format; unique

email

Text

Optional

RFC-5322-lite format; unique when present

password_hash

Text

Required

Secure password hash; plaintext passwords are never stored or selected in general queries

deleted_at

Timestamp

Optional

Soft-delete marker

Society Members

Purpose: Links a user to a society with a role, unit, and approval status; the central authorization record for every dashboard.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

user_id

UUID

Required

Foreign key to Users

role

Enum

Required

admin / resident / guard

unit_id

UUID

Conditional

Tenant-safe FK to society_units; required for Resident and null for Admin/Guard

status

Enum

Required

pending / approved / rejected

decided_at

Timestamp

Optional

When the request was approved/rejected

decided_by

UUID

Optional

Self-referencing foreign key to Society Members.id (the approving Admin); SET NULL on delete

Note: Whether the resident sub-role (Owner-Resident / Non-Resident Owner / Tenant-Resident) is a distinct column/enum on this table, or derived some other way, is not specified in the provided project documents (TRD.md Section 18, item 19).

Auth Sessions

Purpose: Stores one opaque refresh-token session for a verified Society membership and platform. Access and Selection JWTs are never stored.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Tenant-safe FK to Societies

society_member_id

UUID

Required

Composite same-tenant FK to Society Members

platform

Enum

Required

mobile or web

refresh_token_hash

Text

Required

Unique hash only; raw refresh token is never stored

created_at

Timestamp with timezone

Required

Session creation time

expires_at

Timestamp with timezone

Required

Must be after created_at; 30-day session policy

revoked_at

Timestamp with timezone

Optional

Revocation/rotation marker

Constraints: One active session per (society_id, society_member_id, platform) where revoked_at IS NULL; unique refresh_token_hash; same-tenant composite FK. Admin supports one active mobile and one active web session. Resident/Guard support mobile only; a new same-platform login revokes the previous session.

Invites

Purpose: Admin-issued invitations for new residents or guards.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

invited_by

UUID

Required

Foreign key (the inviting Admin)

role

Enum

Required

resident / guard

token

Text

Required

Unique, one-time acceptance token

expires_at

Timestamp

Required

Expiry of the invite token

status

Enum

Required

sent / revoked

Financial Ledger Entries

Purpose: Income/expense entries maintained by the Admin's Financial & Accounting Ledger.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

type

Enum

Required

income / expense

category

Text

Required

Ledger entry category

amount

Numeric

Required

Must be greater than 0

description

Text

Required

Notified to residents verbatim on creation

entry_date

Date

Required

Date of the entry

deleted_at

Timestamp

Optional

Soft-delete marker (only delete mechanism for this table)

Attachments

Purpose: Polymorphic file references for receipts, ledger entries, and notice/poll documents, so file columns are not duplicated per entity.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

owner_type

Text

Required

e.g., ledger_entry, notice — identifies the owning entity type

owner_id

UUID

Required

Identifies the owning row; no DB-level foreign key (service-layer integrity check + periodic orphan-sweep job)

Note: File name, size, MIME type, and storage-path columns are not specified in the provided project documents; only the storage location rule (S3-compatible bucket, never local disk in production) is documented.

Complaints

Purpose: Resident-raised complaints/tickets tracked through the Admin's Kanban-style feed.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

status

Enum

Required

New / In-Progress / Resolved

deleted_at

Timestamp

Optional

Soft-delete marker

Note: The originating resident is linked to a complaint per the flow described in PRD.md Section 4-Resident.VI, but the exact foreign key column name for "raised by" is not specified in the provided project documents beyond the general convention of linking to Society Members.

Complaint Status History

Purpose: Immutable, append-only audit trail of every status change on a complaint.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

complaint_id

UUID

Required

Foreign key to Complaints; CASCADE on delete

status

Enum

Required

New / In-Progress / Resolved

created_at

Timestamp

Required

When the status change occurred; insert-only, never updated

Notices

Purpose: Digital circulars and polls created by the Admin.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

kind

Enum

Required

notice / poll (CHECK: kind = 'poll' OR poll_closes_at IS NULL)

title

Text

Required

Notice/poll title

description

Text

Required

Notice/poll body

poll_closes_at

Timestamp

Conditional

Required if kind = 'poll'; must be in the future at creation time

created_at

Timestamp

Required

Used for feed ordering

deleted_at

Timestamp

Optional

Soft-delete marker

Poll Options

Purpose: Selectable options for a poll-type notice.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

notice_id

UUID

Required

Foreign key to Notices; CASCADE on delete

Business Rule: A poll must have at least 2 options, created atomically with the notice in one transaction, since a database CHECK cannot enforce a minimum child-row count.

Poll Votes

Purpose: Records a resident's vote on a poll option. Never deleted (immutable).

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

poll_option_id

UUID

Required

Foreign key to Poll Options

society_member_id

UUID

Required

Foreign key to Society Members

Note: One vote per resident per poll is a business rule that is not cleanly enforceable at the database level today — this table lacks a denormalized notice_id column, so uniqueness would need a join-based check or a recommended-but-not-yet-applied schema change; it is enforced at the service layer until that change is confirmed.

Notice Views

Purpose: Tracks the first time each resident views a notice (engagement analytics). Never deleted.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

notice_id

UUID

Required

Foreign key to Notices; CASCADE on delete

society_member_id

UUID

Required

Foreign key to Society Members

Constraint: Composite UNIQUE (notice_id, society_member_id) — only the first view is recorded.

Chat Channels

Purpose: The two communication channels per society — Society Square (community) and Official Broadcast.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

channel_type

Enum

Required

community / admin_broadcast

Constraint: Composite UNIQUE (society_id, channel_type) — exactly one channel of each type per society.

Chat Messages

Purpose: Messages posted in a chat channel.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

channel_id

UUID

Required

Foreign key to Chat Channels; CASCADE on delete

sender_id

UUID

Required

Foreign key to Society Members

created_at

Timestamp

Required

Used for chat pagination

deleted_at

Timestamp

Optional

Soft-delete marker

Business Rule (service-layer): If channel_type = admin_broadcast, the sender's role must be admin.

Gate Activity Logs

Purpose: Chronological record of every gate event (guest entries/exits, cab arrivals, delivery/service staff, Move-In/Move-Out scans). Never deleted at the row level, but subject to a documented 90-day retention/deletion policy.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

guest_id

UUID

Conditional

Foreign key to Guests; exactly one of guest_id / approval_request_id must be non-null

approval_request_id

UUID

Conditional

Foreign key to Guest Approval Requests; exactly one of the two must be non-null

occurred_at

Timestamp

Required

Used for activity-feed pagination and retention calculation

Business Rules: Guard access is limited to the assigned gate and the current operational window only; Admin and Landlord may view broader activity reports. Logs are retained for 90 days and deleted afterward; all searches, exports, and access to logs are audited.

Invoices

Purpose: Maintenance/utility bills generated for a society, wing, or individual flat.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

society_member_id

UUID

Required

Foreign key to Society Members

billing_period

Text/Date

Required

The maintenance cycle the invoice covers

total_amount

Numeric

Required

Must be greater than 0

status

Enum

Required

Pending / Paid / Corrected (per the payment-correction transition set)

Constraint: Composite UNIQUE (society_member_id, billing_period) — enforces one maintenance invoice per unit per month. Flagged as potentially conflicting with ad-hoc "specific user" invoicing described in PRD.md Section 4A.VII — unresolved in the source documents.

Delete rule: Not specified in the provided project documents (this table is not listed under either the soft-delete or the no-delete category).

Invoice Line Items

Purpose: The split/breakdown of an invoice (e.g., utility bills to Tenants, repair funds to Landlords).

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

invoice_id

UUID

Required

Foreign key to Invoices; CASCADE on delete

amount

Numeric

Required

Line-item amount

Business Rule: The sum of an invoice's line items must equal invoices.total_amount (service-layer/trigger, not a plain CHECK).

SOS Alerts

Purpose: Emergency/panic alerts triggered by a resident or a guard broadcast. Never deleted (safety audit record).

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

status

Enum

Required

active / resolved

resolved_by

UUID

Optional

Foreign key (Admin/Guard who resolved it)

resolved_at

Timestamp

Optional

When resolved/acknowledged

Note: Whether the Guard's "Two-Way SOS" campus-wide/block-specific broadcast reuses this table (e.g., with a source/scope column) or requires a separate table is not specified in the provided project documents.

Payments

Purpose: Razorpay payment records for invoices, including the correction/audit trail. Never deleted (immutable, audit).

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

invoice_id

UUID

Required

Foreign key to Invoices

razorpay_order_id

Text

Required

Unique — webhook dedup

razorpay_payment_id

Text

Optional

Razorpay payment reference; never logged verbatim

razorpay_signature

Text

Optional

Webhook signature verification value; never logged verbatim

idempotency_key

Text

Required

Unique — webhook dedup

status

Enum

Required

Only these transitions are allowed: Pending → Paid, Paid → Corrected, Corrected → Paid

paid_at

Timestamp

Optional

When the payment completed

Business Rule: Original transaction data is immutable — corrections never modify or delete the original entry; every correction instead creates a new row in Audit Logs, and syncs the receipt/dues/completed-dues state.

Audit Logs

Purpose: Immutable audit record for payment corrections and other tracked actions (e.g., admin reads of DPDP-sensitive data, NOC Vault access). Never deleted.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies

action

Text

Required

e.g., "payment.corrected"

actor

UUID

Required

The user/society member who performed the action

entity_type

Text

Required

The type of entity affected

entity_id

UUID

Required

The affected entity's id

metadata

JSON/JSONB

Optional

Diff/details of the change (e.g., correction reason)

created_at

Timestamp

Required

Used for compliance lookups

Family Members

Purpose: Household directory — family members and live-in domestic help registered by a resident.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_member_id

UUID

Required

Foreign key to Society Members; CASCADE on delete

full_name

Text

Required

Family member's name

relation

Text

Required

Relationship to the resident

age

Integer

Required

Must be between 0 and 120

phone

Text

Optional

Contact number

deleted_at

Timestamp

Optional

Soft-delete marker

Vehicles

Purpose: Registered resident vehicles for parking sticker verification and guard reference.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_member_id

UUID

Required

Foreign key to Society Members; CASCADE on delete

plate_number

Text

Required

Used for guard's plate lookup at the gate

vehicle_type

Text

Optional

Type of vehicle

model

Text

Optional

Vehicle model

deleted_at

Timestamp

Optional

Soft-delete marker

Note: A denormalized society_id column on this table is described as "recommended but not yet applied" — without it, cross-society plate-number uniqueness is enforced only at the service layer.

Guest Approval Requests

Purpose: A guard-initiated guest arrival awaiting the target resident's real-time accept/reject decision.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Required

Foreign key to Societies — required per the general tenant-scoping rule applied to every business table

guest_name

Text

Required

Name of the arriving guest

destination_flat

Text

Required

Target flat/unit

requesting_guard_id

UUID

Required

Foreign key to Society Members (the logging guard)

status

Enum

Required

pending / approved / rejected

version

Integer

Required

Optimistic concurrency column — resolves two devices deciding simultaneously; one authoritative status wins, not last-write-wins

decided_at

Timestamp

Optional

When the resident responded

Business Rules: Only the role-verified target resident can respond (blocked for guards and guests). Decision is atomic and locked after submission ("One Decision Rule"). Duplicate requests from the same guard within 5 minutes return the cached result rather than opening a new decision.

Guests

Purpose: Resident pre-registered guests with a time-boxed, single-use QR code.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_member_id

UUID

Required

Foreign key to Society Members (the pre-registering resident)

qr_token

Text

Required

Unique, signed/short-lived token — never raw guest data

valid_from

Timestamp

Required

Start of the valid entry window

valid_until

Timestamp

Required

End of the valid entry window; must be greater than valid_from

used_at

Timestamp

Optional

Set on first successful scan, making the token single-use

Notifications

Purpose: Cross-cutting Notification Hub entries for Admin, Resident, and Guard.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_member_id

UUID

Required

Foreign key to Society Members (the recipient)

type

Enum

Required

finance / notice / poll / guest / sos / chat

read_at

Timestamp

Optional

When the recipient marked it read

created_at

Timestamp

Required

Used for "unread-first, newest-first" ordering

deleted_at

Timestamp

Optional

Soft-delete marker

Emergency Contacts

Purpose: Local emergency service directory (hospitals, police, fire, pharmacies) — society-specific and/or platform-wide defaults.

Column

Data Type

Required/Optional

Description

id

UUID

Required

Primary key, server-generated

society_id

UUID

Optional

Nullable — allows platform-wide default contacts alongside per-society ones

deleted_at

Timestamp

Optional

Soft-delete marker

Note: Specific contact fields (name, phone number, category such as hospital/police/fire/pharmacy) are described in PRD.md Section 4A.VIII but their exact column names are not specified in the provided project documents.

Modules Without a Specified Schema

The revised PRD.md introduced three modules for which no Database Design update was supplied in any source document. Per the strict "do not invent tables" rule, no table or column structure is proposed for these; they are named here only so their absence is explicit and traceable:

Module

PRD Reference

Schema Status

Tenancy Governance (Tenant Governance Dashboard, Digital Rental Onboarding, Remote Property Tax & NOC Vault)

PRD.md Section 4-Resident Landlord X/XI, Section 4-Resident Tenant XII

Not specified in the provided project documents

Move-In / Move-Out (NOC Management, Gate Pass request/scan)

PRD.md Section 4A.X, Section 4-Resident Tenant XIII, Section 4-Guard.V

Not specified in the provided project documents

Amenity Rental Manager (amenities, bookings)

PRD.md Section 4A.XI

Not specified in the provided project documents

Out of scope (named only, zero feature/field detail given): Vendor directory and Staff attendance (Rules.md Section 11, "Known Gaps to Track").

3. Relationships (ER Mapping)

Societies
    ↓
Society Members  ← Users
    ↓
    ├── Invites
    ├── Family Members
    ├── Vehicles
    ├── Guests
    ├── Guest Approval Requests
    ├── Complaints → Complaint Status History
    ├── Financial Ledger Entries → Attachments
    ├── Notices → Poll Options → Poll Votes
    │         └→ Notice Views
    │         └→ Attachments
    ├── Chat Channels → Chat Messages
    ├── Invoices → Invoice Line Items
    │        └→ Payments → Audit Logs
    ├── Gate Activity Logs ← Guests / Guest Approval Requests
    ├── SOS Alerts
    └── Notifications

Emergency Contacts — optionally linked to Societies (nullable society_id
for platform-wide defaults); otherwise a standalone reference table.

In simple English:

A Society is the top-level tenant. Everything else belongs to a society, directly or through a Society Member.

A User becomes a Society Member once they select a role and are approved. A founding Admin becomes an approved member only after consuming the Platform Super Admin-issued activation invitation.

A Society Member (resident) owns Family Members, Vehicles, Guests (pre-registered QR entries), and can raise Complaints and be the recipient of Notifications.

A Complaint has many Complaint Status History entries (its audit trail).

A Financial Ledger Entry can have Attachments (receipts); the same Attachments table is reused by Notices.

A Notice can have many Poll Options (if it is a poll); each Poll Option can have many Poll Votes; a Notice also has many Notice Views.

A Chat Channel belongs to a Society and has many Chat Messages.

An Invoice belongs to a Society Member and has many Invoice Line Items; an Invoice is paid through one or more Payments; a Payment correction creates an Audit Log entry.

A Gate Activity Log entry is linked to either a Guest (pre-registered QR scan) or a Guest Approval Request (guard-initiated walk-in), never both.

SOS Alerts and Notifications are linked back to the Society and the Society Member respectively.

3.1 Entity-Relationship Diagram (Visual)

Added technical visualization of Section 3's relationship map above. This diagram does not introduce any table, column, or relationship beyond what is already documented in Section 2 and Section 3 — it only renders the same relationships in standard ER notation for readability.

erDiagram
    SOCIETIES ||--o{ SOCIETY_MEMBERS : "has"
    USERS ||--o{ SOCIETY_MEMBERS : "becomes"
    SOCIETY_MEMBERS ||--o{ SOCIETY_MEMBERS : "decided_by (self-ref, SET NULL)"
    SOCIETIES ||--o{ INVITES : "issues"

    SOCIETIES ||--o{ FINANCIAL_LEDGER_ENTRIES : "has"
    FINANCIAL_LEDGER_ENTRIES ||--o{ ATTACHMENTS : "owner_type = ledger_entry (no DB FK)"
    NOTICES ||--o{ ATTACHMENTS : "owner_type = notice (no DB FK)"

    SOCIETIES ||--o{ COMPLAINTS : "has"
    COMPLAINTS ||--o{ COMPLAINT_STATUS_HISTORY : "has (CASCADE)"

    SOCIETIES ||--o{ NOTICES : "has"
    NOTICES ||--o{ POLL_OPTIONS : "has, if kind=poll (CASCADE)"
    POLL_OPTIONS ||--o{ POLL_VOTES : "receives"
    SOCIETY_MEMBERS ||--o{ POLL_VOTES : "casts"
    NOTICES ||--o{ NOTICE_VIEWS : "tracked by (CASCADE)"
    SOCIETY_MEMBERS ||--o{ NOTICE_VIEWS : "views"

    SOCIETIES ||--o{ CHAT_CHANNELS : "has"
    CHAT_CHANNELS ||--o{ CHAT_MESSAGES : "contains (CASCADE)"
    SOCIETY_MEMBERS ||--o{ CHAT_MESSAGES : "sends"

    SOCIETIES ||--o{ GATE_ACTIVITY_LOGS : "logs"
    GUESTS ||--o{ GATE_ACTIVITY_LOGS : "scanned (nullable, XOR)"
    GUEST_APPROVAL_REQUESTS ||--o{ GATE_ACTIVITY_LOGS : "walk-in logged (nullable, XOR)"

    SOCIETIES ||--o{ INVOICES : "bills"
    SOCIETY_MEMBERS ||--o{ INVOICES : "owes"
    INVOICES ||--o{ INVOICE_LINE_ITEMS : "splits into (CASCADE)"
    INVOICES ||--o{ PAYMENTS : "paid via"
    SOCIETIES ||--o{ AUDIT_LOGS : "records"

    SOCIETIES ||--o{ SOS_ALERTS : "has"

    SOCIETY_MEMBERS ||--o{ FAMILY_MEMBERS : "registers (CASCADE)"
    SOCIETY_MEMBERS ||--o{ VEHICLES : "registers (CASCADE)"

    SOCIETIES ||--o{ GUEST_APPROVAL_REQUESTS : "receives"
    SOCIETY_MEMBERS ||--o{ GUEST_APPROVAL_REQUESTS : "logs (requesting guard)"
    SOCIETY_MEMBERS ||--o{ GUESTS : "pre-registers"

    SOCIETY_MEMBERS ||--o{ NOTIFICATIONS : "receives"

    SOCIETIES |o--o{ EMERGENCY_CONTACTS : "optional (nullable society_id)"

Reading notes on the diagram:

||--o{ marks a mandatory-one-to-many relationship (parent required, children optional/many); |o--o{ marks the one nullable relationship (Emergency Contacts, since society_id is optional to allow platform-wide defaults).

The ATTACHMENTS links are drawn even though they are not real database foreign keys — the diagram labels both as "no DB FK" to keep this consistent with Section 5, which documents Attachments as a service-layer-enforced polymorphic relationship, not a referential-integrity one.

GATE_ACTIVITY_LOGS shows two inbound relationships marked "XOR" because exactly one of guest_id / approval_request_id must be non-null per row (Section 6 constraint) — never both, never neither.

SOCIETY_MEMBERS → SOCIETY_MEMBERS is the self-referencing decided_by column (the approving Admin), not a second table.

4. Primary Keys Strategy

UUID (version 4, server-generated) is the primary key type for all 29 core tables (TRD.md Section 9, "Entity integrity | All 29 core tables | UUID PK, NOT NULL, server-generated").

Why UUID: UUIDs are not natural keys, which avoids exposing sequential/guessable identifiers (relevant for QR tokens, invite tokens, and payment references) and works cleanly in a multi-tenant system where IDs must never collide across societies.

Which tables: Every table listed in Section 2 uses a UUID primary key — Societies, Users, Society Members, Invites, Financial Ledger Entries, Attachments, Complaints, Complaint Status History, Notices, Poll Options, Poll Votes, Notice Views, Chat Channels, Chat Messages, Gate Activity Logs, Invoices, Invoice Line Items, SOS Alerts, Payments, Audit Logs, Family Members, Vehicles, Guest Approval Requests, Guests, Notifications, and Emergency Contacts.

5. Foreign Keys Strategy

(Only relationships explicitly present in the source documents — 30 named foreign-key relationships plus one polymorphic relationship, per TRD.md Section 9.)

Society Members → belongs to Societies

Society Members → belongs to Users

Society Members.decided_by → self-references Society Members (SET NULL on delete)

Invites → belongs to Societies

Financial Ledger Entries → belongs to Societies

Attachments → polymorphic owner (owner_type + owner_id) — no database-level foreign key; enforced at the service layer with a periodic orphan-sweep job

Complaints → belongs to Societies

Complaint Status History → belongs to Complaints (CASCADE)

Notices → belongs to Societies

Poll Options → belongs to Notices (CASCADE)

Poll Votes → belongs to Poll Options

Poll Votes → belongs to Society Members

Notice Views → belongs to Notices (CASCADE)

Notice Views → belongs to Society Members

Chat Channels → belongs to Societies

Chat Messages → belongs to Chat Channels (CASCADE)

Chat Messages → belongs to Society Members (sender)

Gate Activity Logs → belongs to Societies

Gate Activity Logs → belongs to Guests (nullable, one of two required)

Gate Activity Logs → belongs to Guest Approval Requests (nullable, one of two required)

Invoices → belongs to Societies

Invoices → belongs to Society Members

Invoice Line Items → belongs to Invoices (CASCADE)

SOS Alerts → belongs to Societies

Payments → belongs to Invoices

Audit Logs → belongs to Societies

Family Members → belongs to Society Members (CASCADE)

Vehicles → belongs to Society Members (CASCADE)

Guest Approval Requests → belongs to Societies

Guest Approval Requests → belongs to Society Members (requesting guard)

Guests → belongs to Society Members

Notifications → belongs to Society Members

Emergency Contacts → optionally belongs to Societies (nullable)

Default rule: RESTRICT is the default delete behavior for anything financial, safety, or audit-related. CASCADE is used only for true weak entities: Society Members → Family Members, Society Members → Vehicles, Invoices → Invoice Line Items, Complaints → Complaint Status History, Notices → Poll Options, Poll Options → Poll Votes, Notices → Notice Views, Chat Channels → Chat Messages.

ON UPDATE rule: Not specified in the provided project documents for any foreign key.

6. Constraints

(Only constraints explicitly present in the source documents.)

Societies

pincode → must match ^[0-9]{6}$

structure_config → must be a JSON object

Users

phone → UNIQUE, NOT NULL

email → UNIQUE (only when present)

password_hash → NOT NULL (pending confirmation of auth mechanism); minimum 8 characters, 1 number, 1 special character

Society Members

(society_id, user_id, unit_id) → partial UNIQUE where unit_id IS NOT NULL — prevents duplicate resident requests for the same Unit

(society_id, user_id, role) → partial UNIQUE where unit_id IS NULL — prevents duplicate Admin/Guard memberships

unit_id → required only when role = resident; tenant-safe FK to society_units

Invites

token → UNIQUE

Financial Ledger Entries

amount → NOT NULL, must be greater than 0

Notices

poll_closes_at → NOT NULL only when kind = 'poll'; must be a future date/time at creation

Poll Options

A poll (Notice) must have at least 2 associated Poll Options (enforced at the service layer, not a database CHECK)

Notice Views

(notice_id, society_member_id) → composite UNIQUE

Chat Channels

(society_id, channel_type) → composite UNIQUE

Gate Activity Logs

Exactly one of guest_id / approval_request_id must be non-null

Invoices

total_amount → NOT NULL, must be greater than 0

(society_member_id, billing_period) → composite UNIQUE (flagged as potentially unresolved for ad-hoc invoicing)

Invoice Line Items

Sum of all line-item amounts for an invoice must equal the invoice's total_amount (service-layer/trigger enforced)

Payments

razorpay_order_id → UNIQUE

idempotency_key → UNIQUE

status → limited to the transitions Pending → Paid, Paid → Corrected, Corrected → Paid

Family Members

age → must be between 0 and 120

Guests

qr_token → UNIQUE

valid_until → must be greater than valid_from

Guest Approval Requests

version → used for optimistic concurrency (must increment on each decision write)

General

All enum-typed fields must contain only the declared set of values (database rejects otherwise).

7. Indexing Strategy

(Only indexes explicitly documented, TRD.md Section 17.)

Society Members

Partial UNIQUE (society_id, user_id, unit_id) for resident auth/request resolution; partial UNIQUE (society_id, user_id, role) for Admin/Guard

Users

phone (unique)

email (unique, partial)

Invoices

(society_member_id, billing_period) — unique

(society_id, status) — admin overdue screen, resident dues screen

Payments

razorpay_order_id (unique)

idempotency_key (unique) — webhook dedup

Gate Activity Logs

(society_id, occurred_at descending) — activity feed pagination

Chat Messages

(channel_id, created_at descending) — chat pagination

Notifications

(society_member_id, read_at, created_at descending) — unread-first hub query

Complaints

(society_id, status) — admin status filtering

Notices

(society_id, kind, created_at descending) — feed + poll filtering

Guests

qr_token (unique) — O(1) scan validation

Vehicles

plate_number — guard plate lookup (a recommended, not-yet-applied denormalized society_id column would strengthen this)

SOS Alerts

(society_id, status) — active-alerts dashboard

Audit Logs

(society_id, created_at descending)

(entity_type, entity_id) — compliance lookups

General rule: Every table carrying a society_id column receives a B-tree index on it, since virtually every query is tenant-scoped first. Every foreign key receives a supporting index, since PostgreSQL does not automatically index the referencing side of a foreign key.

8. Migration Strategy

Tooling: Drizzle ORM's migration tooling manages all schema changes, consistent with the documented ORM choice (TRD.md Section 1; BackendArchitecture.md Section 13).

Version Control: The schema lives in source control under the database layer (db/), so every change is tracked and reviewable alongside application code (BackendArchitecture.md Section 4).

Safe Migration Process: Schema changes must stay aligned with the already-agreed schema; any deviation is flagged and discussed before being applied (Rules.md Sections 5, 12). AI-assisted development must not change the schema, auth model, or tenancy design without explicit confirmation, since these are foundational and expensive to unwind later (Rules.md Section 8). AI-assisted work should ask before deleting or overwriting existing migrations — additive changes are the default; destructive ones need confirmation.

Exact migration commands, environments, or rollback tooling: Not specified in the provided project documents.

9. Backup Strategy

Not specified in the provided project documents. None of the five source documents describe a backup schedule, retention period, or restore-testing process. The only retention-related rule documented is functional, not a backup policy: Gate Activity Logs are retained for 90 days and then deleted, with all searches, exports, and access to those logs audited (PRD.md Section 4A.VI; Rules.md Section 9).

Daily backups: Not specified in the provided project documents.

Weekly backups: Not specified in the provided project documents.

Restore testing: Not specified in the provided project documents.

Backup retention: Not specified in the provided project documents.

10. Database Best Practices

Soft delete where documented: Applied as the only delete mechanism for Societies, Users, Family Members, Vehicles, Financial Ledger Entries, Complaints, Notices, Chat Messages, Emergency Contacts, and Notifications (via a deleted_at column).

No delete for financial/safety/audit data: Payments, Audit Logs, Complaint Status History, Gate Activity Logs, SOS Alerts, Poll Votes, and Notice Views are never deleted at the row level — hard delete is not used anywhere in this design.

Tenant scoping on every business table: A society_id column is present and enforced in every query on every business table — no cross-tenant data leaks, ever.

UUID usage: Every table uses a server-generated UUID primary key rather than a natural key.

Foreign key integrity: Database-level foreign keys are used everywhere a relationship exists, except the one documented polymorphic relationship (Attachments), which is enforced at the service layer instead, with a periodic orphan-sweep job.

Immutable audit trails: Payment corrections, complaint status changes, and DPDP-sensitive-data reads are captured as new, additive audit rows rather than overwriting the original record.

Avoid duplicate data: Files are referenced through a single shared Attachments table rather than duplicating file columns across every entity that can carry an attachment.

Consistent naming and parameterized access: All database access goes through Drizzle's query builder — no raw SQL string concatenation — to keep naming and query construction consistent and to prevent SQL injection.

Audit timestamps: Timestamp columns (created_at, occurred_at, entry_date, decided_at, paid_at, read_at) are used wherever the source documents describe time-based ordering, retention, or audit needs.

11. Normalization Analysis (1NF, 2NF, 3NF) & Denormalization Logic

Unlike Sections 1–10, which strictly extract what the five source documents state, this section is an added technical analysis — it evaluates the schema already documented in Section 2 against standard normalization theory and explains where the schema deliberately departs from strict normal form, and why. No new table or column is introduced here.

1NF — Atomic Columns, No Repeating Groups

A table is in 1NF when every column holds a single atomic value (no arrays/repeating groups packed into one field) and every row is uniquely identifiable.

Satisfied across all 29 core tables: every table has a single-column UUID primary key (Section 4), and there are no comma-separated or array-packed columns anywhere in Section 2.

Documented exceptions, and why they're acceptable: societies.structure_config and audit_logs.metadata are JSON/JSONB columns. Strictly speaking, a JSON blob is not "atomic" in the classical 1NF sense. These two are treated as deliberate, documented exceptions rather than violations, because:

structure_config is retained only for backward-compatible display/settings metadata. Blocks, Wings, and Units are normalized in society_blocks, society_wings, and society_units; relational workflows must not read their source of truth from this JSON.

audit_logs.metadata stores a free-form diff/correction-reason payload that is written once and read for compliance review, never queried relationally (e.g., never filtered by an individual field inside the JSON) per anything documented — so normalizing it into child rows would add joins for no query benefit.

2NF — No Partial Dependency on Part of the Key

2NF only becomes a concern when a table has a composite primary key and some non-key column depends on only part of that key.

Trivially satisfied everywhere: every one of the 29 core tables uses a single-column UUID surrogate key (Section 4) — there is no composite primary key anywhere in this schema, so partial-key dependency cannot occur. Composite structures such as the partial resident membership uniqueness on (society_id, user_id, unit_id), (notice_id, society_member_id) on Notice Views, and (society_id, channel_type) on Chat Channels are unique constraints, not primary keys.

3NF — No Transitive Dependency (Non-Key Columns Depend Only on the Key)

3NF asks: does every non-key column depend on the whole key and nothing but the key, or does it actually depend on another non-key column?

Tables that cleanly hold 3NF: Societies, Users, Invites, Complaints, Complaint Status History, Notices, Poll Options, Poll Votes, Notice Views, Chat Channels, Chat Messages, Gate Activity Logs, SOS Alerts, Family Members, Guest Approval Requests, Guests, Notifications, Emergency Contacts — in each, every column describes only the entity named by that row's own primary key, with no column that is really "about" a different row.

Deliberate departures from strict 3NF (i.e., intentional denormalization), documented in Section 2:

Table / Column

What 3NF would say

Why the schema denormalizes anyway

invoices.total_amount

Should be computed on demand from SUM(invoice_line_items.amount), not stored redundantly on the parent

Stored directly on Invoices for fast reads (dues screens, receipts) without a join + aggregation on every request; kept in sync via a service-layer/trigger rule requiring the sum to always equal total_amount (Section 6)

vehicles.society_id (recommended, not yet applied)

society_id is derivable transitively via society_member_id → society_members.society_id, so storing it again on Vehicles is redundant

Flagged in Section 2/7 as a recommended denormalization specifically so the Guard's plate-number lookup can filter by society_id directly, instead of joining through Society Members on every gate scan — a tenant-isolation and latency trade, not an oversight

poll_votes.notice_id (recommended, not yet applied)

notice_id is derivable transitively via poll_option_id → poll_options.notice_id, so storing it again on Poll Votes is redundant

Flagged in Section 2 as the missing piece that would let "one vote per resident per poll" be enforced with a plain composite UNIQUE constraint instead of a join-based check

attachments (owner_type + owner_id)

A normalized design would give each attachable entity (Ledger Entries, Notices) its own dedicated attachment table or a proper foreign key

Deliberately polymorphic to avoid duplicating file-reference columns across every entity that can carry a file; the trade is giving up database-level referential integrity for that one table (service-layer check + orphan-sweep job instead)

Summary: The core transactional schema sits at 3NF. Every place it steps away from 3NF is a small, explicitly named, and already-documented decision (either already applied, like invoices.total_amount, or explicitly flagged as "recommended, not yet applied," like the two derivable-column cases) — not an accidental design gap. The guiding logic in every case is the same: normalize by default; denormalize only a single, specific column when a real, high-frequency query path (gate scan, dues screen, vote-uniqueness check) would otherwise require an extra join on every request.

12. Performance & Scalability: 100K vs 10M Records

This section is also an added technical analysis rather than a literal extraction from the source documents — it takes the indexing strategy already documented in Section 7 and the keyset-pagination requirement already referenced from TRD.md Section 17, and reasons about how the same schema behaves at two different data volumes. Where a recommendation goes beyond what the source documents specify, it is called out explicitly.

Why 100K vs 10M matters here

Most tables in this schema are bounded by the number of societies and residents (Societies, Users, Society Members, Invoices) — these grow slowly and predictably. A smaller set of tables are event-logging tables that grow with activity, not headcount: Gate Activity Logs, Notifications, Chat Messages, Payments, Audit Logs, Poll Votes, Notice Views. These are the tables where the difference between 100K and 10M rows actually changes the right design decision.

At ~100K rows (early-stage, single-region, moderate number of societies)

The documented indexes (Section 7) are sufficient on their own — a B-tree on (society_id, occurred_at DESC) or (society_id, status) comfortably serves both point lookups and feed pagination with no special tuning.

OFFSET-based pagination, if it were used instead of the documented keyset approach, wouldn't yet be painful at this size — but the schema already commits to keyset pagination (TRD.md Section 17), so this isn't a live risk either way.

A single primary PostgreSQL instance handles both transactional (writes: gate scans, payments, chat) and reporting-style (Admin's broader activity reports) queries without contention.

JSONB columns (structure_config, metadata) don't need a GIN index — sequential scans over a few thousand society rows or audit rows are effectively instant.

The 90-day Gate Activity Log retention rule (PRD.md Section 4A.VI) can be implemented as a simple scheduled DELETE WHERE occurred_at < now() - interval '90 days' job without meaningfully affecting table bloat or autovacuum.

Autovacuum defaults are fine; no partitioning, caching layer, or read replica is necessary yet.

At ~10M rows (mature, multi-society, multi-year activity history)

At this volume, the event-logging tables are the ones under pressure — not the tenant/master tables:

Retention must move from DELETE to partition-drop. A row-by-row DELETE WHERE occurred_at < ... job against 10M+ Gate Activity Log rows generates heavy WAL traffic and leaves large amounts of dead tuple bloat for autovacuum to clean up, which competes with live traffic. Range-partitioning gate_activity_logs by month on occurred_at, and enforcing the 90-day retention rule by dropping whole expired partitions, turns an O(n) delete-and-vacuum operation into an O(1) DROP PARTITION — this is a scaling recommendation, not something specified in the source documents.

Keyset pagination stops being "nice to have" and becomes load-bearing. OFFSET-based pagination degrades roughly linearly with offset depth because PostgreSQL still has to scan and discard every skipped row; at 10M rows, a resident scrolling deep into Chat Messages or an Admin paging through Gate Activity Logs on an OFFSET-based query would time out in practice. The schema already specifies keyset pagination (TRD.md Section 17) — at this scale that choice is the difference between the feature working and not.

Soft-deleted rows need a partial index. Tables like Notifications and Financial Ledger Entries use deleted_at for soft delete. At 10M rows, an index that doesn't exclude soft-deleted rows forces the planner to filter them out at query time; a partial index (WHERE deleted_at IS NULL) keeps the "unread-first, newest-first" Notification Hub query (Section 7) fast without scanning rows that will never be shown again.

Immutable/no-delete tables (Payments, Audit Logs, Poll Votes, Notice Views) grow forever by design — the documents are explicit these are never hard-deleted. At 10M+ rows, that's fine for the documented compliance-lookup index (entity_type, entity_id), but it argues for time-based partitioning purely for storage-tier reasons (moving old partitions to cheaper/cold storage) — not for deletion, since the documents never permit deleting these rows.

Read/write separation becomes worth considering. Real-time flows (SOS alerts, guest approval decisions, gate scans) are latency-sensitive writes; Admin/Landlord "broader activity reports" (Section 2, Gate Activity Monitor) are read-heavy and can tolerate slight staleness. At 100K rows a single instance serves both fine; at 10M rows, routing reporting-style reads to a replica avoids report queries competing with the SOS/gate-scan write path.

A cache layer becomes worth it for hot, repeated aggregates — e.g., unread notification counts, live poll tallies, the emergency contact directory. These are read far more often than they change; at 10M rows recomputing them from the base tables on every request is wasteful, whereas at 100K rows it's negligible. This is a forward-looking recommendation, not something the source documents specify.

Backup approach needs to change. Section 9 already notes backup strategy is unspecified in the source documents. Worth flagging here: a nightly logical dump (pg_dump) that's perfectly workable at 100K rows becomes impractical at 10M+ rows (dump duration, storage, restore time); continuous physical/WAL-based backup with point-in-time recovery is the practical requirement at that scale. This is an operational recommendation, not a documented requirement.

Tenant growth pattern matters for which scaling lever to pull. Because every business table is society_id-scoped (Section 10), row growth to 10M is expected to come from many societies each contributing a modest, steady stream of gate scans/messages/notifications over time — not from one outsized tenant. That makes time-based partitioning of the event-logging tables the right first lever. Tenant-based sharding (splitting societies across multiple databases) would only become relevant if a single society's data volume badly outgrows the rest, which nothing in the source documents suggests is the expected shape of growth.

Net takeaway

The schema's existing choices — UUID surrogate keys, tenant-scoped society_id indexes on every business table, and mandated keyset pagination — already point toward good scaling behavior. The gap between 100K and 10M rows is concentrated in a small set of append-heavy, time-ordered tables (Gate Activity Logs, Notifications, Chat Messages, Payments, Audit Logs), where the fix is consistently the same pattern: partition by time, retain via partition-drop instead of row-by-row delete, and keep hot dashboard aggregates in a cache rather than recomputing them per request.

This Database Design Document is derived strictly from PRD.md, TRD.md, Rules.md, the User Flow & Navigation Document, and BackendArchitecture.md. No table, column, relationship, or constraint has been added beyond what these five documents state; every point they leave open is marked "Not specified in the provided project documents." Sections 3.1, 11, and 12 are exceptions to that rule by design — they are added technical analysis (ER visualization, normalization review, and scale reasoning) built on top of the documented schema, and are labeled as such at the top of each.
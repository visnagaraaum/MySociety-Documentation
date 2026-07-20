# MySociety — Database Design Document
*(Society Management SaaS — pre-implementation architecture, derived from PRD.md and RULES.md)*

---

# 1. Requirement Analysis

## 1.1 Modules identified
1. **Identity & Access** — users, roles, society membership, onboarding/join-requests, invites
2. **Society Configuration** — society profile, address, structure, settings
3. **Finance** — ledger (income/expense), invoices, split maintenance bills, payments (Razorpay), dues
4. **Complaints** — raise, track, resolve
5. **Notices & Polls** — announcements, polls with voting, view/engagement tracking
6. **Communication** — society-wide chat, admin-only broadcast channel
7. **Gate & Visitor Management** — guard-logged guests (real-time approval), resident-pre-registered guests (QR), activity/directory log
8. **Safety** — SOS alerts, emergency services directory
9. **Notifications** — cross-cutting hub feeding every module above
10. **Family & Assets** — resident family members, vehicles
11. **Audit/Compliance** — audit trail, DPDP-aligned retention

## 1.2 User roles
`admin` (Secretary/Admin), `resident`, `guard` (Security). A single **person** (user) may in theory belong to more than one society or hold different roles in different societies (e.g., a secretary in one society who is a resident of another) — RULES.md doesn't forbid this, so the design keeps **identity** (`users`) separate from **role-in-a-society** (`society_members`).

## 1.3 Business rules pulled from PRD/RULES
- Every table needs a `society_id` tenant column; no cross-tenant leaks (RULES §5).
- Role + society ID must be present in every auth payload (RULES §4).
- QR codes for guests must be single-use / time-boxed, never static (RULES §6).
- Financial entries must notify residents; money flows go through Razorpay only, no raw card data stored (RULES §4, §9).
- Guest/visitor data is a sensitive third-party category needing a defined retention window (RULES §9, DPDP Act 2023).
- i18n (EN/HI/GU) is a UI-layer concern, not a schema concern, but any user-facing enum label needs a translation key rather than a hardcoded string.

## 1.4 Hidden entities (not explicit in PRD but required to satisfy the described behavior)
- **Attachments** — the PRD describes attaching a receipt/document to expenses, notices, and complaints; this repeated need is modeled once as a polymorphic entity rather than three duplicated file columns.
- **Notifications** — the "resident gets notified" language recurs in finance, notices, guest-approval, and SOS; a single notification hub table backs the "notification hub" screens for both resident and guard.
- **Join Requests** — PRD describes resident/guard requesting to join a society by name, pending admin approval. This is a *status* on membership, not a separate concept, so it's folded into `society_members.status`.
- **Complaint status history** — PRD says residents can see "in process" complaints; a single `status` column can't show *when* it changed or *who* changed it, so a history table is added.
- **Notice views** — PRD explicitly asks to track "how many residents saw them."
- **Gate activity log** — distinct from `guests` (a guest *record*) — this is the actual entry/exit *event* log the PRD calls "activity page."
- **Emergency contacts directory** — could be global (same for all societies) or per-society; modeled as per-society with a nullable override so admins can add local numbers while a platform-wide default list exists.
- **Audit log** — not named in PRD, but required to satisfy "financial details... admin/secretary only" and DPDP accountability.

## 1.5 Missing requirements / open questions (flagged per RULES §8 — "ask, don't invent")
- PRD doesn't specify who can *delete* a complaint, notice, or ledger entry, or whether deletion is ever allowed (assume **soft delete only**, admin-restricted — flagged for confirmation).
- No explicit multi-society-per-user rule is stated; assumed **allowed** (see §1.2) — flagged for confirmation, since it affects the primary key of `society_members`.
- No retention period is given for guest/visitor data — DPDP requires *a* defined window; a placeholder of 90 days is proposed, not decided.
- PRD doesn't say whether a resident can have multiple units/flats in the same society (e.g., owns 2 flats). Assumed **yes**, one `society_members` row can represent one unit, so an owner with 2 flats has 2 rows — flagged for confirmation since it changes how "resident" maps to "unit."
- Vendor directory and staff attendance are listed only in RULES §11 "Known Gaps," with no feature detail in PRD — **out of scope for this schema pass**, no tables designed for them yet.

## 1.6 Edge cases considered
- A guard or resident request to join a society is rejected — history should be visible to the admin.
- A pre-registered guest QR is scanned after expiry — must fail at the read path, not depend on the guard remembering the expiry.
- A resident deletes their account — family members, vehicles, and their invoices/payments must not vanish (financial history is regulatory), so this is a soft delete cascading concern, not a hard delete.
- Two devices approve/reject a guest request simultaneously — the request needs a single authoritative status with optimistic concurrency (a `version` column), not last-write-wins silently.
- A poll with no options — must be prevented at the service layer, but the schema should make "poll notice with zero options" structurally awkward to catch it (checked in §7 constraints).

---

# 2. Modules → Entities Map

| Module | Entities |
|---|---|
| Identity & Access | `users`, `society_members`, `invites` |
| Society Configuration | `societies` |
| Finance | `financial_ledger_entries`, `invoices`, `invoice_line_items`, `payments` |
| Complaints | `complaints`, `complaint_status_history` |
| Notices & Polls | `notices`, `poll_options`, `poll_votes`, `notice_views` |
| Communication | `chat_channels`, `chat_messages` |
| Gate & Visitor Mgmt | `guests`, `guest_approval_requests`, `gate_activity_logs` |
| Safety | `sos_alerts`, `emergency_contacts` |
| Notifications | `notifications` |
| Family & Assets | `family_members`, `vehicles` |
| Shared/Cross-cutting | `attachments`, `audit_logs` |

---

# 3. Entities — Purpose & Ownership

For each entity: why it exists, module, who creates/updates/deletes/views it.

| Entity | Why it exists | Module | Created by | Updated by | Deleted by | Viewed by |
|---|---|---|---|---|---|---|
| `societies` | Root tenant record — everything scopes to one | Config | Admin (onboarding) | Admin | Platform ops only (soft) | Admin, Resident, Guard (own society) |
| `users` | Global identity, independent of any society | Identity | Self (signup) | Self | Self (soft, GDPR/DPDP erasure) | Self; Admin sees society members |
| `society_members` | Role + status of a user inside one society | Identity | Self (request) or Admin (invite) | Admin (approve/reject/role change) | Admin | Admin (all); self (own row) |
| `invites` | Admin-initiated invite token, vs. self-service join request | Identity | Admin | Admin (revoke) / System (on accept) | Admin | Admin |
| `family_members` | Resident's household, referenced by gate approval flows | Family | Resident | Resident | Resident (soft) | Resident (own), Admin (society) |
| `vehicles` | Resident's vehicles, referenced by gate/security | Family | Resident | Resident | Resident (soft) | Resident (own), Admin, Guard (plate lookup) |
| `attachments` | One reusable file-reference table for receipts/documents/media | Shared | Any authenticated actor per entity type | — (immutable) | Owning-entity's deleter | Whoever can view the owning record |
| `financial_ledger_entries` | Income/expense entries — the society's books | Finance | Admin | Admin | Admin (soft) | Admin only |
| `invoices` | Bill generated for a resident/unit (maintenance, split, ad hoc) | Finance | Admin | Admin (before payment), System (status) | Admin (soft, only if unpaid) | Resident (own), Admin (all) |
| `invoice_line_items` | Line-level breakdown of a split maintenance invoice | Finance | Admin / System | Admin (before payment) | Cascades with invoice | Resident (own), Admin |
| `payments` | Razorpay transaction record against an invoice | Finance | System (webhook) | System | Never (financial record) | Resident (own), Admin |
| `complaints` | Resident-raised issue, tracked to resolution | Complaints | Resident | Admin (status), Resident (details, if open) | Admin (soft) | Resident (own/all per PRD "all complaints"), Admin |
| `complaint_status_history` | Immutable trail of status changes | Complaints | System (on status change) | — (immutable) | Never | Resident, Admin |
| `notices` | Announcement or poll, admin-authored | Notices | Admin | Admin | Admin (soft) | Resident, Admin |
| `poll_options` | Choices for a poll-type notice | Notices | Admin | Admin (before first vote) | Cascades with notice | Resident, Admin |
| `poll_votes` | One resident's vote on one poll | Notices | Resident | Resident (change vote, if allowed) | Resident (retract, if allowed) | Admin (aggregate + per-voter), Resident (own) |
| `notice_views` | Read-receipt for engagement tracking | Notices | System (on view) | — | Never | Admin (aggregate) |
| `chat_channels` | Society-wide group + admin-broadcast channel | Comms | System (on society creation) | Admin (settings) | Never | All society members |
| `chat_messages` | Individual chat message | Comms | Any member (society channel) / Admin only (broadcast channel) | Sender (edit window) | Sender/Admin (soft) | Channel members |
| `guests` | Resident-pre-registered visitor + QR token | Gate | Resident | Resident (before valid_from) | Resident/System (on expiry) | Resident (own), Guard (on scan) |
| `guest_approval_requests` | Guard-initiated real-time ask to a resident | Gate | Guard | Resident (accept/reject) | Never (audit) | Resident, Guard |
| `gate_activity_logs` | The actual entry/exit event record | Gate | Guard / System (on QR scan) | — (immutable) | Never (audit; retention job only) | Admin, Guard, Resident (own visitors) |
| `sos_alerts` | Emergency trigger from resident or guard | Safety | Resident or Guard | Admin/Guard (resolve) | Never (audit) | Admin, Guard, triggering resident |
| `emergency_contacts` | Local emergency services directory | Safety | Admin (per-society) or System (platform default) | Admin | Admin (soft) | All society members |
| `notifications` | Per-user notification feed entry | Notifications | System | Recipient (mark read) | Recipient (soft) | Recipient only |
| `audit_logs` | Who did what, for compliance/debugging | Shared | System | — (immutable) | Never | Admin (own society), Platform ops |

---

# 4. Table Design

> Conventions used throughout: `id` = UUID v4 primary key on every table (safe to expose, no sequential-ID enumeration risk across tenants). All money columns are `NUMERIC(12,2)` in **INR**, stored as decimal rupees (not paise) since Razorpay's SDK already handles paise conversion at the API boundary — flagged as a design decision, confirm before implementation. All timestamps are `TIMESTAMPTZ`, stored UTC.

## 4.1 `societies`
**Purpose:** Root tenant. One row = one residential society.

| Column | Type | Req | Null | Default | Example | Business meaning |
|---|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | `b1e2...` | Tenant key referenced by every other table |
| name | VARCHAR(150) | Y | N | — | "Shreeji Residency" | Display name |
| address_line1 | VARCHAR(255) | Y | N | — | "Plot 12, Nr. Ring Road" | |
| address_line2 | VARCHAR(255) | N | Y | NULL | "Behind XYZ Mall" | |
| city | VARCHAR(100) | Y | N | — | "Ahmedabad" | |
| state | VARCHAR(100) | Y | N | — | "Gujarat" | |
| pincode | VARCHAR(10) | Y | N | — | "380015" | |
| structure_config | JSONB | Y | N | `{}` | `{"wings":["A","B"],"floors":14,"units_per_floor":4}` | Flexible society layout (wings/floors/units) — deliberately denormalized (see §6) |
| default_language | ENUM(`en`,`hi`,`gu`) | Y | N | `en` | `gu` | Default UI language for new members of this society |
| status | ENUM(`active`,`suspended`) | Y | N | `active` | | Platform-level kill switch, not a business status |
| created_at | TIMESTAMPTZ | Y | N | now() | | |
| updated_at | TIMESTAMPTZ | Y | N | now() | | |
| deleted_at | TIMESTAMPTZ | N | Y | NULL | | Soft delete only |

**Keys:** PK `id`. **Constraints:** `pincode` CHECK regex `^[0-9]{6}$`; `structure_config` CHECK `jsonb_typeof(structure_config) = 'object'`.
**Audit columns:** created_at/updated_at/deleted_at — no `created_by` (society is the root, created by the founding admin captured via the first `society_members` row, not a self-reference).

## 4.2 `users`
**Purpose:** One global identity per human, independent of society membership.

| Column | Type | Req | Null | Default | Example | Business meaning |
|---|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | | |
| phone | VARCHAR(15) | Y | N | — | "+919876543210" | Primary login identifier (India-first) |
| email | VARCHAR(255) | N | Y | NULL | "aum@example.com" | Optional, used for receipts |
| password_hash | VARCHAR(255) | Y* | N | — | bcrypt hash | *Required unless OTP-only auth is chosen (flag: confirm auth method) |
| full_name | VARCHAR(150) | Y | N | — | "Aum Patel" | |
| preferred_language | ENUM(`en`,`hi`,`gu`) | Y | N | `en` | | Overrides society default per-user |
| avatar_url | VARCHAR(500) | N | Y | NULL | | |
| phone_verified_at | TIMESTAMPTZ | N | Y | NULL | | OTP verification gate |
| is_active | BOOLEAN | Y | N | true | | Global account kill switch (distinct from per-society status) |
| created_at | TIMESTAMPTZ | Y | N | now() | | |
| updated_at | TIMESTAMPTZ | Y | N | now() | | |
| deleted_at | TIMESTAMPTZ | N | Y | NULL | | DPDP right-to-erasure target |

**Keys:** PK `id`; Unique `phone`; Unique `email` (partial index `WHERE email IS NOT NULL`).
**Validation:** phone E.164 regex; email RFC-5322-lite regex; password min 8 chars/1 number/1 special (enforced at API, not DB, but documented here since it's a business rule).

## 4.3 `society_members`
**Purpose:** The membership + role + status of one user in one society. This is the row auth payloads are built from.

| Column | Type | Req | Null | Default | Example | Business meaning |
|---|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | | |
| society_id | UUID (FK) | Y | N | — | | Tenant scope |
| user_id | UUID (FK) | Y | N | — | | |
| role | ENUM(`admin`,`resident`,`guard`) | Y | N | — | `resident` | Drives dashboard + permissions |
| unit_identifier | VARCHAR(50) | Y (resident) | Y | NULL | "A-402" | Which flat; NULL for admin/guard |
| status | ENUM(`pending`,`approved`,`rejected`,`removed`) | Y | N | `pending` | | Join-request lifecycle |
| requested_at | TIMESTAMPTZ | Y | N | now() | | |
| decided_at | TIMESTAMPTZ | N | Y | NULL | | When admin approved/rejected |
| decided_by | UUID (FK → society_members.id) | N | Y | NULL | | Which admin decided |
| is_primary_contact | BOOLEAN | Y | N | false | | For units with >1 resident row (see §1.6) |
| created_at / updated_at | TIMESTAMPTZ | Y | N | now() | | |

**Keys:** PK `id`. FK `society_id → societies.id` (CASCADE on society soft-delete = block, not cascade — see §7). FK `user_id → users.id`. FK `decided_by → society_members.id` (self-referencing, nullable).
**Constraints:** Composite UNIQUE (`society_id`, `user_id`, `unit_identifier`) — prevents a duplicate pending request for the same unit, while still allowing one user to hold rows in multiple societies or multiple units in the same society (per the open question in §1.5). CHECK: `role = 'resident' OR unit_identifier IS NULL`.

## 4.4 `invites`
**Purpose:** Admin-initiated invite (as opposed to a self-service join request captured directly as a `pending` `society_members` row).

| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| invited_by | UUID (FK → society_members.id) | Y | N | — | admin's membership row |
| phone | VARCHAR(15) | Y | N | — | invitee's number |
| role | ENUM(`resident`,`guard`) | Y | N | `resident` | |
| unit_identifier | VARCHAR(50) | N | Y | NULL | |
| token | VARCHAR(100) | Y | N | random | one-time acceptance token |
| status | ENUM(`sent`,`accepted`,`expired`,`revoked`) | Y | N | `sent` | |
| expires_at | TIMESTAMPTZ | Y | N | now()+7d | |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; Unique `token`. FK `society_id`, `invited_by`.

## 4.5 `family_members`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_member_id | UUID (FK) | Y | N | — | the resident row this family belongs to |
| full_name | VARCHAR(150) | Y | N | — | |
| relation | ENUM(`spouse`,`child`,`parent`,`sibling`,`other`) | Y | N | — | |
| age | SMALLINT | N | Y | NULL | validation: 0–120 |
| phone | VARCHAR(15) | N | Y | NULL | |
| created_at / updated_at / deleted_at | TIMESTAMPTZ | Y/Y/N | N/N/Y | now()/now()/NULL | |

**Keys:** PK `id`; FK `society_member_id → society_members.id` CASCADE on delete (family record has no meaning without the resident).

## 4.6 `vehicles`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_member_id | UUID (FK) | Y | N | — | |
| plate_number | VARCHAR(15) | Y | N | — | "GJ01AB1234" |
| vehicle_type | ENUM(`car`,`bike`,`scooter`,`other`) | Y | N | — | |
| model_name | VARCHAR(100) | N | Y | NULL | |
| created_at / updated_at / deleted_at | TIMESTAMPTZ | | | | |

**Keys:** PK `id`; FK `society_member_id` CASCADE; Composite UNIQUE (`society_id` via join, `plate_number`) enforced at service layer (plate format varies, no clean DB-level cross-table unique without a denormalized `society_id` copy — flagged: consider adding a denormalized `society_id` column here purely to support this uniqueness + guard-lookup index).

## 4.7 `attachments`
**Purpose:** Single reusable file-reference table (see §1.4) instead of duplicating file columns on ledger/notices/complaints/chat.

| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | tenant scope even though owner entity also has it — denormalized for direct query/index |
| owner_type | ENUM(`ledger_entry`,`notice`,`complaint`,`chat_message`,`invoice`) | Y | N | — | polymorphic discriminator |
| owner_id | UUID | Y | N | — | no DB-level FK possible (polymorphic) — enforced at service layer |
| file_url | VARCHAR(500) | Y | N | — | S3/R2 object URL |
| file_type | VARCHAR(50) | Y | N | — | "application/pdf" |
| uploaded_by | UUID (FK → society_members.id) | Y | N | — | |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`. **Note:** polymorphic `owner_id` sacrifices referential integrity for reuse — a known, accepted trade-off (see §7 for the mitigation: a service-layer check + a periodic orphan-sweep job).

## 4.8 `financial_ledger_entries`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| type | ENUM(`income`,`expense`) | Y | N | — | |
| category | VARCHAR(100) | Y | N | — | "Maintenance", "Electricity", "Repairs" |
| amount | NUMERIC(12,2) | Y | N | — | CHECK `amount > 0` |
| description | TEXT | Y | N | — | |
| entry_date | DATE | Y | N | today | when the transaction occurred (not row create time) |
| created_by | UUID (FK → society_members.id) | Y | N | — | admin who logged it |
| created_at / updated_at / deleted_at | TIMESTAMPTZ | | | | |

**Keys:** PK `id`; FK `society_id`, `created_by`.

## 4.9 `invoices`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| society_member_id | UUID (FK) | Y | N | — | the resident/unit billed |
| billing_period | VARCHAR(7) | Y | N | — | "2026-07" (YYYY-MM) |
| total_amount | NUMERIC(12,2) | Y | N | — | CHECK `> 0` |
| due_date | DATE | Y | N | — | |
| status | ENUM(`draft`,`issued`,`paid`,`overdue`,`cancelled`) | Y | N | `draft` | |
| generated_by | UUID (FK → society_members.id) | Y | N | — | admin |
| created_at / updated_at | TIMESTAMPTZ | | | | |

**Keys:** PK `id`; FK `society_id`, `society_member_id`, `generated_by`. UNIQUE (`society_member_id`, `billing_period`) — one maintenance invoice per unit per month (business rule; ad-hoc invoices use a NULL-safe variant — flagged as an assumption to confirm, since PRD allows "specific user" invoices which may not map 1:1 to a monthly cycle).

## 4.10 `invoice_line_items`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| invoice_id | UUID (FK) | Y | N | — | |
| label | VARCHAR(150) | Y | N | — | "Maintenance", "Sinking Fund", "Late Fee" |
| amount | NUMERIC(12,2) | Y | N | — | |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; FK `invoice_id` CASCADE. Business rule (enforced in service layer + trigger): `SUM(line_items.amount) = invoice.total_amount`.

## 4.11 `payments`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| invoice_id | UUID (FK) | Y | N | — | |
| razorpay_order_id | VARCHAR(100) | Y | N | — | |
| razorpay_payment_id | VARCHAR(100) | N | Y | NULL | filled on success |
| razorpay_signature | VARCHAR(255) | N | Y | NULL | for webhook verification |
| amount | NUMERIC(12,2) | Y | N | — | |
| status | ENUM(`created`,`success`,`failed`,`refunded`) | Y | N | `created` | |
| idempotency_key | VARCHAR(100) | Y | N | — | prevents duplicate webhook processing (RULES §7) |
| paid_at | TIMESTAMPTZ | N | Y | NULL | |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; FK `invoice_id`. UNIQUE `razorpay_order_id`; UNIQUE `idempotency_key`. **Never updated/deleted** — financial record; corrections happen via a new offsetting row, not a mutation.

## 4.12 `complaints`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| raised_by | UUID (FK → society_members.id) | Y | N | — | |
| category | VARCHAR(100) | Y | N | — | "Plumbing", "Noise", "Parking" |
| description | TEXT | Y | N | — | |
| status | ENUM(`open`,`in_progress`,`resolved`,`closed`) | Y | N | `open` | |
| created_at / updated_at / deleted_at | TIMESTAMPTZ | | | | |

**Keys:** PK `id`; FK `society_id`, `raised_by`.

## 4.13 `complaint_status_history`
| Column | Type | Req | Null | Default |
|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() |
| complaint_id | UUID (FK) | Y | N | — |
| changed_by | UUID (FK → society_members.id) | Y | N | — |
| old_status | ENUM (same as complaints.status) | N | Y | NULL |
| new_status | ENUM (same as complaints.status) | Y | N | — |
| note | TEXT | N | Y | NULL |
| created_at | TIMESTAMPTZ | Y | N | now() |

**Keys:** PK `id`; FK `complaint_id` CASCADE, `changed_by`. Insert-only, immutable.

## 4.14 `notices`
**Purpose:** Covers both plain notices and polls via a `kind` discriminator (design decision — flagged: a poll and a notice share 90% of their fields, so one table avoids duplicating title/description/attachments/view-tracking logic; confirm this modeling choice before build).

| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| created_by | UUID (FK → society_members.id) | Y | N | — | |
| kind | ENUM(`notice`,`poll`) | Y | N | `notice` | |
| title | VARCHAR(200) | Y | N | — | |
| description | TEXT | Y | N | — | |
| poll_closes_at | TIMESTAMPTZ | Y (poll) | Y | NULL | required if kind=poll |
| created_at / updated_at / deleted_at | TIMESTAMPTZ | | | | |

**Keys:** PK `id`; FK `society_id`, `created_by`. CHECK: `kind = 'poll' OR poll_closes_at IS NULL`.

## 4.15 `poll_options`
| Column | Type | Req | Null | Default |
|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() |
| notice_id | UUID (FK) | Y | N | — |
| label | VARCHAR(150) | Y | N | — |
| display_order | SMALLINT | Y | N | 0 |

**Keys:** PK `id`; FK `notice_id` CASCADE. To address the "poll with zero options" edge case (§1.6): a service-layer transaction creates the notice row and ≥2 option rows atomically; a DB `CHECK` alone can't enforce "at least 2 child rows," so this is called out as an application-level constraint, not a schema one.

## 4.16 `poll_votes`
| Column | Type | Req | Null | Default |
|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() |
| poll_option_id | UUID (FK) | Y | N | — |
| society_member_id | UUID (FK) | Y | N | — |
| created_at | TIMESTAMPTZ | Y | N | now() |

**Keys:** PK `id`; FK `poll_option_id` CASCADE, `society_member_id`. Composite UNIQUE across (`notice_id` via join, `society_member_id`) — one vote per resident per poll; since `notice_id` isn't directly on this table, enforce via a denormalized `notice_id` column + composite unique, OR a partial unique index computed through a join — flagged: recommend adding a denormalized `notice_id` here for a clean constraint.

## 4.17 `notice_views`
| Column | Type | Req | Null | Default |
|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() |
| notice_id | UUID (FK) | Y | N | — |
| society_member_id | UUID (FK) | Y | N | — |
| viewed_at | TIMESTAMPTZ | Y | N | now() |

**Keys:** PK `id`; Composite UNIQUE (`notice_id`, `society_member_id`) — a view is recorded once per resident (first view timestamp kept, not every re-open).

## 4.18 `chat_channels`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| channel_type | ENUM(`community`,`admin_broadcast`) | Y | N | — | |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; Composite UNIQUE (`society_id`, `channel_type`) — exactly one of each channel per society, auto-created when the society is created.

## 4.19 `chat_messages`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| channel_id | UUID (FK) | Y | N | — | |
| sender_id | UUID (FK → society_members.id) | Y | N | — | |
| content | TEXT | Y | N | — | |
| created_at / deleted_at | TIMESTAMPTZ | | | | |

**Keys:** PK `id`; FK `channel_id` CASCADE, `sender_id`. Business constraint (service-layer, not DB): if `channel_type = admin_broadcast`, `sender_id`'s role must be `admin`.

## 4.20 `guests`
**Purpose:** Resident-pre-registered visitor with a single-use, time-boxed QR (RULES §6 — must never be static/reusable).

| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| registered_by | UUID (FK → society_members.id) | Y | N | — | resident |
| guest_name | VARCHAR(150) | Y | N | — | |
| guest_phone | VARCHAR(15) | N | Y | NULL | |
| purpose | VARCHAR(200) | N | Y | NULL | |
| qr_token | VARCHAR(255) | Y | N | random signed token | RULES §6: signed, not raw guest data |
| valid_from | TIMESTAMPTZ | Y | N | — | |
| valid_until | TIMESTAMPTZ | Y | N | — | |
| used_at | TIMESTAMPTZ | N | Y | NULL | set on first successful scan — makes the token single-use |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; Unique `qr_token`; FK `society_id`, `registered_by`. CHECK `valid_until > valid_from`.

## 4.21 `guest_approval_requests`
**Purpose:** Guard-initiated real-time ask ("guest wants to go to Flat 402, allow?").

| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| raised_by | UUID (FK → society_members.id) | Y | N | — | guard |
| target_society_member_id | UUID (FK) | Y | N | — | resident being asked |
| guest_name | VARCHAR(150) | Y | N | — | |
| guest_phone | VARCHAR(15) | N | Y | NULL | |
| status | ENUM(`pending`,`accepted`,`rejected`,`timed_out`) | Y | N | `pending` | |
| version | INTEGER | Y | N | 1 | optimistic concurrency — see §1.6 simultaneous-decision edge case |
| decided_at | TIMESTAMPTZ | N | Y | NULL | |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; FK `society_id`, `raised_by`, `target_society_member_id`.

## 4.22 `gate_activity_logs`
**Purpose:** The immutable entry/exit event record ("activity page" in PRD) — distinct from the `guests` registration and the `guest_approval_requests` decision; this is what actually happened at the gate.

| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| guest_id | UUID (FK, nullable) | N | Y | NULL | set if entry came via QR scan |
| approval_request_id | UUID (FK, nullable) | N | Y | NULL | set if entry came via guard-initiated flow |
| logged_by | UUID (FK → society_members.id) | Y | N | — | guard on duty |
| direction | ENUM(`entry`,`exit`) | Y | N | — | |
| occurred_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; FK `society_id`, `guest_id`, `approval_request_id`, `logged_by`. CHECK: exactly one of `guest_id` / `approval_request_id` is non-null (an entry originates from one flow or the other, never neither, never both).

## 4.23 `sos_alerts`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK) | Y | N | — | |
| raised_by | UUID (FK → society_members.id) | Y | N | — | resident or guard |
| status | ENUM(`active`,`acknowledged`,`resolved`) | Y | N | `active` | |
| resolved_by | UUID (FK, nullable) | N | Y | NULL | |
| resolved_at | TIMESTAMPTZ | N | Y | NULL | |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`; FK `society_id`, `raised_by`, `resolved_by`. Never deleted (safety audit record).

## 4.24 `emergency_contacts`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK, nullable) | N | Y | NULL | NULL = platform-wide default (e.g., national helplines) |
| service_type | ENUM(`police`,`fire`,`ambulance`,`hospital`,`other`) | Y | N | — | |
| name | VARCHAR(150) | Y | N | — | |
| phone | VARCHAR(15) | Y | N | — | |
| created_at / updated_at / deleted_at | TIMESTAMPTZ | | | | |

**Keys:** PK `id`; FK `society_id` nullable.

## 4.25 `notifications`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_member_id | UUID (FK) | Y | N | — | recipient |
| type | ENUM(`finance`,`complaint`,`notice`,`poll`,`guest`,`sos`,`chat`,`system`) | Y | N | — | drives deep-link target |
| title | VARCHAR(200) | Y | N | — | |
| body | TEXT | N | Y | NULL | |
| deep_link | VARCHAR(255) | N | Y | NULL | in-app route |
| read_at | TIMESTAMPTZ | N | Y | NULL | |
| created_at | TIMESTAMPTZ | Y | N | now() | |
| deleted_at | TIMESTAMPTZ | N | Y | NULL | |

**Keys:** PK `id`; FK `society_member_id`.

## 4.26 `audit_logs`
| Column | Type | Req | Null | Default | Example |
|---|---|---|---|---|---|
| id | UUID | Y | N | gen_random_uuid() | |
| society_id | UUID (FK, nullable) | N | Y | NULL | NULL for platform-level actions |
| actor_id | UUID (FK → society_members.id, nullable) | N | Y | NULL | NULL for system-triggered actions |
| action | VARCHAR(100) | Y | N | — | "invoice.created", "member.approved" |
| entity_type | VARCHAR(50) | Y | N | — | |
| entity_id | UUID | Y | N | — | |
| metadata | JSONB | N | Y | NULL | before/after diff, IP, etc. |
| created_at | TIMESTAMPTZ | Y | N | now() | |

**Keys:** PK `id`. Insert-only, never updated/deleted, no delete policy at all.

---

# 5. Relationships

| Relationship | Cardinality | Optional/Mandatory | Delete behavior | Update behavior | Why |
|---|---|---|---|---|---|
| societies → society_members | 1:N | Mandatory (member needs a society) | RESTRICT (can't delete a society with active members) | CASCADE society_id changes never happen (immutable) | Tenant scoping |
| users → society_members | 1:N | Mandatory | RESTRICT while `status=approved`; CASCADE soft-delete otherwise | — | One identity, many memberships |
| society_members → family_members | 1:N | Optional | CASCADE | — | Family has no meaning without the resident |
| society_members → vehicles | 1:N | Optional | CASCADE | — | Same reasoning |
| society_members → invoices | 1:N | Mandatory | RESTRICT (soft only) | — | Financial history must survive membership removal |
| invoices → invoice_line_items | 1:N | Mandatory (an invoice needs ≥1 line) | CASCADE | — | Weak entity — a line item has no existence outside its invoice |
| invoices → payments | 1:N (practically 1:1, but retries can create >1 `created` rows) | Optional until paid | RESTRICT | — | Never delete money records |
| complaints → complaint_status_history | 1:N | Mandatory (at least the creation row) | CASCADE | — | History is meaningless without the parent, but is itself immutable |
| notices → poll_options | 1:N | Mandatory if `kind=poll` | CASCADE | — | Weak entity |
| poll_options → poll_votes | 1:N | Optional | CASCADE | — | |
| society_members ↔ poll_options (via poll_votes) | Many-to-Many | Optional | — | — | `poll_votes` is the junction table |
| notices → notice_views | 1:N | Optional | CASCADE | — | |
| chat_channels → chat_messages | 1:N | Optional | CASCADE (or archive — see §11) | — | |
| society_members → guests | 1:N | Optional | RESTRICT (soft) — visitor history retained per retention policy | — | |
| guests → gate_activity_logs | 1:1 (per scan) | Optional | RESTRICT | — | one registered guest can still generate exactly one logged entry via QR |
| guest_approval_requests → gate_activity_logs | 1:1 | Optional | RESTRICT | — | |
| society_members → sos_alerts | 1:N | Optional | RESTRICT | — | Safety audit trail |
| society_members (recursive, via `decided_by`) | Self-referencing 1:N | Optional | SET NULL | — | An admin's own membership row can reference another admin's row |
| attachments → (ledger/notice/complaint/chat/invoice) | Polymorphic 1:N | Optional | Service-layer cascade (no DB FK) | — | Reuse over strict referential integrity, see §4.7 |

**Weak entities:** `invoice_line_items`, `poll_options`, `complaint_status_history`, `gate_activity_logs` — none have identity or purpose outside their parent.
**Recursive relation:** `society_members.decided_by → society_members.id`.
**Junction tables:** `poll_votes` (society_members ↔ poll_options), `society_members` itself is arguably the junction between `users` and `societies` enriched with `role`/`status`.

---

# 6. ER Diagram

```mermaid
erDiagram
    SOCIETIES ||--o{ SOCIETY_MEMBERS : has
    USERS ||--o{ SOCIETY_MEMBERS : holds
    SOCIETY_MEMBERS ||--o{ INVITES : sends
    SOCIETY_MEMBERS ||--o{ FAMILY_MEMBERS : has
    SOCIETY_MEMBERS ||--o{ VEHICLES : owns
    SOCIETY_MEMBERS ||--o{ FINANCIAL_LEDGER_ENTRIES : logs
    SOCIETY_MEMBERS ||--o{ INVOICES : billed_to
    INVOICES ||--o{ INVOICE_LINE_ITEMS : contains
    INVOICES ||--o{ PAYMENTS : paid_via
    SOCIETY_MEMBERS ||--o{ COMPLAINTS : raises
    COMPLAINTS ||--o{ COMPLAINT_STATUS_HISTORY : tracks
    SOCIETY_MEMBERS ||--o{ NOTICES : creates
    NOTICES ||--o{ POLL_OPTIONS : offers
    POLL_OPTIONS ||--o{ POLL_VOTES : receives
    SOCIETY_MEMBERS ||--o{ POLL_VOTES : casts
    NOTICES ||--o{ NOTICE_VIEWS : tracked_by
    SOCIETIES ||--o{ CHAT_CHANNELS : has
    CHAT_CHANNELS ||--o{ CHAT_MESSAGES : contains
    SOCIETY_MEMBERS ||--o{ CHAT_MESSAGES : sends
    SOCIETY_MEMBERS ||--o{ GUESTS : preregisters
    GUESTS ||--o| GATE_ACTIVITY_LOGS : scanned_into
    SOCIETY_MEMBERS ||--o{ GUEST_APPROVAL_REQUESTS : decides
    GUEST_APPROVAL_REQUESTS ||--o| GATE_ACTIVITY_LOGS : logged_as
    SOCIETY_MEMBERS ||--o{ SOS_ALERTS : triggers
    SOCIETIES ||--o{ EMERGENCY_CONTACTS : maintains
    SOCIETY_MEMBERS ||--o{ NOTIFICATIONS : receives
    SOCIETIES ||--o{ AUDIT_LOGS : scopes

    SOCIETIES {
        uuid id PK
        varchar name
        jsonb structure_config
        enum default_language
        enum status
    }
    USERS {
        uuid id PK
        varchar phone UK
        varchar email UK
        varchar full_name
        enum preferred_language
    }
    SOCIETY_MEMBERS {
        uuid id PK
        uuid society_id FK
        uuid user_id FK
        enum role
        varchar unit_identifier
        enum status
        uuid decided_by FK
    }
    INVITES {
        uuid id PK
        uuid society_id FK
        uuid invited_by FK
        varchar token UK
        enum status
    }
    FAMILY_MEMBERS {
        uuid id PK
        uuid society_member_id FK
        varchar full_name
        enum relation
    }
    VEHICLES {
        uuid id PK
        uuid society_member_id FK
        varchar plate_number
        enum vehicle_type
    }
    FINANCIAL_LEDGER_ENTRIES {
        uuid id PK
        uuid society_id FK
        enum type
        numeric amount
        uuid created_by FK
    }
    INVOICES {
        uuid id PK
        uuid society_id FK
        uuid society_member_id FK
        varchar billing_period
        numeric total_amount
        enum status
    }
    INVOICE_LINE_ITEMS {
        uuid id PK
        uuid invoice_id FK
        varchar label
        numeric amount
    }
    PAYMENTS {
        uuid id PK
        uuid invoice_id FK
        varchar razorpay_order_id UK
        enum status
        varchar idempotency_key UK
    }
    COMPLAINTS {
        uuid id PK
        uuid society_id FK
        uuid raised_by FK
        enum status
    }
    COMPLAINT_STATUS_HISTORY {
        uuid id PK
        uuid complaint_id FK
        uuid changed_by FK
        enum new_status
    }
    NOTICES {
        uuid id PK
        uuid society_id FK
        uuid created_by FK
        enum kind
        varchar title
    }
    POLL_OPTIONS {
        uuid id PK
        uuid notice_id FK
        varchar label
    }
    POLL_VOTES {
        uuid id PK
        uuid poll_option_id FK
        uuid society_member_id FK
    }
    NOTICE_VIEWS {
        uuid id PK
        uuid notice_id FK
        uuid society_member_id FK
    }
    CHAT_CHANNELS {
        uuid id PK
        uuid society_id FK
        enum channel_type
    }
    CHAT_MESSAGES {
        uuid id PK
        uuid channel_id FK
        uuid sender_id FK
        text content
    }
    GUESTS {
        uuid id PK
        uuid society_id FK
        uuid registered_by FK
        varchar qr_token UK
        timestamptz valid_until
    }
    GUEST_APPROVAL_REQUESTS {
        uuid id PK
        uuid society_id FK
        uuid raised_by FK
        uuid target_society_member_id FK
        enum status
    }
    GATE_ACTIVITY_LOGS {
        uuid id PK
        uuid society_id FK
        uuid guest_id FK
        uuid approval_request_id FK
        enum direction
    }
    SOS_ALERTS {
        uuid id PK
        uuid society_id FK
        uuid raised_by FK
        enum status
    }
    EMERGENCY_CONTACTS {
        uuid id PK
        uuid society_id FK
        enum service_type
        varchar phone
    }
    NOTIFICATIONS {
        uuid id PK
        uuid society_member_id FK
        enum type
        timestamptz read_at
    }
    AUDIT_LOGS {
        uuid id PK
        uuid society_id FK
        uuid actor_id FK
        varchar action
    }
    ATTACHMENTS {
        uuid id PK
        uuid society_id FK
        enum owner_type
        uuid owner_id
        varchar file_url
    }
```

*(`ATTACHMENTS` is drawn without explicit relationship lines since its FK is polymorphic and cannot be expressed as a standard ER edge — see §4.7.)*

---

# 7. Normalization

- **1NF:** Satisfied everywhere — every column is atomic (no comma-separated lists, no arrays used as a substitute for a child table). The one deliberate exception is `societies.structure_config` (JSONB) — see denormalization note below.
- **2NF:** Satisfied — every table uses a single-column surrogate UUID PK, so there are no partial-key dependencies to violate. Composite unique constraints (e.g., `society_members(society_id, user_id, unit_identifier)`) are enforced as *constraints*, not as the primary key, keeping FKs simple everywhere else.
- **3NF:** Satisfied — no non-key column depends on another non-key column. Example check: `invoices.total_amount` is *not* derived by a stored formula from `invoice_line_items`; it's a directly-set value reconciled by a service-layer/trigger check against the sum of line items (flagged in §4.10), which is intentional (an invoice must exist and display a total even before all line items are attached in a single transaction).
- **BCNF:** Not separately needed — none of the tables have multiple overlapping candidate keys that would create a BCNF-specific anomaly beyond what 3NF already resolves.

**Deliberate denormalization (with justification):**
1. `societies.structure_config` as JSONB — society layouts vary too much (wings, floors, villas vs. towers) to model relationally without either a rigid schema that doesn't fit every society, or a much deeper hierarchy of `wings`/`floors`/`units` tables that the current feature set doesn't need yet (units are represented loosely as `unit_identifier` text on `society_members`). Revisit if a future feature needs to query/report on structure (e.g., "list all vacant units").
2. `attachments.society_id` — duplicated from the owning entity purely so attachments can be queried/indexed directly per tenant without a join through five different owner tables.
3. Recommended (not yet applied) `vehicles.society_id` and `poll_votes.notice_id` — flagged in §4.6 and §4.16 as denormalizations worth adding to support clean uniqueness constraints and lookups; not included in the base design above pending confirmation.

---

# 8. Constraint Analysis

| Constraint type | Where applied |
|---|---|
| **Entity integrity** | Every table: UUID PK, `NOT NULL`, generated server-side — no natural keys used as PKs anywhere |
| **Referential integrity** | All FKs listed in §4/§5; RESTRICT is the default for anything financial, safety-related, or audit-related; CASCADE only for true weak entities (line items, poll options, family/vehicles) |
| **Domain integrity** | ENUMs for every fixed-vocabulary column (`role`, `status` fields, `channel_type`, etc.); regex CHECKs for `phone`, `pincode`, `email` |
| **Business integrity** | `society_members` CHECK (`role='resident' OR unit_identifier IS NULL`); `notices` CHECK (`kind='poll' OR poll_closes_at IS NULL`); `gate_activity_logs` CHECK (exactly one of `guest_id`/`approval_request_id`); `guests` CHECK (`valid_until > valid_from`) |
| **Unique rules** | `users.phone`, `users.email` (partial), `payments.razorpay_order_id`, `payments.idempotency_key`, `guests.qr_token`, `invites.token`, `chat_channels(society_id, channel_type)`, `invoices(society_member_id, billing_period)`, `notice_views(notice_id, society_member_id)` |
| **Composite unique** | `society_members(society_id, user_id, unit_identifier)` |
| **Cascade rules** | See §5 table — CASCADE for weak entities, RESTRICT for anything with regulatory/financial/safety weight |
| **Soft-delete rules** | All tenant/business-facing tables get `deleted_at`; audit-critical and immutable tables (`payments`, `audit_logs`, `complaint_status_history`, `gate_activity_logs`, `sos_alerts`, `poll_votes`, `notice_views`) have **no delete path at all**, soft or hard, by design |

---

# 9. Validation Rules (field-level)

| Field | Rule |
|---|---|
| `users.phone` | E.164 format, India-first (`^\+91[6-9]\d{9}$` recommended, or general `^\+[1-9]\d{7,14}$` if the platform expects NRIs) |
| `users.email` | Standard email regex; optional field |
| `users.password_hash` | Enforced pre-hash at API: min 8 chars, ≥1 letter, ≥1 number, ≥1 special char |
| `societies.pincode` | `^[0-9]{6}$` (Indian PIN code) |
| `financial_ledger_entries.amount` / `invoices.total_amount` / `invoice_line_items.amount` | `> 0`, max 2 decimal places, `NUMERIC(12,2)` caps at ₹9,999,999,999.99 |
| `invoices.billing_period` | `^\d{4}-(0[1-9]|1[0-2])$` |
| `family_members.age` | 0–120 |
| `vehicles.plate_number` | Indian format regex `^[A-Z]{2}[0-9]{1,2}[A-Z]{0,3}[0-9]{4}$` (allow override for edge-format plates) |
| `guests.valid_until` | Must be `> valid_from`; service layer additionally caps max duration (e.g., 30 days) per resident-defined stay, per PRD |
| `notices.poll_closes_at` | Must be in the future at creation time |
| `sos_alerts` | No free-text required — designed for a single tap, so validation is about *rate limiting* (service layer) rather than field shape |
| `complaints.category` | Recommend a bounded picklist (enum) rather than free text once categories stabilize — currently VARCHAR to stay flexible during early phases |
| Enum fields generally | Value must be in the declared ENUM set; DB rejects anything else — this *is* the "allowed values" validation |
| Dates (`due_date`, `entry_date`, etc.) | Must not be absurdly in the past/future — service-layer sanity check, not a DB constraint |

---

# 10. Security Design

## 10.1 Role-based access (permission matrix)

| Resource | Admin | Resident | Guard |
|---|---|---|---|
| `financial_ledger_entries` | CRUD (own society) | No access | No access |
| `invoices` / `payments` | CRUD (own society) | Read own only | No access |
| `complaints` | Read all, update status | Read all (per PRD), create own | No access |
| `notices` / `polls` | CRUD | Read, vote | Read (if relevant) |
| `chat_messages` (community) | R/W | R/W | R/W (if included as member) |
| `chat_messages` (admin_broadcast) | R/W | Read only | Read only |
| `guests` | Read all (society) | CRUD own | Read (for scanning) |
| `guest_approval_requests` | Read all | Respond to own | Create |
| `gate_activity_logs` | Read all | Read own visitors | Create, read own-society |
| `sos_alerts` | Read/resolve all | Create, read own | Create, read/acknowledge |
| `society_members` (roster) | CRUD | Read own row only | Read own row only |
| `audit_logs` | Read own society | No access | No access |

This matrix is enforced at the **service layer**, keyed off `role` + `society_id` in the JWT/session payload (RULES §4) — Postgres Row-Level Security (RLS) is recommended as a defense-in-depth layer (flagged as an implementation decision for the team to confirm, since RLS adds operational complexity Drizzle doesn't manage natively).

## 10.2 Sensitive columns
- `users.password_hash` — never selected in any general query; bcrypt/argon2, never reversible.
- `payments.razorpay_signature`, `razorpay_order_id/payment_id` — not secrets themselves, but should never be logged verbatim in plaintext application logs.
- `guests.qr_token` — must be an unguessable, signed token (RULES §6); never logged in full (truncate in logs).
- `users.phone`, `family_members`, `vehicles.plate_number`, guest name/phone fields — DPDP-sensitive personal data; access logged via `audit_logs` for admin reads of resident data.

## 10.3 Encryption
- Passwords: hashed (bcrypt/argon2), never encrypted-and-reversible.
- At-rest: rely on Postgres/RDS-level encryption at rest (infra concern, not schema).
- In-transit: TLS everywhere (infra concern).
- No column-level application encryption is recommended for MVP scope — flagged as a future consideration if a specific regulator/auditor requires it for phone/financial fields.

## 10.4 Audit logs
Covered by `audit_logs` (§4.26) — every mutating admin action (approve member, edit ledger, change complaint status, resolve SOS) should write one row. Recommend this be a service-layer concern (a small `logAudit()` helper called after every state-changing service function), not a DB trigger, so the `metadata` diff can be constructed with full application context.

## 10.5 Soft delete vs hard delete
- **Soft delete** (`deleted_at`) is the default and only delete mechanism for: `societies`, `users`, `family_members`, `vehicles`, `financial_ledger_entries`, `complaints`, `notices`, `chat_messages`, `emergency_contacts`, `notifications`.
- **No delete at all** (immutable/audit): `payments`, `audit_logs`, `complaint_status_history`, `gate_activity_logs`, `sos_alerts`, `poll_votes`, `notice_views`.
- **Hard delete** is not used anywhere in this design — flagged: if DPDP "right to erasure" ever requires *actual* removal of a user's PII rather than a soft-delete flag, that's a separate anonymization job (scrub `full_name`/`phone`/`email` to placeholders while keeping the row for referential/financial integrity), not a `DELETE` statement — worth a dedicated design pass before launch.

---

# 11. Performance Design

- **Large data handling:** `gate_activity_logs`, `chat_messages`, `notifications`, and `audit_logs` are the highest-growth tables (one row per real-world event, potentially thousands/month per society). All four get `(society_id, created_at DESC)` composite indexes for time-ordered pagination.
- **Pagination strategy:** Cursor-based (keyset) pagination on `created_at` + `id` tie-breaker for all feed-style reads (notifications, chat, activity log) rather than `OFFSET`, since offset pagination degrades badly once these tables reach six-figure row counts.
- **Caching strategy:** Read-heavy, low-change data — `emergency_contacts`, `societies.structure_config`, active `chat_channels` — are good Redis-cache candidates keyed by `society_id`. Financial and gate-activity data should NOT be cached (correctness > speed there).
- **Archiving strategy:** `gate_activity_logs` and `chat_messages` older than a defined window (e.g., 12 months) are candidates for moving to cold storage/partition rather than being queried live indefinitely — ties into the DPDP-driven guest-data retention window flagged in §1.5.
- **Partitioning:** Recommend **range partitioning by month** on `gate_activity_logs` and `audit_logs` once a society base is large enough that these tables are the growth drivers; not needed at MVP scale, but the `created_at`-keyed design here makes it a straightforward retrofit.
- **Query optimization:** Every FK column gets an index (see §12); every `society_id` column gets an index since virtually every query is tenant-scoped first.
- **Expected record growth (rough order-of-magnitude per society per year):** `gate_activity_logs` (thousands–tens of thousands), `chat_messages` (thousands), `notifications` (thousands), `payments`/`invoices` (hundreds), `complaints`/`notices` (tens–hundreds), everything else (dozens).

---

# 12. Index Strategy

| Table | Index | Why |
|---|---|---|
| All tables with `society_id` | B-tree on `society_id` | Every query is tenant-scoped first |
| `society_members` | Composite `(society_id, user_id, unit_identifier)` UNIQUE (also serves as lookup index) | Auth payload resolution, join-request checks |
| `users` | Unique `phone`; Unique partial `email WHERE email IS NOT NULL` | Login lookup |
| `invoices` | Composite `(society_member_id, billing_period)` UNIQUE; `(society_id, status)` | Resident's "my dues" screen; admin's "overdue invoices" screen |
| `payments` | Unique `razorpay_order_id`; Unique `idempotency_key` | Webhook dedup lookups |
| `gate_activity_logs` | Composite `(society_id, occurred_at DESC)` | Activity feed pagination (§11) |
| `chat_messages` | Composite `(channel_id, created_at DESC)` | Chat pagination |
| `notifications` | Composite `(society_member_id, read_at, created_at DESC)` | "unread first, newest first" hub query |
| `complaints` | Composite `(society_id, status)` | Admin filtering by status |
| `notices` | Composite `(society_id, kind, created_at DESC)` | Feed + poll filtering |
| `guests` | Unique `qr_token` | O(1) scan validation lookup |
| `vehicles` | `plate_number` (plus recommended denormalized `society_id` — see §6) | Guard's plate lookup at the gate |
| `sos_alerts` | Composite `(society_id, status)` | Active-alerts dashboard |
| `audit_logs` | Composite `(society_id, created_at DESC)`, `(entity_type, entity_id)` | Compliance lookups both by time and by "show me history of this record" |

All FKs get a supporting index by default (Postgres does not auto-index the FK side) — this table calls out the *additional* composite/covering indexes beyond the automatic FK indexes.

---

# 13. Scalability

| Scale | Assessment |
|---|---|
| 100K records (per table) | No changes needed — UUID PKs + the indexes above comfortably handle this on a single Postgres instance |
| 1M records | Still fine for most tables; `gate_activity_logs`/`chat_messages`/`audit_logs` should have partitioning evaluated at this point per §11 |
| 10M records | Requires partitioning (by month, per §11) on the high-growth tables, plus read-replica(s) for reporting/admin-dashboard queries so they don't compete with write-path traffic (payments, gate scans) |
| Multi-tenant | Already designed in — `society_id` on every business table, enforced at the service layer and recommended for Postgres RLS as defense-in-depth (§10.1) |
| Horizontal scaling | Postgres itself scales vertically more easily than horizontally; the multi-tenant `society_id` design does, however, make a future move to **tenant-sharded** databases (e.g., large societies or enterprise customers on dedicated DBs) straightforward, since every table already carries its shard key |
| Future modules | The polymorphic `attachments` table and the generic `notifications` table are deliberately reusable so that future modules (vendor directory, staff attendance — RULES §11 "Known Gaps") can plug into both without new file-handling or notification infrastructure |

---

# 14. Missing Requirements (recap, consolidated from §1.5)

1. Delete permissions/policy for complaints, notices, and ledger entries — not specified in PRD/RULES.
2. Whether one `user` can belong to multiple societies — assumed yes; changes the composite key on `society_members` if the answer is no.
3. Guest/visitor data retention window for DPDP compliance — no number given; 90 days proposed as a placeholder.
4. Whether a resident can hold multiple units in one society — assumed yes (one row per unit).
5. Ad-hoc ("specific user") invoices vs. the monthly `billing_period` unique constraint on `invoices` — may need a nullable/variant billing period for one-off charges.
6. Auth mechanism — password-based vs. OTP-only login for `users.password_hash` (marked required-with-an-asterisk).
7. Vendor directory and staff attendance — explicitly out of scope for this schema pass per RULES §11; will need their own design pass when prioritized.

---

# 15. Final Database Review

**Checked for:**
- **Missing tables:** None identified beyond the out-of-scope items in §14.7. Vendor directory / staff attendance intentionally excluded (not yet spec'd).
- **Missing relationships:** None — every entity in §3 has at least one relationship in §5.
- **Duplicate tables:** None — `notices`/`poll_options` deliberately merge notice+poll into one table rather than two near-identical ones (flagged decision, §4.14).
- **Redundant columns:** `attachments.society_id` and the recommended `vehicles.society_id`/`poll_votes.notice_id` are intentional, justified denormalizations (§6), not accidental redundancy.
- **Circular references:** None in the FK graph. The one self-reference (`society_members.decided_by → society_members.id`) is a standard recursive relation, not a cycle.
- **Naming issues:** Consistent `snake_case`, singular concept/plural table name convention (`invoices`, not `Invoice`), consistent `_id` suffix for FKs, consistent `_at` suffix for timestamps.
- **Constraint issues:** The two soft spots are (a) `attachments.owner_id` being a polymorphic FK with no DB-level referential integrity, mitigated by a service-layer check + periodic orphan sweep, and (b) `invoice_line_items` sum vs. `invoices.total_amount` consistency, which needs a trigger or transactional service-layer enforcement since Postgres has no native "sum of children equals parent" constraint.
- **Security issues:** RBAC is service-layer only in this design; Postgres RLS is recommended as defense-in-depth but not mandated — flagged for a team decision given the added operational overhead.
- **Performance problems:** None at MVP scale; growth-driver tables and their indexing/partitioning path are called out in §11–§12.
- **Scalability problems:** None blocking; the tenant-shard-readiness built into every table (§13) is the main structural safeguard for a growing multi-society SaaS.

**Suggested improvements before implementation begins:**
1. Resolve the seven open items in §14 with the product owner before writing migrations — RULES §8 explicitly forbids inventing scope/schema decisions unilaterally.
2. Decide on the `attachments` polymorphic pattern vs. per-entity file columns — the design here favors reuse, but it's the one place referential integrity is deliberately traded away, and the team should sign off on that trade explicitly.
3. Add the two flagged denormalized columns (`vehicles.society_id`, `poll_votes.notice_id`) if the team agrees, to get clean single-table UNIQUE constraints instead of join-based enforcement.
4. Decide the guest-data retention window (DPDP) as an actual number, not the 90-day placeholder proposed here.
5. Confirm the auth mechanism (password vs. OTP) so `users.password_hash` nullability is settled before Phase 1 migrations are written.
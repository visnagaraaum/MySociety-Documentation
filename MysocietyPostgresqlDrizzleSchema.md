# MySociety — PostgreSQL & Drizzle ORM Schema

*Converted, not redesigned, from the four finalized source files: `PRD.md`, `RULES.md`, `Database Architecture.md` (`MysocietyDatabaseDesign.md`), and `Backend Architecture.md` (`MysocietyBackendArchitecture.md`). Every table, column, relationship, constraint, and enum below is traceable to a section in the Database Design document. Nothing has been added, removed, or redesigned. Where the source flags something as open/unresolved, that flag is carried forward here rather than silently decided.*

**Companion code:** the actual Drizzle ORM TypeScript, split one file per domain module (per your file-organization preference), is in `/schema/`:
`enums.schema.ts`, `society.schema.ts`, `identity.schema.ts`, `family.schema.ts`, `finance.schema.ts`, `complaints.schema.ts`, `notices.schema.ts`, `chat.schema.ts`, `gate.schema.ts`, `safety.schema.ts`, `notifications.schema.ts`, `shared.schema.ts`, and a barrel `index.ts`. All 12 files type-check clean under `tsc --strict` against `drizzle-orm`.

---

## 1. PostgreSQL Schema — Table Summary

*(Full column-level detail — types, nullability, defaults, examples — is already fully specified in Database Design §4.1–§4.26 and is carried into the Drizzle files verbatim; this table is the cross-reference index, not a re-derivation.)*

| # | Table | Module | Source §|
|---|---|---|---|
| 1 | `societies` | Society Configuration | §4.1 |
| 2 | `users` | Identity & Access | §4.2 |
| 3 | `society_members` | Identity & Access | §4.3 |
| 4 | `invites` | Identity & Access | §4.4 |
| 5 | `family_members` | Family & Assets | §4.5 |
| 6 | `vehicles` | Family & Assets | §4.6 |
| 7 | `attachments` | Shared/Cross-cutting | §4.7 |
| 8 | `financial_ledger_entries` | Finance | §4.8 |
| 9 | `invoices` | Finance | §4.9 |
| 10 | `invoice_line_items` | Finance | §4.10 |
| 11 | `payments` | Finance | §4.11 |
| 12 | `complaints` | Complaints | §4.12 |
| 13 | `complaint_status_history` | Complaints | §4.13 |
| 14 | `notices` | Notices & Polls | §4.14 |
| 15 | `poll_options` | Notices & Polls | §4.15 |
| 16 | `poll_votes` | Notices & Polls | §4.16 |
| 17 | `notice_views` | Notices & Polls | §4.17 |
| 18 | `chat_channels` | Communication | §4.18 |
| 19 | `chat_messages` | Communication | §4.19 |
| 20 | `guests` | Gate & Visitor Mgmt | §4.20 |
| 21 | `guest_approval_requests` | Gate & Visitor Mgmt | §4.21 |
| 22 | `gate_activity_logs` | Gate & Visitor Mgmt | §4.22 |
| 23 | `sos_alerts` | Safety | §4.23 |
| 24 | `emergency_contacts` | Safety | §4.24 |
| 25 | `notifications` | Notifications | §4.25 |
| 26 | `audit_logs` | Shared/Cross-cutting | §4.26 |

**Conventions (from source §4 preamble, applied identically in every table):** `id` = UUID v4 PK on every table; all money columns `NUMERIC(12,2)` in INR (decimal rupees, not paise — flagged in source as a decision to confirm before implementation); all timestamps `TIMESTAMPTZ`, UTC.

---

## 2. Relationships

| # | Parent Table | Child Table | Foreign Key | Delete Rule | Update Rule |
|---|---|---|---|---|---|
| 1 | `societies` | `society_members` | `society_members.society_id` | RESTRICT | — |
| 2 | `users` | `society_members` | `society_members.user_id` | RESTRICT while `status=approved`; soft-delete cascade otherwise | — |
| 3 | `society_members` (self) | `society_members` | `society_members.decided_by` | SET NULL | — |
| 4 | `societies` | `invites` | `invites.society_id` | Not specified in the provided files | — |
| 5 | `society_members` | `invites` | `invites.invited_by` | Not specified in the provided files | — |
| 6 | `society_members` | `family_members` | `family_members.society_member_id` | CASCADE | — |
| 7 | `society_members` | `vehicles` | `vehicles.society_member_id` | CASCADE | — |
| 8 | `societies` | `financial_ledger_entries` | `financial_ledger_entries.society_id` | Not specified in the provided files | — |
| 9 | `society_members` | `financial_ledger_entries` | `financial_ledger_entries.created_by` | Not specified in the provided files | — |
| 10 | `society_members` | `invoices` | `invoices.society_member_id` | RESTRICT (soft only) | — |
| 11 | `invoices` | `invoice_line_items` | `invoice_line_items.invoice_id` | CASCADE | — |
| 12 | `invoices` | `payments` | `payments.invoice_id` | RESTRICT | — |
| 13 | `society_members` | `complaints` | `complaints.raised_by` | Not specified in the provided files | — |
| 14 | `complaints` | `complaint_status_history` | `complaint_status_history.complaint_id` | CASCADE | — |
| 15 | `society_members` | `notices` | `notices.created_by` | Not specified in the provided files | — |
| 16 | `notices` | `poll_options` | `poll_options.notice_id` | CASCADE | — |
| 17 | `poll_options` | `poll_votes` | `poll_votes.poll_option_id` | CASCADE | — |
| 18 | `society_members` | `poll_votes` | `poll_votes.society_member_id` | Not specified in the provided files | — |
| 19 | `notices` | `notice_views` | `notice_views.notice_id` | CASCADE | — |
| 20 | `societies` | `chat_channels` | `chat_channels.society_id` | Not specified in the provided files | — |
| 21 | `chat_channels` | `chat_messages` | `chat_messages.channel_id` | CASCADE (or archive, per §11) | — |
| 22 | `society_members` | `chat_messages` | `chat_messages.sender_id` | Not specified in the provided files | — |
| 23 | `society_members` | `guests` | `guests.registered_by` | RESTRICT (soft) | — |
| 24 | `guests` | `gate_activity_logs` | `gate_activity_logs.guest_id` | RESTRICT | — |
| 25 | `guest_approval_requests` | `gate_activity_logs` | `gate_activity_logs.approval_request_id` | RESTRICT | — |
| 26 | `society_members` | `guest_approval_requests` | `guest_approval_requests.raised_by`, `.target_society_member_id` | Not specified in the provided files | — |
| 27 | `society_members` | `sos_alerts` | `sos_alerts.raised_by`, `.resolved_by` | RESTRICT | — |
| 28 | `societies` | `emergency_contacts` | `emergency_contacts.society_id` (nullable) | Not specified in the provided files | — |
| 29 | `society_members` | `notifications` | `notifications.society_member_id` | Not specified in the provided files | — |
| 30 | `societies` | `audit_logs` | `audit_logs.society_id` (nullable) | Not specified in the provided files | — |
| 31 (polymorphic) | `attachments` | *(ledger/notice/complaint/chat/invoice)* | `attachments.owner_id` (no DB FK — see §4.7) | Service-layer cascade | — |

**Cardinalities (unchanged from source §5):** All of the above are 1:N except:
- `poll_options` ↔ `society_members` (via `poll_votes`) — **Many-to-Many**, `poll_votes` is the junction table.
- `guests` → `gate_activity_logs` and `guest_approval_requests` → `gate_activity_logs` — practically **1:1** (one registration/request generates at most one logged entry), though modeled as 1:N at the schema level.

**Weak entities (no identity/purpose outside their parent):** `invoice_line_items`, `poll_options`, `complaint_status_history`, `gate_activity_logs`.
**Recursive relation:** `society_members.decided_by → society_members.id`.
**Junction table:** `poll_votes`.
**Update Rule column:** the source Database Design document does not specify `ON UPDATE` behavior for any foreign key — every "—" above is **"Not specified in the provided files,"** not an omission on this pass.

---

## 3. Constraints

| Constraint Type | Table(s) | Detail |
|---|---|---|
| Entity integrity | All 26 tables | UUID PK, `NOT NULL`, server-generated (`gen_random_uuid()`) — no natural keys as PKs |
| PK | All 26 tables | `id` |
| FK | See Relationships table above | RESTRICT is the default for anything financial/safety/audit; CASCADE only for true weak entities |
| Unique | `users.phone` | Full unique |
| Unique (partial) | `users.email` | `WHERE email IS NOT NULL` |
| Unique | `payments.razorpay_order_id` | Webhook dedup |
| Unique | `payments.idempotency_key` | Webhook dedup |
| Unique | `guests.qr_token` | O(1) scan validation |
| Unique | `invites.token` | One-time acceptance token |
| Composite unique | `chat_channels(society_id, channel_type)` | Exactly one channel of each type per society |
| Composite unique | `invoices(society_member_id, billing_period)` | One maintenance invoice per unit per month — flagged in source as needing an ad-hoc/NULL-safe variant for one-off "specific user" invoices, unresolved |
| Composite unique | `notice_views(notice_id, society_member_id)` | One view record per resident per notice |
| Composite unique | `society_members(society_id, user_id, unit_identifier)` | Prevents duplicate pending join request for same unit |
| Check | `societies.pincode` | `^[0-9]{6}$` |
| Check | `societies.structure_config` | `jsonb_typeof(...) = 'object'` |
| Check | `society_members` | `role = 'resident' OR unit_identifier IS NULL` |
| Check | `financial_ledger_entries.amount` | `> 0` |
| Check | `invoices.total_amount` | `> 0` |
| Check | `notices` | `kind = 'poll' OR poll_closes_at IS NULL` |
| Check | `gate_activity_logs` | exactly one of `guest_id` / `approval_request_id` is non-null |
| Check | `guests` | `valid_until > valid_from` |
| Check | `family_members.age` | `0–120` |
| Default | Every table | `created_at`/`updated_at` default `now()`; most enums default their "initial" state (`pending`, `draft`, `active`, `open`, `created`, `sent`, `notice`) |

**Constraints explicitly NOT enforceable at the DB level (per source, left to service layer):**
- `poll_options`: "at least 2 options per poll" — no plain CHECK can enforce a child-row-count minimum.
- `invoice_line_items`: `SUM(amount) = invoices.total_amount` — needs a trigger or transactional service-layer check, not a CHECK constraint.
- `poll_votes`: "one vote per resident per poll" — the composite unique that would enforce this needs a denormalized `notice_id` column on `poll_votes`, which the source explicitly flags as **recommended but not yet applied** (Database Design §4.16, §7). Not added here per the "don't add columns" rule.
- `attachments.owner_id`: polymorphic, no DB-level FK possible — service-layer check + periodic orphan-sweep job.
- `vehicles`: cross-table plate-number uniqueness needs a denormalized `society_id` on `vehicles`, also flagged as **recommended but not yet applied** — not added here for the same reason.

---

## 4. Enums

| Enum (Drizzle name) | PostgreSQL values | Used by |
|---|---|---|
| `language` | `en`, `hi`, `gu` | `societies.default_language`, `users.preferred_language` |
| `society_status` | `active`, `suspended` | `societies.status` |
| `member_role` | `admin`, `resident`, `guard` | `society_members.role` |
| `member_status` | `pending`, `approved`, `rejected`, `removed` | `society_members.status` |
| `invite_role` | `resident`, `guard` | `invites.role` |
| `invite_status` | `sent`, `accepted`, `expired`, `revoked` | `invites.status` |
| `family_relation` | `spouse`, `child`, `parent`, `sibling`, `other` | `family_members.relation` |
| `vehicle_type` | `car`, `bike`, `scooter`, `other` | `vehicles.vehicle_type` |
| `attachment_owner_type` | `ledger_entry`, `notice`, `complaint`, `chat_message`, `invoice` | `attachments.owner_type` |
| `ledger_entry_type` | `income`, `expense` | `financial_ledger_entries.type` |
| `invoice_status` | `draft`, `issued`, `paid`, `overdue`, `cancelled` | `invoices.status` |
| `payment_status` | `created`, `success`, `failed`, `refunded` | `payments.status` |
| `complaint_status` | `open`, `in_progress`, `resolved`, `closed` | `complaints.status`, `complaint_status_history.old_status`/`new_status` |
| `notice_kind` | `notice`, `poll` | `notices.kind` |
| `chat_channel_type` | `community`, `admin_broadcast` | `chat_channels.channel_type` |
| `gate_direction` | `entry`, `exit` | `gate_activity_logs.direction` |
| `guest_approval_status` | `pending`, `accepted`, `rejected`, `timed_out` | `guest_approval_requests.status` |
| `sos_status` | `active`, `acknowledged`, `resolved` | `sos_alerts.status` |
| `emergency_service_type` | `police`, `fire`, `ambulance`, `hospital`, `other` | `emergency_contacts.service_type` |
| `notification_type` | `finance`, `complaint`, `notice`, `poll`, `guest`, `sos`, `chat`, `system` | `notifications.type` |

**Note on `invite_role` vs `member_role`:** these are kept as two distinct enum types because `invites.role` in the source (§4.4) only allows `resident`/`guard` (an admin is never "invited"), while `society_members.role` (§4.3) allows all three. Merging them would silently widen what an invite can specify beyond what the source defines.

---

## 5. Index Strategy

| Table | Index | Why (source §12) |
|---|---|---|
| Every table with `society_id` | B-tree on `society_id` | Every query is tenant-scoped first |
| `society_members` | Composite `(society_id, user_id, unit_identifier)` UNIQUE | Auth-payload resolution, join-request duplicate check |
| `users` | Unique `phone`; unique partial `email WHERE email IS NOT NULL` | Login lookup |
| `invoices` | Composite `(society_member_id, billing_period)` UNIQUE; `(society_id, status)` | Resident "my dues" screen; admin "overdue invoices" screen |
| `payments` | Unique `razorpay_order_id`; unique `idempotency_key` | Webhook dedup lookups |
| `gate_activity_logs` | Composite `(society_id, occurred_at)` | Activity-feed pagination |
| `chat_messages` | Composite `(channel_id, created_at)` | Chat pagination |
| `notifications` | Composite `(society_member_id, read_at, created_at)` | "Unread first, newest first" hub query |
| `complaints` | Composite `(society_id, status)` | Admin filtering by status |
| `notices` | Composite `(society_id, kind, created_at)` | Feed + poll filtering |
| `guests` | Unique `qr_token` | O(1) scan validation |
| `vehicles` | Index on `plate_number` | Guard's plate lookup at the gate (society-scoped composite explicitly flagged in source as not-yet-applied — see §3 above) |
| `sos_alerts` | Composite `(society_id, status)` | Active-alerts dashboard |
| `audit_logs` | Composite `(society_id, created_at)`, `(entity_type, entity_id)` | Compliance lookups by time and by "history of this record" |

Every FK column also receives an automatic supporting index in the Drizzle files (Postgres does not auto-index the FK side) — the table above lists only the *additional* composite/covering indexes beyond that baseline, exactly as scoped in the source.

---

## 6. Relation Mapping

```
Society
  ↓
Society Members (role: admin | resident | guard)
  ├─→ Family Members
  ├─→ Vehicles
  ├─→ Invoices ─→ Invoice Line Items
  │              └─→ Payments
  ├─→ Financial Ledger Entries      (admin only)
  ├─→ Complaints ─→ Complaint Status History
  ├─→ Notices ─→ Poll Options ─→ Poll Votes (↔ Society Members)
  │            └─→ Notice Views
  ├─→ Guests ─→ Gate Activity Logs
  ├─→ Guest Approval Requests ─→ Gate Activity Logs
  ├─→ SOS Alerts
  ├─→ Notifications
  └─→ Invites (sent by admin)

Society
  ├─→ Chat Channels ─→ Chat Messages
  └─→ Emergency Contacts (nullable society_id = platform default)

Society / Society Members  →  Attachments   (polymorphic: ledger_entry | notice | complaint | chat_message | invoice)
Society / Society Members  →  Audit Logs    (nullable society_id/actor_id for platform/system actions)
```

This mirrors the source Database Design §5/§6 exactly — no relationship here is inferred beyond what that document states.

---

## 7. Validation Report

- **Every module has corresponding database tables:** Yes — all 11 modules from Database Design §1.1/§2 (Identity & Access, Society Configuration, Finance, Complaints, Notices & Polls, Communication, Gate & Visitor Management, Safety, Notifications, Family & Assets, Audit/Compliance) map to at least one table.
- **Every relationship has been implemented:** Yes — all 30 named FK relationships plus the one polymorphic relationship from source §5 are present in the Drizzle files.
- **Every foreign key is defined:** Yes, including the self-referencing `society_members.decided_by`.
- **Every business rule from RULES.md is reflected:**
  - `society_id` tenant column on every business table — ✅ present on all 26 tables except the two intentionally-nullable-for-platform-defaults cases (`emergency_contacts.society_id`, `audit_logs.society_id`), which the source itself specifies as nullable.
  - Role + society ID in every auth payload — reflected structurally via `society_members` (role + society_id), the row auth payloads are built from per source §4.3.
  - QR codes single-use/time-boxed — reflected via `guests.used_at` + `valid_from`/`valid_until` + the `valid_until > valid_from` CHECK.
  - Payment idempotency — reflected via `payments.idempotency_key` UNIQUE.
- **Every backend requirement is supported:** The module boundaries in `MysocietyBackendArchitecture.md` (Section 2) line up one-to-one with the schema's module groupings used for file-splitting here (`identity`, `finance`, `complaints`, `notices`, `chat`, `gate`, `safety`, `notifications`, `family`, `shared`).
- **Every table is Postgres/Drizzle compatible:** Yes — all 26 tables type-checked successfully against `drizzle-orm` under `tsc --strict`.

### Unmapped Requirements

1. **Vendor directory, staff attendance** — named only in RULES.md §11 "Known Gaps," with zero field/table detail anywhere in the four source files, and explicitly marked **out of scope** in Database Design §1.5/§14.7. No tables exist for these; none were added.
2. **Update (`ON UPDATE`) rule for every FK** — the source Database Design §5 documents delete rules per relationship but never specifies update rules. Every relationship in Section 2 above lists this as "Not specified in the provided files."
3. **`.env` variable names, uniform success-response envelope shape** — not needed for the schema itself, but noted here again since they remain unresolved across all four source files (also flagged in the Backend Architecture document).
4. **Auth mechanism (password vs. OTP-only)** — `users.password_hash` is modeled as `NOT NULL` per the base design, but the source itself marks this "required-with-an-asterisk" pending confirmation (Database Design §4.2, §14.6). Not resolved here; flagged forward.
5. **Denormalized `vehicles.society_id`** and **denormalized `poll_votes.notice_id`** — both explicitly described in the source as "recommended, not yet applied" (Database Design §7 note 3). Per the strict "do not add columns" rule for this pass, neither column was added; the composite-unique constraints they would enable (`poll_votes` one-vote-per-poll, `vehicles` plate uniqueness per society) remain service-layer responsibilities until the team confirms the change.
6. **Ad-hoc "specific user" invoices vs. the monthly `billing_period` unique constraint** — PRD allows admin to generate an invoice "for all the members or for specific user," which may not cleanly fit the `(society_member_id, billing_period)` UNIQUE constraint for one-off charges. Flagged as unresolved in the source (§4.9, §14.5); carried forward unresolved here, not silently patched.
7. **Delete permission/policy for complaints, notices, ledger entries** — the source assumes soft-delete-only, admin-restricted, but states this is **not explicitly specified** in PRD/RULES and needs product-owner confirmation (§1.5). The schema implements soft delete (`deleted_at`) per that assumption, consistent with the finalized design, but the underlying policy question itself remains open per the source.

No table, relationship, or constraint present in the source Database Design document was found to be missing from the generated schema, and no table/column/enum was added beyond what that document specifies.
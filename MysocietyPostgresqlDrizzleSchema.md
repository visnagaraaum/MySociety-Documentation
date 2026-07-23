# MySociety — Database Implementation Artifacts

Generated from all 8 project documents (`PRD.md`, `RULES2.md`, `TRD2.md`,
`User-Flow-Navigation.md`, `BackendArchitectures.md`, `DatabaseDesign2.md`,
`MySociety_Development_Roadmap.md`, `essential_Information.md`).

**Why this is smaller than a from-scratch 34-phase schema report:** your
documents already contain a complete, thoroughly-sourced conceptual design —
`DatabaseDesign2.md` (26 tables, columns, constraints, indexes, normalization
review, scaling analysis) and `TRD2.md` (API inventory, traceability matrix,
open-questions register) already do the document-analysis, entity-inventory,
enum-catalogue, indexing-strategy, and missing-decisions work the standard
prompt asks for — redoing it from zero would just be re-transcribing what's
already written and sourced there. What was **not** yet produced anywhere in
your 8 files is the actual runnable implementation: PostgreSQL DDL and a
Drizzle ORM schema. That's what's in this folder.

## Files

- `schema.sql` — complete PostgreSQL DDL for all 26 documented tables, in the
  exact migration order from `MySociety_Development_Roadmap.md` §6 (parent
  tables before children). Includes every enum, FK, CHECK, UNIQUE, and index
  called out in `DatabaseDesign2.md` §2–§7.
- `db/schema/*.schema.ts` — Drizzle ORM schema, one file per module, matching
  the module list in `BackendArchitectures.md`/`TRD2.md` and the folder
  convention in `BackendArchitectures.md` §4.
- `db/schema/relations.ts` — Drizzle `relations()` for every FK defined in the
  table files (nothing added beyond what the DDL already declares).
- `db/schema/index.ts` — barrel export, ordered per the migration sequence.

## What's deliberately absent

Three modules introduced by the revised PRD have **no accompanying schema in
any of your 8 documents** — `tenancy-governance`, `move-in-move-out`,
`amenity-rental` (`TRD2.md` §18 item 18; `DatabaseDesign2.md` "Modules Without
a Specified Schema"). No tables were invented for them here. `RULES2.md` §8 is
explicit that schema changes need confirmation before being made — these three
need an actual design pass (tables, columns, constraints) before they can be
migrated.

## Open decisions carried over from your documents (not resolved here)

These are already registered in `TRD2.md` §18–19 and
`MySociety_Development_Roadmap.md` §15 — flagging the ones that materially
affect the schema above:

1. **Auth mechanism** (JWT vs. session; password vs. OTP) — decides whether
   `users.password_hash` should really be `NOT NULL`. Left nullable here.
2. **Multi-society membership / multiple units per resident** — assumed
   "allowed, one row per membership" in your Database Design doc; the
   `society_members_unique (society_id, user_id, unit_identifier)` constraint
   depends on this being confirmed.
3. **Resident sub-role storage** (Owner-Resident / Non-Resident Owner /
   Tenant-Resident) — no column exists anywhere in your source docs. Not
   invented here; the permission matrix in `PRD.md` §4 can't be enforced at
   the DB layer until this is decided.
4. **Ad-hoc "specific user" invoices vs. the monthly
   `(society_member_id, billing_period)` UNIQUE constraint** on `invoices` —
   flagged as a potential conflict in `DatabaseDesign2.md`, unresolved.
5. **Two recommended-but-not-yet-applied denormalized columns** —
   `vehicles.society_id` and `poll_votes.notice_id` — without them,
   plate-number uniqueness and one-vote-per-poll are service-layer-only, not
   database-enforced. Not added here pending confirmation.
6. **Guest/visitor data retention window** — 90 days is used throughout as a
   documented placeholder (`PRD.md` §4A.VI), not a confirmed DPDP figure.
7. **Guard "Two-Way SOS" broadcast** — unclear whether it reuses `sos_alerts`
   or needs its own table/column.

None of these were guessed at — the schema above matches exactly what your
documents specify, and marks every gap inline as a comment rather than filling
it in.
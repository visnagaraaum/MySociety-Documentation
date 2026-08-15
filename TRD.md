MySociety — Backend Technical Requirements Document (TRD)

Approved Technical Amendment — Platform Super Admin (2026-08-14)

This amendment adds a separate MySociety company/operator security domain. It does not add super_admin to society_members.role, does not grant platform tokens access to existing tenant routes, and does not claim implementation completion. Existing tenant APIs remain unchanged unless this section explicitly says otherwise.

Required modules and request architecture

platform-auth: platform login, MFA verification, refresh, logout, and current-staff identity.

platform-dashboard: cross-society summary and health/operations metadata.

platform-societies: society provisioning, founding-Admin handover, lifecycle, and read-only operational record views.

platform-staff: internal MySociety staff invitation/status management.

platform-audit: immutable platform activity/security history.

All platform modules preserve route → Zod validate → service → respond, central typed errors, request IDs, Pino redaction, and Drizzle parameterization. Routes mount under /api/v1/platform and use dedicated platform auth/RBAC middleware.

Platform authentication contract

Platform staff authenticate through a separate web flow; they do not receive a Selection JWT and do not select a society membership.

Password verification is followed by mandatory MFA before a Platform Access Token is issued.

Platform Access Tokens use a distinct token type/audience and separate signing configuration from tenant Access Tokens.

Platform refresh sessions store only opaque-token hashes, rotate on every use, and are revocable.

Platform token on a tenant route returns 403 PLATFORM_TOKEN_NOT_ALLOWED; tenant token on a platform route returns 403 TENANT_TOKEN_NOT_ALLOWED.

Platform roles are platform_owner | platform_admin | platform_viewer. platform_viewer is read-only. Staff/lifecycle permissions require platform_owner or an explicitly authorized platform_admin.

Approved platform API inventory (21 endpoints)

#

Method

Endpoint

Purpose

1

POST

/platform/auth/login

Verify platform credentials and start MFA challenge

2

POST

/platform/auth/mfa/verify

Verify MFA and issue platform session credentials

3

POST

/platform/auth/refresh

Rotate platform refresh session

4

POST

/platform/auth/logout

Revoke platform refresh session

5

GET

/platform/auth/me

Return authenticated platform staff identity/role

6

GET

/platform/dashboard/summary

Return cross-society counts and platform operational summary

7

POST

/platform/societies

Create society, normalized structure, and founding-Admin invitation transactionally

8

GET

/platform/societies

List societies with lifecycle/admin/setup status

9

GET

/platform/societies/:societyId

View one society profile/structure/status

10

POST

/platform/societies/:societyId/admins

Assign/invite a founding or additional Society Admin

11

PATCH

/platform/societies/:societyId/admins/:membershipId

Replace/deactivate a Society Admin under locked rules

12

POST

/platform/societies/:societyId/suspend

Suspend society with required reason and revoke tenant sessions

13

POST

/platform/societies/:societyId/reactivate

Reactivate a suspended society

14

GET

/platform/societies/:societyId/members

Read society member identity/role/status records

15

GET

/platform/societies/:societyId/finance

Read invoices, dues, payment status, ledger and audit history without mutation

16

GET

/platform/societies/:societyId/operations

Read notices/polls results, complaints, amenities, tenancy and move-pass records

17

GET

/platform/societies/:societyId/activity

Read guest/gate activity and delivery/job status allowed by policy

18

GET

/platform/staff

List MySociety platform staff

19

POST

/platform/staff/invite

Invite platform staff with a permitted platform role

20

PATCH

/platform/staff/:staffId/status

Activate/deactivate platform staff; self/last-owner lockouts rejected

21

GET

/platform/audit-logs

Query immutable platform audit history

These 21 endpoints are additional to the previous tenant inventory. Request/response validators must be specified in the implementation contract before coding; clients may not invent fields.

Society creation and founding-Admin transaction

POST /platform/societies accepts the documented society address/layout/normalized structure plus founding Admin contact data. The service must:

create societies with SETUP_PENDING status;

create Blocks/Wings/Units under the same tenant transaction;

create a one-time society_admin_invites token hash with expiry; and

commit only when the entire provisioning state is valid.

On invitation acceptance, the backend verifies the token, securely creates or links the users identity, creates an approved society_members(role=admin, unit_id=NULL) membership, records status history/audit, marks the invitation consumed, and transitions the society to ACTIVE. Plaintext temporary passwords and raw invitation tokens are never stored.

Authorization and data boundaries

Platform cross-society endpoints are read-only except society lifecycle/Admin assignment/platform staff operations.

Platform APIs do not permit notices/polls/votes, complaints, ledger/invoice/payment changes, guest/QR/gate operations, amenities, move-pass decisions, SOS changes, or Resident/Guard onboarding.

Payment status remains authoritative only through the existing verified payment workflow; platform staff cannot manually mark a payment paid.

Private chat content and unrestricted personal-data export are excluded.

Every platform mutation and security-relevant access writes platform_audit_logs. Audit writes participate in the same transaction as the mutation when possible.

Required errors and regression gates

Required codes include PLATFORM_MFA_REQUIRED, PLATFORM_MFA_INVALID, PLATFORM_TOKEN_NOT_ALLOWED, TENANT_TOKEN_NOT_ALLOWED, PLATFORM_ROLE_FORBIDDEN, SOCIETY_SETUP_PENDING, SOCIETY_SUSPENDED, SOCIETY_ALREADY_ACTIVE, FOUNDING_ADMIN_INVITE_EXPIRED, FOUNDING_ADMIN_INVITE_USED, LAST_PLATFORM_OWNER_REQUIRED, and normal 409 concurrency errors.

The new regression suite must cover platform auth/MFA/rotation, token-domain separation, transactional provisioning/rollback, invite single-use/expiry, tenant isolation, cross-society read scope, prohibited tenant mutations, suspension/session revocation, reactivation, immutable audit, staff role boundaries, and preservation of every existing tenant regression.

Approved Technical Amendment — Society Structure Module (2026-07-26)

This amendment supersedes older flat-string and JSONB-only structure contracts. The documented API inventory changes from 74 to 84 APIs, and the domain-table inventory changes from 26 to 29 core tables. The already-approved auth_sessions infrastructure table remains unchanged, so the implemented PostgreSQL schema contains 30 physical tables after this amendment.

Module and implementation pattern

Add society-structure immediately after society and before onboarding-requests.

Preserve the existing pattern: route → Zod validate → service → respond.

Files: src/modules/society-structure/routes.ts, validator.ts, service.ts.

Do not add controller or repository layers.

Tables: society_blocks, society_wings, society_units.

New API inventory (APIs 75–84)

#

Method

Route

Role

Purpose

75

GET

/society/:societyId/structure

Admin, Resident, Guard

Return authorized nested Blocks/Wings/Units

76

POST

/society/:societyId/blocks

Admin

Create building/tower/block

77

PATCH

/society/:societyId/blocks/:blockId

Admin

Rename/update unambiguous Block fields

78

DELETE

/society/:societyId/blocks/:blockId

Admin

Delete only when no Wing/Unit/reference exists

79

POST

/society/:societyId/blocks/:blockId/wings

Admin

Create Wing in a Block

80

PATCH

/society/:societyId/wings/:wingId

Admin

Update Wing

81

DELETE

/society/:societyId/wings/:wingId

Admin

Delete only when no Unit/reference exists

82

POST

/society/:societyId/units

Admin

Create row-house or flat Unit

83

PATCH

/society/:societyId/units/:unitId

Admin

Update Unit label/type/valid placement

84

DELETE

/society/:societyId/units/:unitId

Admin

Delete only when the Unit has no dependent records

Contracts and validation

Society uses layoutType: ROW_HOUSE | BUILDING | MIXED.

Unit uses unitType: row_house | flat and tenant-unique unitIdentifier.

Row house: blockId and wingId must be null.

Flat: blockId is required; wingId is optional.

Resident join request accepts unitId and verifies the Unit in the selected society.

society_members.unit_id replaces unit_identifier.

Resident uniqueness uses a partial unique index on (society_id, user_id, unit_id) where unit_id IS NOT NULL; Admin/Guard uniqueness uses (society_id, user_id, role) where unit_id IS NULL.

Every URL ID is loaded with society_id; access-token tenant, URL tenant, and record tenant must match.

Admin has structure write permission. Resident/Guard have only workflow-required read permission.

Referenced structure deletion returns conflict and performs no partial mutation.

Assisted onboarding transaction becomes Society → optional Blocks → optional Wings → Units → first Admin → approved Admin membership.

Non-impact guarantee

Phone/password login, selection JWT, access JWT, opaque refresh-token rotation, web/mobile refresh handling, Auth middleware, existing protected Society API, Redis/BullMQ, Socket.IO, logging, i18n, and error envelope remain unchanged.

Generated strictly from six source documents: PRD.md, RULES.md, Design.md, MysocietyBackendArchitecture.md, MysocietyDatabaseDesign.md, MysocietyPostgresqlDrizzleSchema.md. Nothing below invents a feature, API, table, workflow, or business rule beyond what those six documents state. Wherever a detail is not present in the source set, this document says "Not specified in the provided documentation." rather than guessing.

Updated against a revised PRD.md/RULES.md (resident sub-roles — Owner-Resident, Non-Resident Owner/Landlord, Tenant-Resident — plus the Tenant Governance Dashboard, Remote Property Tax & NOC Vault, Move-In/Move-Out (NOC) Management, Amenity Rental Manager, guard Two-Way SOS broadcast, Gate Activity Monitor 90-day retention/guard-scope rule, financial maker-checker split, and the removal of mandatory legal-document uploads). Design.md, MysocietyBackendArchitecture.md, MysocietyDatabaseDesign.md, and MysocietyPostgresqlDrizzleSchema.md were not resupplied alongside this revision, so all content newly added in this pass is sourced only from PRD.md/RULES.md; any table/field/architecture-level detail those four documents would normally supply is marked "Not specified in the provided documentation" for the new modules rather than carried over by inference.

1. Project Overview

Purpose: MySociety (formerly "IN-OUT") is a Society Management SaaS that digitalizes daily operations for Indian residential societies, replacing the informal, miss-management-prone coordination between admins/residents/guards that traditional societies rely on today.

Backend Scope: A Node.js/Express REST API backing three role-specific dashboards (Secretary/Admin, Resident, Security Guard), multi-tenant by society_id, covering: onboarding (with verification/duplicate-flat/audit checks, no mandatory legal-document uploads), user/tenancy approval, financial ledger with maker-checker approval, invoicing/billing with bill routing, payments (Razorpay) with a payment edit & audit trail, complaints, notices/polls, community (Society Square) + Official Broadcast chat, gate activity monitoring (guard-scoped, 90-day retention), guest/visitor management (guard-initiated approval, resident pre-approved QR), Move-In/Move-Out (NOC) gate passes, amenity rentals, landlord tenant-governance and remote property/NOC vault, SOS alerts (including guard-broadcast alerts), emergency directory, and a cross-cutting notification hub.

Resident sub-roles (PRD.md Section 3, Section 4): the Resident archetype is server-enforced into three sub-roles with distinct permissions — Owner-Resident (property owner residing in the society), Non-Resident Owner / Landlord (property owner residing elsewhere; property oversight, financials, tenant governance), and Tenant-Resident (active resident renting the property; daily operational amenities and gate security). Permissions are server-enforced authorization rules, not UI-only labels (PRD.md Section 4).

Objectives (from PRD):

Give admin/secretary, and each resident sub-role (Owner-Resident, Landlord, Tenant-Resident), and guard, a dedicated, minimal, senior-citizen-friendly dashboard (zero nested menus, high-contrast typography, large iconography).

Support English, Hindi, and Gujarati throughout.

Replace ad hoc/manual society coordination with a structured digital workflow, specifically for guest entry, dues/payments, complaints, notices, move-in/move-out, and amenity bookings.

Keep tenant/landlord onboarding fast and frictionless — no mandatory legal document uploads (e.g. Lease Agreements, Police Verification Certificates) — while preserving role separation between Admin, Resident, and Guard (PRD.md; RULES.md Section 2, Section 6, Section 9).

Technologies mentioned in documents (RULES.md Section 4):

Layer

Choice

Language

TypeScript (strict mode)

Runtime/Framework

Node.js + Express

Database

PostgreSQL (multi-tenant, one society = one tenant scope)

ORM

Drizzle ORM

Validation

Zod

Queue/Jobs

Redis + BullMQ

Auth

Phone/password + 5-minute Selection JWT + 15-minute Access JWT + 30-day opaque rotating refresh session

Payments

Razorpay SDK

Realtime

Socket.IO or native ws — stated as an either/or, not resolved

File/Receipt storage

S3-compatible bucket (e.g. AWS S3, Cloudflare R2)

PDF generation

pdfkit or puppeteer (headless) — stated as an either/or, not resolved

QR codes

qrcode (generate) + html5-qrcode or a native scanner (scan)

WhatsApp/Email

WhatsApp Business API (or Gupshup/Twilio) + nodemailer or Resend/SendGrid

Logging

pino

Testing

vitest or jest + supertest

Env management

dotenv + Zod-validated env schema at boot

i18n

i18next (or equivalent)

2. Backend Architecture Summary

(Exactly as described in MysocietyBackendArchitecture.md.)

Modules

auth, society, society-structure, onboarding-requests, user-management, financial-ledger, complaints, notices-polls, chat, activity-feed, invoices, sos, payments, dues, family-management, guest-management, notifications, emergency-directory, tenancy-governance, move-in-move-out, amenity-rental.

Note: tenancy-governance (Tenant Governance Dashboard + Remote Property Tax & NOC Vault, PRD.md Section 4-Resident Landlord X/XI), move-in-move-out (Move-In/Move-Out NOC Management, gate-pass request, and truck scanning, PRD.md Sections 4A.X, 4-Resident Tenant XIII, 4-Guard V), and amenity-rental (Amenity Rental Manager, PRD.md Section 4A.XI) are modules required by the PRD's described features; their internal folder/file breakdown is not specified in the provided documentation (no Backend Architecture update was supplied for these), so they are listed here following the same one-folder-per-domain convention as the other modules, without inventing internal structure beyond that convention.

Layer Architecture / Folder Responsibilities

Folder

Responsibility

config/

Zod-validated env schema loaded at boot; app refuses to start if a required env var is missing

db/

Drizzle ORM schema, migrations, tenant (society_id) convention

modules/

One folder per feature/domain; routes, controller/service, validation scoped per module

middleware/

Auth (JWT/session + role + society-ID check), central error handler, async-handler wrapper

jobs/

BullMQ queues/workers for anything that must not block the HTTP response (notifications, WhatsApp/email, PDF generation)

realtime/

Socket.IO/ws handlers for guest-approval popups, live activity feed, chat, SOS pings

errors/

Typed error classes: NotFoundError, ValidationError, UnauthorizedError, ConflictError

locales/

en, hi, gu i18next string catalogs

lib/

Shared SDK wrappers: Razorpay client, S3 client, QR sign/verify helper, PDF util, pino logger

Note: A distinct "repository"/data-access layer name is not specified in the provided documentation. Database access via Drizzle is treated as owned inside each module's service layer.

Request Flow (RULES.md Section 5, verbatim)

route → validate → service → respond

Expanded (Backend Architecture Section 6):

Client
  → Route (thin)
  → Auth/Tenant Middleware (verifies JWT/session; extracts role + society_id; enforces society_id scoping)
  → Validation (Zod schema on body/query/params)
  → Service (business logic; DB transactions for multi-table writes)
  → Database (PostgreSQL via Drizzle, every query scoped by society_id)
  → Response (success shape: not specified; error shape: { error: { code, message } })

Response Flow

Success response shape is not specified in the provided documentation. Error response shape is fixed: { error: { code, message } } (RULES.md Section 7).

Authentication Flow

After phone/password login, the server issues a 5-minute Selection JWT. The user selects an active membership; the server re-verifies role and Society before issuing a 15-minute Access JWT plus a 30-day opaque rotating refresh token.

Authorization Flow

Enforced at the service layer, keyed off role + society_id from the JWT/session payload (Database Design §10.1). Postgres Row-Level Security is recommended as defense-in-depth but not mandated by any source document.

Validation Flow

Every request body/query/params parsed through a Zod schema before touching a service (RULES.md Section 4).

Error Handling Flow

Central error-handling middleware in Express — all thrown errors funnel through it. Typed error classes map to consistent HTTP status codes and the uniform JSON error shape. Stack traces/internal details are never leaked to the client in production; they are logged server-side via pino (RULES.md Section 7).

3. API Inventory

Every API listed below is derived from an explicitly described feature/responsibility in PRD.md, RULES.md, Design.md, or the module responsibilities in MysocietyBackendArchitecture.md, cross-referenced against the tables in MysocietyDatabaseDesign.md / MysocietyPostgresqlDrizzleSchema.md. No API beyond what these features require has been added. Exact endpoint paths beyond the two given verbatim in Backend Architecture (/auth/login, /auth/select-role, /onboarding/resident-request, /onboarding/guard-request, /onboarding/approve) are not specified in the provided documentation — the paths below follow the module-per-feature/REST convention the documents establish, and should be treated as a reasonable implementation of the described features rather than a documented literal spec.

#

Module

API Name

Method

Endpoint

Purpose

Auth Req'd

Roles Allowed

DB Tables Used

1

auth

Login

POST

/auth/login

Authenticate user

No

All

users

2

auth

Select Role

POST

/auth/select-role

Post-login role selection

Yes

All

society_members, users

3

society

Legacy Create Society (disabled after platform migration)

POST

/society

Superseded by POST /platform/societies; tenant Admin requests are rejected

Yes

None

societies

4

society

Get Society Settings

GET

/society/:societyId

View society profile/settings

Yes

Admin, Resident, Guard

societies

5

onboarding-requests

Resident Join Request

POST

/onboarding/resident-request

Resident requests to join a society by name

Yes

Resident

society_members

6

onboarding-requests

Guard Join Request

POST

/onboarding/guard-request

Guard requests to join a society by name

Yes

Guard

society_members

7

onboarding-requests

List Pending Requests

GET

/onboarding/requests

Admin views pending join requests

Yes

Admin

society_members

8

onboarding-requests

Approve Request

POST

/onboarding/approve

Approve a resident/guard join request

Yes

Admin

society_members

9

onboarding-requests

Reject Request

POST

/onboarding/reject

Reject a resident/guard join request

Yes

Admin

society_members

10

user-management

Invite User

POST

/users/invite

Admin invites a new user

Yes

Admin

invites

11

user-management

List Members

GET

/users/members

Admin views society roster

Yes

Admin

society_members, users

12

user-management

Revoke Invite

POST

/users/invite/:inviteId/revoke

Admin revokes a sent invite

Yes

Admin

invites

13

financial-ledger

Create Ledger Entry

POST

/finance/ledger

Admin adds income/expense entry

Yes

Admin

financial_ledger_entries, attachments

14

financial-ledger

List Ledger Entries

GET

/finance/ledger

Admin views all financial entries

Yes

Admin

financial_ledger_entries

15

financial-ledger

Get Ledger Entry

GET

/finance/ledger/:entryId

Admin views one entry's detail

Yes

Admin

financial_ledger_entries, attachments

16

financial-ledger

Update Ledger Entry

PATCH

/finance/ledger/:entryId

Admin edits an entry

Yes

Admin

financial_ledger_entries

17

financial-ledger

Delete Ledger Entry

DELETE

/finance/ledger/:entryId

Admin soft-deletes an entry

Yes

Admin

financial_ledger_entries

18

complaints

Raise Complaint

POST

/complaints

Resident raises a new complaint

Yes

Resident

complaints

19

complaints

List Complaints

GET

/complaints

View all complaints (open/in-progress/resolved)

Yes

Admin, Resident

complaints

20

complaints

Get Complaint

GET

/complaints/:complaintId

View one complaint + status history

Yes

Admin, Resident

complaints, complaint_status_history

21

complaints

Update Complaint Status

PATCH

/complaints/:complaintId/status

Admin changes complaint status

Yes

Admin

complaints, complaint_status_history

22

notices-polls

Create Notice/Poll

POST

/notices

Admin creates a notice or poll, with attachment/description

Yes

Admin

notices, poll_options, attachments

23

notices-polls

List Notices/Polls

GET

/notices

View notices/polls feed

Yes

Admin, Resident

notices

24

notices-polls

Get Notice/Poll

GET

/notices/:noticeId

View one notice/poll detail, incl. results/view count

Yes

Admin, Resident

notices, poll_options, poll_votes, notice_views

25

notices-polls

Mark Notice Viewed

POST

/notices/:noticeId/view

Record a resident's view of a notice (engagement tracking)

Yes

Resident

notice_views

26

notices-polls

Cast Poll Vote

POST

/notices/:noticeId/vote

Resident votes on a poll

Yes

Resident

poll_votes

27

chat

List Channels

GET

/chat/channels

List community + admin-broadcast channels

Yes

Admin, Resident, Guard

chat_channels

28

chat

Get Channel Messages

GET

/chat/channels/:channelId/messages

Fetch a channel's message history

Yes

Admin, Resident, Guard

chat_messages

29

chat

Send Channel Message

POST

/chat/channels/:channelId/messages

Post a message (community: any member; broadcast: admin only)

Yes

Admin, Resident, Guard (community only)

chat_messages

30

activity-feed

List Activity Feed

GET

/activity

View visitor entry/exit and other logged activity

Yes

Admin, Resident, Guard

gate_activity_logs

31

invoices

Generate Invoice

POST

/invoices

Admin generates invoice for all members or a specific member, incl. split

Yes

Admin

invoices, invoice_line_items

32

invoices

List Invoices

GET

/invoices

Admin views all invoices; resident views own

Yes

Admin, Resident

invoices

33

invoices

Get Invoice

GET

/invoices/:invoiceId

View one invoice + line items

Yes

Admin, Resident

invoices, invoice_line_items

34

sos

Trigger SOS

POST

/sos

Resident or guard raises an SOS alert

Yes

Resident, Guard

sos_alerts

35

sos

List SOS Alerts

GET

/sos

Admin/guard views active/past SOS alerts

Yes

Admin, Guard

sos_alerts

36

sos

Resolve/Acknowledge SOS

PATCH

/sos/:alertId

Admin/guard acknowledges or resolves an alert

Yes

Admin, Guard

sos_alerts

37

payments

Create Payment Order

POST

/payments/:invoiceId/pay

Resident pays a pending invoice via Razorpay

Yes

Resident

payments

38

payments

Razorpay Webhook

POST

/payments/webhook

Razorpay payment status callback

No (signature-verified)

System

payments, invoices

39

payments

Get Payment / Receipt

GET

/payments/:paymentId

Resident downloads/views receipt

Yes

Resident, Admin

payments, invoices

40

payments

Edit/Correct Payment

PATCH

/payments/:paymentId/correct

Admin corrects a payment (pending→paid, paid→corrected, corrected→paid)

Yes

Admin

payments, invoices, audit_logs

41

dues

List Pending Dues

GET

/dues/pending

Resident views pending dues

Yes

Resident

invoices

42

dues

List Completed Dues

GET

/dues/completed

Resident views completed dues

Yes

Resident

invoices, payments

43

family-management

Add Family Member

POST

/family/members

Resident adds a family member

Yes

Resident

family_members

44

family-management

List Family Members

GET

/family/members

Resident views own family members

Yes

Resident

family_members

45

family-management

Update Family Member

PATCH

/family/members/:memberId

Resident edits family member detail

Yes

Resident

family_members

46

family-management

Delete Family Member

DELETE

/family/members/:memberId

Resident removes a family member

Yes

Resident

family_members

47

family-management

Add Vehicle

POST

/family/vehicles

Resident adds a vehicle

Yes

Resident

vehicles

48

family-management

List Vehicles

GET

/family/vehicles

Resident views own vehicles; guard looks up plate

Yes

Resident, Guard

vehicles

49

family-management

Update Vehicle

PATCH

/family/vehicles/:vehicleId

Resident edits vehicle detail

Yes

Resident

vehicles

50

family-management

Delete Vehicle

DELETE

/family/vehicles/:vehicleId

Resident removes a vehicle

Yes

Resident

vehicles

51

guest-management

Guard Log Guest Arrival

POST

/guests/approval-requests

Guard logs a new guest + destination, triggers resident approval

Yes

Guard

guest_approval_requests

52

guest-management

Resident Respond to Guest Request

PATCH

/guests/approval-requests/:requestId

Resident accepts/rejects a guard-initiated guest request

Yes

Resident

guest_approval_requests, gate_activity_logs

53

guest-management

Pre-Register Guest (Generate QR)

POST

/guests/pre-register

Resident pre-registers an upcoming guest, generates time-boxed QR

Yes

Resident

guests

54

guest-management

List Pre-Registered Guests

GET

/guests/pre-register

Resident views own pre-registered guests

Yes

Resident

guests

55

guest-management

Scan Guest QR

POST

/guests/scan

Guard scans a guest's QR to log entry

Yes

Guard

guests, gate_activity_logs

56

notifications

List Notifications

GET

/notifications

Resident/guard views notification hub

Yes

Admin, Resident, Guard

notifications

57

notifications

Mark Notification Read

PATCH

/notifications/:notificationId/read

Recipient marks a notification read

Yes

Admin, Resident, Guard

notifications

58

emergency-directory

List Emergency Contacts

GET

/emergency-contacts

View nearest emergency services (society + platform default)

Yes

Admin, Resident, Guard

emergency_contacts

59

tenancy-governance

Link Tenant

POST

/tenancy/link

Landlord links a registered Tenant to their flat (PRD.md Section 4-Resident Landlord X)

Yes

Non-Resident Owner (Landlord)

Not specified in the provided documentation

60

tenancy-governance

View Tenant Link

GET

/tenancy/link/:linkId

Landlord views tenant basic contact info and lease duration

Yes

Non-Resident Owner (Landlord)

Not specified in the provided documentation

61

tenancy-governance

Unlink Tenant / Terminate Lease

PATCH

/tenancy/link/:linkId/terminate

Landlord unlinks tenant / terminates lease — stateful transition with effective date, explicit landlord approval, authenticated action logging, historical record preserved

Yes

Non-Resident Owner (Landlord)

Not specified in the provided documentation

62

tenancy-governance

Digital Rental Onboarding

POST

/tenancy/rental-onboarding

Tenant inputs basic tenancy details and links profile to Landlord's account, no legal document uploads required (PRD.md Section 4-Resident Tenant XII)

Yes

Tenant-Resident

Not specified in the provided documentation

63

tenancy-governance

Upload NOC Vault Document

POST

/tenancy/noc-vault

Landlord securely stores property deeds, share certificates, tax receipts (PRD.md Section 4-Resident Landlord XI)

Yes

Non-Resident Owner (Landlord)

Not specified in the provided documentation

64

tenancy-governance

List/Download NOC Vault Documents

GET

/tenancy/noc-vault

Landlord views/downloads vault contents; all downloads and vault accesses audited

Yes

Non-Resident Owner (Landlord)

Not specified in the provided documentation

65

tenancy-governance

Remote NOC Approval / Co-Sign

POST

/tenancy/noc-vault/:documentId/approve

Landlord's explicit authenticated approval for remote NOC / Move-Out Gate Pass co-signing; historical gate-pass records preserved

Yes

Non-Resident Owner (Landlord)

Not specified in the provided documentation

66

move-in-move-out

Request Move-In/Move-Out Gate Pass

POST

/move-pass

Owner-Resident/Tenant requests a digital Gate Pass for moving day, specifying date, moving company, vehicle number (PRD.md Sections 4A.X, 4-Resident Tenant XIII)

Yes

Owner-Resident, Tenant-Resident

Not specified in the provided documentation

67

move-in-move-out

List/Get Move Gate Pass

GET

/move-pass / /move-pass/:passId

View own gate pass requests / status; Admin views all

Yes

Admin, Owner-Resident, Non-Resident Owner (Landlord), Tenant-Resident

Not specified in the provided documentation

68

move-in-move-out

Approve/Reject Move Gate Pass (NOC)

PATCH

/move-pass/:passId/decision

Admin (and Landlord, for tenant move-out) reviews and approves the digital Gate Pass; requires clearing pending maintenance dues and issuing a digital NOC before approval

Yes

Admin, Non-Resident Owner (Landlord — tenant move-out only)

Not specified in the provided documentation

69

move-in-move-out

Scan Move-In/Move-Out Truck Pass

POST

/move-pass/scan

Guard scans the tenant/owner's Move-In/Out Gate Pass QR; indicates whether the Admin NOC is Approved (PRD.md Section 4-Guard V)

Yes

Guard

Not specified in the provided documentation

70

amenity-rental

Create Amenity

POST

/amenities

Admin creates a bookable society asset (Clubhouse, Guest Rooms, Party Lawn, Tennis Courts) with rates, deposits, usage rules (PRD.md Section 4A.XI)

Yes

Admin

Not specified in the provided documentation

71

amenity-rental

List Amenities

GET

/amenities

View bookable amenities and their rates/rules

Yes

Admin, Owner-Resident, Tenant-Resident

Not specified in the provided documentation

72

amenity-rental

Book Amenity

POST

/amenities/:amenityId/bookings

Owner-Resident/Tenant-Resident books an amenity slot (PRD.md Section 4 Resident Sub-Role Matrix — Non-Resident Owner not eligible)

Yes

Owner-Resident, Tenant-Resident

Not specified in the provided documentation

73

amenity-rental

List/Get Amenity Bookings

GET

/amenities/:amenityId/bookings / /amenities/bookings/:bookingId

View own bookings / admin views all

Yes

Admin, Owner-Resident, Tenant-Resident

Not specified in the provided documentation

74

sos

Guard Broadcast Emergency Alarm

POST

/sos/broadcast

Guard manually broadcasts a campus-wide or block-specific emergency alarm (e.g. fire, security breach) to all resident dashboards (PRD.md Section 4-Guard VI)

Yes

Guard

Not specified in the provided documentation

Notes on scope boundaries (per the strict "do not invent" rule):

No API is listed for vendor directory or staff attendance — these appear only in RULES.md Section 11 "Known Gaps to Track" with zero feature detail, and are explicitly marked out of scope in Database Design §1.5/§14.7.

The Design.md "Pop for Guest Approval" modal's UI states (initial/pending/success/failure, duplicate-click prevention, focus management, 5-minute cached-result window for duplicate guard requests) are client-side/UI behaviors of API #52 and are documented in Section 4 and Section 8 below, not separate APIs.

APIs #59–74 (tenancy-governance, move-in-move-out, amenity-rental, and the guard SOS broadcast) are new modules/endpoints required by the updated PRD.md (Sections 3, 4, 4A.X–XI, 4-Resident Landlord/Tenant specialized features, 4-Guard V–VI). No Database Design or Backend Architecture update accompanied this PRD revision, so their database table names are "Not specified in the provided documentation" rather than invented — table names for these features must be confirmed against a schema-design pass before implementation, consistent with RULES.md Section 8's rule that the schema not be changed/extended without explicit confirmation.

The Universal QR Access Scanner (API #55, Scan Guest QR) now also validates Amenity Booking passes per PRD.md Section 4-Guard IV ("read resident-generated Pre-Approved Guest QR codes and Amenity Booking passes"); the amenity-booking scan path reuses this endpoint's contract until a schema pass distinguishes the two QR payload types, which is not specified in the provided documentation.

4. API Details

Grouped by module. Fields not present in the source documents are marked "Not specified in the provided documentation."

4.1 auth

POST /auth/login

Purpose: Authenticate a user.

Authentication: None (this is the entry point).

Authorization: N/A.

Request Body: Phone number and password, plus platform (web or mobile) according to the locked Auth contract.

Validation: Not specified in the provided documentation beyond the general rule that phone follows an E.164-like format and password (if used) is min 8 chars/1 number/1 special (Database Design §4.2 — noted as a business rule enforced at the API, not DB).

Processing Steps: Validate credentials → issue session/JWT.

Business Logic: After login, every user is asked for their role (RULES.md Section 2; PRD.md Section 4).

Database Operations: Read users.

Response: Not specified in the provided documentation.

Possible Errors: UnauthorizedError (invalid credentials).

Constraints: Auth payload must be able to carry role + society ID once role/society are established (RULES.md Section 4).

Edge Cases: Not specified in the provided documentation.

POST /auth/select-role

Purpose: Post-login role selection, branching into admin/resident/guard onboarding.

Authentication: Required (post-login).

Authorization: Any authenticated user without a finalized role/society context yet.

Request Body: Role selection (admin | resident | guard) — exact field name not specified in the provided documentation.

Business Logic: Admin selection is valid only for an existing approved Admin membership created through platform-issued invitation activation. It never branches to tenant society creation. Resident selection branches to onboarding/resident-request; Guard selection branches to onboarding/guard-request.

Database Operations: Read/write society_members (initial pending row context), users.

Response / Errors / Constraints / Edge Cases: Not specified in the provided documentation.

4.2 society

POST /society (legacy tenant route)

Purpose: Compatibility-only route after migration; it must not create a society.

Authentication: Required.

Authorization: No tenant role is authorized; return a stable forbidden/deprecated error that directs clients to the Platform Super Admin provisioning workflow.

Request Body / Validation: Do not process creation input after migration.

Business Logic / Database Operations: No writes. Platform Super Admin uses POST /api/v1/platform/societies; the approved control-plane contract and founding-Admin activation transaction are defined in the amendment above.

Response / Errors: Not specified in the provided documentation beyond the general error shape { error: { code, message } }.

Constraints: structure_config and pincode CHECK constraints (Database Design §4.1).

GET /society/:societyId

Purpose: View society profile/settings.

Authentication: Required.

Authorization: Admin, Resident, Guard — own society only (society_id scoping, RULES.md Section 5).

Database Operations: Read societies.

4.3 onboarding-requests

Field

Resident Request (POST /onboarding/resident-request)

Guard Request (POST /onboarding/guard-request)

List Pending (GET /onboarding/requests)

Approve (POST /onboarding/approve)

Reject (POST /onboarding/reject)

Purpose

Resident enters society name; request sent to admin/secretary (PRD.md Section 4)

Guard enters society name; request sent to admin/secretary (PRD.md Section 4)

Admin views pending join requests

On approval, user enters the society dashboard (PRD.md Section 4)

Reject a join request; history stays visible to admin (Database Design §1.6)

Auth

Yes

Yes

Yes

Yes

Yes

Roles

Resident (self)

Guard (self)

Admin

Admin

Admin

Request Body

Society name, resident name, valid unitId

Society name

—

Request ID

Request ID

DB Ops

Insert society_members (status=pending)

Insert society_members (status=pending)

Read society_members (status=pending)

Update society_members (status=approved, decided_at, decided_by)

Update society_members (status=rejected, decided_at, decided_by)

Constraints

Same-tenant Unit FK plus partial UNIQUE (society_id,user_id,unit_id) where unit_id IS NOT NULL prevents duplicate resident requests

Partial UNIQUE (society_id,user_id,role) where unit_id IS NULL

—

decided_by FK is a self-reference to society_members.id (Database Design §4.3)

Same

Business Rule

If new user chooses resident role, name-based request → admin approval → dashboard entry

If new user chooses guard role, request per society name → admin approval

—

Approving a resident is documented (RULES.md Section 5) as needing a transaction: "approving a resident + creating their dashboard access"

Rejected requests remain visible in history (Database Design §1.6 edge case)

4.4 user-management

POST /users/invite — Admin invites a new user (PRD.md Section 4A.I). Inserts invites (role: resident|guard, token, expires_at, status=sent). FK society_id, invited_by.
GET /users/members — Admin views the roster. Reads society_members joined with users.
POST /users/invite/:inviteId/revoke — Admin revokes an invite. Updates invites.status to revoked.

4.5 financial-ledger

POST /finance/ledger

Purpose: Admin/secretary adds a new expense or income entry with description or receipt (PRD.md Section 4A.II).

Authorization: Admin only — resident has no access (Database Design §10.1 permission matrix).

Level 4.8A Request Body: type (income|expense), category, amount, description, entry_date.

Validation: amount > 0 (CHECK constraint, Database Design §4.8).

Business Logic: For every new entry, the resident is notified with the description (PRD.md Section 4A.II) — this notification is queued via BullMQ, never sent synchronously (RULES.md Section 5).

Database Operations (Level 4.8A): Insert financial_ledger_entries and an immutable audit_logs creation record in one transaction.

Optional Receipt Attachment (Level 4.8B): Product decision dated 2026-07-28: receipt/bill attachment is optional and accepts JPG, PNG, or PDF up to 5 MiB by default. The backend creates a five-minute presigned PUT URL for private S3-compatible storage, verifies Content-Type and Content-Length with HeadObject, then confirms the attachments row. Database metadata is storage_key, original_file_name, mime_type, size_bytes, created_at, and nullable deleted_at; file bytes are never stored in PostgreSQL or on local production disk.

Level 4.8B APIs: POST /finance/ledger/:entryId/attachments/upload-url, POST /finance/ledger/:entryId/attachments/confirm, GET /finance/ledger/:entryId/attachments/:attachmentId/download-url, and DELETE /finance/ledger/:entryId/attachments/:attachmentId. All are Admin-only and tenant-scoped from the verified Access Token.

Attachment Audit and Privacy: Attachment confirm/delete appends immutable audit_logs records. Downloads use short-lived signed URLs. The ledger notification payload uses the MySociety company logo and a ledger-detail deep link; private receipt images are not exposed in lock-screen notification payloads.

Errors: ValidationError if amount <= 0.

GET /finance/ledger / GET /finance/ledger/:entryId — Admin-only read access; residents are notified of entries but the ledger itself is admin-only per PRD ("This feature shows all the financial details to the admin/secretary only").
PATCH /finance/ledger/:entryId — Admin edits an entry; the previous and new values are appended to audit_logs without overwriting prior audit records.
DELETE /finance/ledger/:entryId — Soft delete only (deleted_at), per Database Design §10.5; the deletion is appended to audit_logs.

Maker-checker status: Product decision dated 2026-07-28: maker-checker is deferred from the MVP Level 4.8A implementation because the current schema and API inventory do not define approval status, approver, approve/reject endpoints, or single-Admin fallback fields. Level 4.8A remains Admin-only CRUD with immutable audit history. A future schema/API decision must enforce that a maker cannot approve their own entry, rejection requires a reason, and single-Admin societies can disable or auto-approve the workflow.

4.6 complaints

POST /complaints — Resident raises a new complaint (PRD.md Section 4-Resident.VI). Inserts complaints (status=open) and a corresponding complaint_status_history row (creation entry).
GET /complaints — Admin sees all complaints; resident sees all complaints per PRD ("all the complaints in the society"), plus can raise new ones. Roles allowed: Admin, Resident.
GET /complaints/:complaintId — Includes complaint_status_history for the "solved / in process" trail (PRD.md Section 4A.III).
PATCH /complaints/:complaintId/status

Authorization: Admin only (constraint: only admin changes status — Database Design §10.1).

Business Logic: Every status change is recorded as an immutable row in complaint_status_history (Database Design §1.4, §4.13) — insert-only, never updated.

Business Constraint: A complaint's status trail is append-only; a complaint cannot silently lose its history.

4.7 notices-polls

POST /notices

Purpose: Admin creates a notice or poll with attached document or description (PRD.md Section 4A.IV).

Authorization: Admin only (create/update — Database Design §10.1).

Request Body: kind (notice|poll), title, description, optional poll_closes_at (required if kind=poll), optional attachment, poll options if kind=poll.

Validation: CHECK kind = 'poll' OR poll_closes_at IS NULL (Database Design §4.14). poll_closes_at must be in the future at creation time (Database Design §9).

Business Logic/Edge Case: A poll must have at least 2 options; the DB cannot enforce a minimum child-row count, so the service layer must create the notice row and ≥2 option rows atomically in one transaction (Database Design §1.6, §4.15).

Database Operations: Insert notices; insert poll_options (if poll); insert attachments (if attached). Transaction required.

Notification: Pushed to the resident app on creation (PRD.md Section 4A.IV) — queued via BullMQ.

GET /notices / GET /notices/:noticeId — View feed / detail with results and view/response tracking ("how many resident seen them" — PRD.md Section 4A.IV; Database Design §1.4).
POST /notices/:noticeId/view — Records a notice_views row; Composite UNIQUE (notice_id,society_member_id) means only the first view is recorded (Database Design §4.17).
POST /notices/:noticeId/vote

Authorization: Resident only.

Business Rule: One vote per resident per poll — the source flags this as not cleanly enforceable at the DB level today: poll_votes lacks a denormalized notice_id, so the uniqueness would need either a join-based check or a recommended-but-not-yet-applied schema change (Database Design §4.16, §7; Drizzle Schema §3). This must be enforced at the service layer until that schema change is confirmed.

Database Operations: Insert poll_votes (FK poll_option_id, society_member_id).

4.8 chat

GET /chat/channels — Two channel types exist per society: community (all members) and admin_broadcast (admin posts, all others read-only) — Composite UNIQUE (society_id,channel_type) guarantees exactly one of each (Database Design §4.18).
GET /chat/channels/:channelId/messages — Channel members only.
POST /chat/channels/:channelId/messages

Authorization: Community channel — any member. Admin-broadcast channel — admin only (RULES.md Section 3: "a chat where only admin/secretary can message and all other member were joined").

Business Constraint (service-layer, not DB): If channel_type = admin_broadcast, sender_id's role must be admin (Database Design §4.19).

Realtime: Delivered via Socket.IO/ws chat events (RULES.md Section 4; Backend Architecture Section 2.8).

4.9 activity-feed

GET /activity — Visitor entry/exit and other events visible to admin (PRD.md Section 4A.VI), guard's full daily directory (PRD.md Section 4-Guard.III), and resident's own visitors (Database Design §3 "Viewed by" column).

Database Operations: Read gate_activity_logs, composite index (society_id, occurred_at) for pagination (Database Design §12).

Performance: Cursor-based (keyset) pagination on created_at/occurred_at + id, not OFFSET, once volumes grow (Database Design §11).

4.10 invoices

POST /invoices

Purpose: Admin generates invoices for all members or a specific member; supports split maintenance bills (PRD.md Section 4A.VII).

Validation: total_amount > 0 (Database Design §4.9 CHECK).

Business Constraint (flagged, unresolved): UNIQUE (society_member_id, billing_period) enforces one maintenance invoice per unit per month, but PRD's "specific user" ad-hoc invoicing may not map cleanly to this monthly-cycle constraint — this is explicitly flagged as unresolved in the source (Database Design §4.9, §14.5; Drizzle Schema §7 item 6), not silently patched here.

Database Operations: Insert invoices; insert invoice_line_items (split breakdown). Business rule (service-layer/trigger, not a DB CHECK): SUM(invoice_line_items.amount) = invoices.total_amount (Database Design §4.10, §7 note; Drizzle Schema §3).

Related job: Invoice PDF generation queued via BullMQ (RULES.md Section 5).

GET /invoices / GET /invoices/:invoiceId — Admin sees all; resident sees only their own (Database Design §3 "Viewed by").

4.11 sos

POST /sos — Resident or guard triggers an SOS alert (PRD.md Sections 4A.VIII, 4-Resident.IV, 4-Guard.VI). Inserts sos_alerts (status=active). Never deleted (safety audit record — Database Design §4.23). One-tap SOS panic button simultaneously sounds an alarm on the Guard dashboard, alerts the Admin, and notifies emergency family contacts (PRD.md Section 4-Resident IV).
GET /sos — Admin/guard view active or resolved alerts (Database Design §10.1: Guard can "read/acknowledge"; Admin can "read/resolve all").
PATCH /sos/:alertId — Acknowledge/resolve; sets resolved_by, resolved_at.

POST /sos/broadcast

Purpose: Guard manually broadcasts a campus-wide or block-specific emergency alarm (e.g. fire, security breach) to all resident dashboards — a two-way SOS capability distinct from a resident-triggered SOS (PRD.md Section 4-Guard VI).

Authorization: Guard only.

Database Operations: Not specified in the provided documentation — whether this reuses sos_alerts with a source=guard_broadcast distinction or a separate table is not given by any source document.

Realtime: SOS ping/broadcast events via Socket.IO/ws (RULES.md Section 4), delivered to all resident dashboards in the society (or block, if block-specific).

Realtime: SOS ping events via Socket.IO/ws (RULES.md Section 4).

4.12 payments

POST /payments/:invoiceId/pay

Purpose: Resident pays a pending bill via the payment portal (PRD.md Section 4-Resident.II).

Business Rule: Payments go entirely through Razorpay's hosted checkout/order flow — the app never touches raw card data (RULES.md Section 4, Section 9).

Database Operations: Insert payments (status=created) with razorpay_order_id, idempotency_key.

Response: After paying, resident is given a receipt, shared to WhatsApp/email or directly downloadable (PRD.md Section 4-Resident.II) — receipt generation and WhatsApp/email send are both queued via BullMQ, never synchronous (RULES.md Section 5).

POST /payments/webhook

Authentication: No user auth; signature-verified instead (razorpay_signature).

Business Logic: Must handle payment failure, webhook signature mismatch, and duplicate webhook delivery via idempotency_key (RULES.md Section 7 — "money-related bugs are the highest-cost bugs in this app").

Database Operations: Update payments.status, paid_at; update invoices.status.

Constraint: UNIQUE razorpay_order_id, UNIQUE idempotency_key (Database Design §4.11) — dedup lookups for webhook idempotency.

GET /payments/:paymentId — Resident/admin views or downloads the receipt.

PATCH /payments/:paymentId/correct

Purpose: Admin/secretary edits/corrects payments (PRD.md Section 4A.IX).

Authorization: Admin only, role-based.

Business Logic (exact rules from PRD.md Section 4A.IX):

Allowed transitions: pending→paid, paid→corrected, corrected→paid.

Original transaction data is immutable — payments are never updated or deleted in place (Database Design §4.11, §5); every edit creates a new audit record (actor, timestamp, reason) rather than modifying the original entry.

Residents are notified of corrections via in-app + email.

Corrected payment amounts sync the receipt, dues, and completed-dues records.

The prior receipt is marked deprecated; a replacement receipt is generated and shared via email/WhatsApp.

Database Operations: Insert audit_logs (action="payment.corrected", actor, metadata diff); update invoices/dues-derived state; new payment/receipt record generated. Transaction required (multi-table write).

4.13 dues

GET /dues/pending / GET /dues/completed — Resident views pending vs. completed dues (PRD.md Section 4-Resident.V). Reads invoices filtered by status, joined to payments for completed dues.

4.14 family-management

CRUD for family_members (full name, relation, age, phone) and vehicles (plate number, vehicle type, model) — Resident adds details about family members and vehicles (PRD.md Section 4-Resident.III).

Validation: family_members.age must be 0–120 (Database Design §4.5 CHECK).

Guard access: Guard can look up vehicles by plate number at the gate (Database Design §10.1) — the cross-table plate-number uniqueness across societies is flagged as needing a denormalized society_id column on vehicles, recommended but not yet applied in the schema (Database Design §6, §4.6; Drizzle Schema §3 item 5) — enforced at the service layer until that column is added.

4.15 guest-management

POST /guests/approval-requests

Purpose: Guard logs a new guest's arrival and destination; triggers a resident notification/approval popup (PRD.md Section 4-Guard.II).

Database Operations: Insert guest_approval_requests (status=pending, version=1 for optimistic concurrency).

Realtime: Guard-notified-immediately on decision (Design.md popup spec; RULES.md Section 4).

PATCH /guests/approval-requests/:requestId

Purpose: Resident accepts or rejects the guest request (PRD.md Section 4-Resident.VII).

Authorization: Only the targeted resident (role-verified) can interact — popup is blocked for guards and guests (Design.md "Pop for Guest Approval" — Authorization).

UI/Interaction contract (Design.md, carried into this API's behavior):

Content shown: guest name, arrival time, destination, requesting guard ID.

Button states: Initial (Approve/Reject enabled) → Pending (disabled, spinner, "Processing...") → Success (confirmation + checkmark, auto-dismiss 2s, guard notified real-time) → Failure (error + Retry, original buttons re-enabled on retry success).

Duplicate-click prevention: buttons disable immediately on first click; not re-submittable until response or error.

Keyboard/accessibility: Tab order focuses Approve first; Escape closes without submitting; Enter activates the focused button.

Recovery: failed requests show an inline error with timestamp; resident can retry or dismiss (receives notification later).

Focus management: modal receives focus on open, traps focus, restores to the triggering element (notification) on close.

One Decision Rule: atomic approval/rejection; decision locked after submission; duplicate requests from the same guard within 5 minutes return the cached result rather than opening a new decision.

Database Operations: Update guest_approval_requests.status, decided_at; the version column exists specifically to resolve two devices deciding simultaneously (optimistic concurrency, Database Design §1.6, §4.21) — one authoritative status wins, not last-write-wins. On accept, insert gate_activity_logs (approval_request_id set, guest_id null — CHECK constraint requires exactly one of the two, Database Design §4.22).

Business Constraint: Guard is notified immediately whether the resident accepts or rejects (PRD.md Section 4-Resident.VII).

POST /guests/pre-register

Purpose: Resident fills details about an upcoming guest in advance; app generates a QR code shareable with the guest, valid until a resident-defined expiry tied to the stay (PRD.md Section 4-Resident.VIII).

Business Rule: QR codes must never be static or reusable (RULES.md Section 6) — qr_token is a signed/short-lived token, not raw guest data (RULES.md Section 4).

Validation: CHECK valid_until > valid_from (Database Design §4.20).

Database Operations: Insert guests (qr_token unique, valid_from, valid_until, used_at null).

GET /guests/pre-register — Resident's own list.

POST /guests/scan

Purpose: Guard scans the guest's QR code, or an Amenity Booking pass, and validates the timestamp without requiring phone calls; if valid, the guest/booking is logged (PRD.md Section 4-Guard.IV, updated to include Amenity Booking passes).

Business Logic/Edge Case: A QR scanned after expiry must fail at the read path, not depend on the guard remembering the expiry (Database Design §1.6). used_at is set on first successful scan, making the token single-use.

Database Operations: Read + update guests (used_at); insert gate_activity_logs (guest_id set, approval_request_id null). Amenity-booking-pass scan path's database operations are not specified in the provided documentation (no amenity_bookings schema has been supplied).

Constraints: Unique qr_token for O(1) scan validation lookup (Database Design §12).

4.18 tenancy-governance

New module required by PRD.md Section 4-Resident Landlord X/XI and Section 4-Resident Tenant XII. No Database Design/Backend Architecture update accompanied this PRD revision — table names, exact field lists, and DB-level constraints for this module are not specified in the provided documentation; only the business behavior below is drawn directly from PRD.md/RULES.md.

POST /tenancy/link — Landlord links a registered Tenant to their flat; views tenant basic contact info and lease duration (PRD.md Section 4-Resident Landlord X).
PATCH /tenancy/link/:linkId/terminate

Purpose: Tenant unlinking and lease termination.

Business Rule: This is a stateful transition — requires an effective date, explicit landlord approval, authenticated action logging, and preservation of historical tenant linkage records (PRD.md Section 4-Resident Landlord X). The prior link record must not be deleted, only superseded/marked terminated, so history is preserved.
POST /tenancy/rental-onboarding — Tenant's dedicated setup workflow: inputs basic tenancy details, links profile to the Landlord's account for rapid verification and immediate access; no legal document uploading required (PRD.md Section 4-Resident Tenant XII; PRD.md removed-uploads note; RULES.md Section 2, Section 6, Section 9).
POST /tenancy/noc-vault — Landlord's secure storage for property deeds, society share certificates, tax receipts (PRD.md Section 4-Resident Landlord XI).
GET /tenancy/noc-vault — Landlord views/downloads vault contents. Business Rule: All downloads and vault accesses are audited (PRD.md Section 4-Resident Landlord XI).
POST /tenancy/noc-vault/:documentId/approve

Purpose: Remote NOC approvals and Move-Out Gate Pass co-signing.

Business Rule: Requires explicit authenticated approval, preserves historical gate-pass records, and enforces vault access boundaries (PRD.md Section 4-Resident Landlord XI).

4.19 move-in-move-out

New module required by PRD.md Sections 4A.X, 4-Resident Tenant XIII, 4-Guard V. Database schema for this module is not specified in the provided documentation.

POST /move-pass

Purpose: Owner-Resident or Tenant-Resident requests a digital Gate Pass for packer-and-mover trucks by specifying the date, moving company details, and vehicle number (PRD.md Sections 4A.X, 4-Resident Tenant XIII).

Business Rule: No tenant or owner can move large furniture out of the premises without clearing pending maintenance dues and obtaining a digital No Objection Certificate (NOC) (PRD.md Section 4A.X).
GET /move-pass / GET /move-pass/:passId — Requester views own requests/status; Admin (and Landlord, for tenant move-out approval) views all relevant requests.
PATCH /move-pass/:passId/decision

Purpose: Admin reviews and approves the digital Gate Pass, issuing the NOC; Landlord approves tenant move-out specifically (PRD.md Section 4 Resident Sub-Role Matrix — "Allowed (approve tenant move-out)").

Business Logic: Once approved, a QR code is generated for the moving truck (PRD.md Section 4-Resident Tenant XIII).
POST /move-pass/scan

Purpose: Guard's dedicated scanner mode to verify shifting vehicles — scans the tenant/owner's Move-In/Out Gate Pass QR and clearly indicates whether the Admin NOC is Approved, preventing unauthorized shifting or property damage (PRD.md Section 4-Guard V).

4.20 amenity-rental

New module required by PRD.md Section 4A.XI. Database schema for this module is not specified in the provided documentation.

POST /amenities — Admin creates bookable society assets (Clubhouse, Guest Rooms, Party Lawn, Tennis Courts); defines hourly/daily rental rates, cleaning deposits, and usage rules (PRD.md Section 4A.XI).
GET /amenities — View amenities and their rates/rules.
POST /amenities/:amenityId/bookings

Authorization: Owner-Resident and Tenant-Resident only — Non-Resident Owner (Landlord) is explicitly "Not eligible" per the PRD's Resident Sub-Role Dashboard Matrix (PRD.md Section 4).
GET /amenities/:amenityId/bookings / GET /amenities/bookings/:bookingId — View own bookings; Admin views all.

4.16 notifications

GET /notifications — Notification hub; tapping/opening one deep-links to its relevant page (PRD.md Sections 4-Resident.I, 4-Guard.I). Composite index (society_member_id, read_at, created_at) for "unread first, newest first" (Database Design §12).
PATCH /notifications/:notificationId/read — Recipient marks as read (read_at).

4.17 emergency-directory

GET /emergency-contacts — Security directory of local emergency services, referenced by admin, resident, and guard (PRD.md Sections 4A.VIII, 4-Resident.IV, 4-Guard.VI). society_id is nullable to allow platform-wide default contacts alongside per-society ones (Database Design §4.24).

5. Authentication Requirements

Login flow: Phone/password login issues a Selection JWT; membership selection is re-verified server-side before final tokens are issued.

Session/JWT: Selection JWT 5 minutes, Access JWT 15 minutes, opaque rotating refresh session 30 days. Only refresh-token hashes are stored.

Token/session verification: Role (admin/resident/guard) + society ID must be in every auth payload (RULES.md Section 4).

Role checking / Permission checking: Enforced at the service layer, keyed off role + society_id from the auth payload (Database Design §10.1).

Protected routes: All routes except /auth/login and /payments/webhook (signature-verified instead of user-auth) require authentication, based on the role/authorization columns in Section 3 above.

Public routes: /auth/login. /payments/webhook is unauthenticated by user but signature-verified.

6. Authorization Matrix

(Base rows directly from Database Design §10.1, mapped onto the API modules above. Resident sub-role columns and new-module rows are derived from PRD.md Section 4's "Resident Sub-Role Dashboard Matrix," which is explicit that these permissions are server-enforced authorization rules, not UI-only labels — cells not covered by that matrix retain the Database Design §10.1 flat "Resident" behavior for all three sub-roles unless PRD.md Section 4 states otherwise.)

Resource / Module

Admin

Owner-Resident

Non-Resident Owner (Landlord)

Tenant-Resident

Guard

financial-ledger

CRUD (own society), split into ledger-entry vs. bank-account admin roles with maker-checker approval

No access

No access

No access

No access

invoices / payments

CRUD (own society)

Read own, pay

Read own, pay or track tenant payments

Read own, pay if routed by landlord

No access

complaints

Read all, update status

Read all, create own

Read all, create own

Read all, create own

No access

notices-polls — AGM voting (binding)

CRUD

Allowed

Allowed

Not eligible

Read (if relevant)

notices-polls — opinion polls (non-binding)

CRUD

Allowed

Allowed

Allowed

Read (if relevant)

chat (Society Square / community channel)

R/W

R/W

Read-only / broadcast-only

R/W

R/W (if included as member)

chat (Official Broadcast channel)

R/W

Read only

Read only

Read only

Read only

guest-management (guests / QR Gate Pass generation)

Read all (society)

Own flat visitors

When landlord-authorized, for owned property

Own flat visitors, subject to landlord/Admin approval

Read (for scanning)

guest-management (guest_approval_requests)

Read all

Respond to own

— (property oversight only)

Respond to own

Create

activity-feed / Gate Activity Monitor (gate_activity_logs)

Read all (broader reports)

Read own flat + society visitor events

Read own property visitor events (broader reports)

Read own flat visitor events

Create, read only assigned gate + current operational window; 90-day retention, all searches/exports/access audited

sos / Emergency Directory

Read/resolve all

Allowed (create, read own)

Not eligible

Allowed (create, read own)

Create, read/acknowledge, and broadcast campus-wide/block-specific alarms

amenity-rental

CRUD

Allowed

Not eligible

Allowed

No access

move-in-move-out (NOC)

Review/approve all

Allowed (request pass)

Allowed (approve tenant move-out)

Allowed (request pass for moving day)

Scan/verify only (Truck Scanner)

tenancy-governance (Tenant Onboarding & Profile Linking)

—

Not eligible

Allowed (approve/link tenant data)

Allowed (submit basic tenancy details)

No access

tenancy-governance (NOC Vault)

—

No access

Allowed (owner only)

No access

No access

user-management (society_members roster)

CRUD

Read own row only

Read own row only

Read own row only

Read own row only

Audit logs

Read own society

No access

No access

No access

No access

7. Validation Rules

(Every validation explicitly present in the source documents; none invented.)

Field/Table

Rule

Source

societies.pincode

Regex ^[0-9]{6}$

Database Design §4.1

societies.structure_config

Must be a JSON object (jsonb_typeof = 'object')

Database Design §4.1

users.phone

E.164-style format

Database Design §4.2

users.email

RFC-5322-lite format, optional

Database Design §4.2

users.password_hash (if password auth used)

Min 8 chars, 1 number, 1 special char (business rule enforced at API, not DB)

Database Design §4.2

society_members

(role = 'resident' AND unit_id IS NOT NULL) OR (role <> 'resident' AND unit_id IS NULL)

Database Design §4.3

family_members.age

0–120

Database Design §4.5

financial_ledger_entries.amount

> 0

Database Design §4.8

invoices.total_amount

> 0

Database Design §4.9

invoice_line_items sum

Must equal invoices.total_amount (service-layer/trigger, not a plain CHECK)

Database Design §4.10, §7

notices

kind = 'poll' OR poll_closes_at IS NULL

Database Design §4.14

notices.poll_closes_at

Must be in the future at creation time

Database Design §9

poll_options

At least 2 options per poll (service-layer transaction, not a DB CHECK)

Database Design §1.6, §4.15

gate_activity_logs

Exactly one of guest_id / approval_request_id non-null

Database Design §4.22

guests

valid_until > valid_from

Database Design §4.20

Enum fields (all)

Value must be in the declared ENUM set — DB rejects otherwise

Database Design §9

Dates (due_date, entry_date, etc.)

Not absurdly in the past/future (service-layer sanity check)

Database Design §9

All request bodies/queries/params

Parsed through a Zod schema before reaching a service

RULES.md Section 4

UUID validation: All primary/foreign keys are UUID v4, generated server-side (gen_random_uuid()) — not natural keys (Database Design §4 preamble). No path-param UUID format rule beyond this is specified in the provided documentation.

8. Business Constraints

(Only constraints explicitly present in the source documents.)

Only Admin/Secretary can view or edit the financial ledger; residents have no access (PRD.md Section 4A.II; Database Design §10.1).

Every new financial ledger entry auto-notifies residents with its description (PRD.md Section 4A.II).

Only Admin/Secretary can create notices/polls; residents read and vote (Database Design §10.1).

A poll must have at least 2 options — enforced atomically at the service layer since a DB CHECK cannot enforce a minimum child-row count (Database Design §1.6, §4.15).

One vote per resident per poll — flagged as not cleanly enforceable at the DB level with the current schema; must be enforced at the service layer (Database Design §4.16, §7).

Only Admin/Secretary can post in the admin-broadcast chat channel; all other members are read-only there (RULES.md Section 3; Database Design §4.19).

A complaint's status can only be changed by Admin/Secretary; every change is recorded immutably in complaint_status_history (Database Design §3, §4.13).

QR codes for guests must never be static or reusable — single-use, time-boxed via signed token (RULES.md Section 6; Design Design §4.20).

A guest QR scanned after its valid_until must fail at the read path (Database Design §1.6).

Guest-approval popups can only be interacted with by the role-verified target resident — blocked for guards and guests (Design.md).

A guest-approval decision is atomic and locked after submission — the "One Decision Rule" (Design.md).

Duplicate guest requests from the same guard return the cached result for 5 minutes rather than opening a new decision (Design.md).

Guard is notified immediately of the resident's accept/reject decision, in either direction (PRD.md Section 4-Resident.VII).

Payment corrections only follow these transitions: pending→paid, paid→corrected, corrected→paid (PRD.md Section 4A.IX).

Original payment/transaction data is immutable — corrections create new audit records rather than mutating the original entry (PRD.md Section 4A.IX; Database Design §4.11).

Corrected payment amounts must sync the receipt, dues, and completed-dues records; the prior receipt is marked deprecated and a replacement is generated (PRD.md Section 4A.IX).

Payments must go entirely through Razorpay — the app never stores raw card/bank details (RULES.md Section 9).

society_id tenant scoping is mandatory on every business-table query — no cross-tenant data leaks (RULES.md Section 5).

Every auth payload must carry role + society ID (RULES.md Section 4).

Two simultaneous decisions on the same guest-approval request must resolve to one authoritative status via optimistic concurrency (version column), not last-write-wins (Database Design §1.6, §4.21).

Financial, safety (sos_alerts), and audit records (payments, audit_logs, complaint_status_history, gate_activity_logs) are never hard-deleted (Database Design §10.5).

No mandatory legal document uploads (e.g. Lease Agreements, Police Verification Certificates) may be required as part of tenant/landlord approval or onboarding — removed to keep onboarding fast and frictionless while still preserving role separation between Admin, Resident, and Guard (PRD.md preamble; RULES.md Sections 2, 6, 9).

Resident sub-role permissions (Owner-Resident, Non-Resident Owner/Landlord, Tenant-Resident) are server-enforced authorization rules, not UI-only labels (PRD.md Section 4; RULES.md Section 1).

Non-Resident Owner (Landlord) is not eligible for Amenity Rentals or Local Emergency Directory & SOS, is read-only/broadcast-only in Community Chat, and cannot perform Tenant Onboarding & Profile Linking as anything other than the approving/linking party (PRD.md Section 4).

Tenant-Resident is not eligible for AGM Voting (Binding), though eligible for non-binding Opinion Polls (PRD.md Section 4).

Guard access to gate activity is limited to the assigned gate and current operational window only; Administrators and landlords may view broader activity reports (PRD.md Section 4A.VI, Section 4-Guard.III; RULES.md Section 3).

Gate logs are retained for 90 days and deleted afterward; all searches, exports, and access to logs are audited (PRD.md Section 4A.VI, Section 4-Guard.III; RULES.md Sections 3, 9).

Financial ledger-entry management is separated from bank-account administration; least-privilege roles and maker-checker approval are required for financial changes; every edit/correction produces an immutable audit history with versioned correction records (PRD.md Section 4A.II; RULES.md Section 3).

Tenant unlinking and lease termination are stateful transitions requiring effective dates, explicit landlord approval, authenticated action logging, and preservation of historical tenant linkage records (PRD.md Section 4-Resident Landlord X).

Remote NOC approvals and Move-Out Gate Pass co-signing (via the Landlord's NOC Vault) require explicit authenticated approval, preserve historical gate-pass records, and enforce vault access boundaries; all downloads and vault accesses are audited (PRD.md Section 4-Resident Landlord XI).

No tenant or owner may move large furniture out of the premises without clearing pending maintenance dues and obtaining a digital NOC via the Move-In/Move-Out Gate Pass flow (PRD.md Section 4A.X).

Guard's Two-Way SOS system allows manual broadcast of a campus-wide or block-specific emergency alarm to all resident dashboards, in addition to acknowledging resident-triggered SOS alerts (PRD.md Section 4-Guard.VI).

9. Technical Constraints

Database Constraints

Every constraint below is from Database Design §3 / Drizzle Schema §3 (29 core tables total after the approved Society Structure amendment).

Constraint Type

Table(s)

Detail

Entity integrity

All 29 core tables

UUID PK, NOT NULL, server-generated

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

Prevents duplicate resident request per Unit

Unique (partial)

society_members(society_id, user_id, role) WHERE unit_id IS NULL

Prevents duplicate Admin/Guard membership

Check

societies.pincode, societies.structure_config, society_members, financial_ledger_entries.amount, invoices.total_amount, notices, gate_activity_logs, guests, family_members.age

See Section 7 above

Foreign Keys

30 named FK relationships plus one polymorphic relationship (attachments.owner_id, no DB-level FK — service-layer enforced) — full list in Drizzle Schema §2 / Database Design §5. RESTRICT is the default for anything financial/safety/audit; CASCADE only for true weak entities (invoice_line_items, poll_options, complaint_status_history, gate_activity_logs, family_members, vehicles). Self-referencing FK: society_members.decided_by → society_members.id (SET NULL on delete).

Update (ON UPDATE) rule: Not specified in the provided documentation for any foreign key (Database Design §5; Drizzle Schema §2 note).

Unique Constraints

See table above.

Check Constraints

See Section 7 above.

Transactions

Required for any operation writing to more than one table, per RULES.md Section 5 explicit examples: "approving a resident + creating their dashboard access," "logging a payment + updating dues." Also required for: society creation (society + founding admin membership), notice/poll creation (notice + ≥2 poll options), invoice generation (invoice + line items), payment correction (audit record + synced receipt/dues state).

Soft Delete Rules

Soft delete (deleted_at) is the default and only delete mechanism for: societies, users, family_members, vehicles, financial_ledger_entries, complaints, notices, chat_messages, emergency_contacts, notifications.

No delete at all (immutable/audit): payments, audit_logs, complaint_status_history, gate_activity_logs, sos_alerts, poll_votes, notice_views.

Hard delete is not used anywhere in this design (Database Design §10.5).

Cascade Rules

CASCADE: society_members→family_members, society_members→vehicles, invoices→invoice_line_items, complaints→complaint_status_history, notices→poll_options, poll_options→poll_votes, notices→notice_views, chat_channels→chat_messages. RESTRICT elsewhere (see Section 2/Drizzle Schema §2 for the full per-relationship list).

Index Requirements

See Section 11 (Performance Constraints) below — full detail is identical across Database Design §12 and Drizzle Schema §5.

10. API Constraints

Required headers: Not specified in the provided documentation (no header names given for auth tokens, tenant context, or API versioning).

Authentication requirements: See Section 5.

File upload limits: Not specified in the provided documentation. Storage location is specified — S3-compatible bucket, never local disk in production (RULES.md Section 4) — but size/type limits are not given.

Pagination limits: Not specified as a fixed page size anywhere; the strategy is specified — cursor-based (keyset) pagination on created_at + id tie-breaker for feed-style reads (notifications, chat, activity log), rather than OFFSET, since offset pagination degrades once tables reach six-figure row counts (Database Design §11).

Filtering rules: Implied by indexes — e.g., complaints filterable by (society_id, status), notices by (society_id, kind, created_at) (Database Design §12) — but no explicit filter-parameter contract is given.

Sorting rules: Time-ordered (created_at/occurred_at descending) for feed-style resources, per the composite indexes in Section 11. No other sort orders specified.

Search behavior: Not specified in the provided documentation.

Rate limits: Not specified in the provided documentation.

11. Database Usage

(Per-API table/transaction summary. Full column-level detail is in Section 4 above; this section is the compact cross-reference.)

API

Tables Read

Tables Inserted

Tables Updated

Tables Deleted

Transaction Required?

Login

users

—

—

—

No

Select Role

users, society_members

—

society_members

—

No

Create Society (POST /platform/societies)

—

societies, structure tables, society_admin_invites, society_status_history, platform_audit_logs

—

—

Yes

Resident/Guard Join Request

society_members

society_members

—

—

No

Approve Request

society_members

—

society_members

—

Yes (creates dashboard access)

Reject Request

society_members

—

society_members

—

No

Invite User

invites

invites

—

—

No

Create Ledger Entry

—

financial_ledger_entries, attachments

—

—

Yes (if attachment)

Update/Delete Ledger Entry

financial_ledger_entries

—

financial_ledger_entries

Soft (deleted_at)

No

Raise Complaint

—

complaints, complaint_status_history

—

—

Yes

Update Complaint Status

complaints

complaint_status_history

complaints

—

Yes

Create Notice/Poll

—

notices, poll_options, attachments

—

—

Yes

Cast Poll Vote

poll_options

poll_votes

—

—

No

Mark Notice Viewed

notice_views

notice_views

—

—

No

Send Channel Message

chat_channels

chat_messages

—

—

No

Generate Invoice

—

invoices, invoice_line_items

—

—

Yes

Trigger SOS

—

sos_alerts

—

—

No

Resolve SOS

sos_alerts

—

sos_alerts

—

No

Create Payment Order

invoices

payments

—

—

No

Razorpay Webhook

payments

—

payments, invoices

—

Yes

Edit/Correct Payment

payments, invoices

audit_logs

invoices (dues sync)

—

Yes

Add Family Member / Vehicle

—

family_members / vehicles

—

—

No

Delete Family Member / Vehicle

family_members / vehicles

—

—

Soft

No

Guard Log Guest Arrival

—

guest_approval_requests

—

—

No

Resident Respond to Guest Request

guest_approval_requests

gate_activity_logs

guest_approval_requests

—

Yes

Pre-Register Guest

—

guests

—

—

No

Scan Guest QR

guests

gate_activity_logs

guests (used_at)

—

Yes

Mark Notification Read

notifications

—

notifications

—

No

Rollback conditions: Not explicitly enumerated in the source documents beyond the general rule that any multi-table write uses a database transaction (RULES.md Section 5) — i.e., if any statement in a listed "Yes" transaction fails, the entire operation rolls back. No document specifies per-API custom rollback logic beyond this general rule.

New modules (tenancy-governance, move-in-move-out, amenity-rental) and the guard SOS broadcast: table/transaction detail is not specified in the provided documentation — no Database Design update accompanied this PRD revision for these features. RULES.md Section 5's general rule (any operation writing to more than one table uses a database transaction) still applies once their schema is confirmed — e.g. Move Gate Pass approval (dues-check + NOC issuance + QR generation) and tenant unlink/termination (link-record update + audit log) both read as multi-table writes by description, even though the exact tables are unspecified.

12. Error Handling

HTTP Status Codes: Not explicitly enumerated with numeric codes in any source document. The typed error classes below map to consistent HTTP status codes per RULES.md Section 7, but the exact class→code mapping table is not specified in the provided documentation.

Error classes (RULES.md Section 7, verbatim): NotFoundError, ValidationError, UnauthorizedError, ConflictError.

Uniform JSON error shape: { error: { code, message } } (RULES.md Section 7).

Validation Errors: Raised when a Zod schema rejects a request body/query/param (RULES.md Section 4).

Authentication Errors: UnauthorizedError for invalid/missing credentials.

Authorization Errors: Role/society-ID mismatch against the resource being accessed (Database Design §10.1).

Business Errors: e.g., ConflictError for duplicate join requests (composite UNIQUE violation), payment idempotency conflicts, or invalid payment-status transitions.

Database Errors: Never leaked to the client — logged server-side via pino with enough context (society ID, user ID, route) to debug without reproduction (RULES.md Section 6, Section 7).

Unexpected Errors: All thrown errors funnel through the central error-handling middleware; no per-route ad hoc error formatting (RULES.md Section 7). Rejected promises in async handlers are always caught via a wrapper (e.g. express-async-handler), never left to crash the process.

BullMQ job failures: Need their own retry/backoff strategy and a dead-letter/failure log — a failed WhatsApp send or invoice generation must not vanish silently (RULES.md Section 7).

Payment-specific error handling: Explicit handling required for payment failure, webhook signature mismatch, and duplicate webhook delivery via idempotency keys (RULES.md Section 7).

13. Security Requirements

(Only what is documented — nothing invented.)

Authentication: 15-minute Access JWT carrying verified membership, role, and Society tenant context.

Authorization: Service-layer RBAC keyed off role + society_id; Postgres RLS recommended as defense-in-depth but not mandated (Database Design §10.1).

Input validation: All input validated and sanitized at the API boundary via Zod before reaching business logic (RULES.md Section 5).

SQL injection prevention: No raw SQL string concatenation — Drizzle parameterizes queries; raw SQL only for migrations or proven perf cases, handled carefully (RULES.md Section 6).

Sensitive columns:

users.password_hash — never selected in general queries; bcrypt/argon2, never reversible (Database Design §10.2).

payments.razorpay_signature/razorpay_order_id/razorpay_payment_id — never logged verbatim in plaintext (Database Design §10.2).

guests.qr_token — unguessable signed token; never logged in full, truncated in logs (Database Design §10.2; RULES.md Section 6).

users.phone, family/vehicle details, guest name/phone — DPDP-sensitive; admin reads of resident data are logged via audit_logs (Database Design §10.2).

Encryption: Passwords hashed (bcrypt/argon2), never encrypted-and-reversible. At-rest encryption relies on Postgres/RDS infra; in-transit relies on TLS (both infra concerns, not schema-level). No column-level application encryption is recommended for MVP scope (Database Design §10.3).

Secure headers, CSRF, XSS prevention: Not specified in the provided documentation.

Password policy: Min 8 chars, 1 number, 1 special character — flagged as a business rule pending confirmation of whether password auth is even used (Database Design §4.2).

Payment data: Must flow entirely through Razorpay; never store raw card/bank details (RULES.md Section 9).

Env/secrets: Never stored in code or the repo — env vars only, .env never committed (RULES.md Section 6).

NOC Vault access boundaries: The Landlord's Remote Property Tax & NOC Vault enforces vault access boundaries, and all downloads and vault accesses are audited (PRD.md Section 4-Resident Landlord XI). Exact boundary/audit mechanics are not specified in the provided documentation.

Gate activity log access: Guard access is limited to the assigned gate and current operational window only; Admin/landlord broader-report access, the 90-day retention/deletion, and audit-on-search/export/access are explicit PRD/RULES rules (PRD.md Section 4A.VI; RULES.md Sections 3, 9).

14. Logging Requirements

Structured JSON logs via pino, not console.log, in production code (RULES.md Section 4).

Errors logged with enough context (society ID, user ID, route) to debug without reproducing (RULES.md Section 6).

Internal error details/stack traces are logged server-side only, never returned to the client (RULES.md Section 7).

Sensitive values (qr_token, Razorpay identifiers) must not be logged in full/plaintext (Database Design §10.2).

Admin reads of sensitive resident data (DPDP-sensitive fields) are logged via audit_logs (Database Design §10.2).

BullMQ job failures need a dead-letter/failure log so async work doesn't vanish silently (RULES.md Section 7).

All downloads and accesses to the Landlord's NOC Vault must be audited (PRD.md Section 4-Resident Landlord XI).

All searches, exports, and access to Gate Activity Monitor / Daily Gate Activity Log entries must be audited (PRD.md Section 4A.VI, Section 4-Guard.III).

15. Notification Flow

(Every notification trigger explicitly described in the source documents.)

Trigger

Sender

Receiver

Notification Type

Database Impact

New financial ledger entry (income/expense)

System (on admin action)

Resident(s)

finance

Insert notifications

New notice/poll created

System (on admin action)

Resident(s)

notice/poll

Insert notifications

Guard logs a new guest / initiates approval request

System

Target resident

guest

Insert notifications; realtime popup event

Resident accepts/rejects guest request

System

Guard

guest

Realtime event ("guard notified in real-time" — Design.md)

Payment correction

System

Resident

finance

Insert notifications (in-app + email — PRD.md Section 4A.IX)

SOS alert triggered

System

Admin, Guard (or resident, depending on who raised it)

sos

Insert notifications; realtime SOS ping

Chat message posted

System

Channel members

chat

Realtime chat event (notification-hub impact not explicitly specified beyond the chat notification type in the enum)

All of the above notification dispatch (and any WhatsApp/email/PDF work triggered alongside it) is pushed through BullMQ — the HTTP response never waits on it (RULES.md Section 5).

16. File Upload Requirements

Allowed file types: Not specified in the provided documentation.

Size limits: Not specified in the provided documentation.

Storage: S3-compatible bucket (e.g. AWS S3, Cloudflare R2) — uploaded receipts/documents must never be stored on local disk in production (RULES.md Section 4).

Validation: Not specified in the provided documentation beyond the general "validate and sanitize all input at the API boundary" rule (RULES.md Section 5).

Security: Not specified in the provided documentation beyond the storage-location rule above.

Modeling: Files are referenced via the single attachments table (polymorphic owner_type/owner_id, no DB-level FK on owner_id — service-layer integrity check + periodic orphan-sweep job) rather than duplicated file columns per entity (Database Design §4.7, §1.4).

17. Performance Constraints

Pagination: Cursor-based (keyset), not OFFSET, for feed-style reads (notifications, chat, activity log) once tables reach six-figure row counts (Database Design §11).

Indexes: Every table with society_id gets a B-tree index on it (every query is tenant-scoped first). Additional composite/covering indexes:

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

Query optimization: Every FK gets a supporting index (Postgres doesn't auto-index the FK side); every society_id column is indexed since virtually every query is tenant-scoped first (Database Design §11–§12).

Batch operations: Not specified beyond invoice generation "for all the members" (PRD.md Section 4A.VII), which implies a bulk-insert path for invoices/invoice_line_items.

Transactions: Per Section 9/11 above.

Caching: Low-change, read-heavy data (emergency_contacts, societies.structure_config, active chat_channels) are good Redis-cache candidates; financial and gate-activity data should NOT be cached — correctness over speed (Database Design §11).

Archiving/Partitioning: gate_activity_logs and chat_messages older than a defined window (e.g. 12 months, tentative) are candidates for cold storage; range partitioning by month recommended on gate_activity_logs and audit_logs once volume warrants it — not needed at MVP scale (Database Design §11, §13).

18. Assumptions — Missing Requirements

(Per the master-prompt rule, no assumptions are made; everything below is listed as missing/open, exactly as the source documents themselves flag it.)

Exact env variable names — not specified anywhere across the four architecture/rules documents.

Uniform success-response envelope shape — not specified (only the error shape { error: { code, message } } is given).

Auth mechanism is resolved: phone/password, Selection JWT, Access JWT, and opaque rotating refresh sessions.

Realtime library choice — Socket.IO vs. native ws (stated either/or, not resolved).

PDF generation library choice — pdfkit vs. puppeteer (stated either/or, not resolved).

Whether one user can belong to multiple societies — assumed "allowed" by the Database Design document itself, flagged there for confirmation since it affects society_members's composite key.

Whether a resident can hold multiple units in the same society — assumed "yes, one row per unit" by the Database Design document itself, flagged for confirmation.

Guest/visitor data retention window (DPDP) — no number given; a 90-day placeholder is proposed in the Database Design document, not decided.

Delete permission/policy for complaints, notices, and ledger entries — assumed soft-delete-only, admin-restricted by the Database Design document itself, flagged as needing product-owner confirmation.

Ad-hoc "specific user" invoices vs. the monthly billing_period UNIQUE constraint — flagged as potentially conflicting, unresolved.

Denormalized vehicles.society_id and poll_votes.notice_id columns — described as "recommended but not yet applied"; without them, plate-number uniqueness and one-vote-per-poll are service-layer-only constraints.

File upload limits, allowed types, and upload-specific security rules — not specified.

Rate limiting — not specified.

Search/sorting/filtering API contract details (query param names, defaults) — not specified beyond the index-implied filter/sort columns.

Required HTTP headers (auth token header name, API version header, etc.) — not specified.

Exact HTTP status code mapping per error class — not specified.

Vendor directory and staff attendance — named only in RULES.md's "Known Gaps to Track" list, with zero feature/field/table detail anywhere; out of scope for this TRD as for the schema documents.

Database tables, exact field lists, constraints, and indexes for the three new modules (tenancy-governance, move-in-move-out, amenity-rental) — not specified in the provided documentation; no Database Design/Drizzle Schema update accompanied this PRD revision.

Whether the resident sub-role (Owner-Resident / Non-Resident Owner / Tenant-Resident) is stored as a distinct enum/column on society_members or derived some other way — not specified in the provided documentation.

Whether the Guard "Two-Way SOS" broadcast (/sos/broadcast) reuses the existing sos_alerts table (e.g. with a source or scope column) or requires a new table — not specified in the provided documentation.

Whether the Amenity Booking QR pass reuses the guests.qr_token mechanism or requires its own signed-token table — not specified in the provided documentation.

Exact effective-date/state-machine fields for tenant unlinking/lease termination (tenancy-governance) — PRD.md states the transition must be stateful with an effective date and historical preservation, but gives no field names or states beyond that.

Exact NOC/dues-clearing check logic for Move-In/Move-Out Gate Pass approval (which "pending maintenance dues" block approval, and how) — not specified in the provided documentation.

19. Open Questions

Resolved: phone/password login with Selection JWT, Access JWT, and opaque rotating refresh sessions.

Resolved: users.password_hash is required; OTP-only login is not part of the locked flow.

Socket.IO or native ws for realtime (guest popups, chat, activity feed, SOS)?

pdfkit or puppeteer for invoice/receipt PDF generation?

Can a single user hold memberships in more than one society? If not, society_members's composite uniqueness needs to change.

Can a resident hold more than one unit (flat) in the same society? Confirms whether "one row per unit" is the right model.

What is the actual DPDP-compliant retention window for guest/visitor data — is 90 days acceptable, or does the business need a different number?

Who is allowed to delete a complaint, notice, or ledger entry, and is deletion ever hard (vs. the assumed soft-delete-only, admin-restricted approach)?

How should "invoice for a specific user" (ad-hoc, PRD.md Section 4A.VII) coexist with the monthly (society_member_id, billing_period) UNIQUE constraint on invoices?

Should the two "recommended but not yet applied" denormalized columns (vehicles.society_id, poll_votes.notice_id) be added before Phase 1 migrations are written, given they change how plate-uniqueness and poll-voting integrity are enforced?

Partially resolved for ledger receipts: JPG, PNG, and PDF are allowed and the receipt is optional. Maximum file size, exact attachment metadata columns, and the S3-compatible provider remain open before Level 4.8B.

What is the required uniform success-response envelope shape, to sit alongside the already-specified error shape?

Are vendor directory and staff attendance planned for a future phase, and if so, when should their own PRD/design pass happen?

What are the database tables/fields for tenancy-governance (tenant links, NOC vault documents), move-in-move-out (gate passes), and amenity-rental (amenities, bookings) — is a Database Design pass planned for these three new modules before Phase build-out reaches them?

Is the resident sub-role (Owner-Resident / Non-Resident Owner / Tenant-Resident) a new column/enum on society_members, and does it require a schema migration, given RULES.md Section 8's rule that schema changes need explicit confirmation before being made?

Does the Guard's campus-wide/block-specific SOS broadcast reuse sos_alerts, and if so, what distinguishes a guard-broadcast alert from a resident-triggered one at the data level?

Does the Universal QR Access Scanner's Amenity Booking pass validation reuse the guests.qr_token signed-token mechanism, or does amenity-rental need its own QR/token scheme?

Resolved for MVP: financial-ledger maker-checker is deferred from Level 4.8A until approval fields and approve/reject APIs are specified. Level 4.8A uses Admin-only CRUD plus immutable audit logs.

20. Traceability Matrix

Requirement (PRD/RULES)

API(s)

Database Table(s)

Business Rule(s)

Constraint(s)

3 tenant roles, 3 tenant dashboards (PRD §4)

Select Role, Admin invitation activation, onboarding-requests APIs

society_members, societies, society_admin_invites

Role determines dashboard/features; platform staff authenticate separately

role ENUM check; platform token audience

Admin invites/approves users (PRD §4A.I)

Invite User, Approve/Reject Request

invites, society_members

Approval creates dashboard access (transaction)

Composite UNIQUE on society_members

Financial ledger, admin-only, notifies residents (PRD §4A.II)

Create/List/Get/Update/Delete Ledger Entry

Level 4.8A: financial_ledger_entries, audit_logs; Level 4.8B: attachments; future notification persistence: notifications

Admin-only CRUD; immutable audit records; auto-notify on new entry; maker-checker deferred from MVP

amount > 0 CHECK

Complaint management (PRD §4A.III, §4-Resident.VI)

Raise/List/Get/Update Status Complaint

complaints, complaint_status_history

Only admin changes status; immutable history

FK CASCADE complaint_id

Notices & polls, attachments, view/result tracking (PRD §4A.IV)

Create/List/Get/View/Vote Notice

notices, poll_options, poll_votes, notice_views, attachments

≥2 poll options (service-layer); one vote per resident (service-layer, unresolved DB gap)

kind/poll_closes_at CHECK

Community + admin-broadcast chat (PRD §4A.V)

List Channels, Get/Send Messages

chat_channels, chat_messages

Broadcast channel = admin-only sender

Composite UNIQUE (society_id, channel_type)

Visitor entry/exit activity feed (PRD §4A.VI)

List Activity Feed

gate_activity_logs

Guard logs, admin/resident view

(society_id, occurred_at) index

Invoice generation, split bills (PRD §4A.VII)

Generate/List/Get Invoice

invoices, invoice_line_items

Line-item sum must equal total (service/trigger)

UNIQUE (society_member_id, billing_period) (flagged unresolved for ad-hoc)

SOS + emergency directory (PRD §4A.VIII, §4-Resident.IV, §4-Guard.V/VI)

Trigger/List/Resolve SOS, List Emergency Contacts

sos_alerts, emergency_contacts

Never hard-deleted

(society_id, status) index

Payment edit/correction (PRD §4A.IX)

Edit/Correct Payment

payments, invoices, audit_logs

Fixed transition set; immutable original; audit record; receipt/dues sync

UNIQUE razorpay_order_id/idempotency_key

Notification hub (PRD §4-Resident.I, §4-Guard.I)

List/Mark Read Notification

notifications

Deep-link on tap

(society_member_id, read_at, created_at) index

Payment portal + receipt (PRD §4-Resident.II)

Create Payment Order, Webhook, Get Payment

payments, invoices

Razorpay-only, no raw card data

Idempotency key UNIQUE

Family/vehicle management (PRD §4-Resident.III)

Family/Vehicle CRUD APIs

family_members, vehicles

Resident-owned, guard plate lookup

age CHECK 0–120

Dues tracking (PRD §4-Resident.V)

List Pending/Completed Dues

invoices, payments

Pending vs. completed split

(society_id, status) index

Guest approval popup (PRD §4-Resident.VII; Design.md)

Guard Log Guest Arrival, Resident Respond

guest_approval_requests, gate_activity_logs

Role-verified resident only; one-decision rule; 5-min duplicate cache; optimistic concurrency

version column, CHECK on gate_activity_logs

Pre-registered guest QR (PRD §4-Resident.VIII)

Pre-Register Guest, Scan Guest QR

guests, gate_activity_logs

Single-use, time-boxed, signed token

UNIQUE qr_token; CHECK valid_until > valid_from

Guard guest logging + directory (PRD §4-Guard.II/III)

Guard Log Guest Arrival, List Activity Feed

guest_approval_requests, gate_activity_logs

Triggers resident notification

(society_id, occurred_at) index

Guard QR scanner (PRD §4-Guard.IV)

Scan Guest QR

guests, gate_activity_logs

Expiry checked at read path

UNIQUE qr_token

Multi-tenant isolation (RULES §5)

All APIs

All 29 core tables

society_id on every business table, enforced every query

B-tree index on society_id everywhere

Async work never blocks response (RULES §5)

Finance, Notices, Payments, Guest-management APIs

—

Notifications/receipts/PDF/WhatsApp/email via BullMQ

—

Central error handling (RULES §7)

All APIs

—

Typed error classes → uniform JSON error shape

{ error: { code, message } }

DPDP compliance (RULES §9)

Family/vehicle, guest-management APIs

family_members, vehicles, guests

Retention window for guest/visitor data (90-day placeholder, unresolved)

—

No mandatory legal document uploads (PRD.md preamble; RULES §2, §6, §9)

Resident/Guard join request, Digital Rental Onboarding

society_members

Onboarding fast/frictionless; role separation preserved

—

Resident sub-role permission matrix (PRD.md §4)

All resident-facing APIs

society_members (sub-role field — not specified)

Server-enforced authorization, not UI-only

Not specified in the provided documentation

Financial ledger maker-checker + bank-account admin split (PRD.md §4A.II; RULES §3)

Level 4.8A Create/Update Ledger Entry; future approval APIs not yet specified

financial_ledger_entries, audit_logs

MVP uses Admin-only CRUD + immutable audit history; maker-checker deferred by product decision dated 2026-07-28

Approval fields/endpoints not specified; future schema/API decision required

Gate Activity Monitor — guard scope + 90-day retention (PRD.md §4A.VI, §4-Guard.III; RULES §3, §9)

List Activity Feed

gate_activity_logs, audit_logs

Guard limited to assigned gate/window; logs deleted after 90 days; searches/exports audited

Not specified in the provided documentation

Move-In/Move-Out (NOC) Management (PRD.md §4A.X, §4-Resident Tenant XIII, §4-Guard.V)

Request/Approve/Scan Move Gate Pass

Not specified in the provided documentation

Dues must clear before NOC; QR generated on approval; Guard verifies NOC-approved status

Not specified in the provided documentation

Amenity Rental Manager (PRD.md §4A.XI)

Create/List/Book Amenity

Not specified in the provided documentation

Landlord not eligible to book; rates/deposits/usage rules defined by Admin

Not specified in the provided documentation

Tenant Governance Dashboard (PRD.md §4-Resident Landlord X)

Link/Unlink Tenant

Not specified in the provided documentation

Unlink/termination is a stateful transition with effective date, approval, audit log, history preserved

Not specified in the provided documentation

Remote Property Tax & NOC Vault (PRD.md §4-Resident Landlord XI)

Upload/List/Approve NOC Vault Document

Not specified in the provided documentation

Explicit authenticated approval; vault access boundaries enforced; all downloads/accesses audited

Not specified in the provided documentation

Digital Rental Onboarding (PRD.md §4-Resident Tenant XII)

Digital Rental Onboarding

Not specified in the provided documentation

Rapid verification, no legal-document uploads

Not specified in the provided documentation

Two-Way SOS — guard broadcast (PRD.md §4-Guard.VI)

Guard Broadcast Emergency Alarm

sos_alerts (broadcast source — not specified)

Manual campus-wide/block-specific alarm to all resident dashboards

Not specified in the provided documentation

Amenity Booking QR scanning (PRD.md §4-Guard.IV)

Scan Guest QR (extended)

Not specified in the provided documentation

Scanner also validates Amenity Booking passes, not just guest QR

Not specified in the provided documentation

End of TRD. Every section above traces to one or more of the six source documents; unresolved items are called out inline rather than resolved by assumption, per the Master Prompt's Rules 1–6.
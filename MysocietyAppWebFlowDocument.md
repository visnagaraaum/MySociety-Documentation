# MySociety — App Web Flow Document

*Production-Ready App Web Flow Document. Single source of truth for developers, UI/UX designers, QA, backend/frontend engineers, testers, and product managers.*

**Source documents (the only source of truth):** `RULES.md`, `PRD.md`, `MysocietyPostgresqlDrizzleSchema.md`, `MysocietyDatabaseDesign.md`, `MysocietyBackendArchitecture.md`, `TRD.md`, `Design.md`.

**Governing rule:** Nothing below invents a screen, feature, workflow, role, business rule, API, or database behavior beyond what the seven source documents state. Wherever a detail is missing, this document says exactly **"Not specified in the provided documentation."**

> **Note on source integrity:** One source file (`MysocietyBackendArchitecture.md`) contains a stray, out-of-context line ("hello world bro") appended after its Appendix. This is not a requirement, rule, feature, or instruction and has been excluded from this document as noise, not as a source fact.

---

## 1. Application Overview

**Purpose:** MySociety (formerly "IN-OUT") is a Society Management SaaS that digitalizes daily operations for Indian residential societies, replacing the informal, miscommunication-prone way admins, residents, and guards currently coordinate (RULES.md §1; PRD.md §1–2).

**Users (Target Audience):** Indian residential societies still using traditional/manual management methods. Named competitors: MyGate, NoBrokerHood, ApnaComplex, ADDA (RULES.md §1).

**Goals (from PRD.md §1–2, RULES.md §1):**
- Give each of the three user roles a dedicated, minimal, senior-citizen-friendly dashboard.
- Support three languages: English, Hindi, Gujarati — Gujarati is called out as a key regional differentiator (RULES.md §10).
- Replace ad hoc coordination with structured digital workflows for guest entry, dues/payments, complaints, and notices.

**Major Modules (MysocietyBackendArchitecture.md §2; TRD.md §1):** `auth`, `society`, `onboarding-requests`, `user-management`, `financial-ledger`, `complaints`, `notices-polls`, `chat`, `activity-feed`, `invoices`, `sos`, `payments`, `dues`, `family-management`, `guest-management`, `notifications`, `emergency-directory`.

**Overall Navigation:** Every user role reaches a **role-specific dashboard** after authentication and role selection; from the dashboard, a fixed set of top-bar controls (Home, Profile, Notification, Chat/Community) and a per-screen Back button govern navigation (Design.md §3). The application deliberately avoids one shared, role-branching dashboard component in favor of role-specific route/component trees (RULES.md §6), keeping the experience simple for each role.

---

## 2. User Roles

Three roles are named across the source documents; no others exist.

### 2.1 Secretary / Admin
- **Responsibilities:** Society setup; invite/approve users; manage the financial ledger; manage complaints; create notices/polls; moderate the admin-broadcast chat channel; view the activity feed; generate invoices; manage SOS/emergency directory; edit/correct payments (PRD.md §4A).
- **Permissions (Database Design §10.1 / TRD.md §6):** Full CRUD on `financial_ledger_entries`, `invoices`, `payments` (own society); read all + update status on `complaints`; CRUD on `notices`/`polls`; read/write on both chat channels; read all `guests`/`guest_approval_requests`; read all `gate_activity_logs`; read/resolve all `sos_alerts`; CRUD on the `society_members` roster; read own society's `audit_logs`.
- **Accessible Features:** All items listed under PRD.md §4A (I–IX).
- **Restricted Features:** None documented as restricted to Admin — Admin is the highest-privilege role in every access-control table provided.

### 2.2 Resident
- **Responsibilities:** Pay bills, manage family/vehicle details, raise complaints, respond to guest requests, pre-register guests, participate in chat and polls (PRD.md §4-Resident).
- **Permissions:** No access to the financial ledger; read own invoices/payments only; read all complaints, create own; read notices/polls and vote; read/write in the community chat channel, read-only in the admin-broadcast channel; CRUD own `guests` (pre-registration); respond to own `guest_approval_requests`; read own `gate_activity_logs` (own visitors); create SOS, read own; read/write own row in the roster (Database Design §10.1).
- **Accessible Features:** All items listed under PRD.md §4-Resident (I–VIII).
- **Restricted Features:** Financial ledger (no access); admin-broadcast channel posting (read-only); complaint status changes (view only, cannot change status); roster CRUD (own row only).

### 2.3 Security / Guard
- **Responsibilities:** Log guest arrivals and destinations, scan pre-registered guest QR codes, maintain the activity/directory log, raise/view SOS alerts, view the emergency directory (PRD.md §4-Guard).
- **Permissions:** No access to financial ledger, invoices/payments, complaints, or notices/polls beyond "read (if relevant)" for notices; read/write in chat only "if included as member" (Database Design §10.1 — conditional, not guaranteed); can create `guest_approval_requests`; can read `guests` (for scanning) and look up `vehicles` by plate number; create + read own-society `gate_activity_logs`; create SOS and read/acknowledge SOS; read own row in the roster.
- **Accessible Features:** All items listed under PRD.md §4-Guard (I–VI).
- **Restricted Features:** Financial ledger, invoices/payments, complaint management, notice/poll creation — no access documented.

---

## 3. Global Application Flow

```
App Launch
   ↓
Authentication (Login)
   ↓
Role Identification (Select Role)
   ↓
   ├─ New Admin → New Society Setup → Admin Dashboard
   ├─ Resident (new) → Society Name Entry → Join Request → Pending Admin Approval → Resident Dashboard
   └─ Guard (new) → Society Name Entry → Join Request → Pending Admin Approval → Guard Dashboard
   ↓
Dashboard (role-specific)
   ↓
Modules (feature areas reachable from the dashboard)
   ↓
Actions (create/read/update/approve/etc., per module)
   ↓
Completion (success state, confirmation, or redirect)
   ↓
Logout
```
This sequence is drawn directly from RULES.md §2 (Onboarding Flow) and PRD.md §4 (role-selection → role-specific setup/request flow).

---

## 4. Navigation Flow

- **Screen-to-screen:** Not exhaustively diagrammed in any source document beyond the module structure and the onboarding sequence in Section 3 above and Section 8 below. Individual non-onboarding screen-to-screen transitions beyond what's captured in Section 5's per-screen table are **not specified in the provided documentation.**
- **Back navigation:** "A Back button on every screen navigates to the previous screen or established flow context by default; route to Dashboard only where it is the appropriate destination (e.g., after task completion or session expiry)" (Design.md §3).
- **Home navigation:** "A Home button on the top bar provides direct navigation to the Dashboard from any screen; displays a home icon for clear identification" (Design.md §3).
- **Cancel navigation:** Not specified in the provided documentation as a distinct, generic pattern, except within the Guest Approval popup, where Escape closes the modal without submitting (Design.md §3).
- **Exit navigation:** Not specified in the provided documentation.
- **Role-based navigation:** Each role gets a distinct dashboard and distinct feature set (Section 2 above); the application must not implement this via a single shared dashboard component that branches on role — role-specific route/component trees are required instead, sharing only smaller primitives (RULES.md §6).
- **Persistent top-bar elements (all roles, all screens):** Home button, Profile button, Notification icon, Chat/Community button (Design.md §3).

---

## 5. Screen-by-Screen Flow

*Only screens explicitly named or clearly required by a named feature/API are documented. Screens not named in any source document (see Section 21) are excluded rather than invented, per Rule 2.*

### 5.1 Login Screen
- **Purpose:** Authenticate the user.
- **Who can access it:** Public (unauthenticated).
- **Entry Points:** App launch.
- **Exit Points:** Role Selection screen (on success).
- **Displayed Information / Available Actions:** Not specified in the provided documentation beyond "Login" as an action (Backend Architecture §2.1; TRD.md API #1).
- **Required API Calls:** `POST /auth/login` (TRD.md §3, API #1).
- **Validation:** Login payload validated via Zod (Backend Architecture §2.1). Exact fields are **not specified in the provided documentation** (password vs. OTP is an open question — TRD.md §19 Q2).
- **Business Rules:** None beyond authentication itself.
- **Possible Errors:** `UnauthorizedError` for invalid/missing credentials (TRD.md §12).
- **Success Flow:** → Select Role screen.
- **Failure Flow:** Error shown per the uniform JSON error shape `{ error: { code, message } }` (RULES.md §7); no stack trace/internal detail shown to user.
- **Next Screens:** Select Role.
- **Previous Screens:** None (entry point).
- **Role Restrictions:** None (pre-role).
- **Dependencies:** `users` table (Database Design §4.2).

### 5.2 Select Role Screen
- **Purpose:** "After login, every user picks a role" (RULES.md §2).
- **Who can access it:** Any authenticated user, pre-role-assignment.
- **Entry Points:** Successful login.
- **Exit Points:** New Society Setup (new Admin) / Society Name Entry (new Resident or Guard) / Dashboard (existing member).
- **Required API Calls:** `POST /auth/select-role` (TRD.md §3, API #2).
- **Business Rules:** Role determines which onboarding path is taken next (PRD.md §4).
- **Next Screens:** New Society Setup, Society Name Entry (Resident), Society Name Entry (Guard), or the role's Dashboard.
- **Previous Screens:** Login.
- **Role Restrictions:** None.
- **Dependencies:** `society_members`, `users` (TRD.md §3, API #2).

### 5.3 New Society Setup Screen (Admin/Secretary only)
- **Purpose:** "If new user choose admin/secretary role then it asks for new society setting where they asked for the address, structure of the society, etc… according to the details the new society's setting is generated" (PRD.md §4).
- **Who can access it:** New user who selected Admin/Secretary role.
- **Entry Points:** Select Role screen.
- **Exit Points:** Admin Dashboard.
- **Displayed Information / Available Actions:** Address entry, society structure entry (RULES.md §2; Database Design §4.1 fields: `name`, `address_line1/2`, `city`, `state`, `pincode`, `structure_config`).
- **Required API Calls:** `POST /society` (TRD.md §3, API #3).
- **Validation:** `pincode` regex `^[0-9]{6}$`; `structure_config` must be a JSON object (Database Design §4.1, §9).
- **Business Rules:** Generates the society's settings from submitted details (PRD.md §4).
- **Database Operations:** Insert `societies`, insert `society_members` (founding admin) — requires a transaction (TRD.md §11).
- **Success Flow:** → Admin Dashboard.
- **Previous Screens:** Select Role.
- **Dependencies:** `societies`, `society_members`.

### 5.4 Society Name Entry / Join Request Screen (Resident, Guard)
- **Purpose:** Resident or Guard enters the society name to request joining (PRD.md §4; RULES.md §2).
- **Who can access it:** New user who selected Resident or Guard role.
- **Entry Points:** Select Role screen.
- **Exit Points:** "Pending Approval" state (same screen or a status screen — not specified beyond "request sent to admin/secretary").
- **Required API Calls:** `POST /onboarding/resident-request` or `POST /onboarding/guard-request` (TRD.md §3, APIs #5–6).
- **Business Rules:** Request is sent to the admin/secretary of the named society and awaits approval (PRD.md §4).
- **Possible Errors:** `ConflictError` on duplicate pending request for the same unit (composite UNIQUE `society_id, user_id, unit_identifier` — Database Design §4.3, §12; TRD.md §12).
- **Success Flow:** Request created with `status = pending` → user waits for Admin decision.
- **Failure Flow:** Error per uniform JSON shape.
- **Next Screens:** Resident/Guard Dashboard (only after Admin approval).
- **Previous Screens:** Select Role.
- **Dependencies:** `society_members`.

### 5.5 Admin — Pending Requests Screen
- **Purpose:** Admin reviews and approves/rejects resident/guard join requests (PRD.md §4A.I).
- **Who can access it:** Admin/Secretary.
- **Required API Calls:** `GET /onboarding/requests`, `POST /onboarding/approve`, `POST /onboarding/reject` (TRD.md §3, APIs #7–9).
- **Business Rules:** Approval creates the resident's/guard's dashboard access — this is an explicit transactional example in RULES.md §5 ("approving a resident + creating their dashboard access").
- **Database Operations:** Update `society_members.status`; transaction required on approval (TRD.md §11).
- **Success Flow:** Approved user gains access to their dashboard on next login/session refresh.
- **Dependencies:** `society_members`.

### 5.6 Admin Dashboard
- **Purpose:** "A dashboard in which it have a specific button for every feature and it refers to its page" (PRD.md §4A).
- **Who can access it:** Admin/Secretary only.
- **Displayed Information:** Buttons/widgets for every Admin feature (Invite/Approve, Financial Ledger, Complaints, Notices/Polls, Chat, Activity Feed, Invoices, SOS, Payment Edit) — exact widget layout is **not specified in the provided documentation** beyond "a specific button for every feature."
- **Business Rules:** Must be minimal, functional, and senior-citizen-friendly (PRD.md §4). Must not be a single shared component that branches heavily by role (RULES.md §6).
- **Role Restrictions:** Admin only.
- **Dependencies:** All Admin-facing modules.

### 5.7 Resident Dashboard
- **Purpose:** Central hub for all resident features (PRD.md §4-Resident).
- **Who can access it:** Resident only (post-approval).
- **Displayed Information:** Entry points to Notification hub, Payment portal, Family management, Emergency directory, Dues, Complaints, Guest approval popups (surfaced here when triggered), Pre-register Guest.
- **Business Rules:** Same minimal/senior-citizen-friendly requirement as Admin Dashboard (PRD.md §4).
- **Role Restrictions:** Resident only.

### 5.8 Guard Dashboard
- **Purpose:** Central hub for all guard features (PRD.md §4-Guard).
- **Who can access it:** Guard only (post-approval).
- **Displayed Information:** Entry points to Notification hub, Guest entry logging, Activity/directory page, QR scanner, SOS, Emergency directory.
- **Role Restrictions:** Guard only.

### 5.9 Financial Ledger Screen (Admin only)
- **Purpose:** "Feature see or edit financial details of the accounts of the society… shows all the financial details to the admin/secretary only also they can add the details to it… add new expense or income with it's description or a receipt. For every new entry the resident also get notified" (PRD.md §4A.II).
- **Who can access it:** Admin only — "No access" for Resident and Guard (Database Design §10.1).
- **Required API Calls:** `POST/GET/GET-one/PATCH/DELETE /finance/ledger[/:entryId]` (TRD.md §3, APIs #13–17).
- **Validation:** `amount > 0` (Database Design §4.8, §9).
- **Business Rules:** Every new entry auto-notifies residents with a description (PRD.md §4A.II; TRD.md §15).
- **Database Operations:** Insert `financial_ledger_entries` + `attachments` (transaction if attachment present — TRD.md §11); soft delete only (`deleted_at`).
- **Next Screens:** Ledger entry detail; triggers a `notifications` insert visible on Resident dashboards.
- **Dependencies:** `financial_ledger_entries`, `attachments`, `notifications`.

### 5.10 Complaint Management Screen
- **Purpose:** Admin views all complaints (open/in-progress/resolved); Resident raises and views complaints (PRD.md §4A.III, §4-Resident.VI).
- **Who can access it:** Admin (read all, update status), Resident (read all, create own) (Database Design §10.1).
- **Required API Calls:** `POST/GET/GET-one/PATCH-status /complaints[/:complaintId]` (TRD.md §3, APIs #18–21).
- **Business Rules:** Only Admin can change status; every status change is recorded immutably in `complaint_status_history` (TRD.md §8, item 7).
- **Database Operations:** Insert `complaints` + `complaint_status_history` (transaction on raise and on status update — TRD.md §11).
- **Dependencies:** `complaints`, `complaint_status_history`.

### 5.11 Notices & Polls Screen
- **Purpose:** "A create notice or create new pole feature by which the admin/secretary can generate the notice and poles… can also see the activity done on them and old notices and poles with the results or how many resident seen them… can attach a document" (PRD.md §4A.IV).
- **Who can access it:** Admin (CRUD), Resident (read, vote), Guard (read, if relevant) (Database Design §10.1).
- **Required API Calls:** `POST/GET/GET-one /notices`, `POST /notices/:noticeId/view`, `POST /notices/:noticeId/vote` (TRD.md §3, APIs #22–26).
- **Business Rules:** A poll must have at least 2 options, enforced atomically at the service layer (TRD.md §8, item 4); one vote per resident per poll, flagged as not DB-enforceable with the current schema (TRD.md §8, item 5); `poll_closes_at` must be in the future at creation (Database Design §9).
- **Database Operations:** Insert `notices` + `poll_options` + `attachments` (transaction — TRD.md §11); insert `poll_votes` on vote; insert `notice_views` on view (one row per resident, first-view timestamp kept — Database Design §4.17).
- **Notification impact:** Pushed to the resident app on creation (PRD.md §4A.IV; TRD.md §15).
- **Dependencies:** `notices`, `poll_options`, `poll_votes`, `notice_views`, `attachments`.

### 5.12 Chat / Community Screen
- **Purpose:** "A community/chat feature where all members of society can text each other. And there should be a chat where only admin/secretary can message and all other member were joined" (PRD.md §4A.V).
- **Who can access it:** All roles for the community channel; Admin only can post in the admin-broadcast channel, all others read-only there (Database Design §10.1, §4.19).
- **Required API Calls:** `GET /chat/channels`, `GET /chat/channels/:channelId/messages`, `POST /chat/channels/:channelId/messages` (TRD.md §3, APIs #27–29).
- **Business Rules (service-layer, not DB):** If `channel_type = admin_broadcast`, `sender_id`'s role must be `admin` (Database Design §4.19; TRD.md §4.8).
- **Realtime:** Delivered via Socket.IO/`ws` chat events (RULES.md §4; Backend Architecture §2.8).
- **Dependencies:** `chat_channels`, `chat_messages`.

### 5.13 Activity Feed Screen
- **Purpose:** "A feature where all the new activities should be visible like visitor entry, exit etc." (PRD.md §4A.VI); Guard's "directory/activity page where all the entry of the day is visible" (PRD.md §4-Guard.III).
- **Who can access it:** Admin (all), Resident (own visitors), Guard (create + read own-society) (Database Design §10.1).
- **Required API Calls:** `GET /activity` (TRD.md §3, API #30).
- **Performance:** Cursor-based (keyset) pagination on `occurred_at` + `id`, not `OFFSET` (Database Design §11; TRD.md §4.9).
- **Dependencies:** `gate_activity_logs`.

### 5.14 Invoice Generation / List Screen
- **Purpose:** "A feature to generate invoice for the resident. admin/secretary can generate invoices for all the members or for specific user… maintenance bills can be splitted" (PRD.md §4A.VII).
- **Who can access it:** Admin (CRUD), Resident (read own) (Database Design §10.1).
- **Required API Calls:** `POST/GET/GET-one /invoices[/:invoiceId]` (TRD.md §3, APIs #31–33).
- **Validation:** `total_amount > 0` (Database Design §4.9, §9).
- **Business Rule (flagged, unresolved):** The `(society_member_id, billing_period)` UNIQUE constraint enforces one maintenance invoice per unit per month, but "specific user" ad-hoc invoicing may not map cleanly to this — explicitly flagged unresolved, not silently patched (TRD.md §4.10, §18 item 10, §19 Q9).
- **Database Operations:** Insert `invoices` + `invoice_line_items` (transaction — TRD.md §11); line-item sum must equal `total_amount` (service-layer/trigger, not a DB CHECK — Database Design §4.10, §7).
- **Related Job:** Invoice PDF generation via BullMQ (RULES.md §5).
- **Dependencies:** `invoices`, `invoice_line_items`.

### 5.15 SOS Screen
- **Purpose:** "A SOS alert option. And security directory of local emergency services" (PRD.md §4A.VIII); resident/guard trigger and view (PRD.md §4-Resident.IV, §4-Guard.V).
- **Who can access it:** Resident/Guard (create, read own/acknowledge), Admin (read/resolve all) (Database Design §10.1).
- **Required API Calls:** `POST/GET/PATCH /sos[/:alertId]` (TRD.md §3, APIs #34–36).
- **Business Rules:** SOS alerts are never deleted — a safety audit record (Database Design §4.23, §10.5; TRD.md §8 item 21).
- **Realtime:** SOS ping events via Socket.IO/`ws` (RULES.md §4).
- **Dependencies:** `sos_alerts`.

### 5.16 Payment Portal Screen (Resident)
- **Purpose:** "A payment portal from where resident can pay all the pending bills and after paying bill resident is given a receipt of the payment and it is also shared to user's whatsapp or email or user can directly download the receipt" (PRD.md §4-Resident.II).
- **Who can access it:** Resident only for initiating payment; Resident/Admin for viewing.
- **Required API Calls:** `POST /payments/:invoiceId/pay`, `POST /payments/webhook` (system), `GET /payments/:paymentId` (TRD.md §3, APIs #37–39).
- **Business Rule:** Payments go entirely through Razorpay's hosted checkout/order flow — the app never touches raw card data (RULES.md §4, §9).
- **Database Operations:** Insert `payments` (status=`created`) with `razorpay_order_id`, `idempotency_key`; webhook updates `payments.status`, `paid_at`, and `invoices.status` (transaction required — TRD.md §11).
- **Related Jobs:** Receipt generation (PDF) and WhatsApp/email send are both queued via BullMQ, never synchronous (RULES.md §5).
- **Possible Errors:** Payment failure, webhook signature mismatch, duplicate webhook delivery (handled via `idempotency_key` — RULES.md §7; TRD.md §12).
- **Dependencies:** `payments`, `invoices`.

### 5.17 Payment Edit/Correction Screen (Admin only)
- **Purpose:** "Admin/secretary can edit/correct payments with role-based authorization. Allowed transitions: pending→paid, paid→corrected, corrected→paid. Original transaction data is immutable; all edits create audit records… Residents receive notifications of corrections via in-app + email. Corrected payment amounts sync receipt, dues, and completed-dues records; prior receipt marked deprecated with replacement receipt generated" (PRD.md §4A.IX, verbatim business logic).
- **Who can access it:** Admin only.
- **Required API Calls:** `PATCH /payments/:paymentId/correct` (TRD.md §3, API #40).
- **Business Rules:** Exactly as PRD.md §4A.IX states — see Section 17 (State Transition Flow) below for the full transition table.
- **Database Operations:** Insert `audit_logs` (actor, timestamp, reason); update `invoices`/dues-derived state; new payment/receipt record generated — requires a transaction (TRD.md §11).
- **Dependencies:** `payments`, `invoices`, `audit_logs`.

### 5.18 Dues Screen (Resident)
- **Purpose:** "A dues feature where user can see the pending dues and also see the completed dues" (PRD.md §4-Resident.V).
- **Who can access it:** Resident only.
- **Required API Calls:** `GET /dues/pending`, `GET /dues/completed` (TRD.md §3, APIs #41–42).
- **Dependencies:** `invoices`, `payments`.

### 5.19 Family Management Screen (Resident)
- **Purpose:** "A family management feature where they can add details about their family members and also about their vehicles" (PRD.md §4-Resident.III).
- **Who can access it:** Resident (CRUD own); Guard (read `vehicles` only, for plate lookup) (Database Design §10.1).
- **Required API Calls:** Family/Vehicle CRUD APIs (TRD.md §3, APIs #43–50).
- **Validation:** `family_members.age` must be 0–120 (Database Design §4.5, §9).
- **Flagged Gap:** Cross-society plate-number uniqueness needs a denormalized `society_id` on `vehicles`, described as "recommended but not yet applied"; enforced at the service layer until added (Database Design §6, §4.6; TRD.md §4.14).
- **Dependencies:** `family_members`, `vehicles`.

### 5.20 Guest Approval Popup (Resident)
*Fully specified in Design.md §3 "Pop for Guest Approval" — reproduced here as the screen's behavior contract.*
- **Purpose:** Modal shown to the targeted resident when a guard initiates a guest request.
- **Who can access it:** Role-verified residents only; blocked for guards and guests.
- **Content Displayed:** Guest name, arrival time, destination, requesting guard ID.
- **Button States:** Initial (Approve/Reject enabled) → Pending (disabled, spinner, "Processing…") → Success (confirmation + checkmark, auto-dismiss 2s, guard notified real-time) → Failure (error + Retry, original buttons re-enabled on retry success).
- **Duplicate-Click Prevention:** Buttons disable immediately on first click; not re-submittable until response or error.
- **Keyboard & Accessibility:** Tab order focuses Approve first; Escape closes without submitting; Enter activates the focused button.
- **Recovery Behavior:** Failed requests show an inline error with a timestamp; user can retry or dismiss (receives notification later).
- **Focus Management:** Modal receives focus on open; focus trapped within; restored to the triggering element (notification) on close.
- **One Decision Rule:** Atomic approval/rejection; decision locked after submission; duplicate requests from the same guard within 5 minutes return the cached result.
- **Required API Calls:** `PATCH /guests/approval-requests/:requestId` (TRD.md §3, API #52).
- **Database Operations:** Update `guest_approval_requests.status`, `decided_at` (optimistic concurrency via `version` column); insert `gate_activity_logs` on accept (`approval_request_id` set, `guest_id` null — transaction, TRD.md §11).
- **Dependencies:** `guest_approval_requests`, `gate_activity_logs`.

### 5.21 Pre-Register Guest / QR Screen (Resident)
- **Purpose:** "A feature where the resident can inform about the guest in advance and fill the details about upcoming guest. Then the application generates a QR code which can be shared to the guest… valid until a pre defined time given by the resident" (PRD.md §4-Resident.VIII).
- **Who can access it:** Resident only.
- **Required API Calls:** `POST /guests/pre-register`, `GET /guests/pre-register` (TRD.md §3, API #368 area).
- **Business Rule:** QR codes must never be static or reusable (RULES.md §6); `qr_token` is a signed/short-lived token, not raw guest data (RULES.md §4).
- **Validation:** CHECK `valid_until > valid_from` (Database Design §4.20, §9).
- **Dependencies:** `guests`.

### 5.22 Guard — Guest Entry Logging Screen
- **Purpose:** "When new guest arrives then they can enter the details about them and where the guest want to go according to these details a resident receives a notification whether allow them or not" (PRD.md §4-Guard.II).
- **Who can access it:** Guard only.
- **Required API Calls:** `POST /guests/approval-requests` (TRD.md §3, API #51).
- **Database Operations:** Insert `guest_approval_requests` (status=`pending`, `version=1`).
- **Realtime:** Guard notified immediately of the resident's decision (Design.md; RULES.md §4).
- **Dependencies:** `guest_approval_requests`.

### 5.23 Guard — QR Scanner Screen
- **Purpose:** "A scanner where guard can scan the QR code of the guest end if the code is valid then the details of the guest can enter" (PRD.md §4-Guard.IV).
- **Who can access it:** Guard only.
- **Required API Calls:** `POST /guests/scan` (TRD.md §3, API area §4.15).
- **Business Logic / Edge Case:** A QR scanned after expiry must fail at the read path, not depend on the guard remembering the expiry (Database Design §1.6). `used_at` is set on first successful scan, making the token single-use.
- **Database Operations:** Read + update `guests` (`used_at`); insert `gate_activity_logs` (`guest_id` set, `approval_request_id` null) — transaction (TRD.md §11).
- **Dependencies:** `guests`, `gate_activity_logs`.

### 5.24 Notification Hub Screen
- **Purpose:** "A notification hub where all the notification can be seen. And according to the notification the page redirect to it's information" (PRD.md §4-Resident.I); equivalent for Guard (PRD.md §4-Guard.I).
- **Who can access it:** Resident, Guard (role-specific feed); implied for Admin via the same `notifications` table, though not explicitly named as an Admin screen in PRD.md.
- **Required API Calls:** `GET /notifications`, `PATCH /notifications/:notificationId/read` (TRD.md §3, API area §4.16).
- **Business Rule:** Tapping/opening a notification deep-links to its relevant page (PRD.md).
- **Dependencies:** `notifications`.

### 5.25 Emergency / Security Directory Screen
- **Purpose:** "Security directory of local emergency services" (PRD.md §4A.VIII, §4-Resident.IV, §4-Guard.VI).
- **Who can access it:** Admin, Resident, Guard.
- **Required API Calls:** `GET /emergency-contacts` (TRD.md §3, API area §4.17).
- **Dependencies:** `emergency_contacts` (`society_id` nullable to allow platform-wide default contacts alongside per-society ones).

### 5.26 Profile Screen
- **Purpose:** "A profile button on top of the screen where the details about the user" are shown (Design.md §3).
- **Who can access it:** All roles.
- **Displayed Information / Available Actions / Required API Calls / Validation:** Not specified in the provided documentation beyond its existence as a top-bar entry point.

### Screens named only as future/UI gaps (no flow detail available)
Per RULES.md §11 "Known Gaps to Track": Auth/Onboarding flows (beyond what's captured above), Notice Board (beyond the Notices/Polls screen above), Poll Voting (beyond what's captured above), QR Scan (beyond what's captured above), Profile Edit, Vendor Directory, Staff Attendance, Complaint Tracking (beyond what's captured above). Where these overlap with a screen already documented above, the documented behavior stands; where they don't, **"Not specified in the provided documentation."**

---

## 6. Module Flow

*Entry → Operations → Database Updates → Notifications → Completion → Exit, per module, using only documented behavior.*

**Onboarding-Requests:** Entry (Society Name Entry) → Operations (submit join request) → DB (insert `society_members`, status=`pending`) → Notifications: not specified for the request itself; Admin sees it in Pending Requests → Completion (Admin approves/rejects) → Exit (Resident/Guard Dashboard on approval).

**Financial-Ledger:** Entry (Admin Dashboard → Financial Ledger) → Operations (create/edit income or expense entry, attach receipt) → DB (insert/update `financial_ledger_entries`, `attachments`) → Notifications (residents auto-notified with the entry's description, via BullMQ) → Completion (entry visible in ledger) → Exit (back to Admin Dashboard).

**Complaints:** Entry (Complaint screen) → Operations (Resident raises; Admin updates status) → DB (insert `complaints`; insert `complaint_status_history` on every status change) → Notifications: not explicitly specified for status changes beyond the general notification-type enum including `complaint`... **Not specified in the provided documentation** whether a status change auto-notifies the resident. → Completion (status = resolved/closed) → Exit.

**Notices-Polls:** Entry (Notices screen) → Operations (Admin creates notice/poll with attachment; Resident views/votes) → DB (insert `notices`, `poll_options`, `attachments`; insert `poll_votes`/`notice_views`) → Notifications (pushed to resident app on creation, via BullMQ) → Completion (poll closes at `poll_closes_at`, results viewable) → Exit.

**Chat:** Entry (Chat/Community topbar button) → Operations (send/read messages in community or admin-broadcast channel) → DB (insert `chat_messages`) → Notifications: realtime chat events via Socket.IO/`ws`; hub-level notification impact for chat beyond the `chat` type in the enum is **not specified in the provided documentation** → Completion (message delivered) → Exit.

**Invoices:** Entry (Invoice screen) → Operations (Admin generates invoice, split line items) → DB (insert `invoices`, `invoice_line_items`) → Notifications: not explicitly listed in TRD.md §15's notification-trigger table for invoice generation itself (only for payment correction) — **not specified in the provided documentation** whether invoice generation itself notifies residents → Related Job (PDF generation via BullMQ) → Completion → Exit.

**Payments:** Entry (Payment Portal) → Operations (create Razorpay order, pay) → DB (insert `payments`) → Webhook (update `payments`, `invoices`) → Notifications (receipt via WhatsApp/email/download, queued) → Completion (receipt issued) → Exit.

**Guest-Management (guard-initiated):** Entry (Guard Guest Entry screen) → Operations (log guest + destination) → DB (insert `guest_approval_requests`) → Notifications (resident notified/approval popup, realtime) → Completion (resident accepts/rejects; guard notified immediately either way) → DB (update `guest_approval_requests`; insert `gate_activity_logs` on accept) → Exit.

**Guest-Management (resident pre-registration):** Entry (Pre-Register Guest screen) → Operations (fill guest details, generate QR) → DB (insert `guests`) → Completion (guard scans QR) → DB (update `guests.used_at`; insert `gate_activity_logs`) → Exit.

**SOS:** Entry (SOS button, any screen with access) → Operations (trigger alert) → DB (insert `sos_alerts`) → Notifications (realtime SOS ping to Admin/Guard) → Completion (Admin/Guard acknowledges/resolves) → DB (update `sos_alerts.status`, `resolved_by`, `resolved_at`) → Exit.

**Notifications (cross-cutting):** Entry (any triggering event above) → Operations (system inserts a `notifications` row) → DB (insert `notifications`) → Completion (recipient marks read) → Exit (deep-link to relevant page).

---

## 7. Authentication Flow

- **Login:** After login, every user picks a role (RULES.md §2).
- **Session:** JWT (access + refresh) **or** session-based via `express-session` + Redis store — stated as an explicit either/or, not resolved by any source document (RULES.md §4; TRD.md §5, §19 Q1).
- **Authentication:** Role + society ID must be present in every auth payload (RULES.md §4).
- **Authorization:** Enforced at the service layer, keyed off role + `society_id` from the JWT/session payload; Postgres Row-Level Security is *recommended* as defense-in-depth but not mandated by any source document (Database Design §10.1; TRD.md §2).
- **Protected Screens:** All screens except Login require authentication.
- **Public Screens:** Login only. The Razorpay webhook endpoint is unauthenticated by user but signature-verified (TRD.md §5).
- **Logout:** Not specified in the provided documentation (no logout flow, endpoint, or screen behavior is described in any source document).
- **Token Validation:** Not specified in the provided documentation beyond "role + society ID must be in every auth payload."

---

## 8. Onboarding Flow

```
Login
  ↓
Select Role
  ↓
  ├─ Admin/Secretary (new) → New Society Setup (address, structure) → Society settings generated → Admin Dashboard
  ├─ Resident (new) → Enter Society Name → Join Request sent to Admin → [Pending]
  │                                                                        ├─ Approved → Resident Dashboard (first login)
  │                                                                        └─ Rejected → Not specified in the provided documentation what the resident sees next
  └─ Guard (new) → Enter Society Name → Join Request sent to Admin → [Pending]
                                                                        ├─ Approved → Guard Dashboard (first login)
                                                                        └─ Rejected → Not specified in the provided documentation
```
- **Registration:** Handled via role selection + (for Admin) new society setup, or (for Resident/Guard) a join request (RULES.md §2).
- **Verification:** Not specified in the provided documentation beyond `users.phone_verified_at` existing as a column ("OTP verification gate" — Database Design §4.2); no verification screen/flow is described.
- **Approval / Rejection:** Admin approves or rejects via `POST /onboarding/approve` / `POST /onboarding/reject` (TRD.md §3, APIs #8–9); approval is transactional because it creates dashboard access (RULES.md §5).
- **Status Changes:** `society_members.status` moves `pending → approved` or `pending → rejected` (Database Design §4.3).
- **Role Assignment:** Set at Select Role and stored on the `society_members` row.
- **First Login (post-approval):** Not explicitly described beyond "if they approve the request then user enters to the society dashboard" (PRD.md §4).

---

## 9. Dashboard Flow

- **Dashboard Entry:** Reached after authentication + role identification (and, for new members, after approval).
- **Widgets / Cards / Quick Actions:** "A dashboard in which it have a specific button for every feature and it refers to its page" (PRD.md §4A) — exact widget/card layout, count, or visual arrangement is **not specified in the provided documentation**.
- **Navigation:** Home button returns to Dashboard from anywhere (Design.md §3).
- **Data Loading:** Not specified in the provided documentation (no loading-state or skeleton-screen behavior described for the dashboard itself, only for the Guest Approval popup — Section 5.20).
- **Role Differences:** Admin, Resident, and Guard each get a distinct dashboard with a distinct feature set (Section 2); explicitly must not be one component branching on role (RULES.md §6).

---

## 10. CRUD Flow

*Only where the source documents describe Create/Read/Update/Delete/Approve/Reject/Archive/Restore explicitly.*

| Entity | Create | Read | Update | Delete | Approve/Reject | Archive/Restore |
|---|---|---|---|---|---|---|
| `society_members` (join request) | Yes (self-request or admin invite) | Yes (admin, self) | Yes (admin: role/status) | Admin | Yes (admin) | Not specified |
| `financial_ledger_entries` | Yes (admin) | Yes (admin only) | Yes (admin) | Yes (admin, soft) | N/A | Not specified |
| `complaints` | Yes (resident) | Yes (admin all, resident all) | Yes (admin: status only) | Yes (admin, soft — assumed, flagged unresolved in Database Design §14.1) | N/A (status lifecycle, not approve/reject) | Not specified |
| `notices` / `poll_options` | Yes (admin) | Yes (admin, resident) | Yes (admin, before first vote for poll options) | Yes (admin, soft) | N/A | Not specified |
| `poll_votes` | Yes (resident) | Yes (admin aggregate, resident own) | Yes ("change vote, if allowed" — Database Design §3) | Yes ("retract, if allowed" — Database Design §3) | N/A | Not specified |
| `chat_messages` | Yes (member/admin per channel rule) | Yes (channel members) | Yes (sender, "edit window" — Database Design §3) | Yes (sender/admin, soft) | N/A | Not specified |
| `invoices` | Yes (admin) | Yes (admin all, resident own) | Yes (admin, before payment) | Yes (admin, soft, only if unpaid) | N/A | Not specified |
| `payments` | Yes (system, on order + webhook) | Yes (resident own, admin) | **Never** (immutable — corrections create new records) | **Never** | N/A | Not specified |
| `guests` (pre-registration) | Yes (resident) | Yes (resident own, guard on scan) | Yes (resident, before `valid_from`) | Yes (resident/system, on expiry) | N/A | Not specified |
| `guest_approval_requests` | Yes (guard) | Yes (resident, guard) | Yes (resident: accept/reject) | **Never** (audit) | Yes (resident accept/reject) | Not specified |
| `sos_alerts` | Yes (resident or guard) | Yes (admin, guard, triggering resident) | Yes (admin/guard: resolve) | **Never** | Yes (acknowledge/resolve, not approve/reject in the join-request sense) | Not specified |
| `family_members` / `vehicles` | Yes (resident) | Yes (resident own, admin, guard [vehicles, plate lookup]) | Yes (resident) | Yes (resident, soft) | N/A | Not specified |
| `emergency_contacts` | Yes (admin per-society, or system platform-default) | Yes (all roles) | Yes (admin) | Yes (admin, soft) | N/A | Not specified |
| `notifications` | Yes (system) | Yes (recipient only) | Yes (recipient: mark read) | Yes (recipient, soft) | N/A | Not specified |
| `audit_logs` | Yes (system) | Yes (admin own society, platform ops) | **Never** | **Never** | N/A | Not specified |

---

## 11. Approval Flow

*Every approval process explicitly documented.*

### 11.1 Resident/Guard Join Request Approval
- **Trigger:** Resident/Guard submits a join request naming a society.
- **Approver:** Admin/Secretary.
- **Outcome:** Approve → `society_members.status = approved`, dashboard access created (transactional). Reject → `society_members.status = rejected`.
- **Source:** PRD.md §4; RULES.md §2, §5; TRD.md §3 APIs #8–9, §11.

### 11.2 Guest Request Approval (real-time)
- **Trigger:** Guard logs a guest's arrival + destination.
- **Approver:** The targeted resident, role-verified, via the Guest Approval Popup.
- **Outcome:** Approve/Reject, atomic, locked after submission ("One Decision Rule"); guard notified immediately either way.
- **Source:** PRD.md §4-Resident.VII, §4-Guard.II; Design.md §3; TRD.md §4.15.

### 11.3 Payment Correction ("Approval" in the sense of an authorized override)
- **Trigger:** Admin initiates a correction on an existing payment.
- **Authorizer:** Admin only, role-based.
- **Outcome:** Follows the fixed transition set in Section 17 below; creates an audit record; notifies the resident.
- **Source:** PRD.md §4A.IX.

### 11.4 Complaint Resolution
- **Not an "approval" in the request/response sense** — it is a status-lifecycle change made unilaterally by Admin (Section 17). No resident sign-off/approval step is described.

### 11.5 Maintenance Workflow
**Not specified in the provided documentation** as a distinct approval process beyond invoice generation and payment (Sections 5.14, 5.16–5.17).

---

## 12. Notification Flow

*Reproduced from TRD.md §15 — the only documented notification-trigger table.*

| Trigger | Sender | Receiver | Notification Type | Delivery Method | Database Impact |
|---|---|---|---|---|---|
| New financial ledger entry | System (on admin action) | Resident(s) | `finance` | In-app (queued via BullMQ) | Insert `notifications` |
| New notice/poll created | System | Resident(s) | `notice` / `poll` | In-app, pushed to resident app | Insert `notifications` |
| Guard logs new guest / initiates approval request | System | Target resident | `guest` | Realtime popup event | Insert `notifications`; realtime event |
| Resident accepts/rejects guest request | System | Guard | `guest` | Realtime ("guard notified in real-time") | Realtime event |
| Payment correction | System | Resident | `finance` | In-app + email | Insert `notifications` |
| SOS alert triggered | System | Admin, Guard (or resident, depending on who raised it) | `sos` | Realtime SOS ping | Insert `notifications`; realtime event |
| Chat message posted | System | Channel members | `chat` | Realtime chat event | Notification-hub impact beyond the `chat` type is not specified in the provided documentation |

**Read status:** Recipient marks a notification read (`read_at` set) via `PATCH /notifications/:notificationId/read`. **Delivery mechanism guarantee:** all of the above (and any WhatsApp/email/PDF work triggered alongside it) is pushed through BullMQ — the HTTP response never waits on it (RULES.md §5).

---

## 13. Payment Flow

- **Payment Creation:** Resident initiates via `POST /payments/:invoiceId/pay`; insert `payments` (status=`created`) with `razorpay_order_id`, `idempotency_key` (TRD.md §4.12).
- **Payment Verification:** `POST /payments/webhook`, signature-verified (`razorpay_signature`), not user-authenticated (TRD.md §5, §4.12).
- **Receipt:** Generated (PDF, via `pdfkit` **or** `puppeteer` — either/or, unresolved) and shared to WhatsApp/email or downloadable directly (PRD.md §4-Resident.II); generation and send both queued via BullMQ.
- **Status Update:** Webhook updates `payments.status`, `paid_at`; updates `invoices.status`.
- **Failure Handling:** Must explicitly handle payment failure, webhook signature mismatch, and duplicate webhook delivery via `idempotency_key` (RULES.md §7).
- **Refund:** `payments.status` ENUM includes `refunded` (Database Design §4.11) — no refund *flow* (trigger, API, or business rule) is otherwise described. **Not specified in the provided documentation** beyond the status value existing.
- **Correction (distinct from refund):** See Section 17 — the documented `pending→paid→corrected→paid` transition set, which is the app's only described mechanism for fixing a payment record.

---

## 14. Error Flow

*Per RULES.md §7 and TRD.md §12 — the only documented error-handling behavior.*

- **Validation fails:** Zod schema rejects the request → `ValidationError`.
- **Permission denied:** Role/society-ID mismatch against the resource → authorization error (class not further specified beyond the general `UnauthorizedError`/role-check language).
- **Authentication fails:** `UnauthorizedError` for invalid/missing credentials.
- **Server error:** Funneled through the central error-handling middleware; internal details/stack traces logged server-side via `pino`, never returned to the client.
- **Network failure:** Not specified in the provided documentation (no client-side retry/offline behavior described, other than the Guest Approval popup's Retry button on failure).
- **Database failure:** Logged with context (society ID, user ID, route) via `pino`; never leaked to the client (RULES.md §6, §7).
- **Uniform error shape (all cases):** `{ error: { code, message } }` (RULES.md §7).
- **BullMQ job failures:** Own retry/backoff strategy and a dead-letter/failure log — a failed WhatsApp send or invoice generation must not vanish silently (RULES.md §7).

---

## 15. API Integration Flow

The full API inventory (60+ endpoints across 17 modules) is documented in `TRD.md` §3–4 and is reproduced in Section 24 (Traceability Matrix) below, mapped per requirement. Per-screen API calls are listed inline in Section 5 above. The following are **explicitly documented** across all APIs:

- **Call Sequence:** `route → validate → service → respond` (RULES.md §5), expanded as `Client → Route → Auth/Tenant Middleware → Validation (Zod) → Service (business logic, transactions) → Database (Drizzle, society_id-scoped) → Response` (Backend Architecture §6; TRD.md §2).
- **Request:** Validated via Zod before reaching a service (RULES.md §4).
- **Response:** Uniform success shape **not specified in the provided documentation**; error shape fixed at `{ error: { code, message } }`.
- **Loading State:** Only documented for the Guest Approval popup ("Pending" state with spinner and disabled buttons — Design.md §3). Not documented for any other screen.
- **Error State:** Central error-handling middleware; per-screen error presentation beyond the Guest Approval popup is **not specified in the provided documentation**.
- **Retry Logic:** Only documented for the Guest Approval popup (Retry button re-enables original buttons on success) and for BullMQ jobs generally (retry/backoff strategy required, exact policy not specified).

---

## 16. Database Interaction Flow

*Full per-API table read/insert/update/delete/transaction detail is given verbatim in `TRD.md` §11 ("Database Usage") and is not reproduced in full here to avoid duplication — see that table for the authoritative per-API breakdown. Key patterns documented across all operations:*

- **Tables Read/Updated/Created/Deleted:** Per Section 5 (screen-level) and TRD.md §11 (API-level).
- **Transactions:** Required for any operation writing to more than one table, with explicit examples: approving a resident + creating dashboard access; logging a payment + updating dues (RULES.md §5). Also explicitly required for: society creation, notice/poll creation, invoice generation, payment correction, complaint raising/status update, guest-request resident-response, guest QR scan (TRD.md §9, §11).
- **Rollback Conditions:** Not explicitly enumerated beyond the general rule that any multi-table write uses a database transaction — if any statement in such a transaction fails, the entire operation rolls back. No per-API custom rollback logic is specified (TRD.md §11).

---

## 17. Business Workflow

*Every lifecycle explicitly described or directly derivable from a described lifecycle.*

### 17.1 Complaint Lifecycle
`open → in_progress → resolved → closed` (Database Design §4.12 ENUM). Every transition recorded in `complaint_status_history` (old_status, new_status, changed_by, note). Only Admin changes status (TRD.md §8 item 7).

### 17.2 Visitor / Guest Lifecycle
Two parallel paths, both terminating in `gate_activity_logs`:
- **Guard-initiated:** `guest_approval_requests` created (`pending`) → resident decides (`accepted`/`rejected`/`timed_out`) → on accept, `gate_activity_logs` entry created.
- **Resident pre-registered:** `guests` created with `valid_from`/`valid_until` → guard scans → validity checked → `used_at` set (single-use) → `gate_activity_logs` entry created.

### 17.3 Notice Lifecycle
Created (`notice` or `poll` kind) → viewed (tracked per-resident in `notice_views`) → (if poll) voted (`poll_votes`) until `poll_closes_at` → results/view-count visible to Admin.

### 17.4 Poll Lifecycle
Created with ≥2 `poll_options` (service-layer-enforced) → resident casts one vote per poll (service-layer-enforced) → closes at `poll_closes_at` → Admin views aggregate results.

### 17.5 Invoice Lifecycle
`draft → issued → paid → overdue → cancelled` (Database Design §4.9 ENUM, carried into Drizzle Schema §4). Generated with line items (sum must equal total) → resident pays → `payments` record links back.

### 17.6 Payment Lifecycle / State Transition (PRD.md §4A.IX, exact and complete)
```
pending → paid
paid → corrected
corrected → paid
```
No other transitions are documented. Original transaction data is immutable; every edit creates a new audit record (actor, timestamp, reason) rather than modifying the original entry. Residents are notified via in-app + email. Corrected amounts sync receipt, dues, and completed-dues records; the prior receipt is marked deprecated and a replacement receipt is generated and shared via email/WhatsApp.

Independently, `payments.status` itself carries the ENUM `created, success, failed, refunded` (Database Design §4.11) — the relationship between this ENUM and the `pending/paid/corrected` transition set above is **not explicitly reconciled in any source document**; both are carried forward as documented rather than merged by assumption.

### 17.7 Resident (Join Request) Lifecycle
`pending → approved` or `pending → rejected` (`society_members.status` ENUM also includes `removed` — Database Design §4.3), decided by Admin.

### 17.8 SOS Alert Lifecycle
`active → acknowledged → resolved` (Database Design §4.23 ENUM). Never deleted.

### 17.9 Guest Approval Request Lifecycle
`pending → accepted` / `pending → rejected` / `pending → timed_out` (Database Design §4.21 ENUM).

### 17.10 Invite Lifecycle
`sent → accepted` / `sent → expired` / `sent → revoked` (Database Design §4.4 ENUM).

---

## 18. State Transition Flow

*Consolidated list of every ENUM/state machine explicitly given in the source documents (Database Design §4, Drizzle Schema §4).*

| Entity | States | Source |
|---|---|---|
| `societies.status` | `active`, `suspended` | Database Design §4.1 |
| `society_members.status` | `pending`, `approved`, `rejected`, `removed` | Database Design §4.3 |
| `invites.status` | `sent`, `accepted`, `expired`, `revoked` | Database Design §4.4 |
| `financial_ledger_entries.type` | `income`, `expense` | Drizzle Schema §4 |
| `invoices.status` | `draft`, `issued`, `paid`, `overdue`, `cancelled` | Drizzle Schema §4 |
| `payments.status` | `created`, `success`, `failed`, `refunded` | Database Design §4.11 |
| `payments` (PRD business transition, distinct set) | `pending → paid`, `paid → corrected`, `corrected → paid` | PRD.md §4A.IX |
| `complaints.status` | `open`, `in_progress`, `resolved`, `closed` | Database Design §4.12 |
| `notices.kind` | `notice`, `poll` | Database Design §4.14 |
| `chat_channels.channel_type` | `community`, `admin_broadcast` | Database Design §4.18 |
| `gate_activity_logs.direction` | `entry`, `exit` | Database Design §4.22 |
| `guest_approval_requests.status` | `pending`, `accepted`, `rejected`, `timed_out` | Database Design §4.21 |
| `sos_alerts.status` | `active`, `acknowledged`, `resolved` | Database Design §4.23 |
| `emergency_contacts.service_type` | `police`, `fire`, `ambulance`, `hospital`, `other` | Database Design §4.24 |
| `notifications.type` | `finance`, `complaint`, `notice`, `poll`, `guest`, `sos`, `chat`, `system` | Database Design §4.25 |

---

## 19. Edge Cases

*Every edge case explicitly named in the source documents — none invented.*

1. A guard or resident request to join a society is rejected — history should be visible to the admin (Database Design §1.6).
2. A pre-registered guest QR is scanned after expiry — must fail at the read path, not depend on the guard remembering the expiry (Database Design §1.6, §4.20).
3. A resident deletes their account — family members, vehicles, and their invoices/payments must not vanish (financial history is regulatory) — this is a soft-delete cascading concern, not a hard delete (Database Design §1.6).
4. Two devices approve/reject a guest request simultaneously — resolved via a single authoritative status with optimistic concurrency (`version` column), not last-write-wins (Database Design §1.6, §4.21).
5. A poll with no options — must be prevented at the service layer since a DB CHECK can't enforce a minimum child-row count (Database Design §1.6, §4.15).
6. Duplicate guest requests from the same guard within 5 minutes of a decision — return the cached result rather than opening a new decision (Design.md §3).
7. Payment webhook delivered more than once — deduplicated via `idempotency_key` (RULES.md §7; Database Design §4.11).
8. Payment webhook signature mismatch — must be explicitly handled (RULES.md §7).

---

## 20. Constraints

### Business Constraints
See Section 17 (lifecycles/state machines) and TRD.md §8 (21 numbered business constraints) — key highlights: financial ledger admin-only with mandatory resident notification; poll minimum-2-options and one-vote-per-poll (service-layer only); admin-broadcast channel admin-post-only; complaint status admin-only with immutable history; guest QR single-use/time-boxed; guest-approval popup role-verified-resident-only with atomic one-decision-rule and 5-minute duplicate cache; fixed payment-correction transition set with immutable original + audit trail; mandatory `society_id` tenant scoping on every query; mandatory role+society-ID in every auth payload; financial/safety/audit records never hard-deleted.

### Technical Constraints
Node.js + Express, TypeScript strict mode, PostgreSQL + Drizzle ORM, Zod validation, Redis + BullMQ, Razorpay, Socket.IO/`ws`, S3-compatible storage, `pdfkit`/`puppeteer`, `qrcode`/`html5-qrcode`, WhatsApp Business API/Gupshup/Twilio + `nodemailer`/Resend/SendGrid, `pino`, `vitest`/`jest`+`supertest`, `dotenv`, `i18next` (RULES.md §4).

### API Constraints
No required headers, file upload limits, rate limits, or search/sort/filter query-param contract are specified anywhere (TRD.md §10). Pagination *strategy* (cursor-based/keyset) is specified; a fixed page size is not.

### Database Constraints
26 tables, all with UUID PKs, `society_id` tenant scoping (except two intentionally-nullable platform-default cases), full CHECK/UNIQUE/FK constraint set as documented in Database Design §7–§9 and Drizzle Schema §3–§4.

### Validation Constraints
Field-level rules per Section 5's per-screen entries and TRD.md §7 (consolidated table).

### Role Constraints
Per Section 2 (User Roles) and the authorization matrix reproduced in Section 6 of the original TRD (Section 5 of this document, per-screen).

---

## 21. Missing Information

*Consolidated from every "not specified" / "flagged" / "open question" callout across all seven source documents. This is the authoritative gap list — nothing here has been guessed at.*

1. Exact environment variable names — not specified anywhere (Backend Architecture §5; TRD.md §18 item 1).
2. Uniform success-response envelope shape — only the error shape is given (Backend Architecture §6; TRD.md §18 item 2).
3. Auth mechanism: JWT vs. session (stated either/or, unresolved) (RULES.md §4; TRD.md §18 item 3, §19 Q1).
4. Login mechanism: password vs. OTP-only (`users.password_hash` marked "required-with-an-asterisk") (Database Design §4.2, §14.6; TRD.md §19 Q2).
5. Realtime library: Socket.IO vs. native `ws` (either/or, unresolved) (RULES.md §4; TRD.md §18 item 4, §19 Q3).
6. PDF generation library: `pdfkit` vs. `puppeteer` (either/or, unresolved) (RULES.md §4; TRD.md §18 item 5, §19 Q4).
7. Whether one `user` can belong to multiple societies — assumed "yes" by the Database Design document itself, flagged for confirmation (Database Design §1.5, §14.2; TRD.md §18 item 6, §19 Q5).
8. Whether a resident can hold multiple units in the same society — assumed "yes, one row per unit," flagged for confirmation (Database Design §1.5, §14.4; TRD.md §18 item 7, §19 Q6).
9. Guest/visitor data retention window (DPDP) — no number given; a 90-day placeholder is proposed, not decided (Database Design §1.5, §14.3; TRD.md §18 item 8, §19 Q7).
10. Delete permission/policy for complaints, notices, and ledger entries — assumed soft-delete-only, admin-restricted, flagged for confirmation (Database Design §1.5, §14.1; TRD.md §18 item 9, §19 Q8).
11. Ad-hoc "specific user" invoices vs. the monthly `billing_period` UNIQUE constraint — flagged as potentially conflicting, unresolved (Database Design §14.5; TRD.md §18 item 10, §19 Q9).
12. Denormalized `vehicles.society_id` and `poll_votes.notice_id` columns — described as "recommended but not yet applied" (Database Design §7 note 3; Drizzle Schema §7 item 5; TRD.md §18 item 11, §19 Q10).
13. File upload limits, allowed types, and upload-specific security rules — not specified (TRD.md §16, §18 item 12).
14. Rate limiting — not specified (TRD.md §10, §18 item 13).
15. Search/sorting/filtering API contract details (query param names, defaults) — not specified beyond index-implied filter/sort columns (TRD.md §10, §18 item 14).
16. Required HTTP headers (auth token header name, API version header, etc.) — not specified (TRD.md §10, §18 item 15).
17. Exact HTTP status code mapping per error class — not specified (TRD.md §12, §18 item 16).
18. Vendor directory and staff attendance — named only in RULES.md's "Known Gaps to Track" list, zero feature/field/table detail anywhere; out of scope for this document (RULES.md §11; Database Design §1.5, §14.7; Backend Architecture §2.18; TRD.md §18 item 17).
19. Logout flow — not specified anywhere in any source document.
20. Refund flow — `payments.status` includes `refunded` as a value, but no refund trigger, API, or business rule is described (Database Design §4.11).
21. Screen-to-screen navigation graph beyond onboarding and the Back/Home top-bar rules — not specified.
22. Cancel and Exit navigation patterns (beyond the Guest Approval popup's Escape behavior) — not specified.
23. Dashboard widget/card layout, count, and data-loading behavior — not specified beyond "a specific button for every feature."
24. Whether invoice generation itself triggers a resident notification (distinct from payment correction, which explicitly does) — not specified.
25. Whether complaint status changes notify the resident — not specified.
26. Secure headers, CSRF, and XSS prevention measures — not specified (TRD.md §13).
27. Reconciliation between `payments.status` (`created/success/failed/refunded`) and the PRD's `pending/paid/corrected` correction-transition set — not explicitly reconciled in any source document.

---

## 22. Open Questions

*Every open question explicitly raised by the source documents (verbatim from TRD.md §19), plus the additional gaps this document's own cross-check surfaced in Section 21.*

1. Which auth mechanism is the team committing to — JWT (access+refresh) or session+Redis? This decides the shape of the auth payload and several middleware details.
2. Is login password-based, OTP-only, or both? This decides whether `users.password_hash` is truly `NOT NULL` or nullable.
3. Socket.IO or native `ws` for realtime (guest popups, chat, activity feed, SOS)?
4. `pdfkit` or `puppeteer` for invoice/receipt PDF generation?
5. Can a single user hold memberships in more than one society? If not, `society_members`'s composite uniqueness needs to change.
6. Can a resident hold more than one unit (flat) in the same society? Confirms whether "one row per unit" is the right model.
7. What is the actual DPDP-compliant retention window for guest/visitor data — is 90 days acceptable, or does the business need a different number?
8. Who is allowed to delete a complaint, notice, or ledger entry, and is deletion ever hard (vs. the assumed soft-delete-only, admin-restricted approach)?
9. How should "invoice for a specific user" (ad-hoc) coexist with the monthly `(society_member_id, billing_period)` UNIQUE constraint on `invoices`?
10. Should the two "recommended but not yet applied" denormalized columns (`vehicles.society_id`, `poll_votes.notice_id`) be added before Phase 1 migrations are written?
11. What are the actual file upload limits/allowed types for attachments (receipts, notice documents)?
12. What is the required uniform success-response envelope shape, to sit alongside the already-specified error shape?
13. Are vendor directory and staff attendance planned for a future phase, and if so, when should their own PRD/design pass happen?
14. Is there a logout flow, and if so, what does it do to the JWT/session (revoke, expire, both)?
15. Is a refund flow planned, given `payments.status` already includes `refunded` as a value with no accompanying business rule?
16. How should the ENUM-based `payments.status` (`created/success/failed/refunded`) and the PRD's business-level `pending/paid/corrected` transition set be reconciled — are they the same field described two ways, or two different concepts?
17. Does invoice generation itself notify residents, matching the explicit notification behavior documented for financial ledger entries and payment corrections?
18. Does a complaint status change notify the raising resident?

---

## 23. Complete End-to-End User Journey

### 23.1 Admin / Secretary Journey
```
Open App → Login → Select Role (Admin/Secretary)
  ↓
[New] New Society Setup (address, structure) → society settings generated
  ↓
Admin Dashboard
  ↓
Module (e.g., Financial Ledger) → Action (add expense entry + receipt)
  ↓
Database (insert financial_ledger_entries, attachments — transaction)
  ↓
API (POST /finance/ledger)
  ↓
Notification (residents auto-notified via BullMQ)
  ↓
Completion (entry visible in ledger)
  ↓
Logout (flow not specified in the provided documentation)
```

### 23.2 Resident Journey
```
Open App → Login → Select Role (Resident)
  ↓
[New] Enter Society Name → Join Request → [Pending Admin Approval]
  ↓ (on approval)
Resident Dashboard
  ↓
Module (e.g., Payment Portal) → Action (pay pending invoice)
  ↓
Database (insert payments; webhook updates payments/invoices — transaction)
  ↓
API (POST /payments/:invoiceId/pay, POST /payments/webhook)
  ↓
Notification (receipt via WhatsApp/email/download, queued)
  ↓
Completion (receipt issued)
  ↓
Logout (flow not specified in the provided documentation)
```

### 23.3 Guard Journey
```
Open App → Login → Select Role (Guard)
  ↓
[New] Enter Society Name → Join Request → [Pending Admin Approval]
  ↓ (on approval)
Guard Dashboard
  ↓
Module (Guest Entry Logging) → Action (log new guest + destination)
  ↓
Database (insert guest_approval_requests)
  ↓
API (POST /guests/approval-requests)
  ↓
Notification (resident notified/approval popup, realtime)
  ↓
Completion (resident accepts/rejects; guard notified immediately)
  ↓
Logout (flow not specified in the provided documentation)
```

---

## 24. Traceability Matrix

*Reproduced and extended from `TRD.md` §20 — every requirement traced to its API(s), database table(s), business rule(s), and constraint(s).*

| Requirement (PRD/RULES) | API(s) | Database Table(s) | Business Rule(s) | Constraint(s) |
|---|---|---|---|---|
| 3 roles, 3 dashboards (PRD §4) | Select Role, Create Society, onboarding-requests APIs | `society_members`, `societies` | Role determines dashboard/features | `role` ENUM check |
| Admin invites/approves users (PRD §4A.I) | Invite User, Approve/Reject Request | `invites`, `society_members` | Approval creates dashboard access (transaction) | Composite UNIQUE on `society_members` |
| Financial ledger, admin-only, notifies residents (PRD §4A.II) | Create/List/Get/Update/Delete Ledger Entry | `financial_ledger_entries`, `attachments`, `notifications` | Admin-only CRUD; auto-notify on new entry | `amount > 0` CHECK |
| Complaint management (PRD §4A.III, §4-Resident.VI) | Raise/List/Get/Update Status Complaint | `complaints`, `complaint_status_history` | Only admin changes status; immutable history | FK CASCADE `complaint_id` |
| Notices & polls, attachments, view/result tracking (PRD §4A.IV) | Create/List/Get/View/Vote Notice | `notices`, `poll_options`, `poll_votes`, `notice_views`, `attachments` | ≥2 poll options (service-layer); one vote per resident (service-layer, unresolved DB gap) | `kind`/`poll_closes_at` CHECK |
| Community + admin-broadcast chat (PRD §4A.V) | List Channels, Get/Send Messages | `chat_channels`, `chat_messages` | Broadcast channel = admin-only sender | Composite UNIQUE `(society_id, channel_type)` |
| Visitor entry/exit activity feed (PRD §4A.VI) | List Activity Feed | `gate_activity_logs` | Guard logs, admin/resident view | `(society_id, occurred_at)` index |
| Invoice generation, split bills (PRD §4A.VII) | Generate/List/Get Invoice | `invoices`, `invoice_line_items` | Line-item sum must equal total (service/trigger) | UNIQUE `(society_member_id, billing_period)` (flagged unresolved for ad-hoc) |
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
| DPDP compliance (RULES §9) | Family/vehicle, guest-management APIs | `family_members`, `vehicles`, `guests` | Retention window for guest/visitor data (90-day placeholder, unresolved) | — |
| Three-language support (PRD §4, RULES §10) | All UI-facing endpoints (response content driven by locale) | — | English/Hindi/Gujarati string catalogs, no hardcoded strings | — |
| Senior-citizen-friendly, minimal dashboards (PRD §4) | Dashboard-serving endpoints | — | Role-specific, non-branching dashboard components | — |

---

*End of App Web Flow Document. Every section traces to one or more of the seven source documents; unresolved items are called out inline as "Not specified in the provided documentation" rather than resolved by assumption, per the Master Prompt's Rules 1–10.*
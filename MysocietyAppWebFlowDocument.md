MySociety — User Flow & Navigation Document

Approved Flow Amendment — MySociety Platform Super Admin (2026-08-14)

This amendment creates a separate web-only top-level route tree for the internal MySociety team. It does not add Platform Super Admin to the Admin/Resident/Guard membership picker and does not merge platform screens into a Society Admin dashboard.

Platform route tree

/platform-admin/login
/platform-admin/mfa
/platform-admin/dashboard
/platform-admin/societies
/platform-admin/societies/:societyId
/platform-admin/staff
/platform-admin/audit-logs

Society provisioning and handover journey

Platform staff signs in and completes MFA.

Platform Super Admin selects Create Society.

The flow captures address and ROW_HOUSE | BUILDING | MIXED structure using the existing normalized structure builder.

Platform Super Admin enters the founding Society Admin's verified phone/contact details.

Review screen shows society, complete structure, founding Admin, and the responsibilities that will transfer after activation.

Submission creates the society, structure, and one-time Admin activation invitation transactionally.

Platform panel shows SETUP_PENDING until the founding Admin activates.

Founding Admin opens the expiring invitation, verifies identity, sets credentials where needed, and activates the Admin membership.

Society becomes ACTIVE; the Society Admin enters the existing Admin dashboard and manages Residents/Guards/daily operations.

Platform society detail navigation

The society detail screen may display read-only tabs for Overview/Structure, Society Admins, Members, Finance, Operations, Activity, and Audit. Cross-society cache/state must be partitioned by target society and cleared when the operator changes target context.

Allowed primary actions are limited to: assign/replace/deactivate Society Admin, suspend, reactivate, archive, and return to society list. All destructive-looking lifecycle actions require reason/confirmation and show their effect on tenant access.

Explicitly absent actions

No platform screen exposes buttons to add/approve Residents/Guards, create notices/polls, vote, mutate complaints/finance/payments, approve guests, scan QR, record gate activity, manage bookings/move passes, or trigger/close SOS. Private chat content, passwords/tokens/OTPs/secrets, and unrestricted personal-data export are not displayed.

Society Admin navigation change

The existing normal Admin onboarding step Create Society is removed. A Society Admin reaches the Admin dashboard only through a Platform Super Admin-issued founding/additional Admin activation invitation. After activation, the existing Resident/Guard invite and approval flows remain unchanged.

Required states

Platform screens design loading, empty, validation, MFA challenge/expiry, 401, 403, 404, 409, 429, 503, offline/retry, setup-pending, active, suspended, archived, invitation-expired/used, and mutation confirmation states. Suspending a society returns affected users to a clear unavailable/contact-support experience; reactivation requires users to log in again.

Approved Flow Amendment — Flexible Society Layout (2026-07-26)

This flow supersedes older flat-only and free-text flat-number steps.

Admin structure setup

Admin enters the society address and selects Row Houses, Buildings, or Mixed.

For Row Houses, Admin directly creates house Units such as House-1 and House-2.

For Buildings, Admin creates Building/Tower/Block → optional Wing → Flat Units.

For Mixed, Admin can add both direct row-house Units and building-based flat Units.

The review screen shows the complete hierarchy before the structure is saved.

The backend saves Society → Blocks → Wings → Units in one transaction during assisted onboarding; any failure rolls back the complete structure creation.

Resident join flow

Resident selects a society.

The app reads the society layout.

Row-house society: select House.

Building society: select Building/Block → optional Wing → Flat.

Mixed society: select Residence Type → House or Building → optional Wing → Flat.

The app submits immutable unitId; the displayed House-12 or A-101 remains a label only.

Admin approval verifies the Unit and ownership/tenancy relationship before membership activation.

Navigation and compatibility

Admin receives a Society Structure screen for listing, creating, editing, and safely removing unreferenced Blocks, Wings, and Units.

Resident and Guard screens use Unit as the generic term and show House/Flat labels based on unitType.

Maintenance, vehicle, complaint, rental, visitor, move-in/move-out, SOS, and report navigation retains its existing shape but receives unitId instead of a free-text flat number.

Auth screens, role selection, dashboards, tenant isolation behavior, and existing protected Society flow do not change.

1. Document Objective

This document describes user navigation, screen hierarchy, screen-to-screen transitions, feature flow, role-wise journeys, UI interaction flow, frontend routing, and state transitions for MySociety, a Society Management SaaS application digitizing daily operations for Indian residential societies. It is derived entirely from PRD.md, RULES.md, and TRD.md and is intended as a shared reference for Frontend Developers, UI/UX Designers, Backend Developers, QA Engineers, and Product Managers.

2. User Roles

The platform has three primary user archetypes, each with a dedicated dashboard, with specialized sub-routing for residents:

Secretary / Admin (Society Management Committee)

Resident, split into three server-enforced sub-roles:

Owner-Resident — property owner residing in the society.

Non-Resident Owner (Landlord) — property owner residing elsewhere; focused on property oversight, financials, and tenant governance.

Tenant-Resident — active resident renting the property; focused on daily operational amenities and gate security.

Security Guard (Gate & Patrol Staff)

Resident sub-role permissions are server-enforced authorization rules, not UI-only labels — the same "Resident" login routes to a different feature set depending on sub-role.

All dashboards must be minimal, functional, and senior-citizen friendly: high-contrast typography, large iconography, clear button affordances, and zero nested menus.

3. Navigation Structure

The app supports three languages throughout: English, Hindi, and Gujarati.

Upon initial login, users select their role (Dynamic Role Routing), and the app routes them into one of three top-level dashboard trees: Admin, Resident (further branching by sub-role), or Guard.

Each role gets its own dashboard; a single shared dashboard that branches heavily on role is avoided — role-specific route/component trees share smaller primitives to keep the senior-citizen-friendly simplicity intact.

The Admin dashboard is a centralized command dashboard where every core management module is accessible via a dedicated, single-tap primary action button.

The Guard dashboard is a high-speed, simplified, utilitarian interface optimized for rapid data entry and visual verification on handheld mobile devices or tablets at the society gate.

The Resident dashboard adapts dynamically based on sub-role (Owner-Resident, Non-Resident Owner, or Tenant), showing Universal Resident features to all, plus specialized Landlord or Tenant sections where applicable.

Tapping a notification (Notification Hub, on Resident and Guard) deep-links directly to the relevant module screen.

4. Authentication & Onboarding Flow

Login: User authenticates (POST /auth/login). After login, every user is asked to select a role (POST /auth/select-role) — Admin/Secretary, Resident, or Guard.

Admin/Secretary (new):

Opens the expiring activation invitation issued by the Platform Super Admin.

Verifies identity and sets credentials; no plaintext temporary password is used.

The backend creates/links the approved Admin membership and activates the provisioned society atomically.

Signs in through the tenant login flow, selects the assigned Admin membership, and lands on the Admin Dashboard.

Resident:

Selects Resident role.

Prompted for society selection, flat number, and occupancy status (Owner vs. Tenant).

Registration creates a pending resident request that must reference a valid invitation or a verified flat assignment within the selected society.

No mandatory legal document uploads (e.g., Lease Agreements, Police Verification Certificates) are required at this step.

Request remains restricted (no dashboard access) until Admin verifies identity, ownership/tenancy linkage, and flat assignment — approval depends on cross-checking self-entered data against existing society records, duplicate-flat prevention, and audit logging.

On Admin approval, the resident enters their sub-role-specific dashboard (Owner-Resident, Landlord, or Tenant-Resident, per the occupancy status/tenancy linkage established).

On rejection, the resident does not gain dashboard access (rejected requests remain visible in Admin's history).

Guard:

Selects Guard role.

Prompted for society selection and assignment gate.

Guard request must reference a verified gate assignment within the selected society.

Requires Admin approval before the Guard dashboard activates.

On approval, Guard lands on the Guard Dashboard scoped to their assigned gate.

Tenant-specific onboarding (Digital Rental Onboarding): A dedicated workflow during setup where the Tenant inputs basic tenancy details and links their profile to the Landlord's account for rapid verification and immediate access — without legal document uploading hurdles.

Landlord-side linkage: Non-Resident Owner (Landlord) links a registered Tenant to their flat via the Tenant Governance Dashboard (approve/link tenant data), completing the tenant's onboarding chain.

5. Role-wise User Flow

5.1 Admin

Platform invitation activation → Login → Select assigned Admin membership → Admin Dashboard.

From the Admin Dashboard, single-tap primary action buttons lead into each module:

User & Tenancy Approval Engine: View pending resident/guard join requests → review identity/ownership-tenancy/flat-assignment verification → Approve or Reject → (on approve) resident/guard gains dashboard access.

Financial & Accounting Ledger: Ledger editors create/submit income or expense entries with receipt/invoice attachments; bank-account administrators separately manage account linkage/authorization; maker-checker approval applies to financial changes → residents auto-notified on new expense entries.

Complaint & Ticket Management: View Kanban-style/categorized complaint feed → update status (New, In-Progress, Resolved) → assign internal staff (plumbers, electricians) → add resolution notes.

Notice Board & Polling Booth: Create notice or poll with attachments → track resident view counts and poll results in real time → push notification sent to residents.

Community Communication Hub: Society Square (open chat, read/post) and Official Broadcast (Admin-only posting) channels.

Gate Activity Monitor: View real-time chronological feed of gate events; broader activity reports than Guard's gate-scoped view; searches/exports/access are audited; logs auto-delete after 90 days.

Billing & Invoice Generator: Generate maintenance bills for the whole society, specific wings, or individual flats; supports bill splitting/routing (utility bills → Tenants, repair funds → Landlords).

Emergency & SOS Administration: Manage localized emergency directory; receive real-time alerts on resident SOS triggers.

Payment Edit & Audit Trail: Correct payment ledger discrepancies via fixed transitions (Pending → Paid, Paid → Corrected, Corrected → Paid); each edit produces a timestamped, reasoned audit record; corrected receipt marked Deprecated, replacement receipt issued.

Move-In / Move-Out (NOC) Management: Review shifting-resident Gate Pass requests → confirm pending dues are cleared → approve/reject, issuing a digital NOC.

Amenity Rental Manager: Create bookable assets (Clubhouse, Guest Rooms, Party Lawn, Tennis Courts) → define rates, deposits, usage rules.

Admin can also review broader gate-activity and Landlord-side reports beyond Guard's own scoped view.

5.2 Resident

Universal path (all sub-roles), after login/approval:

Lands on Notification Hub / Resident Dashboard.

Tapping a notification deep-links to the relevant module (maintenance alert, visitor arrival, notice, payment reminder).

Payment Portal & Receipt Archive: View pending maintenance/water bills → pay via UPI/Cards/NetBanking → download or share receipt via WhatsApp/email.

Household & Vehicle Directory: Manage family member/domestic help profiles; register vehicle numbers.

Emergency Directory & SOS Trigger: One-tap SOS button → alarms Guard dashboard + alerts Admin + notifies emergency family contacts; direct-dial local emergency services.

Dues & Ledger History: View Pending Dues / Completed Dues tabs; download historical statements.

Helpdesk & Complaint Logging: Raise a ticket (with photo attachments) for flat-specific or common-area issues → track status.

Real-Time Visitor Verification: Popup appears when a guest/delivery arrives at the gate → Accept or Reject → decision transmitted instantly to the guard's device.

Pre-Approved Guest QR Generator: Fill visitor/cab/service-personnel details + date/time window → generate shareable, time-bound QR → share via WhatsApp/SMS.

Owner-Resident additional path:

Full access to Visitor Log, QR Gate Pass generation for own flat, Maintenance Payments, Move-In/Move-Out Gate Pass (request), Community Chat, AGM Voting (binding), Opinion Polls, Amenity Rentals, Local Emergency Directory & SOS.

Non-Resident Owner (Landlord) additional path:

Tenant Governance Dashboard: Link a registered Tenant to a flat → view tenant contact info/lease duration → unlink/terminate lease (stateful transition: effective date, explicit approval, authenticated action log, history preserved).

Remote Property Tax & NOC Vault: Securely store property deeds, share certificates, tax receipts → remote NOC approvals / Move-Out Gate Pass co-signing require explicit authenticated approval; all downloads/vault accesses audited.

Landlord's Community Chat access is read-only/broadcast-only; not eligible for Amenity Rentals or Local Emergency Directory & SOS; can approve tenant move-out on the Move-In/Move-Out Gate Pass flow; can pay or track tenant maintenance payments.

Tenant-Resident additional path:

Digital Rental Onboarding: Input basic tenancy details → link profile to Landlord's account → rapid verification, no legal documents.

Move-In / Move-Out Gate Pass Request: Specify date, moving company, vehicle number → submit for Admin/Landlord approval → on approval, QR code generated for the moving truck.

Tenant is not eligible for AGM Voting (binding) but can participate in non-binding Opinion Polls; QR Gate Pass generation and Maintenance Payments are subject to landlord/Admin approval or routing.

5.3 Security (Guard)

Login → Select Role (Guard) → Society + Gate selection → pending Admin approval → Guard Dashboard (on approval).

Security Notification Center: Real-time feed of resident approvals, SOS alerts, admin security directives.

Visitor Entry Logging: Fill guest/delivery/cab form (Name, Purpose, Vehicle Number, Target Flat) → submit → triggers resident approval popup → status updates to Approved/Green or Denied/Red on resident response.

Daily Gate Activity Log: Searchable, chronological directory of the day's entries/exits, scoped to the guard's assigned gate and current operational window; logs retained 90 days then deleted; searches/exports/access audited.

Universal QR Access Scanner: Scan a resident-generated Pre-Approved Guest QR code or an Amenity Booking pass → instant timestamp validation → entry logged.

Move-In / Move-Out Truck Scanner: Scan the tenant/owner's Move-In/Out Gate Pass QR → screen indicates whether Admin NOC is Approved → allow/deny shifting vehicle accordingly.

Two-Way SOS Alert System: Receive visual/audible alarm on resident-triggered SOS; can also manually broadcast a campus-wide or block-specific emergency alarm to all resident dashboards.

Emergency Services Manual: Quick-access directory of local police, fire, ambulance, society admin contacts for offline escalation.

6. Module-wise Screen Navigation

Module

Admin

Owner-Resident

Landlord

Tenant-Resident

Guard

Onboarding/Approval

User & Tenancy Approval Engine screen

Resident join-request screen

Resident join-request screen

Resident join-request + Digital Rental Onboarding screen

Guard join-request screen

Financial Ledger

Ledger entry list/create/edit screen

—

—

—

—

Complaints

Kanban/status feed screen

Raise/View complaint screen

Raise/View complaint screen

Raise/View complaint screen

—

Notices & Polls

Create notice/poll screen, analytics view

Notice feed, vote screen

Notice feed, vote screen (AGM binding + opinion polls)

Notice feed, vote screen (opinion polls only)

—

Chat

Society Square + Official Broadcast (post)

Society Square (R/W)

Society Square (read-only/broadcast-only)

Society Square (R/W)

—

Gate Activity Monitor

Broader activity report screen

Own visitor events screen

Own property visitor events screen

Own flat visitor events screen

Assigned-gate activity log screen

Billing & Invoices

Generate/list invoice screen

Dues screen

Dues/tracking screen

Dues screen (if routed)

—

Emergency & SOS

SOS admin/directory screen

SOS trigger + directory screen

— (not eligible)

SOS trigger + directory screen

SOS alert screen, broadcast screen, directory screen

Payment Edit & Audit

Payment correction screen

—

—

—

—

Move-In/Move-Out (NOC)

Review/approve gate-pass screen

Request gate-pass screen

Approve tenant move-out screen

Request gate-pass screen

Truck scanner screen

Amenity Rental

Create amenity screen

Book amenity screen

— (not eligible)

Book amenity screen

—

Tenant Governance

—

—

Link/unlink tenant screen

—

—

NOC Vault

—

—

Upload/view vault documents screen

—

—

Payments Portal

—

Pay bill / receipt screen

Pay/track tenant payment screen

Pay bill screen (if routed)

—

Household & Vehicle

—

Family/vehicle directory screen

—

Family/vehicle directory screen

Vehicle plate lookup (within visitor logging)

Guest Management

—

Real-time visitor popup, Pre-approved QR generator

Visitor events view (own property)

Real-time visitor popup, Pre-approved QR generator

Visitor entry logging, QR scanner screen

Notification Hub

Notification list screen

Notification list screen

Notification list screen

Notification list screen

Notification list screen

7. Screen-to-Screen Navigation Flow

Admin: Platform invitation activation → Login → Select assigned Admin membership → Admin Dashboard → [User & Tenancy Approval Engine | Financial Ledger | Complaints | Notice Board | Community Hub | Gate Activity Monitor | Billing & Invoices | Emergency & SOS Admin | Payment Edit & Audit Trail | Move-In/Move-Out Management | Amenity Rental Manager] → module detail/list screen → item detail screen (e.g., ledger entry detail, complaint detail with status history, notice/poll detail with results).

Owner-Resident: Login → Select Role (Resident) → Society/Flat/Occupancy selection → Pending (awaiting Admin approval) → Resident Dashboard → [Notification Hub | Payment Portal | Household & Vehicle Directory | Emergency & SOS | Dues & Ledger History | Helpdesk & Complaints | Real-Time Visitor Popup | Pre-Approved Guest QR Generator | Community Chat | Notice/Poll feed | Amenity Rental booking | Move-In/Move-Out Gate Pass request].

Landlord (Non-Resident Owner): Login → Select Role (Resident, Owner) → Pending → Landlord Dashboard → [Universal Resident features] + [Tenant Governance Dashboard → tenant link/unlink screen] + [Remote Property Tax & NOC Vault → upload/list/approve screens] + [Move-In/Move-Out tenant-move-out approval screen].

Tenant-Resident: Login → Select Role (Resident, Tenant) → Digital Rental Onboarding (basic tenancy details, link to landlord) → Pending (Admin/Landlord verification) → Tenant Dashboard → [Universal Resident features] + [Move-In/Move-Out Gate Pass Request screen → QR generated on approval].

Guard: Login → Select Role (Guard) → Society/Gate selection → Pending (Admin approval) → Guard Dashboard → [Security Notification Center | Visitor Entry Logging → resident-approval popup trigger | Daily Gate Activity Log | Universal QR Access Scanner | Move-In/Move-Out Truck Scanner | Two-Way SOS (receive + broadcast) | Emergency Services Manual].

Cross-role transition: Guard's Visitor Entry Logging screen → triggers a real-time popup on the target resident's Real-Time Visitor Verification screen → resident's Accept/Reject decision transmits back to the Guard's device in real time.

8. User Interaction Flow

Real-Time Visitor Verification popup (Resident): Interactive popup appears on guest/delivery arrival → one-tap Accept or Reject → decision instantly transmitted to guard's device.

Guard Visitor Entry Logging: Guard fills a simplified form (Name, Purpose, Vehicle Number, Target Flat) → submits → status updates to Approved/Green or Denied/Red based on resident's response.

Pre-Approved Guest QR Generator: Resident sets guest/cab/service-personnel details plus a valid date/time window → app generates a shareable, time-bound QR → shared via WhatsApp/SMS → guest presents QR at gate → Guard scans via Universal QR Access Scanner → timestamp validated → entry logged without a phone call.

Universal QR Access Scanner (Guard): Also reads Amenity Booking passes, validating timestamp and logging entry.

Move-In/Move-Out Truck Scanner (Guard): Scans the tenant/owner's Gate Pass QR → screen clearly indicates whether Admin NOC is Approved.

Two-Way SOS: Resident's one-tap SOS button sounds an alarm on the Guard dashboard, alerts Admin, and notifies emergency family contacts, with direct phone dialing to local emergency services; Guard can also manually broadcast a campus-wide or block-specific emergency alarm to all resident dashboards.

Notification tap: Tapping any notification deep-links directly to its relevant module screen (Admin, Resident, Guard).

9. Forms & Submission Flow

Form

Filled By

Key Fields

Submission Result

Society Creation

Platform Super Admin

Address, layout type, Blocks/Buildings, optional Wings, Units, founding Admin identity

Transactionally provisions the society and sends a one-time founding-Admin activation invitation

Resident Join Request

Resident

Society selection, flat number, occupancy status (Owner/Tenant)

Pending resident request; requires Admin verification before dashboard access

Guard Join Request

Guard

Society selection, assignment gate

Pending guard request; requires Admin approval before dashboard access

Digital Rental Onboarding

Tenant-Resident

Basic tenancy details

Profile linked to Landlord's account for rapid verification

Ledger Entry

Admin (ledger editor)

Type (income/expense), description, receipt/invoice attachment

Entry submitted; residents auto-notified

Complaint

Resident

Issue description, photo attachments

Complaint raised with status tracking

Notice / Poll

Admin

Title, description, attachments, poll options (if poll)

Published to resident feed; push notification sent

Guest Pre-Registration

Resident

Guest/cab/service-personnel details, valid date/time window

Time-bound, shareable QR code generated

Visitor Entry Log

Guard

Name, Purpose, Vehicle Number, Target Flat

Triggers resident approval popup

Amenity Booking

Owner-Resident, Tenant-Resident

Amenity, booking slot

Booking created per amenity's rules/rates

Move-In/Move-Out Gate Pass Request

Owner-Resident, Tenant-Resident

Date, moving company details, vehicle number

Sent for Admin/Landlord approval; QR generated once approved

Payment Correction

Admin

Correction reason (mandatory), new status

Immutable audit record created; deprecated + replacement receipt generated

Tenant Link

Landlord

Tenant data (approve/link)

Tenant profile linked to flat

Tenant Unlink / Lease Termination

Landlord

Effective date

Stateful transition; historical linkage record preserved

NOC Vault Document Upload

Landlord

Property deed / share certificate / tax receipt

Securely stored; access/downloads audited

Amenity Creation

Admin

Asset name, hourly/daily rate, cleaning deposit, usage rules

Bookable amenity created

10. Approval & Verification Flow

Resident onboarding approval: Resident submits join request (with valid invitation or verified flat assignment) → Admin cross-checks self-entered data against existing society records, checks for duplicate-flat, logs the action → Admin Approves or Rejects → on Approve, dashboard access is granted (role-separation between Admin, Resident, Guard is preserved); no legal document upload is required at any point in this flow.

Guard onboarding approval: Guard submits request referencing a verified gate assignment → Admin approval required before the Guard dashboard activates.

User & Tenancy Approval Engine (Admin): Accept, reject, or invite new homeowners and tenants; approvals depend on identity verification, ownership/tenancy validation, duplicate-flat prevention, and audit logging rather than self-entered data alone; pending applicants remain restricted until verification completes.

Financial change approval (maker-checker): Ledger editors submit entries; bank-account administrators separately manage account linkage/authorization; maker-checker approval applies to financial changes, with every edit/correction producing an immutable, versioned audit record.

Payment correction approval: Admin-only, role-based; allowed transitions are Pending → Paid, Paid → Corrected, Corrected → Paid; a mandatory correction reason is captured with each edit.

Move-In/Move-Out NOC approval: Resident/Tenant submits a Gate Pass request → Admin (or Landlord, for tenant move-out) reviews → pending maintenance dues must be cleared → Admin issues digital NOC/approves → QR code generated for the moving truck → Guard verifies NOC-Approved status at the gate via the Truck Scanner.

Tenant unlink/lease termination approval: Landlord initiates → requires an effective date, explicit landlord approval, and authenticated action logging → historical tenant linkage record is preserved (not deleted).

Remote NOC Vault approval: Landlord's remote NOC approvals and Move-Out Gate Pass co-signing require explicit authenticated approval; vault access boundaries are enforced; downloads/accesses are audited.

11. Payment Flow

Resident views pending maintenance or water bills in the Payment Portal.

Resident pays digitally via UPI/Cards/NetBanking.

On successful payment, resident instantly downloads or shares the official payment receipt via WhatsApp or email.

Dues & Ledger History updates — bill moves from Pending Dues to Completed Dues, with the historical statement downloadable.

Admin correction path: If a discrepancy exists, Admin corrects the payment via the fixed transition set (Pending → Paid, Paid → Corrected, Corrected → Paid); the original transaction log remains immutable; the corrected amount automatically syncs the resident's receipt, pending dues, and completed dues tables; the prior receipt is marked Deprecated and a new replacement receipt is generated and emailed/WhatsApped to the resident.

Landlord path: Landlord can pay on behalf of, or track, tenant payments; Tenant's payments may be routed through the landlord depending on billing routing rules (e.g., utility bills to Tenants, major repair funds to Landlords).

Billing generation (Admin): Admin generates automated or ad-hoc maintenance bills for the entire society, specific wings, or individual flats, with bill splitting and routing.

12. Complaint Flow

Resident raises a complaint via Helpdesk & Complaint Logging, with photo attachments, for a flat-specific issue or common-area grievance.

Complaint appears on Admin's Kanban-style or categorized feed of all resident complaints.

Admin updates status: New → In-Progress → Resolved.

Admin assigns internal staff (plumbers, electricians) and adds resolution notes.

Resident tracks the complaint's status through to resolution.

13. Visitor Management Flow

Guard-initiated (walk-in guest):

Guard logs a walk-in guest, delivery agent, or cab via Visitor Entry Logging (Name, Purpose, Vehicle Number, Target Flat).

System automatically triggers an approval prompt (Real-Time Visitor Verification popup) on the target resident's device.

Resident taps Accept or Reject.

Decision instantly transmits to the guard's device; entry status updates to Approved/Green or Denied/Red.

Resident-initiated (pre-registered guest):

Resident fills the Pre-Approved Guest QR Generator form: guest/cab/service-personnel details plus a valid date and time window.

App generates a shareable, time-bound QR code, sent via WhatsApp/SMS to the guest.

Guest presents the QR at the gate.

Guard scans it via the Universal QR Access Scanner; the app validates the timestamp and logs the entry without requiring a phone call.

Move-In/Move-Out truck flow:

Owner-Resident or Tenant-Resident submits a Move-In/Move-Out Gate Pass request (date, moving company, vehicle number).

Admin (or Landlord, for tenant move-out) approves after confirming pending maintenance dues are cleared, issuing a digital NOC.

QR code generated for the moving truck.

Guard scans the QR via the Move-In/Move-Out Truck Scanner; screen indicates whether Admin NOC is Approved, preventing unauthorized shifting or property damage.

Gate activity visibility: All of the above events populate the Gate Activity Monitor/Daily Gate Activity Log — Guard's view is scoped to their assigned gate and current operational window; Admin and Landlord may view broader activity reports; all logs are retained for 90 days and then deleted, with searches, exports, and access audited.

14. Notification Flow

Notification Hub (Resident, Guard): Centralized feed for maintenance alerts, visitor arrivals, notices, and payment reminders; tapping a notification deep-links to the relevant module.

New financial ledger entry: Residents are automatically notified with the entry's description.

New notice/poll: Push notification automatically triggers to resident devices on creation.

Guest arrival / guard-initiated request: Real-time popup notification sent to the target resident.

Resident's accept/reject decision: Guard notified immediately, in either direction.

Payment correction: Resident notified (in-app + email) of the correction; replacement receipt shared via email/WhatsApp.

SOS trigger (resident): Alarm sounds on Guard dashboard; Admin alerted; emergency family contacts notified.

SOS broadcast (guard): Campus-wide or block-specific emergency alarm sent to all resident dashboards.

Security Notification Center (Guard): Real-time feed of resident approvals, SOS alerts, and admin security directives.

15. Error & Empty States

All API errors follow a uniform JSON error shape ({ error: { code, message } }); internal error details/stack traces are never shown to the user in production.

A guest QR scanned after its expiry fails validation at the gate (Universal QR Access Scanner / Move-In/Move-Out Truck Scanner).

A failed guest-approval request shows an inline error with a timestamp; the resident can retry or dismiss and will receive the notification later.

Duplicate-click submissions on the guest-approval popup are prevented — buttons disable on first click and are not re-submittable until a response or error is returned.

16. Complete End-to-End User Journey

Admin: Activate Platform Super Admin invitation → Login → Select assigned Admin membership → Admin Dashboard → Approve pending Resident/Guard requests → Manage Financial Ledger, Complaints, Notices/Polls, Community Hub, Gate Activity Monitor, Billing & Invoices, Emergency & SOS, Payment Corrections, Move-In/Move-Out NOC approvals, Amenity Rental setup.

Owner-Resident: Login → Select Role (Resident, Owner) → Await Admin approval → Dashboard → Pay bills via Payment Portal → Manage Household & Vehicle Directory → Approve/reject visitor popups → Pre-register guests → Vote in AGM/polls → Book amenities → Chat in Society Square → Request Move-In/Move-Out Gate Pass when shifting → Trigger SOS if needed.

Landlord (Non-Resident Owner): Login → Select Role (Resident, Owner) → Await Admin approval → Dashboard → Link/manage Tenant via Tenant Governance Dashboard → Store documents in NOC Vault → Track/pay tenant maintenance payments → Approve tenant move-out gate passes → Participate read-only in Society Square, vote in AGM/polls.

Tenant-Resident: Login → Select Role (Resident, Tenant) → Digital Rental Onboarding (link to Landlord) → Await Admin/Landlord verification → Dashboard → Pay routed bills → Manage household/vehicle details → Respond to visitor popups → Pre-register guests → Vote in non-binding polls → Book amenities → Request Move-In/Move-Out Gate Pass when moving out, generating a truck QR on approval.

Guard: Login → Select Role (Guard) → Society/Gate selection → Await Admin approval → Dashboard → Log walk-in visitors (triggers resident approval popup) → Scan Pre-Approved Guest QR / Amenity Booking passes → Scan Move-In/Move-Out Truck passes (checks NOC-Approved status) → View assigned-gate Daily Activity Log → Respond to SOS alerts / broadcast emergency alarms → Reference Emergency Services Manual.

17. Navigation Summary

Three top-level role entry points after login: Admin, Resident (sub-routed to Owner-Resident / Landlord / Tenant-Resident), and Guard.

Onboarding for Resident and Guard is gated behind Admin approval; Resident onboarding additionally requires identity/ownership-tenancy/flat-assignment verification and duplicate-flat prevention, with no mandatory legal-document uploads.

Admin Dashboard fans out into eleven core modules, each reached via a single-tap primary action button: User & Tenancy Approval Engine, Financial & Accounting Ledger, Complaint & Ticket Management, Notice Board & Polling Booth, Community Communication Hub, Gate Activity Monitor, Billing & Invoice Generator, Emergency & SOS Administration, Payment Edit & Audit Trail, Move-In/Move-Out (NOC) Management, and Amenity Rental Manager.

Resident Dashboard shows eight Universal features to every sub-role, plus two Landlord-specialized features (Tenant Governance Dashboard, Remote Property Tax & NOC Vault) and two Tenant-specialized features (Digital Rental Onboarding, Move-In/Move-Out Gate Pass Request); several Universal/Admin-defined features (AGM voting, Amenity Rentals, SOS/Emergency Directory, Community Chat write-access) are gated per sub-role by the Resident Sub-Role Dashboard Matrix.

Guard Dashboard fans out into seven modules: Security Notification Center, Visitor Entry Logging, Daily Gate Activity Log, Universal QR Access Scanner, Move-In/Move-Out Truck Scanner, Two-Way SOS Alert System, and Emergency Services Manual.

Cross-role real-time transitions exist between Guard's Visitor Entry Logging and Resident's Real-Time Visitor Verification popup, and between Resident's SOS Trigger / Guard's SOS Broadcast and the receiving role's dashboard.

Notifications are the primary cross-cutting navigation shortcut across all three dashboards, deep-linking directly into the relevant module screen.
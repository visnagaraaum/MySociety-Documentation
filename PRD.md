Here is the updated Product Requirement Document (PRD). All mandatory legal document uploads (like Lease Agreements and Police Verification Certificates) have been removed from the approval workflow to ensure faster, frictionless onboarding for tenants and landlords, while still maintaining proper role separation.

Product Requirement Document (PRD): [App Name]

Approved Product Amendment — MySociety Platform Super Admin (2026-08-14)

This amendment is approved source-of-truth and supersedes any wording that allows a normal Society Admin to create a new society or implies that MySociety platform staff are ordinary society members. The Platform Super Admin capability is approved for product/document design but remains not implemented until its backend migration, APIs, security tests, and separate web panel pass their release gates.

Product ownership and role hierarchy

Platform Super Admin represents the internal MySociety company/team and operates across societies.

Society Admin, Resident, and Guard remain tenant roles inside one society. Their existing admin | resident | guard role enum is unchanged.

Platform Super Admin is not stored as a society_members.role and does not select a society membership to authenticate.

A Society Admin can operate only within their assigned society. Platform Super Admin can view approved operational records across all societies through separate platform APIs.

Society provisioning and handover

Only an authorized Platform Super Admin can create a society.

The creation flow captures the society address, ROW_HOUSE | BUILDING | MIXED layout, normalized Blocks/Wings/Units, and the founding Society Admin's verified phone/contact details.

Society creation, normalized structure creation, and founding-Admin invitation creation form one authoritative transaction. A partial society/structure/admin handover must not remain after failure.

The founding Admin receives a one-time, expiring activation invitation. The system never sends or stores a plaintext temporary password.

After the founding Admin completes activation, the Society Admin can invite, approve, reject, and manage Residents and Guards within that society using the existing tenant workflows.

Creating, replacing, deactivating, or adding a Society Admin remains a Platform Super Admin responsibility. A Society Admin cannot grant the Society Admin role to another user.

Platform Super Admin panel capabilities

Platform dashboard with counts/status for all societies and platform operations.

Create, list, inspect, suspend, reactivate, and archive societies.

Assign, replace, or deactivate a Society Admin.

Read cross-society operational records: society profile/structure; member identity, role, and status; invoices, dues, payment status, and financial/audit history; notices and poll results; complaints; amenities; tenancy and move-pass records; guest/gate activity; and delivery/job status where exposed by the backend.

Manage MySociety platform staff according to platform roles and review immutable platform audit logs.

Platform Super Admin prohibitions

Platform Super Admin does not perform a Society Admin, Resident, or Guard's daily workflow. The panel must not allow Platform Super Admin to:

invite or approve ordinary Residents/Guards after the society handover;

create/edit society notices or polls, cast/alter votes, change complaints, create ledger entries or invoices, manually mark payments paid, approve guests, scan QR passes, create gate entry/exit records, approve amenity/move-pass requests, or trigger/close SOS incidents;

impersonate a Society Admin, Resident, or Guard or silently use their identity;

view plaintext passwords, password hashes, OTPs, JWTs, refresh tokens, raw QR tokens, cookies, provider secrets, payment credentials, or storage keys;

hard-delete societies or immutable financial, payment, safety, gate, or audit records;

read private chat content or export sensitive personal data by default. Any future exceptional support/legal access requires a separate approved, time-bound, reason-bound, audited workflow and is not part of this amendment.

Cross-society access is read-only except for explicit platform-owned actions: society provisioning/lifecycle, Society Admin assignment, platform staff management, and platform configuration. Every platform action is attributable and audit-logged.

Approved Product Amendment — Row Houses, Buildings, and Mixed Societies (2026-07-26)

This section is approved source-of-truth and supersedes any older wording that models every residence only as a flat number or keeps the complete physical structure only in societies.structure_config.

A society must support ROW_HOUSE, BUILDING, or MIXED layout types.

A ROW_HOUSE society contains independently addressable houses. A row house does not require a block or wing.

A BUILDING society contains one or more buildings/towers/blocks, optional wings, and flats.

A MIXED society can contain both row houses and building flats.

Every residence is a required Unit. A Unit is either row_house or flat.

Blocks/buildings and wings are optional structural parents; Units are mandatory business entities.

The display identifier remains user-friendly, such as House-12, A-101, or B-West-204, but residents and backend workflows reference the Unit by immutable unitId.

Platform Super Admin society provisioning must create the structure before resident approval. The setup flow is: Society → optional Blocks/Buildings → optional Wings → Units → founding-Admin invitation → first approved Admin membership on activation.

Resident onboarding must select an existing Unit; manually entering an unverified flat/house string must not create access.

Maintenance, payments, resident/owner/tenant association, vehicles, rentals, complaints, notices scoped to a location, SOS targeting, and reports must use the same Unit identity.

Duplicate Unit identifiers inside one society are rejected, while different societies may reuse the same identifier.

Existing login, JWT/session, roles, tenant isolation, notification, queue, and realtime requirements are unchanged.

Terminology rule: older generic references to “flat” or “flat number” mean Unit unless a building flat is specifically intended.

1. Overview

The app is designed to digitize society management, bridging the gap between traditional paper-based methods and modern, automated workflows.

Target Audience: Residential societies currently relying on traditional, manual methods for managing daily operations, specifically tailored to the legal, cultural, and operational environment of Indian housing societies.

Core Languages: English, Hindi, and Gujarati.



2. Problem Statement

Traditional society management relies on physical coordination between secretaries, residents, guards, and external vendors. This causes significant operational friction:

Admins and residents waste time tracking each other down for approvals, maintenance dues, and daily complaints.

Uncoordinated tenant onboarding leads to poor visibility over who is residing in rented premises, causing confusion at the security gate.

Move-in and move-out days create gate congestion and security risks without standardized digital gate passes.

Lack of transparency in financial ledger accounting, maintenance bill tracking, and shared amenity bookings.

3. Key Users & Role Hierarchy

The platform operates on three primary user archetypes, with specialized sub-routing for residents to maintain UI simplicity:

Secretary / Admin (Society Management Committee)

Resident

Owner-Resident: Property owner residing in the society.

Non-Resident Owner (Landlord): Property owner residing elsewhere; focused on property oversight, financials, and tenant governance.

Tenant-Resident: Active resident renting the property; focused on daily operational amenities and gate security.

Security Guard (Gate & Patrol Staff)



4. Resident Sub-Role Dashboard Matrix

To keep the application minimal, clutter-free, and easy for senior citizens to navigate, features are cleanly divided among the resident sub-roles. Permissions below are server-enforced authorization rules rather than UI-only labels.

Capability

Owner-Resident (Lives in Society)

Non-Resident Owner (Landlord)

Tenant-Resident (Rents the Flat)

Visitor Log Visibility

Allowed for owned flat and society visitor events

Allowed for owned property visitor events

Allowed for own flat visitor events

QR Gate Pass Generation

Allowed for own flat visitors

Allowed when landlord-authorized for owned property

Allowed for own flat visitors subject to landlord/Admin approval

Society Maintenance Payments

Allowed

Allowed (can pay or track tenant payments)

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

5. Must-Have Functional Requirements

General UI/UX & Onboarding Guidelines

Senior-Citizen Friendly: High-contrast typography, large iconography, clear button affordances, and zero nested menus.

Minimal & Functional: Clean design language prioritizing immediate action over aesthetic clutter.

Dynamic Role Routing: Upon initial login, users select their role:

Admin/Secretary: Activates a Platform Super Admin-issued invitation, then enters the assigned society's Admin dashboard. A Society Admin cannot create another society.

Resident: Prompts for society selection, flat number, and occupancy status (Owner vs. Tenant). The registration creates a pending resident request that must reference a valid invitation or a verified flat assignment within the selected society. Requests are not granted access until Admin verifies identity, ownership/tenancy linkage, and flat assignment, and approval depends on cross-checking self-entered data against existing society records, duplicate-flat prevention, and audit logging.

Guard: Prompts for society selection and assignment gate. Guard requests must reference a verified gate assignment within the selected society and require Admin approval before activating the dashboard.





A. Secretary / Admin Dashboard & Features

A centralized command dashboard where every core management module is accessible via a dedicated, single-tap primary action button.

I. User & Tenancy Approval Engine: Accept, reject, or invite new homeowners and tenants. Access approvals depend on alternate verification controls—identity verification, ownership/tenancy validation, duplicate-flat prevention, and audit logging—instead of relying solely on self-entered role, flat, or tenancy data. Pending applicants remain restricted until verification completes, while role separation is preserved between Admin, Resident, and Guard workflows.

II. Financial & Accounting Ledger: Separate ledger-entry management from bank-account administration. Ledger editors may create and submit income/expense entries with receipt/invoice attachments, while bank-account administrators manage account linkage and authorization settings. Define least-privilege roles and maker-checker approval for financial changes; every edit and correction must produce an immutable audit history and maintain versioned correction records. Automated push notifications are still sent to residents when new general expenses are logged.

III. Complaint & Ticket Management: A Kanban-style or categorized feed of all resident complaints. Admins can update statuses (New, In-Progress, Resolved), assign internal staff (plumbers, electricians), and add resolution notes.

IV. Notice Board & Polling Booth: Create digital circulars, notices, and opinion/voting polls with document attachments (PDFs, images). Includes analytics to track resident view counts and poll results in real-time. Automatically triggers push notifications to resident devices.

V. Community Communication Hub: Two distinct communication channels:

Society Square: Open community chat for all approved residents.

Official Broadcast: One-way announcement channel where only Admins can post, ensuring critical updates are not lost in chat chatter.



VI. Gate Activity Monitor: Real-time chronological feed of all gate events (guest entries/exits, cab arrivals, delivery personnel, and service staff). Guard access is limited to the assigned gate and current operational window only. Administrators and landlords may view broader activity reports, while access rules enforce least privilege. Gate logs are retained for 90 days and deleted afterward; all searches, exports, and access to logs are audited.

VII. Billing & Invoice Generator: Generate automated or ad-hoc maintenance bills for the entire society, specific wings, or individual flats. Supports bill splitting and routing (e.g., routing utility bills to Tenants and major repair funds to Landlords).

VIII. Emergency & SOS Administration: Manage the society’s localized emergency directory (nearest hospitals, police stations, fire stations, and local pharmacies) and receive real-time alerts when a resident triggers an SOS.

IX. Payment Edit & Audit Trail (Strict Role-Based Authorization): Admins can correct payment ledger discrepancies.

Allowed transitions: Pending → Paid, Paid → Corrected, Corrected → Paid.

Data Integrity: Original transaction logs are immutable. All edits generate a timestamped audit record capturing the actor, timestamp, and mandatory correction reason without overwriting original entries.

Synchronization: Corrected amounts automatically update the user's digital receipt, pending dues, and completed dues tables. The prior receipt is marked Deprecated, and a new replacement receipt is generated and emailed/WhatsApped to the resident.



X. Move-In / Move-Out (NOC) Management: Review and approve digital "Gate Passes" requested by shifting residents. Ensures no tenant or owner can move large furniture out of the premises without clearing pending maintenance dues and obtaining a digital No Objection Certificate (NOC).

XI. Amenity Rental Manager: Create bookable society assets (Clubhouse, Guest Rooms, Party Lawn, Tennis Courts). Define hourly/daily rental rates, cleaning deposits, and usage rules.

B. Resident Dashboard & Features

The resident interface adapts dynamically based on whether the user is an Owner-Resident, a Non-Resident Owner, or a Tenant.

Universal Resident Features (Available to all residents living on campus):

I. Notification Hub: Centralized feed for maintenance alerts, visitor arrivals, notices, and payment reminders. Tapping a notification deep-links directly to the relevant module.

II. Payment Portal & Receipt Archive: View pending maintenance or water bills, pay digitally via UPI/Cards/NetBanking, and instantly download or share official payment receipts via WhatsApp or email.

III. Household & Vehicle Directory: Manage profiles for residing family members, live-in domestic help, and register vehicle numbers (for parking sticker verification and guard reference).

IV. Emergency Directory & SOS Trigger: One-tap SOS panic button that simultaneously sounds an alarm on the Guard dashboard, alerts the Admin, and notifies emergency family contacts. Direct phone dialing for local emergency services.

V. Dues & Ledger History: Clean, tabbed interface showing Pending Dues and Completed Dues with downloadable historical statements.

VI. Helpdesk & Complaint Logging: Raise private tracking tickets for flat-specific issues or common area grievances, complete with photo attachments and status tracking.

VII. Real-Time Visitor Verification: Interactive popup notifications when a guest or delivery person arrives at the gate. One-tap "Accept" or "Reject" buttons that instantly transmit the decision to the guard’s device.

VIII. Pre-Approved Guest QR Generator: Form to pre-register expected visitors, cabs, or service personnel by setting a valid date and time window. Generates a shareable, time-bound QR code (via WhatsApp/SMS) that allows guests seamless entry at the guard gate without calling the resident.

Specialized Landlord (Non-Resident Owner) Features:

X. Tenant Governance Dashboard: Link a registered Tenant to their flat. View tenant basic contact info and lease duration. Tenant unlinking and lease termination are stateful transitions with effective dates, explicit landlord approval, authenticated action logging, and preservation of historical tenant linkage records.

XI. Remote Property Tax & NOC Vault: Secure storage for property deeds, society share certificates, and tax receipts. Remote NOC approvals and Move-Out Gate Pass co-signing require explicit authenticated approval, preserve historical gate-pass records, and enforce vault access boundaries. All downloads and vault accesses are audited.

Specialized Tenant Features:

XII. Digital Rental Onboarding: Dedicated workflow during setup to input basic tenancy details and link their profile to the Landlord's account for rapid verification and immediate access without legal document uploading hurdles.

XIII. Move-In / Move-Out Gate Pass Request: Request a digital Gate Pass for packer-and-mover trucks by specifying the date, moving company details, and vehicle number. Once approved by Admin/Landlord, generates a QR code for the moving truck.

C. Guard / Security Dashboard & Features

A high-speed, simplified, utilitarian interface optimized for rapid data entry and visual verification on handheld mobile devices or tablets at the society gate.

I. Security Notification Center: Real-time feed of resident approvals, SOS alerts, and admin security directives.

II. Visitor Entry Logging: Simplified input form to log walk-in guests, delivery agents, or cabs (Name, Purpose, Vehicle Number, Target Flat). Automatically triggers an approval prompt on the target resident’s phone; updates to "Approved/Green" or "Denied/Red" based on resident response.

III. Daily Gate Activity Log: A searchable, chronological directory of everyone who entered and exited the society on a given day. Guard access is limited to the assigned gate and current operational window only; administrators and landlords may view broader activity summaries. Gate logs are retained for 90 days and deleted afterward; all searches, exports, and access events are recorded for audit purposes.

IV. Universal QR Access Scanner: In-built camera scanner to read resident-generated Pre-Approved Guest QR codes and Amenity Booking passes. Instantly validates the timestamp and logs the entry without requiring phone calls.

V. Move-In / Move-Out Truck Scanner: Dedicated scanner mode to verify shifting vehicles. Scans the tenant/owner's Move-In/Out Gate Pass QR; clearly indicates if the Admin NOC is Approved, preventing unauthorized shifting or property damage.

VI. Two-Way SOS Alert System: Visual and audible alarm when a resident triggers an SOS. Guards can also manually broadcast a campus-wide or block-specific emergency alarm (e.g., fire, security breach) to all resident dashboards.

VII. Emergency Services Manual: Quick-access directory of local police, fire, ambulance, and society admin contacts for immediate offline escalation.
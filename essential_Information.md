Login-and-Onboarding-Data-Specification.md

Approved Data Amendment — Platform Provisioning and Society Admin Handover (2026-08-14)

This amendment removes normal Society Admin self-service society creation. Only authenticated Platform Super Admin staff may submit society setup data. Platform staff use a separate web authentication flow with mandatory MFA and never select a society membership.

Platform authentication data

Login input: normalized platform login identifier and password.

MFA verification input: server-issued challenge identifier plus MFA verification value; raw MFA secrets/recovery codes are never returned.

Successful session output: platform staff id, platform role/status, short-lived Platform Access Token, and secure web refresh-session cookie according to the platform auth contract.

Platform tokens carry platform identity/role and token type/audience; they do not carry a tenant societyMemberId and are rejected by tenant APIs.

Platform society creation input

Existing society address, layoutType, Blocks, Wings, and Units fields remain authoritative.

foundingAdmin: verified phone/contact data required for a one-time activation invitation.

Client cannot provide lifecycle status, creator staff id, Admin membership status, token hash, activation timestamp, or audit fields; the server derives them.

The service creates society + normalized structure + founding-Admin invite transactionally and returns safe identifiers plus SETUP_PENDING. It never returns an invitation token to an unauthorized listing/detail caller.

Founding Society Admin activation

Receive one-time expiring invitation out of band.

Submit invitation token plus identity verification and password setup only when an account needs credentials.

Backend verifies unused/unexpired token hash and target society.

Backend creates/links users, creates approved society_members(role=admin, unit_id=NULL), consumes the invitation, activates the society, and records audit/history atomically.

Admin then uses the existing phone/password → Selection JWT → verified membership → Access/Refresh flow and can manage Residents/Guards.

Status responses

SETUP_PENDING: founding Admin not activated; tenant dashboard unavailable.

ACTIVE: normal tenant login/access allowed.

SUSPENDED: tenant access and new membership selection blocked; active tenant sessions revoked.

ARCHIVED: tenant access blocked and record retention preserved.

Society Admin cannot create another society or assign another Society Admin. Platform Super Admin cannot use the tenant membership flow to impersonate an Admin/Resident/Guard.

Approved Data Amendment — Structure and Unit Selection (2026-07-26)

This amendment replaces flat-only onboarding and the use of a free-text unit_identifier as the resident-to-property relationship.

Admin society setup input

layoutType: required enum ROW_HOUSE | BUILDING | MIXED.

blocks: optional array of buildings/towers/blocks. Each entry has an Admin-defined code and name.

wings: optional and always belongs to a valid block/building in the same society.

units: required non-empty array.

Each Unit contains unitType: row_house | flat and a human-readable unitIdentifier.

A row-house Unit has no required block/wing.

A flat Unit requires blockId or an onboarding-local block reference; wingId is optional.

structure_config may carry backward-compatible display/settings metadata but must not duplicate the normalized Unit inventory as authoritative data.

Resident onboarding input

The client first loads authorized society structure and lets the user select an existing Unit.

The request sends unitId; it does not send a manually trusted flat/house string.

The server verifies that the Unit exists, belongs to the selected society, and matches the current tenant scope before creating a pending request.

UI labels adapt by Unit type: House for row_house, Flat for flat, and Unit when the layout is mixed or generic.

Unchanged authentication contract

Phone/password login, membership selection, selection JWT, access JWT, web/mobile refresh-token handling, and the three primary roles remain unchanged.

1. Document Objective

This document provides a comprehensive specification of every user input field and data requirement requested from users during the initial authentication, post-login role selection, and role-specific onboarding workflows. This specification is strictly derived from the provided project documentation, ensuring that no unverified fields or assumptions are introduced into the frontend or backend integration boundaries.

2. Quick-Reference Data Summary

Workflow Stage

Role Scope

Requested User Details

Validation / Business Rule

Step 1: Login

All Users

Phone Number and Password

Server validates the stored password hash and issues a 5-minute Selection JWT

|
| Step 2: Role Select | All Users | Role Archetype Selection | Must be admin, resident, or guard<br> |
| Step 3: Onboarding | Admin / Secretary | Address, Layout, Default Language | Pincode must match ^[0-9]{6}$; Layout must be a JSON object

|
| Step 3: Onboarding | Resident | Society Name, Resident Name, Flat Number, Occupancy Status, Tenancy Details | No mandatory legal document uploads (e.g., Lease/Police verification)

|
| Step 3: Onboarding | Security Guard | Society Name, Assignment Gate | Must reference a verified gate assignment

|

3. Detailed Field Specifications

3.1 Initial Login Credentials (POST /auth/login)

When a user first accesses the platform, they must provide their primary authentication credentials before any role or society context is established:

Phone Number: This field is required and must be entered in an E.164-style format.

Password: Login is phone/password based. OTP-only authentication is not part of the locked backend flow.

Password Requirements (If Applicable): If password authentication is used, the user must provide a password meeting the API business rule: a minimum of 8 characters, at least 1 number, and at least 1 special character.

Note: The exact request body field names for the /auth/login endpoint are not specified in the provided documentation.



3.2 Post-Login Role Selection (POST /auth/select-role)

Immediately after logging in, every user is asked to select their primary role via dynamic role routing:

Role Selection: The user must choose one of three archetypes: Admin/Secretary, Resident, or Guard.

Note: The exact request body field name for transmitting this role selection is not specified in the provided documentation.



3.3 Role-Specific Onboarding Details

Depending on the role selected in Step 2, the user is immediately prompted to provide specific verification and setup details:

A. Admin / Secretary Onboarding (POST /society)

If the user is setting up a new society, they are prompted for specific details to generate the backend architecture:

Society Address: Address Line 1 (address_line1), Address Line 2 (address_line2), City (city), State (state), and Pincode (pincode).

Pincode Validation: The pincode must strictly match the 6-digit regex pattern ^[0-9]{6}$.

Layout Type and Normalized Structure: Each society selects ROW_HOUSE, BUILDING, or MIXED. Blocks, Wings, and Units are stored in normalized structure tables; structure_config remains only compatibility/display settings metadata.

Default Language (default_language): The preferred default language for the society, chosen from English, Hindi, or Gujarati.



B. Resident Onboarding (POST /onboarding/resident-request)

A user requesting to join as a resident is asked to submit the following details:

Society Selection: The name of the society they are requesting to join.

Resident Name: The full name of the resident submitting the request.

Unit Selection (unit_id): A Resident selects an existing same-society Unit. The Unit's human-readable unit_identifier is displayed to the user, while the membership stores its immutable UUID unit_id.

Occupancy Status: A declaration of whether they are an Owner or a Tenant.

Basic Tenancy Details (Tenants Only): If onboarding as a Tenant-Resident via Digital Rental Onboarding (POST /tenancy/rental-onboarding), the user is asked for basic tenancy details to link their profile to the Landlord's account.

Exemption Note: To ensure fast and frictionless onboarding, the user is never asked for mandatory legal document uploads (such as Lease Agreements or Police Verification Certificates) during this workflow.



C. Security Guard Onboarding (POST /onboarding/guard-request)

A user onboarding as a guard is prompted for the following details:

Society Selection: The name of the society where they are employed.

Assignment Gate: The specific verified gate assignment within the selected society where they will operate.
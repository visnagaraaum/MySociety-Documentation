# Login-and-Onboarding-Data-Specification.md

---

## 1. Document Objective

This document provides a comprehensive specification of every user input field and data requirement requested from users during the initial authentication, post-login role selection, and role-specific onboarding workflows. This specification is strictly derived from the provided project documentation, ensuring that no unverified fields or assumptions are introduced into the frontend or backend integration boundaries.

---

## 2. Quick-Reference Data Summary

| Workflow Stage | Role Scope | Requested User Details | Validation / Business Rule |
| --- | --- | --- | --- |
| **Step 1: Login** | All Users | Phone Number, Password or OTP | E.164 phone format; Min 8 chars, 1 num, 1 special for password

 |
| **Step 2: Role Select** | All Users | Role Archetype Selection | Must be `admin`, `resident`, or `guard`<br> |
| **Step 3: Onboarding** | Admin / Secretary | Address, Layout, Default Language | Pincode must match `^[0-9]{6}$`; Layout must be a JSON object

 |
| **Step 3: Onboarding** | Resident | Society Name, Resident Name, Flat Number, Occupancy Status, Tenancy Details | No mandatory legal document uploads (e.g., Lease/Police verification)

 |
| **Step 3: Onboarding** | Security Guard | Society Name, Assignment Gate | Must reference a verified gate assignment

 |

---

## 3. Detailed Field Specifications

### 3.1 Initial Login Credentials (`POST /auth/login`)

When a user first accesses the platform, they must provide their primary authentication credentials before any role or society context is established:

* **Phone Number:** This field is required and must be entered in an E.164-style format.


* **Password or OTP:** The exact authentication credential asked of the user (whether login is phone/OTP-based, phone/password-based, or both) is explicitly documented as an unresolved architectural choice and is **not specified in the provided documentation**.


* **Password Requirements (If Applicable):** If password authentication is used, the user must provide a password meeting the API business rule: a minimum of 8 characters, at least 1 number, and at least 1 special character.


* *Note:* The exact request body field names for the `/auth/login` endpoint are **not specified in the provided documentation**.



---

### 3.2 Post-Login Role Selection (`POST /auth/select-role`)

Immediately after logging in, every user is asked to select their primary role via dynamic role routing:

* **Role Selection:** The user must choose one of three archetypes: **Admin/Secretary**, **Resident**, or **Guard**.


* *Note:* The exact request body field name for transmitting this role selection is **not specified in the provided documentation**.



---

### 3.3 Role-Specific Onboarding Details

Depending on the role selected in Step 2, the user is immediately prompted to provide specific verification and setup details:

#### A. Admin / Secretary Onboarding (`POST /society`)

If the user is setting up a new society, they are prompted for specific details to generate the backend architecture:

* **Society Address:** Address Line 1 (`address_line1`), Address Line 2 (`address_line2`), City (`city`), State (`state`), and Pincode (`pincode`).


* **Pincode Validation:** The pincode must strictly match the 6-digit regex pattern `^[0-9]{6}$`.


* **Structural Layout (`structure_config`):** The physical layout of the society including wings, blocks, or flat numbers, which must be formatted and submitted as a valid JSON object.


* **Default Language (`default_language`):** The preferred default language for the society, chosen from English, Hindi, or Gujarati.



#### B. Resident Onboarding (`POST /onboarding/resident-request`)

A user requesting to join as a resident is asked to submit the following details:

* **Society Selection:** The name of the society they are requesting to join.


* **Resident Name:** The full name of the resident submitting the request.


* **Flat Number / Unit Identifier (`unit_identifier`):** The specific flat or unit number associated with their residency.


* **Occupancy Status:** A declaration of whether they are an **Owner** or a **Tenant**.


* **Basic Tenancy Details (Tenants Only):** If onboarding as a Tenant-Resident via Digital Rental Onboarding (`POST /tenancy/rental-onboarding`), the user is asked for basic tenancy details to link their profile to the Landlord's account.


* *Exemption Note:* To ensure fast and frictionless onboarding, the user is **never asked** for mandatory legal document uploads (such as Lease Agreements or Police Verification Certificates) during this workflow.



#### C. Security Guard Onboarding (`POST /onboarding/guard-request`)

A user onboarding as a guard is prompted for the following details:

* **Society Selection:** The name of the society where they are employed.


* **Assignment Gate:** The specific verified gate assignment within the selected society where they will operate.
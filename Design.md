# Design Specifications: [MySociety]

## 1. Visual Identity & Theme
* **Vibe/Tone:** Modern, clean , professional , seamless , use logo for appropriate features.
* **Color Palette:**
  * **Primary:** `#0C2340` 
  * **Secondary:** `#ffffff`
  <!-- * **vibrant:** `#FF7F32`
  * **Background (Light):** `#FFFFFF`
  * **Background (Dark):** `#121212`
  * **Error/Alert:** `#FF5252` -->

## 2. Typography
* **Primary Font:** Noto Sans 
* **Scale:**
  * **H1 (Screen Titles):** 24px, Bold
  * **H2 (Section Headers):** 18px, Semi-Bold
  * **Body Text:** 14px, Regular
  * **Captions/Labels:** 12px, Muted

## 3. Component Guidelines
* **Buttons:** 6px border radius, must have visible hover, active, and :focus-visible states. Disabled buttons show reduced opacity (50%), no hover effects, and cursor: not-allowed.
* **Forms:** Show inline validation errors below the input field using an error icon + text message (non-color indicator), with red styling as supplementary cue. Associate input and error via `aria-describedby` and `aria-invalid="true"`. On submission, focus moves to first invalid input and error is announced to screen readers.
* **Navigation:** A Back button on every screen navigates to the previous screen or established flow context by default; route to Dashboard only where it is the appropriate destination (e.g., after task completion or session expiry).
* **Home Button:** A Home button on the top bar provides direct navigation to the Dashboard from any screen; displays a home icon for clear identification.
* **Profile:** A profile button on topof the screen where the details about the user.
* **Notification:** A notification icon on the top bar for quick visit the notification.
* **Chat/Community:** A chat/community button on topbar to quick visit to the chat/community. 
* **Pop for Guest Approval:** Modal displayed to authorized residents only when a guard initiates a guest request.
  * **Authorization:** Only residents (role-verified) can interact; popup is blocked for guards and guests.
  * **Content Display:** Guest name, arrival time, destination, and requesting guard ID.
  * **Button States:**
    * **Initial:** Two enabled buttons—"Approve" and "Reject" (primary and secondary styling).
    * **Pending:** Buttons disabled, spinner visible, label shows "Processing...".
    * **Success:** Brief confirmation message ("Approved" or "Rejected") with checkmark, auto-dismisses in 2 seconds, guard notified in real-time.
    * **Failure:** Error message displayed with "Retry" button; original buttons re-enabled if retry succeeds.
  * **Duplicate-Click Prevention:** Buttons disabled immediately on first click; form not re-submittable until response received or error state reached.
  * **Keyboard & Accessibility:** Tab order focuses on primary action (Approve); Escape key closes without submission; Enter key activates focused button.
  * **Recovery Behavior:** Failed requests show inline error message with timestamp; user can retry or dismiss and receive notification later.
  * **Focus Management:** Modal receives focus on open; focus trapped within modal; restored to trigger element (notification) on close.
  * **One Decision Rule:** Modal enforces atomic approval/rejection; decision locked after submission; subsequent duplicate requests from same guard show cached result for 5 minutes.


  ## 4.Core UI Design System Principles

    * **Zero Nested Menus:** Navigation must be flat and straightforward, avoiding deep accordion menus or hidden swipe gestures that could confuse senior residents.
    * **Large Iconography & Clear Affordances:** Use universally recognized icons (e.g., an ambulance/shield for SOS, a home for flats, a QR code for visitor passes) paired with explicit text labels.  
    * **High-Contrast Color Palette:** Ensure WCAG AA/AAA compliance by pairing dark text (e.g., deep charcoal #1E293B) on clean, high-reflectance backgrounds (white #FFFFFF or off-white #F8FAFC).
    * **Role-Isolated Component Trees:** Do not build a single shared dashboard component that heavily branches conditionally on role inside. Build separate, modular component trees for Admin, Resident, and Guard to keep UI complexity minimal and maintainable.  


  ## 5. Role-Specific UI Design Guidelines

    * **A. Secretary / Admin Dashboard (Web-Optimized Command Center)** 
        * **Single-Tap Action Hub:** Design the command dashboard so every core management module (e.g., User Approvals, Financial Ledger, Complaint Management, Notice Board) is accessible via a dedicated, single-tap primary action button.
        * **Structured Financial Ledgers:** For the Financial & Accounting Ledger and Billing Generator, use clean, data-dense tables with clear visual distinction between income/expense entries and maker-checker approval statuses. 
        * **Kanban Complaint Feed:** Present resident complaints in a clean, visual Kanban board or categorized layout (New, In-Progress, Resolved) to simplify tracking and staff assignment. 

    * **B. Resident Dashboard (Clutter-Free & Adaptive Mobile UI)** 
        * **Dynamic Sub-Role Interfaces:** Cleanly adapt the interface for Owner-Residents, Landlords (Non-Resident Owners), and Tenant-Residents without UI clutter. Landlords should see dedicated tiles for the Tenant Governance Dashboard and NOC Vault, while Tenants see streamlined Digital Rental Onboarding and gate pass tools.  
        * **Tabbed Financial Statements:** Design the Dues & Ledger History with a simple, high-contrast tabbed interface separating Pending Dues from Completed Dues.  
        * **One-Tap SOS Panic Button:** Feature a prominent, highly visible emergency SOS trigger on the home screen that instantly alarms the guard gate, alerts the admin, and notifies emergency family contacts.  Deep-Linking Notification Hub: Ensure every notification item clearly indicates its source and deep-links directly into the relevant module on tap.  
    
    * **C. Security Guard Dashboard (High-Speed Gate Interface)**
        * **Utilitarian & Rapid Data Entry:** Optimize the interface for handheld mobile devices or budget tablets used at the gate, featuring oversized input fields and high-speed form submission.  
        * **Unmistakable Visual Feedback:** When a guard logs a visitor or scans a QR pass, use high-contrast color shifts—"Approved/Green" for allowed entry or "Denied/Red" for rejected visitors/unapproved NOCs.  
        * **Prominent Scanner Modes:** Provide distinct, easy-to-trigger camera modes for the Universal QR Access Scanner (guests/amenities) and the Move-In/Move-Out Truck Scanner.  
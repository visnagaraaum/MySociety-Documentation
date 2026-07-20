# Design Specifications: [MySociety]

## 1. Visual Identity & Theme
* **Vibe/Tone:** Modern, clean, professional
* **Color Palette:**
  * **Primary:** `#0056D2` 
  * **Secondary:** `#00C2A0`
  * **vibrant:** `#FF7F32`
  * **Background (Light):** `#FFFFFF`
  * **Background (Dark):** `#121212`
  * **Error/Alert:** `#FF5252`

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
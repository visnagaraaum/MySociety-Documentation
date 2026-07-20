# Project Rules — MySociety (Society Management SaaS)

## 1. Project Overview
MySociety (formerly "IN-OUT") is a Society Management SaaS application that digitalizes daily operations for Indian residential societies — replacing the traditional, informal, miss-management-prone way admins/residents currently coordinate.

**Target audience:** Indian societies still managing operations the traditional way (competitors: MyGate, NoBrokerHood, ApnaComplex, ADDA).

**Three user roles, three dashboards:**
- Secretary / Admin
- Resident
- Security / Guard

Each role gets its own dashboard. All dashboards must be **minimal, functional, and easy to understand for senior citizens**. The app supports **English, Hindi, and Gujarati**.

## 2. Onboarding Flow (Must-Have)
- After login, every user picks a role.
- **Admin/Secretary (new):** prompted to set up a new society — address, structure, etc. — which generates the society's settings.
- **Resident:** enters the society name → request sent to admin/secretary → on approval, enters the society dashboard.
- **Guard:** enters the society name → request sent to admin/secretary for approval.

## 3. Feature Scope (from PRD)

### Secretary / Admin
- Invite new users / approve resident join requests
- Financial ledger: view/edit society accounts (admin/secretary only), add income or expense entries with description + receipt, auto-notifies residents on new entries
- Complaint management: view all complaints (open, in-progress, resolved)
- Notices & polls: create with attachments/description, track views and results; pushed to resident app
- Community chat: all-member group chat + a separate admin-only broadcast channel (all members read-only)
- Live activity feed: visitor entry/exit and other events
- Invoice generation: per-resident or bulk, supports split maintenance bills
- SOS alerts + local emergency services directory

### Resident
- Notification hub — tapping a notification deep-links to the relevant page
- Payment portal: pay pending bills, get a receipt (auto-shared via WhatsApp/email, or downloadable)
- Family management: add family members' details and vehicles
- Emergency/security directory (nearest services)
- Dues tracker: pending vs completed dues
- Complaints: view all society complaints, raise new ones
- Guest approval popup: guard-initiated guest request shows accept/reject popup; guard is notified immediately of the decision
- Pre-registered guest QR: resident fills upcoming guest details in advance → app generates a QR code, shareable with the guest, valid until a resident-defined expiry tied to the stay duration

### Guard
- Notification hub (guard-specific)
- New guest entry: log guest details + destination → triggers a resident notification for approval → on allow, guest is added to the day's directory
- Activity/directory page: full log of the day's entries
- QR scanner: scan a pre-registered guest's QR code; if valid, auto-logs entry
- SOS: trigger an alert for a resident, or view SOS alerts raised by residents
- Emergency services directory

## 4. Tech Stack & Libraries

| Layer | Choice | Notes |
|---|---|---|
| Language | TypeScript (strict mode) | No implicit `any`, no `// @ts-ignore` without a comment explaining why |
| Runtime/Framework | Node.js + Express | Keep route handlers thin — logic lives in services |
| Database | PostgreSQL | Multi-tenant, one society = one tenant scope |
| ORM | Drizzle ORM | Use the query builder; raw SQL only for migrations or proven perf cases |
| Validation | Zod | Every request body/query/params parsed through a Zod schema before touching a service |
| Queue/Jobs | Redis + BullMQ | All async/notification work (SMS, email, WhatsApp share, invoice PDF generation) |
| Auth | JWT (access + refresh) or session-based via `express-session` + Redis store | Pick one, don't mix; role (admin/resident/guard) + society ID must be in every auth payload |
| Payments | Razorpay SDK | Never touch raw card data — use Razorpay's hosted checkout/order flow |
| Realtime | Socket.IO (or native `ws`) | For guest-approval popups, live activity feed, chat, SOS pings |
| File/Receipt storage | S3-compatible bucket (e.g. AWS S3, Cloudflare R2) | Don't store uploaded receipts/documents on local disk in production |
| PDF generation | `pdfkit` or `puppeteer` (headless) | For invoices/receipts |
| QR codes | `qrcode` (generate) + a scanning lib on the client (e.g. `html5-qrcode` if web, or a native scanner if mobile) | QR payload should be a signed/short-lived token, not raw guest data |
| WhatsApp/Email | WhatsApp Business API (or a provider like Gupshup/Twilio) + `nodemailer` or a transactional email provider (Resend/SendGrid) | Queue these, never send synchronously in the request path |
| Logging | `pino` | Structured JSON logs, not `console.log` in production code |
| Testing | `vitest` or `jest` + `supertest` | Every service function and route needs at least a happy-path + one failure-path test |
| Env management | `dotenv` + a Zod-validated env schema at boot | App should refuse to start if a required env var is missing |
| i18n | `i18next` (or equivalent) | English/Hindi/Gujarati string catalogs from day one — no hardcoded UI strings |

## 5. What To Do
- Design every table with a `society_id` (tenant) column and enforce it in every query — no cross-tenant data leaks, ever.
- Validate and sanitize all input at the API boundary before it reaches business logic.
- Keep controllers/routes thin: **route → validate → service → respond**. Business logic belongs in services, not route handlers.
- Push all notifications, receipts, PDF generation, and WhatsApp/email sends through BullMQ — the HTTP response should never wait on these.
- Use database transactions for any operation that writes to more than one table (e.g. approving a resident + creating their dashboard access, or logging a payment + updating dues).
- Write meaningful commit messages and keep each commit scoped to one phase/feature.
- Confirm a phase is complete (and tested) before starting the next one — follow the "NEXT" convention already in place.
- Log errors with enough context (society ID, user ID, route) to debug without needing to reproduce.
- Keep the schema aligned with the already-generated full schema prompt; any deviation gets flagged and discussed first.

## 6. What To Avoid
- Don't use raw SQL string concatenation — always parameterize (Drizzle handles this, but be careful in any raw-query fallback).
- Don't store secrets, API keys, or Razorpay keys in code or in the repo — env vars only, and never commit `.env`.
- Don't build a single shared dashboard component that branches heavily on role inside — prefer role-specific route/component trees that share smaller primitives. Keeps senior-citizen-friendly simplicity intact.
- Don't skip the Zod validation layer "just this once" — it's the main defense against bad data reaching Postgres.
- Don't make QR codes static/reusable — they must expire and be single-use per the PRD.
- Don't block the event loop with synchronous heavy work (PDF generation, image processing) — offload to a worker/queue.
- Don't hardcode English strings directly in components — always route through the i18n layer.
- Don't over-engineer ahead of the current phase (e.g. don't build multi-society billing analytics while still on Phase 1 auth) — stay scoped to what's next.
- Don't silently swallow errors (empty `catch` blocks) — always log or rethrow with context.

## 7. Error Handling
- Central error-handling middleware in Express — all thrown errors funnel through it; no per-route ad hoc error formatting.
- Use a small set of typed error classes (e.g. `NotFoundError`, `ValidationError`, `UnauthorizedError`, `ConflictError`) that the middleware maps to consistent HTTP status codes and a uniform JSON error shape: `{ error: { code, message } }`.
- Never leak stack traces or internal error details to the client in production — log them server-side (via `pino`), return a generic message + error code to the client.
- Wrap all async route handlers (or use a helper like `express-async-handler`) so rejected promises are always caught, not left to crash the process.
- BullMQ jobs need their own retry/backoff strategy and a dead-letter/failure log — a failed WhatsApp send or invoice generation shouldn't vanish silently.
- Payment flows (Razorpay) need explicit handling for: payment failure, webhook signature mismatch, and duplicate webhook delivery (idempotency keys) — money-related bugs are the highest-cost bugs in this app.

## 8. Boundaries for AI-Assisted Development
When an AI assistant (Claude Code, Cursor, Copilot, etc.) is used to help build this project:
- **Don't invent features not in the PRD.** If something seems missing or unclear, ask/flag it rather than silently adding scope.
- **Don't change the schema, auth model, or tenancy design without explicit confirmation** — these are foundational and expensive to unwind later.
- **Don't skip ahead in the phase plan.** AI-generated code should stay scoped to the current "NEXT" step, even if it's tempting to scaffold future phases while in the file.
- **Don't auto-install new libraries/dependencies without flagging them first** — stick to the stack in Section 4 unless there's a clear gap.
- **Don't generate placeholder/fake data that looks production-real** (e.g. real-looking phone numbers, fake Razorpay keys that resemble real ones) — use obviously-fake test values.
- **Always show the diff/plan before large refactors** — no silent rewrites of working modules.
- **Payment and auth code should be reviewed line-by-line by a human**, not merged on AI output alone.
- **AI should ask before deleting or overwriting existing files/migrations** — additive changes are default; destructive ones need confirmation.

## 9. Compliance & Data Handling
- All personal data handling must consider **DPDP Act 2023** compliance (consent, data minimization, secure storage, right to erasure where applicable).
- Payment data flows must go entirely through Razorpay — never store raw card/bank details.
- Guest and visitor data (a sensitive category — third parties who never opted into the platform) should have a defined retention window, not be kept indefinitely.

## 10. Localization
- Three languages: English, Hindi, Gujarati — build i18n into the UI layer from the start rather than retrofitting.
- Gujarati support is a key regional differentiator, especially for smaller societies.

## 11. Known Gaps to Track
Screens/flows still missing from the UI kit and to be designed/built as needed:
- Auth/onboarding flows
- Notice board
- Poll voting
- QR scan
- Profile edit
- Vendor directory
- Staff attendance
- Complaint tracking

## 12. General Working Rules
- Confirm phase completion explicitly before moving to "NEXT".
- Keep schema changes consistent with the already-generated full schema prompt — flag and discuss before deviating.
- Prefer incremental, testable changes over large multi-feature commits.


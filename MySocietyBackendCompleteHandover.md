MySociety Backend — Complete Handover for a New Chat

Snapshot date: 31 July 2026Purpose: Is document ko new ChatGPT chat mein upload/paste karne par assistant ko MySociety backend ka current status, completed work, pending work, decisions, risks aur exact next step samajh aana chahiye.

1. Current verified snapshot

Item

Current status

Repository

https://github.com/visnagaraaum/My-Society-app.git

Active development branch

backend

Latest pushed commit

1b79bb4

Latest commit message

security: redact sensitive data from logs

Previous stable commit

30ee634

Latest verified type-check

Passed: npm run type-check

Latest verified build

Passed: npm run build

Latest verified regression suite

Passed: 23/23

Regression success marker

LEVEL_5_1_FULL_BACKEND_REGRESSION_SUCCESS

Approximate backend completion

About 88–90%; this is a progress estimate, not a release certification

Current focus

Final production-security and production-readiness hardening

The sensitive-log-redaction change was committed and successfully pushed:

30ee634..1b79bb4  backend -> backend

At the last verified clean recovery point, temporary patch files and unused rate-limit packages had been removed. After that, only src/common/logger/logger.ts was changed, tested, committed and pushed as 1b79bb4.

2. Project summary

MySociety is a multi-tenant society-management SaaS for housing societies/apartments. Initial use is planned for Gujarat, including smaller/rural societies. Expected society size is commonly around 50–150 homes; an early pilot may be around 45 homes.

Main roles

Admin / Secretary / Society Office

Resident / Society Member

Security / Gatekeeper

Languages

English

Hindi

Gujarati

Important product rules

Every business query and business record must remain scoped to society_id.

Never trust a societyId or role sent by the client without server-side membership verification.

Role-based authorization is mandatory.

Financial records must be audit-safe and must not be silently mutated.

Do not invent features, tables, APIs or workflows outside the approved project documents.

Backend is being completed first; frontend work comes later.

Heavy or asynchronous work should use Redis + BullMQ, not block API requests.

3. Approved backend stack

Area

Technology

Runtime

Node.js (v24.12.0 reported)

Package manager

npm (v11.6.2 reported)

Language

TypeScript, strict mode

API framework

Express 5

Database

PostgreSQL

ORM

Drizzle ORM

Validation

Zod

Authentication

Custom JWT access/selection tokens + opaque refresh token sessions

Queue/background jobs

BullMQ

Cache/queue transport

Redis via ioredis

Real-time

Socket.IO

Logging

Pino + pino-pretty in development

Security middleware

Helmet, CORS; remaining rate-limit/proxy hardening is pending

Internationalization

i18next

Known installed versions from earlier verification include:

express@5.2.1

helmet@8.3.0

cors@2.8.6

zod@4.4.3

pino@10.3.1

pino-pretty@13.1.3

i18next@26.3.6

bullmq@5.81.0

ioredis@5.11.1

socket.io@4.8.3

Do not assume these versions are still exact without checking package.json/npm list on the current branch.

4. Finalized authentication design

The agreed flow is:

Phone + Password Login
        ↓
5-minute Selection JWT
        ↓
User selects active society membership
        ↓
Server re-verifies membership and role from PostgreSQL
        ↓
15-minute Access JWT + 30-day Refresh Token

Token rules

Selection JWT lifetime: 5 minutes.

Selection JWT can only be used for membership/role selection; it must not access protected business APIs.

Access JWT lifetime: 15 minutes.

Refresh session lifetime: 30 days.

Access-token and selection-token signing secrets must be separate.

Refresh token is a cryptographically random opaque token, not a JWT.

Store only the refresh-token hash in PostgreSQL, never the raw token.

Rotate refresh tokens on use and revoke the previous token.

Web: refresh token in an HttpOnly cookie; use SameSite and Secure in production.

Mobile: return refresh token in the response body and store it in secure device storage.

Final tokens are issued only after the server verifies an active society membership and role.

Known auth routes in the shared code snapshot:

POST /api/v1/auth/login

role/society selection route (/select-role in the shared route file)

refresh route (/refresh)

logout route (/logout)

Before modifying authentication, read the current route/controller/service code from the latest backend branch. Do not rely only on this summary for exact function names.

5. Architecture and database rules

The backend uses a layered flow:

Route
  → authentication / tenant / role middleware
  → Zod validation
  → controller / service
  → Drizzle ORM
  → PostgreSQL

Async notifications and other suitable jobs use Redis + BullMQ.

The normalized society structure follows this order:

societies
  → society_blocks
  → society_wings
  → society_units
  → society_members

Important migration rules from the project documents:

Structure relationships use restrictive deletion behavior; referenced structure must not be cascade-deleted casually.

Existing structure JSON must be parsed/backfilled before removing legacy membership structure fields.

Existing unit identifiers must be mapped inside the same society_id.

Ambiguous or missing mappings must block migration for manual correction.

6. Completed and verified foundation work

The following work has been completed during earlier levels and was working in the shared backend:

Node.js + Express + TypeScript project foundation.

Strict TypeScript configuration and build scripts.

Environment validation through Zod.

PostgreSQL + Drizzle setup and migrations.

Pino logging with development pretty-printing.

Express server startup on port 5000 in development.

Health route at GET /api/v1/health.

Global 404 handler.

Central error-handler foundation.

Helmet security headers.

CORS configured using environment origin with credentials enabled.

JSON and URL-encoded body-size limits.

English/Hindi/Gujarati i18n foundation using i18next and Accept-Language.

Redis connection factories.

BullMQ notification queue and worker lifecycle foundation.

Socket.IO initialization and realtime foundation.

Graceful-shutdown foundation for server resources.

app.disable("x-powered-by") was present in a retrieved code snapshot.

Auth routes and custom token/session flow.

Full regression command with 23/23 tests passing.

Sensitive fields are redacted from Pino logs, and this exact change is committed/pushed as 1b79bb4.

Sensitive log redaction — complete

src/common/logger/logger.ts redacts sensitive paths including password, tokens, authorization headers, cookies and set-cookie data. Verification completed:

npm run type-check  → pass
npm run build       → pass
npm run test:regression → 23/23 pass

7. Routers/modules observed in the latest shared app.ts snapshot

These router registrations were observed in the previously shared code. Their presence does not automatically prove that every endpoint and edge case is production-complete; verify current files before making completion claims.

Activity feed

Amenity rental

Authentication

Chat

Complaints

Dues

Emergency directory/contacts

Family management

Financial ledger

Guest management

Health

Invoices

Move-in/move-out passes

Notices

Notifications

Onboarding requests

Payments

Society

Society structure

SOS

Tenancy governance

User management

Observed route prefixes included:

/api/v1/health
/api/v1/auth
/api/v1/activity
/api/v1/amenities
/api/v1/chat
/api/v1/complaints
/api/v1/dues
/api/v1/emergency-contacts
/api/v1/family
/api/v1/finance
/api/v1/guests
/api/v1/invoices
/api/v1/move-pass
/api/v1/notices
/api/v1/notifications
/api/v1/onboarding
/api/v1/payments
/api/v1/society
/api/v1/sos
/api/v1/tenancy
/api/v1/users

8. Exact production-security status

This table is the source of truth for the next chat. “Partial” means a baseline may exist, but the final production behavior and verification are still pending.

Security/readiness item

Status

Meaning

Sensitive log redaction

Complete

Tested, committed and pushed as 1b79bb4

Redis-backed global API rate limiting

Pending

Old patch was not applied; rate-limit packages are currently not assumed installed

Login brute-force protection

Pending

Must be designed around the current auth route and Redis setup

Safe proxy configuration

Pending

Add validated TRUST_PROXY_HOPS; local default should be 0

Request IDs

Pending

Add/verify middleware, response header, log context and error response integration

HTTP request/server timeouts

Pending

Add explicit safe production timeouts and test shutdown behavior

15-second graceful-shutdown guard

Pending

Existing graceful-shutdown foundation is not the same as a verified hard guard

PostgreSQL cleanup on shutdown

Partial/pending verification

Lifecycle exists, but full close path must be verified

BullMQ queue/worker cleanup

Partial/pending verification

Lifecycle code exists; verify all resources close under signals and failures

Redis cleanup

Partial/pending verification

Verify queue/worker/cache/guest Redis clients all close

Mandatory Socket.IO authentication

Pending final enforcement

Token-verification logic existed, but unauthenticated/guest connection behavior must be blocked and tested

Safe 5xx error details

Pending final verification

Production must not expose stack traces/internal messages; include request ID for support

Production dependency audit

Final rerun pending

Earlier npm audit --omit=dev reportedly passed, while later normal audit showed 4 moderate issues; rerun the production-only audit at final checkpoint

Deployment/environment checklist

Pending

Docker was intentionally postponed; production proxy, secrets and infrastructure remain

9. Important failed patch incident — do not repeat

A Level 5.2B security patch was created against an older app.ts route order. The patch failed with:

patch failed: Backend/src/app.ts:69
Backend/src/app.ts: patch does not apply

What happened afterward:

The patch was not successfully applied.

A temporary full app.ts replacement caused editor errors because dependent files were not yet created.

Ctrl+Z restored app.ts; git diff -- src/app.ts returned no output.

All temporary patch files were deleted.

package.json and package-lock.json were restored.

npm prune removed the three newly added/unused packages.

git status --short became blank.

Work then continued safely with only the logger change.

Do not use any of these old files again:

MySociety-Level-5.2B-security.patch
MySociety-Level-5.2B-security-v2.patch
MySociety-Level-5.2B-security (1).patch

Do not assume the security changes inside those files are present in the source tree.

The following packages were temporarily installed and then removed by restore + prune:

express-rate-limit@8.6.1
rate-limit-redis@6.0.0

If rate limiting is now implemented, first inspect current package.json, auth.routes.ts and Redis code. Install packages only as part of the confirmed implementation step.

10. Exact remaining work, in recommended order

Step 1 — Inspect current auth and Redis code

The previous chat stopped exactly before this inspection. From the Backend directory, run:

Get-Content .\src\modules\auth\auth.routes.ts, .\src\config\redis.ts | Out-String -Width 3000

Share the complete output with the new chat. The assistant must use actual current imports, route names and Redis factories instead of guessing.

Step 2 — Redis-backed global rate limiting

Choose the current Redis connection/factory correctly.

Add a global limiter under /api/v1.

Keep /api/v1/health outside the global limiter if that matches the final monitoring design.

Return consistent structured errors.

Define behavior for Redis failure explicitly; do not silently invent it.

Add regression tests for allowed requests and limit exceeded.

Step 3 — Login brute-force protection

Use a stricter limiter for the real login route.

Key safely using normalized identity plus client network information as appropriate for the existing auth flow.

Avoid leaking whether a phone/account exists.

Do not trust arbitrary proxy headers until proxy settings are correct.

Add success/failure/reset behavior tests.

Step 4 — Safe proxy configuration

Add validated TRUST_PROXY_HOPS to environment configuration.

Local development default: 0.

Configure production value only according to the actual deployed proxy chain.

Never blindly use app.set("trust proxy", true).

Step 5 — Request IDs and safe errors

Generate/validate a request ID per request.

Return it in a response header.

Include it in structured logs.

Include it in API error responses for support correlation.

In production 5xx responses, do not expose stack traces or internal implementation details.

Preserve useful Zod/client-error details for safe 4xx responses.

Step 6 — HTTP timeouts

Configure safe request/header/keep-alive timeouts on the Node HTTP server.

Ensure slow or stuck requests cannot keep shutdown open indefinitely.

Verify Socket.IO behavior with selected timeout values.

Step 7 — Complete graceful shutdown

Add a hard 15-second shutdown guard.

Stop accepting new HTTP connections.

Close Socket.IO.

Close BullMQ workers and queues.

Close every Redis client, including cache/guest clients if present.

Close the PostgreSQL pool/client.

Ensure repeated signals do not start duplicate cleanup.

Exit non-zero when cleanup cannot complete safely within the guard.

Step 8 — Mandatory Socket.IO authentication

Reject a socket connection when the access token is absent.

Reject invalid/expired/wrong-token-type access tokens.

Re-verify necessary membership/role state according to the existing architecture.

Join society/role/user rooms only after authentication.

Test both rejected and successful connections.

Step 9 — Final verification and production checklist

Run at minimum:

npm run type-check
if ($LASTEXITCODE -ne 0) { throw "TYPE-CHECK FAILED" }

npm run build
if ($LASTEXITCODE -ne 0) { throw "BUILD FAILED" }

npm run test:regression
if ($LASTEXITCODE -ne 0) { throw "REGRESSION FAILED" }

npm audit --omit=dev
if ($LASTEXITCODE -ne 0) { throw "PRODUCTION AUDIT FAILED" }

git status --short

If the repository still contains preflight:production, also run:

npm run preflight:production

Do not run npm audit fix --force automatically. Review the exact dependency tree and breaking-change impact first.

11. Safe working protocol for the new chat

The user prefers fast, simple, one-step-at-a-time guidance. Follow these rules:

Read the current target files before proposing code.

Do not use .patch files for the remaining work.

Do not replace a complete large file unless its current full content has been read and the replacement preserves every current route/import/behavior.

Give the exact filename and either a very small edit or fully verified complete content.

Never tell the user to paste new code “between” unknown existing code.

After each focused change, run type-check, build, and the relevant regression test.

Check git status --short before commit.

Commit and push one stable security feature at a time.

Do not commit .env, secrets, tokens, patch files, node_modules or build output.

Do not ask the user to repeat project history already present in this document.

When an error occurs, explain the exact cause in simple Hinglish and give only the next safe recovery step.

Do not claim a feature is complete merely because similar/baseline code exists; require verification.

Recommended commit sequence:

security: add Redis-backed API rate limiting
security: protect login from brute-force attempts
security: add proxy and request-id safeguards
security: harden HTTP and shutdown lifecycle
security: require authenticated socket connections
chore: complete production readiness checks

Commit messages may be adjusted to the actual grouped changes, but avoid one huge mixed commit.

12. Environment and deployment notes

Local development is on Windows PowerShell.

Local project path used previously:

C:\Users\VISNAGARA AUM\OneDrive\Desktop\MySociety\MySociety\Backend

Development backend port: 5000.

Frontend development origin previously used: http://localhost:5173.

.env was verified as Git-ignored.

Docker is not installed and was intentionally postponed. Do not block current source hardening on Docker.

Production proxy hops must be set from the real hosting topology, not guessed.

Never paste or request real secrets in chat. Ask only for variable names/validation rules or redacted outputs.

13. Important project documents

The broader backend was designed from these documents. When available, attach them with this handover so the new chat can verify business rules instead of inventing them:

PRD.md

RULES.md

TRD.md

MysocietyPostgresqlDrizzleSchema.md

MysocietyDatabaseDesign.md

MysocietyBackendArchitecture.md

MysocietyAppWebFlowDocument.md

MysocietyEnterpriseImplementationPlan.md

Design.md

If there are newer *2.md versions, the newer approved documents take precedence only after their source-of-truth status is confirmed.

14. Ready-to-paste prompt for the new chat

Copy this prompt into the new chat and attach this handover document:

You are continuing my existing MySociety backend project. First read the attached “MySociety Backend — Complete Handover” document completely. Treat its verified Git snapshot, completed/pending status, authentication decisions, multi-tenant rules and failed-patch warning as binding context.

Important working rules:
- Backend branch is the active branch; latest pushed commit in the handover is the starting point.
- Do not ask me to repeat completed history already documented.
- Do not use patch files.
- Do not guess current code. Before editing, ask for/read only the exact current target files.
- Give one small, focused step at a time in simple Hinglish.
- Preserve every existing route/module and all user changes.
- After each change, verify type-check, build and relevant regression tests.
- Do not run npm audit fix --force.
- Do not claim partial security foundations are production-complete.
- Never add features outside my approved project documents.

Continue from the exact next task: inspect the current auth routes and Redis configuration, then implement Redis-backed global API rate limiting and login brute-force protection safely. The first command/output expected is:

Get-Content .\src\modules\auth\auth.routes.ts, .\src\config\redis.ts | Out-String -Width 3000

After reading that output, give me the exact next file and code change. Work fast, but do not combine unrelated security tasks into one risky change.

15. Definition of backend “complete”

Do not call the backend 100% complete until all of these are true:

All approved modules/APIs are implemented against the final schema.

Tenant scope and role authorization are enforced and tested on every protected business path.

Authentication selection/access/refresh/logout behavior is tested, including rotation/revocation.

All items in Section 8 are marked complete with tests.

PostgreSQL, Redis, BullMQ, Socket.IO and HTTP shutdown behavior is verified.

Type-check, build and all regression tests pass.

Production-only dependency audit passes or every exception is documented and accepted.

Required environment variables and deployment configuration are validated.

No secrets, temporary patch files or unrelated changes appear in git status.

Final stable changes are committed and pushed to the backend branch.

Until then, use the current estimate: approximately 88–90% complete, with production-readiness work remaining.
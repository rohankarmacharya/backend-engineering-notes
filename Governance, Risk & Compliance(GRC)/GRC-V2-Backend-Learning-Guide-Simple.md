# GRC V2 Backend Learning Guide — Simple Version

A simpler, practical guide to the backend of **RippleBytes GRC V2**, a multi-tenant Governance, Risk and Compliance (GRC) platform.

> **Source snapshot:** `grc/learning-guide`, commit `ffc0249` (2026-09-21). The original guide was written on 2026-12-14 after a read-only review of the backend. File paths and implementation claims refer to that snapshot, not necessarily the current repository.

## How to use this guide

1. Read Sections 02–06 to understand how the backend works.
2. Use the glossary when you meet an unfamiliar term.
3. Practise the interview questions out loud.
4. Use the project stories when preparing a CV or interview. Replace every `[number]` with a real, verified figure.
5. Keep the source snapshot in mind. Some notes describe what the code does at that commit, not what may have changed since.

---

## 01 — GRC V2 at a glance

GRC means **Governance, Risk and Compliance**. The platform helps organisations manage compliance assessments, risks, evidence, policies, findings, remediation tasks and reports.

### Main technology stack

| Area | Technology |
|---|---|
| API | NestJS 11 |
| ORM | Prisma 7 |
| Database | PostgreSQL 16 |
| Queue and shared state | Redis + Bull |
| Authentication | JWT + Passport, bcrypt, TOTP |
| Encryption | AES-256-GCM |
| Payments | Stripe |
| AI | Gemini through an AI provider interface |
| File storage | Local storage or S3 |
| Delivery | Docker, GitHub Actions, HashiCorp Vault |

### Important figures from the reviewed snapshot

- 42 database models.
- RLS enabled on 40 tables.
- 25 Prisma migrations and 8 hand-written RLS SQL files.
- 12 roles arranged in a hierarchy.
- 5 Bull queues, with processors for 3.
- 6 report generators.
- 9 assessment statuses.
- About 900 unit-test cases across 57 spec files, plus 66 end-to-end tests across 11 files.

These are snapshot figures, not guaranteed current counts.

### The platform's tenancy structure

Think of the data scope as a hierarchy:

`Platform → Tenant → Organization → Department → User`

A tenant is a customer/company using the platform. A tenant can contain multiple organisations. Users belong to a scope and have roles that determine what they can do.

---

# 02 — How the API works

## 2.1 The request journey

Example: an organisation manager requests:

`GET /api/v1/assessments?status=DRAFT&page=1`

The request travels through these stages:

1. **CORS:** checks whether the browser's origin is allowed.
2. **Request middleware:** creates or reads an `X-Request-ID` and stores it in `AsyncLocalStorage`.
3. **Rate-limit guard:** checks whether the client has sent too many requests. The default is 100 requests per 60 seconds, using Redis.
4. **JWT guard:** checks the access token and loads the user from the database.
5. **Roles guard:** checks whether the user's role is allowed to access the route.
6. **Interceptors:** add tenant/user context and prepare the standard response.
7. **Validation pipes:** convert and validate query parameters and request data.
8. **Controller:** receives the validated request and calls a service.
9. **Service:** applies business rules and builds the database query.
10. **Prisma/PostgreSQL:** runs the query. RLS checks the tenant and organisation scope again.
11. **Response:** the response interceptor returns the standard response shape.
12. **Errors:** the global exception filter converts errors into a consistent error response.

A useful short version to remember:

`CORS → Middleware → Guards → Interceptors → Pipes → Controller → Service → Prisma/DB → Response`

The exact order and details are documented in `apps/api/src/main.ts` and `apps/api/src/app.module.ts`. The original guide notes that the audit interceptor shown in some architecture documents is a no-op and is not registered; services call the audit service directly.

## 2.2 NestJS building blocks

| Concept | Simple explanation | How GRC V2 uses it |
|---|---|---|
| Module | A box that groups one feature's code and dependencies. | Feature modules group controllers, services and DTOs. `AppModule` imports the application modules. |
| Global module | A module whose exported providers are available across the app without importing it everywhere. | Infrastructure such as Prisma, Redis, queue, storage, email, encryption, AI and logging modules are global. |
| Dynamic module | A module configured at startup using settings. | Redis, Bull and JWT modules use async configuration from `ConfigService`. |
| Controller | The HTTP entry point. It reads route params/body/query and calls a service. | `AssessmentsController` exposes assessment endpoints. |
| Service/provider | A class that performs the real work. | `AssessmentsService` contains assessment business logic. |
| Dependency injection (DI) | A class declares what it needs; Nest creates and supplies those dependencies. | Services receive Prisma and other services through constructors. |
| Provider token | A named key used to inject an implementation through an interface. | `STORAGE_PROVIDER` and `AI_PROVIDER` let the app select a provider at startup. |
| Factory provider | A function that chooses or creates a provider. | `STORAGE_DRIVER` selects local or S3 storage; `AI_DRIVER` selects the AI implementation. |
| Layered architecture | Each layer has one job. | Controller handles HTTP; service handles rules; Prisma handles database access. |
| DTO | A class describing the shape and validation rules of incoming data. | DTOs use `class-validator` and Swagger decorators. |
| Pipe | Runs before a handler to validate or transform input. | Global `ValidationPipe` validates DTOs; `ParseUUIDPipe` checks URL IDs. |
| Guard | A yes/no gate that decides whether a request may continue. | JWT, roles and rate-limit guards protect routes. |
| Decorator/metadata | Adds information to a class, method or parameter. | `@Roles()` declares route permissions; `@CurrentUser()` reads the logged-in user. |
| Interceptor | Wraps a handler before and after it runs. | Tenant context and response formatting are handled by interceptors. |
| Middleware | Runs early in the request pipeline. | Request context middleware creates the request ID. |
| Exception filter | Catches errors and converts them into an HTTP response. | The global filter maps Nest and Prisma errors to a standard error format. |

### Important design choices

- **Services are singletons.** They must not store request-specific data on the service instance. User and tenant information is passed as arguments or read from request context.
- **No repository layer is used.** Services call Prisma directly. The guide treats this as a deliberate choice because Prisma already provides a typed data-access API; the trade-off is that services know Prisma's query syntax.
- **Infrastructure is global; business modules are generally explicit.** This reduces repeated imports, but global dependencies are less visible in each feature module.
- **Provider interfaces make integrations replaceable.** For example, the storage service can use local disk or S3 without changing the business feature that calls it.

## 2.3 Validation and input handling

The global `ValidationPipe` is configured with:

- `whitelist: true` — only fields declared in the DTO are accepted.
- `forbidNonWhitelisted: true` — unknown fields cause a validation error.
- `transform: true` — plain request data is converted into DTO instances.
- `enableImplicitConversion: true` — values such as `"1"` can become the number `1`.

This protects the API from unexpected fields and helps prevent **mass assignment**, where a client sends properties it should not control.

Custom helpers include:

- `@MultiSelect()` — converts different query formats into an array.
- `@IsUuid()` — validates UUID values.
- `@SortableFields([...])` — allows sorting only by approved fields.
- `@StripHtml()` — removes HTML from selected text fields.
- `PartialType()` — creates an update DTO where the create DTO's fields become optional.

## 2.4 Other API patterns

- **API versioning:** routes use `/api/v1`. This leaves room for a future `/api/v2`.
- **Response envelope:** successful responses use a consistent shape such as `{ success, data, meta }`.
- **Request ID:** the ID follows the request and helps connect related log entries.
- **Exception mapping:** errors use a consistent shape such as `{ success: false, error, meta }`.
- **Pagination:** list endpoints commonly use page/size with Prisma `skip` and `take`; sorting is restricted to an allowlist.
- **Count + list:** the total count and page of records can be queried together in a Prisma transaction.
- **Avoiding N+1:** IDs that need names are resolved in batches rather than running one query per row.
- **Role-scoped lists:** tenant-wide roles can see the tenant's records; organisation roles are limited to their own organisation.
- **Fire-and-forget work:** some audit/notification writes happen after the main operation without making the response wait.
- **Raw webhook body:** the app keeps the original request body because signature verification needs the exact bytes.
- **Health endpoint:** provides a simple endpoint for checking application health.
- **Swagger/OpenAPI:** decorators describe routes and DTOs for API documentation.
- **Configuration:** environment variables are read through `ConfigService`; required settings can use `getOrThrow`.
- **Fail-fast startup:** critical URL settings are checked before the server starts, so invalid configuration fails early.

### Where to look

| Topic | Location |
|---|---|
| Startup, prefix, CORS, pipes and Swagger | `apps/api/src/main.ts` |
| Module registration and global providers | `apps/api/src/app.module.ts` |
| Common guards, decorators, filters and interceptors | `apps/api/src/common/` |
| Shared providers | `apps/api/src/providers/` |
| Feature code | `apps/api/src/modules/<feature>/` |

---

# 03 — PostgreSQL, Prisma and multi-tenancy

## 3.1 How multi-tenancy works

GRC V2 uses a **shared database schema**. Multiple tenants use the same tables, and rows are separated by tenant and organisation IDs.

For example, an assessment row may contain:

- `tenantId` — which customer owns it.
- `organizationId` — which organisation inside that tenant owns it.

This is different from creating a separate database for every customer.

### Two layers protect tenant data

1. **Application layer:** services add tenant and organisation filters to queries.
2. **Database layer:** PostgreSQL Row-Level Security (RLS) applies policies that restrict which rows the current database session can read or change.

This is defence in depth. If an application query accidentally misses a filter, RLS provides another protection layer.

## 3.2 Row-Level Security (RLS)

RLS means PostgreSQL checks a policy for each row when a query reads or changes a table.

A policy can use:

- `USING` — which existing rows the user may see or target.
- `WITH CHECK` — which new or changed row values are allowed.

GRC V2 policies use PostgreSQL session settings:

- `app.tenant_id`
- `app.organization_id`

The policy reads them with `current_setting(...)` and compares them with the row's tenant/organisation IDs.

### How the context values work

| Context | Meaning |
|---|---|
| Both values set | Organisation-scoped user: limited to that organisation. |
| Tenant set, organisation empty | Tenant-wide user: can access organisations within that tenant. |
| Tenant empty | Platform-level bypass on policies that explicitly allow it. |
| No valid context | The policy should deny access rather than expose data. |

Do not think of an empty tenant value as a universal database superpower. The bypass only applies where a policy explicitly contains that rule.

### How context reaches PostgreSQL

For normal HTTP requests:

1. `TenantContextInterceptor` reads tenant and organisation IDs from the authenticated user.
2. It stores them in `AsyncLocalStorage`.
3. `TenantAwarePool` reads that context when a PostgreSQL connection is checked out.
4. It sets `app.tenant_id` and `app.organization_id` on that connection.
5. RLS policies use those values to filter rows.

For background jobs, there is no normal HTTP request. The job must set the tenant context explicitly, using helpers such as `withTenantContext` or `withTenant`.

The guide also describes transaction-scoped context using `set_config(..., true)`. The `true` makes the setting local to the transaction, helping prevent one tenant's context from leaking into another transaction that reuses the connection.

## 3.3 Database roles and Prisma clients

- The normal application database role should have only the permissions it needs.
- A separate elevated role is used for migrations and specific administrative operations.
- GRC V2 has a separately wired elevated Prisma client for authentication-related work (`AuthPrismaService`), rather than giving every feature elevated access.

This follows the **least privilege** principle: give each part of the system only the access it needs.

## 3.4 Prisma schema and relational design

Prisma's `schema.prisma` describes models, fields, relations and enums. Prisma Client is generated from this schema.

Common patterns in the schema:

- UUID primary keys.
- Prisma camelCase fields mapped to database column/table names where needed.
- PostgreSQL-native types.
- Enums for fixed sets of values.
- Foreign keys to keep relationships valid.
- `RESTRICT` referential actions to prevent unsafe deletion of referenced records.
- Indexes to speed up common queries.
- Composite unique constraints to prevent duplicate combinations.
- Partial unique indexes for rules such as "only one active row", where `deletedAt IS NULL`.

### Soft delete vs hard delete

- **Soft delete:** set `deletedAt`; the row remains in the database but normal queries filter it out.
- **Hard delete:** physically remove the row. The guide says this is mainly used for retention/expiry jobs and selected link records.

GRC V2 uses soft deletion on many models. The reviewed migrations do not use `ON DELETE CASCADE`; deletion is controlled explicitly.

### History and JSON data

- **Append-only history:** stores past changes rather than overwriting the only record of what happened.
- **JSON/JSONB:** useful for flexible or variable-shaped data, but should not replace relational columns for important relationships.
- **Encrypted columns:** store encrypted text rather than readable sensitive values.
- **Self-referencing relation:** a row can point to an earlier row, creating a version or re-assessment chain.

## 3.5 Prisma query patterns

| Prisma feature | What it does |
|---|---|
| `findMany` | Gets multiple rows. |
| `findFirst` | Gets the first row matching a condition. |
| `findUnique` | Looks up a unique key. |
| `select` | Returns only selected fields. |
| `include` | Loads related records. |
| `_count` | Counts related records. |
| `groupBy` | Groups records for aggregation. |
| `$transaction` | Runs database operations as one transaction. |
| `$queryRaw` | Runs raw SQL when Prisma's query API is not enough. |

A transaction provides **atomicity**: either all operations succeed, or the transaction rolls back. GRC V2 uses both Prisma transaction arrays and interactive transactions.

Raw SQL is used for cases such as recursive queries and PostgreSQL's `DISTINCT ON`. Queries should be parameterized; never build SQL by directly concatenating user input.

## 3.6 Migrations and data maintenance

A migration is a versioned database change. It might create a table, add a column, add an index or change a policy.

GRC V2 uses:

- **Prisma Migrate** for schema migrations.
- Hand-written SQL migrations for RLS and database features that are not represented in the Prisma schema.
- Idempotent SQL patterns such as `IF NOT EXISTS` where appropriate.
- Window functions such as `ROW_NUMBER() OVER (PARTITION BY ...)` for deduplication.
- Seed scripts using upsert so repeated runs do not create duplicates.
- Backfill scripts for existing data, with dry-run behaviour by default.
- Database initialisation scripts for PostgreSQL extensions.
- A separate migration step/job in the delivery process.

Important distinction: RLS policies are implemented in SQL migration files; they are not fully described by the Prisma schema.

### Database patterns to remember

- Shared-schema multi-tenancy.
- Application filters plus database RLS.
- Tenant context passed through request context and the connection pool.
- Transaction-scoped context for background work.
- Least-privilege runtime and elevated migration roles.
- Soft delete, history tables and constraints.
- Parameterized raw SQL when needed.
- Forward migrations, idempotent seeds and careful backfills.

### What the reviewed implementation does not use

These are design observations, not automatically defects:

- No separate database or schema per tenant.
- No database triggers or stored functions in the reviewed migrations.
- No partitioned tables in the reviewed migration files.
- RLS is not represented inside the Prisma schema itself.
- No raised transaction isolation level was found.
- The hand-written RLS SQL files are not centrally tracked in Prisma's migration table in the same way as Prisma migrations.

---

# 04 — Authentication, authorisation and security

## 4.1 Authentication vs authorisation

- **Authentication:** proves who you are.
- **Authorisation:** decides what you are allowed to do.

Logging in successfully does not mean the user can access every record or perform every action.

## 4.2 Login and token flow

The reviewed implementation combines:

1. **Password verification:** passwords are stored using bcrypt, not as plain text.
2. **JWT access token:** a short-lived bearer token is sent with API requests.
3. **User re-check:** the JWT strategy loads the user from the database on each protected request and checks whether the user or tenant is suspended.
4. **Refresh token:** a longer-lived opaque token can be exchanged for a new access token.
5. **Rotation:** when a refresh token is used, a new one is issued and the old one is invalidated.
6. **Reuse detection:** reuse of an old refresh token can be treated as a sign of token theft and trigger revocation.

This is why a JWT is not the only source of truth for the user's current account status.

### Hashing passwords and tokens

- **bcrypt** is designed for passwords. It is deliberately slow to make large-scale guessing harder. The guide records cost factor 12 in the security summary.
- **SHA-256** is used to store hashes of high-entropy tokens, so the raw token does not need to be stored in the database.
- Password hashing and token hashing solve related but different problems. Passwords are low-entropy human choices; random tokens are designed to be hard to guess.

## 4.3 Login protection and two-factor authentication

- **Account lockout:** repeated failed login attempts can lock an account temporarily.
- **Rate limiting:** limits requests from a client/IP or a composite tracker, especially for sensitive endpoints.
- **TOTP 2FA:** a time-based one-time password generated by an authenticator app.
- The 2FA secret is encrypted.
- A typed challenge token is used during the second step of login.
- Important security changes, such as password or 2FA changes, revoke refresh sessions.
- Email invitation, verification and password-reset tokens are single-use.
- Generic error messages help prevent user enumeration (an attacker learning whether an email address exists).

## 4.4 Tenant and role authorisation

### Role-based access control (RBAC)

GRC V2 has 12 roles in a hierarchy. A role has a level. A higher-level role can pass a check that allows a lower-level role.

- `@Roles(...)` uses the role hierarchy.
- `@ExactRoles(...)` is used where only the listed roles should pass; a higher role does not automatically inherit permission.
- Actor-vs-target checks prevent a user from assigning or changing a role above their own authority.
- Some administrative actions also prevent users from targeting themselves.

### Object-level access and IDOR

**IDOR** (Insecure Direct Object Reference), also called **BOLA**, happens when an API accepts an object ID but does not check whether the caller is allowed to access that object.

Example: a user changes `/assessments/ID-A` to `/assessments/ID-B` and tries to read another organisation's assessment.

GRC V2 protects against this by scoping lookups with tenant ID, organisation ID and deletion state. If a record is outside the user's scope, the service can return `404 Not Found` rather than revealing that the record exists but is forbidden.

The database RLS policy provides another layer.

## 4.5 Encryption and secure file access

- **AES-256-GCM:** authenticated encryption used for sensitive fields and files. It protects confidentiality and detects tampering.
- **Legacy plaintext pass-through:** `decryptIfPresent` supports reading older values while the system moves toward encrypted values.
- **File encryption:** files can be encrypted before storage and decrypted when downloaded.
- **HMAC-signed download URLs:** the API creates a time-limited signature for a file request. The server checks the signature before serving the file.
- **Path traversal protection:** blocks attempts to use paths such as `../../secret-file` to escape the intended storage directory.
- **Secrets:** encryption keys and other secrets come from environment/configuration, not source code.

The guide notes that the reviewed design uses one `ENCRYPTION_KEY`; it does not describe per-tenant encryption keys or ciphertext key-versioning.

## 4.6 Safe input, output and logging

| Risk | Protection |
|---|---|
| Mass assignment | DTO whitelist and rejection of unknown fields. |
| Stored XSS | Strip HTML from selected input fields. |
| HTML injection in emails | Escape user-controlled values before inserting them into HTML. |
| CSV formula injection | Neutralise values that spreadsheet software might interpret as formulas. |
| SQL injection | Use parameterized Prisma/raw SQL and whitelist sort fields. |
| Sensitive data in logs | Redact passwords, tokens and other sensitive keys before logging/auditing. |
| Brute-force login | Account lockout plus rate limiting. |
| Cross-tenant access | Service-level scope checks plus RLS and negative security tests. |

Stripping HTML and escaping output are not the same thing:
- **Sanitising input** removes or restricts unwanted content when it enters the system.
- **Escaping output** makes data safe for the context where it will be displayed.

## 4.7 Security checklist for a new endpoint

Before shipping a new endpoint, ask:

1. Is the controller protected by the correct guards?
2. Does the route use the correct hierarchical or exact role rule?
3. Is every request field declared and validated in a DTO?
4. Does the service scope every record by tenant and, where needed, organisation?
5. Can the action change another user's role or credentials? If so, are escalation and self-targeting checked?
6. Does a sensitive security change revoke existing sessions?
7. Are sensitive text fields and files encrypted?
8. Are files authorised before a signed download URL is created?
9. Are logs and audit records free of secrets?
10. Are user values escaped for HTML/email and neutralised for CSV?
11. Does the route need stricter throttling?
12. Are there end-to-end tests for cross-tenant and cross-organisation attacks, plus a positive test proving valid access still works?

### Security patterns to remember

- Short-lived JWT plus database re-validation.
- Rotating, hashed refresh tokens with reuse detection.
- bcrypt for passwords; SHA-256 for random tokens.
- TOTP two-factor authentication.
- Hierarchical RBAC plus exact-role checks.
- Actor-vs-target checks to prevent privilege escalation.
- Tenant and organisation filters plus PostgreSQL RLS.
- AES-256-GCM encryption and HMAC-signed file URLs.
- Strict DTO validation, output escaping, parameterized SQL and log redaction.

### Security design gaps recorded by the source guide

These are observations from the reviewed snapshot, not claims about the current version:

- No access-token revocation list; the design uses short expiry and user re-checking.
- No 2FA recovery codes; an admin reset path exists.
- No per-tenant encryption keys or ciphertext key versioning.
- No Zod DTO validation; request DTOs use class-validator.
- No asymmetric JWT signing keys; the reviewed setup uses a shared secret.
- The guide did not verify reverse-proxy security headers, so it does not claim whether the proxy supplies them.

---

# 05 — Business features and workflows

GRC V2 is not just CRUD endpoints. Many records move through business workflows, and the backend controls which transitions are valid.

## 5.1 State machines

A **state machine** defines:
- the possible states of a record;
- which state changes are allowed;
- who may perform each change;
- what must be true before the change can happen.

For assessments, the guide describes nine statuses. The main lifecycle is:

`DRAFT / ASSIGNED → IN_PROGRESS → SUBMITTED → REVIEWING → FEEDBACK_PROVIDED → REMEDIATION → COMPLETED → CLOSED`

The exact transition rules and roles are enforced in the service and controller logic. Examples from the source guide:

| Transition/action | Typical role in the documented flow |
|---|---|
| Assign assessment | ORG_ADMIN |
| Start work / provide first answer | ORG_STAFF |
| Submit assessment | ORG_MANAGER |
| Start review | TENANT_REVIEWER |
| Provide feedback | TENANT_REVIEWER |
| Start remediation | ORG_ADMIN |
| Complete/finalise | TENANT_REVIEWER |
| Close | TENANT_AUDITOR |

The table is a learning summary; always check the route and service before relying on a role in a real change.

### Transition errors

The code distinguishes different kinds of invalid actions:
- **400:** invalid request or invalid state transition.
- **422:** request is valid in shape, but a business rule is not satisfied.
- **409:** conflict, such as a duplicate or conflicting operation.

## 5.2 Assessment answers, submission and scoring

- **Pre-seeding:** answer rows are created from the framework/template before the user fills them in. This gives the assessment a predictable set of questions.
- **Answer locking:** answers are locked when submitted. During remediation, only flagged answers may be unlocked.
- **Submission gates:** the backend checks required answers and required evidence before accepting a submission.
- **Completion percentage:** measures how much of the assessment has been filled in.
- **Compliance score:** measures how well the organisation meets the requirements. It is not the same as completion.

The documented scoring rules include:
- compliant = full credit;
- partially compliant = half credit;
- domain score is calculated from the relevant answers;
- overall score is the mean of domain scores;
- open critical/high issues can result in a “does not comply” verdict even if the numerical score is otherwise high.

Traffic-light/RAG bands map scores to statuses. The exact thresholds should be taken from the shared scoring code rather than memorised from an old note.

## 5.3 Findings, remediation tasks and reports

- A **finding** records a compliance problem.
- A **remediation task** describes work needed to fix a finding.
- Some findings/tasks are created automatically from audit feedback or critical results.
- Parent findings and child remediation items can have completion roll-ups.
- A duplicate-work guard prevents more than one active task for the same question in the relevant scope.
- Task status changes follow their own transition rules; some actions are restricted to the assignee.

### Reports

- A draft report can be recalculated as assessment data changes.
- Finalisation happens in a transaction so the final state is consistent.
- Once finalised, the report acts as a read-only snapshot.
- A later re-assessment is linked to the previous assessment rather than overwriting its history.

## 5.4 Risk register

The risk register tracks risks and how they are treated.

- **Inherent risk:** risk before controls or treatment.
- **Residual risk:** risk remaining after controls or treatment.
- Ratings are computed from likelihood and impact using shared logic.
- Risk changes create history snapshots.
- A heatmap groups risks into buckets and counts them.

The key idea: calculated ratings should use one shared function, not slightly different formulas in different endpoints.

## 5.5 Frameworks, controls and evidence

Frameworks organise compliance requirements.

A typical framework tree is:

`Domain → Control → Question`

- **Global framework:** shared catalogue content, not owned by one tenant.
- **Private framework:** content owned by a tenant.
- Tree-walking logic supports operations such as checking duplicates and exporting the framework.
- Question types can define default evidence requirements.
- Evidence records represent uploaded or linked proof.

### Control mapping and Mapping Sets

Organisations may use multiple frameworks that ask similar things. Control mapping connects related controls.

- Pairwise mapping stores links between two controls.
- The newer **Mapping Set** model uses a central set as a hub. Controls connect to the set rather than creating a large web of pairwise links.
- The database and service rules limit which controls can belong to a set.
- Tenant ownership is derived and checked.
- Evidence reuse is a reference to existing evidence, not a copy.
- The backend checks whether evidence is still eligible before allowing reuse.
- Coverage dashboards aggregate mapped and reusable controls.

This model makes cross-framework mapping easier to reason about and reduces duplicate relationships.

## 5.6 Policies, versions and quotas

- Policy versions are created through an approval process.
- Approved documents are treated as immutable snapshots.
- A version chain uses a root ID and parent/version information to connect re-uploads.
- Quota checks compare usage with the tenant's plan/subscription limits.
- The source guide notes quota enforcement can fail open in the reviewed implementation; understand this as a specific implementation detail, not a universal recommendation.

## 5.7 Other domain patterns

- **Side effects after writes:** email, notifications and activity/audit logging may happen after the main database write.
- **Per-tenant scheduled scans:** scheduled work loops through tenants and applies the right tenant context.
- **Comments:** can include severity and visibility rules, including internal-only comments.
- **Shared constants/enums:** domain rules and status values are kept in shared locations to reduce inconsistent copies.
- **Evidence expiry:** scheduled work can update evidence when its validity date passes.
- **Sequential codes:** human-readable IDs such as `RISK-0001` are generated using scoped counters.

---

# 06 — Queues, integrations, observability, tests and delivery

## 6.1 Background jobs with Bull and Redis

A queue lets the API accept work now and process it later. This is useful for reports, scans and other work that may take longer than an HTTP request should.

Basic flow:

1. A service adds a job to a Bull queue.
2. Redis stores the queued job.
3. A processor/worker picks it up.
4. The worker performs the task.
5. The job succeeds or fails; retry rules decide what happens next.

### Queue patterns used in GRC V2

- **Producer:** adds a job with `queue.add(...)`.
- **Processor:** receives and handles the job.
- **Small payloads:** jobs generally pass IDs and required context, not large database objects.
- **Retries:** jobs can retry with backoff, meaning the wait grows between attempts.
- **Final failure handling:** a failed-job handler records the failure.
- **Database job status:** some workflows also store status in a database row so the UI can poll progress.
- **Duplicate-trigger guard:** prevents the same operation from starting while it is already running.
- **Stale-job healing:** detects jobs that appear stuck and can reset them after a timeout.
- **Tenant context:** workers must set tenant context explicitly before accessing tenant-protected data.
- **Scheduled jobs:** Nest's scheduler runs recurring tasks such as reminders, scans and retention.
- **Retention:** old logs/records can be archived or deleted according to retention rules.

The reviewed snapshot has five Bull queues, but only three have processors. Do not assume every queue has a worker.

## 6.2 Integrations

### Provider/adapter pattern

External services are accessed through interfaces. The rest of the app depends on the interface rather than a specific vendor.

Examples:
- Storage interface: local disk or S3.
- AI interface: Gemini provider selected through configuration.
- GitHub integration checks: separate strategy classes run by an orchestrator.

This makes implementations easier to replace and mock in tests.

### File storage

- The storage provider hides whether files live on local disk or S3.
- S3 clients can be created lazily when needed.
- Server-side encryption can be enabled for stored objects.
- File access should go through authorised application flows, not by exposing internal storage paths.

### Email

The email service sends messages through SMTP/Nodemailer and templates. Tenant branding can affect sender details and message presentation.

### AI provider

- The AI provider interface hides the model vendor.
- The provider returns structured output rather than arbitrary text wherever the workflow expects a defined shape.
- Documents can be normalised before being sent to the AI provider.
- AI token usage is recorded in a ledger for metering and reporting.

### Document normalisation

Different file types need different extraction paths. The documented normalizer converts DOCX to text and passes PDF through its relevant path. Do not assume every PDF is converted in the same way as DOCX.

### GitHub OAuth

The OAuth 2.0 authorisation-code flow connects a user's GitHub account:
1. Create a one-time `state` value.
2. Store it in Redis with an expiry.
3. Redirect the user to GitHub.
4. GitHub sends the user back with a code and state.
5. Validate the state.
6. Exchange the code for a token.
7. Store the connection securely.

The state value helps prevent CSRF attacks during the OAuth flow.

### External HTTP APIs

Safe API calls should use:
- timeouts;
- bounded pagination;
- rate-limit handling;
- response validation;
- useful error handling;
- careful logging without secrets.

### Stripe checkout and webhooks

- Stripe Checkout handles subscription/payment flows.
- Webhooks notify the backend about payment/subscription events.
- The backend verifies the webhook signature using the raw request body.
- The webhook updates local subscription state.

The source guide notes that the reviewed implementation did not have event-ID deduplication for webhooks. Do not claim it had a complete idempotency ledger.

### Redis has more than one job

Redis is used for:
- Bull queue storage;
- rate-limit counters;
- temporary OAuth state;
- cache/shared state with TTLs.

A TTL (time to live) makes a key expire automatically after a period.

## 6.3 Report generation

Different report types use separate generator classes. This is a strategy-style design: the report service chooses the correct generator for the requested report type.

The reviewed snapshot contains six report generators, including PDF and XLSX output paths.

## 6.4 Logs, audit and notifications

The guide separates three record streams:

- **Activity log:** records user-facing actions and activity.
- **Audit log:** records important changes, often including before/after information.
- **Notifications:** tells users that something needs their attention.

These are not interchangeable. A notification is not a full audit trail, and an audit record is not necessarily something the user needs to see.

Other patterns:
- Retention periods are configurable.
- Recurring notifications use upsert-style logic to avoid creating duplicates.
- Worker logs include useful context such as job IDs and tenant IDs.
- Sensitive values should be redacted.

## 6.5 Testing

### Unit tests

Unit tests focus on one class or method. Dependencies such as Prisma, storage, email or AI providers are replaced with mocks/fakes.

Nest's testing module can build the class with test providers, allowing business logic to be tested without real external services.

### End-to-end (E2E) tests

E2E tests exercise the real HTTP application and can use real PostgreSQL and Redis infrastructure. They check that multiple layers work together.

Examples of important security E2E tests:
- User from tenant A cannot read tenant B's record.
- User from organisation A cannot read organisation B's record.
- A permitted user can still read their own record (positive control).

### Test isolation

Tests use dedicated configuration and database/Redis settings so test runs do not affect development or production data.

The guide's snapshot reports about 900 unit-test cases and 66 E2E tests. It also notes that CI did not enforce a test gate in the reviewed snapshot; verify the current pipeline before saying tests block deployment.

## 6.6 Docker and deployment

### Multi-stage Docker build

A multi-stage build separates:
1. dependency installation;
2. application build;
3. small runtime image.

The runtime image can run as a non-root user and does not need all build tools.

### Docker Compose profiles

Compose files can separate infrastructure, app services and migration jobs. A migration profile allows schema changes to run as a distinct step.

### CI pipeline

The pipeline uses path filtering so only affected services need to be built. Image tags identify the version/environment being deployed.

### Deployment flow

The documented deployment process includes:
1. Build the image.
2. Render environment configuration from HashiCorp Vault.
3. Run database migrations before restarting the API.
4. Roll out the new container.
5. Check whether the service starts and remains healthy.
6. Use the previous image tag as a rollback option if needed.

A migration can change the database before the new application starts. That is why migrations should be compatible with both the old and new application versions during a rollout.

### Backward-compatible rollout

A safe pattern is:
1. Add a new nullable column or new structure.
2. Deploy code that can handle old and new data.
3. Backfill old records if needed.
4. Switch reads/writes to the new structure.
5. Remove old support only in a later release.

The source guide highlights tolerant readers such as decrypt-if-present and hash-then-raw patterns. These allow a transition without breaking older data.

### Environment configuration

Development and production may have different settings. Secrets are rendered from Vault at deployment time rather than committed to source control.

The guide notes a difference between the intended database-role design and what the deployment pipeline rendered. Treat this as a review finding from the source snapshot and verify current deployment configuration before relying on it.

### Spec-driven workflow

The project uses a spec-first process:
1. Write the expected behaviour and acceptance criteria.
2. Review the design and affected areas.
3. Implement the change.
4. Test it.
5. Record verification and status.

This reduces the chance of making a change without understanding its impact.

## 6.7 Lessons from V1 to V2

The project documents a move from Go/MongoDB in V1 to PostgreSQL in V2. The reviewed repository did not contain the V1 implementation or a V1 data migration; the following are lessons recorded in the V2 specs:

- V1 stored related IDs inside documents; V2 uses relational tables and foreign keys.
- V1 relied on application code for some uniqueness rules; V2 uses database constraints to protect against concurrent duplicates.
- V1 passed organisation IDs around without consistently applying them in queries; V2 uses organisation-aware RLS.
- V2 stores evidence provenance through explicit link records rather than relying on free-text logs.
- Evidence reuse is checked through indexed relationships and is never automatic.

In simple terms: V2 puts more consistency and access-control rules into PostgreSQL instead of trusting application code alone.

---

# 07 — Glossary

| Term | Simple meaning |
|---|---|
| API | A way for software systems to communicate. |
| NestJS | A TypeScript framework for building server-side applications. |
| Module | A group of related NestJS providers and controllers. |
| Controller | Handles HTTP routes and delegates work. |
| Service | Contains application/business logic. |
| Provider | A class or value NestJS can inject. |
| Dependency injection | Supplying a class with the objects it needs. |
| DTO | A class describing and validating request data. |
| Pipe | Validates or transforms input before a handler. |
| Guard | Decides whether a request may continue. |
| Interceptor | Wraps request handling before and after the handler. |
| Middleware | Runs early in the HTTP request pipeline. |
| Prisma | ORM used to query PostgreSQL with generated TypeScript APIs. |
| ORM | Maps application objects to relational database data. |
| PostgreSQL | Relational database used by GRC V2. |
| RLS | Database rules that control which rows a session can access. |
| Tenant | A customer/company using the SaaS platform. |
| Organisation | A unit inside a tenant. |
| Multi-tenancy | Multiple customers share one application while their data stays separated. |
| `USING` | RLS condition controlling which existing rows are visible/targetable. |
| `WITH CHECK` | RLS condition controlling which new/updated rows are allowed. |
| Connection pool | Reusable database connections. |
| Transaction | A group of DB operations that succeed or fail together. |
| Migration | A versioned database schema change. |
| Seed | Script that inserts initial/reference data. |
| Backfill | Script that updates existing records with new data. |
| Soft delete | Marks a row deleted without physically removing it. |
| Foreign key | Database rule requiring a related record to exist. |
| Unique constraint | Prevents duplicate values/combinations. |
| Partial unique index | Uniqueness rule that applies only to rows matching a condition. |
| JWT | Signed token used to carry authentication claims. |
| Access token | Short-lived token used to call protected APIs. |
| Refresh token | Token used to obtain a new access token. |
| Token rotation | Replacing a refresh token when it is used. |
| TOTP | Time-based one-time password from an authenticator app. |
| RBAC | Role-based access control. |
| IDOR/BOLA | Accessing an object without checking whether the caller owns/is allowed to use it. |
| bcrypt | Slow password-hashing algorithm. |
| SHA-256 | Cryptographic hash function. |
| AES-256-GCM | Authenticated encryption algorithm. |
| HMAC | Keyed hash used to verify message authenticity. |
| Sanitisation | Removing or restricting unsafe input. |
| Escaping | Encoding data so it is safe in a specific output context. |
| Mass assignment | Accepting fields the caller should not be allowed to set. |
| XSS | Cross-site scripting; injecting executable browser content. |
| Queue | Holds work to be processed asynchronously. |
| Worker/processor | Code that consumes and handles queued jobs. |
| Backoff | Increasing the delay between retries. |
| Idempotency | Repeating an operation does not create an unintended extra effect. |
| OAuth | Standard for granting an application access to another service. |
| Webhook | HTTP request sent by an external service when an event happens. |
| Redis | In-memory data store used for queues, counters and temporary state. |
| TTL | Time until a stored key expires. |
| Stripe | Payment/subscription service. |
| S3 | Object storage service. |
| Adapter pattern | Hides a provider's specific API behind a common interface. |
| Strategy pattern | Selects one implementation from multiple interchangeable algorithms. |
| Audit log | Record of important system changes/actions. |
| E2E test | Test that exercises multiple application layers together. |
| CI/CD | Automated build, test and deployment pipeline. |
| Vault | Secret-management system. |
| Expand/contract | Safe migration approach that supports old and new application versions during rollout. |

---

# 08 — Interview questions and short answers

## API and NestJS

**1. What is NestJS?**  
A TypeScript framework for building structured server-side applications. It provides modules, controllers, providers, dependency injection, guards, pipes and interceptors.

**2. What is the difference between a controller and a service?**  
A controller handles HTTP details and calls the service. The service contains the business rules and application logic.

**3. What is dependency injection?**  
A class declares what it needs, and the framework supplies those dependencies. This makes implementations easier to replace and test.

**4. What is a DTO?**  
A Data Transfer Object describes the expected shape of request data and carries validation rules.

**5. What does the global ValidationPipe do?**  
It converts request data into DTO instances, validates fields, rejects unknown properties and returns a client error when input is invalid.

**6. What is a guard?**  
A guard decides whether a request is allowed to reach the route handler. JWT and role guards are examples.

**7. What is an interceptor?**  
It wraps the handler, allowing shared work before and after it runs. GRC V2 uses interceptors for tenant context and response formatting.

**8. Why use AsyncLocalStorage?**  
It carries request-specific context, such as request ID and tenant information, through asynchronous calls without passing it manually through every function.

**9. Why use provider tokens and factories?**  
They let the app depend on an interface and choose a real implementation from configuration, such as local storage or S3.

**10. Why does GRC V2 not use a repository layer?**  
The reviewed design uses Prisma directly in services because Prisma already provides typed data access. The trade-off is that services depend on Prisma query shapes.

## Database and PostgreSQL

**11. What is multi-tenancy?**  
One application serves multiple customers while keeping each customer's data isolated.

**12. What is RLS?**  
Row-Level Security is a PostgreSQL feature that applies access rules to individual rows.

**13. Why use both service filters and RLS?**  
Service filters express the intended query scope; RLS is a second database-enforced barrier if an application query misses a condition.

**14. How does GRC V2 pass tenant context to PostgreSQL?**  
The request interceptor stores tenant/organisation IDs in AsyncLocalStorage. The tenant-aware connection pool sets PostgreSQL session settings, and RLS policies read them.

**15. How do background jobs get tenant context?**  
They explicitly set it with tenant-context helpers because they do not have a normal HTTP request.

**16. What is the difference between `USING` and `WITH CHECK`?**  
`USING` controls which existing rows can be accessed; `WITH CHECK` controls which row values can be inserted or updated.

**17. What is a transaction?**  
A group of database operations treated as one unit. If one operation fails, the transaction can roll back the others.

**18. What is a partial unique index?**  
A unique index that applies only to rows matching a condition, such as active rows where `deletedAt IS NULL`.

**19. What is soft deletion?**  
Marking a row as deleted instead of physically removing it, usually with a `deletedAt` field.

**20. Why use raw SQL with Prisma?**  
For database features or queries that are awkward to express through Prisma, such as recursive CTEs or `DISTINCT ON`. Inputs must remain parameterized.

## Authentication and security

**21. What is the difference between authentication and authorisation?**  
Authentication verifies identity; authorisation checks permissions.

**22. What is a JWT?**  
A signed token carrying claims that the server can verify. GRC V2 also re-checks the user in the database on protected requests.

**23. Why use refresh-token rotation?**  
Each refresh replaces the old token. Reuse of an invalidated token can indicate theft and trigger revocation.

**24. Why bcrypt for passwords?**  
It is deliberately slow and salted, making large-scale password guessing more expensive.

**25. Why hash refresh tokens?**  
The database does not need the original random token. If the database leaks, stored hashes do not directly reveal the usable tokens.

**26. What is TOTP?**  
A time-based one-time code generated by an authenticator app. It adds a second factor beyond the password.

**27. What is RBAC?**  
Role-Based Access Control: permissions are assigned through roles.

**28. What is IDOR?**  
A broken access-control issue where changing an object ID lets a user access another user's data.

**29. How does GRC V2 reduce IDOR risk?**  
It scopes lookups by tenant and organisation, uses RLS, and tests cross-scope access.

**30. Why return 404 instead of 403 for an out-of-scope record?**  
It can avoid revealing that the record exists.

**31. What is AES-GCM?**  
An authenticated encryption mode that protects data confidentiality and detects tampering.

**32. What is HMAC used for?**  
It verifies that a message or URL signature was created by someone holding the secret key and was not changed.

**33. What is mass assignment?**  
When an API accepts unexpected fields and lets a client change properties it should not control. DTO whitelisting helps prevent it.

**34. What is the difference between sanitising and escaping?**  
Sanitising cleans or restricts input. Escaping encodes data for a specific output context, such as HTML.

## Domain workflows

**35. What is a state machine?**  
A defined set of states and allowed transitions, often with rules about who can make each transition.

**36. Why lock answers after submission?**  
It preserves the submitted assessment state. Only specifically flagged answers are unlocked during remediation.

**37. Is completion percentage the same as compliance score?**  
No. Completion measures how much work is filled in; compliance measures how well requirements are met.

**38. Why finalise reports as snapshots?**  
A final report should preserve what was approved at that time instead of changing silently when source data changes later.

**39. What is a Mapping Set?**  
A hub that connects related controls across frameworks without requiring every control to link directly to every other control.

**40. Why reference reused evidence instead of copying it?**  
A reference preserves provenance and avoids creating duplicate evidence records. Eligibility is checked again before reuse.

## Queues, integrations and delivery

**41. Why use a queue?**  
To move slow or retryable work out of the HTTP request, improving responsiveness and allowing background processing.

**42. What is exponential backoff?**  
A retry strategy where the wait between attempts increases after each failure.

**43. Why pass IDs in job payloads?**  
IDs keep payloads small and let the worker load the latest required data from the database.

**44. What is the adapter pattern?**  
A common interface hides provider-specific details, such as local disk versus S3.

**45. Why verify Stripe webhook signatures?**  
To confirm the request really came from Stripe and was not forged or altered.

**46. What is OAuth state used for?**  
It links the callback to the original authorisation request and helps prevent CSRF.

**47. What is the difference between unit and E2E tests?**  
Unit tests isolate one class or function with mocks. E2E tests exercise the real application flow across multiple layers.

**48. Why use multi-stage Docker builds?**  
They keep build tools out of the final runtime image and can make the image smaller and safer.

**49. Why run migrations before restarting the app?**  
The new code may depend on the new schema. The migration step prepares the database before the new application version starts.

**50. What is a backward-compatible migration?**  
A change that allows old and new application versions to work during a rollout, usually by adding first and removing old structures later.

---

# 09 — CV stories and project examples

Use these as starting points, not as claims to copy blindly. Only describe work you personally did and replace placeholders with verified numbers.

## Story 1: Multi-tenant data isolation

**Situation:** A compliance platform serves multiple tenants and organisations.  
**Task:** Prevent one customer or organisation from accessing another's data.  
**Action:** Used tenant/organisation filters in services and PostgreSQL RLS policies driven by session context. Added tenant context through AsyncLocalStorage and a tenant-aware connection pool.  
**Result:** Data isolation is enforced at both application and database layers. Add a measured result only if you have one.

**Interview follow-up:** How does a background worker set tenant context without an HTTP request?

## Story 2: Authentication and session security

**Situation:** The platform needs secure login and session management.  
**Task:** Protect accounts and support session invalidation.  
**Action:** Used bcrypt password hashing, short-lived JWT access tokens, rotating hashed refresh tokens, reuse detection, account lockout and TOTP 2FA.  
**Result:** The design supports stronger account protection and session revocation after security changes.

**Interview follow-up:** Why re-check the user in the database if the JWT is signed?

## Story 3: Preventing privilege escalation and IDOR

**Situation:** Users have different levels of authority across tenants and organisations.  
**Task:** Stop users from accessing other people's records or granting excessive permissions.  
**Action:** Used role hierarchy, exact-role checks, actor-vs-target comparisons, tenant/organisation-scoped lookups and RLS. Added negative E2E tests for cross-scope access.  
**Result:** Permission checks cover both the action and the specific record being accessed.

**Interview follow-up:** Why is checking only the user's role not enough?

## Story 4: Assessment workflow

**Situation:** Compliance assessments move through drafting, submission, review, remediation and closure.  
**Task:** Keep transitions and scoring consistent.  
**Action:** Used allowed-source status sets, role checks, answer locking, submission gates, derived findings/tasks and shared scoring logic.  
**Result:** The backend controls which transitions are valid and preserves the final report state.

**Interview follow-up:** Why separate completion percentage from compliance score?

## Story 5: Background reports and scheduled work

**Situation:** Report generation and scans can take longer than a normal HTTP request.  
**Task:** Process them reliably outside the request cycle.  
**Action:** Used Bull queues on Redis, worker processors, retry/backoff settings, database status rows, tenant context and stale-job handling.  
**Result:** Long-running work can run asynchronously and expose progress through stored status.

**Interview follow-up:** How do you stop a worker from processing another tenant's data?

## Story 6: Framework control mapping

**Situation:** Organisations may use multiple compliance frameworks with overlapping controls.  
**Task:** Map related controls and support evidence reuse.  
**Action:** Used a Mapping Set hub model, database constraints, tenant checks and server-side evidence eligibility checks.  
**Result:** The model reduces pairwise mapping complexity and keeps evidence reuse traceable.

**Interview follow-up:** Why is a hub model easier to maintain than a full mesh of pairwise links?

## Story 7: Delivery and safe database changes

**Situation:** Backend releases include application and database changes.  
**Task:** Deploy without breaking running services.  
**Action:** Used multi-stage Docker builds, path-filtered CI, Vault-rendered configuration, a migration pre-step, health/crash-loop checks and image-tag rollback.  
**Result:** The delivery process separates migration from application rollout and supports rollback to a previous image.

**Interview follow-up:** Why should database migrations be backward-compatible?

## CV bullet examples

Adapt only to work you actually performed:

- Built and maintained NestJS APIs using modular architecture, dependency injection, DTO validation and service-layer business logic.
- Implemented multi-tenant data access using Prisma, PostgreSQL and Row-Level Security.
- Worked with JWT authentication, refresh-token rotation, bcrypt password hashing and TOTP-based two-factor authentication.
- Implemented role-based and object-level authorisation across tenant and organisation boundaries.
- Worked with PostgreSQL migrations, transactions, indexes, constraints and soft-delete patterns.
- Integrated background processing with Bull and Redis for reports and scheduled workflows.
- Worked with external integrations including Stripe, GitHub OAuth, S3, SMTP and an AI provider interface.
- Added unit and end-to-end tests using mocked providers and real database/Redis test infrastructure.
- Worked with Docker, GitHub Actions and Vault-based environment configuration.

---

# 10 — Suggested learning plan

Study one topic at a time. Try to explain each concept without looking at the guide, then inspect the relevant code.

| Week | Topic | Practical exercise |
|---|---|---|
| 1 | NestJS request pipeline and DI | Trace one endpoint from controller to service. |
| 2 | DTOs, pipes, guards and interceptors | Create a small DTO and explain how validation runs. |
| 3 | PostgreSQL relations and Prisma | Draw the tables and relationships for one feature. |
| 4 | RLS and tenant context | Explain how tenant IDs reach PostgreSQL. |
| 5 | Transactions, constraints and indexes | Find one transaction and one concurrency-protecting constraint. |
| 6 | JWT, refresh tokens and password storage | Draw the login and refresh flow. |
| 7 | RBAC, IDOR and privilege escalation | Explain how a cross-tenant request is rejected. |
| 8 | Encryption and signed URLs | Explain field encryption and secure file downloads. |
| 9 | Assessment state machine and scoring | Draw the assessment lifecycle and its role rules. |
| 10 | Queues, retries and scheduled jobs | Trace one report job from producer to processor. |
| 11 | Integrations and tests | Explain one integration and its unit/E2E tests. |
| 12 | Docker, CI/CD and rollout safety | Draw the deployment flow, including migrations. |

### A 30-minute weekly habit

- 10 minutes: read one concept.
- 10 minutes: find it in the code and trace the flow.
- 5 minutes: explain it out loud without reading.
- 5 minutes: answer one interview question.

---

# 11 — Comparing the three backend projects

## One-line summary

| Project | What it does | Backend approach |
|---|---|---|
| FreightConx | Marketplace for posters, drivers, parcels and payments. | NestJS with Supabase/PostgreSQL, RLS, SQL functions/triggers, Stripe Connect and real-time features. |
| SBR Success | Data product built from ASIC weekly files. | Python ETL, Supabase/PostgreSQL, SQL views/functions and a TypeScript service layer. |
| GRC V2 | Multi-tenant governance, risk and compliance platform. | NestJS, Prisma, PostgreSQL RLS, tenant-aware connection pool, authentication, workflows and queues. |

## Shared concepts

| Concept | FreightConx | SBR Success | GRC V2 |
|---|---|---|---|
| RLS | Policies per role | RLS for API/ETL roles | RLS driven by tenant context |
| Elevated access | Service/admin client | ETL service role | Separate elevated auth/migration access |
| Migrations | Forward-only changes | Forward-only changes | Prisma + hand-written RLS SQL |
| Soft delete | Used for selected records | Soft flags for selected data | Used across many models |
| Constraints/indexes | Used for data correctness | Used for query/data integrity | Used for uniqueness and concurrency rules |
| Triggers/functions | Used | Used | Not found in reviewed migration snapshot |
| State machines | Payments and verification | Pipeline/release stages | Assessments, tasks and reports |
| Audit trail | Database-trigger-based patterns | Staging/audit records | Application-written audit/activity logs |
| Object access | Ownership and IDOR checks | Service/data-access rules | Tenant/org scope plus RLS |
| Scheduled work | Cron and database scheduling | Weekly ETL | Nest cron and retention/scans |
| Tests | Unit and integration tests | Python/TypeScript and pgTAP | Jest unit and E2E tests |
| Delivery | Safe staged changes | Verify dev before production | Docker, CI, Vault and migration pre-step |

## What is especially new in GRC V2?

- Prisma with a custom driver adapter and tenant-aware connection pool.
- AsyncLocalStorage for per-request context.
- Hierarchical tenancy: platform → tenant → organisation → department → user.
- Twelve-role hierarchy with exact-role checks and escalation protection.
- JWT re-validation and rotating hashed refresh tokens.
- TOTP two-factor authentication.
- AES-256-GCM encryption and HMAC-signed file URLs.
- Bull queues on Redis with tenant-aware workers.
- AI provider abstraction and usage ledger.
- GitHub OAuth state handling.
- PDF/XLSX report generator strategies.
- Complex assessment, remediation, risk and control-mapping workflows.
- Vault-based configuration and migration-aware deployment.

## Important differences and limitations recorded in the source snapshot

The projects use different mechanisms to solve similar problems:

- FreightConx and SBR use more database-side functions/triggers; GRC V2 puts most business rules in NestJS services and uses RLS for row access.
- GRC V2's reviewed snapshot had no SQL triggers/functions/views in its migrations.
- The guide did not find a distributed lock for scheduled jobs.
- The reviewed Stripe webhook flow did not have event-ID deduplication.
- There was no queue for email in the described implementation.
- The guide noted that CI did not enforce a test gate at that snapshot.
- Some deployment/database-role behaviour needed verification against the actual deployed configuration.

Do not present these snapshot findings as current facts without checking the current repository and deployment.

## What the V1-to-V2 database change means

The V2 specs describe these lessons:

- Related IDs moved from arrays inside MongoDB documents to relational tables and foreign keys.
- Uniqueness rules moved from application-only checks to database constraints, which also protect against simultaneous requests.
- Organisation isolation became an explicit database-enforced rule through RLS.
- Evidence provenance is stored in relationship records rather than inferred from free-text logs.
- Evidence reuse remains a reference, not an automatic copy.

**In one sentence:** V1 relied more on application code to keep data consistent; V2 uses PostgreSQL relationships, constraints and RLS to enforce more of those rules.

## Your overall backend experience across the projects

- **FreightConx:** API development, marketplace workflows, payments, notifications and real-time features.
- **SBR Success:** data ingestion, ETL, PostgreSQL, SQL views/functions and data-quality safeguards.
- **GRC V2:** multi-tenant SaaS, security, authentication, complex workflows, queues, integrations and deployment.

Together, these projects show experience across API engineering, database-centred systems, data pipelines, security, integrations and delivery.

---

## Final reminder

This is a simplified learning guide, not a replacement for the source code. When discussing implementation details in an interview or changing the system, verify the current code and tests. The original guide's file paths and line references were checked against commit `ffc0249`; later changes may have moved or changed them.

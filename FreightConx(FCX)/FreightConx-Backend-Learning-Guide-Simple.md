# FreightConx Backend Learning Guide — Simple Version

A plain-English guide to the backend architecture, database, security, integrations, and delivery practices used in FreightConx.

> **Source scope:** This guide is based on the repository snapshot recorded in the original guide: branch `main`, commit `778d00f` (PR #183, 17 November 2026). It describes that snapshot, not necessarily the current live system. File paths are relative to the repository root.
>
> **Important:** Some details in the original guide are marked *inferred* or *not verified*. Those are kept as caveats. Do not present an assumption as a confirmed fact in an interview.

## How to use this guide

- Read sections 1–5 to understand how the backend works.
- Use the glossary when you meet an unfamiliar term.
- Practise the interview questions by answering aloud.
- Use the project stories and CV bullets only when they accurately describe your own contribution.
- The repository was inspected read-only; this guide does not mean the code was changed.

## Contents

1. API architecture and request flow
2. PostgreSQL and Supabase
3. Authentication, authorization, and security
4. Integrations and backend features
5. Migration, testing, and deployment
6. Glossary
7. Interview questions
8. Project stories and CV bullets
9. What to learn next

---

# 1. API architecture and request flow

## 1.1 What the backend looks like

FreightConx uses a **NestJS API** in front of **Supabase/PostgreSQL**.

- NestJS receives HTTP requests and coordinates the work.
- Controllers define routes and pass requests to services.
- Services contain business rules and call Supabase.
- PostgreSQL stores the data and enforces important rules.
- Row-level security (RLS), database constraints, and SQL functions protect the data even when a request does not come through the NestJS API.

The project has 24 feature modules and five shared integration modules: Supabase, Stripe, S3, Firebase, and Twilio.

**Main idea:** The API is the gateway, but PostgreSQL is the final source of truth for data access and database rules.

## 1.2 Follow one real request

Example: a driver accepts a job.

`POST /api/v1/jobs/:jobId/accept`

The request includes the driver's Supabase JWT in the `Authorization: Bearer ...` header.

1. **App starts:** `main.ts` loads secrets, imports `AppModule`, sets the `api` prefix and version `1`, and registers global validation and exception handling.
2. **Middleware runs:** one middleware creates or reuses an `X-Request-ID`; another starts timing the request and logs a summary when it finishes.
3. **Nest matches the route:** the global prefix, API version, controller name, and route method form the final URL.
4. **Guards check access:**
   - `SupabaseJwtGuard` checks the JWT with Supabase Auth. It attaches the user and a Supabase client using that user's token.
   - `RolesGuard` checks the user's role. This route requires `driver`.
   - A missing/invalid login gives 401. A valid user with the wrong role gets 403.
5. **Pipe validates input:** `JobIdParamDto` checks that `jobId` is a UUID. Invalid input gets 400.
6. **Controller delegates:** the controller extracts the user and validated parameter, then calls `JobsService.acceptJob()`.
7. **Service applies the rules:**
   - It checks whether the job has been paid. This read uses the admin client because RLS does not yet let the driver see that payment.
   - It updates the job only if its status is still `available`, assigning the current driver.
   - If another driver accepted it first, the update affects no row and the service returns a normal failure response.
   - A unique-index error means the driver already has another active job.
   - Unexpected database errors are logged internally and returned as a safe 503.
8. **Response returns:** success uses `AcceptJobResponseDto`. A job that is no longer available is returned as HTTP 200 with `success: false`; it is treated as an expected business outcome, not a server crash.
9. **Logging finishes:** the request logger records the method, path, status, duration, and request ID. The exception filter logs thrown errors with the same ID.

### Request flow to remember

```text
Client
  -> Middleware (request ID and timing)
  -> Guards (JWT and role)
  -> Pipes (input validation)
  -> Controller (HTTP handling)
  -> Service (business rules)
  -> Supabase client
  -> PostgreSQL (RLS, constraints, functions, triggers)
  -> DTO response

If code throws:
  -> Global exception filter
  -> Safe HTTP response + internal log
```

## 1.3 Main NestJS building blocks

| Concept | Plain-English meaning | How FreightConx uses it |
|---|---|---|
| **Module** | A folder/box for one feature and its dependencies. | Feature modules group controllers, services, and DTOs. `JobsModule` also imports `DriverPinModule`. |
| **Global module** | A shared module that does not need to be imported by every feature. | Supabase, Stripe, S3, Firebase, and Twilio integrations are global. Use this mainly for shared infrastructure. |
| **Controller** | The front desk: receives HTTP requests and calls the right service. | `JobsController` declares routes, guards, status codes, and Swagger documentation. It should stay thin. |
| **Service / provider** | The place where the actual work and business rules live. | `JobsService` handles job operations and receives its dependencies through its constructor. |
| **Dependency injection (DI)** | A framework supplies a class with the objects it needs. | Nest creates services and supplies `ConfigService`, `SupabaseService`, and other providers. Tests can pass fake dependencies. |
| **Layered architecture** | Each layer has one job. | Controller handles HTTP; service handles rules; Supabase/Postgres handles data. There is no ORM or repository layer. |
| **DTO** | A description of the request or response data shape. | DTOs validate incoming values and map database rows into safe API responses. |
| **Validation pipe** | Checks and converts input before the handler runs. | A global class-validator pipe is used, with a small Zod pipe for selected schemas. |
| **Guard** | Decides whether a request is allowed to continue. | JWT, role, throttling, internal-trigger, and Twilio-signature guards are used. |
| **Custom decorator** | A reusable `@Something` annotation. | `@Roles()` stores role metadata; `RolesGuard` reads it. `@CurrentUser()` extracts the user from the request. |
| **Interceptor** | Wraps a handler before/after it runs; useful for transforming or timing responses. | There are no custom interceptors. Built-in file-upload interceptors are used. Responses are not wrapped in a common envelope to avoid breaking clients. |
| **Middleware** | Runs early for requests, before Nest's route handling. | Adds the request ID and records request timing. |
| **Exception filter** | Controls how thrown errors become HTTP responses and logs. | The global filter logs 4xx/5xx errors while keeping technical details out of client responses. |
| **ConfigService** | One typed way to read environment settings. | A Zod schema validates configuration when the app starts. |
| **Shared service** | Reusable code that multiple features can call. | Vendor SDKs are wrapped in shared services; common guards, helpers, and test fakes live in `common/`. |
| **Logging** | Records what happened so issues can be investigated. | Nest Logger is used; production logs are JSON and include request IDs. |
| **Request lifecycle** | The order in which request-handling steps run. | Middleware → guards → pipes → handler/service → response; filters handle thrown errors. |

### DTO validation: two styles

FreightConx uses both:

- **class-validator:** DTO classes with decorators such as `@IsUUID()` and `@IsIn()`.
- **Zod:** schemas used with a small custom `ZodValidationPipe`.

The global validation pipe uses:

- `whitelist: true` — removes fields not declared in the DTO.
- `forbidNonWhitelisted: true` — rejects requests containing unknown fields.
- `transform: true` — converts values to their declared types where possible.

The two styles coexist; the original guide says there is no plan to consolidate them.

### Guards: the five types

- `SupabaseJwtGuard`: verifies the user and attaches a token-scoped Supabase client.
- `RolesGuard`: checks the role declared by `@Roles()`.
- `UserThrottlerGuard`: rate-limits by user ID.
- `InternalTriggerGuard`: checks a shared-secret header from database-trigger calls.
- `TwilioSignatureGuard`: verifies that a callback really came from Twilio.

### Configuration

The `envSchema` Zod schema lists 82 settings, including types and defaults. The app validates them at startup and refuses to start if configuration is invalid.

- Services read settings through typed `ConfigService`.
- Local development uses `.env`.
- In production, a loader reads a Secrets Manager JSON before Nest starts.
- Secrets and tunable values should not be scattered through the code.

### Errors

There are three main layers:

1. Services throw Nest HTTP exceptions for expected HTTP errors, such as 404 or 409.
2. `unwrapSupabaseResult()` handles Supabase errors. It logs database details internally and returns a safe generic 503 for unexpected failures.
3. `GlobalExceptionFilter` catches thrown errors and logs them with the request ID.

Some business outcomes are not treated as errors. For example, a job being taken by another driver can return HTTP 200 with `success: false`.

### Logging

- Use Nest's `Logger`, not scattered `console.log()` calls.
- Production logs are JSON, which makes them easier to search in CloudWatch.
- Request logs include method, path, status, duration, and request ID.
- Query strings and request bodies are not logged because they may contain tokens, tracking codes, or personal data.
- The guide found no Sentry integration and no custom `AsyncLocalStorage` request context in this repository snapshot.

## 1.4 API architecture cheat sheet

- 24 feature modules + five global integration modules.
- Controllers should handle HTTP, not business rules.
- Services hold business logic and receive dependencies through DI.
- Two validation approaches: class-validator and Zod.
- Two main Supabase client types: user-token client and admin client.
- RLS still applies to the user-token client.
- There is no ORM/repository layer, custom response-envelope interceptor, or request-scoped provider in the inspected code.

---

# 2. PostgreSQL and Supabase

PostgreSQL is more than storage in FreightConx. It also enforces permissions, data rules, and important business operations.

## 2.1 A real migration: driver payouts

The original guide walks through `20260723085243_stripe_connect_payouts.sql`. In simple terms, it does the following:

1. Adds Stripe Connect account fields to `driver_details`.
2. Adds a `payout_status` enum with `pending`, `in_transit`, `paid`, and `failed`.
3. Adds `disputed` to the existing payment status enum.
4. Creates a `payouts` table.
5. Uses UUIDs for payout IDs and a unique job ID so one job cannot have multiple payout rows.
6. Stores money as `NUMERIC(12, 2)`, not floating-point values.
7. Adds a database `CHECK` rule: platform fee + driver amount must equal gross amount.
8. Adds indexes to make driver and status lookups faster.
9. Adds a trigger to update `updated_at`.
10. Adds an audit trigger so changes are recorded.
11. Enables RLS and adds policies for admins, drivers, and posters.
12. Does not give ordinary users an INSERT policy; only the backend service role creates payouts.
13. Creates `processed_stripe_events` to remember webhook events already handled.
14. Adds a SQL function to find jobs that are ready for payout. The function was later replaced when the payout design moved to a balance ledger.

**Lesson:** A good migration explains why the change exists and uses database rules to protect important data.

## 2.2 Database concepts

| Concept | Plain-English explanation | FreightConx example |
|---|---|---|
| **Primary key (PK)** | Unique ID for a row. | Most tables use UUIDs generated by `gen_random_uuid()`. |
| **Foreign key (FK)** | Makes sure a referenced row exists. | A payment references a job. |
| **ON DELETE CASCADE** | Delete child rows when the parent is deleted. | Used when a child has no meaning without its parent. |
| **CHECK constraint** | Rejects data that breaks a rule. | Payout fee + driver amount must equal gross amount. |
| **UNIQUE constraint** | Prevents duplicate values. | A job has at most one payment. |
| **Partial unique index** | Enforces uniqueness only for rows matching a condition. | A driver can have only one active job. |
| **NOT NULL / DEFAULT** | Requires a value or supplies a starting value. | Many columns use defaults and are not nullable. |
| **Enum** | A type with a fixed set of allowed values. | Job, payment, and payout statuses. |
| **TIMESTAMPTZ** | A timestamp representing a real point in time with time-zone awareness. | `created_at` and `updated_at`. |
| **Soft delete** | Mark a record deleted instead of removing it. | Profiles use `deleted_at` so history can remain. |
| **Hard delete** | Actually remove a row. | Cascades are used where dependent data should disappear too. |
| **Migration** | A version-controlled database change. | Timestamped SQL files under `supabase/migrations/`. |
| **RLS** | Rules that control which rows a database role can read or change. | Users should only access rows they are allowed to see. |
| **SQL function / RPC** | A database function the API can call. | Used for multi-step operations and protected business rules. |
| **SECURITY DEFINER** | Runs a function with the function owner's permissions. | Useful for carefully controlled privileged operations. |
| **Trigger** | Runs a function automatically after/before a database change. | Audit logs, `updated_at`, notifications, and derived data. |
| **Index** | Helps PostgreSQL find rows faster. | Indexes support common filters and joins. |
| **Transaction** | A group of database steps that succeed or fail together. | Important payout steps are grouped inside SQL functions. |
| **Row lock** | Prevents another transaction from changing a locked row at the same time. | `FOR UPDATE` protects payout balance reservations. |
| **Storage bucket** | A place to store uploaded files. | Private Supabase Storage policies were part of the earlier design. |
| **Edge function** | A small serverless function hosted by Supabase. | Some responsibilities were moved from Edge Functions into NestJS. |

## 2.3 UUIDs and relationships

Most tables use:

```sql
id UUID PRIMARY KEY DEFAULT gen_random_uuid()
```

A UUID is a random identifier. It avoids relying on a central counting sequence and does not expose the number of records.

`profiles.id` is a special case: it matches the user's ID in Supabase Auth.

Foreign keys stop records from pointing to rows that do not exist. Choose delete behavior carefully:

- Use `ON DELETE CASCADE` when the child row is meaningless without its parent.
- Avoid cascading deletion for important financial or historical records.
- Soft-delete accounts when their history must remain.

## 2.4 Constraints protect data

A constraint is a rule PostgreSQL checks on every write, no matter which client sends it.

Examples from FreightConx:

- One payment per job.
- One role row per user.
- A payout's fee plus driver amount must equal the gross amount.
- A driver can have only one active job.
- A driver can have only one active vehicle and one pending vehicle.

A partial unique index can enforce a rule only for selected rows:

```sql
CREATE UNIQUE INDEX ...
ON jobs (driver_id)
WHERE status IN ('accepted', 'pickedUp');
```

This is safer than checking in application code alone. Two requests can arrive at almost the same time; the database constraint decides which one succeeds.

## 2.5 Enums and timestamps

Enums keep status values consistent. PostgreSQL rejects values outside the allowed list.

- Adding an enum value is straightforward.
- Removing or reordering values is harder.
- When an enum changes, update the database migration and matching API constants/types.

Use `TIMESTAMPTZ` for real-world moments. The database supplies `created_at`; a trigger updates `updated_at` when a row changes.

## 2.6 Migrations

A migration is a SQL file that changes the database schema or behavior.

FreightConx uses timestamped files under `supabase/migrations/`.

Good migration habits:

- Create a new migration for a new change.
- Do not edit a migration that has already been applied.
- Prefer additive changes that do not break existing clients.
- Use safe guards such as `IF NOT EXISTS` where appropriate.
- Keep migrations in dependency order.
- Test replaying migrations on a fresh database.
- Keep old function signatures when existing mobile clients still depend on them.

The original guide describes a migration replay problem (FCX-04): a migration that worked on an existing database failed on an empty database. The lesson is to test both the upgraded database and a fresh replay.

## 2.7 Row-level security (RLS)

RLS means PostgreSQL checks which rows the current caller can access.

Think of it as a security guard at the database door:

- RLS enabled with no matching policy means ordinary users cannot access the rows.
- Policies can allow SELECT, INSERT, UPDATE, or DELETE separately.
- `auth.uid()` identifies the user from the JWT.
- The API's token-scoped Supabase client carries the caller's identity, so the database can apply the user's policies.

A policy often needs both:

- `USING`: which existing rows the user is allowed to target.
- `WITH CHECK`: what the new row is allowed to look like after an insert or update.

For example, checking only the old row is not enough if a user can change `owner_id` or `role` to someone else's value.

## 2.8 Supabase roles and clients

| Role/client | Purpose |
|---|---|
| `anon` | Requests made without a signed-in user. |
| `authenticated` | Signed-in user's requests; RLS applies. |
| `service_role` | Backend/admin access that bypasses RLS. It must be protected and used carefully. |

FreightConx creates two main clients:

1. **Token-scoped client:** uses the caller's JWT. This is the default because RLS applies as that user.
2. **Admin client:** uses the service-role key. Use only when a user policy cannot support the operation.

Example: `acceptJob` uses the admin client to check payment status because the driver cannot yet read that payment under the normal policy. The job update itself uses the driver's token-scoped client.

## 2.9 SQL functions and SECURITY DEFINER

An SQL function lets the database perform a controlled operation. The API can call it through Supabase RPC.

Functions are useful when multiple database steps must happen together or when the database needs to enforce a rule.

`SECURITY DEFINER` means the function runs with its owner's permissions. This is powerful, so it needs extra care:

- Set a safe, fixed `search_path`.
- Check who called the function.
- Give EXECUTE permission only to the roles that need it.
- Avoid letting a caller use the function to access or change another user's data.

The original guide notes that most definer functions pin `search_path`, and that a missing caller check in `upsert_driver_info` was fixed.

## 2.10 Triggers, indexes, transactions

**Triggers** run automatically when rows are inserted, updated, or deleted. FreightConx uses them for audit logging, `updated_at`, derived status, and notification calls.

**Indexes** speed up queries. Common types include:

- B-tree: normal equality/range lookups and sorting.
- GiST: useful for geospatial queries.
- Partial index: only indexes rows matching a condition.
- Unique index: also prevents duplicates.

**Transactions and locks** protect multi-step work. For payouts, the backend reserves a balance under a row lock before asking Stripe to transfer money. This helps prevent two workers from spending the same balance.

The Supabase JavaScript client does not provide a general multi-statement transaction in the same way as a direct database connection, so important atomic work is placed inside SQL functions.

## 2.11 Storage and Edge Functions

- Storage buckets hold files; policies decide who can read or write them.
- Private files should not be publicly accessible by default.
- FreightConx moved some responsibilities from Supabase Edge Functions into the NestJS API. The old functions were kept as dormant fallbacks during the migration.

---

# 3. Authentication, authorization, and security

## 3.1 Authentication vs authorization

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to do?

Supabase Auth issues a JWT. The API's `SupabaseJwtGuard` checks it with Supabase Auth, then attaches the user and a token-scoped Supabase client to the request.

The `RolesGuard` checks the user's role. RLS and ownership checks provide additional protection at the database/data level.

## 3.2 JWT

A JSON Web Token (JWT) is a signed token that carries information (claims) about a user or session.

The client sends it as:

```http
Authorization: Bearer <token>
```

The API must verify the token; it must not trust a user ID or role sent separately in the request body.

## 3.3 Roles and ownership

These are different checks:

- **Role:** Is this user a driver, poster, or admin?
- **Ownership:** Does this specific job or record belong to this user?

A driver role alone must not let one driver access another driver's job. FreightConx combines role checks with ownership checks and RLS.

## 3.4 Least privilege and defense in depth

**Least privilege** means giving each user, service, or function only the permissions it needs.

**Defense in depth** means using multiple protections:

- JWT verification at the API.
- Role and ownership checks.
- Input validation.
- RLS in PostgreSQL.
- Database constraints.
- Restricted service-role permissions.
- Signature checks and rate limits for external calls.

Do not rely on only one layer.

## 3.5 Input validation and mass assignment

Never trust request data just because it came from the frontend.

DTOs and schemas should allow only the fields the endpoint expects. This helps prevent **mass assignment**, where a client sends extra fields such as `role: "admin"` or `verification_status: "approved"` and the backend accidentally saves them.

FreightConx's strict validation pipe rejects unknown properties.

## 3.6 Secrets

- Do not commit API keys or passwords to Git.
- Local secrets belong in an ignored `.env` file.
- Production secrets are loaded from AWS Secrets Manager before Nest starts.
- Database-trigger calls use secrets stored in Supabase Vault.
- Missing webhook secrets should cause verification to fail, not silently skip it.
- Migration credentials are separate from the API's credentials.

A credential found in Git should be treated as exposed: remove it from use and rotate it. Deleting it from the latest commit alone does not make the old secret safe.

## 3.7 Shared-secret calls and constant-time comparison

Database triggers call internal API routes using a shared secret.

`InternalTriggerGuard` checks the secret header. It uses a constant-time comparison (`timingSafeEqual`) so the comparison does not reveal how many characters matched through timing differences.

A mismatch should fail with a generic unauthorized response.

## 3.8 OTP and delivery PIN

OTP means one-time password/code.

FreightConx uses Twilio Verify to send and check codes. This avoids storing and managing the code itself in the application database.

A delivery PIN helps confirm that the receiver has received the job. The API checks the PIN and verifies that the current driver is assigned to that job.

## 3.9 Webhook signatures and idempotency

A webhook is a request sent by an outside service, such as Stripe or Twilio.

A safe webhook flow:

1. Receive the original raw request body.
2. Verify the provider's signature.
3. Check whether the event ID has already been processed.
4. Apply a valid state change.
5. Record the event as processed.

Why both signature verification and deduplication?

- Signature verification checks who sent the request and whether its content was changed.
- Deduplication prevents the same event from causing the same action twice.

Stripe uses its event ID in `processed_stripe_events`. Twilio callbacks use signature validation.

## 3.10 Audit logs

Audit logs record who changed what and when.

A security problem occurs if users can write fake entries into the audit log. FreightConx restricted direct inserts to the service role while keeping the database audit trigger working through a controlled definer function.

Audit records should not be editable by the users whose actions they record.

## 3.11 Rate limiting and lockouts

Rate limiting restricts how often someone can call an endpoint. It helps prevent brute-force attempts and abuse.

FreightConx uses Nest throttling with different limits for different actions. Some limits are keyed by user ID. Public tracking also has a database-backed lockout mechanism.

Important limitation from the original guide: Nest's throttler counters are in memory per process, not a shared distributed store. Multiple API instances therefore do not automatically share one counter.

`TRUST_PROXY` must be `false` or a positive hop count. It must not be set to `true`, because trusting the wrong proxy configuration can allow clients to fake their IP address.

## 3.12 Unguessable public tracking access

Public parcel tracking needs to let a receiver see a specific delivery without giving them access to other data.

FreightConx uses a high-entropy 256-bit token or a protected 8-character code, plus lockout protection and database policies. The anonymous session is associated with a specific job.

The access policy should allow only the intended tracking information for that job.

## 3.13 Safe errors and logs

- Do not return raw SQL errors, stack traces, secrets, or internal configuration to clients.
- Log enough detail on the server to investigate.
- Do not log request bodies or sensitive query strings.
- Use request IDs to connect logs from different parts of one request.

## 3.14 Security findings and fixes in the guide

These are findings recorded in the repository review. Keep the wording precise: the original guide does not claim every possible security issue was fixed.

| Finding | What was wrong | Fix or lesson recorded |
|---|---|---|
| **FCX-01: user could make themselves admin** | An update policy did not properly restrict the new role value. | Added a `WITH CHECK` rule to stop non-admins assigning themselves admin. |
| **Profile self-editing** | Users could try to change protected profile fields such as verification status or avatar. | Added a database trigger to block protected self-edits. |
| **`upsert_driver_info` caller check** | A definer function did not properly check who called it. | Added a caller check. |
| **FCX-06: audit-log forgery** | Users could insert fake audit rows. | Restricted inserts to the service role while preserving the audit trigger. |
| **FCX-03: public payment/SMS functions** | Some Edge Functions could be called by anyone. | The review identified the missing access protection; check the relevant migration and current deployment before claiming the live status. |
| **FCX-02: Twilio credentials in Git** | Live credentials were committed to the repository. | Treat credentials as exposed and rotate them; do not assume deleting a file is enough. |
| **FCX-11: Twilio callback sender not verified** | A caller could potentially fake a status callback. | Added Twilio signature verification. |
| **FCX-12: shared public-tracking lockout bucket** | Users could affect one shared lockout bucket rather than being isolated. | The guide records a lockout fix; verify the deployed behavior before making claims about production. |
| **FCX-16: CORS allowed every origin** | Any origin was allowed. | Added a configurable allow-list. |
| **Partition metadata exposed** | Partition/`pg_partman` configuration could be reached. | Access was restricted after discovery. |
| **RLS recursion and definer functions** | RLS policies and functions could call into one another in unsafe ways. | The guide describes careful definer functions and RLS changes around `has_role`, audit, and tracking. |
| **FCX-04: migrations failed on a fresh database** | Existing databases worked, but replaying migrations from empty state failed. | Added guards to the problematic migration and emphasized replay testing. |
| **FCX-08 / FCX-09: two Stripe webhook implementations** | Two implementations existed. | The guide flags this as something to understand and verify; do not assume which endpoint is registered without checking configuration. |
| **Dependency audit** | The audit found 11 advisories. | Findings were triaged by reachability and the guide says one worth patching was patched. |

The original guide also lists items not covered or not verified from the repository alone. For example, the exact registered Stripe webhook and whether every exposed credential was rotated cannot be proven from source code alone.

## 3.15 Security checklist for a new endpoint

Before shipping, ask:

- Is the caller authenticated?
- Is the required role checked?
- Is the caller allowed to access this exact record?
- Does RLS enforce the same rule in the database?
- Are request fields validated and unknown fields rejected?
- Could the request change protected fields?
- Are service-role permissions avoided unless necessary?
- Are SQL definer functions using a fixed `search_path` and checking the caller?
- Are external callbacks signature-verified?
- Are duplicate requests safe?
- Are sensitive endpoints rate-limited?
- Are secrets outside Git?
- Are logs useful but free of secrets and unnecessary personal data?
- Are errors safe for clients?

---

# 4. Integrations and backend features

## 4.1 Stripe payments: pay now, pay driver later

FreightConx uses an escrow-style flow:

1. The poster pays for a job through a Stripe PaymentIntent.
2. The platform holds the funds.
3. After the job is delivered and the hold period passes, the driver's earnings become available.
4. A separate Stripe transfer pays the driver.

This is a **separate charges and transfers** approach: collecting the poster's payment and paying the driver are separate money movements.

### Stripe Connect Express

Drivers onboard through Stripe Connect Express. Stripe handles much of the account onboarding and identity/KYC process.

FreightConx stores the connected account ID and whether payouts are enabled.

## 4.2 Idempotency

Idempotency means repeating the same request does not repeat the real-world action.

This matters because networks fail, clients retry, webhooks get delivered more than once, and scheduled jobs may overlap.

FreightConx uses:

- Idempotency keys for Stripe requests.
- A table of processed Stripe event IDs.
- Unique constraints and `ON CONFLICT DO NOTHING` for duplicate protection.
- Conditional updates so a state transition only happens when the row is in the expected state.

Do not promise that a request will be delivered exactly once. A safer design accepts that retries and duplicate delivery can happen, then makes the effect idempotent.

## 4.3 Earnings ledger and payouts

The payout flow is more than a single Stripe call:

1. A completed job creates an earnings record.
2. A database function credits the driver's balance once.
3. A payout process reserves the balance inside a locked SQL operation.
4. The API calls Stripe using an idempotency key.
5. The payout row records the result.
6. A scheduled job retries pending or failed payouts.

The ledger preserves the earning history; the balance makes it easy to see what is currently available.

A row lock prevents two payout workers from reserving the same money at the same time. Integer-cent calculations and database checks protect money calculations.

## 4.4 Fee calculations

Money should not be calculated using ordinary floating-point arithmetic.

FreightConx uses integer-cent calculations and basis points for percentage fees.

- 1 basis point = 0.01%.
- 100 basis points = 1%.
- The database checks that platform fee + driver amount = gross amount.

## 4.5 Webhook-miss reconciliation

A webhook may never arrive. The system therefore has fallback endpoints that can ask Stripe for the latest status and update the database.

This is a reconciliation approach: compare local state with the provider's state and repair a missed update.

The original guide describes a PaymentIntent status endpoint as one such fallback.

## 4.6 SMS and OTP with Twilio

FreightConx uses Twilio for transactional SMS and Twilio Verify for one-time codes.

- SMS delivery attempts are recorded in `sms_logs`.
- The status callback updates delivery status after verifying Twilio's signature.
- Twilio Verify handles generating, sending, and checking OTPs.
- The delivery PIN flow checks that the person confirming delivery is the intended receiver and that the driver is assigned to the job.

## 4.7 Database-to-API bridge

Some database triggers call the NestJS API using `pg_net`.

The trigger reads the API host and shared secret from Supabase Vault, then sends an internal HTTP request. The API protects the route with `InternalTriggerGuard`.

This allowed some work to move from Edge Functions to NestJS without making the database responsible for all integration logic.

**Trade-off:** The trigger call is fire-and-forget in the described implementation; the guide says it does not have a retry mechanism.

## 4.8 Push notifications and inbox

FreightConx uses Firebase Cloud Messaging (FCM) for push notifications.

- Each device has a token stored in `user_devices`.
- The API sends a push to the user's registered devices.
- Invalid/unregistered tokens are removed.
- An in-app `notifications` table stores inbox notifications.
- RLS controls which user can read their notifications.

Database triggers can call the API when an event should create a notification.

## 4.9 File uploads to S3

The API handles uploads rather than allowing clients to write directly to S3.

The general flow:

1. Receive the file.
2. Validate its category, size, and file type.
3. Upload it to a private S3 bucket.
4. Insert its metadata into the `medias` table.
5. Return a short-lived presigned download URL when needed.

The guide records a 20 MB limit and a maximum batch of 10 files for the media module.

This is called **upload-then-record**: the database row is created only after the file upload succeeds. The original guide says an S3 object can be left behind if the database insert fails; that is a known trade-off.

## 4.10 Driver verification

Drivers need to submit information for:

- Driving licence
- Vehicle
- Insurance

Admins review and approve or reject submissions.

The design uses separate tables rather than storing every detail in a few loose driver columns.

Important rules:

- Database indexes enforce one active vehicle and one pending vehicle.
- Old documents are marked `is_current = false` instead of being deleted.
- Status history is kept.
- A database function calculates the driver's overall verification status.
- A scheduled job expires documents after their expiry date.
- Files use the shared S3 media module.
- The `ocr_assisted` status value exists as a future option, but the guide says OCR itself was not built.

## 4.11 Real-time GPS tracking

FreightConx separates the latest location from the location history.

- One row per driver stores the latest position.
- An upsert function updates that row.
- A trigger stores history only when a job is active and the location changed enough.
- The recorded thresholds are 20 seconds or 30 meters.
- History is partitioned weekly and has a 12-week retention period.
- Supabase Realtime sends row changes to clients; RLS controls who can receive them.

This avoids storing every GPS update forever.

### Public parcel tracking

A receiver who does not have an account can still track a parcel.

The flow uses an anonymous Supabase session linked to a specific job after the visitor provides a valid token or protected code. RLS then limits what that session can read.

The guide describes a 256-bit token, an 8-character code, and lockout protection.

## 4.12 In-app chat

Chat is tied to a job.

- Only the poster and currently assigned driver should see the thread.
- The API writes messages through a SQL function that checks the participants and job status.
- Direct table inserts are not allowed for normal users.
- Supabase Realtime delivers new messages.
- Profanity can be masked using a configurable whitelist while the original text is stored.
- Messages can be retracted within a time window.
- Users can report messages; admins can review and resolve reports.
- A new thread is created when a job is accepted or its driver changes, so a reassigned driver does not see later messages from the old thread.

## 4.13 Scheduled jobs

FreightConx uses NestJS `@Cron` and one `pg_cron` job.

Examples include:

- Crediting driver earnings.
- Processing payouts.
- Expiring verification documents.
- Cleaning up old anonymous tracking sessions.

An environment flag (`ENABLE_SCHEDULER`) controls which API process runs scheduled work.

The guide says there are four NestJS cron methods and one `pg_cron` job. It also says there is **no queue** in this implementation. Do not describe it as a BullMQ/SQS queue system.

A good scheduled job should:
- Select only work that is due.
- Be safe to run more than once.
- Use locks or conditional updates where workers could overlap.
- Record failures and support retries where implemented.

## 4.14 Price suggestions

The price suggestion uses a formula based on a versioned rate card:

- Base price
- Plus price per kilometre
- Minimum price
- Rounding rule

Distance normally comes from Google's distance API. If that service times out or fails, the system uses a straight-line distance with a road factor and labels the result as a fallback.

The job stores a snapshot of the suggested price, rate-card version, distance, and source. This means a later rate-card change does not rewrite the explanation for an older job.

---

# 5. Migration, testing, and deployment

## 5.1 Strangler-fig migration

FreightConx moved some Supabase Edge Function work into NestJS gradually.

This is called the **strangler-fig pattern**:

1. Rebuild one function's behavior in the new API.
2. Change the callers to use the API.
3. Keep the old function available as a fallback during the transition.
4. Repeat for the next function.
5. Remove the old path only when it is safe.

The guide describes moving push notification, SMS, and PIN-related work. A later migration accidentally changed the SMS route back; the issue was found by checking Git history and fixed with a narrow change.

## 5.2 Cutover by changing callers

Instead of changing every client at once, some database triggers were repointed to the new API endpoint.

This is useful when the database is the caller. It can keep the mobile app contract unchanged.

Some changes are different: if the mobile app calls an endpoint directly, the app and backend may need a coordinated release.

## 5.3 Plan and spec before implementation

The described workflow is:

1. Investigate the current code and behavior.
2. Write a plan with the problem, options, decisions, and open questions.
3. Include test cases and a security checklist.
4. Review the plan.
5. Write the implementation spec.
6. Record decisions and changes.
7. Implement in small steps.
8. Test and review before shipping.

The repository snapshot contained 31 plan/spec pairs. The point is not paperwork for its own sake; it is to make risky decisions visible before code changes.

## 5.4 Decision tables and change logs

A decision table records:

- The question.
- The options considered.
- The chosen option.
- Why it was chosen.
- The trade-off or consequence.

A change log records what changed while implementing the feature and why.

This helps future developers understand not only what the code does, but why it was designed that way.

## 5.5 Backwards-compatible changes

The API is used by clients that may not all update at the same time.

A safe approach is:

- Add new columns or fields instead of immediately removing old ones.
- Keep old function parameters when existing clients still use them.
- Keep response shapes stable.
- Move callers gradually.
- Remove old behavior only after confirming nothing depends on it.

This is often called **expand and contract**: first add the new path, move users over, then remove the old path later.

## 5.6 Testing approach

The guide describes several test types.

### Test-first cases

Write down expected cases before implementation, often in Given/When/Then form:

- Given a driver is logged in.
- When the driver accepts an available job.
- Then the job is assigned to that driver.

Also test invalid roles, missing records, duplicate requests, database errors, and race conditions.

### Unit tests

Service tests create the service directly and pass fake dependencies.

They do not need the full Nest application to start. Shared mock Supabase, Stripe, S3, Firebase, and Twilio services are available.

### Controller/integration tests

Controller tests use the real Nest request pipeline, including guards and validation, while replacing selected external services with test doubles.

The guide describes using `supertest` and provider overrides.

### SQL checks

Database behavior is checked using a throwaway Postgres database and read-backs from the database.

A migration should be tested against:
- A database that already has the previous schema.
- A fresh empty database where all migrations are replayed.

### Important testing caveat

The original guide records 988 test cases, but says tests are run by developers and are **not enforced by the deployment pipeline**. Do not claim CI blocks deployment when tests fail unless that has since changed.

## 5.7 Quality gates

The guide describes:
- Path-filtered Git hooks.
- Formatting/linting and other local checks.
- Review artifacts and checklists.
- Migration checks and deployment change detection.

Always check the current repository configuration before claiming a particular check is mandatory.

## 5.8 Environments and deployment

FreightConx has development and production environments.

The described pipeline:

1. A push to `dev` or `main` starts the pipeline.
2. The pipeline detects which areas changed.
3. Database migrations run first and separately.
4. Changed API/container images are built.
5. The deployment process updates ECS and waits for the service to settle.
6. Production deploys from `main`.

The guide references AWS CodeBuild, Step Functions, ECS, Terraform workspaces, and immutable image tags.

**Migration-first matters:** application code should not deploy expecting a schema change that has not been applied yet.

---

# 6. Glossary

| Term | Simple meaning |
|---|---|
| **API** | A way for software systems to communicate. |
| **Authentication** | Checking who a user is. |
| **Authorization** | Checking what a user can do. |
| **Bearer token** | A token sent in the Authorization header. |
| **Basis point** | One hundredth of one percent; 100 bps = 1%. |
| **CI/CD** | Automated checks and delivery of code. |
| **Constraint** | A database rule that rejects invalid data. |
| **Controller** | NestJS class that handles routes and delegates work. |
| **Cron** | A scheduled task. |
| **DTO** | A defined shape for request or response data. |
| **Dependency injection** | Supplying a class with the dependencies it needs. |
| **Edge Function** | A serverless function hosted by Supabase. |
| **FCM** | Firebase Cloud Messaging, used for push notifications. |
| **Foreign key** | A database link to another table's row. |
| **GiST index** | An index type useful for spatial and other specialized data. |
| **Idempotency** | Repeating an operation does not repeat its effect. |
| **JWT** | A signed token carrying identity/claim information. |
| **Migration** | A versioned change to the database. |
| **Middleware** | Code that runs early in the request pipeline. |
| **NestJS provider** | A class NestJS can create and inject into other classes. |
| **Partial unique index** | A uniqueness rule that applies only to rows matching a condition. |
| **PaymentIntent** | A Stripe object representing an attempt to collect a payment. |
| **Presigned URL** | A temporary URL that grants access to a file. |
| **RLS** | Row-level security: database rules controlling row access. |
| **RPC** | Calling a database function from the API. |
| **S3** | AWS object storage used for files. |
| **SECURITY DEFINER** | A database function runs with its owner's permissions. |
| **Service role** | A privileged Supabase role that bypasses RLS. |
| **Soft delete** | Mark a record deleted without removing it. |
| **Stripe Connect** | Stripe product for onboarding and paying connected accounts. |
| **Supabase Vault** | Encrypted storage for database-side secrets. |
| **Token-scoped client** | Supabase client using the caller's JWT, so RLS applies. |
| **Transaction** | Several database steps treated as one all-or-nothing operation. |
| **Trigger** | A database function that runs automatically after/before a row change. |
| **Webhook** | An HTTP request sent by an external service after an event. |
| **UUID** | A unique identifier, usually randomly generated. |
| **`USING`** | RLS rule that decides which existing rows can be targeted. |
| **`WITH CHECK`** | RLS rule that validates the new row after a write. |
| **Zod** | TypeScript schema library used for validation. |

---

# 7. Interview questions

Use these as short spoken answers. Add details from the code when asked a follow-up.

## API and NestJS

**1. How is the API structured?**  
It uses NestJS feature modules. Each feature has controllers, services, and DTOs. Controllers handle HTTP, services handle business logic, and Supabase/Postgres is the data layer.

**2. Walk through a request.**  
Middleware adds a request ID, guards check the JWT and role, pipes validate input, the controller calls a service, and the service accesses Supabase. A global filter handles thrown errors.

**3. What is dependency injection?**  
A class declares what it needs, and Nest supplies those dependencies. This keeps classes loosely coupled and makes it easier to replace real services with fakes in tests.

**4. What are guards, pipes, middleware, and filters for?**  
Guards check access, pipes validate input, middleware handles early request work such as IDs and timing, and filters handle thrown errors.

**5. How is configuration managed?**  
A shared Zod schema validates environment settings at startup. Services read settings through typed `ConfigService`. Production secrets are loaded before Nest starts.

**6. Why use DTOs?**  
They define the accepted request and response shapes, validate input, and prevent database columns from leaking directly into API responses.

**7. How are errors handled?**  
Expected HTTP errors use Nest exceptions. A shared helper handles Supabase errors, and the global filter logs errors while keeping internal details out of client responses.

## Database and Postgres

**8. How do you design a safe table?**  
Use primary and foreign keys, suitable delete rules, NOT NULL/defaults, constraints, indexes, RLS, and audit triggers where needed.

**9. How do you enforce business rules?**  
Use database constraints, partial unique indexes, and SQL functions. These rules still apply when different clients write to the database.

**10. What is RLS?**  
RLS lets PostgreSQL decide which rows a caller can read or change. Policies use the caller's identity from the JWT.

**11. What is the difference between `authenticated` and `service_role`?**  
Authenticated requests run as the user and follow RLS. The service role is privileged and bypasses RLS, so it should be restricted to backend operations.

**12. What does SECURITY DEFINER mean?**  
The function runs with its owner's permissions. It needs a fixed `search_path`, caller checks, and limited execute permissions.

**13. How do you manage migrations?**  
Use timestamped, forward-only SQL files. Do not edit applied migrations. Test them on both an existing database and a fresh database.

**14. How do you handle concurrency?**  
Use row locks, guarded updates, unique indexes, and SQL functions for atomic operations. For example, payout balance reservation uses a row lock.

**15. Soft delete or hard delete?**  
Soft-delete records when history must remain. Hard-delete or cascade only when child records have no independent value.

## Security

**16. How does authentication work?**  
Supabase Auth issues the JWT. The API guard verifies it and attaches the user and token-scoped Supabase client.

**17. Role check vs ownership check?**  
A role says what type of user someone is. Ownership checks whether they may access a particular record. Both can be necessary.

**18. Describe a security bug you fixed.**  
The review found that a logged-in user could promote themselves to admin because the update policy did not check the new value. A `WITH CHECK` rule blocked that change for non-admins.

**19. What is audit-log forgery?**  
It is when a user can insert fake audit entries. FreightConx restricted direct inserts and kept audit writes under controlled backend/database permissions.

**20. How do you secure webhooks?**  
Verify the provider's signature against the raw body, deduplicate by event ID, and apply guarded state transitions.

**21. How does a database trigger authenticate to the API?**  
It sends a shared-secret header. The API checks it using constant-time comparison.

**22. How are secrets managed?**  
They are kept out of Git, loaded from Secrets Manager or Vault, and required for verification. Exposed credentials must be rotated.

**23. How do you prevent brute-force attempts?**  
Use rate limits, user-based throttling, and lockouts for sensitive public flows. Remember that the described Nest throttler counters are in-memory per process.

## Payments and integrations

**24. Explain the payment flow.**  
The poster pays through a PaymentIntent. After delivery and the hold period, the platform pays the driver through a separate Stripe transfer.

**25. How do you prevent duplicate payments?**  
Use Stripe idempotency keys, a processed-event table, unique constraints, and conditional database updates.

**26. How do payouts work?**  
Earnings are credited to a ledger and balance. A locked SQL operation reserves the balance, then the API sends the Stripe transfer. Scheduled work retries failed or pending payouts.

**27. What if a webhook is missed?**  
A reconciliation endpoint can ask Stripe for the current status and update the local record.

**28. How are files uploaded?**  
The API validates the file, uploads it to private S3, then records its metadata. Downloads use short-lived presigned URLs.

**29. How does driver verification work?**  
Drivers submit licence, vehicle, and insurance information. Admins review it. Old documents are superseded rather than deleted, and database rules enforce vehicle-state limits.

**30. How do notifications work?**  
Database triggers call the API. The API sends FCM pushes to device tokens and stores inbox notifications that users can read through RLS.

## Real-time and scheduling

**31. How does GPS tracking work?**  
The latest location is stored separately from history. A trigger records selected changes while a job is active, and Supabase Realtime sends permitted updates to clients.

**32. How can a receiver track without an account?**  
An anonymous session is linked to one job after a valid token or protected code. RLS limits that session to the permitted tracking data.

**33. How do background jobs work?**  
NestJS cron methods and `pg_cron` run scheduled tasks. An environment setting controls which process runs the scheduler. The described system does not use a queue.

**34. How does price suggestion work?**  
It uses a base price plus a per-kilometre amount, with a minimum and rounding rule. Google distance is preferred; a labeled straight-line fallback is used if needed.

## Delivery and process

**35. How did you migrate Edge Functions to NestJS?**  
We used the strangler pattern: rebuild a function in NestJS, repoint its callers, and keep the old function available as a fallback during the transition.

**36. How do you plan a feature?**  
Investigate first, write a plan with decisions and test cases, review it, create a spec, then implement in small steps and record changes.

**37. How do you test?**  
Service unit tests use fake dependencies. Controller tests use the real Nest pipeline with `supertest`. SQL is checked in a throwaway Postgres database and through read-backs.

**38. How is deployment handled?**  
The pipeline detects changed areas, runs migrations first, builds changed images, and deploys to ECS. Production deploys from `main` in the described setup.

**39. How do you keep clients from breaking?**  
Use additive migrations, keep old function signatures while clients need them, preserve response contracts, and move callers gradually.

**40. What are the system's limitations?**  
The guide identifies several: tests are not enforced by CI, trigger calls are fire-and-forget, throttler counters are per-process memory, and there is no queue in the described implementation.

---

# 8. Project stories and CV bullets

Use the STAR format: **Situation, Task, Action, Result**. Replace every `[number]` with a real number you can support. The repository shows work by multiple contributors, so use “I” only for work you personally did; otherwise say “we” or describe your exact contribution.

## Story 1 — Moving Edge Functions into NestJS

- **Situation:** Some backend behavior lived in Supabase Edge Functions.
- **Task:** Move responsibilities into the NestJS API without breaking existing callers.
- **Action:** Rebuilt functions in NestJS, repointed database-trigger callers, and kept old functions as fallbacks during the transition.
- **Result:** A gradual migration with a rollback path. Be ready to explain the SMS route regression found through Git history.

## Story 2 — Stripe payments and driver payouts

- **Situation:** The platform needed to collect payment from posters and pay drivers later.
- **Task:** Make payments and payouts safe when requests are retried or webhooks arrive more than once.
- **Action:** Used PaymentIntents, Connect Express, idempotency keys, webhook deduplication, an earnings ledger, balance reservations with row locks, and scheduled retries.
- **Result:** A payout flow designed to handle duplicate events and interrupted operations. Add real payout/driver numbers only if verified.

## Story 3 — Security hardening

- **Situation:** A security review found issues such as self-promotion to admin, forgeable audit entries, weak callback protection, and exposed configuration.
- **Task:** Fix the findings without breaking the mobile app or admin panel.
- **Action:** Improved RLS checks, restricted audit inserts, added caller/signature checks, added CORS configuration, and corrected other reviewed access issues.
- **Result:** Several findings were addressed through migrations and API guards. Do not claim every audit item was closed; the original guide explicitly leaves some items unverified.

## Story 4 — Driver verification

- **Situation:** Drivers needed to submit licence, vehicle, and insurance documents for admin review.
- **Task:** Build a workflow that supports review, rejection, resubmission, and expiry.
- **Action:** Used normalized tables, partial unique indexes, document history, status functions, and scheduled expiry checks.
- **Result:** A manual verification workflow with database-enforced rules and an audit trail.

## Story 5 — GPS and public parcel tracking

- **Situation:** Posters, admins, and receivers needed to see delivery progress without exposing sensitive location data.
- **Task:** Provide live tracking and keep history under control.
- **Action:** Separated latest location from history, filtered history writes, used weekly partitions and retention, and protected anonymous tracking with tokens, lockouts, and RLS.
- **Result:** Live tracking with controlled access and bounded history storage.

## Story 6 — In-app chat and moderation

- **Situation:** A poster and assigned driver needed to chat about a job.
- **Task:** Keep messages limited to the correct participants and support moderation.
- **Action:** Used a database function for writes, RLS for reads, Supabase Realtime, thread replacement on driver reassignment, reporting, and admin review.
- **Result:** Job-scoped chat with participant checks and a moderation flow.

## Story 7 — Versioned price suggestions

- **Situation:** Posters needed suggested prices that remained explainable after pricing rules changed.
- **Task:** Build a formula-based suggestion with a fallback when the distance provider failed.
- **Action:** Used versioned rate cards, base-plus-distance calculations, a minimum and rounding rule, Google distance lookup, a fallback, and a snapshot on each job.
- **Result:** Historical jobs keep the pricing information used when the suggestion was created.

## Story 8 — Spec-driven delivery

- **Situation:** The backend, admin panel, and mobile app could be released at different times.
- **Task:** Make changes reviewable and backwards-compatible.
- **Action:** Used plans/specs, decision tables, test cases, additive migrations, and change-detecting deployment steps.
- **Result:** A clearer decision trail and safer staged delivery. The original guide says tests were not enforced by the deployment pipeline.

## CV bullet examples

Choose only bullets that accurately describe your work:

1. Built and maintained a NestJS API with feature modules, JWT authentication, role guards, DTO validation, and Supabase/PostgreSQL data access.
2. Implemented Stripe PaymentIntent checkout and Connect-based driver payouts using idempotency keys, webhook deduplication, and database locking.
3. Helped migrate Supabase Edge Function responsibilities into NestJS using a gradual strangler-pattern approach.
4. Improved API and database security through RLS policies, ownership checks, webhook signature verification, and restricted service-role permissions.
5. Developed a driver verification workflow for licence, vehicle, and insurance documents with admin review and status history.
6. Implemented real-time driver tracking using Supabase Realtime, access policies, and partitioned location history.
7. Built job-scoped chat and moderation flows using SQL functions, RLS, and Supabase Realtime.
8. Contributed to a spec-driven workflow with forward-only migrations, test cases, and staged deployments.

---

# 9. What to learn next

The original guide suggests roughly one topic per week. Use a scratch project or throwaway database for exercises; do not experiment directly in the shared FreightConx repository.

| Order | Topic | Why it matters | Practice exercise |
|---|---|---|---|
| 1 | **Postgres RLS and authorization** | FreightConx relies heavily on RLS and database permissions. | Create users/documents tables. Let users read only their own rows. Test why `WITH CHECK` is needed to stop changing ownership. |
| 2 | **Transactions, locks, and concurrency** | Payments and payouts must not double-spend balances. | Create a balance table and withdrawal function. Compare unsafe concurrent withdrawals with `FOR UPDATE` or a guarded update. |
| 3 | **Idempotency and webhooks** | Providers retry requests and events can arrive more than once. | Build a signed webhook endpoint, store event IDs, and prove duplicate events cause one side effect. |
| 4 | **NestJS request pipeline and tests** | Guards, pipes, middleware, DI, and filters are central to the API. | Build a small Nest app with a role guard, validation pipe, unit test, and `supertest` test. |
| 5 | **SQL functions, triggers, and migrations** | Important rules and audit behavior live in Postgres. | Write an audit trigger and replay several migrations on a fresh database. |
| 6 | **Stripe Connect and money correctness** | Payment flows need careful handling of retries and balances. | Use Stripe test mode to create a PaymentIntent with an idempotency key and model a small ledger. |
| 7 | **Geospatial data and partitioning** | GPS tracking uses spatial queries and time-based history. | Use PostGIS, a GiST index, and a query for points within 5 km. Compare query plans. |
| 8 | **Security beyond the framework** | API security includes ownership, mass assignment, rate limits, and secrets. | Test your own API for cross-user record access, unexpected fields, and brute-force attempts. |
| 9 | **Background work and queues** | Scheduled jobs need safe retries and coordination. | Build an idempotent scheduled task, then test two workers processing the same pending rows. |
| 10 | **CI/CD and infrastructure** | Safe delivery depends on environment and migration order. | Build a CI workflow that runs only for changed folders and applies migrations before deployment. |
| 11 | **Architecture decisions** | Good engineering includes explaining why a design was chosen. | Write a one-page ADR with context, options, decision, and consequences. |
| 12 | **Data modeling and workflow design** | Statuses, history, and versioned configuration need careful modeling. | Create versioned pricing plans and store a price snapshot on each purchase. |

## A 30-minute weekly habit

1. Pick one interview question.
2. Answer it aloud without reading.
3. Open the referenced code and check your answer.
4. Once a month, explain one project story in two minutes.
5. Replace any `[number]` placeholder only after finding a reliable source for the figure.

---

## Final reminders

- Explain what the code actually does, not what you wish it did.
- Keep facts, inferences, and unverified deployment details separate.
- Do not claim that tests run in CI, that a queue exists, or that every audit finding was closed unless you verify that in the current repository.
- When discussing team work, be accurate about your personal contribution.

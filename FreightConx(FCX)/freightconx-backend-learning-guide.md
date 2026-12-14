# FreightConx Backend Learning Guide

A personal guide to the backend patterns, methods and decisions behind FreightConx, written for the backend developer who built it, to grow a backend career.

| | |
|---|---|
| Repository | `/home/rohankarmacharya/Documents/FreighConxAdminPanel` (read-only; nothing in it was changed) |
| Branch | `main` |
| Commit | `778d00f` (merge of PR #183, 2026-11-17) |
| Guide written | 2026-12-14 |
| Scope | Backend only: the NestJS API (`api/`), Supabase (migrations, SQL functions, triggers, RLS, storage, edge functions), integrations, testing and delivery |
| Companion file | `inventory.md` (the raw inventory this guide was built from; it is "section 01" and is not repeated here) |

## How to use this guide

1. **Learning:** read sections 02 to 06 in order. Each begins with a walkthrough or overview, then explains concepts in one fixed shape: *In plain English*, *How FreightConx uses it* (with file and line pointers), *Why we chose it* (and the trade-off), *Interview answer*, *Related terms to learn next*.
2. **Looking something up:** use the glossary (section 07). Every term points to its section.
3. **Interview prep:** section 08 has 40 questions answered from real examples; section 09 has project stories and CV bullets with `[number]` placeholders to fill in; section 10 is a study plan with one exercise per area.
4. **Trust levels:** statements are checked against the code at the commit above. Anything marked "(inferred)" is a reason I could not find written down. Items marked "not verified" could not be confirmed from the repo alone (for example which Stripe webhook is registered, or whether a credential was rotated).
5. **Spelling and terms:** American spelling throughout; "admin client" and "service-role client" mean the same thing; "RLS" is row-level security; "section 04" style references point to the sections below.
6. **Keep it honest:** the guide describes what the code does. It lists deliberate trade-offs, not a to-do list. Line numbers refer to this commit and will drift as the repo changes.

## Table of contents

- **[02 — How the FreightConx API is built](#02--how-the-freightconx-api-is-built)**
  - [Module](#module-also-called-nestjs-module-feature-module)
  - [Global module](#global-module-also-called-global-shared-module)
  - [Controller](#controller-also-called-route-handler-endpoint-class)
  - [Service / Provider](#service--provider-also-called-injectable-business-logic-class)
  - [Dependency injection](#dependency-injection-also-called-di-inversion-of-control-ioc-container)
  - [Layering: controller -> service -> data](#layering-controller---service---data-also-called-layered-architecture-separation-of-concerns-thin-gateway)
  - [DTO](#dto-also-called-data-transfer-object-requestresponse-model-schema)
  - [Validation pipe](#validation-pipe-also-called-validationpipe-zodvalidationpipe-input-validation)
  - [Guard](#guard-also-called-auth-guard-canactivate-route-protection)
  - [Custom decorator](#custom-decorator-also-called-parameter-decorator-metadata-decorator-roles-currentuser)
  - [Interceptor](#interceptor-also-called-nestjs-interceptor-response-transformer)
  - [Middleware](#middleware-also-called-express-middleware-request-pipeline-step)
  - [Exception filter and error handling](#exception-filter-and-error-handling-also-called-global-exception-filter-error-mapping-sanitized-errors)
  - [Configuration with ConfigService and environment variables](#configuration-with-configservice-and-environment-variables-also-called-env-config-twelve-factor-config-no-hardcoded-values)
  - [Shared services and reuse](#shared-services-and-reuse-also-called-shared-module-utilities-dry-test-utilities)
  - [Logging](#logging-also-called-structured-logging-nest-logger-json-logs-correlation-id)
  - [Request lifecycle order](#request-lifecycle-order-also-called-nest-execution-order-middleware-guard-pipe-handler-filter)
- **[03 — The database side: Postgres schema, migrations, RLS, SQL functions, storage, edge functions](#03--the-database-side-postgres-schema-migrations-rls-sql-functions-storage-edge-functions)**
  - [Primary keys and UUIDs](#primary-keys-and-uuids-also-called-pk-surrogate-key-gen_random_uuid)
  - [Foreign keys and delete behavior](#foreign-keys-and-delete-behavior-also-called-fk-referential-integrity-on-delete-cascade)
  - [Constraints](#constraints-also-called-check-unique-not-null-partial-unique-index-invariants)
  - [Enums](#enums-also-called-enum-types-create-type-status-columns)
  - [Timestamps](#timestamps-also-called-timestamptz-created_atupdated_at-touch-trigger)
  - [Soft delete vs hard delete](#soft-delete-vs-hard-delete-also-called-deleted_at-tombstone-logical-delete)
  - [Migration](#migration-also-called-schema-migration-version-controlled-ddl-supabase-migration-new)
  - [Additive-only, append-only migrations](#additive-only-append-only-migrations-also-called-forward-only-expandcontract-never-edit-history)
  - [Replayable and idempotent migrations](#replayable-and-idempotent-migrations-also-called-if-not-exists-create-or-replace-do---exception-guard-clauses)
  - [Migration ordering](#migration-ordering-also-called-timestamp-ordering-dependency-order---include-all)
  - [Row-level security](#row-level-security-also-called-rls-create-policy-authuid-default-deny)
  - [The three Supabase roles: anon, authenticated, service_role](#the-three-supabase-roles-anon-authenticated-service_role-also-called-postgres-roles-jwt-roles-anon-key--service-key)
  - [SQL functions / RPC](#sql-functions--rpc-also-called-stored-procedures-plpgsql-supabaserpc)
  - [SECURITY DEFINER and search_path](#security-definer-and-search_path-also-called-definers-rights-privilege-escalation-row_security--off)
  - [Triggers](#triggers-also-called-db-triggers-beforeafter-row-level-trigger-pg_net)
  - [Indexes](#indexes-also-called-b-tree-gist-partial-index-unique-index)
  - [Transactions and locking](#transactions-and-locking-also-called-atomicity-acid-for-update-row-lock)
  - [Supabase Storage buckets and policies](#supabase-storage-buckets-and-policies-also-called-storagebuckets-storageobjects-policies-private-bucket)
  - [Edge functions: what they were and why we moved away](#edge-functions-what-they-were-and-why-we-moved-away-also-called-supabase-edge-functions-deno-functions-serverless-strangler-fig)
- **[04 — Authentication, authorization and security](#04--authentication-authorization-and-security)**
  - [Authentication](#authentication-also-called-authn-who-are-you-supabase-auth-bearer-token-auth)
  - [JWT](#jwt-also-called-json-web-token-bearer-token-claims)
  - [Authorization: roles and guards](#authorization-roles-and-guards-also-called-authz-rbac-role-based-access-control-roles)
  - [Ownership checks](#ownership-checks-also-called-object-level-authorization-idor-protection-is-this-yours)
  - [Least privilege and defense in depth](#least-privilege-and-defense-in-depth-also-called-minimal-permissions-layered-security)
  - [Input validation and mass-assignment protection](#input-validation-and-mass-assignment-protection-also-called-whitelisting-schema-validation-never-trust-the-client)
  - [Secrets and configuration](#secrets-and-configuration-also-called-secrets-management-secrets-manager-vault-env)
  - [Shared-secret service-to-service auth and constant-time comparison](#shared-secret-service-to-service-auth-and-constant-time-comparison-also-called-internal-api-key-internaltriggerguard-timingsafeequal)
  - [OTP and PIN flows](#otp-and-pin-flows-also-called-twilio-verify-delivery-pin-one-time-passcode)
  - [Webhook signature verification and idempotency](#webhook-signature-verification-and-idempotency-also-called-stripe-signature-x-twilio-signature-raw-body-event-dedupe)
  - [Audit logging and audit-log forgery](#audit-logging-and-audit-log-forgery-also-called-audit-trail-tamper-evident-logging-non-repudiation)
  - [Rate limiting and lockouts](#rate-limiting-and-lockouts-also-called-throttling-brute-force-protection-nestjsthrottler)
  - [Unguessable tokens](#unguessable-tokens-also-called-capability-url-high-entropy-token-public-tracking-link)
  - [Safe error handling and logging](#safe-error-handling-and-logging-also-called-sanitized-errors-no-information-leakage-pii-safe-logs)
  - [FCX-01 — Any logged-in user could make themselves admin (privilege escalation)](#fcx-01--any-logged-in-user-could-make-themselves-admin-privilege-escalation)
  - [Same bug class on profiles (verification status and avatar)](#same-bug-class-on-profiles-verification-status-and-avatar)
  - [Caller check missing in a definer function (upsert_driver_info)](#caller-check-missing-in-a-definer-function-upsert_driver_info)
  - [FCX-06 — Audit logs could be forged](#fcx-06--audit-logs-could-be-forged)
  - [FCX-03 — Payment and SMS edge functions were callable by anyone](#fcx-03--payment-and-sms-edge-functions-were-callable-by-anyone)
  - [FCX-02 — Live Twilio credentials committed to the repository](#fcx-02--live-twilio-credentials-committed-to-the-repository)
  - [FCX-11 — Twilio status callback did not verify the sender](#fcx-11--twilio-status-callback-did-not-verify-the-sender)
  - [FCX-12 — Public-tracking lockout collapsed into one shared bucket](#fcx-12--public-tracking-lockout-collapsed-into-one-shared-bucket)
  - [FCX-16 — CORS allowed every origin](#fcx-16--cors-allowed-every-origin)
  - [Partition tables and pg_partman config were exposed (found after deploy)](#partition-tables-and-pg_partman-config-were-exposed-found-after-deploy)
  - [Definer functions and RLS recursion (has_role, audit trigger, tracking policy)](#definer-functions-and-rls-recursion-has_role-audit-trigger-tracking-policy)
  - [FCX-04 — Migrations could not be replayed on an empty database](#fcx-04--migrations-could-not-be-replayed-on-an-empty-database)
  - [FCX-08 / FCX-09 — Two Stripe webhook implementations](#fcx-08--fcx-09--two-stripe-webhook-implementations)
  - [Dependency vulnerability audit (plan/spec 23)](#dependency-vulnerability-audit-planspec-23)
  - [Not covered / status not verified here](#not-covered--status-not-verified-here)
- **[05 — Integrations: payments, SMS/OTP, files, driver verification, real-time, notifications, schedules, pricing](#05--integrations-payments-smsotp-files-driver-verification-real-time-notifications-schedules-pricing)**
  - [Escrow-style checkout with PaymentIntents](#escrow-style-checkout-with-paymentintents-also-called-separate-charges-and-transfers-platform-held-funds-pay-now-pay-driver-later)
  - [Stripe Connect Express accounts](#stripe-connect-express-accounts-also-called-connected-accounts-driver-onboarding-kyc-via-stripe-account-links)
  - [Idempotency keys and idempotent writes](#idempotency-keys-and-idempotent-writes-also-called-duplicate-protection-exactly-once-effect-dedupe-ledger)
  - [Earnings ledger, balances and payouts](#earnings-ledger-balances-and-payouts-also-called-ledger-model-double-entry-lite-reserve-then-transfer-withdrawal)
  - [Earnings and fee calculations](#earnings-and-fee-calculations-also-called-basis-points-integer-cent-math-aggregate-rpc)
  - [Reconciliation and webhook-miss fallbacks](#reconciliation-and-webhook-miss-fallbacks-also-called-self-healing-sync-poll-on-read-eventual-consistency)
  - [SMS delivery with Twilio and delivery logs](#sms-delivery-with-twilio-and-delivery-logs-also-called-transactional-sms-sms_logs-status-callback)
  - [OTP and delivery PIN with Twilio Verify](#otp-and-delivery-pin-with-twilio-verify-also-called-one-time-passcode-verify-service-receiver-confirmation)
  - [Database-to-API bridge](#database-to-api-bridge-also-called-trigger---http-pg_net-vault-fire-and-forget-strangler-fig)
  - [Push notifications with FCM and the in-app inbox](#push-notifications-with-fcm-and-the-in-app-inbox-also-called-firebase-cloud-messaging-device-tokens-user_devices-notifications-table)
  - [Server-side uploads, upload-then-record and presigned downloads](#server-side-uploads-upload-then-record-and-presigned-downloads-also-called-multipart-upload-medias-table-presigned-get-url)
  - [Driver verification: license, vehicle, insurance with manual admin review](#driver-verification-license-vehicle-insurance-with-manual-admin-review-also-called-kyc-for-drivers-document-review-workflow-state-machine)
  - [Real-time GPS tracking](#real-time-gps-tracking-also-called-live-location-last-known-position-telemetry-history-supabase-realtime-geofence)
  - [In-app chat](#in-app-chat-also-called-job-chat-thread-per-job-rpc-writes--realtime-reads-content-masking)
  - [Scheduled jobs with @nestjs/schedule and pg_cron](#scheduled-jobs-with-nestjsschedule-and-pg_cron-also-called-cron-background-jobs-polling-worker-single-scheduler-rule)
  - [Formula-based price suggestion with versioned rate cards and a distance fallback](#formula-based-price-suggestion-with-versioned-rate-cards-and-a-distance-fallback-also-called-pricing-engine-v1-rate-card-haversine-fallback-snapshot)
- **[06 — Strategy and delivery: how we migrated, planned, tested and shipped](#06--strategy-and-delivery-how-we-migrated-planned-tested-and-shipped)**
  - [Strangler fig migration](#strangler-fig-migration-also-called-strangler-pattern-incremental-rewrite-parallel-run-dormant-rollback)
  - [Cutover by repointing callers](#cutover-by-repointing-callers-also-called-traffic-shifting-call-site-migration-create-or-replace-cutover)
  - [Backend-only cutovers vs client-facing cutovers, and the "batching" question](#backend-only-cutovers-vs-client-facing-cutovers-and-the-batching-question-also-called-coordinated-release-client-cutover-compatibility-window)
  - [How regressions were caught](#how-regressions-were-caught-also-called-root-cause-analysis-git-archaeology-characterization-of-live-state-hotfix-split)
  - [Spec-driven development workflow](#spec-driven-development-workflow-also-called-plan---spec---implement-design-docs-rfc-lite-write-it-down-first)
  - [Decision tables and change logs](#decision-tables-and-change-logs-also-called-adr-lite-decisions-with-reasoning-living-change-log)
  - [Additive-only, backwards-compatible change](#additive-only-backwards-compatible-change-also-called-expandcontract-forward-only-never-break-existing-clients)
  - [Test-first with enumerated cases](#test-first-with-enumerated-cases-also-called-tdd-specification-by-example-givenwhenthen)
  - [Unit tests with hand-mocked collaborators](#unit-tests-with-hand-mocked-collaborators-also-called-service-specs-isolated-tests-test-doubles)
  - [Integration tests through the real guard chain](#integration-tests-through-the-real-guard-chain-also-called-controller-specs-api-tests-supertest-e2e)
  - [SQL verification with a throwaway Postgres and live read-backs](#sql-verification-with-a-throwaway-postgres-and-live-read-backs-also-called-disposable-database-test-stand-in-tables-smoke-test)
  - [What gates a change before it ships](#what-gates-a-change-before-it-ships-also-called-quality-gates-hooks-ci-checks)
  - [Environments and promotion](#environments-and-promotion-also-called-devprod-parity-workspace-per-environment-immutable-images)
  - [The deploy pipeline](#the-deploy-pipeline-also-called-cicd-codebuild--step-functions-change-detection-migrate-first)
  - [Review gates and review artifacts](#review-gates-and-review-artifacts-also-called-pr-review-design-review-review-checklist)
- **[07 — Glossary](#07--glossary)**
- **[08 — Interview cards](#08--interview-cards)**
- **[09 — CV stories and bullets](#09--cv-stories-and-bullets)**
- **[10 — Learn next: a short study plan](#10--learn-next-a-short-study-plan)**

---

# 02 — How the FreightConx API is built

Source: `/home/rohankarmacharya/Documents/FreighConxAdminPanel`, branch `main`, commit `778d00f` (read-only). All paths are relative to the repo root; `file:N` = line checked in code. Backend only.

How to use this file: read the walkthrough first (it is the map), then dip into any concept. Each concept uses the same five-part shape so you can drill the "Interview answer" lines out loud.

---

## Part 1 — How a request travels through our API (one page)

Endpoint used: **`POST /api/v1/jobs/:jobId/accept`** — a driver accepts an available job. It touches nearly every building block, so it is a good spine.

What the phone/browser sends:
`POST /api/v1/jobs/<uuid>/accept` with header `Authorization: Bearer <Supabase JWT>`.

**Step 0 — the process already exists.** At boot, `main.ts` loads secrets, imports `AppModule`, and configures the app: prefix `api`, URI version `1`, global `ValidationPipe`, global `GlobalExceptionFilter` (`api/src/main.ts:16`, `:20`, `:56-68`). That is why the route is `/api/v1/...` and not `/jobs/...`.

**Step 1 — middleware (runs before anything Nest-specific).**
1. `RequestContextMiddleware` makes or reuses an `X-Request-ID` and sets it on the response (`api/src/common/middleware/request-context.middleware.ts:15-18`).
2. `RequestLoggerMiddleware` starts a timer and registers a `res.on('finish')` callback that will print one summary line later (`api/src/common/middleware/request-logger.middleware.ts:26`).
Both are attached to every route in `AppModule.configure` (`api/src/app.module.ts:88-93`).

**Step 2 — route match.** Nest combines global prefix + version + `@Controller('jobs')` + `@Post(':jobId/accept')` (`api/src/modules/jobs/jobs.controller.ts:49`, `:180`).

**Step 3 — guards (who are you, may you?).** Class-level `@UseGuards(SupabaseJwtGuard, RolesGuard)` (`jobs.controller.ts:50`) run in order:
- `SupabaseJwtGuard` builds a Supabase client carrying the caller's token, calls `supabase.auth.getUser()`, and stores two things on the request: `request.user` and `request.supabase` (`api/src/common/guards/supabase-jwt.guard.ts:22-29`). A missing or bad token ends here with 401.
- `RolesGuard` reads the `@Roles('driver')` metadata on the handler (`roles.guard.ts:17`), looks the caller up in `user_roles` through `request.supabase`, and stores `request.role` (`roles.guard.ts:29-38`). Wrong role: 403.

**Step 4 — pipes (is the input shaped right?).** `@Param() params: JobIdParamDto` is validated by the global `ValidationPipe`: `@IsUUID()` on `jobId` (`api/src/modules/jobs/dto/job-id-param.dto.ts`). A non-UUID is rejected with 400 before the handler runs. There is no body on this route.

**Step 5 — handler.** The controller method is deliberately thin: it takes the user (via the custom `@CurrentUser()` decorator), the request, and the params, and calls the service (`jobs.controller.ts:183-190`). `@HttpCode(200)` makes the status 200 instead of POST's default 201.

**Step 6 — service (business logic).** `JobsService.acceptJob` (`api/src/modules/jobs/jobs.service.ts:457-511`):
1. Is the job paid? Reads `payments` with the **admin** client, because under RLS an unaccepted job's payment is not yet visible to the driver (`jobs.service.ts:462-476`, helper at `:145-163`). Not paid: return a failure DTO.
2. Update `jobs` set `status='accepted', driver_id=<caller>` **where `id` matches and `status='available'`** using the **caller's** client, so RLS still applies (`:478-484`). The `status='available'` condition is what makes two drivers racing for one job safe: only one update matches.
3. Postgres error `23505` (unique index "one active job per driver") becomes "You already have an active job" (`:486-494`). No row matched becomes "Job is no longer available" (`:500-508`). Any other DB error goes through `unwrapSupabaseResult`, which logs details and throws a sanitized 503 (`:496-499`).

**Step 7 — response.** Success returns `AcceptJobResponseDto.success(jobId)` (`api/src/modules/jobs/dto/accept-job-response.dto.ts`). Note: "job gone" is a **normal 200 with `success:false`**, not an error status (stated in the route's Swagger text, `jobs.controller.ts:169-175`).

**Step 8 — after the response.** The `finish` callback from step 1 logs `POST /api/v1/jobs/... 200 12ms [requestId=...]` (`request-logger.middleware.ts:26-33`). If anything had thrown, `GlobalExceptionFilter` would have turned it into the HTTP response and written a detail log line with the same request id (`global-exception.filter.ts:22`, `:61`, `:85`).

The same path as a picture:

```
client -> middleware (request id, timer)
       -> guards (JWT -> role)
       -> pipes (validate params/body)
       -> controller (thin)
       -> service (rules, config, logging)
       -> Supabase client (RLS-scoped, or admin) -> Postgres (RLS, RPC, triggers, indexes)
       <- DTO mapped response   | on throw: exception filter -> log + HTTP error
       -> finish log line
```

---

## Part 2 — Concepts

### Module (also called: NestJS module, feature module)
- In plain English: A module is a labeled box that groups the controller(s), service(s) and settings for one feature, and says what it needs from other boxes and what it shares with them. Nest builds its wiring from these boxes.
- How FreightConx uses it: 24 feature modules (one per domain: jobs, payments, chat, ratings...) plus 5 integration modules, all imported by `AppModule` (`api/src/app.module.ts:45-86`). `JobsModule` lists its controller and service, imports `DriverPinModule` (to reuse PIN checking) and sets up a throttler (`api/src/modules/jobs/jobs.module.ts:10-35`). Each module folder has the same shape: `*.module.ts`, `*.controller.ts`, `*.service.ts`, `dto/`.
- Why we chose it: Nest's standard unit of organization; a new feature is a new folder that does not touch others. Trade-off: some boilerplate per feature, and you must remember to register each module in `AppModule`.
- Interview answer: "We organize the API as feature modules, one per business domain. Each module owns its controller, service and DTOs and explicitly imports what it needs, so dependencies between features are visible and a feature can be understood in one folder."
- Related terms to learn next: Domain-driven design (bounded context), Module exports/imports, Monolith vs microservices, Barrel/feature folder structure.

### Global module (also called: `@Global()`, shared module)
- In plain English: Normally a module must import another to use its services. A global module is registered once and everyone can use what it exports without importing it. It suits things every feature needs.
- How FreightConx uses it: The five integration modules are `@Global()`: Supabase, Stripe, S3, Firebase, Twilio (`api/src/integrations/supabase/supabase.module.ts` has `@Global()` then `@Module({providers:[SupabaseService], exports:[SupabaseService]})`; same pattern for the others, e.g. `api/src/integrations/stripe/stripe.module.ts:4`). That is why `JobsModule` does not import `SupabaseModule` yet `JobsService` can inject `SupabaseService`.
- Why we chose it: Every module talks to Supabase or a vendor SDK, so importing them 24 times is noise. Trade-off: hidden dependency (a module's file does not show it uses Supabase); keep `@Global()` for true infrastructure only.
- Interview answer: "We made our third-party integrations global modules because nearly every feature needs them. It cuts import boilerplate, but we limit global to infrastructure so business modules still declare their real dependencies explicitly."
- Related terms to learn next: Dynamic modules (`forRoot`/`forRootAsync`), Tight vs loose coupling, Service locator (what global can drift toward), Hexagonal/ports-and-adapters.

### Controller (also called: route handler, endpoint class)
- In plain English: The controller is the front desk. It declares URLs and HTTP methods, picks out the pieces of the request it cares about, calls the service, and returns the result. It should not contain business rules.
- How FreightConx uses it: `JobsController` has `@Controller('jobs')` and one method per route; `acceptJob` is five lines that forward to `jobsService.acceptJob(user, request.supabase, params)` (`api/src/modules/jobs/jobs.controller.ts:49`, `:180-190`). Controllers also carry Swagger decorators (`@ApiTags`, `@ApiOperation`, `@ApiResponse`, `@ApiBearerAuth`) — 64 usages across controllers — which generate the OpenAPI docs (`api/src/main.ts:74-86`, docs set up only outside production).
- Why we chose it: Keeps HTTP concerns (status codes, decorators, auth wiring) separate from rules so the service can be unit-tested without HTTP. Trade-off: for trivial routes the controller is pure pass-through boilerplate.
- Interview answer: "Controllers only translate HTTP into a service call: they declare the route, guards and status code, extract the user and validated input, and delegate. All decisions live in the service."
- Related terms to learn next: REST resource design, HTTP status semantics, OpenAPI/Swagger, Route versioning.

### Service / Provider (also called: injectable, business-logic class)
- In plain English: A provider is any class Nest can create and hand to others. A service is the common kind: where the actual work and rules live. Nest creates one instance and reuses it.
- How FreightConx uses it: `JobsService` is `@Injectable()`, holds a `Logger`, and receives `ConfigService`, `DriverPinService`, `SupabaseService` (`api/src/modules/jobs/jobs.service.ts:127-136`). Private helpers like `isJobPaid` (`:145`) keep each public method readable. All providers use Nest's default singleton scope; I found no request-scoped or transient providers, `forwardRef`, or `@Inject()` tokens in the code.
- Why we chose it: Singleton services are cheap and stateless-friendly; per-request data (user, client) is passed as arguments instead of stored on the service. Trade-off: every method takes `user` and `supabase` parameters explicitly (more typing) but there is no hidden shared state between concurrent requests.
- Interview answer: "Business logic lives in injectable singleton services. We pass the caller and their database client in as arguments rather than storing request state on the service, which keeps services safe under concurrency and easy to test."
- Related terms to learn next: Provider scopes (singleton/request/transient), Stateless services, Single-responsibility principle, Factory providers.

### Dependency injection (also called: DI, inversion of control, IoC container)
- In plain English: Instead of a class creating the things it needs (`new SupabaseService()`), it just declares them in its constructor and Nest supplies them. You can swap real parts for fakes in tests, and one shared instance can be reused everywhere.
- How FreightConx uses it: Constructor injection, e.g. `constructor(private readonly configService: ConfigService<Env, true>, private readonly driverPinService: DriverPinService, private readonly supabaseService: SupabaseService)` (`api/src/modules/jobs/jobs.service.ts:131-135`). `DriverPinModule` exports `DriverPinService` so `JobsModule` can inject it (`api/src/modules/driver-pin/driver-pin.module.ts` `exports: [DriverPinService]`, imported at `jobs.module.ts:11`). Service unit tests skip Nest entirely and call `new JobsService(mockConfig, mockPin, mockSupabase)` (`api/src/modules/jobs/jobs.service.spec.ts:167`).
- Why we chose it: It is how Nest works and it is what makes hand-mocked tests trivial. Trade-off: wiring errors (missing import/export) show up at startup, not compile time; and reading "where does this come from?" needs the module file.
- Interview answer: "Classes declare dependencies in their constructor and the framework's container supplies singletons. It decouples a class from how its collaborators are built, so in tests we pass in simple fakes and in production we get the real integrations."
- Related terms to learn next: Inversion of control, Constructor vs property injection, Test doubles (mock/stub/fake), Composition root.

### Layering: controller -> service -> data (also called: layered architecture, separation of concerns, thin gateway)
- In plain English: Each layer has one job. Controller: HTTP. Service: rules and orchestration. Data layer: reading/writing the database. A layer only talks to the one below it.
- How FreightConx uses it: Controller (`jobs.controller.ts`) -> service (`jobs.service.ts`) -> Supabase client calls into Postgres. There is no ORM and no repository classes: services call `supabase.from('jobs')...` or `supabase.rpc('validate_job_delivery_location', ...)` directly (`jobs.service.ts:478`, `:544`). Heavy rules are pushed down into SQL functions (RPCs) and RLS policies, so the API is a "gateway" over a database that is the real source of truth (stated in CLAUDE.md "Architecture"; example: `accept` relies on the RLS policy "Jobs: Drivers can update own jobs" and the unique index `jobs_one_active_per_driver_idx`, `supabase/migrations/20260522121737_job_driver_update.sql`, `supabase/migrations/20260806050220_jobs_one_active_per_driver.sql:10`). Where a rule lives in the service only (payment must be paid before progressing), a comment says so deliberately: no DB trigger, so it does not cover writes the mobile apps make straight to Supabase (`jobs.service.ts:50-60`).
- Why we chose it: Supabase gives data access and security (RLS) for free, so a repository/ORM layer would duplicate it. Trade-off (pattern deliberately not used): no repository layer or ORM, so query code sits in services and is coupled to Supabase's client; the benefit is less code and RLS enforced per caller.
- Interview answer: "We use a classic controller-service split, but our data layer is Supabase itself: services call the Supabase client or SQL functions, and Postgres RLS is the last line of defense. We deliberately skipped an ORM or repository layer because the database already enforces access rules."
- Related terms to learn next: Repository pattern, ORM vs query builder, Anemic vs rich domain model, Backend-for-frontend (gateway).

### DTO (also called: data transfer object, request/response model, schema)
- In plain English: A DTO is a typed description of the data crossing the API boundary: what a request must look like, or what a response will look like. It is separate from database rows so the wire shape can differ from the table shape.
- How FreightConx uses it: Four kinds, all in each module's `dto/` folder:
  1. Request DTO as class with class-validator decorators — `UpdateJobStatusDto` uses `@IsIn(JOB_STATUSES)` (`api/src/modules/jobs/dto/update-job-status.dto.ts`); query DTOs use `@Transform`/`@Type` for comma-separated arrays (`dto/list-jobs-query.dto.ts`).
  2. Request DTO as a Zod schema with a type derived from it — `markJobDeliveredSchema` and `type MarkJobDeliveredDto = z.infer<...>` (`api/src/modules/jobs/dto/mark-job-delivered.dto.ts`). 13 DTO files use Zod; 66 files import class-validator.
  3. Path-param DTOs — `JobIdParamDto` with `@IsUUID()` (`dto/job-id-param.dto.ts`).
  4. Response DTOs with Swagger `@ApiProperty` and static factories (`AcceptJobResponseDto.success(...)`/`.failure(...)`, `JobDetailResponseDto.fromRow(row)`) that map DB rows to the public shape (`dto/accept-job-response.dto.ts`; `jobs.service.ts:445`). Enum value lists are shared constants typed against the generated DB enums with `satisfies` (`api/src/modules/jobs/constants/job-status-values.const.ts`).
- Why we chose it: Validates at the door, documents the API (Swagger reads the classes), and stops DB columns leaking out. Trade-off: two validation styles coexist (class-validator and Zod), which is a learning cost; CLAUDE.md says there is no plan to consolidate them. Zod is used where the schema is easier as data (conditional/nested rules, file-upload bodies, payments); the classes where Swagger decorators and query transforms are convenient (inferred from where each appears).
- Interview answer: "We define DTOs for every request and response so the contract is explicit: validators on the way in, mapping classes on the way out. Responses are mapped from database rows so we control exactly what the client sees."
- Related terms to learn next: Schema validation, Serialization/deserialization, Mass assignment, OpenAPI schemas.

### Validation pipe (also called: ValidationPipe, ZodValidationPipe, input validation)
- In plain English: A pipe sits between the request and your handler and checks (and sometimes converts) incoming data. If the data is wrong, the request stops with a 400 and the handler never runs.
- How FreightConx uses it: Global `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })` in `api/src/main.ts:62-67`: unknown properties are rejected, and strings are converted to declared types. For Zod DTOs there is a small custom pipe: `ZodValidationPipe(schema)` runs `safeParse` and throws `BadRequestException(result.error.issues)` (`api/src/common/pipes/zod-validation.pipe.ts`), used per-parameter, e.g. `@Body(new ZodValidationPipe(markJobDeliveredSchema))` (`jobs.controller.ts:225-226`). 21 usages across controllers.
- Why we chose it: Reject bad input at the edge, once, in one place; `forbidNonWhitelisted` blocks clients sneaking extra fields. Trade-off: strict mode means a client sending an extra field gets a 400 rather than being ignored, which is stricter on mobile clients.
- Interview answer: "Validation is done by pipes before the handler: a global class-validator pipe in strict whitelist mode, plus a tiny Zod pipe for schema-style DTOs. Handlers can trust their inputs are already valid and correctly typed."
- Related terms to learn next: Whitelisting, Parse-don't-validate, Type coercion, Defense in depth.

### Guard (also called: auth guard, CanActivate, route protection)
- In plain English: A guard answers "may this request go on?" before the handler runs. It returns true to continue or throws to stop with 401/403/429.
- How FreightConx uses it: Five guards in `api/src/common/guards/`:
  - `SupabaseJwtGuard` — verifies the bearer token via `supabase.auth.getUser()` and attaches `request.user` + a token-scoped `request.supabase` (`supabase-jwt.guard.ts:22-29`).
  - `RolesGuard` — checks `@Roles(...)` against the `user_roles` table (`roles.guard.ts:17-38`).
  - `UserThrottlerGuard` — rate-limit per user id instead of per IP (`user-throttler.guard.ts:16`).
  - `InternalTriggerGuard` — shared-secret header for calls from DB triggers (`internal-trigger.guard.ts`).
  - `TwilioSignatureGuard` — verifies Twilio's signature (`twilio-signature.guard.ts`).
  Typical combo: `@UseGuards(SupabaseJwtGuard, RolesGuard)` at class level (26 usages across controllers) with an extra method-level `@UseGuards(UserThrottlerGuard)` on sensitive routes like `deliverJob` (`jobs.controller.ts:219-220`).
- Why we chose it: Guards run before validation and handlers, so unauthenticated calls are cheap to reject, and the order is explicit in code. Trade-off: the JWT guard calls Supabase Auth on each request (network hop) instead of verifying the JWT locally; the benefit is we also get an RLS-scoped client built from the same token.
- Interview answer: "Authentication and authorization are guards: the JWT guard identifies the caller and stores a user-scoped database client on the request, then the roles guard checks the caller's role. Business code never re-checks the token, and database RLS still enforces access as the caller."
- Related terms to learn next: Authentication vs authorization, JWT, RBAC, Execution context.

### Custom decorator (also called: parameter decorator, metadata decorator, `@Roles`, `@CurrentUser`)
- In plain English: A decorator is an annotation (`@Something`) that adds behavior or information to a class, method or parameter. Custom ones let us name our own conventions.
- How FreightConx uses it: Two kinds. (1) Metadata: `@Roles('driver')` just stores the allowed roles with `SetMetadata`, and `RolesGuard` reads them later through `Reflector.getAllAndOverride` (`api/src/common/decorators/roles.decorator.ts`; `roles.guard.ts:17`). (2) Parameter: `@CurrentUser()` pulls `request.user` out of the request so handlers get the user as a plain argument (`api/src/common/decorators/current-user.decorator.ts`); `@CurrentRole()` does the same for the role.
- Why we chose it: Declarative and readable: the route says `@Roles('driver')`, the guard enforces it. Trade-off: the link between decorator and guard is by convention (a `@Roles` without `RolesGuard` does nothing), so every controller that uses `@Roles` also lists `RolesGuard`.
- Interview answer: "We use a metadata decorator, `@Roles`, to declare who may call a route, and a guard reads that metadata to enforce it. A parameter decorator, `@CurrentUser`, hands handlers the authenticated user without them touching the raw request."
- Related terms to learn next: Reflection/metadata, `Reflector`, TypeScript decorators, Aspect-oriented programming.

### Interceptor (also called: NestJS interceptor, response transformer)
- In plain English: An interceptor wraps a handler: it can run code before and after, change the response, time it, or cache it. It is Nest's tool for cross-cutting behavior.
- How FreightConx uses it: We have **no custom interceptors**. The only interceptor in use is multer's `FileInterceptor`/`FileFieldsInterceptor` for file uploads (`api/src/modules/medias/medias.controller.ts:67` memory storage and size limit; `api/src/modules/driver-verification/multer-options.util.ts`). Logging is done in middleware and the exception filter instead, and responses are returned as DTOs unwrapped (see Why).
- Why we chose it (pattern deliberately not used): Spec 24 records "No response-envelope wrapping" because it would change every endpoint's wire shape for the admin panel and mobile apps (`api/specs/modules/24-logging-standardization.spec.md`, Decision 3). Request-level logging uses middleware because it only needs the request/response objects (Decision 2). Trade-off: no single place that wraps/standardizes successful responses.
- Interview answer: "Interceptors wrap handlers for cross-cutting needs like response mapping or timing. We only use the built-in file-upload interceptor; we kept responses unwrapped to avoid breaking existing clients and used middleware plus an exception filter for logging."
- Related terms to learn next: Middleware vs interceptor vs guard order, Response envelope, RxJS operators, Cross-cutting concerns.

### Middleware (also called: Express middleware, request pipeline step)
- In plain English: Middleware is code that runs on every request before Nest decides which handler gets it, and has access to the raw request and response.
- How FreightConx uses it: `RequestContextMiddleware` sets `X-Request-ID` (reusing an inbound one if present); `RequestLoggerMiddleware` logs method, path (query string stripped), status, duration and request id when the response finishes, and throttles successful `/api/health` log lines to one every 3 hours (`api/src/common/middleware/request-context.middleware.ts`; `api/src/common/middleware/request-logger.middleware.ts:5-7`, `:26-33`). Registered in order via `consumer.apply(RequestContextMiddleware, RequestLoggerMiddleware).forRoutes('*path')` (`api/src/app.module.ts:88-93`).
- Why we chose it: The request id must exist before guards and filters run, and middleware is the earliest hook. Trade-off: the three pieces (middleware, middleware, filter) share the id through a response header rather than a shared service; cheap but it relies on the order never being changed (the comment at `app.module.ts:89-90` says so).
- Interview answer: "Middleware gives every request an id and a timing log before any Nest logic runs. Later layers read the id back from the response header, so logs from the middleware and from error handling line up for one request."
- Related terms to learn next: Correlation ID, Request lifecycle order, Express middleware chain, Observability.

### Exception filter and error handling (also called: global exception filter, error mapping, sanitized errors)
- In plain English: When code throws, an exception filter decides what the client sees and what gets logged. "Sanitized" means the client gets a safe, generic message and the technical detail stays in our logs.
- How FreightConx uses it: Three layers.
  1. Services throw Nest HTTP exceptions (`NotFoundException`, `ConflictException`, ...; 24 service files do) for real errors, e.g. job not found (`jobs.service.ts:440-443`, `NotFoundException('Job not found')`).
  2. `unwrapSupabaseResult(result, context)` wraps every Supabase `{data, error}`: no error returns data (null = "no rows", left for the caller); a Postgres "Access Denied" becomes 403; anything else is logged in full and rethrown as a generic 503 "A downstream service failed" (`api/src/common/utils/supabase-result.util.ts:17-30`; used in 28 files). It is covered in a unit test: "throws a sanitized ServiceUnavailableException when the jobs query fails" (`jobs.service.spec.ts:347`).
  3. `GlobalExceptionFilter` (`@Catch()` everything) keeps response bodies exactly as Nest would, but adds logs: 5xx at error level with stack, 4xx at warn level with the validation detail and never the request body (`api/src/common/filters/global-exception.filter.ts:22`, `:61`, `:85`).
  Expected business outcomes are not errors: accept/deliver always return 200 with `success:false` and a message (`jobs.controller.ts:169-175`).
- Why we chose it: Clients never see Postgres internals; every failure is diagnosable from logs with the request id. The `success:false` style (inferred) keeps race outcomes like "someone else took the job" out of the error channel for mobile apps. Trade-off: clients must check the body, not just the status code, on those routes.
- Interview answer: "Real failures are thrown as HTTP exceptions, database errors go through one helper that logs the detail and returns a generic 503, and a global filter logs every 4xx and 5xx with the request id. Normal outcomes like 'job already taken' return 200 with a success flag so clients don't treat a race as a crash."
- Related terms to learn next: HTTP status code design, Error taxonomy (client vs server), Problem Details (RFC 9457), Fail-fast.

### Configuration with ConfigService and environment variables (also called: env config, twelve-factor config, "no hardcoded values")
- In plain English: Settings that differ between environments or that you may want to tune (limits, timeouts, URLs, secrets) live outside the code, in environment variables, and code reads them through one gateway. Then changing a limit is a config change, not a code deploy.
- How FreightConx uses it:
  - One Zod schema, `envSchema`, lists every setting with type and default (82 keys, e.g. `JOB_DELIVERY_GEOFENCE_METERS: z.coerce.number().positive().default(150)`; `api/src/config/env.validation.ts`). `ConfigModule.forRoot({ isGlobal: true, validate: validateEnv })` runs it at startup and throws on bad config, so the app refuses to boot rather than fail later (`app.module.ts:45`; `env.validation.ts` `validateEnv`).
  - Services read values through a typed `ConfigService<Env, true>`; e.g. `deliverJob` reads the geofence distance and passes it to the SQL function (`jobs.service.ts:542-545`). 33 files inject `ConfigService`. Throttler limits are configured the same way in modules via `forRootAsync` (`jobs.module.ts:12-30`).
  - Secrets: in production a secrets loader copies a Secrets Manager JSON into `process.env` before Nest boots (`api/src/config/secrets.loader.ts`, called at `main.ts:16`), which is why `AppModule` is imported dynamically afterwards (`main.ts:20`). Locally `.env` is the source.
  - Two places must read env before DI exists and so use the shared schema directly instead of `ConfigService`: `isSchedulerEnabled()` (`env.validation.ts`, used at `app.module.ts:53`) and the upload-size helper for the multer decorator (`api/src/modules/driver-verification/multer-options.util.ts:6-19`).
  - About "no hardcoded values": I did not find this stated as a written rule; the code follows it as a convention for tunable numbers, limits, URLs and secrets (inferred). Things that are fixed behavior still live in code as named constants, e.g. which statuses need payment (`jobs.service.ts:55-60`) or the health-log interval (`request-logger.middleware.ts:6`).
- Why we chose it: Fail-fast typed config, no stringly-typed `process.env.X` scattered around, and one place to see every knob with its default and its explanation comment. Trade-off: a 280-line schema file that must be updated for every new setting; and adding a setting to the deployed secret is a manual paste (no infrastructure change needed, per CLAUDE.md).
- Interview answer: "All tunables are environment variables validated by a single Zod schema at boot, and code reads them through a typed ConfigService. Bad or missing config stops the app from starting, and changing a limit is a config change instead of a code change."
- Related terms to learn next: Twelve-factor app, Secrets management, Feature flags, Fail-fast startup validation.

### Shared services and reuse (also called: shared module, utilities, DRY, test utilities)
- In plain English: Code needed by several features is written once and imported, so a fix or rule change happens in one place.
- How FreightConx uses it: (1) Integration modules wrap vendor SDKs once (Supabase, Stripe, S3, Firebase, Twilio) with lazy-created clients, e.g. `StripeService.getClient()`, `SupabaseService.getClientForToken()/getAdminClient()` (`api/src/integrations/supabase/supabase.service.ts:33`, `:45`). (2) `common/` holds guards, decorators, pipe, filter, middleware and utilities used everywhere (`unwrapSupabaseResult`, `actor-roles.util.ts`, `audit-description.util.ts`). (3) Cross-feature service reuse by export/import: `JobsService` calls `DriverPinService` (Twilio Verify check) in-process instead of calling its own HTTP route (`driver-pin.module.ts` exports; `jobs.service.ts:133`). `env.validation.ts` even carries a comment that this call gets its own throttle because it bypasses the route's throttler. (4) Shared test fakes: `api/src/common/test-utils/mock-supabase-client.ts`, `mock-stripe-service.ts`, `mock-firebase-service.ts`, `mock-s3-service.ts`, `mock-twilio-service.ts` (CLAUDE.md says to reuse them rather than hand-rolling new mocks).
- Why we chose it: One definition of "how we talk to Stripe/Supabase" and "how DB errors become HTTP errors". Trade-off: shared code raises the cost of changing it (a tweak to `unwrapSupabaseResult` affects every module), which is offset by the shared specs.
- Interview answer: "We wrap each third-party SDK in one injectable service, keep cross-cutting helpers in a common folder, and reuse services across modules through exports. It keeps behavior consistent and testing simple because the fakes are shared too."
- Related terms to learn next: DRY vs premature abstraction, Adapter pattern, Facade, Test doubles.

### Logging (also called: structured logging, Nest Logger, JSON logs, correlation id)
- In plain English: Logs are the app's diary. "Structured" means each line is a JSON object with named fields so tools can search and count (e.g. "5xx by path"). A correlation id ties together all the lines for one request.
- How FreightConx uses it: Every service creates `new Logger(ClassName.name)` (45 usages) and uses levels deliberately (counts across the API: `warn` 131, `log` 75, `error` 26, `debug` 16). `acceptJob` logs `warn` for each rejection reason with job and driver id and `log` on success (`jobs.service.ts:469`, `:509`). In production the Nest logger runs in JSON mode, one object per line (`api/src/main.ts:27-30`, `api/src/config/logging.ts:12-17`). Request summaries include `status` and `durationMs` as numbers (`request-logger.middleware.ts:67-76`), 5xx get the stack, query strings are stripped because they can carry tokens or tracking codes (`request-logger.middleware.ts:35`, `global-exception.filter.ts:54`). The only `console.log` calls are in the secrets loader, which runs before Nest exists (`secrets.loader.ts:33`, `:66`).
- Why we chose it: Deployed logs go to CloudWatch where color codes and multi-line stacks hurt searching (comment above `main.ts:27`). Trade-off (pattern deliberately not used): no `AsyncLocalStorage` request context; the request id travels via the response header and user/role are read off the request, because this app already passes `request.supabase` and user explicitly (Spec 24 Decision 1, `api/specs/modules/24-logging-standardization.spec.md`). Also no Sentry/monitoring hook in the repo (same spec, Decision 4).
- Interview answer: "We log with Nest's Logger, in JSON in production, with a request id on every line so one request can be traced across middleware, service and error logs. We never log request bodies or query strings because they can contain secrets."
- Related terms to learn next: Observability (logs/metrics/traces), AsyncLocalStorage, Log levels, Log redaction/PII.

### Request lifecycle order (also called: Nest execution order, middleware-guard-pipe-handler-filter)
- In plain English: Every request passes the same stations in a fixed order. Knowing the order tells you where to put a new check.
- How FreightConx uses it: Middleware (request id, logger) -> guards (JWT, roles, throttler) -> pipes (validation) -> controller handler -> service -> response; any throw is caught by the global filter. Our code depends on this order in two places: `RolesGuard` relies on `SupabaseJwtGuard` having already set `request.user` and `request.supabase` (it reads both, `roles.guard.ts:26-30`; guard order is the order listed in `@UseGuards(SupabaseJwtGuard, RolesGuard)`, `jobs.controller.ts:50`), and the logger/filter rely on the request id header being set first (`app.module.ts:89-90` comment).
- Why we chose it: Standard Nest/Express behavior; no custom choice involved. Trade-off: order mistakes produce confusing bugs (e.g. `RolesGuard` listed before the JWT guard would see no user).
- Interview answer: "A request goes through middleware, then guards, then pipes, then the handler, with an exception filter catching errors. We put identity checks in guards, input checks in pipes, and rules in services, so each concern has one obvious home."
- Related terms to learn next: Interceptor ordering, Request-scoped context, Short-circuiting in guards, Express vs Fastify adapters.

---

## Part 3 — Cheat sheet to remember

- One request = middleware -> guards -> pipes -> controller -> service -> Supabase/Postgres -> DTO out; errors -> filter.
- Two Supabase clients: **token-scoped** (RLS applies, default) and **admin** (bypasses RLS, only where no policy allows the read/write — e.g. the payment check in `acceptJob`).
- Two validation styles: class-validator classes (global pipe) and Zod schemas (explicit pipe).
- Config: all tunables in `envSchema`, read via `ConfigService<Env, true>`; fail at boot if invalid.
- Deliberately not used: ORM/repository layer, custom interceptors, response envelope, AsyncLocalStorage request context, request-scoped providers.
- App-facing change batching (one line, Flutter): see `docs/19-push-notifications-app-integration-notes.md` for how backend changes were written up for the mobile team.

---

# 03 — The database side: Postgres schema, migrations, RLS, SQL functions, storage, edge functions

Source: `/home/rohankarmacharya/Documents/FreighConxAdminPanel`, branch `main`, commit `778d00f` (read-only). Paths are repo-relative; `file:N` = line checked. Migration files are in `supabase/migrations/`, shortened below to their timestamp + name.
Backend only. Remember: in this project Postgres is the source of truth and the last line of defense; the NestJS API is a gateway in front of it (see section 02, "Layering").

---

## Part 1 — Worked example: one real migration, line by line

File: `supabase/migrations/20260723085243_stripe_connect_payouts.sql` (108 lines). It added driver payouts via Stripe Connect. Line numbers are the file's own. I group lines but nothing is skipped in meaning.

**Lines 1-5 — the header comment.** It states what this migration is and why a new table exists: paying a driver is a *different money movement* from collecting a poster's payment, so it gets its own table and enum "rather than overloading `payment_status`". Lesson: a migration header should say the *why*, because migrations are history you will read later.

**Lines 7-10 — `ALTER TABLE public.driver_details ADD COLUMN ...`.** Adds two columns: `stripe_connect_account_id TEXT NULL` (the driver's Stripe account, empty until onboarding) and `stripe_connect_payouts_enabled BOOLEAN NOT NULL DEFAULT FALSE`. Adding a column with a default is a safe, additive change: existing rows get `FALSE` automatically and nothing old breaks.

**Lines 12-13 — `CREATE TYPE public.payout_status AS ENUM (...)`.** A custom type that only allows `pending`, `in_transit`, `paid`, `failed`. The database itself refuses any other value.

**Lines 15-17 — `ALTER TYPE public.payment_status ADD VALUE IF NOT EXISTS 'disputed'`.** Extends an existing enum. `IF NOT EXISTS` makes it safe to run twice. Enums can grow but not shrink easily, which is why additions are the normal path.

**Lines 19-34 — `CREATE TABLE public.payouts`.**
- `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`: each row gets a random unique id automatically.
- `job_id UUID NOT NULL UNIQUE REFERENCES public.jobs(id) ON DELETE CASCADE`: a foreign key to the job; `UNIQUE` means at most one payout per job; `ON DELETE CASCADE` means deleting the job deletes its payout row.
- `driver_id UUID NOT NULL REFERENCES public.profiles(id)`: foreign key with no cascade, so you cannot delete a driver's profile while payouts point at it (Postgres default behavior, "NO ACTION").
- `gross_amount`, `platform_fee_amount`, `amount` as `NUMERIC(12, 2)`: exact decimals with 2 places — never floating point for money.
- `currency TEXT NOT NULL DEFAULT 'AUD'`, `status ... DEFAULT 'pending'`, `attempts INTEGER NOT NULL DEFAULT 0`: sensible starting values.
- `created_at`/`updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`: timestamps with time zone, filled by the database.
- Line 33: `CONSTRAINT payouts_amount_reconciles CHECK (platform_fee_amount + amount = gross_amount)`: the database refuses any row where the fee plus the driver's amount does not add up to the gross. A bug in the API cannot create unbalanced money.

**Lines 36-37 — two indexes.** On `driver_id` and `status`. Foreign keys are not indexed automatically in Postgres; these make "payouts for this driver" and "all pending payouts" fast.

**Lines 39-40 — `tr_payouts_touch` trigger.** Before every UPDATE on a payout row, call `touch_updated_at()`, which sets `updated_at = now()`. Nobody has to remember to set it.

**Lines 42-43 — `audit_payouts_trigger`.** After any insert/update/delete, call `process_audit_log()`, which writes the old and new row to `audit_logs`. Every money row change leaves a trail.

**Line 45 — `ENABLE ROW LEVEL SECURITY`.** Turns the table "default deny" for the `authenticated` role: with RLS on and no policy, ordinary users see nothing.

**Lines 47-65 — two policies.** "Admins update all" (`has_role(auth.uid(), 'admin')`), and one SELECT policy: admins see all; a driver sees rows where `driver_id = auth.uid()`; a poster sees payouts whose job they posted (a subquery on `jobs`). `auth.uid()` is "the user making this request", taken from their JWT.

**Lines 67-68 — the missing INSERT policy is deliberate.** The comment says only the backend creates payouts. `GRANT SELECT, INSERT, UPDATE ... TO service_role` gives the backend role table access; ordinary users have no INSERT policy, so they cannot create payouts at all.

**Lines 70-81 — `processed_stripe_events`.** A one-column-key ledger (`event_id TEXT PRIMARY KEY`) of webhook events already handled, so a redelivered Stripe webhook is skipped. RLS on, no user policies, only `service_role` gets SELECT/INSERT: pure backend bookkeeping. (The API side: `api/src/modules/payments/webhooks/stripe-webhook.service.ts:74`.)

**Line 84 — `GRANT UPDATE ON public.driver_details TO service_role`.** So the backend can flip the two new Connect columns.

**Lines 86-108 — `get_jobs_due_for_payout(p_cutoff)`.** An SQL function returning "jobs that are delivered, paid, past the hold window, and have no payout yet (or a failed one)". Read it as: join jobs to payments, left-join payouts, filter. `LANGUAGE sql SECURITY DEFINER SET search_path = public` (line 96) means it runs with its owner's rights and with a pinned schema search; `GRANT EXECUTE ... TO service_role` (line 108) means only the backend can call it. (This function was later replaced when payouts moved to a balance ledger: `20260729160000_scheduled_instant_payouts.sql:95` drops it.)

What this migration shows in one file: additive `ALTER`, enum, table, FK, CHECK, UNIQUE, indexes, triggers, RLS, GRANT, idempotency ledger and a SECURITY DEFINER function.

---

## Part 2 — Concepts

### Primary keys and UUIDs (also called: PK, surrogate key, `gen_random_uuid()`)
- In plain English: A primary key is the column that uniquely identifies each row. We use UUIDs (long random ids) instead of counting numbers, so ids can be created anywhere without clashes and do not reveal how many rows exist.
- How FreightConx uses it: Almost every table has `id UUID PRIMARY KEY DEFAULT gen_random_uuid()` (`supabase/migrations/20260515113116_tables.sql:24` for `jobs`). `profiles.id` is different: it is the same id as the login user, `REFERENCES auth.users(id) ON DELETE CASCADE` (`20260515113116_tables.sql:2-4`), so a profile and its auth account share one identity. A few tables use natural keys: `processed_stripe_events.event_id TEXT PRIMARY KEY` (Stripe's event id, `20260723085243_stripe_connect_payouts.sql:74`) and `driver_balances.driver_id` (one row per driver, `20260729160000_scheduled_instant_payouts.sql`).
- Why we chose it: Supabase auth already uses UUIDs; random ids are safe to expose in URLs (`/jobs/<uuid>`) and easy to create from mobile apps or triggers. Trade-off: UUIDs are bigger and slower to index than integers and unreadable to humans when debugging.
- Interview answer: "We use UUID primary keys generated by the database, and the profile id equals the auth user id, so there is one identity across auth and our data. Where a natural key exists, like a Stripe event id, we use that as the key because it also gives us idempotency."
- Related terms to learn next: Surrogate vs natural key, UUID v4 vs v7, Auto-increment sequences, Index bloat.

### Foreign keys and delete behavior (also called: FK, referential integrity, `ON DELETE CASCADE`)
- In plain English: A foreign key says "this column must point at a real row in another table". The `ON DELETE` rule says what happens to child rows when the parent is deleted: cascade (delete them too) or block (the default, "no action").
- How FreightConx uses it: Child rows that make no sense without the parent cascade: `jobs.poster_id ... ON DELETE CASCADE`, `payments.job_id ... ON DELETE CASCADE`, `driver_details.profile_id`, `user_devices.profile_id` (`20260515113116_tables.sql:25`, `:87-88`, `:45-47`, `:77-80`). References that must preserve history do not cascade: `jobs.driver_id REFERENCES public.profiles(id)` and `payouts.driver_id` have no cascade, so a driver with jobs/payouts cannot be hard-deleted (`20260515113116_tables.sql:26`; `20260723085243_stripe_connect_payouts.sql:22`). 26 `ON DELETE CASCADE` clauses exist across migrations; two `SET NULL`/`RESTRICT` clauses.
- Why we chose it: The database, not application code, guarantees there are no orphan rows. Trade-off: cascades can delete more than you expect, so money and history tables avoid them; accounts are soft-deleted instead (see Soft vs hard delete).
- Interview answer: "Foreign keys enforce that every child row has a parent. We cascade where the child is meaningless alone, such as a payment of a job, and deliberately don't cascade on driver references so financial history can't be wiped by a delete."
- Related terms to learn next: Referential integrity, ON DELETE SET NULL/RESTRICT, Orphan rows, Foreign key indexing.

### Constraints (also called: CHECK, UNIQUE, NOT NULL, partial unique index, invariants)
- In plain English: Constraints are rules the database enforces on every write, whoever writes. They turn "this should never happen" into "this cannot happen".
- How FreightConx uses it: `NOT NULL` and `DEFAULT` on nearly every column. `UNIQUE` for one-per-parent: `payments UNIQUE (job_id)`, `user_roles UNIQUE (user_id)`, `user_devices UNIQUE (profile_id, fcm_token)` (`20260515113116_tables.sql:15-22`, `:77-85`, `:87-97`). `CHECK` for business invariants: `payouts_amount_reconciles` (fee + amount = gross, `20260723085243_stripe_connect_payouts.sql:33`) and `verification_documents_exactly_one_parent` (`20260812102830_driver_verification.sql:134`); 43 `CHECK (` clauses across migrations. **Partial unique indexes** enforce "at most one active X": `jobs_one_active_per_driver_idx ON jobs (driver_id) WHERE status IN ('accepted','pickedUp')` (`20260806050220_jobs_one_active_per_driver.sql:10-12`), and `driver_vehicles_one_active`/`_one_pending` (`20260812102830_driver_verification.sql:73-74`). The API depends on the first one: a second concurrent accept raises Postgres error `23505`, which `acceptJob` turns into "You already have an active job" (`api/src/modules/jobs/jobs.service.ts:486-494`).
- Why we chose it: A rule in SQL cannot be bypassed by a bug, a second client (the mobile apps write to Supabase directly) or a race. Trade-off: rules are less visible to API developers and error codes must be mapped to friendly messages (`23505` handling above).
- Interview answer: "We push invariants into the database as constraints, like fee plus net equals gross, or a partial unique index for one active job per driver. That makes them race-proof and independent of which client writes, and the API just translates the constraint error into a clean response."
- Related terms to learn next: Partial index, Exclusion constraint, Race condition, Optimistic concurrency.

### Enums (also called: ENUM types, CREATE TYPE, status columns)
- In plain English: An enum is a column type with a fixed list of allowed values, like `'available' | 'accepted' | ...`. The database rejects anything else.
- How FreightConx uses it: 21 enums, e.g. `app_role`, `job_status`, `payment_status`, `payout_status` (`20260515113059_enums.sql`; later ones in feature migrations). The API mirrors them: value lists in `api/src/modules/jobs/constants/job-status-values.const.ts` are typed `satisfies readonly DbEnum<'job_status'>[]` against the generated DB types, so a drift is a compile error. Changing an enum: `ALTER TYPE ... ADD VALUE [IF NOT EXISTS]` (5 uses, e.g. `20260522102805_job_status_enum_change.sql:1`, `20260723085243_stripe_connect_payouts.sql:17`); once, a "rename old type, create new, convert column, drop old" swap in `20260724095004_remote_schema.sql`.
- Why we chose it: Strong typing in storage, readable values, tiny storage. Trade-off: values cannot be removed or reordered easily, and adding one needs a migration plus an update to API constants and types.
- Interview answer: "Statuses are Postgres enums, so invalid states can't be stored, and our TypeScript constants are checked against the generated types. The cost is that changing the list needs a migration, and only additions are easy."
- Related terms to learn next: State machine, Lookup tables vs enums, Generated types, Migration ordering.

### Timestamps (also called: `TIMESTAMPTZ`, `created_at`/`updated_at`, touch trigger)
- In plain English: Store every moment as a timestamp *with* time zone, so it is an absolute instant and not "10:00 in who knows where". The database fills it in, so clients cannot lie or forget.
- How FreightConx uses it: `created_at TIMESTAMPTZ NOT NULL DEFAULT now()` and `updated_at` on most tables. `updated_at` is maintained by a `BEFORE UPDATE` trigger calling `touch_updated_at()` (function at `20260515113143_database_functions.sql:530-537`; trigger e.g. `tr_jobs_touch`, `20260515114000_triggers.sql:107-109`). Some early tables use `timestamp with time zone null default now()` (the same type, written longhand, and nullable) such as `driver_details` (`20260515113116_tables.sql:45-55`). Business-event times are separate columns, e.g. `jobs.delivered_at` stamped by a trigger (`tr_stamp_job_delivered_at`, `20260724130000_ratings.sql`).
- Why we chose it: Correct across time zones and consistent audit. Trade-off: `updated_at` only changes via the trigger, so bulk SQL that disables triggers would not touch it (not used here).
- Interview answer: "We always use timestamptz with defaults set by the database, and a small trigger keeps updated_at honest. Business moments like delivered_at are their own columns rather than inferred from updated_at."
- Related terms to learn next: UTC, Clock skew, Event time vs processing time, Audit columns.

### Soft delete vs hard delete (also called: `deleted_at`, tombstone, logical delete)
- In plain English: Hard delete removes the row. Soft delete keeps the row and marks it deleted so history, money and references stay intact.
- How FreightConx uses it: Both, by table. Accounts are **soft-deleted**: `profiles.deleted_at` plus a guarded `delete_account()` function that refuses if the user has active jobs or unresolved payouts (`20260730105659_delete_account.sql`: column at `:7`; function from `:27`, header comment above it). Because the old unique email would block re-registration, the plain unique constraint was replaced with a partial unique index `profiles_email_active_key ... WHERE deleted_at IS NULL` (`:12-16`). Media rows are soft-deleted only; the S3 object is never removed (`20260813053727_medias_table.sql:11-14`, `deleted_at` at `:24`). Child data like payments, devices and histories is **hard-deleted by cascade** when their parent job/profile row goes (see Foreign keys).
- Why we chose it: Money and audit history must survive account deletion, and soft-delete is one fast reversible write. Trade-off: every query must remember to ignore deleted rows (partial indexes help), and S3 storage is never reclaimed automatically (the migration says this is accepted for now).
- Interview answer: "Accounts and media are soft-deleted so financial history and references stay valid; truly dependent rows cascade. A partial unique index keeps emails unique among active accounts only, so someone can re-register after deleting."
- Related terms to learn next: Tombstone, GDPR erasure vs retention, Partial index, Archival tables.

### Migration (also called: schema migration, version-controlled DDL, `supabase migration new`)
- In plain English: A migration is a SQL file that changes the database structure, applied in order exactly once. Together the files are the history of the schema, so any new database can be rebuilt by replaying them.
- How FreightConx uses it: 135 files in `supabase/migrations/`, named `YYYYMMDDHHMMSS_description.sql`. The filename is never hand-typed: the convention is `make migration name=your_migration_name`, which runs `supabase migration new` (`supabase/Makefile:23-25`). The first eight (2026-05-15) are the baseline (extensions, enums, tables, functions, policies, realtime, storage, triggers); everything after is a numbered step forward. Migrations are applied by the pipeline: `supabase db push --yes --include-all` (`buildspecs/migrate.yml:110`), which runs only when the push touched `supabase/migrations/**` or `supabase/functions/**` (`supabase/migrations/README.md`).
- Why we chose it: Reviewable, replayable, deployable by CI. Trade-off: no automatic "down" migrations here; undoing is another forward migration.
- Interview answer: "Schema changes are timestamped SQL files created with a Make target, committed with the code, and applied by CI with `supabase db push`. A fresh environment is just the full history replayed."
- Related terms to learn next: Flyway/Liquibase, Down migrations, Schema drift, `supabase db pull`.

### Additive-only, append-only migrations (also called: forward-only, expand/contract, never edit history)
- In plain English: Once a migration is applied somewhere, you never edit it. To change something you write a *new* file. Changes prefer adding (columns, tables, values) over removing.
- How FreightConx uses it: A function that evolved many times has many files: `get_nearby_jobs` is redefined 9 times and `create_job_rpc` 6 times (inventory section (c)); each file re-states the whole function with `CREATE OR REPLACE`. Removal is rare and explicit: 4 files drop columns (e.g. `20260528102926_job_receivers.sql:34-35` drops two columns), and `DROP FUNCTION IF EXISTS ...` (48 occurrences, 31 files) appears when a function's signature or return type must change, because `CREATE OR REPLACE` cannot change those (`20260804103824_create_job_rpc_pricing_snapshot.sql:11-12`). No `DROP TABLE` or `DROP INDEX` appears anywhere. Strictly "additive" is therefore the default, not an absolute: removals exist but are deliberate.
- Why we chose it: Old environments have already run the old files; editing them would make dev/prod disagree. The mobile apps also write straight to Supabase, so old shapes stay valid as long as possible. Trade-off: many near-duplicate function files; to find the current definition you read the latest one (the inventory lists the latest per function).
- Interview answer: "We never edit applied migrations; every change is a new file, using CREATE OR REPLACE for functions and additive columns where possible. When a signature must change we drop and recreate that one function explicitly."
- Related terms to learn next: Expand/contract (parallel change), Backward-compatible schema change, Zero-downtime migrations, Schema registry.

### Replayable and idempotent migrations (also called: `IF NOT EXISTS`, `CREATE OR REPLACE`, `DO $$ ... EXCEPTION`, guard clauses)
- In plain English: An idempotent statement is safe to run twice with the same result. Replayable means you can rebuild an empty database by running every file from the start. Guards like `IF NOT EXISTS` help, but only where they were written.
- How FreightConx uses it: `CREATE OR REPLACE FUNCTION` in 79 files (165 times); `IF NOT EXISTS`/`IF EXISTS` guards in 17 and 52 files. Pattern for objects with no `IF NOT EXISTS`, like enums: wrap in `DO $$ BEGIN CREATE TYPE ... EXCEPTION WHEN duplicate_object THEN NULL; END $$` (`20260724095004_remote_schema.sql:19-23`). Pattern for publications: check `pg_publication_tables` first, then add (`20260807101953_chat_realtime.sql:9-23`). A real replay failure shaped the rules: `20260724095004_remote_schema.sql` came from `supabase db pull` and re-declared objects already made by earlier files, so replaying the full set on an empty database aborted; guards were added, and its header (`:1-12`, "FCX-04") documents exactly why. Inside that file one `DROP TYPE ... CASCADE` is used on purpose, with a comment explaining the dependent function it must drop (`:66-77`). Migrations contain no explicit `BEGIN`/`COMMIT`.
- Why we chose it: CI and fresh environments (and a local `db reset`) must always rebuild. Trade-off: guards add noise and can hide a half-applied state; `CASCADE` is used sparingly (2 real uses) because it silently drops dependents.
- Interview answer: "We make migrations replayable: CREATE OR REPLACE for functions, IF NOT EXISTS where Postgres supports it, and DO-blocks with exception handlers for things like enum types. We hit a real case where a pulled schema broke a fresh replay, so now we guard re-declarations and document why."
- Related terms to learn next: Idempotency, Schema drift, `supabase db reset`, Dependency ordering (CASCADE).

### Migration ordering (also called: timestamp ordering, dependency order, `--include-all`)
- In plain English: Files run in filename order, so a migration can only use things created by earlier files. A timestamp prefix gives a global order that avoids two developers picking the same number.
- How FreightConx uses it: Timestamps order files (baseline `20260515113039` through `20260930174030`). Order matters inside the history: e.g. `20260818080208_repoint_driver_pin_trigger_to_api.sql` states it depends on a fix having "already been applied" and reproduces that fix's state (`:1-9`). CI runs `supabase db push --include-all`, which applies every pending file even if an older timestamp shows up late, which the comment says suits "append-only migrations" (`buildspecs/migrate.yml:102-110`). Never hand-edit the timestamp: use `make migration name=...` (`supabase/Makefile:23-25`).
- Why we chose it: Branches merged out of order still apply. Trade-off: a late-arriving old-timestamp file runs after newer ones, so it must not depend on newer state (and not conflict).
- Interview answer: "Migrations are strictly ordered by timestamp and generated by tooling. Our deploy applies any pending file regardless of gaps, so we write each file against the schema as of its predecessors."
- Related terms to learn next: Merge conflicts in migrations, Squashing migrations, Baseline migration, Dependency graph.

### Row-level security (also called: RLS, `CREATE POLICY`, `auth.uid()`, default-deny)
- In plain English: RLS lets the database decide, per row, whether the current user may see or change it. Switch it on and the table is locked; policies then open specific doors, such as "a driver can read their own payouts".
- How FreightConx uses it: RLS is enabled on every table except one (36 of the 37 tables created; baseline `20260515113215_policies.sql:1-26`). The exception is deliberate: `tracking_code_attempts` has no RLS because it is "touched only by Nest via the service-role client" (`20260728120000_public_parcel_tracking.sql:18-23`). Policies are named, like `"Profiles: Users view own" ... USING (auth.uid() = id)` (`20260515113215_policies.sql:41-43`), with admin variants via `has_role(auth.uid(), 'admin')` (`:31-33`). Policies are per command (SELECT/INSERT/UPDATE) and per role (`TO authenticated`). Example the API relies on: `"Jobs: Drivers can update own jobs" ... USING (auth.uid() = driver_id OR status = 'available') WITH CHECK (auth.uid() = driver_id)` (`20260522121737_job_driver_update.sql:3-8`), which is what makes a driver's accept legal without any elevated function. `USING` filters which existing rows you can touch; `WITH CHECK` validates the row after the change. Deliberately absent policies also matter: `payouts` and `job_earnings` have no authenticated INSERT policy (`20260723085243_stripe_connect_payouts.sql:67`; `20260729160000_scheduled_instant_payouts.sql`). Partition tables needed RLS enabled explicitly, and an event trigger now does it for future partitions (`20260812050614_fix_partition_rls_exposure.sql`).
- Why we chose it: The mobile apps and admin panel talk to Supabase directly, so security has to live where the data is, not only in the API. The API reuses it by calling Supabase with the caller's own token. Trade-off: policy logic in SQL is harder to test and debug than TypeScript, and it can be subtly wrong (see SECURITY DEFINER and recursion below); the API still adds its own role checks.
- Interview answer: "Every table has RLS on (one internal lockout table is deliberately left to the service role), with policies written per command and role, so even a client talking straight to the database can only see its own data. Our API passes the user's token so those same policies apply to API calls too."
- Related terms to learn next: `USING` vs `WITH CHECK`, Multi-tenancy, Policy recursion, Defense in depth.

### The three Supabase roles: anon, authenticated, service_role (also called: Postgres roles, JWT roles, anon key / service key)
- In plain English: Supabase maps every request to one of a few database roles. `anon` is "not logged in"; `authenticated` is "logged in as a user" (RLS applies, using their id); `service_role` is the backend's master key that skips RLS entirely.
- How FreightConx uses it: The API has two clients. Token-scoped: created with the **anon key** plus the caller's JWT in the `Authorization` header, which makes Postgres run as `authenticated` with `auth.uid()` set (`api/src/integrations/supabase/supabase.service.ts:33-39`). Admin: created with the **service role key**, bypasses RLS, used only for system work (`:45`). Migrations mirror this with explicit grants: ordinary tables `GRANT SELECT, INSERT, UPDATE ... TO authenticated` (`20260522064703_grant_table_access.sql:1-10`), backend-only tables `GRANT ... TO service_role` and no authenticated write policy (`20260723085243_stripe_connect_payouts.sql:68`, `:81`), and `process_audit_log` inserts restricted to `service_role` with `REVOKE INSERT ... FROM authenticated` (`20260819081230_restrict_audit_logs_insert_to_service_role.sql:23-29`). `anon` is used sparingly: only `login_config` is readable by it (`20260701074336_login_config.sql:9-13`). Public parcel tracking does **not** use `anon`: Supabase's anonymous sign-in issues a session with role `authenticated`, so the policy is gated on the `is_anonymous` claim instead (`20260728120000_public_parcel_tracking.sql:72-86`). The `anon_key` also appears in the older trigger functions, as a bearer token for edge-function calls, read from Supabase Vault (`20260515113143_database_functions.sql:241`).
- Why we chose it: Least privilege: user work runs as the user; only system work uses the master key. Note service_role skips RLS but table GRANTs still have to exist, which is why migrations grant it table access explicitly (e.g. `20260526113641_grant_payments_to_service_role.sql:1`). Trade-off: a leaked service role key is total access; it only lives in the API secret, never the clients.
- Interview answer: "User calls run as the authenticated role with their JWT, so RLS applies; the service role is the backend's bypass key and is used only where no user policy could allow the operation, such as writing payout rows. Anonymous visitors use anonymous sign-in sessions with a claim check rather than the anon role."
- Related terms to learn next: Principle of least privilege, JWT claims, GRANT vs policy, Service-account key management.

### SQL functions / RPC (also called: stored procedures, PL/pgSQL, `supabase.rpc()`)
- In plain English: A SQL function is code stored in the database that you call by name. Doing several steps inside one function means they happen together, next to the data, in one round trip.
- How FreightConx uses it: About 90 functions. The API calls ~65 of them with `supabase.rpc('name', {...})` (e.g. `validate_job_delivery_location`, `submit_rating`, `reserve_scheduled_payout`; `api/src/modules/jobs/jobs.service.ts:544`). Language is `sql` for single queries (`get_jobs_due_for_payout`, `has_role`) and `plpgsql` for logic with variables and `RAISE EXCEPTION` (`delete_account`, `20260730105659_delete_account.sql:27-35`). Parameters are named `p_...`, locals `v_...`. Functions that change shape get a drop-and-recreate (see additive-only).
- Why we chose it: Atomic multi-step rules (see Transactions), logic shared by every client (admin, API, mobile), and fewer round trips. Trade-off: logic in SQL is harder to unit test and version-diff than TypeScript; the repo has no SQL tests.
- Interview answer: "Rules that must be atomic or shared by every client are SQL functions called through RPC. They live in migrations, so they are versioned and deployed with the schema."
- Related terms to learn next: PL/pgSQL, Stored procedure vs function, Function volatility (`STABLE`), RPC.

### SECURITY DEFINER and `search_path` (also called: definer's rights, privilege escalation, `row_security = off`)
- In plain English: Normally a function runs with the caller's permissions. `SECURITY DEFINER` makes it run with the permissions of whoever *created* it, so it can do things the caller can't (for example, read all roles). Because that is powerful, you must pin `search_path` so a caller can't trick the function into using a look-alike table in their own schema.
- How FreightConx uses it: 146 function definitions are `SECURITY DEFINER`; 139 of them also pin `SET search_path = public` (counted over all migration files; the seven without it are baseline helpers `touch_updated_at`, `register_device`, `unregister_device` and `process_audit_log` revisions). Example: `has_role()` (`20260515113143_database_functions.sql:3-6`). Two subtleties we hit: (1) a definer function owned by `postgres` can still be filtered by RLS on another table, so `has_role` was fixed with `SET row_security = off` (`20260519142614_fix_has_role_rls.sql:1-5`), and the same fix was applied to `process_audit_log` (`20260819081230_restrict_audit_logs_insert_to_service_role.sql:31-33`; its comment explains this is the third time the pattern appeared, `:12-19`). (2) Access is controlled by grants on the function itself: `GRANT EXECUTE ... TO service_role` for backend-only functions (`20260731102147_audit_log_descriptions.sql:483`) versus the default `PUBLIC` execute for the rest.
- Why we chose it: It lets the API/mobile call a narrow, validated operation (approve a driver, send a chat message) without being granted broad table writes. Trade-off: every SECURITY DEFINER function is a place where you must do your own authorization checks (e.g. compare `auth.uid()`), which is why they were reviewed one by one.
- Interview answer: "SECURITY DEFINER functions run as their owner, so we use them for narrow privileged operations, and we always pin search_path to avoid hijacking. We learned that definer functions can still hit RLS recursion on tables they read, and fixed that with row_security off on helpers like has_role."
- Related terms to learn next: Privilege escalation, `search_path` injection, RLS recursion, `REVOKE ... FROM PUBLIC`.

### Triggers (also called: DB triggers, `BEFORE`/`AFTER`, row-level trigger, `pg_net`)
- In plain English: A trigger runs a function automatically when a row is inserted, updated or deleted. It is "whenever X happens in the table, also do Y", enforced no matter which client made the change.
- How FreightConx uses it: Four jobs. (1) Housekeeping: `touch_updated_at` on `BEFORE UPDATE` (e.g. `tr_jobs_touch`, `20260515114000_triggers.sql:107-109`). (2) Audit: `AFTER INSERT OR UPDATE OR DELETE ... EXECUTE FUNCTION process_audit_log()` on 15 tables (e.g. `audit_jobs_trigger`, `:8-12`), writing old/new row JSON to `audit_logs`; an optional description is passed through a transaction-local setting `app.audit_description` (read at `20260819081230_restrict_audit_logs_insert_to_service_role.sql:51`). (3) Derived rows: a payment row is created for every new job by `tr_after_job_insert_payment` (`20260515114000_triggers.sql:91-94`, function at `20260515113143_database_functions.sql:95-115`); job status changes are logged (`tr_log_job_status_histories`, `:96-101`). (4) Notifications: status-change triggers call `net.http_post` (the `pg_net` extension) to send pushes/SMS, and a trigger can use a `WHEN (OLD.x IS DISTINCT FROM NEW.x)` filter so it fires only on a real change (`on_profile_status_update`, `:63-70`). Since 2026-08, those HTTP triggers call the NestJS API with a shared-secret header read from Supabase Vault instead of an edge function URL (`20260816143012_repoint_push_triggers_to_api.sql`).
- Why we chose it: The mobile apps write to Supabase directly, so only a trigger is guaranteed to run for every writer. Trade-off: invisible side effects (a profile update can fire a push), harder debugging, and a failing trigger aborts the caller's whole transaction: when the vault secrets were missing, `net.http_post` failed on a NULL url and broke driver license submission, hence the guard migration (`20260817105816_guard_push_triggers_missing_vault_secrets.sql:1-12`).
- Interview answer: "We use triggers for things that must happen regardless of which client writes: updated_at, audit rows, the payment row for a new job, status history. For notifications, triggers make an async HTTP call into our API using pg_net, authenticated by a vault-stored secret."
- Related terms to learn next: Event-driven design, pg_net / async HTTP, Trigger recursion, Transactional outbox.

### Indexes (also called: B-tree, GiST, partial index, unique index)
- In plain English: An index is a lookup structure that makes a query fast, like a book's index. Postgres makes one for each primary key and unique constraint but *not* for foreign keys, so you add those yourself.
- How FreightConx uses it: 44 `CREATE INDEX` statements. Foreign-key and filter columns: `payouts_driver_id_idx`, `payouts_status_idx` (`20260723085243_stripe_connect_payouts.sql:36-37`), `idx_medias_uploader_id` (`20260813053727_medias_table.sql:27`), verification document indexes per parent (`20260812102830_driver_verification.sql:140-142`). Geospatial: GiST on geography columns for "nearby" queries, e.g. `driver_locations_geo_idx ... USING gist(coordinates)` (`20260519115929_driver_locations.sql:14`). Partial unique indexes as business rules (see Constraints). `jobs` stores pickup/dropoff as `GEOGRAPHY(POINT, 4326)` with `GENERATED ALWAYS AS (st_x(...)) STORED` lat/lng columns (`20260515113116_tables.sql:31-38`).
- Why we chose it: Index the columns we filter and join on; partial indexes double as constraints. Trade-off: each index costs write speed and space, so they were added with the features that needed them rather than all at once (inferred from the history: indexes appear in each feature's own migration).
- Interview answer: "We index foreign keys and the columns we filter by, use GiST indexes for geospatial lookups, and use partial unique indexes when a rule only applies to some rows, like one active job per driver."
- Related terms to learn next: B-tree vs GiST, `EXPLAIN ANALYZE`, Covering index, Index selectivity.

### Transactions and locking (also called: atomicity, ACID, `FOR UPDATE`, row lock)
- In plain English: A transaction groups steps so they all succeed or none do. A row lock (`SELECT ... FOR UPDATE`) makes a second request touching the same row wait, so two requests can't both spend the same balance.
- How FreightConx uses it: The unit of atomicity is the **function call**: a PL/pgSQL function body runs as one transaction. The API's Supabase client does not expose multi-statement transactions, so multi-step money rules are written as functions (inferred reason for payouts; the tracking-lockout migration states it outright for its counter: supabase-js has no way to express `failed_count = failed_count + 1` as one statement, so a function is used, `20260728120000_public_parcel_tracking.sql:29-34`; also consistent with `payouts.service.ts:47-51`, "Reservation ... always happens via a locked RPC ... so concurrent withdrawal attempts ... can't overdraw it"). `reserve_scheduled_payout` locks the driver's balance row with `FOR UPDATE`, zeroes it, and inserts the payout in the same call (`20260731102147_audit_log_descriptions.sql:449-481`, lock at `:465`). `set_config('app.audit_description', ..., true)` is transaction-local (`:460`). Single conditional UPDATEs act as lightweight locks too: `acceptJob` updates `WHERE status = 'available'`, so only one racer matches (`jobs.service.ts:478-484`). Migration files themselves contain no `BEGIN`/`COMMIT`.
- Why we chose it: Money correctness: check-and-change in one locked step. Trade-off: the logic lives in SQL; and the money crossing to Stripe is outside any DB transaction, so the flow is reserve first (in the DB), then call Stripe with an idempotency key (`api/src/modules/payments/payouts/payouts.service.ts:335`).
- Interview answer: "Anything that must be all-or-nothing is a SQL function, so it runs as one transaction. For balances we lock the row with FOR UPDATE inside the function, so concurrent withdrawals can't overdraw it."
- Related terms to learn next: ACID, Isolation levels, Deadlocks, Optimistic vs pessimistic locking.

### Supabase Storage buckets and policies (also called: `storage.buckets`, `storage.objects` policies, private bucket)
- In plain English: Supabase Storage keeps files in buckets and treats each file as a row in `storage.objects`, so access is controlled with the same RLS policies as tables.
- How FreightConx uses it: One bucket was created in the baseline: `driver_documents`, private (`public = false`), with two policies on `storage.objects`: an authenticated user may INSERT only into a folder named with their own id (`(storage.foldername(name))[1] = auth.uid()::text`), and SELECT is allowed to the owner or an admin (`supabase/migrations/20260515113943_storage.sql:1-23`). That bucket is now legacy: documents moved to S3 with a `medias` table that records who uploaded what (`20260813053727_medias_table.sql:1-14`, "Replaces direct Supabase Storage access ... with S3"), and the current API/admin code has no `storage.from(...)` calls (checked by grep). The API serves S3 files through short-lived presigned URLs (`api/src/integrations/s3/s3.service.ts:85`).
- Why we chose it: Supabase Storage + RLS was the simplest first step; S3 later (inferred: consistent with the infra's S3 module and the generic media module plans 16/17). Trade-off with the table design: deleting a media is soft (`deleted_at`), so S3 objects are never removed automatically.
- Interview answer: "Our first file storage was a private Supabase bucket where RLS policies on storage.objects restricted each user to their own folder. We later moved to S3 behind a generic media table and presigned URLs, which fits our API-centred uploads."
- Related terms to learn next: Presigned URL, Object storage, Bucket policy, Content-type validation.

### Edge functions: what they were and why we moved away (also called: Supabase Edge Functions, Deno functions, serverless, strangler fig)
- In plain English: Edge functions are small serverless programs (Deno, TypeScript) hosted by Supabase and reachable by URL. We used them early for things the database couldn't do: send a push, send an SMS, talk to Stripe or Twilio.
- How FreightConx uses it: 10 functions still exist in `supabase/functions/`: legacy payment (`initiate_payment`, `verify_payment`, `stripe_webhook`), push (`send_push_notifications`, `send_job_status_notifications`), SMS/OTP (`send_tracking_sms`, `twilio_status_callback`, `send_driver_pin`, `check_otp`, `send_phone_otp`). They read secrets with `Deno.env.get(...)` and an ad hoc presence check inside the handler (e.g. `supabase/functions/check_otp/index.ts:9-11`, `:17-22`) and call vendors directly. They were invoked mostly by Postgres triggers via `net.http_post` (plan 19 §1). The move to `api/` followed the **strangler-fig** strategy: build the NestJS equivalent, leave the edge function untouched as a dormant rollback, repoint only the callers (plans 19, 20, 21: `docs/plans/19-push-notifications-edge-function-migration.plan.md:1-8`; migrations `20260816143012`, `20260817070302`, `20260818080208`). The edge versions are not deleted. Payments are also now in `api/`: CLAUDE.md calls `initiate_payment`/`verify_payment` legacy, superseded by `api/`'s payments module.
- Why we chose it (documented facts, then my inference): The repo shows what edge functions lacked compared with `api/`: they have no test files, check env vars only ad hoc inside each handler, and trigger URLs were hardcoded; a hardcoded host that did not resolve silently failed for weeks because `pg_net` is asynchronous and raises no error in the triggering transaction (`20260729140000_fix_dead_edge_function_host.sql:1-14`); `send_driver_pin` called a Twilio endpoint that matches no documented REST resource (`docs/notes-group-b-driver-pin-investigation.md`, finding 1); the two push functions share duplicated FCM code (plan 19 §3.2). `api/` already had typed env validation, throttling, guards, Swagger, unit tests and structured logging (section 02). So the reason for consolidating business logic into one tested codebase is **(inferred)** from that evidence; no single sentence in the plans says it. Trade-off: the trigger-to-API bridge needed a new auth primitive (`InternalTriggerGuard` shared-secret header, secret in Vault; spec 19 Decisions 1-4) and the API must be reachable from Postgres; two parallel implementations coexist until the dormant functions are removed.
- Interview answer: "Edge functions got us started quickly, but they were untested and configured ad hoc, and one failure went unnoticed for weeks because pg_net is fire-and-forget. We used a strangler-fig migration: rebuilt each function in NestJS with tests and validation, repointed the triggers via a shared-secret header, and left the old functions as a rollback path."
- Related terms to learn next: Strangler fig pattern, Serverless vs long-running service, Fire-and-forget vs delivery guarantees, Supabase Vault.

---

## Part 3 — Quick reference

- **New table checklist (from the payouts example):** UUID pk, `NOT NULL`/defaults, FK with a conscious `ON DELETE`, `CHECK` for invariants, index FK and filter columns, `touch_updated_at` trigger, audit trigger if it holds money/state, `ENABLE ROW LEVEL SECURITY`, policies per role or deliberately none, `GRANT` to `service_role` if the backend writes it.
- **Change an existing thing:** new migration only; `CREATE OR REPLACE` for functions, `DROP FUNCTION IF EXISTS` first if the signature/return type changes, `ADD VALUE IF NOT EXISTS` for enums; update `api/` constants and `database.types.ts` after a migration (CLAUDE.md "Database").
- **Who may do what:** token-scoped client = `authenticated` + RLS; admin client = `service_role` bypass; DB-triggered calls into the API use the shared-secret header.
- **Deliberately not used:** no down migrations, no ORM/repository layer (section 02), no SQL tests in the repo, no hard delete for accounts, no `BEGIN`/`COMMIT` in migration files.
- Flutter note (one line): the mobile apps read/write Supabase directly, which is why RLS, triggers and constraints (not just API checks) carry the rules.

---

# 04 — Authentication, authorization and security

Source: `/home/rohankarmacharya/Documents/FreighConxAdminPanel`, branch `main`, commit `778d00f` (read-only). Paths are repo-relative; `file:N` = line checked. Backend only (the admin-panel findings in the audit are out of scope and only named).

Two things to know before reading:
1. The repo contains a security review, `docs/Security, Risk, and Consistency Audit By Claude.md` (docket FCX-AUD-01, 34 findings "FCX-01 ... FCX-34", static review at an earlier commit). Part 3 explains the hardening work using it, checked against the code as it stands now. That document quotes live credentials; I have **not** copied any of them here.
2. Sections 02 and 03 already explain guards, DTOs, RLS, SECURITY DEFINER and audit triggers in depth. Here I focus on the security *reasoning* and point back rather than repeat.

---

## Part 1 — The security picture in one page

Every request is checked in layers. If one layer has a bug, the next still stops the attacker:

```
Network      CORS allow-list, throttling (per IP / per user), webhook signatures
Identity     SupabaseJwtGuard  -> who are you?  (token verified by Supabase Auth)
Role         RolesGuard         -> may this role call this route?
Input        ValidationPipe / Zod -> is the data well-formed, unknown fields rejected?
Ownership    service + RLS + SQL functions -> is this YOUR job / message / media?
Database     RLS policies, constraints, GRANTs, SECURITY DEFINER checks (last line)
After        audit triggers (tamper-resistant), sanitized errors, safe logs
```

Two Supabase clients carry the identity: a token-scoped one (RLS applies) and a service-role one (bypasses RLS, used only for system work) — `api/src/integrations/supabase/supabase.service.ts:33-39`, `:45`.

---

## Part 2 — Concepts

### Authentication (also called: authn, "who are you", Supabase Auth, bearer token auth)
- In plain English: Authentication proves who is calling. Users sign in through Supabase Auth (outside our API) and get a token; every API call carries that token, and the API checks it before doing anything.
- How FreightConx uses it: `SupabaseJwtGuard` reads `Authorization: Bearer <token>`, builds a Supabase client with that token and calls `supabase.auth.getUser()`; no token or an invalid/expired one gives 401; success stores `request.user` and a token-scoped `request.supabase` on the request (`api/src/common/guards/supabase-jwt.guard.ts:14-30`). The API never sees passwords. Anonymous visitors (public parcel tracking) use Supabase *anonymous sign-in*; the API requires them to already hold a real anonymous session and pass its user id (`api/src/modules/public-tracking/public-tracking.controller.ts:40-41`, route description).
- Why we chose it: Delegating login to Supabase means no password storage or session code of our own, and the same token works for the database's RLS. Trade-off: `getUser()` is a network call to Supabase Auth on every guarded request, instead of verifying the token's signature locally (inferred: chosen because the same call yields a token-scoped client and fully validates revocation/expiry).
- Interview answer: "Users authenticate with Supabase Auth and send a bearer JWT. Our guard validates it by asking Supabase who the token belongs to, then attaches the user and a client scoped to that token so everything downstream runs as that user."
- Related terms to learn next: OAuth2/OIDC, Session vs token auth, Refresh tokens, Anonymous sessions.

### JWT (also called: JSON Web Token, bearer token, claims)
- In plain English: A JWT is a signed text token carrying facts ("claims") about the user: who they are, when it expires, which database role to use. Anyone can read it, but only the issuer can sign it, so it can't be forged or edited.
- How FreightConx uses it: The same token is used twice: the API validates it (above) and Postgres reads it inside RLS via `auth.uid()` and `auth.jwt()`. The token's database role is `authenticated`; anonymous-sign-in sessions also have role `authenticated`, so policies tell them apart with the `is_anonymous` claim, e.g. `COALESCE((auth.jwt() ->> 'is_anonymous')::boolean, false) = true` (`supabase/migrations/20260728120000_public_parcel_tracking.sql:72-86`). After tagging a tracker session the caller must refresh the session so the new `app_metadata` appears in a newly issued token (same controller description).
- Why we chose it: One identity format for app, API and database. Trade-off: claims are frozen until the token is re-issued (hence the refresh step), and a leaked token works until it expires.
- Interview answer: "A JWT is a signed bundle of claims. We use Supabase's: our API validates it, and Postgres RLS reads claims from the same token like the user id and the anonymous flag, so one token drives both API and database authorization."
- Related terms to learn next: Token expiry/rotation, JWT claims (`sub`, `role`), Signature algorithms, Token revocation.

### Authorization: roles and guards (also called: authz, RBAC, role-based access control, `@Roles`)
- In plain English: Authorization decides what an identified user may do. We use roles: `admin`, `poster`, `driver`. A route says which roles may call it and a guard enforces it.
- How FreightConx uses it: Roles live in the `user_roles` table (enum `app_role`). `@Roles('driver')` marks the route; `RolesGuard` reads that metadata, looks up the caller's role through their own client and throws 403 "Insufficient role for this resource" on mismatch or error; it also stores `request.role` (`api/src/common/guards/roles.guard.ts:17-38`). Standard combo `@UseGuards(SupabaseJwtGuard, RolesGuard)` is on 26 controller usages, e.g. `jobs.controller.ts:50`. The same rule exists in the database as `has_role(auth.uid(), 'admin')` inside policies, so the API check is not the only one (`supabase/migrations/20260515113143_database_functions.sql:3-6`). Fail-closed: a route with no `@Roles` is open to any authenticated user, so each controller lists its role explicitly (section 02 explains the decorator/guard link).
- Why we chose it: Three clear roles match the three user types; guard + decorator keeps route code short. Trade-off: role changes need a DB row change, and the guard costs one extra query per request.
- Interview answer: "We use role-based access control: roles live in a table, routes declare allowed roles with a decorator, a guard enforces it, and the same role check is repeated inside Postgres policies so a client bypassing the API still hits it."
- Related terms to learn next: RBAC vs ABAC, Policy engines, Scope-based auth, Privilege escalation.

### Ownership checks (also called: object-level authorization, IDOR protection, "is this yours?")
- In plain English: Being a driver is not enough; you may only act on *your* job. Checking that the specific record belongs to the caller stops one user from reading or changing another user's data by guessing ids (IDOR: insecure direct object reference).
- How FreightConx uses it: Three layers carry it. (1) RLS policies keyed on `auth.uid()`: e.g. drivers see payouts where `driver_id = auth.uid()` (`supabase/migrations/20260723085243_stripe_connect_payouts.sql:55-65`). (2) SQL functions compare the caller to the record: chat `send_message` raises "Not a party to this thread" unless caller is the thread's poster or driver (`20260727130100_in_app_chat.sql:139-140`); `submit_rating` raises "Not a party to this job" (`20260724150000_fix_submit_rating_make_interval.sql`, search `Not a party`). (3) Service code: the PIN check loads the job through the caller's RLS-scoped client and requires `job.driver_id === user.id` (`api/src/modules/driver-pin/driver-pin.service.ts:99-116`) and answers with the **same** 403 whether the job doesn't exist or isn't yours, so ids can't be probed. Identity comes from the token, never from the body: media uploads use `request.user.id` as uploader (`api/src/modules/medias/medias.controller.ts:78`), the S3 key embeds it (`medias.service.ts:137`), and driver-verification SQL requires `m.uploader_id = v_profile_id` before accepting a media id (`20260813083527_driver_verification_medias_migration.sql:77`, `:123`, `:169`, `:223`).
- Why we chose it: Roles alone leave "driver A touches driver B's job" open; ownership closes it. Trade-off: every new table/function needs its own ownership rule; the SQL ones aren't unit-tested here (repo has no SQL tests).
- Interview answer: "Beyond roles we check ownership of each record: RLS ties rows to `auth.uid()`, SQL functions verify the caller is a party to the thread or job, and the API takes the user from the token, never from the request body. We also return the same error for 'not found' and 'not yours' so ids can't be enumerated."
- Related terms to learn next: IDOR/BOLA, Enumeration attacks, Confused deputy, Multi-tenancy isolation.

### Least privilege and defense in depth (also called: minimal permissions, layered security)
- In plain English: Give every piece only the access it needs, and don't rely on one check. If one layer is wrong, another still protects you.
- How FreightConx uses it: Token-scoped client by default; service-role client only where no user policy could allow the operation, e.g. reading an unaccepted job's payment (`api/src/modules/jobs/jobs.service.ts:462-476`) or writing payout rows (`20260723085243_stripe_connect_payouts.sql:67-68`). Backend-only tables get no authenticated write policy, only `GRANT ... TO service_role`. Functions are granted per caller: `GRANT EXECUTE ... TO service_role` for backend-only (`20260731102147_audit_log_descriptions.sql:483`). Money invariants are CHECK constraints so even a buggy API can't write unbalanced rows (`payouts_amount_reconciles`). Roles are checked in API *and* RLS. See section 03 for the three Supabase roles.
- Why we chose it: The mobile apps write to Supabase directly, so the API can't be the only gate. Trade-off: the same rule appears in two or three places and must be kept consistent.
- Interview answer: "We run as the user wherever possible and reserve the service-role key for system work. Rules are enforced at several layers (API roles, RLS, constraints), so a mistake in one doesn't become a breach."
- Related terms to learn next: Zero trust, Blast radius, Separation of duties, Capability-based security.

### Input validation and mass-assignment protection (also called: whitelisting, schema validation, "never trust the client")
- In plain English: Treat every incoming value as hostile until checked: right type, right size, only allowed fields. Mass assignment is when a client sneaks extra fields (like `role: admin`) that the server blindly saves.
- How FreightConx uses it: Global `ValidationPipe({ whitelist, forbidNonWhitelisted, transform })` rejects unknown fields (`api/src/main.ts:62-67`); path ids must be UUIDs (`@IsUUID()`, `dto/job-id-param.dto.ts`); Zod schemas bound values, e.g. latitude -90..90 (`api/src/modules/jobs/dto/mark-job-delivered.dto.ts`); radius values are range-checked against env limits (`jobs.service.ts:652`); phone numbers are normalized then matched against an E.164 regex before any SMS (`driver-pin.service.ts:22`, `:41-42`, and `assertValidPhone`). Uploads: 20 MB per file, max 10 files (`api/src/modules/medias/media-upload-limits.constant.ts`) and a MIME allow-list per field for verification documents (`api/src/modules/driver-verification/multer-options.util.ts:36-38`). The DB repeats this with enums, `NOT NULL` and CHECKs. Statuses and roles can't be set freely by users: see the hardening findings.
- Why we chose it: Reject early, cheaply and in one place. Trade-off: strict mode means unknown fields are a 400 rather than ignored, which clients must respect (stated in section 02).
- Interview answer: "We validate at the edge with a whitelisting pipe and Zod schemas, bound sizes and ranges, and the database re-enforces types and constraints. Unknown fields are rejected so a client can't smuggle in privileged ones."
- Related terms to learn next: Mass assignment, Parameterised queries, File-upload security (MIME sniffing), Output encoding.

### Secrets and configuration (also called: secrets management, Secrets Manager, Vault, `.env`)
- In plain English: Secrets are keys and tokens that grant power (Stripe, Twilio, database admin, signing keys). They must live outside the code and outside git, be loaded safely at runtime, and never appear in logs.
- How FreightConx uses it: Locally `.env` files are git-ignored (`.gitignore:21-26`, only `*.example` files are tracked; checked with `git ls-files`). Deployed, `loadRuntimeSecrets()` reads one Secrets Manager JSON into `process.env` before Nest boots and exits the process if it fails, so a container never runs without its credentials (`api/src/config/secrets.loader.ts`, called at `main.ts:16`). Migration credentials sit in a *separate* secret, so the stage that can rewrite the schema doesn't also hold payment credentials (`buildspecs/migrate.yml:6-12`). Trigger-to-API secrets live in Supabase Vault and are read at call time (`20260817105816_guard_push_triggers_missing_vault_secrets.sql:45`). Env values are validated at startup (section 02). Code fails closed when a secret is absent: webhook and guard code throw a 500 "is not configured" instead of skipping verification (`stripe-webhook.service.ts:43-50`, `internal-trigger.guard.ts:35-39`, `twilio-signature.guard.ts:39-43`). The OTP code is never logged (`twilio.service.ts` comment "Never log `code`"). The working tree contains no Twilio-style account/service identifiers (pattern search found none).
- Why we chose it: Secrets in code leak through git history, which can't be un-leaked; rotating is the only cure (see FCX-02). Trade-off: adding a setting is a manual paste into the secret; local and deployed config come from different places.
- Interview answer: "Secrets never live in git: `.env` is ignored, production loads one Secrets Manager blob before the app boots and refuses to start if it can't, and database trigger secrets sit in Vault. If a secret is missing, our verification code fails closed instead of skipping the check."
- Related terms to learn next: Secret rotation, Least-privilege IAM, Git history scrubbing, KMS/envelope encryption.

### Shared-secret service-to-service auth and constant-time comparison (also called: internal API key, `InternalTriggerGuard`, `timingSafeEqual`)
- In plain English: When our own database calls our API there is no user token, so the call proves itself with a secret header only both sides know. Comparing secrets must take the same time whether the first or last byte is wrong; otherwise an attacker can learn the secret byte by byte from response timing.
- How FreightConx uses it: Database triggers send `x-internal-trigger-secret` (value from Vault); `InternalTriggerGuard` compares it to `PG_TRIGGER_SHARED_SECRET` with a length check then `crypto.timingSafeEqual`, and returns a generic 401 on any mismatch (`api/src/common/guards/internal-trigger.guard.ts:30-52`). Used on push, job-broadcast, tracking-SMS and driver-pin-send routes (combined with `ThrottlerGuard`). The header name is a protocol constant, only the value is config (spec 19 Decision 2). Those routes also exclude themselves from the user flow: no JWT, no `request.user`.
- Why we chose it: Simplest authentication that fits pg_net (no signature scheme available). Trade-off: a single shared secret for all trigger callers; one distinct value per environment (`api/src/config/env.validation.ts:185-189`).
- Interview answer: "Trigger-to-API calls authenticate with a shared secret header, checked in constant time with `timingSafeEqual` and a generic 401, and the secret lives in the database's Vault and our secret store."
- Related terms to learn next: HMAC request signing, mTLS, Timing attacks, Secret rotation.

### OTP and PIN flows (also called: Twilio Verify, delivery PIN, one-time passcode)
- In plain English: A one-time code proves someone is physically present. At delivery, the receiver is texted a code; the driver must read it back from the receiver. We let Twilio generate, send and check the code so we never store it.
- How FreightConx uses it: When a job becomes accepted a trigger calls `POST /driver-pin/send` (shared-secret guard); the service normalizes the phone to E.164, saves it to `job_receivers.phone`, then starts a Twilio Verify check (`driver-pin.service.ts:34-89`). The driver later submits the code to `POST /driver-pin/check` (JWT + `driver` role + per-user throttle, 5/min default) (`driver-pin.controller.ts`); the service verifies the job is theirs (uniform 403) and checks the code with Twilio against the stored phone, never re-normalizing or taking the phone from the request (`:92-146`). Delivery itself, `PATCH /jobs/:jobId/deliver`, orders its checks **cheap and free-to-retry first, single-use spend last**: location geofence precheck RPC (`jobs.service.ts:547`), payment must be paid (`:567`), PIN check only if the delivery needs one (`:598`; "authority to leave" deliveries use a delivery photo instead), then the atomic `complete_job_delivery` RPC (`:613`). The comment says the order exists because a Verify code is single-use and shouldn't be spent on a delivery that will be rejected (`:564-566`). This route has its own throttle because it spends a PIN-check attempt (env comment, `env.validation.ts:244-251`). The code is never logged.
- Why we chose it: Twilio Verify handles code generation, expiry and attempt limits (our throttle is complementary to Twilio's own `max_attempts_reached`, per the env comment). Trade-off: dependency on Twilio availability; the phone number is stored in our DB; failures from Twilio surface as 400 "Twilio error: ...".
- Interview answer: "Delivery needs a code the receiver gets by SMS through Twilio Verify. We rate-limit checks per user, verify the driver owns the job before checking, never log or store the code, and order the checks so a single-use code is only spent when everything else has passed."
- Related terms to learn next: TOTP/HOTP, Brute-force protection, E.164, Replay attacks.

### Webhook signature verification and idempotency (also called: Stripe-Signature, `X-Twilio-Signature`, raw body, event dedupe)
- In plain English: A webhook is an outside service calling us. Anyone can post to that URL, so we verify a cryptographic signature proving the sender really was Stripe or Twilio and the body wasn't altered. Providers also redeliver events, so handling must be safe to repeat.
- How FreightConx uses it: Stripe: Nest keeps the raw body (`rawBody: true`, `main.ts:28`); the controller rejects missing body/header; the service calls `stripe.webhooks.constructEvent(rawBody, signature, secret)` and answers 400 on failure, logging a warning (`stripe-webhook.controller.ts:26-37`; `stripe-webhook.service.ts:32-67`). Then idempotency: the event id is inserted into `processed_stripe_events` first, a unique-violation (`23505`) means "already handled" and returns 200 as a no-op (`:73-83`). State changes are guarded, `UPDATE ... WHERE status IN (allowed previous states)`, so a late or out-of-order event can't overwrite newer state (`:130-142`). Handled events: `payment_intent.succeeded`, `payment_intent.payment_failed`, `charge.refunded`, `charge.dispute.created`, `account.updated` (`:94-123`). Twilio: `TwilioSignatureGuard` uses the official SDK's `validateRequest` with the configured callback URL (not a reconstructed one) and 401s otherwise (`twilio-signature.guard.ts:28-53`; `twilio.service.ts` `validateSignature`). The status-callback route also has a throttler.
- Why we chose it: A missing signature check lets anyone mark payments paid or SMS delivered. Trade-off: the event id is recorded before processing, so each event is processed at most once (a thrown handler error propagates as a failure to Stripe, but the same event id won't re-run its side effects on redelivery); the code accepts that to guarantee no double-processing (code order, `:71-88`).
- Interview answer: "Every webhook is verified with the provider's signature over the raw body, then deduplicated by event id, and state transitions are conditional on the previous state so redeliveries and out-of-order events can't corrupt data."
- Related terms to learn next: HMAC, Replay attacks, At-least-once delivery, Idempotency keys.

### Audit logging and audit-log forgery (also called: audit trail, tamper-evident logging, non-repudiation)
- In plain English: An audit log answers "who changed what, when". It is only worth anything if the people being audited can't write to it. **Audit-log forgery** means someone inserts fake rows (a made-up actor, action or time) to frame someone else, hide their own actions by flooding the table, or discredit the log.
- How FreightConx uses it: Rows are written by database triggers, not by application code: `AFTER INSERT OR UPDATE OR DELETE ... EXECUTE FUNCTION process_audit_log()` on 15 tables including jobs, payments, payouts, ledgers (`supabase/migrations/20260515114000_triggers.sql`; `20260731102147_audit_log_descriptions.sql`). The trigger function records old/new row JSON and the caller's `auth.uid()` (`changed_by` default); an optional human description is passed through a transaction-local setting `app.audit_description` (`20260819081230_restrict_audit_logs_insert_to_service_role.sql:51`). **The forgery hole and its fix:** the original policy let *any authenticated user* insert audit rows (`INSERT TO authenticated, service_role WITH CHECK (true)`, `20260515113215_policies.sql:248-251`), the audit doc's FCX-06. The fix drops that policy, creates an INSERT policy for `service_role` only, and revokes INSERT from `authenticated` (`20260819081230...:23-29`). Because trigger inserts happen inside the user's own transaction, `process_audit_log` was made `SECURITY DEFINER` with `SET row_security = off` so it can still write after the grant was removed; the migration's header explains it was done pre-emptively because the same RLS trap had bitten `has_role` and the tracking policy before (`:12-19`, `:31-33`). Remaining policies: admins can SELECT; there is no UPDATE or DELETE policy for users (`20260515113215_policies.sql:254-257`). The API enriches rows with a description via the admin client only (`api/src/common/utils/audit-description.util.ts`), best-effort, never failing the request.
- Why we chose it: Triggers can't be skipped by a buggy or malicious client; a log that subjects can write to has no evidentiary value (audit doc FCX-06). Trade-off: every audited write pays a trigger; descriptions added by a follow-up query have a small race window under concurrent writes to the same record (stated in `audit-description.util.ts`); location and tracking tables are deliberately not audited (migration header, plan Decision #2).
- Interview answer: "Audit rows are written by DB triggers, and nobody except the service role can insert into the table directly; admins can only read it. Before the fix any logged-in user could insert fake audit entries, which would let them frame someone or bury a real event, so we removed the insert grant and kept the trigger working with a definer function."
- Related terms to learn next: Append-only/WORM logs, Non-repudiation, Event sourcing, SIEM.

### Rate limiting and lockouts (also called: throttling, brute-force protection, `@nestjs/throttler`)
- In plain English: Limit how often a caller can hit an endpoint so attackers can't guess codes or burn money (SMS) and users can't spam. A lockout temporarily blocks a caller after too many failures.
- How FreightConx uses it: Eight modules configure `ThrottlerModule.forRootAsync` with TTL/limit from env (tracking, jobs, chat, notifications, pricing, public-tracking, sms, driver-pin; e.g. `jobs.module.ts:12-30`). Authenticated routes use `UserThrottlerGuard`, which keys by user id and falls back to IP (`api/src/common/guards/user-throttler.guard.ts:16-19`); internal and webhook routes use the plain IP-keyed `ThrottlerGuard`. The PIN-check limit is deliberately much stricter (5/min) than the internal send limit (300/min) (`env.validation.ts:231-238`). Public tracking has a *database-backed* lockout for code guessing: `record_tracking_code_failure` upserts a counter per IP and sets `locked_until` after N failures (`20260728120000_public_parcel_tracking.sql:39-60`), the API returns 429 with `Retry-After` (`public-tracking.controller.ts:100-106`). Caller IP matters: `TRUST_PROXY` accepts only `false` or a positive hop count, never `true`, because trusting the whole `X-Forwarded-For` chain would let a client pick its own IP (`env.validation.ts:86-113`; tests in `env.validation.spec.ts`), and a request with no resolvable IP is rejected (400), not pooled into one shared bucket (`public-tracking.controller.ts:93-98`).
- Why we chose it: Cheap protection against brute force, SMS toll-fraud and spam. Trade-off: the throttler's counters are in memory, per process, and reset on restart; the code comment names a shared store (e.g. Redis) as required before running more than one instance (`public-tracking.controller.ts:1-6`), which is why the scheduler and these limits are designed for a single process today (inferred link). The tracking lockout is in the database so it does survive restarts.
- Interview answer: "We throttle per user or per IP depending on whether the caller is authenticated, with strict limits on code-checking routes, and use a database counter for lockouts on the public tracking code. We also made the IP source safe: trusted-proxy hops must be a number, and an unknown IP is rejected."
- Related terms to learn next: Token bucket, Redis-backed throttling, X-Forwarded-For spoofing, Distributed rate limiting.

### Unguessable tokens (also called: capability URL, high-entropy token, public tracking link)
- In plain English: Some pages are public but must still be private to whoever holds the link. A long random token acts as the key: if it can't be guessed, knowing it is the proof of access.
- How FreightConx uses it: When a job becomes `accepted`, a `BEFORE UPDATE` trigger generates `tracking_token = encode(gen_random_bytes(32), 'hex')` (256 bits) and an 8-character code from a 32-symbol alphabet that avoids lookalike letters, retrying on a unique-violation up to 5 times (`20260729170000_fix_tracking_credentials_pgcrypto_search_path.sql:14-40`, the function's `search_path` includes `extensions` so `gen_random_bytes` resolves). Long token: SMS link; short code: manual entry, so only the code path is lockout-protected (`public-tracking.service.ts:69-96`). Credentials are generated once, and a link or code stops resolving (404 "not found") once the job is `delivered` or `cancelled` (`public-tracking.service.ts:58-61`, `:159`; `constants/expired-tracking-statuses.const.ts`).
- Why we chose it: Lets non-registered receivers track a parcel without an account. Trade-off: anyone with the link can view; the short code is guessable in principle, hence the lockout.
- Interview answer: "Receivers get either a 256-bit random token link or an 8-character code. The token is unguessable, and the short code is protected by per-IP lockout, so access control is possession of the secret."
- Related terms to learn next: Entropy, Capability-based security, Link expiry, CSPRNG.

### Safe error handling and logging (also called: sanitized errors, no information leakage, PII-safe logs)
- In plain English: Errors and logs help us debug but also help attackers if they reveal internals or secrets. We tell the client as little as is useful and keep the detail in our logs, minus anything sensitive.
- How FreightConx uses it: Database failures go through `unwrapSupabaseResult`, which logs full detail and returns a generic 503 (`api/src/common/utils/supabase-result.util.ts:17-30`). "Not found" and "not yours" return the same 403 where probing matters (PIN check, above). Logs strip query strings because they can carry tokens/tracking codes (`request-logger.middleware.ts:35`, `global-exception.filter.ts:54`), never record request bodies for 4xx (`global-exception.filter.ts:85-100`), and never log OTP codes. Details in section 02.
- Why we chose it: Leaks of internals and secrets are among the easiest ways to be attacked. Trade-off: client messages are less specific; support relies on the request id in logs.
- Interview answer: "Clients get generic, consistent errors while the server logs the real cause with a request id. We never log secrets, OTPs, bodies or query strings, since they can contain tokens."
- Related terms to learn next: Error taxonomy, PII redaction, Log injection, Security logging (OWASP).

---

## Part 3 — Security hardening work: finding, risk, fix, principle

Source of the findings: the repo's audit document (docket FCX-AUD-01), plus the migrations and specs that answer it. For each item below I confirmed the fix in the current code. "FCX-nn" is the audit's id.

### FCX-01 — Any logged-in user could make themselves admin (privilege escalation)
- Risk (plain words): The policy that let users update their own `user_roles` row never looked at the new `role` value, so a driver could run an update setting their own role to `admin` and see everything.
- Fix: Two policies replaced. UPDATE now has a `WITH CHECK` that allows admins anything but a user's own row only if `role <> 'admin'`; INSERT likewise (`supabase/migrations/20260819094704_prevent_user_roles_self_promotion_to_admin.sql:15-37`). The migration header explains Postgres reuses `USING` as the `WITH CHECK` when none is given.
- Principle: `USING` decides which rows you may touch; `WITH CHECK` decides what the row may become. A privilege column (role, status) must never be user-writable to arbitrary values.

### Same bug class on `profiles` (verification status and avatar)
- Risk: `profiles` had the same missing `WITH CHECK`, so a user could set their own `verification_status` to `verified`, or point their avatar at someone else's media.
- Fix: A `BEFORE UPDATE` trigger raises an exception when a plain end-user client changes those two columns; admins and SECURITY DEFINER paths (like `upsert_driver_info`) pass through (`20260819120429_add_avatar_media_id_and_secure_profile_self_update.sql:41-61`). The header records why a trigger and not `WITH CHECK` or a column GRANT, and a bug found by testing: PostgREST's pooled connection keeps one session user, so the detector must check `current_user = 'authenticated'`, not compare it to `session_user`.
- Principle: Protect specific columns at the database, test the guard against the real stack (a guard that never fires looks like a guard that works).

### Caller check missing in a definer function (`upsert_driver_info`)
- Risk: The function took a target user id and only checked *the target* was a driver, never that the caller was that user; because it runs with the owner's rights, any user could overwrite another driver's data. It was written up in `docs/known-issues/upsert-driver-info-missing-caller-check.md` (status: resolved 2026-08-20).
- Fix: First statement in the function body now rejects `auth.uid() <> user_uuid` unless the caller is an admin (`20260820103000_secure_driver_info_and_profile_self_writes.sql`, lines near the top of the function).
- Principle: A SECURITY DEFINER function must do its own authorization; it is a "confused deputy" otherwise. (Section 03.)

### FCX-06 — Audit logs could be forged
- Covered above ("Audit logging and audit-log forgery"). Fix: `20260819081230_restrict_audit_logs_insert_to_service_role.sql`. Principle: the audited must not be able to write the log.

### FCX-03 — Payment and SMS edge functions were callable by anyone
- Risk: Most Supabase edge functions had `verify_jwt = false` and used a service-role client, so anyone on the internet could trigger SMS sends (cost/toll fraud) or query payment state.
- Fix (as built, a different route than "just turn on `verify_jwt`"): the functions' behavior was rebuilt in `api/` behind the right guard for each caller: user routes use JWT + role + throttle, trigger-called routes use `InternalTriggerGuard`, Twilio's callback uses `TwilioSignatureGuard`, Stripe's uses signature verification (sections above); the database triggers were repointed to the API (`20260816143012`, `20260817070302`, `20260818080208` migrations; plans 19-21). The old functions remain in `supabase/functions/` and `supabase/config.toml` as a dormant rollback path (plan 19 header).
- Principle: Every entry point needs an authentication method that fits its caller (user, internal system, third party), and strangler-fig migration replaces insecure code without a big-bang rewrite.

### FCX-02 — Live Twilio credentials committed to the repository
- Risk: A credential pasted into code lives forever in git history; anyone with the repo could send SMS on your account or read message logs.
- Fix (as far as the repo shows): no such literals remain in the working tree (pattern search), runtime secrets come from environment/Secrets Manager/Vault (see "Secrets and configuration"), `.env` is ignored. Whether the credential was rotated and history purged cannot be seen from the repo; the audit says rotation is the only step that actually closes the exposure.
- Principle: A leaked secret is revoked, not deleted: deleting the line doesn't un-leak it.

### FCX-11 — Twilio status callback did not verify the sender
- Risk: Anyone could post fake "delivered/failed" updates and corrupt the SMS delivery record that PIN and tracking flows are audited against.
- Fix: `POST /sms/status-callback` now sits behind `TwilioSignatureGuard` (SDK `validateRequest`, configured callback URL) plus a throttler (`sms.controller.ts:63`; `twilio-signature.guard.ts`).
- Principle: Authenticate third-party callers by signature, not by hoping nobody finds the URL.

### FCX-12 — Public-tracking lockout collapsed into one shared bucket
- Risk: Behind a load balancer every caller looks like the same IP, so five wrong guesses by anyone would lock out everyone (denial of service on the feature). An unknown IP fell back to an empty string, creating the same shared bucket.
- Fix: `TRUST_PROXY` must be `false` or a positive hop count, with tests (`api/src/config/env.validation.spec.ts`, `describe('TRUST_PROXY (FCX-12)')`); the controller rejects requests with no resolvable IP (`public-tracking.controller.ts:93-98`). The controller's header comment still lists the in-memory throttler storage as tracked debt for multi-instance deployment.
- Principle: Rate-limit keys must reflect the real caller, and "fail closed" beats a shared default.

### FCX-16 — CORS allowed every origin
- Risk: A bare `enableCors()` lets any website's JavaScript call the API from a user's browser.
- Fix: `CORS_ALLOWED_ORIGINS` env var (comma-separated allow-list) is applied in `main.ts:50-55`. When empty it still reflects any origin, kept as the default so same-origin deployments are unaffected; the env comment says it "should be set for anything public" (`env.validation.ts:155-163`).
- Principle: Allow-list origins from config; know which default you are choosing and why.

### Partition tables and pg_partman config were exposed (found after deploy)
- Risk: Postgres does not copy "RLS enabled" from a partitioned table to its partitions, and pg_partman's own config tables were reachable by the app roles under the project's grant-everything default, so any authenticated user could read and write retention settings for every partitioned table (confirmed live per the header).
- Fix: Enable RLS on every existing partition, revoke `anon`/`authenticated` access to the pg_partman tables, and add an event trigger enabling RLS on future partitions (`20260812050614_fix_partition_rls_exposure.sql`, `20260813104913_fix_partition_rls_attach_event.sql`).
- Principle: Default-deny: infrastructure tables should not be reachable through the app's role at all; verify protections after every new database feature.

### Definer functions and RLS recursion (`has_role`, audit trigger, tracking policy)
- Risk: A definer function owned by `postgres` was still RLS-filtered on another table, so checks silently returned wrong answers (a policy that never matched, or a role check that failed).
- Fix: `SET row_security = off` on the helper (`has_role`, `is_job_driver_pickedup`, `process_audit_log`) with the pattern documented (`20260519142614_fix_has_role_rls.sql`, `20260729120000_fix_public_tracking_rls_subquery.sql`, `20260819081230...`). Related: function `search_path` pinning; in the migrations as they stand 139 of 146 definer function definitions set `search_path` (section 03). The audit says the baseline file's functions lacked it; the baseline file at this commit shows it set on those functions (e.g. `20260515113143_database_functions.sql:6`, `:30`, `:97`, `:135`, `:181`).
- Principle: Definer functions run with someone else's rights: pin the search path and think about RLS inside them.

### FCX-04 — Migrations could not be replayed on an empty database
- Risk: No staging or disaster restore from the repo; fresh environments failed at one migration.
- Fix: Guards (`DO $$ ... EXCEPTION WHEN duplicate_object`, `IF NOT EXISTS`) in `20260724095004_remote_schema.sql:1-23`; header cites the finding. (Section 03.)
- Principle: A system you can't rebuild from source is a recovery risk.

### FCX-08 / FCX-09 — Two Stripe webhook implementations
- Risk: Two handlers writing the same rows can race, and the older edge function lacked idempotency and state guards.
- Fix on the API side: the NestJS handler has signature verification, event dedupe and guarded transitions (above). The edge functions `stripe_webhook`, `initiate_payment`, `verify_payment` are still in `supabase/functions/` marked legacy by CLAUDE.md, which notes you must check the Stripe dashboard to see which endpoint is actually registered. That check cannot be done from the repo.
- Principle: One authoritative implementation per side effect; idempotency and guarded state transitions for anything money-related.

### Dependency vulnerability audit (plan/spec 23)
- Risk: Known vulnerabilities in packages (11 advisories: 10 high, 1 moderate, all transitive, none in a direct dependency; `docs/plans/23-security-hardening-phase1-dependency-audit.plan.md`).
- Fix: Triage by reachability, not label. Most are dev tooling that never ships in the container; the ones in production dependencies were traced to call sites that make them non-exploitable here. One was fixed because the bump was free: `@nestjs/swagger` 11.4.6 to 11.4.7, which resolves the `js-yaml` advisory (`api/package.json`; `api/specs/modules/23-security-hardening-phase1-dependency-audit.spec.md:7-18`). No `pnpm.overrides` for the firebase-admin chain; tracked as debt until upstream updates (`:19-27`).
- Principle: Severity is not exploitability: ask "can attacker-controlled input reach this code?" and change as little as possible when fixing.

### Not covered / status not verified here
- Admin-panel findings (FCX-07 server-side authorization, FCX-13 filter-string injection, FCX-14 token in localStorage, FCX-15 open redirect) are frontend and out of scope for this guide.
- FCX-10 (broad `anon` table grants): `20260724095004_remote_schema.sql` still contains 86 lines granting privileges to `anon`; I did not find a migration that revokes them. FCX-17 (job reassignment policy), FCX-18 (ungated migration deploys) were not traced in this session.
- The audit was a static review of an earlier commit; its own scope note says it did not examine the live Supabase project's actual policy state.

---

## Part 4 — "How we think about security on every new endpoint" (checklist from what the code does)

1. **Who calls it?** User, our own database trigger, or a third party? Pick the matching gate: `SupabaseJwtGuard` (+ `RolesGuard`), `InternalTriggerGuard`, or a signature (Stripe/Twilio). Never ship a route with no gate by accident; public routes are rare and listed (`/health`, public tracking, webhooks).
2. **Which roles?** Write `@Roles(...)` explicitly together with `RolesGuard`; remember a missing `@Roles` means any logged-in user.
3. **Whose data?** Run as the caller: use `request.supabase`, so RLS applies. Take the user id from `request.user`, never from the body or query. For anything id-based, check the record belongs to the caller (RLS, SQL function, or an explicit comparison) and return one generic error for "not found" and "not yours".
4. **Admin client?** Only if no authenticated policy could allow it; keep it read-only if possible and comment why (like the payment lookup in `acceptJob`).
5. **Input:** global whitelist pipe or a Zod schema; UUIDs for ids; bounds for numbers, radii, sizes; enum values from shared constants; E.164 for phones; MIME/size limits for files. Unknown fields rejected.
6. **Privilege columns:** can a user set `role`, `status`, `verification_status`, a foreign id? If a policy allows UPDATE, give it a `WITH CHECK` (or a trigger/RPC) so the *new* value is legal.
7. **Database side:** new table gets RLS on, policies per command and role (or none on purpose, with a `service_role` GRANT only), constraints for invariants, indexes on FKs, audit trigger if it holds money or state. SECURITY DEFINER functions: `SET search_path`, consider `row_security`, do your own caller check, `GRANT EXECUTE` only to who needs it.
8. **Money or single-use actions:** idempotency key on outbound calls; dedupe table for inbound events; conditional updates (`WHERE status = ...`); locked RPC for balances; spend single-use things (PIN, tokens) last.
9. **Rate limits:** user-keyed throttle on authenticated write/side-effect routes, IP-keyed on public ones, tighter for anything guessable (codes, PINs); set limits via env, not constants. Make sure the IP source is trustworthy.
10. **Secrets and config:** new secret means a new validated env key, never a literal; fail closed (500, not skip) when it is missing; one distinct value per environment; never in git or logs.
11. **Errors and logs:** real failures through `unwrapSupabaseResult` (generic 503 to client, detail in log); log decisions with ids, never bodies, tokens, codes or query strings.
12. **Auditability:** is the change recorded by a trigger? Can anyone but `service_role` write the log? Provide a description where it helps humans.
13. **Tests:** unit-test the service with the shared Supabase mock (including the "sanitized 503" case); controller specs run through the real guards with supertest (section 02).
14. **Docs:** add a spec Decision for any security trade-off (as done for the shared-secret guard, TRUST_PROXY, response envelope) so the reason survives.

---

*One line on the mobile app, per the shared rules:* the Flutter apps still write directly to Supabase, which is the main reason security rules (RLS, triggers, constraints) live in the database and not only in the API.

---

# 05 — Integrations: payments, SMS/OTP, files, driver verification, real-time, notifications, schedules, pricing

Source: `/home/rohankarmacharya/Documents/FreighConxAdminPanel`, branch `main`, commit `778d00f` (read-only). Paths are repo-relative; `file:N` = line checked. Backend only.

How each concept is laid out: the five-part shape you asked for, with three extra bullets nested under "How FreightConx uses it": **Flow** (step by step), **When it fails** (what the code does), **Patterns** (the names to use in interviews). Sections 02 to 04 explain guards, RLS, SECURITY DEFINER, webhook signatures and the audit trail; I link to them instead of repeating.

Things your brief assumed that the code does a little differently (so you don't repeat them in an interview):
- **Uploads are server uploads, not presigned uploads.** The API receives the file and writes it to S3; only *downloads* use presigned URLs.
- **The "OCR hook" is a forward-compatible column only.** `verification_status_history.verification_method` has the values `manual | ocr_assisted`; every code path writes `manual`, and there is no OCR logic (plan 15 §10, `docs/plans/15-driver-verification-upload.plan.md:375-378`).
- **`is_current` lives on `verification_documents`** (superseded documents), not on the vehicle row. The "single active vehicle" rule is separate: statuses plus partial unique indexes.
- **No queues.** There is no Bull/SQS/worker in `api/`. Background work is four `@Cron` methods plus one `pg_cron` job, and `pg_net` for database-to-API calls.

---

## Part 1 — Payments with Stripe Connect

### Escrow-style checkout with PaymentIntents (also called: separate charges and transfers, platform-held funds, "pay now, pay driver later")
- In plain English: The poster pays FreightConx first. The money sits in the platform's Stripe balance ("escrow"). The driver is paid later, in a separate step, after delivery and a hold period. That separation lets us hold, refund or dispute-check before any money leaves.
- How FreightConx uses it:
  - **Flow:** (1) the poster app calls `POST /payments/checkout` (poster role) (`api/src/modules/payments/payments.controller.ts:49-51`). (2) `createCheckout` reads the job's `payments` row through the caller's RLS-scoped client, so only an owner can; a missing row is a 404 (`payments.service.ts:40-44`, `getOwnPayment` at `:215-239`). (3) If already `paid`, it returns early with no client secret (`:46-52`). (4) Otherwise it reuses the stored PaymentIntent, or creates one in cents with `automatic_payment_methods` and `metadata.job_id`, using the idempotency key `checkout:${jobId}` (`:54-78`). A cancelled intent is replaced (`:13`, `:62-65`). (5) It saves `status = 'pending'` and `stripe_payment_id` with the admin client, guarded by `.neq('status', 'paid')` so a paid row is never moved back (`:80-94`). (6) It returns the `clientSecret`; the app completes payment against Stripe directly. (7) Stripe calls our webhook; `payment_intent.succeeded` moves the row `pending/unpaid -> paid` (section 04; `stripe-webhook.service.ts:94-100`). (8) A job can only progress once it is paid: accept, deliver and admin status changes check the payment (`api/src/modules/jobs/jobs.service.ts:50-62`, `:350`, `:464`, `:567`).
  - **When it fails:** if the DB write after creating the intent throws, the error is logged and re-thrown (`:89-94`); a retry reuses the stored intent or hits the same idempotency key, so it cannot create a second charge for the same job. If the webhook is late or lost, `GET /payments/:jobId/status` asks Stripe directly and flips the row to `paid` if the intent succeeded (see Reconciliation).
  - **Patterns:** escrow / separate charges and transfers, idempotency key, conditional update (compare-and-set), webhook as source of truth with a poll fallback, state machine (`unpaid -> pending -> paid | failed | refunded | disputed`).
- Why we chose it: Holding funds until delivery supports refunds, disputes (`payment_status` has `disputed`) and the fraud hold window. Trade-off: the platform carries the funds, so every payout is its own Stripe call (and its own failure mode), and platform-balance transfers need Stripe-side balance management.
- Interview answer: "Posters pay a PaymentIntent that lands in the platform balance. We pay the driver separately after delivery and a hold period, so refunds and disputes can be handled first. The checkout call is idempotent per job, and a conditional update ensures a paid payment never goes backwards."
- Related terms to learn next: Destination charges vs separate charges and transfers, PaymentIntent lifecycle, Dispute/chargeback, SCA/3-D Secure.

### Stripe Connect Express accounts (also called: connected accounts, driver onboarding, KYC via Stripe, Account Links)
- In plain English: To pay a driver, Stripe needs a verified account for them. Connect Express lets Stripe host the identity and bank-detail forms, and we store only the account id and a "payouts enabled" flag.
- How FreightConx uses it:
  - **Flow:** (1) driver calls `POST /payments/connect/onboarding-link` (`connect.controller.ts:46`). (2) `getAccountId(..., createIfMissing)` finds the driver's `stripe_connect_account_id`, creating a missing `driver_details` row if needed (`connect.service.ts:100-148`). (3) No account yet: `stripe.accounts.create({ type: 'express', capabilities: { transfers }, business_type: 'individual', metadata: { profile_id } })`; email is omitted when empty (`:196-206`). (4) The account id is saved with the admin client (`:215-228`). (5) An Account Link (`account_onboarding`) is created with refresh/return URLs from config and returned (`:158-186`, `:251-256`). The same link type serves later updates because Express accounts don't allow `account_update` (comment `:150-157`). (6) Stripe sends `account.updated`; the webhook sets `stripe_connect_payouts_enabled` (`stripe-webhook.service.ts:121-122`, `:200-215`). (7) Bank details can be viewed and changed through `GET /payments/connect/bank-account` and `POST account/update-link` (`connect.controller.ts:64`, `:84`).
  - **When it fails:** if saving the account id fails after Stripe already created the account, the code deletes the Stripe account (`stripe.accounts.del`) so a retry doesn't leave a second orphan (`connect.service.ts:230-245`, a **compensating action**). Missing refresh/return URLs give a 500 "not configured" (`:172-177`). A payout attempt for a driver who is not onboarded is marked `failed` with a reason (see Payouts).
  - **Patterns:** hosted onboarding (delegate KYC), compensating action, cached external state (flag in our DB, synced by webhook), config fail-closed.
- Why we chose it: Express keeps identity checks and bank forms out of our database and compliance scope. Trade-off: we depend on Stripe's hosted flow and cannot customize it much; payout capability is eventually consistent (hence the recheck fallback).
- Interview answer: "Drivers onboard through Stripe Express: we create the account, store only its id and a payouts-enabled flag, and send them an Account Link. If our database write fails after Stripe created the account, we delete it so retries stay clean."
- Related terms to learn next: Connect account types (Standard/Express/Custom), Account Links, KYC/AML, Compensating transaction.

### Idempotency keys and idempotent writes (also called: duplicate protection, exactly-once effect, dedupe ledger)
- In plain English: A retry must not do the thing twice. An idempotency key lets a provider recognize "I've seen this request"; a database uniqueness rule does the same inside our own tables.
- How FreightConx uses it: Four layers. (1) Outbound Stripe calls carry a key: `checkout:${jobId}` (`payments.service.ts:73`) and `payout:${payoutRow.id}` (`payouts.service.ts:335`). (2) Inbound webhooks are deduplicated by event id (`processed_stripe_events`, `stripe-webhook.service.ts:73-83`). (3) Ledger writes use `ON CONFLICT DO NOTHING`: `credit_job_earnings` inserts into `job_earnings` (job_id is UNIQUE) and only credits the balance if a row was really inserted (`supabase/migrations/20260731102147_audit_log_descriptions.sql:376-405`, original `20260729160000_scheduled_instant_payouts.sql:117-146`). (4) The weekly sweep is naturally repeatable: a second sweep finds a zero balance and returns nothing (`reserve_scheduled_payout`, `:449-481`).
  - **Flow (a duplicate cron tick):** two ticks pick the same delivered job -> both call `credit_job_earnings` -> the second `INSERT ... ON CONFLICT DO NOTHING` inserts nothing, `FOUND` is false, the function returns `FALSE` and skips the balance update.
  - **When it fails:** a retry after a crash re-sends the same key, so Stripe returns the original result rather than a second transfer or intent.
  - **Patterns:** idempotency key, unique constraint as dedupe, `INSERT ... ON CONFLICT`, at-least-once delivery + idempotent consumer.
- Why we chose it: Crons, webhooks and mobile clients all retry, so every money step has to be safe to repeat. Trade-off: keys must be derived deterministically (job id, payout id); `processed_stripe_events` records the event before handling it, so a handler that throws isn't re-run for that event id (section 04).
- Interview answer: "Everywhere money moves, the step can be repeated safely: Stripe calls carry deterministic idempotency keys, webhook events are recorded by id, and ledger inserts use a unique key with ON CONFLICT DO NOTHING so a duplicate cron tick changes nothing."
- Related terms to learn next: Exactly-once vs at-least-once, Idempotent receiver, Outbox pattern, Natural key.

### Earnings ledger, balances and payouts (also called: ledger model, double-entry-lite, reserve-then-transfer, withdrawal)
- In plain English: Instead of paying per job, each delivered, paid job *credits* a running balance for the driver. A payout is a *withdrawal* of that balance: weekly automatically, or on demand for a fee. Money is first "reserved" inside our database, then sent through Stripe.
- How FreightConx uses it:
  - **Flow (earning):** (1) a cron every 5 minutes calls `get_jobs_due_for_earnings_credit(cutoff)`: delivered, payment `paid`, no earnings row yet, `delivered_at` older than `PAYOUT_HOLD_MINUTES` (default 60) (`payouts.service.ts:61-86`; SQL `20260729160000...:97-113`). (2) For each job the service splits gross into fee and net in integer cents (`computeSplit`, `:381-392`) using `platform_fee_bps` read from the `app_settings` table (default 1500 = 15%, seeded from env: `api/src/database/seeds/app-settings.seed.ts`). (3) `credit_job_earnings` writes the immutable `job_earnings` row (a CHECK enforces `fee + net = gross`) and adds `net` to `driver_balances` in one call (`20260729160000...:12-32`, `:45-52`).
  - **Flow (weekly payout):** Friday 00:00 cron reads drivers with a positive balance and calls `reserve_scheduled_payout` for each: a `FOR UPDATE` CTE captures and zeroes the balance and inserts a `pending` payout, atomically (`payouts.service.ts:104-150`; SQL `20260731102147...:449-481`, lock at `:465`). Then `attemptTransfer` calls Stripe (`:284-380`).
  - **Flow (instant payout):** the driver calls `POST /payments/payouts/request-instant` (`payouts.controller.ts:44`). The service reads the flat fee (`instant_payout_fee_cents`, default 100) and calls `reserve_instant_payout`, which checks `auth.uid()`, runs one guarded `UPDATE ... WHERE available_balance >= amount + fee`, raises `insufficient_balance` if nothing matched, and inserts the payout (`payouts.service.ts:167-205`; SQL `20260731102147...:411-447`). The controller turns that into a 400 "Amount exceeds available balance" (`payouts.controller.ts:55-60`).
  - **Flow (transfer):** `attemptTransfer` loads the driver's Connect account; if missing or not payout-enabled it marks the payout `failed` with a reason; otherwise `stripe.transfers.create` (amount in cents, `destination`, `transfer_group`, key `payout:<id>`) and on success saves `status = 'paid'`, the transfer id and `paid_at` (`:284-345`).
  - **When it fails:** a Stripe error saves `status = 'failed'` plus the message (`:357-375`). A crash between reserve and transfer leaves the row `pending`. Either way, every 5-minute tick runs `retryStuckPayouts`: it selects payouts in `pending` or `failed`, bumps `attempts`, and retries only the transfer; it never re-reserves the balance (`:254-282`, statuses `:18`). Stripe's idempotency key makes a retry after a transfer that actually succeeded harmless. Crons log and rethrow unexpected errors (`:88-102`).
  - **Patterns:** ledger + running balance, reserve-then-execute (two-phase), row lock (`FOR UPDATE`), conditional update (`WHERE balance >= amount`), retry loop with attempt counter, state machine (`pending -> in_transit -> paid | failed`), CHECK-enforced reconciliation, basis points.
- Why we chose it: A balance model gives drivers one number and lets many jobs be paid in one transfer (fewer Stripe calls, supports instant withdrawals). The previous design, one payout row per job, was replaced (spec 7 header, `20260729160000...:1-6`). Trade-off: balance and ledger must stay consistent, which is why every change happens inside SQL functions; a `failed` payout is retried but nothing in the code returns its reserved balance (this is stated here as what the code does, not a recommendation).
- Interview answer: "Jobs credit a driver ledger once the hold window passes, and payouts are withdrawals: we atomically reserve the balance in a locked SQL function, then call Stripe with an idempotency key. Anything stuck pending or failed is retried by a cron that only re-sends the transfer, never re-reserves."
- Related terms to learn next: Double-entry bookkeeping, Saga / two-phase commit, Optimistic vs pessimistic locking, Money as integer minor units.

### Earnings and fee calculations (also called: basis points, integer-cent math, aggregate RPC)
- In plain English: Money maths is done in whole cents so rounding can never make the parts differ from the total. Fees are stored as "basis points" (1/100 of a percent).
- How FreightConx uses it: `grossCents = round(gross*100)`, `feeCents = round(grossCents * bps / 10000)`, `net = gross - fee` so `fee + net` equals gross exactly (`payouts.service.ts:381-392`), mirrored by the table CHECK (`20260729160000...:23-24`). Fee settings live in `app_settings` rows (admin-editable) with env defaults only as seed/fallback values (`payouts.service.ts:16-17`, `:394-420`). Instant payout: `gross = amount + fee`, `platform_fee = 0`, `fee_amount = flat fee` (`reserve_instant_payout`, `20260731102147...:411-447`). Driver dashboards read `get_driver_earnings_summary` and `get_driver_earnings_series` through the caller's own client (so RLS scopes them): lifetime, this month, this week (paid payouts by `paid_at`), pending (`pending/in_transit`) and `available_balance` (`20260729160000...:229-256`, API `earnings.service.ts:118`, `:144`; routes `earnings.controller.ts:37-124`, driver view plus admin `drivers/:driverId/...` views).
  - **Flow:** driver app -> `GET /payments/earnings/summary` -> `get_driver_earnings_summary` (`STABLE`, not SECURITY DEFINER) -> numbers from `payouts` plus `driver_balances`.
  - **When it fails:** a failing RPC goes through `unwrapSupabaseResult` (sanitized 503); a failure loading fee settings throws (no silent default) (`payouts.service.ts:394-404`).
  - **Patterns:** integer minor units, basis points, settings-as-data, read model via SQL aggregate.
- Why we chose it: Float money maths causes one-cent drift; settings in a table let admins change fees without a deploy. Trade-off: the percentage is "frozen" only in the ledger row once credited; changing the setting later affects only future credits (inferred from per-job split at credit time).
- Interview answer: "We compute fees in integer cents from basis points stored as editable settings, and the ledger row's CHECK guarantees fee plus net equals gross. Summaries are SQL aggregates run as the caller, so RLS limits them to their own data."
- Related terms to learn next: Decimal vs float, Rounding modes, Reconciliation reports, Read models (CQRS).

### Reconciliation and webhook-miss fallbacks (also called: self-healing sync, poll-on-read, eventual consistency)
- In plain English: Webhooks can be late or lost. Reconciliation means "check the source of truth and repair our copy" when it matters.
- How FreightConx uses it: Two fallbacks. (1) `getStatus(jobId)` retrieves the PaymentIntent from Stripe and, if it succeeded, updates our row to `paid` (conditional on `status != 'paid'`) and writes an audit description "webhook-miss fallback" (`payments.service.ts:118-173`). (2) `GET /payments/connect/status` returns cached payout-enabled state, but if the cached flag is false it asks Stripe (`accounts.retrieve`) and updates the flag; admins can force it via `recheckStatus` (`connect.service.ts:51-98`, `:317-391`).
  - **Flow:** client polls status after paying -> row not yet `paid` -> API asks Stripe -> `succeeded` -> row set `paid` and audit-described.
  - **When it fails:** a Stripe/DB error is logged and thrown; the next poll or webhook still converges because every transition is conditional.
  - **Patterns:** reconciliation, read-repair, eventual consistency, idempotent state transition.
- Why we chose it: The webhook is the main path, polling is the safety net. Trade-off: extra Stripe API calls on the fallback path, and no scheduled full reconciliation job exists in the code (only on-demand checks).
- Interview answer: "Stripe's webhook is the primary signal, but our status endpoints can re-check Stripe on demand and repair the row with a conditional update, so a missed webhook doesn't leave a paid job stuck."
- Related terms to learn next: Eventual consistency, Read repair, Polling vs push, Reconciliation reports.

---

## Part 2 — SMS and OTP providers

### SMS delivery with Twilio and delivery logs (also called: transactional SMS, `sms_logs`, status callback)
- In plain English: We send a text with the tracking link to the receiver, record every attempt in a table, and let Twilio tell us later whether it was delivered.
- How FreightConx uses it:
  - **Flow:** (1) job becomes `pickedUp` with a tracking token and a receiver: the database trigger POSTs to `/api/v1/sms/tracking` with a shared-secret header (`supabase/migrations/20260818080208_repoint_driver_pin_trigger_to_api.sql:158-188`). (2) `sendTrackingSms` checks the phone against an Australian-mobile regex (`api/src/modules/sms/sms.service.ts:25`, `:38-46`). (3) It inserts a `sms_logs` row `queued` before sending (`insertQueuedLog`). (4) `twilioService.sendSms` calls Twilio (`api/src/integrations/twilio/twilio.service.ts:63-80`); success stores the Twilio sid and status. (5) Twilio later calls `POST /sms/status-callback` (signature-verified, section 04); `delivered` sets `delivered_at`, `failed/undelivered` sets `failed` (`sms.service.ts:75-100`). (6) Admins list logs through `GET /sms/logs`.
  - **When it fails:** a Twilio error updates the log to `failed` with code and message, and returns a failure result (a "normal" outcome, not an HTTP error); missing Twilio configuration is a real 500 (the log is still updated) (`sms.service.ts:48-72`). A callback for an unknown sid updates nothing and is not an error.
  - **Patterns:** write-ahead log (insert `queued` first), webhook callback for delivery receipts, fail-closed config, fire-and-forget trigger.
- Why we chose it: A log row per message makes delivery auditable and debuggable. Trade-off: the trigger-to-API call is fire-and-forget (see the bridge concept), so a lost call means no SMS and no log row.
- Interview answer: "We log every SMS as queued before calling Twilio, update it with the result, and let Twilio's signed status callback move it to delivered or failed. A Twilio error becomes a recorded failure, not a crashed request."
- Related terms to learn next: Delivery receipts, Write-ahead logging, Toll fraud, Sender ID / number pools.

### OTP and delivery PIN with Twilio Verify (also called: one-time passcode, Verify service, receiver confirmation)
- In plain English: Twilio generates and checks the code; we never store it. The covered detail (ownership, throttling, ordering) is in section 04.
- How FreightConx uses it:
  - **Flow:** job accepted -> trigger calls `POST /driver-pin/send` -> number normalized to E.164 and saved on `job_receivers` -> `verify.v2.services(...).verifications.create` (`api/src/modules/driver-pin/driver-pin.service.ts:34-89`; `twilio.service.ts:94-103`). At delivery the driver submits the code; the API checks job ownership then `verificationChecks.create` (`driver-pin.service.ts:92-146`; `twilio.service.ts:105-120`), inside `PATCH /jobs/:jobId/deliver` after the geofence and payment checks (`jobs.service.ts:547`, `:567`, `:598`, `:613`).
  - **When it fails:** a Twilio-side rejection (wrong/expired code, too many attempts) becomes a 400 "Twilio error: ..." on the check route; inside `deliverJob` it becomes `success:false`, "Invalid or expired delivery PIN"; a failed send returns a failure result (`driver-pin.service.ts:68-89`, `:142-165`).
  - **Patterns:** delegate OTP generation to a provider, in-process service reuse (`DriverPinService` injected into `JobsService`), single-use secret spent last.
- Why we chose it: No code storage, no expiry logic of our own. Trade-off: Twilio dependency and cost; the legacy edge function's endpoint was wrong, so the API version is a fix, not a port (plan 21 §1).
- Interview answer: "Delivery confirmation is a Twilio Verify code. We only start and check verifications, we don't store codes, and we run the check last so a single-use code isn't wasted on a delivery that would be rejected anyway."
- Related terms to learn next: TOTP, Replay protection, E.164, Provider abstraction.

---

## Part 3 — Notifications and the database-to-API bridge

### Database-to-API bridge (also called: trigger -> HTTP, `pg_net`, Vault, fire-and-forget, strangler fig)
- In plain English: Many notifications start as a database change ("job accepted"). A trigger notices and makes an HTTP call to our API, which does the sending. The call is asynchronous: the database does not wait for the answer.
- How FreightConx uses it:
  - **Flow:** `handle_job_status_update_notification` (an `AFTER UPDATE` trigger on `jobs`) reads `api_host` and `pg_trigger_shared_secret` from Supabase Vault and, on status change, posts a push to `/api/v1/notifications/push`; on `accepted` it posts the PIN send to `/driver-pin/send` and a "track your delivery" push; on `pickedUp` it posts `/sms/tracking` (`20260818080208...:39-192`; each call has header `x-internal-trigger-secret`). A new chat message triggers a push the same way (`handle_new_chat_message_push`, `20260817105816_guard_push_triggers_missing_vault_secrets.sql:225-262`).
  - **When it fails:** if a Vault secret is missing, the function raises a `WARNING` and skips that call instead of aborting the job update (`20260818080208...:86-87`, `:116-117`). This guard exists because a NULL URL once made `net.http_post` fail with a not-null violation that aborted the *whole* calling transaction and broke driver license submission (`20260817105816...:1-12`). A host that doesn't resolve fails silently because `pg_net` is asynchronous (`20260729140000_fix_dead_edge_function_host.sql:1-14`). The API side validates each call again (shared-secret guard, DTOs).
  - **Patterns:** database trigger as event source, fire-and-forget async HTTP, shared-secret service auth, secrets in Vault, strangler-fig migration from edge functions (old functions kept as dormant rollback, plans 19-21).
- Why we chose it: The mobile apps write to Supabase directly, so only a trigger sees every status change. Trade-off: no delivery guarantee, no retry and no queue: a missed call is lost; failures are diagnosed through logs only (no dead-letter store exists in the repo).
- Interview answer: "Status changes in Postgres fire triggers that call our NestJS API over pg_net with a shared secret from Vault. It's at-most-once and asynchronous, so we guard against missing secrets and keep the API idempotent where it matters."
- Related terms to learn next: Transactional outbox, At-most-once vs at-least-once, Dead-letter queue, Strangler fig.

### Push notifications with FCM and the in-app inbox (also called: Firebase Cloud Messaging, device tokens, `user_devices`, `notifications` table)
- In plain English: A push message goes to each of a user's registered devices through Firebase. Separately, a `notifications` table keeps an in-app inbox the user can read later.
- How FreightConx uses it:
  - **Flow (push):** `POST /notifications/push` (shared-secret guard) -> length limits from config -> look up the user's `fcm_token` rows with the admin client -> `dispatch` sends to every token in parallel with `messaging.send` (high priority on Android, content-available on iOS) -> aggregated result with a 10-character token preview (`api/src/modules/notifications/notifications.service.ts:35-43`, `:185-256`). `POST /notifications/job-broadcast` first finds nearby online drivers with `get_nearby_drivers` within a bounded radius, then pushes to their devices (`:45-71`, `:130-183`). An admin-only push route exists under `notifications/admin`.
  - **Flow (inbox):** triggers on `jobs` and `profiles` insert `notifications` rows for the poster and driver (`20260610182218_notifications.sql`: `handle_job_notification` `AFTER UPDATE ... WHEN status changed`), read through RLS (`USING auth.uid() = user_id`) and RPCs like `get_notifications`.
  - **When it fails:** each device is sent independently; one failure doesn't stop others. If FCM answers `messaging/registration-token-not-registered`, the token row is deleted (`:236-241`, `:251-257`); other errors are logged with the token preview only. A misconfigured Firebase client is a real 500, not swallowed per token (`:185-196` comment).
  - **Patterns:** fan-out, per-recipient failure isolation, stale-token cleanup, notification inbox, adapter around a vendor SDK (`FirebaseService`).
- Why we chose it: Standard mobile push path. Trade-off: the `token:` field is deprecated in the SDK in favor of `fid:`, but the mobile app registers classic tokens, so it stays until the client changes (explicit comment `:216-222`).
- Interview answer: "Pushes fan out to every device token through FCM with independent per-device results, and tokens FCM reports as unregistered are deleted. Separate rows in a notifications table give users an in-app inbox protected by RLS."
- Related terms to learn next: Fan-out, APNs/FCM priority, Notification preferences, Idempotent notification keys.

---

## Part 4 — File uploads to S3

### Server-side uploads, upload-then-record and presigned downloads (also called: multipart upload, `medias` table, presigned GET URL)
- In plain English: The client sends the file to our API, the API writes it to private S3 storage, and only then records a row saying "this user uploaded this file". To read a file later we hand out a temporary signed link.
- How FreightConx uses it:
  - **Flow (upload):** `POST /medias` (multipart, memory storage, 20 MB limit) or `POST /medias/bulk` (up to 10 files) -> validate the `category` against an allow-list (`driver-profile`, `job-deliveries`, `driver-verification`) -> build key `category/uploaderId/uuid-filename` with the uploader id taken from the token -> `PutObjectCommand` (`api/src/modules/medias/medias.controller.ts:64-125`, `api/src/modules/medias/medias.service.ts:127-148`, `api/src/integrations/s3/s3.service.ts:64-80`) -> insert the `medias` row with the caller's own client (RLS: uploaders create their own) (`medias.service.ts:32-58`).
  - **Flow (download):** `GET /medias/:id/download-url` loads the row (RLS-scoped, not deleted) and returns a presigned GET URL valid 60 seconds by default (`medias.service.ts:95-100`; `s3.service.ts:85-96`). The bucket has no ACLs and blocks public access, so the presigned URL is the only way to read (`s3.service.ts:78-84` comment).
  - **When it fails:** the S3 put is awaited and throws, so a row only exists for a file that really exists. For a batch, all files upload in parallel and the single bulk insert runs only if all succeeded; if one fails, nothing is inserted, but files that already reached S3 stay as orphan objects (`medias.service.ts:61-83` comment; spec 16 Decision 8). If the DB insert fails after S3 succeeded, the object is likewise orphaned. Delete is soft only (`deleted_at`), the S3 object is never removed (`medias.service.ts:109-125`). Missing `S3_BUCKET` is a 500 (`s3.service.ts:55-61`). S3 credentials: default provider chain (task role) unless static dev keys are set (`s3.service.ts:31-47`).
  - **Patterns:** upload-then-record (no pending state), all-or-nothing batch insert, presigned URL (time-limited capability), soft delete, lazy client creation, private bucket.
- Why we chose it: Routing uploads through the API lets us enforce category, size, type and ownership server-side and keep one code path for every feature. We chose server uploads, not presigned uploads (inferred reason: validation and ownership checks in one place). Trade-off: file bytes pass through the API container (memory per request is bounded by the 20 MB cap and 10-file batch limit, `media-upload-limits.constant.ts`), and orphans in S3 are accepted.
- Interview answer: "Clients upload through our API, which validates and writes to a private S3 bucket and only then inserts the metadata row. Reads use short-lived presigned URLs. We accept occasional orphaned objects in exchange for never having a row that points at nothing."
- Related terms to learn next: Presigned PUT vs POST upload, Multipart upload to S3, Orphan cleanup / lifecycle rules, Content-type sniffing.

---

## Part 5 — Driver verification design

### Driver verification: license, vehicle, insurance with manual admin review (also called: KYC for drivers, document review workflow, state machine)
- In plain English: A driver submits a license, a vehicle and its insurance with documents. An admin reviews each and approves or rejects it. The driver's overall status (`profiles.verification_status`) is *computed* from those parts, never typed in by anyone.
- How FreightConx uses it:
  - **Data model:** five tables: `driver_license_verifications` (one row per profile), `driver_vehicles`, `vehicle_insurances` (one per vehicle), `verification_documents` (files, each linked to exactly one parent by a CHECK), `verification_status_history` (every transition). All are written only through SECURITY DEFINER functions (no authenticated write policy) (`supabase/migrations/20260812102830_driver_verification.sql:30-190`). Document rows now point at a `medias` row (`media_id`), after plan 17 (`20260813083527_driver_verification_medias_migration.sql:28-39`).
  - **Single active vehicle:** vehicle `status` is `pending | active | rejected | archived`; two partial unique indexes allow at most one `active` and one `pending` per driver (`20260812102830...:73-74`). `approve_driver_vehicle` locks the pending row `FOR UPDATE`, archives the previous active vehicle ("superseded by newly approved vehicle"), activates the new one, writes history and recomputes the driver status (`:425-453`).
  - **`is_current` for resubmissions:** `verification_documents.is_current` defaults true (`:133`). On resubmission the function sets the old documents to `is_current = false` (kept for audit) and inserts the new ones (`resubmit_driver_vehicle`, `:391-421`, flip at `:408-409`; same for license `:298-299` and insurance `:500-501`); every read in the API filters `is_current = true` (`api/src/modules/driver-verification/license/license.service.ts:140`, `insurance/insurance.service.ts:133`, `admin/admin-verification.service.ts:583`).
  - **Manual review with an OCR hook:** admin routes: queue, history, per-document detail, approve and reject (`driver-verification/admin/admin-verification.controller.ts`). Reject needs a reason (`reject_driver_license`: `reason_required`). Each decision inserts a history row with `verification_method = 'manual'`. The enum `manual | ocr_assisted` is the only OCR provision: no OCR code exists, the admin DTO just echoes the stored value (`admin-verification.service.ts:48`, `:394`).
  - **Flow (submit vehicle):** driver `POST /driver-verification/vehicles` (multipart) -> `uploadAll` stores documents through `MediasService` (category `driver-verification`) -> RPC `submit_driver_vehicle` inserts the pending row and its documents in one transaction (`vehicles.service.ts:28-90`, upload `:48`, RPC `:54`) -> admin approves or rejects -> `sync_driver_verification_status` recomputes the profile status with priority `verified > rejected > expired > pending`; "verified" needs license verified, an active vehicle, and verified insurance (`20260812102830...:230-262`).
  - **Flow (expiry):** a midnight cron marks `verified` licenses and insurances with a past `expiry_date` as `expired`, writes a history row with `changed_by = NULL` (system) and recomputes the status (`expiry-check.service.ts:27-140`).
  - **When it fails:** if the RPC fails after files were uploaded, the service soft-deletes those new `medias` rows (`DocumentUploadService.cleanup`, `document-upload.service.ts` `cleanup`; called at `vehicles.service.ts:72`) because the database already rolled back. A second pending vehicle raises `23505`, returned as 409 "A vehicle submission is already pending" (`vehicles.service.ts:73-75`). A media id that isn't the caller's raises `invalid_or_unowned_media`, returned as 404 (`:76-78`; ownership in SQL `20260813083527...:77`). A review of an already-reviewed item raises `vehicle_not_pending`, returned as 409 (`:180-184`).
  - **Patterns:** state machine, partial unique index as invariant, supersede-not-delete (`is_current` / archived), derived status (`sync_driver_verification_status`), append-only history, upload-before-RPC with compensating cleanup, manual review queue, extension point (`verification_method`).
- Why we chose it: The database guarantees "one active vehicle" and "exactly one parent per document" even if code is wrong; keeping rejected attempts preserves the audit trail. Trade-off: many SQL functions to maintain; vehicles and licenses are resubmitted differently (license is one row upserted per profile, vehicles need strict create vs resubmit RPCs, spec Decision 3), and fleets (several active vehicles) are explicitly out of scope (`api/specs/modules/15-driver-verification-upload.spec.md:33`).
- Interview answer: "Each driver has at most one active and one pending vehicle, enforced by partial unique indexes. Resubmissions mark old documents not-current instead of deleting them, and an admin reviews everything manually; the overall status is computed by one function. The method column already allows OCR-assisted checks, but OCR itself isn't built."
- Related terms to learn next: Workflow/state machine, Partial index, Audit history table, Human-in-the-loop review.

---

## Part 6 — Real-time GPS tracking and chat

### Real-time GPS tracking (also called: live location, last-known position, telemetry history, Supabase Realtime, geofence)
- In plain English: Drivers' phones report their position; we store the *latest* position in one row per driver, optionally log a *history* of points while they have an active job, and clients watch changes live through Supabase Realtime.
- How FreightConx uses it:
  - **Flow (driver reports):** `POST /tracking/location` (driver role, per-user throttle: `LOCATION_UPDATE_THROTTLE_*`, default 2 per 10 s) -> RPC `upsert_driver_location` (checks driver role, `ST_MakePoint`, `INSERT ... ON CONFLICT (driver_id) DO UPDATE`) (`api/src/modules/tracking/tracking.controller.ts:46-49`, `tracking.service.ts` `updateLocation`; SQL `20260519115929_driver_locations.sql:106-140`). `POST location/offline` re-sends the last known coordinates with `is_online = false`.
  - **Flow (history):** a trigger `tr_log_driver_location_history` runs on location updates; it finds the driver's active job (accepted/pickedUp), and skips logging if the last logged point is both newer than `min_interval_seconds` (default 20) and closer than `min_distance_meters` (default 30); otherwise inserts into `driver_locations_history` (`20260813055140_trigger_coalesce_config_fallback.sql:18-60`). Thresholds are a one-row table seeded from env (`20260805114103_driver_location_history_config.sql:8-12`; seed in `api/src/database/seeds/driver-location-history-config.seed.ts`). The history table is partitioned weekly by `recorded_at` with 12-week retention via `pg_partman`, maintained by a daily `pg_cron` job (`20260805114108_driver_location_history_partitioning.sql:28-47`).
  - **How updates reach clients:** `driver_locations`, `jobs`, and the chat tables are in the `supabase_realtime` publication (`20260515113916_realtime.sql`; `20260728120000_public_parcel_tracking.sql:100-108`; `20260807101953_chat_realtime.sql`). Clients subscribe to Supabase Realtime directly; the API is not in the stream. RLS decides which row changes a subscriber receives. The spec states the split: "REST for one-shot reads, Realtime for the live stream" (`api/specs/modules/3-in-app-chat.spec.md:19-22`). Reads of one driver's position over REST are role-checked in the service: a driver can only read their own, a poster only for a driver with an active job (checked, then read with the admin client), an admin anyone (`tracking.service.ts` `getDriverLocation`, `assertActiveJobRelationship`). Policies on `driver_locations`: driver own, admin all, and an anonymous-tracker policy (see below).
  - **Public tracking:** a receiver opens a link, the web app signs in anonymously with Supabase, then calls `resolve-token`/`resolve-code`; the API tags that anonymous user with `app_metadata.job_id` (admin API `getUserById` + update), and an RLS policy allows `SELECT` on `driver_locations` only for an anonymous session whose job's driver matches and whose job is `pickedUp` (`public-tracking.service.ts` `tagAnonymousSession`; policy `20260728120000...:82-95`, helper `20260729120000_fix_public_tracking_rls_subquery.sql`). The caller refreshes the session so the claim appears in the token. An hourly cron deletes stale anonymous users (`anonymous-tracking-cleanup.service.ts:32`).
  - **Delivery geofence:** `complete_job_delivery` checks the driver is within `JOB_DELIVERY_GEOFENCE_METERS` (default 150) of the drop-off using `ST_DWithin` (`jobs.service.ts:547-562`, `:613`).
  - **When it fails:** `setOffline` with no stored location is a 404; reading someone else's location is a 403; throttled updates return 429; the history trigger never blocks the location write (it returns `NEW` on every path); a lost Realtime connection only affects the live view (clients can re-read over REST).
  - **Patterns:** hot table (one row per driver) vs cold table (append-only history), throttling and write filtering (time + distance), geospatial index (GiST) and `ST_DWithin`, time-partitioning with retention, publish/subscribe via logical replication (Realtime), RLS as subscription filter, capability-by-claim (anonymous session + `app_metadata`).
- Why we chose it: Supabase Realtime gives live updates with the same RLS rules as REST, so the API doesn't need websocket code. Trade-off: the live path is outside the API's control (no server-side fan-out logic, throttles or logging there); the poster's access over REST goes through the admin client after an explicit relationship check (a documented exception to "run as the user").
- Interview answer: "We keep the latest position in one row per driver and write a filtered history only while a job is active, partitioned by week. Clients get live updates through Supabase Realtime, which applies row-level security, so posters, admins and anonymous trackers see only what the policies allow."
- Related terms to learn next: PostGIS geography, Logical replication / CDC, WebSockets vs polling, Time-series partitioning.

### In-app chat (also called: job chat, thread per job, RPC writes + Realtime reads, content masking)
- In plain English: Each accepted job has a chat thread between its poster and driver. Sending goes through the API and a database function; reading new messages live comes through Supabase Realtime.
- How FreightConx uses it:
  - **Flow (send):** `POST /chat/jobs/:jobId/messages` (user-throttled, `CHAT_MESSAGE_THROTTLE_*`, default 15/min) -> length check from config -> job must be accepted/pickedUp -> find the current thread -> mask profanity with `obscenity` (configurable whitelist) -> RPC `send_message(thread, masked, original)` which checks the caller is a party and the job is in a chat-open status, then inserts (`api/src/modules/chat/chat.service.ts:66-105`; SQL `20260727130100_in_app_chat.sql:113-150`). The sender gets their own original text back; the stored row keeps `content` (masked) and `original_content`.
  - **Flow (thread lifecycle):** a trigger on `jobs` creates a new thread when a job is accepted (or the driver changes while accepted) and marks the previous open thread `superseded_at`; a partial unique index allows one open thread per job; the previous driver's access ends (policy `driver_id = auth.uid() AND superseded_at IS NULL`) (`20260727130100...:15-27`, `:327-366`).
  - **Flow (live and push):** `chat_messages`/`chat_threads` are in the Realtime publication so subscribed participants receive inserts; an insert trigger also posts a push through the bridge (`20260807101953_chat_realtime.sql`; `20260817105816...:225-262`).
  - **Other actions:** retract within a window (`CHAT_RETRACTION_WINDOW_SECONDS` default 120), report a message, mark thread read, admin resolve report (`chat.controller.ts` routes).
  - **When it fails:** a non-party or closed chat raises a function exception ("Not a party to this thread", "Chat is read-only for this job"); too many messages return 429; message content is never logged, only ids (`chat.service.ts:94` comment).
  - **Patterns:** command through API, query through realtime; SECURITY DEFINER write RPC with no table write policy; thread snapshot/supersede; content moderation by masking + user reports; throttle; soft hide/retract flags.
- Why we chose it: Writes need validation and masking, so they go through the API; reads are simple row streams that Realtime already protects with RLS. Trade-off: two paths to keep consistent (REST history and Realtime stream), masked and original content stored side by side.
- Interview answer: "Messages are written through the API into a security-definer function that checks participation and job status, and read live through Supabase Realtime under row-level security. Profanity is masked before storage, and moderation relies on user reports plus an admin queue."
- Related terms to learn next: CQRS, Pub/sub, Content moderation, Optimistic UI.

---

## Part 7 — Scheduled jobs and queues

### Scheduled jobs with `@nestjs/schedule` and `pg_cron` (also called: cron, background jobs, polling worker, single-scheduler rule)
- In plain English: Some work happens on a clock, not on a request. We use cron expressions inside the API process and one cron job inside Postgres. There is no job queue.
- How FreightConx uses it:
  - **Flow (what runs):** every 5 minutes, credit earnings and retry stuck payouts (`payouts.service.ts:61`); Friday 00:00 weekly payout sweep (`:104`, `'0 0 * * 5'`); hourly, delete stale anonymous tracking users (`anonymous-tracking-cleanup.service.ts:32`); daily at midnight, expire documents (`expiry-check.service.ts:27`); in Postgres, daily 03:00 partition maintenance via `pg_cron` (`20260805114108...:42`, corrected by `20260811070150_fix_partition_maintenance_cron_call.sql`).
  - **Single-scheduler rule:** `ScheduleModule.forRoot()` is registered only when `ENABLE_SCHEDULER` is true (`api/src/app.module.ts:53`; `isSchedulerEnabled` in `env.validation.ts`). The env comment: two schedulers on one database mean two concurrent payout releases against Stripe, so only one process may have it on (`env.validation.ts:145-153`). `main.ts` enables shutdown hooks but a running cron tick is not awaited on shutdown (comment `main.ts:38-45`).
  - **When it fails:** each cron wraps its body in try/catch, logs with the stack, and rethrows; individual items failing are logged and skipped so one bad job doesn't stop the batch (`payouts.service.ts:88-102`, `:57-86`, `anonymous-tracking-cleanup.service.ts:80-90`). No Sentry or alerting exists in the repo (spec 24 Decision 4), so logs are the record. Missed ticks while the process is down are not replayed; correctness relies on each job being idempotent and selecting "whatever is due" (the earnings query, the zero-balance sweep, the retry of pending/failed payouts).
  - **Queues:** none. The only async hand-off is `pg_net` (trigger -> HTTP), described above.
  - **Patterns:** cron/polling worker, "select what's due" idempotent jobs, feature flag for leader election-lite, retry-by-state (`pending/failed`), database scheduler (`pg_cron`).
- Why we chose it: Simple, no extra infrastructure, and idempotent SQL makes polling safe. Trade-off: no queue means no per-job retry policy or backoff beyond the 5-minute retry loop, and the scheduler must stay on exactly one process (deployment topology in `infra/`).
- Interview answer: "Periodic work runs as cron methods in the API, switched on by a flag so only one instance runs them, plus one pg_cron job for partition maintenance. Each job selects whatever is due and is idempotent, so missed or repeated runs are safe."
- Related terms to learn next: Leader election, Message queues (SQS/BullMQ), Backoff and jitter, Distributed locks.

---

## Part 8 — Job price suggestion

### Formula-based price suggestion with versioned rate cards and a distance fallback (also called: pricing engine v1, rate card, Haversine fallback, snapshot)
- In plain English: Given a pickup, a drop-off and a vehicle type, we suggest a price from a simple formula: base rate plus per-kilometre rate times distance, never below a minimum, rounded to a step. Distance comes from Google if available, otherwise from a straight-line estimate.
- How FreightConx uses it:
  - **Flow:** `POST /pricing/suggest` (user-throttled, `PRICING_SUGGEST_THROTTLE_*`) -> vehicle type must exist (404 via the caller's client) -> load the active rate card (404 if none) -> `DistanceService.getDistanceMeters` -> `PricingCalculationService.suggest` -> response with price, currency, meters, distance source and the rate breakdown (`api/src/modules/pricing/controllers/pricing-suggestion.controller.ts:54-90`). Formula: `max(baseRate + perKmRate * meters/1000, minPrice)` then rounded to `PRICING_ROUNDING_INCREMENT` (default 5) (`services/pricing-calculation.service.ts`).
  - **Distance:** in-memory cache keyed by coordinates rounded to 4 decimals with a TTL (`PRICING_DISTANCE_CACHE_TTL_SECONDS`); Google Distance Matrix with an abort timeout (`GOOGLE_DISTANCE_MATRIX_TIMEOUT_MS`, default 5000); on any failure, a warning and a Haversine straight-line distance multiplied by `PRICING_ROAD_FACTOR` (default 1.3), labeled `fallback` instead of `routing` (`services/distance.service.ts`). With no API key it always uses the fallback (warning at startup).
  - **Rate cards are versioned:** an admin edit calls `create_rate_card_version_rpc`, which in one function deactivates the old active row and inserts a new one; a partial unique index allows one active row per vehicle type; the table has no user policies, only `service_role` (`20260804103821_pricing_rate_cards_table.sql:4-60`). Routes: `GET`/`PUT /admin/pricing/rates` (admin).
  - **Snapshot on the job:** `create_job_rpc` accepts the suggested price, posted price, rate-card version id, distance, source and a JSON snapshot, stored on `jobs` (`suggested_price`, `posted_price`, `rate_card_version_id`, `distance_meters` (renamed from km by plan 18), `distance_source`, `pricing_snapshot`) so a job stays explainable after rates change (`20260804103822_jobs_pricing_columns.sql`; `20260804103824_create_job_rpc_pricing_snapshot.sql:43-47`, `:99-104`; `20260814095705_pricing_distance_meters.sql`). The poster may post a different price than suggested.
  - **When it fails:** a non-finite distance gives a 502 "Distance calculation produced an invalid value" (`pricing-calculation.service.ts`); Google errors are swallowed into the fallback with a warning; no rate card gives 404; a rate with `per_km_rate <= 0` is rejected inside the SQL function.
  - **Patterns:** strategy-like provider with fallback (graceful degradation), cache with TTL, timeout with `AbortController`, versioned/immutable config (new row per change), snapshot-on-write, formula-based pricing.
- Why we chose it: Predictable, explainable and cheap; fallback keeps pricing working if Google is slow or unconfigured. Trade-off: straight-line x 1.3 is an approximation; the cache is per-process memory; a pure formula ignores demand, tolls or time.
- Interview answer: "Suggested price is a base plus per-km formula from an admin-managed, versioned rate card. Distance comes from Google with a timeout, falling back to a road-factor-adjusted straight line, and the job stores a snapshot of the inputs so the price stays explainable later."
- Related terms to learn next: Graceful degradation, Slowly changing dimensions (versioning), Cache invalidation, Haversine formula.

---

## Part 9 — Pattern cheat sheet (the names to use)

| Pattern | Where |
|---|---|
| Escrow / separate charges and transfers | checkout then payout (`payments.service.ts`, `payouts.service.ts`) |
| Idempotency key / dedupe table / ON CONFLICT | `checkout:${jobId}`, `payout:${id}`, `processed_stripe_events`, `credit_job_earnings` |
| Reserve-then-execute, row lock | `reserve_scheduled_payout`, `reserve_instant_payout` |
| Retry by state | `retryStuckPayouts` (`pending`/`failed`) |
| Compensating action | delete orphan Stripe account; soft-delete orphan uploads |
| Reconciliation / read-repair | `getStatus`, `reconcileWithStripe` |
| Write-ahead log | `sms_logs` row `queued` before Twilio call |
| Fire-and-forget, strangler fig | pg_net triggers to API; dormant edge functions |
| Fan-out with per-item isolation | push to all device tokens |
| Upload-then-record, presigned URL, soft delete | `medias` module |
| State machine + partial unique index | vehicles `pending/active/rejected/archived` |
| Supersede, don't delete | `is_current`, archived vehicle, `superseded_at` chat thread |
| Hot vs cold tables, partition + retention | `driver_locations` vs `driver_locations_history` |
| Pub/sub with RLS | Supabase Realtime on `driver_locations`, `chat_*`, `jobs` |
| Polling worker, single scheduler | `@Cron` + `ENABLE_SCHEDULER`, `pg_cron` |
| Graceful degradation, TTL cache, timeout | `DistanceService` |
| Versioned config + snapshot | `pricing_rate_cards`, `jobs.pricing_snapshot` |

*One line on the mobile app:* clients register FCM tokens, write to Supabase directly and subscribe to Realtime themselves, so several of the patterns above (triggers, RLS, publications) exist to serve clients the API never sees.

---

# 06 — Strategy and delivery: how we migrated, planned, tested and shipped

Source: `/home/rohankarmacharya/Documents/FreighConxAdminPanel`, branch `main`, commit `778d00f` (read-only). Paths are repo-relative; `file:N` = line checked. For the "why" I read only the headings, decision tables, strategy/cutover and test-strategy sections of the plans and specs listed in the inventory (19, 20, 21, 22, 3, 13, 18, 26), plus the app-integration notes, `infra/README.md` and the pipeline files. I also used your project notes in `~/.claude/.../memory/` for two facts the repo does not state (marked "per your project notes").

Two honest notes before you read:
1. **"Batched into one Flutter release" is not written anywhere in the repo.** What the plans and notes do say is narrower, and it is explained in the batching concept below. I separate what is documented from what is inferred.
2. **The repo records the plan/spec/review workflow in documents, not the conversations.** Stages like "discuss" and "review" show up as document statuses and "fixes from first review" notes; I describe those artifacts and mark anything beyond them as inferred.

---

## Part 1 — The edge-function-to-NestJS migration

### Strangler fig migration (also called: strangler pattern, incremental rewrite, parallel run, dormant rollback)
- In plain English: Instead of switching off an old system and starting a new one on the same day, you build the replacement beside it, move callers over one at a time, and leave the old system alive until you trust the new one. The old system gets "strangled" gradually, like a fig tree growing around a host tree.
- How FreightConx uses it: The plans state the strategy in their headers: "strangler fig, build the NestJS equivalent, leave both Supabase edge functions completely untouched as a dormant rollback path, repoint only the callers" (`docs/plans/19-push-notifications-edge-function-migration.plan.md:1-8`; same wording for SMS in plan 20 and PIN/OTP in plan 21). Three groups were migrated, with their edge functions still present in `supabase/functions/` and `supabase/config.toml`:
  - Group D, push: `send_push_notifications`, `send_job_status_notifications` -> `POST /notifications/push`, `/job-broadcast` (migration `20260816143012_repoint_push_triggers_to_api.sql`).
  - Group C, SMS: `send_tracking_sms`, `twilio_status_callback` -> `POST /sms/tracking`, `/sms/status-callback` (`20260817070302_repoint_tracking_sms_trigger_to_api.sql`).
  - Group B, PIN/OTP: `send_driver_pin`, `check_otp` -> `POST /driver-pin/send`, `/check` (`20260818080208_repoint_driver_pin_trigger_to_api.sql`).
  Each migration header says the edge functions "are NOT touched ... and are not deleted: they remain deployed, dormant, as the rollback path" (e.g. `20260818080208...:35-37`).
  - **Flow (one group):** (1) *Investigate*, reading the old functions and every caller directly (plan §3 "read directly from the code, not assumed"). (2) *Decide* open questions in the plan (§4/§7). (3) *Build* the Nest module behind a new guard, test-first (spec "Implementation order"). (4) *Prepare each environment*: Vault secrets and API config before any migration (spec 19 `:875-905`, steps 7a-7b). (5) *Cut over* with one new forward migration that changes only the call target and auth header (plan 19 §6, `:135-141`). (6) *Verify end-to-end* in dev with a real trigger firing (step 9). (7) *Leave the old function dormant* as the rollback.
  - **When it fails:** rollback is "a follow-up migration reverting the URL/header back ... never editing the cutover migration in place" (plan 19 `:141`; plan 20 `:352-353`). Because the old function still exists, reverting the trigger alone restores the old path.
  - **Patterns:** strangler fig, parallel run with dormant fallback, feature cutover by caller repointing, forward-only rollback, expand-then-contract (the "contract" step, deleting the old functions, hasn't happened).
- Why we chose it: Money-adjacent and notification paths can't tolerate a big-bang swap, and the callers (database triggers, Twilio, the mobile app) live partly outside the repo. Trade-off: two implementations coexist for a long time, the old functions still sit in config (their `verify_jwt` settings and secrets stay live while deployed), and cleanup is deferred; the plans say never delete them ("hard constraint (m)", plan 21 `:340-341`).
- Interview answer: "We migrated our serverless edge functions into the NestJS API with a strangler-fig approach: build the replacement, cut callers over with a small reversible change, and keep the old function deployed as a rollback. Nothing was ever a big-bang switch."
- Related terms to learn next: Branch by abstraction, Blue/green deployment, Feature flags, Expand/contract migration.

### Cutover by repointing callers (also called: traffic shifting, call-site migration, `CREATE OR REPLACE` cutover)
- In plain English: Callers don't have to change their code if you change *where they point*. Here the callers were database triggers, so the cutover was one SQL function redefinition that swaps the URL and the authentication header.
- How FreightConx uses it: The cutover migration re-states the whole trigger function and changes only the target. In the final state the function reads `api_host` and `pg_trigger_shared_secret` from Vault at call time and posts to `api_host || '/api/v1/...'` with the header `x-internal-trigger-secret` (`supabase/migrations/20260818080208_repoint_driver_pin_trigger_to_api.sql:57-73`, calls at `:89`, `:119`, `:146`, `:178`). Making the host a Vault value instead of a literal means the migration text is identical for every environment (spec 19 Decision 14, `api/specs/modules/19-push-notifications-edge-function-migration.spec.md:935-936`). The webhook half has no trigger to repoint: for Twilio's status callback the cutover is "entirely out-of-band", someone with Twilio console access changes the callback URL after the endpoint is verified, and until then "both ... are live but only one receives real traffic" (plan 20 `:354-366`).
  - **Flow:** deploy the API endpoint (dormant) -> create Vault secrets per environment -> push the repoint migration -> watch a real event -> (for webhooks) change the provider's configured URL.
  - **When it fails:** a missing Vault secret raises a `WARNING` and skips the call rather than aborting the job update (`20260818080208...:86-87`); a revert is another forward migration.
  - **Patterns:** call-site repointing, secret-as-config (no per-environment literals), reproduce-the-whole-function (because `CREATE OR REPLACE` replaces everything), out-of-band provider switch.
- Why we chose it: Smallest possible change, reversible by one file, no caller code touched. Trade-off: reproducing the whole function body each time is how a regression can sneak in (see the regression concept: a later migration silently reverted an earlier repoint).
- Interview answer: "The callers were database triggers, so each cutover was a single function redefinition that swapped the target URL and header. For webhooks the cutover was changing the provider's callback URL once the new endpoint was verified."
- Related terms to learn next: Traffic shifting, Service discovery, Config as data, Hot-swapping implementations.

### Backend-only cutovers vs client-facing cutovers, and the "batching" question (also called: coordinated release, client cutover, compatibility window)
- In plain English: If only the backend changes, you can switch whenever the backend is ready. If a mobile app must change too, you can't force everyone to update at once, so the switch has to be coordinated with an app release and an adoption period.
- How FreightConx uses it (what is documented):
  - **Trigger- and webhook-called functions need no app change, so they were cut over alone.** The app notes say so directly: "Nothing in the app or admin panel needs to change. Neither edge function was ever called by app or admin-panel code" (`docs/19-push-notifications-app-integration-notes.md:9-16`; `docs/20-sms-twilio-app-integration-notes.md:7-14`).
  - **Exactly one function in the three groups is app-facing: `check_otp` -> `POST /driver-pin/check`.** The notes call it "the one the app currently calls, and its contract changed" (`docs/21-driver-pin-otp-app-integration-notes.md`, section 1 and 3). Plan 21 gives its client-cutover sequence: ship the endpoint dormant; the Flutter dev switches the app, "coordinated release"; only after adoption is judged sufficient does the Supabase function become a true dormant fallback; it is never deleted (`docs/plans/21-driver-pin-otp-edge-function-migration.plan.md:327-341`; task 13 at `:506`).
  - `send_driver_pin` (internal, trigger-called) was cut over backend-only and split from that client step: "safe to cut over as soon as the endpoint is verified" (`:318-325`).
  - **Order in the series (from migration timestamps):** push (2026-08-16) -> tracking SMS (08-17) -> a guard fix (08-17) -> restore of the tracking SMS repoint (08-18) -> PIN send (08-18) (`supabase/migrations/20260816143012`, `20260817070302`, `20260817105816`, `20260818072536`, `20260818080208`).
  - **What the repo does not contain:** any statement that app-facing changes from several groups were bundled into one Flutter release. Where the repo speaks of one release at all it is the single `check_otp` change and the matching write-ups for the Flutter team (`docs/21-...`, `docs/driver-verification-app-integration.md`).
  - **Inferred reasoning (inferred, not written):** each mobile release has a cost and an adoption lag, so changes the app must make are best gathered into one coordinated release, whereas changes the app never sees (triggers, Twilio, Stripe webhooks) have no such cost and can go one at a time as soon as each is verified. That matches the documented split above, but treat "one release" as your own project knowledge, not something the repo proves.
  - **Patterns:** compatibility window, coordinated client cutover, backend-first/dormant endpoint, per-consumer rollout.
- Why we chose it: You control the backend's clock, not the phones'. Trade-off: the old endpoint has to stay alive until enough users have the new app, which is exactly why edge functions are never deleted.
- Interview answer: "We split changes by who is affected. Changes only the backend sees, like triggers and provider webhooks, go out one at a time; the one change that needed an app update was shipped dormant on the backend first and cut over with a coordinated mobile release, keeping the old function as a fallback."
- Related terms to learn next: API versioning, Consumer-driven contracts, Forced upgrade / minimum supported version, Release train.

### How regressions were caught (also called: root-cause analysis, git archaeology, characterization of live state, hotfix split)
- In plain English: Cutting over callers means touching shared code several times, so earlier fixes can be undone by accident. The team caught problems by reading history, reading what was *actually live*, and testing against a real database.
- How FreightConx uses it: Concrete cases from the repo.
  - **A migration silently reverted a cutover.** The tracking-SMS repoint (commit `93ba4da`, 2026-08-17 14:07) was undone 2.5 hours later when another migration did its own `CREATE OR REPLACE` of the same function and "its function body simply didn't carry the 070302 repoint forward". It was found during Group B's investigation and "confirmed via `git log`, not inferred" (`api/specs/modules/22-tracking-sms-trigger-regression-fix.spec.md:13-24`; `docs/plans/21-...plan.md:117-135` §3.5, `:353`). It was fixed as a narrow standalone spec, shipped *before* Group B, which depends on it and reproduces its already-fixed branch verbatim (spec 22 header `:7-10`; migration `20260818072536_restore_tracking_sms_trigger_repoint.sql`). Decision 5 of spec 22: reproduce the function from the *currently live* migration, "not from an intermediate state or an idealized version" (`:62`).
  - **A hardcoded host that didn't exist.** Triggers pointed at a host that didn't resolve; it was caught while manually verifying a module end to end, and failed silently because `pg_net` is asynchronous (`20260729140000_fix_dead_edge_function_host.sql:1-14`).
  - **Bugs only a real run shows.** `generate_tracking_credentials` crashed on the first real `accept_job` because the earlier live checks inserted already-accepted rows and never fired the UPDATE trigger (`20260729170000_fix_tracking_credentials_pgcrypto_search_path.sql:1-12`). An RLS policy that always evaluated false was caught "by the real integration test required in the spec, not by a syntax read" (`20260729120000_fix_public_tracking_rls_subquery.sql:1-7`). A cron job command was wrong and was found by "reading the already-scheduled job's stored command back after deploying" (`20260811070150_fix_partition_maintenance_cron_call.sql:1-9`). A profile-protection trigger draft would never have fired; testing against the real Supabase stack showed `session_user` never equals `authenticated` (`20260819120429_add_avatar_media_id_and_secure_profile_self_update.sql:23-36`).
  - **A bug in the old system found by reading it.** `send_driver_pin` called a Twilio endpoint that matches no documented REST resource, found "during Group C spec review", so Group B is "a deliberate fix, not a lift-and-shift" (`docs/notes-group-b-driver-pin-investigation.md` finding 1; plan 21 `:13-20`).
  - **Guarding the new tests against the old failure.** Spec 22's test strategy (a) to (d) asserts that untouched branches stay byte-identical, that the restored branch posts to the API with the secret header, and that missing Vault secrets log a warning instead of failing the transaction (`:293-333`).
  - **Patterns:** root-cause by history (`git log`), characterize live state before editing, narrow hotfix split from a larger change, regression tests that pin the unchanged branches, verify in the real runtime, read-back of deployed state.
- Why we chose it: When the same function is redefined in many migrations, only history shows which version is live and why. Trade-off: the `CREATE OR REPLACE` migration style makes whole-function rewrites easy to get subtly wrong; the defense is process (read the live body, pin unchanged branches in tests, test in a real database), not tooling, and the repo has no automated SQL tests.
- Interview answer: "We found regressions by reading git history and the currently-live function rather than assuming, and by running changes against a real Postgres. When a later migration reverted an earlier cutover, we split the fix into its own narrow spec, shipped it first, and wrote tests that pin the branches we didn't intend to change."
- Related terms to learn next: Root cause analysis, Characterization tests, Smoke tests, Canary release.

---

## Part 2 — Spec-driven workflow

### Spec-driven development workflow (also called: plan -> spec -> implement, design docs, RFC-lite, "write it down first")
- In plain English: Before writing code for a backend feature, you write what you found, what you'll decide and why (the plan), get it reviewed, turn it into an as-built contract (the spec), get that approved, then build in small steps and update the document as things change.
- How FreightConx uses it: The repo convention is in `CLAUDE.md` ("Docs & planning convention"): paired files `docs/plans/N-feature.plan.md` (design, before or alongside the work) and `api/specs/modules/N-feature.spec.md` (as-built: exact SQL/RLS/endpoints, a Decisions table, a Change log), both living documents, with a later change getting its own numbered pair plus a one-line pointer in the earlier spec's change log. 31 plans and 31 specs exist. Your own project notes add that the plan and spec files must be written during planning, before code starts.
  - **Flow (as the documents show it):**
    1. *Discuss/explore:* the plan's "What exploration found (not assumed)" section records code read directly, e.g. how a job reaches `accepted` (plan 3 `:51-63`); plans 19-21 have "Investigation findings (read directly from the code, not assumed)".
    2. *Plan:* decisions and open questions are written down; plan 3's checklist begins "Get this plan reviewed and approved" (`docs/plans/3-in-app-chat.plan.md:259-262`).
    3. *Review:* plan 3's status reads "DRAFT, required fixes from first review folded in ... awaiting re-review" (`:3`), and its decision table marks "(Fixed on review)" items (`:88`). Statuses used across plans: `DRAFT`, `APPROVED`, `APPROVED (retroactive)`, `IMPLEMENTED`, `DONE`, `Draft, pending review`.
    4. *Spec:* "Write `api/specs/modules/3-in-app-chat.spec.md` from this plan; stop for review" (`:262`). The spec restates only what's needed to implement and names its source plan and approval (spec 19 header, `:7-8`).
    5. *Approve:* specs 26 and 27 say "Approved for implementation, build one endpoint at a time" (`api/specs/modules/26-admin-job-management-apis.spec.md:3`).
    6. *Implement step by step with checkpoints:* an ordered task list with manual gates, e.g. out-of-band Vault setup per environment *before* the migration, then manual end-to-end verification, then lint and tests clean and "acceptance criteria item by item" (spec 19 `:875-905`; plan 19 §10 `:197-208`). Plan 3 puts the spec review before any code and `lint/build/test clean` before marking done (`:259-270`).
    7. *Close out:* the plan/spec status is moved to `IMPLEMENTED` with a change log, "mirroring specs #1/#2" (`:270`).
  - **When it fails or the process bends:** spec 22 deliberately has no plan of its own because the investigation was already written up in plan 21 §3.5b, and a second plan "would be pure overhead" (spec 22 Decision 6, `:63`). Some specs still read `DRAFT` after the work shipped (for example 19-22 headers), so the status field is not always kept current.
  - **Patterns:** design doc / RFC, decision log, definition of done, stage gates, living documentation, incremental delivery.
- Why we chose it: It forces the risky questions (auth shape, ordering, rollback) to be answered on paper while they're cheap, and it leaves a reasoning trail you can reread months later (as this guide does). Trade-off: more writing up front, documents can lag the code (the status example above), and tiny fixes skip the pair by explicit decision.
- Interview answer: "For any non-trivial backend change we write a plan with what we found and what we decided, review it, turn it into a spec with a decisions table and acceptance criteria, get that approved, and then implement in small checkpointed steps while keeping a change log. It keeps the risky decisions visible and makes the reasoning reviewable later."
- Related terms to learn next: Architecture Decision Records (ADRs), Design docs / RFCs, Definition of done, Trunk-based development.

### Decision tables and change logs (also called: ADR-lite, decisions with reasoning, living change log)
- In plain English: Each non-obvious choice gets a row with the decision and the reasoning. After shipping, later changes are added as dated change-log entries instead of rewriting history.
- How FreightConx uses it: Specs have a "Decisions (non-obvious, with reasoning)" table, e.g. spec 22's six decisions (`api/specs/modules/22-tracking-sms-trigger-regression-fix.spec.md:54-63`) and spec 19's fourteen (the header header at `:60-79` covers auth guard, header name, constant-time compare, Vault secret, FCM client, response shape). Plan 3 labels judgment calls "O-1" to "O-6" and requires "every judgment call in §4 ... explicitly called out in the final implementation summary" (`docs/plans/3-in-app-chat.plan.md:84-88`, `:257`). Open questions are tracked with strike-through when resolved (spec 19 `:906-936`). A later change that touches an old module adds a one-line pointer to the older spec's change log (`CLAUDE.md`, Docs & planning convention).
- Why we chose it: Code shows what, not why; the table preserves why. Trade-off: it must be maintained, and a stale table is worse than none.
- Interview answer: "We keep a decisions table with the reasoning next to each choice and a change log for later edits, so anyone can see why something is the way it is without digging through chat history."
- Related terms to learn next: ADRs, Context-Decision-Consequence, Living documentation, Changelog conventions.

---

## Part 3 — Additive-only changes and backwards compatibility

### Additive-only, backwards-compatible change (also called: expand/contract, forward-only, never break existing clients)
- In plain English: Old clients (the mobile app, the admin panel, other modules) keep working while you add the new thing beside the old one. You add before you remove, and remove only when you've checked nothing depends on it.
- How FreightConx uses it: The rules show up as habits, and your project notes state them as standing instructions: never edit or delete an applied migration, never drop a function an earlier feature depends on; change things with `CREATE OR REPLACE`/`ALTER` in a new file; use `make migration` to name files. In the code:
  - **Keep old signatures so the mobile app doesn't break.** `upsert_driver_info` keeps its six vehicle/license parameters "unchanged, not dropped, so an existing mobile app call doesn't fail on argument mismatch", validating them but discarding the values (`supabase/migrations/20260819120429_add_avatar_media_id_and_secure_profile_self_update.sql:63-75`).
  - **Drop only the verified-dead.** A dead overload of `create_job_rpc` was dropped only after "zero callers (Flutter has called the 15-param version since that migration)" (`api/specs/modules/13-job-price-suggestion.spec.md:172-176`; `20260804103824_create_job_rpc_pricing_snapshot.sql:11-26`). Dropping and recreating a function is allowed only where Postgres forces it (changing a return type or renaming a parameter) and needs the grants re-applied afterwards (your project notes; spec 18 "drop+recreate (Postgres rejects a bare rename)", `api/specs/modules/18-pricing-distance-meters.spec.md:68`).
  - **Additive migrations by label.** Plans declare "Layer: backend (`api/`), additive only" (plan 19 `:4`). Edge functions are never deleted (plan 21 `:340-341`).
  - **Contract-preserving rewrites.** The push payload after the migration is "byte-for-byte the same as before" so nothing in the app's handling changes (`docs/19-push-notifications-app-integration-notes.md:18-22`). Where the mobile app registers classic FCM tokens, the deprecated `token:` field stays "do not 'fix' this without a mobile-side change" (`api/src/modules/notifications/notifications.service.ts:216-222`).
  - **Routes are versioned.** Every route sits under `/api/v1/...` (global prefix plus URI versioning, `api/src/main.ts:56-60`); a spec change log notes this routing change affected existing endpoints' paths (`api/specs/modules/1-driver-current-location.spec.md:168`).
  - **Response style protects clients.** Business outcomes return 200 with `success:false`, not new error codes, and a response-envelope change was declined because it would break wire shape for the admin and mobile apps (spec 24 Decision 3).
  - **Flow (changing a live function):** read the currently-live definition -> write a new migration that re-states it with the change -> keep the old signature or confirm zero callers -> re-grant -> note the dependency order in the header.
  - **When it fails:** the cost is paid in correction migrations (`fix_*`, `restore_*`, `guard_*`), as in the regression concept; no file is ever rewritten.
  - **Patterns:** expand/contract, backwards-compatible API, deprecation by non-use, additive migrations, contract preservation.
- Why we chose it: Several clients ship on their own schedule and the database is shared; breaking either silently is expensive. Trade-off: schema and function history accumulate (`get_nearby_jobs` has nine versions), unused signatures linger, and "removal" is a deliberate, rare act.
- Interview answer: "We evolve the schema and API additively: new migration files only, old signatures kept for existing clients, and removal only after we've confirmed no caller depends on it. It means more files, but it lets backend, admin and mobile ship independently."
- Related terms to learn next: Postel's law, Semantic versioning, Schema evolution, Parallel change.

---

## Part 4 — Testing

### Test-first with enumerated cases (also called: TDD, specification by example, given/when/then)
- In plain English: You write down the test cases, in plain "given X, when Y, then Z" form, before the code they cover, so the behavior is agreed before it exists.
- How FreightConx uses it: Plans carry a "Test strategy, enumerated cases (written before implementation, TDD, per this repo's existing spec convention)" section (plan 19 `:157`; plan 20 `:389`; plan 21 `:377`). Spec 19's "Testing approach" expands 24 plan cases into 26 given/when/then cases and says they were "written before the implementation code they cover" (`api/specs/modules/19-push-notifications-edge-function-migration.spec.md:789-794`). Its implementation order puts "All 26 spec cases (test-first, before/alongside the corresponding implementation piece)" at step 6 (`:875-905`). Examples of what a case pins: a wrong-length secret and a missing secret return identical 401s (case 18); an error body never contains the configured secret values (case 22); one device failing doesn't stop others (case 4). Spec 18 (a rename) says "written/updated first, per TDD" (`api/specs/modules/18-pricing-distance-meters.spec.md:270`). There are 988 `it(` cases in `api/src` (71 spec files in `api/src` and `api/test`).
- Why we chose it: Edge cases (races, security, ordering) get thought about before they're expensive. Trade-off: writing cases up front takes discipline, "before/alongside" leaves some flexibility, and the SQL itself has no automated test suite (see SQL verification below).
- Interview answer: "We list test cases as given/when/then in the plan and spec before writing the code, including the security and failure cases, then implement against them. It makes the acceptance criteria concrete."
- Related terms to learn next: TDD red-green-refactor, BDD, Acceptance criteria, Property-based testing.

### Unit tests with hand-mocked collaborators (also called: service specs, isolated tests, test doubles)
- In plain English: A unit test runs one class with its dependencies replaced by fakes, so it tests our logic, not Supabase or Stripe.
- How FreightConx uses it: Service specs instantiate the class directly with fakes: `new JobsService(configMock, driverPinMock, supabaseMock)` (`api/src/modules/jobs/jobs.service.spec.ts:167`); 30 `*.service.spec.ts` files, no `Test.createTestingModule` in them (CLAUDE.md: "hand-mocked unit specs"). The shared fake is `createMockSupabaseClient`: a chainable query-builder `Proxy` whose methods are `jest.fn()`s, awaited to a preset `{data, error}`, so `.from().select().eq().maybeSingle()` chains of any shape work and can be asserted on (`api/src/common/test-utils/mock-supabase-client.ts:29-60`, client factory at `:125`). Similar fakes exist for Stripe, Firebase, S3 and Twilio (`api/src/common/test-utils/mock-*.ts`). Cases include failure paths, e.g. "throws a sanitized ServiceUnavailableException when the jobs query fails" (`jobs.service.spec.ts:347`).
  - **When it fails (the limitation):** a mock returns what you tell it to, so SQL behavior, RLS and real Stripe/Twilio responses aren't exercised.
  - **Patterns:** test doubles (stubs/mocks/fakes), arrange-act-assert, Proxy-based builder fake, dependency injection for testability.
- Why we chose it: Fast, no network, and constructor injection makes faking trivial (section 02). Trade-off: tests depend on the shape of Supabase's chained API; a real-DB mismatch can slip through (which is why live and container checks exist).
- Interview answer: "Our service tests construct the service with fakes: a proxy-based Supabase query-builder double and mocks for Stripe, Twilio, S3 and Firebase. They're fast and cover logic and failure paths, but they can't prove the SQL or RLS, so we verify those separately."
- Related terms to learn next: Mock vs stub vs fake, Test pyramid, Dependency inversion, Over-mocking.

### Integration tests through the real guard chain (also called: controller specs, API tests, supertest, e2e)
- In plain English: Instead of calling the service directly, these tests boot a Nest app (real module, guards, pipes, validation) and send real HTTP requests to it, with only the outside world faked.
- How FreightConx uses it: 38 `*.controller.spec.ts` files. `JobsController (e2e)` builds a testing module from the real `JobsModule` with `ConfigModule.forRoot({ validate: validateEnv })`, overrides `SupabaseService` with a `TestSupabaseService` and `TwilioService` with a stub (`.overrideProvider(...)`), applies the same global `ValidationPipe` as production, then sends requests with `supertest` carrying `Authorization: Bearer admin-token` (`api/src/modules/jobs/jobs.controller.spec.ts:56-137`, `:157`). The fake maps a token to a mock Supabase client so the real `SupabaseJwtGuard` and `RolesGuard` run against it (`:56-80`, `clientFor` helper). This is how auth, role, validation, throttling and response-shape cases are tested together. A separate e2e config and a single scaffold spec boot `AppModule` (`api/test/jest-e2e.json`, `api/test/app.e2e-spec.ts:19`); scripts `pnpm test` and `pnpm test:e2e`. The config validation itself is tested, including `TRUST_PROXY` rejecting `"true"` (`api/src/config/env.validation.spec.ts:9`, `:25`).
  - **Patterns:** integration test with provider overrides, in-process HTTP testing, test pyramid middle layer, fake at the boundary.
- Why we chose it: It tests the wiring (guards, pipes, DI) that unit tests skip. Trade-off: the database is still faked, so these prove the API layer, not RLS or SQL; there is only one "true" end-to-end scaffold.
- Interview answer: "Controller specs boot the real module with real guards and validation, override only the Supabase and Twilio providers, and drive it with supertest. That gives us confidence in auth, validation and response shape without needing a database."
- Related terms to learn next: Test pyramid, Contract tests, Testcontainers, Hexagonal testing.

### SQL verification with a throwaway Postgres and live read-backs (also called: disposable database test, stand-in tables, smoke test)
- In plain English: Migrations are code too. Without an SQL test framework, the team verified them by applying them to a scratch database with minimal fake tables, and by checking the real deployed result afterwards.
- How FreightConx uses it: Spec 22's test strategy describes the technique: stand up a disposable Postgres container with a minimal stub schema (the enum, bare `jobs`/`job_receivers` tables, a `vault.decrypted_secrets` stand-in, and a `net.http_post` stand-in that records `url`/`headers`/`body` into a scratch table instead of sending HTTP), apply the migration, assert on the recorded calls, then "tear the container down, nothing persisted or committed" (`api/specs/modules/22-tracking-sms-trigger-regression-fix.spec.md:292-333`). It says the same technique validated Group C's repoint and is reused for Group B. Beyond that: live checks against a real project (migration headers cite live REST tests and reading stored job commands back, e.g. `20260812050614_fix_partition_rls_exposure.sql:1-14`; `20260811070150...:1-9`), and manual end-to-end verification per cutover (spec 19 step 9). The repo contains no SQL test files (the container scripts are described, not stored).
  - **Patterns:** disposable test database, stand-in (fake) for external extensions, recording stub, read-back verification, smoke test.
- Why we chose it: It gives a real Postgres check without a permanent test database. Trade-off: the technique lives in prose, not in the repo, so it must be re-created by hand each time and nothing runs it automatically.
- Interview answer: "For SQL we apply the migration to a disposable Postgres container with stub tables and a recording stand-in for the HTTP call, then assert what it would have sent. After deploying we read back the live state to confirm."
- Related terms to learn next: Testcontainers, pgTAP, Database migrations testing in CI, Test fixtures.

### What gates a change before it ships (also called: quality gates, hooks, CI checks)
- In plain English: The automatic checks a change must pass before it merges or deploys.
- How FreightConx uses it: Husky hooks: `pre-commit` runs `pnpm run lint` for `admin/` and/or `api/` depending on which paths are staged (`.husky/pre-commit`); `pre-push` runs `pnpm run build` for whichever changed (`.husky/pre-push`); `commit-msg` enforces Conventional Commits with a lowercase subject (`commitlint.config.js`). The pipeline builds images and deploys; I found no step that runs `pnpm test` in the hooks or in `buildspecs/` or `infra/modules/cicd/` (searched for `jest`/`pnpm test`). CLAUDE.md says to run lint, build and test manually for `api/`. 555 commits, with `feat`, `fix`, `refactor`, `chore`, `docs` prefixes dominating (git log count).
  - **Patterns:** pre-commit hook, path-filtered checks, conventional commits, shift-left.
- Why we chose it: Cheap, fast local gates that only run for what changed. Trade-off: tests depend on the developer running them (stated in CLAUDE.md), so the 988 cases are a discipline, not a gate.
- Interview answer: "Local hooks lint on commit and build on push, only for the part of the repo that changed, and commit messages are linted for Conventional Commits. Tests are run by the developer before pushing rather than enforced by CI."
- Related terms to learn next: Continuous integration, Pre-commit frameworks, Merge gates, Test coverage thresholds.

---

## Part 5 — Environments and deploys

### Environments and promotion (also called: dev/prod parity, workspace per environment, immutable images)
- In plain English: The code runs in at least two places that should be as similar as possible. Anything that differs has a written reason.
- How FreightConx uses it: Two AWS environments, dev and prod, defined by one Terraform configuration with a workspace per environment: "dev and prod are the same environment at different addresses ... a setting only appears in `env_config` if it genuinely has to differ" (`infra/README.md:32-37`). The complete difference list is a table: hostname, network CIDR, CORS origins, NAT or no NAT, task size, whether `/api-docs` is served, deletion protection, bucket teardown, upload credentials (`:38-50`). Image tags are `IMMUTABLE` in both (`:52`). A local stack (`compose.local.yml`, nginx in front) runs api and admin containers. For Supabase, per your project notes, there are two distinct projects: a local sandbox project that `make migrate-push` applies to, and the real dev project reached only by CI on merge to `dev`; prod runs only from `main` (guard in `buildspecs/plan.yml:49-66`, "refusing to deploy prod from ..."). The API reads config the same way everywhere: env vars validated at startup, with deployed values from Secrets Manager (section 02).
  - **Patterns:** dev/prod parity, environment-as-code, immutable artifacts, branch-to-environment mapping, per-environment secrets.
- Why we chose it: Parity means a bug found in dev is the same bug prod would have. Trade-off: dev's cost saving (no NAT, public subnets) and static dev keys are real differences that the README explicitly accepts; secrets and Vault entries must be created per environment by hand (spec 19 steps 7a-7b).
- Interview answer: "Dev and prod are one Terraform definition with a documented list of the few intentional differences, deployed from branches (`dev` and `main`) with immutable image tags. Each environment has its own secrets and its own Supabase project."
- Related terms to learn next: 12-factor config, Infrastructure as code, Blue/green, Environment drift.

### The deploy pipeline (also called: CI/CD, CodeBuild + Step Functions, change detection, migrate-first)
- In plain English: A push triggers an automatic pipeline that decides what changed, applies database migrations, builds the images that changed, deploys them, and waits to see the rollout succeed.
- How FreightConx uses it: AWS-native (the repo has no GitHub Actions; `.github/` is gone). Every push to `dev`/`main` runs the `plan` stage, which diffs the push and sets flags for `supabase/migrations/`, `supabase/functions/`, `api/`, `admin/` (`buildspecs/plan.yml:106-109`), computes one image tag `<env>-<short-sha>`, and starts a Step Functions state machine: `migrate` (alone and first, "because a migration is the only stage that redeploying does not undo", `buildspecs/migrate.yml:3-5`) -> `build-api`/`build-admin` in parallel, each skipped if its flag is off -> `deploy` (registers a task definition and returns, it does not wait) -> state-machine polling of ECS until the rollout settles -> write the tag to SSM (`infra/modules/cicd/pipeline.tf:11-19`, `:56-66`, `:93-137`, `:156-175`; `buildspecs/deploy.yml` header). Migrations run `supabase db push --yes --include-all` (`buildspecs/migrate.yml:110`). If the previous commit can't be diffed (rewritten history), it runs everything "because the alternative is silently skipping a migration" (`buildspecs/plan.yml:67-76`). A manual `make deploy <env> API=1 ADMIN=1 MIGRATE=1` and `make deploy-all` start the same pipeline (`infra/Makefile:264`, `:281`). Migration credentials live in a separate secret from the API's (`buildspecs/migrate.yml:6-12`).
  - **Flow (a cutover, end to end):** prepare Vault and API config in the target environment -> merge -> pipeline applies the migration first -> new API image deploys -> manual verification with a real event.
  - **When it fails:** a failed build or rollout fails the state machine before the SSM tag is written; the schema change is not undone by a redeploy, so it is isolated in the first stage and kept forward-only; a Vault/secret ordering mistake breaks triggers from the moment the migration lands (spec 19 Open question on Vault ordering, `:918-930`), which is why preparation steps are ordered before the migration.
  - **Patterns:** CI/CD pipeline, change detection (path filters), migrate-then-deploy, parallel stages, immutable tags, health-gated rollout, state machine orchestration.
- Why we chose it: Everything stays inside AWS (no external CI credentials) and only the changed parts rebuild. Trade-off: the pipeline is infrastructure to maintain, and deploy ordering across Supabase and ECS is a convention, not enforced by code.
- Interview answer: "A push triggers a plan stage that detects what changed; migrations run first and alone because they can't be undone by a redeploy, then the changed services build in parallel and deploy, and a state machine waits for ECS to settle before recording the tag. We can also start the same pipeline by hand."
- Related terms to learn next: Blue/green and canary deploys, Rollback strategies, Pipeline as code, Deploy freezes.

---

## Part 6 — Code review habits

### Review gates and review artifacts (also called: PR review, design review, review checklist)
- In plain English: Review happens at more than one point: on the design, on the spec, and on the change itself. Each leaves something written so the reasoning isn't lost.
- How FreightConx uses it: I can only see the artifacts, not the review conversations. They show:
  - **Pull-request flow.** 214 merge commits, mostly "Merge pull request #N from RippleBytes/<type>/<name>" with branch prefixes `feat/`, `fix/`, `refactor/`, `chore/`, `dev/`, `security/`, `migrate/` (git log), plus Conventional Commit types on the commits themselves.
  - **Design review before code.** Plan statuses `DRAFT`/`Draft, pending review`/`APPROVED`; plan 3 records "required fixes from first review folded in ... awaiting re-review" and marks its decisions "(Fixed on review)" (`docs/plans/3-in-app-chat.plan.md:3`, `:88`); specs 26/27 carry an explicit approval status (`:3`).
  - **Checklists in every plan.** A "Security / production-safety checklist" section (plan 19 §9 `:189-195`), a "Definition of done" (`:210-213`), and acceptance criteria "item by item" (spec 19 step 10).
  - **Reviewer-friendly migrations.** Long header comments state why, what's out of scope, dependencies and verification (spec 22 and the migration headers cited in this guide), so a reviewer reads intent before SQL. Plans call out what they deliberately did *not* change ("Not in scope, deliberately", spec 22 `:33-37`).
  - **Written post-mortems and open-issues files.** `docs/known-issues/upsert-driver-info-missing-caller-check.md` (status resolved, with the call-site check done first), the investigation notes for Group B, and a written security audit with finding ids and a suggested fix order (`docs/Security, Risk, and Consistency Audit By Claude.md`, section 04 of this guide).
  - **Review-friendly hygiene.** Lint on commit, build on push, lowercase conventional subjects (`.husky/`, `commitlint.config.js`); commits split narrow (spec 22 as its own change; Group D, C, B separately).
  - **Review habits implied by the documents (inferred):** check what the change *doesn't* touch (unchanged branches pinned in tests), check that rollback is a new forward migration, check callers before dropping anything, and confirm environment prerequisites (Vault, secrets) before merging a cutover.
  - **Patterns:** pull-request review, design review, review checklist, definition of done, small focused changes, decision records.
- Why we chose it: Review is cheapest on the design and on the narrowest diff. Trade-off: reviews of long SQL migrations that re-state a whole function are tiring; the explanatory headers and scoped specs are the mitigation, and review depth isn't something the repo can show.
- Interview answer: "We review the plan before the spec and the spec before code, and every plan carries a security checklist and a definition of done. Migrations come with headers that say why, what's out of scope and how it was verified, and risky fixes ship as narrow, separate changes so a reviewer can reason about one thing at a time."
- Related terms to learn next: Small PRs, Review checklists, CODEOWNERS, Trunk-based development.

---

## Part 7 — Quick reference: the delivery playbook

1. **Investigate first**: read the code and callers; write "what exploration found (not assumed)".
2. **Plan, then spec**: decisions table, open questions, enumerated test cases, security checklist, definition of done; status moves DRAFT -> APPROVED -> IMPLEMENTED.
3. **Build in small, checked steps**; per-environment prerequisites (Vault, secrets) **before** the migration.
4. **Additive change**: new migration file, keep old signatures, drop only the verified-dead, re-grant, rollback = another forward migration.
5. **Cut over by repointing callers**; leave the old implementation dormant.
6. **Verify in the real runtime**: real trigger firing, read-back of live state, throwaway Postgres for SQL.
7. **Ship via the pipeline**: migrations first, then changed services, immutable tags, prod only from `main`.
8. **Close out**: update status and change log; add a pointer from older specs.

*One line on the mobile app, per the shared rules:* app-facing endpoint changes (the one `check_otp` cutover) wait for a coordinated Flutter release and adoption window, which is the documented reason old functions are never deleted.

---

# 07 — Glossary

Every term in this guide in alphabetical order, one plain sentence each, with the section where it is explained (02 = API architecture, 03 = database/Supabase, 04 = auth and security, 05 = integrations, 06 = strategy and delivery). Terms that appear only in the "Related terms to learn next" lists are not defined here; they are the subject of section 10.

| Term | Plain meaning | Section |
|---|---|---|
| Account Link (Stripe) | A Stripe-hosted URL where a driver completes or updates their Connect onboarding form. | §05 |
| Additive-only change | Evolving the schema and API by adding new things beside the old ones, and removing only what is verified unused. | §03, §06 |
| Admin client (service-role client) | The Supabase client built with the service-role key that bypasses row-level security, used only for system work. | §02, §03, §04 |
| anon role | The Supabase database role for requests with no logged-in user; in this project only `login_config` is readable by it. | §03 |
| Anonymous sign-in | A Supabase session with no account, used for public parcel tracking; it carries the `authenticated` role plus an `is_anonymous` claim. | §04, §05 |
| API versioning (URI) | Serving every route under `/api/v1/...` so future incompatible versions can live beside it. | §02, §06 |
| Append-only migrations | See forward-only migrations: applied migration files are never edited, only new ones are added. | §03 |
| At-least-once delivery | A provider such as Stripe may send the same event more than once, so receivers must be safe to repeat. | §04, §05 |
| Audit log forgery | Inserting fake audit rows (wrong actor, action or time) to frame someone or bury a real event; prevented by letting only the service role insert. | §04 |
| Audit logging | Database triggers record the old and new version of every change to important tables in `audit_logs`. | §04 |
| authenticated role | The Supabase database role for logged-in users, under which row-level security applies using their `auth.uid()`. | §03 |
| Authentication | Proving who is calling; here a Supabase-issued JWT checked by `SupabaseJwtGuard`. | §04 |
| Authorization (RBAC) | Deciding what an identified user may do, using the roles `admin`, `poster` and `driver`. | §04 |
| Basis points (bps) | Hundredths of a percent, so a fee of 1500 bps is 15%. | §05 |
| Bearer token | A credential sent in the `Authorization: Bearer ...` header that grants access to whoever holds it. | §04 |
| Brute-force protection | Limiting or locking out repeated guesses; see rate limiting and lockouts. | §04 |
| Bucket (storage) | A named container for files; the first one was the private `driver_documents` bucket in Supabase Storage, later replaced by S3. | §03, §05 |
| Change detection (CI) | The pipeline's first stage diffs the push to decide which parts (migrations, api, admin) need to run. | §06 |
| Change log (spec) | Dated entries added to a spec when a feature changes later, instead of rewriting its history. | §06 |
| CHECK constraint | A database rule on a row, such as fee plus net must equal gross, enforced on every write. | §03 |
| Compatibility window | The period during which an old endpoint stays alive until enough app users have updated. | §06 |
| Compensating action | An undo step that cleans up when a later step fails, such as deleting an orphaned Stripe account. | §05 |
| ConfigService | Nest's typed gateway to validated environment variables, so code never reads `process.env` directly. | §02 |
| Constant-time comparison | Comparing secrets so timing doesn't reveal how many bytes matched (`timingSafeEqual`). | §04 |
| Constraint | A rule the database enforces itself: `NOT NULL`, `UNIQUE`, `CHECK`, foreign keys, partial unique indexes. | §03 |
| Controller | The class that declares routes, guards and status codes and hands the work to a service. | §02 |
| Correlation id (X-Request-ID) | A per-request id set by middleware and printed on every related log line. | §02 |
| CORS | The browser rule for which websites may call the API; we set an allow-list through `CORS_ALLOWED_ORIGINS`. | §04 |
| Cron job (`@Cron`) | A method that runs on a clock inside the API; used for earnings credit, weekly payouts, cleanup and expiry. | §05 |
| Custom decorator | Our own `@Roles(...)` and `@CurrentUser()` annotations that declare access rules or extract the caller. | §02 |
| Cutover | Switching callers from the old implementation to the new one, here by repointing a trigger or changing a provider URL. | §06 |
| Dead-letter queue | A holding place for failed messages; the project has none, so trigger calls that fail are only visible in logs. | §05 |
| Dedupe ledger | The `processed_stripe_events` table that records handled webhook event ids so redeliveries do nothing. | §04, §05 |
| Defense in depth | Enforcing the same rule at several layers (API, RLS, constraints) so one mistake does not become a breach. | §04 |
| Dependency injection | Classes ask for what they need in their constructor and Nest supplies it, which also makes test fakes easy. | §02 |
| Disposable test database | A throwaway Postgres container with stub tables used to verify a migration, then discarded. | §06 |
| Dormant rollback | Leaving the old edge functions deployed but unused so a cutover can be reversed. | §06 |
| Driver verification | The license, vehicle and insurance review workflow whose overall status is computed from its parts. | §05 |
| DTO | A typed description of data crossing the API boundary, as class-validator classes, Zod schemas or response classes. | §02 |
| Edge function | A small Deno serverless function hosted by Supabase; ten remain in the repo, mostly as dormant fallbacks. | §03, §06 |
| Enum | A column type with a fixed list of allowed values, such as `job_status`. | §03 |
| Environment (dev/prod) | Two AWS environments defined by one Terraform configuration with a short written list of differences. | §06 |
| Escrow-style checkout | The poster pays into the platform's Stripe balance first and the driver is paid later, after delivery and a hold period. | §05 |
| Exception filter | A global handler that logs every error with the request id while leaving response bodies as Nest produces them. | §02 |
| Expand/contract | Add the new shape first (expand), move users over, and remove the old shape last (contract); the contract step is deliberately rare here. | §03, §06 |
| FCM (Firebase Cloud Messaging) | Google's push service; the API sends each device token a message through `firebase-admin`. | §05 |
| FCX-nn findings | The numbered findings (FCX-01 to FCX-34) of the repo's security audit; section 04 explains the ones the backend fixed. | §04 |
| Fire-and-forget | Sending a request without waiting for or retrying the answer, as `pg_net` does for trigger-to-API calls. | §05 |
| Foreign key | A column that must point at an existing row elsewhere, with a stated rule for what happens when that row is deleted. | §03 |
| Forward-only migrations | Applied migration files are never edited or deleted; every change, including a rollback, is a new file. | §03, §06 |
| Geofence | A distance check that a driver is within 150 m of the drop-off before a delivery is accepted, using `ST_DWithin`. | §05 |
| GiST index | A Postgres index type used for fast geographic proximity queries on `driver_locations`. | §03 |
| Global module | A Nest module whose providers are usable everywhere without importing it; used for the Supabase, Stripe, S3, Firebase and Twilio wrappers. | §02 |
| Graceful degradation | Falling back to a simpler answer when a dependency fails, as pricing does with a straight-line distance when Google fails. | §05 |
| Guard | A class that decides before the handler runs whether a request may continue (JWT, role, throttle, secret header, signature). | §02, §04 |
| Haversine formula | A way to compute straight-line distance between two coordinates, multiplied by a road factor as the pricing fallback. | §05 |
| Hot vs cold table | One row per driver for the latest position (hot) versus an append-only, partitioned history (cold). | §05 |
| Idempotency key | A deterministic key sent with a Stripe call so a retry returns the original result instead of repeating the action. | §05 |
| Idempotent migration | A migration safe to run twice, using `IF NOT EXISTS`, `CREATE OR REPLACE` and exception blocks. | §03 |
| IDOR (insecure direct object reference) | Accessing another user's record by guessing its id; prevented by ownership checks. | §04 |
| Immutable image tag | Each deployed container image has a unique tag (`<env>-<short-sha>`) that can never be overwritten. | §06 |
| Index | A lookup structure that makes a query fast; foreign keys are not indexed automatically. | §03 |
| Input validation | Checking type, size, range and allowed fields of everything a client sends before using it. | §02, §04 |
| Integration test (controller spec) | A test that boots the real Nest module with guards and validation and drives it with `supertest`, faking only Supabase and Twilio. | §06 |
| Interceptor | A Nest wrapper around handlers; the project has none of its own, only multer's file interceptor. | §02 |
| is_current (documents) | A flag on `verification_documents` marking the latest submission; older rejected documents are kept but flagged false. | §05 |
| JWT (JSON Web Token) | A signed token carrying claims such as the user id and anonymous flag, used by both the API and Postgres RLS. | §04 |
| Layering | Controller handles HTTP, service holds rules, Supabase/Postgres is the data layer, with no ORM in between. | §02 |
| Least privilege | Giving each caller and component only the access it needs, such as running as the user instead of the service role. | §04 |
| Ledger (earnings) | Immutable `job_earnings` rows plus a running `driver_balances` row; payouts are withdrawals from the balance. | §05 |
| Lockout | Temporarily blocking a caller after repeated failures, as done per IP for public tracking codes. | §04 |
| Logging (structured) | One JSON object per log line in production with a request id, never including secrets, bodies or query strings. | §02 |
| Mass assignment | A client sneaking privileged fields (like `role`) into a request; blocked by whitelisting and write policies. | §04 |
| Middleware | Code that runs on every request before Nest routing, here for request ids and request logging. | §02 |
| Migration | A timestamped SQL file that changes the database, applied once in order and created with `make migration`. | §03 |
| Migration ordering | Files apply by timestamp; the pipeline uses `--include-all` so a late-arriving older file still applies. | §03, §06 |
| Mock, stub, fake (test double) | A stand-in for a real dependency in a test, such as the proxy-based Supabase query-builder fake. | §06 |
| Module | A Nest unit that groups one feature's controller, service and settings and declares what it imports and shares. | §02 |
| OCR hook | The `verification_method` value `ocr_assisted` exists as a future extension; no OCR code exists and every path records `manual`. | §05 |
| OTP / delivery PIN | A one-time code generated and checked by Twilio Verify to prove the receiver was present at delivery. | §04, §05 |
| Ownership check | Verifying that the specific record belongs to the caller, through RLS, SQL functions or explicit comparison. | §04 |
| Partial unique index | A unique index that applies only to some rows, such as one active job per driver or one active vehicle per driver. | §03, §05 |
| Partitioning (pg_partman) | Splitting the location-history table by week with automatic 12-week retention. | §05 |
| PaymentIntent | Stripe's object representing one payment attempt; the API creates one per job with a deterministic idempotency key. | §05 |
| pg_cron | A Postgres scheduler; used for the daily partition-maintenance job. | §03, §05 |
| pg_net | A Postgres extension that sends asynchronous HTTP calls; triggers use it to call the API. | §03, §05 |
| Pipe (validation pipe) | Code between request and handler that validates or converts input; a global class-validator pipe plus a small Zod pipe. | §02 |
| PostGIS | The Postgres extension that stores and queries geographic points. | §03, §05 |
| Presigned URL | A short-lived signed link that lets a client download a private S3 object (60 seconds by default). | §05 |
| Primary key | The column that uniquely identifies a row; we use database-generated UUIDs. | §03 |
| Provider (Nest) | Any class Nest can create and inject; services are the usual kind and are singletons. | §02 |
| Push notification | A message sent to each of a user's device tokens through FCM, with stale tokens deleted. | §05 |
| Rate card | A versioned per-vehicle-type pricing row (base rate, per-km rate, minimum price); a change inserts a new row and deactivates the old. | §05 |
| Rate limiting (throttling) | Capping how often a caller can hit a route, per user or per IP, with limits read from the environment. | §04 |
| Rate-limit key | The value a limit or lockout counts against (user id or IP); it must reflect the real caller, which is why an unknown IP is rejected instead of pooled. | §04 |
| Real-time (Supabase Realtime) | Clients subscribe to table changes directly and row-level security decides which changes each subscriber receives. | §05 |
| Reconciliation | Re-checking the source of truth (Stripe) and repairing our copy, as `getStatus` and `recheckStatus` do. | §05 |
| Replayable migration | The full migration set can rebuild an empty database from scratch. | §03 |
| Request lifecycle | The fixed order middleware, guards, pipes, handler, exception filter that every request passes through. | §02 |
| Reserve-then-transfer | Payouts first reserve the balance inside a locked SQL function and only then call Stripe. | §05 |
| Retry by state | A cron retries payouts that are still `pending` or `failed`, resending only the transfer. | §05 |
| RLS (row-level security) | Policies that let Postgres decide per row, using the caller's identity, which rows they may see or change. | §03, §04 |
| Role (`app_role`) | One of `admin`, `poster`, `driver`, stored in `user_roles` and checked by `RolesGuard` and `has_role()`. | §04 |
| RPC (`supabase.rpc`) | Calling a SQL function by name from the API or client; about 65 distinct functions are called this way. | §03 |
| search_path | The schema lookup order for a function; pinned on SECURITY DEFINER functions so callers cannot hijack names. | §03 |
| Secrets management | Secrets live in `.env` (ignored), Secrets Manager and Supabase Vault, never in git or logs; missing secrets fail closed. | §04 |
| SECURITY DEFINER | A SQL function that runs with its owner's rights, used for narrow privileged operations and requiring its own caller checks. | §03, §04 |
| Service (Nest) | The injectable class holding business logic; per-request state is passed in as arguments. | §02 |
| Service role | The backend's master database role that bypasses RLS but still needs explicit table and function GRANTs. | §03 |
| Shared-secret header | How a database trigger authenticates to the API: `x-internal-trigger-secret`, checked in constant time. | §04 |
| Single scheduler rule | `ENABLE_SCHEDULER` ensures only one API process runs the crons, to avoid concurrent payout releases. | §05 |
| Snapshot (pricing) | Storing the suggested price, rate-card version, distance and inputs on the job so it stays explainable after rates change. | §05 |
| Soft delete | Marking a row deleted (`deleted_at`) instead of removing it, used for profiles and media. | §03 |
| Spec-driven workflow | Plan, review, spec, approve, then build in checkpointed steps, with decisions tables and change logs. | §06 |
| SQL function | Code stored in the database and called by name; each call is one transaction. | §03 |
| State machine | A set of statuses with allowed transitions, used for payments, payouts and verification. | §05 |
| Strangler fig migration | Build the replacement beside the old system, move callers over one at a time and keep the old one as a fallback. | §06 |
| Stripe Connect (Express) | Stripe's marketplace feature; drivers onboard through Stripe-hosted forms and we store only the account id and a payouts-enabled flag. | §05 |
| Supabase Auth | The hosted login service that issues the JWTs our API validates; the API never sees passwords. | §04 |
| Supersede, don't delete | Keeping old records flagged (not current, archived, superseded) instead of removing them, to preserve history. | §05 |
| Test-first (TDD) | Writing the given/when/then test cases in the plan and spec before the code. | §06 |
| Throttling | See rate limiting. | §04 |
| Timestamps (`timestamptz`) | Absolute-instant times filled by the database, with a touch trigger maintaining `updated_at`. | §03 |
| Token-scoped client (RLS-scoped client) | The Supabase client built with the caller's own JWT, so Postgres runs as that user and RLS applies; the default for API work. | §02, §03, §04 |
| Transaction | A group of steps that succeed or fail together; for us a SQL function call is the unit. | §03 |
| Trigger | A function that runs automatically on insert, update or delete, used for audit, `updated_at`, derived rows and notifications. | §03 |
| TRUST_PROXY | An environment setting that must be `false` or a positive hop count, never `true`, so the client IP cannot be forged. | §04 |
| Twilio Verify | Twilio's service that generates, sends and checks one-time codes so we never store them. | §04, §05 |
| Unguessable token | A 256-bit random token or 8-character protected code that gives access to the public tracking page. | §04 |
| Unit test (hand-mocked) | A service test that builds the class directly with fakes and no Nest container. | §06 |
| Upload-then-record | The file is written to S3 first and the `medias` row is inserted only on success, so a row always points at a real file. | §05 |
| UUID | A random 128-bit identifier generated by the database for most primary keys. | §03 |
| Vault (Supabase) | Encrypted storage inside Postgres for secrets that triggers read at call time, such as the API host and shared secret. | §03, §04 |
| Versioned config | Changes insert a new row and deactivate the old one instead of editing in place, as with rate cards. | §05 |
| Webhook | A call from an outside service to our API; verified by signature and deduplicated by event id. | §04, §05 |
| WITH CHECK vs USING | In an RLS policy, `USING` picks which existing rows you may touch and `WITH CHECK` validates what the row becomes. | §04 |
| Write-ahead log (SMS) | Inserting a `queued` `sms_logs` row before calling Twilio so every attempt is recorded. | §05 |
| Zod | A TypeScript schema library used for environment validation and for some request DTOs. | §02 |

---

# 08 — Interview cards

40 likely backend interview questions, answered from the FreightConx code as it stands at commit `778d00f`. Each card has a short answer you can say out loud and a real example with a pointer. Detail lives in the section named at the end of each card (§02 API architecture, §03 database/Supabase, §04 auth and security, §05 integrations, §06 strategy and delivery).

How to use: read the question, say your answer aloud, then check the example. Add your own numbers where you see `[number]`.

Important framing for every answer: say "we" for team decisions; the repo shows several contributors, so state your own part precisely.

---

## A. API design and NestJS

**1. How is your API structured?**
Feature modules, each with a controller, a service and DTOs; controllers only translate HTTP, services hold rules, and Supabase/Postgres is the data layer.
*Example:* 24 feature modules under `api/src/modules/` plus five global integration modules (Supabase, Stripe, S3, Firebase, Twilio) imported by `AppModule` (`api/src/app.module.ts:45-86`). → §02

**2. Walk me through one request end to end.**
Middleware sets a request id, guards verify the JWT then the role, a pipe validates input, the controller calls the service, the service reads or writes through a Supabase client, and an exception filter logs anything that throws.
*Example:* `POST /api/v1/jobs/:jobId/accept`: `SupabaseJwtGuard` -> `RolesGuard('driver')` -> `JobIdParamDto` (`@IsUUID`) -> `JobsService.acceptJob`, which checks payment and does a conditional update `WHERE status = 'available'` (`api/src/modules/jobs/jobs.service.ts:457-511`). → §02

**3. What is dependency injection and why does it matter?**
Classes declare what they need in the constructor and the framework supplies shared instances, so you can swap in fakes for tests and avoid building things by hand.
*Example:* `JobsService` receives `ConfigService`, `DriverPinService` and `SupabaseService` (`jobs.service.ts:131-135`), and its unit test constructs it directly with mocks (`jobs.service.spec.ts:167`). → §02

**4. Guards, pipes, interceptors, filters, middleware: how do you decide where code goes?**
Identity and permission in guards, input shape in pipes, cross-cutting request logging in middleware, error logging in a filter, rules in services; interceptors only if you need to wrap a handler.
*Example:* We have five guards, a global whitelist pipe, two middleware, one global filter and no custom interceptors; we declined a response-envelope interceptor because it would break existing clients (spec 24 Decision 3). → §02

**5. How do you handle configuration and "no hardcoded values"?**
All tunables are environment variables validated by one Zod schema at boot and read through a typed `ConfigService`; the app refuses to start on bad config.
*Example:* `envSchema` with 82 settings such as `JOB_DELIVERY_GEOFENCE_METERS` (default 150) in `api/src/config/env.validation.ts`; in production a Secrets Manager blob is loaded before Nest boots (`api/src/config/secrets.loader.ts`, `main.ts:16`). → §02

**6. How do you validate input, and why two styles?**
A global class-validator pipe in strict whitelist mode for most DTOs, and a small Zod pipe where a schema reads better; unknown fields are rejected.
*Example:* `ValidationPipe({ whitelist, forbidNonWhitelisted, transform })` (`main.ts:62-67`); `markJobDeliveredSchema` uses Zod with lat/lng bounds (`api/src/modules/jobs/dto/mark-job-delivered.dto.ts`). 66 files use class-validator, 13 Zod. → §02

**7. How do you handle errors without leaking internals?**
Real failures are thrown as HTTP exceptions, database errors go through one helper that logs the detail and returns a generic 503, and expected business outcomes return 200 with a success flag.
*Example:* `unwrapSupabaseResult` (`api/src/common/utils/supabase-result.util.ts:17-30`); `acceptJob` returns `success:false` "Job is no longer available" instead of an error status. → §02

---

## B. Database and Postgres

**8. How do you design a table safely?**
UUID key, `NOT NULL` and defaults, foreign keys with a deliberate delete rule, `CHECK` for invariants, indexes on foreign keys, RLS on, audit trigger if it holds money.
*Example:* `payouts` has `CHECK (platform_fee_amount + amount = gross_amount)`, a unique `job_id`, two indexes, a touch trigger, an audit trigger, RLS and a service-role grant (`supabase/migrations/20260723085243_stripe_connect_payouts.sql:19-68`). → §03

**9. How do you enforce business rules in the database?**
With constraints, partial unique indexes and SQL functions so rules hold no matter which client writes.
*Example:* `jobs_one_active_per_driver_idx ... WHERE status IN ('accepted','pickedUp')` makes a second concurrent accept fail with `23505`, which the API turns into "You already have an active job" (`20260806050220_jobs_one_active_per_driver.sql:10-12`; `jobs.service.ts:486-494`). → §03

**10. What is row-level security and how do you use it?**
Policies make Postgres decide per row what the caller may see or change; it is default-deny once enabled.
*Example:* RLS is on for every table except one deliberate lockout table; `"Jobs: Drivers can update own jobs"` uses `USING` and `WITH CHECK` (`20260522121737_job_driver_update.sql:3-8`). The API passes the user's token so the same policies apply to API calls. → §03, §04

**11. Service role vs authenticated vs anon?**
`authenticated` runs as the user with RLS; `service_role` is the backend's bypass key used only where no user policy could allow the action; `anon` is for logged-out requests.
*Example:* Two clients in `supabase.service.ts:33-45`; the payment lookup in `acceptJob` uses the admin client because the driver can't yet see that job's payment (`jobs.service.ts:462-476`). → §03

**12. What does SECURITY DEFINER do and what are the risks?**
The function runs with its owner's rights, so it can do narrow privileged operations, but it must set `search_path` and do its own caller checks.
*Example:* 139 of 146 definer function definitions pin `search_path`; `has_role` also sets `row_security = off` (`20260519142614_fix_has_role_rls.sql:1-5`); `upsert_driver_info` once lacked a caller check and was fixed (`20260820103000_secure_driver_info_and_profile_self_writes.sql`). → §03, §04

**13. How do you do migrations safely?**
Forward-only timestamped files made with `make migration`, replayable with guards, applied by the pipeline's first stage; never edit an applied file.
*Example:* 135 migrations; `20260724095004_remote_schema.sql` was guarded after it broke a fresh replay (header `:1-12`); the pipeline runs `supabase db push --yes --include-all` (`buildspecs/migrate.yml:110`). → §03, §06

**14. How do you handle transactions and concurrency?**
The unit of atomicity is a SQL function; for balances you lock the row with `FOR UPDATE` or use a guarded `UPDATE ... WHERE balance >= amount`.
*Example:* `reserve_scheduled_payout` zeroes a driver's balance and inserts the payout in one locked call (`20260731102147_audit_log_descriptions.sql:449-481`); the supabase-js client can't do multi-statement transactions, so these are functions (inferred for payouts; stated for the tracking counter, `20260728120000_public_parcel_tracking.sql:29-34`). → §03

**15. Soft delete or hard delete?**
Soft delete where history and money must survive, hard cascade where children are meaningless without the parent.
*Example:* `profiles.deleted_at` with a guarded `delete_account()` and a partial unique index on active emails (`20260730105659_delete_account.sql`); `payments` cascade with their job. → §03

---

## C. Authentication, authorization and security

**16. How do you authenticate requests?**
Supabase Auth issues a JWT; our guard asks Supabase who the token belongs to and attaches the user plus a client scoped to that token.
*Example:* `SupabaseJwtGuard` calls `supabase.auth.getUser()` and sets `request.user` and `request.supabase` (`supabase-jwt.guard.ts:22-29`). → §04

**17. Authorization: roles and ownership, what's the difference?**
Roles say what kind of user you are; ownership says whether this specific record is yours. You need both to stop one driver touching another's job.
*Example:* `@Roles('driver')` plus the PIN check that requires `job.driver_id === user.id` and returns the same 403 for "not found" and "not yours" (`driver-pin.service.ts:99-116`). → §04

**18. Tell me about a security vulnerability you fixed.**
Any logged-in user could update their own role to admin because the RLS update policy never checked the new value; we added a `WITH CHECK` forbidding `admin` for non-admins.
*Example:* `20260819094704_prevent_user_roles_self_promotion_to_admin.sql:15-37`; the same bug class on `profiles.verification_status` was closed with a trigger (`20260819120429...:41-61`). → §04

**19. What is audit-log forgery and how did you prevent it?**
Letting the audited write to the log; we removed the user insert grant, kept inserts to the service role, and kept the trigger working with a definer function.
*Example:* `20260819081230_restrict_audit_logs_insert_to_service_role.sql:23-33`. → §04

**20. How do you secure webhooks?**
Verify the provider's signature over the raw body, then deduplicate by event id, then apply only guarded state transitions.
*Example:* Stripe `constructEvent` plus `processed_stripe_events` and `UPDATE ... WHERE status IN (...)` (`stripe-webhook.service.ts:56`, `:73-83`, `:130-142`); Twilio `validateRequest` in a guard (`twilio-signature.guard.ts:28-53`). → §04

**21. How do you authenticate a database trigger calling your API?**
A shared-secret header from Vault, compared in constant time with a generic 401 on mismatch.
*Example:* `InternalTriggerGuard` with `timingSafeEqual` (`internal-trigger.guard.ts:30-52`). → §04

**22. How do you handle secrets?**
Never in git: `.env` is ignored, production loads one Secrets Manager blob before boot, trigger secrets live in Vault, and missing secrets make verification fail closed.
*Example:* `secrets.loader.ts`; migration credentials kept in a separate secret from the API's (`buildspecs/migrate.yml:6-12`); webhook code throws 500 if its signing secret is absent (`stripe-webhook.service.ts:43-50`). → §04

**23. How do you do rate limiting?**
`@nestjs/throttler` per module with env-driven limits, user-keyed on authenticated routes, strict on guessable things, and a database lockout for the public tracking code.
*Example:* PIN check 5/min vs internal send 300/min (`env.validation.ts:231-238`); `TRUST_PROXY` must be a hop count and an unknown IP is rejected (`public-tracking.controller.ts:93-98`). Note the throttler counters are in memory per process. → §04

---

## D. Payments and integrations

**24. How did you design payments?**
Escrow: the poster pays into the platform balance; the driver is paid later by a separate Stripe transfer after delivery and a hold period.
*Example:* `createCheckout` creates a PaymentIntent with key `checkout:${jobId}` and a conditional update (`payments.service.ts:40-112`). → §05

**25. How do you make payment operations idempotent?**
Deterministic idempotency keys outbound, an event-id ledger inbound, and unique-key inserts with `ON CONFLICT DO NOTHING` in the ledger.
*Example:* `payout:${id}` (`payouts.service.ts:335`), `credit_job_earnings` (`20260731102147...:376-405`). → §05

**26. How do payouts work and what happens when a transfer fails?**
Jobs credit a driver balance after the hold period; payouts reserve the balance in a locked SQL function and then call Stripe; failed or pending payouts are retried every five minutes, resending only the transfer.
*Example:* `retryStuckPayouts` retries `pending`/`failed` rows (`payouts.service.ts:254-282`); failure sets `status = 'failed'` with a reason (`:357-375`). → §05

**27. What if the Stripe webhook never arrives?**
Status endpoints can ask Stripe directly and repair the row with a conditional update.
*Example:* `getStatus` retrieves the PaymentIntent and sets `paid` ("webhook-miss fallback") (`payments.service.ts:118-173`). → §05

**28. How do you handle file uploads?**
The API receives the file, validates category, size and type, writes it to private S3, and only then inserts the metadata row; downloads use short-lived presigned URLs.
*Example:* `medias` module: 20 MB cap, 10-file batch, key `category/uploaderId/uuid-name` (`medias.service.ts:127-148`, `s3.service.ts:85`). We accept orphaned objects if the insert fails. → §05

**29. Explain your driver verification design.**
License, vehicle and insurance are reviewed by an admin; a function recomputes the driver's overall status; one active and one pending vehicle are enforced by partial unique indexes; resubmissions mark old documents not current instead of deleting them.
*Example:* `driver_vehicles_one_active`/`_one_pending` (`20260812102830_driver_verification.sql:73-74`), `is_current` (`:133`), `sync_driver_verification_status` (`:230-262`). The `ocr_assisted` value exists but no OCR code does. → §05

**30. How do notifications reach users?**
Database triggers call the API over `pg_net` with a shared secret; the API fans out FCM pushes per device and deletes dead tokens; an in-app inbox table is read through RLS.
*Example:* `handle_job_status_update_notification` (`20260818080208...:39-192`), `sendToToken` deletes on `messaging/registration-token-not-registered` (`notifications.service.ts:236-241`). Trigger calls are fire-and-forget with no retry. → §05

---

## E. Real-time, jobs and scheduling

**31. How does live location tracking work?**
Drivers post their position to one row per driver, a trigger logs a filtered history while a job is active, and clients watch changes through Supabase Realtime with RLS deciding who receives what.
*Example:* `upsert_driver_location` (`20260519115929_driver_locations.sql:106-140`), history filter of 20 s and 30 m (`20260813055140_trigger_coalesce_config_fallback.sql:18-60`), weekly partitions with 12-week retention (`20260805114108...:28-47`). → §05

**32. How do anonymous visitors track a parcel safely?**
They get a Supabase anonymous session, the API tags it with the job id after a valid token or locked-out-protected code, and an RLS policy lets that session read only that job's driver location while the job is picked up.
*Example:* policy `"Driver Locations: Anonymous tracker session"` (`20260728120000...:82-95`); 256-bit token and 8-character code (`20260729170000...:14-40`). → §04, §05

**33. How do you run background jobs?**
Four `@Cron` methods and one `pg_cron` job; an env flag ensures only one process schedules; every job selects whatever is due and is idempotent. There is no queue.
*Example:* `ENABLE_SCHEDULER` (`env.validation.ts:145-153`; `app.module.ts:53`); earnings every 5 minutes, payouts Friday 00:00 (`payouts.service.ts:61`, `:104`). → §05

**34. How does your price suggestion work?**
Base rate plus per-km rate times distance, floored at a minimum and rounded, using an admin-managed versioned rate card; distance comes from Google with a timeout and falls back to a road-factor straight line.
*Example:* `PricingCalculationService.suggest`, `DistanceService` (`api/src/modules/pricing/services/`); the job stores a pricing snapshot (`20260804103822_jobs_pricing_columns.sql`). → §05

---

## F. Delivery, testing and process

**35. Tell me about migrating from edge functions to NestJS.**
Strangler fig: rebuild each function in the API, cut callers over by repointing the database triggers, and keep the old functions deployed as a rollback; the one app-facing function needed a coordinated mobile release.
*Example:* push (`20260816143012`), SMS (`20260817070302`), PIN (`20260818080208`); a later migration silently reverted the SMS repoint and was fixed in a narrow spec 22 found via git history. → §06

**36. How do you plan and review a backend feature?**
Investigate, write a plan with decisions, open questions, test cases and a security checklist, review it, turn it into a spec with a decisions table, approve, then build in small steps and keep a change log.
*Example:* 31 plan/spec pairs under `docs/plans/` and `api/specs/modules/`; plan 3 records "required fixes from first review folded in" (`docs/plans/3-in-app-chat.plan.md:3`). → §06

**37. How do you test?**
Test cases are written first as given/when/then; service specs use hand-built fakes, controller specs boot the real module with real guards and validation using `supertest`, and SQL is checked in a throwaway Postgres and by reading back live state.
*Example:* 988 test cases; `JobsController (e2e)` overrides only `SupabaseService` and `TwilioService` (`jobs.controller.spec.ts:108-137`). Tests are run by the developer, not enforced by the pipeline. → §06

**38. How do you deploy and manage environments?**
Push to `dev` or `main` starts a pipeline that detects changes, runs migrations first and alone, builds changed images in parallel, deploys and waits for ECS to settle; prod only from `main`.
*Example:* `buildspecs/plan.yml:49-66`, `infra/modules/cicd/pipeline.tf`; dev and prod differ only by a listed set of settings (`infra/README.md:32-50`). → §06

**39. How do you keep changes backwards compatible?**
Additive migrations, keep old function signatures, drop only what is verified unused, version the routes and keep response contracts unchanged.
*Example:* `upsert_driver_info` keeps six legacy parameters so the mobile app doesn't break (`20260819120429...:63-75`). → §03, §06

**40. What would you say you're proudest of or would improve?**
Proud of pushing invariants into the database and writing the reasoning down; the honest limits are that tests aren't gated in CI, trigger calls are fire-and-forget and the throttler is in-memory per process.
*Example:* Be ready to explain each trade-off: no queue, no SQL test suite in the repo, and edge functions kept as dormant fallbacks. → §04, §05, §06

---

# 09 — CV stories and bullets

Eight project stories in situation, task, action, result form, then seven CV bullets. Every statement is something the code or documents at commit `778d00f` support. I did not invent metrics; where a number would strengthen a line, there is a `[number]` placeholder for you to fill from your own knowledge (users, volumes, durations).

Before you use any of this: the repository has several contributors, so check that each item describes work you personally did, and rephrase to "contributed to" where it was shared. Counts quoted below are facts about the repo at this commit: 24 feature modules, 135 migrations, 988 test cases, about 65 database functions called from the API, 31 plan and spec pairs.

---

## Part 1 — Project stories

### Story 1 — Migrating serverless edge functions into the NestJS API (strangler fig)
- **Situation:** Push, SMS and delivery-PIN logic lived in Supabase edge functions (Deno) with hardcoded hosts, ad hoc environment checks and no tests, called mostly from database triggers. One trigger host did not resolve and failed silently, and one function called an endpoint that matches no documented Twilio API.
- **Task:** Move that behavior into the tested, validated NestJS API without a big-bang switch and without breaking the mobile app.
- **Action:** Investigated each function and every caller first, then wrote a plan and spec per group (plans 19, 20, 21). Built the modules (`notifications`, `sms`, `driver-pin`) behind a new shared-secret guard with constant-time comparison, throttling and Zod/class-validator DTOs. Cut over by repointing the database triggers with forward-only migrations that read the API host and secret from Vault, leaving the old edge functions deployed as a dormant rollback. Ran the one app-facing endpoint (`check_otp` to `POST /driver-pin/check`) as a coordinated client cutover. When a later migration silently reverted the SMS repoint, traced it with git history and shipped a narrow fix first (spec 22), with tests pinning the unchanged branches.
- **Result:** Three function groups now run through the API (`api/src/modules/notifications`, `sms`, `driver-pin`) with the old functions retained for rollback; triggers call the API over `pg_net` with a Vault-sourced secret; the regression was found and fixed before the next group shipped. [number] environments cut over / [number] users unaffected during cutover.
- Where to point an interviewer: `docs/plans/19-...plan.md`, `api/specs/modules/22-tracking-sms-trigger-regression-fix.spec.md`, `supabase/migrations/20260816143012...`, `20260818072536...`. → §06

### Story 2 — Stripe escrow payments and Connect payouts
- **Situation:** A freight marketplace needs to hold a poster's payment, then pay the driver after delivery, with retries, disputes and driver onboarding, and without double-charging or double-paying.
- **Task:** Design checkout, driver onboarding, earnings and payouts that stay correct under retries, crashes and duplicate events.
- **Action:** Built PaymentIntent checkout with a per-job idempotency key and conditional updates; Stripe Connect Express onboarding with a compensating delete when saving the account id fails; a signed, de-duplicated webhook handler with guarded state transitions; an earnings ledger (immutable `job_earnings` plus a running `driver_balances`) credited by an idempotent SQL function after a hold period; weekly and instant payouts that reserve the balance under a row lock before calling Stripe with an idempotency key; a cron that retries pending and failed payouts; integer-cent fee maths from admin-editable basis-point settings, backed by a `CHECK` that fee plus net equals gross.
- **Result:** A payout model that survives crashes between reservation and transfer, duplicate cron ticks and webhook redeliveries (`api/src/modules/payments/`, `supabase/migrations/20260729160000_scheduled_instant_payouts.sql`), with webhook-miss reconciliation endpoints for payments and Connect status. [number] payouts processed / [number] drivers onboarded.
- → §05

### Story 3 — Security hardening after an audit
- **Situation:** A written security audit of the repo (34 findings) identified privilege escalation, forgeable audit logs, unauthenticated functions, unsigned webhooks and others.
- **Task:** Close the backend findings without breaking existing mobile and admin clients.
- **Action:** Closed the self-promotion-to-admin hole with a `WITH CHECK` on the roles policies; added a trigger to stop users editing their own verification status and avatar link, after testing showed an obvious draft would never fire under PostgREST; added a caller check to a SECURITY DEFINER function; restricted audit-log inserts to the service role while keeping the audit trigger working; put the Twilio callback behind signature verification and trigger-called routes behind a constant-time shared-secret guard; made the public-tracking lockout fail closed and validated `TRUST_PROXY`; added a CORS allow-list setting; triaged a dependency audit (11 advisories) by reachability and patched the one worth patching; revoked access to pg_partman internals after finding them reachable.
- **Result:** The fixes are in forward-only migrations and API guards with tests (for example the `TRUST_PROXY` cases in `api/src/config/env.validation.spec.ts`), and each is written up with risk, fix and principle. Some audit items (for example broad `anon` grants in one pulled migration) are not shown fixed in the repo; do not claim them. [number] findings closed.
- → §04

### Story 4 — Driver verification workflow
- **Situation:** Drivers must prove license, vehicle and insurance before taking jobs, and admins must review them; the earlier design stored loose columns on a driver table.
- **Task:** Design a verifiable, auditable, resubmittable workflow.
- **Action:** Replaced the loose columns with five normalized tables written only through SECURITY DEFINER functions. Enforced one active and one pending vehicle with partial unique indexes; kept rejected submissions by flagging old documents `is_current = false`; wrote an append-only status history; computed the driver's overall status in one function; added a midnight cron that expires documents past their expiry date; uploaded documents through the generic S3 `medias` module with cleanup when the database call fails; left an `ocr_assisted` value in the history enum as a future hook without building OCR.
- **Result:** A manual admin review queue with approve and reject endpoints, one-active-vehicle guaranteed by the database, and a full audit trail (`supabase/migrations/20260812102830_driver_verification.sql`, `api/src/modules/driver-verification/`). [number] drivers verified.
- → §05

### Story 5 — Real-time GPS tracking and public parcel tracking
- **Situation:** Posters, admins and non-registered receivers need to see a driver's live location, and location data is high-volume and sensitive.
- **Task:** Deliver live updates securely and keep history without unbounded growth.
- **Action:** Kept the latest position in one row per driver through an upsert function, with a per-user throttle on updates; logged history only while a job is active and only when 20 seconds or 30 meters have passed, with thresholds in an admin-editable one-row table; partitioned the history weekly with 12-week retention using `pg_partman` and `pg_cron`; published the location, job and chat tables to Supabase Realtime so row-level security controls who receives changes; let receivers track through an anonymous session tagged with the job id, a 256-bit token or protected 8-character code, and a lockout table; added an hourly cron to delete stale anonymous users.
- **Result:** Live tracking without websocket code in the API, bounded history storage, and a public tracking path whose access is enforced by database policy (`api/src/modules/tracking`, `public-tracking`, `supabase/migrations/20260728120000_public_parcel_tracking.sql`). [number] concurrent drivers / [number] tracked deliveries.
- → §04, §05

### Story 6 — In-app chat with moderation
- **Situation:** Posters and their assigned driver needed job-scoped messaging with moderation, and a reassigned driver must not see later messages.
- **Task:** Build chat that is safe by construction and updates live.
- **Action:** Wrote messages through the API into a SECURITY DEFINER function that checks participation and job status, with no direct insert policy on the table; masked profanity with a configurable whitelist while storing the original; created a new thread (and superseded the old) from a trigger when a job is accepted or its driver changes; delivered live messages through Supabase Realtime under row-level security; added retraction within a window, reporting and an admin resolve queue; added a push trigger for new messages.
- **Result:** A chat module with participant-only reads, throttled sends and an admin moderation flow, designed in a plan that went through a first review before the spec (`docs/plans/3-in-app-chat.plan.md`). [number] messages / [number] reports handled.
- → §05, §06

### Story 7 — Price suggestion with versioned rate cards
- **Situation:** Posters needed a suggested price, and prices had to stay explainable after rates changed.
- **Task:** Provide a formula-based suggestion that keeps working if the maps provider fails.
- **Action:** Implemented base plus per-km pricing with a minimum and a rounding step; versioned rate cards in a table where an edit inserts a new row and deactivates the old one inside a function; used Google's distance API with a timeout and a cache, and a road-factor straight-line fallback labeled `fallback`; stored the suggested price, rate-card version, distance and source on the job as a snapshot; converted the stored distance from kilometers to meters in a later migration (a column rename, a drop-and-recreate of the job-creation function, and a renamed field in the suggestion response, planned in spec 18).
- **Result:** An admin-managed pricing service with graceful degradation and historical reproducibility (`api/src/modules/pricing`, `supabase/migrations/20260804103821...`). [number] price suggestions served.
- → §05

### Story 8 — Spec-driven, additive delivery practice
- **Situation:** A fast-moving backend shared a database with a mobile app and an admin panel that ship on different schedules.
- **Task:** Make changes reviewable and non-breaking.
- **Action:** Wrote a plan and a spec for each backend feature (31 pairs) with decisions tables, enumerated test cases and security checklists; kept migrations forward-only and old function signatures intact for the mobile app; built hand-mocked unit tests and controller tests that run through the real guard chain (988 cases); used path-filtered Git hooks and a change-detecting pipeline that applies migrations first and alone.
- **Result:** A documented decision trail, additive schema evolution and a pipeline that deploys only what changed (`docs/plans/`, `api/specs/modules/`, `buildspecs/`). Tests are run by developers, not enforced in the pipeline; do not claim CI test gating. [number] features delivered this way.
- → §06

---

## Part 2 — CV bullets

Pick four to six. Replace `[number]` where you know it; delete the phrase if you don't.

1. Designed and built a NestJS API gateway of 24 feature modules in front of Supabase/PostgreSQL, using JWT guards, role checks, Zod and class-validator validation, and RLS-scoped clients so every request runs as the calling user.
2. Implemented Stripe escrow payments, Connect Express onboarding and a ledger-based driver payout system (idempotency keys, row-locked reservations, webhook de-duplication, retrying cron) for [number] payouts.
3. Led the migration of three serverless edge-function groups into the API using a strangler-fig approach, repointing database triggers via Vault-configured, forward-only migrations while keeping the old functions as rollback.
4. Hardened security after a 34-finding audit: closed privilege escalation and audit-log forgery with RLS `WITH CHECK` policies and restricted grants, added webhook signature and constant-time secret verification, and fixed a rate-limit bypass behind a proxy.
5. Designed a driver license, vehicle and insurance verification workflow with an admin review queue, partial-unique-index invariants, superseded-document history and an expiry cron, handling [number] drivers.
6. Built real-time driver tracking and in-app chat on Supabase Realtime with row-level-security-based access, a filtered, weekly-partitioned location history with 12-week retention, and anonymous public tracking links protected by lockouts.
7. Established a spec-driven, additive delivery workflow (31 plan/spec pairs, 988 test cases, forward-only migrations, change-detecting AWS pipeline) that let the API, admin panel and mobile app ship independently.

Check each bullet for the words "led", "designed" and "built": the repo shows a multi-person team, so use the verb that matches what you personally did.

---

# 10 — Learn next: a short study plan

How this is built: for each area I name the concept you used most in FreightConx, the related ideas worth learning next, and one small practice exercise. Do the exercises in a scratch project or a throwaway local database, never in the FreightConx repo (the shared rules for this guide keep the repo read-only). Each exercise is meant to take 1 to 3 hours.

Suggested pace: one area per week, in the order below. Areas 1 to 4 give the biggest interview payoff because they are what the code relies on most; areas 5 to 8 are where this project made deliberate trade-offs worth understanding properly.

---

## 1. Row-level security and Postgres authorization (used most: §03, §04)
- **Used in FreightConx:** RLS on nearly every table, `WITH CHECK`, SECURITY DEFINER functions, the three Supabase roles.
- **Learn next:** policy testing with `SET ROLE` and `request.jwt.claims`; `FORCE ROW LEVEL SECURITY`; column-level privileges; why a definer function can still be RLS-filtered.
- **Exercise:** In a local Postgres, create `users` and `documents` tables with RLS so a user reads only their own rows. Write an `UPDATE` policy with only `USING`, show that a user can change `owner_id` to someone else, then fix it with `WITH CHECK`. Write down the exact queries that demonstrate before and after.

## 2. Transactions, locking and concurrency (§03, §05)
- **Used in FreightConx:** SQL functions as the unit of atomicity, `FOR UPDATE`, guarded `UPDATE ... WHERE balance >= amount`, partial unique indexes.
- **Learn next:** isolation levels (read committed vs repeatable read vs serializable); deadlocks; `SELECT ... FOR UPDATE SKIP LOCKED`; advisory locks.
- **Exercise:** Create a `balances` table and a `withdraw(amount)` function. Run two `psql` sessions that withdraw at the same time with and without `FOR UPDATE`, and show the overdraw in the unsafe version. Then rewrite it as one guarded `UPDATE` and compare.

## 3. Idempotency and webhooks (§04, §05)
- **Used in FreightConx:** idempotency keys on Stripe calls, an event-id ledger, `ON CONFLICT DO NOTHING`, signature verification on the raw body.
- **Learn next:** the transactional outbox pattern; at-least-once vs exactly-once; replay protection with timestamps; retry with exponential backoff and jitter.
- **Exercise:** Write a tiny Express or Nest endpoint that receives a signed webhook (HMAC-SHA256 over the raw body). Store event ids in a table, post the same event five times with a script, and prove the side effect happens once. Then post an out-of-order "refund before payment" and make the state transition conditional.

## 4. NestJS request pipeline and testing (§02, §06)
- **Used in FreightConx:** guards, pipes, filters, middleware, DI, hand-mocked service tests and `supertest` controller tests with provider overrides.
- **Learn next:** interceptors and RxJS operators; request-scoped providers; `AsyncLocalStorage` for request context; contract testing.
- **Exercise:** Build a small Nest app with a `RolesGuard`, a global whitelist `ValidationPipe` and one controller. Write one unit test with a fake service and one `supertest` test that overrides a provider. Then add a logging interceptor and an exception filter and write a test that proves the filter hides internals.

## 5. Postgres functions, triggers and migrations (§03)
- **Used in FreightConx:** about 90 PL/pgSQL functions, audit and `updated_at` triggers, forward-only replayable migrations.
- **Learn next:** `pgTAP` for SQL tests; event triggers; expand/contract migrations in detail; migration linting and a replay check in CI.
- **Exercise:** In a scratch database write an audit trigger that stores `to_jsonb(OLD)` and `to_jsonb(NEW)`. Write three migration files that each use `IF NOT EXISTS`/`CREATE OR REPLACE`, then drop the database and replay all three to confirm they rebuild it. Write one `pgTAP` test for the trigger.

## 6. Stripe Connect and money correctness (§05)
- **Used in FreightConx:** escrow with PaymentIntents, Connect Express accounts, ledger plus balance, reserve-then-transfer, integer-cent maths.
- **Learn next:** destination charges vs separate charges and transfers; disputes and refunds; double-entry bookkeeping; reconciliation reports; Stripe test clocks.
- **Exercise:** With Stripe test mode, create a PaymentIntent with an idempotency key, call it twice and confirm one object. Create a Connect Express test account and a transfer with an idempotency key. In SQL, model a ledger table and a balance table and write a function that credits once even if called twice.

## 7. Real-time, geospatial data and partitioning (§05)
- **Used in FreightConx:** PostGIS geography, GiST indexes, `ST_DWithin`, Supabase Realtime under RLS, weekly partitions with retention.
- **Learn next:** logical replication and change data capture; WebSockets vs server-sent events; BRIN indexes; time-series databases.
- **Exercise:** In Postgres with PostGIS, create a `locations` table with a GiST index and insert 10,000 random points. Write a "within 5 km" query, compare `EXPLAIN ANALYZE` with and without the index, then range-partition a copy by week and drop an old partition.

## 8. Security basics beyond the framework (§04)
- **Used in FreightConx:** JWT validation, constant-time comparison, rate limiting and lockouts, secrets management, audit logging.
- **Learn next:** the OWASP API Security Top 10 (object-level authorization, mass assignment, rate limits); token rotation; Redis-backed distributed rate limiting; threat modeling.
- **Exercise:** Take any small API you wrote and attack it with the OWASP API Top 10 checklist: write one failing test for object-level access (user A reads user B's record), one for mass assignment (extra `role` field) and one for brute force. Fix each and keep the tests.

## 9. Background work and queues (§05)
- **Used in FreightConx:** `@Cron`, `pg_cron`, "select what's due" idempotent jobs, a single-scheduler flag.
- **Learn next:** job queues (BullMQ, SQS) with retries and dead-letter queues; leader election; distributed locks; backoff.
- **Exercise:** Write a cron-style job that processes "pending" rows and make it idempotent. Run two copies at once and show a duplicate. Then use a queue (BullMQ with Redis or a Postgres `SKIP LOCKED` pattern) so each item is processed once, with a retry count.

## 10. Delivery: CI/CD, environments and infrastructure as code (§06)
- **Used in FreightConx:** path-filtered hooks, a change-detecting pipeline that runs migrations first, immutable image tags, Terraform workspaces.
- **Learn next:** blue/green and canary deployments; rollback automation; running migrations safely in CI; Terraform modules and state.
- **Exercise:** Create a repository with two folders and a CI workflow that runs a job only when its folder changes. Add a "migrations first, then deploy" ordering with a fake migration step, and make the pipeline fail if an applied migration file is edited (compare checksums).

## 11. Architecture decisions and documentation (§06)
- **Used in FreightConx:** plan and spec pairs, decisions tables, change logs, strangler-fig migration.
- **Learn next:** Architecture Decision Records (ADRs); branch by abstraction; feature flags; API versioning strategies.
- **Exercise:** Take one past decision from this guide (for example "server uploads instead of presigned uploads") and write it as a one-page ADR: context, options, decision, consequences, with a date. Then write the opposite decision's consequences to practice arguing both sides.

## 12. Data modeling and workflow design (§03, §05)
- **Used in FreightConx:** enums as state machines, partial unique indexes for "only one active", supersede-not-delete, versioned configuration, snapshots.
- **Learn next:** temporal tables and slowly changing dimensions; event sourcing; soft-delete pitfalls; schema evolution without downtime.
- **Exercise:** Model a "subscription plan with price versions" in SQL: a `plans` table where an edit inserts a new version and deactivates the previous one, a partial unique index guaranteeing one active version, and a `purchases` table that stores a snapshot of the price at purchase time. Show that changing the price does not alter an old purchase.

---

## The 30-minute weekly habit

Each week, pick one interview card from section 08, answer it aloud without notes, then open the example it cites and check you remembered it correctly. Once a month, pick a story from section 09 and tell it in two minutes; if you cannot fill a `[number]` placeholder, work out where to find that figure.

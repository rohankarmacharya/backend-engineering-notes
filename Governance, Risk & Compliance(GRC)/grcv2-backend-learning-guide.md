# GRC V2 Backend Learning Guide

A personal learning guide to the backend of **RippleBytes GRC V2** (a multi-tenant governance, risk and compliance platform), written to teach me every method, pattern, strategy and term the code uses, and how to explain it in an interview.

| | |
|---|---|
| Repository | `/home/rohankarmacharya/Documents/grcv2` (backend in `apps/api/`) |
| Branch and commit read | `grc/learning-guide` (checked out from `dev`; the repo's default branch is `main`), commit `ffc0249` (2026-09-21, "Merge pull request #198 from RippleBytes/fix/aarati/vaptUiIssue") |
| Guide written | 2026-12-14 |
| Scope | Backend only: API code, database, authentication and authorisation, integrations, background jobs, configuration, logging, tests and delivery. Frontend and infrastructure appear only where they explain a backend decision. |
| Method | Read only; nothing in the repo was changed. Every "How GRC V2 uses it" claim was checked against the code; reasons that are not written down are marked "(inferred)". |

## How to use this guide

1. **Learn:** read the section for the area (02 to 06). Each begins with one worked example from the real code (a request, a table and policy, a login, an assessment lifecycle, a report job), then lists concepts in the same five-part shape: In plain English, How GRC V2 uses it (with file and line), Why it was chosen (and the trade-off), Interview answer, Related terms to learn next.
2. **Look up:** use the glossary (07) for any term, including alternative names.
3. **Practise:** say the interview cards (08) out loud; use the CV stories and bullets (09) when preparing a CV, replacing every `[number]` with a real figure.
4. **Plan:** follow the study plan (10) with its small exercises; the weekly habit is 30 minutes.
5. **Compare:** read section 11 to place GRC V2 next to FreightConx and SBR Success.
6. **Keep honest:** file and line pointers were checked at the commit above. When the code and the docs or specs disagree, this guide follows the code and says so.

Spelling note: prose uses British spellings (authorisation, behaviour); code names, library names and quoted text keep their own spelling (`Authorization`, `sanitize-html`, `organization`).

## Facts worth remembering about the system

- Stack: NestJS 11, Prisma 7 on PostgreSQL 16, Redis (queues, rate limits, OAuth state), Bull, JWT with Passport, bcrypt, TOTP, AES-256-GCM, Stripe, Gemini, S3 or local storage, Docker, GitHub Actions, HashiCorp Vault.
- 42 database models; row-level security on 40 tables; 25 Prisma migrations and 8 hand-written RLS SQL files.
- 12 roles in a hierarchy; tenancy: Platform, Tenant, Organization, Department, User.
- 5 Bull queues (3 with processors); 6 report generators; 9 assessment statuses.
- About 900 unit test cases (57 spec files) and 66 end-to-end tests (11 files).

## Table of contents
- **[02 — How the GRC V2 API is built and how a request travels](#02--how-the-grc-v2-api-is-built-and-how-a-request-travels)**
  - [Module](#module-also-called-nestjs-module-feature-module)
  - [Global module](#global-module-also-called-global-shared-module)
  - [Dynamic module / async configuration](#dynamic-module--async-configuration-also-called-forrootasync-usefactory-inject-configservice)
  - [Controller](#controller-also-called-route-handler-endpoint-class)
  - [Service / Provider](#service--provider-also-called-injectable-business-logic-class)
  - [Dependency injection](#dependency-injection-also-called-di-inversion-of-control-constructor-injection)
  - [Custom provider token and factory provider](#custom-provider-token-and-factory-provider-also-called-injection-token-usefactory-strategy-by-config)
  - [Layering: controller → service → data](#layering-controller--service--data-also-called-layered-architecture-separation-of-concerns)
  - [Bootstrap and fail-fast startup checks](#bootstrap-and-fail-fast-startup-checks-also-called-maints-app-startup-fail-fast)
  - [Global prefix and URI versioning](#global-prefix-and-uri-versioning-also-called-api-versioning-route-prefix)
  - [DTO](#dto-also-called-data-transfer-object-requestresponse-shape)
  - [Validation pipe](#validation-pipe-also-called-validationpipe-whitelist-input-validation)
  - [Custom validation decorators and transforms](#custom-validation-decorators-and-transforms-also-called-class-transformer-transform-custom-class-validator-rule)
  - [Mapped types (PartialType)](#mapped-types-partialtype-also-called-update-dto-from-create-dto)
  - [Built-in pipes (ParseUUIDPipe)](#built-in-pipes-parseuuidpipe-also-called-parameter-pipe)
  - [Guard](#guard-also-called-canactivate-route-protection-authguard)
  - [Custom decorators and metadata](#custom-decorators-and-metadata-also-called-setmetadata-reflector-param-decorator)
  - [Interceptor](#interceptor-also-called-nestjs-interceptor-response-mapper)
  - [Response envelope](#response-envelope-also-called-standard-response-shape--success-data-meta-)
  - [Middleware](#middleware-also-called-express-middleware-request-pipeline-step)
  - [AsyncLocalStorage (request context)](#asynclocalstorage-request-context-also-called-als-per-request-context-continuation-local-storage)
  - [Exception filter and error mapping](#exception-filter-and-error-mapping-also-called-global-exception-filter-error-envelope)
  - [Configuration with ConfigService](#configuration-with-configservice-also-called-environment-variables-env-config-twelve-factor-config)
  - [Rate limiting (throttling)](#rate-limiting-throttling-also-called-throttlerguard-throttle-redis-backed-limits)
  - [CORS](#cors-also-called-cross-origin-resource-sharing-origin-allowlist)
  - [Swagger / OpenAPI](#swagger--openapi-also-called-api-docs-apitags-apioperation)
  - [Logger and log levels](#logger-and-log-levels-also-called-nest-logger-consolelogger-structured-json-logs)
  - [Lifecycle hooks](#lifecycle-hooks-also-called-onmoduleinit-onmoduledestroy)
  - [Pagination and sort whitelist](#pagination-and-sort-whitelist-also-called-skiptake-paginationdto-sortablefields)
  - [Count + list in one transaction](#count--list-in-one-transaction-also-called-paginated-query-prisma-transaction-array)
  - [Batch id resolution](#batch-id-resolution-also-called-avoiding-n1-resolveidmap-manual-join)
  - [Role-scoped query pattern](#role-scoped-query-pattern-also-called-tenant-wide-vs-org-scoped-lists-resolveorgscope)
  - [Fire-and-forget side effects](#fire-and-forget-side-effects-also-called-setimmediate-non-blocking-logging)
  - [Raw body for webhooks](#raw-body-for-webhooks-also-called-rawbody-signature-verification-input)
  - [Health check endpoint](#health-check-endpoint-also-called-livenessreadiness-probe)
  - [Testing with dependency injection](#testing-with-dependency-injection-also-called-testcreatetestingmodule-mocking-providers)
- **[03 — The database: Prisma, PostgreSQL schema, migrations, RLS and tenant context](#03--the-database-prisma-postgresql-schema-migrations-rls-and-tenant-context)**
  - [Shared-schema multi-tenancy](#shared-schema-multi-tenancy-also-called-tenant-column-multi-tenant-saas-pool-model)
  - [Tenant, organization and global rows](#tenant-organization-and-global-rows-also-called-tenantid--organizationid-nullable-tenantid-global-data)
  - [Defence in depth for tenant data](#defence-in-depth-for-tenant-data-also-called-app-layer-filter--rls-belt-and-braces)
  - [Row-level security and policies](#row-level-security-and-policies-also-called-rls-create-policy-using-with-check)
  - [Session variables: set_config and current_setting](#session-variables-set_config-and-current_setting-also-called-guc-custom-settings-apptenant_id)
  - [Platform-bypass policy](#platform-bypass-policy-also-called-empty-string-bypass-cross-tenant-clause)
  - [Organization-scope policy](#organization-scope-policy-also-called-two-variable-rls-org-scoped-rls)
  - [Split read/write policies for global rows](#split-readwrite-policies-for-global-rows-also-called-for-select-vs-for-all-with-check)
  - [ENABLE vs FORCE row level security](#enable-vs-force-row-level-security-also-called-table-owner-bypass)
  - [Least-privilege database roles](#least-privilege-database-roles-also-called-app-role-vs-migration-role-grc_app)
  - [Failing closed](#failing-closed-also-called-default-deny-empty-context-sees-nothing)
  - [Prisma and the driver adapter](#prisma-and-the-driver-adapter-also-called-prisma-client-prismapg-adapter-connection-pool)
  - [TenantAwarePool](#tenantawarepool-also-called-pool-subclass-per-connection-setup-the-connection-pool-lottery)
  - [Transaction-scoped tenant context](#transaction-scoped-tenant-context-also-called-withtenantcontext-withtenant-set_config-is_local--true)
  - [Two Prisma clients](#two-prisma-clients-also-called-elevated-client-auth-prisma-service-override)
  - [Prisma schema](#prisma-schema-also-called-schemaprisma-model-code-first-vs-schema-first)
  - [Schema conventions](#schema-conventions-also-called-uuid-keys-camelcase-columns-map-native-types)
  - [Enums](#enums-also-called-postgres-enum-type-prisma-enum)
  - [Relations and foreign keys](#relations-and-foreign-keys-also-called-relation-referential-actions-restrict)
  - [Indexes and unique constraints](#indexes-and-unique-constraints-also-called-index-composite-unique-constraints-as-concurrency-control)
  - [Partial unique index](#partial-unique-index-also-called-unique-where-deletedat-is-null-raw-sql-in-a-migration)
  - [Soft delete](#soft-delete-also-called-deletedat-logical-delete)
  - [Hard deletes and retention jobs](#hard-deletes-and-retention-jobs-also-called-deletemany-retention-policy)
  - [History and append-only tables](#history-and-append-only-tables-also-called-audit-trail-table-history-table-versioned-rows)
  - [JSON columns and arrays](#json-columns-and-arrays-also-called-json-jsonb-postgres-arrays-denormalized-data)
  - [Encrypted columns](#encrypted-columns-also-called-field-level-encryption-ciphertext-in-text-columns)
  - [Self-referencing relation and version chain](#self-referencing-relation-and-version-chain-also-called-parent-pointer-re-assessment-chain)
  - [Prisma query patterns](#prisma-query-patterns-also-called-findmany-select-include-_count-groupby)
  - [Transactions](#transactions-also-called-transaction-array-interactive-transaction-atomicity)
  - [Raw SQL with Prisma](#raw-sql-with-prisma-also-called-queryraw-prismasql-parameterized-queries)
  - [Recursive query and DISTINCT ON](#recursive-query-and-distinct-on-also-called-with-recursive-cte-latest-row-per-group)
  - [Prisma Migrate](#prisma-migrate-also-called-migrations-migrate-dev-migrate-deploy-migration-lock)
  - [Hand-written RLS migrations](#hand-written-rls-migrations-also-called-sql-migration-files-idempotent-policy-scripts)
  - [Idempotent migrations and schema drift](#idempotent-migrations-and-schema-drift-also-called-if-not-exists-drift-repair)
  - [Data migration with window functions](#data-migration-with-window-functions-also-called-dedupe-row_number-over-partition-by)
  - [Seed script](#seed-script-also-called-prisma-db-seed-upsert-idempotent-seed)
  - [Backfill script](#backfill-script-also-called-one-off-data-fix-dry-run-by-default)
  - [Database initialization script and extensions](#database-initialization-script-and-extensions-also-called-initsql-pgcrypto-uuid-ossp-pg_trgm)
  - [Migration run in delivery](#migration-run-in-delivery-also-called-migrator-job-compose-profile)
- **[04 — Authentication, authorisation and security](#04--authentication-authorisation-and-security)**
  - [Authentication vs authorisation](#authentication-vs-authorisation-also-called-authn--authz-identity-vs-permission)
  - [JWT access token](#jwt-access-token-also-called-bearer-token-jwt-passport-jwt-strategy)
  - [Re-checking the user on every request](#re-checking-the-user-on-every-request-also-called-stateful-validation-of-a-stateless-token)
  - [Refresh token](#refresh-token-also-called-opaque-token-rotation-refresh-token-reuse-detection)
  - [Hashing tokens with SHA-256](#hashing-tokens-with-sha-256-also-called-one-way-hash-token-at-rest-protection)
  - [Password hashing with bcrypt](#password-hashing-with-bcrypt-also-called-adaptive-hash-cost-factor-password-policy)
  - [Account lockout](#account-lockout-also-called-failed-login-counter-brute-force-protection)
  - [Rate limiting for security](#rate-limiting-for-security-also-called-throttle-per-route-limits-composite-tracker)
  - [Two-factor authentication (TOTP)](#two-factor-authentication-totp-also-called-2fa-mfa-authenticator-app-challenge-token)
  - [Single-use email tokens](#single-use-email-tokens-also-called-invite-verify-reset-tokens-one-time-link)
  - [Preventing user enumeration](#preventing-user-enumeration-also-called-generic-errors-no-existence-oracle)
  - [Session invalidation on security changes](#session-invalidation-on-security-changes-also-called-revoke-all-sessions-logout-everywhere)
  - [Public routes and optional auth](#public-routes-and-optional-auth-also-called-public-allow-anonymous)
  - [Tenant subdomain, end to end](#tenant-subdomain-end-to-end-also-called-vairavgetgrccom-wildcard-subdomain-white-label-url)
  - [Tenant resolution from the host](#tenant-resolution-from-the-host-also-called-subdomain-tenant-x-tenant-host-custom-domain)
  - [Tenant-bound links](#tenant-bound-links-also-called-invite-link-tied-to-a-tenant-domain)
  - [Role-based access control and role hierarchy](#role-based-access-control-and-role-hierarchy-also-called-rbac-roles-rolelevel)
  - [Exact roles](#exact-roles-also-called-exactroles-non-hierarchical-allowlist)
  - [Privilege-escalation checks](#privilege-escalation-checks-also-called-actor-vs-target-role-check-cannot-assign-higher-role)
  - [Object-level authorisation and IDOR defence](#object-level-authorisation-and-idor-defence-also-called-bola-insecure-direct-object-reference-tenant--org-scoped-lookup)
  - [Non-leaking not-found](#non-leaking-not-found-also-called-404-instead-of-403-no-existence-oracle)
  - [Platform authority](#platform-authority-also-called-cross-tenant-super_admin-platform-bypass-in-code)
  - [Security testing of isolation](#security-testing-of-isolation-also-called-negative-tests-idor-tests-positive-controls)
  - [Field encryption with AES-256-GCM](#field-encryption-with-aes-256-gcm-also-called-authenticated-encryption-application-level-encryption)
  - [Legacy plaintext pass-through](#legacy-plaintext-pass-through-also-called-decryptifpresent-gradual-migration-to-encryption)
  - [Encrypting files](#encrypting-files-also-called-buffer-encryption-decrypt-on-download)
  - [HMAC-signed download URLs](#hmac-signed-download-urls-also-called-signed-url-presigned-url-timingsafeequal)
  - [Path traversal check](#path-traversal-check-also-called-directory-traversal-dot-dot-segments)
  - [Secrets and keys from environment](#secrets-and-keys-from-environment-also-called-config-secrets-key-separation)
  - [Whitelist validation and mass assignment](#whitelist-validation-and-mass-assignment-also-called-forbidnonwhitelisted-over-posting)
  - [HTML stripping at the input boundary](#html-stripping-at-the-input-boundary-also-called-sanitisation-stored-xss-defence)
  - [Escaping output in emails](#escaping-output-in-emails-also-called-html-escaping-context-aware-output-encoding)
  - [CSV formula injection](#csv-formula-injection-also-called-spreadsheet-injection-formula-neutralisation)
  - [SQL injection safety](#sql-injection-safety-also-called-parameterised-queries-sort-whitelist)
  - [Redacting sensitive fields](#redacting-sensitive-fields-also-called-log-redaction-audit-sanitising)
  - [Security work as specs](#security-work-as-specs-also-called-investigate-verify-fix-record)
- **[05 — Domain features and workflows](#05--domain-features-and-workflows)**
  - [Status constants and allowed-source sets](#status-constants-and-allowed-source-sets-also-called-state-machine-table-domain-constants)
  - [State machine (assessment lifecycle)](#state-machine-assessment-lifecycle-also-called-workflow-status-flow-guarded-transitions)
  - [Transition guards and HTTP status choice](#transition-guards-and-http-status-choice-also-called-400-vs-422-vs-409-business-rule-errors)
  - [Who may trigger which step](#who-may-trigger-which-step-also-called-role-per-transition-separation-of-duties)
  - [Task state machine](#task-state-machine-also-called-transition-map-assignee-only-rule)
  - [Pre-seeding rows](#pre-seeding-rows-also-called-materialising-answers-createmany-from-a-template)
  - [Answer locking](#answer-locking-also-called-islocked-freeze-on-submit-selective-unlock)
  - [Submission gates](#submission-gates-also-called-required-answers-evidence-required-pre-conditions)
  - [Completion percentage vs compliance score](#completion-percentage-vs-compliance-score-also-called-two-scores-single-source-of-truth)
  - [Compliance scoring and verdict](#compliance-scoring-and-verdict-also-called-domain-score-risk-band-verdict-rules)
  - [Traffic-light thresholds](#traffic-light-thresholds-also-called-score-bands-rag-status)
  - [Auditor panel rules](#auditor-panel-rules-also-called-conditional-required-fields-cross-field-validation)
  - [Derived records](#derived-records-also-called-auto-created-finding-auto-created-task-system-generated-rows)
  - [Single source of truth for linked values](#single-source-of-truth-for-linked-values-also-called-synced-field-blocked-edit)
  - [Human-readable sequential codes](#human-readable-sequential-codes-also-called-f-01-risk-0001-per-scope-counters)
  - [Findings and remediation items](#findings-and-remediation-items-also-called-parent-child-completion-rollup-auto-verify)
  - [Keeping a report in sync](#keeping-a-report-in-sync-also-called-derived-data-refresh-best-effort-recalculation)
  - [Report lifecycle and finalisation](#report-lifecycle-and-finalisation-also-called-draft-vs-final-immutable-snapshot)
  - [Re-assessment chain](#re-assessment-chain-also-called-follow-up-assessment-carry-forward)
  - [Task assignment and its history](#task-assignment-and-its-history-also-called-reassignment-rules-audit-trail-of-ownership)
  - [Duplicate-work guard](#duplicate-work-guard-also-called-one-active-task-per-question-conditional-uniqueness-in-code)
  - [Risk register](#risk-register-also-called-inherent-vs-residual-risk-treatment-workflow-state)
  - [Computed fields](#computed-fields-also-called-derived-columns-rating-from-likelihood--impact-shared-function)
  - [Risk history snapshots](#risk-history-snapshots-also-called-beforeafter-state-change-type-labels)
  - [Heatmap aggregation](#heatmap-aggregation-also-called-in-memory-group-by-bucketed-counts)
  - [Evidence types and upload rules](#evidence-types-and-upload-rules-also-called-file-category-limits-mime-allowlist-storage-key)
  - [Evidence expiry job](#evidence-expiry-job-also-called-scheduled-state-flip-valid-until)
  - [GLOBAL vs PRIVATE frameworks](#global-vs-private-frameworks-also-called-shared-catalogue-vs-tenant-owned-content)
  - [Framework tree and tree-walk](#framework-tree-and-tree-walk-also-called-domain--control--question-duplicate-export)
  - [Question types and evidence-required defaults](#question-types-and-evidence-required-defaults-also-called-typed-questions-per-type-defaults)
  - [Pairwise control mapping](#pairwise-control-mapping-also-called-edge-table-upsert)
  - [Mapping Set (hub model)](#mapping-set-hub-model-also-called-canonical-group-star-model-instead-of-a-mesh)
  - [App-checked and database-checked rules](#app-checked-and-database-checked-rules-also-called-pre-check-for-friendly-errors-constraint-as-backstop)
  - [Evidence reuse](#evidence-reuse-also-called-cross-framework-evidence-link-eligibility-re-check)
  - [Bulk operation with per-item results](#bulk-operation-with-per-item-results-also-called-partial-success-batch)
  - [Coverage and the cross-framework dashboard](#coverage-and-the-cross-framework-dashboard-also-called-mapped-vs-reusable-batched-aggregation)
  - [Policy versioning by approval](#policy-versioning-by-approval-also-called-immutable-versions-container--document)
  - [Version chain by root id](#version-chain-by-root-id-also-called-parentid--version-number-re-upload)
  - [Quota enforcement](#quota-enforcement-also-called-plan-limits-subscription-check-fail-open)
  - [Side effects after the write](#side-effects-after-the-write-also-called-post-commit-notifications-email-activity-audit)
  - [Per-tenant scheduled scans](#per-tenant-scheduled-scans-also-called-cron-job-over-all-tenants)
  - [Comments with severity and visibility](#comments-with-severity-and-visibility-also-called-feedback-comments-internal-flag)
  - [Domain constants and shared enums](#domain-constants-and-shared-enums-also-called-one-place-for-a-rule-grcshared)
- **[06 — Integrations, background work, observability, testing and delivery](#06--integrations-background-work-observability-testing-and-delivery)**
  - [Job queue (Bull on Redis)](#job-queue-bull-on-redis-also-called-message-queue-task-queue-background-jobs)
  - [Producer and processor](#producer-and-processor-also-called-queueadd-processor-process-consumer)
  - [Job payload design](#job-payload-design-also-called-ids-not-objects-snapshot-in-the-job)
  - [Retry with backoff and final-failure handler](#retry-with-backoff-and-final-failure-handler-also-called-attempts-exponential-backoff-onqueuefailed)
  - [Job state as a database row](#job-state-as-a-database-row-also-called-status-column-polling-friendly-jobs)
  - [Worker transaction and tenant context](#worker-transaction-and-tenant-context-also-called-all-or-nothing-job-body)
  - [Double-trigger guard and stale-job healing](#double-trigger-guard-and-stale-job-healing-also-called-already-running-check-timeout-based-auto-reset)
  - [Same image as API and worker](#same-image-as-api-and-worker-also-called-worker-container-scaling-background-processes)
  - [Scheduled jobs](#scheduled-jobs-also-called-cron-schedulemodule-nestjsschedule)
  - [Retention jobs](#retention-jobs-also-called-archive-then-delete-log-expiry)
  - [External services behind interfaces](#external-services-behind-interfaces-also-called-provider-pattern-adapter)
  - [Storage providers](#storage-providers-also-called-local-disk-vs-s3-lazy-client-server-side-encryption)
  - [Email sending](#email-sending-also-called-smtp-nodemailer-templates-white-label-sender)
  - [AI provider layer](#ai-provider-layer-also-called-iaiprovider-structured-output-llm-abstraction)
  - [Document normalizer](#document-normalizer-also-called-input-adapter-docx-to-text-pass-through-for-pdf)
  - [AI token usage ledger](#ai-token-usage-ledger-also-called-usage-metering-append-only-polymorphic-reference)
  - [OAuth 2.0 authorisation code flow](#oauth-20-authorisation-code-flow-also-called-github-connect-state-parameter-token-exchange)
  - [Integration checks as strategies](#integration-checks-as-strategies-also-called-igithubcheck-orchestrator-passfail-recovery)
  - [Calling external HTTP APIs safely](#calling-external-http-apis-safely-also-called-timeouts-rate-limit-headers-pagination-caps)
  - [Stripe checkout and webhooks](#stripe-checkout-and-webhooks-also-called-signature-verified-webhook-subscription-state-sync)
  - [Redis uses](#redis-uses-also-called-cache-store-ttl-keys-shared-state)
  - [Report generation strategies](#report-generation-strategies-also-called-generators-per-type-pdf-and-xlsx)
  - [Three record streams](#three-record-streams-also-called-activity-log-audit-log-notifications)
  - [Log retention settings](#log-retention-settings-also-called-env-driven-retention)
  - [Recurring notifications](#recurring-notifications-also-called-upsert-instead-of-duplicate)
  - [Job logging conventions](#job-logging-conventions-also-called-structured-context-in-worker-logs)
  - [Unit tests with mocked providers](#unit-tests-with-mocked-providers-also-called-jest-mocks-test-doubles)
  - [E2E tests on real infrastructure](#e2e-tests-on-real-infrastructure-also-called-supertest-global-setup-fixtures)
  - [Test configuration isolation](#test-configuration-isolation-also-called-setupfiles-dedicated-database-and-redis-db)
  - [Multi-stage Docker build](#multi-stage-docker-build-also-called-deps-builder-runner-non-root-image)
  - [Compose stacks and profiles](#compose-stacks-and-profiles-also-called-infra-vs-app-external-network-migrator-profile)
  - [Path-filtered CI build](#path-filtered-ci-build-also-called-changed-paths-image-tags-per-environment)
  - [Deploy pipeline](#deploy-pipeline-also-called-vault-rendered-env-ssh-rollout-concurrency-group)
  - [Migrate before restart and the deploy gate](#migrate-before-restart-and-the-deploy-gate-also-called-pre-step-migration-crash-loop-detection-rollback-hint)
  - [Environments and configuration](#environments-and-configuration-also-called-dev-vs-prod-env-driven-behaviour)
  - [Database roles as deployed](#database-roles-as-deployed-also-called-what-the-pipeline-renders-vs-what-the-design-says)
  - [Backward-compatible rollouts](#backward-compatible-rollouts-also-called-additive-changes-tolerant-readers)
  - [Spec-driven workflow](#spec-driven-workflow-also-called-spec-before-code-status-lifecycle)
  - [Lessons from V1 (Go/MongoDB) to V2 (PostgreSQL)](#lessons-from-v1-gomongodb-to-v2-postgresql-also-called-rewrite-lessons-document-model-vs-relational-model)
- **[07 — Glossary](#07--glossary)**
- **[08 — Interview cards](#08--interview-cards)**
  - [A. API design and NestJS](#a-api-design-and-nestjs)
  - [B. Database and PostgreSQL](#b-database-and-postgresql)
  - [C. Authentication, authorization and security](#c-authentication-authorization-and-security)
  - [D. Domain and workflows](#d-domain-and-workflows)
  - [E. Jobs and integrations](#e-jobs-and-integrations)
  - [F. Testing, delivery and process](#f-testing-delivery-and-process)
  - [Quick self-test](#quick-self-test)
- **[09 — CV stories and bullets](#09--cv-stories-and-bullets)**
  - [Part 1 — Project stories](#part-1--project-stories)
  - [Part 2 — CV bullets](#part-2--cv-bullets)
  - [Part 3 — Interview follow-ups for each story](#part-3--interview-follow-ups-for-each-story)
- **[10 — Learn next: a short study plan](#10--learn-next-a-short-study-plan)**
  - [1. Row-level security and transaction-scoped context (§03, §04)](#1-row-level-security-and-transaction-scoped-context-03-04)
  - [2. Transactions, isolation and concurrency (§03, §05)](#2-transactions-isolation-and-concurrency-03-05)
  - [3. Constraints and indexes as the source of truth (§03, §05)](#3-constraints-and-indexes-as-the-source-of-truth-03-05)
  - [4. The NestJS request pipeline and dependency injection (§02)](#4-the-nestjs-request-pipeline-and-dependency-injection-02)
  - [5. JWT sessions, refresh rotation and password storage (§04)](#5-jwt-sessions-refresh-rotation-and-password-storage-04)
  - [6. Authorization design: roles, object-level checks, escalation (§04)](#6-authorization-design-roles-object-level-checks-escalation-04)
  - [7. Encryption, hashing and signing (§04)](#7-encryption-hashing-and-signing-04)
  - [8. State machines and workflow rules (§05)](#8-state-machines-and-workflow-rules-05)
  - [9. Queues, retries and idempotency (§06)](#9-queues-retries-and-idempotency-06)
  - [10. Integrations done safely (§06)](#10-integrations-done-safely-06)
  - [11. Testing strategy: unit, e2e and security tests (§04, §06)](#11-testing-strategy-unit-e2e-and-security-tests-04-06)
  - [12. Delivery: containers, CI/CD and safe rollouts (§06)](#12-delivery-containers-cicd-and-safe-rollouts-06)
  - [The 30-minute weekly habit](#the-30-minute-weekly-habit)
  - [A suggested 12-week order](#a-suggested-12-week-order)
- **[11 — Across my projects: FreightConx, SBR Success and GRC V2](#11--across-my-projects-freightconx-sbr-success-and-grc-v2)**
  - [The three projects in one line each](#the-three-projects-in-one-line-each)
  - [Concepts shared across the projects](#concepts-shared-across-the-projects)
  - [Concepts new in GRC V2](#concepts-new-in-grc-v2)
  - [What moving from MongoDB (V1) to PostgreSQL (V2) means, in plain words](#what-moving-from-mongodb-v1-to-postgresql-v2-means-in-plain-words)
  - [My backend range, across the three projects](#my-backend-range-across-the-three-projects)

---

# 02 — How the GRC V2 API is built and how a request travels

Source read: `/home/rohankarmacharya/Documents/grcv2`, branch `grc/learning-guide` (from `dev`), commit `ffc0249`. Backend folder: `apps/api/`. All paths below are relative to the repo root. Line numbers were checked against that commit.

What this section covers: the NestJS shell of the API. That is how the app starts, how code is split into modules, controllers and services, how dependencies are handed around, and what every request passes through on its way in and out. The database side (RLS, `set_config`, Prisma clients) is only mentioned where the request flow touches it; the full story is section 03. Auth details are section 04.

---

# Part 1 — One request, start to finish: `GET /api/v1/assessments?status=DRAFT&page=1`

Imagine an ORG_MANAGER logged in on the website. The browser calls the list-assessments endpoint with a JWT in the `Authorization` header. This is exactly what happens, in order. Every step points at the real code.

**0. The app was built at startup.** Before any request, `main.ts` created the Nest app, set the prefix `api/v1`, turned on CORS, installed a global `ValidationPipe`, a global exception filter and a global response interceptor (`apps/api/src/main.ts:83-118`). `AppModule` listed all modules and two global providers, a rate-limit guard and the tenant-context interceptor (`apps/api/src/app.module.ts:97-103`).

**1. CORS.** The browser's origin is checked by the function at `main.ts:16` (`isAllowedOrigin`). Allowed origins get the right response headers (`enableCors` at `main.ts:94`).

**2. Middleware: give the request an ID.** `RequestContextMiddleware.use()` runs for every route (`app.module.ts:111`). It reads an incoming `X-Request-ID` or makes a UUID, writes it on the response, and opens an `AsyncLocalStorage` scope holding `{ requestId }` (`apps/api/src/common/middleware/request-context.middleware.ts:18-22`). From now on any code in this request can ask "what is my request ID?" without it being passed around.

**3. Global guard: rate limit.** `ThrottlerGuard` (registered as `APP_GUARD`, `app.module.ts:103`) counts requests per client. The default is 100 per 60 seconds, stored in Redis (`app.module.ts:50-51`).

**4. Controller guards: who are you, and may you?** `AssessmentsController` has `@UseGuards(JwtAuthGuard, RolesGuard)` on the class (`apps/api/src/modules/assessments/assessments.controller.ts:40`).
- `JwtAuthGuard` is a Passport guard. It checks the bearer token and calls `JwtStrategy.validate()`, which loads the user from the database and rejects suspended users or suspended tenants (`apps/api/src/modules/auth/strategies/jwt.strategy.ts:28-60`). On success Passport puts the result on `request.user`.
- `RolesGuard` reads the `@Roles('ORG_VIEWER')` metadata on the `findAll` handler (`assessments.controller.ts:60-61`) and compares role levels: the user's level must be at least the lowest listed role's level (`apps/api/src/common/guards/roles.guard.ts:28-38`). ORG_MANAGER (30) passes ORG_VIEWER (10).

**5. Interceptors (before the handler).**
- `TenantContextInterceptor` takes `tenantId`, `organizationId` and `userId` from `request.user` and merges them into the same ALS scope (`apps/api/src/common/interceptors/tenant-context.interceptor.ts:36-55`). Platform roles (SUPER_ADMIN, PLATFORM_SUPPORT, BILLING_ADMIN) are skipped (:24, :36).
- `ResponseInterceptor` sets the `X-Request-ID` header again and prepares to wrap the result (`apps/api/src/common/interceptors/response.interceptor.ts:22-37`).

**6. Pipes: turn the query string into a validated object.** The global `ValidationPipe` converts `?status=DRAFT&page=1` into a `QueryAssessmentsDto` instance (`apps/api/src/modules/assessments/dto/assessment.dto.ts:80`). `page` becomes the number 1, `status` goes through the `@MultiSelect()` transform into `['DRAFT']` and is checked against the enum. Unknown query keys are rejected (`main.ts:107-114`).

**7. Controller: translate HTTP into a service call.**

```ts
// assessments.controller.ts:60-69
@Get()
@Roles('ORG_VIEWER')
findAll(@Query() query: QueryAssessmentsDto, @CurrentUser() user: JwtUser) {
  const isTenantRole = isTenantWideRole(user.role);
  return this.assessmentsService.findAll(
    user.tenantId, isTenantRole ? undefined : user.organizationId, query);
}
```

The controller does not know any business rule. It decides one thing: ORG roles are pinned to their own organization, TENANT/platform roles are not.

**8. Service: build the query.** `AssessmentsService.findAll` (`apps/api/src/modules/assessments/assessments.service.ts:170-232`) builds a `where` with `tenantId`, the organization filter, `deletedAt: null`, and the optional status/framework/search filters. Then it runs `count` and `findMany` together in one `$transaction([...])` (:195). It resolves "assigned to" user IDs to names with one extra query (`resolveIdMap`, :211-219) instead of one query per row.

**9. Database access.** Every Prisma query goes through `PrismaService`, whose connection pool sets `app.tenant_id` and `app.organization_id` on the pooled connection just before use (`apps/api/src/providers/prisma/prisma.service.ts:14-88`). PostgreSQL row-level security then filters rows again, even if the `where` were wrong. (That is section 03.)

**10. Back out: the response.** The service returns `{ success: true, data, meta: { total, page, pageSize, totalPages } }` (:221-230). The `ResponseInterceptor` sees that `success` is already in the object and just adds `requestId` into `meta` (`response.interceptor.ts:32-33`). If the handler had returned a plain object or array it would wrap it as `{ success: true, data, meta: { requestId } }` (:35).

**11. If anything throws.** A bad UUID, a `ForbiddenException`, or a Prisma error goes to `GlobalExceptionFilter`, which turns it into `{ success: false, error: { code, message }, meta: { requestId } }` with a sensible HTTP status (`apps/api/src/common/filters/global-exception.filter.ts:17-111`).

The same picture as a list:

```
Browser
  → CORS (main.ts:94)
  → RequestContextMiddleware (requestId into AsyncLocalStorage)
  → ThrottlerGuard (global, Redis counters)
  → JwtAuthGuard → JwtStrategy.validate → request.user
  → RolesGuard (@Roles level check)
  → TenantContextInterceptor + ResponseInterceptor (global)
  → ValidationPipe (query → DTO)
  → Controller method → Service → PrismaService (RLS context per connection)
  ← ResponseInterceptor wraps { success, data, meta.requestId }
  ← GlobalExceptionFilter on any error
```

Two honest notes about this order:
- `CLAUDE.md` and `docs/architecture/overview.md` draw the pipeline with an "Audit Interceptor" step. In code that class is a no-op and is not registered (`apps/api/src/common/interceptors/audit.interceptor.ts:1-14`); services call `AuditService.record(...)` themselves (see Fire-and-forget below, and section 06).
- This section does not claim an order between the two global interceptors (`TenantContextInterceptor` via `APP_INTERCEPTOR`, `ResponseInterceptor` via `useGlobalInterceptors`). Both run after the guards and before the handler, and each does an independent job, so the order does not change the result.

---

# Part 2 — Concepts

### Module (also called: NestJS module, feature module)
- In plain English: A module is a labelled box. It groups the controller(s) and service(s) of one feature, says what it needs from other boxes (`imports`) and what it lets other boxes use (`exports`). Nest builds the whole wiring diagram of the app from these boxes.
- How GRC V2 uses it: `AppModule` imports 31 modules: 7 provider modules (Prisma, Storage, Email, Encryption, AI, Queue, Redis) and 24 feature modules (`apps/api/src/app.module.ts:43-95`). `AssessmentsModule` lists its controller and service, imports `AssessmentReportsModule` and `FindingsModule`, and exports `AssessmentsService` so other modules can inject it (`apps/api/src/modules/assessments/assessments.module.ts:8-14`). Every feature folder has the same shape: `*.module.ts`, `*.controller.ts`, `*.service.ts`, `dto/`, and spec files.
- Why it was chosen: It is Nest's standard unit of organization, so a new feature is a new folder (the repo even has a scaffolding skill for it, `.claude/skills/new-backend-module.md`). Trade-off: boilerplate per feature, and each module must be added to `AppModule` by hand.
- Interview answer: "We organise the API as feature modules, one per business domain. Each module owns its controller, service and DTOs and states what it imports and exports, so dependencies between features are visible."
- Related terms to learn next: Domain-driven design (bounded context), Module imports/exports, Monolith vs microservices, Barrel/feature folders.

### Global module (also called: `@Global()`, shared module)
- In plain English: Normally a module has to import another module to use its services. A global module is registered once and what it exports is available everywhere, with no import. It suits things that nearly every feature uses.
- How GRC V2 uses it: Ten modules are `@Global()`: Prisma, Redis, Queue, Storage, Email, Encryption, AI, and the three logging-style modules Audit, ActivityLog and Notifications (`apps/api/src/providers/prisma/prisma.module.ts:5`, `.../queue/queue.module.ts:13`, `.../storage/storage.module.ts:9`, `apps/api/src/modules/audit/audit.module.ts:9`, and so on). That is why `AssessmentsModule` does not import `PrismaModule` or `AuditModule`, yet `AssessmentsService` injects `PrismaService`, `AuditService`, `ActivityLogService` and `NotificationsService` (`assessments.service.ts:58-68`). The audit module's own comment gives the reason: "Global so every feature module can inject AuditService without re-importing AuditModule" (`audit.module.ts:5-8`).
- Why it was chosen: Almost every feature needs the database and the logging services, so importing them 23 times would be noise. Trade-off: a hidden dependency, because a module file no longer shows that it uses the database. Global is used here for infrastructure and cross-cutting services, while business modules (like Findings) are still imported explicitly (`assessments.module.ts:8`).
- Interview answer: "We made infrastructure and cross-cutting services like the DB client, storage, queue and audit logging global modules. It removes import boilerplate; the cost is less visible dependencies, so we keep business modules non-global."
- Related terms to learn next: Dynamic modules, Service locator (what over-using global can drift toward), Tight vs loose coupling, Module graph.

### Dynamic module / async configuration (also called: `forRootAsync`, `useFactory`, `inject: [ConfigService]`)
- In plain English: Some library modules need settings (a Redis host, a secret) before they can start. A "dynamic" module takes those settings when you register it. The async version lets you compute the settings at start-up from other providers, such as the config service, instead of hard-coding them.
- How GRC V2 uses it: The rate limiter uses `ThrottlerModule.forRootAsync` and builds a Redis-backed store from `REDIS_HOST`, `REDIS_PORT` and `REDIS_PASSWORD` (`apps/api/src/app.module.ts:47-61`). The queue system uses `BullModule.forRootAsync` with the same Redis variables plus default job retry options (`apps/api/src/providers/queue/queue.module.ts:16-31`). `JwtModule.registerAsync` reads `JWT_SECRET` and `JWT_EXPIRES_IN` (`apps/api/src/modules/auth/auth.module.ts:12-19`).
- Why it was chosen: Secrets and hostnames come from the environment, and the environment is only readable through `ConfigService` after the config module has loaded, so the factory form is needed. Trade-off: slightly more verbose than a static object, but no setting is baked into code.
- Interview answer: "For modules that need secrets or hosts, like JWT, Bull and the throttler, we use the async registration form with `inject: [ConfigService]`. The module is configured from environment variables at boot, nothing is hard-coded."
- Related terms to learn next: `ConfigModule.forRoot`, Factory provider, 12-factor config, Module lifecycle.

### Controller (also called: route handler, endpoint class)
- In plain English: The controller is the front desk. It declares the URLs and HTTP methods, picks the parts of the request it needs (body, query, params, current user), calls the service and returns the result. It should not contain business rules.
- How GRC V2 uses it: `AssessmentsController` has `@Controller('assessments')` and one method per route, such as `findAll` above. There are 27 controller classes in `modules/` plus the storage-serve controller. Route counts differ a lot: auth has 15 routes, users 26, assessments 29 (inventory (b)). A controller can also have no prefix: `FindingsController` uses `@Controller()` and declares full paths per method (`apps/api/src/modules/findings/findings.controller.ts:12`). One controller sits outside the versioned prefix: `StorageServeController` serves `GET /api/storage/*path` for locally stored files (`apps/api/src/providers/storage/storage-serve.controller.ts:25`).
- Why it was chosen: Keeps HTTP details (status codes, decorators, guards) apart from rules, so a service can be unit-tested without HTTP. Trade-off: for simple routes the controller is a pass-through.
- Interview answer: "Controllers only translate HTTP into a service call. They declare the route and guards, extract validated input and the current user, and delegate. The decisions live in the service."
- Related terms to learn next: REST resource design, HTTP status semantics, OpenAPI, Route versioning.

### Service / Provider (also called: injectable, business-logic class)
- In plain English: A provider is any class Nest can create and hand to other classes. A service is the common kind: where the real work and rules live. Nest creates one instance and reuses it.
- How GRC V2 uses it: `AssessmentsService` is `@Injectable()`, has its own `Logger`, and receives nine collaborators in its constructor (`assessments.service.ts:55-68`). It is about 1,800 lines, with public methods per use case (`create` :76, `submit` :623, `provideFeedback` :808) and private helpers (`computeProgress` :1787, `assertAssessmentExists` :1798). All providers use the default singleton scope; I found no request-scoped or transient providers and no `forwardRef` anywhere in `apps/api/src`. Per-request data (the user, tenant, organization) is passed as method arguments or read from AsyncLocalStorage, never stored on the service.
- Why it was chosen: A singleton is cheap and is safe as long as it holds no per-request state. Trade-off: every method takes the `user` or `tenantId` as an argument, which is more typing, but there is no shared state between concurrent requests.
- Interview answer: "Business logic lives in injectable service classes. They are singletons, so per-request information like the user and tenant is passed in or read from request-scoped context, never stored on the instance."
- Related terms to learn next: Singleton vs request scope, Stateless services, Use-case methods, Unit of work.

### Dependency injection (also called: DI, inversion of control, constructor injection)
- In plain English: A class does not create the things it needs. It lists them in its constructor and Nest builds and passes them in. That means a class can be tested with fake collaborators, and the real object can be swapped without editing the class.
- How GRC V2 uses it: Constructor injection by class type is the default, for example `private readonly prisma: PrismaService` (`assessments.service.ts:59`). For things that are not classes, the code uses a token and `@Inject(...)`: `@Inject(STORAGE_PROVIDER) private readonly storage: IStorageProvider` (`apps/api/src/modules/evidence/evidence.service.ts:55`) and `@Inject(AI_PROVIDER)` (`apps/api/src/modules/vapt-reports/vapt-analysis.service.ts:32`). Queues are injected with `@InjectQueue(QUEUES.REPORTS)` (`apps/api/src/modules/reports/reports.service.ts:22`). Unit tests use the same idea in reverse: they provide fakes (see Testing with DI below).
- Why it was chosen: Nest's built-in container; it makes the provider pattern below possible. Trade-off: wiring mistakes show up at start-up as "Nest can't resolve dependencies" errors rather than at compile time, and you have to remember the module graph.
- Interview answer: "We use constructor injection everywhere. Services declare what they need and Nest supplies it, so in production we inject the real Prisma client or S3 storage and in tests we inject mocks."
- Related terms to learn next: IoC container, Injection token, Provider scopes, Service locator anti-pattern.

### Custom provider token and factory provider (also called: injection token, `useFactory`, strategy-by-config)
- In plain English: When you want code to depend on an idea ("something that can store files") rather than one concrete class, you give the idea a name (a token) and tell Nest which real class to use for that name. A factory provider decides which class at start-up, usually from a setting.
- How GRC V2 uses it: Three places.
  1. Storage: `STORAGE_PROVIDER` is a string token for the `IStorageProvider` interface (`apps/api/src/providers/storage/storage.interface.ts:1-10`). A factory reads `STORAGE_DRIVER` and returns the S3 provider or the local-disk provider (`apps/api/src/providers/storage/storage.module.ts:17-24`).
  2. AI: `AI_PROVIDER` for `IAIProvider`, with a factory on `AI_DRIVER` (default `gemini`; any other value throws at start-up) (`apps/api/src/providers/ai/ai.module.ts:14-30`).
  3. GitHub checks: a `Symbol` token `GITHUB_CHECKS` whose factory returns an array of check classes (`apps/api/src/modules/integrations/integrations.module.ts:27-31`, token at `.../checks/github-check.interface.ts:27`). The orchestrator injects the array and runs each check (`github-check-orchestrator.service.ts:18`).
  There is also a class-level override, `{ provide: PrismaService, useClass: AuthPrismaService }`, which swaps the DB client only inside `AuthModule` (`apps/api/src/modules/auth/auth.module.ts:26`); the reason is explained in section 03.
- Why it was chosen: `CLAUDE.md` says "Storage always through IStorageProvider" and the overview table says "Swap local → S3 without code change". The AI interface comment says it is swappable "the same way IStorageProvider swaps between local/S3" (`apps/api/src/providers/ai/ai.interface.ts`, comment above `IAIProvider`). Trade-off: one extra interface per integration and string/symbol tokens that the compiler does not check against the class; the interface shape is only as wide as the lowest common denominator of the providers.
- Interview answer: "For anything with more than one possible backend, like file storage or an AI vendor, we code against an interface and register it under a token. A factory picks the implementation from an env var, so switching from local disk to S3 is a config change."
- Related terms to learn next: Strategy pattern, Adapter pattern, Ports and adapters (hexagonal architecture), Dependency inversion principle.

### Layering: controller → service → data (also called: layered architecture, separation of concerns)
- In plain English: Each layer has one job. The controller handles the web part, the service holds the rules, and the data layer (Prisma) talks to the database. A layer only calls the one below it.
- How GRC V2 uses it: In the walkthrough, the controller decides only ORG vs TENANT scope (`assessments.controller.ts:67-68`), the service builds the `where` and the response (`assessments.service.ts:170`), and the data access is `this.prisma.assessment.findMany` directly in the service (:196). There is no separate repository class; Prisma Client acts as the data layer. Shared helper functions live in `common/helpers` and `common/utils` (for example `org-scope.helper.ts`, `filter.utils.ts`).
- Why it was chosen: Prisma Client is already a typed data-access layer, so a repository wrapper would mostly forward calls (inferred). Trade-off: services know Prisma's query shapes, so swapping the ORM would touch services. A repository layer is the pattern deliberately not used here.
- Interview answer: "We keep three layers: controllers for HTTP, services for business rules, and Prisma for data. We did not add repositories on top of Prisma because the client is already typed and the wrapper would add little."
- Related terms to learn next: Repository pattern, Clean architecture, Anemic vs rich domain model, Unit of work.

### Bootstrap and fail-fast startup checks (also called: `main.ts`, app startup, fail fast)
- In plain English: `main.ts` is the "power on" file. It creates the app, installs global behaviour (prefix, CORS, pipes, filters), and starts listening. "Fail fast" means checking critical settings first and refusing to start if they are wrong, instead of crashing later on a real user's request.
- How GRC V2 uses it: Before creating the app it validates that `APP_ROOT_DOMAIN` and `FRONTEND_URL` are valid absolute URLs and calls `process.exit(1)` with a clear message if not (`apps/api/src/main.ts:53-67`). The comment explains why: a bad value would let the server boot but crash on the first invite and leave half-created user rows. Then it creates the app with a custom logger and `rawBody: true` (:73-79), sets prefix, versioning, CORS, pipes, filter, interceptor, Swagger, and calls `app.listen(process.env.APP_PORT ?? 3001)` (:149).
- Why it was chosen: Misconfiguration is cheaper to find at boot than in production traffic. Trade-off: the check covers only two variables by hand; other required values (like `JWT_SECRET`) are caught by `config.getOrThrow` when their module loads (see Configuration).
- Interview answer: "Our `main.ts` validates critical URLs before boot and exits with a clear message, so a bad deploy fails immediately instead of failing on the first user action."
- Related terms to learn next: Health/readiness checks, Graceful shutdown, 12-factor app, Config schema validation.

### Global prefix and URI versioning (also called: API versioning, route prefix)
- In plain English: A global prefix puts every route under one base path, like `/api/v1`. Versioning lets you later add `/api/v2` without breaking old clients.
- How GRC V2 uses it: `app.setGlobalPrefix('api/v1', { exclude: [{ path: 'api/storage/*path', method: GET }] })` (`main.ts:83-87`) and `app.enableVersioning({ type: VersioningType.URI })` (:89). The excluded route is the storage-serving controller, which must live at `/api/storage/...` because signed file URLs point there. The comment notes Express 5 / Nest 11 need a named wildcard (`*path`). The e2e test app repeats the same setup (`apps/api/test/utils/app.ts:10-34`).
- Why it was chosen: Clear, cache-friendly, visible in the URL. Trade-off: URI versioning puts the version in every client URL. I found no controller yet using a `version` option (inferred: only v1 exists so far).
- Interview answer: "We prefix everything with `/api/v1` and use URI versioning, so a breaking change can ship as v2 beside v1."
- Related terms to learn next: Header versioning, Semantic versioning of APIs, Deprecation policy, Backwards compatibility.

### DTO (also called: data transfer object, request/response shape)
- In plain English: A DTO is a small class that describes what a request must look like: which fields, what types, what limits. Nest uses it to check and convert input before your code sees it.
- How GRC V2 uses it: 50 `*.dto.ts` files, all using class-validator decorators (no Zod). `QueryAssessmentsDto extends PaginationDto` adds a sort whitelist, a multi-select `status` filter checked with `@IsEnum(..., { each: true })`, and a UUID-array `organizationId` (`assessment.dto.ts:80-103`). The same classes carry Swagger decorators (`@ApiPropertyOptional`), so one class is both validation and docs.
- Why it was chosen: Declarative rules sit next to the fields and feed both validation and Swagger. Trade-off: classes with decorators are heavier than plain types, and decorator metadata is the source of truth rather than the TypeScript type alone.
- Interview answer: "We describe every input with a DTO class that has validation decorators. A global pipe validates and converts it, and the same decorators generate our Swagger docs."
- Related terms to learn next: Schema validation (Zod), Serialization, Input vs output DTOs, Mass assignment.

### Validation pipe (also called: ValidationPipe, whitelist, input validation)
- In plain English: A pipe runs just before your handler and can check or convert arguments. Nest's `ValidationPipe` uses the DTO decorators to check the input and returns HTTP 400 if it is wrong.
- How GRC V2 uses it: One global pipe with four options (`main.ts:107-114`):

```ts
new ValidationPipe({
  whitelist: true,              // drop properties not declared in the DTO
  forbidNonWhitelisted: true,   // ...and reject the request if any are sent
  transform: true,              // turn plain JSON into DTO instances
  transformOptions: { enableImplicitConversion: true }, // "1" → 1 from types
})
```

  `enableImplicitConversion` is why `?page=1` becomes the number 1 even before `@Type(() => Number)`; the pagination DTO still adds `@Type` explicitly (`apps/api/src/common/dto/pagination.dto.ts:7-12`).
- Why it was chosen: Reject unknown fields so a client cannot sneak extra properties into a database write (a common "mass assignment" problem) (inferred from the option choice). Trade-off: strict rules mean a front-end that sends an extra field gets a 400, not silent acceptance.
- Interview answer: "We use one global ValidationPipe with whitelist and forbidNonWhitelisted, so only declared fields are accepted and everything else is a 400. It also converts types, so handlers receive real DTO instances."
- Related terms to learn next: class-validator, class-transformer, Mass assignment, Schema-first vs code-first validation.

### Custom validation decorators and transforms (also called: class-transformer `@Transform`, custom class-validator rule)
- In plain English: When the built-in checks are not enough you can write your own small decorators. A transform changes a value before validation; a validator decides whether it is acceptable.
- How GRC V2 uses it: Four small ones in `apps/api/src/common/`:
  - `@MultiSelect()` turns `?status=A`, `?status=A&status=B` and `?status=A,B` into one clean array (`transforms/multi-select.transform.ts:1-27`).
  - `@IsUuid()` is a custom validator with its own UUID regex and message (`validators/is-uuid.ts:3-15`), used with `{ each: true }` for arrays.
  - `@SortableFields([...])` restricts `sortBy` to a whitelist (`validators/sortable-fields.decorator.ts:11-19`); its comment says without it an unknown key reaches `orderBy` and ends as a 500 instead of a 400.
  - `@StripHtml()` removes all HTML from text fields during the transform step, before the validators see the value (`decorators/strip-html.decorator.ts:34-38`, used 17 times across 10 DTO files). Deeper security view: section 04.
- Why it was chosen: Reuse across 50 DTO files, and each decorator documents one rule in one place. Trade-off: more custom code to maintain than built-in checks only.
- Interview answer: "For rules that repeat, like multi-select query params or stripping HTML, we wrote small decorators. They run in the validation pipe so controllers and services never see dirty input."
- Related terms to learn next: Sanitization vs validation, Input normalization, XSS, Whitelisting.

### Mapped types (PartialType) (also called: update DTO from create DTO)
- In plain English: An "update" request usually allows the same fields as "create", but each one optional. A mapped type builds that second class from the first so you do not write the fields twice.
- How GRC V2 uses it: `UpdateAssessmentDto extends PartialType(CreateAssessmentDto)` using the Swagger version of `PartialType` (`assessment.dto.ts:61`), and `UpdateFrameworkDto extends PartialType(CreateFrameworkDto)` using `@nestjs/mapped-types` (`apps/api/src/modules/frameworks/dto/framework.dto.ts:78`).
- Why it was chosen: Less duplication; validation rules stay in sync. Trade-off: fields that should not be updatable have to be excluded explicitly (`OmitType`), I did not find `OmitType` or `PickType` used in `modules/` (inferred: update DTOs are mostly defined by hand where they differ).
- Interview answer: "We derive update DTOs from create DTOs with PartialType so fields and rules are defined once."
- Related terms to learn next: OmitType / PickType, PATCH vs PUT semantics, Immutable fields.

### Built-in pipes (ParseUUIDPipe) (also called: parameter pipe)
- In plain English: A built-in pipe checks one parameter. `ParseUUIDPipe` makes sure an id in the URL is a real UUID, otherwise it returns 400 before your code runs.
- How GRC V2 uses it: `@Param('id', ParseUUIDPipe) id: string` throughout controllers (194 lines use it across controllers); for example `assessments.controller.ts:75`. A bad id never reaches the database.
- Why it was chosen: Cheap input validation; also avoids a Prisma error for a malformed UUID column (the exception filter maps P2023 to 400 as a backstop, `global-exception.filter.ts:69-72`). Trade-off: repeated on each route.
- Interview answer: "Path IDs go through ParseUUIDPipe, so malformed IDs are rejected as 400 at the edge."
- Related terms to learn next: ParseIntPipe, Custom pipe, IDOR, Input validation layers.

### Guard (also called: canActivate, route protection, AuthGuard)
- In plain English: A guard is a yes/no gate that runs before the handler and decides if the request may continue. Authentication ("who are you?") and authorisation ("may you do this?") are usually guards.
- How GRC V2 uses it: Three guards. `JwtAuthGuard` wraps Passport's `jwt` strategy and has a "public" mode where it tries to read the token but never blocks (`apps/api/src/common/guards/jwt-auth.guard.ts:14-29`). `RolesGuard` reads `@Roles` / `@ExactRoles` metadata and compares role levels (`apps/api/src/common/guards/roles.guard.ts:11-45`). `ThrottlerGuard` is global (`app.module.ts:103`). The first two are attached per controller with `@UseGuards(JwtAuthGuard, RolesGuard)` (24 files) rather than as global guards. So a route without that decorator is open; the public routes such as login deliberately use `@Public()` inside a guarded controller (`apps/api/src/modules/auth/auth.controller.ts:25-30`). The health controller has no JWT or roles guard (`health.controller.ts:9`).
- Why it was chosen: Explicit per-controller guards let some controllers (health, storage serve, the auth controller's public endpoints) opt out naturally. Trade-off: the safe default is "unguarded", so each new controller must remember to add the guards; a global guard with a public flag is the alternative that was not used for these two.
- Interview answer: "Guards decide access before the handler runs. Ours are JWT authentication and role checks, applied at controller level, plus a global rate limiter."
- Related terms to learn next: Authentication vs authorisation, Passport strategies, RBAC, Default-deny.

### Custom decorators and metadata (also called: SetMetadata, Reflector, param decorator)
- In plain English: A decorator can attach a label to a route (`@Roles('ORG_VIEWER')`) that a guard reads later, or it can pull a value out of the request (`@CurrentUser()`), so handlers stay short.
- How GRC V2 uses it: Metadata decorators: `@Roles`, `@ExactRoles` and `@Public` are one-line `SetMetadata` calls (`apps/api/src/common/decorators/roles.decorator.ts:1-14`); `RolesGuard` reads them with `Reflector.getAllAndOverride`, checking the method first, then the class (`roles.guard.ts:11-14,28-31`). Parameter decorators: `@CurrentUser()` returns `request.user` typed as `JwtUser` (`apps/api/src/common/decorators/current-user.decorator.ts:3-17`); `@CurrentTenant()` and `@CurrentOrg()` are defined the same way (`current-tenant.decorator.ts`, `current-org.decorator.ts`).
- Why it was chosen: Keeps permission rules visible on the route itself and keeps `request` objects out of handler code. Trade-off: role names are plain strings (`'ORG_VIEWER'`), so a typo is not caught at compile time (the `UserRole` enum exists in the schema but the decorator takes `string[]`).
- Interview answer: "We tag routes with `@Roles` metadata and a guard reads it with the Reflector. Parameter decorators like `@CurrentUser` give handlers the typed user without touching the raw request."
- Related terms to learn next: Reflect metadata, Decorator pattern, Declarative authorisation, Type-safe enums.

### Interceptor (also called: NestJS interceptor, response mapper)
- In plain English: An interceptor wraps the handler. It can run code before the handler, and it can change or observe the result after. Think of it as a "before and after" layer around every route.
- How GRC V2 uses it: Two global ones. `ResponseInterceptor` changes what leaves the API (see next concept). `TenantContextInterceptor` runs before the handler and, if the user is a tenant/org user, runs the rest of the request inside an AsyncLocalStorage scope that carries the tenant, organization and user IDs; platform roles are skipped (`tenant-context.interceptor.ts:24-55`). It subscribes to `next.handle()` inside `als.runWithMerge(...)` so all async work in the handler inherits that scope (:44-55). `FileInterceptor('file')` from Nest is used on upload routes (`apps/api/src/modules/evidence/evidence.controller.ts:55`). The `TenantContextInterceptor` is registered through `APP_INTERCEPTOR` in `AppModule` so Nest can inject `AlsService` into it; the comment at `app.module.ts:97-98` says that is the reason it is not done in `main.ts`. `ResponseInterceptor` is built with `new` in `main.ts:118` using `app.get(AlsService)`.
- Why it was chosen: One place for cross-cutting behaviour instead of repeating it in 27 controllers. Trade-off: behaviour is invisible in the controller code, and the interceptor chain is harder to step through than a plain function call.
- Interview answer: "Interceptors wrap the handler. We use them to wrap every response in a standard envelope and to place the tenant context into request-scoped storage before any database call."
- Related terms to learn next: RxJS `map`/`pipe`, Aspect-oriented programming, Cross-cutting concerns, Observables in NestJS.

### Response envelope (also called: standard response shape, `{ success, data, meta }`)
- In plain English: Every successful answer has the same outer shape, so the front-end always knows where the data and the metadata are.
- How GRC V2 uses it: Success: `{ success: true, data, meta: { requestId, ... } }` (`response.interceptor.ts:6-15, 35`). If a service already returns an object with a `success` key (like the paginated list above) the interceptor keeps it and only merges `requestId` into `meta` (:32-33). Failure: `{ success: false, error: { code, message }, meta: { requestId } }` (`global-exception.filter.ts:107-111`). Paginated lists put `total`, `page`, `pageSize`, `totalPages` in `meta` (`assessments.service.ts:221-230`).
- Why it was chosen: One parsing rule for the front end; the `requestId` lets a user quote an ID to support. Trade-off: two shapes (service-built envelope and interceptor-built envelope) co-exist, and every client must unwrap `data`.
- Interview answer: "All responses use one envelope with success, data and meta, including a request ID. Errors use the same outer shape with an error object, so the client has one code path."
- Related terms to learn next: JSON:API, RFC 7807 problem details, Correlation ID, API contract.

### Middleware (also called: Express middleware, request pipeline step)
- In plain English: Middleware is a function that runs very early, before guards and handlers, and can read or change the request and response. It runs for matched routes only, and nothing about the route's handler is known yet.
- How GRC V2 uses it: One class, `RequestContextMiddleware`, applied with `consumer.apply(RequestContextMiddleware).forRoutes('*')` (`app.module.ts:108-112`). It reuses an inbound `X-Request-ID` if a proxy or client sent one, otherwise generates a UUID, sets it on the response, and opens the ALS scope (`request-context.middleware.ts:18-22`). It is middleware (not an interceptor) so the request ID exists before the guards run, meaning even the auth guard's log lines can include it (comment at `app.module.ts:108-110`).
- Why it was chosen: It has to run before everything else. Trade-off: it does not know the user yet, so tenant/user data is added later by the interceptor.
- Interview answer: "We use one middleware to assign a request ID and start the request context, so every log line in the request, even from the auth guard, can be correlated."
- Related terms to learn next: Request lifecycle order (middleware → guards → interceptors → pipes → handler), Correlation ID, Distributed tracing.

### AsyncLocalStorage (request context) (also called: ALS, per-request context, continuation-local storage)
- In plain English: Node can keep a small box of data that follows one request through all its `await`s without passing it as a parameter. Code deep inside a service can then read "the current request's ID/tenant" from the box. Two requests running at once get two separate boxes.
- How GRC V2 uses it: `AlsService` wraps Node's `AsyncLocalStorage` with `run`, `runWithMerge` and getters `tenantId`, `organizationId`, `requestId`, `userId`, and a `context` string for log lines like `[requestId=… tenantId=…]` (`apps/api/src/common/services/als.service.ts:12-56`). The middleware opens it with `requestId`; the interceptor then adds tenant/org/user with `runWithMerge` so the first store is extended, not replaced (:25-27; comment at `tenant-context.interceptor.ts:44-46`). The database pool reads `als.tenantId` and `als.organizationId` on every connection checkout (`prisma.service.ts:45-46` and `:68-69`, section 03). `AlsService` is provided by `PrismaModule`, which is global (`apps/api/src/providers/prisma/prisma.module.ts:5-9`). Code that runs outside an HTTP request (queue processors, cron jobs) has no ALS scope; there the code opens a transaction and sets the context explicitly with `withTenantContext` (section 03/06).
- Why it was chosen: The database layer needs the tenant for every query, and passing it through 30 services and every Prisma call would be error-prone. Trade-off: it is invisible ("magic") state; if code runs outside the scope, the tenant is silently empty, so background jobs need their own helper.
- Interview answer: "We store the request ID and tenant in AsyncLocalStorage so the database layer and the logger can read them anywhere in the call chain. It avoids threading parameters through every function, and concurrent requests stay isolated."
- Related terms to learn next: `async_hooks`, Thread-local storage (other languages), Request-scoped providers in Nest, Context propagation.

### Exception filter and error mapping (also called: global exception filter, error envelope)
- In plain English: When something throws, an exception filter catches it and decides the HTTP status and the JSON body. One global filter means every error looks the same and no stack trace leaks to the client.
- How GRC V2 uses it: `GlobalExceptionFilter` catches everything (`global-exception.filter.ts:14-111`). Nest `HttpException`s keep their own status; the `code` becomes the class name in upper case (:55-59). Prisma errors are translated: P2002 → 409 "A record with this value already exists", P2025 → 404, P2023 → 400, P2003 → 422 (:60-75). Anything else is 500 with the message "Internal server error". 5xx are logged at error level with the request context, 4xx at warn (:98-104). One special case: NestJS 11 has no automatic OPTIONS routes, so a 404 on an OPTIONS request is turned into a 204 CORS preflight reply (:22-34). It is installed in `main.ts:117` and mirrored in the test app (`apps/api/test/utils/app.ts:31`).
- Why it was chosen: Services can just `throw new NotFoundException(...)` or let a Prisma error bubble up and still return a clean, uniform answer. Trade-off: mapping Prisma codes to HTTP statuses in one place means services can rely on it, but a new Prisma error code falls through to a generic 500 until someone maps it.
- Interview answer: "We have one global exception filter that returns a uniform error body, maps known Prisma errors like unique-constraint violations to 409/404, logs server errors with the request ID, and hides internals from the client."
- Related terms to learn next: HTTP status code design, Problem Details (RFC 7807), Prisma error codes, Error budgets.

### Configuration with ConfigService (also called: environment variables, env config, twelve-factor config)
- In plain English: Settings that differ per environment (database URL, secrets, hostnames) are read from environment variables, not written in code. Nest's `ConfigService` is the single way to read them.
- How GRC V2 uses it: `ConfigModule.forRoot({ isGlobal: true, envFilePath: ['../../.env', '.env'] })` (`app.module.ts:44`). Services read values with `config.get('KEY', default)` (78 call sites) and required secrets with `config.getOrThrow('KEY')` (17 call sites), for example `JWT_SECRET` (`jwt.strategy.ts:24`) and `FRONTEND_URL`, which is read in a lifecycle hook (`assessments.service.ts:70-72`). `main.ts` reads `process.env` directly for CORS, port and log level because it runs before dependency injection is available (`main.ts:16-37,149`). Numeric constants that are not environment-specific live in code (`common/constants/*.ts`, for example `BCRYPT_ROUNDS = 12`). `.env.example` documents the names.
- Why it was chosen: Same build for dev and production, secrets stay out of git (twelve-factor style). Trade-off: no central schema validates the variables; a missing optional one is discovered only when used, and `getOrThrow` catches only the required ones.
- Interview answer: "All environment-specific values come from env vars through ConfigService. Required secrets use `getOrThrow` so the app refuses to run without them, and optional ones carry a default."
- Related terms to learn next: 12-factor app, Config validation (Joi/Zod schema), Secrets managers (Vault), Feature flags.

### Rate limiting (throttling) (also called: ThrottlerGuard, `@Throttle`, Redis-backed limits)
- In plain English: Rate limiting caps how many requests a client can make in a time window, to slow down brute-force guessing and abuse.
- How GRC V2 uses it: A global default of 100 requests per 60 seconds (`app.module.ts:50`) through `ThrottlerGuard` (:103). Counters are stored in Redis, not in the process's memory, so several API instances share one count (comment at `app.module.ts:45-46`). Sensitive auth endpoints set stricter limits with `@Throttle`, for example 5 per minute on register, login and forgot-password and 10 on refresh and accept-invite (`auth.controller.ts:31,45,67,89,114`). Login uses a custom tracker key `ip:tenantHost:email` so one account being attacked is limited even when the attacker rotates addresses on a different email (`apps/api/src/common/helpers/login-throttle-tracker.helper.ts:14-19`). Auth-focused details: section 04.
- Why it was chosen: A guard gives per-route limits with almost no code. Redis storage makes it correct when the API runs as more than one instance. Trade-off: the limiter depends on Redis being up, and the default key is the client IP, which can be shared by many users behind one office network.
- Interview answer: "We use Nest's throttler with Redis storage, a global 100-per-minute default and much stricter limits on login, register and password reset. Login is keyed by IP plus tenant plus email to complement account lockout."
- Related terms to learn next: Token bucket / sliding window, Brute-force protection, Account lockout, API gateway rate limits.

### CORS (also called: cross-origin resource sharing, origin allowlist)
- In plain English: Browsers block a web page from calling an API on another domain unless the API says that origin is allowed. CORS settings are that "allowed list".
- How GRC V2 uses it: A function decides per request (`main.ts:16-37`): in development everything is allowed; otherwise the `CORS_ORIGINS` list (with `*` supported), the `FRONTEND_URL`, a few company domain patterns (subdomains of ripplebytes.com, getgrc.com, getgrc.tech), local dev hosts (`*.lvh.me`, `*.localhost`) and private LAN IP ranges. `enableCors` sets `credentials: true`, allows the listed methods, and the headers `Content-Type`, `Authorization`, `X-Tenant-Host`, `X-Request-ID` (:94-104). The `X-Tenant-Host` header is how the front end, on another origin, tells the API which tenant subdomain the user is on (explained in section 04).
- Why it was chosen: Tenants use subdomains (`tenant.getgrc.com`), so a fixed list would not work; patterns allow any tenant subdomain (inferred from the regexes and the `X-Tenant-Host` header). Trade-off: a regex allowlist is broader than an exact list, and dev mode is permissive.
- Interview answer: "CORS is a function, not a static list, because tenants live on subdomains. Production allows configured origins plus our own domain patterns; development is permissive."
- Related terms to learn next: Preflight requests, SameSite cookies, CSRF, Origin vs Host header.

### Swagger / OpenAPI (also called: API docs, `@ApiTags`, `@ApiOperation`)
- In plain English: Swagger builds an interactive documentation page from your code, so you can read and try every endpoint.
- How GRC V2 uses it: `DocumentBuilder` sets title, a JWT bearer scheme and 15 tags, and the UI is served at `/api-docs` with `persistAuthorization` (`main.ts:121-146`). Controllers use `@ApiTags`, `@ApiBearerAuth('JWT')`, `@ApiOperation` (e.g. `assessments.controller.ts:38-39,62`), DTOs use `@ApiProperty` / `@ApiPropertyOptional` (737 Swagger decorator usages in `src`).
- Why it was chosen: Docs generated from the same code cannot drift much. Trade-off: decorators add noise to every controller and DTO. Unlike some APIs, the docs route is registered without a production switch in `main.ts` (I did not find an environment condition around `SwaggerModule.setup`).
- Interview answer: "We generate OpenAPI docs from decorators, with a JWT security scheme, so the front-end team can browse and call endpoints at `/api-docs`."
- Related terms to learn next: OpenAPI specification, Codegen clients, Contract testing, API-first design.

### Logger and log levels (also called: Nest Logger, ConsoleLogger, structured JSON logs)
- In plain English: A logger writes messages with a level (error, warn, log, debug). A "threshold" means "show this level and anything more serious". Structured logs are one JSON object per line so tools can filter them.
- How GRC V2 uses it: Each class creates `new Logger(ClassName.name)` (`assessments.service.ts:55`, `assessments.controller.ts:43`). `main.ts` builds a `ConsoleLogger` whose levels come from `LOG_LEVEL` (default `log` in production, `debug` otherwise; `silent` turns it off) via `resolveLogLevels` (:42-51), and which prints JSON without colours or timestamps in production and readable coloured text elsewhere (:73-78). Prisma query logging is a separate opt-in switch `DB_LOG_QUERIES` (`prisma.service.ts` constructor). The ALS `context` string appends request/tenant/user IDs to log lines (`als.service.ts:46-55`). Audit and activity logs (database records, not log lines) are section 06.
- Why it was chosen: The comment above `resolveLogLevels` says debug was hard-coded before, so production carried dev-grade noise. Trade-off: logs go to stdout only; shipping and storage are left to the deployment.
- Interview answer: "We use Nest's Logger per class, driven by a `LOG_LEVEL` threshold, with JSON in production so a log shipper can parse fields, and the request ID tied in for tracing."
- Related terms to learn next: Structured logging, Log aggregation, Correlation IDs, Log levels vs severity.

### Lifecycle hooks (also called: OnModuleInit, OnModuleDestroy)
- In plain English: Nest calls certain methods at certain moments of a provider's life: after it is built, before shutdown. They are used to connect to things and to clean up.
- How GRC V2 uses it: `PrismaService.onModuleInit` connects to the database and logs "Database connected"; `onModuleDestroy` disconnects (`prisma.service.ts:109-117`). `RedisService` opens the Redis client in `onModuleInit` and closes it in `onModuleDestroy` (`apps/api/src/providers/redis/redis.service.ts:12-24`). `AssessmentsService.onModuleInit` reads `FRONTEND_URL` with `getOrThrow` (`assessments.service.ts:70-72`), so a missing value stops the app at start-up.
- Why it was chosen: Connections should open once and close cleanly. Trade-off: shutdown hooks only run if the app enables shutdown handling; I did not find `enableShutdownHooks()` in `main.ts`, so `onModuleDestroy` only runs on a normal Nest shutdown path (inferred, not exercised here).
- Interview answer: "Providers that own resources, like Prisma and Redis, connect in `onModuleInit` and disconnect in `onModuleDestroy`, and one service validates a required setting there so a bad config fails at boot."
- Related terms to learn next: Graceful shutdown, `enableShutdownHooks`, Connection pooling, Readiness probes.

### Pagination and sort whitelist (also called: skip/take, PaginationDto, SortableFields)
- In plain English: Lists are returned in pages (page number and page size), with a sort column and direction. A whitelist means the client can only sort by columns you chose.
- How GRC V2 uses it: `PaginationDto` has `page` (≥1), `pageSize` (1-100, default 20), `sortBy`, `sortOrder` (`pagination.dto.ts:6-28`). `paginate(page, pageSize)` returns `{ skip, take }` (:32-34). Each resource's query DTO extends it and replaces `sortBy` with `@SortableFields([...])` (for assessments: id, name, status, dueDate, score, submittedAt, completedAt, createdAt, updatedAt, `assessment.dto.ts:19,81`). The service uses `orderBy: { [sortBy]: sortOrder }` (`assessments.service.ts:201`). The server-side default page size is 20; the front end has a matching constant (`DEFAULT_PAGE_SIZE`, see `CLAUDE.md`).
- Why it was chosen: Offset pagination with page numbers matches the tables in the UI and Prisma's `skip/take`. Trade-off: offset pagination gets slower on very deep pages and can show a row twice if data changes between pages; the alternative (cursor pagination) is not used.
- Interview answer: "We use page and pageSize with skip/take, cap pageSize at 100, and restrict sortable columns with a whitelist validator so the client can't pass arbitrary field names into the ORM."
- Related terms to learn next: Cursor (keyset) pagination, Indexes for sorting, Total-count cost, API filtering conventions.

### Count + list in one transaction (also called: paginated query, Prisma `$transaction` array)
- In plain English: A list screen needs the rows and the total number of matching rows. Running both inside one transaction makes them see the same snapshot of the data and send together.
- How GRC V2 uses it: `const [total, items] = await this.prisma.$transaction([ this.prisma.assessment.count({ where }), this.prisma.assessment.findMany({ where, skip, take, orderBy, include }) ])` (`assessments.service.ts:195-209`). The same shape appears in tasks (`tasks.service.ts:188`), users (`users.service.ts:213`), audit logs (`audit.service.ts:130`), notifications (`notifications.service.ts:100`) and others.
- Why it was chosen: Prisma's array transaction is a short, batch-style form. Trade-off: the total can cost a second query on large tables; and a transaction does not by itself guarantee a repeatable-read snapshot unless the database isolation level provides it (default PostgreSQL read committed) (general PostgreSQL behaviour).
- Interview answer: "For paginated lists we run the count and the page query in one Prisma transaction so they are sent together, and return the total in `meta` for the UI."
- Related terms to learn next: Transaction isolation levels, N+1 queries, Window functions for totals, Query plans.

### Batch id resolution (also called: avoiding N+1, `resolveIdMap`, manual join)
- In plain English: If a list has a field that holds a user's ID but not a database relation, looking the name up for each row would send one query per row (the "N+1" problem). Instead you collect all the IDs, look them up once, and attach the names.
- How GRC V2 uses it: `resolveIdMap(ids, finder)` removes null and duplicate IDs, skips the query if none are left, and returns a `Map` (`apps/api/src/common/utils/resolve-id-map.util.ts:6-14`). `findAll` uses it to turn `assignedTo` UUIDs into `{ firstName, lastName }` with one `user.findMany` (`assessments.service.ts:211-219`).
- Why it was chosen: `Assessment.assignedTo` is a plain UUID column rather than a Prisma relation (inferred from the manual lookup), so `include` is not available. Trade-off: one extra round trip per list, and the join logic lives in code.
- Interview answer: "For foreign keys without a relation we batch-resolve IDs in one query and merge in memory, so a page of 20 rows is two queries, not 21."
- Related terms to learn next: N+1 problem, DataLoader pattern, Prisma `include` vs `select`, SQL joins.

### Role-scoped query pattern (also called: tenant-wide vs org-scoped lists, `resolveOrgScope`)
- In plain English: Some users may see only their own organization's data, others (tenant staff) see all organizations of their tenant. The controller decides which, and the service builds the `where` clause from that.
- How GRC V2 uses it: A helper says which roles are tenant-wide: TENANT, SUPER, PLATFORM and BILLING prefixes (`apps/api/src/common/helpers/org-scope.helper.ts:11-17`) and `resolveOrgScope(user)` returns `undefined` (no org filter) or the user's own `organizationId` (:22-24). In `AssessmentsController.findAll` it passes `undefined` or the user's org (`assessments.controller.ts:67-68`). The service lets an ORG user's org win and lets a tenant user narrow by `query.organizationId` (`assessments.service.ts:178`), always adding `tenantId` and `deletedAt: null` (:180-184). `CLAUDE.md` documents the pattern and lists `/assessments` and `/users` as applying it; tasks, risks and others take the same `orgId | undefined` argument (`tasks.service.ts:147`, `risks.service.ts:216`). Database-level enforcement of the same rule is in section 03; the access-control reasoning is section 04.
- Why it was chosen: One rule, copied the same way in every list endpoint, plus RLS as a second layer. Trade-off: each service must remember to apply it; a missed `where` is caught only by the database policy.
- Interview answer: "Controllers translate the caller's role into an optional org filter: ORG roles are pinned to their organization, tenant roles see everything in the tenant. Services always add tenantId and soft-delete filters, and the database enforces the same boundary."
- Related terms to learn next: Multi-tenancy models, Row-level security, IDOR, RBAC vs ABAC.

### Fire-and-forget side effects (also called: `setImmediate`, non-blocking logging)
- In plain English: Some work should happen because of a request but must not slow it down or make it fail, like writing an audit entry. "Fire and forget" starts that work and returns immediately; failures are logged, not thrown.
- How GRC V2 uses it: `AuditService.record()` and `NotificationsService.notify()` return `void`; they schedule the real database write with `setImmediate` and catch any error into the logger (`audit.service.ts:52-57`, `notifications.service.ts:35-42`; both doc comments say "never throws"). Callers just write `this.auditLog.record({...})`. `ActivityLogService.log()` does the same, `setImmediate` then a private `persist` (`activity-log.service.ts:55-61`). These are in-process, not through a queue (the `notifications` Bull queue name exists in `queue.module.ts:9` but this code path does not use it).
- Why it was chosen: A notification or audit failure must not break a business operation (comment at `notifications.service.ts:30-33`). Trade-off: if the process stops before the callback runs, or the write fails, the entry is lost; there is no retry. A durable queue is the alternative that was not used on this path.
- Interview answer: "Audit and notification writes are fire-and-forget: the call returns immediately, the write runs on the next tick, and failures are logged but never surface to the user. It protects the main operation at the cost of no retry."
- Related terms to learn next: Outbox pattern, Event-driven architecture, Message queues (Bull), At-least-once delivery.

### Raw body for webhooks (also called: `rawBody`, signature verification input)
- In plain English: Webhook providers sign the exact bytes they send. If the framework parses the JSON first you can no longer check the signature, so the app must keep the untouched body too.
- How GRC V2 uses it: `NestFactory.create(AppModule, { rawBody: true })` (`main.ts:79`). The Stripe webhook route is public, takes `RawBodyRequest<Request>` and the `stripe-signature` header, and passes `req.rawBody` to `handleWebhook` (`apps/api/src/modules/billing/billing.controller.ts:90-95`). Billing detail is section 06.
- Why it was chosen: It is the documented Nest way to give handlers the original buffer. Trade-off: the raw buffer is kept in memory for every request, not just webhooks.
- Interview answer: "We enable Nest's rawBody option so the Stripe webhook handler can verify the signature on the exact bytes that were sent."
- Related terms to learn next: HMAC signatures, Webhook idempotency, Replay attacks, Stripe signature verification.

### Health check endpoint (also called: liveness/readiness probe)
- In plain English: A tiny endpoint that says "I'm up, and the database and Redis answer", used by Docker or a load balancer to decide whether to send traffic.
- How GRC V2 uses it: `GET /health` runs `SELECT 1` on the database and a `ping` on Redis (via the email queue's client) in parallel, and reports `status`, `timestamp` and `checks.database/redis` (`apps/api/src/modules/health/health.controller.ts:18-47`). It has no JWT guard (`@Controller('health')` only). If either check fails it logs an error and throws `ServiceUnavailableException(body)`, so the answer is HTTP 503 with the same body (:41-44). `DB_LOG_QUERIES` exists because the container health check hit the DB every ten seconds and flooded the logs (comment in `prisma.service.ts` constructor).
- Why it was chosen: Orchestrators need a cheap yes/no. Trade-off: it checks only DB and Redis connectivity, not downstream providers (Stripe, S3, Gemini).
- Interview answer: "We expose an unauthenticated health endpoint that tests the database and Redis in parallel and returns 503 if either is down, so the orchestrator can restart or hold traffic."
- Related terms to learn next: Liveness vs readiness, Docker HEALTHCHECK, Circuit breaker, Graceful degradation.

### Testing with dependency injection (also called: `Test.createTestingModule`, mocking providers)
- In plain English: Because classes receive their collaborators from outside, a test can hand them fakes. The service under test then runs without a real database or email server.
- How GRC V2 uses it: Unit specs build a small Nest module with the real service and `useValue` fakes for everything else, for example `TasksService` with fake Prisma, Email, Config, Encryption, ActivityLog and Notifications (`apps/api/src/modules/tasks/tasks.service.spec.ts:122-133`). End-to-end tests build the whole `AppModule` against a real test database and replay the same `main.ts` setup (`apps/api/test/utils/app.ts:9-34`). Test strategy is section 06.
- Why it was chosen: Fast unit tests plus a few slow, real-database e2e tests for isolation rules. Trade-off: mocks can drift from the real services' behaviour; e2e covers that gap for the security rules only.
- Interview answer: "Services are unit-tested with Nest's testing module and mocked providers; the tenant-isolation and auth rules are tested end-to-end against a real database."
- Related terms to learn next: Test doubles (mock/stub/fake), Integration vs e2e tests, supertest, Test pyramid.

---

# Part 3 — Cheat sheet to remember

**The request order (what to say out loud):** CORS → middleware (request ID into AsyncLocalStorage) → global throttler guard → controller guards (JWT, roles) → global interceptors (tenant context, response wrapper) → pipes (validation, `ParseUUIDPipe`) → controller → service → Prisma (tenant context set on the connection) → response envelope. Errors go to the global exception filter.

**Where things are**
| Thing | Where |
|---|---|
| Startup, prefix, CORS, pipes, Swagger | `apps/api/src/main.ts` |
| Module list, throttler, global providers | `apps/api/src/app.module.ts` |
| Guards, decorators, filter, interceptors, middleware, ALS | `apps/api/src/common/` |
| DB, Redis, queue, storage, email, AI, encryption | `apps/api/src/providers/` |
| One feature | `apps/api/src/modules/<name>/` (module, controller, service, `dto/`, specs) |

**Patterns to name in an interview**
- Feature modules + a few `@Global()` infrastructure modules.
- Constructor DI, plus token + factory providers for swappable backends (storage, AI, checks).
- Global `ValidationPipe` (whitelist + forbid), DTOs with class-validator, custom decorators for repeated rules.
- Standard response envelope + request ID + one global exception filter with Prisma error mapping.
- Request context via AsyncLocalStorage, feeding the DB layer and logs.
- Role-scoped list queries, plus count + page in one `$transaction`, plus batch id resolution.
- Fire-and-forget audit/notification writes.

**Deliberately not used (trade-offs, not defects)**
- No repository layer; Prisma is used straight from services.
- No global auth guard with a public flag; guards are per controller.
- No cursor pagination; offset pages only.
- No request-scoped providers and no `forwardRef`.
- AuditInterceptor exists but is a no-op; audit writes are explicit calls.
- No central env schema validation; a hand check for two URLs plus `getOrThrow` per secret.


---

# 03 — The database: Prisma, PostgreSQL schema, migrations, RLS and tenant context

Source read: `/home/rohankarmacharya/Documents/grcv2`, branch `grc/learning-guide` (from `dev`), commit `ffc0249`. Backend folder: `apps/api/`. Paths below are relative to the repo root. Database files live in `apps/api/prisma/`, database code in `apps/api/src/providers/prisma/` and `apps/api/src/common/helpers/tenant-context.helper.ts`.

What this section covers: how data is stored and protected. That is the Prisma schema and its conventions, how tenants are kept apart with PostgreSQL row-level security (RLS), how the tenant identity reaches the database on every connection, how queries and transactions are written, and how the schema changes over time (migrations, seeds, backfills). Authentication and encryption of values are section 04; what the domain tables mean for the product is section 05.

---

# Part 1 — Worked example

## 1A. One list request through the database layer

Use the same request as section 02: an ORG_MANAGER of organization O in tenant T calls `GET /api/v1/assessments`. Section 02 stopped at "Prisma query". Here is what the database layer does.

1. **The request context already holds the tenant.** `TenantContextInterceptor` put `tenantId = T` and `organizationId = O` into `AsyncLocalStorage` (`apps/api/src/common/interceptors/tenant-context.interceptor.ts:36-55`).

2. **Prisma asks the pool for a connection.** The service runs `this.prisma.assessment.findMany(...)`. `PrismaService` was built with a custom pool, `TenantAwarePool`, handed to Prisma's `pg` driver adapter (`apps/api/src/providers/prisma/prisma.service.ts:90-95`). Every time Prisma checks out a connection, `TenantAwarePool.connect()` first runs two statements on that exact connection (`prisma.service.ts:54-55`, promise form at :73-74):

```sql
SELECT set_config('app.tenant_id',       '<T>', false);
SELECT set_config('app.organization_id', '<O>', false);
```

   Both are always set, with `''` when the context is missing, so a recycled connection never keeps the previous request's values (comment at :47-50).

3. **Prisma sends the query.** It already contains the application filter from the service: `tenantId = T AND organizationId = O AND deletedAt IS NULL ...` (`assessments.service.ts:178-184`).

4. **PostgreSQL adds the policy.** The table `assessments` has row-level security on. The policy `assessment_isolation` (version in `007_fix_org_scope_rls.sql:13-22`, same shape as `008_...:14-23`) says a row is visible only if:

```sql
CREATE POLICY assessment_isolation ON assessments
  USING (
    "tenantId"::text = current_setting('app.tenant_id', true)
    AND (
      current_setting('app.organization_id', true) = '' OR
      current_setting('app.organization_id', true) IS NULL OR
      "organizationId"::text = current_setting('app.organization_id', true)
    )
  );
```

   Read it as: "the row's tenant must equal the session tenant, and either the session has no organization (a tenant-wide user) or the row's organization equals the session organization." The database ANDs this with the query's own `WHERE`.

5. **Result.** The ORG_MANAGER gets only organization O's assessments. A TENANT_MANAGER of the same tenant would have an empty `app.organization_id` and would get all organizations of T. A user of another tenant would get nothing. Even if a developer forgot the `tenantId` in the service `where`, the policy would still hold.

6. **The test that proves it.** `apps/api/test/rls-enforcement.e2e-spec.ts` connects to Postgres directly as the restricted role, with no application code, and checks: no app filter still returns only the session's tenant (C1, :52), the correct tenant with a different organization returns zero rows (C3, :68), and a session with no variables at all sees zero rows (C4, :82).

Important wrinkle: which policy file version is "live" in a given database is not recorded by Prisma Migrate (see "Hand-written RLS migrations" below).

## 1B. One migration read line by line: `005_fix_subscription_rls_platform_bypass.sql`

It is short and shows the whole habit of this repo: a bug appears, the policy is replaced, the file explains why.

```sql
-- (header) SUPER_ADMIN could never read or write any tenant's subscription row ...
-- TenantsService.create() creates the tenant, then inserts its initial subscription
-- in the same request — that INSERT hit "new row violates row-level security policy"
DROP POLICY IF EXISTS subscription_isolation ON subscriptions;

CREATE POLICY subscription_isolation ON subscriptions
  USING (
    current_setting('app.tenant_id', true) = '' OR
    current_setting('app.tenant_id', true) IS NULL OR
    "tenantId"::text = current_setting('app.tenant_id', true)
  );
```

Line by line:
- `DROP POLICY IF EXISTS ...` makes the file safe to run twice (idempotent).
- `CREATE POLICY ... USING (...)` with no `FOR` means the policy applies to all commands. For INSERT and UPDATE, PostgreSQL uses the same expression as the check on new rows when no separate `WITH CHECK` is given.
- `current_setting('app.tenant_id', true)`: the second argument `true` means "return NULL instead of failing if the setting does not exist".
- The first two lines of the `OR` are the **platform bypass**: a platform role has an empty tenant setting, so it may see every tenant. The third is the normal tenant match.
- The matching code is `TenantsService.create`, which creates the tenant and its first subscription in one `$transaction` (`apps/api/src/modules/tenants/tenants.service.ts:67-90`). A SUPER_ADMIN has no tenant context, so before this policy was changed the insert failed and left an orphan tenant.

---

# Part 2 — Concepts

## Multi-tenancy and tenant scoping

### Shared-schema multi-tenancy (also called: tenant column, multi-tenant SaaS, pool model)
- In plain English: Many customers (tenants) share one database and the same tables. Each row says which tenant owns it, in a column, and the system makes sure a customer only sees its own rows. The alternative is one database or schema per customer.
- How GRC V2 uses it: One PostgreSQL database and one schema (`public`). Business tables carry `tenantId` and (almost all) `organizationId` as UUID columns, for example `Assessment` (`apps/api/prisma/schema.prisma:657-660`), `Task`, `Evidence`, `Risk`, `Policy`. The hierarchy is Platform → Tenant → Organization → Department → User (`docs/architecture/multi-tenancy.md:3-14`). The overview table records the decision: "Shared DB, Shared Schema + RLS. Operationally simple, enforced at DB level" (`docs/architecture/overview.md`, decisions table).
- Why it was chosen: One database to migrate, back up and run for all customers. Trade-off: customers share the same physical tables, so isolation depends on filters and policies being correct everywhere; the alternative (database per tenant) isolates harder but multiplies migrations and operations.
- Interview answer: "We run a shared-schema multi-tenant model: one Postgres, every business row has a tenant and organization id, and we enforce isolation twice, in the query filters and in Postgres row-level security."
- Related terms to learn next: Silo vs pool tenancy, Schema-per-tenant, Noisy neighbour, Data residency.

### Tenant, organization and global rows (also called: tenantId + organizationId, nullable tenantId, global data)
- In plain English: Most rows belong to one tenant and one organization inside it. Some shared reference data, such as the standard compliance frameworks, belongs to nobody and is visible to everyone; it is stored with an empty tenant.
- How GRC V2 uses it: Business tables have both ids as non-null UUIDs (`Evidence`, `schema.prisma:847-850`). `Framework.tenantId` and `MappingSet.tenantId` are nullable and `null` means GLOBAL (`schema.prisma:444-446, 571-573`). Activity, audit and notification rows allow a null `organizationId` for platform-level entries (`schema.prisma:1201-1204`, `1242-1245`, `1277-1280`). The app-side helper `buildTenantVisibilityFilter(tenantId)` returns "global or my tenant" (`apps/api/src/common/helpers/global-or-tenant.helper.ts:1-5`). Only five models declare a real Prisma relation to `Tenant` (Organization, User, Framework, MappingSet, Subscription: `schema.prisma:346,414,460,582,964`); on the others `tenantId` is a plain UUID column without a foreign key.
- Why it was chosen: Two levels of ownership match the product (a reseller tenant manages many customer organizations) and a null tenant models "shared by all". Trade-off: no foreign key means the database does not check that `tenantId` exists on most tables; the application and RLS carry that responsibility (inferred: no relation field and no FK constraint for those columns).
- Interview answer: "Every business row carries tenant and organization ids. Shared reference data like standard frameworks uses a null tenant, and queries and policies treat null as visible to everyone."
- Related terms to learn next: Hierarchical tenancy, Foreign key vs soft reference, Reference data vs tenant data, Nullable semantics.

### Defence in depth for tenant data (also called: app-layer filter + RLS, belt and braces)
- In plain English: Instead of trusting one mechanism, the same rule is enforced in two places. A bug in one still leaves the other as a safety net.
- How GRC V2 uses it: Services always put `tenantId` (and, for ORG roles, `organizationId`) in the Prisma `where` (`assessments.service.ts:180-184`), and PostgreSQL policies repeat the rule on every connection. Migration `007` says exactly this: tables only enforced `tenantId` at RLS, and with the equivalent gap in the app layer "any ORG_* role could read or mutate another organization's record in the same tenant just by knowing its ID"; the fix was made in both layers (`007_fix_org_scope_rls.sql:1-11`, app helper `apps/api/src/common/helpers/org-scope.helper.ts`). The e2e test `rls-enforcement.e2e-spec.ts` is written to bypass the app layer to prove the database layer alone is enough.
- Why it was chosen: Forgetting a `where` in one of 29 services should not leak another customer's data (inferred from the tests and migration comments). Trade-off: two places to keep in sync, and policy changes need hand-written SQL.
- Interview answer: "Tenant isolation is enforced in the service queries and again by Postgres RLS, so a missed filter in code is still blocked by the database. We test the database layer on its own with direct SQL."
- Related terms to learn next: IDOR, Least privilege, Fail-closed design, Security testing of isolation.

## PostgreSQL row-level security

### Row-level security and policies (also called: RLS, CREATE POLICY, USING, WITH CHECK)
- In plain English: Row-level security lets the database itself hide or reject rows. You switch it on for a table and attach policies, each a yes/no test per row. `USING` filters which existing rows a statement can see or touch; `WITH CHECK` tests new or changed rows.
- How GRC V2 uses it: 40 of 42 tables have `ENABLE ROW LEVEL SECURITY`; the two without are `audit_logs` and `billing_plans` (comments in `001_init_rls.sql:34-35`, schema comment for audit at `schema.prisma:1274`). `001_init_rls.sql` enables RLS on 23 tables (:10-32) and creates the first policies (:47+). Newer tables enable RLS inside their own timestamped migration, for example `github_check_results` (`20260626100716_slice0_github_integration_foundation/migration.sql:52-54`), `task_assignment_history`, the control-mapping tables, `vapt_analyses` and `ai_token_usages` (`20260917065543_.../migration.sql:69-77`). The `audit_logs` rows are written through the normal app connection and no policy gets in the way (`apps/api/src/modules/audit/audit.service.ts:58`); the comment in `001_init_rls.sql:34` says "written by superuser connection", while the code uses `PrismaService`.
- Why it was chosen: The database enforces isolation no matter which code path ran the query. Trade-off: policies are hand-written SQL that Prisma's schema file cannot express, so every new table needs a deliberate extra step, and policy subqueries (for example on `refresh_tokens`, `001_init_rls.sql:93-98`) cost extra work per query.
- Interview answer: "We use Postgres RLS so the database filters rows by tenant regardless of what the application does. Policies read session variables we set on each connection, and the app role can't bypass them."
- Related terms to learn next: Policy permissive vs restrictive, Security barrier views, `BYPASSRLS`, Query planner and RLS cost.

### Session variables: set_config and current_setting (also called: GUC, custom settings, `app.tenant_id`)
- In plain English: PostgreSQL lets you store small named values on a connection with `set_config('name', 'value', is_local)` and read them in SQL with `current_setting('name')`. Names with a dot prefix such as `app.xxx` are free for your own use. Policies use them as the "who is asking" input.
- How GRC V2 uses it: Two variables: `app.tenant_id` and `app.organization_id`. They are set on connection checkout (`prisma.service.ts:54-55`, `:73-74`) with `is_local = false`, meaning "for the whole session, not just this transaction", and set again inside explicit transactions with `is_local = true` (`apps/api/src/common/helpers/tenant-context.helper.ts:23-26`, `PrismaService.withTenant` at `prisma.service.ts:131`). Policies read them with the missing-ok form `current_setting('app.tenant_id', true)`.
- Why it was chosen: It needs no extra table or join, the policy reads one value from memory. Trade-off: the values are plain strings; the policy compares text (`"tenantId"::text = ...`) instead of casting the setting to UUID, which avoids errors when the value is `''` (inferred; `002_audit_features_rls.sql:1-6` lists the "`::text` comparison (not `::uuid` cast)" rule).
- Interview answer: "We pass the tenant to Postgres through custom session settings, `app.tenant_id` and `app.organization_id`, set on every pooled connection. Policies compare row columns to those settings."
- Related terms to learn next: `SET LOCAL`, GUC, Session vs transaction scope, Prepared statements.

### Platform-bypass policy (also called: empty-string bypass, cross-tenant clause)
- In plain English: Platform staff (super admins) need to see every tenant. The policy therefore has an extra "if no tenant is set, allow everything" branch. The same value `''` that would otherwise mean "nobody" means "platform" for those roles.
- How GRC V2 uses it: Three-clause idiom: `= ''` OR `IS NULL` OR tenant match. It was added after bugs, one table at a time: users (`003_fix_user_rls_platform_bypass.sql`), organizations (`004`), subscriptions (`005`), notifications (`006_add_notifications_rls.sql:11-15`), and used from the start on `tenants` (`001_init_rls.sql:47-52`). On the app side `TenantContextInterceptor` leaves the tenant empty for SUPER_ADMIN, PLATFORM_SUPPORT and BILLING_ADMIN (`tenant-context.interceptor.ts:24-28,36`). Tables without that clause (assessments, tasks, evidence, risks) simply return nothing to a platform role unless code sets a tenant explicitly with `withTenant` (`prisma.service.ts:120-135`, used in `tenants.service.ts:612-677` and `users.service.ts:796-849`).
- Why it was chosen: One mechanism (the interceptor skips platform roles, the policy has a bypass) gives cross-tenant access without special code in each service (`docs/architecture/multi-tenancy.md:177-190`). Trade-off: "empty means everyone" is a powerful signal; it works only because ordinary roles always have a non-empty value set for them, and each affected table needs the clause added by hand.
- Interview answer: "Platform roles run with an empty tenant setting and the policies on cross-tenant tables have an explicit branch for that. Every other role always has a tenant, so the bypass can't be reached by them."
- Related terms to learn next: Superuser vs `BYPASSRLS`, Break-glass access, Privilege separation, Policy testing.

### Organization-scope policy (also called: two-variable RLS, org-scoped RLS)
- In plain English: Inside one tenant, ORG-level users may only see their own organization, but tenant-level staff see all. The policy therefore checks the organization setting too: empty means "tenant-wide", otherwise it must match.
- How GRC V2 uses it: `007_fix_org_scope_rls.sql` adds the org check to assessments, answers, comments, tasks, task comments, evidence, risks, risk history and departments; `008_add_org_scope_rls.sql` does the same for findings, remediation items, policy gaps, assessment reports, task assignment history, the five policy tables, org integrations, GitHub check results, evidence links and organizations (the organizations policy matches on its own `id`, `008:...` "organizations has no organizationId column — it IS the org"). The setting is empty for TENANT and platform roles because the interceptor sets it only for org-scoped callers (`007_...sql:6-11`); the pool writes `organizationId || ''` (`prisma.service.ts:55`).
- Why it was chosen: The migration headers say the first RLS version enforced only the tenant and let an ORG role read another organization's record by id (`007_...sql:1-5`, `008_...sql:1-9`). Trade-off: more complicated policies on a dozen tables, and platform roles need extra care (see above).
- Interview answer: "We have a second session variable for the organization. Org roles must match it, tenant roles leave it empty and see everything in the tenant. It mirrors the app-side `resolveOrgScope` rule."
- Related terms to learn next: Hierarchical authorisation, Row filters vs column filters, ABAC, Policy composition.

### Split read/write policies for global rows (also called: FOR SELECT vs FOR ALL, WITH CHECK)
- In plain English: Some rows should be readable by everyone but only changeable by their owner (global frameworks). A single "isolation" policy cannot say that, so there is one policy for reading and a stricter one for writing, with `WITH CHECK` to stop a tenant from writing a row into someone else's space.
- How GRC V2 uses it: `framework_read` allows global rows (`"tenantId" IS NULL`) or own-tenant rows, while `framework_write` allows only own-tenant rows and has `WITH CHECK` so a tenant cannot "re-parent" a GLOBAL framework to itself (`001_init_rls.sql:105-114`). The same split applies to domains, controls, questions and control mappings via sub-selects on `frameworks` (:116 onward). The control-mapping migration replaces an earlier combined policy with split ones and lets a global mapping set be written only when the tenant setting is empty, i.e. by a platform role (`20260722080000_control_mapping_engine_hub_model/migration.sql:131-157`).
- Why it was chosen: Matches the business rule "GLOBAL frameworks: only SUPER_ADMIN creates/edits" (`CLAUDE.md`). Trade-off: many near-identical sub-select policies for child tables, each executing a lookup per row.
- Interview answer: "For shared reference data we use separate read and write policies: anyone can read global rows, but writes are limited to the owner and `WITH CHECK` stops a tenant from claiming global rows."
- Related terms to learn next: `WITH CHECK` vs `USING`, Reference data ownership, Policy sub-selects, Permissive policies.

### ENABLE vs FORCE row level security (also called: table owner bypass)
- In plain English: By default a table's owner is not subject to its own row-level policies. `FORCE ROW LEVEL SECURITY` makes the owner follow them too.
- How GRC V2 uses it: Most tables use only `ENABLE ROW LEVEL SECURITY` (`001_init_rls.sql:10-32`). The control-mapping migration also runs `FORCE ROW LEVEL SECURITY` on its three new tables (`20260722080000_.../migration.sql:132,162,195`); those are the only three `FORCE` statements in the repo's migrations. The design spec for the database template shows both statements (`spec/infrastructure/database.md`, "RLS in migrations"). In practice the app connects as a different role, `grc_app`, which does not own the tables, so the policies apply to it either way.
- Why it was chosen: The owner role runs migrations and seeds and is meant to bypass policies; the app role is separate (inferred). Trade-off: relying on "the app is not the owner" is a deployment property; `FORCE` would make the policy hold even for an owner connection.
- Interview answer: "Policies apply to non-owners by default. Our app connects as a restricted non-owner role so RLS always applies, and on some tables we also add FORCE so even the owner is subject to it."
- Related terms to learn next: Table ownership, `ALTER TABLE ... OWNER TO`, Superuser privileges, `BYPASSRLS` attribute.

### Least-privilege database roles (also called: app role vs migration role, `grc_app`)
- In plain English: The program that serves requests should have only the database powers it needs (read and write rows), not the power to change the schema or skip security. A different, stronger account does migrations.
- How GRC V2 uses it: `grc_app` gets `SELECT, INSERT, UPDATE, DELETE` on tables and sequence usage, no DDL (`001_init_rls.sql:263-272`; `apps/api/prisma/init.sql:7-11`). `DATABASE_URL` connects as `grc_app` and is used by `PrismaService` (`prisma.service.ts:91`); `MIGRATION_DATABASE_URL` is an elevated connection used by the Prisma CLI and `AuthPrismaService` (`apps/api/prisma.config.ts:6-9,16-18`, comment table at `docs/architecture/multi-tenancy.md:157-175`). The `001` script creates the role without a password and says the password must be set by DevOps (`001_init_rls.sql:260-263`). `init.sql` mounts into a fresh Postgres container through the init folder (`local-infra.yml:17`). Deployment note (section 06, "Database roles as deployed"): the deploy pipeline renders `DATABASE_URL` and `MIGRATION_DATABASE_URL` from the same `POSTGRES_USER` (`.github/workflows/deploy.yml:128-133`) and `infra-compose.yml` does not mount `init.sql`, so the two-role split described here is what the code, specs and tests assume; which role a deployed `DATABASE_URL` really uses depends on the Vault entry and is not visible from the repo.
- Why it was chosen: If the API is compromised, it still can't drop tables or turn off RLS (inferred). Trade-off: two connection strings to manage, and the migrator job needs the elevated one.
- Interview answer: "The API runs as a limited DB role that can only read and write rows, under RLS. Schema changes use a separate elevated role, so a bug or injection in the API cannot change policies or tables."
- Related terms to learn next: Principle of least privilege, Role grants, `ALTER DEFAULT PRIVILEGES`, Secrets rotation.

### Failing closed (also called: default deny, empty context sees nothing)
- In plain English: When something is missing or wrong, the safe outcome is "show nothing", not "show everything".
- How GRC V2 uses it: A tenant policy compares the row's tenant to the setting. If the setting is empty on a table without the bypass clause, nothing matches and the result is zero rows rather than an error (`rls-enforcement.e2e-spec.ts:82` "C4: a session with no tenant/org vars set at all sees zero rows — fails closed"). The pool also resets both settings on every checkout so a stale value from the previous request can't leak (`prisma.service.ts:47-50`). If setting the context fails, the connection is released and the error is thrown so Prisma never uses it (:59-62, :75-79).
- Why it was chosen: A wrong context hides data instead of exposing it. Trade-off: a code path that forgets to set context shows empty lists, a confusing symptom (the history of the `003-006` bypass fixes shows this: platform lists silently returned zero rows, `003_fix_user_rls_platform_bypass.sql:1-7`).
- Interview answer: "Our RLS fails closed: with no tenant context a query returns zero rows, and the pool refuses to hand out a connection if it can't set the context."
- Related terms to learn next: Secure defaults, Negative testing, Error vs empty result, Observability for RLS misses.

## Getting the tenant to the database

### Prisma and the driver adapter (also called: Prisma Client, PrismaPg adapter, connection pool)
- In plain English: Prisma is the library that turns TypeScript calls like `prisma.assessment.findMany` into SQL. A "driver adapter" lets Prisma use a standard Node database driver (`pg`) that your code controls, including its connection pool.
- How GRC V2 uses it: Prisma 7 with `@prisma/adapter-pg` and `pg` (`apps/api/package.json`). `PrismaService extends PrismaClient`, builds a `pg` pool from `DATABASE_URL` and passes it to `new PrismaPg(pool)` (`prisma.service.ts:86-107`). Prisma 7 requires the adapter at runtime (`apps/api/prisma/seed.ts:6` comment). Logging is `warn` and `error` by default and adds `query` only when `DB_LOG_QUERIES` is `1`, `true` or `yes` (`prisma.service.ts:100-106`); the comment says the dev server's health probe was flooding logs with `SELECT 1`.
- Why it was chosen: Prisma gives typed queries and a migration tool (decision table in `docs/architecture/overview.md`: "Type-safe, schema-first, great migrations"). The adapter is what makes the tenant-aware pool possible, because the code owns the connection. Trade-off: raw access to the connection path is a lower-level API, and Prisma's generated client needs `prisma generate` after each schema change (`apps/api/Dockerfile` runs it in the build stage).
- Interview answer: "We use Prisma with the `pg` driver adapter, so we own the connection pool. That lets us run `set_config` on every checkout and enforce row-level security per request."
- Related terms to learn next: ORM vs query builder, Connection pooling, `pg.Pool`, Prisma generate.

### TenantAwarePool (also called: pool subclass, per-connection setup, the "connection-pool lottery")
- In plain English: A connection pool hands out connections from a shared set. If you set the tenant on "a connection" and then run the query, the query may land on a different connection and see the wrong tenant. The fix is to set the tenant at the exact moment a connection is handed out, so setup and query share the same connection.
- How GRC V2 uses it: `TenantAwarePool extends pg.Pool` and overrides `connect()` in both its forms: the callback form that `Pool.query()` uses internally (`prisma.service.ts:36-64`) and the promise form used for transactions (`:66-82`). It reads `als.tenantId` and `als.organizationId`, runs the two `set_config` calls, and only then returns the client. If either call fails, it releases the connection and fails the checkout. An idle-client error handler stops one broken connection from crashing the process (`:22-26`). The file's header explains the problem, and `docs/architecture/multi-tenancy.md:16-21` calls it the "connection-pool lottery" bug; the same doc records a test with 40 simultaneous requests from two tenants and no bleed (`:205-210`).
- Why it was chosen: Setting the context from ALS at checkout means no service has to remember to do it. Trade-off: two extra round trips per connection checkout (two `SELECT set_config`), and it relies on a subclass of a library class that must mirror both of `pg.Pool.connect`'s signatures (the comment at :37-39 says that overriding only the promise form made `Pool.query()` hang).
- Interview answer: "We subclass the `pg` pool so each time a connection is checked out it sets the tenant and organization on that same connection. That removes the race where the context is set on one pooled connection and the query runs on another."
- Related terms to learn next: Connection pooling, PgBouncer transaction pooling, Subclassing vs wrapping, Race conditions.

### Transaction-scoped tenant context (also called: withTenantContext, withTenant, `set_config(... is_local = true)`)
- In plain English: Code outside an HTTP request (a scheduled job, a queue worker) has no request context to read the tenant from. These helpers open a transaction, set the tenant for that transaction only, and run the work inside it, so the context ends when the transaction ends.
- How GRC V2 uses it: `withTenantContext(prisma, tenantId, organizationId, fn, timeoutMs = 300000)` runs `set_config(..., true)` for both settings inside `$transaction` and passes the transaction client `tx` to `fn` (`tenant-context.helper.ts:16-27`). Callers must use `tx`, not the outer service (comment :12-14). `withOptionalOrgTenantContext` skips the organization setting when it is absent (:35-48). `PrismaService.withTenant(tenantId, fn)` is the single-tenant version for platform roles that need to read or write tenant tables (`prisma.service.ts:126-135`). Users: report generation (`reports.processor.ts:57`), VAPT analysis (`vapt-analysis.processor.ts:55`), GitHub sync (`github-sync.processor.ts:36`), per-tenant cron scans (`tasks.service.ts:690`, `risks.service.ts:780`, `evidence.service.ts:451`, `billing.service.ts:441`), activity and notification writes (`activity-log.service.ts:88`, `notifications.service.ts:59`). The type `PrismaClientOrTx = PrismaService | Prisma.TransactionClient` lets one service method run in either situation (`apps/api/src/common/types/prisma-client-or-tx.type.ts:1-9`).
- Why it was chosen: `is_local = true` ties the setting to the transaction, so it cannot leak into whatever the pooled connection does next, and the same connection is guaranteed for every statement. Trade-off: all work in a job must be inside one transaction callback (long jobs get a 5-minute default timeout), and code that forgets to use `tx` silently runs outside the context.
- Interview answer: "For jobs outside HTTP we wrap the work in a transaction that sets the tenant with a transaction-local setting. It guarantees one connection and the context disappears at commit."
- Related terms to learn next: `SET LOCAL`, Transaction timeouts, Unit of work, Context propagation.

### Two Prisma clients (also called: elevated client, auth Prisma service override)
- In plain English: Logging in happens before the system knows which tenant the user belongs to, so a tenant-scoped connection cannot find the user. Authentication code therefore uses a second database client with a stronger account.
- How GRC V2 uses it: `AuthPrismaService` is a second `PrismaClient` built from `MIGRATION_DATABASE_URL` (`apps/api/src/providers/prisma/auth-prisma.service.ts:1-35`). `AuthModule` registers `{ provide: PrismaService, useClass: AuthPrismaService }`, so inside that module every injection of `PrismaService` gets the elevated client; every other module keeps the restricted one (`apps/api/src/modules/auth/auth.module.ts:26`). The comment at the top of the class says it is for login, token lookup, password reset and invite acceptance. The test helper `seedDb` mirrors this for fixtures (`apps/api/test/utils/db.ts:3-8`).
- Why it was chosen: Cross-tenant lookups are needed before identity exists (resolve user by email, resolve tenant by host). Trade-off: the auth module runs outside RLS entirely, so every query in it must be correct by itself; this is the one place the "RLS as safety net" does not apply (section 04 covers the auth code).
- Interview answer: "Auth needs cross-tenant lookups before the user is known, so the auth module alone is wired to an elevated Prisma client by overriding the provider. All other modules use the restricted client under RLS."
- Related terms to learn next: Provider override, Privilege separation, Bootstrap problem, Service accounts.

## Schema design

### Prisma schema (also called: schema.prisma, model, code-first vs schema-first)
- In plain English: One file describes all tables, columns, relations and enums in Prisma's own language. Prisma generates the TypeScript client from it and generates the SQL for migrations by comparing it with the previous state.
- How GRC V2 uses it: `apps/api/prisma/schema.prisma` (1,525 lines, 42 models and 37 enums: enums at `schema.prisma:16-281`, models from `:283`). The generator is `prisma-client-js`; the datasource block has only `provider = "postgresql"` because Prisma 7 moved the connection URL into `prisma.config.ts` (`schema.prisma:3-9`, `prisma.config.ts:6-18`). Areas are separated by comment banners: tenancy, frameworks, control mapping, assessments, risks, billing, audit, policies, VAPT/AI. Comments carry design decisions, for example the hub-model rules above `MappingSetControl` (`schema.prisma:589-597`).
- Why it was chosen: A single typed source of truth. Trade-off: things Prisma's schema language cannot express (RLS policies, partial indexes, extensions) live in raw SQL outside it, so the schema file alone does not describe the full database.
- Interview answer: "Our schema is the Prisma file: models and enums generate both the typed client and the migrations. What Prisma can't express, such as RLS and partial indexes, we add as raw SQL in migrations."
- Related terms to learn next: Schema-first vs code-first, Migrations from schema diff, Type generation, Database introspection.

### Schema conventions (also called: UUID keys, camelCase columns, `@@map`, native types)
- In plain English: A set of habits applied to every table so the schema reads the same everywhere.
- How GRC V2 uses it:
  - Primary keys are UUIDs generated by the database, `@default(dbgenerated("gen_random_uuid()")) @db.Uuid` (`schema.prisma:284`).
  - Table names are snake_case plural through `@@map("tenants")` while Prisma field names stay camelCase and Postgres column names keep that camelCase (quoted identifiers such as `"tenantId"` in the SQL; `001_init_rls.sql:1-4` notes this).
  - Native types are explicit: `VarChar(n)` for bounded text, `Text` for long text, `Decimal(5,2)` for scores (`Assessment.score`, :671), `BigInt` for file sizes (`Evidence.fileSize`, :860), `DateTime` for timestamps, 26 `Json` columns, string and UUID arrays (`Risk.controlIds String[] @db.Uuid`, :907).
  - Every table has `createdAt @default(now())`; mutable tables also have `updatedAt @updatedAt` (23 occurrences). `@updatedAt` is filled in by the Prisma client, which is why the generated column has no database default (`mapping_sets.updatedAt TIMESTAMP(3) NOT NULL` in the migration).
  - Who made a row: `createdBy` UUID without a relation on many tables.
- Why it was chosen: UUIDs avoid guessable ids and let rows be created across services without a central counter (inferred). Trade-off: UUID keys are larger than integers and index less compactly; camelCase column names need quotes in hand-written SQL, which is why every policy uses `"tenantId"`.
- Interview answer: "We use database-generated UUID keys, snake_case table names mapped from Prisma models, explicit native types like Decimal and VarChar, and `createdAt/updatedAt` everywhere."
- Related terms to learn next: UUID v4 vs v7 ordering, Identifier quoting in Postgres, Numeric vs float, Timestamp with/without time zone.

### Enums (also called: Postgres enum type, Prisma enum)
- In plain English: An enum is a column that can only hold a fixed set of named values, such as an assessment status.
- How GRC V2 uses it: 37 Prisma enums become PostgreSQL `CREATE TYPE ... AS ENUM` types (`migrations/20260624113057_y/migration.sql:1-10`). Examples: `UserRole` with the 12 roles (`schema.prisma:22-35`), `AssessmentStatus` with the nine workflow states DRAFT → ... → CLOSED (`:83-93`), `TaskStatus`, `RiskStatus`, `AuditVerdict`. Some "status" fields are plain strings instead, for example `Tenant.status String @default("ACTIVE")` and `Organization.status` (`schema.prisma:288, 338`). The same enum names exist in `@grc/shared` for the front end (`packages/shared`).
- Why it was chosen: The database rejects invalid values and Prisma generates matching TypeScript types. Trade-off: adding a value is a migration (and removing one is harder), and enums that are mirrored in `@grc/shared` must stay in step by hand.
- Interview answer: "Statuses and roles are Postgres enums generated from Prisma enums, so invalid values are rejected by the database and typed in code. The cost is that changing an enum needs a migration."
- Related terms to learn next: Enum vs lookup table, `ALTER TYPE ADD VALUE`, State machine design, Shared types package.

### Relations and foreign keys (also called: `@relation`, referential actions, RESTRICT)
- In plain English: A relation says one table's column points at another table's row. A foreign key makes the database refuse a pointer to a row that doesn't exist, and a referential action says what to do when the target is deleted.
- How GRC V2 uses it: Relations such as `Organization → Tenant`, `Assessment → Framework`, `AssessmentAnswer → FrameworkQuestion` are declared with `@relation(fields: [...], references: [...])`. The schema contains no `onDelete` option, so Prisma's defaults apply; the generated SQL shows `ON DELETE RESTRICT` for required relations and `ON DELETE SET NULL` for optional ones (`20260624113057_y/migration.sql:651-723`). I found no `ON DELETE CASCADE` in any migration. Self-relations use named relations (`"ReAssessmentChain"` on `Assessment`, `"SourceControl"/"TargetControl"` on `ControlMapping`, `schema.prisma:545-558, 657-700`). Many cross-table user references (`createdBy`, `assignedTo`, `reviewedBy`) are bare UUID columns with no relation.
- Why it was chosen: `RESTRICT` pairs with soft delete: parents are marked deleted, not removed, so children never dangle (inferred). Trade-off: a hard delete of a parent with children fails; the cleanup code deletes children explicitly first (see Soft delete). Bare UUIDs avoid join clutter but leave integrity to the app, which is why `resolveIdMap` exists in section 02.
- Interview answer: "We rely on Prisma's default referential actions: required relations restrict deletes, optional ones set null. Combined with soft delete, rows don't disappear under their children."
- Related terms to learn next: Referential integrity, ON DELETE actions, Orphan rows, Soft references.

### Indexes and unique constraints (also called: index, composite unique, constraints as concurrency control)
- In plain English: An index makes a search on a column fast. A unique constraint makes the database refuse duplicates. A constraint is stronger than checking "does it exist?" in code because two simultaneous requests can both pass such a check.
- How GRC V2 uses it: 95 `@@index` and 11 `@@unique` declarations. Typical indexes are `[tenantId]`, `[organizationId]`, `[status]`, and composite ones with a descending sort for logs: `@@index([tenantId, createdAt(sort: Desc)])` on `activity_logs` and `audit_logs` (`schema.prisma:1227, 1303`), `@@index([userId, isRead, createdAt(sort: Desc)])` on notifications (:1266). Unique examples: `[email, tenantId]` on users (:419), `[assessmentId, questionId]` on answers (:736), `[frameworkId, code]` on domains and controls (:484, :509), `[controlId]` and `[mappingSetId, frameworkId]` on `MappingSetControl` (:611-612). The comment above that model says these enforce "a control belongs to at most one live Mapping Set" and "at most one control per framework per set" "as a real DB constraint, not application logic", and spec 34 says V1 enforced the same rule by read-then-write app logic that was racy (`spec/modules/34-control-mapping-engine.md:51-57`). The error filter turns a violated unique constraint (Prisma `P2002`) into HTTP 409 (section 02).
- Why it was chosen: The database is the only place that can guarantee uniqueness under concurrency. Trade-off: every extra index slows writes and uses space; `extension pg_trgm` is installed (`init.sql:14`) but I found no trigram index in the schema or migrations.
- Interview answer: "Business rules like 'one answer per question' are unique constraints in the database, not checks in code, so concurrent requests can't create duplicates. We index tenant, organization, status and date columns that our list queries filter and sort on."
- Related terms to learn next: B-tree indexes, Composite index column order, Race conditions, Index-only scans.

### Partial unique index (also called: unique where deletedAt is null, raw SQL in a migration)
- In plain English: A normal unique rule would stop you from ever re-creating a link after soft-deleting it. A partial unique index applies the rule only to rows that are still "live".
- How GRC V2 uses it: `evidence_links_active_unique` is unique on `(evidenceId, assessmentAnswerId)` only `WHERE "deletedAt" IS NULL` (`20260722080000_control_mapping_engine_hub_model/migration.sql:117-120`). The schema comment explains that Prisma has no syntax for a partial unique index, so it was added as raw SQL in the migration (`schema.prisma:624-626`). The Prisma model only declares ordinary `@@index` entries.
- Why it was chosen: Makes "reuse this evidence on this answer" idempotent (a second reuse is rejected) while allowing unlink and relink. Trade-off: the rule exists only in the migration SQL; regenerating the schema from the Prisma file would not recreate it.
- Interview answer: "For soft-deleted data a plain unique constraint blocks re-adding, so we use a partial unique index restricted to non-deleted rows, written as raw SQL because Prisma's schema can't express it."
- Related terms to learn next: Partial index, Soft delete pitfalls, Idempotent operations, Raw SQL in migrations.

### Soft delete (also called: deletedAt, logical delete)
- In plain English: Instead of removing a row, you stamp it with a deletion time and filter it out of normal queries. The data stays for audit and recovery.
- How GRC V2 uses it: A nullable `deletedAt` column on 25 models. Services set `deletedAt: new Date()` (16 places in `modules/`, for example `mapping-set.service.ts:331`) and every read adds `deletedAt: null` to the `where` (`assessments.service.ts:184`). `CLAUDE.md` states the rule "Never hard delete". Some "deactivations" were once soft deletes and were changed: migration `20260703061437_clear_deleted_at_for_deactivated_users` clears `deletedAt` for deactivated users, because hiding them from lists was wrong; deactivation is now only a status change (`migration.sql:1-8`).
- Why it was chosen: Compliance data must stay traceable, and `RESTRICT` foreign keys fit it. Trade-off: every query must remember `deletedAt: null` (RLS does not do it), unique constraints need the partial-index trick above, and tables only grow.
- Interview answer: "Business rows are soft deleted with a `deletedAt` timestamp, and every query filters on `deletedAt: null`. It keeps history for audits, at the cost of having to remember that filter and handle uniqueness carefully."
- Related terms to learn next: Archival, Partial indexes, Row-level audit, GDPR erasure.

### Hard deletes and retention jobs (also called: deleteMany, retention policy)
- In plain English: Soft delete is the rule, but a few places really remove rows: expired log data and rows that only exist as links.
- How GRC V2 uses it: I found six hard-delete calls in `modules/`: audit-log retention `auditLog.deleteMany` (`audit.service.ts:241`, cron `0 1 * * *`, days from `AUDIT_LOG_RETENTION_DAYS`, default 730), activity-log retention `activityLog.deleteMany` (`activity-log.service.ts:261`, cron at midnight), `mappingSetControl.deleteMany` when a mapping set is soft-deleted, in one transaction with the soft-delete update (`mapping-set.service.ts:329-332`), `mappingSetControl.delete` on removal of a member (:429), `controlMapping.delete` (`frameworks.service.ts:715`), and `user.delete` to roll back a just-created invited user when the invite email fails (`users.service.ts:850`). The first two also have their own reasoning in the code ("Permanently deleted ... older than N days").
- Why it was chosen: Logs are meant to expire; join rows have no meaning after their parent is soft-deleted, and a unique constraint would otherwise block re-use (inferred from the `@@unique([controlId])` comment). Trade-off: these tables are exceptions to the "never hard delete" rule in `CLAUDE.md`, justified one by one.
- Interview answer: "We soft delete business data. The exceptions are expiring log tables, which have scheduled retention jobs, and link rows or rollback cases where keeping them would block unique constraints."
- Related terms to learn next: Data retention, Table partitioning for logs, Right to erasure, Compensating actions.

### History and append-only tables (also called: audit trail table, history table, versioned rows)
- In plain English: To keep "what changed and when", you write a new row each time instead of overwriting the old state.
- How GRC V2 uses it: `RiskHistory` stores `previousState` and `newState` JSON plus `changeType` for each risk change (`schema.prisma:927-946`; written by `recordHistory`, `risks.service.ts:119-141`). `TaskAssignmentHistory` records reassignments (`schema.prisma:808-825`). `AuditLog` keeps `oldValues`, `newValues`, `actorEmail`, `ipAddress`, `requestId` and is described as "Append-only" (`schema.prisma:1277-1305`). `ActivityLog` is the readable activity feed with six indexes including `archivedAt`. Policies keep versions: `Policy.currentVersion` only advances when a `PolicyDocument` is approved and approved documents are never deletable (`schema.prisma:1318-1370`). Meaning and workflows: sections 05 and 06.
- Why it was chosen: Compliance products need to answer "who changed what". Trade-off: more writes, and old/new snapshots stored as JSON are flexible but not queryable by column.
- Interview answer: "We never overwrite history: risks and task assignments have history tables with previous and new state, and an audit log records every change with actor and request ID."
- Related terms to learn next: Event sourcing, Temporal tables, Change data capture, Audit logging.

### JSON columns and arrays (also called: Json, jsonb, Postgres arrays, denormalized data)
- In plain English: A JSON column holds a free-form object in one cell. It is flexible and avoids many tiny tables, but the database cannot check its inside the way it checks normal columns.
- How GRC V2 uses it: 26 `Json` fields such as `metadata`, `whiteLabelSettings` (tenant branding), `features` on `BillingPlan` (plan limits), `answerValue` on answers, `scoreBreakdown` on assessments, `previousState/newState` on history, `oldValues/newValues` on audit. There are also native arrays: `Risk.controlIds String[] @db.Uuid` and `Risk.tags String[]` (`schema.prisma:907, 911`). Quota checks read `features.maxOrgs` from the plan JSON (`billing.service.ts:74-76`).
- Why it was chosen: Different plans, frameworks and answer types have different shapes (inferred). Trade-off: no foreign keys, no constraints and weaker indexing inside JSON; arrays such as `controlIds` are not foreign keys either (spec 34 lists "array of business-key strings" as a V1 weakness fixed in the hub model).
- Interview answer: "We use JSON for genuinely variable data like plan features, answer values and change snapshots, and real tables with constraints for relationships like control mappings."
- Related terms to learn next: `jsonb` operators, GIN indexes, Schema on read, Normalization.

### Encrypted columns (also called: field-level encryption, ciphertext in text columns)
- In plain English: Sensitive text is encrypted in the application before it is saved, so a database dump shows unreadable text. The column is just a long `TEXT` that happens to hold ciphertext.
- How GRC V2 uses it: Columns marked `// encrypted` in the schema: `AssessmentAnswer.answerText` (:712), `Task.description` (:777), `Evidence.fileKey/fileName/textContent` (:858-863), `Risk.description/treatmentNotes` (:896, :905), `OrgIntegration.accessToken` (:981), `PolicyDocument.fileKey/fileName`, `Policy.description`. The service encrypts on write and decrypts on read (for example `decryptRisk` in `risks.service.ts:111-117`). The mechanism (AES-256-GCM, `iv:tag:cipher` format) is section 04. A consequence for the database: the database cannot search or filter these values; `docs/architecture/searchable-encryption-design-analysis.md` and spec 33 deal with that.
- Why it was chosen: Protection from anyone who can read the database but not the application key. Trade-off: no SQL `LIKE` or index on those fields, and the docs mention `pgcrypto` column encryption (`docs/architecture/overview.md`) while the code encrypts in Node.
- Interview answer: "Sensitive fields are encrypted in the application and stored as text. The database never sees plaintext, but we give up searching those columns."
- Related terms to learn next: Application-level vs database-level encryption, Key management, Searchable encryption, Tokenization.

### Self-referencing relation and version chain (also called: parent pointer, re-assessment chain)
- In plain English: A row can point to another row of the same table, so rows form a chain or tree: this assessment is a re-assessment of that one.
- How GRC V2 uses it: `Assessment.parentAssessmentId` with a named relation `"ReAssessmentChain"` and a `childAssessments` back-reference (`schema.prisma:671-694`), plus `reAssessmentType`. `getAssessmentHistory` walks up to the root with a depth limit of 50 to guard against a cycle, then fetches the whole chain with a recursive SQL query (`assessments.service.ts:1716-1761`). `Department` also has a parent (`departments_parentId_fkey`, `20260624113057_y/migration.sql:660`).
- Why it was chosen: A simple way to model "this is the next round of that assessment". Trade-off: the database does not prevent cycles, so the application guards depth (the code comment says "possible cycle in parentAssessmentId").
- Interview answer: "Re-assessments point to their parent with a self-reference. Reading the full history is a recursive query, and the walk has a depth limit as a guard."
- Related terms to learn next: Adjacency list, Closure table, Materialized path, Recursive CTE.

## Queries and transactions

### Prisma query patterns (also called: findMany, select, include, _count, groupBy)
- In plain English: The everyday forms of reading data through Prisma: pick rows with `where`, shape the result with `select` or `include`, count with `_count`, and summarise with `groupBy`.
- How GRC V2 uses it: Listing uses `findMany` with `where`, `skip`, `take`, `orderBy`, and `include` of related names and counts: `_count: { select: { answers, comments, tasks } }` (`assessments.service.ts:196-208`). Single record lookups use `findFirst` with the id plus `tenantId`, `organizationId` and `deletedAt: null`, rather than `findUnique`, so the extra scope filters can be applied (for example `assessments.service.ts:1722-1725`). Narrow reads use `select` (the JWT strategy selects only the needed user and tenant status fields, `jwt.strategy.ts:30-44`). Analytics use `groupBy` with `_count` and `_max` to get per-organization numbers in one query (`apps/api/src/modules/analytics/tenant-analytics.service.ts:150-171`).
- Why it was chosen: Typed results and scoped lookups with little code. Trade-off: `findUnique` accepts only unique fields so scoped lookups use `findFirst`; deep `include` trees can fetch more than needed.
- Interview answer: "We scope every lookup with tenant, organization and `deletedAt` using `findFirst`, trim columns with `select`, and use `groupBy` for dashboards so the database does the aggregation."
- Related terms to learn next: N+1 queries, Query logging, `select` vs `include`, Aggregations in SQL.

### Transactions (also called: transaction array, interactive transaction, atomicity)
- In plain English: A transaction groups several statements so they all succeed or all fail together.
- How GRC V2 uses it: Two Prisma forms. The array form `prisma.$transaction([q1, q2])` sends prepared queries together; it is used for count-plus-list pages (section 02) and short multi-write steps, for example locking all answers and moving the assessment to SUBMITTED in one go (`assessments.service.ts:692-700`). The callback form `$transaction(async (tx) => {...})` is used when later steps depend on earlier results: creating a tenant and its first subscription together (`tenants.service.ts:67-90`; the comment explains a failure would otherwise leave an orphaned tenant and block retrying the same slug), feedback comments plus the tasks they create (`assessments.service.ts:824+`), unlocking answers for remediation (`:1013-1020`), framework duplication (`frameworks.service.ts:880`), mapping-set creation (`mapping-set.service.ts:135`). There are about 40 transaction uses in total. The tenant-context helpers are transactions too (above).
- Why it was chosen: Keeps multi-row business changes consistent. Trade-off: long transactions hold connections (the job helper has a 5-minute timeout); Prisma defaults to PostgreSQL's read-committed isolation and no code here raises it (inferred; I found no isolation option in the calls).
- Interview answer: "Multi-step writes that must succeed together, like creating a tenant with its subscription, run in a Prisma transaction. For pages we batch count and list, and for dependent steps we use the interactive form."
- Related terms to learn next: ACID, Isolation levels, Deadlocks, Optimistic vs pessimistic locking.

### Raw SQL with Prisma (also called: $queryRaw, Prisma.sql, parameterized queries)
- In plain English: Sometimes the ORM's helpers are not enough and you write SQL yourself. Prisma's tagged-template form turns `${value}` into safe query parameters rather than gluing strings together.
- How GRC V2 uses it: Five raw query sites plus context calls. The health check `SELECT 1` (`health.controller.ts:22`); the recursive assessment history (`assessments.service.ts:1742`) with `${rootId}::uuid`; three analytics queries in `tenant-analytics.service.ts:139, 575, 825` built with `Prisma.sql`, `Prisma.join(orgIds)` and `Prisma.empty` to add an optional filter fragment safely (`:136-146`). The tenant-context code uses `$executeRaw` with a tagged template (`tenant-context.helper.ts:24-25`). The seed script uses `$executeRawUnsafe` to run `SET LOCAL app.tenant_id = '<id>'` with ids it created itself (`seed.ts:60, 177`).
- Why it was chosen: Window and recursive queries and `DISTINCT ON` have no Prisma helper. Trade-off: raw queries are not type-checked against the schema and use quoted column names; `$executeRawUnsafe` is the one form that does not parameterize, kept to the seed.
- Interview answer: "Where Prisma's API can't express the query, such as a recursive history walk or latest-row-per-group, we use tagged-template raw SQL so values are parameters, and we keep the number of raw queries small."
- Related terms to learn next: SQL injection, Prepared statements, `Prisma.sql` fragments, Type-safe SQL.

### Recursive query and DISTINCT ON (also called: WITH RECURSIVE, CTE, latest row per group)
- In plain English: A recursive query repeatedly joins a table to its own earlier result to follow a chain. `DISTINCT ON (x)` keeps only the first row per `x` after sorting, which is a short way to get "the newest report per organization".
- How GRC V2 uses it: `WITH RECURSIVE chain AS (...)` starts at the root assessment and joins children by `parentAssessmentId`, then left-joins `assessment_reports` for verdict and date (`assessments.service.ts:1742-1758`). The tenant dashboard uses `SELECT DISTINCT ON (ar."organizationId") ... ORDER BY ar."organizationId", ar."reportDate" DESC` to get each organization's latest FINAL report (`tenant-analytics.service.ts:139-146`).
- Why it was chosen: One query instead of a loop of round trips. Trade-off: `DISTINCT ON` is PostgreSQL-specific, so those queries are not portable to another database.
- Interview answer: "For the re-assessment history we use a recursive CTE, and for 'latest report per organization' a Postgres `DISTINCT ON`. Both return in one query what would otherwise be many."
- Related terms to learn next: Common table expressions, Window functions (`ROW_NUMBER`), Query plans, Portable SQL.

## Migrations and data changes

### Prisma Migrate (also called: migrations, migrate dev, migrate deploy, migration lock)
- In plain English: A migration is a SQL file that moves the database schema from one version to the next. Prisma generates these files from your schema changes and remembers which ones ran, in order.
- How GRC V2 uses it: 25 timestamped folders under `apps/api/prisma/migrations/`, each with a `migration.sql` (first `20260624113057_y`, the full baseline of 762 lines, then feature steps like `..._create_policies`, `..._create_vapt_reports`, latest `20260917065543_create_vapt_analyses_and_ai_token_usages`) and `migration_lock.toml`. Developers run `prisma migrate dev` locally (`package.json` script `db:migrate`, `docs/development/getting-started.md:35`); servers run `prisma migrate deploy` (`db:migrate:prod` script uses `MIGRATION_DATABASE_URL`, root `package.json:20`). The CLI always connects with the elevated URL (`prisma.config.ts:16-18`). `prisma migrate reset` is `db:reset`.
- Why it was chosen: Versioned, repeatable schema history that the delivery pipeline can apply (below). Trade-off: the baseline folder is named `_y` (a placeholder name) and later changes sometimes go in as data-fix or drift-repair migrations; migration names are the only history.
- Interview answer: "Schema changes are Prisma migrations: `migrate dev` generates them locally and `migrate deploy` applies them in the pipeline using an elevated database role."
- Related terms to learn next: Shadow database, Migration squashing, Down migrations, Expand/contract migrations.

### Hand-written RLS migrations (also called: SQL migration files, idempotent policy scripts)
- In plain English: Row-level security policies are not part of Prisma's schema language, so the team wrote them as plain SQL files next to the generated migrations.
- How GRC V2 uses it: Eight files sit loose in the migrations folder: `001_init_rls.sql` (enable RLS, policies, role grants), `002_audit_features_rls.sql`, `003`–`005` (platform-bypass fixes for users, organizations, subscriptions), `006_add_notifications_rls.sql`, `007_fix_org_scope_rls.sql`, `008_add_org_scope_rls.sql`. Each starts with `DROP POLICY IF EXISTS` and then `CREATE POLICY`, so they are safe to re-run, and headers explain the bug that led to the file. Later tables put their own `ENABLE ROW LEVEL SECURITY` and `CREATE POLICY` inside normal timestamped migrations. Two facts about applying them: Prisma Migrate applies migration folders, and I found no step in compose, the Dockerfile, CI or scripts that runs the `00x_*.sql` files; only docs and specs refer to them. A comment in the control-mapping migration says the org-scoped 007 shape "is not live" at that time (`20260722080000_.../migration.sql:199-201`), so what is applied depends on who ran which file by hand. The current `002` file uses the quoted `"tenantId"` column; the gap-fill spec describes an earlier version that referenced a nonexistent `tenant_id` column (`spec/modules/gap-fill/gapfill-rls-security-fixes.spec.md:24`), and `008` re-creates those four policies with the org-scope check.
- Why it was chosen: Prisma's schema cannot express policies, so SQL is needed. Trade-off: the order and application of the loose files is manual and not tracked by Prisma's migration table, so a database's policy state is not obvious from the migration history; the e2e test C-series checks the behaviour instead.
- Interview answer: "Policies are plain SQL migrations written to be re-runnable. Because Prisma's migration history doesn't track the loose files, we verify the effective isolation with tests that query the database directly as the app role."
- Related terms to learn next: Migration ordering and tracking, Drift detection, Idempotent DDL, Policy testing in CI.

### Idempotent migrations and schema drift (also called: IF NOT EXISTS, drift repair)
- In plain English: Drift is when a database no longer matches what its migration history says (someone used a shortcut like `db push` or patched by hand). An idempotent migration can run safely on both a drifted and a clean database.
- How GRC V2 uses it: `20260811120000_fix_task_question_id_and_missing_unique_constraints` repairs drift: the header says some changes existed in `schema.prisma` and on databases built by `prisma db push` but were never committed as a migration, which caused "column tasks.questionId does not exist" 500 errors on `GET /api/v1/tasks`. Every statement uses `IF NOT EXISTS` style guards, because "Prisma does not run a migration file in a transaction, so a non-idempotent statement ... leaves a half-applied migration behind (P3018)" (`migration.sql:1-12`). It also dedupes `billing_plans` by name before adding a unique index.
- Why it was chosen: Several databases were in unknown states. Trade-off: the migration is more defensive and longer than a plain `ALTER TABLE`.
- Interview answer: "When databases had drifted, we wrote a repair migration with `IF NOT EXISTS` guards so it works whether or not the change had already been applied by hand."
- Related terms to learn next: Schema drift, `db push` vs migrations, P3018 failed migrations, Baselining.

### Data migration with window functions (also called: dedupe, ROW_NUMBER OVER PARTITION BY)
- In plain English: To remove duplicate rows you rank rows inside each group of duplicates, keep the first, move everything that pointed at the others onto it, and delete the extras.
- How GRC V2 uses it: `20260911045744_dedupe_and_unique_framework_taxonomy` removes duplicate framework domains, controls and questions that re-running the seed with `.create()` had produced, then adds the unique constraints that the seed's `upsert` calls rely on. It ranks with `ROW_NUMBER() OVER (PARTITION BY "frameworkId", code ORDER BY id)`, picks "winner" and "loser" rows, remaps foreign keys with `UPDATE ... FROM winners`, and deletes conflicting child rows instead of parents (`migration.sql:1-40`). A smaller data fix, `20260703061437`, clears `deletedAt` on deactivated users.
- Why it was chosen: Constraints can only be added after the data is clean. Trade-off: data-changing migrations are hard to reverse and depend on the data at that moment.
- Interview answer: "To add a unique constraint to dirty data, we ranked duplicates with `ROW_NUMBER`, re-pointed foreign keys to the surviving row, deleted the rest, then added the constraint."
- Related terms to learn next: Window functions, Data backfills, Expand/contract, Safe deploys of destructive migrations.

### Seed script (also called: prisma db seed, upsert, idempotent seed)
- In plain English: A seed script puts starting data into a fresh database, such as the platform tenant and standard frameworks. Written with `upsert` (update-or-insert) it can run repeatedly without creating duplicates.
- How GRC V2 uses it: `apps/api/prisma/seed.ts` (703 lines), wired in `prisma.config.ts:12-15` and `package.json` (`prisma.seed`). It creates the SYSTEM tenant, a platform super admin and demo tenants, organizations and users with hashed passwords, then global frameworks (ISO 27001, SOC 2, NIST CSF, GDPR, PCI DSS, HIPAA, ...) with fixed ids, all through `upsert` (`seed.ts:16, 232-249`). RLS-protected writes happen inside a transaction after `SET LOCAL app.tenant_id` (`:55-60`, `:177`). The seed creates its own client from `DATABASE_URL` with the `PrismaPg` adapter (`:6-8`). In the pipeline it runs after migrations only when `RUN_SEED=true` (`app-compose.yml:30-35`).
- Why it was chosen: Repeatable bootstrapping. Trade-off: `upsert` is idempotent only when the natural key is unique; that is why the dedupe migration above was needed (the seed once used `.create()`).
- Interview answer: "The seed uses upserts with fixed ids so it can run on every deploy safely, and it sets the tenant context in a transaction when it writes to RLS-protected tables."
- Related terms to learn next: Idempotency, Test fixtures vs seed data, Reference data management, Natural keys.

### Backfill script (also called: one-off data fix, dry run by default)
- In plain English: A backfill script fixes existing rows after a code change. A "dry run" prints what would change without writing it.
- How GRC V2 uses it: `apps/api/prisma/scripts/backfill-xss-sanitize.ts` (npm script `backfill:xss-sanitize`) re-applies the HTML stripper to text fields that were stored before input sanitisation existed (tenant names, branding text, plan names, user first names, organization names, evidence names). It defaults to a dry run and writes only with `--apply` (`:35, :151`). Platform-level tables are processed without tenant context; tenant tables are processed per tenant inside a transaction that sets `app.tenant_id` (`:113`). It imports `stripHtmlValue` from the DTO decorator so it uses the same logic as the live code (`:4`). The sanitisation itself is section 04.
- Why it was chosen: Safe, reviewable one-off change, using the same code as the fix. Trade-off: it is a script outside the migration history, so nothing records whether it was run.
- Interview answer: "For one-off fixes to existing data we write a script that defaults to a dry run and reuses the production sanitizer, and handles RLS by processing each tenant in its own context."
- Related terms to learn next: Data backfill, Dry-run pattern, Idempotent scripts, Migration vs script.

### Database initialization script and extensions (also called: init.sql, pgcrypto, uuid-ossp, pg_trgm)
- In plain English: A small SQL file run once when a new database server is created, to create roles and switch on extensions (optional add-ons).
- How GRC V2 uses it: `apps/api/prisma/init.sql` creates the `grc_app` user, grants table privileges, and runs `CREATE EXTENSION IF NOT EXISTS` for `pgcrypto`, `pg_trgm` and `uuid-ossp` (`init.sql:7-15`). The local compose file mounts it into the Postgres image's init folder (`local-infra.yml:17`). UUID defaults use `gen_random_uuid()` (available through `pgcrypto`, built in since PostgreSQL 13). The spec note says `pg_trgm` is for text search (`spec/infrastructure/database.md`), but no trigram index exists in the repo.
- Why it was chosen: Roles and extensions are cluster-level and don't belong in Prisma migrations. Trade-off: it only runs on first container start, so existing servers need the same steps by hand.
- Interview answer: "Cluster-level setup like the app role and extensions lives in an init script that runs once when the Postgres container is created. Schema changes go through migrations."
- Related terms to learn next: Postgres extensions, Docker entrypoint init scripts, Roles and grants, Infrastructure as code.

### Migration run in delivery (also called: migrator job, compose profile)
- In plain English: Schema changes must be applied before the new API code starts, by something that is not part of the always-on app.
- How GRC V2 uses it: A `migrator` service runs `npx prisma migrate deploy`, then the seed only if `RUN_SEED=true`, in the same API image (`app-compose.yml:21-35`, `local-compose.yml:104-117`). It sits behind the `migrate` compose profile "ON PURPOSE: it must never be part of a plain `up`" (`app-compose.yml:19-20`). The deploy workflow pulls and runs that profile before the app starts (`.github/workflows/deploy.yml:255-261`). Delivery detail is section 06.
- Why it was chosen: Schema changes are an explicit step, not a side effect of restarting. Trade-off: a deploy that skips the profile leaves the schema behind the code.
- Interview answer: "Migrations run as a one-shot job in the deploy pipeline using the elevated database URL, before the API containers start, and never as part of a normal restart."
- Related terms to learn next: Expand/contract deployments, Zero-downtime migrations, Release ordering, Docker Compose profiles.

---

# Part 3 — Quick reference

**The three pieces that make RLS work in this app**
1. `TenantContextInterceptor` puts tenant and organization into `AsyncLocalStorage` (HTTP only; platform roles skipped).
2. `TenantAwarePool.connect()` copies them into `app.tenant_id` / `app.organization_id` on the checked-out connection.
3. Policies compare each row's `"tenantId"` / `"organizationId"` to those settings. Background work uses `withTenantContext` / `withTenant` instead of 1 and 2.

**What an empty setting means**
| Setting | Meaning in a policy |
|---|---|
| `app.tenant_id = ''` | Platform role (bypass clause) on tables that have it; nothing visible on tables that don't |
| `app.organization_id = ''` | Tenant-wide role: sees all organizations of the tenant |
| both set | ORG role: sees only its organization |

**Files to remember**
| Topic | File |
|---|---|
| Schema | `apps/api/prisma/schema.prisma` |
| First RLS, role grants | `apps/api/prisma/migrations/001_init_rls.sql` |
| Platform bypass fixes | `003`, `004`, `005`, `006` |
| Org-scope RLS | `007`, `008` |
| Hub model + partial index + FORCE | `migrations/20260722080000_control_mapping_engine_hub_model/migration.sql` |
| Tenant-aware pool | `apps/api/src/providers/prisma/prisma.service.ts` |
| Job/transaction tenant helpers | `apps/api/src/common/helpers/tenant-context.helper.ts` |
| Elevated auth client | `apps/api/src/providers/prisma/auth-prisma.service.ts` |
| CLI config (elevated URL, seed) | `apps/api/prisma.config.ts` |
| RLS tests | `apps/api/test/rls-enforcement.e2e-spec.ts` |

**Patterns to name in an interview**
- Shared-schema multi-tenancy + RLS as a second layer behind the app filters.
- Session variables set per connection from request context (pool subclass) and per transaction for jobs.
- Platform-bypass and org-scope policy idioms; split read/write policies for global data.
- Least-privilege runtime role, elevated migration role, and a separately wired elevated client for auth.
- Soft delete with `RESTRICT` foreign keys; history tables; constraints (including a partial unique index) for concurrency-safe rules.
- Raw SQL only where needed (recursive CTE, `DISTINCT ON`), always parameterized.
- Idempotent migrations, window-function dedupe, upsert seed, dry-run backfill, migrator job behind a compose profile.

**Known patterns deliberately not used (trade-offs, not defects)**
- No database-per-tenant or schema-per-tenant; one shared schema.
- No `ON DELETE CASCADE` anywhere; deletes are soft or explicit.
- No database triggers, stored functions or partitioned tables in the migrations (the database spec sketches partitioning for `audit_logs`; it is not in the migration files).
- No foreign keys on `tenantId` for most tables, and RLS is not part of the Prisma schema.
- No cursor pagination or raised transaction isolation levels.
- No central tracking of the hand-written RLS SQL files in Prisma's migration table.


---

# 04 — Authentication, authorisation and security

Source read: `/home/rohankarmacharya/Documents/grcv2`, branch `grc/learning-guide` (from `dev`), commit `ffc0249`. Backend folder: `apps/api/`. Paths below are relative to the repo root.

What this section covers: how users prove who they are (login, tokens, 2FA, invites, password reset), how the API decides what they may do (roles, tenant and organization scoping), and how data and input are protected (encryption, signed download links, sanitising, redaction). Section 02 showed where guards and the throttler sit in the request; section 03 showed how the database enforces tenant isolation. This section is the application-level security.

Reading tip: two files hold most of it: `apps/api/src/modules/auth/auth.service.ts` (895 lines, everything about sign-in) and `apps/api/src/providers/encryption/encryption.service.ts` (108 lines). The e2e tests in `apps/api/test/` are a good second source because each test names the attack it checks.

---

# Part 1 — Worked examples

## 1A. A login with 2FA, a protected call, and a token refresh

Take a TENANT_ADMIN named Sam on `vairav.getgrc.tech` (a tenant subdomain) with 2FA switched on.

**Step 1 — `POST /api/v1/auth/login`.** The route is `@Public()` (no token needed) and rate-limited to 5 per 60 seconds, keyed by IP + tenant host + email (`apps/api/src/modules/auth/auth.controller.ts:37-47`). The controller passes the tenant host header (`X-Tenant-Host`, or the request hostname) to the service (:50).

**Step 2 — which tenant?** `AuthService.resolveTenant(host)` looks for a tenant whose `customDomain` equals the host, then one whose `slug` equals the first label of the host, and otherwise falls back to the SYSTEM tenant (`auth.service.ts:883-895`).

**Step 3 — find the user and check the password.** The service looks up `email + tenantId + deletedAt null` (:124), returns the same generic "Invalid credentials" whether the user is missing or has no password (:129-131), refuses a locked account with HTTP 429 (:134-141), then compares the password with bcrypt (:143). A wrong password increments `loginAttempts`; the fifth failure sets `lockedUntil` 15 minutes ahead (:144-162, constants in `auth.constants.ts:2-3`).

**Step 4 — account checks.** Email must be verified, status must not be SUSPENDED or DEACTIVATED, and the tenant must be ACTIVE (:165-189).

**Step 5 — 2FA fork.** Because Sam has 2FA on, no real tokens are issued yet. The server signs a 5-minute "challenge" JWT containing `{ sub, tenantId, phase: '2fa-pending' }` and returns `{ requires2FA: true, twoFactorToken }` (:191-199).

**Step 6 — `POST /api/v1/auth/login/verify-2fa`.** Sam sends the challenge token plus the 6-digit code from their authenticator app. The service verifies the challenge signature and its `phase` (:245-260), reloads the user, repeats the status/tenant checks and the lockout check (:262-290), decrypts the stored TOTP secret and verifies the code with a ±30-second tolerance (:292-293). A wrong code uses the same failure counter as a wrong password (:295-316). On success it resets the counter and calls `generateTokens` (:318-325).

**Step 7 — tokens.** `generateTokens` signs an access JWT (15 minutes by default) with `sub`, `tenantId`, `tenantSlug`, `organizationId`, `departmentId`, `role`, `email` (`auth.service.ts:809-831`). It also creates a refresh token: a random UUID shown to the client once and stored as a SHA-256 hash with a 30-day expiry (:833-844).

**Step 8 — a protected call.** Sam calls `GET /api/v1/users`. `JwtAuthGuard` verifies the signature and expiry, then `JwtStrategy.validate` re-reads the user from the database, rejects deleted/suspended/deactivated users and suspended tenants, and returns a fresh `{ id, tenantId, organizationId, departmentId, role, email }` that becomes `request.user` (`apps/api/src/modules/auth/strategies/jwt.strategy.ts:28-60`). The role comes from the database, not from the token. `RolesGuard` then checks `@Roles(...)` (section 02).

**Step 9 — token expires, refresh.** The client sends the refresh token to `POST /auth/refresh` (10 per minute). The service finds it by hash (with a fallback for old raw tokens), rejects it if it was already revoked and, in that case, revokes all of that user's tokens (reuse detection), rejects expired tokens and inactive users, revokes the presented token, and issues a brand-new pair (`auth.service.ts:362-402`).

An e2e test proves the interesting parts: a role downgrade takes effect on the next request with the same unexpired access token (B10), a reused refresh token is rejected and the newly rotated one is revoked as well (B9), and a refresh token stays bound to its user whatever `X-Tenant-Host` is sent (B3) (`apps/api/test/token-session-binding.e2e-spec.ts:58,103,120`).

## 1B. One permission check: "can a Tenant Admin set a Tenant Owner's password?"

This is a real hole that was found, fixed and recorded as spec 49 (`spec/modules/49-user-management-privilege-escalation-remediation.md`). The story shows how authorisation is layered.

1. Route level: `POST /users/:id/set-password` is guarded by `@Roles('ORG_ADMIN')`, which means "level 40 or higher" (`apps/api/src/common/guards/roles.guard.ts:28-38`). A TENANT_ADMIN (level 70) passes.
2. The original bug: the service only checked tenant scope and target status, never the actor's rank against the target's, so a TENANT_ADMIN could set the password of a TENANT_OWNER (level 80). Spec 49 calls it a confirmed account-takeover path.
3. The fix: the service now rejects acting on a higher-ranked user.

```ts
// apps/api/src/modules/users/users.service.ts:870-873
if (roleLevel(user.role) > roleLevel(actorUser.role)) {
  throw new ForbiddenException('You cannot set the password of a user with a higher role than your own');
}
```

4. The same rule guards `adminResetPassword` (:899), `changeRole` for both the target's current role and the role being assigned (:370-377), `changeRolePlatform` (:739-746), deactivate (:430) and reactivate (:473). Admin password endpoints also refuse to act on yourself (:864-868).
5. Role changes revoke the target's sessions at the same time (`changeRole` runs the update and `revokeAllRefreshTokens` in one transaction, :379-385, helper at :926-931).

Lesson: a role guard answers "is this kind of user allowed to call this endpoint?". A second question, "is this user allowed to act on this particular record or person?", has to be answered in the service.

---

# Part 2 — Concepts

## Who are you? (authentication)

### Authentication vs authorisation (also called: authn / authz, identity vs permission)
- In plain English: Authentication proves who you are (a password, a code, a token). Authorisation decides what that identity may do. They are two separate steps and fail with different HTTP codes: 401 for "not logged in or token not valid", 403 for "logged in but not allowed".
- How GRC V2 uses it: Authentication is `JwtAuthGuard` + `JwtStrategy` (401 with messages such as "Token has expired", `apps/api/src/common/guards/jwt-auth.guard.ts:31-55`). Authorisation is `RolesGuard` (403 with "Insufficient permissions", `roles.guard.ts:20-46`), plus checks inside services (hierarchy and tenant/organization scope). The `Authorization: Bearer <JWT>` header is the only credential on normal calls; Swagger documents it as a bearer scheme (`main.ts:121-126`).
- Why it was chosen: Standard split in Nest: guards for both, services for object-level rules. Trade-off: object-level authorisation cannot be done by a guard alone because the guard does not know which record the request will touch, so it is repeated in each service.
- Interview answer: "We authenticate with a JWT guard and authorise in two layers: a role guard on the route, and tenant, organization and rank checks inside the service where the record is known."
- Related terms to learn next: 401 vs 403, OAuth 2.0 and OIDC, Session vs token, Object-level authorisation.

### JWT access token (also called: bearer token, JWT, Passport JWT strategy)
- In plain English: A JSON Web Token is a signed string holding a few facts (user id, tenant, role, expiry). The server signs it with a secret key; anyone can read it but nobody can change it without the key. The client sends it on every request instead of a username and password.
- How GRC V2 uses it: Signing with `@nestjs/jwt`: `JwtModule.registerAsync` reads `JWT_SECRET` and a 15-minute default expiry from `JWT_EXPIRES_IN` (`apps/api/src/modules/auth/auth.module.ts:12-19`); the payload is built in `generateTokens` (`auth.service.ts:809-831`). Checking with Passport: `JwtStrategy` uses `passport-jwt`, takes the token from the `Authorization: Bearer` header, rejects expired tokens (`ignoreExpiration: false`) and verifies against the same secret (`jwt.strategy.ts:20-25`). The same secret also signs the short 2FA challenge token (:192-196). A shared secret means a symmetric signature; the code sets no asymmetric key pair. The e2e test `B2` edits the `tenantId` claim and re-encodes without the secret and expects a 401, `B8` expects a 401 for an expired token (`token-session-binding.e2e-spec.ts:47,93`).
- Why it was chosen: The overview table says "JWT (short-lived) + Refresh token. Stateless API, supports multiple devices" (`docs/architecture/overview.md`, decisions table). Trade-off: a stateless token cannot be recalled before it expires, which is why the strategy also re-reads the user on each request (next concept).
- Interview answer: "Access tokens are short-lived signed JWTs, 15 minutes by default, carrying user, tenant, organization and role. A refresh token mints new ones, so a stolen access token has a short life."
- Related terms to learn next: JWT structure (header, payload, signature), HS256 vs RS256, Token expiry, Claims.

### Re-checking the user on every request (also called: stateful validation of a stateless token)
- In plain English: A JWT says "this was true when it was issued". If the user is suspended a minute later, the token still looks valid. To avoid that, the server looks the user up again on each request and trusts the database over the token.
- How GRC V2 uses it: `JwtStrategy.validate(payload)` runs a `findFirst` on `users` by `sub` with `deletedAt: null`, selecting status, tenant status, tenant, organization, department and role (`jwt.strategy.ts:28-44`). It throws 401 "Account not found", "Account is inactive" (SUSPENDED or DEACTIVATED) or "This organization has been suspended" (tenant not ACTIVE) (:46-58), and returns the database values, not the token's claims, as `request.user` (:60-67). So demoting a user takes effect immediately (test B10). `JwtStrategy` is a provider of `AuthModule`, so its `PrismaService` injection resolves to the elevated `AuthPrismaService` (section 03), and it can look up the user before any tenant context exists.
- Why it was chosen: Instant effect of role changes and suspensions. Trade-off: one database read per authenticated request, and the token's claims (`role`, `organizationId`) are effectively hints rather than the source of truth.
- Interview answer: "The JWT is only used to identify the user. On every request we reload the user and tenant status from the database, so suspensions and role changes apply instantly even though the token is still valid."
- Related terms to learn next: Token revocation lists, Session invalidation, Caching user lookups, Stateless vs stateful auth.

### Refresh token (also called: opaque token, rotation, refresh token reuse detection)
- In plain English: A refresh token is a long-lived secret used only to get a new access token. "Rotation" means every use gives you a new refresh token and kills the old one. If someone presents an old one again, that is a sign it was stolen.
- How GRC V2 uses it: The refresh token is not a JWT; it is a random UUID (`uuidv4()`, `auth.service.ts:833`). The `refresh_tokens` table stores `token` (hash), `expiresAt`, `revokedAt` (`apps/api/prisma/schema.prisma:426-437`). On `refresh`, the current token is revoked and a new pair is issued (:362-402). If the presented token is already revoked, all of that user's tokens are revoked and the request fails with "Refresh token reuse detected" (:370-380). Expiry is `JWT_REFRESH_EXPIRES_IN` days, default 30 (:838-841); `JWT_REFRESH_SECRET` exists in `.env.example` but is not read by the code, because refresh tokens are opaque. Logout revokes by hash or raw value (:406-420).
- Why it was chosen: A database-backed token can be revoked, unlike a JWT. Reuse detection limits damage from a leaked token. Trade-off: the refresh endpoint needs a database lookup and a write, and reuse detection means a client that retries a refresh after a network failure can lock itself out of all sessions.
- Interview answer: "Refresh tokens are random values stored hashed in the database. Each use rotates the token, and reusing a revoked one revokes the whole family of that user, which is how we detect theft."
- Related terms to learn next: Refresh token rotation, Token families, Sliding sessions, Device sessions.

### Hashing tokens with SHA-256 (also called: one-way hash, token at-rest protection)
- In plain English: A hash is a fingerprint of a value; you cannot turn the fingerprint back into the value. Storing a fingerprint means that someone who steals the database cannot use the tokens in it. Because the tokens are long and random, a fast hash is enough.
- How GRC V2 uses it: `EncryptionService.hash(value)` returns `sha256(value)` in hex (`apps/api/src/providers/encryption/encryption.service.ts:85-87`). The code comment says why: it is for "high-entropy opaque tokens ... that only ever need an exact-match lookup, never recovery — unlike bcrypt, this is deterministic so it still supports a direct DB lookup by hash". It hashes refresh tokens (`auth.service.ts:837`) and the invite/verify/reset token stored in `User.inviteToken` (:103, :472). Tokens issued before hashing existed are stored raw; lookups try the hash first and then the raw value, and sessions "self-migrate" on their next rotation (:846-863, :866-880).
- Why it was chosen: Deterministic hashing allows `WHERE token = hash(input)` lookups, which bcrypt (salted) does not. Trade-off: SHA-256 alone is too fast for low-entropy secrets like passwords, which is why passwords use bcrypt instead.
- Interview answer: "Passwords get bcrypt because they're guessable and need a slow salted hash. Refresh and email tokens are 128-bit random values, so a plain SHA-256 is enough and lets us look them up by hash."
- Related terms to learn next: Salting, Preimage resistance, HMAC, Entropy.

### Password hashing with bcrypt (also called: adaptive hash, cost factor, password policy)
- In plain English: Passwords must never be stored. Bcrypt turns a password into a hash with a random salt and is deliberately slow, so guessing millions of passwords from a stolen database takes a long time. The "cost" number sets how slow.
- How GRC V2 uses it: `BCRYPT_ROUNDS = 12` is one constant for the whole API (`apps/api/src/common/constants/security.constants.ts:2`), used by register, reset password, accept invite, admin set-password and the seed (`auth.service.ts:89, 495, 558`; `users.service.ts:76, 587, 806, 879`; `prisma/seed.ts`). Checking uses `bcrypt.compare` (:143). The password rule lives in the DTO: at least 12 characters and `PASSWORD_REGEX` (upper, lower, digit, symbol) from the shared package (`apps/api/src/modules/auth/dto/register.dto.ts:11-16`, `packages/shared/src/utils/constant.ts:2`). The hash column is nullable until an invited user sets a password (`User.passwordHash String?`, `schema.prisma:394`).
- Why it was chosen: Standard, library-backed adaptive hashing. Trade-off: each login costs real CPU time at cost 12 (typically a few hundred milliseconds; not measured here); this is part of why login is rate limited.
- Interview answer: "Passwords are hashed with bcrypt at cost 12 and never logged or returned. The rules, 12 characters with mixed classes, are enforced in the DTO so every route that sets a password shares them."
- Related terms to learn next: Argon2, scrypt, Pepper, Password breach checks.

### Account lockout (also called: failed login counter, brute-force protection)
- In plain English: After several wrong passwords, the account is blocked for a while, so an attacker can't keep guessing.
- How GRC V2 uses it: `User.loginAttempts` and `User.lockedUntil` columns (`schema.prisma:402-403`). Five failures (`MAX_LOGIN_ATTEMPTS`) lock for 15 minutes (`LOCKOUT_MINUTES`) (`auth.constants.ts:2-3`). The lock is checked before the password is compared and returns HTTP 429 (`auth.service.ts:134-141`). The 2FA step uses the same counters ("shared counter with password failures", :281-290, :295-316). A success resets both (:200-204, :318-322). The lockout is per `(email, tenantId)`: the user lookup includes the tenant, so failing on one tenant does not lock the same email on another (e2e G1, `session-lockout-ratelimit.e2e-spec.ts:21`). Reset password also clears it (:500-506).
- Why it was chosen: Simple, database-backed and visible to admins. Trade-off: an attacker who knows an email can deliberately lock that user out for 15 minutes; the per-account counter is paired with a per-IP throttle (next concept) to limit that.
- Interview answer: "Five wrong passwords or 2FA codes lock the account for 15 minutes, and the counter is per email and tenant. It is checked before the password comparison."
- Related terms to learn next: Credential stuffing, CAPTCHA, Progressive delays, Lockout DoS.

### Rate limiting for security (also called: throttle, per-route limits, composite tracker)
- In plain English: Besides a global limit (section 02), sensitive routes get tighter limits. The "tracker" decides what counts as one client: by default the IP; here, for login, IP + tenant host + email.
- How GRC V2 uses it: 5 requests per minute for register, login and forgot-password, 10 per minute for refresh and accept-invite (`auth.controller.ts:31,45,67,89,114`). Login's `getTracker` returns `ip:tenantHost:email`, deliberately using the raw host string rather than a database lookup so the check stays cheap (`common/helpers/login-throttle-tracker.helper.ts:1-19`). Its comment says it matches the lockout key so that "5 failed attempts locks the account ... and 5 requests/60s also trips the throttle" (`auth.controller.ts:38-44`). The 429 test checks a sixth request returns 429 with a `Retry-After` header (G2, `session-lockout-ratelimit.e2e-spec.ts:50`). The verify-2fa, reset-password and verify-email routes carry no `@Throttle` of their own, so the global default applies to them; the verify-2fa route is additionally protected by the shared lockout counter.
- Why it was chosen: Two independent defences against guessing: per-account and per-client. Trade-off: counters live in Redis (section 02), so the limiter depends on Redis; IP-based keys can be shared by many users behind one address.
- Interview answer: "Login is limited to five attempts per minute per IP, tenant and email, and the account locks after five failures. The two controls reinforce each other and use different keys."
- Related terms to learn next: Token bucket, Distributed rate limiting, `X-Forwarded-For` trust, Credential stuffing.

### Two-factor authentication (TOTP) (also called: 2FA, MFA, authenticator app, challenge token)
- In plain English: After the password, the user types a 6-digit code from an authenticator app. The code comes from a shared secret and the current time (TOTP, time-based one-time password), so the server can compute the same code without any message being sent.
- How GRC V2 uses it:
  - Enrol: `POST /auth/2fa/setup` generates a 20-byte secret (`totp.generateSecret`, `TOTP_SECRET_BYTES`), builds an `otpauth://` URI and a QR code image, stores the secret encrypted, and leaves `is2FAEnabled` false until a code is confirmed (`auth.service.ts:618-651`). `POST /auth/2fa/verify` checks a code and turns it on (:653-690).
  - Login: when enabled, `login` returns a 5-minute challenge JWT with `phase: '2fa-pending'` instead of tokens (:191-199); `verifyLoginCode` accepts only a token with that phase (:257), so a normal access token cannot be used in its place.
  - Verify: `otplib`'s `verifySync` with `epochTolerance: 30` seconds, one time step either side (`auth.constants.ts:8-10`, `auth.service.ts:292-293`).
  - Disable: needs the current password and a valid code, validated together so the error does not reveal which was wrong, and revokes every session (:696-740).
  - Admin reset: TENANT_ADMIN or above may reset another user's 2FA; the target must be in the actor's tenant unless the actor is SUPER_ADMIN; not on yourself; sessions are revoked (`auth.controller.ts:158-168`, `auth.service.ts:748-800`).
  - The e2e tests mock `otplib` (`apps/api/test/mocks/otplib.ts`).
- Why it was chosen: TOTP works offline with any authenticator app and needs no SMS provider (inferred). Trade-off: a user who loses their device needs an admin reset, and I found no recovery codes in the code.
- Interview answer: "2FA is TOTP. The secret is stored encrypted, login returns a five-minute challenge token marked `2fa-pending`, and only a valid code exchanges it for real tokens. Disabling needs password and code, and any 2FA change revokes all sessions."
- Related terms to learn next: HOTP vs TOTP, WebAuthn/passkeys, Recovery codes, Replay protection of used codes.

### Single-use email tokens (also called: invite, verify, reset tokens, one-time link)
- In plain English: Emails contain links with a secret token: verify your address, reset your password, accept your invite. The token must be random, expire quickly and work only once.
- How GRC V2 uses it: One column, `User.inviteToken` (hashed) plus `inviteExpires`, serves three flows: registration email verification (1-day expiry, `auth.service.ts:103-104`), password reset (1 hour, :469-472) and invite acceptance. All lookups go through `findUserByInviteToken` (hash first, raw fallback, :871-880). When a flow completes the token is set to null (:449, :502, :568), so reuse fails (e2e E3, `registration-invite.e2e-spec.ts:87`), and an expired token is rejected (E4, :108). Reset also clears lockout and revokes sessions in one transaction (:497-512). The links are built from the tenant's own domain by `resolveTenantBaseUrl` (`common/helpers/tenant-url.helper.ts:34-56`).
- Why it was chosen: One mechanism for three flows, no extra table. Trade-off: the shared column means a token for one purpose is accepted by another route's lookup (the lookup finds the user, not the purpose); the code comment calls the reuse of the column out explicitly (:866-870).
- Interview answer: "Email links carry a random token. We store only its hash with an expiry, clear it when it is used, and resetting a password also clears lockout and revokes all sessions."
- Related terms to learn next: Magic links, Token entropy, Time-limited tokens, Password reset poisoning.

### Preventing user enumeration (also called: generic errors, no existence oracle)
- In plain English: If login says "no such user" for unknown emails and "wrong password" for known ones, an attacker can learn which emails have accounts. Returning the same answer in both cases closes that leak.
- How GRC V2 uses it: Login returns "Invalid credentials" for a missing user or a missing hash (`auth.service.ts:129-132`) and the same for a wrong password (until the lockout message). Forgot-password always returns "If that email exists, a reset link has been sent." (:466-467, :481). A login on the wrong subdomain or a non-existent tenant slug falls back to SYSTEM and returns the same generic 401 (e2e A2, A4: `auth-subdomain-resolution.e2e-spec.ts:55,68`). 2FA disable gives one generic message for a wrong password or code (:711-714).
- Why it was chosen: Standard practice. Trade-off: the lockout message ("Account locked") and the "verify your email" message are different answers and do reveal that the account exists; those states are shown only after a correct-password path or for locked accounts.
- Interview answer: "Responses for unknown user and wrong password are identical, and password reset always says 'if that email exists', so the API can't be used to discover accounts."
- Related terms to learn next: Timing attacks, Account enumeration, Generic error messages, Honeypot accounts.

### Session invalidation on security changes (also called: revoke all sessions, logout everywhere)
- In plain English: When something that affects trust changes, such as a password, a role or 2FA, existing sessions should stop working. Revoking all refresh tokens forces everyone, including an attacker, to sign in again.
- How GRC V2 uses it: Refresh tokens are revoked (set `revokedAt`) for the user on: password reset (`auth.service.ts:507-511`), 2FA disable (:723-727), admin 2FA reset (:782-786), role changes (`users.service.ts:384, 750`), deactivation (:444) and other user actions (:595), and on detected refresh-token reuse (:372-375). The helper `revokeAllRefreshTokens` is a single `updateMany` (`users.service.ts:926-931`). Because access tokens are re-validated per request, a revoked or demoted user loses the old role at once; the access token itself is still accepted until it expires, which is at most 15 minutes, for an unchanged and still-active account.
- Why it was chosen: Cheap to do because refresh tokens are stored in the database. Trade-off: no list of revoked access tokens exists; the short expiry is the bound.
- Interview answer: "Any security-sensitive change, like a password reset, role change or 2FA change, revokes the user's refresh tokens, so existing sessions can't be renewed."
- Related terms to learn next: Token blacklists, Session management, Short-lived tokens, Forced logout.

### Public routes and optional auth (also called: `@Public()`, allow anonymous)
- In plain English: Some routes must work without a login (login itself, registration, the webhook). A decorator marks them; the guard then skips the rejection. A softer mode tries to identify the caller anyway.
- How GRC V2 uses it: `@Public()` sets metadata `isPublic` (`roles.decorator.ts:5`). `JwtAuthGuard` reads it: for public routes it still tries to run the JWT check so `request.user` is filled when a token is present, but never fails (`jwt-auth.guard.ts:14-29`). That lets some public routes, for example framework listing, show private data to logged-in callers while showing global data to anonymous ones (comment at :19-21). Public routes are: register, login, verify-2fa login step, refresh, verify-email, forgot/reset password, invite lookup, accept invite (`auth.controller.ts`) plus the Stripe webhook (`billing.controller.ts:90-92`) and some framework reads.
- Why it was chosen: One guard for everything, with opt-out. Trade-off: the guard is attached per controller (section 02), so a controller without it is open by default; the public flag only matters where the guard exists.
- Interview answer: "We mark public routes with a `@Public()` decorator that the JWT guard reads; on those routes the guard still tries to identify the user but never blocks."
- Related terms to learn next: Default-deny, Allowlist, Optional authentication, Webhook authentication.

### Tenant subdomain, end to end (also called: vairav.getgrc.com, wildcard subdomain, white-label URL)
- In plain English: Each tenant gets its own web address, such as `vairav.getgrc.com`. Everyone in that tenant, including all the organizations under it, uses that one address. The address tells the system which tenant's login page and branding to use; which organization a person belongs to comes from their user record, not from the address.
- How GRC V2 uses it:
  1. DNS and proxy: the nginx file documents Cloudflare records for `getgrc.com`, `api.getgrc.com` and a wildcard `*.getgrc.com`, all pointing at the server (`nginx/getgrc.conf:3-13`). One nginx server block answers for `getgrc.com`, `www` and `*.getgrc.com` and proxies to the Next.js container on port 3000 (`:97-125`); `api.getgrc.com` proxies to the API on port 3001 (`:55-71`); a wildcard certificate covers the subdomains (`:57`).
  2. The browser: the front end (a different origin from the API) adds the header `X-Tenant-Host: <window.location.hostname>` to every API call (`apps/web/lib/api.ts:61`, one line of front-end code that explains this backend design).
  3. The API reads it: `getTenantHost(req)` returns the header, or the request's own hostname if absent (`common/helpers/tenant-host.helper.ts:1-12`). The allowed-origins function accepts `*.getgrc.com` (and `*.ripplebytes.com`, `*.getgrc.tech`, `*.lvh.me`, `*.localhost` for development) so the browser may call the API from any tenant subdomain, and `X-Tenant-Host` is an allowed request header (`main.ts:16-37, 101`).
  4. Resolving the tenant: `resolveTenant(host)` tries an exact match on `Tenant.customDomain`, then a match on `Tenant.slug` using the first label of the host (so `vairav.getgrc.com` finds the tenant with slug `vairav`), and otherwise falls back to the SYSTEM tenant (`auth.service.ts:883-895`). The slug is unique in the database (`schema.prisma:286`) and creating a tenant with a taken slug returns 409 (`tenants.service.ts:53-58`).
  5. Using it at login: the login query then looks up `email + tenantId` (so the same email can exist in two tenants), and the user's own `organizationId` goes into the token. The organization is never taken from the host; I found no code that routes by `Organization.domain`, although the column exists.
  6. Building links back to the same address: emails for invites, verification and password reset use `resolveTenantBaseUrl(tenant, frontendUrl, appRootDomain, requestHost?)`: SYSTEM tenant uses `FRONTEND_URL`; a same-tenant request host is reused; else `https://<customDomain>`; else `<scheme>//<slug>.<root domain>` built from `APP_ROOT_DOMAIN` (for example `https://vairav.getgrc.tech` or `http://vairav.lvh.me:3000` locally) (`common/helpers/tenant-url.helper.ts:34-56`). An invite opened on a different tenant's host is rejected (see Tenant-bound links).
  7. After login the host no longer decides anything: the signed token's tenant is what the API trusts, and a spoofed `X-Tenant-Host` with a valid token still returns only that token's tenant data (e2e test B1, `token-session-binding.e2e-spec.ts:36`).
- Why it was chosen: Per-tenant subdomains and custom domains give white-label portals without a tenant picker (inferred), and the wildcard DNS/certificate means a new tenant needs no proxy change. Trade-off: the tenant choice at login rests on a client-supplied header, so it must carry no authority beyond selecting which user record to authenticate, and any host that does not match a slug or custom domain silently lands on SYSTEM (tests A4 and A5 check this returns the same generic 401, not a different tenant's data).
- Interview answer: "A wildcard DNS record and nginx server block send every tenant subdomain to the same front end. The front end passes its hostname to the API in a header; the API matches it to a custom domain, then to the tenant slug, else the SYSTEM tenant, and only uses that to pick the user at login. After that the tenant comes from the signed token, and emails rebuild the tenant's own URL from its domain or slug."
- Related terms to learn next: Wildcard DNS and certificates, Host header validation, White-label multi-tenancy, Custom domain verification.

### Tenant resolution from the host (also called: subdomain tenant, `X-Tenant-Host`, custom domain)
- In plain English: Each customer organization uses its own web address, like `vairav.getgrc.tech`. The login endpoint needs to know which tenant the person is logging in to, so it derives the tenant from the host they came from.
- How GRC V2 uses it: The front end is on a different origin from the API, so it sends the browser host in an `X-Tenant-Host` header; `getTenantHost` uses that, or falls back to the request's own hostname (`common/helpers/tenant-host.helper.ts:1-12`). `resolveTenant` matches a custom domain first, then the slug (first label of the host), then the SYSTEM tenant (`auth.service.ts:883-895`). Tests cover: correct subdomain (A1), no host goes to SYSTEM (A2), unknown slug returns the same generic 401 (A4), an uppercase subdomain does not cross-resolve (A5), slug substring collisions do not resolve to another tenant (A7), a custom domain resolves to its tenant (A6), a suspended tenant is blocked with a clear message (A9), the same email under two tenants stays separate (A12) (`auth-subdomain-resolution.e2e-spec.ts:49-134`). Importantly the host is used only at login to choose which user record to check; after that the token's own tenant is what matters. Test B1 sends a spoofed `X-Tenant-Host` with a valid token and still gets only the token's tenant data (`token-session-binding.e2e-spec.ts:36`).
- Why it was chosen: Supports white-label domains per tenant and the same email under several tenants (`User` is unique on `[email, tenantId]`). Trade-off: a client-supplied header chooses the tenant at login, so it carries no authority beyond selecting which password to try.
- Interview answer: "The tenant for login comes from the host the user came from, sent as a header. It only selects which tenant's user record to authenticate; after login, the tenant comes from the signed token and the database, never from the header."
- Related terms to learn next: Host header attacks, Multi-tenant routing, Wildcard DNS, White-labelling.

### Tenant-bound links (also called: invite link tied to a tenant domain)
- In plain English: A link made for one customer's site should only work on that site, so a user doesn't set up an account while looking at the wrong brand's page.
- How GRC V2 uses it: Invite emails use the tenant's base URL (`tenant-url.helper.ts:34-56`: SYSTEM uses the front-end URL; a request host if a same-tenant actor sent it; else the custom domain; else `slug.<root domain>`). `findValidInvite` compares the tenant resolved from the current host with the user's real tenant and rejects a mismatch with "This invite link is not valid on this site" (`auth.service.ts:519-545`). The comment says no data leaks either way; it is rejected early to prevent confusing branded setups. Test E2 checks it; E5 checks the same email accepted under two tenants yields two independent users (`registration-invite.e2e-spec.ts:63,124`).
- Why it was chosen: Keeps white-label experiences consistent. Trade-off: extra tenant lookup per invite request.
- Interview answer: "Invite links are minted for the tenant's own domain and rejected when opened from another tenant's domain, so setups stay on the right branded site."
- Related terms to learn next: White-label SaaS, Link tampering, Open redirect, Tenant-aware URLs.

## What may you do? (authorisation)

### Role-based access control and role hierarchy (also called: RBAC, roles, `roleLevel`)
- In plain English: Each user has one role, and each route says which roles may call it. A hierarchy gives roles numeric levels, so "manager and above" is a single rule.
- How GRC V2 uses it: 12 roles in the `UserRole` enum (`schema.prisma:22-35`) with levels: SUPER_ADMIN 100, PLATFORM_SUPPORT 90, BILLING_ADMIN 85, TENANT_OWNER 80, TENANT_ADMIN 70, TENANT_MANAGER 60, TENANT_AUDITOR 55, TENANT_REVIEWER 50, ORG_ADMIN 40, ORG_MANAGER 30, ORG_STAFF 20, ORG_VIEWER 10 (`common/constants/role-hierarchy.ts:1-18`). `@Roles('ORG_VIEWER')` means level ≥ 10; with several roles listed, the user passes if their level is at least that of any listed role (`roles.guard.ts:36-44`), so `@Roles('TENANT_MANAGER', 'ORG_ADMIN')` effectively means level ≥ 40. Unknown roles have level 0 (`roleLevel`). The `CLAUDE.md` role hierarchy and the SRS matrix are the written contract.
- Why it was chosen: Short, readable annotations on the controllers. Trade-off: a single linear ladder does not fit every rule (for example an auditor should not inherit a manager's powers), which is why `@ExactRoles` exists. Role names are plain strings in the decorator, so a typo is not caught by the compiler.
- Interview answer: "We use RBAC with a numeric hierarchy: a route lists the minimum role and any higher-ranked role passes. Where the ladder is wrong for a rule, we switch to an exact list."
- Related terms to learn next: ABAC, Least privilege, Role explosion, Permission matrices.

### Exact roles (also called: `@ExactRoles`, non-hierarchical allowlist)
- In plain English: Sometimes only named roles may do something, even if a higher-ranked role exists. An exact list means "these roles and no others".
- How GRC V2 uses it: `@ExactRoles(...)` is checked first and wins over `@Roles` (`roles.guard.ts:11-26`). It guards audit logs (SUPER_ADMIN, PLATFORM_SUPPORT, TENANT_OWNER, TENANT_ADMIN, TENANT_AUDITOR, TENANT_REVIEWER: no ORG roles at all) (`modules/audit/audit.controller.ts:30,41,82`), billing (SUPER_ADMIN, BILLING_ADMIN) (`billing.controller.ts:29,37,77`), framework and control-mapping administration (`TENANT_ADMIN`, `TENANT_OWNER`, `SUPER_ADMIN`) (`frameworks.controller.ts:76-305`, `control-mapping.controller.ts:51-118`), some user and policy actions. The decorator's own comment gives the reason: for actions "where a nominally 'higher' role (e.g. an audit/read-only tenant role) must NOT inherit access" (`roles.decorator.ts:7-13`). The policy controller comments say where it was chosen deliberately and where `@Roles` was kept on purpose (`policies.controller.ts:189,208`).
- Why it was chosen: Models real compliance separations of duty. Trade-off: exact lists have to be updated by hand whenever a new role is added.
- Interview answer: "For sensitive areas like audit logs and billing we use exact role lists rather than the hierarchy, so a role that outranks on paper doesn't automatically get in."
- Related terms to learn next: Separation of duties, Allowlist vs denylist, Role design, Permission drift.

### Privilege-escalation checks (also called: actor vs target role check, cannot assign higher role)
- In plain English: A person with admin powers must still not be able to act on someone above them, or to give anyone (including themselves) a role higher than their own.
- How GRC V2 uses it: Two rules repeated in `UsersService`: (1) the target's current role must not outrank the actor (`roleLevel(target.role) > roleLevel(actor.role)` → 403), applied to change role, deactivate, reactivate, platform role change, admin set password and admin reset password (`users.service.ts:370, 430, 473, 739, 870, 899`); (2) the new role must not outrank the actor (:374, :743). Self-targeting is blocked on the admin password paths with a message to use the self-service endpoint (:864-868). 2FA admin reset adds a tenant boundary (`auth.service.ts:766-770`). Controllers pass the actor in via `@CurrentUser()`; before the fix two password endpoints did not receive it (spec 49 finding 1).
- Why it was chosen: Closes confused-deputy and vertical-escalation paths found in a security report. Trade-off: the rule is repeated per method rather than in one policy function, so a new admin action must remember it (the spec said the right pattern already existed in `deactivate` but was not reused).
- Interview answer: "Admin-style actions check the actor against the target. You can't act on a higher role or grant one, and these checks live in the service, not just the route guard."
- Related terms to learn next: Vertical vs horizontal escalation, Confused deputy, Policy-as-code, Secure by default.

### Object-level authorisation and IDOR defence (also called: BOLA, insecure direct object reference, tenant + org scoped lookup)
- In plain English: If your URL contains an id, an attacker will try other people's ids. The server must check that the object really belongs to the caller's tenant (and organization), not just that the id exists.
- How GRC V2 uses it: Every single-record lookup includes `tenantId` and, for ORG roles, `organizationId`, plus `deletedAt: null`: `assertExists` in tasks (`tasks.service.ts:930-939`), evidence download (`evidence.service.ts:311-319`), assessments and others, with the org id taken from `resolveOrgScope(user)` (about 100 references to `resolveOrgScope`/`isTenantWideRole` in `modules/`, helper `common/helpers/org-scope.helper.ts:11-24`). Evidence storage keys begin with `{tenantId}/{organizationId}/...` (`evidence/evidence.utils.ts:6-17`), so a key from one org does not match another's path. The origin of this work: the suite header in `idor-cross-org.e2e-spec.ts` says single-record methods used to filter by `tenantId` only, so any org-scoped role could read or change a sibling organization's record by id; the fix added org scope in services (and policies, section 03). The tests: sibling org cannot GET an assessment (B4), cannot PUT/DELETE a task (D4) or mutate a risk (D4b), cannot get a download URL for another org's evidence (B7), a TENANT_ADMIN cannot GET another tenant's organization (B6), and tenant-wide roles can (positive control D2) (`idor-cross-org.e2e-spec.ts:65-117`). Lists are checked too: tasks, risks and evidence lists show only the caller's own organization (D5, `idor-enumeration.e2e-spec.ts:69-87`).
- Why it was chosen: The database policy is the net, but returning a precise "not found" from the service is the first line (section 03: defence in depth). Trade-off: every service must apply the scope helper; there is no single enforcement point in code.
- Interview answer: "Object ids from the URL are always combined with the caller's tenant and organization in the query, so another org's id returns not found. We tested it with sibling-organization and cross-tenant attempts for assessments, tasks, risks and evidence."
- Related terms to learn next: OWASP API1 BOLA, Row-level security, Tenant isolation, Authorization middleware.

### Non-leaking not-found (also called: 404 instead of 403, no existence oracle)
- In plain English: If asking for someone else's record says "forbidden", the attacker learns the record exists. Answering "not found" for both missing and foreign records hides that.
- How GRC V2 uses it: Scoped lookups throw `NotFoundException` when the filtered query finds nothing (`tasks.service.ts:932-938`, `evidence.service.ts:316-319`), so a record in another org looks the same as a missing one. Test B6 asserts 404 with "no existence leak" for a cross-tenant organization; D1 probes sequential UUIDs and expects a consistent 403/404 shape (`idor-cross-org.e2e-spec.ts:117`, `idor-enumeration.e2e-spec.ts:50`).
- Why it was chosen: Prevents enumeration. Trade-off: debugging "why can't I see it" is harder for legitimate users, and the log line records the tenant and org of the miss (`tasks.service.ts:934`).
- Interview answer: "A record you can't access returns the same not-found as one that doesn't exist, so ids can't be probed."
- Related terms to learn next: Enumeration attacks, UUID vs sequential ids, Consistent error shapes, Information disclosure.

### Platform authority (also called: cross-tenant SUPER_ADMIN, platform bypass in code)
- In plain English: Platform staff legitimately cross tenant boundaries. The code has to allow that without opening it to everyone else.
- How GRC V2 uses it: Platform roles get an empty tenant context (section 03), and services special-case them where needed: `adminReset2FA` allows cross-tenant only when `actor.role === 'SUPER_ADMIN'`, every other role is limited to its own tenant (`auth.service.ts:766-770`); `isTenantWideRole` treats TENANT, SUPER, PLATFORM and BILLING prefixes as tenant-wide (`org-scope.helper.ts:11-17`); `PrismaService.withTenant` lets platform code act inside one tenant (section 03). Test B5 checks the platform role can still reach resources across tenants so the isolation code does not block it (`token-session-binding.e2e-spec.ts:68`). `ExactRoles` lists show platform roles added explicitly where they are meant to reach (audit logs include SUPER_ADMIN and PLATFORM_SUPPORT).
- Why it was chosen: The platform team must support every tenant. Trade-off: the most privileged accounts are also the most valuable, which is why 2FA exists (and admin-reset is audited with `AUTH_2FA_RESET`, :787-796).
- Interview answer: "Platform roles bypass tenant scoping by design, via an empty tenant context in the database and explicit role checks in code. We test that bypass and its limits."
- Related terms to learn next: Break-glass access, Admin impersonation, Privileged access management, Audit of admin actions.

### Security testing of isolation (also called: negative tests, IDOR tests, positive controls)
- In plain English: Security rules need tests that try to break them. A good suite also includes "positive controls": cases that should succeed, to prove the rule isn't just blocking everything.
- How GRC V2 uses it: Eleven e2e files run against a real Postgres and Redis (`apps/api/test/`): `auth-subdomain-resolution`, `token-session-binding`, `session-lockout-ratelimit`, `registration-invite`, `idor-cross-org`, `idor-enumeration`, `rls-enforcement`, `department-scoping`, `audit-log-isolation`, `control-mapping-isolation`, `white-label-branding`. Test IDs are letters by category (A tenant resolution, B tokens, C RLS, D IDOR, E registration/invites, F departments, G lockout and rate limit, H branding, I audit isolation). Tests state when behaviour deviates from the plan: for example F1 is marked "[NOT IMPLEMENTED — documenting current behavior, not the SRS assumption]" and I2 notes that `/audit-logs` is `@ExactRoles` so no ORG role can reach it (`department-scoping.e2e-spec.ts:46`, `audit-log-isolation.e2e-spec.ts:61`). Mass assignment: registration with injected `tenantId` or `role` fields is rejected outright by the whitelist pipe (E1, `registration-invite.e2e-spec.ts:25`).
- Why it was chosen: These rules fail silently; only tests that attack them show they hold. Trade-off: e2e tests need a real database and are slow (`maxWorkers: 1`, section 06).
- Interview answer: "We have an e2e security suite grouped by attack: tenant resolution, token tampering and refresh reuse, lockout, IDOR across org and tenant, and RLS tested directly against the database, each with a positive control."
- Related terms to learn next: Test pyramid, Positive/negative tests, Security regression tests, OWASP ASVS.

## Protecting data

### Field encryption with AES-256-GCM (also called: authenticated encryption, application-level encryption)
- In plain English: Sensitive values are scrambled in the application before they go into the database, using a secret key that only the application knows. GCM mode also adds a tamper check: if the stored text is changed, decryption fails instead of returning garbage.
- How GRC V2 uses it: `EncryptionService.encrypt` creates a fresh random 16-byte IV, encrypts with `aes-256-gcm`, and returns `iv:authTag:ciphertext`, all hex (`encryption.service.ts:16-23`); `decrypt` reverses it and sets the auth tag (:25-34). The key is 32 bytes from `ENCRYPTION_KEY` (hex), read with `getOrThrow` (:11-14). Encrypted columns: answer text, task and risk descriptions, comment content, evidence file key/name/text, integration access tokens and the TOTP secret (schema comments `// encrypted`, section 03; TOTP at `auth.service.ts:643`). `isEncrypted` recognises the format by shape: three colon-separated parts, the first two 32 hex characters (:71-74). A `safeDecrypt` returns null instead of throwing (:57-69).
- Why it was chosen: A database dump or a database administrator cannot read the values (the design doc table said "pgcrypto column-level"; the code uses Node `crypto`). Trade-off: encrypted columns cannot be searched or sorted in SQL, there is one key for everything (no per-tenant keys in the code), and losing or changing the key makes data unreadable (the `safeDecrypt` log message mentions "key rotation issue"). Searchable encryption was analysed in `docs/architecture/searchable-encryption-design-analysis.md` and spec 33.
- Interview answer: "Sensitive fields are encrypted in the app with AES-256-GCM, fresh IV each time, stored as iv:tag:ciphertext. The key lives in an env var. It protects against a database leak at the price of not being able to search those fields."
- Related terms to learn next: Envelope encryption, KMS, Key rotation, Searchable encryption.

### Legacy plaintext pass-through (also called: decryptIfPresent, gradual migration to encryption)
- In plain English: When encryption is added to a live system, old rows are still plain text. Instead of migrating everything at once, the reader accepts both.
- How GRC V2 uses it: `decryptIfPresent(value)` returns null for empty values, returns the value unchanged if it does not look encrypted, and if decryption fails it logs an error and returns the raw value (`encryption.service.ts:41-55`). It is what services call, for example `decryptRisk` (`risks.service.ts:111-117`). The file-serving code does the same for bytes: it tries to decrypt and, because GCM authentication makes failure a reliable signal, serves the bytes unchanged as legacy plaintext (`providers/storage/storage-serve.service.ts:76-92`). The refresh-token hashing used the same approach (hash lookup, raw fallback).
- Why it was chosen: No big-bang migration. Trade-off: a corrupted ciphertext or a wrong key is silently returned as raw text after an error log, and plaintext rows remain readable until someone rewrites them.
- Interview answer: "When we introduced encryption, readers were made tolerant: encrypted values are decrypted, legacy plaintext passes through, so we could roll out without a data migration."
- Related terms to learn next: Expand/contract migrations, Backfills, Fail-open vs fail-closed, Crypto agility.

### Encrypting files (also called: buffer encryption, decrypt on download)
- In plain English: File bytes can't go through the text routines safely, so there is a version that works on raw bytes. Files are stored encrypted, and the app decrypts them when serving.
- How GRC V2 uses it: `encryptBuffer` packs `iv(16) + authTag(16) + ciphertext` into one Buffer; `decryptBuffer` splits it (`encryption.service.ts:89-108`). Evidence upload encrypts the bytes before `IStorageProvider.upload` (`evidence.service.ts:104`); report files are encrypted the same way (`reports.processor.ts:64`). Downloads go through the app: `buildSignedStorageUrl` always points at this API's own `/api/storage/...` route for both local and S3 drivers "so that file bytes always flow back through the app (and get decrypted there) instead of a client fetching ciphertext straight off disk or from S3" (`storage-url-signer.ts:36-43`). The serve service decrypts and returns the bytes with `Cache-Control: private, no-store` (`storage-serve.controller.ts:25-40`).
- Why it was chosen: Files at rest are unreadable even in the bucket. Trade-off: file bytes pass through the API process (memory and CPU), so download can't be offloaded to S3 directly; the whole file is buffered.
- Interview answer: "Files are encrypted with the same AES-GCM scheme before upload and decrypted by our API on download. Our signed URLs point at the API rather than at S3, so clients never receive ciphertext."
- Related terms to learn next: Streaming encryption, Presigned S3 URLs, Server-side vs client-side encryption, Memory limits.

### HMAC-signed download URLs (also called: signed URL, presigned URL, `timingSafeEqual`)
- In plain English: A download link carries an expiry time and a signature made with a server secret. The route has no login check; the signature proves the server itself issued the link and it has not been changed. After expiry it stops working.
- How GRC V2 uses it: `signStorageKey` computes `HMAC-SHA256(secret, key + "\n" + exp)` (`storage-url-signer.ts:9-15`); the newline stops a key ending in digits being confused with the expiry. The URL is `.../api/storage/<encoded key>?sig=...&exp=...` (:44-54). `verifyStorageSignature` checks length first, then compares with `crypto.timingSafeEqual` so comparison time does not leak how many characters matched (:20-34). `StorageServeService.serve` rejects a missing or invalid `exp` (403), an expired link (410 Gone), and a bad signature (403 with a warn log) (`storage-serve.service.ts:47-56`). The route is public: `StorageServeController` has no JWT guard, so the signature is the authorisation (`storage-serve.controller.ts:19-40`). Evidence links expire after 3600 seconds (`evidence.service.ts:329-332`). Because the evidence service checks tenant and org scope before it creates a URL (D6/B7 tests), a link is only ever issued to an authorised caller.
- Why it was chosen: Links can be shared in the browser (images, downloads) without the Authorization header. Trade-off: anyone holding the URL can download until it expires; the signing secret must stay private. The secret is `STORAGE_SIGNING_SECRET`, falling back to `JWT_SECRET`, and a literal development default if neither is set (`storage-url-signer.ts:44-46`, `storage-serve.service.ts:42-45`).
- Interview answer: "Download links are HMAC-signed with an expiry and verified with a constant-time compare. The download route is public by design; the issuing endpoint does the authorisation checks before it hands out a link."
- Related terms to learn next: HMAC, Presigned URLs (S3), Timing attacks, Capability URLs.

### Path traversal check (also called: directory traversal, dot-dot segments)
- In plain English: A file path containing `..` can climb out of the intended folder and read other files. The server must refuse any such path.
- How GRC V2 uses it: After the signature check, `serve` splits the key on `/` and rejects any `..` or `.` segment with 403 "Path traversal detected" (`storage-serve.service.ts:58-64`). The controller decodes the percent-encoded key itself from `req.path` and refuses malformed encodings (`storage-serve.controller.ts:47-57`); the comment explains Express does not reliably populate the wildcard parameter when `%2F` is in the path. `LocalStorageProvider` joins the base path and key with `path.join` (`local-storage.provider.ts:18,26,31,40`). Uploaded file names pass through `sanitizeFilename` before they become part of a key (`common/utils/filename.util.ts`, used in `evidence.utils.ts:3-17`).
- Why it was chosen: The key arrives from a URL even though it is signed; a second check removes reliance on the signature alone. Trade-off: the checks look at path segments only; they do not resolve and compare the final absolute path.
- Interview answer: "Even for signed storage URLs, we reject any dot-dot segment, decode the key ourselves, and sanitise uploaded filenames before building storage keys."
- Related terms to learn next: Canonicalisation, Zip slip, Chroot/jail, Filename sanitisation.

### Secrets and keys from environment (also called: config secrets, key separation)
- In plain English: Keys are never in code. They are set per environment, and different jobs use different keys, so one leak does not break everything.
- How GRC V2 uses it: Separate variables for separate jobs: `JWT_SECRET` (token signing), `ENCRYPTION_KEY` (data encryption), `STORAGE_SIGNING_SECRET` (download links, with the JWT secret as a fallback), `STRIPE_WEBHOOK_SECRET` and `GITHUB_CLIENT_SECRET` for integrations (`.env.example`). Required ones are read with `getOrThrow`, so the app stops at start-up if they are missing (17 call sites, e.g. `jwt.strategy.ts:24`, `encryption.service.ts:12`). The deploy workflow pulls server values from a Vault instance (`.github/workflows/deploy.yml:47-51, 91-92`). The seed creates demo and platform users with hashed passwords (section 03); the production `PLATFORM_SUPER_ADMIN_*` variables are in the env example.
- Why it was chosen: Standard twelve-factor handling plus fail-fast. Trade-off: no automated key rotation exists in the code; data encrypted under `ENCRYPTION_KEY` has no key id, so rotating means re-encrypting everything (inferred: ciphertext has no key-version field).
- Interview answer: "Each secret has one job and comes from the environment or Vault. Required ones use `getOrThrow` so the app won't start without them."
- Related terms to learn next: Key rotation, KMS/HSM, Vault, Secret scanning.

## Safe input and output

### Whitelist validation and mass assignment (also called: forbidNonWhitelisted, over-posting)
- In plain English: If an API copies request fields blindly into the database, an attacker can send extra fields like `role: 'SUPER_ADMIN'` or `tenantId`. A whitelist accepts only fields the DTO declares.
- How GRC V2 uses it: The global `ValidationPipe` has `whitelist: true` and `forbidNonWhitelisted: true` (`main.ts:107-114`, section 02): unknown properties give a 400. The public `RegisterDto` has no `role` or `tenantId` field, and the service sets role `ORG_ADMIN` and the SYSTEM tenant itself (`auth.service.ts:94-103`). Test E1 posts a registration with injected `tenantId`/`role` and expects it rejected outright; E1b confirms a clean registration works with the default role (`registration-invite.e2e-spec.ts:25,46`). The same whitelist is why `sortBy` uses `@SortableFields` (section 02).
- Why it was chosen: Defence against over-posting at the boundary. Trade-off: front-end clients that send extra fields get 400s.
- Interview answer: "The validation pipe rejects unknown fields, and sensitive values like role and tenant are set by the server, never copied from the request."
- Related terms to learn next: Mass assignment, DTO design, Server-controlled fields, OWASP API3.

### HTML stripping at the input boundary (also called: sanitisation, stored XSS defence)
- In plain English: If a user saves `<script>...</script>` as their name and another page prints it unescaped, the script runs in other users' browsers (stored XSS). Stripping tags when the data comes in removes the payload before it is stored.
- How GRC V2 uses it: `@StripHtml()` removes every tag and attribute using `sanitize-html` with empty allow lists, then decodes the five basic entities back (so "Acme & Co" is not stored as "Acme &amp; Co"), at the class-transformer step before the validators run (`common/decorators/strip-html.decorator.ts:1-38`). It is applied 17 times in 10 DTO files: tenant names and branding text, plan names, organization names, evidence fields, the platform user's name and VAPT report fields (`tenants/dto/create-tenant.dto.ts`, `update-tenant.dto.ts`, `billing/dto/*`, `evidence/dto/evidence.dto.ts`, `organizations/dto/*`, `vapt-reports/dto/vapt-report.dto.ts`). Data stored before the fix was cleaned by a one-off script that reuses the same `stripHtmlValue` function (`apps/api/prisma/scripts/backfill-xss-sanitize.ts`, section 03). The unit spec is `strip-html.decorator.spec.ts`.
- Why it was chosen: Spec 47 verified a stored-XSS issue and recommended escaping output (Fix A) plus sanitising at the input boundary (Fix B) and cleaning old data (Fix C) (`spec/modules/47-stored-xss-remediation.md`). The decorator's comment says none of these fields is rich text, so a plain strip, not an allowlist, is used. Trade-off: it is applied per field with a decorator, so a new free-text field needs the decorator added; legitimate "<" in text is kept only because of the entity decode.
- Interview answer: "Free-text fields that are shown elsewhere are stripped of all HTML at the DTO boundary, and existing rows were cleaned with a dry-run backfill. We also escape output, so there are two layers."
- Related terms to learn next: XSS (stored, reflected, DOM), Output encoding, Content Security Policy, Rich-text sanitising.

### Escaping output in emails (also called: HTML escaping, context-aware output encoding)
- In plain English: When user text is placed into an HTML email, characters like `<` must be turned into harmless codes, otherwise the text can inject markup.
- How GRC V2 uses it: `EmailService.escapeHtml` replaces `& < > " '`, and `esc(value)` is used for values placed into templates (`providers/email/email.service.ts:132-147`). The comment explains what is not escaped: subject lines (plain text, escaping would show literal `&amp;`) and `href` URLs (server-generated tokens, never free text) (:132-135). This is Fix A in spec 47.
- Why it was chosen: Escape on output is the standard fix, kept in addition to stripping on input. Trade-off: escaping is by hand per template field: a value inserted without `esc` would not be escaped.
- Interview answer: "User-controlled values are HTML-escaped when they're put into email templates. Subjects and server-built links are deliberately not, and the reason is documented."
- Related terms to learn next: Contextual encoding, Template engines with auto-escape, Email HTML injection, CSP.

### CSV formula injection (also called: spreadsheet injection, formula neutralisation)
- In plain English: A cell that starts with `=`, `+`, `-` or `@` is run as a formula when someone opens a CSV in Excel. Prefixing such cells with an apostrophe makes them plain text.
- How GRC V2 uses it: `escapeCsvField` prefixes a leading `=`, `+`, `-` or `@` with `'`, then doubles any quotes (`modules/activity-log/activity-log.service.ts:275-284`), used for the activity log CSV export (:230-232). It came from spec 48 (a report claimed SQL injection in a tenant name; investigation showed no SQL injection exists but found this separate CSV gap) (`spec/modules/48-tenant-name-sql-injection-report-remediation.md`, Fix B2).
- Why it was chosen: Cheap and complete for the export. Trade-off: it is applied to the activity-log columns; other exports have their own code paths (the audit export is in `audit.service.ts:179`, and I did not verify whether it applies the same prefix).
- Interview answer: "Exported CSV cells starting with formula characters are prefixed so Excel treats them as text, which came out of a security report triage."
- Related terms to learn next: OWASP CSV injection, Excel DDE, Output encoding, Export hardening.

### SQL injection safety (also called: parameterised queries, sort whitelist)
- In plain English: SQL injection happens when user text is glued into a query string. Using parameters (placeholders filled by the driver) keeps data and code separate.
- How GRC V2 uses it: Prisma Client always parameterises. Raw queries use tagged templates so `${value}` is a parameter, with `Prisma.sql`/`Prisma.join` for dynamic fragments (`tenant-analytics.service.ts:136-146`, `assessments.service.ts:1742`, section 03). The tenant-context code uses `set_config` with a parameter, not string building (`prisma.service.ts:131`, `tenant-context.helper.ts:24-25`); spec 48 Fix B3 changed that line to a parameterised `$executeRaw` because it was the one interpolated call. Sort columns come from a whitelist (`@SortableFields`) rather than free text. Test C5a posts SQL-shaped filter values and expects DTO validation to reject them before the database (`rls-enforcement.e2e-spec.ts:99`). The seed script is the one place that interpolates (`$executeRawUnsafe` with ids it created itself, `seed.ts:60,177`).
- Why it was chosen: Parameterising removes the injection class. Trade-off: raw SQL still needs care: identifiers (column names) cannot be parameters, hence the whitelist.
- Interview answer: "We never build SQL from strings: Prisma parameterises, raw queries use tagged templates, and anything that becomes an identifier, like a sort column, comes from a whitelist."
- Related terms to learn next: Prepared statements, ORM injection, Identifier quoting, Second-order injection.

### Redacting sensitive fields (also called: log redaction, audit sanitising)
- In plain English: Logs and audit records should say what changed without containing secrets. A filter removes fields with sensitive names before they are written.
- How GRC V2 uses it: `redactSensitiveKeys(obj)` removes any key whose lower-cased name is in `SENSITIVE_KEYS` (password, token, secret, otp, totp, jwt, refreshToken, inviteToken, passwordHash) (`common/utils/redact.util.ts:1-16`). Audit and activity-log services call it on old/new values and metadata before persisting (`audit.service.ts:58-75, 252`; `activity-log.service.ts:272`). The activity description helper builds sentences from actor emails rather than raw payloads (`common/utils/activity-description.util.ts`). Application logs include user ids, emails and tenant ids for correlation (for example in `auth.service.ts` warnings) but not passwords or tokens.
- Why it was chosen: Audit trails need old and new values; secrets must not enter them. Trade-off: redaction is by key name, so a secret stored under an unexpected name would not be removed.
- Interview answer: "Audit and activity records are written through a redaction helper that drops keys like password, token and secret, so the trail records what changed but not credentials."
- Related terms to learn next: PII handling, Log scrubbing, Data classification, Audit logging (section 06).

### Security work as specs (also called: investigate, verify, fix, record)
- In plain English: When a security report arrives, the team first checks if it is real, writes down the finding and the fix, then implements and marks it done. The write-up stays in the repo.
- How GRC V2 uses it: Specs 47 (stored XSS via email HTML), 48 (a reported "SQL injection" that was not exploitable but led to hardening), and 49 (privilege escalation via admin password/role actions) each have status IMPLEMENTED, a verification note with the commit, a "Findings" section and fix lists (`spec/modules/47-...md`, `48-...md`, `49-...md`). The gap-fill specs fix earlier RLS and RBAC issues (`spec/modules/gap-fill/gapfill-rls-security-fixes.spec.md`, `gapfill-platform-role-rbac-fix.spec.md`). `complete-encryption-hashing-signing-security-audit.md` is a written audit of the crypto code. `CLAUDE.md` requires an APPROVED spec before implementation.
- Why it was chosen: Findings are re-checked against the real code (spec 48 reclassified a "Critical" to P3). Trade-off: more writing before code.
- Interview answer: "Security reports are verified against the code first and recorded as specs with findings, fixes and a verification note, so we fix what is real and keep the reasoning."
- Related terms to learn next: Threat modelling, Vulnerability triage, CVSS, Bug bounty workflow.

---

# Part 3 — Security checklist for a new endpoint (from what this code does)

Ask these in order; each item points to the existing pattern to copy.

1. **Is the controller guarded?** Add `@UseGuards(JwtAuthGuard, RolesGuard)` (the guards are not global). Mark only truly public routes `@Public()`.
2. **Which roles?** Use `@Roles('LOWEST_ROLE')` for a hierarchy rule, `@ExactRoles(...)` when a higher role must not inherit (audit, billing, framework admin).
3. **Is every input in a DTO?** Class-validator decorators; unknown fields are rejected by the global pipe; `@IsUuid`/`ParseUUIDPipe` for ids; `@SortableFields` for sort columns; `@StripHtml()` on free text that is displayed elsewhere.
4. **Does the service scope the record?** Pass `user.tenantId` and `resolveOrgScope(user)`; use `findFirst` with `tenantId`, `organizationId` and `deletedAt: null`; throw `NotFoundException` when nothing matches.
5. **Is the action on another user or a role?** Compare `roleLevel(target.role)` and the new role with `roleLevel(actor.role)`; refuse self-targeting on admin credential actions.
6. **Does it change trust (password, role, 2FA, deactivation)?** Revoke refresh tokens in the same transaction.
7. **Does it store sensitive text or files?** `EncryptionService.encrypt` for text fields, `encryptBuffer` for files; read with `decryptIfPresent`.
8. **Does it hand out a file?** Authorise first, then `storage.getSignedUrl(key, seconds)`; never expose storage keys or driver URLs.
9. **Does it write to logs or audit?** Pass metadata through `redactSensitiveKeys`; never put passwords or tokens in descriptions.
10. **Does it put user text into HTML, CSV or email?** Escape (`esc`) or neutralise (`escapeCsvField`).
11. **Does it need stricter throttling?** Add `@Throttle({ default: { limit, ttl } })` for credential, token or email-sending routes.
12. **Did you test the attack?** Add an e2e case for cross-org and cross-tenant access, with a positive control.

**Patterns to name in an interview**
- Short-lived JWT + database re-validation + rotating hashed refresh tokens with reuse detection.
- bcrypt cost 12 for passwords, SHA-256 for high-entropy tokens.
- Lockout per account plus rate limit per client, deliberately keyed the same way.
- TOTP 2FA with a typed challenge token and encrypted secret; every 2FA change revokes sessions.
- Hierarchical RBAC with an exact-role escape hatch; actor-vs-target checks for escalation.
- Tenant and organization scope in every lookup plus RLS; tests that attack it.
- AES-256-GCM field and file encryption with tolerant readers; HMAC-signed, expiring download URLs.
- Whitelist validation, strip on input, escape on output, parameterise SQL, redact audit data.

**Deliberately not used (trade-offs, not defects)**
- No global auth guard with a public opt-out; guards are per controller.
- No access-token revocation list; short expiry and per-request user re-check instead.
- No per-tenant encryption keys or key versioning in the ciphertext; one `ENCRYPTION_KEY`.
- No recovery codes for 2FA; an admin reset exists.
- No `helmet` or security-header middleware in `apps/api/package.json` (headers, if any, would come from the reverse proxy; I did not read the nginx config for this).
- No Zod for DTOs; class-validator everywhere.
- No asymmetric JWT keys; one shared secret.


---

# 05 — Domain features and workflows

Source read: `/home/rohankarmacharya/Documents/grcv2`, branch `grc/learning-guide` (from `dev`), commit `ffc0249`. Backend folder: `apps/api/`. Paths below are relative to the repo root; module paths are under `apps/api/src/modules/`.

What this section covers: what the backend does for the product, as workflows and business rules. The assessment lifecycle is the spine; tasks, evidence, risks, findings, reports, policies, VAPT reports and billing quota hang off it. Earlier sections explained the machinery these rules sit on (guards, RLS, encryption). Here the focus is the rules themselves and the backend patterns used to express them: state machines, derived data, automatic side effects, versioning, immutability.

How to read the "How GRC V2 uses it" lines: they describe what the code does today. Where a spec (`spec/modules/*.md`) says something different, the code is taken as the truth and the difference is noted.

---

# Part 1 — Worked example: one assessment from creation to closure

An assessment is an organization answering a framework's questionnaire, being reviewed by tenant staff, fixing issues, and receiving a final report. The service is `AssessmentsService` (`apps/api/src/modules/assessments/assessments.service.ts`, 1,813 lines); status rules are in `assessments.constants.ts`; each step is one controller route with its own role.

The status path is: `DRAFT → ASSIGNED → IN_PROGRESS → SUBMITTED → REVIEWING → FEEDBACK_PROVIDED → REMEDIATION → COMPLETED → CLOSED` (enum `AssessmentStatus`, `apps/api/prisma/schema.prisma:83-93`).

**1. Create (`POST /assessments`, `@Roles('TENANT_MANAGER','ORG_ADMIN')`, `assessments.controller.ts:49-50`).** The service checks the framework exists and is visible, resolves the organization (tenant roles may name one; org roles use their own), creates the assessment in `DRAFT`, then creates one `AssessmentAnswer` row per framework question with status `PENDING`, `isLocked: false`, source `MANUAL` (`assessments.service.ts:76-135`). Activity and audit records are written afterwards (:137-165).

**2. Assign (`POST /:id/assign`, ORG_ADMIN).** Allowed only from `DRAFT` or `ASSIGNED`; sets `assignedTo` and status `ASSIGNED`, then emails and notifies the assignee (:412-473). A wrong status gives HTTP 400.

**3. Answer (`POST /:id/answers/:questionId`, ORG_STAFF).** Looks up the answer scoped by tenant and organization. If `answer.isLocked` the request is refused with HTTP 422 (:525-529). Otherwise it saves the value (free text encrypted), and if the assessment is still `DRAFT` or `ASSIGNED` it advances it to `IN_PROGRESS` (:507-575).

**4. Submit (`POST /:id/submit`, ORG_MANAGER).** Allowed from `DRAFT`, `ASSIGNED`, `IN_PROGRESS` and `REMEDIATION` (`STATUSES_ALLOWED_TO_SUBMIT`). Four counts run in one transaction: required questions, required answered, evidence-required questions, evidence-required with at least one live evidence row. If any are short, HTTP 422 with the numbers (:623-682). Then in one transaction it locks every answer and sets `SUBMITTED`, `submittedAt`, `score` (answered ÷ required × 100) and `scoreBreakdown` (:686-704). Reviewers (TENANT_REVIEWER, TENANT_AUDITOR, TENANT_MANAGER) are emailed and notified (:712-760).

**5. Start review (`POST /:id/start-review`, TENANT_REVIEWER).** Only from `SUBMITTED`; sets `REVIEWING`, `reviewedBy`, `reviewingAt` (:786-806).

**6. Audit each answer (`PUT /:id/answers/:questionId/audit`, TENANT_REVIEWER).** The reviewer sets an audit status per answer. Rules: status is mandatory, a severity is mandatory for non-compliant outcomes, COMPLIANT clears severity and flag. For `NON_COMPLIANT`, `PARTIALLY_COMPLIANT` or `REQUIRES_VERIFICATION` a **Finding** is created automatically. If an un-finalised report exists it is recalculated (:1375-1528).

**7. Provide feedback (`POST /:id/provide-feedback`, TENANT_REVIEWER).** Only from `REVIEWING`. In one transaction it creates the feedback comments (encrypted) and, for comments with severity `CRITICAL` or `NEEDS_IMPROVEMENT`, auto-creates a `REMEDIATION` task (priority HIGH for CRITICAL, else MEDIUM), then moves the assessment to `FEEDBACK_PROVIDED` (:808-923). After the transaction the organization's admins and managers are emailed and notified.

**8. Start remediation (`POST /:id/remediation`, ORG_ADMIN).** Only from `FEEDBACK_PROVIDED` (422 otherwise). Requires that the reviewer gave at least one FEEDBACK comment or flagged an answer (:981). It then **unlocks only** the answers linked to critical/needs-improvement comments or flagged, and sets `REMEDIATION` in one transaction (:1006-1022).

**9. Fix and resubmit.** The organization edits the unlocked answers and submits again from `REMEDIATION` (step 4).

**10. Complete (`POST /:id/complete`, TENANT_REVIEWER).** Only from `REMEDIATION`. If no report exists one is generated, then `AssessmentReportsService.finalizeReport` runs: it recomputes scores and, in one transaction, marks the report `FINAL` and the assessment `COMPLETED` with `completedAt`. This is "the sole code path that writes `assessment.status = COMPLETED`" (:1048-1077; `assessment-reports.service.ts:386-440`).

**11. Close (`POST /:id/close`, TENANT_AUDITOR).** Only from `COMPLETED`; sets `CLOSED` (:1082-1102).

**12. Follow up (`POST /:id/reassess`, TENANT_MANAGER).** Creates a child assessment pointing at the parent and copies open findings and policy gaps (:1644-1713).

What to notice: every step is a controller route with a role, a service method with an allowed-source-status check, a write (often in a transaction), and then side effects (activity log, audit log, email, notification). The same four ingredients, status guard → write → derived data → side effects, repeat across the modules below.

---

# Part 2 — Concepts

## Modelling a workflow

### Status constants and allowed-source sets (also called: state machine table, domain constants)
- In plain English: Instead of writing "if status is X or Y" inside every method, the allowed starting states for each action are named once in a constants file. A new rule is changed in one place.
- How GRC V2 uses it: `assessments.constants.ts` defines `ASSESSMENT_STATUS` (the nine strings), `ANSWER_STATUS`, flag severity levels, and one array per action: `STATUSES_ALLOWED_TO_START`, `_SUBMIT`, `_REVIEW`, `_PROVIDE_FEEDBACK`, `_START_REMEDIATION`, `_COMPLETE`, `_CLOSE`, plus sets for "answering allowed", "auto-advance on first answer" and "feedback comments allowed" (`apps/api/src/modules/assessments/assessments.constants.ts:1-128`). The file header says the goal: "business-rule changes are made in ONE place, not scattered across the service file". Services use `STATUSES_ALLOWED_TO_REVIEW.includes(assessment.status as any)` and put the allowed set in the error message (`assessments.service.ts:791-795`). Other modules keep similar constants beside the service: evidence categories (`evidence.constants.ts`), VAPT and policy document limits, tenant constants, analytics constants.
- Why it was chosen: The rules are business policy and change often; a constant array is readable by non-programmers and testable. Trade-off: the constants are plain strings, `assessment.status as any` is needed because Prisma's enum type is not the same type as the string constants, so the compiler does not check that a status is valid.
- Interview answer: "We keep the allowed source states per transition in a constants file and the service checks membership, so the lifecycle rules live in one place and error messages can list them."
- Related terms to learn next: Finite state machine, Lookup table vs code, Enum type safety, Policy as data.

### State machine (assessment lifecycle) (also called: workflow, status flow, guarded transitions)
- In plain English: A state machine is a fixed set of states and the allowed moves between them. An assessment can't jump from `DRAFT` to `COMPLETED`; each move is a named action that checks where it starts.
- How GRC V2 uses it: Nine states and eleven transition methods in `AssessmentsService`: `assign` (:412), `startProgress` (:475), automatic advance on the first answer (:550-575), `submit` (:623), `review` (:786), `provideFeedback` (:808), `startRemediation` (:961), `complete` (:1048), `close` (:1082), plus `createReAssessment` (:1644). Notable shapes: `DRAFT` is accepted as a start for submit and start because "some workflows skip the explicit assign step" (constants comments); `REMEDIATION` loops back to `submit`; `COMPLETED` is reachable only through `finalizeReport`. The `CLAUDE.md` status flow lists the same chain.
- Why it was chosen: The real-world audit process has an order, and the backend must refuse out-of-order calls even when the front-end is bypassed. Trade-off: there is no central transition table object (unlike tasks, below); each method checks its own allowed set, so the full graph has to be read across methods.
- Interview answer: "The assessment is a nine-state workflow. Each action method verifies the current state belongs to its allowed set before changing anything, so out-of-order API calls are rejected regardless of the UI."
- Related terms to learn next: Finite state machines, Statecharts, Workflow engines (Temporal, Step Functions), Idempotent transitions.

### Transition guards and HTTP status choice (also called: 400 vs 422 vs 409, business rule errors)
- In plain English: The error code tells the caller what kind of problem it is. Using the same codes consistently lets the front end react correctly.
- How GRC V2 uses it: By behaviour in the code:
  - 400 Bad Request: the action is not valid from the current status (`assign`, `startProgress`, `submit` wrong status, `review`, `provideFeedback`, `complete`, `close`: `assessments.service.ts:422-425, 482-486, 630-634, 791-795, 813-817, 1053-1057, 1087-1091`), unknown severity values, a second report for the same assessment.
  - 422 Unprocessable Entity: a business rule on otherwise valid input: editing a locked answer (:525), submitting with required answers or required evidence missing (:672-684), `startRemediation` from the wrong status or without reviewer feedback (:965-985), feedback comment outside allowed statuses (`addComment`, :1124), reassigning a finished task (`tasks.service.ts:366-371`), editing an approved policy document (`policy-documents.service.ts`).
  - 409 Conflict: duplicates, like re-approving an approved policy document, or a control already in another mapping set (`mapping-set.service.ts:87-99`).
  - 403 Forbidden: authorisation rules inside a service, such as cross-tenant mapping or a non-SUPER_ADMIN creating global mapping sets (`mapping-set.service.ts:54-77`).
  - 404 Not Found: record missing or outside the caller's scope.
  The business-rule list in `CLAUDE.md` states the main one: "reject edits with HTTP 422". One inconsistency is visible: `startRemediation` uses 422 for a wrong status while the other transitions use 400.
- Why it was chosen: Different codes signal different recovery actions to the UI (fix the form vs refresh the page vs ask for access). Trade-off: the 400/422 line is a team convention, not enforced by code, so it varies between methods.
- Interview answer: "We use 400 for invalid state transitions, 422 for business-rule violations like editing locked answers or missing required evidence, 409 for duplicates and 403/404 for access, so the client can tell what to do."
- Related terms to learn next: HTTP semantics, Problem Details, Error taxonomies, Idempotency.

### Who may trigger which step (also called: role per transition, separation of duties)
- In plain English: Different people do different steps. The organization fills in answers and submits; tenant reviewers review and give feedback; tenant auditors close. The route's role annotation enforces this.
- How GRC V2 uses it: In `assessments.controller.ts`: create TENANT_MANAGER/ORG_ADMIN (:49-50), assign ORG_ADMIN (:106-107), start ORG_STAFF (:118-119), submit ORG_MANAGER (:129-130), start-review TENANT_REVIEWER (:144-145), provide-feedback TENANT_REVIEWER (:155-156), remediation ORG_ADMIN (:167-168), complete TENANT_REVIEWER (:178-179), close TENANT_AUDITOR (:189-190), audit fields TENANT_REVIEWER (:258-259), flag TENANT_AUDITOR (:270-271), re-assess TENANT_MANAGER (:356-357). Findings: create and update TENANT_REVIEWER, delete and verify TENANT_AUDITOR, remediation item updates ORG_STAFF (`findings.controller.ts:26-126`). Policies: approval is `@ExactRoles('ORG_ADMIN','ORG_MANAGER')` on purpose, the comment says `@Roles` "would silently admit every TENANT/PLATFORM role too, which the product decision explicitly excludes from approval" (`policies.controller.ts:189-193`).
- Why it was chosen: Models the audit process: the audited party cannot approve its own findings. Trade-off: hierarchical `@Roles` means a higher tenant role passes lower route checks (TENANT roles outrank ORG roles), so exact lists are used where that is unwanted (section 04).
- Interview answer: "Each workflow transition is bound to a role at the route: the organization answers and submits, tenant reviewers review and give feedback, auditors close. Where a higher role must not inherit, we use exact roles."
- Related terms to learn next: Separation of duties, Maker-checker, RBAC vs workflow roles, Four-eyes principle.

### Task state machine (also called: transition map, assignee-only rule)
- In plain English: Tasks have their own, smaller state machine, expressed as a table of "from state → allowed next states".
- How GRC V2 uses it: `assertValidTransition` holds a map: OPEN → IN_PROGRESS or CANCELLED; IN_PROGRESS → OPEN, PENDING_REVIEW or CANCELLED; PENDING_REVIEW → IN_PROGRESS, COMPLETED, REJECTED or CANCELLED; REJECTED → OPEN, IN_PROGRESS or CANCELLED; COMPLETED → PENDING_REVIEW or CANCELLED; CANCELLED → OPEN (`apps/api/src/modules/tasks/tasks.service.ts:941-975`). A forbidden move is HTTP 400. One identity rule: only the assignee can move IN_PROGRESS → PENDING_REVIEW (403 otherwise) (:977-989). Rejecting requires a `rejectionReason` (:311-313); `completedAt` is set on completion and cleared if the task leaves COMPLETED, `rejectionReason` is cleared when leaving REJECTED (:316-331). Terminal statuses (COMPLETED, CANCELLED, REJECTED) block reassign and unassign (:52, :366-371).
- Why it was chosen: A data-driven table is easier to read and test than nested ifs. Trade-off: the status names come from a TypeScript enum in the task DTO file (`tasks/dto/task.dto.ts:25`) while the database type is the Prisma enum, so the two definitions must stay aligned.
- Interview answer: "Tasks use an explicit transition map from each status to its allowed next statuses, plus one actor rule: only the assignee can submit a task for review."
- Related terms to learn next: Transition tables, Guard conditions, Workflow roles, Event sourcing of status changes.

### Pre-seeding rows (also called: materialising answers, createMany from a template)
- In plain English: When an assessment is created, the system creates an empty answer row for every question straight away. The assessment then is a set of rows to fill in, rather than answers that appear on demand.
- How GRC V2 uses it: After creating the assessment, `create` loads the framework's live questions and runs `assessmentAnswer.createMany` with `status: 'PENDING'`, `isLocked: false`, `source: 'MANUAL'`, copying `tenantId`, `organizationId`, `controlId` onto each row (`assessments.service.ts:112-135`). `@@unique([assessmentId, questionId])` guarantees one row per question (`schema.prisma:736`). `startProgress` refuses to start if the answer count is zero ("No answers initialized", :493-497). Progress, scoring and locking all work on the existing rows (`getProgress`, `submit`'s counts, `updateMany` lock). The assessment row and the answers are created by two separate calls, not inside one transaction. `createReAssessment` creates the child assessment and copies findings and gaps; in that method I found no creation of answer rows.
- Why it was chosen: Simple counting and locking queries ("how many required answers are still PENDING"); each answer can carry its own flags, evidence and audit status. Trade-off: creating an assessment writes as many rows as the framework has questions.
- Interview answer: "Creating an assessment pre-creates a pending answer row per question, so progress, locks and audit fields are all just queries over those rows."
- Related terms to learn next: Template instantiation, Bulk insert, Sparse vs dense data, Unit of work.

## Locking, gates and scoring

### Answer locking (also called: isLocked, freeze on submit, selective unlock)
- In plain English: After submitting, the organization must not change its answers, otherwise the reviewer would be judging a moving target. A lock flag on each answer enforces it. During remediation only the answers that need correction are unlocked.
- How GRC V2 uses it: Submit runs `assessmentAnswer.updateMany({ isLocked: true })` and the assessment update in one transaction (`assessments.service.ts:692-704`). `answerQuestion` rejects locked answers with HTTP 422 "Assessment has been submitted and is locked" (:525-529). `startRemediation` unlocks only answers linked to CRITICAL/NEEDS_IMPROVEMENT comments or flagged by the auditor, in the same transaction that sets REMEDIATION (:994-1022). Evidence reuse also respects it: `loadWritableTargetAnswer` returns 422 "ANSWER_LOCKED" and refuses completed or closed assessments (`control-mapping/evidence-reuse.service.ts:38-60`). `CLAUDE.md` lists the rule: "Assessment answers locked after submit — `isLocked = true` on all `assessment_answers` — reject edits with HTTP 422".
- Why it was chosen: The lock is on the row, so the rule holds for every path that writes answers (single, bulk and reuse). Trade-off: the check is per answer in `answerQuestion` rather than on the assessment status, so a status change alone does not lock anything; the lock is applied by `submit`.
- Interview answer: "Submitting locks every answer in a transaction; edits return 422. Remediation unlocks only the answers the reviewer flagged, so correction is targeted."
- Related terms to learn next: Optimistic vs pessimistic locking, Immutability, Row-level flags, Audit freeze.

### Submission gates (also called: required answers, evidence-required, pre-conditions)
- In plain English: Before a state change is accepted, the system checks that the work is actually done.
- How GRC V2 uses it: Four `count` queries run together in a `$transaction`: required answers (`question.isRequired`), required answered, evidence-required, and evidence-required answers that have at least one non-deleted evidence row (`evidence: { some: { deletedAt: null } }`) (`assessments.service.ts:639-670`). Missing required answers give 422 "Cannot submit: x/y required questions answered" (:672-677); missing evidence gives 422 naming the counts (:679-684). `evidenceRequired` is set per question and defaults by type (see Question types below).
- Why it was chosen: Cheap database counts replace loading all answers; the message tells the user what is missing. Trade-off: gates are in the submit method; the answer-level checks are not repeated elsewhere.
- Interview answer: "Submit is gated by database counts: all required questions answered and every evidence-required question has live evidence. If not, the API replies 422 with the numbers."
- Related terms to learn next: Preconditions, Count queries, Validation vs business rules, Quality gates.

### Completion percentage vs compliance score (also called: two scores, single source of truth)
- In plain English: The system computes two different "scores" that mean different things. One is how much of the form was filled in. The other is how compliant the organization is, judged by an auditor. Mixing them up produces misleading reports.
- How GRC V2 uses it: Completion: at submit, `score = answeredRequired / requiredAnswers × 100` rounded to two decimals, saved in `Assessment.score` with `scoreBreakdown` (`assessments.service.ts:686-704`); `getProgress` counts answered answers per domain (:1590-1642). Compliance: `AssessmentReportsService.computeScores` works only on answers with an auditor status (see next concept). Spec 40 records the decision: these "are not two competing implementations of the same formula" — the first is a completion tracker, and the report PDF had been showing it under compliance-looking labels (`spec/modules/40-unified-assessment-scoring.md` §1). Helpers shared by several modules live in `common/utils`: `computeOverallScoreFromDomainScores` ("the single source of truth for that formula", `report-scoring.util.ts:11-25`) and `resolveAnswerDisplayValue` (`answer.utils.ts`).
- Why it was chosen: One formula in one function means the dashboard, the PDF and analytics agree. Trade-off: `Assessment.score` (completion) and the report's overall score (compliance) share the word "score"; readers must know which one a screen shows.
- Interview answer: "Completion percentage and compliance score are separate calculations. We kept the compliance formula in one function and reuse it in the report, PDF and analytics so the numbers always match."
- Related terms to learn next: Single source of truth, Derived metrics, Metric definitions, Data consistency.

### Compliance scoring and verdict (also called: domain score, risk band, verdict rules)
- In plain English: Auditors grade each answer. The system turns those grades into a score per domain, an overall score, a risk level, and a verdict (complies, partially, does not comply).
- How GRC V2 uses it: `computeScores` loads graded answers (`auditorStatus` not null) with their domain, plus non-deleted findings (`assessment-reports.service.ts:60-72`). Per domain: `compliantPct = (compliant + 0.5 × partial) ÷ total × 100`, one decimal (:96-98); `riskLevel` from the percentage: ≥80 LOW, ≥60 MEDIUM, ≥40 HIGH, else CRITICAL (`computeRisk`, :30-35); overall score = unweighted mean of domain percentages (`report-scoring.util.ts`). Verdict (`computeVerdict`, :37-58): any open CRITICAL or HIGH finding (not VERIFIED, RESOLVED or ACCEPTED_RISK) forces `DOES_NOT_COMPLY`; otherwise `COMPLIES` if all findings are closed and the score is ≥ 90; otherwise `PARTIALLY_COMPLIES`. Finding counts by risk level and an "immediate actions" list (open CRITICAL findings, observation truncated to 120 chars after decryption) complete the result. The spec text (spec 40) says HIGH only forces DOES_NOT_COMPLY when the score is below 70; the code comment (:42-49) explains this was changed so an ignored HIGH finding cannot "plateau" at PARTIALLY_COMPLIES, and the code is current.
- Why it was chosen: A transparent, deterministic rule that auditors can explain. Trade-off: half-credit for partial and an unweighted mean of domains are policy choices; question `weight` exists in the schema (`FrameworkQuestion.weight`) but this calculation does not use it.
- Interview answer: "Domain score is compliant plus half of partial over graded answers, overall is the mean of domains, and the verdict is rule-based: any open critical or high finding means does-not-comply, otherwise 90 or more with everything closed is complies."
- Related terms to learn next: Risk-based scoring, Weighted scoring, Deterministic rules engines, Explainability.

### Traffic-light thresholds (also called: score bands, RAG status)
- In plain English: Turn a number into green, amber or red using agreed cut-offs.
- How GRC V2 uses it: `getComplianceTrafficLight(score)`: ≥80 GREEN, ≥60 AMBER, otherwise RED, and `null` ("no score yet") is RED "because that is exactly the kind of thing that needs flagging, not hiding" (`common/constants/compliance-thresholds.constants.ts:1-13`). Used by analytics and by coverage scoring (`coverage.service.ts:254-257`). Report risk levels use a similar but different scale (above).
- Why it was chosen: One definition for the dashboards. Trade-off: two related scales exist, the traffic light for dashboards and the four-level risk band for reports.
- Interview answer: "Dashboard colours come from one helper with named thresholds, and a missing score counts as red on purpose."
- Related terms to learn next: Threshold configuration, Null semantics, Dashboards, SLO bands.

## Auditing and findings

### Auditor panel rules (also called: conditional required fields, cross-field validation)
- In plain English: Some fields are required only when other fields have certain values. A severity must be given when the auditor says an answer is not compliant; for a compliant answer, any old severity or flag must be cleared.
- How GRC V2 uses it: `updateAuditFields` (`assessments.service.ts:1375-1528`): assessment must be `REVIEWING` or later (400); `flagSeverity` must be one of `CRITICAL, HIGH, MEDIUM, LOW, INFORMATIONAL` (constants); an audit status is mandatory on every save; the value is resolved from the incoming field or the stored one so a remarks-only edit is not blocked by existing data (:1415-1423); for `NON_COMPLIANT`, `PARTIALLY_COMPLIANT`, `REQUIRES_VERIFICATION` (`SEVERITY_REQUIRED_AUDITOR_STATUSES`) severity is required (400); for COMPLIANT the code force-clears severity, flag and reason so stale values "do not linger" (:1436-1460). `flagAnswer` separately refuses to flag a COMPLIANT answer (:1560-1562). Remarks are encrypted.
- Why it was chosen: Keeps the data consistent whichever order the client sends fields. Trade-off: these are hand-written rules inside a 150-line method, not DTO validators, because they depend on stored state.
- Interview answer: "The audit endpoint resolves the effective status and severity from the request plus the stored row, requires severity for non-compliant outcomes, and clears it for compliant ones so the data never contradicts itself."
- Related terms to learn next: Cross-field validation, Invariants, Merge-patch semantics, Domain validation.

### Derived records (also called: auto-created finding, auto-created task, system-generated rows)
- In plain English: Some records are created by the system as a consequence of another action, so people do not have to do double entry.
- How GRC V2 uses it:
  - A non-compliant audit outcome creates a Finding if none exists for that answer (`assessments.service.ts:1464-1504`), text from the auditor's remarks or a default sentence, risk level from severity or MEDIUM.
  - Feedback with CRITICAL or NEEDS_IMPROVEMENT severity creates a `REMEDIATION` task linked to the comment and the answer's control (:843-880); the caller can switch it off with `createTasksForCritical === false`.
  - A CRITICAL finding creates a CRITICAL-priority task assigned to the assessment's assignee and emails them (`findings/findings.service.ts:118-190`).
  - System-created tasks record `actorEmail: 'system'` in the activity log. `createInternally` makes tasks for background sources (`tasks.service.ts:850-900`).
  `CLAUDE.md` says "Auto-task on REMEDIATION comment" when `commentType = REMEDIATION`; the code's trigger is the comment's severity (`CRITICAL` or `NEEDS_IMPROVEMENT`), and the task it creates has type `REMEDIATION`.
- Why it was chosen: The Findings Register and the task list reflect the audit outcome without a manual step (comment in `updateAuditFields`). Trade-off: the finding creation inside `updateAuditFields` is wrapped in try/catch so a failure there does not fail the save, which means a finding can be missing when its creation fails.
- Interview answer: "Audit outcomes automatically create findings, and critical feedback automatically creates remediation tasks, linked back to the comment, control or finding that triggered them."
- Related terms to learn next: Domain events, Process managers, Idempotent consumers, Event-carried state.

### Single source of truth for linked values (also called: synced field, blocked edit)
- In plain English: If two records must always agree on a value, make one of them the owner and prevent edits on the other.
- How GRC V2 uses it: A finding linked to an answer takes its `riskLevel` from the answer's severity (`findings.service.ts:61-77`); if the answer has no severity yet, the finding's level is written onto the answer so they start in sync (:68-74). `FindingsService.update` then blocks an independent change with HTTP 400 "synced to the assessment answer's Severity — update it from the Auditor Panel instead" (:270-286). When the auditor changes the severity, the open finding is updated; findings that are VERIFIED, RESOLVED or ACCEPTED_RISK are left alone and a log line records the skip (`assessments.service.ts:1486-1502`).
- Why it was chosen: Prevents drift between what the auditor graded and what the report shows. Trade-off: the finding's edit path is blocked, so changing a finding's risk means going to the auditor panel.
- Interview answer: "For linked findings the answer's severity owns the risk level; the finding mirrors it and rejects direct edits, so the two cannot disagree."
- Related terms to learn next: Denormalisation, Consistency, Source of truth, Derived columns.

### Human-readable sequential codes (also called: F-01, RISK-0001, per-scope counters)
- In plain English: People refer to "finding F-03" or "RISK-0012", not to UUIDs. The system generates these codes when records are created.
- How GRC V2 uses it: Findings: reads all existing codes for the assessment, takes the maximum numeric part and adds one: `F-${String(max+1).padStart(2,'0')}` (`findings.service.ts:85-98`). Risks: `RISK-${String(count + 1).padStart(4,'0')}` where `count` is the number of risks for that tenant and organization (`risks.service.ts:150-154`). Codes are stored in `findingCode` and `riskId` (`schema.prisma`).
- Why it was chosen: Simple and human-friendly, no sequence objects to manage. Trade-off: "count + 1" and "max + 1" are computed in the application, so two simultaneous creations could pick the same number, and the risk count includes soft-deleted rows; `riskId` is not covered by a unique constraint in the schema (`schema.prisma:890-925`) (inferred from the model definition).
- Interview answer: "Findings and risks have readable codes generated in the service from the current maximum or count in their scope. It's simple, and I'd add a unique constraint or a database sequence if concurrent creation became common."
- Related terms to learn next: Database sequences, Gapless numbering, Unique constraints, Race conditions.

### Findings and remediation items (also called: parent-child completion rollup, auto-verify)
- In plain English: A finding is the problem; remediation items are the steps to fix it. When every step is verified the finding is verified automatically.
- How GRC V2 uses it: Models `Finding`, `RemediationItem`, `PolicyGap` (`schema.prisma:1052-1152`); finding statuses OPEN, IN_PROGRESS, RESOLVED, VERIFIED, DEFERRED, ACCEPTED_RISK; remediation statuses NOT_STARTED, IN_PROGRESS, COMPLETED, VERIFIED, DEFERRED. `verify` on a finding requires all its remediation items COMPLETED or VERIFIED (400 otherwise) (`findings.service.ts:310-335`). `verifyRemediationItem` verifies the item and, if every item of that finding is VERIFIED, verifies the finding too and sets `resolvedAt` (:442-477). `createRemediationItem` derives `targetDate` from the report date (or now) plus `targetDays` (:357-394). Observation, recommendation, root cause and verification notes are encrypted.
- Why it was chosen: Matches the audit follow-up process. Trade-off: the rollup runs in the service after the update, not in one transaction with it.
- Interview answer: "Remediation items roll up: when all items of a finding are verified, the finding becomes verified automatically, and verifying a finding by hand requires its items be done."
- Related terms to learn next: Aggregate roots, Rollups, Parent/child consistency, Domain events.

### Keeping a report in sync (also called: derived data refresh, best-effort recalculation)
- In plain English: A report stores computed numbers. When the inputs change, the numbers must be refreshed, but a refresh failing should not block the original change.
- How GRC V2 uses it: `FindingsService.syncReport` recalculates an existing non-FINAL report after every finding create, update, verify or delete, inside try/catch with the comment "a report hiccup here must never block the finding mutation that triggered it" (`findings.service.ts:34-48`). `updateAuditFields` does the same after each audit save (`assessments.service.ts:1510-1518`). `recalculate` itself refuses FINAL reports (400) (`assessment-reports.service.ts:354-385`).
- Why it was chosen: Reviewers see current scores without pressing "Recalculate". Trade-off: the sync is best-effort; a failure leaves the report stale until the next sync (logged, not retried).
- Interview answer: "Reports are refreshed automatically after changes, best effort: failures are logged but never block the user's change, and finalised reports are never touched."
- Related terms to learn next: Materialised views, Cache invalidation, Eventual consistency, Write-through.

### Report lifecycle and finalisation (also called: draft vs final, immutable snapshot)
- In plain English: A report is a draft while work continues. Finalising freezes the numbers and records who did it and when; afterwards it cannot be edited or recalculated.
- How GRC V2 uses it: `AssessmentReport` is unique per assessment (`assessmentId @unique`, `schema.prisma:1154-1160`) with `reportStatus` DRAFT, PENDING_SITE_VERIFICATION, FINAL, SUPERSEDED. `generateReport` is allowed once the assessment is REVIEWING or later, refuses a second report ("Use recalculate"), and stores verdict, risk, per-severity counts, `domainScores` and `immediateActions` as columns (`assessment-reports.service.ts:196-253`). `updateReport` and `recalculate` reject FINAL (:325-385). `finalizeReport` recomputes, then in one `$transaction` writes the report as FINAL with `reportDate`, `finalizedById`, `finalizedAt` and the assessment as COMPLETED with `completedAt` (:386-430); it then emails the org admin and notifies ORG_ADMIN and TENANT_ADMIN, each in its own try/catch ("non-fatal"). There is no persisted overall score column; it is derived from `domainScores` on read (:316-322, `report-scoring.util.ts`). When a re-assessment is created, a FINAL parent report becomes SUPERSEDED (`assessments.service.ts:1704-1710`).
- Why it was chosen: Auditors need a frozen record of what was concluded. Trade-off: the stored `domainScores` is JSON, so queries over domain scores use raw SQL or in-memory work (section 03).
- Interview answer: "Reports are drafts that recalculate automatically until someone finalises them. Finalising is one transaction that freezes the report and completes the assessment; after that it's read-only, and a later re-assessment marks it superseded."
- Related terms to learn next: Immutable records, Snapshotting, Soft state machines, Audit evidence retention.

### Re-assessment chain (also called: follow-up assessment, carry-forward)
- In plain English: After an assessment, a follow-up (30-day review, 90-day re-assessment, annual audit) starts from the open problems of the previous one.
- How GRC V2 uses it: `createReAssessment` finds the parent in scope, refuses if an active child exists ("only one active child at a time": any child whose status is not COMPLETED or CLOSED) (`assessments.service.ts:1644-1662`), creates a child with `parentAssessmentId`, `reAssessmentType` (THIRTY_DAY_REVIEW, NINETY_DAY_REASSESSMENT, FINAL_COMPLIANCE, ANNUAL_AUDIT, AD_HOC), the same framework and organization; a THIRTY_DAY_REVIEW starts at REVIEWING, others at DRAFT (:1665-1678). It then copies the parent's open findings (OPEN, IN_PROGRESS, DEFERRED) and open policy gaps (NOT_STARTED, IN_PROGRESS) onto the child by stripping id and timestamps and re-inserting (:1680-1698), and marks a FINAL parent report SUPERSEDED. `getAssessmentHistory` and `getComplianceTrend` read the chain (section 03 for the recursive query). Spec 19 describes what carries forward and what does not (answers and comments are not copied).
- Why it was chosen: The follow-up starts with only what is still open. Trade-off: the copies are inserted one by one in a loop without a surrounding transaction.
- Interview answer: "A re-assessment is a child assessment pointing at its parent. It carries forward only open findings and gaps, there can be only one active child at a time, and finalising supersedes the parent's report."
- Related terms to learn next: Versioned records, Parent-child hierarchies, Carry-forward logic, Audit cycles.

## Tasks and risks

### Task assignment and its history (also called: reassignment rules, audit trail of ownership)
- In plain English: Who a task is assigned to changes over time. Every change is recorded as its own row, so you can see who had it, who changed it, and when.
- How GRC V2 uses it: `assign` rejects terminal tasks (422), requires the assignee to be an active user of the task's own organization (422 "Assignee must be an active member of this task's organization"), updates `assignedTo`, writes a `TaskAssignmentHistory` row (previous and new assignee, who, their role) and emails the new assignee (`tasks.service.ts:363-414`, `recordAssignmentHistory` :902-917). `unassign` does the same with a null assignee (:416-459). `getAssignmentHistory` returns the rows in order with names resolved in one batched lookup (:461-497). Creating a task with an assignee also writes the first history row (:121). The table has RLS (section 03).
- Why it was chosen: Spec 36/37 added reassignment and unassignment with organization scope; the history is append-only. Trade-off: history writes are separate statements after the task update, not one transaction.
- Interview answer: "Ownership changes are recorded in an append-only history table with previous and new assignee, actor and role. Assignment is validated: terminal tasks can't be reassigned and the assignee must belong to the task's organization."
- Related terms to learn next: Audit trail, Append-only tables, Slowly changing dimensions, Temporal data.

### Duplicate-work guard (also called: one active task per question, conditional uniqueness in code)
- In plain English: Two people shouldn't be given the same job at the same time. When a task is created for an assessment question, the system checks no live one exists.
- How GRC V2 uses it: In `create`, when both `assessmentId` and `questionId` are given, it looks for a non-deleted task for that question whose status is not COMPLETED or CANCELLED and which is not past due (`dueDate` null or in the future) and rejects with 400 naming the due date (`tasks.service.ts:79-100`). There is an index on `questionId` (`schema.prisma:804`) but no unique constraint for this rule.
- Why it was chosen: The "not past due" rule means an overdue task can be superseded, which a plain unique constraint cannot express. Trade-off: it is a read-then-write check in code, so two simultaneous requests could both pass; this is the kind of rule the control-mapping tables enforce with constraints instead.
- Interview answer: "Creating a task for a question first checks that no active, not-overdue task exists. It's an application-level check because the 'overdue frees the slot' rule doesn't map to a simple unique constraint."
- Related terms to learn next: Conditional unique indexes, TOCTOU races, Idempotency keys, Business-rule constraints.

### Risk register (also called: inherent vs residual risk, treatment workflow state)
- In plain English: A risk is scored before controls (inherent) and again after treatment (residual). A treatment decision (mitigate, accept, transfer, avoid) moves it through statuses.
- How GRC V2 uses it: Model `Risk` with `inherentLikelihood/Impact`, `residualLikelihood/Impact`, `treatment`, `status` (OPEN, MITIGATING, ACCEPTED, CLOSED), `reviewDate`, `nextReviewDate`, `controlIds` (UUID array), `tags` (`schema.prisma:890-925`). `treat` maps the decision to a status: MITIGATE → MITIGATING, ACCEPT → ACCEPTED, AVOID and TRANSFER → OPEN, and stores treatment notes (encrypted) and residual scores (`risks.service.ts:370-427`, switch :385-396). `close` refuses an already-closed risk (:429-462). `review` stamps `reviewDate`, `reviewedBy` and optionally `nextReviewDate` (:464-500). Risks are created for the caller's own organization with encrypted description (:147-210).
- Why it was chosen: Standard risk-register practice (ISO 27005 style, inferred). Trade-off: `controlIds` is an array of UUIDs, not a link table, so the database does not enforce that the controls exist.
- Interview answer: "Risks carry inherent and residual likelihood and impact. A treatment decision sets the status, reviews are time-stamped with a next review date, and every change is recorded in history."
- Related terms to learn next: Risk matrix, ISO 27005, Risk appetite, Residual risk.

### Computed fields (also called: derived columns, rating from likelihood × impact, shared function)
- In plain English: Some values are not stored because they can always be calculated from other values. A risk's rating is likelihood times impact mapped to a band.
- How GRC V2 uses it: `getRiskRating(score)` lives in `@grc/shared`: ≤4 LOW, ≤9 MEDIUM, ≤15 HIGH, otherwise CRITICAL (`packages/shared/src/types/index.ts:79-87`). The risks module wraps it as `getRiskRating(likelihood, impact)` returning `{ score, rating }` and its comment says the shared tiers replaced "a locally duplicated (and previously off-by-one) boundary check" (`risks.service.ts:40-50`). `addComputedRatings` attaches `inherentRating` and `residualRating` to every returned risk, or null when an input is missing (:87-109). Nothing is saved for the rating. Likewise the report's overall score is derived (above).
- Why it was chosen: Shared code means the front end and back end use the same boundaries, and stored ratings can't go stale. Trade-off: the rating cannot be filtered or sorted in SQL; heatmaps and stats compute in memory.
- Interview answer: "Ratings are computed from likelihood and impact by a function in the shared package, used by both the API and the front end, so there's no stored rating to drift."
- Related terms to learn next: Derived vs stored data, Generated columns, Shared libraries, Boundary conditions.

### Risk history snapshots (also called: before/after state, change-type labels)
- In plain English: Each change to a risk stores its previous and new state with a label such as CREATED or TREATMENT_APPLIED.
- How GRC V2 uses it: `recordHistory` inserts into `risk_history` the previous and new state (decrypted copies), a `changeType` and notes (`risks.service.ts:119-141`). Labels used: `CREATED`, `UPDATED`, `TREATMENT_APPLIED`, `CLOSED`, `REVIEWED` (:177, :344, :412, :453, :491). `getHistory` returns it (:526). The model has RLS and an index on `riskId` (`schema.prisma:927-946`).
- Why it was chosen: A readable timeline of a risk's life; also feeds the audit log. Trade-off: the snapshots hold decrypted text in a JSON column (inferred from `decryptRisk` passing decrypted states), so sensitive risk descriptions are stored in history unencrypted; I did not find encryption applied to `previousState/newState`.
- Interview answer: "Every risk change writes a history row with the previous and new state and a change type, giving a per-risk timeline in addition to the global audit log."
- Related terms to learn next: Event sourcing, Temporal tables, Audit trail, Snapshots vs diffs.

### Heatmap aggregation (also called: in-memory group by, bucketed counts)
- In plain English: A risk heatmap is a grid of likelihood by impact with a count in each cell. Here it is built by fetching open risks and counting them in code.
- How GRC V2 uses it: `getHeatmap` fetches the organization's non-closed risks once and builds two views, inherent and residual, with `buildHeatmapCells`: a Map keyed `likelihood:impact`, counting and listing risks, skipping risks missing that view's scores, sorted by score descending, plus a summary of counts per rating (`risks.service.ts:578-668`). `getMatrix` is the inherent-only older form (:550-576).
- Why it was chosen: Risk registers are small per organization, so grouping in memory is simple and reuses the rating function. Trade-off: it would not scale to very large registers (inferred).
- Interview answer: "The heatmap fetches the open risks once and buckets them in memory, building inherent and residual views from the same query."
- Related terms to learn next: SQL GROUP BY, Pivoting, Aggregation pushdown, Materialised views.

## Evidence

### Evidence types and upload rules (also called: file category limits, MIME allowlist, storage key)
- In plain English: Evidence proves a control is met. It can be a file, a link, a text note or a screenshot. Each file type has its own allowed formats and size limit.
- How GRC V2 uses it: Types FILE, URL, TEXT, SCREENSHOT (`Evidence`, `schema.prisma:847-888`). `EVIDENCE_FILE_LIMITS` per category: document ≤ 50 MB (pdf, Office, text), image ≤ 10 MB, screenshot ≤ 10 MB (png, jpeg), archive ≤ 100 MB, video ≤ 500 MB; `resolveEvidenceFileCategory` decides the category from type and mimetype and returns null if not allowed (`evidence.constants.ts:23-90`). Multer's outer limit is the largest category and the outer MIME list is the union (:56-66). `upload` enforces category and size (400), builds the key `{tenant}/{org}/{year}/{month}/{evidenceId}/{sanitised filename}` with a pre-generated id, encrypts the bytes, stores via `IStorageProvider`, encrypts key and filename in the row, and requires `url` for URL type and `textContent` (encrypted) for TEXT (`evidence.service.ts:62-168`, `evidence.utils.ts:6-17`). Evidence can attach to an assessment, an answer, a task or a control. Deleting evidence soft-deletes it and its reuse links together (`softDelete`, :359-382).
- Why it was chosen: Limits come from the SRS "File Size & Type Limits" section (comment in `evidence.constants.ts`). Trade-off: MIME type comes from the upload header, so the check is as reliable as that header (inferred).
- Interview answer: "Evidence is typed. Files are validated by category with their own size limits, encrypted before storage under a tenant/org/date/evidence path, and linked to an assessment, answer, task or control."
- Related terms to learn next: Content sniffing, Virus scanning, Multipart uploads, Object storage key design.

### Evidence expiry job (also called: scheduled state flip, valid-until)
- In plain English: Evidence can have a validity window. A nightly job marks evidence whose end date has passed as expired and tells the uploader.
- How GRC V2 uses it: `checkExpiry` runs for each active tenant inside `withTenantContext`; per tenant it selects non-deleted evidence with `isExpired: false` and `validUntil < now`, sets `isExpired: true` in one `updateMany`, then groups the items by uploader and returns reminders; the loop then emails (`evidence-expiring`) and notifies each uploader (`evidence.service.ts:437-535`; cron `@Cron(EVERY_DAY_AT_MIDNIGHT)` in `evidence.scheduler.ts:11`). Failures per tenant or per recipient are caught and the loop continues.
- Why it was chosen: A stored `isExpired` flag makes list filters simple (`isExpired` query option). Trade-off: the flag lags until the nightly run.
- Interview answer: "A midnight job flips expired evidence to `isExpired` per tenant under that tenant's context and notifies uploaders, continuing past per-tenant failures."
- Related terms to learn next: Cron scheduling, Idempotent jobs, Time-based state, Notification batching.

## Frameworks and mapping

### GLOBAL vs PRIVATE frameworks (also called: shared catalogue vs tenant-owned content)
- In plain English: Standard frameworks (ISO 27001, SOC 2...) are maintained by the platform and visible to everyone. Tenants can create their own private frameworks that only they see.
- How GRC V2 uses it: `Framework.type` (`GLOBAL` or `PRIVATE`) and a nullable `tenantId` (null = GLOBAL) (`schema.prisma:444-470`). Reads use `buildTenantVisibilityFilter(tenantId)`: for a tenant caller `OR [{ tenantId: null }, { tenantId }]`, for a null-tenant caller only global rows (`frameworks.service.ts:56-62, 106-112`; `common/helpers/global-or-tenant.helper.ts`). `create` sets `tenantId` null for GLOBAL, the caller's tenant for PRIVATE (:140-147); editing and deleting use `assertFrameworkBelongsToTenant`, which filters by the caller's own `tenantId`, so a global framework simply is not found for a tenant user, with a log note that this is "security-relevant" (:997-1013). `type` and `tenantId` cannot change after creation (:181-200). Database policy split read/write for the same rule (section 03). Controllers use exact roles for framework administration (section 04).
- Why it was chosen: `CLAUDE.md`: "GLOBAL frameworks: only SUPER_ADMIN creates/edits; PRIVATE: only that tenant sees them." Trade-off: in `create`, a non-SUPER_ADMIN requesting a GLOBAL framework only logs a warning in the service; the exact-roles on the route are what restricts it (`frameworks.controller.ts:76-305`).
- Interview answer: "Frameworks are either global (tenant null, platform-owned) or private to a tenant. Reads show global plus own; edits are scoped to the caller's tenant so global ones are not editable, and the database policy repeats it."
- Related terms to learn next: Multi-tenant shared data, Reference data, Copy-on-write, Visibility filters.

### Framework tree and tree-walk (also called: domain → control → question, duplicate, export)
- In plain English: A framework is a tree: domains contain controls, controls contain questions. Duplicating or exporting the framework means walking the whole tree.
- How GRC V2 uses it: Models `FrameworkDomain`, `FrameworkControl`, `FrameworkQuestion` with `orderIndex` and soft delete (`schema.prisma:472-543`). `getFullStructure` loads the nested tree with `include` and `where deletedAt: null` at each level (`frameworks.service.ts:773-813`). `duplicateFramework` and `exportFramework` share one generic `walkFrameworkTree` that takes three transformer functions (domain, control, question) and returns the transformed tree; duplicate generates fresh UUIDs and wires each child to its transformed parent's new id, "so there is no way for a child to end up referencing the original tree's id" (`frameworks.service.ts:815-868, 869-995`). The copy is created as a PRIVATE framework named "<name> (Copy)" (stripping repeated "(Copy)" suffixes) and all rows are inserted in one `$transaction` with three `createMany` calls.
- Why it was chosen: One walker for two features avoids two copies of the tree logic. Trade-off: the whole tree is held in memory during duplication.
- Interview answer: "Duplicate and export share one tree-walk with pluggable transformers, so child ids are derived from the transformed parent, and the duplicate is written in one transaction."
- Related terms to learn next: Tree traversal, Visitor pattern, Bulk insert, Deep copy.

### Question types and evidence-required defaults (also called: typed questions, per-type defaults)
- In plain English: Each question has a type (yes/no, multiple choice, text, scale, file upload ...) that decides how it is answered and displayed. Some types imply evidence.
- How GRC V2 uses it: `QuestionType` enum: YES_NO, YES_NO_PARTIAL_NA, IMPLEMENTED_STATUS, MULTIPLE_CHOICE, SINGLE_CHOICE, TEXT, SCALE, FILE_UPLOAD, DATE, NUMBER (`schema.prisma:56-67`). Structured answers go into JSON `answerValue`; text and dates go into the encrypted `answerText`; `resolveAnswerDisplayValue` returns one display string either way (`common/utils/answer.utils.ts:1-17`). `resolveEvidenceRequired(type, requested)` sets the default for `evidenceRequired` (`frameworks.service.ts:39`, used at :511). `isNegativeAnswer` identifies NO or NOT_IMPLEMENTED for gap-analysis reports (`answer.utils.ts:19-36`).
- Why it was chosen: One answer table for every question kind. Trade-off: `answerValue` is untyped JSON, so the shape per type is a convention verified by helper functions (the comment references a front-end file for the contract).
- Interview answer: "Questions are typed; structured answers are stored as JSON, free text as encrypted text, and small helpers resolve either into a display value or a 'negative answer' flag."
- Related terms to learn next: Polymorphic data, JSON schema validation, Discriminated unions, EAV model.

### Pairwise control mapping (also called: edge table, upsert)
- In plain English: The first way to say "control A in ISO is related to control B in SOC 2" is a row for each pair.
- How GRC V2 uses it: `ControlMapping` (`sourceControlId`, `targetControlId`, `mappingType`, notes) with `@@unique([sourceControlId, targetControlId])` (`schema.prisma:545-558`). `addMapping` rejects source equal to target (409) and uses `upsert` on the compound unique key so the same pair is created or updated, logging which (`frameworks.service.ts:627-700`); `deleteMapping` deletes the row (:701-751, the one hard delete here). Spec 34 says this stays as "spec 27's independent, ad-hoc pairwise CRUD" separate from the new hub model.
- Why it was chosen: Simple and flexible. Trade-off: pairwise links grow quickly and do not express "these five controls are the same idea" (why the hub model was added).
- Interview answer: "Pairwise mappings are an edge table with a unique pair and upsert semantics; it's simple but not suited to groups of equivalent controls."
- Related terms to learn next: Graph in SQL, Many-to-many tables, Upsert, Transitive closure.

### Mapping Set (hub model) (also called: canonical group, star model instead of a mesh)
- In plain English: Instead of linking every control to every equivalent control, group equivalent controls into one "set" (for example "MFA for privileged access") and make each framework's control a member of the set.
- How GRC V2 uses it: `MappingSet` and `MappingSetControl` (`schema.prisma:571-625`). `create` checks: no control twice, no two controls from the same framework, none already in another live set, then decides the set's tenant: if the controls come from two different tenants' private frameworks the request is 403; global-only sets need SUPER_ADMIN; a private control's tenant must be the caller's (`mapping-set.service.ts:54-195`, `resolveTenantDerivation` :54-77). The set and its members are created in one transaction. A member has a `matchStrength` EQUIVALENT or PARTIAL. Removing a set soft-deletes the set and hard-deletes its member rows in one transaction so the controls can join another set (:320-345). Siblings of a control are the other members of its set; "there is no transitive traversal to even accidentally introduce" (`coverage.service.ts:79-86`). Spec 34 "What V1 Got Wrong" explains this redesign.
- Why it was chosen: The group is the mapping, one row per member, no pairwise mesh to generate or keep consistent. Trade-off: a control can only belong to one set at a time (`@@unique([controlId])`).
- Interview answer: "We replaced pairwise links with a hub: a mapping set groups equivalent controls across frameworks, with at most one control per framework and one set per control, enforced by unique constraints."
- Related terms to learn next: Star schema, Canonical data model, Equivalence classes, Entity resolution.

### App-checked and database-checked rules (also called: pre-check for friendly errors, constraint as backstop)
- In plain English: A rule can be checked in code to give a nice message, and also enforced in the database so it holds even if the code misses a case or two requests race.
- How GRC V2 uses it: `assertControlsNotAlreadyMapped` queries first and names the conflicting set in a 409, with the comment that it mirrors the database unique index `mapping_set_controls_controlId_key` "checked here first so the caller gets a clear, named-set error instead of a generic 409 from a raw constraint violation" (`mapping-set.service.ts:80-99`). The same rule is the unique constraint (`schema.prisma:611-612`). The evidence-link idempotency is a partial unique index (section 03).
- Why it was chosen: Friendly errors plus a guarantee under concurrency. Trade-off: the rule is written twice and must be changed together.
- Interview answer: "Rules that must never break live in the database as constraints, and the service pre-checks them only to produce readable errors."
- Related terms to learn next: Unique constraints, Constraint violation handling, Defence in depth, TOCTOU.

### Evidence reuse (also called: cross-framework evidence link, eligibility re-check)
- In plain English: If evidence already proves "MFA is enforced" for ISO, it can also support SOC 2's equivalent control. Reuse links that evidence to the other answer, but only when the two controls are in the same mapping set.
- How GRC V2 uses it: `reuseSingle` loads the target answer in the caller's scope (422 if locked or the assessment is COMPLETED/CLOSED), requires the evidence to belong to the same organization (403 "ORG_MISMATCH"), returns `already_linked` if a live link exists, and re-checks eligibility server-side: the evidence must be attached, originally or by an earlier link, to an answer whose control shares a mapping set with the target control; the lookup uses `not: targetControlId` so evidence on a different answer of the same control does not match itself (`evidence-reuse.service.ts:36-190`). The new `EvidenceLink` records provenance: `sourceAssessmentAnswerId`, `mappingSetId`, and `matchStrength` copied at that moment (denormalised so history survives later set changes, comment at `schema.prisma:613-619`). `unlink` soft-deletes the link and logs it; deleting the evidence soft-deletes all its links.
- Why it was chosen: The service "never trusts that the FE's prior coverage-discovery response is still accurate". The e2e tests check an ORG_STAFF of another org and even a tenant-wide admin get zero candidates across organizations (`apps/api/test/control-mapping-isolation.e2e-spec.ts:167-188`). Trade-off: evidence reuse stays inside one organization; cross-org reuse is rejected for every role.
- Interview answer: "Reuse is a link row with provenance. The server re-verifies eligibility itself via the mapping set, requires the same organization, is idempotent, and refuses locked answers and finished assessments."
- Related terms to learn next: Provenance, Denormalised snapshots, Re-validation on the server, Idempotent writes.

### Bulk operation with per-item results (also called: partial success, batch)
- In plain English: When a user applies many links at once, one bad pair shouldn't undo the rest. The response lists what happened to each.
- How GRC V2 uses it: `reuseBulk` runs all pairs in one transaction but catches each pair's error and returns `status: 'rejected'` with a reason for that item, plus counts (`evidence-reuse.service.ts:203-222`). It uses the same inner function as the single path, with the transaction client passed in (the `PrismaClientOrTx` type from section 03). `bulkAnswer` in assessments is a plain loop over `answerQuestion` (`assessments.service.ts:607-621`).
- Why it was chosen: Better UX for batches. Trade-off: because failures are caught inside one transaction, a failing statement inside PostgreSQL would normally abort the transaction; here the rejections come from the code's own checks, not from SQL errors (inferred).
- Interview answer: "Bulk endpoints return a result per item instead of failing the whole batch, reusing the single-item logic with the transaction client."
- Related terms to learn next: Partial failure, Idempotency, Batch APIs, Transaction savepoints.

### Coverage and the cross-framework dashboard (also called: mapped vs reusable, batched aggregation)
- In plain English: Coverage tells you how much of an assessment could be satisfied by evidence already gathered for equivalent controls elsewhere.
- How GRC V2 uses it: `getReusableCandidates` lists candidate evidence for one answer. `getAssessmentCoverageSummary` counts answers that have mapped siblings (`mappedAnswers`) and those whose siblings already have evidence in the same organization (`reusableAnswers`); `coveragePercentage` is reusable ÷ mapped × 100 with one decimal, null if nothing is mapped (`coverage.service.ts:198-252`). `getFrameworkCoverageDashboard` rolls up per framework, batched: one query per data source for the whole scope, not per organization or control, and keyed per organization (`orgControlKey`) so one organization's evidence is never counted as another's (:272+). The scope rule is spelled out in code comments: ORG roles are always pinned to their own organization and only tenant-wide roles may narrow by `organizationId` (`visibilityScopeFilter`, :87-107). Traffic lights come from `getComplianceTrafficLight`.
- Why it was chosen: Cross-framework reuse is the product's differentiator for compliance effort; batching keeps it fast at tenant-wide scale ("50+-organization"). Trade-off: more complex queries and a deliberate second "coverage" number distinct from the analytics evidence coverage ("so the two coverage numbers never appear unlabeled side by side").
- Interview answer: "Coverage is computed per organization in batched queries: how many answers have mapped siblings, and how many of those siblings already have evidence. It never pools evidence across organizations."
- Related terms to learn next: N+1 avoidance, Composite keys, Aggregation queries, Compliance mapping.

## Policies, VAPT, billing

### Policy versioning by approval (also called: immutable versions, container + document)
- In plain English: A policy is a container; people upload candidate documents; only when an admin approves one does it become the next official version. Approved versions never change.
- How GRC V2 uses it: `Policy` (with `currentVersion`, 0 meaning no approved document yet, and `currentDocumentId`) and `PolicyDocument` (`isApproved`, `version` set only at approval, `approvedBy`, `approvedAt`) (`schema.prisma:1318-1370`, comments). `upload` validates MIME and size, encrypts bytes, stores under a tenant/org/policy/document key, creates tags (`policy-tags.service.ts`) and notifies org admins (`policy-documents.service.ts:52-112`). `update` and `withdraw` are allowed only for pending documents, by the owner or a manager (`assertOwnerOrManager`): an approved document returns 422 "immutable"; withdraw soft-deletes (:198-300). `approve` returns 409 if already approved, then in one transaction sets the document approved with `version = policy.currentVersion + 1` and updates the policy's `currentVersion` and `currentDocumentId`; it writes audit and activity entries and notifies the uploader (:309-377). `versions` lists approved documents newest first with approver names resolved in one batched lookup (`policies.service.ts:223-257`). Approval is `@ExactRoles('ORG_ADMIN','ORG_MANAGER')` (above).
- Why it was chosen: Spec 45 design: "Approving a PolicyDocument is the ONLY thing that advances Policy.currentVersion". Trade-off: `currentVersion + 1` is computed from a value read before the transaction; two simultaneous approvals could choose the same number (inferred; no lock is taken).
- Interview answer: "A policy is a container with an integer version that only moves when a document is approved, in one transaction. Pending documents can be edited or withdrawn; approved ones are immutable."
- Related terms to learn next: Document versioning, Maker-checker approval, Immutable records, Optimistic locking.

### Version chain by root id (also called: parentId + version number, re-upload)
- In plain English: Re-uploading an updated report creates a new version of the same document family. All versions point at the first one.
- How GRC V2 uses it: `VaptReport` has `parentId` and `version` (`schema.prisma:1428-1460`). `upload` (with `parentId` in the DTO) finds the target in scope, sets `rootId = target.parentId ?? target.id`, takes `aggregate._max.version` over the root and its children, and sets `nextVersion = max + 1`; a new upload with no parent starts at version 1 (`vapt-reports/vapt-reports.service.ts:84-110`). Checks before storing: MIME allowlist and size (400), `assessmentDate` not in the future, and tenant roles must name an organization that belongs to their tenant. The file is encrypted and stored like evidence (key tenant/org/date/id/filename). `findVersions` lists the family (:248). The AI analysis of these reports is section 06.
- Why it was chosen: Flat root-pointing chains are easy to query (one `OR`). Trade-off: version numbering is computed in code from a max, like the readable codes above.
- Interview answer: "Versions of an uploaded report all point at the root, and the next version is the maximum in the family plus one."
- Related terms to learn next: Version chains, Adjacency list vs root pointer, Document management, Optimistic concurrency.

### Quota enforcement (also called: plan limits, subscription check, fail-open)
- In plain English: A customer's plan limits how many organizations it can create. Before creating one, the system checks the limit.
- How GRC V2 uses it: `BillingService.checkOrgQuota(tenantId)` reads the tenant's latest tenant-level subscription with its plan: no subscription → allowed; CANCELLED → denied (`SUBSCRIPTION_CANCELLED`); TRIAL, ACTIVE, PAST_DUE → read `features.maxOrgs` from the plan JSON: `'unlimited'` or missing → allowed; a number → compare with the count of non-deleted organizations (denied with `LIMIT_REACHED` when current ≥ limit); an unknown format → allowed ("fail open so a misconfigured plan never hard-locks a tenant") (`billing/billing.service.ts:40-118`, constants `common/constants/subscription.constants.ts`). `OrganizationsService.create` calls it for non-platform callers and returns 403 with a message naming the plan and limit; platform roles skip the check (`organizations.service.ts:56-72`). `PAST_DUE` counts as active "because the tenant is in a grace period". `getUsage` reports usage against limits.
- Why it was chosen: Plans are data (JSON `features`), so limits change without code. Trade-off: only organization quota is enforced in this service (users are only reported in `getUsage`), and the count-then-create is not locked.
- Interview answer: "Plan limits live in the plan's JSON features; creating an organization checks subscription state and the count, platform roles bypass it, and unknown plan formats fail open so a bad config can't lock a customer out."
- Related terms to learn next: Entitlements, Feature flags, Metered billing, Grace periods.

## Cross-cutting patterns

### Side effects after the write (also called: post-commit notifications, email, activity, audit)
- In plain English: Once the main change is saved, the system tells people (email, in-app notification) and records what happened. These extras must not undo or block the main change.
- How GRC V2 uses it: A repeated shape: the write (often a transaction), then `activityLog.log(...)`, `auditLog.record(...)`, `notifications.notify(...)` (all fire-and-forget, section 02), and `email.send(...)` with `.catch(...)` or try/catch. Examples: `assign` and `submit` email and notify without awaiting failures (`assessments.service.ts:437-465, 712-760`); `finalizeReport` wraps email and notifications in separate try/catch blocks marked non-fatal (`assessment-reports.service.ts:406-470`); `provideFeedback` sends its emails after the transaction commits, not inside it (:870-923); recipients are collected in a Map keyed by email so a person who is both manager and assignee gets one message (:884-894). Audit records carry `oldValues`/`newValues`.
- Why it was chosen: A mail outage must not fail an audit step. Trade-off: no retries or outbox, and no guarantee the audit entry exists if the process stops at the wrong moment; this is the fire-and-forget trade-off from section 02.
- Interview answer: "Core changes commit first; emails, notifications and logs follow without blocking, and de-duplicate recipients. A failure in those never rolls back the business change."
- Related terms to learn next: Outbox pattern, Transactional messaging, Retries and dead letters, Event-driven side effects.

### Per-tenant scheduled scans (also called: cron job over all tenants)
- In plain English: Reminder jobs run on a schedule without a logged-in user. They have to visit every tenant, one at a time, under that tenant's own database context.
- How GRC V2 uses it: A common structure in tasks (overdue and due-in-48-hours), risks (review due) and evidence (expiry): the cron method loads all ACTIVE, non-deleted tenants, then for each runs `withTenantContext(prisma, tenantId, '', db => collect...)` to gather reminders inside the tenant's RLS context, then sends emails and notifications outside that transaction, catching errors per tenant and per recipient so one failure does not stop the rest (`tasks.service.ts:676-790`, `risks.service.ts:765-830`, `evidence.service.ts:437-488`; comment: "TenantContextInterceptor never runs for @Cron jobs ... each tenant must be scanned under its own withTenantContext() transaction"). Recipients are the assignee plus ORG_ADMIN and ORG_MANAGER of the organization, de-duplicated by email (`tasks.service.ts:789-848`). Schedules: tasks and risks 8 am, evidence midnight (`*.scheduler.ts`). More on scheduling and queues: section 06.
- Why it was chosen: Required by RLS: without a tenant context a job would see no rows. Trade-off: the per-task loop looks up assignee and managers per task, one set of queries per overdue task.
- Interview answer: "Our reminder crons iterate tenants and run each tenant's query inside a tenant-scoped transaction, then send mail outside it, isolating failures per tenant and recipient."
- Related terms to learn next: Cron expressions, Distributed locks for cron, Idempotent scheduled jobs, Batching.

### Comments with severity and visibility (also called: feedback comments, internal flag)
- In plain English: Reviewer comments can be general, feedback, or remediation notes, carry a severity, and can be internal (visible only to reviewers).
- How GRC V2 uses it: Enums `CommentType` (FEEDBACK, REMEDIATION, GENERAL) and `CommentSeverity` (SATISFACTORY, NEEDS_IMPROVEMENT, CRITICAL) (`schema.prisma:108-118`). `addComment` allows FEEDBACK comments only when the assessment is REVIEWING, FEEDBACK_PROVIDED or REMEDIATION (422 otherwise); content is encrypted; `isInternal` defaults false (`assessments.service.ts:1104-1144`). `getComments` accepts an `isInternal` filter, decrypts safely and resolves author names with one batched lookup (:1146-1175). Posting is TENANT_REVIEWER and above (`assessments.controller.ts:296-297`); `CLAUDE.md` rule: "Feedback only after submission". The policy comment thread (spec 46) is tenant-to-org one-directional: org users can read, only tenant roles post (`policies.controller.ts:206-214`).
- Why it was chosen: Feedback drives remediation tasks; internal notes let reviewers talk privately. Trade-off: `getComments` only filters internal comments when the caller passes the flag; whether org users are shown internal ones depends on the controller call (I did not trace the controller's handling).
- Interview answer: "Comments are typed with severity and an internal flag; feedback comments are only allowed after submission, and critical ones create remediation tasks."
- Related terms to learn next: Visibility flags, Row-level filtering, Threaded comments, Moderation.

### Domain constants and shared enums (also called: one place for a rule, @grc/shared)
- In plain English: Constants and enums used by both API and web live in a shared package; module-specific rules live in constants files beside the module.
- How GRC V2 uses it: `@grc/shared` exports activity/audit actions, notification types, `CheckType`, `getRiskRating`, `PASSWORD_REGEX`, `TaskStatus` and others (`packages/shared/src/`); services import them (for example `ActivityAction`, `AuditAction`, `NotificationType`, `getRiskRating` in `risks.service.ts`). Module constants: `assessments.constants.ts`, `evidence.constants.ts`, `reports.constants.ts`, `vapt-reports.constants.ts`, `policy-documents.constants.ts`, and shared ones in `common/constants` (`role-hierarchy.ts`, `subscription.constants.ts`, `compliance-thresholds.constants.ts`). `CLAUDE.md` says the API team defines shared contracts and the web team consumes them.
- Why it was chosen: One definition per rule for both apps; the Dockerfile builds `@grc/shared` first (`apps/api/Dockerfile`). Trade-off: a shared build step, and Prisma enums are separate definitions that must match.
- Interview answer: "Enums and rules used by both API and front end live in a shared package; module-specific rules sit in a constants file next to the service."
- Related terms to learn next: Monorepo packages, Contract-first design, API types sharing, Enum drift.

---

# Part 3 — Cheat sheet to remember

**Assessment states and who moves them**
| From → To | Action | Role (route) |
|---|---|---|
| DRAFT/ASSIGNED → ASSIGNED | assign | ORG_ADMIN |
| DRAFT/ASSIGNED → IN_PROGRESS | start / first answer | ORG_STAFF |
| any open → SUBMITTED | submit (locks answers) | ORG_MANAGER |
| SUBMITTED → REVIEWING | start-review | TENANT_REVIEWER |
| REVIEWING → FEEDBACK_PROVIDED | provide-feedback (+tasks) | TENANT_REVIEWER |
| FEEDBACK_PROVIDED → REMEDIATION | remediation (unlock flagged) | ORG_ADMIN |
| REMEDIATION → COMPLETED | complete / finalise report | TENANT_REVIEWER |
| COMPLETED → CLOSED | close | TENANT_AUDITOR |

**Rules to name in an interview**
- Allowed-source sets per transition; 400 for bad state, 422 for business rules, 409 duplicate.
- Pre-seeded answer rows; lock on submit; unlock only what is flagged.
- Submit gates by `count` queries (required answers, required evidence).
- Two scores: completion (at submit) and compliance (auditor graded: domain = compliant + ½ partial, overall = mean, open critical/high → does not comply).
- Derived records: finding from non-compliant audit status, task from critical feedback or critical finding.
- Report: draft recalculates automatically, finalise in one transaction, then read-only; re-assessment supersedes.
- Risks: computed ratings from a shared function; history snapshots; heatmap built in memory.
- Frameworks: global (tenant null) vs private; tree-walk for duplicate and export.
- Mapping Set hub: one control per framework per set, one set per control, tenant derivation, evidence reuse re-verified server-side, per-organization coverage.
- Policies: version only moves on approval, approved documents immutable.
- Fire-and-forget side effects after commit; per-tenant cron scans under tenant context.

**Where things are**
| Topic | File |
|---|---|
| Assessment lifecycle | `modules/assessments/assessments.service.ts` and `.constants.ts` |
| Reports and scoring | `modules/assessment-reports/assessment-reports.service.ts`, `common/utils/report-scoring.util.ts` |
| Findings | `modules/findings/findings.service.ts` |
| Tasks | `modules/tasks/tasks.service.ts` |
| Risks | `modules/risks/risks.service.ts`, `packages/shared/src/types/index.ts` |
| Evidence | `modules/evidence/evidence.service.ts`, `evidence.constants.ts` |
| Frameworks | `modules/frameworks/frameworks.service.ts` |
| Mapping, coverage, reuse | `modules/control-mapping/*.service.ts` |
| Policies | `modules/policies/policies.service.ts`, `policy-documents.service.ts` |
| VAPT upload and versions | `modules/vapt-reports/vapt-reports.service.ts` |
| Quota | `modules/billing/billing.service.ts`, `modules/organizations/organizations.service.ts` |

**Deliberately not used (trade-offs, not defects)**
- No generic workflow engine or state-machine library; transitions are checked in each method (tasks use a map).
- No database sequences for readable codes; counts and maximums are computed in the service.
- No event bus or outbox for derived records and notifications; they are created directly in the service after the write.
- No question weighting in compliance scoring even though the schema has `weight`.
- No locking or unique constraint for the task duplicate guard, policy version number or risk code.


---

# 06 — Integrations, background work, observability, testing and delivery

Source read: `/home/rohankarmacharya/Documents/grcv2`, branch `grc/learning-guide` (from `dev`), commit `ffc0249`. Backend folder: `apps/api/`. Paths below are relative to the repo root; module paths are under `apps/api/src/modules/` and provider paths under `apps/api/src/providers/`.

What this section covers: everything that makes the API more than request-and-response. That is the work that runs in the background (queues, workers, schedulers), the code that talks to other systems (GitHub, Stripe, Gemini, SMTP, S3), the records the system keeps about itself (activity log, audit log, notifications), how it is tested, and how it is built and shipped. At the end it also records what the team learned moving from the earlier Go/MongoDB version (V1) to this Postgres version.

Earlier sections are assumed: section 02 (modules, providers and tokens), section 03 (`withTenantContext`), section 04 (encryption and signed URLs), section 05 (domain rules that trigger several of these jobs).

---

# Part 1 — Worked example: one report, from the HTTP call to the emailed link

A user asks for a "Compliance Summary" PDF. Generating it can take seconds, so the API does not do the work inside the request. Every piece below points at the code.

**1. The request.** `POST /reports` reaches `ReportsService.request(type, params, user)` (`apps/api/src/modules/reports/reports.service.ts:26`). It first validates the parameters for that report type (an assessment report needs `assessmentId`, an audit export needs a date range, others need none: `reports.utils.ts:40-53`).

**2. A row first, then a job.** The service inserts a `reports` row with `status: 'QUEUED'` and the requester's ids, then calls `reportsQueue.add('generate', { reportId, type, params, tenantId, organizationId, requestedBy })` and returns the row at once (`reports.service.ts:29-52`). The HTTP call ends here; the user sees a QUEUED report in the list.

**3. The queue.** The job goes into Redis through Bull. The queue's defaults say: keep the last 100 completed and 50 failed jobs, try up to 3 times, wait 5 seconds and back off exponentially (`apps/api/src/providers/queue/queue.module.ts:24-29`).

**4. A processor picks it up.** `ReportsProcessor.handleGenerate` is registered with `@Processor(QUEUES.REPORTS)` and `@Process('generate')` (`reports.processor.ts:30,44`). It lives in the same API codebase and runs in whichever container is running the app (see "Same image as API and worker").

**5. One transaction does the work.** Inside `withTenantContext(prisma, tenantId, organizationId, async db => {...})` (section 03) the job sets the report to `GENERATING`, calls `ReportsGenerationService.generate`, builds the storage key, encrypts the bytes with `encryptBuffer`, uploads through `IStorageProvider`, and updates the row to `READY` with encrypted file key and name, size and `generatedAt` (`reports.processor.ts:57-83`). The generation service picks a generator by type: three PDF generators using React-PDF and three XLSX generators using ExcelJS (`reports.generation.service.ts:45-85`). Tenant white-label colours are read once and passed in (`:87-99`).

**6. Failure path.** If anything throws, the transaction rolls back (so the report stays `QUEUED`, not stuck at `GENERATING`), the processor logs the error and rethrows so Bull retries (`reports.processor.ts:112-123`). Only after the last attempt does `@OnQueueFailed() handleFailed` set `FAILED` and write a failure activity-log entry (`:126-165`). The failed list is hidden from the report list because "the failure is already recorded in the Activity Log" (`reports.service.ts:54-58`).

**7. Tell the user.** After the transaction commits the processor logs a REPORT_GENERATED activity, builds a signed download URL valid for 3,600 seconds (`getSignedUrl`, section 04), emails it using the `report-ready` template, and creates an in-app notification (`reports.processor.ts:85-111`).

**8. Download.** `GET /reports/:id/download` re-checks tenant and organization scope, decrypts the file key, and returns a fresh signed URL (`reports.service.ts:116-130`). The API serves and decrypts the bytes (section 04).

What to notice: row first, job second, small job payload (ids only), all database work in one tenant-scoped transaction, retries by the queue, final failure recorded by a handler, and notification last. The same shape appears in the VAPT analysis and the GitHub scan below.

---

# Part 2 — Concepts

## Background work

### Job queue (Bull on Redis) (also called: message queue, task queue, background jobs)
- In plain English: A queue is a to-do list kept outside the web request. The API drops a job on the list and answers the user right away; a worker takes jobs off the list and does the slow work. If the worker crashes, the job is still on the list.
- How GRC V2 uses it: `@nestjs/bull` (Bull 4) with Redis. `QueueModule` is a global module that calls `BullModule.forRootAsync` with the Redis host, port and password from config and `registerQueue` for five names: `email`, `reports`, `github-sync`, `notifications`, `vapt-analysis` (`apps/api/src/providers/queue/queue.module.ts:5-41`). Three queues have processors: reports (`reports.processor.ts:30`), github-sync (`integrations/github/github-sync.processor.ts:17`), vapt-analysis (`vapt-reports/vapt-analysis.processor.ts:31`). The `email` and `notifications` queues are registered but have no processor: emails are sent directly and notifications are written with `setImmediate` (section 02); the `email` queue object is used only to `ping` Redis in the health check (`health.controller.ts:15-30`). The overview doc names "BullMQ" as the queue (`docs/architecture/overview.md`); the code uses Bull (`bull`, `@nestjs/bull`).
- Why it was chosen: Reports, GitHub scans and AI calls take long or can fail, and users should not wait (the decisions table says "Reports, emails, GitHub checks are async"). Trade-off: a Redis dependency, and a job can be lost if Redis loses data (Compose runs Redis with `--appendonly yes`, `infra-compose.yml:32`).
- Interview answer: "Slow work like report generation, AI analysis and GitHub scans goes through a Bull queue on Redis. The request inserts a row, enqueues a job and returns; a processor in the same codebase does the work with retries."
- Related terms to learn next: BullMQ vs Bull, At-least-once delivery, Dead-letter queues, Redis persistence (AOF/RDB).

### Producer and processor (also called: queue.add, @Processor, @Process, consumer)
- In plain English: The producer is the code that adds jobs; the processor is the class that handles them. Both are normal Nest classes.
- How GRC V2 uses it: Producers inject the queue with `@InjectQueue(QUEUES.X)` and call `add(name, payload, options)`: `ReportsService` (`reports.service.ts:22,34`), `IntegrationsService.triggerScan` (`integrations.service.ts:56,474`), `VaptAnalysisService.requestAnalysis` (`vapt-analysis.service.ts:31,106`). Processors are classes with `@Processor(QUEUE)` and a method with `@Process(jobName)`; job names are constants (`GITHUB_SYNC_JOB = 'run-checks'`, `VAPT_ANALYSIS_QUEUE_JOB = 'analyze'`, `'generate'`). Processors get the usual DI (`PrismaService`, `EncryptionService`, storage and AI tokens), so job code is ordinary service code.
- Why it was chosen: Nest's Bull wrapper keeps producers and consumers in one codebase and one deployment. Trade-off: processors run inside the API process unless you start a separate one (next concept).
- Interview answer: "Producers inject a queue and add a named job; processors are decorated classes in the same project, so they reuse our services and providers."
- Related terms to learn next: Competing consumers, Job names and routing, Concurrency settings, Dedicated worker processes.

### Job payload design (also called: ids not objects, snapshot in the job)
- In plain English: A job should carry only what it needs to find its work: ids and a few values. The worker loads the rest when it runs, so it sees current data and the payload stays small and free of secrets.
- How GRC V2 uses it: Report jobs carry `reportId`, `type`, `params`, `tenantId`, `organizationId`, `requestedBy` (`reports.processor.ts:21-28`). VAPT analysis carries `vaptAnalysisId`, `vaptReportId`, tenant, organization, requester (`vapt-analysis.processor.ts`). The GitHub scan carries `integrationId`, tenant, organization and a snapshot list `repoFullNames` taken when the scan was triggered; the processor "uses this list, not the DB" because the selection flags are cleared on completion (`integrations.service.ts:471-481`, comment). The tenant and organization ids travel in the job because the processor has no request and must set tenant context itself.
- Why it was chosen: Small, serialisable payloads, tenant identity explicit. Trade-off: a snapshot (repos) can differ from what the database says by the time the job runs; here that is intended.
- Interview answer: "Our jobs carry ids and the tenant context, never secrets or entities. Where selection might change before the job runs, like which repos to scan, we snapshot it in the payload."
- Related terms to learn next: Idempotent jobs, Payload size limits, Serialisation, Context propagation.

### Retry with backoff and final-failure handler (also called: attempts, exponential backoff, @OnQueueFailed)
- In plain English: Failures are often temporary (a network blip). The queue retries a job a few times with growing pauses. Only when every attempt has failed should the system declare the work failed and tell someone.
- How GRC V2 uses it: Defaults: `attempts: 3`, `backoff: { type: 'exponential', delay: 5000 }` (`queue.module.ts:24-29`). In the processors, `handleFailed` is decorated `@OnQueueFailed()`; it compares `job.attemptsMade` with `job.opts.attempts` (default constant 3) and returns early, logging "will retry", until the last attempt; then it marks the row `FAILED` inside `withTenantContext` and writes a failure activity entry (`reports.processor.ts:126-165`; `vapt-analysis.processor.ts:129-170`, where `errorMessage` is capped at 1,000 characters and "never carries a stack trace" per `vapt-analysis.constants.ts`). The main method catches, logs and rethrows so Bull sees the failure ("This catch only adds visibility", comments in both processors).
- Why it was chosen: Transient provider errors (Gemini, storage) are common. Trade-off: a permanently broken job still uses three attempts. The GitHub processor does it differently: it catches the error inside the job, opens a second transaction to mark the integration `FAILED`, and does not rethrow, so Bull does not retry a scan (`github-sync.processor.ts:26-75`).
- Interview answer: "Jobs retry three times with exponential backoff. A failed-handler only marks the work as failed once attempts are exhausted, so users don't see failures for things that succeed on retry."
- Related terms to learn next: Exponential backoff with jitter, Poison messages, Dead-letter queues, Idempotency.

### Job state as a database row (also called: status column, polling-friendly jobs)
- In plain English: The queue knows whether a job ran, but users need to see progress in the product. So each long job also has a row with a status the front end can read.
- How GRC V2 uses it: Reports: `QUEUED → GENERATING → READY | FAILED` in `Report.status`, kept as a free string with a constants object (`reports.constants.ts:3-9`). VAPT: `VaptAnalysis.status` `PENDING → PROCESSING → COMPLETED | FAILED`, enum `VaptAnalysisStatus` (`schema.prisma:1462-1467`), with `errorMessage` and provenance fields `aiProvider`, `aiModel`; a re-request resets the same row (`vapt-analysis.service.ts:55-86`, one analysis per report: `vaptReportId @unique`, `schema.prisma:1473`). GitHub: `OrgIntegration.scanStatus` `IDLE → RUNNING → COMPLETED | FAILED` plus `lastScanStartedAt` (`github.constants.ts:30-35`).
- Why it was chosen: The UI polls a normal endpoint instead of talking to the queue. Trade-off: the row and the queue can disagree if a job dies silently, which the next concept addresses.
- Interview answer: "Each long-running job has a status row the UI reads. Producer sets QUEUED, processor moves it through the states, and the final-failure handler sets FAILED."
- Related terms to learn next: Job status APIs, Server-sent events, Polling vs push, State machines.

### Worker transaction and tenant context (also called: all-or-nothing job body)
- In plain English: A job runs without a request, so it must set its own tenant context. Wrapping the whole job in one transaction also means either everything the job wrote is kept or none of it is.
- How GRC V2 uses it: All three processors wrap their database work in `withTenantContext` (section 03): reports (`reports.processor.ts:57`), VAPT (`vapt-analysis.processor.ts:55`), GitHub (`github-sync.processor.ts:36`). The comments spell out the consequence: "Any throw here rolls back the GENERATING write too, leaving the report at QUEUED between retries — handleFailed() only finalizes FAILED once Bull's retries are exhausted" (`reports.processor.ts:52-56`). Generators receive `ctx.db`, "always the withTenantContext transaction client, never the bare PrismaService" (`reports/generators/generator.types.ts:10-17`). The AI token ledger takes the same `tx` so its write rides the job's transaction (`ai-token-usage.service.ts`, comment).
- Why it was chosen: RLS needs the tenant context on the connection, and a transaction gives both. Trade-off: external calls (storage upload, the AI call) happen inside the open transaction, which holds a database connection for their duration, and a rollback does not undo the already-uploaded file; the `withTenantContext` timeout defaults to 5 minutes.
- Interview answer: "Every worker wraps its database work in a tenant-scoped transaction, so RLS works outside HTTP and a failed attempt leaves no half-written state before the retry."
- Related terms to learn next: Transaction timeouts, Long transactions, Saga pattern, Compensating actions.

### Double-trigger guard and stale-job healing (also called: already-running check, timeout-based auto-reset)
- In plain English: If a user clicks "scan" twice, you don't want two scans. And if a worker dies mid-job and leaves the status at "running", something must clear it.
- How GRC V2 uses it: `triggerScan` returns `success: false, status: 'ALREADY_RUNNING'` when `scanStatus` is RUNNING and the scan is not stale (`integrations.service.ts:442-470`). `isScanStale` is "the single source of truth": RUNNING for longer than `GITHUB_SCAN_TIMEOUT_MS` (10 minutes) (`:60-69`, `github.constants.ts:43`). `getIntegration` auto-heals: a stale RUNNING scan is flipped to FAILED on read, with an activity entry `INTEGRATION_SCAN_STALE_AUTO_RESET` so the side effect is visible (`:247-300`). `resetScan` lets a user reset a stuck RUNNING or FAILED scan manually (:492-530). VAPT: a second analysis request while PENDING or PROCESSING gets HTTP 422 "already in progress" (`vapt-analysis.service.ts:50-53`).
- Why it was chosen: The job's last act (set COMPLETED or FAILED) can be skipped if the process is killed, and the user would be stuck. Trade-off: healing is lazy (on read), so the status can stay stale until someone looks; there is no queue-level lock, the guard is the status column (read-then-write).
- Interview answer: "We guard against double triggers with the status column and heal stuck jobs with a timeout: a scan RUNNING for more than ten minutes is treated as dead, reset to FAILED on read, and the reset is logged."
- Related terms to learn next: Visibility timeout, Heartbeats, Distributed locks, Idempotency keys.

### Same image as API and worker (also called: worker container, scaling background processes)
- In plain English: A "worker" is just the same program run as another copy. It handles queue jobs without serving users, so heavy jobs don't slow the website.
- How GRC V2 uses it: `app-compose.yml` defines `backend` and `worker` from the same image `ghcr.io/ripplebytes/grcv2-api` with the same `CMD ["node","apps/api/dist/main.js"]` (`app-compose.yml:45-47,101-103`, `apps/api/Dockerfile:64`); the worker has no port mapping and no health check, and the backend has both. Because Nest registers processors in every instance of the app, both containers consume jobs, and both run the `@Cron` schedulers. I found no distributed lock or leader election around cron jobs (no lock code in `apps/api/src`), so a scheduled job runs once per running instance; the per-tenant reminder jobs would therefore run in each (inferred from the shared image and the absence of locks).
- Why it was chosen: One image, one build, simple deployment. Trade-off: scaling workers also scales cron executions, and the HTTP container also processes jobs.
- Interview answer: "The worker is the same image as the API without exposed ports. Both consume jobs; the queue guarantees each job goes to one of them, but scheduled jobs are per instance, so we'd need a lock if we scaled out."
- Related terms to learn next: Separate entrypoints per process type, Leader election, Redlock, Horizontal scaling.

### Scheduled jobs (also called: cron, ScheduleModule, @nestjs/schedule)
- In plain English: Some work happens on a clock, not because of a request: daily reminders, nightly cleanup.
- How GRC V2 uses it: `ScheduleModule.forRoot()` in `AppModule` (`app.module.ts:63`) and `@Cron(...)` methods: task reminders (overdue and due soon) 8 am (`tasks/tasks.scheduler.ts:11,18`), risk review reminders 8 am (`risks/risks.scheduler.ts:11`), billing trial-expiring reminders 8 am (`billing/billing.scheduler.ts:11`), evidence expiry at midnight (`evidence/evidence.scheduler.ts:11`), activity log retention at midnight (`activity-log.service.ts:243`) and audit log retention at 1 am (`audit.service.ts:238`, `@Cron('0 1 * * *')`), "offset from activity log retention at midnight". Schedulers are thin classes that call a service method and log errors; the service loops tenants under tenant context (section 05). The billing scheduler rethrows after logging (`billing.scheduler.ts:11-26`).
- Why it was chosen: In-process cron is the least infrastructure. Trade-off: the schedule lives in code and runs per instance; times are the server's time zone (not set in code).
- Interview answer: "Daily reminders and retention jobs use Nest's `@Cron` in thin scheduler classes that call services. They're in-process, so with several instances we'd need a lock."
- Related terms to learn next: Cron expressions, Distributed cron, Time zones in schedulers, Idempotent scheduled work.

### Retention jobs (also called: archive then delete, log expiry)
- In plain English: Logs grow forever unless something removes them. A retention job moves old rows to "archived" and later deletes them.
- How GRC V2 uses it: Activity log: rows older than `ACTIVITY_LOG_ARCHIVE_DAYS` (default 30) get `archivedAt` set; archived rows older than `ACTIVITY_LOG_DELETE_DAYS` (default 365) are deleted (`activity-log.service.ts:37-46,243-270`). Audit log: rows older than `AUDIT_LOG_RETENTION_DAYS` (default 730) are deleted, nightly at 1 am (`audit.service.ts:36,238-249`). These are two of the six hard deletes noted in section 03.
- Why it was chosen: Bounded table size while keeping audit history for two years. Trade-off: the retention jobs run on the app's normal connection across all tenants at once and rely on the platform bypass in RLS where a policy exists (`activity_logs` has a tenant policy; `audit_logs` has none) (section 03).
- Interview answer: "Activity logs are archived after 30 days and deleted after a year; audit logs are kept for 730 days. All the windows are environment variables with these defaults."
- Related terms to learn next: Table partitioning, Data lifecycle, Compliance retention periods, Soft vs hard delete.

## Integrations

### External services behind interfaces (also called: provider pattern, adapter)
- In plain English: Each outside service (file storage, AI, email, GitHub checks) is hidden behind the app's own small interface. Business code talks to the interface; a concrete class talks to the vendor.
- How GRC V2 uses it: `IStorageProvider` with `STORAGE_PROVIDER` (local or S3), `IAIProvider` with `AI_PROVIDER` (Gemini), `IDocumentNormalizer` with `DOCUMENT_NORMALIZER`, `IGitHubCheck` with `GITHUB_CHECKS` (Dependabot) (section 02 for the wiring). Services that are not behind an interface: `EmailService` (nodemailer directly), `BillingService` (Stripe SDK directly), GitHub OAuth calls (plain `fetch`). So the pattern covers the pieces where the team expects a second implementation, and the rest talk to one vendor directly.
- Why it was chosen: Swappable storage and AI vendors; testable with mocks. Trade-off: each interface adds code, so single-vendor integrations skipped it.
- Interview answer: "We abstracted storage, AI and the repo checks behind interfaces because those have a realistic second implementation. Email, Stripe and GitHub OAuth call their one vendor directly."
- Related terms to learn next: Adapter pattern, Anti-corruption layer, Vendor lock-in, Ports and adapters.

### Storage providers (also called: local disk vs S3, lazy client, server-side encryption)
- In plain English: Files go through one interface; a setting decides whether they land on the server's disk or in an S3 bucket.
- How GRC V2 uses it: `LocalStorageProvider` writes under `LOCAL_STORAGE_PATH` (default `/var/grc/uploads`) with `fs`, creating folders on demand; `delete` ignores a missing file; `getSignedUrl` returns the API's own signed URL (`providers/storage/local-storage.provider.ts`). `S3StorageProvider` builds its `S3Client` lazily: credentials are read with `getOrThrow` only when the S3 driver is actually used ("not merely because Nest instantiates this provider"), uploads with `ServerSideEncryption: 'AES256'`, downloads by collecting the stream into a Buffer, and `exists` is a `HeadObject` that returns false on any error (`s3-storage.provider.ts`). Both providers' signed URLs point at `/api/storage/...` on the API, so S3 needs no AWS credentials just to mint a link (comment above `getSignedUrl`). In production Compose the local path is a bind mount owned by uid 1001 (`app-compose.yml:55-60`). `STORAGE_DRIVER` chooses the provider (`storage.module.ts:17-24`).
- Why it was chosen: Local disk for development and small deployments, S3 for scale, same calling code. Trade-off: downloads always go through the API (section 04), and `minio` is in the dependencies and in the local compose file but there is no MinIO-specific provider in the code; MinIO would be reached through the S3 class, which reads AWS-named variables (inferred).
- Interview answer: "Files go through `IStorageProvider`. The S3 client is created lazily so local environments don't need AWS credentials, and both drivers produce signed URLs that point at our API so we can decrypt on the way out."
- Related terms to learn next: Object storage, Presigned URLs, Streaming downloads, S3-compatible storage.

### Email sending (also called: SMTP, nodemailer, templates, white-label sender)
- In plain English: The app sends email (invites, reminders, report links) through an SMTP server, from HTML templates filled with data.
- How GRC V2 uses it: `EmailService` builds a nodemailer transport from `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, and credentials from either `SMTP_USER/SMTP_PASS` or `SMTP_EMAIL/SMTP_PASSWORD`; on port 587 without implicit TLS it requires STARTTLS (`email.service.ts:44-72`). `send(template, to, data, tenantId?)` renders one of 14 named templates (`EmailTemplate` union: verify-email, reset-password, invite-user, assessment-assigned, task-overdue, report-ready, trial-expiring, ...) with tenant colours and display name from `whiteLabelSettings` (`:76-110`, `renderTemplate` :149). The sender address is always the platform's verified address; only the display name is tenant-customisable, because a tenant domain would not be SPF/DKIM aligned and mail could be "silently accepted-then-dropped" (comment :84-89). Failures are logged with hints for SMTP codes 550, 535, 553/554 and rethrown "so callers can react (e.g. roll back a just-created user row)" (:95-111), which `UsersService` does (section 03). Other callers fire and forget with `.catch`. Branding lookup failures fall back to default styling (:115-130). There is no queue in between: `send` awaits the SMTP call.
- Why it was chosen: Minimal moving parts; MailHog in local Compose catches mail. Trade-off: a slow SMTP server slows the caller unless it detaches; there is no retry of failed emails.
- Interview answer: "Email goes straight through nodemailer with in-code templates. Branding only changes the display name, never the sender address, to protect deliverability. Errors are rethrown so callers that depend on delivery, like invites, can roll back."
- Related terms to learn next: SPF/DKIM/DMARC, Transactional email providers, Outbox pattern, Template engines.

### AI provider layer (also called: IAIProvider, structured output, LLM abstraction)
- In plain English: The app asks a large language model to read a document and answer in a fixed JSON shape. Hiding the vendor behind an interface keeps the feature code independent of one vendor.
- How GRC V2 uses it: `IAIProvider` has `providerName`, `defaultModel`, `isConfigured`, `generateStructuredOutput<T>(prompt, input, schema)` and `generateText` (`providers/ai/ai.interface.ts`). The doc comment says implementations "must use the provider's native structured output support ... so a malformed response fails loudly instead of silently". `GeminiProvider` calls `generateContent` with `responseMimeType: 'application/json'` and a `responseSchema`, throws on an empty response, parses the JSON, and returns token usage (`gemini.provider.ts:24-56`). Files are uploaded once through Gemini's Files API and referenced by URI, polling until processing finishes, because inline base64 can exceed the request cap (`:75-110`). The factory in `AiModule` chooses the driver from `AI_DRIVER` (default `gemini`, other values throw; a missing key only logs a warning) (`ai.module.ts:14-30`). `requestAnalysis` checks `isConfigured` first and answers 503 instead of queueing a job that can never work (`vapt-analysis.service.ts:37-40`; interface comment: "check this before queuing work"). The prompt and the JSON schema are constants beside the feature (`vapt-analysis.constants.ts`: severity, reason, summary, all required). The processor encrypts `reason` and `summary` before saving and records which provider and model produced them (`vapt-analysis.processor.ts:70-95`).
- Why it was chosen: Spec 51 ("AI analysis layer") designed the seam; it is generic so later AI features reuse it. Trade-off: the interface fits Gemini's capabilities; another provider might need adaptations; the default model name is a code constant.
- Interview answer: "AI calls go through one interface that returns typed, schema-validated JSON plus token usage. The Gemini driver uses native structured output and the Files API, features check `isConfigured` before enqueuing, and results are stored encrypted with the model that produced them."
- Related terms to learn next: Structured output / JSON schema, Prompt versioning, Model fallback, LLM evaluation.

### Document normalizer (also called: input adapter, DOCX to text, pass-through for PDF)
- In plain English: Different file types need different handling before an AI model can read them. One class decides, so features don't repeat it.
- How GRC V2 uses it: `DocumentNormalizer.supports(mime)` accepts DOCX plus PDF, PNG, JPEG and WebP; PDF and images pass through as raw bytes (`{ kind: 'file' }`), DOCX is converted to text with `mammoth` (`{ kind: 'text' }`) because Gemini has no native DOCX support (`providers/ai/document-normalizer.ts`). The interface comment calls it "the ONLY place format-specific handling lives". The VAPT processor throws if the file type is unsupported (`vapt-analysis.processor.ts:61-64`).
- Why it was chosen: A new AI feature reuses it. Trade-off: the supported list is a hard-coded set of types.
- Interview answer: "One normalizer turns uploads into either raw bytes or extracted text, so any AI feature that takes a file reuses the same format handling."
- Related terms to learn next: Adapter pattern, Text extraction, OCR, Content-type sniffing.

### AI token usage ledger (also called: usage metering, append-only, polymorphic reference)
- In plain English: AI calls cost money. Every call writes a usage row (tokens in and out, provider, model) so cost can be reported per tenant and feature.
- How GRC V2 uses it: `AiTokenUsage` is an append-only table with no `updatedAt` or `deletedAt` ("same convention as AuditLog/ActivityLog"); `feature` is an enum (`AiFeature.VAPT_ANALYSIS`), and `featureRefId` points at the calling feature's own row without a foreign key because the target table differs per feature (`schema.prisma:1497-1525`). `AiTokenUsageService.record(db, params)` takes the job's tenant transaction client and writes the row (`ai-token-usage.service.ts`). Provider usage is mapped to prompt, completion (candidates plus thinking tokens) and total (`gemini.provider.ts:58-66`). RLS is enabled on the table (`20260917065543_.../migration.sql:75-77`).
- Why it was chosen: Spec 53 generic usage tracking; adding a new AI feature only needs an enum value. Trade-off: polymorphic pointers have no referential integrity.
- Interview answer: "Every AI call records its token counts in an append-only ledger keyed by feature and reference id, written in the job's own transaction so it commits with the result."
- Related terms to learn next: Metering and billing, Polymorphic associations, Append-only logs, Cost allocation.

### OAuth 2.0 authorisation code flow (also called: GitHub connect, state parameter, token exchange)
- In plain English: To read a customer's GitHub data, the user is sent to GitHub to approve access. GitHub sends back a short code, and the server swaps it for an access token. A random "state" value ties the return trip to the person who started it.
- How GRC V2 uses it: `getGitHubOAuthUrl` refuses if the organization already has an active integration (409), creates a 32-byte random `state`, stores `{ orgId, tenantId }` in Redis under `github:oauth:state:<state>` for 10 minutes, and returns the authorize URL with scopes `repo,security_events,read:org,read:user` (`integrations.service.ts:76-106`, `github.constants.ts:1-12`). The callback is `@Public()` (GitHub redirects the browser there): it rejects a missing or unknown `state`, deletes it so it is one-time, exchanges the code for a token with a 15-second timeout (`fetchWithTimeout`), checks whether the user belongs to a GitHub organization (else connects as a personal account), encrypts the token with AES-256-GCM, and upserts the `OrgIntegration` inside `withTenant(tenantId, ...)` because no request context exists on a public route (`:108-245`). Every failure redirects to the front end with an `error=` code instead of throwing. `disconnect` revokes the token at GitHub (best effort) "so it can't be used even if our encryption key is compromised" before marking the integration disconnected (`:532-580`).
- Why it was chosen: Standard OAuth for delegated access; Redis TTL keys make state storage simple and self-expiring. Trade-off: the scopes (`repo`) are broad because Dependabot alerts need them (comment on the constant).
- Interview answer: "GitHub connect is the OAuth code flow. We store a random one-time state in Redis with a ten-minute TTL, validate and delete it on the callback, encrypt the token, and revoke it at GitHub on disconnect."
- Related terms to learn next: PKCE, CSRF and the state parameter, Scopes and least privilege, Token revocation.

### Integration checks as strategies (also called: IGitHubCheck, orchestrator, pass/fail recovery)
- In plain English: A "check" is a small test run against a customer's GitHub repo (for example "are there open Dependabot alerts?"). Each check follows a common shape, so new checks plug in, and one orchestrator runs them all and decides what to do with the results.
- How GRC V2 uses it: `IGitHubCheck { checkType; run(context, input) }` (`github/checks/github-check.interface.ts:20-25`) with one implementation, `DependabotCheck`, registered under the `GITHUB_CHECKS` token (section 02). `GitHubCheckOrchestratorService.runChecksForIntegration` decrypts the token, then loops repos × checks inside the job's transaction (`github-check-orchestrator.service.ts:23-56`). A check that throws becomes an ERROR result instead of crashing the scan. Results: NOT_APPLICABLE and ERROR are saved as `GithubCheckResult` rows only (ERROR also sends an email); PASS and FAIL also record `Evidence` rows with `source: GITHUB`. On the first FAIL it creates a HIGH-priority REMEDIATION task with metadata `{ source: 'GITHUB_CHECK', ... }` and links it to the result; a repeat FAIL links the existing task instead of creating another. On PASS after a FAIL it moves the open task to `PENDING_REVIEW` and adds a system comment saying "This is a signal, not confirmation — please review and close this task manually" (`:58-296`).
- Why it was chosen: Each new check is a class plus one line in the module factory ("add the class to providers ... push to the array", comment in `integrations.module.ts`). The "do not auto-close" rule keeps a human in charge of closure. Trade-off: all repos run sequentially inside one transaction, so a large scan holds one connection for the whole run.
- Interview answer: "Checks implement a tiny interface and are injected as an array; one orchestrator runs them, turns failures into evidence and a single remediation task, and on recovery moves the task to review instead of closing it."
- Related terms to learn next: Strategy pattern, Plugin architecture, Compliance automation, Idempotent task creation.

### Calling external HTTP APIs safely (also called: timeouts, rate-limit headers, pagination caps)
- In plain English: Outside servers can be slow, rate-limited, or return huge lists. Calls need a timeout, respect for the vendor's limits, and a cap on how much is fetched.
- How GRC V2 uses it: `fetchWithTimeout(url, init, timeoutMs = 15000)` uses `AbortController` so a dead remote cannot hang a request or job (`common/utils/fetch-with-timeout.util.ts`), used in the OAuth token exchange and the Dependabot fetch. The Dependabot check reads `x-ratelimit-remaining` on every page and stops with a RATE_LIMITED error if fewer than 10 calls remain (`GITHUB_RATE_LIMIT_BUFFER`); it fetches at most 10 pages of 100 alerts and records `wasTruncated`; HTTP 404 on the first page maps to NOT_APPLICABLE ("Dependabot not enabled or repo not found"), permission and disabled messages are matched against constant lists (`checks/dependabot.check.ts:96-135`, `github.constants.ts:43-48`). Plain `fetch` (without the timeout wrapper) is used for the `/user/orgs` and `/user` calls in the OAuth callback.
- Why it was chosen: A scan must not exhaust the customer's rate limit or run forever. Trade-off: truncation means counts above 1,000 alerts are approximate and flagged.
- Interview answer: "External calls have a timeout via AbortController, honour rate-limit headers with a safety buffer, and cap pagination, recording when results were truncated."
- Related terms to learn next: Circuit breaker, Retry with backoff, Conditional requests (ETag), Pagination via Link headers.

### Stripe checkout and webhooks (also called: signature-verified webhook, subscription state sync)
- In plain English: Stripe handles payment pages. After a payment event, Stripe calls our server (a webhook) to tell us. We must prove the call really came from Stripe before trusting it.
- How GRC V2 uses it: `BillingService` creates a `Stripe` client only if `STRIPE_SECRET_KEY` is set (`billing.service.ts:33-36`); without it the webhook handler returns immediately. A checkout session carries `metadata: { tenantId, orgId, planId }`. The webhook route is `@Public()` and takes the raw body (`rawBody: true` in `main.ts`, section 02): `stripe.webhooks.constructEvent(rawBody, signature, secret)` verifies the signature and a failure is 400 "Invalid webhook signature" (`:312-324`). Handled events: `checkout.session.completed` (upsert an ACTIVE `Subscription` from the metadata and Stripe ids, `:326-355`), `invoice.payment_failed` (set PAST_DUE by Stripe subscription id, `:356-371`), `customer.subscription.deleted` (set CANCELLED, `:372-378`). Unknown events return `{ received: true }`. `PAST_DUE` still counts as active in quota checks (section 05). The webhook writes `subscriptions` with no tenant context; the table's RLS policy has the platform-bypass clause (`005_fix_subscription_rls_platform_bypass.sql`), which allows that (inferred link).
- Why it was chosen: Payment pages and card data stay with Stripe. Trade-off: the handler has no event-id deduplication, so a redelivered event is processed again; the updates are status writes and an upsert, which are naturally repeatable (inferred).
- Interview answer: "Stripe events arrive on a public webhook; we verify the signature over the raw body, then map three event types to subscription status. The handlers are written so that replays just set the same status again."
- Related terms to learn next: Webhook idempotency, Replay protection, Stripe events, Dunning.

### Redis uses (also called: cache store, TTL keys, shared state)
- In plain English: Redis is a fast in-memory store. This app uses it for several different jobs.
- How GRC V2 uses it: (1) Bull's job storage (`queue.module.ts`); (2) rate-limit counters for the throttler (`app.module.ts:47-61`, section 02); (3) OAuth `state` values with a TTL, through `RedisService.set/get/del` (`providers/redis/redis.service.ts`); (4) the health check pings Redis through the queue client. There is no application data cache: `RedisService` has only `set`, `get`, `del`. E2E tests use a separate logical Redis database (db 3) and flush it before each run (`test/setup-env.ts`, `global-setup.ts`).
- Why it was chosen: One Redis serves queues, limits and short-lived state. Trade-off: it is a single point of failure for all three, which is why the health check watches it.
- Interview answer: "Redis backs our queues, rate limiting and short-lived OAuth state. We don't use it as a data cache."
- Related terms to learn next: Redis persistence, Key expiry, Cache-aside, Redis clustering.

### Report generation strategies (also called: generators per type, PDF and XLSX)
- In plain English: Each report type has its own class that knows how to build it. One coordinator picks the class by type and wraps the result with a file type.
- How GRC V2 uses it: Six generators implement `ReportGenerator { generate(ctx): Promise<Buffer> }`: assessment report, compliance summary, executive summary (PDF through `@react-pdf/renderer` templates in `reports/templates/*.tsx`), risk register, gap analysis, audit export (XLSX through `exceljs` helpers in `reports/xlsx/xlsx.util.ts`) (`reports/generators/*.ts`). `ReportsGenerationService.generate` builds a `ReportGeneratorContext` (db, tenant, organization, params, branding) and uses a `switch` on the type, returning `{ buffer, mimeType, fileExtension }`; an unknown type is HTTP 400 (`reports.generation.service.ts:32-85`). The audit export caps rows at 50,000 (`reports.constants.ts`, `REPORT_AUDIT_EXPORT_ROW_CAP`) and reuses `AuditService.findLogsInRange`, the same query the CSV export uses. The report row's file name is `TYPE-YYYY-MM-DD.ext`; the stored report type enum is `ReportType` (`schema.prisma:197-205`). Unit tests mock `@react-pdf/renderer` (`reports.processor.spec.ts`).
- Why it was chosen: A new report type is one class plus one switch case. Trade-off: the switch is a manual registry (no auto-discovery), and generators load their data in memory.
- Interview answer: "Each report type is a generator class returning a Buffer. A coordinator picks it by type, passes tenant-scoped database access and branding, and the processor encrypts and stores the result."
- Related terms to learn next: Strategy pattern, Streaming PDF generation, Template rendering, Report caching.

## Observability

### Three record streams (also called: activity log, audit log, notifications)
- In plain English: The system records what happened in three ways, for three audiences: a readable activity feed, a compliance-grade change history, and in-app messages to individual users.
- How GRC V2 uses it: Activity log (`ActivityLog`, `ActivityLogService.log`): who did what in which module, with description and metadata, scoped by tenant and organization, written under tenant context in a transaction so it works for public auth routes and jobs too (`activity-log.service.ts:55-100`). Audit log (`AuditLog`, `AuditService.record`): action, entity type and id, `oldValues` and `newValues`, IP, user agent and `requestId`, "append-only", sanitised with `redactSensitiveKeys` (section 04) (`audit.service.ts:52-95`). Access to reading it is role-limited: platform roles can search across tenants, tenant roles see their own tenant and may narrow by organization, and the controller uses exact roles that exclude every ORG role (section 04; `findAll`, `audit.service.ts:96-147`). Audit export: CSV or JSON, requires a `from`/`to` range, capped at 50,000 rows (`:179-236`). Notifications (`Notification`, `NotificationsService.notify`): per-recipient inbox with `link`, read flags, written fire-and-forget (section 02, `notifications.service.ts:35-87`). All three `log`/`record`/`notify` calls return immediately; service code calls them after its write (section 05).
- Why it was chosen: Different readers need different detail: support wants a feed, auditors want old/new values, users want a bell icon. Trade-off: services must remember to write all three; there is no global interceptor doing it (`AuditInterceptor` is a no-op, section 02).
- Interview answer: "We keep an activity feed, an append-only audit trail with old and new values, and per-user notifications. They're written by the services after each change, fire-and-forget, with sensitive keys redacted."
- Related terms to learn next: Audit logging standards, Immutable logs, Event sourcing, Observability vs audit.

### Log retention settings (also called: env-driven retention)
- In plain English: How long records live is a setting, not a code change.
- How GRC V2 uses it: `ACTIVITY_LOG_ARCHIVE_DAYS` (default 30), `ACTIVITY_LOG_DELETE_DAYS` (365), `AUDIT_LOG_RETENTION_DAYS` (730), each parsed once in the service constructor (`activity-log.service.ts:45-46`, `audit.service.ts:44`); also `TRIAL_EXPIRY_WARNING_DAYS` (default 7) for billing reminders (`billing.service.ts:427`). Details above under Retention jobs.
- Why it was chosen: Compliance windows differ by customer and environment. Trade-off: no per-tenant retention; one window for all tenants.
- Interview answer: "Retention periods are environment variables with defaults; the nightly jobs read them at start-up."
- Related terms to learn next: Per-tenant policies, Legal hold, Config management, Defaults vs required config.

### Recurring notifications (also called: upsert instead of duplicate)
- In plain English: A reminder that fires every day shouldn't pile up fifty identical messages. For repeating notification types the system refreshes the existing one and marks it unread again.
- How GRC V2 uses it: `NotificationsService.persist` checks `RECURRING_NOTIFICATION_TYPES` (from `@grc/shared`); for those it looks for an existing non-deleted notification with the same tenant, user, type and resource, and if found updates it with the new data and `isRead: false`, otherwise creates a new row (`notifications.service.ts:45-87`). The write runs in `withOptionalOrgTenantContext` (section 03).
- Why it was chosen: Daily overdue-task and review-due reminders stay as one unread item per resource. Trade-off: the history of earlier reminders is not kept (the activity log has events).
- Interview answer: "For recurring reminder types, a notification is refreshed in place and set back to unread instead of being duplicated each day."
- Related terms to learn next: Upsert, Notification deduplication, Digest emails, Idempotent notifications.

### Job logging conventions (also called: structured context in worker logs)
- In plain English: Worker logs must say which tenant, which record and which attempt they are about, because there is no request to correlate with.
- How GRC V2 uses it: Processors log start, success and failure with ids and timing: `reportId`, `type`, `tenantId`, `organizationId`, `attempt=${job.attemptsMade + 1}` and `durationMs` (`reports.processor.ts:46-110`, same pattern in `vapt-analysis.processor.ts` and `github-sync.processor.ts`). Log format and levels are the `main.ts` settings (JSON in production, `LOG_LEVEL`; section 02). Failures that are final also appear in the activity feed with `status: 'failure'`. The one "CRITICAL" log line is the case where marking a scan FAILED itself fails: "manual DB intervention required" (`github-sync.processor.ts:60-70`). I found no metrics, tracing or error-tracking libraries in `apps/api`; `SENTRY_DSN` appears only in `.env.example`.
- Why it was chosen: With ids and attempt numbers in every line, a job's history can be reconstructed from logs. Trade-off: log search is the only tool; there are no dashboards or alerts in the repo.
- Interview answer: "Job logs include tenant, record ids, attempt number and duration, and final failures are also written to the activity feed so users and support can see them."
- Related terms to learn next: Distributed tracing, Metrics (Prometheus), Error tracking (Sentry), Correlation IDs for jobs.

## Testing

### Unit tests with mocked providers (also called: Jest mocks, test doubles)
- In plain English: A unit test runs one class with fake collaborators, so it is fast and checks one thing.
- How GRC V2 uses it: 57 `*.spec.ts` files with about 900 `it(` cases (Jest 30 with ts-jest, `rootDir: src`, `testRegex: .*\.spec\.ts$`: `apps/api/package.json` jest section). They sit beside the code (`auth.service.spec.ts`, `reports.processor.spec.ts`, `storage-url-signer.spec.ts`, `gemini.provider.spec.ts`, `encryption.service.spec.ts`). Patterns: Nest's `Test.createTestingModule` with `useValue` mocks (section 02); helper factories such as `makeJob()` that build a fake Bull job with `attemptsMade` and `opts.attempts` (`reports.processor.spec.ts:21-34`); `jest.mock` for ESM-only packages that Jest cannot load (`uuid`, `date-fns`, `@react-pdf/renderer`) (:1-14); pure-function tests such as the signer (tamper key, tamper expiry, different secret, garbage signature, determinism: `storage-url-signer.spec.ts:8-42`). Run with `npm run test` (`apps/api/package.json`, root `npm test --workspaces`).
- Why it was chosen: Fast feedback on rules like retry handling and signature checks. Trade-off: mocks can drift from real behaviour; the e2e suite covers the security rules.
- Interview answer: "Services and processors are unit-tested with Jest and mocked providers; pure helpers like the URL signer are tested directly, including tampering cases."
- Related terms to learn next: Test doubles, Test pyramid, Coverage vs confidence, Contract tests.

### E2E tests on real infrastructure (also called: supertest, global setup, fixtures)
- In plain English: End-to-end tests start the whole app against a real database and call it over HTTP like a client.
- How GRC V2 uses it: 11 files, 66 tests under `apps/api/test/`, run with `npm run test:e2e` (`jest --config ./test/jest-e2e.json`): single worker (`maxWorkers: 1`), 30-second timeout, `ts-jest` with the test tsconfig (`jest-e2e.json`). `createTestApp()` builds the real `AppModule` and repeats `main.ts` setup (section 02). `global-setup.ts` truncates all business tables in a dedicated test database and flushes the test Redis database before each run. Helpers: `test/utils/fixtures.ts` creates tenants, organizations, users, frameworks and assessments through an elevated Prisma client (`utils/db.ts`), mirrors encryption and hashing so fixtures read back through real code; `utils/auth.ts` logs in through the real login endpoint so tests exercise "subdomain resolution, lockout, 2FA gating, tenant/user status checks" and returns an `authed(app, token)` request builder. Moduleless mocks via `moduleNameMapper` replace ESM-only packages (`otplib`, `uuid`, `@react-pdf/renderer`) with stand-ins in `test/mocks/`; the `otplib` stand-in always reports an invalid code, so real TOTP verification is not exercised in e2e (the file header says so). What the files test is described in section 04 (security) and section 03 (RLS).
- Why it was chosen: Isolation and auth rules only prove themselves against real Postgres with RLS and the real guards. Trade-off: slower, needs Postgres and Redis running locally; CI does not run them (below).
- Interview answer: "Our e2e suite runs the real app against a dedicated Postgres and Redis, creates fixtures with an elevated client, logs in through the real endpoint, and attacks isolation and token rules."
- Related terms to learn next: Test containers, Database reset strategies, Test data builders, Flaky tests.

### Test configuration isolation (also called: setupFiles, dedicated database and Redis DB)
- In plain English: Tests must never touch real data. Test settings are put in place before the app reads its configuration.
- How GRC V2 uses it: `setup-env.ts` is a Jest `setupFiles` entry that sets `NODE_ENV=test` and test values for database URLs, JWT and encryption keys, local storage, a separate Redis logical database (`REDIS_DB=3`), SMTP to localhost and app URLs, before Nest's `ConfigModule` loads, so they win over the root `.env` ("dotenv never overwrites a var already set in process.env") (`apps/api/test/setup-env.ts`). `global-setup.ts` comments: it "never touches the real dev database". The throttler's Redis storage honours `REDIS_DB` for this reason (`app.module.ts:52-58`). (This section deliberately does not reproduce the test values.)
- Why it was chosen: One mistake would otherwise truncate a developer's database. Trade-off: the truncation list in `global-setup.ts` is a hand-kept table list: a new table must be added to be cleared.
- Interview answer: "Test env vars are set in a Jest setup file before the app boots, pointing at a dedicated database and Redis DB, and the suite truncates only that database."
- Related terms to learn next: Environment isolation, Ephemeral databases, Test containers, Seeding strategies.

## Delivery

### Multi-stage Docker build (also called: deps, builder, runner, non-root image)
- In plain English: A multi-stage Dockerfile builds in a big image and copies only what is needed into a small final one, so the runtime image has no compilers or dev packages.
- How GRC V2 uses it: `apps/api/Dockerfile` has five stages on `node:20-alpine`: `base`, `deps` (installs all workspace deps with `npm ci` for `@grc/api` and `@grc/shared`), `builder` (builds the shared package, runs `prisma generate`, builds the API with `nest build`), `prod-deps` (`npm ci --omit=dev`), and `runner` (copies production modules, the generated Prisma client, the built shared package replacing the workspace symlink "because symlinks across Docker COPY stages are unreliable", `dist`, the `prisma` folder and `prisma.config.ts`) (`Dockerfile:1-62`). It creates `/var/grc/uploads`, runs as a non-root `nestjs` user (uid 1001), exposes 3001 and starts `node apps/api/dist/main.js` (`:57-64`). The `prisma` folder and config are in the image so the same image can run `prisma migrate deploy` and `db seed` as the migrator (`app-compose.yml:24-34`).
- Why it was chosen: Smaller image, fewer vulnerabilities, one image for API, worker and migrator. Trade-off: the build is long (30-minute CI timeout); the Docker context is the whole monorepo.
- Interview answer: "A five-stage build gives a slim non-root runtime image containing only production dependencies, the generated Prisma client and the compiled app. The same image runs the API, the worker and the migrations."
- Related terms to learn next: Layer caching, Distroless images, Image scanning, Monorepo Docker builds.

### Compose stacks and profiles (also called: infra vs app, external network, migrator profile)
- In plain English: Docker Compose files describe which containers run together. Putting the database and Redis in one file and the app in another lets you update the app without touching the data stores.
- How GRC V2 uses it: Four files. `infra-compose.yml`: Postgres 16 and Redis 7 (password and AOF), data volumes, Postgres published only on `127.0.0.1:5435`. `app-compose.yml`: `postgres_check` (waits for `pg_isready`), `migrator` (profile `migrate`), `backend` (port 3001, health check on `/api/v1/health` every 10 s), `frontend`, `worker`, all on the external network `grc-network`. `local-infra.yml` (host-run apps: Postgres on 5433, Redis, MinIO, MailHog) and `local-compose.yml` (everything in containers on shifted ports). Notable comments: the `migrator` sits behind the `migrate` profile "ON PURPOSE: it must never be part of a plain `up`"; `backend` "waits for postgres only, NOT for the migrator" (`app-compose.yml:18-22, 63-67`). The postgres container is addressed by its container name rather than a shared alias because other stacks join the network and a generic name "can resolve to somebody else's database" (`app-compose.yml:7-12`, `infra-compose.yml` comment).
- Why it was chosen: Independent lifecycles for data and app; migrations as an explicit step. Trade-off: the stacks are coupled by an external network that must exist (the deploy script creates it).
- Interview answer: "Infrastructure and app are separate Compose files on a shared external network. Migrations are a one-shot service behind a profile so a normal `up` never runs them."
- Related terms to learn next: Compose profiles, Health checks and depends_on conditions, Docker networks, Volumes vs bind mounts.

### Path-filtered CI build (also called: changed paths, image tags per environment)
- In plain English: The pipeline only rebuilds the pieces that changed, and names each image so you know which commit or release it came from.
- How GRC V2 uses it: `.github/workflows/build.yml` runs on pushes to `dev` and on tags `v*.*.*`, or manually (`:3-23`). The `setup` job uses `dorny/paths-filter` with backend paths (`apps/api/**`, `packages/**`, root manifests) and frontend paths; for a tag push it diffs against the previous semver tag, for a branch push against the previous commit; first pushes build everything (`:33-169`). Outputs decide environment and tag: a `v*` tag means `prod` with the tag as image tag; other pushes mean `dev` with the short SHA; manual runs choose both. `build-backend` builds `apps/api/Dockerfile` with registry build cache and pushes `grcv2-api:<tag>` and `:latest` to GHCR (`:171-203`). `prepare-deploy` resolves which tags were actually built (a service not rebuilt keeps its previous tag), then the `deploy` job calls the reusable `deploy.yml` workflow with the environment, tags and git ref (`:255-296`). I found no test, lint or typecheck step in either workflow; tests are run with npm scripts locally.
- Why it was chosen: Faster pipelines and traceable images (SHA for dev, version for prod). Trade-off: nothing in the pipeline gates a deploy on the test suite.
- Interview answer: "CI builds only what changed, tags images by SHA for dev and by version tag for prod, pushes to GHCR with a build cache, then calls a reusable deploy workflow."
- Related terms to learn next: Reusable workflows, Build caching, Semantic versioning, Continuous delivery vs deployment.

### Deploy pipeline (also called: Vault-rendered env, SSH rollout, concurrency group)
- In plain English: The deploy fetches secrets, copies the runtime files to the server, and runs the rollout steps there.
- How GRC V2 uses it: `deploy.yml` is callable from the build workflow or manually. `concurrency: deploy-<environment>` with `cancel-in-progress: false` means deploys to one environment queue and "never cancel an in-flight deploy" (`:43-45`). Prod goes to one host and everything else to another, decided by `TARGET_SERVER` (`:47-56`). Secrets come from HashiCorp Vault: the SSH credentials per server and the service environment at `project/grc/<env>/services`. A Python step renders them to `grc.env`, escaping `$` as `$$` because Compose interpolates env files, appends `DATABASE_URL`, `MIGRATION_DATABASE_URL` and `REDIS_URL` built from the individual parts, and fails if required keys (`JWT_SECRET`, `ENCRYPTION_KEY`, Postgres and Redis parts) are missing (`:103-157`). `scp` ships only `app-compose.yml`, `infra-compose.yml` and `grc.env` (`:159-169`); an SSH script performs the rollout. A deploy summary table is written to the run summary.
- Why it was chosen: No secrets in the repository or in plain CI variables; the server needs only Docker. Trade-off: the pipeline depends on Vault being reachable; the comments record past breakages (a server name that no longer existed, silent `$` truncation).
- Interview answer: "Secrets come from Vault and are rendered into one env file at deploy time. Only the compose files and that env file are copied to the server, and deploys to the same environment are serialised."
- Related terms to learn next: Secrets management, Immutable infrastructure, GitOps, Deployment concurrency.

### Migrate before restart and the deploy gate (also called: pre-step migration, crash-loop detection, rollback hint)
- In plain English: The order of a deploy matters: bring up data stores, apply schema changes, then replace the app. After starting, check the containers are really running.
- How GRC V2 uses it: The SSH script (`deploy.yml:171-345`): move the env file into place with mode 600; save the current image tags to `.env.image.prev` before changing them (`:207`); upsert only the tags built in this run into `.env.image`, defaulting others to `latest`; log in to GHCR; create the shared network if missing; create the uploads directory owned by uid 1001; always run `infra-compose.yml up -d` (so a rotated Redis password reaches the Redis container, comment at :222-232); pull images; run the migrator with `--profile migrate run --rm migrator`: on failure "deploy aborted. The PREVIOUS version is still running" (`:259-267`); then `up -d` for the app. The gate polls container state up to 36 times, five seconds apart; two consecutive "restarting" readings count as a crash loop (`RESTART_STRIKES`, `:272-326`). On failure it prints state and the last 50 log lines of backend and frontend plus the rollback command (restore `.env.image.prev` and `up -d`) with the warning: "migrations from this deploy are ALREADY APPLIED and are not reverted by that command, only roll back if the schema change is backward compatible with the old image". A successful deploy appends one line to `.deploy_history` with time, environment, tags and actor and prunes dangling images.
- Why it was chosen: The old version keeps serving if migrations fail; the history file records what shipped. Trade-off: forward-only migrations (no down scripts), so rollback of data-shape changes is manual; the gate checks that containers are running, not that the health endpoint is healthy (the script's comment says the health observation loop was removed).
- Interview answer: "We run migrations as a one-shot job before touching the running app, abort if they fail, then restart and check for crash loops. Previous image tags are saved so a rollback is one command, but migrations are not reverted, so schema changes must be backward compatible."
- Related terms to learn next: Expand/contract migrations, Blue-green and canary deploys, Rollback strategies, Health-gated deploys.

### Environments and configuration (also called: dev vs prod, env-driven behaviour)
- In plain English: The same code behaves differently by environment through settings.
- How GRC V2 uses it: Two deployed environments: `dev` (built from the `dev` branch) and `prod` (built from `v*.*.*` tags), on two different servers (`deploy.yml:47-56`). Local development uses `local-infra.yml` with the apps on the host, or `local-compose.yml`. Settings that change behaviour: `NODE_ENV` (CORS is permissive when `development`, JSON logs when `production`: `main.ts:16-18,73-78`), `LOG_LEVEL`, `DB_LOG_QUERIES`, `STORAGE_DRIVER`, `AI_DRIVER`, `RUN_SEED`, `APP_ROOT_DOMAIN`/`FRONTEND_URL` (validated at boot). `.env.example` documents every variable name. Frontend values are baked in at build time for the web image from Vault (`build.yml`), which is why the web build step fetches them.
- Why it was chosen: One build, many environments. Trade-off: no central schema validation of variables; required ones fail through `getOrThrow` and the deploy script's key list.
- Interview answer: "Behaviour changes by environment through env vars from Vault, with a fail-fast check on the critical ones. Dev builds come from the `dev` branch with SHA tags; prod builds come from version tags."
- Related terms to learn next: 12-factor config, Config validation, Feature flags, Environment parity.

### Database roles as deployed (also called: what the pipeline renders vs what the design says)
- In plain English: Sections 03 and 04 describe a design with two database accounts: a restricted `grc_app` for the API and an elevated one for migrations. What a deployed server really uses depends on how the pipeline configures it, so it is worth checking.
- How GRC V2 uses it: The deploy script appends both `DATABASE_URL` and `MIGRATION_DATABASE_URL` built from the same `POSTGRES_USER` and `POSTGRES_PASSWORD`, with the comment "Both Prisma URLs are identical today; MIGRATION_DATABASE_URL stays a separate key because the API reads it as its own elevated connection" (`deploy.yml:128-133`; the comment wraps over lines 128-130). `infra-compose.yml` creates the Postgres container from `POSTGRES_USER`/`POSTGRES_DB` and mounts no `init.sql` (`infra-compose.yml:4-14`), while `local-infra.yml` mounts `apps/api/prisma/init.sql`, which creates `grc_app` (`local-infra.yml:17`). The only place `grc_app` appears in the repo's config files is `.env.example` and the local setup. Row-level security applies to a role that is not the table owner and is not a superuser; whether the deployed database connection is subject to the policies depends on which role Vault's `POSTGRES_USER` is (not visible from the repo). The e2e tests state the tested contract: they connect "as the restricted `grc_app` role (the same role PrismaService connects as in production)" (`rls-enforcement.e2e-spec.ts:7-9`).
- Why it was chosen: One database user in the Vault entry keeps the deploy simple (inferred). Trade-off: the isolation described in section 03 holds in deployments where the API connection is a restricted, non-owner role; the pipeline in the repo does not by itself guarantee that.
- Interview answer: "Our design uses a restricted app role so RLS always applies, with the elevated role only for migrations. I'd verify which role production's DATABASE_URL really uses, because the deploy pipeline renders both URLs from the same Postgres user."
- Related terms to learn next: Role ownership and RLS, `FORCE ROW LEVEL SECURITY`, Least privilege in deployment, Configuration drift.

### Backward-compatible rollouts (also called: additive changes, tolerant readers)
- In plain English: Because migrations are not reverted and old and new containers may overlap, changes are made so old data and old code keep working while the change rolls out.
- How GRC V2 uses it: Tolerant readers for added security: refresh tokens and invite tokens look up by hash first and fall back to the raw value, so sessions "self-migrate" on their next rotation with no backfill (`auth.service.ts:846-880`); `decryptIfPresent` returns legacy plaintext as is, and `decryptOrPassThrough` serves legacy unencrypted files (`encryption.service.ts:41-55`, `storage-serve.service.ts:76-92`; section 04). Idempotent repair migrations (`20260811120000_...`, section 03). A one-off XSS backfill script with a dry-run default (section 03). The deploy script's rollback warning exists for the same reason.
- Why it was chosen: Zero-downtime changes on live data without long maintenance windows. Trade-off: the fallback code stays until someone removes it, and plaintext legacy data can remain readable.
- Interview answer: "When we add hashing or encryption to existing data, readers accept both forms, so the rollout needs no big data migration and old containers still work during the deploy."
- Related terms to learn next: Expand/contract, Feature flags, Online schema change, Dual reads.

### Spec-driven workflow (also called: spec before code, status lifecycle)
- In plain English: Before building a feature, the team writes a short spec; the code follows the spec and the spec is updated when done.
- How GRC V2 uses it: `CLAUDE.md` makes it a rule: check `spec/modules/` first, write one if missing, get it to APPROVED before implementing, then mark it IMPLEMENTED. The lifecycle is `DRAFT → REVIEW → APPROVED → IN_PROGRESS → IMPLEMENTED`. The `write-spec` skill holds the template (overview, scope, data model, endpoints, business logic, acceptance criteria) (`.claude/skills/write-spec.md`). There are about 58 files in `spec/modules/` plus infrastructure and gap-fill specs (section 04 shows security specs with verification notes). Specs record decisions and corrections: spec 40 (scoring), spec 34 (control mapping), specs 47-49 (security). Docs and code can drift: `docs/known-issues.md` KI-001 describes `$executeRawUnsafe` in `TenantContextInterceptor`, but the current interceptor has no raw SQL (section 02; the parameterised calls are in the pool and helpers); `docs/architecture/overview.md` still shows an "Audit Interceptor" step and `BullMQ`. Several specs are explicitly marked as correcting earlier assumptions ("IMPORTANT DEVIATION FROM THE TEST PLAN" in the e2e files).
- Why it was chosen: Decisions and verification notes outlive chat history and let new people (and AI assistants) see intent. Trade-off: specs and docs need maintenance; when they disagree with the code, the code is the truth, as this guide assumes.
- Interview answer: "We write a spec before coding, track its status through to IMPLEMENTED, and record verification and corrections in it. When the docs and the code disagree we treat the code as authoritative and fix the doc."
- Related terms to learn next: Architecture decision records, Definition of done, Living documentation, Design reviews.

### Lessons from V1 (Go/MongoDB) to V2 (PostgreSQL) (also called: rewrite lessons, document model vs relational model)
- In plain English: V2 is a rewrite of an earlier Go and MongoDB version. The control-mapping spec lists what V1 got wrong and how V2 fixes each point. It is the clearest written record of why this stack looks the way it does.
- How GRC V2 uses it: I found no Mongo code or data migration from V1 in the repo; V1 appears only in documents. Spec 34 table "What V1 Got Wrong" (`spec/modules/34-control-mapping-engine.md`, section "What V1 Got Wrong") maps problem to cause to fix:
  - Organization id passed around but never applied as a filter, so groups were de facto global → no database enforcement → RLS on every new table (section 03).
  - A list of business-key strings on a document matched against embedded documents → document store is weak at joins → real join tables with foreign keys (`MappingSetControl`, `EvidenceLink`).
  - "One question per framework per group" enforced by read-then-write code, racy → no usable unique constraints → `@@unique([mappingSetId, frameworkId])` (section 05).
  - Evidence reuse by adding the same file id to two arrays, dual-written forever → no join table → `EvidenceLink` with provenance (`sourceAssessmentAnswerId`, `mappingSetId`, `matchStrength`).
  - Authorising one reuse re-ran a whole discovery pipeline → no indexed existence check → a single indexed lookup (`checkEligibility`, section 05).
  - Single reuse only → batch endpoint with per-item review (`reuseBulk`).
  - Coverage percentage included the question's own control → the formula uses only other mapped controls.
  - Terminology overload for "controls" → one domain term, `FrameworkControl`.
  The spec's own terminology section still describes an earlier mesh design where mapping sets generate pairwise edges; the schema and migration comments say the final design is the hub model with no relation to `control_mappings` (`schema.prisma:589-597`, `20260722080000_.../migration.sql:1-8`), so read the code for the final shape.
- Why it was chosen: The team moved to PostgreSQL for relations, constraints and RLS, which the V1 weaknesses needed (spec text plus the architecture decisions table: "enforced at DB level"). Trade-off: a rewrite costs time; the team kept the good V1 ideas ("never automatic" reuse, reference not copy) and fixed the structure.
- Interview answer: "V2 was a rewrite from Go and MongoDB to NestJS and PostgreSQL. The written lessons were: enforce tenancy in the database, use real join tables and unique constraints instead of arrays and application checks, record provenance as data, and make existence checks indexed lookups."
- Related terms to learn next: Document vs relational modelling, Strangler fig migration, Data migration strategies, Technical debt.

---

# Part 3 — Quick reference and delivery playbook

**A new background job (copy this shape)**
1. Add a queue name to `QUEUES` and `registerQueue` (`queue.module.ts`).
2. Keep the status in a row (`QUEUED/PROCESSING/COMPLETED/FAILED`); create the row first.
3. Producer: `@InjectQueue(...)` then `add(JOB_NAME, { ids, tenantId, organizationId })`.
4. Processor: `@Processor` + `@Process`; wrap database work in `withTenantContext`; log ids, attempt and duration; rethrow errors.
5. `@OnQueueFailed`: act only on the last attempt: mark FAILED in `withTenantContext`, write a failure activity entry.
6. After commit: activity log, email, notification; never inside the transaction's failure path.
7. Guard against double triggers and decide how a stuck RUNNING row is healed.

**A new external integration**
- Single vendor, one implementation: call it from a service with a timeout (`fetchWithTimeout`), encrypt any token, revoke on disconnect.
- Several implementations plausible: interface + injection token + factory on an env var (storage, AI).
- Webhooks: public route, raw body, verify the signature first, make handlers repeatable.
- OAuth: random one-time `state` in Redis with a TTL.

**The three jobs of Redis here:** Bull queues, rate-limit counters, OAuth state.

**Delivery in one breath:** push to `dev` → path-filtered image build tagged with the SHA → reusable deploy → Vault renders env → copy compose files → infra up → pull → migrator (abort on failure) → app up → crash-loop gate → deploy history line. A `v*.*.*` tag does the same for prod.

**Commands (from `package.json`)**
| Task | Command |
|---|---|
| Unit tests | `npm run test --workspace @grc/api` (or `npm run test:api`) |
| E2E tests | `npm run test:e2e` in `apps/api` |
| Dev migration | `npm run db:migrate` |
| Prod migration (CLI) | `npm run db:migrate:prod` |
| Seed | `npm run db:seed` |
| Start infra only | `npm run dev:infra` |
| Typecheck / lint | `npm run typecheck` / `npm run lint` |

**Patterns to name in an interview**
- Row-then-job, status columns, retries with backoff, final-failure handler, tenant-scoped worker transactions.
- Stale-job auto-heal and double-trigger guards.
- Provider interfaces for storage and AI; strategy list for repo checks; per-type generators.
- Signature-verified Stripe webhooks; OAuth with one-time state; token revoke on disconnect.
- Three record streams (activity, audit, notifications) and env-driven retention.
- Unit tests with mocks plus an e2e security suite on real Postgres and Redis.
- Multi-stage non-root image; infra vs app Compose; migrations as a profile; Vault-rendered env; gate and rollback hint.
- Tolerant readers for gradual rollout; spec-driven work; V1 lessons turned into schema constraints.

**Deliberately not used (trade-offs, not defects)**
- No separate worker entrypoint or distributed lock for cron; one image runs everything.
- No email queue or outbox; sending is direct.
- No metrics, tracing or error-tracking integration in the API.
- No CI test/lint gate in the workflows; tests run locally.
- No down-migrations; rollback is image tags only.
- No event-id deduplication on Stripe webhooks.


---

# 07 — Glossary

Every term in this guide in alphabetical order, one plain sentence each, with the section where it is explained (02 = API architecture, 03 = database, 04 = authentication and security, 05 = domain workflows, 06 = integrations, background work, testing and delivery, 11 = across my projects). Alternative names ("also called") point to the main entry. Names of real settings, roles and files are written in backticks.

| Term | Plain meaning | Section |
|---|---|---|
| 2FA | See "Two-factor authentication (TOTP)". | §04 |
| 400 vs 422 | 400 here means an action invalid for the current state; 422 means a business rule broke, like editing a locked answer. | §05 |
| 400 vs 422 vs 409 | See "Transition guards and HTTP status choice". | §05 |
| 401 vs 403 | 401 means not authenticated or token invalid; 403 means authenticated but not allowed. | §04 |
| 404 instead of 403 | See "Non-leaking not-found". | §04 |
| Account lockout | After several wrong passwords, the account is blocked for a while, so an attacker can't keep guessing. | §04 |
| activity log | See "Three record streams". | §06 |
| actor vs target role check | See "Privilege-escalation checks". | §04 |
| adaptive hash | See "Password hashing with bcrypt". | §04 |
| additive changes | See "Backward-compatible rollouts". | §06 |
| AI provider layer | The app asks a large language model to read a document and answer in a fixed JSON shape. | §06 |
| AI token usage ledger | AI calls cost money. Every call writes a usage row (tokens in and out, provider, model) so cost can be reported per tenant and feature. | §06 |
| all-or-nothing job body | See "Worker transaction and tenant context". | §06 |
| allow anonymous | See "Public routes and optional auth". | §04 |
| already-running check | See "Double-trigger guard and stale-job healing". | §06 |
| ALS | See "AsyncLocalStorage (request context)". | §02 |
| Answer locking | After submitting, the organization must not change its answers, otherwise the reviewer would be judging a moving target. | §05 |
| API docs | See "Swagger / OpenAPI". | §02 |
| API versioning | See "Global prefix and URI versioning". | §02 |
| `@ApiOperation` | See "Swagger / OpenAPI". | §02 |
| `@ApiTags` | See "Swagger / OpenAPI". | §02 |
| App-checked and database-checked rules | A rule can be checked in code to give a nice message, and also enforced in the database so it holds even if the code misses a case or two requests race. | §05 |
| app-layer filter + RLS | See "Defence in depth for tenant data". | §03 |
| app role vs migration role | See "Least-privilege database roles". | §03 |
| app startup | See "Bootstrap and fail-fast startup checks". | §02 |
| `app.tenant_id` | See "Session variables: set_config and current_setting". | §03 |
| app.tenant_id / app.organization_id | The two session settings that policies read to learn the caller's tenant and organization. | §03 |
| append-only | See "AI token usage ledger". | §06 |
| application-level encryption | See "Field encryption with AES-256-GCM". | §04 |
| archive then delete | See "Retention jobs". | §06 |
| Assessment | An organization answering a framework's questions, then being reviewed, fixing issues and receiving a report. | §05 |
| Assessment answer | The stored answer row for one question in one assessment, with its lock, flag and audit status. | §03, §05 |
| assignee-only rule | See "Task state machine". | §05 |
| AsyncLocalStorage (request context) | Node can keep a small box of data that follows one request through all its `await`s without passing it as a parameter. | §02 |
| audit log | See "Three record streams". | §06 |
| audit sanitising | See "Redacting sensitive fields". | §04 |
| audit trail of ownership | See "Task assignment and its history". | §05 |
| audit trail table | See "History and append-only tables". | §03 |
| Auditor panel rules | Some fields are required only when other fields have certain values. A severity must be given when the auditor says an answer is not compliant; for a compliant answer, any old severity or flag must be cleared. | §05 |
| auth Prisma service override | See "Two Prisma clients". | §03 |
| authenticated encryption | See "Field encryption with AES-256-GCM". | §04 |
| Authentication vs authorisation | Authentication proves who you are (a password, a code, a token). Authorisation decides what that identity may do. | §04 |
| authenticator app | See "Two-factor authentication (TOTP)". | §04 |
| AuthGuard | See "Guard". | §02 |
| authn / authz | See "Authentication vs authorisation". | §04 |
| auto-created finding | See "Derived records". | §05 |
| auto-created task | See "Derived records". | §05 |
| auto-verify | See "Findings and remediation items". | §05 |
| avoiding N+1 | See "Batch id resolution". | §02 |
| Backfill script | A backfill script fixes existing rows after a code change. A "dry run" prints what would change without writing it. | §03 |
| background jobs | See "Job queue (Bull on Redis)". | §06 |
| Backward-compatible rollouts | Because migrations are not reverted and old and new containers may overlap, changes are made so old data and old code keep working while the change rolls out. | §06 |
| Batch id resolution | If a list has a field that holds a user's ID but not a database relation, looking the name up for each row would send one query per row (the "N+1" problem). | §02 |
| batched aggregation | See "Coverage and the cross-framework dashboard". | §05 |
| bcrypt | The slow, salted password hashing function used at cost 12. | §04 |
| bearer token | See "JWT access token". | §04 |
| before/after state | See "Risk history snapshots". | §05 |
| belt and braces | See "Defence in depth for tenant data". | §03 |
| best-effort recalculation | See "Keeping a report in sync". | §05 |
| blocked edit | See "Single source of truth for linked values". | §05 |
| BOLA | See "Object-level authorisation and IDOR defence". | §04 |
| Bootstrap and fail-fast startup checks | `main.ts` is the "power on" file. It creates the app, installs global behaviour (prefix, CORS, pipes, filters), and starts listening. | §02 |
| brute-force protection | See "Account lockout". | §04 |
| bucketed counts | See "Heatmap aggregation". | §05 |
| buffer encryption | See "Encrypting files". | §04 |
| Built-in pipes (ParseUUIDPipe) | A built-in pipe checks one parameter. `ParseUUIDPipe` makes sure an id in the URL is a real UUID, otherwise it returns 400 before your code runs. | §02 |
| Bulk operation with per-item results | When a user applies many links at once, one bad pair shouldn't undo the rest. | §05 |
| Bull | The queue library on Redis behind the background jobs. | §06 |
| business-logic class | See "Service / Provider". | §02 |
| business rule errors | See "Transition guards and HTTP status choice". | §05 |
| cache store | See "Redis uses". | §06 |
| Calling external HTTP APIs safely | Outside servers can be slow, rate-limited, or return huge lists. Calls need a timeout, respect for the vendor's limits, and a cap on how much is fetched. | §06 |
| camelCase columns | See "Schema conventions". | §03 |
| canActivate | See "Guard". | §02 |
| cannot assign higher role | See "Privilege-escalation checks". | §04 |
| canonical group | See "Mapping Set (hub model)". | §05 |
| carry-forward | See "Re-assessment chain". | §05 |
| challenge token | See "Two-factor authentication (TOTP)". | §04 |
| change-type labels | See "Risk history snapshots". | §05 |
| changed paths | See "Path-filtered CI build". | §06 |
| ciphertext in text columns | See "Encrypted columns". | §03 |
| class-transformer `@Transform` | See "Custom validation decorators and transforms". | §02 |
| code-first vs schema-first | See "Prisma schema". | §03 |
| Comments with severity and visibility | Reviewer comments can be general, feedback, or remediation notes, carry a severity, and can be internal (visible only to reviewers). | §05 |
| Completion percentage vs compliance score | The system computes two different "scores" that mean different things. | §05 |
| Compliance scoring and verdict | Auditors grade each answer. The system turns those grades into a score per domain, an overall score, a risk level, and a verdict (complies, partially, does not comply). | §05 |
| compose profile | See "Migration run in delivery". | §03 |
| Compose stacks and profiles | Docker Compose files describe which containers run together. Putting the database and Redis in one file and the app in another lets you update the app without touching the data stores. | §06 |
| composite tracker | See "Rate limiting for security". | §04 |
| composite unique | See "Indexes and unique constraints". | §03 |
| Computed fields | Some values are not stored because they can always be calculated from other values. | §05 |
| concurrency group | See "Deploy pipeline". | §06 |
| conditional required fields | See "Auditor panel rules". | §05 |
| conditional uniqueness in code | See "Duplicate-work guard". | §05 |
| config secrets | See "Secrets and keys from environment". | §04 |
| Configuration with ConfigService | Settings that differ per environment (database URL, secrets, hostnames) are read from environment variables, not written in code. | §02 |
| connection pool | See "Prisma and the driver adapter". | §03 |
| ConsoleLogger | See "Logger and log levels". | §02 |
| constraint as backstop | See "App-checked and database-checked rules". | §05 |
| constraints as concurrency control | See "Indexes and unique constraints". | §03 |
| constructor injection | See "Dependency injection". | §02 |
| container + document | See "Policy versioning by approval". | §05 |
| context-aware output encoding | See "Escaping output in emails". | §04 |
| continuation-local storage | See "AsyncLocalStorage (request context)". | §02 |
| Control (framework control) | One requirement inside a framework, which holds the questions asked about it. | §05 |
| Controller | The controller is the front desk. It declares the URLs and HTTP methods, picks the parts of the request it needs (body, query, params, current user), calls the service and returns the result. | §02 |
| CORS | Browsers block a web page from calling an API on another domain unless the API says that origin is allowed. | §02 |
| cost factor | See "Password hashing with bcrypt". | §04 |
| _count | See "Prisma query patterns". | §03 |
| Count + list in one transaction | A list screen needs the rows and the total number of matching rows. Running both inside one transaction makes them see the same snapshot of the data and send together. | §02 |
| Coverage and the cross-framework dashboard | Coverage tells you how much of an assessment could be satisfied by evidence already gathered for equivalent controls elsewhere. | §05 |
| crash-loop detection | See "Migrate before restart and the deploy gate". | §06 |
| CREATE POLICY | See "Row-level security and policies". | §03 |
| createMany from a template | See "Pre-seeding rows". | §05 |
| cron job over all tenants | See "Per-tenant scheduled scans". | §05 |
| cross-field validation | See "Auditor panel rules". | §05 |
| cross-framework evidence link | See "Evidence reuse". | §05 |
| cross-origin resource sharing | See "CORS". | §02 |
| cross-tenant clause | See "Platform-bypass policy". | §03 |
| cross-tenant SUPER_ADMIN | See "Platform authority". | §04 |
| CSV formula injection | A cell that starts with `=`, `+`, `-` or `@` is run as a formula when someone opens a CSV in Excel. | §04 |
| CTE | See "Recursive query and DISTINCT ON". | §03 |
| custom class-validator rule | See "Custom validation decorators and transforms". | §02 |
| Custom decorators and metadata | A decorator can attach a label to a route (`@Roles('ORG_VIEWER')`) that a guard reads later, or it can pull a value out of the request (`@CurrentUser()`), so handlers stay short. | §02 |
| custom domain | See "Tenant resolution from the host". | §04 |
| Custom provider token and factory provider | When you want code to depend on an idea ("something that can store files") rather than one concrete class, you give the idea a name (a token) and tell Nest which real class to use for that name. | §02 |
| custom settings | See "Session variables: set_config and current_setting". | §03 |
| Custom validation decorators and transforms | When the built-in checks are not enough you can write your own small decorators. | §02 |
| Data migration with window functions | To remove duplicate rows you rank rows inside each group of duplicates, keep the first, move everything that pointed at the others onto it, and delete the extras. | §03 |
| data transfer object | See "DTO". | §02 |
| Database initialization script and extensions | A small SQL file run once when a new database server is created, to create roles and switch on extensions (optional add-ons). | §03 |
| Database roles as deployed | Sections 03 and 04 describe a design with two database accounts: a restricted `grc_app` for the API and an elevated one for migrations. | §06 |
| DDL | Statements that change the schema (create or alter tables), which the app role is not allowed to run. | §03 |
| decrypt on download | See "Encrypting files". | §04 |
| decryptIfPresent | See "Legacy plaintext pass-through". | §04 |
| dedicated database and Redis DB | See "Test configuration isolation". | §06 |
| default deny | See "Failing closed". | §03 |
| Defence in depth for tenant data | Instead of trusting one mechanism, the same rule is enforced in two places. | §03 |
| deletedAt | See "Soft delete". | §03 |
| deleteMany | See "Hard deletes and retention jobs". | §03 |
| denormalized data | See "JSON columns and arrays". | §03 |
| Department | A sub-unit of an organization that users can belong to. | §03 |
| Dependency injection | A class does not create the things it needs. It lists them in its constructor and Nest builds and passes them in. | §02 |
| Deploy pipeline | The deploy fetches secrets, copies the runtime files to the server, and runs the rollout steps there. | §06 |
| derived columns | See "Computed fields". | §05 |
| derived data refresh | See "Keeping a report in sync". | §05 |
| Derived records | Some records are created by the system as a consequence of another action, so people do not have to do double entry. | §05 |
| dev vs prod | See "Environments and configuration". | §06 |
| DI | See "Dependency injection". | §02 |
| directory traversal | See "Path traversal check". | §04 |
| document model vs relational model | See "Lessons from V1 (Go/MongoDB) to V2 (PostgreSQL)". | §06 |
| Document normalizer | Different file types need different handling before an AI model can read them. | §06 |
| DOCX to text | See "Document normalizer". | §06 |
| domain constants | See "Status constants and allowed-source sets". | §05 |
| Domain constants and shared enums | Constants and enums used by both API and web live in a shared package; module-specific rules live in constants files beside the module. | §05 |
| domain → control → question | See "Framework tree and tree-walk". | §05 |
| domain score | See "Compliance scoring and verdict". | §05 |
| dot-dot segments | See "Path traversal check". | §04 |
| Double-trigger guard and stale-job healing | If a user clicks "scan" twice, you don't want two scans. And if a worker dies mid-job and leaves the status at "running", something must clear it. | §06 |
| draft vs final | See "Report lifecycle and finalisation". | §05 |
| drift repair | See "Idempotent migrations and schema drift". | §03 |
| dry run by default | See "Backfill script". | §03 |
| DTO | A DTO is a small class that describes what a request must look like: which fields, what types, what limits. | §02 |
| Duplicate-work guard | Two people shouldn't be given the same job at the same time. When a task is created for an assessment question, the system checks no live one exists. | §05 |
| Dynamic module / async configuration | Some library modules need settings (a Redis host, a secret) before they can start. | §02 |
| E2E tests on real infrastructure | End-to-end tests start the whole app against a real database and call it over HTTP like a client. | §06 |
| edge table | See "Pairwise control mapping". | §05 |
| elevated client | See "Two Prisma clients". | §03 |
| eligibility re-check | See "Evidence reuse". | §05 |
| Email sending | The app sends email (invites, reminders, report links) through an SMTP server, from HTML templates filled with data. | §06 |
| empty context sees nothing | See "Failing closed". | §03 |
| empty-string bypass | See "Platform-bypass policy". | §03 |
| ENABLE vs FORCE row level security | By default a table's owner is not subject to its own row-level policies. | §03 |
| Encrypted columns | Sensitive text is encrypted in the application before it is saved, so a database dump shows unreadable text. | §03 |
| Encrypting files | File bytes can't go through the text routines safely, so there is a version that works on raw bytes. | §04 |
| endpoint class | See "Controller". | §02 |
| Enums | An enum is a column that can only hold a fixed set of named values, such as an assessment status. | §03 |
| env config | See "Configuration with ConfigService". | §02 |
| env-driven behaviour | See "Environments and configuration". | §06 |
| env-driven retention | See "Log retention settings". | §06 |
| environment variables | See "Configuration with ConfigService". | §02 |
| Environments and configuration | The same code behaves differently by environment through settings. | §06 |
| error envelope | See "Exception filter and error mapping". | §02 |
| Escaping output in emails | When user text is placed into an HTML email, characters like `<` must be turned into harmless codes, otherwise the text can inject markup. | §04 |
| Evidence | Proof for a control: a file, link, text note, screenshot or a GitHub check result. | §05 |
| Evidence expiry job | Evidence can have a validity window. A nightly job marks evidence whose end date has passed as expired and tells the uploader. | §05 |
| evidence-required | See "Submission gates". | §05 |
| Evidence reuse | If evidence already proves "MFA is enforced" for ISO, it can also support SOC 2's equivalent control. | §05 |
| Evidence types and upload rules | Evidence proves a control is met. It can be a file, a link, a text note or a screenshot. | §05 |
| Exact roles | Sometimes only named roles may do something, even if a higher-ranked role exists. | §04 |
| `@ExactRoles` | See "Exact roles". | §04 |
| Exception filter and error mapping | When something throws, an exception filter catches it and decides the HTTP status and the JSON body. | §02 |
| exponential backoff | See "Retry with backoff and final-failure handler". | §06 |
| Express middleware | See "Middleware". | §02 |
| external network | See "Compose stacks and profiles". | §06 |
| External services behind interfaces | Each outside service (file storage, AI, email, GitHub checks) is hidden behind the app's own small interface. | §06 |
| F-01 | See "Human-readable sequential codes". | §05 |
| Fail closed | When something is missing, return nothing or refuse, rather than expose data. | §03, §04 |
| fail fast | See "Bootstrap and fail-fast startup checks". | §02 |
| Fail open | When configuration is unknown, allow rather than block, as the quota check does. | §05 |
| failed login counter | See "Account lockout". | §04 |
| Failing closed | When something is missing or wrong, the safe outcome is "show nothing", not "show everything". | §03 |
| feature module | See "Module". | §02 |
| feedback comments | See "Comments with severity and visibility". | §05 |
| Field encryption with AES-256-GCM | Sensitive values are scrambled in the application before they go into the database, using a secret key that only the application knows. | §04 |
| field-level encryption | See "Encrypted columns". | §03 |
| file category limits | See "Evidence types and upload rules". | §05 |
| Finding | A recorded compliance problem with a code like F-01, a risk level and a status. | §05 |
| Findings and remediation items | A finding is the problem; remediation items are the steps to fix it. When every step is verified the finding is verified automatically. | §05 |
| findMany | See "Prisma query patterns". | §03 |
| Fire-and-forget side effects | Some work should happen because of a request but must not slow it down or make it fail, like writing an audit entry. | §02 |
| follow-up assessment | See "Re-assessment chain". | §05 |
| FOR SELECT vs FOR ALL | See "Split read/write policies for global rows". | §03 |
| forbidNonWhitelisted | See "Whitelist validation and mass assignment". | §04 |
| formula neutralisation | See "CSV formula injection". | §04 |
| `forRootAsync` | See "Dynamic module / async configuration". | §02 |
| Framework | A compliance standard (such as ISO 27001) stored as domains, controls and questions. | §05 |
| Framework tree and tree-walk | A framework is a tree: domains contain controls, controls contain questions. | §05 |
| freeze on submit | See "Answer locking". | §05 |
| generators per type | See "Report generation strategies". | §06 |
| generic errors | See "Preventing user enumeration". | §04 |
| GHCR | GitHub's container registry where the API and web images are pushed. | §06 |
| GitHub connect | See "OAuth 2.0 authorisation code flow". | §06 |
| `@Global()` | See "Global module". | §02 |
| global data | See "Tenant, organization and global rows". | §03 |
| global exception filter | See "Exception filter and error mapping". | §02 |
| Global module | Normally a module has to import another module to use its services. A global module is registered once and what it exports is available everywhere, with no import. | §02 |
| Global prefix and URI versioning | A global prefix puts every route under one base path, like `/api/v1`. Versioning lets you later add `/api/v2` without breaking old clients. | §02 |
| global setup | See "E2E tests on real infrastructure". | §06 |
| GLOBAL vs PRIVATE frameworks | Standard frameworks (ISO 27001, SOC 2...) are maintained by the platform and visible to everyone. | §05 |
| gradual migration to encryption | See "Legacy plaintext pass-through". | §04 |
| grc_app | The restricted PostgreSQL role the API is designed to connect as, so row-level security applies to it. | §03, §06 |
| @grc/shared | See "Domain constants and shared enums". | §05 |
| groupBy | See "Prisma query patterns". | §03 |
| Guard | A guard is a yes/no gate that runs before the handler and decides if the request may continue. | §02 |
| guarded transitions | See "State machine (assessment lifecycle)". | §05 |
| GUC | See "Session variables: set_config and current_setting". | §03 |
| Hand-written RLS migrations | Row-level security policies are not part of Prisma's schema language, so the team wrote them as plain SQL files next to the generated migrations. | §03 |
| Hard delete | Really removing a row; used here only for expiring logs, link rows and one rollback. | §03 |
| Hard deletes and retention jobs | Soft delete is the rule, but a few places really remove rows: expired log data and rows that only exist as links. | §03 |
| Hashing tokens with SHA-256 | A hash is a fingerprint of a value; you cannot turn the fingerprint back into the value. | §04 |
| Health check endpoint | A tiny endpoint that says "I'm up, and the database and Redis answer", used by Docker or a load balancer to decide whether to send traffic. | §02 |
| Heatmap aggregation | A risk heatmap is a grid of likelihood by impact with a count in each cell. | §05 |
| History and append-only tables | To keep "what changed and when", you write a new row each time instead of overwriting the old state. | §03 |
| history table | See "History and append-only tables". | §03 |
| HMAC | A signature made with a secret key, used for signed download links. | §04 |
| HMAC-signed download URLs | A download link carries an expiry time and a signature made with a server secret. | §04 |
| HTML escaping | See "Escaping output in emails". | §04 |
| HTML stripping at the input boundary | If a user saves `<script>...</script>` as their name and another page prints it unescaped, the script runs in other users' browsers (stored XSS). | §04 |
| Human-readable sequential codes | People refer to "finding F-03" or "RISK-0012", not to UUIDs. The system generates these codes when records are created. | §05 |
| IAIProvider | See "AI provider layer". | §06 |
| Idempotent migrations and schema drift | Drift is when a database no longer matches what its migration history says (someone used a shortcut like `db push` or patched by hand). | §03 |
| idempotent policy scripts | See "Hand-written RLS migrations". | §03 |
| idempotent seed | See "Seed script". | §03 |
| identity vs permission | See "Authentication vs authorisation". | §04 |
| IDOR tests | See "Security testing of isolation". | §04 |
| ids not objects | See "Job payload design". | §06 |
| IF NOT EXISTS | See "Idempotent migrations and schema drift". | §03 |
| IGitHubCheck | See "Integration checks as strategies". | §06 |
| image tags per environment | See "Path-filtered CI build". | §06 |
| immutable snapshot | See "Report lifecycle and finalisation". | §05 |
| immutable versions | See "Policy versioning by approval". | §05 |
| in-memory group by | See "Heatmap aggregation". | §05 |
| Indexes and unique constraints | An index makes a search on a column fast. A unique constraint makes the database refuse duplicates. | §03 |
| infra vs app | See "Compose stacks and profiles". | §06 |
| inherent vs residual risk | See "Risk register". | §05 |
| init.sql | See "Database initialization script and extensions". | §03 |
| `inject: [ConfigService]` | See "Dynamic module / async configuration". | §02 |
| injection token | See "Custom provider token and factory provider". | §02 |
| input adapter | See "Document normalizer". | §06 |
| input validation | See "Validation pipe". | §02 |
| insecure direct object reference | See "Object-level authorisation and IDOR defence". | §04 |
| Integration checks as strategies | A "check" is a small test run against a customer's GitHub repo (for example "are there open Dependabot alerts?"). | §06 |
| interactive transaction | See "Transactions". | §03 |
| Interceptor | An interceptor wraps the handler. It can run code before the handler, and it can change or observe the result after. | §02 |
| internal flag | See "Comments with severity and visibility". | §05 |
| inversion of control | See "Dependency injection". | §02 |
| invite link tied to a tenant domain | See "Tenant-bound links". | §04 |
| isLocked | See "Answer locking". | §05 |
| Jest mocks | See "Unit tests with mocked providers". | §06 |
| Job logging conventions | Worker logs must say which tenant, which record and which attempt they are about, because there is no request to correlate with. | §06 |
| Job payload design | A job should carry only what it needs to find its work: ids and a few values. | §06 |
| Job queue (Bull on Redis) | A queue is a to-do list kept outside the web request. The API drops a job on the list and answers the user right away; a worker takes jobs off the list and does the slow work. | §06 |
| Job state as a database row | The queue knows whether a job ran, but users need to see progress in the product. | §06 |
| Json | See "JSON columns and arrays". | §03 |
| JSON columns and arrays | A JSON column holds a free-form object in one cell. It is flexible and avoids many tiny tables, but the database cannot check its inside the way it checks normal columns. | §03 |
| JWT | See "JWT access token". | §04 |
| JWT access token | A JSON Web Token is a signed string holding a few facts (user id, tenant, role, expiry). | §04 |
| Keeping a report in sync | A report stores computed numbers. When the inputs change, the numbers must be refreshed, but a refresh failing should not block the original change. | §05 |
| key separation | See "Secrets and keys from environment". | §04 |
| latest row per group | See "Recursive query and DISTINCT ON". | §03 |
| layered architecture | See "Layering: controller → service → data". | §02 |
| Layering: controller → service → data | Each layer has one job. The controller handles the web part, the service holds the rules, and the data layer (Prisma) talks to the database. | §02 |
| lazy client | See "Storage providers". | §06 |
| Least-privilege database roles | The program that serves requests should have only the database powers it needs (read and write rows), not the power to change the schema or skip security. | §03 |
| Legacy plaintext pass-through | When encryption is added to a live system, old rows are still plain text. | §04 |
| Lessons from V1 (Go/MongoDB) to V2 (PostgreSQL) | V2 is a rewrite of an earlier Go and MongoDB version. The control-mapping spec lists what V1 got wrong and how V2 fixes each point. | §06 |
| Lifecycle hooks | Nest calls certain methods at certain moments of a provider's life: after it is built, before shutdown. | §02 |
| liveness/readiness probe | See "Health check endpoint". | §02 |
| LLM abstraction | See "AI provider layer". | §06 |
| local disk vs S3 | See "Storage providers". | §06 |
| log expiry | See "Retention jobs". | §06 |
| log redaction | See "Redacting sensitive fields". | §04 |
| Log retention settings | How long records live is a setting, not a code change. | §06 |
| Logger and log levels | A logger writes messages with a level (error, warn, log, debug). A "threshold" means "show this level and anything more serious". Structured logs are one JSON object per line so tools can filter them. | §02 |
| logical delete | See "Soft delete". | §03 |
| logout everywhere | See "Session invalidation on security changes". | §04 |
| `main.ts` | See "Bootstrap and fail-fast startup checks". | §02 |
| manual join | See "Batch id resolution". | §02 |
| `@@map` | See "Schema conventions". | §03 |
| Mapped types (PartialType) | An "update" request usually allows the same fields as "create", but each one optional. | §02 |
| mapped vs reusable | See "Coverage and the cross-framework dashboard". | §05 |
| Mapping Set (hub model) | Instead of linking every control to every equivalent control, group equivalent controls into one "set" (for example "MFA for privileged access") and make each framework's control a member of the set. | §05 |
| materialising answers | See "Pre-seeding rows". | §05 |
| message queue | See "Job queue (Bull on Redis)". | §06 |
| MFA | See "Two-factor authentication (TOTP)". | §04 |
| Middleware | Middleware is a function that runs very early, before guards and handlers, and can read or change the request and response. | §02 |
| Migrate before restart and the deploy gate | The order of a deploy matters: bring up data stores, apply schema changes, then replace the app. | §06 |
| migrate deploy | See "Prisma Migrate". | §03 |
| migrate dev | See "Prisma Migrate". | §03 |
| migration lock | See "Prisma Migrate". | §03 |
| Migration run in delivery | Schema changes must be applied before the new API code starts, by something that is not part of the always-on app. | §03 |
| Migrator | The one-shot container that runs `prisma migrate deploy` before the app starts. | §03, §06 |
| migrator job | See "Migration run in delivery". | §03 |
| migrator profile | See "Compose stacks and profiles". | §06 |
| MIME allowlist | See "Evidence types and upload rules". | §05 |
| mocking providers | See "Testing with dependency injection". | §02 |
| Module | A module is a labelled box. It groups the controller(s) and service(s) of one feature, says what it needs from other boxes (`imports`) and what it lets other boxes use (`exports`). | §02 |
| Multi-stage Docker build | A multi-stage Dockerfile builds in a big image and copies only what is needed into a small final one, so the runtime image has no compilers or dev packages. | §06 |
| multi-tenant SaaS | See "Shared-schema multi-tenancy". | §03 |
| native types | See "Schema conventions". | §03 |
| negative tests | See "Security testing of isolation". | §04 |
| Nest Logger | See "Logger and log levels". | §02 |
| NestJS | The Node.js framework the API is built on, organised into modules, controllers and providers. | §02 |
| NestJS interceptor | See "Interceptor". | §02 |
| NestJS module | See "Module". | §02 |
| @nestjs/schedule | See "Scheduled jobs". | §06 |
| no existence oracle | See "Preventing user enumeration". | §04 |
| non-blocking logging | See "Fire-and-forget side effects". | §02 |
| non-hierarchical allowlist | See "Exact roles". | §04 |
| Non-leaking not-found | If asking for someone else's record says "forbidden", the attacker learns the record exists. | §04 |
| non-root image | See "Multi-stage Docker build". | §06 |
| nullable tenantId | See "Tenant, organization and global rows". | §03 |
| OAuth 2.0 | The delegated-access protocol used to connect a customer's GitHub account. | §06 |
| OAuth 2.0 authorisation code flow | To read a customer's GitHub data, the user is sent to GitHub to approve access. | §06 |
| Object-level authorisation and IDOR defence | If your URL contains an id, an attacker will try other people's ids. The server must check that the object really belongs to the caller's tenant (and organization), not just that the id exists. | §04 |
| one active task per question | See "Duplicate-work guard". | §05 |
| one-off data fix | See "Backfill script". | §03 |
| one place for a rule | See "Domain constants and shared enums". | §05 |
| one-time link | See "Single-use email tokens". | §04 |
| one-way hash | See "Hashing tokens with SHA-256". | §04 |
| OnModuleDestroy | See "Lifecycle hooks". | §02 |
| OnModuleInit | See "Lifecycle hooks". | §02 |
| @OnQueueFailed | See "Retry with backoff and final-failure handler". | §06 |
| opaque token | See "Refresh token". | §04 |
| Org role | A role starting with ORG_ (admin, manager, staff, viewer) that sees only its own organization. | §04, §05 |
| org-scoped RLS | See "Organization-scope policy". | §03 |
| Organization | A customer company inside a tenant; assessments, tasks, evidence, risks and policies belong to an organization. | §03, §05 |
| Organization-scope policy | Inside one tenant, ORG-level users may only see their own organization, but tenant-level staff see all. | §03 |
| origin allowlist | See "CORS". | §02 |
| ORM | A library that maps database rows to code objects and builds queries for you. | §03 |
| over-posting | See "Whitelist validation and mass assignment". | §04 |
| paginated query | See "Count + list in one transaction". | §02 |
| Pagination and sort whitelist | Lists are returned in pages (page number and page size), with a sort column and direction. | §02 |
| pagination caps | See "Calling external HTTP APIs safely". | §06 |
| PaginationDto | See "Pagination and sort whitelist". | §02 |
| Pairwise control mapping | The first way to say "control A in ISO is related to control B in SOC 2" is a row for each pair. | §05 |
| param decorator | See "Custom decorators and metadata". | §02 |
| parameter pipe | See "Built-in pipes (ParseUUIDPipe)". | §02 |
| parameterised queries | See "SQL injection safety". | §04 |
| parameterized queries | See "Raw SQL with Prisma". | §03 |
| parent-child completion rollup | See "Findings and remediation items". | §05 |
| parent pointer | See "Self-referencing relation and version chain". | §03 |
| parentId + version number | See "Version chain by root id". | §05 |
| partial success | See "Bulk operation with per-item results". | §05 |
| Partial unique index | A normal unique rule would stop you from ever re-creating a link after soft-deleting it. | §03 |
| pass/fail recovery | See "Integration checks as strategies". | §06 |
| pass-through for PDF | See "Document normalizer". | §06 |
| Passport | The authentication library whose JWT strategy checks bearer tokens. | §04 |
| Passport JWT strategy | See "JWT access token". | §04 |
| Password hashing with bcrypt | Passwords must never be stored. Bcrypt turns a password into a hash with a random salt and is deliberately slow, so guessing millions of passwords from a stolen database takes a long time. | §04 |
| password policy | See "Password hashing with bcrypt". | §04 |
| Path-filtered CI build | The pipeline only rebuilds the pieces that changed, and names each image so you know which commit or release it came from. | §06 |
| Path traversal check | A file path containing `..` can climb out of the intended folder and read other files. | §04 |
| PDF and XLSX | See "Report generation strategies". | §06 |
| per-connection setup | See "TenantAwarePool". | §03 |
| per-request context | See "AsyncLocalStorage (request context)". | §02 |
| per-route limits | See "Rate limiting for security". | §04 |
| per-scope counters | See "Human-readable sequential codes". | §05 |
| Per-tenant scheduled scans | Reminder jobs run on a schedule without a logged-in user. They have to visit every tenant, one at a time, under that tenant's own database context. | §05 |
| per-type defaults | See "Question types and evidence-required defaults". | §05 |
| pg_trgm | See "Database initialization script and extensions". | §03 |
| plan limits | See "Quota enforcement". | §05 |
| Platform authority | Platform staff legitimately cross tenant boundaries. The code has to allow that without opening it to everyone else. | §04 |
| platform bypass in code | See "Platform authority". | §04 |
| Platform-bypass policy | Platform staff (super admins) need to see every tenant. The policy therefore has an extra "if no tenant is set, allow everything" branch. | §03 |
| Platform role | One of SUPER_ADMIN, PLATFORM_SUPPORT or BILLING_ADMIN, the top roles that work across tenants. | §03, §04 |
| Policy gap | A missing or weak policy recorded against an assessment. | §05 |
| Policy versioning by approval | A policy is a container; people upload candidate documents; only when an admin approves one does it become the next official version. | §05 |
| polling-friendly jobs | See "Job state as a database row". | §06 |
| polymorphic reference | See "AI token usage ledger". | §06 |
| pool model | See "Shared-schema multi-tenancy". | §03 |
| pool subclass | See "TenantAwarePool". | §03 |
| positive controls | See "Security testing of isolation". | §04 |
| post-commit notifications | See "Side effects after the write". | §05 |
| Postgres arrays | See "JSON columns and arrays". | §03 |
| Postgres enum type | See "Enums". | §03 |
| PostgreSQL | The relational database holding all data, with row-level security enabled on most tables. | §03 |
| pre-check for friendly errors | See "App-checked and database-checked rules". | §05 |
| pre-conditions | See "Submission gates". | §05 |
| Pre-seeding rows | When an assessment is created, the system creates an empty answer row for every question straight away. | §05 |
| pre-step migration | See "Migrate before restart and the deploy gate". | §06 |
| presigned URL | See "HMAC-signed download URLs". | §04 |
| Preventing user enumeration | If login says "no such user" for unknown emails and "wrong password" for known ones, an attacker can learn which emails have accounts. | §04 |
| Prisma | The ORM and migration tool used for the database layer, with a generated typed client. | §03 |
| Prisma and the driver adapter | Prisma is the library that turns TypeScript calls like `prisma.assessment.findMany` into SQL. A "driver adapter" lets Prisma use a standard Node database driver (`pg`) that your code controls, including its connection pool. | §03 |
| Prisma Client | See "Prisma and the driver adapter". | §03 |
| prisma db seed | See "Seed script". | §03 |
| Prisma enum | See "Enums". | §03 |
| Prisma Migrate | A migration is a SQL file that moves the database schema from one version to the next. | §03 |
| Prisma query patterns | The everyday forms of reading data through Prisma: pick rows with `where`, shape the result with `select` or `include`, count with `_count`, and summarise with `groupBy`. | §03 |
| Prisma schema | One file describes all tables, columns, relations and enums in Prisma's own language. | §03 |
| Prisma.sql | See "Raw SQL with Prisma". | §03 |
| Prisma `$transaction` array | See "Count + list in one transaction". | §02 |
| PrismaPg adapter | See "Prisma and the driver adapter". | §03 |
| Privilege-escalation checks | A person with admin powers must still not be able to act on someone above them, or to give anyone (including themselves) a role higher than their own. | §04 |
| @Process | See "Producer and processor". | §06 |
| @Processor | See "Producer and processor". | §06 |
| Producer and processor | The producer is the code that adds jobs; the processor is the class that handles them. | §06 |
| Provenance | Recording where a value came from, such as which control and mapping set an evidence link was reused from. | §05, §06 |
| provider pattern | See "External services behind interfaces". | §06 |
| `@Public()` | See "Public routes and optional auth". | §04 |
| Public routes and optional auth | Some routes must work without a login (login itself, registration, the webhook). | §04 |
| $queryRaw | See "Raw SQL with Prisma". | §03 |
| Question types and evidence-required defaults | Each question has a type (yes/no, multiple choice, text, scale, file upload ...) that decides how it is answered and displayed. | §05 |
| queue.add | See "Producer and processor". | §06 |
| Quota enforcement | A customer's plan limits how many organizations it can create. Before creating one, the system checks the limit. | §05 |
| RAG status | See "Traffic-light thresholds". | §05 |
| rate-limit headers | See "Calling external HTTP APIs safely". | §06 |
| Rate limiting for security | Besides a global limit (section 02), sensitive routes get tighter limits. | §04 |
| Rate limiting (throttling) | Rate limiting caps how many requests a client can make in a time window, to slow down brute-force guessing and abuse. | §02 |
| rating from likelihood × impact | See "Computed fields". | §05 |
| Raw body for webhooks | Webhook providers sign the exact bytes they send. If the framework parses the JSON first you can no longer check the signature, so the app must keep the untouched body too. | §02 |
| raw SQL in a migration | See "Partial unique index". | §03 |
| Raw SQL with Prisma | Sometimes the ORM's helpers are not enough and you write SQL yourself. | §03 |
| `rawBody` | See "Raw body for webhooks". | §02 |
| RBAC | See "Role-based access control and role hierarchy". | §04 |
| Re-assessment chain | After an assessment, a follow-up (30-day review, 90-day re-assessment, annual audit) starts from the open problems of the previous one. | §05 |
| Re-checking the user on every request | A JWT says "this was true when it was issued". If the user is suspended a minute later, the token still looks valid. | §04 |
| re-upload | See "Version chain by root id". | §05 |
| reassignment rules | See "Task assignment and its history". | §05 |
| Recurring notifications | A reminder that fires every day shouldn't pile up fifty identical messages. | §06 |
| Recursive query and DISTINCT ON | A recursive query repeatedly joins a table to its own earlier result to follow a chain. | §03 |
| Redacting sensitive fields | Logs and audit records should say what changed without containing secrets. | §04 |
| Redis | The in-memory store used for queues, rate-limit counters and short-lived OAuth state. | §02, §06 |
| Redis-backed limits | See "Rate limiting (throttling)". | §02 |
| Redis uses | Redis is a fast in-memory store. This app uses it for several different jobs. | §06 |
| referential actions | See "Relations and foreign keys". | §03 |
| Reflector | See "Custom decorators and metadata". | §02 |
| Refresh token | A refresh token is a long-lived secret used only to get a new access token. | §04 |
| refresh token reuse detection | See "Refresh token". | §04 |
| `@relation` | See "Relations and foreign keys". | §03 |
| Relations and foreign keys | A relation says one table's column points at another table's row. A foreign key makes the database refuse a pointer to a row that doesn't exist, and a referential action says what to do when the target is deleted. | §03 |
| Remediation item | A step to fix a finding; when all steps are verified the finding is verified. | §05 |
| Report generation strategies | Each report type has its own class that knows how to build it. One coordinator picks the class by type and wraps the result with a file type. | §06 |
| Report lifecycle and finalisation | A report is a draft while work continues. Finalising freezes the numbers and records who did it and when; afterwards it cannot be edited or recalculated. | §05 |
| request pipeline step | See "Middleware". | §02 |
| request/response shape | See "DTO". | §02 |
| required answers | See "Submission gates". | §05 |
| reset tokens | See "Single-use email tokens". | §04 |
| `resolveIdMap` | See "Batch id resolution". | §02 |
| `resolveOrgScope` | See "Role-scoped query pattern". | §02 |
| Response envelope | Every successful answer has the same outer shape, so the front-end always knows where the data and the metadata are. | §02 |
| response mapper | See "Interceptor". | §02 |
| RESTRICT | See "Relations and foreign keys". | §03 |
| Retention jobs | Logs grow forever unless something removes them. A retention job moves old rows to "archived" and later deletes them. | §06 |
| retention policy | See "Hard deletes and retention jobs". | §03 |
| Retry with backoff and final-failure handler | Failures are often temporary (a network blip). The queue retries a job a few times with growing pauses. | §06 |
| revoke all sessions | See "Session invalidation on security changes". | §04 |
| rewrite lessons | See "Lessons from V1 (Go/MongoDB) to V2 (PostgreSQL)". | §06 |
| RISK-0001 | See "Human-readable sequential codes". | §05 |
| risk band | See "Compliance scoring and verdict". | §05 |
| Risk history snapshots | Each change to a risk stores its previous and new state with a label such as CREATED or TREATMENT_APPLIED. | §05 |
| Risk register | A risk is scored before controls (inherent) and again after treatment (residual). | §05 |
| RLS | See "Row-level security and policies". | §03 |
| Role-based access control and role hierarchy | Each user has one role, and each route says which roles may call it. A hierarchy gives roles numeric levels, so "manager and above" is a single rule. | §04 |
| role per transition | See "Who may trigger which step". | §05 |
| Role-scoped query pattern | Some users may see only their own organization's data, others (tenant staff) see all organizations of their tenant. | §02 |
| `roleLevel` | See "Role-based access control and role hierarchy". | §04 |
| rollback hint | See "Migrate before restart and the deploy gate". | §06 |
| route handler | See "Controller". | §02 |
| route prefix | See "Global prefix and URI versioning". | §02 |
| route protection | See "Guard". | §02 |
| Row-level security and policies | Row-level security lets the database itself hide or reject rows. You switch it on for a table and attach policies, each a yes/no test per row. | §03 |
| ROW_NUMBER OVER PARTITION BY | See "Data migration with window functions". | §03 |
| Same image as API and worker | A "worker" is just the same program run as another copy. It handles queue jobs without serving users, so heavy jobs don't slow the website. | §06 |
| scaling background processes | See "Same image as API and worker". | §06 |
| Scheduled jobs | Some work happens on a clock, not because of a request: daily reminders, nightly cleanup. | §06 |
| scheduled state flip | See "Evidence expiry job". | §05 |
| ScheduleModule | See "Scheduled jobs". | §06 |
| Schema conventions | A set of habits applied to every table so the schema reads the same everywhere. | §03 |
| schema.prisma | See "Prisma schema". | §03 |
| score bands | See "Traffic-light thresholds". | §05 |
| Secrets and keys from environment | Keys are never in code. They are set per environment, and different jobs use different keys, so one leak does not break everything. | §04 |
| Security testing of isolation | Security rules need tests that try to break them. A good suite also includes "positive controls": cases that should succeed, to prove the rule isn't just blocking everything. | §04 |
| Security work as specs | When a security report arrives, the team first checks if it is real, writes down the finding and the fix, then implements and marks it done. | §04 |
| Seed script | A seed script puts starting data into a fresh database, such as the platform tenant and standard frameworks. | §03 |
| selective unlock | See "Answer locking". | §05 |
| Self-referencing relation and version chain | A row can point to another row of the same table, so rows form a chain or tree: this assessment is a re-assessment of that one. | §03 |
| separation of concerns | See "Layering: controller → service → data". | §02 |
| separation of duties | See "Who may trigger which step". | §05 |
| server-side encryption | See "Storage providers". | §06 |
| Service / Provider | A provider is any class Nest can create and hand to other classes. A service is the common kind: where the real work and rules live. | §02 |
| Session invalidation on security changes | When something that affects trust changes, such as a password, a role or 2FA, existing sessions should stop working. | §04 |
| Session variables: set_config and current_setting | PostgreSQL lets you store small named values on a connection with `set_config('name', 'value', is_local)` and read them in SQL with `current_setting('name')`. | §03 |
| `set_config(... is_local = true)` | See "Transaction-scoped tenant context". | §03 |
| `setImmediate` | See "Fire-and-forget side effects". | §02 |
| SetMetadata | See "Custom decorators and metadata". | §02 |
| setupFiles | See "Test configuration isolation". | §06 |
| shared catalogue vs tenant-owned content | See "GLOBAL vs PRIVATE frameworks". | §05 |
| shared function | See "Computed fields". | §05 |
| shared module | See "Global module". | §02 |
| Shared-schema multi-tenancy | Many customers (tenants) share one database and the same tables. Each row says which tenant owns it, in a column, and the system makes sure a customer only sees its own rows. | §03 |
| shared state | See "Redis uses". | §06 |
| Side effects after the write | Once the main change is saved, the system tells people (email, in-app notification) and records what happened. | §05 |
| signature verification input | See "Raw body for webhooks". | §02 |
| signature-verified webhook | See "Stripe checkout and webhooks". | §06 |
| signed URL | See "HMAC-signed download URLs". | §04 |
| single source of truth | See "Completion percentage vs compliance score". | §05 |
| Single source of truth for linked values | If two records must always agree on a value, make one of them the owner and prevent edits on the other. | §05 |
| Single-use email tokens | Emails contain links with a secret token: verify your address, reset your password, accept your invite. | §04 |
| skip/take | See "Pagination and sort whitelist". | §02 |
| SMTP | See "Email sending". | §06 |
| snapshot in the job | See "Job payload design". | §06 |
| Soft delete | Instead of removing a row, you stamp it with a deletion time and filter it out of normal queries. | §03 |
| sort whitelist | See "SQL injection safety". | §04 |
| SortableFields | See "Pagination and sort whitelist". | §02 |
| Spec | A feature document in `spec/` that is written before code and tracked from DRAFT to IMPLEMENTED. | §06 |
| spec before code | See "Spec-driven workflow". | §06 |
| Spec-driven workflow | Before building a feature, the team writes a short spec; the code follows the spec and the spec is updated when done. | §06 |
| Split read/write policies for global rows | Some rows should be readable by everyone but only changeable by their owner (global frameworks). | §03 |
| spreadsheet injection | See "CSV formula injection". | §04 |
| SQL injection safety | SQL injection happens when user text is glued into a query string. Using parameters (placeholders filled by the driver) keeps data and code separate. | §04 |
| SQL migration files | See "Hand-written RLS migrations". | §03 |
| SSH rollout | See "Deploy pipeline". | §06 |
| standard response shape | See "Response envelope". | §02 |
| star model instead of a mesh | See "Mapping Set (hub model)". | §05 |
| State machine (assessment lifecycle) | A state machine is a fixed set of states and the allowed moves between them. | §05 |
| state machine table | See "Status constants and allowed-source sets". | §05 |
| state parameter | See "OAuth 2.0 authorisation code flow". | §06 |
| stateful validation of a stateless token | See "Re-checking the user on every request". | §04 |
| status column | See "Job state as a database row". | §06 |
| Status constants and allowed-source sets | Instead of writing "if status is X or Y" inside every method, the allowed starting states for each action are named once in a constants file. | §05 |
| status flow | See "State machine (assessment lifecycle)". | §05 |
| status lifecycle | See "Spec-driven workflow". | §06 |
| storage key | See "Evidence types and upload rules". | §05 |
| Storage providers | Files go through one interface; a setting decides whether they land on the server's disk or in an S3 bucket. | §06 |
| stored XSS defence | See "HTML stripping at the input boundary". | §04 |
| strategy-by-config | See "Custom provider token and factory provider". | §02 |
| Stripe checkout and webhooks | Stripe handles payment pages. After a payment event, Stripe calls our server (a webhook) to tell us. | §06 |
| structured context in worker logs | See "Job logging conventions". | §06 |
| structured JSON logs | See "Logger and log levels". | §02 |
| structured output | See "AI provider layer". | §06 |
| subdomain tenant | See "Tenant resolution from the host". | §04 |
| Submission gates | Before a state change is accepted, the system checks that the work is actually done. | §05 |
| Subscription and plan | A tenant's billing state and its plan, whose JSON features hold limits like the maximum number of organizations. | §05, §06 |
| subscription check | See "Quota enforcement". | §05 |
| subscription state sync | See "Stripe checkout and webhooks". | §06 |
| `{ success, data, meta }` | See "Response envelope". | §02 |
| Swagger / OpenAPI | Swagger builds an interactive documentation page from your code, so you can read and try every endpoint. | §02 |
| synced field | See "Single source of truth for linked values". | §05 |
| system-generated rows | See "Derived records". | §05 |
| SYSTEM tenant | The built-in tenant that direct self-service signups and platform users belong to. | §04 |
| table owner bypass | See "ENABLE vs FORCE row level security". | §03 |
| Task | A piece of work with its own status machine, often created from feedback or a failing check. | §05 |
| Task assignment and its history | Who a task is assigned to changes over time. Every change is recorded as its own row, so you can see who had it, who changed it, and when. | §05 |
| task queue | See "Job queue (Bull on Redis)". | §06 |
| Task state machine | Tasks have their own, smaller state machine, expressed as a table of "from state → allowed next states". | §05 |
| Tenant | A customer account at the middle level of the hierarchy (Platform → Tenant → Organization → Department → User); a reseller or direct customer that owns organizations. | §02, §03 |
| Tenant-bound links | A link made for one customer's site should only work on that site, so a user doesn't set up an account while looking at the wrong brand's page. | §04 |
| tenant column | See "Shared-schema multi-tenancy". | §03 |
| tenant + org scoped lookup | See "Object-level authorisation and IDOR defence". | §04 |
| Tenant, organization and global rows | Most rows belong to one tenant and one organization inside it. Some shared reference data, such as the standard compliance frameworks, belongs to nobody and is visible to everyone; it is stored with an empty tenant. | §03 |
| Tenant resolution from the host | Each customer organization uses its own web address, like `vairav.getgrc.tech`. | §04 |
| Tenant role | A role starting with TENANT_ (owner, admin, manager, auditor, reviewer) that sees tenant-wide data. | §04, §05 |
| Tenant subdomain, end to end | Each tenant gets its own web address, such as `vairav.getgrc.com`. Everyone in that tenant, including all the organizations under it, uses that one address. | §04 |
| tenant-wide vs org-scoped lists | See "Role-scoped query pattern". | §02 |
| TenantAwarePool | A connection pool hands out connections from a shared set. If you set the tenant on "a connection" and then run the query, the query may land on a different connection and see the wrong tenant. | §03 |
| tenantId + organizationId | See "Tenant, organization and global rows". | §03 |
| Test configuration isolation | Tests must never touch real data. Test settings are put in place before the app reads its configuration. | §06 |
| `Test.createTestingModule` | See "Testing with dependency injection". | §02 |
| test doubles | See "Unit tests with mocked providers". | §06 |
| Testing with dependency injection | Because classes receive their collaborators from outside, a test can hand them fakes. | §02 |
| the "connection-pool lottery" | See "TenantAwarePool". | §03 |
| Three record streams | The system records what happened in three ways, for three audiences: a readable activity feed, a compliance-grade change history, and in-app messages to individual users. | §06 |
| `@Throttle` | See "Rate limiting (throttling)". | §02 |
| ThrottlerGuard | See "Rate limiting (throttling)". | §02 |
| timeout-based auto-reset | See "Double-trigger guard and stale-job healing". | §06 |
| `timingSafeEqual` | See "HMAC-signed download URLs". | §04 |
| token at-rest protection | See "Hashing tokens with SHA-256". | §04 |
| token exchange | See "OAuth 2.0 authorisation code flow". | §06 |
| Tolerant reader | Code that accepts both the old and new form of stored data, such as raw or hashed tokens. | §04, §06 |
| tolerant readers | See "Backward-compatible rollouts". | §06 |
| TOTP | The time-based six-digit code from an authenticator app used for two-factor login. | §04 |
| Traffic-light thresholds | Turn a number into green, amber or red using agreed cut-offs. | §05 |
| transaction array | See "Transactions". | §03 |
| Transaction-scoped tenant context | Code outside an HTTP request (a scheduled job, a queue worker) has no request context to read the tenant from. | §03 |
| Transactions | A transaction groups several statements so they all succeed or all fail together. | §03 |
| Transition guards and HTTP status choice | The error code tells the caller what kind of problem it is. Using the same codes consistently lets the front end react correctly. | §05 |
| transition map | See "Task state machine". | §05 |
| treatment workflow state | See "Risk register". | §05 |
| TTL keys | See "Redis uses". | §06 |
| twelve-factor config | See "Configuration with ConfigService". | §02 |
| Two-factor authentication (TOTP) | After the password, the user types a 6-digit code from an authenticator app. | §04 |
| Two Prisma clients | Logging in happens before the system knows which tenant the user belongs to, so a tenant-scoped connection cannot find the user. | §03 |
| two scores | See "Completion percentage vs compliance score". | §05 |
| two-variable RLS | See "Organization-scope policy". | §03 |
| typed questions | See "Question types and evidence-required defaults". | §05 |
| unique where deletedAt is null | See "Partial unique index". | §03 |
| Unit tests with mocked providers | A unit test runs one class with fake collaborators, so it is fast and checks one thing. | §06 |
| update DTO from create DTO | See "Mapped types (PartialType)". | §02 |
| upsert instead of duplicate | See "Recurring notifications". | §06 |
| usage metering | See "AI token usage ledger". | §06 |
| `useFactory` | See "Dynamic module / async configuration". | §02 |
| USING | See "Row-level security and policies". | §03 |
| UUID keys | See "Schema conventions". | §03 |
| uuid-ossp | See "Database initialization script and extensions". | §03 |
| V1 (GRC V1) | The earlier Go and MongoDB version; the repo holds no code from it, only lessons recorded in spec 34. | §06, §11 |
| vairav.getgrc.com | See "Tenant subdomain, end to end". | §04 |
| valid-until | See "Evidence expiry job". | §05 |
| Validation pipe | A pipe runs just before your handler and can check or convert arguments. | §02 |
| ValidationPipe | See "Validation pipe". | §02 |
| VAPT report | A vulnerability assessment and penetration testing report uploaded as a versioned file and optionally analysed by AI. | §05, §06 |
| Vault | The secrets store the deploy pipeline reads to render the server's environment file. | §04, §06 |
| Vault-rendered env | See "Deploy pipeline". | §06 |
| verdict rules | See "Compliance scoring and verdict". | §05 |
| Version chain by root id | Re-uploading an updated report creates a new version of the same document family. | §05 |
| versioned rows | See "History and append-only tables". | §03 |
| what the pipeline renders vs what the design says | See "Database roles as deployed". | §06 |
| white-label sender | See "Email sending". | §06 |
| white-label URL | See "Tenant subdomain, end to end". | §04 |
| Whitelist validation and mass assignment | If an API copies request fields blindly into the database, an attacker can send extra fields like `role: 'SUPER_ADMIN'` or `tenantId`. | §04 |
| Who may trigger which step | Different people do different steps. The organization fills in answers and submits; tenant reviewers review and give feedback; tenant auditors close. | §05 |
| wildcard subdomain | See "Tenant subdomain, end to end". | §04 |
| WITH CHECK | See "Row-level security and policies". | §03 |
| WITH RECURSIVE | See "Recursive query and DISTINCT ON". | §03 |
| withTenant | See "Transaction-scoped tenant context". | §03 |
| withTenantContext | See "Transaction-scoped tenant context". | §03 |
| Worker | The second container running the same API image, which also consumes queue jobs. | §06 |
| worker container | See "Same image as API and worker". | §06 |
| Worker transaction and tenant context | A job runs without a request, so it must set its own tenant context. Wrapping the whole job in one transaction also means either everything the job wrote is kept or none of it is. | §06 |
| X-Request-ID | The header carrying the request correlation id that appears in responses and logs. | §02 |
| X-Tenant-Host | The request header the front end sends so login can pick the tenant from the browser's host. | §04 |


---

# 08 — Interview cards

Forty questions a backend interviewer could ask, answered from the GRC V2 code in the first person, each with a short answer, a real example from the repo, and the honest trade-off. Say the answer out loud, then use the example if they ask "how did you actually do it?". The section number says where the full explanation is (02 = API architecture, 03 = database, 04 = auth and security, 05 = domain workflows, 06 = integrations, testing and delivery).

How to use the cards: answer in 20 to 30 seconds, name one file or function from the example, then stop. If pushed, give the trade-off. Never claim a number the repo does not show; where a figure would help in your own interview, bring the real one for your deployment.

---

## A. API design and NestJS

**1. Walk me through what happens to a request in your API.** (§02)
- Short answer: CORS, a middleware that starts a request context with an ID, a global rate limiter, then controller-level JWT and role guards, two global interceptors, the validation pipe, controller, service, Prisma, and finally a response envelope or the exception filter.
- Example: `GET /assessments` goes through `RequestContextMiddleware`, `ThrottlerGuard`, `JwtAuthGuard` + `RolesGuard`, `TenantContextInterceptor`, `ValidationPipe`, `AssessmentsController.findAll`, `AssessmentsService.findAll` (`assessments.service.ts:170`).
- Trade-off: the pipeline is spread across files, so I keep a one-page trace in the notes.

**2. Why are your auth guards on controllers and not global?** (§02, §04)
- Short answer: a few controllers have to opt out (health, storage download, the public auth routes), and per-controller guards plus a `@Public()` flag handle that cleanly.
- Example: `@UseGuards(JwtAuthGuard, RolesGuard)` is on 24 controller files; `JwtAuthGuard` reads `@Public()` and, on public routes, still tries to identify the caller without blocking (`jwt-auth.guard.ts:14-29`).
- Trade-off: the safe default is "unguarded", so every new controller must add the guards. I treat it as a checklist item.

**3. How do you keep storage or AI vendors swappable?** (§02, §06)
- Short answer: an interface, an injection token, and a factory provider that picks the implementation from an env var.
- Example: `STORAGE_PROVIDER` returns the S3 or local provider by `STORAGE_DRIVER` (`storage.module.ts:17-24`); `AI_PROVIDER` returns `GeminiProvider` by `AI_DRIVER` (`ai.module.ts:14-30`).
- Trade-off: one more interface per vendor, so I only did it where a second implementation was realistic. E-mail, Stripe and GitHub OAuth call their vendor directly.

**4. How do you validate input?** (§02, §04)
- Short answer: DTO classes with class-validator decorators and one global `ValidationPipe` with `whitelist` and `forbidNonWhitelisted`, so unknown fields are a 400.
- Example: public registration cannot set `role` or `tenantId`; the service sets them. An e2e test posts injected fields and expects a rejection (`registration-invite.e2e-spec.ts:25`).
- Trade-off: strictness means front-end clients that send extra fields get errors.

**5. How do you shape responses and errors?** (§02)
- Short answer: one envelope `{ success, data, meta.requestId }`, and one global exception filter that maps Prisma errors to HTTP codes.
- Example: P2002 (unique violation) becomes 409, P2025 becomes 404 (`global-exception.filter.ts:60-75`); the interceptor adds the request ID to `meta` (`response.interceptor.ts:22-37`).
- Trade-off: two shapes co-exist (service-built `{success,data,meta}` and interceptor-wrapped), so clients always unwrap `data`.

**6. What is AsyncLocalStorage doing in your app?** (§02, §03)
- Short answer: it carries request ID, tenant and organization through all the `await`s so the database layer and logs can read them without parameters.
- Example: the interceptor merges tenant and organization into the store; `TenantAwarePool.connect()` reads them and runs `set_config` (`als.service.ts`, `prisma.service.ts:45-55`).
- Trade-off: it is invisible state. Code outside the scope, like cron jobs, must use `withTenantContext`.

---

## B. Database and PostgreSQL

**7. How is multi-tenancy implemented?** (§03)
- Short answer: shared database and schema, with `tenantId` and `organizationId` on every business row, enforced in queries and again by PostgreSQL row-level security.
- Example: 40 of 42 tables have RLS; `assessment_isolation` compares the row's tenant and organization to session settings (`007_fix_org_scope_rls.sql:13-22`).
- Trade-off: one place to migrate and back up, but isolation depends on filters and policies being right everywhere, so I test it.

**8. Explain how your RLS policies know who is calling.** (§03)
- Short answer: the API sets two custom session variables, `app.tenant_id` and `app.organization_id`, on the database connection, and policies read them with `current_setting`.
- Example: an empty organization setting means tenant-wide, a value means one organization; an empty tenant setting is the platform bypass (`008_add_org_scope_rls.sql:14-23`, `003_fix_user_rls_platform_bypass.sql`).
- Trade-off: the empty-string bypass is powerful; it only works because ordinary roles always get a non-empty value.

**9. What is the "connection-pool lottery" and how did you avoid it?** (§03)
- Short answer: if you set the tenant on one pooled connection and run the query on another, you get the wrong tenant. I set the context inside `pool.connect()` so setup and query share a connection.
- Example: `TenantAwarePool extends pg.Pool` overrides both the callback and promise forms of `connect()` (`prisma.service.ts:36-82`); an e2e test ran concurrent requests from two tenants without bleed (documented in `docs/architecture/multi-tenancy.md`).
- Trade-off: two extra round trips per connection checkout.

**10. How do background jobs work with RLS?** (§03, §06)
- Short answer: jobs have no request, so they open a transaction and set the tenant with `is_local = true`; the context disappears at commit.
- Example: `withTenantContext(prisma, tenantId, organizationId, fn)` (`tenant-context.helper.ts:16-27`), used by the report, VAPT and GitHub processors and by the per-tenant cron scans.
- Trade-off: the whole job is inside one transaction (5-minute default timeout) and external calls run inside it.

**11. Why do you have two Prisma clients?** (§03, §04)
- Short answer: login has to look up users across tenants before any tenant is known, so the auth module uses an elevated client; everything else uses the restricted one under RLS.
- Example: `{ provide: PrismaService, useClass: AuthPrismaService }` in `AuthModule` (`auth.module.ts:26`).
- Trade-off: auth code runs outside RLS, so its queries have to be right by themselves.

**12. Soft delete or hard delete?** (§03)
- Short answer: soft delete with a `deletedAt` column for business data; hard delete only for expiring logs, link rows and one rollback.
- Example: `deletedAt: new Date()` in 16 places; the retention jobs `deleteMany` old audit and activity rows (`audit.service.ts:238-249`).
- Trade-off: every query must remember `deletedAt: null`, and unique rules need partial indexes.

**13. When do you use a constraint instead of an application check?** (§03, §05)
- Short answer: whenever a rule must hold under concurrency. I still add a pre-check to give a clear error message.
- Example: a control can be in only one mapping set (`@@unique([controlId])`); the service checks first and names the conflicting set (`mapping-set.service.ts:80-99`). The V1 version enforced the same rule in code and was racy.
- Trade-off: the rule exists in two places.

**14. How do you use transactions?** (§03, §05)
- Short answer: array form for count-plus-list pages and short multi-writes, callback form when later steps depend on earlier results.
- Example: creating a tenant and its first subscription together so a failure doesn't leave an orphan (`tenants.service.ts:67-90`); submitting an assessment locks all answers and sets the status in one transaction (`assessments.service.ts:692-704`).
- Trade-off: emails and notifications run after the commit, not inside it.

**15. How do you handle schema migrations, including RLS?** (§03, §06)
- Short answer: Prisma Migrate for tables, and plain SQL files for policies, because Prisma's schema can't express them. Newer tables put their policies in their own migration.
- Example: `001_init_rls.sql` to `008_...` plus RLS inside `20260722080000_control_mapping_engine_hub_model/migration.sql`; the migrator job runs `prisma migrate deploy` before the app starts (`app-compose.yml:21-35`).
- Trade-off: Prisma doesn't track the loose SQL files, so I verify the effective policies with tests that connect directly as the app role.

---

## C. Authentication, authorization and security

**16. How does your authentication work end to end?** (§04)
- Short answer: password with bcrypt, then either tokens or, if 2FA is on, a five-minute challenge token and a TOTP code. Access tokens are 15-minute JWTs; refresh tokens are random values stored hashed and rotated.
- Example: `login` (`auth.service.ts:121`), `verifyLoginCode` (:244), `generateTokens` (:809), `refresh` (:362).
- Trade-off: stateless JWTs can't be recalled, which is why I re-check the user on every request.

**17. Why do you hit the database on every authenticated request?** (§04)
- Short answer: so suspensions and role changes take effect at once, even for a still-valid token.
- Example: `JwtStrategy.validate` reloads the user and tenant status and returns database values as `request.user` (`jwt.strategy.ts:28-67`); test B10 proves a demotion applies on the next request.
- Trade-off: one read per request; the token's claims are effectively hints.

**18. bcrypt or SHA-256 — where and why?** (§04)
- Short answer: passwords get bcrypt (slow, salted) because they're guessable. Refresh and email tokens are long random values, so a plain SHA-256 is enough and allows lookup by hash.
- Example: `BCRYPT_ROUNDS = 12` (`security.constants.ts`); `EncryptionService.hash()` is SHA-256 (`encryption.service.ts:85-87`) and hashes refresh and invite tokens.
- Trade-off: SHA-256 would be wrong for passwords.

**19. How do you detect refresh-token theft?** (§04)
- Short answer: rotation plus reuse detection. Each refresh revokes the used token; presenting a revoked one revokes all of that user's tokens.
- Example: `auth.service.ts:370-380`; test B9 reuses a rotated token and expects rejection.
- Trade-off: a client that retries a refresh after a network failure can log itself out everywhere.

**20. How did you implement 2FA?** (§04)
- Short answer: TOTP with `otplib`; the secret is stored encrypted, enabled only after a first valid code, disabled only with password plus code, and any 2FA change revokes sessions.
- Example: `setup2FA` (:618), `verify2FA` (:653), `disable2FA` (:696), `adminReset2FA` (:748), with the `2fa-pending` challenge token (`auth.constants.ts:6`).
- Trade-off: no recovery codes; an admin reset exists.

**21. What is IDOR and how do you stop it in a multi-tenant API?** (§04)
- Short answer: id guessing. Every single-record lookup includes the caller's tenant and, for organization roles, their organization, and returns not-found otherwise. RLS repeats it.
- Example: `assertExists` in tasks (`tasks.service.ts:930-939`), `resolveOrgScope(user)` (`org-scope.helper.ts`); e2e tests B4, D4, B7, B6 try sibling organizations and other tenants.
- Trade-off: every service must apply the helper; the database policy is the net.

**22. Tell me about a privilege-escalation bug you fixed.** (§04)
- Short answer: a Tenant Admin could set the password or role of a Tenant Owner because the service only checked the route's minimum role, not the target's rank. I added actor-versus-target checks and blocked self-targeting on the admin paths.
- Example: spec 49; `if (roleLevel(user.role) > roleLevel(actorUser.role)) throw ForbiddenException` in `changeRole`, `adminSetPassword`, `adminResetPassword`, `changeRolePlatform` (`users.service.ts:370-377, 739-746, 870, 899`).
- Trade-off: the rule is repeated per method rather than one policy function.

**23. How do you protect sensitive data at rest?** (§04)
- Short answer: AES-256-GCM in the application for sensitive fields and for file bytes, key from an environment variable, readers tolerant of legacy plaintext.
- Example: `EncryptionService.encrypt` returns `iv:tag:ciphertext` (`encryption.service.ts:16-23`); evidence files are encrypted before `IStorageProvider.upload` (`evidence.service.ts:104`).
- Trade-off: encrypted fields can't be searched, there is one key and no key versioning.

**24. How do download links work?** (§04)
- Short answer: the API issues an HMAC-signed URL with an expiry that points at its own storage route; the route verifies the signature in constant time, checks for dot-dot segments, decrypts and serves.
- Example: `signStorageKey`/`verifyStorageSignature` with `timingSafeEqual` (`storage-url-signer.ts`), `StorageServeService.serve` (`storage-serve.service.ts:47-64`). Evidence authorisation happens before the URL is issued (`evidence.service.ts:311-332`).
- Trade-off: anyone with the link can download until it expires; downloads pass through the API.

**25. How do you defend against XSS, CSV injection and SQL injection?** (§04)
- Short answer: strip HTML on input, escape on output in emails, prefix formula characters in CSV exports, and use parameterised queries with sort-column whitelists.
- Example: `@StripHtml()` (`strip-html.decorator.ts`), `EmailService.escapeHtml`, `escapeCsvField` (`activity-log.service.ts:275-284`); `set_config` is called with a parameter (`prisma.service.ts:131`).
- Trade-off: stripping is per field, so a new free-text field needs the decorator.

---

## D. Domain and workflows

**26. How did you model the assessment lifecycle?** (§05)
- Short answer: nine statuses and one method per transition, each checking the current status against an allowed-source set from a constants file; wrong state is 400.
- Example: `STATUSES_ALLOWED_TO_SUBMIT` and friends (`assessments.constants.ts`), methods from `assign` to `close` (`assessments.service.ts:412-1102`); roles per step in the controller.
- Trade-off: no single transition table for the assessment (tasks have one), so the graph is read across methods.

**27. Why lock answers on submit and how?** (§05)
- Short answer: the reviewer must judge a stable set of answers. Submit sets `isLocked` on every answer in the same transaction as the status; remediation unlocks only the flagged ones.
- Example: `assessments.service.ts:692-704`, 422 on edit (:525), unlock in `startRemediation` (:1006-1022).
- Trade-off: the lock is per row; a status change alone doesn't lock anything.

**28. How is the compliance score computed?** (§05)
- Short answer: per domain, compliant plus half of partial over graded answers; overall is the mean of domains; the verdict is rule-based: any open critical or high finding means does-not-comply, otherwise 90 or more with everything closed means complies.
- Example: `computeScores`, `computeVerdict` (`assessment-reports.service.ts:30-130`); one shared function for the overall score (`report-scoring.util.ts`).
- Trade-off: question `weight` exists in the schema but isn't used.

**29. What are "derived records" and why use them?** (§05)
- Short answer: records the system creates from another action so people don't double-enter: a non-compliant audit outcome creates a finding; critical feedback creates a remediation task.
- Example: `updateAuditFields` creates a finding (`assessments.service.ts:1464-1504`); `provideFeedback` creates tasks in its transaction (:843-880).
- Trade-off: finding creation inside the audit save is wrapped in try/catch, so a failure there doesn't fail the save.

**30. How does evidence reuse across frameworks work?** (§05)
- Short answer: controls that mean the same thing are grouped in a mapping set; evidence on one control can be linked to a sibling control's answer in the same organization, after the server re-verifies eligibility.
- Example: `checkEligibility` and `reuseSingleInternal` (`evidence-reuse.service.ts:71-190`); the link row stores provenance; coverage is computed per organization (`coverage.service.ts`).
- Trade-off: one control can be in only one set.

**31. How did you implement policy versioning?** (§05)
- Short answer: a policy is a container whose version number only moves when a document is approved; approval is one transaction; approved documents are immutable.
- Example: `approve` (`policy-documents.service.ts:309-377`), approval restricted by `@ExactRoles('ORG_ADMIN','ORG_MANAGER')` (`policies.controller.ts:189-193`).
- Trade-off: `currentVersion + 1` is read before the transaction, with no lock.

---

## E. Jobs and integrations

**32. Describe your background-job design.** (§06)
- Short answer: create a status row, enqueue a job with ids and tenant context, let a processor run it in a tenant transaction with three retries and exponential backoff, and mark FAILED only after the last attempt.
- Example: reports: `ReportsService.request` (`reports.service.ts:26-52`), `ReportsProcessor` (`reports.processor.ts:44-165`), defaults in `queue.module.ts:24-29`.
- Trade-off: the processor runs in the API image; scheduled jobs run once per instance because there is no lock.

**33. What if a job dies and leaves the status "running"?** (§06)
- Short answer: a timeout-based heal. A scan RUNNING for more than ten minutes is treated as dead, reset to FAILED on read, and logged.
- Example: `isScanStale` and `getIntegration` (`integrations.service.ts:60-69, 247-300`); users can also reset manually.
- Trade-off: lazy healing; the status can stay stale until someone looks.

**34. How did you build the GitHub integration safely?** (§06)
- Short answer: OAuth code flow with a random one-time state in Redis (10-minute TTL), token encrypted, scan jobs with timeouts, rate-limit checks and pagination caps, and token revocation on disconnect.
- Example: `getGitHubOAuthUrl`, `handleGitHubCallback` (`integrations.service.ts:76-245`), `DependabotCheck` (`dependabot.check.ts:96-135`).
- Trade-off: broad `repo` scope, needed for Dependabot alerts.

**35. How do you handle a payment webhook?** (§06)
- Short answer: a public route that takes the raw body, verifies Stripe's signature, then maps three event types to subscription status; the updates are naturally repeatable.
- Example: `handleWebhook` with `constructEvent` (`billing.service.ts:312-378`), `rawBody: true` in `main.ts`.
- Trade-off: no event-id deduplication.

**36. How did you integrate an LLM?** (§06)
- Short answer: behind an interface returning schema-validated JSON plus token usage; features check `isConfigured` before queuing; results are stored encrypted with the provider and model; usage goes into an append-only ledger.
- Example: `IAIProvider`, `GeminiProvider` with `responseSchema` (`gemini.provider.ts:24-56`), `VaptAnalysisProcessor` (`vapt-analysis.processor.ts:45-127`), `AiTokenUsage`.
- Trade-off: the interface fits Gemini's features; another provider might need adaptation.

---

## F. Testing, delivery and process

**37. How do you test security rules?** (§04, §06)
- Short answer: an e2e suite against a real Postgres and Redis, logging in through the real endpoint, attacking isolation, tokens and lockouts, with positive controls so a rule isn't just blocking everything.
- Example: 11 files and 66 tests in `apps/api/test/`, such as `rls-enforcement` connecting directly as the app role (C1 to C4), `idor-cross-org`, `token-session-binding`; about 900 unit tests beside the code.
- Trade-off: e2e tests need infrastructure and CI doesn't run them.

**38. Describe your deployment pipeline and rollback.** (§06)
- Short answer: path-filtered image builds tagged by SHA (dev) or version tag (prod), secrets from Vault rendered into an env file, then an SSH rollout: infra up, pull, migrations as a one-shot job (abort on failure), app up, crash-loop gate, history line. Rollback is restoring the saved image tags.
- Example: `build.yml`, `deploy.yml:171-345`, `.env.image.prev`.
- Trade-off: migrations are not reverted, so schema changes must be backward compatible; I'd also verify which database role production's `DATABASE_URL` uses, because the pipeline renders both URLs from one user.

**39. How do you roll out security changes to live data?** (§04, §06)
- Short answer: tolerant readers. Readers accept the old and new form so no big-bang migration is needed.
- Example: refresh and invite tokens look up by hash then by raw value (`auth.service.ts:846-880`); `decryptIfPresent` passes legacy plaintext through (`encryption.service.ts:41-55`).
- Trade-off: the fallback must be removed later, and plaintext rows stay readable until rewritten.

**40. What did the move from V1 (Go/MongoDB) to V2 (PostgreSQL) teach you?** (§06)
- Short answer: enforce tenancy in the database, use real join tables and unique constraints rather than arrays and application checks, store provenance as data, and make permission checks indexed lookups.
- Example: spec 34's "What V1 Got Wrong" table became `MappingSetControl` and `EvidenceLink` with RLS and unique constraints.
- Trade-off: a rewrite is expensive; the repo holds no V1 code, only the recorded lessons.

---

## Quick self-test

Cover the answers and say, in one sentence each: why per-controller guards; what `set_config` does here; why SHA-256 for refresh tokens; what a derived record is; why migrate before restart; what a tolerant reader is.


---

# 09 — CV stories and bullets

Seven project stories in situation, task, action, result form, and eight CV bullets. Everything stated here is something the GRC V2 code shows; where a result would normally carry a business number (users, tenants, hours saved, uptime) I left a `[number]` placeholder for you to fill from your real data. If a story describes work you did not personally do, cut it or reword it before using it; the code shows what exists, not who wrote each part.

What the code lets you say as facts (counts checked at commit `ffc0249`): 42 database models and 40 tables with row-level security; 5 Bull queues (3 with processors); 6 report generators; 25 Prisma migrations plus 8 hand-written RLS SQL files; about 900 unit test cases in 57 spec files and 66 end-to-end tests in 11 files; 12 roles; 9 assessment statuses.

---

## Part 1 — Project stories

### 1. Tenant isolation for a multi-tenant compliance SaaS (database-enforced)
- **Situation:** GRC V2 serves resellers (tenants) who manage many customer organizations. Customers' compliance data must never leak across tenants or between sibling organizations, even if a developer forgets a filter.
- **Task:** Make isolation hold at the database level for every request, background job and login path, without rewriting every query.
- **Action:** Used PostgreSQL row-level security with two session variables (`app.tenant_id`, `app.organization_id`). Built a `TenantAwarePool` (a `pg.Pool` subclass behind Prisma's driver adapter) that sets those variables on the same connection Prisma checks out, driven by `AsyncLocalStorage` filled by a global interceptor. Added `withTenantContext` for queue processors and cron jobs, a platform-bypass policy idiom for cross-tenant staff, organization-scope policies, and split read/write policies for shared global frameworks. A second, elevated Prisma client is wired only into the auth module.
- **Result:** Row-level security on 40 of 42 tables, enforced for HTTP, jobs and the seed; an e2e suite queries Postgres directly as the app role and checks that a missing context returns zero rows and a different organization returns zero rows; the architecture doc records a 40-request concurrent test from two tenants with no cross-tenant bleed (that test is described in `docs/architecture/multi-tenancy.md`, not in the repo's test folder). Tenants on the platform: `[number]`.
- **Say it in one line:** "I made tenant isolation a database guarantee instead of a convention."

### 2. Closing a cross-organization IDOR and a privilege-escalation path
- **Situation:** An audit of assessments, tasks, risks and evidence found that single-record lookups filtered only by tenant, so any organization-level role could read or change a sibling organization's record by guessing an id. A separate report showed a Tenant Admin could reset the password or role of a Tenant Owner.
- **Task:** Fix both in the service layer and the database, and prove the fixes with tests.
- **Action:** Added `isTenantWideRole` and `resolveOrgScope` helpers and applied organization scope to single-record lookups; added organization-scope RLS policies (`007`, `008`); added actor-versus-target rank checks to change-role, deactivate, reactivate, platform role change and the two admin password actions, with self-targeting blocked; returned not-found instead of forbidden so ids can't be probed. Wrote an e2e suite for cross-org and cross-tenant attacks with positive controls, and recorded the work as specs (47 to 49 for security issues).
- **Result:** Sibling-organization and cross-tenant reads and writes are rejected in tests (assessments, tasks, risks, evidence downloads, organizations); the escalation path is closed with unit and e2e coverage. Findings triaged: `[number]`.
- **Say it in one line:** "I found the gap, fixed it in code and in the database, and left a test that attacks it."

### 3. Authentication with rotating tokens, 2FA and lockout
- **Situation:** The platform needed sign-in across subdomains and custom domains, safe sessions, and a second factor for privileged users.
- **Task:** Build login, session renewal, invites and password reset that are hard to abuse.
- **Action:** Implemented 15-minute JWT access tokens re-validated against the database on every request, random refresh tokens stored as SHA-256 hashes with rotation and reuse detection (revoking all sessions on reuse), bcrypt at cost 12 with a shared password rule, account lockout after five failures, per-route throttling with Redis storage and a composite login key, TOTP 2FA with an encrypted secret and a typed challenge token, single-use hashed email tokens for invites and resets, and tenant resolution from the host. Any password, role or 2FA change revokes sessions.
- **Result:** Suspensions and role changes take effect on the next request; reuse of a rotated token is rejected in tests; lockout is scoped per account and tenant; a sixth login attempt within a minute gets 429. Active users: `[number]`.
- **Say it in one line:** "Short-lived tokens, rotating hashed refresh tokens, and a database check on every request."

### 4. A workflow engine for assessments, findings and remediation
- **Situation:** Organizations answer compliance questionnaires, tenant reviewers audit them, and issues must be tracked to closure with a final report.
- **Task:** Model the lifecycle so that out-of-order calls are rejected, evidence is gated, and audit outcomes drive follow-up work automatically.
- **Action:** Built a nine-state assessment machine with allowed-source sets in a constants file and a role per transition; pre-created answer rows per question; gated submission on required answers and required evidence using count queries; locked answers on submit and unlocked only flagged answers for remediation; implemented auditor rules (severity required for non-compliant outcomes); auto-created findings and remediation tasks; computed domain scores, risk bands and a rule-based verdict from one shared function; froze reports on finalisation in a single transaction that also completes the assessment; supported re-assessment chains.
- **Result:** One consistent score across dashboard, PDF and analytics (spec 40); tasks have a separate transition map with assignment history. Assessments completed: `[number]`.
- **Say it in one line:** "The API enforces the audit process, not the UI."

### 5. Asynchronous reports and integrations on Bull queues
- **Situation:** Report generation, GitHub scans and AI document analysis are slow and fail in ways users shouldn't wait on.
- **Task:** Move them off the request path with visible status, retries and clean failure handling that still respects tenant isolation.
- **Action:** Created five Bull queues on Redis; for each job, wrote the status row first, enqueued ids plus tenant context, and ran the work in a `withTenantContext` transaction with three attempts and exponential backoff and an `@OnQueueFailed` handler that marks FAILED only after the last attempt. Built six report generators (three PDF with React-PDF, three XLSX with ExcelJS) with tenant branding, encrypted storage and signed download links; a GitHub OAuth flow with one-time state in Redis; a Dependabot check with timeouts, rate-limit buffer and pagination caps that opens one remediation task per failing repo; a stale-scan heal and manual reset; an AI provider layer with structured output, a document normalizer and a token-usage ledger.
- **Result:** Users see QUEUED, GENERATING, READY or FAILED states; failures appear in the activity feed; adding a report type is one generator class and one switch case. Reports generated per month: `[number]`.
- **Say it in one line:** "Row first, job second, tenant-scoped worker, retries, and a final-failure handler."

### 6. A relational control-mapping engine that fixes the V1 design
- **Situation:** The earlier Go/MongoDB version mapped equivalent controls across frameworks with arrays and application-level checks, and its organization scoping was never applied to queries.
- **Task:** Let users reuse evidence across frameworks safely and see coverage, without repeating V1's weaknesses.
- **Action:** Designed a hub model: `MappingSet` and `MappingSetControl` with unique constraints (one control per framework per set, one set per control), tenant derivation rules for global and private frameworks, and `EvidenceLink` rows with provenance and a partial unique index for idempotency. Wrote services that re-check eligibility on the server, require the same organization, return per-item results for bulk reuse, and compute coverage per organization in batched queries; RLS on the new tables with `FORCE`; e2e tests for cross-tenant and cross-organization reuse.
- **Result:** The rules V1 enforced in racy code are database constraints; reuse is idempotent and auditable. Reused evidence links: `[number]`.
- **Say it in one line:** "I turned a document-store design's weak spots into constraints and join tables."

### 7. Build, deploy and run: containers, CI/CD, Vault and safe rollouts
- **Situation:** The API, web app, worker, Postgres and Redis needed repeatable builds and low-risk deploys to a dev and a prod server.
- **Task:** Ship quickly without leaking secrets and without applying schema changes at the wrong moment.
- **Action:** Wrote a five-stage non-root Dockerfile (shared package, Prisma client, production-only dependencies); split Compose into infra and app stacks with a migrator service behind a profile; built a path-filtered GitHub Actions pipeline tagging images by SHA (dev) or version tag (prod) and pushing to GHCR with build cache; wrote a reusable deploy workflow that renders the env file from Vault, ships only the runtime files, runs infra up, pull, migrations (abort on failure), app up, a crash-loop gate, and records a deploy-history line with a one-command rollback to the previous tags. Documented the rule that migrations are not reverted, so changes are additive and readers are tolerant.
- **Result:** One image serves the API, worker and migrator; a failed migration leaves the previous version running; deploys to one environment are serialised. Deploys per week: `[number]`; time to deploy: `[number]` minutes.
- **Say it in one line:** "Migrate first, gate the restart, and keep the previous tags for rollback."

---

## Part 2 — CV bullets

Use the verbs that match your real role (built, designed, led, owned). Replace each `[number]` with a true figure or delete the clause.

1. Designed and implemented database-enforced multi-tenant isolation (PostgreSQL row-level security, a tenant-aware connection pool and AsyncLocalStorage context) across 40 tables, covering HTTP requests, queue workers and scheduled jobs for `[number]` tenants.
2. Hardened a NestJS API against IDOR and privilege escalation by adding organization-scoped lookups, role-rank checks and matching RLS policies, and wrote a 66-test end-to-end security suite that attacks tenant, token, lockout and enumeration cases.
3. Built authentication with short-lived JWTs re-validated per request, rotating hashed refresh tokens with reuse detection, bcrypt, TOTP two-factor and per-route throttling backed by Redis.
4. Implemented a nine-state assessment workflow engine with answer locking, evidence-gated submission, auditor rules, automatic findings and remediation tasks, and a single shared scoring function used by dashboards, PDFs and analytics.
5. Created an asynchronous job platform on Bull and Redis (reports in PDF and XLSX, GitHub vulnerability scans, AI document analysis) with status rows, retries with exponential backoff, tenant-scoped transactions and stale-job healing.
6. Encrypted sensitive fields and files with AES-256-GCM and served them through HMAC-signed, expiring download URLs with constant-time verification and path-traversal checks, using tolerant readers to roll out without data migrations.
7. Replaced a Go/MongoDB mapping design with a relational hub model (unique constraints, join tables, partial unique indexes, provenance) enabling cross-framework evidence reuse and coverage dashboards.
8. Containerised and automated delivery: multi-stage Docker builds, path-filtered CI, Vault-rendered configuration, migrations run as a gated pre-step, and rollback by image tag, for `[number]` deploys.

---

## Part 3 — Interview follow-ups for each story

- **Story 1:** "What breaks if a connection keeps the previous request's tenant?" (pool reset on every checkout; fail-closed test). "Why does the auth module bypass RLS?" (login needs cross-tenant lookup).
- **Story 2:** "Why 404 and not 403?" (no existence oracle). "How do you test that the database layer alone holds?" (queries as the app role, no app filter).
- **Story 3:** "Why re-read the user each request?" "bcrypt vs SHA-256?" "What happens if a refresh request is retried?"
- **Story 4:** "400 or 422 for a locked answer?" "Where does the verdict logic live and how do you keep PDF and dashboard consistent?"
- **Story 5:** "What if the worker dies?" "Why does the transaction hold open during the AI call, and what would you change?"
- **Story 6:** "Why a hub instead of pairwise edges?" "Which rules are in the database and why also in code?"
- **Story 7:** "How do you roll back after a migration?" "Which database role does production's `DATABASE_URL` use, and why does it matter for RLS?"


---

# 10 — Learn next: a short study plan

The twelve concepts GRC V2 leans on most, in the order I would study them, with what each one connects to in the code, what to learn after it, and one small exercise (about 30 to 90 minutes each) you can do in a scratch project. Section numbers point back to the full explanation.

The order follows the weight each idea carries in the codebase: the database and tenant isolation first, then security, then workflows, then asynchronous work, then delivery.

---

## 1. Row-level security and transaction-scoped context (§03, §04)
- **Where it shows up:** 40 of 42 tables, `TenantAwarePool`, `withTenantContext`, the e2e `rls-enforcement` tests.
- **Learn next:** how PostgreSQL evaluates policies and combines them (permissive and restrictive), `FORCE ROW LEVEL SECURITY`, role ownership and `BYPASSRLS`, policy cost in query plans, and how connection poolers like PgBouncer interact with session settings.
- **Exercise:** create two tables `notes(tenant_id, body)` and a role `app_user`. Enable RLS with a policy on `current_setting('app.tenant_id', true)`. From psql, run `SELECT set_config('app.tenant_id', '<A>', false)`, then select; switch to `<B>`; try with no setting. Then repeat with `SET LOCAL` inside a transaction and confirm the value disappears at commit.

## 2. Transactions, isolation and concurrency (§03, §05)
- **Where it shows up:** `$transaction` arrays and callbacks, the submit-and-lock step, tenant plus subscription creation, counters like `RISK-0001`, policy `currentVersion + 1`.
- **Learn next:** isolation levels (read committed, repeatable read, serializable), `SELECT ... FOR UPDATE`, optimistic locking with a version column, database sequences, unique-violation retry loops.
- **Exercise:** write a script that creates 20 risks concurrently with the `count + 1` code format, observe duplicates, then fix it two ways: a unique index plus retry, and a sequence.

## 3. Constraints and indexes as the source of truth (§03, §05)
- **Where it shows up:** `@@unique([mappingSetId, frameworkId])`, `@@unique([controlId])`, the partial unique index on evidence links, composite indexes with descending dates on logs.
- **Learn next:** partial and expression indexes, `EXPLAIN (ANALYZE, BUFFERS)`, composite index column order, covering indexes, deferrable constraints.
- **Exercise:** create a table with soft delete and a unique email. Show that re-creating a deleted user fails; replace the constraint with `CREATE UNIQUE INDEX ... WHERE deleted_at IS NULL`; use `EXPLAIN` to see the index used for a lookup.

## 4. The NestJS request pipeline and dependency injection (§02)
- **Where it shows up:** middleware, guards, interceptors, pipes, filters, custom provider tokens, factory providers, global modules.
- **Learn next:** execution order and where each piece can short-circuit, request-scoped providers and their cost, dynamic modules, writing a custom decorator with `Reflector`, testing with `Test.createTestingModule`.
- **Exercise:** build a tiny Nest app with a middleware that sets a request ID in `AsyncLocalStorage`, a guard reading `@Roles()` metadata, an interceptor wrapping responses, and a service that logs the request ID without receiving it as a parameter.

## 5. JWT sessions, refresh rotation and password storage (§04)
- **Where it shows up:** access JWT plus per-request user lookup, hashed rotating refresh tokens with reuse detection, bcrypt, lockout, throttling.
- **Learn next:** JWT claims and algorithms (HS256 vs RS256), token binding, refresh token families, cookie vs header storage and CSRF, Argon2, credential stuffing defences, OAuth 2.0 and OIDC.
- **Exercise:** implement login with a 1-minute access JWT and a refresh endpoint that rotates a hashed refresh token. Add reuse detection (revoke everything on reuse) and write a test that replays an old refresh token.

## 6. Authorization design: roles, object-level checks, escalation (§04)
- **Where it shows up:** the role hierarchy, `@ExactRoles`, `resolveOrgScope`, actor-versus-target checks, not-found instead of forbidden.
- **Learn next:** RBAC vs ABAC vs ReBAC, policy engines (OPA, Cedar), OWASP API Top 10 (BOLA, BFLA, mass assignment), threat modelling.
- **Exercise:** write a matrix of three roles and five actions, implement it as a guard, then add an actor-versus-target rule ("cannot act on a higher role") and a test for each vertical-escalation case.

## 7. Encryption, hashing and signing (§04)
- **Where it shows up:** AES-256-GCM fields and files, SHA-256 token hashing, HMAC-signed URLs with constant-time comparison, tolerant readers.
- **Learn next:** key management and rotation, envelope encryption and KMS, authenticated encryption nonces, searchable encryption trade-offs, signed-URL pitfalls (clock skew, replay).
- **Exercise:** add a key-id prefix to the ciphertext format (`v1:iv:tag:cipher`) and write a reader that decrypts both the old and the new format; then rotate to a second key without breaking old data.

## 8. State machines and workflow rules (§05)
- **Where it shows up:** the nine-state assessment lifecycle, the task transition map, report DRAFT/FINAL, policy approval, scan status.
- **Learn next:** explicit transition tables, guard conditions, idempotent transitions, outbox pattern for side effects, workflow engines (Temporal, Step Functions) and when they pay off.
- **Exercise:** refactor the assessment-style checks into one transition table `{ from, to, role, guard }`, generate the "allowed from" arrays from it, and write a test that walks every pair of states.

## 9. Queues, retries and idempotency (§06)
- **Where it shows up:** five Bull queues, retries with backoff, status rows, final-failure handlers, stale-job healing, webhooks.
- **Learn next:** at-least-once delivery, idempotency keys, dead-letter queues, backpressure and concurrency settings, separate worker processes, distributed locks for cron, BullMQ differences.
- **Exercise:** add a job that sends a test email. Make it fail twice and succeed on the third attempt; add an `@OnQueueFailed` that only marks FAILED on the last attempt; then make the job idempotent so running it twice sends once.

## 10. Integrations done safely (§06)
- **Where it shows up:** GitHub OAuth with one-time state, timeouts and rate-limit buffers, Stripe webhook signature verification, an AI provider behind an interface.
- **Learn next:** PKCE, webhook idempotency by event id and replay protection, circuit breakers, retry with jitter, contract tests for third-party calls, prompt and schema versioning for LLM features.
- **Exercise:** write a webhook receiver that verifies an HMAC over the raw body, stores processed event ids, and ignores duplicates; test with a replayed payload.

## 11. Testing strategy: unit, e2e and security tests (§04, §06)
- **Where it shows up:** about 900 unit tests with mocked providers; 66 e2e tests on real Postgres and Redis with fixtures and positive controls.
- **Learn next:** the test pyramid, test containers for disposable databases, test data builders, mutation testing, running e2e in CI, snapshot vs behavioural assertions.
- **Exercise:** replace the hand-set test database with a Testcontainers Postgres in one e2e file, run it in a CI job, and add a positive-control test next to each negative one.

## 12. Delivery: containers, CI/CD and safe rollouts (§06)
- **Where it shows up:** multi-stage Docker build, path-filtered builds, Vault-rendered env, migrator job, crash-loop gate, rollback by tag.
- **Learn next:** expand and contract migrations, blue-green and canary deploys, health-gated rollouts, image scanning and SBOMs, secrets rotation, running tests as a required CI gate.
- **Exercise:** add a CI job that runs unit tests and `tsc --noEmit` before the image build, and make the deploy depend on it; then write a two-step expand/contract migration for renaming a column.

---

## The 30-minute weekly habit

1. Pick one concept above and read its entry in the guide (10 minutes).
2. Open the file it points to and trace one real path (10 minutes).
3. Do the exercise or a shortened version (10 minutes).
4. Say the interview answer out loud once. Note anything you could not explain.

## A suggested 12-week order

Weeks 1 to 2: items 1 and 2 (the database foundations). Week 3: item 3. Weeks 4 to 5: items 4 and 5. Week 6: items 6 and 7. Week 7: item 8. Weeks 8 to 9: items 9 and 10. Week 10: item 11. Weeks 11 to 12: item 12, then repeat the weakest area.


---

# 11 — Across my projects: FreightConx, SBR Success and GRC V2

A short comparison of the three guides. For the two other projects I read only their glossary files (`fcx-backend-notes/sections/07-glossary.md` and `sbr-backend-notes/sections/07-glossary.md`), so the statements about them are at the level of "this concept appears in that guide", with the glossary's own one-line meaning. The GRC V2 side comes from sections 02 to 06 of this guide.

## The three projects in one line each

| Project | What it is | Backend shape |
|---|---|---|
| FreightConx | A marketplace app (posters, drivers, parcels, payments) | NestJS API on top of Supabase (Postgres with RLS, SQL functions, triggers, cron), Stripe Connect payments, SMS and push, an edge-function-to-NestJS migration |
| SBR Success | A data product built from ASIC's weekly files | A Python ETL that loads Supabase/Postgres, SQL views and functions, a TypeScript service layer reading through the REST layer, pgTAP and unit tests |
| GRC V2 | A multi-tenant compliance platform | NestJS API with Prisma on PostgreSQL, row-level security driven by a tenant-aware pool, JWT and TOTP auth, workflows, queues, integrations, Docker/CI/Vault delivery |

## Concepts shared across the projects

| Concept | FreightConx | SBR Success | GRC V2 |
|---|---|---|---|
| Row-level security | RLS policies per role; `WITH CHECK` vs `USING` (§03, §04) | RLS, `anon` and `service_role` (§03) | RLS on 40 of 42 tables, driven by session variables from a tenant-aware pool (§03) |
| Elevated / bypass access | Service role and admin client, with explicit grants | `service_role` for the ETL, never logged | `AuthPrismaService` with the elevated URL, only in the auth module; platform-bypass policies |
| Migrations that only go forward | Forward-only and replayable migrations | Forward-only migration, undo as a later migration | Prisma migrations plus idempotent drift-repair migrations; no down scripts |
| Safe rollout of changes | Expand/contract, additive-only, compatibility window | Verify on dev before production, rollback by stage | Tolerant readers (hash then raw, decrypt-if-present), additive changes, rollback by image tag |
| Soft delete | `deleted_at` for profiles and media | Soft flag versus delete (withdrawn flags) | `deletedAt` on 25 models; hard delete only for expiring logs and link rows |
| Constraints and indexes | Partial unique index, CHECK, GiST | Composite and supporting indexes, constraints | Composite uniques, partial unique index, hub-model constraints |
| Triggers and functions | SQL functions, triggers, RPC, `SECURITY DEFINER` | Triggers, `SECURITY DEFINER`, SQL functions and RPC | None: no triggers or stored functions; logic is in services |
| State machines | Payments, payouts, verification | Run modes and release stages | Nine-state assessment, task transition map, report and scan status |
| Audit trail | Audit logging by database triggers | Staging and audit rows | Application-written activity log, audit log (old/new values) and notifications |
| Access control for objects | IDOR, ownership checks, mass assignment | Not-found rule, service layer is not the security boundary | IDOR defence by tenant/organization scope, not-found instead of forbidden, whitelist validation |
| Rate limiting and lockout | Throttling, lockout, brute-force protection | n/a (no user logins in its glossary) | Throttler on Redis, composite login key, account lockout |
| Signed links to files | Presigned URL for S3 downloads | n/a | HMAC-signed URLs served through the API, with decryption |
| Cron / scheduled work | `@Cron` jobs, pg_cron, single scheduler rule | Weekly ETL run | `@Cron` reminders and retention, per-tenant scans |
| Webhooks | At-least-once delivery, dedupe ledger | n/a | Stripe signature check; no event-id dedupe |
| Fire-and-forget | `pg_net` trigger-to-API calls | n/a | `setImmediate` audit and notification writes |
| Upsert and idempotent runs | Idempotent migrations and keys | Upsert and conflict key, idempotent re-run | Upsert-based seed, idempotent migrations, idempotent-ish webhook updates |
| Test doubles | Hand-mocked unit tests, controller specs, disposable test DB | Stand-ins, pytest/vitest mocks, pgTAP | Jest mocks for providers, e2e on real Postgres and Redis |
| Spec-driven work | Spec before code, change logs | Plan, spec and implementation workflow | `CLAUDE.md` spec lifecycle, 58 module specs with verification notes |
| Deploy only what changed | Change detection stage | Deploy by changed paths | `dorny/paths-filter` builds per service |
| Layered code | Module, controller, service, guard, pipe, interceptor | Service layer | The same NestJS layers, plus global modules and token-based providers |
| Secrets outside the code | Secrets management, Vault (Supabase) | Secrets and settings outside the code | Env vars from HashiCorp Vault rendered at deploy time |
| Correlation and structured logs | `X-Request-ID`, structured logging | Logging levels and named loggers | Request ID in AsyncLocalStorage, JSON logs in production |

A pattern worth noticing: the "safety" ideas repeat everywhere (enforce a rule at more than one layer, move forward and don't undo, write the decision down first), while the mechanism changes with the stack: SQL triggers and functions in FreightConx and SBR, TypeScript services and a database policy driven by the connection pool in GRC V2.

## Concepts new in GRC V2

Not in the other two glossaries, and worth being able to explain separately:

- **An ORM with a driver adapter and an owned connection pool** (Prisma + `pg`), including the tenant-aware pool subclass (§03).
- **Per-request context with `AsyncLocalStorage`**, used to feed the database layer and the logs (§02).
- **Hierarchical multi-tenancy** (platform → tenant → organization → department → user) with two-level row policies and a platform bypass (§03).
- **A 12-role hierarchy** with `@Roles` levels, `@ExactRoles` lists and actor-versus-target escalation checks (§04).
- **JWT access tokens with per-request revalidation and rotating hashed refresh tokens with reuse detection** (§04).
- **TOTP two-factor authentication** with an encrypted secret and a typed challenge token (§04).
- **Application-level AES-256-GCM encryption of fields and files**, with tolerant readers and HMAC-signed download URLs (§04).
- **Input and output hardening** specific to a web UI: HTML stripping, email escaping, CSV formula neutralisation (§04).
- **Bull queues on Redis** with retries, status rows and stale-job healing, plus processors running under tenant context (§06).
- **An LLM provider layer** with structured output, a document normalizer and a usage ledger (§06).
- **OAuth 2.0 connect flow** with one-time state in Redis (§06).
- **Report generation to PDF and XLSX** through strategy-style generators (§06).
- **Workflow rules as code**: allowed-source sets, locking, gated submission, derived records, scoring and verdict rules (§05).
- **Quota enforcement from plan data** and a Stripe checkout/webhook state sync (§05, §06).
- **Container delivery with Vault**: multi-stage image, compose profiles, a migrator pre-step, a crash-loop gate and rollback by tag (§06).

Where GRC V2 is lighter than the others, so you know the gaps: no SQL triggers, functions or views; no queue for email; no distributed lock for cron; no event-id dedupe for webhooks; no CI test gate; and one environment validation point instead of a schema (FreightConx's glossary lists Zod for environment validation; GRC V2 uses class-validator for requests and `getOrThrow` for secrets).

## What moving from MongoDB (V1) to PostgreSQL (V2) means, in plain words

The repository contains no Mongo code and no data migration from V1; V1 appears only in documents. Spec 34 records what the team learned (see §06, "Lessons from V1"):

- In V1, data was stored as documents with arrays of ids inside them. In V2, the same facts are rows in join tables with foreign keys, so a wrong id cannot be saved.
- In V1, "one question per group" was a check in code, so two simultaneous requests could break it. In V2 it is a unique constraint, and the database refuses the second one.
- In V1, the organization id was passed along but never actually used in the query, so data was effectively shared. In V2, row-level security applies the organization and tenant rule inside the database for every query.
- In V1, "where did this evidence come from" had to be guessed from free-text logs. In V2, a link row stores the source answer, the mapping set and how strong the match was.
- In V1, checking if one reuse was allowed re-ran a whole search. In V2, it is one indexed lookup.
- What stayed: reuse is always a reference, never a copy, and never automatic.

In one sentence: V1 trusted application code to keep the data consistent; V2 makes the database do it.

## My backend range, across the three projects

- **Database-centred backends:** FreightConx and SBR taught me to put rules in Postgres itself (RLS, triggers, functions, constraints, views) and to ship changes safely (forward-only, expand/contract, verify before production). GRC V2 took the same instinct to a multi-tenant SaaS, where the rule is enforced by a policy fed from the connection pool.
- **API engineering in NestJS:** the same layers (modules, controllers, services, guards, pipes, interceptors) in FreightConx and GRC V2, with GRC V2 adding an ORM, a request context, and a much larger role and workflow model.
- **Data pipelines:** SBR's ETL (idempotent loads, guards, shadow mode) is the only batch-data project; GRC V2's equivalent is its job queue and scheduled scans.
- **Security:** FreightConx (RLS, IDOR, mass assignment, OTP) and GRC V2 (token design, 2FA, encryption, signed URLs, escalation fixes, an attack-style test suite) cover the full path from login to data at rest. SBR contributes the data-safety habits (guards, not-found rule, secrets handling).
- **Integrations and money:** FreightConx has Stripe Connect payments, SMS, push and real-time; GRC V2 has Stripe checkout and quota, GitHub OAuth, an LLM, SMTP and S3.
- **Delivery and process:** all three use spec- or plan-first work, change detection to build only what changed, and notes on rollout order; GRC V2 adds Vault-rendered configuration, a migrator pre-step and image-tag rollback.

If I had to summarise my range in one breath: SQL-first correctness (SBR), API plus payments and real-time (FreightConx), and multi-tenant security, workflows and delivery (GRC V2).

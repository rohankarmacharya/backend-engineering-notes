# SBR Success Backend Learning Guide

A personal guide to the backend methods, patterns and decisions behind SBR Success, written for the backend developer who built the database, ETL and service layer, to grow a backend career. It is in the same format as the FreightConx guide: plain English, how the project uses it, why, an interview answer, and what to learn next.

| | |
|---|---|
| Repository | `/home/rohankarmacharya/Documents/sbr-stats-monorepo` (read-only; nothing in it was changed) |
| Branch | `origin/main` |
| Commit | `a63750a9` (merge of PR #1241, 2026-12-10) |
| Guide written | 2026-12-14 |
| Scope | Backend only: the Supabase/Postgres database (migrations, views, stored view, functions, grants, row-level security, pgTAP), the Python ETL (`etl/`), the service layer (`frontend/src/lib/api`), testing and delivery. Pages, components and `ias/` appear only where they explain a backend decision. |
| Companion file | `inventory.md` (the raw inventory this guide was built from; it is "section 01" and is not repeated here) |

## How to use this guide

1. **Learning:** read sections 02 to 06 in order. Each begins with a walkthrough, then explains concepts in one fixed shape: *In plain English*, *How SBR Success uses it* (with file and line or migration pointers), *Why we chose it* (and the trade-off), *Interview answer*, *Related terms to learn next*.
2. **Looking something up:** use the glossary (section 07). Every term points to its section, and alternative names point to the main entry.
3. **Interview prep:** section 08 has 40 questions answered from real examples; section 09 has nine project stories and eight CV bullets with `[number]` placeholders to fill in; section 10 is a study plan with one exercise per topic; section 11 compares this guide with the FreightConx guide.
4. **Trust levels:** statements are checked against the code at the commit above. Anything marked "(inferred)" is a reason I could not find written down. Figures quoted from plans (for example "measured on the real file") are the plans' own measurements, not new ones. Items marked `[number]` or `[date]` are for you to fill in.
5. **Spelling and terms:** Australian spelling, matching the repository ("materialised", "defence"), except in code, SQL keywords and identifiers. "SBR" is a small business restructuring appointment; "ASIC" is the regulator whose files are the source; "Series 1/2" is the appointments file and "Series 4A" the register file; a "stored view" is a Postgres materialised view; a "soft flag" marks a row instead of deleting it; "the owner" is the person who approves each plan and spec gate; "the personal project" is a private copy of the database used for rehearsal; "§03" means section 03.
6. **Keep it honest:** the guide describes what the code does. It lists deliberate trade-offs ("Deliberately not used"), not a to-do list. Line numbers refer to this commit and will drift as the repository changes.
7. **Section map:** 02 ETL pipeline, 03 database and Postgres, 04 data safety, 05 service layer and testing, 06 delivery practices, 07 glossary, 08 interview cards, 09 CV stories, 10 learn next, 11 FreightConx versus SBR.

## Table of contents

- **[02 — The ETL pipeline: scraping, reading Excel, loading safely, archiving and alerting](#02--the-etl-pipeline-scraping-reading-excel-loading-safely-archiving-and-alerting)**
  - [ETL](#etl-also-called-elt-data-pipeline-ingestion-job-batch-job)
  - [Run modes: SCRAPE and PROCESS_FILE](#run-modes-scrape-and-process_file-also-called-mode-switch-work-queue-manual-ingestion)
  - [Web scraping with link patterns](#web-scraping-with-link-patterns-also-called-html-scraping-beautifulsoup-page-parsing)
  - [Downloading into memory, with a User-Agent and timeouts](#downloading-into-memory-with-a-user-agent-and-timeouts-also-called-in-memory-buffer-bytesio-http-client-etiquette)
  - [Reading Excel with pandas](#reading-excel-with-pandas-also-called-pdexcelfile-openpyxl-sheet-dataframe)
  - [Finding the header row](#finding-the-header-row-also-called-dynamic-header-detection-anchor-markers-offset-bugs)
  - [Release metadata: the Released and Data-to dates](#release-metadata-the-released-and-data-to-dates-also-called-as-of-date-effective-date-watermark-release-stamp-source)
  - [Validation models with pydantic](#validation-models-with-pydantic-also-called-parse-dont-validate-schema-validation-basemodel)
  - [Cleaning values: numbers, names, states, areas](#cleaning-values-numbers-names-states-areas-also-called-normalisation-canonicalisation-data-cleansing)
  - [Deriving the financial year and quarter](#deriving-the-financial-year-and-quarter-also-called-derived-dimension-calendar-vs-fiscal-year-period-key)
  - [Natural keys versus surrogate ids](#natural-keys-versus-surrogate-ids-also-called-business-key-primary-key-registered_liquidator_no-firm_id)
  - [De-duplication keys](#de-duplication-keys-also-called-dedupe-composite-key-last-write-wins-priority-merge)
  - [Matching names to ids with an id map and fuzzy matching](#matching-names-to-ids-with-an-id-map-and-fuzzy-matching-also-called-lookup-cache-reference-data-lookup-fuzzy-match)
  - [Stand-in rows for unknown people](#stand-in-rows-for-unknown-people-also-called-placeholder-rows-stub-records-inferred-members-unknown-member)
  - [Slug generation and collisions](#slug-generation-and-collisions-also-called-url-slug-seo-slug-slugify)
  - [Loading through the REST layer with the service-role key](#loading-through-the-rest-layer-with-the-service-role-key-also-called-postgrest-rest-api-service-role-requests)
  - [Upsert and conflict keys](#upsert-and-conflict-keys-also-called-merge-insert--on-conflict-do-update-merge-duplicates)
  - [Batching](#batching-also-called-chunking-bulk-insert-batch-size)
  - [Load order: dimensions before facts](#load-order-dimensions-before-facts-also-called-star-schema-load-referential-order-foreign-keys)
  - [Row-level tolerance: skip, count and carry on](#row-level-tolerance-skip-count-and-carry-on-also-called-graceful-degradation-partial-load-best-effort)
  - [Idempotent re-runs: the same release loaded twice](#idempotent-re-runs-the-same-release-loaded-twice-also-called-idempotency-safe-to-repeat-replay)
  - [Staging and an audit row for every file](#staging-and-an-audit-row-for-every-file-also-called-landing-table-raw-log-stg_raw_data-audit-trail)
  - [The register presence step](#the-register-presence-step-also-called-soft-deactivate-reconciliation-left-the-register-series-4a)
  - [Guard thresholds: checks in Python and a limit in SQL](#guard-thresholds-checks-in-python-and-a-limit-in-sql-also-called-sanity-check-blast-radius-limit-circuit-breaker-safety-rail)
  - [Shadow mode and the apply switch](#shadow-mode-and-the-apply-switch-also-called-dry-run-report-only-feature-flag-dark-launch)
  - [The withdrawn-appointments step](#the-withdrawn-appointments-step-also-called-soft-flag-tombstone-mark-and-sweep-release-stamping)
  - [Completeness counters: only a complete load may flag rows](#completeness-counters-only-a-complete-load-may-flag-rows-also-called-reconciliation-counts-sent-vs-saved-preconditions)
  - [Tolerating a column that is not there yet](#tolerating-a-column-that-is-not-there-yet-also-called-deploy-order-race-graceful-degradation-feature-detection)
  - [Refreshing stored views after a load](#refreshing-stored-views-after-a-load-also-called-materialised-view-refresh-refresh-materialized-view-concurrently-cache-invalidation)
  - [The release-file archive](#the-release-file-archive-also-called-raw-file-retention-immutable-copy-landing-zone-object-storage)
  - [Checksum names](#checksum-names-also-called-content-addressed-storage-hash-suffix-sha-256-idempotent-keys)
  - [The stage rule: archive only on listed environments](#the-stage-rule-archive-only-on-listed-environments-also-called-environment-gating-stage-flag-feature-toggle-by-environment)
  - [Retention: keep the newest N files](#retention-keep-the-newest-n-files-also-called-pruning-rotation-lifecycle-policy-asic_archive_keep)
  - [Settings with environment overrides](#settings-with-environment-overrides-also-called-configuration-twelve-factor-pydantic-settings-env)
  - [Tolerant parsing and safe defaults](#tolerant-parsing-and-safe-defaults-also-called-lenient-parsing-fail-safe-defaults-field_validatormodebefore)
  - [Logging: levels, named loggers and one line per outcome](#logging-levels-named-loggers-and-one-line-per-outcome-also-called-structured-logging-log-levels-logginggetlogger)
  - [Stable alert phrases](#stable-alert-phrases-also-called-log-contract-alert-markers-phrase-pin-tests-log-based-alerting)
  - [The "never raises" step](#the-never-raises-step-also-called-error-boundary-best-effort-step-fail-safe-wrapper-bulkhead)
  - [Exit codes and why a partial failure still exits 0](#exit-codes-and-why-a-partial-failure-still-exits-0-also-called-process-exit-status-ecs-task-status-success-vs-failure)
  - [Testing an ETL without a real database](#testing-an-etl-without-a-real-database-also-called-test-doubles-fake-api-stand-in-fixture-workbook-real-file-test)
- **[03 — The database side: tables, views, functions, security, counting rules, migrations and speed](#03--the-database-side-tables-views-functions-security-counting-rules-migrations-and-speed)**
  - [Tables, primary keys and foreign keys](#tables-primary-keys-and-foreign-keys-also-called-pk-fk-serial-surrogate-key-referential-integrity)
  - [Dimension and fact tables](#dimension-and-fact-tables-also-called-star-schema-dimensional-model-dim_-and-fact_)
  - [Constraints: UNIQUE, composite keys and CHECK](#constraints-unique-composite-keys-and-check-also-called-invariants-data-rules-in-the-database)
  - [Views](#views-also-called-plain-view-saved-query-virtual-table)
  - [Stored (materialised) views and `REFRESH ... CONCURRENTLY`](#stored-materialised-views-and-refresh--concurrently-also-called-materialised-view-snapshot-table-precomputed-view-v_practitioner_stats)
  - [Rebuilding views safely: `CREATE OR REPLACE`, drop and recreate, appended columns](#rebuilding-views-safely-create-or-replace-drop-and-recreate-appended-columns-also-called-schema-evolution-view-migration-expandcontract)
  - [One view as the single definition of a thing](#one-view-as-the-single-definition-of-a-thing-also-called-single-source-of-truth-canonical-view-fact_appointments_current)
  - [SQL functions and RPC](#sql-functions-and-rpc-also-called-stored-function-plpgsql-rpc-returns-table-volatility)
  - [SECURITY DEFINER with a fixed `search_path`](#security-definer-with-a-fixed-search_path-also-called-definer-rights-privileged-function-search-path-hijack)
  - [security_invoker views](#security_invoker-views-also-called-security_invoker--on-view-runs-as-caller-security_definer_view-lint)
  - [Roles: `anon`, `authenticated`, `service_role`](#roles-anon-authenticated-service_role-also-called-postgres-roles-api-roles-jwt-role-claim)
  - [Grants and least privilege](#grants-and-least-privilege-also-called-grant-revoke-default-privileges-acl)
  - [Row-level security](#row-level-security-also-called-rls-policies-using-with-check)
  - [Triggers](#triggers-also-called-beforeafter-trigger-trigger-function-row-level-guard)
  - [Counting rules in SQL: types, `DISTINCT ON`, `FILTER` and null-safe division](#counting-rules-in-sql-types-distinct-on-filter-and-null-safe-division-also-called-business-logic-in-sql-metric-definition-deduplication)
  - [The 70-day rule and date windows](#the-70-day-rule-and-date-windows-also-called-maturity-window-cut-off-date-data-lag-v_market_period_bounds)
  - [Window functions for rankings](#window-functions-for-rankings-also-called-dense_rank-over-order-by--ranking)
  - [One shared SQL rule used everywhere](#one-shared-sql-rule-used-everywhere-also-called-single-definition-shared-helper-rule-function-is_practitioner_listed)
  - [Forward-only migrations](#forward-only-migrations-also-called-never-edit-an-applied-migration-additive-changes-rollback-by-a-later-migration)
  - [Migration ordering, `IF NOT EXISTS` and re-runnable statements](#migration-ordering-if-not-exists-and-re-runnable-statements-also-called-timestamp-ordering-idempotent-ddl-transaction-per-file)
  - [Running migrations: the Makefile, the pinned CLI and the deploy workflow](#running-migrations-the-makefile-the-pinned-cli-and-the-deploy-workflow-also-called-supabase-db-push-ci-migrations-release-process)
  - [pgTAP tests for the database](#pgtap-tests-for-the-database-also-called-sql-unit-tests-plan-throws_ok-results_eq-test-in-a-transaction)
  - [Indexes](#indexes-also-called-b-tree-index-composite-index-supporting-index-foreign-key-index-index-only-scan)
  - [Reading a slow query: `EXPLAIN ANALYZE` and `AS MATERIALIZED`](#reading-a-slow-query-explain-analyze-and-as-materialized-also-called-query-plan-correlated-subquery-cte-inlining-performance-finding)
  - [Planner statistics and `ANALYZE` after adding a column](#planner-statistics-and-analyze-after-adding-a-column-also-called-table-statistics-pg_statistic-autovacuum-row-estimates)
  - [Statement and lock timeouts](#statement-and-lock-timeouts-also-called-statement_timeout-lock_timeout-query-time-limit-fail-fast)
  - [The REST layer's 1,000-row limit and what it means for SQL design](#the-rest-layers-1000-row-limit-and-what-it-means-for-sql-design-also-called-postgrest-max_rows-result-cap-pagination)
- **[04 — Data safety: guards, shadow mode, soft flags, reconciliation, one-off fixes, alerts and secrets](#04--data-safety-guards-shadow-mode-soft-flags-reconciliation-one-off-fixes-alerts-and-secrets)**
  - [Guard thresholds: the 10% register check and the 1% withdrawn check](#guard-thresholds-the-10-register-check-and-the-1-withdrawn-check-also-called-circuit-breaker-sanity-limit-blast-radius-limit-kill-switch)
  - [Choosing a limit from real data](#choosing-a-limit-from-real-data-also-called-threshold-tuning-measuring-the-margin-evidence-based-limits)
  - [Knowing what a guard does not catch](#knowing-what-a-guard-does-not-catch-also-called-residual-risk-honest-limit-known-gap)
  - [Apply versus shadow (log-only) switches](#apply-versus-shadow-log-only-switches-also-called-dry-run-report-only-mode-feature-flag-dark-launch)
  - [File integrity checks](#file-integrity-checks-also-called-input-validation-pre-flight-checks-fail-closed-checks)
  - [Completeness checks before an inferring step](#completeness-checks-before-an-inferring-step-also-called-reconciliation-counts-sent-vs-saved-preconditions)
  - [Soft flags versus deletes, and keeping history](#soft-flags-versus-deletes-and-keeping-history-also-called-soft-delete-tombstone-mark-and-sweep-reversible-change)
  - [Release stamps and "current" rows](#release-stamps-and-current-rows-also-called-last-seen-stamp-version-stamp-last_seen_release-fact_appointments_current)
  - [Reconciling our figures against the source file](#reconciling-our-figures-against-the-source-file-also-called-tie-out-data-reconciliation-clean-load-comparison)
  - [Tracing a difference of one SBR to a stale row](#tracing-a-difference-of-one-sbr-to-a-stale-row-also-called-root-cause-analysis-data-forensics-natural-key-lookup)
  - [Environment drift between dev and production](#environment-drift-between-dev-and-production-also-called-config-drift-environment-parity-works-on-dev)
  - [Read-only evidence and rehearsal before touching data](#read-only-evidence-and-rehearsal-before-touching-data-also-called-dry-run-on-a-copy-begin-read-only-scratch-database-rolled-back-transaction)
  - [Safe one-off data fixes: check first, guard, refresh, undo](#safe-one-off-data-fixes-check-first-guard-refresh-undo-also-called-data-patch-hotfix-migration-guarded-delete-idempotent-fix)
  - [Alerts that are visible without failing the run](#alerts-that-are-visible-without-failing-the-run-also-called-soft-failure-non-blocking-alert-error-budget-exit-0-alerting)
  - [Secrets and settings outside the code](#secrets-and-settings-outside-the-code-also-called-secrets-manager-environment-variables-twelve-factor-config-least-privilege-secrets)
  - [Tests that pin the safety behaviour](#tests-that-pin-the-safety-behaviour-also-called-safety-tests-phrase-pin-tests-characterisation-tests)
- **[05 — The service layer and how we test the backend](#05--the-service-layer-and-how-we-test-the-backend)**
  - [The service layer pattern](#the-service-layer-pattern-also-called-data-access-layer-api-layer-repository-business-rules-layer)
  - [The service layer is not the security boundary](#the-service-layer-is-not-the-security-boundary-also-called-client-side-data-access-public-key-row-level-security-as-the-gate)
  - [A uniform result wrapper](#a-uniform-result-wrapper-also-called-result-object-okfail-envelope-error-as-value)
  - [Calling Supabase/PostgREST: select, filters, ordering and embeds](#calling-supabasepostgrest-select-filters-ordering-and-embeds-also-called-query-builder-fromselecteq-postgrest)
  - [Calling SQL functions with `rpc`](#calling-sql-functions-with-rpc-also-called-remote-procedure-call-stored-function-call-parameterised-read)
  - [Reading a threshold from a config table](#reading-a-threshold-from-a-config-table-also-called-runtime-configuration-db_config_table-tunable-limit)
  - [In-memory filtering, sorting and paging after one read](#in-memory-filtering-sorting-and-paging-after-one-read-also-called-client-side-pagination-full-list-fetch)
  - [The API row cap and silent truncation](#the-api-row-cap-and-silent-truncation-also-called-postgrest-max_rows-result-limit-assertunderrowlimit)
  - [Paging through a capped API: `.range()` loops and explicit `.limit()`](#paging-through-a-capped-api-range-loops-and-explicit-limit-also-called-pagination-loop-keyset-vs-offset-bounded-reads)
  - ["Not found" rules](#not-found-rules-also-called-404-mapping-pgrst116-maybesingle-absent-vs-error)
  - [Slug lists for the sitemap and static pages](#slug-lists-for-the-sitemap-and-static-pages-also-called-getallslugs-generatestaticparams-sitemap-static-site-generation)
  - [Keeping one rule in one place, in SQL and in TypeScript](#keeping-one-rule-in-one-place-in-sql-and-in-typescript-also-called-single-source-of-truth-shared-helper-parity-test-dry)
  - [Admin writes: validate, guard, write, then refresh](#admin-writes-validate-guard-write-then-refresh-also-called-command-methods-mutation-write-then-refresh)
  - [Caching from the backend's point of view](#caching-from-the-backends-point-of-view-also-called-page-cache-revalidate-cache-invalidation-isr)
  - [Test-first: red, then green](#test-first-red-then-green-also-called-tdd-tests-before-code-failing-test-first)
  - [pytest with stand-ins for the database](#pytest-with-stand-ins-for-the-database-also-called-fake-api-test-double-in-memory-postgrest-monkeypatch)
  - [pgTAP database tests, from the service layer's point of view](#pgtap-database-tests-from-the-service-layers-point-of-view-also-called-sql-tests-role-switching-tests)
  - [vitest with mocks of the Supabase client](#vitest-with-mocks-of-the-supabase-client-also-called-vimock-vihoisted-call-recording-mock-chain)
  - [Migration-parity tests](#migration-parity-tests-also-called-sql-text-assertions-schema-contract-tests-drift-tests)
  - [Real-file tests that skip when the file is missing](#real-file-tests-that-skip-when-the-file-is-missing-also-called-environment-gated-tests-skipif-integration-tests-on-real-data)
  - [Tests that pin log phrases](#tests-that-pin-log-phrases-also-called-log-contract-tests-alert-phrase-pin-characterisation-of-messages)
  - [Baseline failures and comparing before and after](#baseline-failures-and-comparing-before-and-after-also-called-baseline-run-regression-check-known-failures-snapshot-diff)
- **[06 — Delivery practices: how a backend change gets from idea to production safely](#06--delivery-practices-how-a-backend-change-gets-from-idea-to-production-safely)**
  - [The plan, spec and implementation workflow with checkpoints](#the-plan-spec-and-implementation-workflow-with-checkpoints-also-called-gated-delivery-design-review-stage-gates-phase-approval)
  - [Hard constraints, decision tables and tagged evidence](#hard-constraints-decision-tables-and-tagged-evidence-also-called-adr-decision-record-evidence-tags-open-questions)
  - [Read-only investigation before any change](#read-only-investigation-before-any-change-also-called-evidence-gathering-discovery-measure-first-no-write-investigation)
  - [Tests listed in full before any code, and an ordered task list](#tests-listed-in-full-before-any-code-and-an-ordered-task-list-also-called-test-plan-first-definition-of-ready-incremental-checkpoints)
  - [The branch and promotion flow: feature branch, base branch, dev, main](#the-branch-and-promotion-flow-feature-branch-base-branch-dev-main-also-called-git-flow-promotion-pipeline-environment-branches-merge-to-deploy)
  - [Deploy by what changed, with the migration job independent](#deploy-by-what-changed-with-the-migration-job-independent-also-called-path-filtered-ci-monorepo-deploys-independent-jobs)
  - [Migrations and deploy-ordering races](#migrations-and-deploy-ordering-races-also-called-code-before-schema-expandcontract-backward-compatible-deploys-two-merge-release)
  - [Migrations through the Makefile and the pinned CLI](#migrations-through-the-makefile-and-the-pinned-cli-also-called-tool-version-pinning-reproducible-tooling-supabase-db-push)
  - [The pre-push check, and when an unapplied migration may be edited](#the-pre-push-check-and-when-an-unapplied-migration-may-be-edited-also-called-constraint-n-migration-hygiene-applied-state-check)
  - [Rehearsing migrations on a personal copy before dev](#rehearsing-migrations-on-a-personal-copy-before-dev-also-called-staging-rehearsal-shadow-database-dry-run-on-a-copy)
  - [Verifying on dev before production](#verifying-on-dev-before-production-also-called-environment-promotion-soak-on-dev-canary-environment)
  - [Working without production access](#working-without-production-access-also-called-observability-driven-verification-black-box-checks-verification-through-public-signals)
  - [Rollback planned by stage](#rollback-planned-by-stage-also-called-rollback-plan-undo-path-forward-fix-revert-strategy)
  - [Handling secrets in logs: prevent, detect, rotate](#handling-secrets-in-logs-prevent-detect-rotate-also-called-secret-hygiene-log-scrubbing-canary-secrets-credential-rotation)
  - [Explaining a data change to a client in plain numbers](#explaining-a-data-change-to-a-client-in-plain-numbers-also-called-stakeholder-communication-change-note-plain-language-impact)
- **[07 — Glossary](#07--glossary)**
- **[08 — Interview cards: 40 questions answered from SBR Success](#08--interview-cards-40-questions-answered-from-sbr-success)**
- **[09 — CV stories and bullets](#09--cv-stories-and-bullets)**
- **[10 — Learn next: what I used most, what to study, and one small exercise each](#10--learn-next-what-i-used-most-what-to-study-and-one-small-exercise-each)**
- **[11 — FreightConx and SBR Success side by side](#11--freightconx-and-sbr-success-side-by-side)**

---

# 02 — The ETL pipeline: scraping, reading Excel, loading safely, archiving and alerting

Source: `/home/rohankarmacharya/Documents/sbr-stats-monorepo`, `origin/main`, commit `a63750a9` (merge of PR #1241, 2026-12-10), read read-only through a copy outside the repo. Paths are repo-relative; `file:N` = line checked at that commit. "Migration" names are shortened to timestamp + name and live in `supabase/migrations/`. Backend only: the website and the infrastructure appear only where they explain an ETL decision.
Remember the shape of this project: the ETL is a small Python program that runs once a week, reads two public Excel files from the regulator (ASIC), and writes them into Supabase. Everything the website shows is built from what this program loads, so it is written to be safe to repeat and slow to do damage.

---

## Part 1 — One weekly run, start to finish

The run is `python ingest_asic.py` inside a container. A weekly rule in AWS EventBridge starts the container with `MODE=SCRAPE` (`ias/lib/constructs/etl.ts:262-284`; the schedule values are in `ias/lib/config/config.ts:152,214`). Line numbers below are in `etl/` unless stated.

1. **Start and settings** (`ingest_asic.py:21-62`). Python imports `config/settings.py`, which builds one `Settings` object from environment variables (and a local `.env` file). Bad tuning values are replaced by safe defaults, with one warning each. Then `validate_environment` checks the two things the run cannot live without: the Supabase URL and the service-role key. Missing either is the one start-up failure that stops the run.
2. **Scrape** (`core/asic_scraper.py:20-46`). It downloads ASIC's insolvency statistics web page, parses the HTML, and picks out two links by the wording of the link text: "Series 1 and 2 ... Excel" and "Series 4A ... Excel". No links means one warning and a clean, empty finish.
3. **Series 4A first: the register of liquidators** (`ingest_asic.py:164-187`). It downloads the file into memory, reads the Released and Data-to dates from the first sheet, archives the untouched file (production only), writes one audit row into `stg_raw_data`, then runs `RegistryTransformer.run`.
4. **Registry load** (`pipelines/asic_registry.py:146-309`). Each sheet is found by hunting for its header row; each row is cleaned and validated; firms are upserted (keeping existing slugs and refusing a slug already owned by another firm); practitioners are upserted on their register number.
5. **Register presence** (`asic_registry.py:313-314`, `pipelines/register_presence.py:126-142`). The file's register numbers go to the database function `set_register_presence`. By default it only reports ("shadow"). It never raises; a refused or failed step is one ERROR line and nothing changes.
6. **Series 1/2 second: the appointments** (`ingest_asic.py:189-212`). Same download, dates, archive and audit row, then `AppointmentTransformer.run`.
7. **Appointments load** (`pipelines/asic_appointments.py:21-336`). Rows are validated and collected; organisations are merged by priority; names are matched to practitioners (unknown names get a deterministic "UNREG-" stand-in); dimension tables (organisation, industry, practitioner stubs, period, appointment type) are upserted in batches of 500; the fact rows are then upserted in batches of 500 on the table's unique key.
8. **Withdrawn-appointments check** (`pipelines/withdrawn_appointments.py`). Before the load it decides whether this release's rows may be stamped with the release date. After the load, if every row was sent, it calls `mark_withdrawn_appointments` once. The result is exactly one INFO summary line or one ERROR line starting `APPOINTMENTS WITHDRAWN ALERT:`.
9. **Refresh the stored view** (`ingest_asic.py:214-225`, `core/supabase_service.py:232-244`). One call to `refresh_practitioner_stats` rebuilds the pre-computed practitioner table the website reads. A failure is logged as an ERROR and the run still ends normally.
10. **Finish** (`ingest_asic.py:264-281`). Exit code 0 when everything ran, including when some steps refused or failed softly. Exit code 1 only when something unexpected escaped (or start-up checks failed). A separate Lambda reads the log lines and tells Slack (`ias/lambda/notifier/index.js`).

**Why the order matters.** Series 4A runs first so practitioners exist before the appointments are matched to them. Dimensions load before facts because a fact row needs the ids the dimension upserts hand back. The stored view is refreshed last because it summarises everything loaded before it.
**What a failure does to the next step.** If a dimension upsert fails, its ids are missing, the facts that needed them are counted as "dropped", the load is marked incomplete, and the withdrawn step refuses to mark anything withdrawn. A half-failed load can never be mistaken for ASIC removing rows.

---

## Part 2 — Concepts

### ETL (also called: ELT, data pipeline, ingestion job, batch job)
- In plain English: ETL means Extract, Transform, Load. You pull data out of a source you do not control (extract), reshape and clean it so your database can accept it (transform), and put it into your own tables (load). Ours is a batch job: it runs, finishes and exits, rather than staying up all day.
- How SBR Success uses it: Extract is the scraper and the Excel reader (`core/asic_scraper.py`, `pipelines/asic_registry.py:37-127`). Transform is the cleaning, validation, matching and period derivation inside the two `run` methods (`asic_registry.py:146`, `asic_appointments.py:21`). Load is `SupabaseService.upsert_batch` (`core/supabase_service.py:41-64`) plus two database functions that do the safety-critical writes. `ingest_asic.py` is the conductor.
- Why we chose it: ASIC publishes two spreadsheets and nothing else (no API), so a scheduled job that reads them is the whole integration. Transform happens in Python before loading (classic ETL) instead of loading raw and transforming in SQL (ELT); the raw sheet is not kept in tables, only archived as a file. Trade-off: the cleaning rules live in Python, away from the SQL views that later use the data. The alternative, ELT with a raw table and SQL transformations, would keep all rules in one language but store much more raw data.
- Interview answer: "Our ETL is a weekly Python job. It scrapes two Excel files from the regulator, validates and cleans them with pydantic and pandas, and upserts them into Postgres through Supabase's REST layer, then refreshes one pre-computed view. It is built to be safe to re-run: every write is an upsert on a natural key, and the risky steps have guards."
- Related terms to learn next: ELT, Batch vs streaming, Orchestrator (Airflow), Data lineage.

### Run modes: SCRAPE and PROCESS_FILE (also called: mode switch, work queue, manual ingestion)
- In plain English: One program, two ways to get its input. In SCRAPE mode it goes to the ASIC website. In PROCESS_FILE mode it reads a queue: files someone uploaded by hand, waiting in a table, one at a time, oldest first.
- How SBR Success uses it: `MODE` defaults to `SCRAPE` (`config/settings.py:39`). In PROCESS_FILE the loop asks `stg_raw_data` for the oldest row with `processed=false` and `ingestion_mode=PROCESS_FILE` (`core/supabase_service.py:88-101`), downloads the file from the `raw-requests` storage bucket, runs the registry or appointments transformer chosen by `series_name` (an unknown name runs both), then marks the row processed (`ingest_asic.py:68-153`). A missing source path is marked processed so the loop cannot spin forever; a failed download breaks the loop instead of hammering the service (`ingest_asic.py:85-97`). The weekly schedule always sets `MODE=SCRAPE`. The manual queue does not archive files (the archive call exists only in the SCRAPE branch, `ingest_asic.py:175,200`).
- Why we chose it: the same transformers serve both modes, so manual uploads get exactly the same cleaning and safety rules as scraped files. Trade-off: two input paths to maintain, and the manual path skips the archive and the audit-row insert (the row already exists). An unrecognised `MODE` logs "Unknown MODE" and does nothing (`ingest_asic.py:229-231`).
- Interview answer: "One entry point, two input modes. Scrape pulls from the regulator's site on a schedule; process-file drains a queue table that admins upload to. Both feed the same transformers, so the cleaning and the safety checks are identical."
- Related terms to learn next: Work queue / job queue, Polling, Dead-letter queue, Feature flag.

### Web scraping with link patterns (also called: HTML scraping, BeautifulSoup, page parsing)
- In plain English: Scraping is reading a web page as data. We cannot ask ASIC for "the newest file", so we download the statistics page, look at every link, and keep the ones whose visible text matches a pattern. The file's address changes each release; the wording of the link does not.
- How SBR Success uses it: `AsicScraper.get_latest_excel_links` fetches the page with `requests` (timeout 30 seconds), parses it with BeautifulSoup and the `lxml` parser, and tests every `<a href>` against two case-insensitive regular expressions: `Series 1 and 2.*Excel` and `Series 4A.*Excel` (`core/asic_scraper.py:20-46`). A relative link is turned into a full address by adding ASIC's download host (`asic_scraper.py:39-40`). Any failure is logged with its traceback and returns an empty dictionary, which the main loop treats as "nothing to do" (`ingest_asic.py:157-160`).
- Why we chose it: there is no API, so matching on link text is the most stable handle on a page ASIC can redesign. Trade-off: if ASIC rewords a link, the match silently finds nothing and the week's run is a no-op (it logs "No download links found"). The alternative, a fixed URL, would break on every release.
- Interview answer: "ASIC has no API, so we scrape its statistics page with BeautifulSoup and select the two Excel links by regular expression on the link text, which is more stable than a fixed URL. If nothing matches, the job logs a warning and finishes cleanly rather than failing."
- Related terms to learn next: robots.txt and polite scraping, CSS selectors, Headless browser, Regular expressions.

### Downloading into memory, with a User-Agent and timeouts (also called: in-memory buffer, BytesIO, HTTP client etiquette)
- In plain English: Instead of saving the Excel file to disk, we keep its bytes in memory and hand that to the reader. The request says who we are (a User-Agent header) and gives up after a fixed time so a stuck download cannot hang the job.
- How SBR Success uses it: `download_to_memory` returns a `BytesIO` of the response body, with a 60-second timeout, and `None` on failure (`core/asic_scraper.py:48-57`). The same `headers` (a User-Agent naming the project and a contact address, not copied here) are sent on every ASIC request (`asic_scraper.py:14-18`). The main loop skips a file whose download returned `None` (`ingest_asic.py:169,194`). Because the bytes are in memory, the archive step can upload the identical bytes with `file_buffer.getvalue()` and the transformer can read the same buffer (`ingest_asic.py:175`).
- Why we chose it: no temp files to clean up on a container with a throwaway disk; the same bytes are used for archive and load. Trade-off: the whole file sits in memory (fine for two spreadsheets); no retry if a download fails (the next weekly run tries again).
- Interview answer: "We download straight into a BytesIO, identify ourselves with a User-Agent, and set timeouts on every request so a stalled connection can't hang the job. Keeping the bytes in memory means the archive and the parser both see exactly the same file."
- Related terms to learn next: Timeouts vs retries, Exponential backoff, Streaming downloads, Idempotent requests.

### Reading Excel with pandas (also called: `pd.ExcelFile`, openpyxl, sheet, DataFrame)
- In plain English: An Excel workbook is several sheets of cells, not a clean table. pandas can open the workbook once and read each sheet into a DataFrame (a table in memory) that we can loop over and clean.
- How SBR Success uses it: `BaseAsicTransformer.__init__` opens the workbook once with `pd.ExcelFile(buffer)` and keeps the handle (`pipelines/asic_registry.py:40-42`); every later read reuses it. The registry reads each sheet except `contents`, `summary` and `notes` (`asic_registry.py:152-154`). The appointments reader chooses its sheet by a fallback chain: a sheet named like "Data set", else the first sheet with the expected header words, else the second sheet, else the first (`pipelines/asic_appointments.py:24-38`). Column names are stripped of spaces (`asic_registry.py:163`, `asic_appointments.py:48`) and values are read by trying several known column spellings (`get_val`, `asic_appointments.py:60-63`).
- Why we chose it: the files are made by people in Excel, with changing layouts. Trying alternatives (sheet names, column spellings) keeps the loader working through small formatting changes. Trade-off: tolerance can hide a real change in the file. That is why the later steps add strict checks (required sheet and columns for the withdrawn step, `config/settings.py:128-132`), which refuse rather than guess.
- Interview answer: "We open the workbook once with pandas' ExcelFile and read the sheets we need. Because ASIC's layout drifts, the reader tries a chain of sheet names and column spellings, and the steps that can change data have their own strict checks on the file's shape."
- Related terms to learn next: DataFrame, openpyxl vs xlrd, Schema drift, CSV vs Excel.

### Finding the header row (also called: dynamic header detection, anchor markers, offset bugs)
- In plain English: The real column titles are not always on row 1; ASIC puts titles and notes above them, and the number of lines above can change. So we scan the top of the sheet for a row that contains the words we expect, and treat that row as the header.
- How SBR Success uses it: `find_header_row` reads the first 50 rows with no header, lower-cases every cell, and returns the first row in which every marker word appears in some cell (`pipelines/asic_registry.py:44-51`). The registry looks for `["Name", "liquidator"]` (`asic_registry.py:156`); the appointments sheet looks for `["ACN", "Organisation"]` (`asic_appointments.py:42`). If none is found, the registry skips the sheet (and records a bad header if it is one of the nine expected table sheets, `asic_registry.py:157-160`), and the appointments load stops with one error line (`asic_appointments.py:43-45`).
- Why we chose it: a hard-coded "skip 4 rows" breaks when ASIC adds a line. The docstring names the point: it "prevents fragile offset bugs" (`asic_registry.py:45`). Trade-off: each pass reads the top of the sheet again (cheap), and a sheet where the markers do not appear is simply ignored.
- Interview answer: "Instead of hard-coding where the header starts, we scan the first 50 rows for the one that contains our marker words. It survives extra title lines or notes above the table, and if the markers are missing we fail loudly for that sheet rather than load shifted columns."
- Related terms to learn next: Schema drift, Defensive parsing, Fixture files, Magic numbers.

### Release metadata: the Released and Data-to dates (also called: as-of date, effective date, watermark, release stamp source)
- In plain English: Every ASIC file says when it was released and what period its data runs to. Those two dates are how the system knows which file is newer, how fresh the figures are, and what the archive file should be called. They are read from the text at the top of the first sheet.
- How SBR Success uses it: `extract_metadata` joins the non-empty cells of each of the first 50 rows into a line of text, then uses regular expressions: `Released[:\s]+...` and `(?:Data to|Data recorded to|Information as at)[:\s]+...` (`pipelines/asic_registry.py:81-127`). The date text is parsed with pandas and stored as `yyyy-mm-dd`. The first match for each wins. An unreadable date is a warning and `None`, never a crash. For Series 4A, when no "data to" exists, `RegistryTransformer.extract_metadata` falls back to the "updated to" date on the Contents sheet, but only if there is exactly one distinct date and it is not in the future (`asic_registry.py:132-144`). The values go into `stg_raw_data` (`released_date`, `data_to_date`: `core/supabase_service.py:66-86`) and the archive file name. The database later reads the Series_1_2 `data_to_date` to set the 70-day cut-off for "resolved" figures (`mig/20260304045525_fix_market_stats_with_cutoff.sql:12-14`).
- Why we chose it: the dates are inside the file, so no outside calendar can drift from the file's truth. Trade-off: label wording is matched with regular expressions, so a new label ("Information as at") has to be added to the pattern. Only one plausible date is stored for the register because later steps compare it with the newest recorded one, and "a bad date must never be written" (`asic_registry.py:135-136`).
- Interview answer: "Each file carries its own release and data-to dates in the first sheet. We extract them with tolerant regular expressions, store them with the raw log row, use them to name the archive file, and use them in checks like 'this release is not older than what we've already loaded'."
- Related terms to learn next: Watermark / high-water mark, Time zones in pipelines, Data freshness, Slowly changing dimensions.

### Validation models with pydantic (also called: parse, don't validate; schema validation; BaseModel)
- In plain English: A pydantic model is a Python class that describes what a clean row must look like. You hand it messy values; it converts what it can, rejects what it cannot, and runs your own cleaning functions on named fields.
- How SBR Success uses it: `PractitionerModel` cleans `registered_liquidator_no` and `official_liquidator_no` to digits only, dropping a trailing ".0" that Excel adds to numbers (`models/schemas.py:24-42`). `OrganisationModel` upper-cases names and pads an ACN with leading zeros to nine digits (`schemas.py:44-64`). The loaders build a model per row inside a `try`; a row that fails is logged as `Skipping invalid row in <sheet>` and the loop carries on (`asic_registry.py:213-239`). The models for state, industry, period, appointment type and appointment are defined in the file but the appointments loader only constructs `OrganisationModel` (`asic_appointments.py:97`).
- Why we chose it: one place states the cleaning rules per field, and one bad row cannot stop the file. Trade-off: skipping a bad row loses it silently except for a log line (the notifier lists "Skipping invalid row" lines as minor failures, `ias/lambda/notifier/index.js:193`).
- Interview answer: "We validate each row with pydantic models that also normalise the fields: digits-only register numbers, zero-padded ACNs, upper-case names. A row that fails is logged and skipped; the file as a whole still loads."
- Related terms to learn next: Pydantic validators, Data contracts, Dead-letter handling, Type coercion.

### Cleaning values: numbers, names, states, areas (also called: normalisation, canonicalisation, data cleansing)
- In plain English: Real-world data spells the same thing many ways. Cleaning means turning every spelling into one agreed form so that "NSW", "New South Wales" and "nsw " all become the same value, and "340113.0" becomes "340113".
- How SBR Success uses it: `clean_decimal` strips a ".0" and blanks (`pipelines/asic_registry.py:169-172`). Practitioner and organisation names are upper-cased; the firm name from the "Firm" column is stripped and upper-cased (`asic_registry.py:226`). An appointee's name has bracketed text removed with `re.sub(r'\s*\([^)]*\)', '', ...)` and is upper-cased before matching (`asic_appointments.py:130`). `normalize_state` maps names and abbreviations to the codes `NSW, VIC, QLD, WA, SA, TAS, ACT, NT, O/S`: exact match first, then a "contains" match trying longer names first so "NEW SOUTH WALES" is tried before "WA" (`asic_registry.py:53-79`). The practitioner's area is the last comma-separated part of the address minus the state and postcode (`asic_registry.py:193-209`).
- Why we chose it: the website groups and filters by these values, and the unique keys in the database compare them exactly. Trade-off: the "contains" state match is forgiving, so an odd text could land on the wrong state; it returns `None` when nothing matches.
- Interview answer: "We normalise at the edge: numbers lose their .0, names are upper-cased with brackets stripped, states map to a fixed code list. That way joins and unique keys downstream compare like with like."
- Related terms to learn next: Canonical form, Unicode normalisation, Fuzzy matching, Data quality checks.

### Deriving the financial year and quarter (also called: derived dimension, calendar vs fiscal year, period key)
- In plain English: Australian reporting years run 1 July to 30 June, so a date has to be turned into a financial year label (like "2025-26") and a quarter (July to September is Q1). We compute that once while loading and store it in a small period table.
- How SBR Success uses it: for each appointment date, `fy` is `year-(year+1)` for July and later months, otherwise `(year-1)-year`; the quarter is `((month + 5) % 12) // 3 + 1` (`pipelines/asic_appointments.py:159-163`). The distinct (year, month, month name, quarter) tuples are upserted into `dim_period` on `financial_year,month_no` (`asic_appointments.py:265-269`), and each fact row stores the `period_id`.
- Why we chose it: queries and charts can group by financial year or quarter with a plain join, no date arithmetic in every query. Trade-off: the rule is in Python, so a change of reporting calendar means a change here plus a reload.
- Interview answer: "We compute the Australian financial year and quarter during load and store them in a period dimension, so reports group by a column instead of recomputing dates. The quarter formula shifts the month by five so July becomes Q1."
- Related terms to learn next: Date dimension, Fiscal calendar, Modulo arithmetic, Star schema.

### Natural keys versus surrogate ids (also called: business key, primary key, `registered_liquidator_no`, `firm_id`)
- In plain English: A natural key is an identifier that already exists in the real world, like a company number. A surrogate id is a number the database invents for its own use. Load code needs both: natural keys to recognise "this is the same thing as last week", surrogate ids to link tables together.
- How SBR Success uses it: each table has a unique natural key the loader upserts on: `dim_practitioner.registered_liquidator_no`, `dim_firm.firm_name` (and `slug`), `dim_organisation.acn_no`, `dim_appointment_type.type_name`, `dim_period (financial_year, month_no)` and `dim_industry (division, subdivision, group)` (`mig/20250101000000_schema.sql:28,33-34,53,72,82,91`). Facts use the composite constraint `unique_appointment_key` over six columns (`schema.sql:135`). The tables also have generated ids (`practitioner_id`, `organisation_id` and so on); the upsert response returns them and the loader keeps them in dictionaries for the fact load (`asic_appointments.py:213-275`).
- Why we chose it: the source has no ids of its own for most things, only natural values, so the natural key is what tells a repeat from a new row. Trade-off: natural keys can change at the source (a renamed firm becomes a new firm; a practitioner's number changes), which is why the presence step logs a "same-name warning" instead of guessing (`register_presence.py:119-123`).
- Interview answer: "We upsert on the natural key from the source, like the ACN or the register number, because that is what identifies the same entity across weekly files. The database's own surrogate ids are fetched back and used to link fact rows to dimensions."
- Related terms to learn next: Surrogate vs natural key, Composite key, Slowly changing dimensions, Referential integrity.

### De-duplication keys (also called: dedupe, composite key, last write wins, priority merge)
- In plain English: The same entity can appear more than once in a file, and the database will not accept two rows with the same key in one request. Deduplication means choosing, before loading, exactly one row per key, and choosing the rule for which row wins.
- How SBR Success uses it: four different rules. (1) Registry practitioners: the first row for a register number wins (`seen_numbers`, `pipelines/asic_registry.py:283-306`). (2) Firms: the first name seen wins, existing firms keep their stored slug (`asic_registry.py:255-270`). (3) Organisations: all rows for one ACN merge into one record, and a row of higher "priority" (exactly `Restructuring` = 2, other restructuring types = 1, everything else = 0) overwrites the non-empty fields of the earlier one when its priority is equal or higher (`pipelines/asic_appointments.py:82-123`). (4) Facts: a dictionary keyed by `(organisation, practitioner, industry, type, period, date)`, the same six columns as the table's unique key, so a repeated line collapses to one payload row (`asic_appointments.py:278-323`; test `TC-R220`, `etl/tests/test_withdrawn_appointments.py:539`).
- Why we chose it: the key in the code mirrors the key in the table, so the loader never sends two rows that would conflict (PostgreSQL refuses to update the same row twice in one statement; inferred as the reason for the dictionary). Trade-off: "first wins" and "highest priority wins" are business rules baked into code; a different rule needs a code change. The priority merge exists so an organisation's details come from its small-business-restructuring (SBR) row when it has one.
- Interview answer: "We deduplicate in memory with the same composite key the table enforces, so a batch never contains two rows for one key. Which row wins is explicit: first-seen for firms and practitioners, and a priority rank for organisations so the restructuring record's details prevail."
- Related terms to learn next: Composite key, Idempotency, Window functions (ROW_NUMBER), Survivorship rules (master data).

### Matching names to ids with an id map and fuzzy matching (also called: lookup cache, reference data lookup, fuzzy match)
- In plain English: The appointments file names the liquidator as text; the database stores a practitioner id. To link them, the loader first loads a dictionary of "name to id" into memory, then looks up each appointee. When the exact name is not found, it tries a looser "one name contains the other" match.
- How SBR Success uses it: `fetch_id_map("dim_practitioner", ["name"], "practitioner_id")` reads the table once, ordered by id so duplicates resolve repeatably, and builds the dictionary (`core/supabase_service.py:210-230`; used at `asic_appointments.py:57`). An appointee is looked up by cleaned name, then as `UNREG-<name>`; failing that the loader scans the keys in alphabetical order and takes the first where one string contains the other (`asic_appointments.py:125-140`). The registry load uses the same helper for firms by name and by slug (`asic_registry.py:278-294`).
- Why we chose it: one read up front instead of a database query per row (the appointments file has tens of thousands of rows). The loose match tolerates ASIC writing the same person slightly differently. Trade-off: a substring match can pick the wrong person when one name sits inside another, and alphabetical-first decides ties.
- Interview answer: "We cache the practitioner name-to-id map in memory once and match each appointee against it, exact first, then a contained-name fuzzy match. It avoids a query per row, at the cost of a deliberately loose match rule."
- Related terms to learn next: Hash join vs nested loop, Fuzzy string matching (Levenshtein), Entity resolution, Caching.

### Stand-in rows for unknown people (also called: placeholder rows, stub records, inferred members, unknown member)
- In plain English: If an appointment names a person we do not have in the register, we cannot just drop it: the appointment is real. So we create a placeholder practitioner for that name, hidden from the public directory, and link the appointment to it. The placeholder gets the same identifier every time the same name appears.
- How SBR Success uses it: names without a match are collected, and for each the loader builds a stub: `registered_liquidator_no = "UNREG-" + an 8-digit number from an MD5 hash of the name`, `slug = slugify(name + "-" + that number)`, `firm_id = None`, `is_active_in_marketplace = False`, then upserts them on the register number (`pipelines/asic_appointments.py:234-263`). The returned ids are added to the cache so the fact load can use them (`asic_appointments.py:259-261,283-287`). The database leaves stand-ins alone: `set_register_presence` "skips UNREG- stand-ins" (`mig/20261124144825_register_presence.sql:10-13`).
- Why we chose it: counts of appointments (and market figures) stay complete, and a deterministic number means a re-run finds the same stub instead of making a new one. Trade-off: eight digits of hash could in theory collide for two names (inferred, accepted); a stub is a real row in `dim_practitioner` that the rest of the system must know to ignore (`UNREG-` prefix, hidden flag).
- Interview answer: "When an appointment names someone not on our register, we create a hidden, deterministic stand-in practitioner so we don't lose the appointment. The id is a hash of the name, so the same name gets the same stub every run, and the register-presence logic knows to leave stand-ins alone."
- Related terms to learn next: Unknown member (Kimball), Deterministic IDs, Hashing (MD5 vs SHA-256), Orphan rows.

### Slug generation and collisions (also called: URL slug, SEO slug, `slugify`)
- In plain English: A slug is the readable part of a web address, like `john-doe-and-partners`. It is made from a name by lower-casing, replacing "&" with "and", removing odd characters and joining words with hyphens. Slugs are public, so they must be unique and, once published, must not change.
- How SBR Success uses it: `slugify` is nine lines in `core/slug_service.py:3-19`. Practitioner slugs are `slugify(name + "-" + register number)`, unique because the number is unique (`asic_registry.py:298`). Firm slugs need care: the loader reads every stored firm's name and slug (paged 1,000 at a time, because one read is capped at 1,000 rows: `asic_registry.py:16-35`), re-sends existing firms with their stored slug, and for a new firm whose slug is already owned by another name it does not insert it, logging `Firm '<name>' skipped: slug ... belongs to ...` (`asic_registry.py:253-272`). If the stored firms cannot be read at all, the whole firm upsert is skipped, because sending firms without their stored slugs "could rewrite public URLs" (`asic_registry.py:246-248`). The practitioners of a skipped firm link to the slug owner through a slug lookup (`asic_registry.py:292-294`).
- Why we chose it: web addresses are part of the product (links, search engines); a weekly load must never change one. Trade-off: two real firms whose names slugify the same end up sharing one record on the site; the second is skipped rather than renamed. Tests enforce the rule against a stand-in that rejects duplicate names and slugs (`etl/tests/test_registry_firm_slugs.py:3-5,60-80`).
- Interview answer: "Slugs are public URLs, so the loader treats them as immutable: existing firms are sent back with their stored slug, and a new name that would collide with an existing slug is skipped and logged instead of overwriting or renaming. Practitioner slugs include the register number, so they can't collide."
- Related terms to learn next: Canonical URLs and redirects, Unique constraints, Transliteration, Immutable identifiers.

### Loading through the REST layer with the service-role key (also called: PostgREST, REST API, service role, `requests`)
- In plain English: The ETL does not open a direct database connection. It calls Supabase's REST interface (PostgREST) over HTTPS, sending a special key that has full access (the "service role"), the same way a website would, but with higher power.
- How SBR Success uses it: `SupabaseService` builds headers from the key (`apikey` and a Bearer token) and talks to `/rest/v1/<table>` for reads and writes, `/rest/v1/rpc/<function>` for database functions, and `/storage/v1/...` for files (`core/supabase_service.py:29-64,136-208,232-308`). The key comes from the environment (`config/settings.py:35`) and is never logged; storage helpers deliberately log only the bucket and HTTP status, never the URL, path or response text (`supabase_service.py:150-152`). Each database function the ETL may call (`set_register_presence`, `mark_withdrawn_appointments`) is granted to `service_role` only (`mig/20261124144825_register_presence.sql:126-128`, `mig/20261201070240_withdrawn_appointments.sql:102-104`).
- Why we chose it: the same managed layer the website uses, no database driver or connection pooling to configure in the container, and the key never has to be a database password. Trade-off: every call is its own transaction, so a run is not one atomic unit (see Part 3); and `requests` code builds URLs by hand. `psycopg2` and `sqlalchemy` are in `requirements.txt`, and the offline business-type checker uses a database cursor (`etl/utils/validate_business_types.py`), but the weekly pipeline does not.
- Interview answer: "The ETL writes through Supabase's REST layer with the service-role key, calling tables and database functions over HTTPS. It keeps the container simple, and the sensitive writes are database functions that only the service role may execute."
- Related terms to learn next: PostgREST, Row-level security bypass, Least privilege, Connection pooling.

### Upsert and conflict keys (also called: merge, `INSERT ... ON CONFLICT DO UPDATE`, merge-duplicates)
- In plain English: An upsert is "insert this row, or update it if one with the same key already exists". The "conflict key" says which columns decide "already exists". It is what makes loading the same file twice harmless.
- How SBR Success uses it: `upsert_batch(table, rows, on_conflict)` posts the rows to `/rest/v1/<table>?on_conflict=<columns>` with the header `Prefer: resolution=merge-duplicates,return=representation` (`core/supabase_service.py:41-64`). So existing rows are updated and the saved rows come back, including generated ids. Conflict keys used: `acn_no`; `industry_division,industry_subdivision,industry_group`; `registered_liquidator_no`; `financial_year,month_no`; `type_name`; `firm_name`; and the six-column fact key `organisation_id,practitioner_id,industry_id,type_id,period_id,appointment_date` (`asic_appointments.py:225,231,258,268,274,329-330`; `asic_registry.py:271,308`). Only the columns sent are updated: the loader never sends `is_active_in_marketplace` for real practitioners or `is_on_asic_register`, so an admin's visibility choice and the presence flag are not overwritten by a weekly load (inferred from the payload shape; the migration states the presence flag is "only" written by `set_register_presence`: `mig/20261124144825_register_presence.sql:4-5`).
- Why we chose it: simple, repeatable and fast; each run can be the full latest file, with no need to work out what changed. Trade-off: an upsert never deletes. A row that ASIC removes stays in our table, which is why the withdrawn step exists. `upsert_batch` returns `[]` on failure after logging, so callers must handle "no ids came back".
- Interview answer: "Every load is an upsert on a natural key via PostgREST's merge-duplicates, so the full latest file can be loaded every week and rows are inserted or refreshed, never duplicated. The catch is that upserts don't delete, so removals are handled by a separate, guarded step."
- Related terms to learn next: `ON CONFLICT`, Idempotency, Merge statements, Change data capture.

### Batching (also called: chunking, bulk insert, batch size)
- In plain English: Sending 70,000 rows in one request would be slow and could time out; sending them one at a time would be far slower. Batching sends them in groups.
- How SBR Success uses it: every dimension and fact upsert walks the list in slices of 500, `for i in range(0, len(x), 500): upsert_batch(table, x[i:i+500], ...)` (`pipelines/asic_appointments.py:224,230,267,273,328`). The settings file also declares `db_batch_size = 500` (`config/settings.py:38`), the same number. After each fact batch the loader records how many rows were sent and how many came back saved (`LoadCompleteness.note_fact_batch`, `asic_appointments.py:329-331`).
- Why we chose it: a middle size keeps each HTTP request modest and limits the damage of one failed request to 500 rows. Trade-off: batches are separate requests with no shared transaction, so a failure can leave an earlier batch saved. That is why the completeness counters exist.
- Interview answer: "We upsert in batches of 500. It keeps requests small and a failed batch contained; and because batches aren't one transaction, we count rows sent versus saved so the next safety step knows whether the load was complete."
- Related terms to learn next: Bulk loading, Transactions, Back-pressure, Payload limits.

### Load order: dimensions before facts (also called: star schema load, referential order, foreign keys)
- In plain English: Fact rows (an appointment) point at dimension rows (an organisation, an industry, a period, a type, a practitioner). So the things being pointed at must exist first, and their ids must be known.
- How SBR Success uses it: the appointments run upserts organisations, industries, stand-in practitioners, periods and appointment types, builds `org_id_map`, `ind_id_map`, `per_id_map`, `type_id_map` from the responses, and only then builds the fact rows from those ids (`pipelines/asic_appointments.py:212-331`). A fact row missing any id is not sent and is counted (`asic_appointments.py:289-311`). Likewise Series 4A (firms and practitioners) runs before Series 1/2 so practitioners exist for matching (`ingest_asic.py:164-212`).
- Why we chose it: it matches the schema's foreign keys and means a missing parent is noticed before the child is written. Trade-off: it is a fixed sequence; if a dimension upsert fails, dependent facts are dropped for the run (and logged for restructuring rows), not retried.
- Interview answer: "It's a star schema, so we load dimensions first, keep the returned ids in dictionaries, and only then build fact rows. Anything missing an id is counted and skipped, which also feeds the completeness check."
- Related terms to learn next: Star schema, Foreign keys, Late-arriving dimensions, Fact table grain.

### Row-level tolerance: skip, count and carry on (also called: graceful degradation, partial load, best-effort)
- In plain English: One broken row in a 70,000-row file should not cancel the week. So rows that fail are skipped, logged, and counted, and the rest loads.
- How SBR Success uses it: the row loop wraps each row in `try/except`. A failing restructuring row is logged at ERROR with "CRITICAL: Failed to process ... row"; other failures are tallied by exception type with one example and logged once as a warning (`pipelines/asic_appointments.py:177-190`). Rows missing mandatory ACN or name are skipped (`asic_appointments.py:80`); a restructuring row missing an id is logged with reasons (`asic_appointments.py:289-311`). The registry logs `Skipping invalid row in <sheet>` (`asic_registry.py:238`). The counters separate "never loadable" rows from "lost because an upsert failed" (`LoadCompleteness.note_unloaded`, `withdrawn_appointments.py:55-61`).
- Why we chose it: the business cares most about the small-business-restructuring (SBR) rows, so those get louder logging; the rest are counted. Trade-off: the load can succeed with some rows missing, and the only sign is in the logs.
- Interview answer: "We skip and count bad rows rather than abort the file, with louder logging for the rows the business cares about most. The counters distinguish rows that were never loadable from rows lost to a failed write, and that distinction gates the destructive-looking step."
- Related terms to learn next: Dead-letter queue, Fail fast vs fail soft, Data quality metrics, Circuit breaker.

### Idempotent re-runs: the same release loaded twice (also called: idempotency, safe to repeat, replay)
- In plain English: Idempotent means doing it twice leaves the same result as doing it once. A weekly job that may run again (after a failure, or by hand) must not duplicate rows, flip flags back and forth, or reject the repeat.
- How SBR Success uses it: layer by layer. Dimensions and facts are upserts on natural keys (above). Stand-ins use a hash of the name, so the same stub is found again (`asic_appointments.py:244`). Existing firms are re-sent with their stored slugs (`asic_registry.py:261-262`). The register presence function reports "set false 0, set true 0" on a second run of the same file (test `TC-R111`, `etl/tests/test_register_presence.py:249`). The withdrawn step accepts the same release again (`check_release_order` refuses only an older one, `withdrawn_appointments.py:117-121`) and a two-load test expects "marked withdrawn 0; returned 0" the second time (`TC-R241`, `etl/tests/test_withdrawn_appointments.py:985-1002`). The archive file name is derived from the file's content, so a repeat overwrites itself with the same bytes (`utils/archive.py:3-5,30-35`, `TC-R303` at `test_archive.py:129`). The one thing that is not idempotent on purpose: each run adds a new audit row to `stg_raw_data` (`ingest_asic.py:177-184`).
- Why we chose it: ASIC re-publishes, tasks fail halfway, and people re-run jobs. Safe repetition removes the fear. Trade-off: the whole file is processed every week even if it is unchanged (no "already loaded this checksum, skip"); we chose simple and repeatable over fast.
- Interview answer: "Every layer is repeatable: upserts on natural keys, deterministic stand-in ids, a release-order check that allows the same release again, and content-addressed archive names. We have tests that load the same release twice and expect the second run to change nothing."
- Related terms to learn next: Idempotency keys, At-least-once delivery, Exactly-once myth, Checkpointing.

### Staging and an audit row for every file (also called: landing table, raw log, `stg_raw_data`, audit trail)
- In plain English: Before transforming, the job writes one row saying "I downloaded this file, from this address, on this date, with these release dates". Later you can answer "what did we load last week, and when was that data released?".
- How SBR Success uses it: `log_raw_data` posts to `stg_raw_data` with the series name, source URL, a small payload (`{"status": "Downloaded"}`, not the file), `processed=true`, and the two dates (`core/supabase_service.py:66-86`; called from `ingest_asic.py:177-184,202-209`). The same table is the PROCESS_FILE queue (`processed=false` rows). Public read of the table is limited to rows where a release date is set, and everything else is admin-only (policies `stg_raw_data_read_metadata_policy` and `stg_raw_data_select_policy`, `mig/20260215030526_security_and_performance_fixes.sql:181-192`), and the admin site uses its newest `created_at` as the "data last updated" signal (`frontend/src/lib/api/db-status/index.ts`).
- Why we chose it: cheap, queryable history and a single place that records dates, without storing whole files in a table (files go to the archive bucket). Trade-off: the row is written before the load, so a row exists even if the load later fails; it records "downloaded", not "loaded successfully".
- Interview answer: "Each run writes an audit row to a staging table with the source URL and the release dates, and the same table doubles as the queue for manual uploads. The file itself is archived separately, so the table stays small."
- Related terms to learn next: Staging area, Data lineage, Audit logging, Event sourcing.

### The register presence step (also called: soft deactivate, reconciliation, "left the register", Series 4A)
- In plain English: Practitioners can leave ASIC's register of registered liquidators. The weekly file is the list of who is on it today. The step compares that list with our table and marks people who are no longer on it as "not on the register", and marks them back if they return. Nobody is deleted.
- How SBR Success uses it: while reading the sheets, the loader collects each cleaned register number and the "updated to" dates into a `RegisterFileFacts` (`pipelines/register_presence.py:32-60`). After the practitioner upsert, `apply_register_presence` reads the newest recorded register date, runs the file checks, and calls the SQL function `set_register_presence(numbers, max share, apply)` (`register_presence.py:126-142`; `core/supabase_service.py:246-259`). In SQL: numbers named become `is_on_asic_register = TRUE`, real practitioners not named become FALSE, `UNREG-` stand-ins are never touched; it raises before writing if no numbers arrive or if too large a share would drop off (`mig/20261124144825_register_presence.sql:37-83`). The flag is separate from the admin's visibility switch; a practitioner is "listed" only if visible and on the register (`is_practitioner_listed`, same migration:22-35). The step ends in one summary line (INFO) or one error line (`register_presence.py:103-123,131-142`). Same-name warnings flag a person who is absent while someone with the same name is present, "a changed number?", and nothing is done about it.
- Why we chose it: the register is the authority; the site should not show people ASIC no longer lists, but a bad file must not hide everyone. Soft flag keeps history, supports return, and is reversible. Trade-off: it only reports by default (see shadow mode), so a new deployment does nothing until someone turns it on; and the name-based warning is advisory only.
- Interview answer: "Each week we reconcile our practitioner table with the register file: people the file no longer names get an 'off the register' flag, people who return get it cleared, and stand-ins are ignored. It's a soft flag with a guard, so a corrupt file can't hide the directory."
- Related terms to learn next: Reconciliation, Soft delete vs hard delete, Tombstones, Slowly changing dimensions.

### Guard thresholds: checks in Python and a limit in SQL (also called: sanity check, blast-radius limit, circuit breaker, safety rail)
- In plain English: Before a step is allowed to change many rows, it asks "does this look normal?". If the file is empty, malformed or would change a suspicious share of the table, the step refuses and changes nothing. We have the check twice: first in the program, then again, stricter, inside the database function.
- How SBR Success uses it: Python checks of the register file name the problem and give counts, never values: missing sheets, missing header or columns, no numbers, duplicate numbers, non-digit numbers, unreadable or several or future or older-than-recorded "updated to" dates (`register_presence.py:63-100`). The SQL function then refuses if more than `p_max_absent_share` of on-register practitioners would drop off (default 10%, `config/settings.py:11`). The Python docstring says the size is not checked in Python because "the SQL guard ... already refuses any file that would flag more than the allowed share" (`register_presence.py:66-67`). The appointments step has the same shape: file checks (`withdrawn_appointments.py:93-121`) then a SQL limit on how many current rows may be newly marked withdrawn (default 1%, `config/settings.py:18`, `mig/20261201070240_withdrawn_appointments.sql:79-81`). A share of 0 is the emergency stop (`settings.py:16-17`).
- Why we chose it: a wrong file is the main risk of a weekly job that writes visibility flags. The database guard cannot be bypassed by a code bug; the Python checks give readable reasons earlier. Trade-off: a real large change (a big genuine drop) is refused until a human raises the share; the thresholds are judgement numbers backed by measurement on a real file (`docs/plans/32-withdrawn-asic-appointments.md:503`).
- Interview answer: "We put circuit breakers at two levels. The Python side checks the file's shape and dates; the SQL function refuses if the change would touch more than a set share of rows, and it raises before writing anything. Thresholds are environment settings with safe defaults."
- Related terms to learn next: Circuit breaker, Defensive programming, Invariants, Blast radius.

### Shadow mode and the apply switch (also called: dry run, report-only, feature flag, dark launch)
- In plain English: Shadow mode runs the whole step but does not change anything; it only logs what it would have done. A switch turns the real changes on later, once you have watched a few runs and trust the results.
- How SBR Success uses it: the setting `REGISTRY_PRESENCE_APPLY` defaults to false (`config/settings.py:12,43`). It is passed as `p_apply` to the SQL function, whose own default is `FALSE` (`mig/20261124144825_register_presence.sql:40`). Logs say `Register presence [shadow]` or `[applied]` and use "would set false" wording in shadow mode (`register_presence.py:103-114`). Because the function returns what it would change, shadow mode gives real numbers to compare against.
- Why we chose it: the step hides practitioners from the public site, so the first runs against real data should be observed before any flag changes. Trade-off: a deployment alone changes nothing until the switch is set (an extra step to remember), and shadow and applied behaviour must be kept identical in the code (one function, one flag).
- Interview answer: "New risky steps ship in shadow mode: the SQL function and the settings default to report-only, and a single switch makes it write. We watched the logged 'would set' counts on real files before turning it on."
- Related terms to learn next: Feature flags, Dark launches, Canary releases, Dry-run design.

### The withdrawn-appointments step (also called: soft flag, tombstone, mark-and-sweep, release stamping)
- In plain English: ASIC sometimes removes an appointment from a later release. Because an upsert never deletes, the row would live on in our table. This step notices, by stamping every row it sees with the release date, and then marking rows that the newest release did not contain.
- How SBR Success uses it: two halves. `prepare_withdrawn_step` runs before the load: file checks (sheet and required columns exist, rows loadable, release and data-to dates readable and not in the future, data-to not after release), read the newest stamp in the table, refuse an older release; the result is a `WithdrawnStep` carrying the `stamp` or the reason for none (`withdrawn_appointments.py:93-144`). During the load each fact row gets `last_seen_release = stamp` when there is a stamp (`asic_appointments.py:324-325`). `finish_withdrawn_step` runs after: it needs a stamp and a complete load, takes the earliest date among loaded rows, and calls `mark_withdrawn_appointments(release, first_date, data_to, max_share)` (`withdrawn_appointments.py:157-186`). The SQL function checks the release is the newest stamped one, counts what would be flagged, refuses over the allowed share, restores rows the release contains again, flags current rows in the release's date range that it does not contain, and "Never deletes" (`mig/20261201070240_withdrawn_appointments.sql:36-100`). Readers see only `fact_appointments_current` (`withdrawn_release IS NULL`, same migration:28).
- Why we chose it: the client decided on a soft flag rather than deleting rows; a deleted row that ASIC later restores would also come back with a new id (`docs/plans/32-withdrawn-asic-appointments.md:119`). Trade-off: more moving parts (two columns, a view, a function, 29 readers rebuilt) and a step that waits for a full, newer, complete load before it will act. A "hard delete plus a backup table" was weighed and not chosen.
- Interview answer: "We stamp each loaded row with the release date, and after a complete, newest-release load a guarded SQL function flags current rows in that release's date range that it didn't contain. Nothing is deleted; readers use a view that hides flagged rows, and a returning row is restored automatically."
- Related terms to learn next: Soft delete, Tombstone records, Mark-and-sweep, Change detection.

### Completeness counters: only a complete load may flag rows (also called: reconciliation counts, sent vs saved, preconditions)
- In plain English: "Missing from this release" only means "withdrawn" if we really did load every row the release contained. If some rows failed to save, they would look withdrawn when they are not. So the loader counts what it sent and what came back saved, and the withdrawn step only acts if nothing was lost.
- How SBR Success uses it: `LoadCompleteness` counts skipped rows (never loadable), dropped rows (lost because an upsert failed), and fact batches that failed or saved fewer rows than sent; `complete` is true only when there are no failed batches and no dropped rows (`withdrawn_appointments.py:45-71`). `finish_withdrawn_step` raises an alert and does nothing if it is false, naming the counts (`withdrawn_appointments.py:164-168`).
- Why we chose it: it converts "the load might have partly failed" into a clear yes/no before a step that changes visibility. Trade-off: the check relies on the upsert response count; one failed batch pauses withdrawal for the week even if the rest was fine.
- Interview answer: "Before any step that infers 'gone', we prove 'loaded everything'. The loader counts rows sent against rows saved, and only a fully complete load lets the withdrawal logic run."
- Related terms to learn next: Preconditions, Data reconciliation, Row counts as tests, Two-phase processes.

### Tolerating a column that is not there yet (also called: deploy-order race, graceful degradation, feature detection)
- In plain English: The ETL and the database migrations are deployed separately. For a short time the new ETL can run against a database that does not have the new column yet. Instead of crashing, the ETL detects that and carries on the old way.
- How SBR Success uses it: `read_newest_appointment_release` asks for `last_seen_release`; if PostgREST answers HTTP 400 with PostgreSQL code `42703` (undefined column), it raises `ReleaseColumnMissing` (`core/supabase_service.py:17-18,271-286`). `prepare_withdrawn_step` turns that into "the database does not have the release columns yet (migration not applied?)": no stamp, no marking, the load runs as before, and one alert line explains why (`withdrawn_appointments.py:131-134`). The plan documents the race and why the two-merge order makes it safe (`docs/plans/32-withdrawn-asic-appointments.md`, section 3.8).
- Why we chose it: migrations run in a separate job (`.github/workflows/deploy.yml:8-12`) and the plan records that an ETL change runs one scrape right after it is deployed, so the order is not guaranteed. Trade-off: extra code and a test for a state that lasts minutes.
- Interview answer: "Code and schema deploy separately, so the ETL probes for the new column and, if it's missing, runs in the old mode and raises one alert. It means deploy order can't break the weekly load."
- Related terms to learn next: Expand/contract migrations, Backwards compatibility, Feature detection, Deployment ordering.

### Refreshing stored views after a load (also called: materialised view refresh, `REFRESH MATERIALIZED VIEW CONCURRENTLY`, cache invalidation)
- In plain English: Some figures are expensive to compute, so the database stores the answer in a "stored view" (a materialised view) instead of recomputing it on every page visit. It goes stale until told to refresh, so the ETL refreshes it when new data lands.
- How SBR Success uses it: at the end of the run, if any file was processed, `refresh_materialized_views` calls the RPC `refresh_practitioner_stats` (`ingest_asic.py:214-225`; `core/supabase_service.py:232-244`). The function runs `REFRESH MATERIALIZED VIEW CONCURRENTLY public.v_practitioner_stats` and is granted to `service_role` (`mig/20260207120001_materialize_practitioner_stats.sql:98-110`; the view has a unique index at line 88, which the concurrent form needs). The helper logs failures and returns `False` instead of raising, and the caller checks the result and logs a clear ERROR ("... NOT refreshed ... the site will show stale practitioner stats"), because earlier code logged "refreshed successfully" either way (`ingest_asic.py:143-149`). The presence step runs before the refresh so the first run that applies flags also rebuilds the view (`asic_registry.py:311-312`). Admin writes in the website call the same function (`frontend/src/lib/api/practitioner/index.ts:448-509`).
- Why we chose it: the practitioner leaderboard and directory read this view on every request and at build time ("dramatically speed up leaderboard queries": `mig/20260207120001_materialize_practitioner_stats.sql:1-2`). Trade-off: figures are only as fresh as the last refresh; and the ETL refreshes only this one view (the business-type snapshot is refreshed by an admin function).
- Interview answer: "We pre-compute the practitioner stats in a materialised view and the ETL refreshes it concurrently at the end of every run, so readers never block. If the refresh fails we log an ERROR and exit normally, because the data itself did load."
- Related terms to learn next: Materialised views, `CONCURRENTLY` and unique indexes, Cache invalidation, Stale-while-revalidate.

### The release-file archive (also called: raw file retention, immutable copy, landing zone, object storage)
- In plain English: ASIC replaces its files each release. We keep a private copy of every file exactly as downloaded, so we can always show what a past release said, re-run an old load, or investigate a doubtful figure.
- How SBR Success uses it: `archive_release` is called with the file's bytes before the transformer runs, for both series (`ingest_asic.py:175,200`). It uploads to the private `asic-release-archive` bucket through Storage with `x-upsert` (`utils/archive.py:38-58`; `core/supabase_service.py:149-168`; bucket: `mig/20261130082027_asic_release_archive_bucket.sql`). It never raises; a failed upload or missing date is one ERROR line and the ETL carries on with the same exit code (`archive.py:6-7,46-58`).
- Why we chose it: the website only holds the processed tables; the raw file is the ground truth if a rule changes or ASIC disputes a figure. Trade-off: storage cost grows weekly (hence retention); a failure to archive does not stop the load (inferred: the load is the priority).
- Interview answer: "We archive the untouched release file in a private bucket before transforming it. It's best-effort: a failed upload is an error line, not a failed run, because the load matters more than the copy."
- Related terms to learn next: Object storage (S3), Immutable storage, Data lake landing zone, Replay.

### Checksum names (also called: content-addressed storage, hash suffix, SHA-256, idempotent keys)
- In plain English: Name the file using a fingerprint of its contents. The same file always gets the same name; a changed file gets a different name. So a repeat upload overwrites itself with identical bytes, and two different files never overwrite each other.
- How SBR Success uses it: `archive_key` gives `series-1-2/<released>_to-<data_to>_<sha8>.xlsx` or `series-4a/<released>_<sha8>.xlsx`, where `sha8` is the first 8 hex characters of the file's SHA-256 (`utils/archive.py:30-35`). Tests pin it: identical file, same key (`TC-R303`); changed file, different key (`TC-R304`) (`etl/tests/test_archive.py:129,136`). The release date at the start of the name makes sorting by name sort by release (used by retention).
- Why we chose it: no "does it exist?" check is needed, and a corrected re-publication on the same release date lands beside the original instead of replacing it. Trade-off: eight hex characters is a short fingerprint (enough to separate files within a folder; not a full integrity hash).
- Interview answer: "Archive keys include the release dates and the first eight hex characters of the file's SHA-256, so uploads are idempotent without an existence check, and a corrected file with the same release date doesn't clobber the earlier one."
- Related terms to learn next: Content-addressable storage, Hash collisions, ETags, Object versioning.

### The stage rule: archive only on listed environments (also called: environment gating, stage flag, feature toggle by environment)
- In plain English: The same code runs in development and production. A setting lists which environments keep archives; everywhere else the archive call exits immediately. The development database is on a plan with less storage, so it does not archive.
- How SBR Success uses it: `archive_release` lower-cases `STAGE` (set on the container as `dev` or `prod`; empty locally) and the comma-separated `ASIC_ARCHIVE_STAGES` (default `prod`); if the stage is empty or not listed, or the bucket name is blank, it writes one DEBUG line and returns (`utils/archive.py:40-45`; `config/settings.py:49-55`; `ias/lib/constructs/etl.ts:107,129-134` supplies the values). Tests: `TC-R305`, `TC-R316` (a non-production stage in the list does archive) (`etl/tests/test_archive.py:151,282`).
- Why we chose it: safe default (a developer's laptop with no `STAGE` never uploads), and a list rather than a single name, so turning archiving on for dev later is a setting change, not a code change. Trade-off: dev does not exercise the archive path unless added to the list.
- Interview answer: "Archiving is gated by an environment list: production by default, and an unset stage means off. It's configuration, so enabling it elsewhere needs no deploy of new code."
- Related terms to learn next: Twelve-factor config, Environment parity, Feature flags, Secrets management.

### Retention: keep the newest N files (also called: pruning, rotation, lifecycle policy, `ASIC_ARCHIVE_KEEP`)
- In plain English: Forever-growing storage costs money, so after each successful upload the job deletes the oldest files beyond a chosen count per series. A value of zero means keep everything.
- How SBR Success uses it: `keep_newest` runs only after a successful upload and only when `ASIC_ARCHIVE_KEEP > 0`. It lists the series folder (`core/supabase_service.py:173-194`), keeps names that match the archive naming pattern `^\d{4}-\d{2}-\d{2}_[^/]*\.xlsx$`, sorts them (oldest first because names start with the release date), and deletes those before the newest N, never including the file just uploaded (`utils/archive.py:27,61-84`). If the listing fails, is empty, or does not contain the new file, it deletes nothing and logs one ERROR. Each series is counted separately (test `TC-R334`, `etl/tests/test_archive.py:502`). The setting parses tolerantly: blank, negative, decimal or text all mean 0 (`config/settings.py:56-58,86-94`).
- Why we chose it: a cap prevents silent cost growth, and every guard errs towards not deleting. Trade-off: deletion is permanent (storage objects, no recycle), so the default is keep everything, and the list read is one page of at most 1,000 names (`supabase_service.py:12-14`).
- Interview answer: "Retention is keep-the-newest-N per series, run only after a successful upload, deleting only files that match our naming pattern, never the one just uploaded, and doing nothing if the listing looks wrong. The default is keep everything."
- Related terms to learn next: Lifecycle rules (S3), Soft vs hard delete, Data retention policy, Fail-safe defaults.

### Settings with environment overrides (also called: configuration, twelve-factor, pydantic-settings, `.env`)
- In plain English: Things that differ between your laptop, dev and production (database address, thresholds, switches) should live outside the code, in environment variables. The program reads them at start-up into one typed settings object.
- How SBR Success uses it: `class Settings(BaseSettings)` declares each setting with a default and, for those that come from the environment, a `validation_alias` naming the variable: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `MODE`, `REGISTRY_MAX_ABSENT_SHARE`, `REGISTRY_PRESENCE_APPLY`, `APPOINTMENTS_MAX_WITHDRAWN_SHARE`, `STAGE`, `ASIC_ARCHIVE_STAGES`, `ASIC_ARCHIVE_BUCKET`, `ASIC_ARCHIVE_KEEP` (`config/settings.py:32-58`). It also reads a local `.env` file (`env_file=".env"`, `settings.py:60-63`); in pydantic-settings a real environment variable wins over the file. One module-level `config = Settings()` is imported everywhere (`settings.py:96`). Fixed facts about the ASIC files (sheet names, required columns, the registry number pattern) are constants in the same file (`settings.py:110-135`). Values for the deployed task come from the platform: `STAGE` as a plain environment value, the archive settings mapped from the ETL's secret in the secret store (`ias/lib/constructs/etl.ts:107,129-134`); the weekly rule adds `MODE=SCRAPE`.
- Why we chose it: no code change for a threshold or a switch, and the same image runs everywhere. Trade-off: settings are read at import time; a new variable needs the platform to supply it too. File shape (sheet and column names) is code, not settings, because changing it should be a reviewed change.
- Interview answer: "Configuration is a typed pydantic-settings class: defaults in code, overrides from environment variables, a local .env for development. Thresholds, the apply switch, the archive stage list and retention are all settings, so changing them is configuration rather than a release."
- Related terms to learn next: Twelve-factor app, Secrets managers, Environment parity, Typed configuration.

### Tolerant parsing and safe defaults (also called: lenient parsing, fail-safe defaults, `field_validator(mode="before")`)
- In plain English: A typo in an environment variable should never stop the weekly job, and it should never quietly turn on something risky. So a bad value is replaced by the safest default and one warning says so.
- How SBR Success uses it: three validators run "before" pydantic's own parsing. A share must be a number from 0 to 1, else it falls back to the default with one WARNING naming the variable (`share_or_default`, `config/settings.py:21-30,65-70`). The apply switch accepts `true/1/yes/on` and `false/0/no/off`; anything else warns and returns false, i.e. report-only (`settings.py:13-14,72-84`). The archive retention accepts a whole number above 0; blank, negative, decimal or text becomes 0, which keeps everything (`settings.py:86-94`). Tests: `TC-R312`, `TC-R317`, `TC-R329`, `TC-R340` (`etl/tests/test_archive.py:210,291,409,645`).
- Why we chose it: each safe default is the harmless direction: no hiding, no withdrawing beyond the defaults, no deleting. Missing credentials are different: `validate_environment` treats them as fatal, because there is no safe default for "no database" (`ingest_asic.py:21-38`). Trade-off: a typo can go unnoticed if nobody reads the warning (the notifier surfaces ERROR lines and a few named skip lines, not WARNING lines in general).
- Interview answer: "Tuning settings are parsed leniently: a bad value logs one warning and falls back to the safe default, never stopping the job or enabling a risky behaviour. Required credentials are the exception: those fail fast at start-up."
- Related terms to learn next: Fail fast vs fail safe, Fail-safe defaults, Input validation, Configuration drift.

### Logging: levels, named loggers and one line per outcome (also called: structured logging, log levels, `logging.getLogger`)
- In plain English: Logs are the job's only way to explain itself after it has run on a server nobody is watching. Each message has a level (DEBUG, INFO, WARNING, ERROR, CRITICAL) and the logger's name tells you which part wrote it.
- How SBR Success uses it: `logging.basicConfig(level=INFO, format='%(asctime)s - %(name)s - %(levelname)s - %(message)s')` (`ingest_asic.py:15-19`), with named loggers per module: `ETL-Engine`, `ASICScraper`, `ASICPipelines`, `AppointmentPipeline`, `SupabaseLoader`, `WithdrawnAppointments`, `ASICArchive`. Each step writes one summary line with counts: `Firm step: sent N (x existing, y new), skipped z.`, `Register presence [shadow]: ...`, `Withdrawn appointments: guard passed ...`, `Archived the <series> release file ...`. Messages carry counts, sheet names and dates, never names, ACNs or keys: the register docstring says "never a number or a name" (`register_presence.py:64`), the withdrawn docstring "counts and dates only" (`withdrawn_appointments.py:11-12`), the storage helpers log only bucket and HTTP status (`supabase_service.py:150-152`). Unexpected exceptions use `logger.exception` so the traceback is kept (`asic_scraper.py:43-45`, `ingest_asic.py:279`). Tests capture logs with `caplog` and assert on them (`TC-R310` and `TC-R335` check that no secret or long error text appears).
- Why we chose it: the person reading is looking for "did this week work, and what changed?"; a count-based summary answers that without leaking data into a log system. Trade-off: counts need the code to compute them; and `ingest_asic.py` and `supabase_service.py` both call `basicConfig` (the first call wins).
- Interview answer: "We log one clear summary per step with counts, sheets and dates only, never personal data or secrets, at the right level: INFO for outcomes, WARNING for tolerated problems, ERROR for something a human should look at. Tests assert on the logs."
- Related terms to learn next: Structured (JSON) logging, Log levels, Correlation IDs, PII in logs.

### Stable alert phrases (also called: log contract, alert markers, phrase pin tests, log-based alerting)
- In plain English: The alerting system does not understand the ETL; it searches the logs for exact words. So those words are a contract: if a developer rewords the message, the alert silently stops working. We freeze the words and test them.
- How SBR Success uses it: the withdrawn step writes every ERROR line starting `APPOINTMENTS WITHDRAWN ALERT:` (`withdrawn_appointments.py:30,152-154`) and its one success line `Withdrawn appointments:`. The register step's error lines contain `Register presence not applied`, `Register presence skipped`, `Register presence step failed` or `set_register_presence failed` (`register_presence.py:132,138,142`; `supabase_service.py:254`). The notifier Lambda lists the same phrases and builds a log filter from them (`ias/lambda/notifier/index.js:36-51`), noting that "rewording one of those log lines in the ETL stops its alert; keep both sides in step". `_one_line` removes `<` and `>` from alert text, because the notifier drops any error line containing them (`withdrawn_appointments.py:147-149`; `index.js:189`). Pin tests: `TC-R243` checks the constants, that every refusal and failure produces exactly one ERROR line beginning with the phrase, and that nobody else writes it (`etl/tests/test_withdrawn_appointments.py:808-861`).
- Why we chose it: ETL, logs and Slack are three systems owned by different people; a phrase is the cheapest interface between them. Trade-off: it is a string-matching contract (fragile), made safe only by the tests and a comment on both sides.
- Interview answer: "Our alerting is log-based, so the log phrases are an API. We keep them in constants, write exactly one alert line per run, and have a pin test that fails if the wording changes, because rewording a log line would otherwise silently disable an alert."
- Related terms to learn next: Contract testing, Log-based metrics, Alert fatigue, Observability.

### The "never raises" step (also called: error boundary, best-effort step, fail-safe wrapper, bulkhead)
- In plain English: Some steps are extras: if they fail, the main job should still finish. So each is written to catch its own errors, log one clear message and return, never letting an exception escape.
- How SBR Success uses it: `apply_register_presence` has "Never raises" in its docstring and wraps everything in `try/except Exception` (`register_presence.py:126-142`). `prepare_withdrawn_step` and `finish_withdrawn_step` do the same and keep an unexpected exception only to attach it to the alert (`withdrawn_appointments.py:124-186`). `archive_release`, `keep_newest`, the storage helpers and `mark_withdrawn_appointments` in the service all promise not to raise, each with a second, defensive `try/except` "if that ever changes" (`archive.py:52-53,83-84`). Helpers return `False`, `None`, `[]` or `(None, reason)` instead of throwing (`supabase_service.py:41-64,149-208,288-308`).
- Why we chose it: the data load is the product; a registry reconciliation or an archive copy is a safeguard around it. Trade-off: swallowing errors can hide problems, so each wrapper writes a loud, stable ERROR line, and tests check it exists. The scraper and the main load are not wrapped this way; an unexpected error there reaches the top-level handler (exit code 1).
- Interview answer: "Optional steps catch their own errors, log one stable error line, and return a safe value, so a failure in a safeguard never kills the load. The core path isn't wrapped; if it breaks unexpectedly the process exits non-zero."
- Related terms to learn next: Bulkhead pattern, Exception handling, Fail-safe vs fail-fast, Error budgets.

### Exit codes and why a partial failure still exits 0 (also called: process exit status, ECS task status, success vs failure)
- In plain English: When a program ends it returns a number: 0 means "success", anything else means "failed". The platform that runs it (AWS ECS) uses that number to mark the task succeeded or failed, which can drive retries and alarms.
- How SBR Success uses it: at the bottom of `ingest_asic.py`, the run is wrapped in one `try`. If `execute_ingestion()` returns true it logs "Pipeline execution finished successfully"; if it returns false (no links, nothing new) it logs a warning "Pipeline finished but no new data was processed" and still exits 0. Any exception that reaches the top is logged with `logger.exception("[FATAL ERROR] during ETL execution")` and then `sys.exit(1)` "so AWS ECS marks the task as FAILED" (`ingest_asic.py:264-281`). Missing URL or key raises `RuntimeError` inside `execute_ingestion` and therefore exits 1 (`ingest_asic.py:59-60`). Everything else tolerated by design (failed downloads of one file, skipped rows, a refused presence step, a refused or unstamped withdrawn step, a failed archive, a failed view refresh) ends with exit 0 and an ERROR line. The notifier then reads the exit code: with exit 0 and ERROR lines it posts "Minor Issues (Non-blocking)" (`ias/lambda/notifier/index.js:199-201`), and it has special alerts for the register-presence and withdrawn phrases, because "the step ends the ETL with exit 0, so these are the only sign it was refused" (`index.js:36-38`).
- Why we chose it: (documented in comments, plus one inference) the data tables were already updated by the time a late safeguard refuses, and a failed task would suggest "nothing loaded", which is false; refusals are expected outcomes (a suspicious file), not crashes. The log-phrase alert carries the specific message. Inferred reason: avoiding ECS-level failure alarms for conditions that need a human decision, not a restart. Trade-off: success no longer means "everything happened"; you must read the summary lines (or trust the alert) to know. Exit 1 stays reserved for "the process itself is broken".
- Interview answer: "Exit 1 means the process broke; exit 0 means it ran to the end, even if a guard refused a step. We separate those on purpose: refusals are reported through stable ERROR lines the alerting recognises, so the platform status isn't overloaded to mean three different things."
- Related terms to learn next: Exit status conventions, Health checks, Alert severity levels, SIGKILL vs SIGTERM (137, 143).

### Testing an ETL without a real database (also called: test doubles, fake API, stand-in, fixture workbook, real-file test)
- In plain English: You cannot run the weekly job against production to test it. So tests build small Excel workbooks in memory and replace the HTTP layer with a fake that behaves like Supabase, including its unique constraints. A few slow tests do use a real file against a local database.
- How SBR Success uses it: `etl/tests/` has 157 pytest functions. The tests replace `requests.get/post` with an in-memory PostgREST stand-in so "the real `SupabaseService`, `RegistryTransformer` and `register_presence` run unchanged and nothing reaches a real project" (`test_register_presence.py:4`, `test_registry_firm_slugs.py:3-5`; the stand-in enforces `dim_firm`'s unique name and slug, lines 60-80). `conftest.py` puts `etl/` on the import path like the Makefile's `PYTHONPATH=..` (`etl/tests/conftest.py:1-9`). Cases are numbered `TC-R###` and tied to the plan's sections (`test_withdrawn_appointments.py:10`). A "real file" test loads the whole local release twice into an empty local database and expects the second run to change nothing (`TC-R241`, `test_withdrawn_appointments.py:985-1002`; skipped unless the local table is empty). Pin tests protect alert phrases (see above). Run with `make test` in `etl/` (`etl/Makefile`).
- Why we chose it: fast, repeatable, safe tests that still run the real code paths; the real-file tests catch what small fixtures cannot, such as the size of real thresholds ("measured on the real file", `docs/plans/32-withdrawn-asic-appointments.md:503`). Trade-off: a stand-in can drift from the real service, so the important behaviours (unique violations, error codes like 42703) are copied into it deliberately.
- Interview answer: "We test the ETL against an in-memory fake of the REST API that enforces the same unique constraints, using generated workbooks, so the real classes run with no network. A small number of slow tests load a real release file into a local database twice to prove the re-run is a no-op."
- Related terms to learn next: Test doubles (fake, stub, mock), pytest fixtures and `monkeypatch`, Contract tests, Golden-file tests.

---

## Part 3 — Quick reference

- **One run, in one line:** settings check, scrape links, 4A (download, dates, archive, audit row, firms, practitioners, presence), 1/2 (download, dates, archive, audit row, dimensions, facts, withdrawn step), refresh the stored view, exit.
- **Where each step lives:** `ingest_asic.py` (conductor); `core/asic_scraper.py` (web); `pipelines/asic_registry.py` (4A); `pipelines/register_presence.py` and `pipelines/withdrawn_appointments.py` (guarded steps); `pipelines/asic_appointments.py` (1/2); `core/supabase_service.py` (HTTP to Supabase); `utils/archive.py` (archive); `config/settings.py` (settings); `models/schemas.py` (row models).
- **Keys to know:** practitioner `registered_liquidator_no`; firm `firm_name` and `slug`; organisation `acn_no`; appointment type `type_name`; period `(financial_year, month_no)`; industry `(division, subdivision, group)`; fact `unique_appointment_key`.
- **Settings (names only):** `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `MODE`, `REGISTRY_MAX_ABSENT_SHARE` (0.10), `REGISTRY_PRESENCE_APPLY` (false), `APPOINTMENTS_MAX_WITHDRAWN_SHARE` (0.01), `STAGE`, `ASIC_ARCHIVE_STAGES` (`prod`), `ASIC_ARCHIVE_BUCKET`, `ASIC_ARCHIVE_KEEP` (0).
- **Stable phrases:** `APPOINTMENTS WITHDRAWN ALERT:`, `Withdrawn appointments:`, `Register presence not applied`, `Register presence skipped`, `Register presence step failed`, `set_register_presence failed`.
- **Exit codes:** 0 = ran to the end (including "no new data" and soft refusals); 1 = start-up check failed or an unexpected exception reached the top.
- **Safe-by-default checklist for a new step (from what we did):** report-only first; a guard in SQL as well as in Python; a completeness check before inferring "gone"; one summary or alert line with counts only; a pin test for the alert text; a tolerant setting with a harmless default; a "never raises" wrapper.
- **Deliberately not used (and the trade-off):**
  - *One transaction for the whole run:* every REST call is its own transaction, so a run can be partly applied. We made each step safe to repeat and gated the risky one on a completeness check instead.
  - *Retries and backoff:* there is none in the ETL code; a failed download or write is logged and the next weekly run tries again. Simpler, but a transient failure costs a week unless someone re-runs it.
  - *Skipping an unchanged file by checksum:* every run reprocesses the whole file. We chose repeatable over fast; the archive's checksum name is for storage, not for skipping.
  - *Hard deletes for removed rows:* upserts never delete; withdrawn rows are flagged and registered-off practitioners are hidden, so history and reversal stay possible.
  - *An orchestrator (Airflow, Step Functions):* one container started by a weekly rule is enough for two files and a handful of steps; the order is a plain Python function.
  - *ELT with raw tables and SQL transforms:* the Excel is cleaned in Python and only the cleaned rows are stored; the raw file lives in the archive.
- **Pointer to deeper detail:** `docs/specs/30-deregistered-practitioners.md` (presence) and `docs/specs/32-withdrawn-asic-appointments.md` (withdrawn), each with test ids `TC-R###`.


---

# 03 — The database side: tables, views, functions, security, counting rules, migrations and speed

Source: `/home/rohankarmacharya/Documents/sbr-stats-monorepo`, `origin/main`, commit `a63750a9` (merge of PR #1241, 2026-12-10), read read-only through a copy outside the repo. Paths are repo-relative; `file:N` = line checked at that commit. Migration files live in `supabase/migrations/` and are shortened below to `mig/<timestamp_name>.sql`. No database was connected to; everything here comes from the migration files, the pgTAP tests and the findings in `docs/findings/`.
Remember the shape of this project: Postgres (version 17, `supabase/config.toml:34`) is where the figures are made. The website asks views and SQL functions for finished numbers, so the counting rules, the safety rules and the permissions all live here, not in the website code.

---

## Part 1 — One real migration, line by line

File: `mig/20261201070240_withdrawn_appointments.sql` (104 lines). It lets the system mark an appointment as "withdrawn" (ASIC stopped publishing it) without deleting it. Line numbers are the file's own. Section 02 explains the ETL side; here is the database side.

**Lines 1-13 — the header comment.** It names the ticket, then lists the four things the migration adds and who writes each: the ETL writes `last_seen_release`; only the function writes `withdrawn_release`; one view is "THE definition of a current appointment"; one function is for the ETL only. It ends "Additive: no existing object changes, no row is deleted. Rollback: a later migration". Lesson: a header says what, why, who writes it, and how to undo it, because a migration is history you will read months later.

**Lines 15-17 — `ALTER TABLE ... ADD COLUMN last_seen_release DATE, ADD COLUMN withdrawn_release DATE`.** Two new, empty-by-default date columns on the big facts table. Both are nullable with no default, which makes this a quick, safe change: no existing row is rewritten and nothing that reads the table breaks. `NULL` in `withdrawn_release` is how "current" is spelled.

**Lines 19-22 — `COMMENT ON COLUMN`.** Puts a plain-English description into the database itself. The text says who writes the column and that "the row is never deleted". Anyone who opens the table in a tool sees the rule.

**Lines 24-28 — `CREATE VIEW public.fact_appointments_current AS SELECT ... WHERE withdrawn_release IS NULL`.** A saved query that looks like a table. It returns every column the readers use, minus the new stamp column, but only rows not marked withdrawn. Because it is a plain `CREATE VIEW` (not `OR REPLACE`), the migration fails if the name already exists. That is intended: this is a new object.

**Line 30 — `ALTER VIEW ... SET (security_invoker = on)`.** The view runs with the permissions of whoever asks, so the table's row-level security still applies to them. Without it, a view runs as its owner and can read rows the caller should not see.

**Line 31 — `GRANT SELECT ... TO anon, authenticated, service_role`.** The three roles may read the view: a signed-out visitor, a signed-in user, and the server/ETL role. A new view starts with no access for these roles unless granted (or inherited from default privileges), so the line states it.

**Lines 33-34 — `COMMENT ON VIEW`.** "Every statistic reads this view." Later migrations rebuild 29 objects to read it (`mig/20261201071006_appointment_readers_current.sql`).

**Lines 36-46 — the function header.** `CREATE FUNCTION mark_withdrawn_appointments(p_release, p_first_date, p_data_to, p_max_share)`. `RETURNS TABLE (...)` means it gives back one row of five counts (`withdrawn`, `returned`, `current_before`, `in_release`, `outside_dates`). `LANGUAGE plpgsql` allows variables and `IF`. `SECURITY DEFINER` means it runs with its owner's rights, not the caller's. `SET search_path = public` pins where it looks for table names so nobody can trick it by creating a look-alike table in another schema.

**Lines 47-55 — `DECLARE` the variables.** Seven counters and dates the body fills in, then `BEGIN`.

**Lines 56-61 — argument checks.** Dates must exist and be in order; the allowed share must be a number from 0 to 1. Each failure is `RAISE EXCEPTION ... nothing changed`. The function refuses bad input before it reads or writes anything.

**Lines 63-69 — "newest release only".** One query finds the highest `last_seen_release` and how many rows carry `p_release` (`count(*) FILTER (WHERE ...)`). If the release is not the newest stamp, or no row carries it, it raises. `IS DISTINCT FROM` is a NULL-safe "not equal": plain `<>` would give NULL when the table is empty.

**Lines 71-82 — the guard.** One scan of the table counts three things using `FILTER`: all current rows; current rows in the release's date range that the release did not contain (`would`); and current rows outside that range (`outside`, for the log only). If `would` is more than `p_max_share` of the current rows, it raises with the counts in the message. This is the circuit breaker: a damaged file cannot flag thousands of rows.

**Lines 84-87 — restore.** Rows previously flagged that this release contains again get `withdrawn_release = NULL`. `GET DIAGNOSTICS v_returned = ROW_COUNT` captures how many rows the `UPDATE` touched.

**Lines 89-93 — flag.** Current rows in the date range that the release did not contain get `withdrawn_release = p_release`. Again the row count is kept. Nothing is deleted anywhere in this function.

**Line 95 — `RETURN QUERY SELECT ...`.** Sends the five counts back to the caller (the ETL logs them).

**Lines 99-100 — `COMMENT ON FUNCTION`.** States the contract: "service_role", "Raises before writing", "Never deletes".

**Lines 102-104 — least privilege.** The comment explains why: a new function gets `EXECUTE` for `PUBLIC` and, through the project's default privileges, for `anon` and `authenticated`. `REVOKE ALL ... FROM PUBLIC, anon, authenticated` takes all three away and `GRANT EXECUTE ... TO service_role` gives it back to one role. The pgTAP test checks the result with `has_function_privilege` for each role (`supabase/tests/database/withdrawn_appointments.test.sql:493-494`, and the view grant at 471-475); the register function's test goes further and runs as `anon` and `authenticated`, expecting error `42501` (`register_presence.test.sql:322-328`).

**Not in the file (and why that is fine):** no `BEGIN/COMMIT` (the Supabase CLI wraps each migration file in one transaction, see `mig/20260922060703_v_regional_firm_stats_supporting_indexes.sql:6-8`), no `DROP` of anything, no data change.

---

## Part 2 — Concepts

### Tables, primary keys and foreign keys (also called: PK, FK, SERIAL, surrogate key, referential integrity)
- In plain English: A table is a grid of rows. A primary key is the column that identifies each row. A foreign key is a column that must point at a real row in another table, so you cannot link an appointment to an organisation that does not exist.
- How SBR Success uses it: the first migration creates the core tables with `SERIAL PRIMARY KEY` ids (auto-counting integers): `dim_firm.firm_id`, `dim_practitioner.practitioner_id`, `dim_organisation.organisation_id`, `fact_appointments.appointment_id` and so on (`mig/20250101000000_schema.sql:23-136`). Foreign keys link them: `fact_appointments.organisation_id REFERENCES dim_organisation(...)` and four more (`schema.sql:124-136`). The one UUID key is `profiles.id`, which is the login user's id: `REFERENCES auth.users(id) ON DELETE CASCADE` (`schema.sql:95-96`), so deleting the login deletes the profile. `firm_members` cascades from both its parents (`schema.sql:116-117`). Foreign keys are indexed by hand in a separate migration, because Postgres does not do that itself (`mig/20260108071143_indexing_keys.sql:4-23`).
- Why we chose it: simple integer ids suit a reporting database that is loaded in bulk and read by joins. Trade-off: integer ids are guessable and are not the same across environments (the business-type leave-out table stores industry *names* instead of ids for that reason: `mig/20261002111622_business_type_industry_rules.sql:5-8`), which is why public addresses use slugs, not ids.
- Interview answer: "Core tables use serial integer primary keys with foreign keys to the dimensions, and the one UUID key is the profile id, which equals the auth user id with cascade delete. We index foreign key columns ourselves because Postgres doesn't."
- Related terms to learn next: UUID vs serial, `ON DELETE` options, Index on foreign keys, Surrogate vs natural key.

### Dimension and fact tables (also called: star schema, dimensional model, `dim_` and `fact_`)
- In plain English: Reporting data is usually split into "things" (dimensions: who, what, where, when) and "events" (facts: one row per thing that happened). Facts hold ids of the dimensions plus numbers or dates; dimensions hold the descriptions.
- How SBR Success uses it: `fact_appointments` is the event table: one row per appointment, with ids for organisation, practitioner, industry, type and period, plus `appointment_date` (`mig/20250101000000_schema.sql:124-136`). The `dim_*` tables describe each id: `dim_organisation`, `dim_practitioner`, `dim_firm`, `dim_industry`, `dim_appointment_type`, `dim_period`, `dim_state`. The business-type and research tables are admin-maintained dimensions added later.
- Why we chose it: filters and group-bys read naturally ("by state", "by industry", "by month") and the ETL loads dimensions first, then facts (section 02). Trade-off: every figure is a multi-way join, so the expensive part moves from loading to querying, which is why views, stored views and indexes matter.
- Interview answer: "It's a star schema: a facts table of appointments keyed to dimensions for organisation, practitioner, industry, type and period. The ETL upserts dimensions and facts, and the website reads views that join them."
- Related terms to learn next: Star vs snowflake schema, Fact table grain, Slowly changing dimensions, Normalisation.

### Constraints: UNIQUE, composite keys and CHECK (also called: invariants, data rules in the database)
- In plain English: A constraint is a rule the database enforces on every write, whatever program writes. `UNIQUE` forbids duplicates; `CHECK` forbids values that break a rule you state; a composite key makes a combination of columns the identity.
- How SBR Success uses it: `unique_appointment_key UNIQUE (organisation_id, practitioner_id, industry_id, type_id, period_id, appointment_date)` makes a repeat load an update instead of a duplicate (`mig/20250101000000_schema.sql:135`); the ETL's upsert uses the same six columns. `dim_business_type_industry_leave_out` has a composite primary key `(business_type_id, level, name)` and two `CHECK`s: `level IN ('division','group')` and a name that is trimmed, not empty and not `'nan'` or `'Unknown'` (`mig/20261002111622_business_type_industry_rules.sql:11-19`). Practitioner and industry display names have `CHECK` rules (`mig/20261119065736_practitioner_display_name_check.sql:39`), and the website applies the same rule; a vitest "parity" test fails if the two drift (`frontend/src/lib/api/practitioner/__tests__/display-name-check-parity.test.ts`).
- Why we chose it: several writers (ETL, admin website, migrations) touch the same tables; the database is the one place all of them must pass through. Trade-off: a rule in two places (SQL and TypeScript) can drift, so parity tests read the migration text and compare.
- Interview answer: "We put invariants in the database: a composite unique key on the fact table so reloads can't duplicate, and CHECK constraints for names and levels. Where the website validates the same rule, a parity test compares it with the migration."
- Related terms to learn next: Idempotent writes, `ON CONFLICT`, Partial unique index, Domain types.

### Views (also called: plain view, saved query, virtual table)
- In plain English: A view is a saved SELECT with a name. Each time someone reads it, Postgres runs the query. It stores no data of its own, so it is always up to date, but it costs the full query every time.
- How SBR Success uses it: nearly every figure the site shows is a `v_...` view: `v_market_trends`, `v_market_state_stats`, `v_firm_group_stats`, `v_practitioner_trajectory`, the research and business-type views, and more (list: handover inventory section C2 (`~/Documents/sbr-handover/inventory.md`)). They are made with `CREATE OR REPLACE VIEW` and read through the REST layer with filters, for example `.from("v_market_trends")` in `frontend/src/lib/api/stats/index.ts`. `v_asic_metadata` is the small one the others lean on: the latest row per series from `stg_raw_data`, using `DISTINCT ON (series_name)` (`mig/20250101000001_views.sql:13-24`).
- Why we chose it: the definition lives in one place and always reflects the tables. Trade-off: heavy views are re-run on every request; the heaviest practitioner figures are stored instead (next entry), and some views needed tuning (see "Reading a slow query").
- Interview answer: "Most of our figures are plain views, so the definition is in one place and always current. Where a view was too heavy to run per request, we store its result and refresh it after each data load."
- Related terms to learn next: View vs table, Updatable views, `CREATE OR REPLACE VIEW`, Query rewriting.

### Stored (materialised) views and `REFRESH ... CONCURRENTLY` (also called: materialised view, snapshot table, precomputed view, `v_practitioner_stats`)
- In plain English: A stored view runs its query once and saves the answer like a table. Reads are fast, but the answer is only as fresh as the last refresh. `REFRESH MATERIALIZED VIEW CONCURRENTLY` rebuilds it without blocking readers, and requires a unique index on the view.
- How SBR Success uses it: one stored view, `v_practitioner_stats`: per practitioner, totals, SBR initiations, successes, success rate, rankings, firm, `is_on_asic_register` and `is_listed` (definition at `mig/20261124144828_register_presence_in_practitioner_stats.sql:19-100`; the latest copy rebuilt to read current appointments: `mig/20261201071006_appointment_readers_current.sql:1376-1464`). It has a unique index on `practitioner_id` and indexes on both rankings, slug and region (`...144828...sql:103-107`); the comment says the unique one "is required by REFRESH MATERIALIZED VIEW CONCURRENTLY". The function `refresh_practitioner_stats()` runs the refresh (`mig/20260207120001_materialize_practitioner_stats.sql:98-110`). The ETL calls it at the end of every run, and the website calls it after an admin changes visibility, a display name or a firm group (`frontend/src/lib/api/practitioner/index.ts:479,506`, `frontend/src/lib/api/firm/index.ts:576-695`). Stored views cannot have row-level security or `security_invoker`, so access is by `GRANT SELECT` only (`mig/20260213133300_practitioner_stats_rls.sql:1-11`). One line about caching on the website side: after data changes the page cache must also be cleared, which is why `make invalidate` in `ias/Makefile:171-178` clears each container's cache and then CloudFront.
- Why we chose it: the practitioner leaderboard and directory read it on every request and at build time ("dramatically speed up leaderboard queries", `mig/20260207120001_materialize_practitioner_stats.sql:1-2`). Trade-off: stale between refreshes, and a rebuild repeats the heavy computation. Because it must be dropped and recreated to change its columns (stored views cannot be `CREATE OR REPLACE`d), each change restates the indexes, grant and comments (`...144828...sql:109-115`).
- Interview answer: "We stored the heaviest practitioner stats in a materialised view with a unique index, so the ETL can refresh it concurrently without blocking reads. The trade-off is freshness: it's only as current as the last refresh, so the ETL and the admin actions that change visibility refresh it."
- Related terms to learn next: Materialised view vs table, Unique index, Cache invalidation, Incremental refresh.

### Rebuilding views safely: `CREATE OR REPLACE`, drop and recreate, appended columns (also called: schema evolution, view migration, expand/contract)
- In plain English: Changing a view is trickier than it looks. `CREATE OR REPLACE VIEW` may add columns at the end but not remove, rename or retype one. Anything else means dropping it, which fails if something depends on it. And some settings are silently cleared when you replace something.
- How SBR Success uses it: the rules, as the migrations state them. Columns are appended last, never inserted: "`CREATE OR REPLACE VIEW` can append, never drop or retype" (`mig/20261002111622_business_type_industry_rules.sql:31`). Functions whose return type changes are dropped by exact signature and recreated, without `CASCADE`, so "if anything has come to depend on it the migration fails and changes nothing" (`mig/20261124144828_register_presence_in_practitioner_stats.sql:6-10`). `OR REPLACE` clears options that are not restated: a view loses `security_invoker`, and a function loses `LANGUAGE`, `SECURITY` and `SET search_path` unless restated, so those are written again each time (`mig/20261201071006_appointment_readers_current.sql:7-11`; `mig/20261124144832_market_metrics_listed_practitioners.sql:9-11`). A performance-only change keeps the view's columns identical so dependents need no rebuild (`mig/20260915114910_research_licensed_fields_perf_fix.sql:32-38`). The biggest example is `mig/20261201071006_appointment_readers_current.sql`: 29 objects rebuilt to read `fact_appointments_current`, each block "copied byte for byte" from its latest source migration with only the table name changed, produced by a generator script and checked by a diff script (header lines 1-47).
- Why we chose it: views depend on each other, so a careless drop breaks the site. Trade-off: very long migrations that copy whole definitions forward, and the "latest definition" of an object is wherever the last migration put it.
- Interview answer: "We evolve views by appending columns, using exact-signature drops without CASCADE when types change, and restating options like security_invoker and search_path, because OR REPLACE resets them. For the big change that made every reader use a 'current' view, we generated the rebuild from the latest definitions and diff-checked it."
- Related terms to learn next: Expand/contract, `CASCADE` risks, Dependency graph, Generated migrations.

### One view as the single definition of a thing (also called: single source of truth, canonical view, `fact_appointments_current`)
- In plain English: If ten queries each decide for themselves what "a current appointment" means, they will eventually disagree. So one view holds the definition and everything else reads it.
- How SBR Success uses it: `fact_appointments_current` = every `fact_appointments` row with `withdrawn_release IS NULL` (`mig/20261201070240_withdrawn_appointments.sql:24-28`). Its comment says "Every statistic reads this view" and a later migration points 29 views and functions at it (`mig/20261201071006_appointment_readers_current.sql:1-47`). Likewise `v_market_period_bounds` holds the 70-day rule for new code (`mig/20261118054947_market_period_bounds_and_base.sql:2-4`), and `get_market_sbr_monthly` is "the single definition of the counting rules" for the four period functions (`...sql:7-9`).
- Why we chose it: one change in one place moves every figure together. Trade-off: the older views still repeat the 70-day literal, so the "one place" applies to new code; and a definition change needs the readers to keep reading the view (hence the 29-object rebuild).
- Interview answer: "We define 'current appointment' once, in a view, and every statistic reads that view. It means a rule change can't leave some figures on the old rule, and a withdrawn row disappears from every number at once."
- Related terms to learn next: DRY in SQL, Semantic layer, Views vs functions, Refactoring with views.

### SQL functions and RPC (also called: stored function, PL/pgSQL, `rpc`, `RETURNS TABLE`, volatility)
- In plain English: A function stores logic inside the database and can take arguments, which a view cannot. The website calls it by name over HTTPS (an "RPC", remote procedure call). Functions come in two languages here: `sql` (one query) and `plpgsql` (variables, `IF`, loops, `RAISE`).
- How SBR Success uses it: the website calls functions like `get_practitioner_pivot(start_date, end_date, is_active, min_success_rate, p_industries, p_regions)`, `get_market_metrics()` and the four period lens functions with `supabase.rpc(...)` (`frontend/src/lib/api/practitioner/index.ts:402`, `frontend/src/lib/api/stats/index.ts:191,539-561`). Table-returning functions declare `RETURNS TABLE (...)` (`mig/20261118054947_market_period_bounds_and_base.sql:42-61`). Volatility is declared: `STABLE` for "reads only" (`get_market_sbr_monthly`), `IMMUTABLE PARALLEL SAFE` for a pure rule (`is_practitioner_listed`, `mig/20261124144825_register_presence.sql:22-28`). A gotcha recorded in a header: "Output column names are plpgsql variables, so every column in the body is qualified" (`mig/20261118054947_market_period_bounds_and_base.sql:17-18`). Defaults let one signature serve many calls: `p_start_date DATE DEFAULT NULL` where NULL leaves that side open.
- Why we chose it: arguments (a period, a list of industries) cannot be passed to a view, and one function keeps the counting rules in one place. Trade-off: a function is a black box to the planner, so heavy ones need care; and the result still passes through the REST layer's 1,000-row cap (see below).
- Interview answer: "Where a figure needs parameters, like a date range or an industry filter, we use SQL functions called through supabase's rpc. We declare volatility so the planner knows what it can assume, and keep the counting rules in the functions rather than in the website."
- Related terms to learn next: PL/pgSQL vs SQL functions, `STABLE`/`IMMUTABLE`/`VOLATILE`, PostgREST RPC, Function overloading.

### SECURITY DEFINER with a fixed `search_path` (also called: definer rights, privileged function, search path hijack)
- In plain English: Normally a function runs with the caller's permissions. `SECURITY DEFINER` makes it run with its owner's, which lets a low-privilege caller do one narrow, controlled thing, like "refresh this view" or "check if I am an admin". It is powerful, so the function must not be tricked: `SET search_path` pins which schemas it looks in, so a user cannot create a same-named table somewhere earlier in the search order.
- How SBR Success uses it: `is_admin()` and `is_super_admin()` read `profiles` regardless of the caller's own access, with `SECURITY DEFINER SET search_path = public` (`mig/20250101000000_schema.sql:159-168`; rewritten with a fixed path at `mig/20260215030526_security_and_performance_fixes.sql:16-37`). `refresh_practitioner_stats()` is definer so the refresh works for roles that cannot refresh a stored view themselves, and the "mutable search_path" gap on it and `get_market_metrics()` was closed in `...security_and_performance_fixes.sql:5-9`. `set_register_presence` and `mark_withdrawn_appointments` are definer and granted to `service_role` only (`mig/20261124144825_register_presence.sql:51-52,126-128`). Where a function should respect the caller, it is stated `SECURITY INVOKER`: the guard trigger, and `refresh_business_type_state_stats()` which reads an admin-only view and raises `business_type_state_stats_forbidden` unless `is_admin()` (`mig/20261005094152_business_type_state_stats.sql:43-69`). The pure helper `is_practitioner_listed` uses `SET search_path = ''` (empty), so it cannot be redirected at all.
- Why we chose it: definer functions are how a narrow, audited write or check is exposed to roles that otherwise cannot do it. Trade-off: every definer function is a privilege boundary: it needs a pinned `search_path`, an explicit grant list, and an internal check (as in `refresh_business_type_state_stats`) when the callers are not all trusted.
- Interview answer: "SECURITY DEFINER functions run as their owner, so we always pin search_path, revoke execute from public, and grant it only to the roles that need it. Anything that should act as the caller, like our guard trigger, is explicitly SECURITY INVOKER."
- Related terms to learn next: Privilege escalation, `search_path` attacks, Least privilege, `SECURITY INVOKER`.

### security_invoker views (also called: `security_invoker = on`, view runs as caller, security_definer_view lint)
- In plain English: By default a Postgres view runs with its owner's rights and can read rows the caller is not allowed to see. Setting `security_invoker = on` makes it run with the caller's rights, so the underlying tables' row-level security applies to the person asking.
- How SBR Success uses it: views are set `security_invoker = on` (42 migration files mention it), at creation (`WITH (SECURITY_INVOKER = ON)`, `mig/20250101000001_views.sql:14`) or by `ALTER VIEW ... SET (security_invoker = on)` (`mig/20261201070240_withdrawn_appointments.sql:30`). One migration fixed four research views that ran as definer to read admin-only tables, which Supabase's `security_definer_view` lint flagged as an ERROR: the boundary moved from "table locked, view bypasses" to "table has its own read policy, view runs as the caller" (`mig/20260916064551_research_views_security_invoker.sql:1-35`). Public views also needed the base tables readable by `anon`, restored in `mig/20260215112422_fix_anon_view_access_with_rls.sql:1-45`. Admin-only views gate inside the query: `WHERE (SELECT public.is_admin())` (`mig/20261002111622_business_type_industry_rules.sql:60`).
- Why we chose it: the view can never show more than the caller could read from the tables, so row-level security stays the one place access is decided. Trade-off: every table behind a public view must have a policy that lets `anon` read what the view shows; and the one stored view cannot use it, so it relies on grants.
- Interview answer: "Our views are security_invoker, so row-level security on the base tables applies to whoever queries the view. That fixed the definer-view lint, and it means access is decided in one place, the table policies."
- Related terms to learn next: Definer vs invoker, Supabase advisors, Row-level security, View permissions.

### Roles: `anon`, `authenticated`, `service_role` (also called: Postgres roles, API roles, JWT role claim)
- In plain English: Supabase connects every request as a database role chosen by the key or login: `anon` (signed-out visitor), `authenticated` (signed-in user) and `service_role` (trusted server code that bypasses row-level security).
- How SBR Success uses it: the public website queries as `anon`; the admin site as `authenticated` with a profile role (`admin`, `super_admin`, `practitioner`: `app_role`, `mig/20250101000000_schema.sql:15-20`); the ETL uses the service role (`etl/core/supabase_service.py:34-39`). Each role has its own time limit on queries: `anon` 3 seconds, `authenticated` 8 seconds, read from `pg_roles` (`docs/findings/v-practitioner-trajectory-perf.md:60-70`). The pgTAP tests switch roles with `SET LOCAL ROLE anon` and `set_config('request.jwt.claim.role', ...)` to prove what each can and cannot do (`supabase/tests/database/lock_profile_privilege_columns.test.sql:84-94`).
- Why we chose it: it is how Supabase works; the three roles map neatly to "public, signed-in, trusted server". Trade-off: policy and grant lists must be thought through for all three on every object.
- Interview answer: "Three roles drive everything: anon for the public site, authenticated for admins and practitioners, service_role for the ETL. Every table, view and function has an explicit answer for each, and the SQL tests assert it by switching roles."
- Related terms to learn next: JWT claims, `auth.uid()`, Default privileges, Bypass RLS.

### Grants and least privilege (also called: `GRANT`, `REVOKE`, default privileges, ACL)
- In plain English: A grant says "this role may do this to this object". Least privilege means giving each role only what it needs. In Supabase, new tables and functions come with broad default grants, so being strict often means revoking first.
- How SBR Success uses it: the comments state the trap: "A new function gets EXECUTE for PUBLIC and, through the project default privileges, for anon and authenticated: take all three away" (`mig/20261201070240_withdrawn_appointments.sql:102-104`). Admin-only tables get an explicit `REVOKE ALL ... FROM anon` even though row-level security already denies it: "this REVOKE makes the denial explicit and visible" (`mig/20261002111622_business_type_industry_rules.sql:25-27`; first done at `mig/20261002075709_business_types_schema.sql:58-60`). Views and read functions are granted to all three roles (`mig/20250101000001_views.sql:26`, `mig/20261124144825_register_presence.sql:35`). The refresh function was restricted from `PUBLIC` to `service_role` and `authenticated` (`mig/20260213133300_practitioner_stats_rls.sql:13-14`). Tests check function privileges directly with `has_function_privilege` (`register_presence.test.sql:340-342`).
- Why we chose it: two layers: row-level security limits which rows, grants limit which objects. A mistake in one is caught by the other. Trade-off: more lines in every migration and more to keep right when a new role-facing object is added.
- Interview answer: "Our rule is deny by default: revoke from PUBLIC and anon on anything sensitive, grant to the one role that needs it, and prove it in a pgTAP test that runs as each role. Supabase's default grants are generous, so the revoke is part of every new function."
- Related terms to learn next: Default privileges, `GRANT ... ON ALL TABLES`, Principle of least privilege, Defence in depth.

### Row-level security (also called: RLS, policies, `USING`, `WITH CHECK`)
- In plain English: Row-level security adds a rule to a table: "this role may see or change only the rows where this condition is true". It is enforced inside the database, whichever program asks.
- How SBR Success uses it: every table has it on (23 tables). The first migration turns it on for all tables in a loop and adds two defaults: a service-role policy (`FOR ALL TO service_role USING (true)`) and public read for most tables (`mig/20250101000000_schema.sql:196-215`), then specific policies: admins do everything on practitioners and firms; a verified practitioner may update their own row; a firm admin may update their firm (`schema.sql:217-246`). Admin tables use `FOR ALL TO authenticated USING (public.is_admin()) WITH CHECK (public.is_admin())` (`schema.sql:259-264`; copied across the business-type tables, `mig/20261002075709_business_types_schema.sql:49-53`). `profiles`: select own row or admin; update own row or admin; insert and delete super admin only (`mig/20260215030526_security_and_performance_fixes.sql:63-80`). `stg_raw_data` shows rows with release dates to everyone and all rows to admins only (`...sql:181-192`). Policies are permissive and combine with OR, so adding a read policy does not change admin behaviour (`mig/20260916064551_research_views_security_invoker.sql:24-29`). `auth.uid()` is wrapped as `(select auth.uid())` so it is evaluated once per statement, not per row (`...security_and_performance_fixes.sql:45`, used at 22, 34 and 66).
- Why we chose it: the website talks to the database directly with a public key, so the database must be the gatekeeper. Trade-off: policy logic is easy to get subtly wrong (a hotfix was needed when a policy limited rows but not columns, see Triggers) and each policy is a small performance cost.
- Interview answer: "Row-level security is on for every table: public read where the data is public, admin-only writes through an is_admin() helper, and own-row rules for profiles. Because the public key reaches the database directly, the policies are the real access control."
- Related terms to learn next: Permissive vs restrictive policies, `auth.uid()`, Policy performance, Service role bypass.

### Triggers (also called: BEFORE/AFTER trigger, trigger function, row-level guard)
- In plain English: A trigger runs a function automatically when a row is inserted, updated or deleted. A `BEFORE` trigger can change or refuse the write; an `AFTER` trigger reacts to it.
- How SBR Success uses it: three. (1) `on_auth_user_created` runs `handle_new_user()` after a login is created and inserts the matching `profiles` row (`mig/20250101000000_schema.sql:171-188`). A hotfix made it ignore a `role` passed in sign-up data, because anyone can set that, so every new profile starts as `practitioner` (`mig/20261123105700_lock_profile_privilege_columns.sql:1-9,31-43`). (2) `tr_check_leads_rate_limit` is `BEFORE INSERT` on `leads_requests`: it counts rows for the same email in the last 24 hours and raises `Rate limit exceeded` at 5 (`mig/20260120101714_leads_enquiries.sql:78-106`). (3) `guard_profile_privilege_columns` is `BEFORE UPDATE` on `profiles`: row-level security limits rows, not columns, so this trigger blocks changing role, practitioner id, firm id, firm-admin flag, email, deleted-at or verification unless the caller is a trusted server process or a super admin, with one narrow exception for an invited admin verifying themselves (`mig/20261123105700_lock_profile_privilege_columns.sql:11-26,46-98`). Trigger errors use `ERRCODE = '42501'` (insufficient privilege). That function is deliberately `SECURITY INVOKER`, so `auth.role()` and `current_user` describe the caller, not the owner (header lines 28-29).
- Why we chose it: rules that must hold for any writer belong where all writers pass. Trade-off: triggers are invisible from the application code, so each is documented in its migration header and covered by pgTAP (73 assertions for the profile guard: `lock_profile_privilege_columns.test.sql:16`).
- Interview answer: "We use triggers for rules that no writer may bypass: create a profile when a login appears, rate-limit lead inserts per email, and a BEFORE UPDATE guard that protects role and verification columns, because row-level security limits rows but not columns."
- Related terms to learn next: Trigger vs constraint, `BEFORE` vs `AFTER`, Privilege escalation, `ERRCODE`.

### Counting rules in SQL: types, `DISTINCT ON`, `FILTER` and null-safe division (also called: business logic in SQL, metric definition, deduplication)
- In plain English: A "figure" is a counting rule written in SQL. The rules here decide what counts as a small-business restructuring (SBR), when it counts as "resolved", and when it counts as a success.
- How SBR Success uses it: the same blocks repeat across the views. A `types` CTE finds the type ids by name: `TRIM(UPPER(type_name)) = 'RESTRUCTURING'` for an SBR and `IN ('RESTRUCTURING PLAN','RESTRUCTURING-PLAN')` for a plan (`mig/20260930115919_market_group_state_stats.sql:2-5`). One SBR is one `(organisation_id, appointment_date)`; where several rows share it, `SELECT DISTINCT ON (a.organisation_id, a.appointment_date) ... ORDER BY org, date, created_at DESC` keeps the newest (`...sql:11-19`). Rows with a missing or zero organisation are excluded. A success is an SBR whose organisation (same id or same ACN) has a plan dated on or after it, tested with `EXISTS` (`...sql:25-34`). Counts use `COUNT(*) FILTER (WHERE ...)` to compute several figures in one pass, and the rate is `plans / NULLIF(resolved, 0) * 100`, so dividing by zero gives NULL and `COALESCE` turns it into 0 (`mig/20261124144828_register_presence_in_practitioner_stats.sql:82`). Processing time: for each SBR the days to the earliest plan (`MIN(plan date) - SBR date`), then `AVG` for the average and `MIN` for the fastest (`mig/20261124144832_market_metrics_listed_practitioners.sql:47-76`). There are no medians: nothing in the migrations, the ETL or the service layer uses `percentile_cont` or a median. A lesson in the history: `COUNT(DISTINCT (a, b))` over a `LEFT JOIN` counted one phantom row per group, because a tuple of two NULLs is a value, not NULL; it was replaced with a plain scalar `COUNT(sd.organisation_id)` (`mig/20260925074321_fix_composite_null_distinct_count.sql:1-11`; the scalar form is in use at `mig/20260930115919_market_group_state_stats.sql:42`).
- Why we chose it: every number on the site comes from the same definitions, and the heavy lifting is done once in the database, near the data. Trade-off: the literals (type names, the plan test) are copied between views, so a rule change touches many objects; tests and the "base" functions in the period migration exist to keep them in agreement.
- Interview answer: "Metrics are SQL definitions: one SBR per organisation and date using DISTINCT ON with the newest row winning, a success when a later plan exists for the same company, FILTER clauses for several counts in one pass, and NULLIF for safe division. We learned that COUNT(DISTINCT (a,b)) over a left join counts a phantom NULL tuple, and use a scalar count instead."
- Related terms to learn next: `FILTER` clause, `DISTINCT ON`, `NULLIF`, Cohort metrics.

### The 70-day rule and date windows (also called: maturity window, cut-off date, data lag, `v_market_period_bounds`)
- In plain English: An SBR started last week cannot yet have a plan, so counting it as a "failure" would be wrong. The system only judges an SBR once enough time has passed: the cut-off is the latest data date in ASIC's file minus 70 days. SBRs dated before it are "resolved"; the rest are too new to judge.
- How SBR Success uses it: the cut-off CTE is `SELECT (MAX(data_to_date) - INTERVAL '70 days')::DATE FROM v_asic_metadata WHERE series_name = 'Series_1_2'` (`mig/20260930115919_market_group_state_stats.sql:6-9`), repeated in most views. `appointment_date < cutoff` marks "resolved". For the period selector, `v_market_period_bounds` returns one row: the data end, `cutoff_date`, and `last_resolved_month` (the first day of the last month fully before the cut-off), the "only place in new code that holds the 70-day rule" (`mig/20261118054947_market_period_bounds_and_base.sql:2-4,22-31`). `get_market_sbr_monthly(start, end)` returns per month, industry and state: started, resolved and plans, with NULL dates leaving that side open (`...sql:41-60`). Month buckets use `date_trunc('month', ...)` (`mig/20260922112005_fix_practitioner_trajectory_materialization.sql:27`). The website mirrors the constant in `frontend/src/lib/statistics/constants.ts:35` (`RESOLVED_AFTER_DAYS = 70`).
- Why we chose it: success rates need a matured base; the cut-off comes from the data's own date, not today's date, so a late ASIC release does not make figures swing. Trade-off: the 70 is a business constant baked into SQL in many places, and recent SBRs show as "started" but not "resolved".
- Interview answer: "We only judge an SBR once 70 days have passed since the data's end date, using the file's own data-to date rather than today. The cut-off sits in a CTE in each view, and for the period selector in one view that new code reads."
- Related terms to learn next: Data maturity, `date_trunc`, Interval arithmetic, Cohort analysis.

### Window functions for rankings (also called: `DENSE_RANK()`, `OVER (ORDER BY ...)`, ranking)
- In plain English: A window function calculates over a set of rows without collapsing them. `DENSE_RANK()` numbers rows by an ordering, with ties sharing a rank and no gaps.
- How SBR Success uses it: `v_practitioner_stats` ranks practitioners two ways: `sbr_ranking` orders by success rate times success count, then name; `overall_ranking` orders by total appointments, then name (`mig/20261124144828_register_presence_in_practitioner_stats.sql:86-87`). Both have indexes (`...sql:104-105`).
- Why we chose it: rankings are computed once per refresh and stored, so the leaderboard just reads and sorts. Trade-off: the rank is a snapshot and moves only on refresh.
- Interview answer: "Rankings use DENSE_RANK over an ordering inside the stored view, so they're computed at refresh time and indexed; the leaderboard is a cheap read."
- Related terms to learn next: `RANK` vs `DENSE_RANK` vs `ROW_NUMBER`, `PARTITION BY`, Frame clauses, Top-N queries.

### One shared SQL rule used everywhere (also called: single definition, shared helper, rule function, `is_practitioner_listed`)
- In plain English: Some rules show up in many queries ("is this practitioner shown on the site?"). Write the rule once as a small function and call it everywhere, so it cannot be implemented two ways.
- How SBR Success uses it: `is_practitioner_listed(p_is_active, p_on_register)` returns `COALESCE(p_is_active, FALSE) AND COALESCE(p_on_register, FALSE)`: visible in the marketplace (admin switch) and on the ASIC register. It is `IMMUTABLE`, `PARALLEL SAFE`, `SET search_path = ''`, commented as "THE definition of a listed practitioner" and granted to all three roles (`mig/20261124144825_register_presence.sql:22-35`). It is used as the `is_listed` column of the stored view (`...144828...sql:90`), in `get_market_metrics().active_practitioners` together with `NOT is_suspended_practitioner(name)` (`mig/20261124144832_market_metrics_listed_practitioners.sql:67-68`), and in the pivot and industry functions. The website filters `.eq("is_listed", true)` in the directory, profile, leaderboard and slug lists (`frontend/src/lib/api/practitioner/index.ts:203,265,357,526`) and the same rule exists in TypeScript as `isCountedPivotRow` (`frontend/src/lib/api/practitioner/listed.ts:9-10`). The suspended-name rule is a second helper: `COALESCE(p_name ILIKE '%suspended%', FALSE)` (`mig/20261030092548_practitioner_count_resolved_sbr.sql:30-38`). Before the shared rule, the admin switch was ignored by the count, so switched-off practitioners and stand-ins were counted (`...market_metrics_listed_practitioners.sql:6-9`).
- Why we chose it: "listed" must be the same on the directory, the headline count and the sitemap. Trade-off: the rule is copied into TypeScript for the places that filter rows in memory, so it must be changed in step; the SQL function is the master.
- Interview answer: "We turned 'listed practitioner' into one tiny IMMUTABLE SQL function and used it in the stored view, the market metrics and the directory functions, so the directory count equals the headline count. The website filters the view's is_listed column, with one mirrored TypeScript helper."
- Related terms to learn next: DRY, Function volatility, Null-safe logic (`COALESCE`), Feature flags in data.

### Forward-only migrations (also called: never edit an applied migration, additive changes, rollback by a later migration)
- In plain English: A migration is a numbered SQL file that moves the database one step forward. Once a migration has run anywhere important, you never change that file; to change course you write a new migration. Undoing is a new migration too.
- How SBR Success uses it: 101 files in `supabase/migrations/`, oldest `20250101000000_schema.sql`, newest `20261201083941_analyze_fact_appointments.sql`. Headers repeat the rule: "Additive: no existing object changes... Rollback: a later migration" (`mig/20261201070240_withdrawn_appointments.sql:13`); "That existing migration file is left untouched as historical record; this migration only changes the deployed view going forward" (`mig/20260922112005_fix_practitioner_trajectory_materialization.sql:15-18`); the plan records the quick revert (a one-line `UPDATE ... SET withdrawn_release = NULL`) and the full structural revert as later migrations (`docs/plans/32-withdrawn-asic-appointments.md`, section 3.9). The spec adds the hard rule: "never edit a migration applied on dev or production" (`docs/specs/32-withdrawn-asic-appointments.md:543`). One-off data fixes are also migrations, with guards: delete one stale row found by its natural key, only if exactly one row matches (`mig/20261107160845_remove_stale_restructuring_acn_083143382.sql`).
- Why we chose it: the migration history is the same on every environment, so a replay from zero reproduces production. Trade-off: mistakes are fixed by adding more files, so long histories (and "latest definition" archaeology, see views). The older early files are more tolerant (see next entry).
- Interview answer: "Our migrations are forward-only: once a file has been applied we never edit it, even to fix it, we add another. Headers state the rollback, and data fixes are guarded so they're safe to run in any environment."
- Related terms to learn next: Down migrations, Idempotent migrations, Schema drift, Expand/contract.

### Migration ordering, `IF NOT EXISTS` and re-runnable statements (also called: timestamp ordering, idempotent DDL, transaction per file)
- In plain English: Migrations run in the order of their filenames, which start with a timestamp. Some statements can be written so running them twice does no harm (`IF NOT EXISTS`, `DROP ... IF EXISTS` then `CREATE`).
- How SBR Success uses it: `make new NAME=...` creates the timestamped file (`supabase/Makefile`). The earliest files use `CREATE TABLE IF NOT EXISTS`, `ON CONFLICT DO NOTHING` and an `IF NOT EXISTS` guard around `CREATE TYPE` (`mig/20250101000000_schema.sql:4-20`); policy files use `DROP POLICY IF EXISTS` then `CREATE POLICY`, and indexes `CREATE INDEX IF NOT EXISTS` (`mig/20260108071143_indexing_keys.sql`). Recent ones are plain `ADD COLUMN`, `CREATE VIEW`, `CREATE FUNCTION`: they run once, and failing loudly if the object exists is the point. The order is tested: a vitest "parity" test asserts that the three register-presence migrations sort in the order 1, 2, 3 after the previous newest (`frontend/src/lib/api/practitioner/__tests__/register-migration-parity.test.ts:17-31`). Each file runs in one transaction under `supabase db push` (`mig/20260922060703_v_regional_firm_stats_supporting_indexes.sql:4-8`), so a failure leaves nothing half-applied; that also forbids `CREATE INDEX CONCURRENTLY`.
- Why we chose it: tolerant statements helped when the first files were applied by hand to existing projects; strict statements catch accidents on later ones. Trade-off: a mixture of styles, and the transaction rule rules out some non-blocking operations.
- Interview answer: "Files are ordered by timestamp, each runs in its own transaction, and a test pins the order of dependent migrations. Old files are written to be re-runnable; newer ones are strict so a duplicate object fails loudly."
- Related terms to learn next: DDL transactions, `CREATE INDEX CONCURRENTLY`, Idempotent DDL, Migration tooling.

### Running migrations: the Makefile, the pinned CLI and the deploy workflow (also called: `supabase db push`, CI migrations, release process)
- In plain English: Migrations only matter if every environment gets them in the same way and the same version of the tool. We use `make` targets locally and a pinned Supabase CLI in the cloud build, started by a workflow that cannot be fired by accident.
- How SBR Success uses it: `supabase/Makefile` has `new`, `test` (`npx supabase test db`), `start`/`stop` (local containers), `push` (uses a database URL from a local `.env`), `push-cli` (linked project), `status`, `link` and `gen-types` (writes `frontend/src/types/supabase.ts`). In the cloud, a CodeBuild project installs Supabase CLI `v$SUPABASE_VERSION` (set to 1.145.0 in `ias/lib/constructs/pipeline.ts:176`) and runs `supabase db push --db-url "$DATABASE_URL"` (`ias/buildspecs/migrate.yml:12-30`); the database URL stays inside AWS (`.github/workflows/deploy-migrations.yml:3-5`). `deploy.yml` starts it only when `supabase/migrations/**` changed (lines 8-12), never as part of a "deploy everything" flag (`deploy-migrations.yml:12-15`), and a manual run needs the word `push` typed in (lines 19-24). For a schema change the delivery order is migrations first, wait for success, then the code that reads them (`docs/plans/32-withdrawn-asic-appointments.md`, section 3.8).
- Why we chose it: the tool version is a variable too (a newer CLI can behave differently), the production database URL never reaches a laptop or a workflow log, and a schema change cannot ride on a flag. Trade-off: slower, more ceremony to get a migration out.
- Interview answer: "Migrations go through make targets locally and a CodeBuild job in production with the Supabase CLI pinned to one version. The workflow only fires when migration files change, never as part of deploy-all, and manual runs need a typed confirmation."
- Related terms to learn next: Version pinning, CI/CD for databases, Blue/green schema changes, Environment promotion.

### pgTAP tests for the database (also called: SQL unit tests, `plan`, `throws_ok`, `results_eq`, test in a transaction)
- In plain English: pgTAP lets you write tests in SQL. Each test file runs inside a transaction, sets up its own fake data, makes assertions, and rolls everything back, so the database is unchanged afterwards.
- How SBR Success uses it: 51 files in `supabase/tests/database/`, run by `make test`. A file is `BEGIN; SELECT plan(N); ...fixtures...; assertions...; SELECT * FROM finish(); ROLLBACK;` (`register_presence.test.sql:21-23`, end). Fixtures use invented rows ('RP Alpha'...) and a fixed future date anchor so results do not depend on today (`register_presence.test.sql:1-20`). The assertions seen most: `is` (about 1,150), `throws_ok` (195), `results_eq` (163), `ok` (151), `lives_ok` (101). Privilege tests change role (`SET LOCAL ROLE anon; ... RESET ROLE;`) and expect SQLSTATE `42501` (`register_presence.test.sql:322-328`). Tests are written first: "Written BEFORE the three migrations are applied" (`register_presence.test.sql:3`).
- Why we chose it: the rules (counting, privileges, guards) live in SQL, so that is where they are tested, with real constraints and real role switching. Trade-off: the whole-database checks need a database with no appointment data (stated in a test header), so tests run on a clean local database.
- Interview answer: "Our database rules are tested with pgTAP: each file builds synthetic rows inside a transaction, asserts counts, errors and privileges, switching roles where needed, then rolls back. They're written before the migration, so we see them fail first."
- Related terms to learn next: Test-first development, Transactions in tests, `SET ROLE`, Fixture design.

### Indexes (also called: B-tree index, composite index, supporting index, foreign-key index, index-only scan)
- In plain English: An index is a sorted lookup structure, like a book's index, so Postgres can find rows without reading the whole table. Costs: it takes space and slows writes a little. A composite index covers two or more columns in order. An index-only scan happens when an index alone holds every column a query needs, so the table is not read.
- How SBR Success uses it: the first migration indexes the fact table's practitioner, organisation, type and date columns (`mig/20250101000000_schema.sql:191-194`); later ones add foreign-key indexes (`mig/20260108071143_indexing_keys.sql`) and consolidate others (`mig/20260215030526_security_and_performance_fixes.sql:200-203`). The stored view has a unique index (needed for concurrent refresh) and four more (`...144828...sql:103-107`). A performance migration adds two "supporting" indexes for one slow view's correlated subquery: `dim_organisation(acn_no)` and `fact_appointments(type_id, appointment_date)` (`mig/20260922060703_v_regional_firm_stats_supporting_indexes.sql:27-33` (the `SET` is line 27)). It is a plain `CREATE INDEX`, not `CONCURRENTLY`, because the CLI wraps each migration in a transaction; a `lock_timeout` of 5 seconds makes it fail fast if the ETL holds a write lock (lines 12-27). No index-only scan is evidenced in the repo (no `INCLUDE` column anywhere; the findings show plain Index Scans, `docs/findings/v-regional-firm-stats-perf.md:147`); a composite index like `(type_id, appointment_date)` can allow one for queries that need only those two columns, but I did not find an `EXPLAIN` in the repo that proves it.
- Why we chose it: join and filter columns are indexed so the many views stay fast. Trade-off: more indexes mean slower ETL loads and more space, so indexes were added in response to measured problems, not on every column.
- Interview answer: "We index foreign keys and the columns views filter on, give the stored view a unique index for concurrent refresh, and added supporting indexes when a measured query needed them. Index builds run inside the migration transaction with a short lock timeout."
- Related terms to learn next: Composite index column order, Covering index (`INCLUDE`), `EXPLAIN (ANALYZE, BUFFERS)`, Index bloat.

### Reading a slow query: `EXPLAIN ANALYZE` and `AS MATERIALIZED` (also called: query plan, correlated subquery, CTE inlining, performance finding)
- In plain English: When a query is slow, you ask Postgres for its plan and timings. Since Postgres 12 a CTE (`WITH name AS (...)`) is normally "inlined" into the query like a view. If it contains a correlated subquery, that work can be repeated once per outer row. `AS MATERIALIZED` forces the CTE to run once and be reused.
- How SBR Success uses it: `v_practitioner_trajectory` took 2.66 seconds for one busy practitioner (about 1.85 million buffer hits), against a 3-second limit for `anon`. Wrapping its `successes` CTE as `AS MATERIALIZED` brought it to 137 ms (about 85,000 buffer hits) with identical output across four practitioners (`mig/20260922112005_fix_practitioner_trajectory_materialization.sql:1-18,41`; evidence in `docs/findings/v-practitioner-trajectory-perf.md`). The research licensed-fields view had the same pathology: about 12.5 seconds for NSW fell to about 136 ms (`mig/20260915114910_research_licensed_fields_perf_fix.sql:1-25`). Both migrations say what they proved and what they left untouched.
- Why we chose it: a one-keyword change, with the same columns, so dependents are untouched. Trade-off: it is a planner hint tied to today's Postgres behaviour and today's data size; the evidence is recorded in the migration header so it can be re-checked.
- Interview answer: "Two views timed out under the anon role's 3-second limit because a correlated EXISTS inside an inlined CTE was re-run per outer row. We proved it with EXPLAIN ANALYZE in a rolled-back transaction, added AS MATERIALIZED, and the time dropped from seconds to about a tenth of a second with identical output."
- Related terms to learn next: Query plan nodes, CTE materialization, Correlated subquery vs join, Buffers and cost.

### Planner statistics and `ANALYZE` after adding a column (also called: table statistics, `pg_statistic`, autovacuum, row estimates)
- In plain English: The query planner decides how to run a query from estimates of how many rows match. Those estimates come from statistics Postgres gathers with `ANALYZE`. A brand-new column has no statistics until an analyse runs, and adding a column does not trigger one; autovacuum waits for rows to change. Bad estimates give bad plans.
- How SBR Success uses it: after the withdrawn-appointments columns were added, `mig/20261201083941_analyze_fact_appointments.sql` is one statement, `ANALYZE public.fact_appointments;`. Its comment explains: without statistics Postgres estimates that `withdrawn_release IS NULL` keeps about 0.5% of rows, so every reader of `fact_appointments_current` is planned for a few hundred rows instead of the whole table and "slows down past the anon statement_timeout (3s)" (`...sql:1-8`). `ANALYZE` only refreshes statistics; no data changes.
- Why we chose it: the new view is read by 29 objects, so a wrong estimate would slow all of them at once. Trade-off: a one-off maintenance step that is easy to forget, so it has its own migration and comment.
- Interview answer: "Adding a column doesn't gather statistics for it, so the planner guessed the new filter kept 0.5% of rows and chose plans that ran past the 3-second anon limit. We added a migration that runs ANALYZE on the table right after the column migrations."
- Related terms to learn next: `ANALYZE` vs `VACUUM`, Autovacuum, Cardinality estimation, `pg_stats`.

### Statement and lock timeouts (also called: `statement_timeout`, `lock_timeout`, query time limit, fail fast)
- In plain English: A timeout stops a query or a wait that takes too long. `statement_timeout` cancels a running statement after a set time. `lock_timeout` gives up if it cannot get a lock in time.
- How SBR Success uses it: the limits are role settings in Supabase, not in our migrations: `anon` 3 seconds and `authenticated` 8 seconds, read from `pg_roles` (`docs/findings/v-practitioner-trajectory-perf.md:60-70`). They shape design: a public page's query must finish inside 3 seconds, which is why heavy figures are stored or tuned (above) and why the ANALYZE migration exists. Our own migration sets `SET lock_timeout = '5s'` for the index build and says why it chose `lock_timeout` over `statement_timeout`: the first fails before the build starts; the second could cancel a build already in progress and leave an invalid half-built index (`mig/20260922060703_v_regional_firm_stats_supporting_indexes.sql:12-27`). The setting lasts only for that migration's transaction.
- Why we chose it: protect the database from runaway public queries and protect a migration from hanging behind the ETL. Trade-off: a slow query under `anon` fails instead of finishing, so a slow view is an outage for that page.
- Interview answer: "Supabase gives the anon role a 3-second statement timeout, so any public view must stay under it; our slow views were fixed by materializing a CTE and by gathering statistics. For migrations we use a short lock timeout, not a statement timeout, so a blocked index build fails before it starts."
- Related terms to learn next: `idle_in_transaction_session_timeout`, Role-level settings (`ALTER ROLE ... SET`), Lock queues, Deadlocks.

### The REST layer's 1,000-row limit and what it means for SQL design (also called: PostgREST `max_rows`, result cap, pagination)
- In plain English: The REST layer in front of Postgres returns at most 1,000 rows per request, silently. A function or view that could return more must be designed around that.
- How SBR Success uses it: `supabase/config.toml:18` sets `max_rows = 1000` for the local stack. A header notes why the base period function has no public "service" version: "its all-time result is 3,871 rows, over the 1,000-row PostgREST limit" (`mig/20261118054947_market_period_bounds_and_base.sql:17-18`); the four lens functions return summarised rows instead. The service layer enforces it at the other end by throwing when a read returns 1,000 or more rows, so truncated data never looks complete (`frontend/src/lib/statistics/row-limit.ts`; ETL equivalents paged in `etl/pipelines/asic_registry.py:16-35`).
- Why we chose it: a silent cut-off is the worst kind of bug for a statistics site, so both ends make the limit visible. Trade-off: some SQL has to pre-aggregate, and big reads must be split.
- Interview answer: "The API returns at most 1,000 rows without telling you, so we design functions to aggregate before returning, and the service layer throws if a read comes back at the limit rather than show truncated numbers."
- Related terms to learn next: Pagination (keyset vs offset), `Range` headers, Pre-aggregation, Data truncation bugs.

---

## Part 3 — Quick reference

- **Where things are defined:** tables and keys `mig/20250101000000_schema.sql`; the stored view `v_practitioner_stats` latest in `mig/20261201071006_appointment_readers_current.sql:1376-1464`; the shared "listed" rule `mig/20261124144825_register_presence.sql:22-35`; "current appointment" `mig/20261201070240_withdrawn_appointments.sql:24-28`; the 70-day bounds `mig/20261118054947_market_period_bounds_and_base.sql`.
- **A new view checklist (from what we do):** `CREATE VIEW`, then `ALTER VIEW ... SET (security_invoker = on)`, then `GRANT SELECT` to the roles that need it, then `COMMENT ON`. Reading the base tables as `anon` must be allowed by their policies.
- **A new function checklist:** `LANGUAGE`, `SECURITY DEFINER` or `INVOKER` stated, `SET search_path`, volatility, comment, then `REVOKE ... FROM PUBLIC, anon, authenticated` and a `GRANT` to the roles that need it, plus a pgTAP test run as each role.
- **A new table checklist:** primary key, foreign keys with a chosen `ON DELETE`, index each foreign key, `CHECK` for rules, `ENABLE ROW LEVEL SECURITY`, admin policy using `is_admin()`, explicit `REVOKE ALL ... FROM anon` if anon must not read.
- **Changing a view or function:** append columns only with `CREATE OR REPLACE`; otherwise drop by exact signature (no `CASCADE`) and recreate; restate `security_invoker`, `search_path`, indexes, grants and comments.
- **After adding a column to a big table:** consider `ANALYZE` in its own migration.
- **Timeouts to remember:** `anon` 3 s, `authenticated` 8 s (Supabase role settings); `lock_timeout = '5s'` in the index migration.
- **Deliberately not used (and the trade-off):**
  - *Down migrations:* none; rollback is a later forward migration, so history only moves one way and replaying from zero always works.
  - *`CREATE INDEX CONCURRENTLY`:* cannot run inside the CLI's per-file transaction; we accept a short write lock and use `lock_timeout` to fail fast.
  - *Medians and percentiles:* nothing in SQL uses them; figures are counts, rates and averages.
  - *Row-level security on the stored view:* not possible in Postgres, so access is by grant only.
  - *Incremental refresh of the stored view:* every refresh rebuilds it fully (concurrently); simple and correct, at the price of repeating the heavy computation.
  - *One shared literal for the 70-day rule in old views:* the older views repeat it; only new code reads `v_market_period_bounds`.
- **Pointers for deeper reading:** `docs/specs/32-withdrawn-asic-appointments.md` (the migration in Part 1, with its test cases), `docs/specs/30-deregistered-practitioners.md` (the listed rule), `docs/specs/28-security-hotfix-privilege-escalation.md` (the profile guard), `docs/findings/v-practitioner-trajectory-perf.md` (a measured slow-query fix).


---

# 04 — Data safety: guards, shadow mode, soft flags, reconciliation, one-off fixes, alerts and secrets

Source: `/home/rohankarmacharya/Documents/sbr-stats-monorepo`, `origin/main`, commit `a63750a9` (merge of PR #1241, 2026-12-10), read read-only through a copy outside the repo. Paths are repo-relative; `file:N` = line checked at that commit. `mig/` = `supabase/migrations/`. Many of the numbers below are *measured* figures written into `docs/plans/30-…` and `docs/plans/32-…`; I quote them as the plans record them and say so. No database was connected to for this guide. The personal test copy of the database that the plans measured on is called "the test copy" here; its project id, and the company numbers in the migration file names, are not repeated in the text.
Remember the shape of this problem: the weekly ETL takes a file written by someone else (ASIC) and changes what the public website shows. The file can be wrong, partial or late. This section is about everything that stands between a bad file and a bad website.

---

## Part 1 — One strange release, step by step

Imagine ASIC publishes a Series 1/2 file that is missing the last 30 days of appointments (a damaged export). The plan measured exactly this case on the real file (`docs/plans/32-withdrawn-asic-appointments.md`, section 6.2). What the system does:

1. **Settings are read tolerantly.** A mistyped limit would fall back to a safe default with one warning (`etl/config/settings.py:21-30,65-94`). Nothing stops here.
2. **File integrity checks (Python).** The sheet "Data set" exists, the required columns exist, there are loadable rows, the Released and Data-to dates are readable and not in the future (`etl/pipelines/withdrawn_appointments.py:93-114`). This damaged file passes: it is a perfectly shaped file with fewer rows. The release is not older than the newest one already stamped (`withdrawn_appointments.py:117-121`).
3. **The load runs as normal.** Dimensions and facts are upserted (section 02). Every row seen is stamped with this release's date (`last_seen_release`). The load counts rows sent against rows saved; all came back, so the load is "complete" (`withdrawn_appointments.py:45-71`).
4. **The SQL guard (the 1% check).** `mark_withdrawn_appointments` counts the current rows in the release's date range that this release does not contain. Here: 1,398 of 77,166, which is 1.81%. That is more than 1%, so the function raises before changing anything (`mig/20261201070240_withdrawn_appointments.sql:71-82`).
5. **The ETL turns the refusal into one stable ERROR line** starting `APPOINTMENTS WITHDRAWN ALERT:` (`withdrawn_appointments.py:152-154,174-177`). The plan's example of that line reads "nothing marked withdrawn: 1398 of 77166 current appointments would be marked withdrawn (more than the allowed share of 0.01). The load itself completed." (`docs/plans/32…md`, section 7.1).
6. **The task still exits 0.** The new data is loaded, nothing was hidden, and the website's page refresh (which runs only when the ETL task exits 0) goes ahead (`ias/lib/constructs/etl.ts:207-219`).
7. **A red Slack message appears.** A Lambda searches the ETL log for the phrase and posts "Withdrawn-appointments step changed nothing", quotes the line, and says what to check: the file first; raise the limit only if the change is real; the new value needs no deploy (`ias/lambda/notifier/index.js:453-470`).
8. **Nothing is lost.** No row was deleted or flagged. If the file was wrong, the next complete release repairs everything by itself (flags clear when the rows return, `mig/20261201070240_withdrawn_appointments.sql:84-87`).

The layers, in one sentence each: tolerant settings, file checks, completeness check, SQL threshold, soft flag (reversible), visible alert, and tests that pin all of it. Each section below is one of them, with its real example.

---

## Part 2 — Concepts

### Guard thresholds: the 10% register check and the 1% withdrawn check (also called: circuit breaker, sanity limit, blast-radius limit, kill switch)
- In plain English: A guard threshold is a limit on how much one run is allowed to change. If a run would change more than the limit, it refuses and changes nothing. It turns "a wrong file silently rewrites the site" into "a wrong file is refused and someone is told".
- How SBR Success uses it: two guards, same shape, both inside database functions. (1) Register presence: `set_register_presence` raises if more than `p_max_absent_share` of the practitioners currently on the register would become absent, default 0.10 (`mig/20261124144825_register_presence.sql:60-83`; `etl/config/settings.py:11`). (2) Withdrawn appointments: `mark_withdrawn_appointments` raises if more than `p_max_share` of the current appointments would be newly flagged, default 0.01 (`mig/20261201070240_withdrawn_appointments.sql:71-82`; `settings.py:18`). Both raise *before* writing, take the share as an argument (so it is a setting, not a constant), validate that the share is between 0 and 1, and put only counts in the message. The comparison is "strictly greater than": a result exactly at the limit passes (pinned by test `P823`, `docs/plans/30-deregistered-practitioners.md:783`). A share of 0 is the emergency stop for the withdrawn step: nothing new is flagged, rows that return are still restored (`settings.py:16-17`).
- Why we chose it: the failure it prevents is the worst one for a weekly job: a broken file that "succeeds". The guard sits in SQL, not only in Python, so no coding mistake in the ETL can skip it. Trade-off: a genuine large change is refused too, and keeps being refused every run until a person raises the limit (`docs/plans/32…md` section 6.2, "A genuine large change keeps tripping"). The alternative, no guard, was ruled out by the brief itself.
- Interview answer: "Both our weekly steps that change visibility have a threshold guard inside the database function: raise before writing if more than a set share of rows would change. It's a setting with a safe default, the message carries counts only, and a limit of zero is the emergency stop."
- Related terms to learn next: Circuit breaker, Defensive programming, Invariants, Blast radius.

### Choosing a limit from real data (also called: threshold tuning, measuring the margin, evidence-based limits)
- In plain English: A limit that is too tight raises false alarms every week; one that is too loose lets a broken file through. The honest way to choose is to measure two things on real data: the biggest *normal* change and the smallest *failure* you must catch. Then put the limit between them and write down the margins.
- How SBR Success uses it: the plan measured both ends on the real 23 November file and the test copy. For the withdrawn limit: normal churn 0.09%; the real churn over ten weeks 0.38% (276 of 73,580); ASIC withdrawing 500 rows 0.65%; all pass. A missing 21 days is 1.36%, a missing 30 days 1.81%, one missing month 2.89%, half the file 49.9%, one missing appointment type 42.0%, SBR rows only 90.8%; all trip. So 1% sits 2.6 times above the biggest real change and 1.8 times below the smallest failure that must trip; an earlier suggestion of 2% was shown too lenient because 1.81% would have slipped under it (`docs/plans/32…md:503-535`). For the register limit: the test copy would flag 12 of 667 practitioners (1.8%), dev 28 of 690 (4.06%), and a file holding only the biggest sheet (NSW, 254 numbers) would flag about 63%; the default 10% sits well above the first two and far below the failure (`docs/plans/30…md:30,639`). The client then confirmed a 1% limit, kept configurable (`docs/plans/32…md`, section 0.1, Q2). The same real-file numbers became fast tests (`etl/tests/test_withdrawn_appointments.py:686-700`, `TC-R242`).
- Why we chose it: a limit nobody can justify gets "fixed" by raising it at the first false alarm. A table of measured scenarios lets anyone check the reasoning later. Trade-off: it needs real files and real database counts, and the evidence is a snapshot: a different shaped release can move the numbers.
- Interview answer: "We picked the limits by measuring: the largest normal weekly change on real data was 0.38%, the smallest failure we had to catch was 1.8%, so we set 1%, keeping it configurable. For the register check the real shares were 1.8% and 4%, against about 63% for a partial file, so we used 10%."
- Related terms to learn next: Anomaly detection, Baselines, False positives vs false negatives, Control limits.

### Knowing what a guard does not catch (also called: residual risk, honest limit, known gap)
- In plain English: Every guard has a blind spot. Writing the blind spot down turns it from a surprise into a decision.
- How SBR Success uses it: the plan states the limits of the 1% guard: a release missing only its last 7 or 14 days (0.49% and 0.96%) slips under it. The reason that is acceptable: those rows would be flagged and then restored automatically by the next complete release, and nothing is ever deleted. A file missing its oldest rows is mostly harmless because the flagging scope starts at the file's own earliest date; only rows on that first day can be flagged (measured: 28 rows, restored next release), kept as an open question for the client to accept (`docs/plans/32…md`, section 6.2 and decision D3b). The 0.75% alternative (catches 14 days, but only 2 times margin over the real churn) was offered and not taken (section 0.1, Q2).
- Why we chose it: honest margins let the client decide with eyes open. Trade-off: it makes the document longer and admits a gap; the reversibility of the soft flag is what makes the gap tolerable.
- Interview answer: "We documented what our 1% guard misses: a release missing only its last week or two would slip through. We accepted that because flags are soft and the next complete release restores the rows, so the worst case is a short-lived wrong count, not lost data."
- Related terms to learn next: Residual risk, Risk acceptance, Threat modelling, Reversibility.

### Apply versus shadow (log-only) switches (also called: dry run, report-only mode, feature flag, dark launch)
- In plain English: Shadow mode runs the whole step with real data but writes nothing; it logs what it would have done. You watch several real runs, check the log against what you expect, then flip a switch to make it real.
- How SBR Success uses it: the register presence step ships in shadow. `REGISTRY_PRESENCE_APPLY` defaults to false (`etl/config/settings.py:12,43`) and is sent as `p_apply`, whose SQL default is also `FALSE` (`mig/20261124144825_register_presence.sql:40,86`). Logs say `Register presence [shadow]` and use "would set false" wording (`etl/pipelines/register_presence.py:103-114`). The plan lists what to check before switching on: the log shows the file's date and no "skipped" line; the logged ids equal a read-only query of who would be flagged; the share is under 0.10; no person known to be registered is in the list; the units that leave the directory are the expected ones; then devops sets `REGISTRY_PRESENCE_APPLY=true` (`docs/plans/30…md:700-712`). To switch back off, set it to false; people already flagged stay flagged, because the flag is data. The withdrawn step is the deliberate exception: a project constraint ruled out a review phase, so it applies from the first release and has no on/off switch, only the share where 0 is the stop ("flagged deviation from the plan 30 pattern", `docs/plans/32…md`, decision D4).
- Why we chose it: hiding practitioners from the public site is visible and reputational; shadow mode gives real counts to compare with before any flag changes. Trade-off: deploying alone changes nothing until someone remembers to flip the switch; for the withdrawn step the trade went the other way (faster, no switch) and the safety was moved into the threshold and the soft flag.
- Interview answer: "New risky steps start in shadow mode: the same code and the same SQL function run with apply set to false and just log what they would change. We compared the log to read-only queries on real data, then turned it on with one setting. For one step we skipped shadow by decision and relied on the guard and a reversible flag instead."
- Related terms to learn next: Feature flags, Dry-run design, Canary release, Progressive delivery.

### File integrity checks (also called: input validation, pre-flight checks, fail-closed checks)
- In plain English: Before trusting a file enough to change data from it, check that it looks like the file you expect: right sheets, right columns, sensible dates, no duplicates. If any check fails, do not act on the file.
- How SBR Success uses it: for the register file (Series 4A): the Contents sheet and sheets `4A.1` to `4A.9` exist, header and required columns exist, there are numbers, none appear twice across sheets, all are digits only, there is exactly one "updated to" date, it is a real date, not in the future and not older than the newest date already recorded (`etl/pipelines/register_presence.py:63-100`). For the appointments file: sheet named "Data set", the required columns, at least one loadable row, a readable Released date (not later than today plus one day, to absorb time zones) and Data-to date (not in the future, not after the Released date) (`etl/pipelines/withdrawn_appointments.py:93-114`; constants `etl/config/settings.py:119-135`). A release older than the newest stamped one is refused; the same release again passes (`withdrawn_appointments.py:117-121`). The messages name sheets, columns, counts and dates, never a person or a company. Any failure ends in one error line and "nothing changed". The register check does not test the file's size because "the SQL guard ... already refuses any file that would flag more than the allowed share, which is stricter" (`register_presence.py:66-67`); the plan dropped a duplicate size check for the same reason (`docs/plans/30…md:31`).
- Why we chose it: the SQL guard knows how many rows change but not whether the file makes sense; the Python checks know the file's shape but not the table. Together they cover both. Trade-off: the checks encode ASIC's current layout, so a legitimate layout change makes the step refuse until the constants are updated (the load itself still runs).
- Interview answer: "Before any step that changes visibility, we validate the file's shape: sheets, columns, duplicates, digit-only numbers and a single sane as-of date that's not older than what we've already recorded. A failed check means we don't call the function and log one error line."
- Related terms to learn next: Fail closed vs fail open, Schema validation, Preconditions, Data contracts.

### Completeness checks before an inferring step (also called: reconciliation counts, sent vs saved, preconditions)
- In plain English: "This row is missing from the new file" only means "withdrawn" if we really loaded every row the new file had. So the loader counts what it sent against what came back saved, and the step that infers absence only runs on a complete load.
- How SBR Success uses it: `LoadCompleteness` counts rows dropped for a missing id and fact batches that saved fewer rows than sent; `complete` is true only if both are zero (`etl/pipelines/withdrawn_appointments.py:45-71`). An incomplete load ends in an alert naming the counts and no function call (`withdrawn_appointments.py:164-168`). The plan explains why: a failed batch leaves its rows with the old stamp, so flagging would hide them (`docs/plans/32…md`, section 6.1, check 8). The next complete run stamps them and the step then runs normally.
- Why we chose it: it turns "the load might have partly failed" into a yes or no before a step that changes visibility. Trade-off: one failed batch pauses withdrawal for the week even if the rest was fine.
- Interview answer: "Before we infer that a row was withdrawn from it being missing, we prove we loaded everything: rows sent equals rows saved in every batch and no row was dropped for a missing id. If not, we skip the step and say so."
- Related terms to learn next: Preconditions, Row-count reconciliation, Two-phase processing, Data completeness.

### Soft flags versus deletes, and keeping history (also called: soft delete, tombstone, mark-and-sweep, reversible change)
- In plain English: A delete cannot be undone and loses the story. A soft flag keeps the row and adds a note ("withdrawn from this release"). Readers ignore flagged rows, but the data is still there for investigation and for restoring.
- How SBR Success uses it: two soft flags. Appointments: `withdrawn_release` (a date, NULL means current); the function "Never deletes" (`mig/20261201070240_withdrawn_appointments.sql:5-6,100`). Practitioners: `is_on_asic_register` (a boolean, default TRUE), separate from the admin's own visibility switch (`mig/20261124144825_register_presence.sql:4-5,16-19`). A returning row or person is restored automatically (`...withdrawn_appointments.sql:84-87`; `set_register_presence`). The plan compared the alternatives: a hard delete plus a backup table was rejected because the client chose a soft flag, a returning row would come back with a new `appointment_id`, and the one existing delete had needed a guarded one-off migration per row; a boolean `is_withdrawn` was rejected because a date also says *which* release dropped the row (`docs/plans/32…md:117-122`). The practitioner flag is a boolean because "is this person on the register now" has no release history to keep (same table).
- Why we chose it: removing data from a public statistics site is hard to defend if wrong; flagging is cheap to reverse. Trade-off: every reader must remember to exclude flagged rows, which cost a 29-object rebuild (see next entries), and the flagged rows still take space.
- Interview answer: "We never delete ASIC appointments or hide-by-deleting practitioners. A release date column on appointments and a boolean on practitioners mark them as gone, readers skip them, and a row that reappears in a later release is restored automatically. It kept history and made the change reversible."
- Related terms to learn next: Soft delete, Tombstone records, Audit trail, Event history.

### Release stamps and "current" rows (also called: last-seen stamp, version stamp, `last_seen_release`, `fact_appointments_current`)
- In plain English: To find rows that vanished, you must know which rows a release contained. So every row loaded is stamped with that release's date. Rows whose stamp is older than the newest release, within the release's dates, are candidates for "withdrawn". One view then defines "current" for everyone.
- How SBR Success uses it: the loader adds `last_seen_release = <Released date>` to each fact row in its normal upsert, only if the pre-load checks passed and a stamp was allowed (`etl/pipelines/asic_appointments.py:324-325`; decision in `withdrawn_appointments.py:124-145`). The SQL function accepts a release only if it is the newest stamped one (`mig/20261201070240_withdrawn_appointments.sql:63-69`), flags current rows dated within the release's range (first loaded date to Data-to) that it did not stamp (`...:89-93`), and restores previously flagged rows stamped with it (`...:84-87`). Rows outside the date range are never touched, because the release says nothing about them (decision D8). `fact_appointments_current` is `withdrawn_release IS NULL`, and every statistic reads it (`...:24-34`; 29 objects rebuilt in `mig/20261201071006_appointment_readers_current.sql`). The "newest release" is read from the stamps themselves (`max(last_seen_release)`), so no new table is needed (decision D7). Loading the same release twice changes nothing; an older release stamps and flags nothing.
- Why we chose it: the stamp is written inside the load the ETL already does, and "current" is one view, so a rule change moves every page together. Trade-off: a stamp column on the biggest table, and one more stamp-dependent step; rows loaded before stamping began have `NULL` and are treated as "not in this release" until they are seen again.
- Interview answer: "Each row carries the release date it was last seen in. A guarded function flags current rows in the release's date range that the newest release didn't contain, restores returning rows, and one view, fact_appointments_current, is what every statistic reads."
- Related terms to learn next: High-water mark, Change data capture, Versioned rows, Single source of truth.

### Reconciling our figures against the source file (also called: tie-out, data reconciliation, clean-load comparison)
- In plain English: Reconciling means computing the same number two ways and checking they agree: once from ASIC's file directly, once from our database. If they differ, something is wrong in the data or the logic, and the difference tells you where.
- How SBR Success uses it: three kinds. (1) Against the file: the test `TC-R240` reads a release file with the loader's own rules and prints the expected figures without touching any database; for the 23 November file: 77,166 rows after de-duplication, 7,025 SBRs started, 71,958 appointments excluding plans (`etl/tests/test_withdrawn_appointments.py:867-897`, run by setting `ASIC_SERIES_1_2_FILE`; numbers in `docs/plans/32…md:27-28,463-465`). The plan compares three options and shows that flagging the backlog makes the website equal "the clean load" (71,958) while a forward-only approach would leave 72,234 (`docs/plans/32…md:463-465`); the client chose flagging so "the figures match ASIC's file". (2) Within the database: the statistics review ties state totals, division totals and group totals back to the national figure, the financial-year chart sums back to the headline (70+448+1,427+2,932+1,719+211 = 6,807), and the outcome bar parts sum to the total, all with a gap of zero (`docs/findings/Statistics-Page/02-statistics-page-query-verification.md:86-100`). (3) After release: "the public cards against numbers computed from the same ASIC file" and the log summary line are the post-deploy checks (decision D11).
- Why we chose it: statistics are the product; being able to say "our number equals the regulator's file" is the trust claim. Trade-off: reconciliation needs the original file and the loader's own counting rules replicated in the check, so the check itself must be kept in step with the loader.
- Interview answer: "We tie our figures to the source: a test computes the expected counts straight from ASIC's file with the loader's rules, and we compare to what the site shows. Inside the database we tie sub-totals to national totals and expect a gap of zero."
- Related terms to learn next: Data reconciliation, Tie-out checks, Checksums, Golden-file tests.

### Tracing a difference of one SBR to a stale row (also called: root-cause analysis, data forensics, natural-key lookup)
- In plain English: When our count is one higher than the source's, you do not guess. You find which row is extra, prove why it is extra, and decide how to remove it without touching anything else.
- How SBR Success uses it: the record shows two documented facts and the reason they matter. First, the file had 7,025 SBRs (7,026 rows, because one joint appointment shared by two practitioners counts once), production showed 7,025, and dev reached 7,025 only after one stale SBR row was removed there by hand (`docs/plans/32-withdrawn-asic-appointments.md:28,30`). Second, a migration records why such a row exists: a Restructuring appointment that ASIC had "removed from its published data after our 17 Aug load". The loader only inserts and updates, so the row stayed behind (`mig/20261107160845_remove_stale_restructuring_acn_083143382.sql:3-7`; the plan notes "The repo documents the gap", `docs/plans/32…md:26`). The fix in that migration found the row by *natural key* (company number, appointment type, date), never by `appointment_id`, "because ids differ between environments" (`...sql:9-11`). The plan then names the cost of that approach as a reason to build the general mechanism: the one existing delete "needed a guarded one-off migration per row" (`docs/plans/32…md:119`). Once the withdrawn step ships, production's "excluding plans" figure falls by its roughly 68 leftovers and matches the file (`docs/plans/32…md:63,468`). I did not find a written step-by-step of how the first one-SBR gap was spotted; the chain above is what the repo records.
- Why we chose it: a row identified by what it *is* (company, type, date) can be found in any environment. A difference of one is the smallest signal you can get that a rule is missing, and it is what justified the larger feature. Trade-off: the one-off fix needed care and a human decision, one row at a time.
- Interview answer: "Our SBR count was one above the regulator's file. We traced it to a Restructuring row that ASIC had later removed and our loader, which only upserts, never deleted. We removed that one row by natural key in a guarded migration, then built the soft-flag step so this class of difference fixes itself."
- Related terms to learn next: Root-cause analysis, Natural keys across environments, Idempotent fixes, Change detection.

### Environment drift between dev and production (also called: config drift, environment parity, "works on dev")
- In plain English: Dev and production are supposed to be the same, but they drift: different data, different settings, different migration state, different plan limits. Safe changes assume nothing about an environment you have not looked at.
- How SBR Success uses it: the plans record the drift they found instead of assuming it away. Production held about 68 leftover appointments and dev about 70 (72,026 against 72,028 where a clean load has 71,958, both measured by the owner; `docs/plans/32…md:30`). The plan says the state of dev and production was "not read" and that whether production had applied the register-presence migrations "is not known" (`docs/plans/32…md:358`); open questions ask whether any leftover rows fall outside the release's dates (O2) and how many practitioners dev and production hold against an unseen hosted row limit (O3, `docs/plans/32…md:854-855`). Settings differ per stage on purpose: archiving is on for production only because "dev's Supabase is on the Free plan" (`etl/config/settings.py:49-52`); the same limit key must exist in *each* stage's secret or the ETL task will not start (`ias/lib/constructs/etl.ts:110-135`, comments). Migrations are never edited once applied anywhere ("never edit a migration applied on dev or production", `docs/specs/32…md:543`). The ETL tolerates a database that has not received the migration yet: it detects the missing column and runs the old way (section 02, "Tolerating a column that is not there yet").
- Why we chose it: most data incidents begin with "it worked on dev". Writing *known*, *measured* and *not known* separately stops guesses becoming facts. Trade-off: more documentation and more open questions before work starts.
- Interview answer: "We treat environment drift as data, not an assumption: we measured the leftover rows on each environment, recorded what we could not read, and made code tolerate a database that is a migration behind. Settings that differ by stage are secrets per stage, and a missing key stops the task from starting rather than silently using a default."
- Related terms to learn next: Environment parity, Configuration drift, Twelve-factor app, Migration state.

### Read-only evidence and rehearsal before touching data (also called: dry run on a copy, `BEGIN READ ONLY`, scratch database, rolled-back transaction)
- In plain English: Before running anything that changes data, prove what it will do on a copy or in a read-only session, then throw the proof away. The real database is only touched by the reviewed migration.
- How SBR Success uses it: the plans state their method. Real databases: only `SELECT` and `EXPLAIN`, every statement inside `BEGIN READ ONLY ... ROLLBACK`, no temporary object, no write, connection details read at run time and never printed, scratch exports deleted afterwards (`docs/plans/32…md:13-15`). Rehearsals: a local Docker database, every statement in `BEGIN ... ROLLBACK`, with synthetic fixtures (`docs/plans/30…md:15-16,380`); a `pg_dump` of the local database into a scratch database for suite runs (`docs/plans/27-practitioner-display-name.md:573`, `docs/specs/28…md:1081`). The real-file tests protect themselves too: `TC-R241` and `TC-R242` run only with the file named, a local-database flag and a localhost address, and refuse any other host (`etl/tests/test_withdrawn_appointments.py:11-12`). Fixtures use invented names ("RP Alpha" and similar), never real company names (`supabase/tests/database/register_presence.test.sql:26-45`).
- Why we chose it: the safest query is one that cannot write. Trade-off: slower and more ceremonial than "just run it", and a local database may lack the newest migrations (the plan notes the three it lacked).
- Interview answer: "We investigate production only with read-only sessions that are rolled back, rehearse writes on a local copy inside rolled-back transactions, and make our real-file tests refuse any database that isn't localhost."
- Related terms to learn next: Read-only transactions, Test data management, Data masking, Staging environments.

### Safe one-off data fixes: check first, guard, refresh, undo (also called: data patch, hotfix migration, guarded delete, idempotent fix)
- In plain English: Sometimes one row has to be fixed by hand. A safe one-off has five parts: a read-only check that shows what will change, a guard that refuses if reality differs from the check, the change itself, whatever refresh makes it visible, and a way back.
- How SBR Success uses it: `mig/20261107160845_remove_stale_restructuring_acn_083143382.sql` is the template. The row is found by natural key. A `DO` block counts matches: 0 matches is a notice and nothing is deleted (the normal case on an environment that never had the row); exactly 1 is deleted and the stored view refreshed; 2 or more is a warning and nothing is deleted, with no error so the migration push carries on, because "a second practitioner or industry on the same company, date and type would need a human decision". It is safe to run in any environment and more than once. It refreshes `v_practitioner_stats` with the same statement the refresh function runs, "so it never depends on is_admin() or function grants", and only when one row was deleted; plain views need nothing; the business-type snapshot needs a manual admin refresh, which the header says outright (lines 1-60). A backup table is *not* part of our practice: the plan weighed "hard delete plus a backup table" and rejected it in favour of soft flagging (`docs/plans/32…md:119`), and no migration in the repo creates one. The undo for the soft-flag feature is a later migration: a one-line `UPDATE ... SET withdrawn_release = NULL` shipped together with the ETL change reverted (or the share set to 0) so the next run does not flag again; and a full structural rollback recreating the 29 readers (`docs/plans/32…md:360-368`, section 3.9).
- Why we chose it: a data fix that runs through the normal deploy is reviewed, repeatable and recorded, and a guard makes it safe in environments you have not looked at. Trade-off: each such fix is slow and manual; that cost is what the withdrawn step removes for this whole class.
- Interview answer: "Our one-off data fix finds the row by natural key, deletes only when exactly one row matches, does nothing with a notice or warning otherwise, refreshes the stored view only if it deleted, and documents the manual follow-up. Undo is a later migration, and for the soft-flag feature the quick undo is one UPDATE that clears the flags."
- Related terms to learn next: Idempotent migrations, `DO` blocks, Data backfills, Rollback plans.

### Alerts that are visible without failing the run (also called: soft failure, non-blocking alert, error budget, exit-0 alerting)
- In plain English: A refused safety step is not a crash. The data did load. So the run should end "successfully" but make noise, so a person sees it. Failing the whole run would also stop other things that should still happen.
- How SBR Success uses it: the steps "never raise" and end with exit code 0, and write one error line with a fixed phrase (section 02). The notifier Lambda searches the ETL log for those phrases and posts a red message to the alerts channel: "The ETL run finished, but the register presence step was refused. No practitioner was hidden or restored; every flag is as it was before this run", with the quoted log lines, what to check and a link to the logs (`ias/lambda/notifier/index.js:416-470`; phrase lists at 36-51). The exit code matters for a second reason: the website's page revalidation fires only on `ECS Task State Change` with exit code `0` (`ias/lib/constructs/etl.ts:207-221`), so exiting 1 on a refusal would also freeze the new data's pages (the plan lists this as a code-confirmed fact, `docs/plans/32…md:31`). The message text tells the reader the safe action: check the file first, raise the limit only if the change is real, and "the next ETL run uses it, no deploy needed". Honest limit stated in the plan: the alert is "a small section on a green message" unless it has its own alert (decision D10), which is why a separate red alert was added.
- Why we chose it: the person on call needs to know *what happened and what to do* without opening logs, and the site must keep updating. Trade-off: success no longer means "everything happened", so the alert phrases are an interface that must be kept in step (section 02, "Stable alert phrases").
- Interview answer: "When a safety step refuses, the ETL still exits 0, because the data loaded and the site's revalidation only runs on a clean exit. A log-based alert posts a red Slack message that says what did not happen, quotes the counts, and says whether to check the file or raise the limit."
- Related terms to learn next: Log-based alerting, Alert fatigue, Runbooks, Severity levels.

### Secrets and settings outside the code (also called: secrets manager, environment variables, twelve-factor config, least-privilege secrets)
- In plain English: Passwords, keys and tunable limits do not belong in the repository. They live in a secret store and reach the program as environment variables when it starts. That also means you can change a limit without deploying new code.
- How SBR Success uses it: the code reads everything from the environment through one typed settings class (`etl/config/settings.py:32-63`). In the cloud, the ETL container gets `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `REGISTRY_PRESENCE_APPLY`, `REGISTRY_MAX_ABSENT_SHARE`, `APPOINTMENTS_MAX_WITHDRAWN_SHARE`, `ASIC_ARCHIVE_STAGES` and `ASIC_ARCHIVE_KEEP` as secrets from AWS Secrets Manager; only `STAGE` and the region are plain values (`ias/lib/constructs/etl.ts:107-135`). Each limit's comment says what it means and what to do: "Add this key ... in EACH stage before deploying there, or the ETL task fails to start", "Read at each task start, so a new value needs no deploy". The container runs as a non-root user with a read-only root filesystem (`etl.ts:100-101`); the old revalidation secret was removed from the container "for security (handled by Lambda)" (`etl.ts:137`). Local use is a `.env` file that is git-ignored, with `.env.example`/`.env.sample` files committed containing names only (`.gitignore:18-19`, `etl/.env.example`, `supabase/.env.sample`). Migrations run in a build job inside AWS, so "the database URL never leaves AWS", under an assumed role that can start that build and nothing else (`.github/workflows/deploy-migrations.yml:3-5`; section 03). The service-role key is never logged; storage helpers log only bucket and status (`etl/core/supabase_service.py:150-152`). Real company names never go into the repo; fixtures use invented names (workflow rule).
- Why we chose it: a leaked repository must not leak the database, and operations must be able to raise a limit during an incident without a code change. Trade-off: settings live in two places (the code default and the secret), and a missing key in one environment stops the task from starting (a loud failure we accepted over a silent default).
- Interview answer: "Secrets and limits come from the environment, populated from Secrets Manager per stage. A wrong limit can be changed without a deploy, the repo contains only example files with names, and migrations run inside the cloud so the database address never reaches a laptop or a workflow log."
- Related terms to learn next: Secrets rotation, Twelve-factor config, Least privilege, OIDC role assumption.

### Tests that pin the safety behaviour (also called: safety tests, phrase pin tests, characterisation tests)
- In plain English: Safety logic that is not tested stops being safe the first time someone edits it. So the guard values, the alert wording, the "nothing was changed" promises and the privileges are asserted in tests that fail if they move.
- How SBR Success uses it: the withdrawn step has 54 pytest functions with ids like `TC-R220` to `TC-R243`, written to the plan's cases (`etl/tests/test_withdrawn_appointments.py:10`); `TC-R243` pins the alert phrase and checks every refusal writes exactly one ERROR line starting with it (`:808-861`). Fast stand-ins reproduce the measured threshold scenarios (normal churn passes, a missing 30 days trips) (`:686-700`). The SQL function has pgTAP tests for its errors, restores, flags and privileges (`supabase/tests/database/withdrawn_appointments.test.sql`: 78 planned assertions per the plan; privilege checks at 471-494). Boundary behaviour is tested too: a share exactly at the limit passes, a NULL, negative or above-1 share raises (`docs/plans/30…md:782-791`). The plan says "automated tests carry the safety" because there was no production access to check by hand (constraint OC3).
- Why we chose it: without production access, tests are the only reliable proof. Trade-off: many tests (the plans count 78 pgTAP, 42 pytest cases, 8 vitest cases for one ticket) and the phrase tests couple the code to the alert wording on purpose.
- Interview answer: "We pin the safety promises with tests: the threshold boundary, the exact alert phrase, 'nothing changed' on every refusal, and the function's privileges per role. Because we couldn't touch production, the tests were the evidence."
- Related terms to learn next: Boundary-value testing, Characterisation tests, Contract tests, Test-first development.

---

## Part 3 — Quick reference

- **The layers a file passes:** tolerant settings, file integrity checks (Python), completeness check (load), SQL guard (threshold), soft flag (reversible), visible alert (exit 0), tests that pin all of it.
- **The two guards:** register presence 10% (`REGISTRY_MAX_ABSENT_SHARE`, default 0.10) with a shadow switch (`REGISTRY_PRESENCE_APPLY`, default false); withdrawn appointments 1% (`APPOINTMENTS_MAX_WITHDRAWN_SHARE`, default 0.01), no shadow, 0 = emergency stop.
- **How to choose a limit (what we did):** measure the biggest normal change and the smallest failure that must trip on real data, put the limit between them, keep the margins in a table, make it a setting, record what it will not catch.
- **Before switching a step from shadow to apply:** log shows the file's date and no "skipped"; logged ids equal a read-only query; share under the limit; known-registered people are not in the list; the affected units are the expected ones.
- **If the red alert appears:** check the file first; raise the limit in the stage's secret only if the change is real (no deploy needed); for "migration not applied?" check the migrate job; for "failed its checks", "load incomplete" or "failed unexpectedly" the next run tries again (`ias/lambda/notifier/index.js:436-470`).
- **A safe one-off fix:** natural key, read-only count first, delete only if exactly one row, refresh what is stored, note manual refreshes, no backup table by our rules, undo as a later migration.
- **Deliberately not used (and the trade-off):**
  - *Hard delete plus a backup table:* we keep the row in place with a flag instead. History stays in the table and no restore job is needed, at the price of every reader having to exclude flagged rows.
  - *A shadow phase for the withdrawn step:* skipped by a project constraint. The guard and the reversible flag carry the safety; the cost is no observation period before the first real flags.
  - *A separate on/off switch for the withdrawn step:* the share setting already provides an emergency stop at 0, so a second setting would add code for nothing.
  - *Failing the ETL task on a refusal:* we exit 0 so page revalidation still runs; the alert phrase and the Slack message carry the news instead.
  - *A size check on the register file in Python:* the stricter SQL guard already does it, so a second check would be duplicate logic.
- **Pointers for deeper reading:** `docs/plans/32-withdrawn-asic-appointments.md` (sections 0, 1.2, 3.9, 6, 7), `docs/plans/30-deregistered-practitioners.md` (D2 to D4, section 7), `mig/20261107160845_remove_stale_restructuring_acn_083143382.sql` (the guarded one-off), `docs/findings/Statistics-Page/02-statistics-page-query-verification.md` (tie-outs).


---

# 05 — The service layer and how we test the backend

Source: `/home/rohankarmacharya/Documents/sbr-stats-monorepo`, `origin/main`, commit `a63750a9` (merge of PR #1241, 2026-12-10), read read-only through a copy outside the repo. Paths are repo-relative; `file:N` = line checked at that commit. `api/` = `frontend/src/lib/api/`, `mig/` = `supabase/migrations/`. Backend only: pages and components appear only where they show how a service result is used. No database was connected to.
Remember the shape of this layer: the website's pages never talk to Supabase directly. They call small service objects (`practitionerService`, `firmService`, `statsService` and so on) that hold the data rules. The services in turn call tables, views and SQL functions. The tests then sit at three levels: SQL (pgTAP), Python ETL (pytest) and the services (vitest).

---

## Part 1 — One page's data, from request to result

The firm profile page (`frontend/src/app/(client)/firms/[slug]/page.tsx`) is a good single example, because it touches most of the rules in this section.

1. **Build time.** The page declares `export const revalidate = 604800` (one week) and a `generateStaticParams` that asks `firmService.getAllSlugs()` which addresses to build (`page.tsx:17,23-29`). The sitemap asks the same function (`frontend/src/app/(client)/client/sitemap.ts:12`).
2. **`getAllSlugs`** reads the firm "success-rate cut-off" from `db_config_table`, reads `v_firm_group_stats` for published firms at or above the cut-off, then drops any firm unit with no listed practitioner (`api/firm/index.ts:422-447`).
3. **A visitor opens an address.** The page calls `firmService.getBySlug(slug)`. The service reads the cut-off, reads the firm unit with `.single()`, then counts that unit's listed practitioners from the stored view `v_practitioner_stats` (`api/firm/index.ts:231-273`).
4. **Not found.** If the unit has no listed practitioner, the service returns `fail("not found", "PGRST116")`. The page sees that code and calls Next's `notFound()` (a 404) (`page.tsx:126-141`). Any other error is rethrown, so the page build fails loudly instead of caching a guess (`page.tsx:178-192`).
5. **Row cap.** Every read that could return the API's maximum of 1,000 rows runs `assertUnderRowLimit(...)`, which throws rather than show a possibly cut-short list (`api/firm/index.ts:54,93,201,357`).
6. **After the weekly ETL.** The pages carry a one-week cache. When the ETL exits cleanly, a rule in AWS calls a Lambda that tells every running web container to drop its page cache and then clears CloudFront, so the new data shows (`ias/lib/constructs/etl.ts:207-221`; `frontend/src/app/api/revalidate/route.ts:3-8`: "without this call a container would keep serving pre-ETL data for up to a week").

That is the whole pattern: **rules in the service, tables and views below it, pages above it that only decide what to show.**

---

## Part 2 — Concepts

### The service layer pattern (also called: data access layer, API layer, repository, business-rules layer)
- In plain English: A service layer is a set of functions between the pages and the database. Pages ask for "the leaderboard" or "this firm"; the service knows which view to read, which filters make a record public, and what counts as "not found". Rules live in one place instead of being copied into every page.
- How SBR Success uses it: `frontend/src/lib/api/` has one folder per area (`practitioner`, `firm`, `stats`, `industry-groups`, `business-types`, `auth`, `users`, `lead-requests` and others), each exporting an object like `practitionerService` with methods such as `getAll`, `getBySlug`, `getLeaderboard`, `getAllSlugs` (`api/practitioner/index.ts:37-579`). The rules inside are the product's rules: a practitioner is shown only when `is_listed` is true, the success rate is at or above the configured cut-off, and the practitioner has at least one SBR (`practitioner/index.ts:259-270`). The firm service adds that a firm unit with no listed practitioner "is not a public page, whatever its SBR count" (`firm/index.ts:60-65`). Pages only call these methods; the same `getAllSlugs` feeds both the static-page list and the sitemap.
- Why we chose it: the same rule is needed on a directory, a profile, a sitemap and a count; changing it in one place changes all of them, and it can be tested without rendering anything (see vitest below). Trade-off: a service is plain TypeScript running in the app, not a protected server; it is a place for *rules*, not for *security* (next entry).
- Interview answer: "Pages never query the database; they call small service objects that own the rules: what's public, which cut-off applies, what's not found, how big a read may be. Because the rules are in plain functions, we test them directly with mocks, and the sitemap and the pages can't disagree."
- Related terms to learn next: Repository pattern, Separation of concerns, Anti-corruption layer, Facade.

### The service layer is not the security boundary (also called: client-side data access, public key, row-level security as the gate)
- In plain English: The services use the same public client the browser uses, so anything they can do, a visitor with the public key can also do directly. The thing that actually decides who may read or write is the database: row-level security and grants.
- How SBR Success uses it: the client is `createBrowserClient(NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY)` in `frontend/src/lib/supabase/client.ts:3-6`, exported as `supabase` and imported by every service (`frontend/src/lib/supabase.ts`). A comment in the display-name service says so: "the admin-only RLS policy on the table is the guard" (`api/practitioner/index.ts:493`). Admin-only service functions add their own checks for the user experience (`api/auth/guards.ts`), but the database repeats them (section 03).
- Why we chose it: one set of rules, enforced where nobody can bypass them. Trade-off: a mistake in a policy is a data leak, not a bug in one page, so policies and grants carry their own tests (pgTAP, section 03).
- Interview answer: "The service layer is for business rules and convenience, not security. It runs with the public key, so the real gate is row-level security in Postgres, and we test that separately by switching database roles."
- Related terms to learn next: Row-level security, Public vs service keys, Defence in depth, Trust boundaries.

### A uniform result wrapper (also called: result object, `ok`/`fail`, envelope, error as value)
- In plain English: Every service method returns the same shape: either data with a message, or an error with a message. Callers check one field instead of guessing between exceptions, nulls and strings.
- How SBR Success uses it: `ApiResponse<T>` is `{ message?, data?, error?, role? }` with helpers `ok(data, message)` and `fail(error, message)`; list reads use `QueryResponse` with `nextPage` and `totalCount` through `queryOk` (`api/response.ts:1-30`). Messages come from a constants file so wording is consistent (`frontend/src/lib/constants/response_message.ts`). The code uses three error policies, each on purpose: *throw* when a page must not be built from a guess (`getAll`, the slug lists, `getTrajectory`: `if (error) throw error`); *return `fail(...)`* when the caller can show or map the error (`getBySlug`, the update methods); and *return `ok([])` with an empty fallback* for optional statistics blocks where an empty section is better than a broken page (the period reads in `api/stats/index.ts:538-580`). An unexpected database error stays a thrown error: the row-limit test checks a timeout error "is not mistaken for a row-limit error" (`api/practitioner/__tests__/get-all-row-limit.test.ts:80-86`, `TC-V1470`).
- Why we chose it: predictable handling at the page, and the choice between "stop" and "degrade" is made once, next to the query. Trade-off: three styles to learn; and `ok([])` can hide an error from the user, so it is reserved for optional figures.
- Interview answer: "Services return a small result envelope, and each method picks its failure style deliberately: throw when a page mustn't be built from bad data, return a failure object when the caller can map it, and return an empty result for optional blocks."
- Related terms to learn next: Result type, Error handling strategies, Exceptions vs return values, Graceful degradation.

### Calling Supabase/PostgREST: select, filters, ordering and embeds (also called: query builder, `from().select().eq()`, PostgREST)
- In plain English: Supabase's JavaScript client builds an HTTP request to PostgREST by chaining calls: which table or view, which columns, which conditions, which order. PostgREST turns the request into one SQL query.
- How SBR Success uses it: a typical read is a chain: `from("v_practitioner_stats").select("*").eq("p_slug", slug).eq("is_listed", true).gt("sbr_initiations", 0).gte("sbr_success_rate", configData).single()` (`api/practitioner/index.ts:261-268`). Others use `.order()` and `.limit(...)` (`getLeaderboard`, `:354-371`), `.in(...)`, `.not("p_slug","is",null)` (`:522-528`), `.lt("appointment_date", beforeDate)` (`:297-299`), and embeds that join other tables inside the select string: `organisation:dim_organisation(organisation_name)` and `type:dim_appointment_type!inner(type_name)` (`:283-292`). Table and view names are not typed in each call; they come from one constants object, `DB_TABLES` (for example `APPOINTMENTS_CURRENT: 'fact_appointments_current'`, `frontend/src/lib/constants/database.ts:1-60`). Embeds are typed by hand because the client has no generated types: a small helper narrows them once (`api/practitioner/index.ts:30-35`).
- Why we chose it: no server code between the page and the database; the filters are visible at the call site. Trade-off: the query builder is a string-and-chain interface with weak types, so tests record the calls (see vitest), and the real work belongs in views and SQL functions.
- Interview answer: "We read data by chaining PostgREST filters from the Supabase client: table name from a constants object, columns, equality and range filters, ordering, and joins as embeds in the select string. Anything heavier than a filter lives in a view or a function."
- Related terms to learn next: PostgREST operators, Embedded resources, Query builder vs ORM, Generated types.

### Calling SQL functions with `rpc` (also called: remote procedure call, stored function call, parameterised read)
- In plain English: When a figure needs parameters (a date range, a list of industries), a view cannot take them. The service calls a SQL function by name and passes the arguments as an object.
- How SBR Success uses it: `getPivotData` calls `get_practitioner_pivot` with `start_date`, `end_date`, `is_active`, `min_success_rate`, and adds `p_industries` and `p_regions` only when the caller is filtering, "so the unfiltered call keeps the pre-filter signature" (`api/practitioner/index.ts:401-411`). Period reads pass the same period arguments to four lens functions through one helper `periodArgs(range)` (`api/stats/index.ts:107,538-560`). A function result is still chainable, so ordering is applied after the call (`.rpc(...).order("name")`). Function names are constants (`DB_RPC.GET_PRACTITIONER_PIVOT`, `database.ts:61-75`). The same `rpc` call is used for the stored-view refresh after admin writes (`practitioner/index.ts:479,506`; `firm/index.ts:576,604,629,695`).
- Why we chose it: the counting rules stay in SQL beside the data (section 03) and the website passes only arguments. Trade-off: a function and its call must agree on names and argument shapes; migration-parity tests and the optional-argument pattern protect that.
- Interview answer: "For parameterised figures we call Postgres functions through rpc, passing only the arguments that apply so older signatures keep working. It keeps the rules in SQL and the service thin."
- Related terms to learn next: PostgREST RPC, Function signatures and overloading, Optional arguments, API versioning.

### Reading a threshold from a config table (also called: runtime configuration, `db_config_table`, tunable limit)
- In plain English: Some numbers the business may want to change without a code release (a minimum success rate to be shown) live in a small table that admins can edit. The service reads the value at request time.
- How SBR Success uses it: `db_config_table` rows have a `module_name` ("Practitioner", "Firm") and a `value`; services read it with `.ilike("module_name", "Practitioner").maybeSingle()` and apply `value ?? 0` as the cut-off (`api/practitioner/index.ts:61-69,251-257`; `api/firm/index.ts:76-86`). The ASIC market counters use a different match: `.eq('module_name', ASIC_MARKET_COUNTERS_MODULE)`, and the constant's comment says "Always matched with eq, never ilike: an underscore is a wildcard under ilike" (`frontend/src/lib/statistics/constants.ts:75-76`; `api/stats/index.ts:694-713`). The counters also validate what they read: a figure returned twice is treated as missing, not "first wins", and an invalid value is skipped (`api/stats/index.ts:700-713`).
- Why we chose it: admins can change the cut-off in the admin site and every page follows. Trade-off: one extra read per request or build; and a match rule chosen carelessly (`ilike` with a pattern character) can match the wrong row, which is why the counters use `eq`.
- Interview answer: "Editable thresholds sit in a config table that services read at request time. Where the module name contains an underscore we match with eq, not ilike, because underscore is a wildcard in ilike."
- Related terms to learn next: Feature flags, Config as data, SQL `LIKE` wildcards, Single-row tables.

### In-memory filtering, sorting and paging after one read (also called: client-side pagination, full-list fetch)
- In plain English: Instead of asking the database for page 3 with filter X, the service fetches the whole practitioner list once, then filters, sorts and slices it in memory. It is simple, and the filters can use rules that are awkward in SQL.
- How SBR Success uses it: `practitionerService.getAll` calls `rpc get_practitioner_stats_by_industries` once, then applies search, success-rate, case-volume, plan-count, state, area, visibility and register filters as array filters, sorts with a shared function, and slices `from..to` for the page, returning `nextPage` and `totalCount` from the filtered list (`api/practitioner/index.ts:75-187`). The firm directory does the same in the browser (`api/firm/index.ts:68-103`).
- Why we chose it: a few hundred to a few thousand practitioners is small, so one read plus in-memory work gives instant filtering and exact counts. Trade-off: the whole list must fit under the API's 1,000-row cap, which is why the next entry exists, and the filters are written in TypeScript (so tests cover them: `admin-filter-combinations.test.ts`).
- Interview answer: "For lists of this size we fetch once and filter, sort and page in memory, which gives exact counts and flexible filters. The price is the API's row cap, so we guard it explicitly."
- Related terms to learn next: Server-side vs client-side pagination, Cursor pagination, Offset pagination, Memoization.

### The API row cap and silent truncation (also called: PostgREST `max_rows`, result limit, assertUnderRowLimit)
- In plain English: The REST layer returns at most 1,000 rows per request and does not say when it cut a longer result short. A list of 1,000 rows might really be 1,000 or might be the first 1,000 of more. Showing it as complete would be a quiet data bug.
- How SBR Success uses it: one constant and one function. `SUPABASE_MAX_ROWS = 1000`, documented as the hosted project's `max_rows` (read from the dashboard settings on 2026-10-01): "A read that returns this many rows may have been cut short, silently" (`frontend/src/lib/statistics/constants.ts:70-73`). `assertUnderRowLimit(label, rowCount)` throws when the count is at or above the limit, with a fixed message containing only the label and two counts, never row data (`frontend/src/lib/statistics/row-limit.ts:1-12`). It runs straight after the read and before any filter, search or paging (`api/practitioner/index.ts:84-86`), and on firm lists and histories (`api/firm/index.ts:54,93,201,357`) and the period reads (`api/stats/index.ts:538-560`). The tests prove the boundary: one row under the cap passes, at the cap it throws, over the cap throws, no filter is applied to a truncated list, and a database error is not mistaken for a row-limit error (`TC-V1467` to `TC-V1470`, `api/practitioner/__tests__/get-all-row-limit.test.ts:49-86`). At the database end the same limit is why the base period function has no public version: its all-time result is 3,871 rows (section 03).
- Why we chose it: a wrong-looking number is worse than an error page; throwing makes the problem visible the day the data grows past the cap. Trade-off: a result at the cap is refused until someone changes the design (page, aggregate or raise the limit); the alternative, silently showing the first 1,000, was ruled out.
- Interview answer: "PostgREST caps responses at 1,000 rows without telling you. We put a guard right after each large read that throws if the count reaches the cap, with a message that carries counts only, and we test the boundary at cap minus one, at the cap and above."
- Related terms to learn next: Silent data truncation, Pagination, Fail loudly, `Range` headers.

### Paging through a capped API: `.range()` loops and explicit `.limit()` (also called: pagination loop, keyset vs offset, bounded reads)
- In plain English: If you need more than the cap, you read in pages (rows 0 to 999, then 1000 to 1999, until a short page arrives). If you need only a few rows, you say so with a limit.
- How SBR Success uses it: `getIndustryStats` pages through SBR appointments and plans 1,000 at a time with `.range(from, from + step - 1)` until a page is shorter than the step (`api/stats/index.ts:760-790`). The firm detail read says `.limit(100)` and the leaderboard defaults to 50 (`api/firm/index.ts:300`, `api/practitioner/index.ts:349-371`). The ETL pages the same way against the same cap when it reads stored firms 1,000 at a time (section 02).
- Why we chose it: paging where the full set is needed, limits where only the top is shown, and the guard where the set should stay under the cap. Trade-off: three tools for one limit, each used where it fits; a paging loop issues several requests and holds the whole list in memory.
- Interview answer: "Where we truly need every row we page with range until a short page; where we need the top N we set a limit; and where the list should always stay small, we guard instead."
- Related terms to learn next: Keyset pagination, Offset cost, Streaming, Back-pressure.

### "Not found" rules (also called: 404 mapping, `PGRST116`, `maybeSingle`, absent vs error)
- In plain English: "This record does not exist or must not be public" is a normal outcome and must be told apart from "the database failed". A page should answer 404 for the first and fail loudly for the second.
- How SBR Success uses it: `.single()` returns error code `PGRST116` when zero rows match; `.maybeSingle()` returns null data instead. The practitioner profile answers "not found" for anyone the list would not show: not listed, below the cut-off, or no resolved SBR (`api/practitioner/index.ts:259-270`). The firm service returns `fail(RESPONSE_MESSAGE.FAIL.NOT_FOUND, "PGRST116")` for a unit with no listed practitioner, using the same code on purpose (`api/firm/index.ts:267-272`). The page maps that code to `notFound()` and rethrows anything else (`page.tsx:126-141,178-192`). A comment states the other half of the rule: "A failed read throws, so a page is never built or cached as 'not found' from a guess" (`firm/index.ts:267-268`). `getById` shows a fallback variant: if the stored view has no row, it reads the base table for a visible, on-register practitioner and returns zeroed figures, unless a cut-off is configured, in which case it answers not found (`practitioner/index.ts:190-248`). Tests pin the cases: a unit with no listed practitioner returns the not-found result and no data; one with a listed practitioner returns the firm; a unit with no SBR and no listed practitioner is also not found (`TC-V1450` to `TC-V1452`, `api/firm/__tests__/firm-not-found.test.ts:46-69`).
- Why we chose it: the public rule ("a profile exists only if it appears in the list") is the same one for the list, the profile and the sitemap. The "never cache a guess" rule matters because pages are cached for a week. Trade-off: the not-found decision costs an extra read (listed count) on each firm profile.
- Interview answer: "We separate 'absent' from 'failed'. A record that must not be public returns a not-found result with PGRST116, which the page turns into a 404; any real read error is thrown so a page is never built or cached as not found from a guess."
- Related terms to learn next: HTTP 404 vs 500, Null object pattern, Cache poisoning, Idempotent reads.

### Slug lists for the sitemap and static pages (also called: `getAllSlugs`, `generateStaticParams`, sitemap, static site generation)
- In plain English: To build public pages ahead of time and list them in the sitemap, the site needs the list of every address that should exist. That list must follow the same rules as the page itself, or the sitemap would advertise pages that answer 404.
- How SBR Success uses it: `practitionerService.getAllSlugs` reads only practitioners "the list shows (listed, above the cut-off, at least one resolved SBR)", de-duplicates the slugs and returns them (`api/practitioner/index.ts:511-533`). `firmService.getAllSlugs` reads published firms above the cut-off and removes units with no listed practitioner, using the same `hasNoListedPractitioners` helper as the profile (`api/firm/index.ts:422-447`). The firm page and the sitemap both call it (`page.tsx:23-29`, `sitemap.ts:12-13`).
- Why we chose it: one rule, three consumers (page, static build, sitemap). Trade-off: the slug list is only as fresh as the last build or revalidation, so data changes need the cache refresh (below).
- Interview answer: "The slug list uses exactly the filters the profile page uses, so the sitemap never lists a page that would 404, and the static build and the sitemap read the same function."
- Related terms to learn next: Static site generation, Sitemaps and SEO, Incremental static regeneration, Canonical URLs.

### Keeping one rule in one place, in SQL and in TypeScript (also called: single source of truth, shared helper, parity test, DRY)
- In plain English: A rule written twice will drift apart. So we write each rule once, name it, and make every use call the named piece; where a rule must exist in two languages, a test compares them.
- How SBR Success uses it: "listed" is `is_practitioner_listed` in SQL (section 03) and arrives in the service as the `is_listed` column, filtered with `.eq("is_listed", true)` in the directory, profile, leaderboard and slug lists (`api/practitioner/index.ts:203,265,357,526`). Where the rule must run on rows already in memory it exists once as `isCountedPivotRow`, "the same set the practitioners table shows", and treats a missing flag as listed so an older database still works (`api/practitioner/listed.ts:1-10`). The firm rule is `hasNoListedPractitioners` (`firm/index.ts:65`). Limits are constants: `SUPABASE_MAX_ROWS`, `RESOLVED_AFTER_DAYS = 70`, name and term limits in `frontend/src/lib/constants/*_limits.ts` and `business_types.ts`. The slug format matches a database CHECK, and the file says so: "migration-parity.test.ts fails if they drift" (`frontend/src/lib/validations/slug.ts:4-5`). A test even checks the services use the rule: "every column a loader filters on exists in the migrations" and `.eq("is_listed", true)` appears at least four times (`TC-V1434`, `api/practitioner/__tests__/register-migration-parity.test.ts:62-70`).
- Why we chose it: the directory count, the headline count and the sitemap must agree. Trade-off: a rule that lives in two languages needs a test to hold it together; the SQL version is the master.
- Interview answer: "Each rule has one definition and a name. 'Listed' is one SQL function surfaced as a column, with one mirrored TypeScript helper for in-memory rows. Where a rule exists in SQL and TypeScript, such as a name format, a parity test fails if they drift."
- Related terms to learn next: DRY, Single source of truth, Parity testing, Shared kernel.

### Admin writes: validate, guard, write, then refresh (also called: command methods, mutation, write-then-refresh)
- In plain English: Services also change data. A safe write checks the input, checks the rule that applies, writes, and then refreshes whatever stored copy readers depend on.
- How SBR Success uses it: `updatePractitionerActiveStatus` refuses to make a practitioner visible if they have left the ASIC register ("they stay hidden until they return"), reads the flag first and treats a failed read as "change nothing, so a visibility change is never made from a guess"; hiding always works and needs no read; after the update it calls `rpc refresh_practitioner_stats` (`api/practitioner/index.ts:448-482`). `updatePractitionerDisplayName` validates with a zod schema (`safeParse`), writes with `.upsert({...}, { onConflict: "practitioner_id" })`, never touching the source name, and refreshes the view (`:484-509`). Firm group changes call the same refresh (`api/firm/index.ts:576-695`). The zod rules take their limits from constants, and the display-name rule is mirrored by a database CHECK that a parity test compares (`display-name-check-parity.test.ts`).
- Why we chose it: the stored view is what the public reads; without the refresh the admin's change would not show until the next ETL. Trade-off: every write pays for a refresh (the whole stored view is rebuilt concurrently), and the refresh result is not checked by these methods.
- Interview answer: "Admin writes validate with zod, apply the business rule such as 'a practitioner off the register can't be made visible', write with an upsert, then call the refresh function so the stored view the public reads reflects the change."
- Related terms to learn next: Command vs query, zod schemas, Upsert, Cache invalidation on write.

### Caching from the backend's point of view (also called: page cache, revalidate, cache invalidation, ISR)
- In plain English: Public pages are built once and kept for a week, which is fast and cheap. But the data changes every Monday, so after the ETL the cached pages must be thrown away, or visitors would see last week's figures.
- How SBR Success uses it: one line of reason, then the mechanism. Pages carry `revalidate = 604800` (one week) (`page.tsx:17`); the revalidate route says "without this call a container would keep serving pre-ETL data for up to a week" (`frontend/src/app/api/revalidate/route.ts:5-8`). When the ETL task stops with exit code 0, an event rule triggers a Lambda that calls that route on each web container and clears CloudFront (`ias/lib/constructs/etl.ts:207-221`; manual equivalent `ias/Makefile:171-178`, `make invalidate`). That is also why a refused ETL safety step exits 0 (section 04). The stored view's refresh (previous entry) is the database-side half of the same problem.
- Why we chose it: pages are static for speed and cost; the cache is cleared by an event, not guessed by time. Trade-off: if the ETL exits non-zero, nothing is revalidated, and the "not found from a guess" rule exists so a failed read is never cached for a week.
- Interview answer: "Pages are cached for a week, so after the weekly ETL an event-driven revalidation clears the page and CDN caches. It only fires on a clean exit, which is why a soft refusal exits 0, and why we throw on read errors instead of letting a page cache a bad result."
- Related terms to learn next: Cache invalidation, ISR (incremental static regeneration), CDN invalidation, Event-driven architecture.

### Test-first: red, then green (also called: TDD, tests before code, failing test first)
- In plain English: Write the tests for the behaviour before the code. Run them and see them fail (red), which proves they can fail. Then write the code until they pass (green). A test that never failed proves nothing.
- How SBR Success uses it: plans state it as a step: "Write the tests first... Run `make test` and `vitest run`: every new case fails" (`docs/plans/23-asic-market-counters.md:555`, also `:362`; `docs/plans/22-licensed-field-group-headings.md:723,731`; `docs/plans/19-explorer-research-groups.md:319,421`). The pgTAP file for register presence says "Written BEFORE the three migrations are applied" (`supabase/tests/database/register_presence.test.sql:3`). Test cases carry ids that tie back to the plan: `TC-P###` (pgTAP), `TC-V####` (vitest), `TC-R###` (pytest) (`etl/tests/test_withdrawn_appointments.py:10`). The workflow is plan, spec, then implementation, each reviewed, with the tests inside the spec.
- Why we chose it: with no production access, tests are the evidence that a change behaves; writing them first stops them being shaped to fit the code. Trade-off: slower to start, and many tests (the plan for one ticket counted 78 pgTAP assertions, 42 pytest cases, 8 vitest cases).
- Interview answer: "We write the cases from the spec first, run them red, then implement until green. Each case has an id that traces back to the plan, so a reviewer can see every requirement has a test."
- Related terms to learn next: TDD, Red-green-refactor, Acceptance tests, Traceability.

### pytest with stand-ins for the database (also called: fake API, test double, in-memory PostgREST, monkeypatch)
- In plain English: The ETL talks to Supabase over HTTP. In tests we replace the HTTP functions with a fake that behaves like the real service, so the real ETL code runs and nothing leaves the machine.
- How SBR Success uses it: `FakePostgrest` replaces `requests.get/post` and enforces the real constraints (`dim_firm` unique name and slug), so a duplicate really fails (`etl/tests/test_registry_firm_slugs.py:3-5,60-80`). `FakeAppointmentsApi` extends it with the Series 1/2 tables, indexed upserts on their conflict columns, the newest-stamp read, and "a faithful, small copy of the rules of the SQL function `mark_withdrawn_appointments` (the SQL itself is tested in `supabase/tests/database/withdrawn_appointments.test.sql`)". It has failure switches: missing column, stamp read status or network failure, function refusal, a whole table failing, single fact batches failing or saving fewer rows than sent (`etl/tests/test_withdrawn_appointments.py:78-97`). Workbooks are generated in memory with `openpyxl`, with invented companies ("TW COMPANY n PTY LTD") and practitioners (`:13-14`). `caplog` and `monkeypatch` check logs and settings; `conftest.py` puts `etl/` on the import path (`etl/tests/conftest.py:1-9`). Run with `make test` in `etl/`. There are 157 test functions across five files.
- Why we chose it: failure paths (a failed batch, a refusal, a missing column) are almost impossible to trigger against a real project but easy with switches. Trade-off: the fake can drift from the real service, so important behaviours (unique violations, error code 42703) are copied in on purpose and the SQL function is tested separately with pgTAP.
- Interview answer: "We replace the HTTP layer with an in-memory fake of Supabase that enforces unique constraints and has switches for failures, so the real ETL classes run unchanged. The fake holds a small copy of the SQL rule, and the SQL itself is tested in pgTAP, so each layer has its own proof."
- Related terms to learn next: Test doubles (fake, stub, mock, spy), pytest fixtures, Failure injection, Contract tests.

### pgTAP database tests, from the service layer's point of view (also called: SQL tests, role-switching tests)
- In plain English: Some rules live only in the database: grants, policies, triggers, counting views. They can only be proved by running SQL as the roles that use them. pgTAP tests do that inside a transaction and roll it back.
- How SBR Success uses it: 51 files in `supabase/tests/database/`, run by `make test`. They check things no mocked test can: the grants (`has_function_privilege` for each role: `withdrawn_appointments.test.sql:471-494`), that `anon` and `authenticated` get error `42501` calling a restricted function (`register_presence.test.sql:322-328`), and the counting views' numbers on synthetic fixtures. The full pattern (BEGIN, plan, fixtures, assertions, finish, ROLLBACK) is in section 03. The service tests then rely on those proofs: a vitest case can assume the view's definition because a pgTAP file pins it.
- Why we chose it: access control and counting rules are what the website trusts most; they need a real database. Trade-off: they run only against a local database, so they are a manual `make test` step before a migration is pushed (workflow rule), not part of the vitest run. The workflows I read run `npm test` only for `ias/` (`.github/workflows/ias-checks.yml:39`); I did not find a CI step for pytest, vitest or pgTAP, so these suites are run by hand before merging (inferred).
- Interview answer: "Anything the database enforces, grants, policies, triggers and the counting views, is tested in pgTAP by switching roles and rolling back. The service tests can then mock the database knowing the real behaviour is pinned elsewhere."
- Related terms to learn next: pgTAP, `SET ROLE`, Test isolation by rollback, Contract tests between layers.

### vitest with mocks of the Supabase client (also called: `vi.mock`, `vi.hoisted`, call recording, mock chain)
- In plain English: To test a service without a database, replace the Supabase client with a stand-in that returns the answers you queue up and records every call. Then assert on the result and on which queries were made.
- How SBR Success uses it: the same trick appears in many files. `vi.hoisted` creates shared state (a queue of results, a list of calls); `vi.mock("@/lib/supabase", ...)` replaces the client with a `Proxy` whose methods return itself (so any chain `.from().select().eq()` works), records each call as text, and when awaited resolves with the next queued result; `single`/`maybeSingle` resolve directly; `rpc` returns its own queued results (`api/practitioner/__tests__/get-all-row-limit.test.ts:5-31`; `api/firm/__tests__/firm-not-found.test.ts:5-30`; `api/__tests__/withdrawn-appointments.test.ts:5-30`). Tests then assert on results and on recorded calls: for example the withdrawn-appointments test checks that the five loaders read `fact_appointments_current` and not `fact_appointments` by looking at the recorded `from:` calls (`api/__tests__/withdrawn-appointments.test.ts:36-37,114-170`, e.g. `TC-V1502`). 44 test files under `api/` use `vi.mock`. Vitest runs in the node environment on `src/**/*.test.ts` (`frontend/vitest.config.mts`). The mock queue is ordered, so a test names the order of reads in a comment ("getBySlug reads: the Firm config, the unit row, then the Practitioner config and the snapshot", `firm-not-found.test.ts:40`).
- Why we chose it: fast, deterministic tests of the rules (filters, not-found, row guard) with no network. Trade-off: a mock knows nothing about real column names or real PostgREST behaviour, so it cannot catch a misspelled column; that gap is closed by the parity tests and pgTAP.
- Interview answer: "We mock the Supabase client with a proxy that returns queued results and records every call, so tests assert both what the service returned and which tables it read. It's fast, and the things a mock can't know, like real column names, are covered by parity tests and database tests."
- Related terms to learn next: `vi.mock` hoisting, Test spies, Proxy objects, Mocking vs faking.

### Migration-parity tests (also called: SQL text assertions, schema contract tests, drift tests)
- In plain English: A vitest file can read the migration SQL as text and assert what it contains. That ties the TypeScript to the database: a renamed column, a missing grant or a rule that drifted makes the test fail.
- How SBR Success uses it: `register-migration-parity.test.ts` reads the three register-presence migrations by suffix, strips comments, flattens whitespace, and asserts: exactly one file per suffix and they sort in order 1, 2, 3 (`TC-V1429`); migration 1 adds the column `NOT NULL DEFAULT TRUE` and alters nothing else (`TC-V1430`); `set_register_presence` is revoked from `PUBLIC`, `anon`, `authenticated` and granted to `service_role` only, with `SECURITY DEFINER SET search_path = public` (`TC-V1431`); migration 2 uses a plain `DROP` without `CASCADE`, restates the five indexes and the grant (`TC-V1432`); the services use the columns the migrations create (`TC-V1434`) (`api/practitioner/__tests__/register-migration-parity.test.ts:17-67`). `display-name-check-parity.test.ts` parses the CHECK constraint out of the migration and runs a JavaScript twin of it, so "the database can never refuse a name the app accepts" (header, lines 8-12). Others cover period functions, the SBR history view and the licensed-field seed.
- Why we chose it: the service layer and the SQL are written by the same person in separate languages; a cheap text check catches drift in seconds without a database. Trade-off: it asserts text, not behaviour (pgTAP does behaviour), and it is tightly coupled to how the migration is written.
- Interview answer: "We have vitest tests that read migration files as text: ordering, the exact revoke and grant lines, no CASCADE, and that the columns the service filters on exist. For rules that exist in both SQL and TypeScript, like a name CHECK, the test runs a TypeScript twin of the constraint."
- Related terms to learn next: Contract testing, Static analysis, Schema drift, Golden files.

### Real-file tests that skip when the file is missing (also called: environment-gated tests, `skipif`, integration tests on real data)
- In plain English: A few facts can only be proved on a real ASIC file: the counts a release should produce, how big a normal week's changes are. But the file is large, belongs to the client and is not in the repo. So these tests run only when you point an environment variable at a file; otherwise they are skipped, not failed.
- How SBR Success uses it: `TC-R240` reads a Series 1/2 release file with the loader's own rules and prints the expected card figures, with no database; it is decorated `@pytest.mark.skipif(not RELEASE_FILE, reason="file only: set ASIC_SERIES_1_2_FILE ...")` (`etl/tests/test_withdrawn_appointments.py:867-897`). `TC-R241` and `TC-R242` load the whole file twice into a *local* database to prove the second load changes nothing and to run the threshold evidence; they run only with the file, `RUN_LOCAL_DB_TESTS=1` and a localhost database address, and "refuse any other host" (`:11-12`). The fixture also skips if the local table is not empty (`:985-995`). Fast stand-ins reproduce the same scenarios for every run (`TestThresholdStandIns`, `:683-700`).
- Why we chose it: the real-file numbers (7,025 SBRs, 71,958 appointments excluding plans) are the reconciliation with the regulator (section 04), and the thresholds were chosen from them. Trade-off: they do not run in everyday test runs, so the fast stand-ins carry the routine protection.
- Interview answer: "Tests that need the real, unshared ASIC file are gated on an environment variable and skip cleanly when it's missing. The slow ones also refuse to run against anything but a local database, and fast stand-ins cover the same scenarios in every run."
- Related terms to learn next: `pytest.mark.skipif`, Golden-file tests, Integration vs unit tests, Test data governance.

### Tests that pin log phrases (also called: log contract tests, alert phrase pin, characterisation of messages)
- In plain English: Alerts search the logs for exact words, so the words are a contract. A pin test fails if anyone rewords them, which would otherwise silently disable an alert.
- How SBR Success uses it: `TC-R243` asserts the constants `ALERT_PREFIX == "APPOINTMENTS WITHDRAWN ALERT:"` and `SUMMARY_PREFIX == "Withdrawn appointments:"`, and that every refusal and failure path writes exactly one ERROR line starting with the phrase, written by nobody else (`etl/tests/test_withdrawn_appointments.py:808-861`). Archive tests assert no secret or long error text appears in any log line (`TC-R310`, `TC-R335`, `etl/tests/test_archive.py:191,535`). Details of the phrases are in section 02.
- Why we chose it: the Slack alert is built from a filter on those phrases; the test is the only thing stopping a harmless-looking rewording from breaking it. Trade-off: the code is coupled to its wording by design.
- Interview answer: "We treat alert phrases as an API and pin them in tests: constants, one error line per failure, and no other writer. It's the cheapest way to keep a log-based alert from breaking silently."
- Related terms to learn next: Contract tests, Log-based alerting, `caplog`, Observability testing.

### Baseline failures and comparing before and after (also called: baseline run, regression check, known failures, snapshot diff)
- In plain English: Before you change anything, run the whole test suite and write down the result, including tests that already fail. After the change, the result must be the same, plus your new passing tests. Then a failure is yours or it is not, and you can prove which.
- How SBR Success uses it: the plan's first task is "Baselines: pytest, vitest, all 49 pgTAP files on the local database - numbers recorded in the spec" (`docs/plans/32-withdrawn-asic-appointments.md:796`). The spec records the known baseline failures: "vitest has 13 failing tests on HEAD today (MEASURED, identical before and after this change)", two of which (`TC-V1429`, `TC-V809`) pin "the newest migration" and already fail because a later migration sorts last; the ticket's migrations "keep them failing for the same reason, and add no failure" (`docs/specs/32-withdrawn-asic-appointments.md:62`). The same idea applies to data: a snapshot of columns, relations, functions and indexes is taken before the big migration and compared after (`...:280-290`); a pgTAP case checks that no column other than `withdrawn_release` changes by comparing an `md5` of every other column per row before and after (`P1034`, `docs/plans/32…md:638`); and another checks that the snapshot's `sbr_started` equals the sum of the division, financial-year, monthly and period-function totals both before and after flagging (`P1062`, `:671`). The 29-object rebuild is verified by an independent diff check that proves the only change in each block is the table-to-view swap (`docs/specs/32…md:261-300`).
- Why we chose it: a change that touches 29 readers must prove it changed nothing else. Trade-off: it takes extra time up front (baseline runs, snapshots) and known failures must be tracked so they are not mistaken for new ones.
- Interview answer: "Before a large change we record the baseline: test counts, known failures, and a snapshot of the database objects. After it, the failures must be identical, the snapshot differences must be exactly the intended ones, and we assert 'nothing else changed' with checksums and reconciliation sums."
- Related terms to learn next: Regression testing, Snapshot testing, Checksums, Flaky vs known-failing tests.

---

## Part 3 — Quick reference

- **Where each rule lives:** public or not (`is_listed`, SQL function `is_practitioner_listed`, mirrored by `isCountedPivotRow`); what counts as an SBR and when it is resolved (SQL views and functions); cut-off thresholds (`db_config_table` read by services); not found (service returns `fail(NOT_FOUND, "PGRST116")`, page maps to 404); row cap (`assertUnderRowLimit`, `SUPABASE_MAX_ROWS`); cache refresh (ETL exit 0 then revalidate route).
- **Which test proves what:**
  - SQL grants, policies, triggers and counting views: pgTAP (`supabase/tests/database/`, `make test` in `supabase/`).
  - ETL behaviour including failure paths: pytest with the stand-in (`etl/tests/`, `make test` in `etl/`).
  - Service rules (filters, not-found, row cap, which table is read): vitest with a mocked client (`npm test` in `frontend/`).
  - SQL and TypeScript agreeing (names, grants, column existence, migration order): vitest parity tests reading the migration files.
  - Real-file numbers: pytest tests gated by `ASIC_SERIES_1_2_FILE` (and a local database for the slow ones).
  - Alert wording: the phrase pin test `TC-R243`.
- **Reading a service function (checklist):** which view or function? which cut-off? is there a row guard? what does "not found" do? does it throw, fail or return empty? is a stored view refreshed after a write?
- **Naming:** test ids `TC-P###` (pgTAP), `TC-V####` (vitest), `TC-R###` (pytest), tied to plan sections.
- **Deliberately not used (and the trade-off):**
  - *An ORM or a generated data-access layer:* the services use the Supabase query builder directly with hand-typed shapes; simple and close to SQL, at the price of weak types (a small helper narrows embeds, `api/practitioner/index.ts:30-35`).
  - *Server-side pagination for the big lists:* the practitioner and firm lists are read once and paged in memory; exact counts and flexible filters, bounded by the 1,000-row guard.
  - *Calling the database from pages:* pages call services only, so rules are not copied.
  - *Running the backend test suites in CI:* the workflows I read test only `ias/` (`.github/workflows/ias-checks.yml:39`); pytest, vitest and pgTAP are run by hand (`make test`, `npm test`) before a change is pushed (inferred from the Makefiles and the plans). Fast to set up, but nothing stops a merge that skips them.
  - *Checking the result of the post-write refresh:* the admin write methods call the refresh and return success without reading its result; the ETL's own refresh does check and log it (section 02).
- **Pointers for deeper reading:** `docs/plans/32-withdrawn-asic-appointments.md` sections 9 (tests) and 10 (baselines), `docs/specs/32-withdrawn-asic-appointments.md` (S12 known baseline failures), `frontend/src/lib/api/practitioner/__tests__/` and `frontend/src/lib/api/firm/__tests__/` for mock-pattern examples.


---

# 06 — Delivery practices: how a backend change gets from idea to production safely

Source: `/home/rohankarmacharya/Documents/sbr-stats-monorepo`, `origin/main`, commit `a63750a9` (merge of PR #1241, 2026-12-10), read read-only through a copy outside the repo; the branch history was read with read-only `git log` (no fetch). For the "why" I read only the decision and strategy parts of the plans and specs (headings, decision tables, options compared, task lists), mainly `docs/plans/32-withdrawn-asic-appointments.md`, `docs/plans/30-deregistered-practitioners.md`, `docs/plans/28-security-hotfix-privilege-escalation.md` and the matching specs. Paths are repo-relative; `file:N` = line checked. "The owner" is the plans' word for the person who approves each gate. The personal copy of the database the plans measured on is called "the personal project"; its id is not repeated here. No database was connected to.
Remember the shape of this section: most of what follows is process, not code. The code (guards, tolerant ETL, soft flags) is in sections 02 to 05; this section is about the habits that put that code into production without ever needing production access.

---

## Part 1 — One ticket from request to production (Ticket 32, withdrawn appointments)

The plan's own task list (`docs/plans/32-withdrawn-asic-appointments.md:790-807`) is the best single picture. Each row ends at a checkpoint; **STOP** means wait for the owner.

1. **T1: the owner reviews the plan; the client answers three plain questions.** Done 2026-12-01 ("Green light to build!").
2. **T2: write the spec** (the exact migration, the exact tests, the exact code). **STOP**: the owner approves the spec.
3. **T3: baselines.** Run pytest, vitest and all 49 pgTAP files on the local database and record the numbers, including tests that already fail (section 05).
4. **T4: write the tests first; they must fail** ("red, for the right reason").
5. **T5 and T6: write migration 1, then generate migration 2 from the current definitions**, apply both to the local database, and watch the matching tests turn green. The generated file is diffed to prove only the intended swap changed.
6. **T7: check one risky assumption early** (PostgREST embedding through the new view). "**STOP if it fails**: the frontend part is re-planned."
7. **T8 to T10: the ETL, the service-layer reads, then the real file on the local database** (the figures must come out at 7,025 and 71,958).
8. **T11: push both migrations to the personal project, only with the owner's go-ahead at that moment.** Check every reader still returns what it returned before, and time the heaviest query before and after. **STOP**: the owner reads the numbers.
9. **T12: the pre-push check** (is the file new, unique, correctly ordered). **STOP**: the owner commits and pushes. Nothing is committed by the implementer.
10. **T13: dev.** Merge 1 (migrations, ETL, tests); wait for the migration job's "succeeded" message; merge 2 (the five frontend reads); after the next ETL run on dev, read the Slack summary line and compare dev's cards with the numbers computed from ASIC's file. **STOP**: the owner confirms dev.
11. **T14: production.** The same two merges to `main`, then two manual checks after the first production run that follows the migration.

Each gate catches a different kind of mistake: the plan catches wrong decisions, the spec catches wrong details, the red tests catch tests that cannot fail, the personal project catches the surprises of real data, dev catches deployment problems, and the post-deploy checks catch numbers that are wrong in the one place nobody can look.

---

## Part 2 — Concepts

### The plan, spec and implementation workflow with checkpoints (also called: gated delivery, design review, stage gates, phase approval)
- In plain English: Each ticket moves through three written stages. A plan says what we will do and why, and lists choices with their evidence. A spec says exactly how: the real migration text, the real code, every test. Only then is the work implemented. After each stage a person reviews and may stop it.
- How SBR Success uses it: plans live in `docs/plans/NN-*.md` and specs in `docs/specs/NN-*.md`, with the same number per ticket (30 plans and 36 specs at this commit; the largest spec is 6,080 lines). A plan opens with the evidence method, a decisions table (`D1`, `D2`, ...), the client's and the owner's answers, the options compared, the test list, an ordered task list with checkpoints, and open questions (`docs/plans/32-withdrawn-asic-appointments.md:11-75,788-807,847-880`). The owner's review comes back as numbered resolutions that change the plan: for example the client's "yes, 1 in 100, kept configurable" and the owner's decision that the limit must be a live setting per stage (`...md:57-74`). Smaller tickets use lettered checkpoints inside the plan: "Checkpoint A, tests first ... Checkpoint B, service ... Checkpoint G, verification" (`docs/plans/19-explorer-research-groups.md:419-427`). The implementer does not commit or push: "Nothing is committed or staged by the implementation; the owner commits" (same plan, line 429).
- Why we chose it: a backend change to public statistics is hard to undo and the reviewer cannot see production, so each decision is reviewed while it is still cheap. Trade-off: it is slow (the plan for one ticket estimates 4 to 5 working days from an approved plan to merge on dev, `...md:826-836`) and the documents are long. The alternative, code first and discuss in the pull request, was not used.
- Interview answer: "Every ticket goes plan, spec, implementation, with a reviewed stop after each. The plan holds the decisions and evidence, the spec holds the exact code and tests, and the implementer never commits: the owner does, after reading the numbers."
- Related terms to learn next: Design review, RFC process, Stage-gate, Definition of done.

### Hard constraints, decision tables and tagged evidence (also called: ADR, decision record, evidence tags, open questions)
- In plain English: A good plan separates what is known from what is assumed. Every statement carries a tag. Every choice is a numbered decision with alternatives and the reason one was rejected. What is not known is listed as an open question, not guessed.
- How SBR Success uses it: plans cite lettered hard constraints and show how each is met in an appendix: for example "a established conventions", "b no hardcoded values", "f, g additive; nothing breaks; nothing deleted", "m applied migrations never modified", "n check before commit and push" (`docs/plans/32…md:881-897`). Facts are tagged **MEASURED** (a database, file or test result), **CODE-CONFIRMED** (read in the repo), or **INFERRED**; "Anything not confirmed is an OPEN QUESTION" (`...md:20-21`). Alternatives are compared in a table with the reason each was rejected, for example "Hard delete plus a backup table", "One column only", "A boolean `is_withdrawn`" (`...md:115-124`), and "The three ways compared" for the shared definition of "current" (`...md:128-136`). The pattern is also stated back to the owner as flagged deviations: "no shadow mode ... flagged deviation from the plan 30 pattern" (decision D4).
- Why we chose it: it turns review into checking evidence rather than trusting a story, and it leaves a record of why. Trade-off: the tags and tables take discipline; unconfirmed items accumulate as open questions that someone must answer (numbered O1 upwards, split into owner, devops and client; the spec reaches O20).
- Interview answer: "Our plans tag every claim as measured, confirmed in code, or inferred, and anything else is an open question. Choices are numbered decisions with the alternatives and why they lost, so a reviewer can disagree with a specific line."
- Related terms to learn next: Architecture decision records, Evidence-based design, Assumption logs, Risk registers.

### Read-only investigation before any change (also called: evidence gathering, discovery, measure first, no-write investigation)
- In plain English: Before deciding anything, find out what is true, using methods that cannot change anything. You read code, run queries inside read-only transactions, count rows in files, and write down the results.
- How SBR Success uses it: Plan 32's first section lists what was done and what was not. Production databases were not touched at all; figures for dev and production come from the owner and are tagged as such. The personal project got only `SELECT` and `EXPLAIN (ANALYZE, TIMING OFF)`, each statement inside `BEGIN READ ONLY ... ROLLBACK`, with no temporary object and no write; the connection string was read at run time and never printed; scratch exports were deleted afterwards. A local Docker database was used for syntax and behaviour, again inside rolled-back transactions. The ASIC file itself was read with the ETL's own virtual environment, "counts only" (`docs/plans/32…md:13-21`). Plan 30 repeats the method and shows the exact read-only SQL used for the register check (`docs/plans/30-deregistered-practitioners.md:15-16,632-642`). The branch state was checked too: "the requested base ... is an ancestor of HEAD (MEASURED with `git merge-base --is-ancestor`)" (`docs/plans/32…md:13`).
- Why we chose it: you cannot trust a design built on a guess about the data, and you cannot risk the data while learning about it. Trade-off: it takes extra time and makes some facts unavailable (the plan says plainly that dev and production "were not read"); each unknown becomes an open question.
- Interview answer: "Before designing, we measured: read-only transactions on a personal copy, counts computed straight from the ASIC file, and local databases for syntax, always rolled back. Anything we couldn't read on dev or production is written down as an open question rather than assumed."
- Related terms to learn next: Read-only transactions, Spike, Discovery work, Reproducible analysis.

### Tests listed in full before any code, and an ordered task list (also called: test plan first, definition of ready, incremental checkpoints)
- In plain English: The plan lists every test case, with an id, before anyone writes code, and the tasks come in a fixed order where each ends at a check. You always know which task you are on and what "done" looks like.
- How SBR Success uses it: section 9 of plan 32 is "The full test list, written before any code (constraint h)": pgTAP `P1001`-`P1078`, pytest `R201`-`R243`, vitest `V1501`-`V1508` (`docs/plans/32…md:588-760`). Test ids keep their number range per kind (`TC-P`, `TC-V`, `TC-R`) and continue from the last used (plan 23: "pgTAP from TC-P305 (last used TC-P304), vitest from TC-V706"; `docs/plans/23-asic-market-counters.md:362`). The task list (T1 to T14) says what each task proves: "P1001 to P1042 and P1066 to P1078 green", "all 49 existing pgTAP files as at baseline" (`docs/plans/32…md:790-807`). Plans end with a short post-deploy checklist of exactly two manual checks (`...md:760-765`).
- Why we chose it: a test list written first cannot be bent to fit the code. Trade-off: the test list and the plan can get long (plan 32 plans about 130 cases: 78 pgTAP, 42 pytest, 8 vitest).
- Interview answer: "We list every test case before coding and give each an id from a continuing range. The ordered task list says what turns green at each step, so progress is checkable and nobody is guessing whether it's finished."
- Related terms to learn next: Definition of done, Acceptance criteria, Traceability matrix, Incremental delivery.

### The branch and promotion flow: feature branch, base branch, dev, main (also called: Git flow, promotion pipeline, environment branches, merge to deploy)
- In plain English: Work happens on a feature branch cut from a base. It is merged to `dev`, which deploys to the development environment. When it has been checked there, it is merged to `main`, which deploys to production. The branch you merge into decides where the change lands.
- How SBR Success uses it: the deploy workflow triggers only on pushes to `dev` and `main` (`.github/workflows/deploy.yml:22-24`). The migration workflow chooses the environment from the branch: `main` means the "production" environment and `STAGE=prod`, anything else "development" and `dev` (`.github/workflows/deploy-migrations.yml:38-42`). Branch names carry the kind and the ticket: `feat/...`, `fix/SS473`, `hotfix/security-fix`, `cron-job/asic-archive`, `feat-backend/asic-release-archive`. The recent history shows the sequence: the register-presence alert branch was merged into dev (PR #1228, 2026-11-30) and then into main (#1231, 2026-12-01); the release-archive work went into dev as #1233 and #1235, then main as #1238 (2026-12-02); the link-card validation was merged to dev several times and to main (#1223) the same day (`git log --first-parent` of `origin/dev` and `origin/main`). A branch can also be cut from another feature branch (a "base"): plan 32 records that its requested base `feat/asic-data-updates` "is an ancestor of HEAD" and that HEAD was two merges ahead of it. At this commit `dev` holds almost everything `main` holds (main has 10 commits dev lacks) and has 340 commits main does not (`git rev-list --count`).
- Why we chose it: dev is a safe place to see a change run for real, with real weekly ETL, before production. Trade-off: two merges per change, with no automatic promotion of dev to main; a fix has to be carried to both, and the two histories drift. The plans handle it by naming the order: "The same two merges to `main` for production" (T14).
- Interview answer: "Feature branches merge to dev first, which deploys to the development environment, and after we've verified it there, to main, which deploys to production. The branch you merge to selects the environment in the deploy workflows."
- Related terms to learn next: Trunk-based development, Git flow, Release branches, Cherry-pick vs merge.

### Deploy by what changed, with the migration job independent (also called: path-filtered CI, monorepo deploys, independent jobs)
- In plain English: In a monorepo, one push can change the website, the ETL, the infrastructure and the database. The deploy workflow works out what changed and starts only the matching jobs. The database job does not wait for, or depend on, the others.
- How SBR Success uses it: `deploy.yml` computes `frontend`, `etl`, `ias` and `migrations` flags from the changed file paths (`supabase/migrations/**` means the migration job; lines 8-12, 125) and runs each job only if its flag is true (`:174-175,191-192,239-241`). Deploys are serialised per branch with no cancelling (`concurrency`, lines 28-31). The migration job has `needs: changes` only, not the frontend or ETL jobs (`:239-241`), and it is deliberately not part of a "deploy everything" flag, so "a flag must never be the reason a live schema changes" (`.github/workflows/deploy-migrations.yml:12-15`). The ETL job, when its image changes, "runs one scrape against it, so a fresh ETL build is exercised immediately rather than at the next weekly schedule" (`.github/workflows/deploy-etl.yml:117-120`).
- Why we chose it: each component deploys on its own cadence and a schema change is never an accident. Trade-off: independence is exactly what creates the race in the next entry.
- Interview answer: "The deploy workflow detects changed paths and runs only the affected jobs. Migrations are their own job, never part of deploy-all, and because nothing orders them against the frontend and ETL jobs, we handle ordering in how we split and write the change."
- Related terms to learn next: Path filters, CI/CD pipeline design, Deploy concurrency, Blast radius.

### Migrations and deploy-ordering races (also called: code-before-schema, expand/contract, backward-compatible deploys, two-merge release)
- In plain English: Code and database changes are deployed separately, so one can arrive before the other. If new code needs a new column, it may run for a while against a database that does not have it. The safe approach is to make each side survive the other being early or late.
- How SBR Success uses it: plan 32 section 3.8 spells out both directions. *ETL early:* an ETL change runs a scrape right after deploy, but the migration job is independent, so the new ETL can run before the column exists. Its first read fails with a missing-column error; the ETL then stamps nothing, does not call the function, and logs one alert "the database does not have the release columns yet (migration not applied?)"; the load runs exactly as before and the next run after the migration stamps and flags (code: `etl/core/supabase_service.py:271-286`, `etl/pipelines/withdrawn_appointments.py:131-134`; test `TC-R217`). *Frontend early:* a frontend that reads the new view before the migration would break five reads, so the release is split into two merges on the same day: "merge 1 = both migrations, the ETL and every test; merge 2 = the five frontend reads and the trimmed types, after the 'Migrate succeeded' message" (`docs/plans/32…md:353-358,809-811`). The migrations themselves are written to be inert until used: migration 1 adds nullable columns, a view and a function; migration 2 rebuilds the readers and "is inert while nothing is flagged: every reader returns what it returns today" (`mig/20261201071006_appointment_readers_current.sql:1-14`). Migrations apply in order through `db push`, which is why a later migration that copies earlier definitions "can only be applied after them" and is never hand-applied (`docs/plans/32…md:358`). If devops confirms the migration job always finishes first, one merge would do (open question O4).
- Why we chose it: the order is not guaranteed, so we cannot rely on it. Trade-off: extra code and tests for a state that lasts minutes, and two merges instead of one. The alternative, a shared lock or a maintenance window, was not used.
- Interview answer: "Code and migrations deploy independently, so we make each tolerate the other being early. The ETL detects a missing column and runs the old way with an alert; the frontend reads are shipped in a second merge after the migration succeeds; and the migrations are additive and inert until something uses them."
- Related terms to learn next: Expand/contract migrations, Backward compatibility, Feature detection, Zero-downtime migrations.

### Migrations through the Makefile and the pinned CLI (also called: tool version pinning, reproducible tooling, `supabase db push`)
- In plain English: Tools change between versions. If every developer and the cloud use whatever version they happen to have, the same command can behave differently. So the version is pinned, and the commands are run the same way every time.
- How SBR Success uses it: the cloud migration build installs one Supabase CLI version (1.145.0 in `ias/lib/constructs/pipeline.ts:176`). Locally, the Makefile targets `new`, `test`, `push` and `status` are the standing way to create, test and push migrations, and my own rule is to use them even when a task spells out a raw command. The plan explains the wrinkle: `npx supabase` resolves to CLI 3.0.0, which "rejects `supabase/config.toml`", so where a Makefile target cannot run, the owner-accepted pinned form is `npx --yes supabase@1.145.0 ...` with the database URL read from the local `.env` (`docs/plans/32…md:338-351`). It lists what is never used: "Never `make push-cli`, never `make link`, never `--include-all`". `make push` goes to the personal project only, with a go-ahead each time; dev and production receive migrations only through the merge and deploy workflow (same section). The `supabase/Makefile` also holds `gen-types`, and the generated types file is then hand-trimmed to the new and changed blocks (`...md:112,351`).
- Why we chose it: a pinned version and a single way to run each step make a migration reproducible and reviewable. Trade-off: the pin has to be updated deliberately, and the unpinned `npx supabase` in the Makefile can resolve to a newer CLI than the build uses (the plan's fallback exists for that).
- Interview answer: "We pin the Supabase CLI in the cloud build and use the Makefile targets locally. Where a newer CLI would reject our config, we run the pinned version explicitly. And we never use push-cli, link or include-all, so dev and production only get migrations through the merge workflow."
- Related terms to learn next: Version pinning, `npx` resolution, Reproducible builds, Tool drift.

### The pre-push check, and when an unapplied migration may be edited (also called: constraint n, migration hygiene, applied-state check)
- In plain English: Before committing a migration, check it is the only copy, is new, sorts after every other migration, and has not already been applied anywhere. The rule "never edit an applied migration" has one narrow exception: a file no shared database has applied yet can still be amended, but you must prove that first.
- How SBR Success uses it: the "(n) check" has four parts: the file exists once under `supabase/migrations/` and is new; `git status` shows it untracked or staged and `git log origin/<branch> -- <file>` shows no earlier pushed version; the migration list for the personal project shows the expected count of applied versions; and its timestamp sorts after the newest migration (`docs/plans/32…md:822-824`). The exception was used once, in the security hotfix: plan 28 edits a migration in place ("same name and timestamp; there is no `make new` step") only because "no Supabase project has applied this version", checked by a pre-edit recheck: the owner re-runs `select version from supabase_migrations.schema_migrations where version = '...'` on dev and on production (both must return zero rows) and checks the status on the personal project; "If any shared project has, stop and switch to one additive migration" (`docs/plans/28-security-hotfix-privilege-escalation.md:172-176,482,503`). The same rule appears in the spec: "never edit a migration applied on dev or production" (`docs/specs/32…md:543`).
- Why we chose it: an edited migration on a database that recorded the old text is silently not re-applied, so databases diverge. Trade-off: extra checks before a push, and a precondition that must be rechecked right before the edit.
- Interview answer: "We check before pushing that a migration is new, unique and sorted last. Applied migrations are never edited; the only exception was a hotfix file that no shared database had applied, and we proved that with a schema_migrations query on dev and production immediately before the edit."
- Related terms to learn next: Migration checksums, `schema_migrations` table, Schema drift, Idempotent migrations.

### Rehearsing migrations on a personal copy before dev (also called: staging rehearsal, shadow database, dry run on a copy)
- In plain English: Before a migration goes anywhere shared, apply it to a private copy of the database that holds real-shaped data. You find the surprises there, in private.
- How SBR Success uses it: the plan puts a personal project between the local database and dev. Task T11: "**Only with the owner's go-ahead at that moment:** push both migrations to [the personal project]; check every reader returns what it returned before (no row flagged yet); `EXPLAIN ANALYZE` of the snapshot view before and after" and then stop for the owner to read the numbers (`docs/plans/32…md:804`). It also set the expected migration count before and after (97 applied before, 99 after: `...md:822-824`). The copy is where the real-data estimates were made, and it also corrected the plan: the first estimate said 276 rows would be flagged on the personal project; running the real loader on the file showed the plan had read blank industry cells as blank while the loader stores them as the text `'nan'`, so the true figure was 7 rows (`...md:70`). Where a push to the copy would be misleading it is not used: for the hotfix, a push would have warned about a remote version missing locally, so verification was "local only (scratch clone and the owner's database)" (`docs/plans/28…md:196-211`).
- Why we chose it: real data finds mistakes that synthetic fixtures cannot, and a wrong number discovered on a private copy costs nothing. Trade-off: it needs a go-ahead each time because a push writes to a real database, and the copy's state (its own migration count, its different row counts) can differ from dev and production, so its results are tagged accordingly.
- Interview answer: "Between local and dev we rehearse on a personal copy of the database with real-shaped data. It once caught a wrong estimate in our own plan, 276 rows versus 7, because the loader stores blank cells as 'nan'. Every push there needs a go-ahead, and the plan says which numbers the owner must read before going on."
- Related terms to learn next: Staging environments, Production-like data, Shadow database, Pre-release checks.

### Verifying on dev before production (also called: environment promotion, soak on dev, canary environment)
- In plain English: After merging to dev, check the change actually works in the development environment, using the same checks you would use in production, before doing the same merges to `main`.
- How SBR Success uses it: T13 and T14 are the same sequence run twice: "Merge 1 to dev ... wait for 'Migrate succeeded'; merge 2 to dev; after the next ETL run on dev: Slack line and dev cards against TC-R240" then "**STOP**: owner confirms dev"; then "The same two merges to `main` for production" (`docs/plans/32…md:803-806`). Settings follow the same order: for a new limit, "Order: key on dev, deploy, check; then production"; a mapped key missing from a stage's secret "stops the ETL task from starting", so the key is added to each stage first (decision D-configurable, `...md:68-69`; `ias/lib/constructs/etl.ts:110-135`). For the register step the order is shadow on dev, a review of the log against read-only queries, then switching hiding on (`docs/plans/30…md:694-712`).
- Why we chose it: dev runs the real weekly ETL, so it exercises everything the production run will. Trade-off: it costs a weekly cycle per environment ("plus ... one weekly ETL cycle per environment for the checks", `docs/plans/32…md:835`), and dev's data is not identical to production's (section 04, "Environment drift").
- Interview answer: "Every change goes to dev first and is checked with the same procedure we'll use on production: the migration message, the ETL's Slack summary, and the site's figures compared with numbers computed from ASIC's file. Only then do we repeat the merges on main."
- Related terms to learn next: Promotion pipeline, Smoke tests, Post-deploy verification, Canary releases.

### Working without production access (also called: observability-driven verification, black-box checks, verification through public signals)
- In plain English: Sometimes you cannot look inside production at all. Then every check has to use what you can see from outside: the public website, the alert messages, the summary lines in the logs, and numbers you can compute yourself from the same source file.
- How SBR Success uses it: an owner constraint, OC1, says "no production access: everything runs through the normal deploy and the ETL's own credentials, and is checked from the public site and the ETL Slack message" (`docs/plans/32…md:9`). Section 7.3 is a table of how to check each step: *migrations applied* = the deploy's Slack message; *the ETL stamped and flagged* = the first ETL Slack message is green with no `APPOINTMENTS WITHDRAWN ALERT` and shows the `Withdrawn appointments:` line; *the numbers are right* = the Statistics page's "Number of SBRs" and the "X of Y (excluding SBR plan appointments)" card equal what `TC-R240` computes from the same ASIC file (7,025 and 71,958; production showed 72,026 before); *the full log* = CloudWatch, optional and needing devops; *revert* = a pull request through the normal deploy (`...md:550-560`). The post-deploy list is "exactly two manual checks": the cards against the file, and one deliberate trip of the guard on the local database or dev (`...md:760-765`). Design choices follow from the constraint: one INFO summary line per run carrying counts, one stable ERROR phrase, never ids or names in logs (`...md:534-541`), so the Slack snapshot is a readable receipt.
- Why we chose it: it is the real situation, and it forces a change to explain itself in its own outputs. Trade-off: you cannot investigate freely, so the design must include its own evidence (summary lines, counts) and every revert has to go through the normal deploy.
- Interview answer: "Without production access we designed each change to prove itself from outside: a one-line summary in the log with counts, a stable alert phrase, and public figures that must equal numbers computed from the same ASIC file. The plan lists the exact check for each step."
- Related terms to learn next: Observability, Black-box testing, Smoke tests, Runbooks.

### Rollback planned by stage (also called: rollback plan, undo path, forward-fix, revert strategy)
- In plain English: Before shipping, decide how you would undo each stage. Different stages need different undo steps, and some undos must happen in a particular order.
- How SBR Success uses it: plan 32 has a table "Rollback by stage": before merge 1, none needed; after merge 1 but before any ETL run, nothing is flagged, revert the PR and leave the inert migrations; after a run flagged rows, the clearing migration plus the ETL revert through the normal deploy; after merge 2, revert the frontend PR since the table still exists (`docs/plans/32…md:813-820`). Section 3.9 gives the two undos: a one-line `UPDATE ... SET withdrawn_release = NULL` as a later migration, shipped with the ETL change reverted (or the default share set to 0) so the next run does not flag again; and a full structural rollback that recreates the 29 readers, then drops the view, function and columns, with the ETL reverted first "since it sends `last_seen_release`" (`...md:360-367`). Migration headers repeat the line "Rollback: a later migration" (section 03).
- Why we chose it: undo is part of the design, not an afterthought, and it is written next to the change so it cannot be forgotten. Trade-off: rollbacks are forward migrations (no down scripts), so an undo is a new deployment, not an instant switch; the emergency stop (share set to 0) is the fast one.
- Interview answer: "For each stage the plan says how to undo it: revert the PR, ship a clearing migration, or set the limit to zero for an immediate stop. Rollback is always a later migration through the normal deploy, and the ETL is reverted first where it depends on the schema."
- Related terms to learn next: Forward fixing, Roll forward vs roll back, Kill switch, Runbook.

### Handling secrets in logs: prevent, detect, rotate (also called: secret hygiene, log scrubbing, canary secrets, credential rotation)
- In plain English: A secret in a log is a secret in many places (log storage, alerts, screenshots). The defence has three parts: never write it; test that you never do; and if it ever happens, replace the secret so the leaked value is useless. There is no leak incident recorded in this repo; what follows is what the code and tests do to prevent one, and the rotation path they make easy (rotation steps are general practice, inferred from how the secrets are stored).
- How SBR Success uses it: *Prevent.* Log lines carry counts, sheets and dates only, never names, company numbers or ids (`etl/pipelines/withdrawn_appointments.py:9-12`, `register_presence.py:64`); storage helpers log only the bucket and an HTTP status, never the URL, path, response text or key (`etl/core/supabase_service.py:150-152`); the investigation read the database connection string "at run time and never printed" it (`docs/plans/32…md:15`); plans require "no Supabase error text, row data or stack goes into a response or a log line" (`docs/plans/23-asic-market-counters.md:318`). *Detect.* Tests plant a canary string, `SECRET = "service-role-key-must-never-be-logged"`, inside an exception or a URL, run the code, and assert the canary appears nowhere in the captured logs, that no traceback is attached, and that no line is long enough to hold a response body (`etl/tests/test_archive.py:29,189-198,359-368`, `TC-R310`, `TC-R321`). *Rotate.* The service-role key and the tuning values live in AWS Secrets Manager per stage and reach the task as environment variables read at each task start, so changing a value needs no code deploy (`ias/lib/constructs/etl.ts:110-135`: "Read at each task start, so a new value needs no deploy"); the migration build reads its database URL from Secrets Manager inside AWS (`ias/buildspecs/migrate.yml:4-7`). Scope also limits damage: a commit gave the ETL webhook token its own secret because "the public trigger Lambda could read the whole Supabase secret, including the service-role key" (`git show e8396e82`, 2026-11-16).
- Why we chose it: the cheapest leak is the one that never happens; the canary test makes a future careless `logger.info(response.text)` fail a test. Trade-off: terse logs are harder to debug (counts instead of values), which is why the summary lines are carefully designed. The alternative of scrubbing logs after the fact was not used.
- Interview answer: "We don't log values, only counts, and we test that with a canary secret planted in an exception: if it shows up in captured logs, the test fails. Secrets sit in Secrets Manager per stage and are read at task start, so if one ever leaked we'd rotate it in the secret store and the next run uses the new value, with no code change."
- Related terms to learn next: Secrets rotation, Canary tokens, Log redaction, Least-privilege secrets.

### Explaining a data change to a client in plain numbers (also called: stakeholder communication, change note, plain-language impact)
- In plain English: A client does not need to know about columns and views. They need to know what changes on their site, by how much, what does not change, and what you would like them to decide, in words and numbers they can check.
- How SBR Success uses it: the plan's section for the client is written as three questions with the numbers in. Q1: "Our database still counts about 68 appointments (production) that ASIC no longer publishes ... Should the first run mark these as withdrawn too, so our 'all appointments' figure matches ASIC's file exactly (it would drop from 72,026 to about 71,958)? ... The number of SBRs, the success rate and every practitioner's SBR figures do not change either way." Q2 turns a threshold into a ratio: "more than 1 in 100 appointments at once ... Normal weeks change far fewer (about 1 in 260 over ten weeks of real data); a file missing a month of data would change about 1 in 55 and is stopped. A file missing only its last week or two would slip under the limit, but those appointments come back automatically." Q3 asks whether practitioner and firm pages should agree with the statistics (`docs/plans/32…md:871-879`). Each question has a recommendation, and the answers are recorded ("Green light to build!"). The spec opens with a short "In plain words" paragraph that ends on the check the client can do: "7,025 SBRs started and 71,958 appointments excluding plans" for the 23 November release (`docs/specs/32…md:31-35`). A frontend hand-over note lists which cards will move, by how much, and which will not (`docs/plans/32…md:778-786`).
- Why we chose it: the client owns the decision (for example whether leftovers are flagged on the first run), and a number they can verify earns trust. Trade-off: it takes effort to translate (a 1% limit becomes "1 in 100", and the honest limit "slips under" is stated, not hidden).
- Interview answer: "For the client we turn a technical change into three plain questions with numbers: how many rows, what figure moves from where to where, what does not change, and what we recommend. We even express a 1% limit as 'one in a hundred' next to what normal weeks look like."
- Related terms to learn next: Change management, Release notes, Risk communication, Stakeholder sign-off.

---

## Part 3 — Quick reference

- **The path of one change:** plan (evidence, decisions, options) then owner review, spec (exact code and tests) then owner approval, baselines, tests red, local apply, personal project (with go-ahead), owner commits, merge 1 to dev, migration succeeded message, merge 2 to dev, ETL run on dev and check, same merges to main, two post-deploy checks.
- **Read-only first:** `BEGIN READ ONLY ... ROLLBACK` on real databases, `BEGIN ... ROLLBACK` on local ones, counts computed from the source file, tags on every fact (MEASURED, CODE-CONFIRMED, INFERRED, OPEN QUESTION).
- **Order for a schema-dependent change:** migrations and the ETL (tolerant of the column being missing) first, wait for the migration success message, then the code that reads the new object; each side must survive the other being early.
- **Never:** `make push-cli`, `make link`, `--include-all`; editing an applied migration (one proven exception: not applied on any shared database); an implementer committing or pushing; real company names in fixtures.
- **A new limit or switch:** add the key to the secret of every stage before the deploy that maps it, dev first, then production; a mapped key missing from a stage stops the ETL task from starting.
- **Telling a client:** what moves, by how much, what does not move, what you recommend, and how they can check it (the file's own numbers).
- **Deliberately not used (and the trade-off):**
  - *A shadow phase for every change:* the register step has one, the withdrawn step does not by a project constraint; the guard and the reversible flag carry the safety.
  - *One merge for a schema-dependent release:* two merges on the same day unless devops confirms the migration always finishes first (open question O4); simpler for the reader, slower to ship.
  - *Automatic promotion from dev to main:* each change is merged to both by hand after dev is checked; more control, more chances for the histories to drift (dev has 340 commits main lacks).
  - *Down migrations:* undo is a later forward migration, so a rollback is a deployment, not a switch.
  - *Direct production access for verification:* excluded by constraint OC1; every check uses public pages, Slack messages and log summaries.
- **Pointers for deeper reading:** `docs/plans/32-withdrawn-asic-appointments.md` sections 0 (decisions), 1.2 (alternatives), 3.7 to 3.9 (process, deploy order, rollback), 7.3 (verifying without production), 12 (task list and shipping), 14.3 (client questions); `docs/plans/28-security-hotfix-privilege-escalation.md` sections 5 and 6 (editing an unapplied migration, environment) and 15 (checkpoints); `docs/plans/30-deregistered-practitioners.md` section 7 (shadow review before switching on).


---

# 07 — Glossary

Every term in this guide in alphabetical order, one plain sentence each, with the section where it is explained (02 = ETL pipeline, 03 = database/Postgres, 04 = data safety, 05 = service layer and testing, 06 = delivery practices). Rows that say "See ..." are other names for a concept that is defined once. Terms that appear only in the "Related terms to learn next" lists are not defined here; they are the subject of section 10.

| Term | Plain meaning | Section |
|---|---|---|
| 404 mapping | See "Not-found rule". | §05 |
| 42501 | The SQL error code for insufficient privilege, used by triggers and expected in privilege tests. | §03, §05 |
| 70-day rule (cut-off) | An SBR is only judged once 70 days have passed since the data's end date, because a plan takes time to appear. | §03 |
| absent vs error | See "Not-found rule". | §05 |
| ACL | See "Grants and least privilege". | §03 |
| ACN | The nine-digit Australian Company Number; the ETL pads it with zeros and upserts organisations on it. | §02 |
| additive changes | See "Forward-only migration". | §03 |
| ADR | See "Decision tables and tagged evidence". | §06 |
| alert markers | See "Stable alert phrase". | §02 |
| alert phrase pin | See "Log-phrase pin test". | §05 |
| anchor markers | See "Header-row detection". | §02 |
| anon role | The database role for signed-out visitors, used by the public website. | §03, §05 |
| API layer | See "Service layer". | §05 |
| API roles | See "Database roles (anon, authenticated, service_role)". | §03 |
| applied-state check | See "Pre-push check". | §06 |
| Apply versus shadow switch | The setting that moves a step from log-only to real writes after the logs have been checked against real data. | §04 |
| ASIC | The Australian Securities and Investments Commission, whose weekly Excel files are our source data. | §02 |
| ASIC_ARCHIVE_KEEP | See "Retention (keep newest N)". | §02 |
| AS MATERIALIZED | A CTE hint forcing a subquery to run once and be reused, which turned seconds into milliseconds in two views. | §03 |
| as-of date | See "Release metadata (Released and Data-to dates)". | §02 |
| assertUnderRowLimit | See "Row cap guard (assertUnderRowLimit)". | §05 |
| audit trail | See "Staging and audit row (stg_raw_data)". | §02 |
| authenticated role | The database role for signed-in users such as admins and practitioners. | §03 |
| autovacuum | See "Planner statistics and ANALYZE". | §03 |
| backward-compatible deploys | See "Deploy-ordering race". | §06 |
| Baseline and before-after comparison | Recording the test results and a database snapshot before a change, then proving only the intended differences remain. | §05 |
| baseline run | See "Baseline and before-after comparison". | §05 |
| Batching | Sending rows in groups of 500 per request so no single request is too large and a failure stays contained. | §02 |
| batch job | See "ETL (extract, transform, load)". | §02 |
| batch size | See "Batching". | §02 |
| BeautifulSoup | See "Web scraping". | §02 |
| BEFORE/AFTER trigger | See "Trigger". | §03 |
| BEGIN READ ONLY | See "Read-only evidence and rehearsal". | §04 |
| best-effort | See "Row-level tolerance". | §02 |
| best-effort step | See "Never-raises step". | §02 |
| black-box checks | See "Working without production access". | §06 |
| blast-radius limit | See "Guard threshold". | §02 |
| bounded reads | See "Paging with range and limit". | §05 |
| Branch and promotion flow | Feature branches merge to dev, then to main; the branch you merge to selects the environment. | §06 |
| B-tree index | See "Index". | §03 |
| bulkhead | See "Never-raises step". | §02 |
| bulk insert | See "Batching". | §02 |
| business key | See "Natural key versus surrogate id". | §02 |
| business-rules layer | See "Service layer". | §05 |
| BytesIO | See "In-memory download". | §02 |
| cache invalidation | See "Refreshing stored views". | §02 |
| call recording | See "vitest mock of the Supabase client". | §05 |
| canary environment | See "Verify on dev before production". | §06 |
| Canary secret | A fake secret planted in an exception or URL in a test to prove it never appears in logs. | §06 |
| canary secrets | See "Secrets in logs (prevent, detect, rotate)". | §06 |
| canonicalisation | See "Data cleaning (normalisation)". | §02 |
| canonical view | See "Single definition view". | §03 |
| caplog / monkeypatch | pytest tools to capture log records and to replace settings or functions for one test. | §02, §05 |
| change note | See "Explaining a data change to a client". | §06 |
| characterisation of messages | See "Log-phrase pin test". | §05 |
| characterisation tests | See "Safety tests". | §04 |
| Checkpoint | A point in the task list where work stops for review or a green test run before continuing. | §06 |
| Checksum name | Naming an archived file with release dates and the first eight characters of its SHA-256, so identical files get identical names. | §02 |
| Choosing a limit from real data | Setting a threshold between the biggest normal change and the smallest failure that must trip, with the margins written down. | §04 |
| chunking | See "Batching". | §02 |
| CI migrations | See "Running migrations (Makefile, pinned CLI)". | §03 |
| circuit breaker | See "Guard threshold". | §02 |
| clean-load comparison | See "Reconciliation (tie-out)". | §04 |
| Client questions (Q1 to Q3) | The plain-language questions with numbers put to the client in a plan. | §06 |
| client-side data access | See "Service layer is not the security boundary". | §05 |
| client-side pagination | See "In-memory filter, sort and page". | §05 |
| COALESCE | Returns the first non-NULL value, used to turn missing figures into zero. | §03 |
| code-before-schema | See "Deploy-ordering race". | §06 |
| command methods | See "Write then refresh". | §05 |
| Completeness check | Counting rows sent against rows saved so a step that infers 'gone' only runs on a complete load. | §02 |
| Completeness check before an inferring step | Proving every row was loaded before treating a missing row as withdrawn. | §04 |
| Composite index | An index over two or more columns, such as `(type_id, appointment_date)`. | §03 |
| composite key | See "De-duplication key". | §02 |
| config drift | See "Environment drift". | §04 |
| Config table threshold | An editable value in `db_config_table`, such as a minimum success rate, read at request time. | §05 |
| configuration | See "Settings with environment overrides". | §02 |
| Constraint (hard constraint) | A lettered rule in a plan (a to n) such as 'applied migrations never modified', with an appendix showing how each is met. | §06 |
| constraint n | See "Pre-push check". | §06 |
| Constraint (UNIQUE, composite key, CHECK) | A rule the database enforces on every write, whichever program does the writing. | §03 |
| content-addressed storage | See "Checksum name". | §02 |
| correlated subquery | See "Slow-query diagnosis (EXPLAIN ANALYZE, AS MATERIALIZED)". | §03 |
| Counting rules in SQL | The SQL definitions of an SBR, a resolved SBR and a success, using `DISTINCT ON`, `FILTER` and null-safe division. | §03 |
| credential rotation | See "Secrets in logs (prevent, detect, rotate)". | §06 |
| CTE | A `WITH name AS (...)` step inside a query. | §03 |
| CTE inlining | See "Slow-query diagnosis (EXPLAIN ANALYZE, AS MATERIALIZED)". | §03 |
| Current appointment | A fact row not marked withdrawn, defined once by `fact_appointments_current`. | §03, §04 |
| cut-off date | See "70-day rule (cut-off)". | §03 |
| dark launch | See "Shadow mode (apply switch)". | §02 |
| data access layer | See "Service layer". | §05 |
| Database roles (anon, authenticated, service_role) | The three roles every request runs as: signed-out visitor, signed-in user, and trusted server code. | §03 |
| Data cleaning (normalisation) | Turning the many spellings of a value into one agreed form, such as mapping state names to codes. | §02 |
| data cleansing | See "Data cleaning (normalisation)". | §02 |
| data forensics | See "Tracing a one-SBR difference". | §04 |
| DataFrame | See "Reading Excel with pandas". | §02 |
| data lag | See "70-day rule (cut-off)". | §03 |
| data patch | See "Safe one-off data fix". | §04 |
| data pipeline | See "ETL (extract, transform, load)". | §02 |
| data reconciliation | See "Reconciliation (tie-out)". | §04 |
| db_config_table | The small table of admin-editable settings, such as the success-rate cut-offs. | §05 |
| decision record | See "Decision tables and tagged evidence". | §06 |
| Decision tables and tagged evidence | Numbered decisions and constraints, with every fact tagged MEASURED, CODE-CONFIRMED, INFERRED or an open question. | §06 |
| dedupe | See "De-duplication key". | §02 |
| deduplication | See "Counting rules in SQL". | §03 |
| De-duplication key | The columns that decide which rows are the same, plus the rule for which duplicate wins, applied before loading. | §02 |
| default privileges | Supabase's automatic grants on new objects to `anon` and `authenticated`, which is why new functions need an explicit revoke. | §03 |
| definer rights | See "SECURITY DEFINER". | §03 |
| definition of ready | See "Test list before code, ordered task list". | §06 |
| Deploy by changed paths | The workflow detects which parts of the monorepo changed and runs only those jobs, with migrations independent. | §06 |
| Deploy-ordering race | Code and migrations deploy separately, so each side is built to survive the other arriving first. | §06 |
| deploy-order race | See "Tolerating a missing column". | §02 |
| derived dimension | See "Financial year and quarter". | §02 |
| design review | See "Plan, spec and implementation workflow". | §06 |
| dimensional model | See "Dimension and fact tables". | §03 |
| Dimension and fact tables | Dimensions describe things (organisation, practitioner, industry); the fact table holds one row per appointment pointing at them. | §03 |
| discovery | See "Read-only investigation". | §06 |
| DISTINCT ON | A Postgres clause keeping one row per group, here the newest row per organisation and date. | §03 |
| drift tests | See "Migration-parity test". | §05 |
| DRY | See "One rule in one place". | §05 |
| dry run | See "Shadow mode (apply switch)". | §02 |
| dynamic header detection | See "Header-row detection". | §02 |
| ECS task status | See "Exit code". | §02 |
| effective date | See "Release metadata (Released and Data-to dates)". | §02 |
| ELT | See "ETL (extract, transform, load)". | §02 |
| Emergency stop | Setting `APPOINTMENTS_MAX_WITHDRAWN_SHARE` to 0 so nothing new is flagged while returning rows are still restored. | §04 |
| envelope | See "Result wrapper (ok, fail)". | §05 |
| environment branches | See "Branch and promotion flow". | §06 |
| Environment (development / production) | The two deployed stages; the branch merged to decides which one a workflow targets. | §06 |
| Environment drift | Dev and production differing in data, settings or migration state, so each is measured instead of assumed. | §04 |
| environment-gated tests | See "Real-file test". | §05 |
| environment gating | See "Stage rule". | §02 |
| environment parity | See "Environment drift". | §04 |
| environment promotion | See "Verify on dev before production". | §06 |
| environment variables | See "Secrets and settings outside the code". | §04 |
| error as value | See "Result wrapper (ok, fail)". | §05 |
| error boundary | See "Never-raises step". | §02 |
| error budget | See "Visible alert without failure". | §04 |
| ETL (extract, transform, load) | A job that pulls data from a source we do not control, cleans it, and loads it into our own database; ours runs weekly. | §02 |
| ETL test with a stand-in | Running the real ETL classes against an in-memory fake of Supabase that enforces the same unique constraints. | §02 |
| evidence-based limits | See "Choosing a limit from real data". | §04 |
| evidence gathering | See "Read-only investigation". | §06 |
| evidence tags | See "Decision tables and tagged evidence". | §06 |
| exit-0 alerting | See "Visible alert without failure". | §04 |
| Exit code | The number a program ends with: 0 means it ran to the end (even if a guard refused a step), 1 means something broke. | §02 |
| expand/contract | See "Rebuilding views safely". | §03 |
| EXPLAIN ANALYZE | Runs a query and reports its plan, timings and buffer use. | §03 |
| Explaining a data change to a client | Plain questions with numbers: what moves, by how much, what does not move, and what we recommend. | §06 |
| fact_appointments_current | The view that returns every appointment with `withdrawn_release IS NULL`; every statistic reads it. | §03, §04 |
| fail-closed checks | See "File integrity check". | §04 |
| fail fast | See "Statement and lock timeouts". | §03 |
| failing test first | See "Test-first (red, then green)". | §05 |
| fail-safe defaults | See "Tolerant parsing and safe defaults". | §02 |
| fail-safe wrapper | See "Never-raises step". | §02 |
| fake API | See "ETL (extract, transform, load)". | §02 |
| feature detection | See "Tolerating a missing column". | §02 |
| feature flag | See "Shadow mode (apply switch)". | §02 |
| File integrity check | Checks on a file's shape, columns, duplicates and dates before any step is allowed to change data from it. | §04 |
| FILTER clause | `COUNT(*) FILTER (WHERE ...)` computes several conditional counts in one pass. | §03 |
| Financial year and quarter | The Australian reporting year runs 1 July to 30 June, so the loader derives a year label and quarter for each date. | §02 |
| firm_id | See "Natural key versus surrogate id". | §02 |
| fixture workbook | See "ETL (extract, transform, load)". | §02 |
| foreign-key index | See "Index". | §03 |
| foreign keys | See "Load order (dimensions before facts)". | §02 |
| forward-fix | See "Rollback by stage". | §06 |
| Forward-only migration | Migrations only move forward: an applied file is never edited, and undoing is a later migration. | §03 |
| full-list fetch | See "In-memory filter, sort and page". | §05 |
| fuzzy match | See "Id map and fuzzy matching". | §02 |
| gated delivery | See "Plan, spec and implementation workflow". | §06 |
| generateStaticParams | See "Slug list (getAllSlugs)". | §05 |
| getAllSlugs | The service method that lists the addresses to build and put in the sitemap, with the same rules as the profile. | §05 |
| Git flow | See "Branch and promotion flow". | §06 |
| graceful degradation | See "Row-level tolerance". | §02 |
| GRANT | See "Grants and least privilege". | §03 |
| Grants and least privilege | Giving each role only the access it needs, which in Supabase often means revoking default grants first. | §03 |
| Guarded delete | A one-off delete that acts only when exactly one row matches and otherwise does nothing. | §04 |
| Guard threshold | A limit on how much one run may change; if a run would change more, it refuses and changes nothing. | §02 |
| Guard thresholds (10% register, 1% withdrawn) | Two limits in SQL functions: refuse if more than 10% of the register or 1% of current appointments would change. | §04 |
| hash suffix | See "Checksum name". | §02 |
| hasNoListedPractitioners | The firm rule that a unit with no listed practitioner is not a public page. | §05 |
| Header-row detection | Scanning the first 50 rows for the one containing our marker words instead of assuming the header is on a fixed row. | §02 |
| honest limit | See "Residual risk of a guard". | §04 |
| Hotfix branch | A branch for an urgent fix such as the privilege-escalation fix, merged to main. | §06 |
| hotfix migration | See "Safe one-off data fix". | §04 |
| HTML scraping | See "Web scraping". | §02 |
| HTTP client etiquette | See "In-memory download". | §02 |
| idempotency | See "Idempotent re-run". | §02 |
| idempotent DDL | See "Migration ordering". | §03 |
| idempotent fix | See "Safe one-off data fix". | §04 |
| idempotent keys | See "Checksum name". | §02 |
| Idempotent re-run | Running the same load twice leaves the same result as running it once. | §02 |
| Id map and fuzzy matching | A name-to-id dictionary loaded once into memory, with a looser 'one name contains the other' fallback for near matches. | §02 |
| ilike versus eq | `ilike` is case-insensitive and treats underscore as a wildcard, so names containing underscores are matched with `eq`. | §05 |
| immutable copy | See "Release-file archive". | §02 |
| incremental checkpoints | See "Test list before code, ordered task list". | §06 |
| independent jobs | See "Deploy by changed paths". | §06 |
| Index | A sorted lookup structure that lets Postgres find rows without reading the whole table. | §03 |
| Index-only scan | A plan in which an index alone supplies every column a query needs; not evidenced in this repo. | §03 |
| Inert migration | A migration whose objects change nothing until something uses them, so deploy order cannot break the site. | §06 |
| inferred members | See "Stand-in practitioner (UNREG-)". | §02 |
| ingestion job | See "ETL (extract, transform, load)". | §02 |
| in-memory buffer | See "In-memory download". | §02 |
| In-memory download | Keeping a downloaded file's bytes in memory instead of on disk, with a User-Agent and timeouts on the request. | §02 |
| In-memory filter, sort and page | Fetching a list once and filtering, sorting and slicing it in memory for exact counts. | §05 |
| in-memory PostgREST | See "pytest stand-in". | §05 |
| input validation | See "File integrity check". | §04 |
| invariants | See "Constraint (UNIQUE, composite key, CHECK)". | §03 |
| is_admin() | A SECURITY DEFINER helper that tells a policy whether the caller's profile is an admin or super admin. | §03 |
| isCountedPivotRow | The TypeScript mirror of the listed rule for rows already in memory. | §05 |
| IS DISTINCT FROM | A null-safe 'not equal' comparison. | §03, §04 |
| is_on_asic_register | The practitioner flag set only by `set_register_presence`, separate from the admin's visibility switch. | §02, §03, §04 |
| is_practitioner_listed | See "Shared SQL rule (is_practitioner_listed)". | §03 |
| ISR | See "Page cache refresh". | §05 |
| Joint appointment | One SBR shared by two practitioners, counted once per organisation and date. | §04 |
| JWT role claim | See "Database roles (anon, authenticated, service_role)". | §03 |
| keyset vs offset | See "Paging with range and limit". | §05 |
| Kill switch | See Emergency stop. | §04 |
| Known baseline failure | A test that already fails before a change and is recorded so it is not mistaken for a new failure. | §05 |
| known failures | See "Baseline and before-after comparison". | §05 |
| known gap | See "Residual risk of a guard". | §04 |
| landing table | See "Staging and audit row (stg_raw_data)". | §02 |
| landing zone | See "Release-file archive". | §02 |
| last_seen_release | The column holding the Released date of the newest release that contained a row. | §04 |
| last-seen stamp | See "Release stamp". | §04 |
| last write wins | See "De-duplication key". | §02 |
| least-privilege secrets | See "Secrets and settings outside the code". | §04 |
| Leftover rows | Appointments ASIC no longer publishes that the upsert-only loader kept, flagged by the withdrawn step. | §04 |
| "left the register" | See "Register presence step". | §02 |
| lenient parsing | See "Tolerant parsing and safe defaults". | §02 |
| lifecycle policy | See "Retention (keep newest N)". | §02 |
| Listed practitioner | A practitioner who is visible (admin switch) and on the ASIC register, as defined by `is_practitioner_listed`. | §03, §05 |
| Loading through the REST layer | The ETL writes over HTTPS to Supabase's REST interface with the service-role key instead of opening a database connection. | §02 |
| Load order (dimensions before facts) | Loading the things being pointed at first, then the fact rows that need their ids. | §02 |
| lock_timeout | A setting that makes a migration fail fast if it cannot get a lock, used for the index build. | §03 |
| log-based alerting | See "Stable alert phrase". | §02 |
| log contract | See "Stable alert phrase". | §02 |
| log contract tests | See "Log-phrase pin test". | §05 |
| logging.getLogger | See "Logging levels and named loggers". | §02 |
| Logging levels and named loggers | Messages carry a level (DEBUG to CRITICAL) and a logger name, with one summary line of counts per step. | §02 |
| log levels | See "Logging levels and named loggers". | §02 |
| Log-phrase pin test | A test that fails if the alert wording changes or if any other code writes the phrase. | §05 |
| log scrubbing | See "Secrets in logs (prevent, detect, rotate)". | §06 |
| lookup cache | See "Id map and fuzzy matching". | §02 |
| Makefile and pinned CLI | Using the Makefile targets and a pinned Supabase CLI so migrations behave the same everywhere. | §06 |
| make push | The Makefile rule that pushes migrations using a database URL from a local `.env`; used only with a go-ahead and never for dev or production. | §03, §06 |
| manual ingestion | See "Run modes (SCRAPE, PROCESS_FILE)". | §02 |
| mark-and-sweep | See "Withdrawn-appointments step". | §02 |
| mark_withdrawn_appointments | The SECURITY DEFINER function behind the withdrawn step, with its 1% guard. | §02, §03, §04 |
| materialised view | See "Stored (materialised) view". | §03 |
| materialised view refresh | See "Refreshing stored views". | §02 |
| maturity window | See "70-day rule (cut-off)". | §03 |
| maybeSingle | See "Not-found rule". | §05 |
| maybeSingle / single | Supabase calls returning one row; `single` errors with PGRST116 on none, `maybeSingle` returns null. | §05 |
| MD5 name hash | The 8-digit number from a hash of a name that makes a stand-in's `UNREG-` id deterministic. | §02 |
| MEASURED / CODE-CONFIRMED / INFERRED | The evidence tags used in plans; anything else is an open question. | §06 |
| measure first | See "Read-only investigation". | §06 |
| measuring the margin | See "Choosing a limit from real data". | §04 |
| merge | See "Upsert and conflict key". | §02 |
| merge-duplicates | See "Upsert and conflict key". | §02 |
| merge to deploy | See "Branch and promotion flow". | §06 |
| metric definition | See "Counting rules in SQL". | §03 |
| Migration | A numbered SQL file that moves the database one step forward. | §03, §06 |
| migration hygiene | See "Pre-push check". | §06 |
| Migration ordering | Files run in timestamp order, each in one transaction; older files use IF NOT EXISTS, newer ones are strict. | §03 |
| Migration-parity test | A test that reads migration SQL as text and asserts what it contains, tying TypeScript to the database. | §05 |
| mock chain | See "vitest mock of the Supabase client". | §05 |
| mode switch | See "Run modes (SCRAPE, PROCESS_FILE)". | §02 |
| monkeypatch | See "pytest stand-in". | §05 |
| monorepo deploys | See "Deploy by changed paths". | §06 |
| mutation | See "Write then refresh". | §05 |
| natural-key lookup | See "Tracing a one-SBR difference". | §04 |
| Natural key versus surrogate id | A natural key already exists in the real world (a company number); a surrogate id is a number the database invents for its own use. | §02 |
| Never-raises step | An optional step that catches its own errors, logs one stable line and returns, so it can never stop the load. | §02 |
| non-blocking alert | See "Visible alert without failure". | §04 |
| normalisation | See "Data cleaning (normalisation)". | §02 |
| Not-found rule | A record that must not be public returns a not-found result (PGRST116), which the page turns into a 404; real errors are thrown. | §05 |
| no-write investigation | See "Read-only investigation". | §06 |
| NULLIF | Turns a value into NULL when it equals another, used so dividing by zero gives NULL instead of an error. | §03 |
| object storage | See "Release-file archive". | §02 |
| observability-driven verification | See "Working without production access". | §06 |
| OC1 (no production access) | The owner constraint that everything is verified from the public site, alerts and logs. | §06 |
| offset bugs | See "Header-row detection". | §02 |
| One rule in one place | Each rule has one named definition; where it exists in SQL and TypeScript, a parity test compares them. | §05 |
| openpyxl | See "Reading Excel with pandas". | §02 |
| openpyxl / pandas | Python libraries used to build test workbooks and to read the real ones. | §02 |
| Open question | A numbered item in a plan for something that could not be confirmed, assigned to the owner, devops or the client. | §06 |
| open questions | See "Decision tables and tagged evidence". | §06 |
| Owner | The person who approves each plan and spec gate and who commits and pushes. | §06 |
| Page cache | The week-long cache of built pages, which must be cleared after the weekly data load. | §05 |
| Page cache refresh | Pages are cached for a week, so a clean ETL exit triggers a cache clear and CDN invalidation. | §05 |
| page parsing | See "Web scraping". | §02 |
| pagination | See "REST row limit (database side)". | §03 |
| pagination loop | See "Paging with range and limit". | §05 |
| Paging with range and limit | Reading in pages of 1,000 with `.range()`, or asking for only the top N with `.limit()`. | §05 |
| parameterised read | See "rpc call". | §05 |
| parity test | See "One rule in one place". | §05 |
| parse | See "Pydantic validation model". | §02 |
| partial load | See "Row-level tolerance". | §02 |
| path-filtered CI | See "Deploy by changed paths". | §06 |
| pd.ExcelFile | See "Reading Excel with pandas". | §02 |
| performance finding | See "Slow-query diagnosis (EXPLAIN ANALYZE, AS MATERIALIZED)". | §03 |
| period key | See "Financial year and quarter". | §02 |
| Personal project | A private copy of the database used to rehearse migrations and measure real data before dev. | §04, §06 |
| PGRST116 | The error code PostgREST returns when `.single()` finds no rows, reused as our not-found code. | §05 |
| pg_statistic | See "Planner statistics and ANALYZE". | §03 |
| pgTAP | SQL tests that run inside a rolled-back transaction with synthetic data, switching roles to prove permissions. | §03 |
| pgTAP from the service layer's view | The database tests that pin grants, policies and counting views which mocked tests cannot prove. | §05 |
| phase approval | See "Plan, spec and implementation workflow". | §06 |
| phrase pin tests | See "Stable alert phrase". | §02 |
| pinned CLI | The Supabase CLI fixed at one version (1.145.0) in the cloud migration build. | §03, §06 |
| placeholder rows | See "Stand-in practitioner (UNREG-)". | §02 |
| plain-language impact | See "Explaining a data change to a client". | §06 |
| plain view | See "View". | §03 |
| plan | See "pgTAP". | §03 |
| Planner statistics and ANALYZE | Row estimates Postgres uses to choose plans; a new column has none until `ANALYZE` runs. | §03 |
| Plan (restructuring plan) | An appointment of type 'Restructuring Plan'; a plan on or after an SBR for the same company makes that SBR a success. | §03 |
| Plan, spec and implementation workflow | Three reviewed stages per ticket: a plan of decisions and evidence, a spec of exact code and tests, then the implementation. | §06 |
| PL/pgSQL | See "SQL function and RPC". | §03 |
| policies | See "Row-level security (RLS)". | §03 |
| Postgres roles | See "Database roles (anon, authenticated, service_role)". | §03 |
| PostgREST | The service in front of Postgres that turns HTTP requests into SQL; it caps responses at 1,000 rows. | §02, §03, §05 |
| PostgREST query builder | Chaining `from().select().eq()` calls that become one HTTP request and one SQL query. | §05 |
| precomputed view | See "Stored (materialised) view". | §03 |
| preconditions | See "Completeness check". | §02 |
| Pre-edit recheck | Re-running a `schema_migrations` query on dev and production just before amending an unapplied migration. | §06 |
| pre-flight checks | See "File integrity check". | §04 |
| Pre-push check | Confirming a migration is new, unique, sorted last and applied nowhere before it is committed. | §06 |
| primary key | See "Natural key versus surrogate id". | §02 |
| Primary key and foreign key | A primary key identifies a row; a foreign key must point at a real row in another table. | §03 |
| Priority merge | When one company has several rows, the row with the highest priority (Restructuring first) overwrites the earlier details. | §02 |
| privileged function | See "SECURITY DEFINER". | §03 |
| process exit status | See "Exit code". | §02 |
| promotion pipeline | See "Branch and promotion flow". | §06 |
| Proxy mock | A vitest mock whose methods return itself so any query chain works, recording each call. | §05 |
| pruning | See "Retention (keep newest N)". | §02 |
| public key | See "Service layer is not the security boundary". | §05 |
| pydantic-settings | See "Settings with environment overrides". | §02 |
| Pydantic validation model | A Python class that states what a clean row looks like and normalises fields such as register numbers and company numbers. | §02 |
| pytest stand-in | A fake Supabase with failure switches so the ETL's failure paths can be tested without a real project. | §05 |
| query builder | See "PostgREST query builder". | §05 |
| query plan | See "Slow-query diagnosis (EXPLAIN ANALYZE, AS MATERIALIZED)". | §03 |
| query time limit | See "Statement and lock timeouts". | §03 |
| ranking | See "Window function (DENSE_RANK)". | §03 |
| raw file retention | See "Release-file archive". | §02 |
| raw log | See "Staging and audit row (stg_raw_data)". | §02 |
| Reading Excel with pandas | Opening a workbook once with `pd.ExcelFile` and reading the sheets we need, trying alternative sheet names and column spellings. | §02 |
| Read-only evidence and rehearsal | Investigating with read-only transactions on real databases and rolled-back transactions on local ones. | §04 |
| Read-only investigation | Finding out what is true with methods that cannot change anything, before designing. | §06 |
| Read-only transaction | `BEGIN READ ONLY ... ROLLBACK`, used to investigate real databases without any risk of writing. | §04, §06 |
| Real-file test | A test gated by an environment variable that skips when the ASIC file is missing and refuses any non-local database. | §05 |
| Rebuilding views safely | Appending columns, dropping by exact signature without CASCADE, and restating options that `OR REPLACE` clears. | §03 |
| reconciliation | See "Register presence step". | §02 |
| reconciliation counts | See "Completeness check". | §02 |
| Reconciliation (tie-out) | Computing the same number two ways, from the source file and from our database, and checking they agree. | §04 |
| reference data lookup | See "Id map and fuzzy matching". | §02 |
| referential integrity | See "Primary key and foreign key". | §03 |
| referential order | See "Load order (dimensions before facts)". | §02 |
| Refreshing stored views | Rebuilding the pre-computed practitioner view after data changes, with `REFRESH MATERIALIZED VIEW CONCURRENTLY`. | §02 |
| REFRESH MATERIALIZED VIEW CONCURRENTLY | Rebuilds a stored view without blocking readers; it requires a unique index on the view. | §02, §03 |
| refresh_practitioner_stats | The function that refreshes the stored practitioner view; called by the ETL and by admin writes. | §02, §03, §05 |
| registered_liquidator_no | See "Natural key versus surrogate id". | §02 |
| Register presence step | The weekly step that marks practitioners absent from ASIC's register file as off the register, and restores them if they return. | §02 |
| regression check | See "Baseline and before-after comparison". | §05 |
| Rehearsal on a personal copy | Applying a migration to a private copy of the database with real-shaped data before dev. | §06 |
| Release-file archive | A private copy of every ASIC file as downloaded, kept in a storage bucket. | §02 |
| Release metadata (Released and Data-to dates) | The two dates inside every ASIC file saying when it was released and what period it covers, read with tolerant regular expressions. | §02 |
| release process | See "Running migrations (Makefile, pinned CLI)". | §03 |
| Release stamp | The release date written on each row loaded, used to spot rows a newer release no longer contains. | §04 |
| release stamping | See "Withdrawn-appointments step". | §02 |
| release stamp source | See "Release metadata (Released and Data-to dates)". | §02 |
| remote procedure call | See "rpc call". | §05 |
| replay | See "Idempotent re-run". | §02 |
| report-only | See "Shadow mode (apply switch)". | §02 |
| report-only mode | See "Apply versus shadow switch". | §04 |
| repository | See "Service layer". | §05 |
| reproducible tooling | See "Makefile and pinned CLI". | §06 |
| requests | See "Loading through the REST layer". | §02 |
| residual risk | See "Residual risk of a guard". | §04 |
| Residual risk of a guard | The failures a guard will not catch, written down and accepted because the flag is reversible. | §04 |
| Resolved SBR | An SBR dated before the 70-day cut-off, old enough to be judged a success or not. | §03 |
| REST API | See "Loading through the REST layer". | §02 |
| REST row limit (database side) | The REST layer returns at most 1,000 rows per request without saying so, which shapes how functions return results. | §03 |
| result cap | See "REST row limit (database side)". | §03 |
| result limit | See "Row cap guard (assertUnderRowLimit)". | §05 |
| result object | See "Result wrapper (ok, fail)". | §05 |
| results_eq | See "pgTAP". | §03 |
| Result wrapper (ok, fail) | Every service returns data with a message or an error with a message, through the `ok` and `fail` helpers. | §05 |
| Retention (keep newest N) | After a successful upload, deleting the oldest archived files beyond the newest N per series; 0 keeps everything. | §02 |
| RETURNS TABLE | See "SQL function and RPC". | §03 |
| revalidate | See "Page cache refresh". | §05 |
| Revalidation | Clearing a page cache so pages rebuild with new data; fired when the ETL task stops with exit code 0. | §05 |
| reversible change | See "Soft flag versus delete". | §04 |
| revert strategy | See "Rollback by stage". | §06 |
| REVOKE | See "Grants and least privilege". | §03 |
| RLS | See "Row-level security (RLS)". | §03 |
| role-switching tests | See "pgTAP from the service layer's view". | §05 |
| Rollback by stage | Deciding before shipping how each stage is undone, always by a later migration or a revert through the normal deploy. | §06 |
| rollback plan | See "Rollback by stage". | §06 |
| rolled-back transaction | See "Read-only evidence and rehearsal". | §04 |
| root-cause analysis | See "Tracing a one-SBR difference". | §04 |
| rotation | See "Retention (keep newest N)". | §02 |
| Row cap guard (assertUnderRowLimit) | A guard that throws when a read returns as many rows as the API cap, so truncated data is never shown as complete. | §05 |
| row estimates | See "Planner statistics and ANALYZE". | §03 |
| row-level guard | See "Trigger". | §03 |
| Row-level security (RLS) | A table rule limiting which rows a role may read or change, enforced inside the database. | §03 |
| Row-level tolerance | Skipping, logging and counting rows that fail instead of cancelling the whole file. | §02 |
| rpc | See "SQL function and RPC". | §03 |
| rpc call | Calling a SQL function by name from the service layer, passing only the arguments that apply. | §05 |
| rule function | See "Shared SQL rule (is_practitioner_listed)". | §03 |
| Run modes (SCRAPE, PROCESS_FILE) | The two ways the ETL gets its input: scraping the ASIC site on schedule, or draining a queue of manually uploaded files. | §02 |
| Running migrations (Makefile, pinned CLI) | Local `make` targets and a pinned Supabase CLI in a cloud build, started only when migration files change. | §03 |
| runtime configuration | See "Config table threshold". | §05 |
| Safe one-off data fix | Find the row by natural key, delete only if exactly one matches, refresh what is stored, and keep an undo path. | §04 |
| safe to repeat | See "Idempotent re-run". | §02 |
| safety rail | See "Guard threshold". | §02 |
| Safety tests | Tests that assert the threshold boundary, 'nothing changed' on every refusal, the alert phrase and the function privileges. | §04 |
| sanity check | See "Guard threshold". | §02 |
| sanity limit | See "Guard thresholds (10% register, 1% withdrawn)". | §04 |
| saved query | See "View". | §03 |
| SBR | A small business restructuring: an appointment of type 'Restructuring', counted once per organisation and date. | §03 |
| schema contract tests | See "Migration-parity test". | §05 |
| schema evolution | See "Rebuilding views safely". | §03 |
| scratch database | See "Read-only evidence and rehearsal". | §04 |
| search_path | The list of schemas a function looks in for names; pinned so a look-alike table cannot hijack it. | §03 |
| search path hijack | See "SECURITY DEFINER". | §03 |
| secret hygiene | See "Secrets in logs (prevent, detect, rotate)". | §06 |
| Secrets and settings outside the code | Keys and limits live in a secret store per stage and reach the task as environment variables. | §04 |
| Secrets in logs (prevent, detect, rotate) | Never log values, test it with a planted canary string, and rotate in the secret store if one ever leaks. | §06 |
| Secrets Manager | The cloud secret store holding the service-role key and tuning values per stage. | §04, §06 |
| SECURITY DEFINER | A function that runs with its owner's rights, so it must pin `search_path` and have its execute grants restricted. | §03 |
| security_definer_view lint | See "security_invoker view". | §03 |
| security_invoker = on | See "security_invoker view". | §03 |
| security_invoker view | A view that runs with the caller's rights, so row-level security on the underlying tables applies to the caller. | §03 |
| sent vs saved | See "Completeness check". | §02 |
| SEO slug | See "Slug and slug collision". | §02 |
| SERIAL | See "Primary key and foreign key". | §03 |
| Series 1/2 | The ASIC workbook of appointments (the facts), loaded second. | §02 |
| Series 4A | The ASIC workbook of registered liquidators (the register), loaded first. | §02 |
| Service layer | Functions between the pages and the database that own the data rules, so pages never query directly. | §05 |
| Service layer is not the security boundary | Services use the public key, so row-level security in the database is the real gate. | §05 |
| service_role | The trusted database role used by the ETL and server code; it bypasses row-level security. | §02, §03 |
| Service-role key | The credential with full access that the ETL uses; never logged or committed. | §02, §04 |
| set_register_presence | The SECURITY DEFINER function behind the register step, with its 10% guard and its `p_apply` switch. | §02, §03, §04 |
| Settings with environment overrides | A typed pydantic-settings class with defaults in code and values from environment variables or a local `.env` file. | §02 |
| SHA-256 | See "Checksum name". | §02 |
| shadow database | See "Rehearsal on a personal copy". | §06 |
| Shadow mode (apply switch) | Running a step fully but writing nothing, only logging what it would do, until a switch turns it on. | §02 |
| shared helper | See "Shared SQL rule (is_practitioner_listed)". | §03 |
| Shared SQL rule (is_practitioner_listed) | A small function holding a rule used in many queries, so 'listed' means the same everywhere. | §03 |
| sheet | See "Reading Excel with pandas". | §02 |
| single definition | See "Shared SQL rule (is_practitioner_listed)". | §03 |
| Single definition view | One view (such as `fact_appointments_current`) that holds the meaning of a term so every reader agrees. | §03 |
| Sitemap | The list of public addresses for search engines, built from the same slug lists as the static pages. | §05 |
| skipif | See "Real-file test". | §05 |
| Slow-query diagnosis (EXPLAIN ANALYZE, AS MATERIALIZED) | Reading the query plan and timings, then forcing a repeated subquery to run once with `AS MATERIALIZED`. | §03 |
| Slug and slug collision | A slug is the readable part of a web address; a collision is two names that produce the same slug, handled by never rewriting a stored one. | §02 |
| slugify | See "Slug and slug collision". | §02 |
| Slug list (getAllSlugs) | The list of addresses that should exist, using the same filters as the profile page so the sitemap never lists a 404. | §05 |
| snapshot diff | See "Baseline and before-after comparison". | §05 |
| snapshot table | See "Stored (materialised) view". | §03 |
| soak on dev | See "Verify on dev before production". | §06 |
| soft deactivate | See "Register presence step". | §02 |
| soft delete | See "Soft flag versus delete". | §04 |
| soft failure | See "Visible alert without failure". | §04 |
| soft flag | See "Withdrawn-appointments step". | §02 |
| Soft flag versus delete | Marking a row as withdrawn or off-register instead of deleting it, so history is kept and the change can be reversed. | §04 |
| SQL function and RPC | Logic stored in the database that takes arguments and is called by name from the website. | §03 |
| SQL tests | See "pgTAP from the service layer's view". | §05 |
| SQL text assertions | See "Migration-parity test". | §05 |
| SQL unit tests | See "pgTAP". | §03 |
| Stable alert phrase | A fixed piece of log wording the alerting searches for, treated as a contract and pinned by a test. | §02 |
| stage flag | See "Stage rule". | §02 |
| stage gates | See "Plan, spec and implementation workflow". | §06 |
| Stage rule | Archiving only on the environments listed in a setting (production by default); anywhere else the archive call exits immediately. | §02 |
| Staging and audit row (stg_raw_data) | One row per downloaded file recording its source, series and dates, which also doubles as the manual-upload queue. | §02 |
| staging rehearsal | See "Rehearsal on a personal copy". | §06 |
| stakeholder communication | See "Explaining a data change to a client". | §06 |
| Stamp (release) | See Release stamp. | §04 |
| stand-in | See "ETL (extract, transform, load)". | §02 |
| Stand-in practitioner (UNREG-) | A hidden placeholder practitioner with a deterministic `UNREG-` number, created so an appointment naming an unknown person is not lost. | §02 |
| Stand-in (test double) | A fake that behaves like a real service for tests, such as an in-memory Supabase. | §02, §05 |
| star schema | See "Dimension and fact tables". | §03 |
| star schema load | See "Load order (dimensions before facts)". | §02 |
| Statement and lock timeouts | Limits that cancel a running query or give up waiting for a lock; the anon role has 3 seconds, authenticated 8. | §03 |
| statement_timeout | A role setting that cancels a query after a set time; 3 seconds for anon and 8 for authenticated. | §03 |
| static site generation | See "Slug list (getAllSlugs)". | §05 |
| stg_raw_data | See "Staging and audit row (stg_raw_data)". | §02 |
| stored function | See "SQL function and RPC". | §03 |
| stored function call | See "rpc call". | §05 |
| Stored (materialised) view | A view whose result is saved like a table and refreshed on demand; fast to read, only as fresh as its last refresh. | §03 |
| structured logging | See "Logging levels and named loggers". | §02 |
| stub records | See "Stand-in practitioner (UNREG-)". | §02 |
| success vs failure | See "Exit code". | §02 |
| supabase db push | See "Running migrations (Makefile, pinned CLI)". | §03 |
| SUPABASE_MAX_ROWS | The constant 1,000 that records the hosted API row limit and drives the row-cap guard. | §05 |
| Supporting index | An index added to speed up one measured slow query. | §03 |
| surrogate key | See "Primary key and foreign key". | §03 |
| table statistics | See "Planner statistics and ANALYZE". | §03 |
| TC-P / TC-V / TC-R | Test-case id prefixes for pgTAP, vitest and pytest cases, tied to plan sections. | §05, §06 |
| TDD | See "Test-first (red, then green)". | §05 |
| test double | See "pytest stand-in". | §05 |
| test doubles | See "ETL (extract, transform, load)". | §02 |
| Test-first (red, then green) | Writing the tests before the code and seeing them fail first, so a passing test proves something. | §05 |
| Test list before code, ordered task list | Every test case listed with an id before coding, and tasks in a fixed order that each end at a check. | §06 |
| test plan first | See "Test list before code, ordered task list". | §06 |
| tests before code | See "Test-first (red, then green)". | §05 |
| threshold tuning | See "Choosing a limit from real data". | §04 |
| throws_ok | See "pgTAP". | §03 |
| tie-out | See "Reconciliation (tie-out)". | §04 |
| timestamp ordering | See "Migration ordering". | §03 |
| Tolerant parsing and safe defaults | A bad setting value logs one warning and falls back to the safest default instead of stopping the job. | §02 |
| Tolerating a missing column | Detecting that a new column is not in the database yet and running the old way with an alert instead of crashing. | §02 |
| tombstone | See "Withdrawn-appointments step". | §02 |
| tool version pinning | See "Makefile and pinned CLI". | §06 |
| Tracing a one-SBR difference | Finding the single extra row behind a count that was one too high and showing it was a stale appointment ASIC had removed. | §04 |
| transaction per file | See "Migration ordering". | §03 |
| Trigger | A function that runs automatically before or after a row is inserted, updated or deleted. | §03 |
| trigger function | See "Trigger". | §03 |
| tunable limit | See "Config table threshold". | §05 |
| twelve-factor | See "Settings with environment overrides". | §02 |
| twelve-factor config | See "Secrets and settings outside the code". | §04 |
| Two-merge release | Shipping a schema-dependent change as migrations and ETL first, then the code that reads them after the migration succeeds. | §06 |
| Undo migration | A later migration (such as one clearing `withdrawn_release`) that reverses an earlier change. | §04, §06 |
| undo path | See "Rollback by stage". | §06 |
| unknown member | See "Stand-in practitioner (UNREG-)". | §02 |
| Upsert and conflict key | Insert a row, or update it if one with the same key exists; the conflict key names the columns that decide 'exists'. | §02 |
| URL slug | See "Slug and slug collision". | §02 |
| User-Agent | The header that says who is making a request; the scraper sends one naming the project. | §02 |
| USING | See "Row-level security (RLS)". | §03 |
| USING and WITH CHECK | In a policy, USING selects which existing rows a role may touch and WITH CHECK validates what the row becomes. | §03 |
| v_asic_metadata | The small view giving the latest release and data-to dates per series, which the 70-day rule reads. | §03 |
| Verify on dev before production | Repeating the same checks on dev first, then doing the same merges to main. | §06 |
| version stamp | See "Release stamp". | §04 |
| View | A saved SELECT with a name; it stores no data and is re-run on every read. | §03 |
| view migration | See "Rebuilding views safely". | §03 |
| vi.hoisted | See "vitest mock of the Supabase client". | §05 |
| vi.hoisted / vi.mock | vitest tools to share state and replace a module before it is imported. | §05 |
| vi.mock | See "vitest mock of the Supabase client". | §05 |
| virtual table | See "View". | §03 |
| Visible alert without failure | An alert for a refused safety step while the task still exits 0, so the data loads and pages still refresh. | §04 |
| vitest mock of the Supabase client | A Proxy that returns queued results and records every call, so service rules are tested without a database. | §05 |
| v_market_period_bounds | The view holding the data end, the cut-off date and the last resolved month for new code. | §03 |
| volatility | See "SQL function and RPC". | §03 |
| v_practitioner_stats | The one stored view: per-practitioner totals, rates, rankings and the `is_listed` flag. | §03 |
| watermark | See "Release metadata (Released and Data-to dates)". | §02 |
| Web scraping | Reading a web page as data by finding the links we want, here by matching the wording of ASIC's link text. | §02 |
| Window function (DENSE_RANK) | A calculation over a set of rows without collapsing them, used here to rank practitioners. | §03 |
| WITH CHECK | See "Row-level security (RLS)". | §03 |
| Withdrawn-appointments step | The step that stamps each loaded row with its release and, after a complete load, flags current rows the release no longer contains. | §02 |
| withdrawn_release | The column holding the release from which a row was first missing; NULL means current. | §03, §04 |
| Working without production access | Proving a change from public figures, alert messages and log summary lines, plus numbers computed from the source file. | §06 |
| work queue | See "Run modes (SCRAPE, PROCESS_FILE)". | §02 |
| "works on dev" | See "Environment drift". | §04 |
| Write then refresh | Validate, apply the business rule, write, then refresh the stored view the public reads. | §05 |


---

# 08 — Interview cards: 40 questions answered from SBR Success

Each card has a short answer you could say out loud, the real example behind it, and where to read more (§ = section of this guide). The examples are real figures and files from the repository at commit `a63750a9`; where a number is a measured figure from a plan, the plan is named. Say "I" only for work you can show in the history; the CV stories in section 09 mark which pieces to check.

---

## A. Data pipelines and ETL

**Q1. Walk me through the pipeline you work on.**
It is a weekly Python job that scrapes two Excel files from the regulator, cleans and validates them, upserts them into Postgres through Supabase's REST layer, runs two guarded steps (who is still on the register, which appointments were withdrawn), refreshes one stored view, archives the raw files and exits. Series 4A (the register) loads first so practitioners exist when Series 1/2 (the appointments) are matched to them. Every write is safe to repeat.
*Example:* one run = settings check, scrape, 4A load plus register step, 1/2 load plus withdrawn step, view refresh, exit code. *Read:* §02 Part 1.

**Q2. How did you make the pipeline idempotent?**
Every load is an upsert on a natural key, so the full latest file can be loaded every week without duplicates. Unknown people get a stand-in whose number comes from a hash of the name, so a re-run finds the same stub. Existing firms are re-sent with their stored slugs, the release-order check lets the same release pass again, and archive file names come from the file's content, so a repeat overwrites itself with the same bytes.
*Example:* a test loads a real release twice into an empty local database and expects the second run to mark and return nothing (`TC-R241`). *Read:* §02 "Idempotent re-runs".

**Q3. Natural key or surrogate id, and which did you load on?**
A natural key exists in the real world (a company number, a register number); a surrogate id is invented by the database. We upsert on natural keys because the source has no ids, then use the returned surrogate ids to link the fact rows to the dimensions.
*Example:* practitioners on `registered_liquidator_no`, organisations on `acn_no`, facts on `unique_appointment_key`. *Read:* §02 "Natural keys versus surrogate ids".

**Q4. How do you handle a source whose layout changes?**
Detect, do not assume. The header row is found by scanning for marker words, sheets are chosen through a fallback chain, columns are read by trying several spellings, and the steps that can change data run strict checks on the file's shape and refuse rather than guess.
*Example:* `find_header_row` scans the first 50 rows; the withdrawn step requires a sheet named "Data set" and eight required columns. *Read:* §02 "Finding the header row", §04 "File integrity checks".

**Q5. What do you do with bad rows?**
Skip, log and count them, and carry on. Restructuring rows, the ones the business cares about, get louder logging. The counts matter later: rows never loadable are counted apart from rows lost because a write failed, and only a complete load may flag withdrawals.
*Example:* `LoadCompleteness` tracks skipped rows, dropped rows and fact batches that saved fewer rows than sent. *Read:* §02 "Row-level tolerance".

**Q6. How do you deal with an entity you do not recognise?**
Create a stand-in rather than drop the data. An appointment naming an unknown liquidator gets a hidden placeholder practitioner with a deterministic `UNREG-` number, so counts stay complete and the register step knows to leave stand-ins alone.
*Example:* the number is eight digits from an MD5 hash of the name; the stand-in has `is_active_in_marketplace = false`. *Read:* §02 "Stand-in rows".

**Q7. How did you keep public URLs stable when the data changed?**
Slugs are treated as immutable. Existing firms are re-sent with their stored slug, and a new name whose slug is already owned is skipped and logged instead of overwriting or renaming. If the stored firms cannot be read, the whole firm upsert is skipped, because sending firms without their slugs could rewrite public URLs.
*Example:* the firm slug fix (c44b87b5) and its tests "dev state, both twins" and "production state, the new spelling is skipped". *Read:* §02 "Slug generation and collisions".

**Q8. Why does your job exit 0 when a step refuses?**
Because the data did load and refusals are expected outcomes, not crashes. The website's cache refresh only fires when the ETL task exits 0, so exiting 1 would also freeze new pages. The news travels through a stable error line and a red Slack message instead. Exit 1 is kept for "the process itself broke".
*Example:* `ias/lib/constructs/etl.ts` triggers revalidation on `exitCode: [0]`. *Read:* §02 "Exit codes", §04 "Alerts visible without failing".

**Q9. How do you archive raw data?**
Each downloaded file is uploaded untouched to a private bucket before it is transformed, named from its release dates plus the first eight characters of its SHA-256, so uploads are idempotent without an existence check. It runs only on listed stages, is best-effort (a failure is an error line, not a failed run), and optional retention keeps the newest N files per series.
*Example:* `series-1-2/<released>_to-<data_to>_<sha8>.xlsx`. *Read:* §02 "The release-file archive", "Checksum names", "Retention".

**Q10. How do you manage configuration and secrets in a job like this?**
One typed settings class: defaults in code, overrides from environment variables, a local `.env` for development. Tuning values are parsed leniently (a bad value warns and falls back to a safe default), but missing credentials fail fast. In the cloud, values come from Secrets Manager per stage, so a limit can be raised without a deploy.
*Example:* `REGISTRY_MAX_ABSENT_SHARE`, `APPOINTMENTS_MAX_WITHDRAWN_SHARE`, `ASIC_ARCHIVE_KEEP`. *Read:* §02 "Settings", "Tolerant parsing", §04 "Secrets and settings".

---

## B. Postgres and SQL

**Q11. View versus materialised view, and how do you refresh one without blocking readers?**
A view re-runs its query on each read; a materialised view stores the result, so reads are fast but only as fresh as the last refresh. `REFRESH MATERIALIZED VIEW CONCURRENTLY` rebuilds it without blocking readers and needs a unique index.
*Example:* `v_practitioner_stats` with a unique index on `practitioner_id`, refreshed by `refresh_practitioner_stats()` at the end of the ETL and after admin changes. *Read:* §03 "Stored views".

**Q12. What is SECURITY DEFINER and how do you use it safely?**
It runs a function with its owner's rights, which lets a low-privilege caller do one narrow thing. It is safe only with a pinned `search_path`, execute revoked from public roles, and an explicit grant to the one role that needs it.
*Example:* `mark_withdrawn_appointments` is definer with `SET search_path = public`, revoked from `PUBLIC, anon, authenticated` and granted to `service_role`. *Read:* §03 "SECURITY DEFINER".

**Q13. What does `security_invoker` on a view do?**
It makes the view run with the caller's rights, so row-level security on the tables underneath applies to whoever asks. Without it a view runs as its owner and can expose rows the caller should not see.
*Example:* four research views ran as definer and tripped Supabase's `security_definer_view` lint; the fix moved the access rule into the table's own policy and set the views to invoker. *Read:* §03 "security_invoker views".

**Q14. How did you use row-level security?**
Every table has it on. Public data has a read policy for `anon`; admin tables use `is_admin()` for all operations; users may touch their own profile row; ETL tables have a service-role policy. Because the website talks to the database with a public key, the policies are the real access control.
*Example:* `profiles` select/update for own row or admin; insert and delete for super admin only. *Read:* §03 "Row-level security".

**Q15. What is the default-privileges trap in Supabase?**
New functions are executable by `PUBLIC` and, through the project's default privileges, by `anon` and `authenticated`. So a function meant for the ETL must be explicitly revoked from those and granted to `service_role`.
*Example:* the comment in the withdrawn migration and the pgTAP checks with `has_function_privilege`. *Read:* §03 "Grants and least privilege".

**Q16. When would you use a trigger?**
For a rule no writer may bypass. We rate-limit lead inserts per email, create a profile when a login appears, and guard columns on `profiles` because row-level security limits rows, not columns.
*Example:* after a privilege-escalation finding, a `BEFORE UPDATE` trigger blocks changing role, firm, email or verification unless the caller is a trusted process or a super admin; the trigger is deliberately `SECURITY INVOKER`. *Read:* §03 "Triggers".

**Q17. How do you keep a metric consistent across many queries?**
Give each definition one home and a name: `fact_appointments_current` for "current appointment", `is_practitioner_listed()` for "listed", `v_market_period_bounds` for the cut-off in new code. Where the website needs the rule in TypeScript, one mirrored helper exists and a test compares them.
*Example:* the directory count equals the headline count because both use the same function. *Read:* §03 "One shared SQL rule", §05 "One rule in one place".

**Q18. A public query is timing out. What did you do?**
Measured first with `EXPLAIN ANALYZE` in a rolled-back transaction. Two views were re-running a correlated `EXISTS` once per outer row because the CTE was inlined. Adding `AS MATERIALIZED` forced a single evaluation, with identical output.
*Example:* one view went from 2.66 s to 137 ms for a busy practitioner against the anon role's 3-second limit; another from about 12.5 s to about 136 ms. *Read:* §03 "Reading a slow query".

**Q19. Why did you run `ANALYZE` in a migration?**
Adding a column does not gather statistics for it, and autovacuum waits for row changes. The planner guessed the new `withdrawn_release IS NULL` filter kept about 0.5% of rows and chose plans that ran past the 3-second anon limit for every reader of the new view.
*Example:* `ANALYZE public.fact_appointments;` as its own migration. *Read:* §03 "Planner statistics".

**Q20. Tell me about a SQL counting pitfall you hit.**
`COUNT(DISTINCT (a, b))` over a `LEFT JOIN` counts a phantom row, because a tuple of two NULLs is a value, not NULL. It inflated plan counts by one per group. We replaced it with a scalar `COUNT(sd.organisation_id)`, which ignores NULLs.
*Example:* the fix in `20260925074321` and the finding that documents it. *Read:* §03 "Counting rules in SQL".

**Q21. How do you handle an API that silently truncates results?**
Make it loud. The REST layer caps a response at 1,000 rows without saying so, so a guard right after each large read throws if the count reaches the cap, with a message of counts only. At the database end, functions aggregate before returning.
*Example:* `assertUnderRowLimit("practitioner list", n)` and its boundary tests at cap minus one, at the cap and above. *Read:* §05 "The API row cap".

---

## C. Data safety

**Q22. How do you stop a bad input file from corrupting production data?**
Layers. Tolerant settings, file integrity checks in Python, a completeness check on the load, a threshold guard inside the SQL function that raises before writing, soft flags so nothing is deleted, a visible alert, and tests that pin all of it.
*Example:* a file missing its last 30 days would flag 1,398 of 77,166 appointments (1.81%) against a 1% limit, so the function refuses, the ETL logs one alert line, and nothing changes. *Read:* §04 Part 1.

**Q23. How did you choose the threshold values?**
By measuring both ends on real data. The biggest normal weekly change was well under the limit and the smallest failure we had to catch was well over it.
*Example:* normal churn 0.09%, ten weeks of real churn 0.38%; a missing month 2.89%, a missing 30 days 1.81%; so 1% sits 2.6 times above the first and 1.8 times below the smallest failure. For the register: 12 of 667 (1.8%) and 28 of 690 (4.1%) against about 63% for a one-sheet file, so 10%. *Read:* §04 "Choosing a limit from real data".

**Q24. Soft delete or hard delete, and why?**
Soft. A delete cannot be undone and loses history. A flag (`withdrawn_release`, `is_on_asic_register`) keeps the row, readers skip it, and a row that reappears in a later release is restored automatically.
*Example:* plan 32 rejected "hard delete plus a backup table" because a returning row would come back with a new id. *Read:* §04 "Soft flags versus deletes".

**Q25. What is shadow mode and when did you use it?**
Running a step fully but writing nothing, only logging what it would do. The register step ships that way: `p_apply` defaults to false in the SQL function and `REGISTRY_PRESENCE_APPLY` defaults to false. We compared the logged ids with read-only queries before turning it on. The withdrawn step skipped it by a project constraint and relies on the guard and the reversible flag.
*Read:* §04 "Apply versus shadow".

**Q26. How do you know your numbers are right?**
Reconcile against the source. A test computes the expected counts from the ASIC file with the loader's own rules and compares them with the site; inside the database, sub-totals are tied back to national totals with a gap of zero.
*Example:* the 23 November release should give 7,025 SBRs started and 71,958 appointments excluding plans. *Read:* §04 "Reconciling our figures".

**Q27. Tell me about a time a number did not match.**
Our SBR count was one higher than the regulator's file. The repo records the cause: a Restructuring appointment ASIC had removed after our 17 August load, which stayed because the loader only inserts and updates. It was removed by natural key in a guarded migration, and the experience led to the general withdrawn-appointments mechanism.
*Read:* §04 "Tracing a difference of one SBR".

**Q28. How do you make a one-off data fix safe?**
Find the row by natural key (ids differ between environments), count matches first, delete only if exactly one matches, do nothing with a notice or warning otherwise, refresh whatever is stored, and note any manual follow-up. Undo is a later migration.
*Example:* `20261107160845_remove_stale_restructuring...`. *Read:* §04 "Safe one-off data fixes".

**Q29. How do you keep secrets out of logs?**
Log counts, never values; test it by planting a canary string in an exception and asserting it never appears in captured logs; keep secrets in a secret store per stage, so rotation needs no code change.
*Example:* `TC-R310` and `TC-R321` plant `service-role-key-must-never-be-logged`. *Read:* §06 "Handling secrets in logs".

---

## D. Service layer and testing

**Q30. Why a service layer, and where should data rules live?**
Pages ask for "the leaderboard" or "this firm" and the service knows which view, which cut-off and what counts as public, so a rule changes in one place and is testable without rendering. It is not a security boundary: services run with the public key, so row-level security does the gating.
*Example:* `practitionerService.getBySlug` answers not-found for anyone the list would not show. *Read:* §05 "The service layer pattern".

**Q31. How do you tell "not found" from "failed"?**
A record that must not be public returns a not-found result with `PGRST116`, which the page turns into a 404. A real read error is thrown so a page is never built or cached as not found from a guess, which matters because pages are cached for a week.
*Example:* a firm with no listed practitioner. *Read:* §05 "Not found rules".

**Q32. How do you test across the layers?**
Each layer is proved where it can be: pgTAP for grants, policies and counting views (as each role, rolled back); pytest with an in-memory fake of Supabase for the ETL; vitest with a mocked client for service rules; parity tests that read migration SQL to tie TypeScript to the database; and gated real-file tests for numbers that only a real file can prove.
*Read:* §05 Part 3 "Which test proves what".

**Q33. Do you write tests first?**
Yes. The plan lists every case with an id, the tests are written and run red, then the code is written until they pass. The register pgTAP file says "Written BEFORE the three migrations are applied".
*Read:* §05 "Test-first", §06 "Tests listed in full before any code".

**Q34. How do you test something that needs a file you cannot commit?**
Gate it. `TC-R240` only runs when `ASIC_SERIES_1_2_FILE` points at a file and is skipped otherwise; the slow local-database tests also require a localhost address and refuse any other host. Fast stand-ins reproduce the same scenarios in every run.
*Read:* §05 "Real-file tests".

**Q35. What is a baseline and why record failures?**
Before a big change you record test counts, known failures and a snapshot of the database objects; after it, the failures must be identical and the differences exactly the intended ones. Without that you cannot say whether a red test is yours.
*Example:* 13 vitest failures already present at HEAD and unchanged after the withdrawn-appointments change; an md5 of every other column proves only `withdrawn_release` changed. *Read:* §05 "Baseline failures".

---

## E. Delivery and communication

**Q36. How do you handle code and migrations deploying out of order?**
Make each tolerate the other being early. The ETL probes for the new column and, if missing, runs the old way with one alert; the frontend reads ship in a second merge after the migration succeeds; and the migrations are additive and inert until used.
*Example:* a missing-column error (42703) becomes `ReleaseColumnMissing` and "the database does not have the release columns yet". *Read:* §06 "Migrations and deploy-ordering races".

**Q37. What is your migration discipline?**
Forward-only: an applied migration is never edited, undo is a later migration, headers state the rollback, files are checked before pushing, the CLI is pinned, and dev and production only receive migrations through the merge workflow. One narrow exception: an unapplied file can be amended if we prove no shared database has applied it.
*Read:* §03 "Forward-only migrations", §06 "The pre-push check".

**Q38. How do you verify a change when you cannot touch production?**
Design the change to prove itself from outside: a one-line summary with counts in the log, a stable alert phrase, and public figures that must equal numbers computed from the same source file. The plan lists the exact check for each step and keeps revert as a pull request through the normal deploy.
*Read:* §06 "Working without production access".

**Q39. Describe your branch and release flow.**
Feature branches merge to dev, which deploys to development; after checking there, the same change merges to main for production. The branch selects the environment in the workflows, migrations run in an independent job and never as part of deploy-all, and a manual migration run needs a typed confirmation.
*Read:* §06 "The branch and promotion flow".

**Q40. How do you explain a data change to a non-technical client?**
Plain questions with numbers: what moves, from what to what, what does not change, and what we recommend. We expressed a 1% limit as "1 in 100" beside what normal weeks look like (about 1 in 260), and said plainly that a file missing only its last week or two would slip under.
*Example:* the "all appointments" figure drops from 72,026 to about 71,958, while SBR counts and success rates do not change. *Read:* §06 "Explaining a data change to a client".

---

## Quick self-test

- Say Q1 in under a minute without notes.
- For Q8 and Q22, name the exact file or migration you would open to show the evidence.
- Pick any card and add the trade-off in one sentence.


---

# 09 — CV stories and bullets

Nine project stories in situation, task, action, result form, then eight CV bullets. Rules I followed: every claim is something the code, migrations, tests or plans support, and where an outcome is not recorded in the repository I left a **[number]** placeholder for you to fill from your own knowledge (production counts, incidents avoided, hours saved). Counts such as "29 objects" or "89 assertions" are repository facts at commit `a63750a9`. The git history shows the repository's configured user as the author of the key files behind stories 1 to 9 (the ETL steps, the migrations and their tests); the hotfix in story 7 was built on a teammate's first fix, so describe your part as the amendments, the guard trigger and the tests. Check each story against your own memory before using it.

---

## Part 1 — Project stories

### Story 1 — Hiding practitioners who left the ASIC register, with a 10% guard
- **Situation:** the public directory kept showing practitioners who had dropped off ASIC's register of registered liquidators, because the weekly loader only inserted and updated rows. A wrong "hide everyone" from a damaged file would have been far worse than a stale name.
- **Task:** hide people who leave the register and restore those who return, automatically, without ever letting a bad file empty the directory, and without touching the admin's own visibility switch.
- **Action:** I added a database function `set_register_presence` (`SECURITY DEFINER`, pinned `search_path`, executable by the service role only) that refuses before writing if the file is empty or would drop more than a set share of the register (default 10%), and skips the `UNREG-` stand-ins. In the ETL I added file integrity checks (sheets, headers, duplicate or non-digit numbers, one plausible "updated to" date not older than the last one recorded), tolerant settings, and a shadow mode (`REGISTRY_PRESENCE_APPLY` false by default) that logs "would set" counts. I chose the limit from measured shares (12 of 667 on the personal project, 28 of 690 on dev, against about 63% for a file holding one sheet) and wrote the switch-on checklist. I defined one shared rule, `is_practitioner_listed`, and used it in the stored view, the market metrics and the service layer so the directory count equals the headline count.
- **Result:** designed to ship in shadow first, with a written checklist for switching on after the logged ids are compared with read-only queries (date switched on: **[date]**). 89 pgTAP assertions and 37 pytest cases cover it (`register_presence.test.sql`, `test_register_presence.py`). First applied run hid **[number]** practitioners; the directory count and the headline count come from the same rule.
- **Evidence:** `mig/20261124144825_register_presence.sql`, `etl/pipelines/register_presence.py`, `docs/plans/30-deregistered-practitioners.md` (D2 to D4, section 7). **Guide:** §02, §03, §04.

### Story 2 — Flagging withdrawn ASIC appointments without deleting anything
- **Situation:** ASIC sometimes removes or corrects an appointment between weekly releases. Our loader only added and updated, so withdrawn appointments were still counted: production showed about 68 leftover rows and dev about 70 beyond a clean load (72,026 against 71,958 "excluding plans").
- **Task:** mark withdrawn appointments automatically with a safety limit, never delete data, make every statistic agree, and do it without production access.
- **Action:** I wrote the plan (decisions, alternatives compared, test list) and the spec, then built it: two nullable columns (`last_seen_release`, `withdrawn_release`), a view `fact_appointments_current` as the single definition of "current", and `mark_withdrawn_appointments` (definer, service-role only) that raises before writing if the release is not the newest or more than the allowed share (default 1%) would be flagged. In the ETL, `prepare_withdrawn_step` stamps rows only after file checks pass, a completeness counter blocks flagging after a partial load, and one INFO summary or one `APPOINTMENTS WITHDRAWN ALERT:` line is written per run. I measured the limit on the real file (normal churn 0.38% against a missing month at 2.89% and a missing 30 days at 1.81%), shipped it as two merges so the ETL and frontend survive either arriving first, and wrote the client's questions in plain numbers.
- **Result:** the design target, checked by a test that computes the numbers from the file, is that after the first run each environment's figures equal a clean load of ASIC's file (7,025 SBRs started and 71,958 excluding plans for the 23 November release). Tests: 111 pgTAP assertions, 54 pytest functions, vitest cases for the five reads. Rows flagged on the first production run: **[number]**.
- **Evidence:** `mig/20261201070240_withdrawn_appointments.sql`, `etl/pipelines/withdrawn_appointments.py`, `docs/plans/32-withdrawn-asic-appointments.md`. **Guide:** §02, §03, §04, §06.

### Story 3 — Tracing a one-SBR difference to a stale row
- **Situation:** our SBR count was one higher than ASIC's file.
- **Task:** find the extra row, prove why it existed, and remove it without touching anything else.
- **Action:** I identified a Restructuring appointment that ASIC had removed after an earlier load and that our upsert-only loader never deleted. I wrote a guarded one-off migration that finds the row by natural key (company number, type, date), not by id, deletes only when exactly one row matches, warns and does nothing when two or more match, refreshes the stored view only if it deleted, and documents the manual refresh the business-type snapshot needs. I recorded the cause so the general fix (Story 2) could be justified: the one existing delete had needed a guarded migration per row.
- **Result:** the stale row no longer counts (environment and date: **[confirm]**), and the same class of difference is now handled by the withdrawn step. Other rows of this kind found: **[number]**.
- **Evidence:** `mig/20261107160845_remove_stale_restructuring_acn_083143382.sql`; `docs/plans/32-withdrawn-asic-appointments.md:26-30,119`. **Guide:** §04.

### Story 4 — Fixing duplicate "twin" firms and unstable firm slugs in the ETL
- **Situation:** the Series 4A load upserted firms by name and slug; spelling variants of a firm name could create twin firms or rewrite an existing public slug.
- **Task:** make firm loads never rewrite a stored slug or create a twin, while still linking practitioners to the right firm.
- **Action:** I changed the firm step to read every stored firm (paged 1,000 at a time because of the API cap), re-send existing firms with their stored slug, skip a new name whose slug another firm already owns (logging who owns it), and link that firm's practitioners through a slug lookup; if the stored firms cannot be read, the firm upsert is skipped entirely. I wrote 14 pytest cases against an in-memory PostgREST stand-in that enforces `dim_firm`'s unique name and slug, including "dev state: both twins are sent with their own slugs", "production state: the new spelling is skipped", an admin-edited slug, case and spacing variants, a second run changing nothing, and a failed read.
- **Result:** public firm URLs stay stable across loads and a repeat run changes nothing. Firms affected on first run: **[number]**.
- **Evidence:** commit `c44b87b5`, `etl/pipelines/asic_registry.py:16-35,242-294`, `etl/tests/test_registry_firm_slugs.py`. **Guide:** §02 "Slug generation and collisions".

### Story 5 — Archiving every ASIC release file, with checksum names and retention
- **Situation:** each weekly ASIC file replaced the last, so we could not show what an earlier release said or re-run an old load.
- **Task:** keep an untouched copy of every release without risking the load or growing storage forever.
- **Action:** I added `etl/utils/archive.py`: upload before transforming to a private bucket (created by a migration), with names built from the release dates and the first eight characters of the file's SHA-256 so repeats are idempotent; a stage rule so only listed environments archive; best-effort behaviour (never raises, one error line); and a retention setting that keeps the newest N files per series, deleting only files that match the naming pattern, never the one just uploaded, and nothing at all if the listing looks wrong. Settings parse tolerantly. 38 pytest cases cover keys, stages, failures, no secret in logs and retention.
- **Result:** every release is kept under a name that identifies its dates and content; archiving can be switched on or off per stage without a deploy. Files retained in production: **[number]**.
- **Evidence:** `etl/utils/archive.py`, `mig/20261130082027_asic_release_archive_bucket.sql`, `etl/tests/test_archive.py`. **Guide:** §02 "The release-file archive", "Checksum names", "Retention".

### Story 6 — Rebuilding 29 database readers onto one "current appointments" view
- **Situation:** introducing withdrawn appointments meant every statistic had to leave flagged rows out, but 29 views and functions read `fact_appointments` directly.
- **Task:** point them all at `fact_appointments_current` without changing any other behaviour, safely, in one migration.
- **Action:** rather than hand-edit 29 definitions I used a generated migration: each block is the latest definition of its object copied byte for byte with only the table name swapped, plus what `CREATE OR REPLACE` or the drop of the stored view does not keep (`security_invoker`, indexes, grants, comments). A separate diff checker proves the swap is the only difference, and a procedure to regenerate before merge handles any reader that changed in between. I kept the migration inert while nothing is flagged and applied it after the one that creates the view.
- **Result:** one migration of 1,967 lines covering 29 objects with 63 references replaced, checked on a local database and measured on the personal project, with agreement checks across the snapshot, division, financial-year and monthly sums. Reader timing change: **[number]**.
- **Evidence:** `mig/20261201071006_appointment_readers_current.sql` (header lines 1-47), `docs/specs/32-withdrawn-asic-appointments.md` section 3. **Guide:** §03 "Rebuilding views safely", §05 "Baseline failures".

### Story 7 — Closing a privilege-escalation hole in profiles
- **Situation:** a review found that anyone could set their own role through sign-up metadata, and that the profiles update policy limited rows but not columns.
- **Task:** close the hole without breaking invitations, and without a new migration if none had been applied anywhere yet.
- **Action:** building on a teammate's first fix, I wrote the plan, which set the rule that the unapplied migration could be amended only after a recheck on dev and production showed no shared database had applied it, and the final migration makes `handle_new_user` ignore a supplied role, and adds a `BEFORE UPDATE` trigger `guard_profile_privilege_columns` that blocks changes to role, firm, email, verification and deleted-at except for a trusted server process or a super admin (with one narrow exception for an invited admin verifying their own account). The trigger is `SECURITY INVOKER` on purpose so the caller's role is visible. The pgTAP file has 73 assertions and the vitest cases cover the server guard.
- **Result:** role and verification can no longer be changed through sign-up data or a self-update. Affected accounts found on review: **[number]**.
- **Evidence:** `mig/20261123105700_lock_profile_privilege_columns.sql`, `docs/plans/28-security-hotfix-privilege-escalation.md`, `supabase/tests/database/lock_profile_privilege_columns.test.sql`. **Guide:** §03 "Triggers", §06 "The pre-push check".

### Story 8 — Bringing slow public views back under the 3-second limit
- **Situation:** Supabase gives the anon role a 3-second statement timeout. A practitioner trajectory view took 2.66 seconds for one busy practitioner, and a research view about 12.5 seconds for NSW.
- **Task:** speed them up without changing any output.
- **Action:** I measured with `EXPLAIN ANALYZE` inside rolled-back transactions and found a correlated `EXISTS` inside an inlined CTE being re-run once per outer row. I added `AS MATERIALIZED` to the one CTE, kept every column identical so dependent views needed no rebuild, verified byte-identical output across several practitioners, recorded the evidence in the migration headers, and added supporting indexes and an `ANALYZE` migration after the withdrawn columns so the planner did not misjudge the new filter.
- **Result:** the trajectory view fell from 2.66 s to 137 ms (about 1.85 million to about 85,000 buffer hits) and the research view from about 12.5 s to about 136 ms, both with identical output. Pages affected: **[number]**.
- **Evidence:** `mig/20260922112005_fix_practitioner_trajectory_materialization.sql`, `mig/20260915114910_research_licensed_fields_perf_fix.sql`, `mig/20261201083941_analyze_fact_appointments.sql`. **Guide:** §03 "Reading a slow query", "Planner statistics".

### Story 9 — Making truncation and "not found" explicit in the service layer
- **Situation:** the website reads lists through a REST layer that silently returns at most 1,000 rows, and pages are cached for a week, so a truncated list or a wrongly "not found" page would stay wrong for a week.
- **Task:** make both failure modes loud and keep the public rules in one place.
- **Action:** I added `assertUnderRowLimit`, which throws when a read reaches the cap with a counts-only message, and used it on large reads before any filter or paging; wrote the boundary tests (cap minus one passes, the cap throws, an RPC timeout error is not mistaken for it). I made the not-found rule consistent across the practitioner and firm profiles, the directory and the slug lists, so the sitemap never lists a page that would 404, with read errors thrown so a page is never cached as not found from a guess. The listed rule came from one SQL function, mirrored by one TypeScript helper, and migration-parity tests read the SQL to keep them aligned.
- **Result:** a list at the cap is refused instead of shown as complete, and the sitemap, static build and profile pages follow the same filters. Pages that had been missing data: **[number]**.
- **Evidence:** `frontend/src/lib/statistics/row-limit.ts`, `frontend/src/lib/api/firm/index.ts:54-65,267-272`, `frontend/src/lib/api/practitioner/listed.ts`, `TC-V1467` to `TC-V1470`. **Guide:** §05.

---

## Part 2 — CV bullets

Pick six to eight; fill the **[number]** placeholders with real figures or delete the clause.

1. Built the weekly Python ETL (scrape, validate with pydantic, upsert through Supabase REST in batches of 500) that loads two ASIC Excel files into Postgres, designed to be safe to re-run, with an in-memory Supabase stand-in covering 157 pytest cases.
2. Designed a two-layer guard for data-changing steps (Python file-integrity checks plus a threshold check inside `SECURITY DEFINER` SQL functions that raises before writing), choosing the 10% register and 1% withdrawn limits from measured real-data scenarios and shipping the first in shadow mode before switching it on for **[number]** practitioners.
3. Replaced an upsert-only loader's blind spot with a release-stamp and soft-flag mechanism (two nullable columns, one "current appointments" view, one guarded function) that marks withdrawn ASIC appointments without deleting data, so that production's "excluding plans" figure (72,026 before the change) matches ASIC's file (71,958 for the 23 November release); confirmed on production: **[yes/no, date]**.
4. Rebuilt 29 database views and functions onto a single definition of "current appointment" in one generated, diff-verified migration (63 references replaced, behaviour unchanged), with baselines and before/after reconciliation.
5. Cut public query times under Supabase's 3-second anon timeout (2.66 s to 137 ms, about 12.5 s to about 136 ms) by diagnosing correlated-subquery re-execution with `EXPLAIN ANALYZE` and applying `AS MATERIALIZED`, plus supporting indexes and an `ANALYZE` migration.
6. Hardened a Supabase profiles table against privilege escalation (sign-up metadata and column-level self-updates) with a `BEFORE UPDATE` guard trigger, security-definer helpers with pinned `search_path`, and 73 pgTAP assertions that run as each database role.
7. Built the TypeScript service layer rules that make failures explicit (a 1,000-row API cap guard, not-found versus error handling, sitemap lists that follow the profile rules) and tested them with vitest mocks and migration-parity tests across **[number]** test files.
8. Ran data changes through plan, spec and implementation gates with read-only investigation, rehearsal on a personal database copy, dev-then-production promotion, two-merge releases that tolerate deploy-order races, and client questions framed in plain numbers (for example "1 in 100" limits), without production access.

---

## Notes for use

- Quote the measured figures with their source ("measured in the plan on the real file") rather than as production results.
- For interviews, each story maps to cards in section 08: Story 1 and 2 to Q22 to Q25, Story 3 to Q27, Story 4 to Q8 (slugs), Story 5 to Q10, Story 6 to Q36, Story 7 to Q16, Story 8 to Q18 and Q19, Story 9 to Q21 and Q31.


---

# 10 — Learn next: what I used most, what to study, and one small exercise each

How this list was made: I counted how often each idea appears across sections 02 to 06 as a rough proxy for how much of the project it carries (migrations about 230 mentions, settings and environment about 75, guards about 70, alerts about 65, stored views about 45, upserts about 45, pgTAP about 35, row-level security about 30, shadow mode and the 70-day rule about 28 each). Those become the first topics. For each topic: what you already did in SBR Success, what to learn next, and one exercise that takes 30 to 90 minutes in a scratch project. Do the exercises outside the repository, on a local database or a throwaway folder.

Suggested order: 1, 3, 5, 2, 8, 7, 11, 4, 6, 9, 10. The "Learn next" lines draw on the "Related terms to learn next" lists in the concept entries.

---

## 1. Migrations and schema evolution (used most: §03, §06)
- **Already did:** forward-only migrations, never editing an applied one, inert additive migrations, two-merge releases, a generated 29-object rebuild, a pinned CLI.
- **Learn next:** expand/contract (the full pattern), zero-downtime DDL, `CREATE INDEX CONCURRENTLY` and why it cannot run in the CLI's per-file transaction, `lock_timeout` strategy, other migration tools (Flyway, Alembic, sqitch).
- **Exercise:** in a local Postgres, add a `NOT NULL` column with a default to a table of one million rows in three steps (add nullable, backfill in batches, add the constraint `NOT VALID` then `VALIDATE`). Time each step and note which take a heavy lock.

## 2. Settings, secrets and configuration (§02, §04, §06)
- **Already did:** a typed pydantic-settings class, tolerant parsing with safe defaults, per-stage secrets, fail-fast for credentials.
- **Learn next:** the twelve-factor app, secrets rotation, Vault and secret managers, configuration drift between environments, typed config in other languages.
- **Exercise:** write a small `Settings` class with one share (0 to 1) and one switch (true/false words). Add `field_validator(mode="before")` so bad values warn and fall back. Test it with `monkeypatch.setenv` for six bad inputs.

## 3. Guards, data quality and anomaly checks (§02, §04)
- **Already did:** SQL threshold guards that raise before writing, file integrity checks, completeness checks, a limit chosen from measured scenarios.
- **Learn next:** data contracts, data-quality tools (Great Expectations, dbt tests), anomaly detection, control limits, false positives versus false negatives.
- **Exercise:** make a table of ten pretend weekly loads with row-change counts. Compute the largest normal change and pick a limit with a margin on both sides. Write a SQL function that raises when a load would change more than that share, and a pgTAP test for exactly-at, just-under and just-over the limit.

## 4. Logging, alerts and observability (§02, §04, §06)
- **Already did:** one summary line of counts per step, stable alert phrases, pin tests, exit 0 with a visible alert, counts-only logs with a canary-secret test.
- **Learn next:** structured (JSON) logging, correlation ids, metrics and SLOs, CloudWatch metric filters and alarms, alert fatigue, runbooks.
- **Exercise:** take the withdrawn summary line, rewrite it as a JSON log record, and write a CloudWatch-style filter pattern that matches only your alert phrase. Then write a pytest that fails if a second code path writes the phrase.

## 5. Stored views and SQL performance (§03)
- **Already did:** a stored view refreshed concurrently, `AS MATERIALIZED`, supporting indexes, `ANALYZE`, role timeouts, a row cap.
- **Learn next:** reading query plans fluently, covering indexes (`INCLUDE`) and index-only scans (not evidenced in the repo yet), incremental refresh of aggregates, partitioning, `pg_stat_statements`.
- **Exercise:** create a table of one million rows and a query that filters on two columns and returns only those two. Create a composite index, run `VACUUM`, and use `EXPLAIN (ANALYZE, BUFFERS)` to see whether you get an Index Only Scan. Then add an `INCLUDE` column and compare.

## 6. Upserts and idempotency (§02)
- **Already did:** `ON CONFLICT` upserts on natural keys, deterministic stand-in ids, content-addressed archive names, "same release twice" tests.
- **Learn next:** idempotency keys, `MERGE`, change data capture, at-least-once versus exactly-once delivery, late-arriving dimensions.
- **Exercise:** write a loader that upserts a CSV into a table keyed on two columns, run it twice and assert the row count is unchanged. Then make one batch fail halfway and write the check that tells you the load was incomplete (rows sent versus rows saved).

## 7. Testing across layers (§05)
- **Already did:** pgTAP as each role, pytest with an in-memory fake, vitest with a Proxy mock, migration-parity tests, gated real-file tests, baselines.
- **Learn next:** property-based testing (Hypothesis), contract tests, mutation testing, containerised databases for tests (Testcontainers), running the suites in CI.
- **Exercise:** use Hypothesis to fuzz a small cleaning function such as "strip a trailing .0 and non-digits from a register number". State two properties (the result is digits only; applying it twice gives the same result) and let it hunt for counter-examples.

## 8. Row-level security and least privilege (§03)
- **Already did:** policies with `is_admin()`, `security_invoker` views, `SECURITY DEFINER` with a pinned `search_path`, revoking default grants, a guard trigger for columns.
- **Learn next:** policy performance (`(select auth.uid())`), permissive versus restrictive policies, attribute-based access, `pgaudit`, testing policies as attackers.
- **Exercise:** create a table with a policy that lets a user update only their own row, and a column they must not change. Write a pgTAP file that switches to that role, proves the allowed update works, tries to change the protected column and the row of another user, and expects error `42501` from a `BEFORE UPDATE` guard trigger.

## 9. Scheduling, retries and orchestration (§02, §06)
- **Already did:** a weekly schedule starting one container, an event rule that refreshes pages on a clean exit, a manual queue mode. Deliberately not used: retries and an orchestrator.
- **Learn next:** exponential backoff and jitter, backfills, dead-letter queues, orchestrators (Airflow, Dagster, Step Functions), timeouts versus retries.
- **Exercise:** in a scratch copy of a downloader, add retry with exponential backoff to an HTTP get, tested with a fake that fails twice then succeeds. Decide what must not be retried (a write that is not idempotent) and write that down.

## 10. Data modelling and analytics engineering (§03)
- **Already did:** a star schema with dimensions and a fact table, derived period keys, single-definition views, counting rules with `DISTINCT ON` and `FILTER`, reconciliation against the source.
- **Learn next:** slowly changing dimensions, dbt models and tests, a columnar warehouse (BigQuery, Redshift), semantic layers, cohort and maturity analysis.
- **Exercise:** model a type-2 slowly changing dimension for "firm name changes over time" in a scratch database, so each practitioner's appointments join to the firm name valid on the appointment date. Write the query and a test with a firm that renames twice.

## 11. Delivery automation (§06)
- **Already did:** path-filtered deploy jobs, an independent migration job, per-branch environments, typed confirmation for manual runs, a pinned CLI. The backend test suites are run by hand rather than in CI.
- **Learn next:** database CI (pgTAP and pytest in a pipeline), feature flags for backend behaviour, blue/green and canary releases, preview databases.
- **Exercise:** in a scratch repository, write a GitHub Actions workflow that starts a Postgres service container, applies a migrations folder, runs a pgTAP file and a pytest file, and fails on the first red test.

---

## What to say when asked "what would you learn next?"

"I've built a weekly data pipeline and the database rules around it, and I'd like to go deeper on three things: running the backend test suites in CI, retries and orchestration for pipelines that need them, and analytics modelling such as slowly changing dimensions and dbt."


---

# 11 — FreightConx and SBR Success side by side

This is a short comparison of my two guides. For FreightConx I read only its glossary (`fcx-backend-notes/sections/07-glossary.md`), so the FreightConx side below is limited to the terms and one-line meanings in that glossary; for details go to the FreightConx guide itself. The SBR side comes from sections 02 to 06 of this guide.

**One-line summary of each project.** FreightConx is an *API backend*: a NestJS API in front of Supabase with authentication, payments, SMS, notifications, real-time tracking and scheduled jobs. SBR Success is a *data pipeline and analytics backend*: a weekly Python ETL that loads regulator files into Postgres, a database that turns them into published statistics, and a thin service layer that serves them.

---

## 1. Concepts used in both projects

| Idea | In FreightConx (glossary) | In SBR Success | Where in this guide |
|---|---|---|---|
| Forward-only migrations | "Forward-only migrations" / "Append-only migrations": applied files are never edited | Same rule, plus one proven exception for an unapplied file | §03, §06 |
| Constraints and keys | "Constraint", "CHECK constraint", "Foreign key", "Primary key", "UUID" | Composite unique key on facts, CHECKs for names, serial keys, UUID only for `profiles.id` | §03 |
| Indexes | "Index", "Partial unique index", "GiST index" | Foreign-key indexes, a unique index for concurrent refresh, supporting indexes | §03 |
| Row-level security | "RLS (row-level security)", "WITH CHECK vs USING", "anon role", "authenticated role", "Service role" | Policies on every table, `is_admin()`, service-role policy, public read for `anon` | §03 |
| SECURITY DEFINER | "SECURITY DEFINER", "search_path" | Definer functions with a pinned `search_path` and revoked default grants | §03 |
| SQL functions and RPC | "SQL function", "RPC (`supabase.rpc`)" | Counting functions and guarded ETL functions called by `rpc` | §03, §05 |
| Triggers | "Trigger" | Rate-limit trigger, new-user trigger, a column-guard trigger on `profiles` | §03 |
| Soft delete | "Soft delete", "Supersede, don't delete" | `withdrawn_release` and `is_on_asic_register` soft flags | §04 |
| Test-first | "Test-first (TDD)", "Spec-driven workflow" | Plan, spec, implementation with red tests first and review gates | §05, §06 |
| Test doubles | "Mock, stub, fake (test double)", "Unit test (hand-mocked)" | In-memory Supabase stand-in for the ETL, Proxy mocks in vitest | §05 |
| Idempotency | "Idempotency key", "Dedupe ledger", "At-least-once delivery" | Idempotent upserts, deterministic stand-ins, content-addressed archive names | §02 |
| Reconciliation | "Reconciliation" (payments) | Reconciliation against the ASIC file and tie-outs between totals | §04 |
| Graceful degradation | "Graceful degradation" | Tolerating a missing column, best-effort archive, tolerant settings | §02 |
| Secrets and least privilege | "Secrets management", "Least privilege", "Vault (Supabase)" | Secrets Manager per stage, scoped secrets, revoke-then-grant | §04, §06 |
| Environments | "Environment (dev/prod)", "Immutable image tag" | Dev then production, branch selects the environment, pinned CLI | §06 |
| Compatibility during change | "Additive-only change", "Expand/contract", "Compatibility window" | Additive inert migrations, two-merge releases, ETL tolerating a missing column | §06 |
| Scheduled work | "Cron job (`@Cron`)", "pg_cron", "Single scheduler rule" | One weekly rule starts the ETL | §02 |
| Logging | "Logging (structured)", "Correlation id (X-Request-ID)" | Named loggers, one counts-only summary line, stable alert phrases | §02 |
| File storage | "Bucket (storage)", "Presigned URL", "Upload-then-record" | A private archive bucket, uploaded before transforming | §02 |

---

## 2. Concepts new in SBR Success

- **Data pipelines:** ETL, scraping, header-row detection, pandas, pydantic validation, batching, load order, stand-in rows, priority merge, the release-file archive (checksum names, stage rule, retention). (§02)
- **Analytics SQL:** stored (materialised) views with `REFRESH ... CONCURRENTLY`, `security_invoker` views, one-definition views, `DISTINCT ON`, `FILTER`, window functions, the 70-day maturity rule, shared SQL rules. (§03)
- **Performance diagnosis:** `EXPLAIN ANALYZE`, `AS MATERIALIZED`, planner statistics and `ANALYZE`, statement and lock timeouts, the REST row cap. (§03, §05)
- **Data-safety engineering:** guard thresholds chosen from real data, shadow versus apply switches, file integrity and completeness checks, release stamps, soft flags that restore on return, one-off guarded fixes, tracing a one-row difference. (§04)
- **Testing the data layer:** pgTAP, an in-memory Supabase for pytest, migration-parity tests, gated real-file tests, log-phrase pin tests, baselines and before/after comparison. (§05)
- **Delivery without production access:** read-only investigation, rehearsal on a personal copy, deploy-ordering races, verifying from public figures and alert lines, explaining changes to a client in plain numbers. (§06)

## 3. Concepts only in FreightConx (from its glossary)

NestJS building blocks (Module, Controller, Service, Dependency injection, Guard, Interceptor, Pipe, DTO, Zod), authentication and authorisation (JWT, Supabase Auth, RBAC, IDOR, mass assignment, rate limiting, lockouts), payments (Stripe Connect, PaymentIntent, webhooks, escrow-style checkout, ledger, reserve-then-transfer), messaging (Twilio Verify, OTP, FCM push, write-ahead log for SMS), geospatial and real-time (PostGIS, geofence, Haversine formula, Supabase Realtime, partitioning with `pg_partman`), workflow (state machine, retry by state, dead-letter queue, strangler fig migration, cutover).

---

## 4. How the two projects show my range

| | FreightConx | SBR Success |
|---|---|---|
| Shape of the system | Request-driven API with users, money and real-time events | Batch-driven pipeline with public statistics |
| What can go wrong | A wrong payment, a leaked record, a duplicate webhook | A bad source file, a silent truncation, a stale or withdrawn row |
| Main safety tools | Guards, RLS, idempotency keys, signature checks, rate limits | Threshold guards, soft flags, completeness checks, reconciliation with the source |
| Where logic lives | NestJS API, with Postgres as the last line of defence | Postgres views and functions, with a thin service layer |
| How it is tested | Controller specs and hand-mocked unit tests | pgTAP as each role, an in-memory Supabase for pytest, vitest mocks, parity tests |
| Delivery | Spec-driven, migrating edge functions into the API | Plan, spec, implementation gates, no production access, dev then production |

**The story in one paragraph.** FreightConx shows I can build and secure a transactional API: authentication, authorisation, payments, webhooks and scheduled jobs. SBR Success shows the other half of backend work: getting messy data from an outside source into a database safely, defining metrics once in SQL, proving numbers against the source, and shipping changes through gates when I cannot see production. Between them the same habits repeat: database-level safety (RLS, constraints, least privilege), additive forward-only change, idempotent operations, tests written first, and plain explanations of trade-offs.

**Interview use.** If asked about breadth: "One project is a request-driven API with payments and real-time features; the other is a weekly data pipeline with guarded database changes. In both I put the important rules in the database and test them as the roles that use them."

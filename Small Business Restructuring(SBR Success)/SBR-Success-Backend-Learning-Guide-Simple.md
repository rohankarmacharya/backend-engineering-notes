# SBR Success Backend Learning Guide — Simple Version

> A plain-English version of the original learning guide. It keeps the project's real architecture, examples, file paths, decisions and trade-offs, but explains them in simpler language.
>
> **Source snapshot:** `origin/main`, commit `a63750a9` (10 December 2026). The original guide was written on 14 December 2026. File paths and line numbers may change as the repository changes.
>
> **Scope:** Backend only — Python ETL, Supabase/Postgres database, TypeScript service layer, tests and deployment. This guide describes the code at the source snapshot; it is not a claim that every later plan or proposed change has shipped.

## How to use this guide

- Read sections 02–06 to understand how the backend works.
- Use section 07 when you meet an unfamiliar term.
- Use section 08 to practise explaining the project in interviews.
- Use section 09 for project stories and CV ideas. Fill in every `[number]` or `[date]` before using them.
- Use section 10 for the next topics to study.
- **Important:** If something is marked *inferred*, it is a likely explanation, not a fact confirmed in the code. Numbers described as measured in a plan are the plan's measurements, not fresh measurements.

## The project in one picture

SBR Success is a data pipeline and analytics backend:

1. ASIC publishes Excel files.
2. A weekly Python ETL downloads and cleans those files.
3. The ETL loads the cleaned data into Supabase/Postgres.
4. Postgres applies the main counting rules and prepares statistics.
5. TypeScript services read those results for the website.
6. Tests and deployment checks help keep the data and permissions safe.

**ASIC** is the regulator and source of the files. **Series 1/2** contains appointment data. **Series 4A** contains the registered-liquidator list. An SBR is a small business restructuring appointment.

---

# 02 — The ETL pipeline

## 2.1 One weekly run, from beginning to end

The ETL is the program that moves ASIC data into the database.

A normal run follows this order:

1. Read settings and credentials.
2. Find the latest ASIC files on the website.
3. Download Series 4A and Series 1/2.
4. Read release dates and Excel sheets.
5. Load Series 4A first: firms and practitioners.
6. Check which practitioners are still on the register.
7. Load Series 1/2: organisations, industries, periods, appointment types and appointments.
8. Check which appointments ASIC no longer includes.
9. Refresh the stored practitioner statistics view.
10. Finish with an exit code and logs.

Series 4A runs first because Series 1/2 appointments need to be linked to practitioner records.

Main files:

| File | Responsibility |
|---|---|
| `etl/ingest_asic.py` | Runs the steps in the correct order |
| `etl/core/asic_scraper.py` | Finds and downloads ASIC files |
| `etl/pipelines/asic_registry.py` | Loads Series 4A firms and practitioners |
| `etl/pipelines/asic_appointments.py` | Loads Series 1/2 appointment data |
| `etl/pipelines/register_presence.py` | Handles practitioners missing from the register |
| `etl/pipelines/withdrawn_appointments.py` | Handles appointments missing from the latest release |
| `etl/core/supabase_service.py` | Sends reads and writes to Supabase |
| `etl/config/settings.py` | Reads configuration |
| `etl/models/schemas.py` | Defines and validates data shapes |
| `etl/utils/archive.py` | Handles the release-file archive |

## 2.2 Main ETL concepts

### ETL

**Plain English:** ETL means Extract, Transform, Load.

- **Extract:** Get data from ASIC.
- **Transform:** Clean it, check it and prepare it.
- **Load:** Save it in the database.

SBR Success uses a weekly Python job. It processes the full latest files rather than only downloading individual changes.

### Run modes: `SCRAPE` and `PROCESS_FILE`

- `SCRAPE` downloads the latest files from ASIC.
- `PROCESS_FILE` processes a file already recorded in the staging table.

The second mode is useful for controlled/manual processing. It avoids having to scrape ASIC again.

### Web scraping

The scraper reads ASIC's web page and looks for links that match expected patterns.

It does not need a human to click the download link. The code finds the relevant link and downloads the file.

**Why patterns matter:** ASIC's page can contain many links. The scraper needs to identify the correct Series 1/2 and Series 4A files.

### Downloading into memory

The scraper downloads file bytes into memory instead of first saving a temporary file to disk.

It uses an HTTP client with:
- A `User-Agent`, which identifies the client making the request.
- Timeouts, so a slow or stuck request does not wait forever.

`BytesIO` lets Python treat downloaded bytes like a file.

### Reading Excel with pandas

`pandas` reads the Excel workbook and turns sheets into DataFrames.

A DataFrame is like a spreadsheet table: rows and columns that Python can inspect and transform.

`openpyxl` is used by pandas to read Excel files.

### Finding the header row

Do not assume the column headings are always on the same row.

The ETL scans the beginning of the sheet for known marker words, then treats that row as the header. The guide says `find_header_row` checks the first 50 rows.

This protects the loader if ASIC adds a title or blank rows above the table.

### Release dates: `Released` and `Data to`

These dates describe the file:

- **Released:** when ASIC published the release.
- **Data to:** the date through which the data is current.

They are different. A file published on 23 November may contain data only up to 8 November.

The ETL reads these dates and uses them as release metadata. They help identify the release and control date-based processing.

### Pydantic validation

Pydantic models describe what valid data should look like.

For example, a model can say that a field must be a date or a number. When incoming data does not fit, validation catches it before the value is used.

Think of it as checking that data has the expected shape and types.

### Cleaning values

External files are not always consistent. The ETL cleans values before saving them.

Examples:
- Remove extra spaces.
- Convert numbers stored as text.
- Standardise names.
- Normalise state and area values.
- Handle blank or unknown values consistently.

This is also called normalisation or data cleansing.

### Financial year and quarter

Australia's financial year does not follow the normal January–December calendar year.

The ETL derives financial year and quarter values from appointment dates. These values make it easier to group statistics by financial period.

### Natural keys and surrogate IDs

A **natural key** is an identifier that already exists in the real world.

Examples:
- ACN for an organisation.
- Registered liquidator number for a practitioner.
- Firm name for a firm.

A **surrogate ID** is an ID generated by our database, such as `practitioner_id`.

The ETL matches source records using natural keys, then uses the database IDs to connect records together.

### De-duplication

A file can contain the same entity more than once. The ETL chooses one record per key before sending data to the database.

SBR Success uses different rules:
- Practitioners: first row for a register number wins.
- Firms: first name seen wins.
- Organisations: records are merged, with higher-priority restructuring information taking precedence.
- Appointments: a six-column key identifies duplicates.

The important point is that the rule for choosing the winning row is explicit.

### Matching names to IDs

ASIC appointment rows contain practitioner names, but the database needs `practitioner_id`.

The ETL:
1. Reads existing practitioner names and IDs into a dictionary.
2. Tries an exact name match.
3. Tries the `UNREG-` form.
4. If needed, tries a loose substring match.

This avoids querying the database for every appointment row.

**Trade-off:** substring matching can match the wrong person if names overlap.

### Stand-in practitioners

Sometimes an appointment names someone who is not in the register table.

The ETL creates a hidden placeholder practitioner instead of dropping the appointment. Its register number starts with `UNREG-`, and a hash of the name gives it a repeatable identifier.

This keeps appointment counts complete. The placeholder is hidden from the public directory and the register-presence step skips it.

### Slugs and slug collisions

A slug is the readable part of a URL, for example `smith-and-partners`.

A slug must be unique and should not change after it becomes a public URL.

The firm loader:
- Reuses the stored slug for existing firms.
- Skips a new firm if its generated slug is already owned by another firm.
- Logs which existing firm owns the slug.
- Skips the firm upsert if it cannot read existing slugs, because it cannot safely protect current URLs.

Practitioner slugs also include the register number.

### Loading through Supabase REST

The ETL does not normally connect directly to Postgres. It sends HTTPS requests to Supabase's REST API (PostgREST).

It uses the service-role key, which has powerful database access. The key comes from configuration and must never be logged or exposed.

The ETL uses REST endpoints for tables and database functions.

**Trade-off:** each request is its own database transaction. The entire weekly run is not one big transaction.

### Upsert

An upsert means:

> Insert this row if it does not exist. If a row with the same key already exists, update it.

SBR Success uses upserts so the full latest file can be loaded again without creating duplicate rows.

The conflict key tells the database how to recognise an existing row. Examples include:
- `acn_no`
- `registered_liquidator_no`
- `firm_name`
- The six appointment columns that make up the fact key

**Important:** an upsert does not delete rows that disappear from the source. That is why the separate withdrawn-appointment step exists.

### Batching

The ETL sends records in groups of 500 rather than sending tens of thousands in one request or one row at a time.

This keeps requests manageable. But each batch is a separate request, so earlier batches can be saved even if a later batch fails.

The ETL counts rows sent and rows saved to detect incomplete loads.

### Load dimensions before facts

A fact row points to dimension rows.

For an appointment, the related organisation, practitioner, industry, type and period must exist first. The ETL loads those dimensions, gets their database IDs, and then builds appointment rows.

If a required ID is missing, the appointment cannot be linked and is skipped and counted.

### Row-level tolerance

One bad row should not necessarily cancel a file containing tens of thousands of good rows.

The ETL skips, logs and counts bad rows, then continues.

Important SBR rows receive stronger error logging. The completeness counters distinguish:
- Rows that could not be loaded at all.
- Rows lost because a database write failed.

This difference matters before the ETL decides that a record has disappeared from ASIC.

### Idempotent re-runs

Idempotent means:

> Running the same operation again produces the same final result as running it once.

SBR Success supports repeat runs through:
- Upserts on stable keys.
- Repeatable IDs for stand-in practitioners.
- Reusing stored firm slugs.
- Allowing the same release to be processed again.
- Tests that confirm a second run does not create more changes.

The staging table still gets a new audit row for each run. That is intentional.

### Staging and audit rows

`stg_raw_data` records information about downloaded files, such as:
- Which series was downloaded.
- The source URL.
- Release dates.
- When the row was created.
- A basic download status.

It does not store the whole Excel file in the table.

A staging row is evidence that the file was downloaded, not proof that the entire load later succeeded.

The table also supports the manual `PROCESS_FILE` workflow.

### Register presence: who is still registered?

Series 4A is the current ASIC register list.

The register-presence step compares practitioners in the database with the latest register file. A practitioner who is missing may be marked as no longer on the register.

It uses a soft flag rather than deleting the practitioner. This preserves history and allows the status to be reversed if the person appears again.

Stand-in `UNREG-` practitioners are excluded.

### Guard thresholds

A guard is a safety limit that stops a risky database change.

The project has checks in Python and in SQL. Python checks the input and prepares the request; the database function also checks the limit before changing records.

The guide records:
- A 10% maximum absence share for the register step.
- A 1% maximum withdrawn-appointment share for the withdrawn step.

The values are based on the plan's measured data and chosen safety margins.

### Shadow mode and apply switch

Shadow mode means: calculate what would change, log the result, but do not apply it.

This lets the team see the effect before turning on the real update.

The register-presence step has an apply setting. It can be left in report-only mode until the result is trusted.

### Withdrawn appointments

An appointment can disappear from a later ASIC file because ASIC withdrew it or corrected its data.

The withdrawn step compares the latest release with existing current appointments. It uses a release stamp and a database guard before marking rows.

It does not delete appointments. It sets `withdrawn_release` to the release date.

If a later release contains the appointment again, the flag can be cleared.

### Completeness counters

The ETL must not assume a row is missing from ASIC if the ETL itself failed to save part of the file.

It counts:
- Rows prepared for saving.
- Rows returned as successfully saved.
- Rows skipped because they were invalid.
- Rows lost due to write failures.

Only a complete load is allowed to run the withdrawn-appointment step. Otherwise, the ETL could falsely mark rows as withdrawn just because some rows failed to load.

### Tolerating a column that is not there yet

A code deployment and a database migration do not always happen at exactly the same time.

The ETL can encounter a database column that has not been deployed yet. Some code paths recognise that specific missing-column response and continue safely.

This is a compatibility measure for deployment order, not a general rule to ignore database errors.

### Refreshing a materialised view

A materialised view stores the result of a query so reads are faster.

After the ETL changes the underlying data, the stored view must be refreshed so the website sees updated statistics.

SBR Success uses `REFRESH MATERIALIZED VIEW CONCURRENTLY` through a database function. Concurrent refresh allows readers to keep using the view while it is refreshed, and it requires a suitable unique index.

### Release-file archive

The archive stores an untouched copy of each downloaded ASIC file in a private object-storage bucket before the ETL transforms it.

It helps keep a record of the original source file and allows someone to retrieve it later. It does not itself change database statistics.

The guide describes this as best-effort: an archive failure should be logged without stopping the normal ETL load.

### Checksums and archive names

A checksum is a fingerprint calculated from file contents.

The archive name includes release dates and a short part of the SHA-256 checksum. If the file content is identical, the name is identical. If ASIC republishes corrected content under the same dates, the checksum changes and the new file gets a different name.

### Archive stages and retention

Archiving is enabled only for configured stages. This avoids unintentionally storing files from every environment.

`ASIC_ARCHIVE_KEEP` controls retention:
- `0` means keep everything.
- A positive number means keep only the newest N files per series.

The archive configuration is read from environment settings.

### Settings and environment overrides

The ETL uses a typed settings class. Defaults live in code, while environment variables can override them.

Local development can use a `.env` file. Cloud environments provide their own values and secrets.

This lets dev and production use different credentials and settings without changing the code.

### Tolerant settings parsing

Some settings are parsed safely:
- A valid value is used.
- A blank or invalid value produces a warning and falls back to a safe default.

Credentials are different: missing required credentials should stop startup rather than let the ETL run without access.

### Logging

Logs explain what the ETL did.

Common levels:
- `DEBUG`: detailed diagnostic information.
- `INFO`: normal progress and summaries.
- `WARNING`: something unexpected happened, but the run can continue.
- `ERROR`: an important step failed or was refused.

The project uses named loggers and summary lines with counts. Sensitive values and personal names should not be written into logs unnecessarily.

### Stable alert phrases

Some alert systems search logs for exact text.

A stable phrase such as `APPOINTMENTS WITHDRAWN ALERT:` acts like a small contract between the ETL and the alerting system. Tests pin the phrase so a wording change does not silently break alerts.

### The "never raises" step

A best-effort step catches its own exception, logs a clear error and lets the rest of the process continue.

This is useful for optional work such as archiving. It should not be used to hide failures in essential data loading.

### Exit codes

The guide describes:
- Exit `0`: the process reached the end, including expected refusals or "no new data" outcomes.
- Exit `1`: startup failed or an unexpected exception reached the top.

A guarded step can refuse to change data but still allow the ETL to finish with exit 0. The alert line communicates the refusal.

The website cache refresh is triggered by a clean ETL exit, so the exit-code choice affects whether updated pages are refreshed.

### Testing the ETL without a real database

The ETL tests use a fake/stand-in Supabase service. It behaves enough like the real REST layer to test the ETL without connecting to a live database.

Tests can check:
- Which requests were sent.
- Which conflict keys were used.
- How failures are handled.
- Whether the correct rows were prepared.
- Whether a repeated run changes anything.

Some tests use a real ASIC workbook when that file is available.

## 2.3 ETL quick reference

**One-line flow:** settings → scrape → Series 4A → register presence → Series 1/2 → withdrawn appointments → refresh stored view → exit.

**Important settings:**
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `MODE`
- `REGISTRY_MAX_ABSENT_SHARE` (0.10)
- `REGISTRY_PRESENCE_APPLY` (false)
- `APPOINTMENTS_MAX_WITHDRAWN_SHARE` (0.01)
- `STAGE`
- `ASIC_ARCHIVE_STAGES`
- `ASIC_ARCHIVE_BUCKET`
- `ASIC_ARCHIVE_KEEP` (0)

**Important alert phrases:**
- `APPOINTMENTS WITHDRAWN ALERT:`
- `Withdrawn appointments:`
- `Register presence not applied`
- `Register presence skipped`
- `Register presence step failed`
- `set_register_presence failed`

**Deliberate trade-offs:**
- The whole run is not one transaction; each REST request commits separately.
- There is no automatic retry/backoff in the ETL code described by the guide.
- The full file is processed again, even if unchanged.
- Removed records are flagged, not hard-deleted.
- A separate workflow orchestrator is not used; one scheduled container runs the ordered Python steps.
- The ETL transforms the Excel data in Python before loading it.

---

# 03 — The database side

## 3.1 The database's job

Postgres is where SBR Success defines its main counting rules and permissions.

The website usually reads prepared views or calls SQL functions. This keeps important rules in the database instead of repeating them across pages.

## 3.2 Tables, keys and relationships

A **table** stores rows and columns.

A **primary key (PK)** uniquely identifies a row.

A **foreign key (FK)** points to a row in another table. It stops an appointment from referring to an organisation or practitioner that does not exist.

SBR Success uses integer `SERIAL` IDs for most tables. `profiles.id` is a UUID that matches the Supabase Auth user ID.

### Dimension and fact tables

The database uses a star-schema style:

- **Dimension tables** describe things: `dim_organisation`, `dim_practitioner`, `dim_firm`, `dim_industry`, `dim_appointment_type`, `dim_period`, `dim_state`.
- **Fact table** records events: `fact_appointments`.

An appointment fact links to the organisation, practitioner, industry, appointment type and period.

This structure makes questions like "how many appointments by state or industry?" easier to answer.

### Constraints

A constraint is a rule the database enforces whenever data is written.

- `PRIMARY KEY`: every row has a unique identity.
- `FOREIGN KEY`: a reference must point to a real row.
- `UNIQUE`: duplicate values or combinations are not allowed.
- `CHECK`: a value must follow a stated rule.

The appointment table has a unique key made from six columns:

`organisation_id, practitioner_id, industry_id, type_id, period_id, appointment_date`

The ETL uses the same key when it upserts facts.

### Views

A normal view is a saved SQL query. It does not store the result; Postgres runs the query when someone reads it.

Use a view to give different readers one consistent way to access data.

### Materialised views

A materialised view stores the query result on disk.

- Normal view: fresher, but query runs on every read.
- Materialised view: faster reads, but needs refreshing after source data changes.

SBR Success uses `v_practitioner_stats` for prepared practitioner statistics. It has a unique index that allows concurrent refresh.

### Changing views safely

Postgres has rules about changing a view's returned columns.

- `CREATE OR REPLACE VIEW` can handle compatible changes, such as appending columns.
- Some changes require dropping and recreating the view.
- A safe migration must restore permissions, security settings and comments after recreation.

Do not casually drop a view that other views or functions depend on.

### One definition of "current appointment"

A business rule should have one shared definition.

SBR Success uses `fact_appointments_current` to mean appointments whose `withdrawn_release` is `NULL`.

Readers use this view instead of each writing their own definition of "current". This reduces the risk that one statistic includes withdrawn rows while another excludes them.

## 3.3 SQL functions and security

### SQL functions and RPC

A SQL function stores a query or operation in the database.

The service layer or ETL can call it through Supabase RPC, passing arguments such as dates or limits.

Use a function when the operation needs parameters or should run as one database-side operation.

### `SECURITY DEFINER`

A `SECURITY DEFINER` function runs with the permissions of its owner, not the person calling it.

That can be useful when a low-privilege role needs permission to perform one narrow, controlled operation.

It must be protected:
- Set a fixed `search_path`, for example `public`.
- Revoke execution from `PUBLIC`, `anon` and `authenticated` if they should not call it.
- Grant execution only to the required role, such as `service_role`.

Without a fixed search path, an attacker may try to trick the function into using a fake object with the same name.

### `security_invoker` views

A view with `security_invoker = on` runs using the caller's permissions.

That means row-level security on the underlying tables still applies to the person requesting the view.

This is important when public users and admins should see different data.

### Database roles

The guide focuses on three Supabase roles:

- `anon`: a visitor who is not signed in.
- `authenticated`: a signed-in user.
- `service_role`: trusted server-side code such as the ETL.

The role determines which database permissions and policies apply.

### Grants and least privilege

A grant gives a role permission to do something, such as `SELECT` or `EXECUTE`.

Least privilege means giving each role only the permissions it needs.

A new Postgres function can receive default execute permissions for public roles. The project therefore explicitly revokes access and grants it only to the required role.

### Row-level security (RLS)

RLS controls which rows a role can read or change.

Examples:
- Public users can read approved public data.
- Admin-only tables require an admin policy.
- Users can access their own profile under the relevant policy.
- ETL operations use the service role.

The service layer is not the final security boundary. The database policies are.

### `USING` and `WITH CHECK`

In an RLS policy:
- `USING` controls which existing rows a role can see or target.
- `WITH CHECK` controls which new or changed row values the role is allowed to save.

### Triggers

A trigger automatically runs a database function when an event happens, such as an insert or update.

SBR Success uses triggers for:
- Rate-limiting lead requests.
- Creating a profile after a new user signs up.
- Protecting sensitive profile columns from unauthorised changes.

A trigger is useful when a rule must apply regardless of which application sends the write.

## 3.4 Counting rules and SQL techniques

### `DISTINCT ON`

Postgres `DISTINCT ON` keeps one row from each group, according to the ordering you specify.

It is useful when duplicate or repeated records exist and the query needs one selected record per key.

### `FILTER`

`FILTER` lets one aggregate count only rows that meet a condition.

Example:

```sql
COUNT(*) FILTER (WHERE is_current)
```

This counts only rows where `is_current` is true.

### Null-safe division

A rate calculation must handle a denominator of zero. Otherwise the query can fail or produce an invalid result.

Use a safe expression such as `NULLIF(denominator, 0)` so division by zero is avoided.

### The 70-day rule

SBR appointments need time to mature before they can be treated as resolved for success-rate calculations.

The project uses a 70-day cutoff. The period-boundary view centralises the date range for newer queries.

Do not treat very recent appointments as final outcomes.

### Window functions and rankings

A window function calculates something across related rows without collapsing them into one grouped row.

For example, `DENSE_RANK() OVER (ORDER BY ...)` ranks practitioners while preserving each practitioner's row.

### Shared SQL rules

If several queries need the same business rule, define it once in a SQL function or view.

Examples:
- `fact_appointments_current`: which appointments are current.
- `is_practitioner_listed()`: whether a practitioner belongs in the public listing.
- `v_market_period_bounds`: date boundaries for market periods.

Where the website must mirror a rule in TypeScript, tests compare the two versions.

## 3.5 Migrations and database testing

### Forward-only migrations

A migration changes the database schema or data.

Once a migration has been applied, do not edit that old file. Add a new migration for the next change.

This keeps the migration history reliable: a fresh database can replay the files in order.

Rollback normally means adding a later migration that reverses the earlier change, not deleting history.

### Migration order and safe statements

Migration filenames include timestamps, which determine their order.

`IF NOT EXISTS` can make some schema changes safe to repeat, but it should not be used blindly. It can hide an unexpected schema state.

Each migration should have a clear, known result.

### Running migrations

The project uses a Makefile and a pinned Supabase CLI version. Pinning means developers and CI use the same tool version.

The deploy workflow applies migrations as a separate job.

### pgTAP

pgTAP is a Postgres testing framework.

It lets tests check:
- A table or function exists.
- A role has or does not have a permission.
- A function returns the expected result.
- A function raises the expected error.

Tests can switch roles to verify that RLS and grants behave correctly.

### Indexes

An index helps Postgres find rows without scanning the whole table.

SBR Success uses indexes for foreign keys, common filters and stored-view refresh requirements.

Indexes make reads faster, but they take storage and add work to writes. Add them based on actual query needs.

### `EXPLAIN ANALYZE`

`EXPLAIN ANALYZE` runs a query and shows how Postgres executed it, including actual timings and row counts.

Use it to find slow parts rather than guessing.

The guide describes a performance fix where `AS MATERIALIZED` forced a common query result to be calculated once instead of repeatedly. The plan recorded improvements from 2.66 seconds to 137 ms for one query, and about 12.5 seconds to about 136 ms for another. These are measurements recorded in the project's findings, not general guarantees.

### `ANALYZE`

`ANALYZE` collects statistics about table data. Postgres uses those statistics to choose query plans.

After adding a column to a large table, the planner may not have useful statistics for it yet. The project uses `ANALYZE` where needed.

### Timeouts

- `statement_timeout` limits how long a query may run.
- `lock_timeout` limits how long a query waits to acquire a lock.

A timeout makes a slow or blocked operation fail rather than wait indefinitely.

### The 1,000-row REST limit

The hosted PostgREST API has a 1,000-row response cap.

A response containing exactly 1,000 rows might be complete or might have been silently cut off. The service layer therefore guards large reads and pages through data when all rows are needed.

## 3.6 Database quick reference

**New table checklist:**
- Primary key.
- Foreign keys and deliberate delete behaviour.
- Indexes for foreign-key columns.
- `CHECK` constraints for important data rules.
- RLS enabled.
- Policies and grants for the correct roles.

**New view checklist:**
- Create the view.
- Set `security_invoker` where appropriate.
- Grant `SELECT` to the required roles.
- Add a comment explaining its purpose.
- Check that underlying table policies allow the intended access.

**New function checklist:**
- Choose invoker or definer security.
- Set a safe `search_path`.
- Set the correct execution permissions.
- Revoke default access where necessary.
- Add pgTAP tests for the allowed and denied roles.

**Deliberate trade-offs in the source guide:**
- No down-migration files; changes move forward.
- `CREATE INDEX CONCURRENTLY` is not used in migrations because the CLI wraps migration files in transactions.
- Materialised views are fully refreshed rather than incrementally refreshed.
- The 70-day rule is repeated in some older views; newer code uses the shared period-boundary view.

---

# 04 — Data safety

## 4.1 Why data safety matters

The ETL processes files created by an external organisation. A file may be incomplete, damaged, late or corrected.

A technically successful load can still produce incorrect public statistics if the input is wrong. The project therefore checks the input and limits the amount of data a risky step can change.

## 4.2 Guards and thresholds

A guard is a limit that says:

> If this operation would change too much data, stop before making the change.

The source guide records:
- Register-presence guard: 10%.
- Withdrawn-appointment guard: 1%.

The withdrawn function checks the percentage inside Postgres before it updates anything.

### Choosing a limit

A good threshold should be based on real data:
1. Measure normal changes.
2. Measure a realistic bad-file scenario.
3. Choose a limit above normal changes but below the dangerous scenario.
4. Test just below, exactly at and just above the limit.

A threshold is not a guess or a magic number. It is a safety margin based on evidence.

### What a guard cannot catch

A guard only catches the situations it was designed to detect.

For example, a file can be missing rows but still remain below the threshold. A valid-looking file can also contain incorrect values.

That is why thresholds work together with file checks, completeness checks and reconciliation. No single guard proves the whole file is correct.

## 4.3 Shadow mode and apply mode

- **Shadow mode:** calculate and report what would change, but do not write it.
- **Apply mode:** perform the actual database update.

Shadow mode is useful before enabling a new rule in production. It lets the team compare expected changes with real data.

## 4.4 File integrity checks

Before using a file for a sensitive operation, check that:
- The expected sheet exists.
- Required columns exist.
- Required dates can be read.
- Dates are sensible and not in the future.
- There are loadable rows.
- The release is not older than the latest processed release.

These checks catch structural problems.

They cannot catch every incomplete file. A file can have all the correct columns but still be missing many records.

## 4.5 Completeness checks

Before marking appointments as withdrawn, the ETL checks that the load was complete.

It compares the number of rows it tried to save with the number returned as saved. It also tracks invalid rows and failed writes separately.

If a batch failed, the ETL must not assume the records missing from the database were removed by ASIC.

## 4.6 Soft flags instead of deletes

A hard delete removes a row.

A soft flag keeps the row and records its status.

SBR Success uses:
- `withdrawn_release` for appointments no longer present in a release.
- `is_on_asic_register` for practitioner register presence.

This keeps history and makes reversals possible. If an appointment returns in a later release, its withdrawn flag can be cleared.

## 4.7 Release stamps and current rows

`last_seen_release` records the latest release in which an appointment appeared.

`withdrawn_release` records the release that caused it to be marked withdrawn.

The current-appointments view includes rows where `withdrawn_release IS NULL`.

This gives every statistic a shared way to exclude withdrawn appointments.

## 4.8 Reconciling with ASIC

Reconciliation means comparing our result with the source data to see whether the numbers agree.

A useful check is:
1. Load the ASIC file into a clean test database.
2. Calculate the expected totals from that file.
3. Compare those totals with the ETL result.
4. Investigate any difference.

The source guide records a target for the 23 November release of 7,025 SBRs started and 71,958 appointments excluding plans. These are plan/test figures, not a claim that every environment has already been independently verified against them.

## 4.9 Investigating a one-row difference

A small difference can still matter.

The guide describes tracing a one-SBR difference to an appointment that ASIC had removed after an earlier load. The upsert-only loader did not delete it, so it remained counted.

The investigation used the natural key — company number, appointment type and date — to identify the exact row.

The lesson: find the specific record and prove the cause before changing data.

## 4.10 Dev and production can differ

Dev and production are separate databases. They can have different:
- Data.
- Configuration.
- Migration state.
- Secrets.
- Deployment versions.
- ETL run history.

A result on dev does not prove production has the same result.

Use read-only queries and exports to compare the environments before changing production.

## 4.11 Read-only investigation and rehearsal

Before a production data change:
1. Inspect the current data without writing.
2. Export or record a baseline.
3. Rehearse the change on a personal copy or test database.
4. Confirm exactly which rows would change.
5. Add safeguards to the migration.
6. Only then plan the real deployment.

A baseline is the "before" state used to compare the result after the change.

## 4.12 Safe one-off data fixes

A safe data fix follows this order:

1. **Find:** use a read-only query to identify the target rows.
2. **Check:** confirm the number and identity of matching rows.
3. **Guard:** change data only if the expected number of rows matches.
4. **Change:** update or delete only the intended rows.
5. **Refresh:** refresh stored views if the change affects them.
6. **Verify:** compare the result with the baseline.

The example in the guide deletes only if exactly one row matches. If zero or multiple rows match, it does nothing and reports the issue.

## 4.13 Alerts without stopping the whole run

Some steps can refuse a risky change while the overall ETL still finishes.

The refusal must be visible:
- A stable error phrase is logged.
- The alert system sends a message.
- The run summary explains what happened.

This is a soft failure: the risky step did not apply, but the process did not crash.

## 4.14 Secrets and settings

Secrets include database keys and credentials.

They should:
- Live outside source code.
- Be provided through environment settings or a secret manager.
- Be different for each environment.
- Never appear in logs.
- Be available only to the services that need them.

The principle is least privilege: do not give a process more access than it needs.

## 4.15 Tests for safety behaviour

Tests should prove not only that the happy path works, but also that dangerous situations are refused.

Examples:
- A threshold just below the limit is allowed.
- A threshold above the limit is refused.
- An incomplete load does not run the withdrawn step.
- A repeated release does not change anything the second time.
- The alert phrase remains stable.
- Secrets do not appear in logs.

---

# 05 — The service layer and backend testing

## 5.1 How a page gets its data

The website pages do not contain all the database rules themselves.

They call service objects such as:
- `practitionerService`
- `firmService`
- `statsService`

Those services read tables, views and SQL functions through Supabase.

The flow is:

**Page → TypeScript service → Supabase/PostgREST → Postgres table, view or function**

The service decides which query to run and how to handle its result. Postgres remains responsible for database permissions and core counting rules.

## 5.2 The service layer pattern

A service layer is a group of functions between the website and the database.

For example, a page asks for a practitioner profile. The service knows:
- Which view to read.
- Which filters apply.
- Whether the practitioner is public.
- What counts as not found.
- What to do if the query fails.

This keeps rules in one place instead of copying them into every page.

## 5.3 The service layer is not the security boundary

The frontend uses the public Supabase client.

That means a visitor may be able to make the same kind of request directly, outside the service code.

The database must enforce access using RLS and grants. Service-layer checks improve behaviour and user experience, but they do not replace database security.

## 5.4 A consistent result shape

Service methods return a predictable result format.

The project uses helpers such as:
- `ok(data, message)` for success.
- `fail(error, message)` for a failure.

Different methods choose different failure behaviour:
- Throw an error when a page must not be built from uncertain data.
- Return a failure object when the caller can display or map the error.
- Return an empty result for optional statistics blocks where an empty section is acceptable.

An empty fallback should not hide an important error.

## 5.5 Calling Supabase/PostgREST

The Supabase client builds requests using method chains.

Example:

```ts
supabase
  .from("v_practitioner_stats")
  .select("*")
  .eq("p_slug", slug)
  .eq("is_listed", true)
  .single();
```

This means:
- Read from the practitioner statistics view.
- Return the selected columns.
- Keep the row with the matching slug.
- Require it to be listed.
- Expect one result.

Other common methods:
- `.order()` sorts.
- `.limit()` limits the number of rows.
- `.in()` matches values from a list.
- `.not()` excludes a condition.
- `.range()` requests a page of rows.

## 5.6 Calling SQL functions with RPC

A view cannot accept custom parameters. A SQL function can.

The service calls a database function using `.rpc()` and passes its arguments.

SBR Success uses RPC for period-based statistics, practitioner pivots and stored-view refreshes.

The function name and argument names must match between TypeScript and SQL.

## 5.7 Runtime configuration from a table

Some business settings live in `db_config_table`.

For example, a minimum success-rate threshold can be changed by an admin without deploying new code.

The service reads the value and applies it to the query.

Be careful with `ilike`: the underscore character is a wildcard. The market-counter setting uses exact `.eq()` matching for this reason.

## 5.8 Filtering and paging in memory

Some services fetch a list once, then filter, sort and page through it in TypeScript.

This is practical when the list is small enough to fit within the API limit.

The trade-off is that the full list must be retrieved first. The service must guard against the 1,000-row cap.

## 5.9 Silent truncation and the row-limit guard

PostgREST may return at most 1,000 rows without clearly telling the caller that more rows existed.

A result of exactly 1,000 rows may be incomplete.

SBR Success uses `assertUnderRowLimit(...)` to throw if a read reaches the cap. This prevents the website from displaying a partial list as if it were complete.

## 5.10 Paging with `.range()`

If the service needs every row, it can request:
- Rows 0–999.
- Rows 1000–1999.
- And so on until it receives a shorter page.

If it only needs the top 50, use `.limit(50)` instead.

Use paging when all rows are required; use a limit when only a small number are needed.

## 5.11 Not found versus database error

These are different situations:

- **Not found:** the requested record does not exist or is not public. The page may show a 404.
- **Database error:** the database request failed. The page should not pretend the record is simply missing.

The service maps the expected `PGRST116` no-row result to the not-found response in the relevant methods. Unexpected errors are handled separately.

## 5.12 Slugs for static pages and the sitemap

Next.js can generate pages ahead of time.

`getAllSlugs()` provides the public slugs used by:
- Static page generation (`generateStaticParams`).
- The sitemap.

Using the same service means the sitemap and the pages follow the same public-listing rules.

## 5.13 Keep one rule in one place

If a rule is used by many pages, define it once.

Some rules live in SQL. If TypeScript also needs to apply the same rule, tests compare the two versions to detect differences.

This is the "single source of truth" idea.

## 5.14 Admin writes: validate, guard, write, refresh

An admin update should follow a clear sequence:

1. Validate the submitted values.
2. Check the user is allowed to make the change.
3. Write the change.
4. Refresh the stored view if the change affects its results.

The database still enforces the real permissions.

## 5.15 Caching

The website caches pages so it does not need to rebuild every page on every request.

After a successful ETL run, the deployment setup triggers page revalidation and clears the relevant cache.

Without that step, the site could keep showing old statistics even though the database has new data.

## 5.16 Test-first development: red, then green

Test-driven development (TDD) follows this cycle:

1. Write a test for the expected behaviour.
2. Run it and confirm it fails — red.
3. Write the smallest code change.
4. Run it again and confirm it passes — green.
5. Refactor while keeping tests green.

A failing test first proves that the test can detect the missing behaviour.

## 5.17 pytest and database stand-ins

`pytest` tests the Python ETL.

A stand-in is a fake version of a service that behaves enough like the real one for a test.

SBR Success uses an in-memory Supabase/PostgREST stand-in. This lets tests check requests and data handling without touching a live database.

## 5.18 pgTAP

pgTAP tests database behaviour inside Postgres.

It is useful for testing:
- SQL functions.
- Constraints.
- RLS policies.
- Grants and denied permissions.
- Expected errors.

Some tests switch to `anon` or `authenticated` to prove what those roles can and cannot do.

## 5.19 vitest and Supabase mocks

Vitest tests the TypeScript service layer.

The Supabase client is mocked so tests can check:
- Which table or view was queried.
- Which filters were applied.
- Which function was called.
- How success and failure results are handled.

## 5.20 Migration-parity tests

Some rules exist in both SQL and TypeScript.

A parity test checks that the two definitions still agree. This helps prevent one side from changing while the other remains old.

## 5.21 Real-file tests

Some tests use a real ASIC workbook.

They may be skipped when the file is not available. This lets the regular test suite run without requiring a private or large source file on every machine.

## 5.22 Log phrase tests

If an alert system looks for exact log wording, tests should pin that phrase.

This protects the connection between the ETL logs and alerting rules.

## 5.23 Baselines and before/after comparisons

A baseline records the current state before a change.

After a migration or ETL change, compare the new state with the baseline. This helps identify unexpected changes and separate intended differences from regressions.

## 5.24 Service and testing quick reference

| Test type | What it checks |
|---|---|
| pytest | Python ETL behaviour |
| pgTAP | Database rules, permissions and SQL functions |
| vitest | TypeScript service behaviour |
| Migration-parity tests | SQL and TypeScript rules still match |
| Real-file tests | Behaviour against an actual ASIC workbook |
| Baseline comparisons | What changed before and after a release |

---

# 06 — Delivery practices

## 6.1 From a request to production

The source guide uses Plan 32 (withdrawn appointments) as an example of a controlled backend change.

The general flow is:

1. Investigate the problem without changing data.
2. Write a plan explaining the problem and options.
3. Resolve open questions and get approval.
4. Write a technical specification.
5. List tests and implementation tasks.
6. Implement on a feature branch.
7. Run tests and review the diff.
8. Rehearse on a personal database copy.
9. Merge and verify on dev.
10. Promote to production after dev is confirmed.

Each stage is a checkpoint. Do not skip approval gates when the plan requires them.

## 6.2 Plan, spec and implementation

These documents have different jobs:

- **Plan:** explains the problem, options, risks and decisions.
- **Spec:** explains exactly how the chosen solution will work.
- **Implementation:** changes code and database files to match the spec.

A plan should not quietly become code. First agree on what should happen, then specify how to build it.

## 6.3 Hard constraints and decision records

A hard constraint is a rule the implementation must not break.

Examples:
- Do not change unrelated modules.
- Do not edit an already-applied migration.
- Do not use production access when the workflow says not to.
- Keep existing public URLs stable.

Decision tables and evidence labels help separate:
- Confirmed facts.
- Measured results.
- Assumptions.
- Open questions.
- Decisions already approved.

## 6.4 Read-only investigation first

Before changing data or code, inspect the current state.

Use read-only queries, logs, exports and tests to understand the problem. This reduces the chance of fixing the wrong thing.

## 6.5 Tests and task list before coding

Write the test plan and implementation order before starting a large change.

This makes it clear:
- What success means.
- What could go wrong.
- Which parts depend on other parts.
- How each step will be verified.

## 6.6 Branch and promotion flow

The project uses branches and environments to control changes.

A typical path is:

**Feature branch → dev branch/environment → main branch/production**

A feature branch isolates the work. Dev is the place to verify it before production.

Do not assume that a successful local test proves the deployed environment is correct.

## 6.7 Deploy only what changed

The repository is a monorepo, so different folders can belong to different deployable parts.

Path-filtered jobs run only when relevant files change. The migration job is independent from application deploy jobs.

This reduces unnecessary deployments and makes the workflow easier to reason about.

## 6.8 Migration and deployment order

Sometimes code expects a new database column before the migration has reached the environment, or a migration arrives before the code that uses it.

The project uses compatibility techniques:
- Add new columns in a way old code can tolerate.
- Allow ETL code to recognise a specific missing-column response.
- Use separate merges when needed so schema and code can be deployed in a safe order.

This is related to the expand/contract approach: first expand the schema in a backward-compatible way, move the code over, then remove old structures later if required.

## 6.9 Pinned CLI and Makefile

The Makefile provides repeatable commands. The Supabase CLI version is pinned so local and CI environments use the expected version.

This avoids "works on my machine" problems caused by different tooling versions.

## 6.10 Pre-push migration check

Before pushing a migration, check whether it has already been applied.

The normal rule is: never edit an applied migration. The guide describes a narrow exception for a file proven not to have been applied anywhere.

Do not assume a migration is unused just because it is not in your local database.

## 6.11 Rehearse before dev

Apply the migration or data change to a personal copy first.

Check:
- Does it run?
- Does it affect only the intended objects?
- Do the counts match expectations?
- Can the change be repeated safely?
- Does the rollback or forward-fix plan make sense?

## 6.12 Verify dev before production

After dev deployment:
- Check the deployment result.
- Read logs.
- Run the agreed SQL checks.
- Compare against the baseline.
- Check the public pages and statistics.
- Confirm there are no unexpected errors.

Only promote to production after the required checks pass.

## 6.13 Working without production access

You may not have permission to log in to production.

You can still verify through approved evidence:
- Dev results.
- Public website figures.
- Logs and alerts shared by the responsible team.
- Read-only exports or SQL results run by an authorised person.
- Before/after counts supplied by DevOps.

Be clear about what is proven and what is still unverified. A dev result is not proof of production state.

## 6.14 Rollback planning

A rollback plan should be decided before deployment.

Possible approaches include:
- Revert the code and deploy it through the normal process.
- Apply a later migration that reverses a schema change.
- Use a guarded data repair if data was changed.

Reverting code does not automatically undo database changes. Database state needs its own recovery plan.

## 6.15 Secrets in logs

Prevent secrets from being logged in the first place.

Tests can use a fake/canary secret and verify that it does not appear in captured logs.

If a real secret is exposed:
1. Treat it as compromised.
2. Rotate it.
3. Update the relevant environment.
4. Check where it may have been exposed.

## 6.16 Explaining changes to clients

A client needs to understand the business effect, not every implementation detail.

Explain:
- What is changing.
- Why it is needed.
- What numbers may change.
- What safety checks are in place.
- What remains uncertain.
- What approval or answer is needed.

Use plain numbers and examples. Avoid presenting a plan's measured test figures as confirmed production results.

## 6.17 Delivery quick reference

Before a backend change:
- Understand the issue with read-only evidence.
- Agree on the plan.
- Write the spec.
- Define tests and expected results.
- Check migration state.
- Rehearse on a copy.
- Deploy to dev.
- Verify logs, data and pages.
- Promote to production only after approval.
- Keep a clear recovery plan.

---

# 07 — Glossary

| Term | Simple meaning |
|---|---|
| ACN | Australian Company Number; identifies an Australian company. |
| ASIC | Australian Securities and Investments Commission; the source of the files used by SBR Success. |
| API | A way for one program to request data or actions from another program. |
| Audit row | A record saying that an operation or file was processed or received. |
| Batch | A group of records sent or processed together. |
| Checksum | A fingerprint calculated from file contents. |
| Constraint | A database rule that prevents invalid data. |
| DataFrame | A table-like data structure used by pandas. |
| Dimension table | A table describing an entity, such as a practitioner or industry. |
| ETL | Extract, Transform, Load — move data from a source into a prepared database. |
| Fact table | A table recording events or measurements, such as appointments. |
| Foreign key | A column that must refer to a valid row in another table. |
| Idempotency | Repeating an operation produces the same final result. |
| Index | A database structure that helps find rows faster. |
| Materialised view | A stored result of a query that must be refreshed. |
| Migration | A versioned change to the database schema or data. |
| Natural key | A real-world identifier, such as ACN or a licence number. |
| PostgREST | The REST API layer that exposes Postgres tables and functions. |
| Primary key | The unique identifier for a row. |
| RLS | Row-level security; controls which rows a database role can access. |
| RPC | Calling a database function remotely through the API. |
| Service layer | Code between a page and the database that owns query and business rules. |
| Service role | A powerful server-side database role used by trusted code such as the ETL. |
| Slug | A readable identifier used in a URL. |
| Soft flag | A status field that marks a row without deleting it. |
| Surrogate ID | An ID generated by the database rather than taken from the real world. |
| Upsert | Insert a row, or update it if the conflict key already exists. |
| View | A saved query that behaves like a table. |
| Window function | A SQL function that calculates across related rows while keeping each row visible. |

---

# 08 — Interview questions and short answers

Use these to practise explaining the project out loud. They are short starting answers; add details when asked.

## A. ETL and data pipelines

**Q1. Walk me through the pipeline.**  
It is a weekly Python job that downloads ASIC's Series 4A and Series 1/2 Excel files, cleans and validates them, loads them through Supabase REST, runs guarded register and withdrawn checks, refreshes a stored view and finishes with logs and an exit code.

**Q2. How is the pipeline idempotent?**  
It uses upserts on stable keys, repeatable IDs for stand-in practitioners, stored slugs for firms and release checks that allow the same release to run again without creating duplicate changes.

**Q3. Natural key or surrogate ID?**  
The ETL matches source records using natural keys such as ACN and registered liquidator number. It then uses database-generated IDs to connect fact rows to dimensions.

**Q4. What if the source file layout changes?**  
The scraper detects the header row using marker words, checks expected sheets and columns, and validates important file structure before running sensitive steps.

**Q5. What happens to bad rows?**  
They are skipped, logged and counted. Important SBR rows receive stronger error logging. The counts help determine whether the load was complete.

**Q6. What if a practitioner is unknown?**  
The ETL creates a hidden stand-in practitioner with a deterministic `UNREG-` identifier, so the appointment is not lost.

**Q7. How are public firm URLs protected?**  
Existing firm slugs are reused. A new firm that would collide with an existing slug is skipped and logged rather than changing the existing URL.

**Q8. Why can the ETL exit 0 after a step refuses?**  
A guarded refusal is an expected safety outcome, not necessarily a process crash. The alert line reports the refusal, while a successful process exit allows the website cache refresh to run.

**Q9. How are raw files archived?**  
The guide describes untouched files uploaded to a private bucket using release dates and a checksum in the name. Upload failures are best-effort and should not stop the ETL.

**Q10. How are settings and secrets managed?**  
A typed settings class reads defaults and environment overrides. Local development can use `.env`; cloud stages use their own secret settings. Invalid tuning values can fall back safely, but missing credentials fail startup.

## B. Postgres and SQL

**Q11. View versus materialised view?**  
A normal view runs its query when read. A materialised view stores the result for faster reads and must be refreshed when source data changes.

**Q12. What is `SECURITY DEFINER`?**  
It makes a function run with its owner's permissions. It needs a fixed `search_path` and carefully restricted execute grants.

**Q13. What does `security_invoker` do on a view?**  
It makes the view use the caller's permissions, so underlying RLS policies apply to that caller.

**Q14. How is RLS used?**  
It controls which rows public users, signed-in users, admins and the ETL can access. The database is the real security boundary.

**Q15. What is the default function-permission trap?**  
New functions may receive execute permissions for public roles by default. Sensitive functions must explicitly revoke those permissions and grant only the required role.

**Q16. When would you use a trigger?**  
When a rule must apply to every write, no matter which application sends it. The project uses triggers for rate limits, profile creation and protecting sensitive profile columns.

**Q17. How do you keep metrics consistent?**  
Put each shared rule in one SQL view or function and make readers use it. If TypeScript mirrors a rule, use a parity test.

**Q18. How did you investigate slow queries?**  
Use `EXPLAIN ANALYZE` to see the real query plan and timings. The guide describes using `AS MATERIALIZED` to avoid repeating expensive work.

**Q19. Why run `ANALYZE`?**  
It refreshes table statistics that Postgres uses to choose a query plan.

**Q20. Why use timeouts?**  
They stop queries or lock waits from hanging for too long and help the system fail predictably.

## C. Data safety

**Q21. How do you protect against a bad ASIC file?**  
Check file structure, validate dates, count saved rows, use threshold guards and refuse risky changes before writing.

**Q22. Why use a 10% register guard?**  
It limits how many practitioners can be marked as no longer registered in one run. The limit was chosen from measured data in the project plan.

**Q23. Why use a 1% withdrawn guard?**  
It prevents an incomplete or damaged release from marking an unexpectedly large share of appointments as withdrawn.

**Q24. What is shadow mode?**  
It calculates and reports the changes without applying them. It lets the team review the effect before enabling writes.

**Q25. Why soft flags instead of deletes?**  
They preserve history and allow a row to become current again if it returns in a later release.

**Q26. What is reconciliation?**  
Comparing our loaded data and statistics with the source file to find differences.

**Q27. How do you investigate a one-row mismatch?**  
Find the exact row using its natural key, confirm why it differs, then make only a guarded change if needed.

**Q28. Why can dev and production differ?**  
They are separate databases and may have different data, settings, migration states or run histories.

**Q29. How do you prepare a safe data fix?**  
Read first, record a baseline, rehearse on a copy, guard the number of rows affected, make the change and verify it.

**Q30. How do you report a refused step?**  
Write a stable alert phrase and a counts-only summary, then notify the team without hiding the refusal.

## D. Services and testing

**Q31. What is the service layer?**  
It is the code between website pages and the database. It owns query rules and result handling so pages do not repeat them.

**Q32. Is the service layer the security boundary?**  
No. The database enforces security through RLS and grants. Service checks are not enough because a user can make requests directly.

**Q33. Why use a result wrapper?**  
It gives callers a consistent way to handle success and failure.

**Q34. What is RPC?**  
It is a way to call a Postgres function through Supabase and pass it arguments.

**Q35. Why guard the 1,000-row limit?**  
PostgREST can cap a response at 1,000 rows. The guard prevents an incomplete list from being shown as complete.

**Q36. What is TDD?**  
Write a test first, see it fail, implement the change and make the test pass.

**Q37. What is a test double?**  
A fake or stand-in dependency used in a test instead of a real service or database.

**Q38. What does pgTAP test?**  
Database behaviour such as functions, constraints, RLS and permissions.

**Q39. What does vitest test?**  
The TypeScript service layer, usually with a mocked Supabase client.

**Q40. Why compare baselines?**  
A baseline shows the state before a change. Comparing after deployment helps find unexpected changes.

---

# 09 — Project stories and CV ideas

These are based on the original guide's project stories. Confirm the final numbers, dates and your exact contribution before using them in a CV or interview.

## Story 1 — Register presence with a safety guard

- **Situation:** The public directory needed to reflect practitioners who were no longer on the ASIC register.
- **Work:** Added a guarded process that compares the database with Series 4A and uses a soft status instead of deleting practitioner records.
- **Safety:** A 10% threshold prevents a suspiciously large group from being marked absent.
- **Result to confirm:** `[number]` practitioners affected; confirm environment and date.

## Story 2 — Withdrawn appointments without deleting history

- **Situation:** Upserts did not remove appointments that ASIC later stopped listing.
- **Work:** Added nullable release-stamp columns, a current-appointments view and a guarded SQL function.
- **Safety:** The function checks release order and the 1% threshold before changing rows. It can restore rows that reappear.
- **Result to confirm:** First production run affected `[number]` rows; confirm date and environment.

## Story 3 — Trace a one-SBR difference

- **Situation:** Our SBR count was one higher than the ASIC file.
- **Work:** Found a stale appointment that the upsert-only loader had kept after ASIC removed it. Used the natural key to identify it and prepared a guarded one-off migration.
- **Result to confirm:** Environment/date and any other matching rows: `[confirm]`.

## Story 4 — Prevent firm slug collisions

- **Situation:** Similar firm names could collide and cause duplicate records or unstable public URLs.
- **Work:** Read stored firms, preserve their slugs, skip new names that collide and link practitioners to the existing slug owner.
- **Result:** Public firm URLs remain stable and repeat runs do not rewrite stored slugs.
- **Evidence in source guide:** commit `c44b87b5` and `etl/tests/test_registry_firm_slugs.py`.

## Story 5 — Archive ASIC source files

- **Situation:** The team wanted to preserve the original source files.
- **Work described in the guide:** Upload untouched files to private storage with release dates and checksum-based names, with optional retention.
- **Important:** Confirm the feature's actual deployment status before claiming it is live.

## Story 6 — One definition of current appointments

- **Situation:** Many database readers needed to exclude withdrawn appointments consistently.
- **Work:** Added a current-appointments view and rebuilt 29 readers to use it.
- **Result described in the guide:** One shared definition across readers; the migration replaced 63 references after diff verification.

## Story 7 — Protect profile permissions

- **Situation:** Profile updates could allow a user to change sensitive fields.
- **Work:** Added a `BEFORE UPDATE` trigger to protect role, firm, email and verification fields, with trusted exceptions.
- **Testing:** The guide records 73 pgTAP assertions for the relevant security work. Confirm which tests belong to this specific change before quoting the number.

## Story 8 — Improve slow public queries

- **Situation:** Some public statistics queries were too slow.
- **Work:** Used `EXPLAIN ANALYZE` to find repeated query work and used `AS MATERIALIZED` and supporting indexes.
- **Measured results in the findings:** One query went from 2.66 seconds to 137 ms; another from about 12.5 seconds to about 136 ms.

## Story 9 — Make service failures clear

- **Situation:** A REST response could silently contain only the first 1,000 rows, and not-found results could be confused with other errors.
- **Work:** Added a row-limit guard and clearer not-found/error handling in the service layer.
- **Result:** The service fails visibly instead of returning a partial list as if it were complete.

## CV bullet ideas

Use only the bullets that accurately describe work you personally completed. Replace placeholders with verified values.

- Built and maintained a weekly Python ETL that downloads, validates and loads ASIC Excel data into Supabase/Postgres.
- Designed idempotent data loading using natural keys, upserts, batching and deterministic stand-in records.
- Added guarded data-reconciliation steps to handle practitioners missing from the ASIC register and withdrawn appointments.
- Improved database consistency by centralising appointment and practitioner rules in SQL views and functions.
- Diagnosed slow Postgres queries using `EXPLAIN ANALYZE`, then improved performance using query materialisation and indexes.
- Implemented and tested database access rules using RLS, grants, security-definer functions and triggers.
- Built TypeScript service-layer tests with Vitest and Python ETL tests with pytest.
- Delivered backend changes through plan/spec reviews, migration checks, dev verification and controlled production promotion.

---

# 10 — What to learn next

The original guide suggests these topics based on how often they appear in the project. Practise in a scratch project, not in the production repository.

## 1. Migrations and schema changes

**Already used:** forward-only migrations, additive changes, pinned CLI and staged releases.

**Learn next:** expand/contract, zero-downtime database changes, `CREATE INDEX CONCURRENTLY`, Flyway, Alembic and Sqitch.

**Exercise:** In local Postgres, add a required column to a large table safely: add it nullable, backfill in batches, then add and validate the constraint.

## 2. Settings and secrets

**Already used:** Pydantic settings, environment variables, safe defaults and per-stage secrets.

**Learn next:** twelve-factor configuration, secret rotation, Vault and configuration drift.

**Exercise:** Write a small Pydantic settings class with a numeric threshold and boolean switch. Test valid, blank and invalid environment values.

## 3. Data guards and quality

**Already used:** file checks, completeness checks and SQL threshold guards.

**Learn next:** data contracts, Great Expectations, dbt tests and anomaly detection.

**Exercise:** Create sample weekly row counts, choose a safe threshold and test just below, at and above the limit.

## 4. Logging and observability

**Already used:** summary lines, stable alert phrases and tests that pin the wording.

**Learn next:** JSON logs, correlation IDs, metrics, SLOs, CloudWatch alarms and runbooks.

**Exercise:** Turn one ETL summary into a structured JSON log and write a test that checks the alert phrase.

## 5. SQL performance

**Already used:** materialised views, concurrent refresh, indexes, `ANALYZE` and `EXPLAIN ANALYZE`.

**Learn next:** query plans, covering indexes, index-only scans, partitioning and `pg_stat_statements`.

**Exercise:** Create a large local table, add an index and compare query plans using `EXPLAIN (ANALYZE, BUFFERS)`.

## 6. Upserts and idempotency

**Already used:** `ON CONFLICT`, natural keys, deterministic IDs and repeat-run tests.

**Learn next:** `MERGE`, change data capture, idempotency keys and at-least-once delivery.

**Exercise:** Load the same CSV twice into a table with a unique key and prove the second run creates no duplicates.

## 7. Testing across layers

**Already used:** pgTAP, pytest stand-ins, Vitest mocks, parity tests and baselines.

**Learn next:** Hypothesis, contract tests, mutation testing, Testcontainers and running all suites in CI.

**Exercise:** Use Hypothesis to test a small cleaning function and define properties that must always remain true.

## 8. RLS and least privilege

**Already used:** RLS policies, `security_invoker`, protected functions and triggers.

**Learn next:** policy performance, permissive versus restrictive policies, attribute-based access and audit logging.

**Exercise:** Create a table where a user can update their own row but cannot change a protected column or another user's row. Test it with pgTAP.

## 9. Scheduling and orchestration

**Already used:** a weekly schedule, a container-based ETL run and a manual queue mode.

**Learn next:** retries, exponential backoff, jitter, backfills, dead-letter queues, Airflow, Dagster and Step Functions.

**Exercise:** Add retries with exponential backoff to a test downloader. Decide which operations are safe to retry.

## 10. Data modelling and analytics engineering

**Already used:** a star schema, dimensions, facts, derived periods and shared SQL rules.

**Learn next:** slowly changing dimensions, dbt, data warehouses, semantic layers and cohort analysis.

**Exercise:** Model a firm's name changing over time so an old appointment can still show the firm name that was valid on its date.

## 11. Delivery automation

**Already used:** path-filtered deploy jobs, independent migration jobs, branch environments and pinned tooling.

**Learn next:** database CI, feature flags, blue/green deployments, canary releases and preview databases.

**Exercise:** Create a GitHub Actions workflow that starts Postgres, applies migrations and runs pgTAP and pytest.

### A short interview answer: "What would you learn next?"

"I've worked on a weekly data pipeline and the database rules around it. I'd like to go deeper into running backend test suites in CI, retries and orchestration for data pipelines, and analytics modelling such as slowly changing dimensions and dbt."

---

# 11 — SBR Success compared with FreightConx

## One-line difference

- **FreightConx:** a request-driven API backend. It handles things such as authentication, payments, messaging, notifications, real-time tracking and scheduled jobs.
- **SBR Success:** a data-pipeline and analytics backend. It downloads regulator files, loads them into Postgres and serves published statistics.

## Concepts used in both

| Concept | How it appears |
|---|---|
| Migrations | Applied migrations are not edited; new changes are added later. |
| Constraints and keys | Both use primary keys, foreign keys, unique rules and checks. |
| Indexes | Both use indexes to make database reads faster. |
| RLS | Both use database policies to control access. |
| `SECURITY DEFINER` | Both use privileged functions carefully, with a fixed search path. |
| SQL functions and RPC | Both call database functions through Supabase. |
| Triggers | Both use database triggers for rules that must run automatically. |
| Soft delete/flags | Keep records and change their status instead of immediately deleting them. |
| Test-first | Write tests before or alongside implementation. |
| Test doubles | Use fake dependencies in tests. |
| Idempotency | Repeating an operation should not create duplicate effects. |
| Secrets | Keep credentials outside source code and give each service only needed access. |
| Environments | Test changes in dev before promoting to production. |
| Logging | Make important outcomes visible in logs. |

## Concepts especially important in SBR Success

- ETL and file ingestion.
- Excel parsing and header detection.
- Batching and loading dimensions before facts.
- Stand-in records for unknown practitioners.
- Data reconciliation and threshold guards.
- Materialised views and analytics SQL.
- The 70-day maturity rule.
- Query-plan analysis and the REST row cap.
- Testing data pipelines and database permissions.

## Concepts especially important in FreightConx

Based on the FreightConx glossary used by the original guide:
- NestJS modules, controllers, services and dependency injection.
- JWT authentication and role-based access control.
- Payments, Stripe Connect and webhooks.
- SMS, OTP and push notifications.
- Geospatial features, PostGIS and geofencing.
- Real-time events and workflow state machines.

## How the two projects show backend range

FreightConx shows request-driven backend work: users, permissions, payments and real-time events.

SBR Success shows data-driven backend work: external files, data cleaning, database modelling, analytics, reconciliation and safe batch processing.

Both projects use the same core habits:
- Put important rules in the right layer.
- Enforce security in the database.
- Make repeated operations safe.
- Test failure cases, not only success cases.
- Make changes in controlled stages.
- Explain risks and trade-offs clearly.

**A useful interview summary:**

"One project is a request-driven API with payments and real-time features. The other is a weekly data pipeline that turns regulator files into public statistics. In both, I focus on database safety, access control, repeatable operations, testing and controlled deployment."

---

## Final reminder

This guide is a learning aid, not a replacement for the code or the original evidence. When a detail matters for a real change, check the current repository, migration, tests and environment. The source snapshot is from December 2026, and line numbers or implementation details may have changed since then.

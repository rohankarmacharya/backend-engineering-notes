# Tigg SDK Integration: Learning Guide

A plain-English guide to the Tigg Go SDK I built: how it is put together, how it signs and sends requests, how it handles errors and tests, and how to talk about it in interviews and on a CV.

- **Project:** `/home/rohankarmacharya/Linux R/R/RippleBytes/TigIntegration` (Go SDK for the Tigg Accounting API)
- **Git:** branch `main`, commit `4ed485b` ("feat: added GetAccountBalance api"). The working tree has uncommitted edits, so line numbers match the files as they were on disk when this guide was written.
- **Date written:** 15 December 2026
- **How it was made:** the repository was read only. Nothing was changed, committed or pushed, no request was sent to Tigg, and no test was run.

## How to use this guide

- Read **02** and **03** in order to understand the integration. Each starts with one real example, then explains each method, pattern and term: what it is, how this project uses it (with `file:line`), why it was done that way, and how to say it in an interview.
- Use **04 Glossary** when you meet an unfamiliar word.
- Practise **05 Interview cards** out loud, then check the example pointer.
- Use **06 CV stories** only for what you actually did. The `[number]` placeholders are for real figures: fill them in or delete the clause.
- Read **07 Across my projects** to see which of my other guides cover webhooks, retries and idempotency, which the Tigg code does not have.
- **Labels:** "(inferred)" marks a reason the code does not state. "Documented only" marks something the README claims but the code does not show. Teach and quote the code, not the README.

## Contents

- [02. How the integration works](#02-how-the-integration-works)
  - [Walkthrough: creating one account in Tigg, start to finish](#walkthrough-creating-one-account-in-tigg-start-to-finish)
  - [SDK / client library / API wrapper](#sdk--client-library--api-wrapper-also-called-api-client-client-wrapper)
  - [Facade pattern](#facade-pattern-also-called-single-entry-point)
  - [Dependency injection](#dependency-injection-also-called-di-passing-dependencies-in)
  - [Interface and private implementation](#interface-and-private-implementation-also-called-service-interface-program-to-an-interface)
  - [Constructor function](#constructor-function-also-called-factory-function-new)
  - [Generics](#generics-also-called-type-parameters-dot-any)
  - [Endpoint constants and path templates](#endpoint-constants-and-path-templates-also-called-route-constants-url-templates)
  - [Query structs and struct tags](#query-structs-and-struct-tags-also-called-query-parameters-url-tags-go-querystring)
  - [JSON struct tags and the marshal/unmarshal round trip](#json-struct-tags-and-the-marshalunmarshal-round-trip-also-called-serialisation-json-tags)
  - [HMAC-SHA256 request signing](#hmac-sha256-request-signing-also-called-request-signature-hmac-message-authentication-code)
  - [Nonce and timestamp](#nonce-and-timestamp-also-called-replay-protection)
  - [Request headers and reserved-header protection](#request-headers-and-reserved-header-protection-also-called-header-injection-custom-headers)
  - [context.Context on requests](#contextcontext-on-requests-also-called-ctx-request-context)
  - [Response wrappers and raw-to-public mapping](#response-wrappers-and-raw-to-public-mapping-also-called-dto-data-transfer-object-response-envelope)
  - [Custom JSON unmarshaler](#custom-json-unmarshaler-also-called-unmarshaljson-custom-time-parsing)
  - [Typed string enums and type aliases](#typed-string-enums-and-type-aliases-also-called-enum-named-constants-type-x--y)
  - [Data mapping between Tigg's format and ours](#data-mapping-between-tiggs-format-and-ours-also-called-field-mapping-format-conversion)
  - [ID-or-code lookups](#id-or-code-lookups-also-called-dual-identifier-natural-key-vs-surrogate-key)
  - [Workflow actions: approve, void, print, resync, activate](#workflow-actions-approve-void-print-resync-activate-also-called-action-endpoints-state-transitions-rpc-style-endpoints)
- [03. Making it reliable](#03-making-it-reliable)
  - [Walkthrough: two ways a journal voucher call can fail](#walkthrough-two-ways-a-journal-voucher-call-can-fail)
  - [Input validation](#input-validation-also-called-request-validation-guard-clauses-fail-fast)
  - [Business-rule validation and floating-point tolerance](#business-rule-validation-and-floating-point-tolerance-also-called-domain-validation-invariants-epsilon-comparison)
  - [Custom error type and HTTP status handling](#custom-error-type-and-http-status-handling-also-called-error-struct-sentinel-error-error-interface)
  - [Timeouts and resource cleanup](#timeouts-and-resource-cleanup-also-called-http-client-timeout-defer-closing-the-response-body)
  - [Pagination](#pagination-also-called-paging-page-and-limit-offset-pagination)
  - [Avoiding duplicates](#avoiding-duplicates-also-called-duplicate-prevention-uniqueness-checks-collision-avoidance)
  - [Retries, rate limiting, idempotency and storage: what the code does not do](#retries-rate-limiting-idempotency-and-storage-what-the-code-does-not-do-also-called-resilience-features-backoff-429-persistence)
  - [Configuration from environment variables](#configuration-from-environment-variables-also-called-env-vars-env-twelve-factor-config-godotenv)
  - [Logging](#logging-also-called-debug-output-fmtprintf-log-package-structured-logging)
  - [Functional options and default values](#functional-options-and-default-values-also-called-option-pattern-builder-defaults-option-funct)
  - [Live integration tests with skip-if-not-configured](#live-integration-tests-with-skip-if-not-configured-also-called-integration-test-end-to-end-test-tskip)
  - [Test helpers, builders and subtests](#test-helpers-builders-and-subtests-also-called-test-utilities-fixtures-random-test-data-trun)
- [04. Glossary](#04-glossary)
- [05. Interview cards](#05-interview-cards)
- [06. CV stories and bullet points](#06-cv-stories-and-bullet-points)
- [07. Across my projects](#07-across-my-projects)

---

# 02. How the integration works

Structure, authentication, requests and data mapping in the Tigg Go SDK.

- **Repo:** `/home/rohankarmacharya/Linux R/R/RippleBytes/TigIntegration` (git, branch `main`, commit `4ed485b`; the working tree has uncommitted edits, so line numbers match the files as they are on disk).
- **Pointers** are `file:line` from the repo root.
- **"(inferred)"** marks a reason the code does not state.
- **Not in this section:** retries, errors, timeouts, config, logging, tests (section 03).

---

## Walkthrough: creating one account in Tigg, start to finish

Our Go code wants to create an account called "Petty Cash" in Tigg. Here is every step.

1. **Build the SDK once.** `accounting.NewAccounting(clientKey, secretKey, namespace, baseURL)` makes one shared HTTP client and hands it to eight services (`pkg/accounting/accounting.go:92-113`). The demo program does this at `cmd/client/main.go:54-59`.
2. **Pick the service.** `tigg.Accounts()` returns the account service (`accounting.go:48-50`). The demo calls `tigg.Accounts().CreateAccount(newAccountReq, nil)` (`cmd/client/main.go:198`). The `nil` is "no extra headers".
3. **Check the input locally.** `CreateAccount` calls `req.Validate()` first (`pkg/account/service.go:52`). It needs a name, a code, and a parent group ID or name (`pkg/account/model.go:46-61`). If it fails, nothing is sent to Tigg.
4. **Hand over to the shared sender.** It calls `client.Do[accountResponse](..., HTTPPost, EndpointAccounts, req, nil, extraHeaders)` (`service.go:60`). `EndpointAccounts` is the string `"/accounts"` (`pkg/client/constants.go:13`).
5. **`Do` builds the URL.** It joins `BaseURL` and the path (`pkg/client/client.go:63-67`) and encodes query parameters if there are any (`:74-80`). A create has none.
6. **`Do` signs the body.** It turns the request struct into JSON, then into a map, and adds `timestamp` and `nonce` (`:93-102`). It encodes that to JSON, then base64, then computes an HMAC-SHA256 with the secret key (`:105-112`). It adds the signature to the body and encodes the final JSON (`:115-116`).
7. **`Do` sets headers.** `Content-Type`, `X-API-Key` and `namespace` first (`:174-178`). Then any caller headers that are not reserved (`:131-143`). Then `X-Nonce`, `X-Timestamp` and `X-Signature` last (`:146-150`).
8. **Send and read.** `HTTPClient.Do` sends the request (`:153`). A status of 400 or above becomes a `TiggError` (`:160-162`; detail in section 03). Otherwise the JSON reply is decoded into the type we asked for, `accountResponse` (`:165-170`).
9. **Map to our shape.** Back in the service, only the `id`, `code` and `created_at` are copied into our own `CreateAccountResponse` and wrapped in an `ItemResponse` (`service.go:70-77`; types at `pkg/common/response.go:9-18`).

So: **caller, facade, service, validate, `Do` (URL, sign, headers, send, decode), map, return.** Every other operation in the SDK follows the same path with a different method, endpoint and types. `CreateAccount` also prints debug lines at `service.go:58,62,68`; those belong to section 03.

---

## Concepts

### SDK / client library / API wrapper (also called: API client, client wrapper)
- In plain English: An SDK is a package of code that lets other programs talk to a service without each one writing the raw HTTP calls. It hides the web details (URLs, headers, signing, JSON) behind normal function calls. Anyone using it just calls `CreateAccount(...)`.
- How this project uses it: The whole repo is a Go SDK for the Tigg Accounting API. The low-level sender is `Client` with the generic function `Do` (`pkg/client/client.go:22,54`). One package per Tigg area sits on top of it, for example `pkg/account`, `pkg/invoice`, `pkg/journal`. There is no server; the only runnable program is a demo (`cmd/client/main.go:19`) that uses the SDK like any other caller would.
- Why it was done this way: Splitting "how to talk to Tigg" (`pkg/client`) from "what each Tigg area looks like" (the domain packages) means signing and headers are written once and reused by every call. The trade-off is that every Tigg endpoint needs its own thin method and types, which is a lot of similar code.
- Interview answer: "I built a Go SDK around Tigg's accounting API. One shared client handles URLs, signing and decoding, and one package per area, like accounts or invoices, gives callers typed methods. It means the rest of our code never deals with raw HTTP."
- Related terms to learn next: API client design, REST, HTTP request lifecycle, Go packages.

### Facade pattern (also called: single entry point)
- In plain English: A facade is one simple object that sits in front of many parts and gives callers a single door to use. Instead of building and wiring eight services yourself, you ask the facade for the one you need.
- How this project uses it: The `Accounting` interface lists one method per service: `AccountGroups()`, `Accounts()`, `AccountBalances()`, `Journals()`, `CreditNotes()`, `Contacts()`, `Invoices()`, `Products()` (`pkg/accounting/accounting.go:16-25`). The private struct behind it holds the eight services (`:28-37`), and `NewAccounting` builds them all (`:92-113`). Contact groups and sub-accounts have their own services (`pkg/contactgroup`, `pkg/subaccounts`) but are not in this interface as the code stands, so a caller creates them with `NewService` directly.
- Why it was done this way: The code comment calls `Accounting` "the single public entry point" (`accounting.go:15`). Callers learn one door, and the wiring stays in one place. Trade-off: the facade must change whenever a new area is added.
- Interview answer: "I used a facade, an `Accounting` interface with one accessor per area. The caller makes one object with their keys and then goes `tigg.Invoices().CreateInvoice(...)`. It hides the wiring and keeps the public surface small."
- Related terms to learn next: Dependency injection, Interface segregation, Service layer, Composition.

### Dependency injection (also called: DI, passing dependencies in)
- In plain English: Instead of each piece creating the things it needs, you create them once outside and pass them in. The piece just uses what it was given. This makes sharing and swapping easier.
- How this project uses it: `NewAccounting` creates one `client.New(...)` (`accounting.go:97`) and passes the same client into every `NewService(c)` (`:104-111`). Each service keeps it in a `client` field (`pkg/account/service.go:17-19`) and uses it for every call.
- Why it was done this way: One client means one HTTP connection pool and one set of credentials for the whole SDK. It would also let a different client be passed in (inferred; no test in the repo does this, see section 03). Trade-off: the services depend on the concrete `*client.Client` type, not an interface, so swapping it for a fake would need that type.
- Interview answer: "The facade builds one client and injects it into all the services through their constructors. They never create their own client, so credentials and the HTTP connection are shared and configured in one place."
- Related terms to learn next: Constructor injection, Inversion of control, Mocking, Connection reuse.

### Interface and private implementation (also called: Service interface, program to an interface)
- In plain English: An interface says what methods something must offer, without saying how. The real code lives in a struct that is hidden (lowercase name in Go), so callers can only use what the interface exposes.
- How this project uses it: Each area has `interface.go` with a `Service` interface, for example `pkg/account/interface.go:6-14` lists `ListAccounts`, `CreateAccount`, `UpdateAccountByIDOrCode`, `GetAccountByIDOrCode`, `ActivateAccount`, `DeactivateAccount`. The struct that does the work is a lowercase `service` (`pkg/account/service.go:17`), and `NewService` returns it as the `Service` interface (`:22-24`). A one-line compile check, `var _ Service = (*service)(nil)` (`:13`), makes the build fail if the struct stops matching the interface. The comment there explains it protects the facade wiring when a service is refactored.
- Why it was done this way: Callers depend on the contract, not the code, so internals can change freely. The compile check catches a missing method immediately instead of at the facade. Trade-off: each area needs an extra file and the method list is written twice (interface and struct).
- Interview answer: "Every area exposes a `Service` interface and keeps the implementing struct private. I added a compile-time assertion so if the struct drifts from the interface, the build breaks right away."
- Related terms to learn next: Go interfaces (implicit satisfaction), Unexported types, Mocking by interface, Liskov substitution.

### Constructor function (also called: factory function, `New...`)
- In plain English: Go has no built-in constructors, so by convention you write a function called `New` or `NewSomething` that builds the struct, sets it up and returns it.
- How this project uses it: `client.New(cfg)` fills a `Client` from a `Config` and sets a 15-second HTTP timeout (`client.go:42-50`). `NewService(c)` exists in every domain package (e.g. `account/service.go:22`). `NewAccounting(...)` builds everything (`accounting.go:92`). The config is passed as a struct, `client.Config` (`client.go:34-39`), so fields are named at the call site.
- Why it was done this way: A constructor is the only place defaults (the timeout) and wiring are set, so callers cannot forget them. Passing a `Config` struct keeps the call readable as options grow (inferred).
- Interview answer: "Go has no constructors, so I used `New` functions. `client.New` takes a config struct and sets sensible defaults like the HTTP timeout, and each service has `NewService` that takes the shared client."
- Related terms to learn next: Functional options, Zero values in Go, Config structs, Exported vs unexported.

### Generics (also called: type parameters, `Do[T any]`)
- In plain English: Generics let one function or type work with many types. You write `T` as a placeholder and the caller says which type it is. The compiler then checks it, so there is no guessing or casting.
- How this project uses it: The sender is `func Do[T any](...) (*T, error)` (`client.go:54-62`). The caller picks what to decode into, for example `client.Do[accountListResponse](...)` (`account/service.go:38`) or `client.Do[any](...)` when the reply body is not used (`:126`). The response wrappers are generic too: `ListResponse[T]` and `ItemResponse[T]` (`pkg/common/response.go:3-12`). `Do` is a plain function, not a method, because Go does not allow type parameters on methods; a comment says so (`client.go:52-53`).
- Why it was done this way: One sender works for every endpoint while every caller gets a correctly typed result back. Without generics it would need one decode function per type or return untyped data. Trade-off: the generic syntax is less familiar, and `Do` takes the client as an argument rather than reading `c.Do(...)`.
- Interview answer: "`Do[T]` is a generic function: the caller names the response type and gets a `*T` back, so one signing-and-sending routine serves every endpoint. It's a function and not a method because Go methods can't have their own type parameters."
- Related terms to learn next: Type constraints (`any`, `comparable`), Type inference, `encoding/json` decoding, Generic structs.

### Endpoint constants and path templates (also called: route constants, URL templates)
- In plain English: Instead of typing URL strings all over the code, you keep them in one place as named constants. Some contain `%s`, a hole that gets filled in with an ID using `fmt.Sprintf`.
- How this project uses it: `pkg/client/constants.go` holds every path, for example `EndpointAccounts = "/accounts"` (`:13`) and `EndpointAccountByID = "/accounts/%s"` (`:22`). Services fill them in: `fmt.Sprintf(client.EndpointAccountByID, idOrCode)` (`account/service.go:86`). HTTP method names are constants too (`HTTPGet`, `HTTPPost`, `HTTPPatch`, `HTTPDelete`, `constants.go:5-8`). Action paths follow the same pattern, such as `/invoices/%s/approve` (`:57`).
- Why it was done this way: One list of paths is easy to check against Tigg's docs and a typo shows up in one place. Trade-off: `%s` is not checked by the compiler, so passing the wrong number of arguments is only caught at run time.
- Interview answer: "All Tigg paths live in one constants file, with `%s` placeholders for IDs filled by `Sprintf`. It keeps the URLs in one place and out of business code."
- Related terms to learn next: REST resource naming, `fmt.Sprintf` verbs, URL escaping, Route versioning.

### Query structs and struct tags (also called: query parameters, `url:` tags, go-querystring)
- In plain English: Query parameters are the `?page=2&limit=10` part of a URL. Instead of building that text by hand, you fill a struct and a library turns it into the query string. Struct tags are the little labels in backticks that tell a library what to call each field.
- How this project uses it: Each list call has a query struct in `pkg/common/request.go`, for example `ListAccountsQuery` with `Inactive`, `Limit`, `Page`, `Type` (`:19-24`). Each field has a `url:"limit,omitempty"` tag. `Do` calls `query.Values(queryParams)` and sets `RawQuery` (`client.go:74-80`). Fields are pointers (`*int`, `*bool`), so "not set" is different from zero, and `omitempty` leaves unset ones out of the URL.
- Why it was done this way: Typed filters stop typos like `limt=5` and make unused filters disappear. Pointers let the caller say "limit 0" differently from "no limit". Trade-off: callers must take the address of values (the demo does `&limit`, `cmd/client/main.go:180`).
- Interview answer: "Filters are typed structs with `url` tags, and a library encodes them into the query string. Fields are pointers with `omitempty` so only the filters the caller actually set are sent."
- Related terms to learn next: Pointers vs values in Go, `omitempty`, Reflection and struct tags, Query string encoding.

### JSON struct tags and the marshal/unmarshal round trip (also called: serialisation, `json:"..."` tags)
- In plain English: Go structs are turned to JSON text ("marshal") and back ("unmarshal"). Tags like `json:"parent_group_id,omitempty"` say what each field is called in JSON and when to leave it out.
- How this project uses it: Request and response structs carry JSON tags, for example `CreateAccountRequest` (`pkg/account/model.go:38-44`). Pointer fields with `omitempty` such as `ParentGroupID *string` are left out when nil (`:41`). Before signing, `Do` marshals the request to JSON, unmarshals it into a `map[string]any`, then adds `timestamp` and `nonce` (`client.go:93-102`).
- Why it was done this way: The round trip lets one function add the two signing fields to any request type without each struct declaring them (inferred). Trade-off: extra encoding work, and numbers pass through the map as `float64`. Go also writes map keys in sorted order, so the signed JSON has alphabetical keys.
- Interview answer: "Our models use JSON tags to match Tigg's field names. For signing I marshal the struct, load it into a map, add the timestamp and nonce, and marshal again, so the signing code works for any request type."
- Related terms to learn next: `encoding/json`, `omitempty` and zero values, `map[string]any`, Canonical JSON.

### HMAC-SHA256 request signing (also called: request signature, HMAC, message authentication code)
- In plain English: A signature proves two things: the request came from someone who knows the secret key, and the content was not changed on the way. You run the message and the secret through HMAC-SHA256 and send the result. The secret itself is never sent.
- How this project uses it: The payload (request body plus `timestamp` and `nonce`) is JSON-encoded, base64-encoded, then signed with `hmac.New(sha256.New, secretKey)` and written as hex (`client.go:105-112`, `computeSignature` `:181-185`). The signature is added to the JSON body (`:115`) and sent in the `X-Signature` header (`:148-150`). The secret key lives on the `Client` (`:24`). The README describes the same steps (`README.md:186-203`).
- Why it was done this way: This is how Tigg's API expects requests to be authenticated, per the README. Compared with sending a password or token, the secret never leaves our system. Trade-off: signing code must match Tigg's exactly, byte for byte. Only calls with a body are signed, so a GET or PATCH with no body carries no `X-Signature` (`:91,148`).
- Interview answer: "Requests are signed with HMAC-SHA256. I add a timestamp and nonce to the payload, base64 it, sign with our secret and send the hex result in a header. The server can recompute it, so we prove who we are without ever transmitting the secret."
- Related terms to learn next: HMAC vs JWT, Hashing vs encryption, Constant-time comparison, API key authentication.

### Nonce and timestamp (also called: replay protection)
- In plain English: A nonce is a value used once. A timestamp says when the request was made. Put in a signed request, they stop an attacker from capturing a valid request and sending it again later.
- How this project uses it: The nonce is the current time in nanoseconds as text, and the timestamp is the current time in milliseconds (`client.go:88-89`). They are put in the signed body (`:101-102`) and also sent as `X-Nonce` and `X-Timestamp` headers (`:146-147`).
- Why it was done this way: The README lists them as part of Tigg's required headers (`README.md:179-184`). Using the clock avoids storing counters. Trade-off: a nanosecond clock is unique in practice, but not guaranteed unique; and the README warns that a wrong system clock can cause authentication failures (`README.md:358-361`).
- Interview answer: "Each signed request carries a fresh nonce and a timestamp, so a recorded request can't be replayed. The server can reject anything old or repeated."
- Related terms to learn next: Replay attack, Clock skew, Idempotency keys, Request IDs.

### Request headers and reserved-header protection (also called: header injection, custom headers)
- In plain English: Headers are extra labels on an HTTP request (who you are, what format you send). Some are essential for security, so the SDK stops callers from accidentally overwriting them.
- How this project uses it: `AddHeaders` sets `Content-Type`, `X-API-Key` (the client key) and `namespace` (`client.go:174-178`). Every service method takes an `extraHeaders map[string]string` (e.g. `account/interface.go:8-13`). Callers' headers are copied in unless the name is on a reserved list: `namespace`, `x-nonce`, `x-timestamp`, `x-signature`, `x-api-key`, compared in lower case (`client.go:131-143`). The nonce, timestamp and signature headers are then set last (`:146-150`).
- Why it was done this way: Callers can add things like a request ID or trace ID, but cannot break authentication, even by mistake; the code comment says the security headers override "any accidental user input" (`:145`). Trade-off: every method signature carries one extra parameter, usually passed as `nil`.
- Interview answer: "Every method accepts optional extra headers for things like trace IDs. The client filters out the auth headers so a caller can't override them, and sets the signature headers last."
- Related terms to learn next: HTTP headers, Allow-lists vs deny-lists, Request/trace IDs, Case-insensitive header names.

### `context.Context` on requests (also called: ctx, request context)
- In plain English: A context travels with a request and can carry a cancel signal or a deadline. If the caller gives up, or time runs out, the HTTP call can stop early.
- How this project uses it: `Do` takes a `ctx` and builds the request with `http.NewRequestWithContext(ctx, ...)` (`client.go:54-56,122`). Services differ in where ctx comes from. Most create `context.Background()` inside the method (`account/service.go:38`, `invoice/service.go:68`), so the caller cannot cancel. A few accept a `ctx` argument: `accountbalance` (`service.go:24`), `contact` (`service.go:35`) and `subaccounts` (`service.go:23`).
- Why it was done this way: The `Do` core supports cancellation everywhere; whether each service passes it through varies by package. The reason for the difference is not stated in the code. Timeouts are covered in section 03.
- Interview answer: "`Do` uses a context-aware request so a caller's cancel or deadline can stop the call. Some of our services take the caller's context; the others use a background one."
- Related terms to learn next: `context.WithTimeout`, Cancellation propagation, `http.Client.Timeout`, Request-scoped values.

### Response wrappers and raw-to-public mapping (also called: DTO, data transfer object, response envelope)
- In plain English: Tigg wraps every reply as `{ "data": ..., "error": false }`. A DTO is a small struct that holds data as it travels. The SDK reads Tigg's raw reply into one struct, then copies what it wants into a cleaner struct for callers.
- How this project uses it: Each service has private raw structs shaped like Tigg's reply, such as `accountListResponse` (`account/service.go:26-30`) and `accountResponse` (`:32-35`). It decodes into those, then builds the public generic wrapper: `ListResponse[Account]` with `Data`, `MetaData` and `Error` (`pkg/common/response.go:3-7`, mapping at `account/service.go:43-47`). For creates, only `id`, `code`, `created_at` are copied into `CreateAccountResponse` (`response.go:14-18`; `account/service.go:70-77`). Some packages skip the copy and return the decoded type directly (`invoice/service.go:68`, `pkg/invoice/model.go:270-278`). Sub-accounts use a named raw type, `createSubAccountRawResponse` (`pkg/subaccounts/model.go:75-82`).
- Why it was done this way: Callers get one predictable shape (`Data`, `MetaData`, `Error`) however Tigg lays out each endpoint. The raw type can change without changing the public one. Trade-off: more small types, and every field copy is written by hand; the packages do it in slightly different ways.
- Interview answer: "I decode Tigg's reply into a private struct that mirrors it, then map it into a public generic wrapper. Callers see the same `Data`/`MetaData`/`Error` shape for every list and item call."
- Related terms to learn next: DTO pattern, Anti-corruption layer, Generic envelopes, Pagination metadata.

### Custom JSON unmarshaler (also called: `UnmarshalJSON`, custom time parsing)
- In plain English: Go's JSON decoder only understands one time format (RFC 3339). If an API uses a different format, you write your own rule for turning that text into a time. In Go, you do this by giving your type an `UnmarshalJSON` method. A struct that embeds `time.Time` keeps all of time's normal methods.
- How this project uses it: The code comment says Tigg returns times like `2025-10-05 11:25:46.180474 +0545 +0545` (`pkg/common/json_time.go:3-8`). `JSONTime` embeds `time.Time` (`:13-15`) and its `UnmarshalJSON` (`:20-50`) handles `null` and empty text (`:22-34`), tries standard RFC 3339 first (`:37-41`), then the custom layout (`:17,44-48`). Journal voucher timestamps use it (`pkg/journal/model.go:27,29,31`).
- Why it was done this way: Without it, decoding Tigg's journal response would fail on the time fields. Trying RFC 3339 first is a safety net (the code says "for safety", `:36`). Trade-off: only the journal types use `JSONTime`; the other models keep dates as plain strings (e.g. `Account.CreatedAt string`, `account/model.go:34`).
- Interview answer: "Tigg's timestamps weren't RFC 3339, so I wrote a `JSONTime` type with its own `UnmarshalJSON` that accepts both formats. It embeds `time.Time`, so callers still use it like a normal time."
- Related terms to learn next: RFC 3339, Go time layouts, `json.Unmarshaler`, Struct embedding.

### Typed string enums and type aliases (also called: enum, named constants, `type X = Y`)
- In plain English: Go has no `enum` keyword. You make a new type on top of `string` and list the allowed values as constants. A type alias gives an existing type a second name.
- How this project uses it: `AccountType` is a string type with five constants: Bank, Cash, Customer, Supplier, Normal (`pkg/common/request.go:9-17`). There are similar types for contact type, product type, and invoice, credit note and journal statuses (`:26-30,42-47,66-70,83-86,98-102`). The account package re-exports one with an alias, `type AccountType = common.AccountType`, plus matching constants (`account/model.go:10-18`). `type TiggClient = Client` is an alias kept "for backward compatibility" (`client.go:30-31`). The enums are used in query structs, for example `Type *AccountType` (`request.go:23`).
- Why it was done this way: Callers get autocomplete and typo-safe values, and the type documents which strings Tigg accepts. Aliases let a package show shared types as its own. Trade-off: Go does not enforce the list, so any string can still be converted into the type; `invoice` checks the status itself (`invoice/service.go:55-62`).
- Interview answer: "I modelled Tigg's fixed value sets as typed strings with constants, like `AccountType`. It's the Go way of doing enums, and it keeps callers from passing arbitrary text for a type or status."
- Related terms to learn next: `iota` enums, Type definitions vs aliases, Input validation, Stringer interface.

### Data mapping between Tigg's format and ours (also called: field mapping, format conversion)
- In plain English: Two systems rarely use the same field names, date styles and codes. Mapping is the translation between them. The SDK does it in the models so callers do not have to.
- How this project uses it: The mapping is in several small places.
  - **Dates:** requests use day-month-year. The format is the Go layout `"02-01-2006"` (`pkg/client/constants.go:63`); invoice request comments say `dd-mm-yyyy` (`pkg/invoice/model.go:194-195`) and `Validate` parses with it (`:236,240`). Replies in journal types use the odd time format handled by `JSONTime` (previous concept).
  - **Names:** JSON tags map Tigg's `snake_case` names to Go fields, e.g. `account_class_id` to `AccountClassID` (`account/model.go:26`).
  - **Codes:** journal lines use `"DR"` and `"CR"` (`pkg/journal/constants.go:3-4`); the validator also accepts `"DEBIT"` and `"CREDIT"` (`journal/model.go:156-159`).
  - **Trimming and defaults:** create replies are cut down to `id`, `code`, `created_at` (`common/response.go:14-55`), and an invoice with no conversion rate gets `1` (`invoice/service.go:186-188`).
  - **Success bodies:** activate and deactivate ignore Tigg's reply and return the text `"success"` (`account/service.go:126-135`).
- Why it was done this way: Callers work with Go types and simple rules, and Tigg's quirks stay in the SDK. Trade-off: if Tigg changes a format, every model that carries it must be updated by hand.
- Interview answer: "The SDK translates between Tigg's formats and ours: dd-mm-yyyy dates, a custom time parser, snake_case JSON tags, DR/CR codes, and trimmed create responses. That way callers use plain Go types and the Tigg-specific details live in one layer."
- Related terms to learn next: Go time layouts, Data contracts, Anti-corruption layer, Schema versioning.

### ID-or-code lookups (also called: dual identifier, natural key vs surrogate key)
- In plain English: Many Tigg records have two names: a generated ID (a UUID) and a human code you choose, like `CASH-001`. Tigg lets you use either in the URL, so the SDK takes one string and puts it in the path.
- How this project uses it: Methods are named for it: `GetAccountByIDOrCode` (`account/service.go:82`), `GetContactByIDOrCode`, `GetProductByIDOrCode`, `GetInvoiceByIDOrCode` (`invoice/service.go:70`), and `...ByIDOrName` for groups (`accountgroup/service.go:74`). They check the string is not blank, then fill the path template (`account/service.go:83-86`). `GetCreditNoteByIDOrCode` takes both `id` and `code` but builds the URL from `id` only (`creditnotes/service.go:89-100`).
- Why it was done this way: The caller can use whichever identifier they hold, such as our own code, without a lookup first. Trade-off: the SDK does not check which kind it was given; Tigg decides.
- Interview answer: "Tigg accepts either the internal ID or the human code in the path, so one method handles both. It spares callers an extra lookup when they only know the code."
- Related terms to learn next: Natural vs surrogate keys, UUIDs, Path parameters, Input trimming.

### Workflow actions: approve, void, print, resync, activate (also called: action endpoints, state transitions, RPC-style endpoints)
- In plain English: Some operations do not create or edit a record; they move it to a new state or trigger an action. REST purists would call them "actions on a resource", for example `POST /invoices/{id}/approve`.
- How this project uses it: Invoices have `ApproveInvoiceByID`, `VoidInvoiceByID`, `PrintInvoiceByID` and `ReSyncInvoiceByID` (`invoice/service.go:80,103,130,153`). Credit notes (`creditnotes/service.go:115-185`) and journal vouchers (`journal/service.go:70,82,94`) have the same set (journal has no resync). Void sends a body with a reason (`VoidJournalVoucherRequest{VoidReason}`, `journal/model.go:109-111`); approve and print send none. Accounts, contacts, products and groups have activate and deactivate as `PATCH .../active` and `.../inactive` (`account/service.go:122,138`; paths `constants.go:24-25`). Approve, void and resync return `common.ErrorResponse`, a struct with only an `error` flag (`common/response.go:57-59`); print returns `ItemResponse[string]`.
- Why it was done this way: It mirrors Tigg's own endpoints: a draft invoice or voucher moves to Approved or Void (status types at `common/request.go:26-30,66-70,98-102`). The SDK adds a blank-ID check and a clear method name for each. The invoice resync purpose is not described in the code (not verified).
- Interview answer: "Beyond create and read, Tigg has action endpoints like approve, void and print that change a document's state. I wrapped each as its own method, with a reason payload for void and a blank-ID check on all of them."
- Related terms to learn next: State machine, REST vs RPC, PATCH vs POST, Soft delete.

---

## Coverage check (plan for section 02)

| Plan item | Covered in |
|---|---|
| SDK/client wrapper | SDK / client library |
| Facade | Facade pattern |
| Service interface + private implementation | Interface and private implementation |
| Dependency injection | Dependency injection |
| Constructor functions | Constructor function |
| Generics (`Do[T]`) | Generics |
| Request building (URL, query structs, struct tags) | Endpoint constants; Query structs; JSON struct tags |
| HMAC-SHA256 signing, nonce, timestamp | HMAC-SHA256 request signing; Nonce and timestamp |
| Headers and reserved-header filter | Request headers and reserved-header protection |
| Response wrappers, raw-to-public mapping | Response wrappers and raw-to-public mapping |
| Custom `JSONTime` | Custom JSON unmarshaler |
| Typed enums | Typed string enums and type aliases |
| ID-or-code lookups | ID-or-code lookups |
| Workflow actions | Workflow actions |
| Data mapping (dates, DR/CR, trimming) | Data mapping between Tigg's format and ours |
| `context.Context` | `context.Context` on requests |


---

# 03. Making it reliable

Validation, errors, timeouts, pagination, configuration, logging and tests in the Tigg Go SDK.

- **Repo:** `/home/rohankarmacharya/Linux R/R/RippleBytes/TigIntegration` (git, branch `main`, commit `4ed485b`; the working tree has uncommitted edits, so line numbers match the files as they are on disk).
- **Pointers** are `file:line` from the repo root.
- **"(inferred)"** marks a reason the code does not state.
- **Scope note:** This section teaches what the code does. Where a well-known reliability feature is not in the code (retries, rate limiting, idempotency keys, storage), the concept says so plainly. The README describes some of these, so each is labelled "documented only".
- Builds on section 02 (the `Do` function, `TiggError` was only mentioned there).

---

## Walkthrough: two ways a journal voucher call can fail

A caller creates a journal voucher. There are two places it can go wrong: before the request leaves our code, and after Tigg answers.

**A. Stopped locally (nothing is sent).**
1. The caller calls `Journals().CreateJournalVoucher(req, nil)` (`pkg/journal/service.go:44`).
2. The first line of the method is `req.Validate()` (`:46`). It checks the code, status, conversion rate, currency, date and that there is at least one item. Then it checks every line: an account, an amount above zero, and a type of DR or CR (`pkg/journal/model.go:127-165`).
3. It adds up all debits and all credits. If they differ by more than a tiny amount it returns `journal voucher is unbalanced: DR total=... CR total=...` (`model.go:166-168`). For example, debit 100 and credit 90 fails here.
4. The error goes straight back to the caller. No signing, no HTTP, no cost.

**B. Stopped by Tigg (request was sent).**
1. The request passes `Validate()` and goes through `client.Do` (`pkg/client/client.go:54`), which sends it once with a 15-second timeout (`:48,153`).
2. Tigg answers with a status of 400 or above, for example 404 or 400. `Do` sees `resp.StatusCode >= 400` (`:160`) and returns `errors.NewTiggError(resp)` (`:161`).
3. `NewTiggError` reads the JSON field `message` from the reply body and builds a `*TiggError{StatusCode, Message}` (`pkg/errors/errors.go:24-33`).
4. The service returns that error unchanged (`journal/service.go:51-53`). Its text reads `tigg api error: status=404 message=...` (`errors.go:19-21`).
5. The caller can print it, type-check it as `*errors.TiggError`, or match on its text. The tests match on text, for example `strings.Contains(err.Error(), "duplicate data")` (`pkg/account/account_test.go:156`).

Network failures (no answer, timeout) come back from `HTTPClient.Do` as plain Go errors (`client.go:153-156`). Nothing in the SDK tries again.

---

## Concepts

### Input validation (also called: request validation, guard clauses, fail fast)
- In plain English: Validation means checking data is acceptable before using it. Failing fast means you stop at the first problem, before doing expensive or risky work such as a network call.
- How this project uses it: Almost every create and update request type has a `Validate()` method that returns an error (e.g. `account/model.go:46-61`, `contact/model.go:66-112`, `invoice/model.go:223-268`, `creditnotes/model.go:186-243`, `subaccounts/model.go:55-72`). Services call it as their first step (`account/service.go:52`, `contact/service.go:102`, `products/service.go:107`). Methods that take an ID check it is not blank first, using `strings.TrimSpace` (`account/service.go:83-85`, `invoice/service.go:81-84`). Typical rules: required fields, "at least one of ID or code", mutually exclusive fields, allowed values (invoice status must be Draft or Approved, `invoice/model.go:228-230`), positive quantities and rates (`:256-261`), and dates in the right format (`:236-242`). Some rules are conditional: a refund account is only required when the refund amount is above zero (`creditnotes/model.go:211-215`), and a contact's PAN number must be at least nine digits (`contact/model.go:86-95`). List calls validate their filters too (`invoice/service.go:26-66`, `creditnotes/model.go:245-286`, `accountbalance/service.go:25-47`).
- Why it was done this way: Bad input is caught immediately with a clear message, without waiting for Tigg to reject it. The error messages name the field (`item 1: quantity must be greater than 0`). Trade-off: the SDK copies Tigg's rules, so it can only enforce what the developer knew. Rules differ in depth between packages, and errors are plain `fmt.Errorf` text rather than a typed validation error (the README mentions a `ValidationError`, documented only).
- Interview answer: "Every request type has a `Validate` method that the service calls before anything is sent. It catches missing fields, bad dates and conflicting options locally with a clear message, so we save a network round trip and get faster feedback."
- Related terms to learn next: Defence in depth, Typed validation errors, Guard clauses, Schema validation.

### Business-rule validation and floating-point tolerance (also called: domain validation, invariants, epsilon comparison)
- In plain English: Some rules are about meaning, not format. In double-entry accounting, total debits must equal total credits. When money is held as floating-point numbers, tiny rounding differences appear, so you compare "close enough" instead of exactly equal.
- How this project uses it: `CreateJournalVoucherRequest.Validate` adds up debit lines (`"DEBIT"` or `"DR"`) and credit lines (`"CREDIT"` or `"CR"`) (`journal/model.go:148-162`). It then compares them with `math.Abs(drTotal-crTotal) > eps` where `eps` is `1e-9` (`:166-168`). The error shows both totals to six decimals. The code comment says "Use a small epsilon for floating point comparison" (`:165`).
- Why it was done this way: A voucher that does not balance is a rule of the accounting domain, so it is stopped before it reaches Tigg. The tolerance avoids false failures from float rounding (for example, 0.1 + 0.2 is not exactly 0.3). Trade-off: amounts are `float64` (`Amount float64`, `journal/model.go:101`), not whole cents or a decimal type, which is why the tolerance is needed.
- Interview answer: "A journal voucher has to balance, so I check total debits equal total credits before sending it. Because amounts are floats, I compare with a tiny epsilon instead of `==`."
- Related terms to learn next: Double-entry bookkeeping, Money as integers or decimals, Domain invariants, Float rounding.

### Custom error type and HTTP status handling (also called: error struct, sentinel error, `error` interface)
- In plain English: In Go, an error is any value with an `Error() string` method. You can define your own error type to carry extra facts, such as the HTTP status code. A sentinel error is a fixed, named error value that callers can compare against.
- How this project uses it: `TiggError` has `StatusCode` and `Message` and an `Error()` method that formats `tigg api error: status=%d message=%s` (`pkg/errors/errors.go:13-21`). `NewTiggError` builds it from the HTTP response by decoding the JSON `message` field (`:24-33`); it ignores a decode failure, so a body that is not JSON gives an empty message (`:29`). `Do` uses it for every status of 400 and above (`client.go:160-162`). There is one sentinel, `ErrInvalidPayLoad`, returned if the signed payload cannot be encoded (`errors.go:10`, `client.go:107,118`). Everything else (URL parse, query encoding, network, JSON decode) is returned as the original Go error (`client.go:70-72,76-78,154-156,166-168`). Services pass errors up unchanged (`if err != nil { return nil, err }`, e.g. `account/service.go:39-41`). No code in the repo uses `errors.As` or `errors.Is`; the tests match on message text (`accountbalance_test.go:81`).
- Why it was done this way: One error type for all Tigg replies means callers have one thing to check, and the status code stays available as a number. Returning the underlying error keeps the real cause visible. Trade-off: only the `message` field is kept, not other detail in Tigg's reply, and the README describes richer fields (`Details`, `RequestID`, `RateLimitError`) that the code does not have (documented only, `README.md:280-317`).
- Interview answer: "Any status 400 or above becomes a `TiggError` with the status code and Tigg's message, and it implements `error`. Local problems like bad input come back as ordinary errors, so the caller can tell 'we never sent it' from 'Tigg refused it'."
- Related terms to learn next: `errors.As` / `errors.Is`, Error wrapping with `%w`, Sentinel errors, HTTP status classes.

### Timeouts and resource cleanup (also called: HTTP client timeout, `defer`, closing the response body)
- In plain English: A timeout is a limit on how long you wait for a reply, so one slow server cannot hang your program forever. `defer` schedules a clean-up step (like closing a file) to run when the function finishes, however it exits.
- How this project uses it: `client.New` creates the HTTP client with `Timeout: 15 * time.Second` (`client.go:48`). That limit covers the whole exchange, from connecting to reading the body. The caller's `context` can end the request sooner (`:122`, see section 02). `Do` closes the response body with `defer resp.Body.Close()` (`:157`) so the connection can be reused, and `NewTiggError` does the same (`errors.go:25`). `HTTPClient` is an exported field of `Client` (`client.go:27`), so it is a public field; no code in the repo replaces it.
- Why it was done this way: A fixed default means a caller who does nothing still gets a bounded wait (inferred). `defer` right after the error check makes sure the body is closed on every path out of the function. Trade-off: 15 seconds is the same for every endpoint, and the README's `Config.HTTPClient` option (`README.md:239-248`) is not a field of `Config` in the code (documented only).
- Interview answer: "The HTTP client has a 15-second timeout so a slow Tigg can't hang the caller, and callers can pass a context for earlier cancellation. I close the response body with `defer` so connections are released."
- Related terms to learn next: Connection pooling, `context.WithTimeout`, Deadlines vs timeouts, Resource leaks.

### Pagination (also called: paging, page and limit, offset pagination)
- In plain English: When a list is large, an API returns it in pages. You ask for a page number and a page size, and the reply says how many pages and items there are in total.
- How this project uses it: Query structs carry optional `Page` and `Limit` (e.g. `common/request.go:19-24`). The reply has `MetaData` with `page_number`, `total_pages`, `limit`, `current_page_total`, `total` (`common/metadata.go:3-9`), which `ListResponse` passes to the caller (`common/response.go:3-7`, mapped at `account/service.go:43-47`). Some services reject bad paging before sending: page and limit must be above zero (`invoice/service.go:27-32`, `creditnotes/model.go:277-283`). The demo asks for five accounts with `Limit` (`cmd/client/main.go:179-180`). A test checks the reply's limit matches what was asked (`invoice/invoice_test.go:63-64`). No code in the SDK loops through all pages; the caller decides whether to fetch more. Sub-account lists have no paging fields (`subaccounts/model.go:18-22,41-44`).
- Why it was done this way: The SDK passes Tigg's paging through as it is and leaves the loop to the caller, which keeps each call predictable (inferred). Trade-off: someone who wants "everything" has to write the page loop using `MetaData.TotalPages`.
- Interview answer: "List calls take page and limit and return Tigg's metadata with the total pages and counts. The SDK doesn't auto-fetch every page; the caller uses the metadata to walk them."
- Related terms to learn next: Offset vs cursor pagination, Page-size limits, Iterators, N+1 requests.

### Avoiding duplicates (also called: duplicate prevention, uniqueness checks, collision avoidance)
- In plain English: If the same create request is sent twice, you may end up with two records. Ways to avoid that include making sure an update is aimed at an existing record, making names unique, and treating "already exists" replies as expected.
- How this project uses it: The code has no duplicate detection of its own. What it does have is small and specific:
  - **Updates need an ID or code.** `UpdateAccountByIDOrCode` refuses a blank ID with the message "ID or code is required for update to prevent duplicate creation", and sets `req.ID = idOrCode` (`account/service.go:98-102`). Contact update does the same (`contact/service.go:122-126`). The update call is a POST (`account/service.go:108`, `contact/service.go:132`), so a missing ID could otherwise look like a create (inferred from the message).
  - **Exactly-one-of rules.** Sub-account requests must give an account ID or code, but not both (`subaccounts/model.go:55-72`), so the target is never ambiguous.
  - **Tests make unique data.** Random hex in names and codes (`account_test.go:49-51,71-72`), clock values in voucher codes (`journal/journalvoucher_test.go:95`), and a skip when Tigg says `duplicate data` (`account_test.go:156-157,403-404`).
- Why it was done this way: Tigg itself returns a "duplicate data" error for repeats (seen in the tests' skip checks), so the guard is on the server side. The SDK only prevents the one mistake it can see locally. Trade-off: calling `CreateAccount` twice sends two requests; the second one is handled by Tigg's reply, not by the SDK.
- Interview answer: "The SDK doesn't deduplicate. It blocks the one obvious mistake, an update with no ID, and it relies on Tigg to reject duplicate codes. In tests I use random names so runs don't collide."
- Related terms to learn next: Idempotency keys, Unique constraints, Upsert, Deduplication.

### Retries, rate limiting, idempotency and storage: what the code does not do (also called: resilience features, backoff, 429, persistence)
- In plain English: Production integrations often add **retries** (try again after a temporary failure, usually waiting longer each time, called backoff), **rate-limit handling** (slow down when the API replies 429 "too many requests"), **idempotency** (make a repeated request safe) and **storage** (save synced data locally). This concept is here so you can say clearly which of these your project has.
- How this project uses it: None of the four is in the code. `Do` sends each request exactly once (`client.go:153`). There is no 429 handling, no `Retry-After` or rate-limit header reading, no idempotency key, no sleeping or backoff, no locking, no database and no files (searched all `.go` files). Every call returns Tigg's result or one error straight to the caller. The README says the SDK retries (`README.md:31`), waits on 429 (`:209`) and is thread-safe (`:25`) (documented only). Because `Client` holds only fixed settings and an `http.Client`, concurrent use is plausible but not tested in the repo (inferred).
- Why it was done this way: The code does not state a reason. A simple one-shot design is easier to read and gives the caller full control over what to do on failure (inferred). Trade-off: the caller owns retry, back-off and de-duplication, and safe retrying of a create depends on Tigg rejecting duplicates.
- Interview answer: "The SDK is a thin, single-attempt client: one request, one result or error. It doesn't retry, back off, or store anything. Those policies are left to the caller, and the README describes some that aren't implemented in the code, so I'd describe the code as it is."
- Related terms to learn next: Exponential backoff with jitter, HTTP 429 and `Retry-After`, Idempotency keys, Circuit breaker.

### Configuration from environment variables (also called: env vars, `.env`, twelve-factor config, `godotenv`)
- In plain English: Settings that change between machines (keys, URLs) are kept outside the code, in environment variables. A `.env` file is a local text file of `NAME=value` lines that a small library loads into the environment. The file is kept out of git so secrets are not published.
- How this project uses it: Names are `TIGG_API_URL`, `TIGG_CLIENT_KEY`, `TIGG_SECRET_KEY`, `TIGG_NAMESPACE`, plus `TIGG_LOCATION_ID` for one invoice test (`invoice/invoice_test.go:455`). The demo calls `godotenv.Load()` (`cmd/client/main.go:22`), reads each variable, and falls back to a shorter name (`CLIENT_KEY`, `SECRET_KEY`, `NAMESPACE`, `API_URL`) (`:24-42`). It stops with `log.Fatal` if key, secret or namespace is missing (`:44-46`), and defaults the URL if it is blank (`:48-51`). Tests load `../../.env` in an `init` function (`account/account_test.go:19-21`). The library code itself reads no environment: `NewAccounting` takes the four values as arguments (`accounting.go:92-96`) and `client.Config` holds them (`client.go:34-39`). `.env` is listed in `.gitignore` (`.gitignore:28`).
- Why it was done this way: Keeping reading of the environment in the demo and tests, not in the SDK, lets other programs supply credentials from wherever they like (inferred). `godotenv` saves exporting variables by hand, as the demo comment says (`cmd/client/main.go:21`). Trade-off: each test file repeats its own env-reading helper, and the helpers do not all accept the same variable names.
- Interview answer: "Credentials and the base URL come from environment variables, loaded from a git-ignored `.env` file in the demo and tests. The SDK itself just takes them as constructor arguments, so it stays reusable."
- Related terms to learn next: Twelve-factor app, Secrets managers, Config structs, Default values.

### Logging (also called: debug output, `fmt.Printf`, `log` package, structured logging)
- In plain English: Logging writes messages about what the program is doing, so you can see what happened later. Simple logging prints text. Structured logging writes key-value records tools can search.
- How this project uses it: The SDK has no logger. One place prints directly: `CreateAccount` marks its lines `[DEBUG]` and prints the request as JSON, any error, and the response with `fmt.Printf` (`account/service.go:56-58,62,66-68`). The printed request is the struct before signing, so keys and signature are not in it. The demo program uses the standard `log` package (`log.Printf`, `log.Println`) for progress and failures, and `log.Fatal` for missing settings (`cmd/client/main.go:45,200-224`). Tests use `t.Logf` to show IDs and counts (`account_test.go:67,89,129`). The README suggests turning on `log` flags for debugging (`README.md:380-391`).
- Why it was done this way: While building the Account calls it was useful to see the exact request and reply (inferred from the `[DEBUG]` markers). Trade-off: `Printf` always writes to standard output with no levels or switch, and the printed body may contain business data.
- Interview answer: "The SDK itself is quiet apart from some debug prints on account creation. The demo and tests use Go's `log` and `t.Logf`. For production use I'd explain it as basic logging, not structured logging."
- Related terms to learn next: Log levels, Structured logging (`log/slog`), Redacting sensitive data, Correlation or request IDs.

### Functional options and default values (also called: option pattern, builder defaults, `Option func(*T)`)
- In plain English: A functional option is a small function that changes one setting on an object. A constructor takes any number of them and applies each in turn. You get sensible defaults, and callers override only what they care about.
- How this project uses it: `type Option func(*CreateJournalVoucherRequest)` (`journal/defaults.go:5`). `WithCurrencyCode` and `WithConversionRate` return options that set one field (`:8-15`). `NewJournalVoucherDefaults(opts ...Option)` starts with currency `NPR`, rate `1.0` and empty, non-nil item, field and tag lists, then applies each option (`:24-37`). A unit test checks both the defaults and overrides (`journal/defaults_test.go:5-33`), and a live test builds a request from it (`journalvoucher_test.go:96`). A simpler default lives in `CreateInvoice`: a conversion rate of zero becomes `1` (`invoice/service.go:186-188`).
- Why it was done this way: Callers get a valid starting request and need not remember the currency and rate every time. New options can be added without breaking existing calls. Trade-off: more code than a plain struct literal, and it is used only for journal vouchers.
- Interview answer: "For journal vouchers I used functional options. `NewJournalVoucherDefaults()` gives a request with NPR and a rate of 1, and `WithCurrencyCode` or `WithConversionRate` override those without changing the function signature."
- Related terms to learn next: Variadic functions, Builder pattern, Zero values, API backward compatibility.

### Live integration tests with skip-if-not-configured (also called: integration test, end-to-end test, `t.Skip`)
- In plain English: A unit test checks a small piece of code in isolation. An integration test checks that real parts work together, here our SDK against the real Tigg service. Because they need credentials, they skip themselves when those are not set, so `go test` still passes on a machine with no setup.
- How this project uses it: Nearly all tests call the real Tigg API. There are 48 top-level `Test` functions across 11 files; only `TestNewJournalVoucherDefaults_DefaultsAndOverrides` runs offline. Each package has a setup helper that reads the environment and calls `t.Skip` if values are missing (`account_test.go:23-31`, `journalvoucher_test.go:18-37`, `invoice_test.go:20-36`, `creditnotes_test.go:17-36`). Further skips handle environment conditions: namespace not registered (`account_test.go:61,153`), `Invalid signature` (`accountgroup/accountgroup_test.go:56,98,276`), `duplicate data` (`account_test.go:156,403`), and not enough existing accounts, products or contacts (`journalvoucher_test.go:88`, `invoice_test.go:424,435,442,451`). Multi-step tests chain create, get, update, approve and void (`journalvoucher_test.go:82`, `invoice_test.go:413`, `Step 1 - Create Invoice` at `:463`). No mock server, `httptest` or fake exists. I found no cleanup code or delete calls; the SDK has no delete endpoints (`HTTPDelete` at `constants.go:8` is defined but not used). The README says tests clean up (`README.md:274`) (documented only).
- Why it was done this way: Testing against the real service proves signing, headers and field names actually match what Tigg expects, which a fake would not (inferred). Skips let the same suite run safely anywhere. Trade-off: the tests need real credentials and network, they create data in Tigg, they are slower, and they can depend on what already exists there. Running them in a sandbox would send real requests, so these notes never run them.
- Interview answer: "Our tests are mostly live integration tests against Tigg. Each one skips itself if credentials aren't set, so `go test` is safe anywhere. They prove the real signing and payloads work, at the cost of needing network access and creating test data."
- Related terms to learn next: Test pyramid, Mocking with `httptest`, Flaky tests, Contract testing.

### Test helpers, builders and subtests (also called: test utilities, fixtures, random test data, `t.Run`)
- In plain English: Helpers are small functions that tests share to avoid repeating setup. Builders create valid example data. Subtests (`t.Run`) group related checks inside one test and report each separately.
- How this project uses it: `journal/testutils/builders.go` has `NewJournalVoucherItems` (a matching debit and credit pair), `NewJournalCustomFields` and `NewJournalReportingTags` (`:7,27,39`), used at `journalvoucher_test.go:104-106`. `getTiggConfig` and `setup` are the shared setup helpers (see previous concept). `randomString` makes short random hex text (`journalvoucher_test.go:272-278`), and `crypto/rand` gives random hex for account names (`account_test.go:49-51`). `accountbalance_test.go` uses `t.Run` for "Empty Identifier", "Invalid Date Format" and "Fetch By Valid Code" (`:43,56,70`), and accepts a 404 from Tigg as proof the call reached the API (`:80-84`). Failures use `t.Fatalf` (stop this test) and `t.Errorf` (report and continue) (`account_test.go:82,87`).
- Why it was done this way: Builders keep long tests readable and make the debit/credit pair correct by construction. Random names keep repeated runs from colliding (see Avoiding duplicates). Trade-off: the helper `getTiggConfig` is copied into several packages instead of shared, and a few tests accept an API error as a pass, so a green test does not always mean the full path worked.
- Interview answer: "I wrote small builders for repeated data, like a balanced debit and credit pair, and random names for each run. Related checks sit in subtests so a failure points at the exact case."
- Related terms to learn next: Table-driven tests, `t.Helper`, Test fixtures, Test data cleanup.

---

## Coverage check (plan for section 03)

| Plan item | Covered in |
|---|---|
| `Validate()` and business rules (journal balance, dates) | Input validation; Business-rule validation |
| Custom error type, HTTP status handling | Custom error type and HTTP status handling |
| Timeout and `context` | Timeouts and resource cleanup (context also in section 02) |
| Pagination params and `MetaData` | Pagination |
| Duplicate avoidance as the code does it | Avoiding duplicates |
| Env configuration with `godotenv` | Configuration from environment variables |
| Debug logging | Logging |
| Live integration tests with skip | Live integration tests |
| Test helpers and builders | Test helpers, builders and subtests |
| Functional options for defaults | Functional options and default values |
| What the code does not do (retry, rate limit, idempotency, storage) | Retries, rate limiting, idempotency and storage: what the code does not do |


---

# 04. Glossary

Every term in this guide in alphabetical order, one plain sentence each, with the section where it is explained (02 = how the integration works, 03 = making it reliable, 07 = across my projects). Rows that say "See ..." are other names for a concept defined once. Terms that appear only in the "Related terms to learn next" lists are not defined here; they are for further study.

| Term | Plain meaning | Section |
|---|---|---|
| `.env` file | A local text file of `NAME=value` lines that `godotenv` loads into the environment; it is kept out of git. | §03 |
| 429 (Too Many Requests) | The HTTP status an API sends when you call it too often; the SDK has no special handling for it (the README describes some, documented only). | §03 |
| Account | A ledger account in Tigg (for example a cash or bank account) that the SDK can list, create, update, get and activate or deactivate. | §02 |
| Account balance | The opening, debit, credit and closing amounts for an account over a date range, fetched with `GetAccountBalance`. | §02 |
| Account group | A named parent group that accounts sit under; groups can have their own parent group. | §02 |
| Activate / deactivate | Workflow actions that switch a record on or off with a PATCH to `.../active` or `.../inactive` instead of deleting it. | §02 |
| Alias (type alias) | A second name for an existing type, such as `type TiggClient = Client`. | §02 |
| API client | See "SDK / client library". | §02 |
| API key | See "Client key". | §02 |
| API wrapper | See "SDK / client library". | §02 |
| Approve | A workflow action that moves a Draft invoice, credit note or journal voucher to Approved. | §02 |
| Auth headers | The headers `X-API-Key`, `namespace`, `X-Nonce`, `X-Timestamp` and `X-Signature` that prove who is calling. | §02 |
| Backoff | Waiting longer between each retry; not done in this code (documented only as advice in the README). | §03 |
| base64 | A way of writing bytes as plain text; the signed payload is base64-encoded before it is signed. | §02 |
| Builder (test builder) | A small test helper that creates valid sample data, such as a matching debit and credit line. | §03 |
| Business-rule validation | A check about meaning rather than format, such as total debits equalling total credits. | §03 |
| Client key | The public key sent in the `X-API-Key` header to say which API client is calling. | §02 |
| Client wrapper | See "SDK / client library". | §02 |
| Compile-time interface check | The line `var _ Service = (*service)(nil)` that makes the build fail if a struct stops matching its interface. | §02 |
| Config struct | The `client.Config` struct that carries the client key, secret key, namespace and base URL into `client.New`. | §02, §03 |
| Constructor function | A `New...` function that builds and sets up a struct, because Go has no constructors. | §02 |
| Contact | A customer, supplier, lead or contact person record in Tigg. | §02 |
| Contact group | A named group that contacts belong to. | §02 |
| Context (`context.Context`) | A value passed with a request that can carry a cancel signal or deadline. | §02 |
| Conversion rate | The exchange-rate field on journal vouchers and invoices; the SDK defaults it to 1. | §02, §03 |
| Credit note | An accounting document that reduces what a customer owes; the SDK can list, create, approve, void, print and resync them. | §02 |
| Custom error type | An error value you define yourself, such as `TiggError`, so it can carry extra facts like the status code. | §03 |
| Custom JSON unmarshaler | An `UnmarshalJSON` method that tells Go how to read a value in a non-standard format, like `JSONTime`. | §02 |
| Data mapping | Translating between Tigg's formats (dates, names, codes) and ours, mostly inside the models. | §02 |
| Data transfer object (DTO) | See "Response wrapper". | §02 |
| `defer` | A Go statement that runs a clean-up step, such as closing a response body, when the function ends. | §03 |
| Dependency injection | Creating a shared object once and passing it in, as `NewAccounting` does with the HTTP client. | §02 |
| "Documented only" | This guide's label for something the README claims but the code does not show. | §03 |
| Double-entry bookkeeping | The accounting rule that every entry has debits and credits that add up to the same total. | §03 |
| DR / CR | The codes `"DR"` (debit) and `"CR"` (credit) used on journal voucher lines. | §02 |
| Draft / Approved / Void | The three statuses of an invoice, credit note or journal voucher. | §02 |
| Duplicate avoidance | Steps that stop the same record being created twice; here only a blank-ID check on updates plus Tigg's own duplicate error. | §03 |
| Endpoint constant | A named string for a Tigg path, such as `EndpointAccounts = "/accounts"`. | §02 |
| Enum (typed string) | A fixed set of allowed values made from a named string type and constants. | §02 |
| Environment variable | A setting held outside the code, such as `TIGG_SECRET_KEY`, read when the program starts. | §03 |
| Epsilon | A tiny allowed difference (`1e-9`) used when comparing floating-point totals. | §03 |
| `ErrInvalidPayLoad` | The one sentinel error, returned when the signed payload cannot be encoded. | §03 |
| `ErrorResponse` | A response type holding only the `error` flag, used for approve, void and resync calls. | §02 |
| Extra headers | The optional map of headers every service method accepts, with auth headers protected. | §02 |
| Facade | One object (`Accounting`) that gives a single door to all the services. | §02 |
| Fail fast | Stopping at the first problem, before any costly work such as a network call. | §03 |
| Functional option | A small function that changes one setting on a request, such as `WithCurrencyCode`. | §03 |
| Generics | Go's way of writing one function or type that works for many types, like `Do[T any]`. | §02 |
| go-querystring | The library that turns a struct with `url` tags into a query string. | §02 |
| `godotenv` | The small library that loads a `.env` file into environment variables. | §03 |
| Guard clause | An early check at the top of a function that returns an error before the main work. | §03 |
| HMAC-SHA256 | A signature made from a message and a secret key, which proves who sent it and that it was not changed. | §02 |
| HTTP client timeout | The 15-second limit on a whole request set in `client.New`. | §03 |
| ID-or-code lookup | A method that accepts either Tigg's generated ID or the human code in the URL path. | §02 |
| Idempotency | Making a repeated request leave the same result as a single one; the SDK has no idempotency keys. | §03, §07 |
| Idempotency key | A unique key sent with a request so the server can recognise a repeat; not used in this code. | §03, §07 |
| "(inferred)" | This guide's label for a reason the code does not state. | §02, §03 |
| Input validation | Checking request data before it is sent; each request type has a `Validate()` method. | §03 |
| Integration test | A test that uses the real Tigg service, and skips itself when credentials are missing. | §03 |
| Interface (Go) | A list of methods a type must have; any type with those methods satisfies it. | §02 |
| Invoice | A bill to a customer; the SDK can list, get, create, approve, void, print and resync invoices. | §02 |
| `ItemResponse` / `ListResponse` | The generic wrappers that give every single-record and list reply the same shape. | §02 |
| Journal voucher | A manual accounting entry made of debit and credit lines that must balance. | §02, §03 |
| JSON tag | The `json:"name"` label on a struct field that sets its name in JSON. | §02 |
| `JSONTime` | A time type that reads Tigg's non-standard timestamp format as well as RFC 3339. | §02 |
| Limit / Page | The optional query fields that ask for a page size and a page number. | §03 |
| Live test | See "Integration test". | §03 |
| Logging | Writing messages about what the program is doing; here only a few debug prints and the demo's `log` calls. | §03 |
| Marshal / unmarshal | Turning a Go value into JSON text, and JSON text back into a Go value. | §02 |
| `MetaData` | The paging block in a list reply: page number, total pages, limit, page total and total. | §03 |
| Namespace | A Tigg setting sent in the `namespace` header with every request (what it stands for is not stated in the code). | §02 |
| Nonce | A value used once per request, here the clock in nanoseconds, to stop replays. | §02 |
| NPR | The currency code for Nepalese rupees, the default on a new journal voucher. | §03 |
| `omitempty` | A tag option that leaves a field out of JSON or the query string when it is empty or nil. | §02 |
| Pagination | Returning a long list in pages, asked for with page and limit and described by `MetaData`. | §03 |
| PAN number | A tax registration number on a contact; the code checks it is numeric and at least nine digits. | §03 |
| Pointer field | A field like `*int` that can be nil, so "not set" differs from zero. | §02 |
| Private implementation | The lowercase `service` struct that does the work behind a public `Service` interface. | §02 |
| Provider pattern | Hiding an outside service behind your own small interface; used in my GRC V2 guide. | §07 |
| Query struct | A struct of optional filters whose `url` tags become the query string. | §02 |
| Rate limiting | Capping how often a caller may use an API; not handled in this client's code. | §03, §07 |
| Raw response struct | A private struct shaped like Tigg's reply, decoded first and then copied into a public type. | §02 |
| Reconciliation | Re-checking the source of truth and repairing our copy; a pattern from my other guides, not in this code. | §07 |
| Replay attack | Re-sending a captured valid request later; nonce and timestamp are meant to stop it. | §02 |
| Reserved headers | Header names callers may not set because the client sets them itself. | §02 |
| Response envelope | See "Response wrapper". | §02 |
| Response wrapper | A shared outer shape for replies (`Data`, `MetaData`, `Error`), also called a DTO or envelope. | §02 |
| Resync | A workflow action (`POST .../resync`) on invoices and credit notes; the code does not say what Tigg does with it. | §02 |
| Retry | Sending a failed request again; the SDK sends each request once. | §03, §07 |
| SDK / client library | A package that hides HTTP details behind ordinary function calls; this repo is a Go SDK for Tigg. | §02 |
| Secret key | The private key used to sign requests; it is never sent, only used to compute the signature. | §02 |
| Sentinel error | A fixed, named error value callers can compare against. | §03 |
| Service | One package's interface for a Tigg area, such as the account service. | §02 |
| Signature (`X-Signature`) | The hex HMAC-SHA256 result, sent in a header and added to the request body. | §02 |
| Skip (`t.Skip`) | A test call that stops the test and marks it skipped, used when setup or data is missing. | §03 |
| Struct tag | The backtick label after a field, such as `json:"id"`, that libraries read. | §02 |
| Sub-account | A smaller account that sits under an account. | §02 |
| Subtest (`t.Run`) | A named check inside a test that reports its own pass or fail. | §03 |
| Test helper | A shared function that does test setup, such as `getTiggConfig` or `setup`. | §03 |
| Tigg | The cloud accounting API this SDK talks to. | §02 |
| `TiggError` | The error type for any Tigg reply with status 400 or above, holding `StatusCode` and `Message`. | §03 |
| Timestamp | The request time in milliseconds, signed in the body and sent in `X-Timestamp`. | §02 |
| Twelve-factor config | The practice of keeping settings in environment variables rather than in code. | §03 |
| Type alias | See "Alias (type alias)". | §02 |
| `url` tag | A struct tag such as `url:"limit,omitempty"` read by go-querystring. | §02 |
| `Validate()` | The method on a request type that returns an error if the request is not acceptable. | §03 |
| Void | A workflow action (and status) that cancels an invoice, credit note or journal voucher, with a reason. | §02 |
| Webhook | A call from an outside service into our API; Tigg's code has none, but my other guides do. | §07 |
| Workflow action | An endpoint that moves a record to a new state, such as approve, void, print or resync. | §02 |


---

# 05. Interview cards

Nineteen questions about API integrations and SDKs, answered from my Tigg work. Say each answer out loud, then use the example if they ask "can you show me?". Pointers are `file:line` in the repo (see the header). Where the code does not do something, the card says so; do not claim more than the code shows.

---

**1. What is an SDK, and why did you build one for Tigg?**
An SDK is a package that hides the web details of an API behind normal function calls. I built a Go SDK for Tigg's accounting API so our code can call `CreateInvoice(...)` and never deal with URLs, signing or JSON. It has one shared client and one package per Tigg area: 10 areas and 54 operations.
*Example:* `pkg/client/client.go:22,54`; `pkg/accounting/accounting.go:16`.

**2. Walk me through one call from start to finish.**
Take `CreateAccount`. The caller gets the service from the facade, the service validates the request, then the shared `Do` function builds the URL, signs the body, sets headers, sends it and decodes the reply. The service then copies the fields it needs into our own response type.
*Example:* `account/service.go:51-77`; `client.go:54-171`.

**3. How does your client authenticate with Tigg?**
Every request carries the client key in `X-API-Key`, the namespace in a `namespace` header, and an HMAC-SHA256 signature made with the secret key. There is no login, token or refresh; each request is signed on its own.
*Example:* `client.go:174-178` (headers), `:105-112,181-185` (signature).

**4. Why sign requests instead of just sending the secret?**
A signature proves the caller knows the secret and that the body was not changed, without the secret ever leaving our system. I follow the steps Tigg documents: add timestamp and nonce, base64 the JSON, HMAC it, send the hex result.
*Example:* `client.go:91-120`; README steps at `README.md:186-203`.

**5. What are the nonce and timestamp for?**
They make each signed request unique, so a recorded request cannot be replayed later. The nonce is the clock in nanoseconds and the timestamp is in milliseconds. Both go in the signed body and in headers.
*Example:* `client.go:88-89,101-102,146-147`.

**6. How do you stop callers from breaking authentication?**
Every method accepts optional extra headers (for trace IDs and so on), but the client drops any that use a reserved name and sets the nonce, timestamp and signature headers last. So a caller cannot override them, even by mistake.
*Example:* `client.go:131-150`.

**7. Why is `Do` a generic function?**
The caller says what type to decode the reply into, for example `client.Do[accountResponse](...)`, and gets a correctly typed result back. One routine serves every endpoint. It is a function, not a method, because Go methods cannot have their own type parameters.
*Example:* `client.go:52-62`; `account/service.go:38`.

**8. How did you structure the SDK, and why?**
A facade (`Accounting`) gives one entry point. Each Tigg area is a package with a `Service` interface and a private implementation, and the facade injects one shared client into all of them. Callers learn one door, and internals can change without breaking them.
*Example:* `accounting.go:92-113`; `account/interface.go:6`; compile-time check at `account/service.go:13`.

**9. How do you handle errors from an external API?**
Any status of 400 or above becomes a `TiggError` carrying the status code and Tigg's message. Problems before the request (bad input) come back as ordinary errors, so the caller can tell "we never sent it" from "Tigg refused it". Network errors are returned as they are.
*Example:* `client.go:160-162`; `errors/errors.go:13-33`.

**10. How do you validate input, and why do it in the SDK?**
Each create or update request type has a `Validate()` method that the service calls first. It catches missing fields, bad date formats and conflicting options with a clear message, before any network call. For journal vouchers it also checks that total debits equal total credits.
*Example:* `account/model.go:46-61`; `journal/model.go:127-168`.

**11. The API returned timestamps in a non-standard format. What did you do?**
Tigg's journal timestamps are not RFC 3339, so Go's default JSON decoding fails on them. I wrote a `JSONTime` type with its own `UnmarshalJSON` that tries RFC 3339 first, then Tigg's layout, and handles null and empty text.
*Example:* `common/json_time.go:3-50`; used at `journal/model.go:27,29,31`.

**12. How do you map the vendor's response shape to your own types?**
Each service decodes into a private struct that mirrors Tigg's reply, then copies what it needs into a public generic wrapper (`ItemResponse`, `ListResponse`). Callers get one predictable shape, and the private struct can change without breaking them.
*Example:* `account/service.go:26-35,70-77`; `common/response.go:3-18`.

**13. How do you handle pagination?**
List calls take optional `Page` and `Limit` and return Tigg's `MetaData` (total pages, totals). Some services reject page or limit of zero or less before sending. The SDK does not loop through all pages; the caller uses the metadata to do that.
*Example:* `common/request.go:19-24`; `common/metadata.go:3-9`; `invoice/service.go:27-32`.

**14. What happens on a timeout or if Tigg is down? Do you retry?**
The HTTP client has a 15-second timeout, and a caller's context can cancel earlier. Then the error goes back to the caller. The SDK sends each request once and does not retry; the README mentions retries, but the code does not do them. In general, retries need backoff and, for creates, a way to avoid duplicates.
*Example:* `client.go:48,122,153-156`.

**15. How do you avoid creating duplicate records?**
The SDK does not deduplicate itself. It blocks one mistake, an update with a blank ID, and relies on Tigg to reject duplicate codes (my tests skip on a "duplicate data" reply). In tests I use random names so runs do not collide.
*Example:* `account/service.go:98-102`; `account_test.go:49-51,156-157`.

**16. How would you talk about rate limits in this project?**
Honestly: the client has no rate-limit handling, no 429 check and no `Retry-After` reading. The README describes some of that, but the code does not do it. The general approach is to slow down and retry after a wait when the API says 429.
*Example:* `client.go:153` (single attempt); `README.md:205-219` (documented only).

**17. How do you manage configuration and secrets?**
Keys and the base URL come from environment variables, loaded from a git-ignored `.env` file in the demo and tests. The SDK itself reads no environment: it takes the four values as constructor arguments, so any program can supply them its own way.
*Example:* `cmd/client/main.go:22-51`; `accounting.go:92-96`; `.gitignore:28`.

**18. How do you test an integration with an external API?**
Mine are mostly live integration tests that call the real Tigg service and skip themselves if credentials are missing. They prove signing and payloads really work. The trade-off is needing network and credentials and creating test data. Only one test, for journal defaults, runs offline, and there are no mocks.
*Example:* `account_test.go:23-31`; `journal/defaults_test.go:5-33`.

**19. How do you debug an integration problem?**
The error text includes the HTTP status and Tigg's message, so most failures explain themselves. `CreateAccount` also prints the request and reply as debug lines (before signing, so no keys are shown), the demo uses `log`, and tests use `t.Logf`.
*Example:* `errors/errors.go:19-21`; `account/service.go:56-58,66-68`.


---

# 06. CV stories and bullet points

Use these only for what I actually did on the Tigg SDK. Each result is something the code shows. Anything about business impact is a `[number]` placeholder: fill it in only with a real figure, or delete the clause.

---

## Stories (situation, task, action, result)

### Story 1: A typed Go SDK for the Tigg accounting API
- **Situation:** Our Go code needed to work with Tigg, a cloud accounting service, and calling its raw HTTP API from each place would have repeated signing, headers and JSON handling everywhere.
- **Task:** Build one reusable Go library so the rest of our code could call Tigg through ordinary typed methods.
- **Action:** I built one shared client with a generic `Do[T]` function (`pkg/client/client.go:54`) and one package per Tigg area, each with a `Service` interface, request and response models and an implementation. I added a facade, `Accounting`, so callers build one object and reach every service from it (`pkg/accounting/accounting.go:16,92`). I wrote a demo program that uses it (`cmd/client/main.go`).
- **Result:** The SDK covers 10 Tigg areas and 54 operations (accounts, account groups, balances, contacts, contact groups, sub-accounts, products, invoices, credit notes, journal vouchers). Callers need no HTTP knowledge. Adoption: `[number]` teams or services use it.

### Story 2: Signing every request the way Tigg requires
- **Situation:** Tigg authenticates each call with a client key plus an HMAC signature, with no login or token, so every request had to be signed correctly or it would be refused.
- **Task:** Implement signing once, inside the client, so no caller could get it wrong or leave it out.
- **Action:** In `Do` I add a timestamp and a nonce to the payload, base64-encode the JSON, compute an HMAC-SHA256 with the secret key and send the hex result in the body and the `X-Signature` header (`client.go:88-120,181-185`). I set the key and namespace headers, and I filtered caller-supplied headers against a reserved list so authentication headers cannot be overwritten (`client.go:131-150,174-178`).
- **Result:** Every one of the 54 operations is signed by the same code path, and callers can still add their own headers (such as trace IDs) safely. Result you can add once checked: `[number]` of live test runs that passed against Tigg.

### Story 3: Absorbing Tigg's data quirks and catching bad input early
- **Situation:** Tigg used day-month-year dates, non-standard timestamps, its own wrapper shapes and strict business rules such as balanced journal entries.
- **Task:** Keep those quirks inside the SDK, and reject invalid requests before they reach Tigg.
- **Action:** I wrote a `JSONTime` type with a custom `UnmarshalJSON` that reads Tigg's timestamp layout (`pkg/common/json_time.go:20-50`), defined the `dd-mm-yyyy` layout once (`pkg/client/constants.go:63`), and mapped each reply into shared generic wrappers (`pkg/common/response.go:3-12`). I added 19 `Validate()` methods on request types, including a check that total debits equal total credits within a small tolerance (`pkg/journal/model.go:127-168`).
- **Result:** Callers work with plain Go types and clear messages such as `item 1: quantity must be greater than 0`, and invalid requests fail locally with no network call. Effect on failed calls: `[number]`.

### Story 4: Testing against the real service
- **Situation:** The signing, field names and rules only count if they match what Tigg actually accepts, and I had no sandbox mock to rely on.
- **Task:** Build a test suite that proves the SDK works against the live service without breaking `go test` for people who do not have credentials.
- **Action:** I wrote 48 Go tests across 11 files. Nearly all call the real Tigg API through shared setup helpers that skip the test when credentials are missing (`pkg/account/account_test.go:23-31`). I made test data unique with random names, added builders for journal lines (`pkg/journal/testutils/builders.go:7`), and added skips for environment problems like a duplicate record or too little existing data. One test checks the journal defaults offline (`pkg/journal/defaults_test.go:5`).
- **Result:** The suite covers every area of the SDK and runs safely on any machine; with credentials it includes tests for create, read, update, approve and void flows. Pass rate: `[number]`.

---

## CV bullet points

Pick 3 to 5. Each is something the repo supports.

- Built a Go SDK for the Tigg accounting API with a facade and typed service packages: 10 areas, 54 operations (invoices, credit notes, journal vouchers, contacts, products, accounts and balances).
- Implemented HMAC-SHA256 request signing with nonce and timestamp in a single generic `Do[T]` client, with protected authentication headers and a 15-second HTTP timeout.
- Wrote 19 request validators, including a balanced debit and credit check for journal vouchers, so invalid requests fail before any network call.
- Handled Tigg's non-standard timestamps and `dd-mm-yyyy` dates with a custom JSON unmarshaler and shared response wrappers; adopted by `[number]` teams or services.
- Wrote 48 Go tests, nearly all live integration tests against the real Tigg API that skip themselves without credentials, with reusable builders and random test data.

**Do not claim** (the code does not show it): automatic retries, rate-limit handling, idempotency keys, webhooks, local storage or caching, or production traffic figures. The README mentions retries and rate limiting, but the code does not implement them.


---

# 07. Across my projects

Where the integration skills in the Tigg SDK show up in my other guides. This note is based only on the glossary files of those guides: FreightConx (`fcx-backend-notes`), SBR (`sbr-backend-notes`) and GRC V2 (`grcv2-backend-notes`). I did not re-read their full sections, so check the guide before quoting a detail in an interview.

**The big difference.** In Tigg I am the **client**: my code calls an outside API and signs what it sends. In FreightConx and GRC V2 the outside service also calls **me** (webhooks), and those projects add retries, idempotency and rate limits that the Tigg code does not have. Use Tigg for "how I build a clean, typed client", and the others for "how I make an integration survive failures".

## Skill by skill

| Skill | In Tigg (this guide) | In my other guides (from their glossaries) |
|---|---|---|
| Calling an external API safely | One client, 15-second timeout, errors carry status and message (§03) | GRC V2: "Calling external HTTP APIs safely": a timeout, respect for the vendor's limits, and a cap on how much is fetched (§06). SBR: "In-memory download" with a User-Agent and timeouts (§02) |
| Hiding an outside service behind my own interface | `Service` interfaces and the `Accounting` facade (§02) | GRC V2: "External services behind interfaces" and "Provider pattern" (§06). Same idea, different language and framework |
| Webhooks | None in the Tigg code | FreightConx: "Webhook", verified by signature and deduplicated by event id (§04, §05). GRC V2: "Raw body for webhooks" and "Stripe checkout and webhooks" (§02, §06) |
| Signatures and HMAC | I **create** the signature on outgoing requests (§02) | GRC V2: "HMAC-signed download URLs" and `timingSafeEqual` (§04). FreightConx and GRC V2 **verify** signatures on incoming webhooks. Same HMAC idea, opposite direction |
| Retries and backoff | None: each request is sent once (§03) | GRC V2: "Retry with backoff and final-failure handler" (§06). FreightConx: "Retry by state" for payouts still pending or failed (§05) |
| Idempotency and duplicates | Blank-ID check on updates; relies on Tigg for duplicates (§03) | FreightConx: "Idempotency key" and the "Dedupe ledger" of webhook event ids (§05, §04). SBR: "Idempotent re-run" and "Upsert and conflict key" (§02) |
| Rate limiting | Not handled by the client (§03) | FreightConx and GRC V2: "Rate limiting (throttling)" on my own routes (§04, §02). Tigg is the opposite case: being limited by someone else, which I have not implemented |
| Reconciliation | Not in the code | FreightConx: "Reconciliation" against Stripe (§05). SBR: "Reconciliation (tie-out)" (§04) |
| Configuration and secrets | `.env`, `godotenv`, environment variables (§03) | GRC V2: "Configuration with ConfigService" and "Secrets and keys from environment" (§02, §04). SBR: "Settings with environment overrides" (§02) |
| Validating input | `Validate()` methods on request types (§03) | GRC V2: "DTO" and "Validation pipe" (§02). SBR: "Pydantic validation model" (§02). Same job, framework-specific tools |
| Response shapes | `ItemResponse` / `ListResponse` wrappers (§02) | GRC V2: "Response envelope" (§02). SBR: "Result wrapper (ok, fail)" (§05) |
| Pagination | `Page`, `Limit`, `MetaData` passed through (§03) | GRC V2: "Pagination and sort whitelist" (§02). SBR: "Paging with range and limit" (§05) |
| Logging | A few debug prints and the demo's `log` calls (§03) | SBR: "Logging levels and named loggers" (§02). GRC V2: "Job logging conventions" (§06) |
| Testing with outside services | Live integration tests that skip without credentials; no mocks (§03) | FreightConx: integration tests that fake only Supabase and Twilio (§06). SBR: "pytest stand-in" and "Real-file test" gated by an environment variable (§02, §05). GRC V2: "Unit tests with mocked providers" (§06) |

## How to use this in an interview

- **"Tell me about an integration you built."** Start with Tigg (client side, signing, typed SDK), then say what you would watch for in production and point to FreightConx and GRC V2 for retries, idempotency and webhooks.
- **"Have you handled webhooks or retries?"** Be exact: not in the Tigg code. In FreightConx and GRC V2 I have, and the glossaries name the pieces (event-id dedupe ledger, signature check, backoff with a final-failure handler).
- **"What is the same across all of them?"** Keep secrets and settings in the environment, put outside services behind your own interface, validate input at the edge, and test the integration points.

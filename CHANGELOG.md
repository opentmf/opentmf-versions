# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.50] - 2026-12-30

Six libraries move, none of them by a major version, and each of them brings meters. **Take the
BOM, nothing else:** no schema change, no property that must be set, no OAS fragment that has to be
pasted again (in the one of `opentmf-errors` only descriptions changed). Five of the six add series
to your metrics endpoint by themselves as soon as the application has a Micrometer `MeterRegistry`;
the counter of `opentmf-errors` is off until you switch it on. Every pin with a newer release is
current, except the one named hold.

Every managed version that differs from 2.1.49; all others are the same.

| Library | From → To | What you notice |
|---|---|---|
| `openid-rbac-security` | 3.4.0 → **3.5.0** | On by default: refused requests by reason and login service, accepted tokens by login service. A reactive application without the servlet API starts again. |
| `opentmf-errors` (3 modules) | 1.0.0 → **1.1.0** | Off by default: a counter of the error answers by status and error code. |
| `opentmf-http-clients` (10 modules) | 3.0.1 → **3.1.0** | On by default, for each client: retries, failed token fetches by cause, refused tokens, the wait for a pooled connection, the expiry of certificates. |
| `opentmf-db-lock-service` | 3.1.0 → **3.2.0** | On by default, from the first lock on: hold time, wait, refusals and expiry by lock type. |
| `tmf630-toolkit` (10 modules) | 3.6.0 → **3.7.0** | On by default, from the first such list on: the time of the total-count query, and JSONB sorts without a declared column. |
| `opentmf-outbox-service` | 1.13.0 → **1.14.0** | On by default: failed attempts, the wait of a row and the send slots. A cancel or an unpark refuses in one case more. Parked rows by receiver are opt-in. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11, for the reason given under 2.1.48: "4.0.1.5"
is an older artifact with a higher number. The maintainer pins it by hand.

A dashboard, an alert or a test that takes in every meter by a prefix, `opentmf_outbox_.*` for
example, sees the new ones as well. Every label value comes from the code or from your
configuration, never from a request, a token or a stored row.
`management.metrics.enable.<meter name>: false`, Spring Boot's own property, switches any of them
off.

### Fixed

- The BOM now also manages `opentmf-http-clients-starter-rest` and
  `opentmf-http-clients-starter-reactive` with `<type>pom</type>`. `opentmf-api-clients` names them
  that way, so a consumer of the API clients kept the starter's pom at the version that library was
  built with, beside the managed jars. No jar changes, and a build that declares one of the two with
  type `pom` and no version, which used to stop, now gets a version.

### Updated

- Updated `openid-rbac-security` to **3.5.0** (from 3.4.0). No request is answered differently, and
  the meters of 3.3.0 keep their names and labels.
  - **On by default:** `opentmf.security.requests.refused`, a counter by `reason` (13 fixed values)
    and `issuer`, of every request answered `401`, `403` or, for want of signing keys, `503`; and
    `opentmf.security.tokens.accepted`, a counter by `issuer`. `issuer` is the login service's name
    in your configuration, or `other`. All series are there at 0 from the start: 18 refusal series
    with one login service, 29 with two, 40 with three.
  - An entry point set through a Spring Security `Customizer` keeps answering, but some of its
    refusals are not counted; declare it as a bean to have everything counted. See "What the
    counters cannot tell apart" in the README.
  - Fixed: a reactive application without the servlet API on its class path failed at startup with
    `NoClassDefFoundError: jakarta/servlet/Filter` (since 3.1.0).
- Updated `opentmf-errors` to **1.1.0** (from 1.0.0).
  - **Opt-in:** `opentmf.errors.metrics.enabled=true` counts the error answers of a Spring MVC
    service in `opentmf.errors.answers`, by the `status` that was sent and the `code` in the body.
    The first 80 different pairs of status and code keep their code
    (`opentmf.errors.metrics.max-codes`), later ones count as `other`. A reactive service, a filter
    or a body type of your own calls `ErrorAnswerMeter.count(status, code)`.
  - Nothing set: no bean, no meter. The new dependencies are optional and are not passed on.
  - Fixed: the OAS fragment, the Javadoc and the README described every code as `NNN.NNN-VV`. The
    last part is optional and has one to three digits. No code and no schema changed, only the
    descriptions in `opentmf-errors-oas31.yaml`: a copy in your own OAS stays valid, but a test that
    compares it with the library's file word by word fails until you paste it again.
- Updated `opentmf-http-clients` (10 modules) to **3.1.0** (from 3.0.1). The meters of 3.0.1 keep
  their names, labels and meaning.
  - **On by default, for every client the library builds:** `opentmf.client.retries` (by `call` and
    `cause`); for a client with bearer authentication `opentmf.client.token.fetch.failures` (by
    `cause`), `opentmf.client.token.refused` and, with a memory set,
    `opentmf.client.token.suppressed`; for an `apache` client the timer `opentmf.client.pool.wait`;
    for a client with a certificate store `opentmf.client.certificate.expiry`. All carry the label
    `client`.
  - The wait timer wraps an `apache` client's connection manager. The new property
    `pool-wait-metrics-enabled: false` (per client, default `true`) removes both.
  - A retry loop of your own calls `HttpClientUtil.reportRetry(failure)` before its next attempt to
    have the retry counted. `TokenFetchListener` has four more methods, all with an empty default.
  - Fixed: a token request made at the moment a failed token fetch ends got that failure again and
    never reached the token endpoint. A `TokenFetchListener` that throws no longer fails the token
    call, and a registry that refuses a meter no longer stops a client from being built.
- Updated `opentmf-db-lock-service` to **3.2.0** (from 3.1.0). No statement is added to the lock
  protocol, and there is no schema change.
  - **On by default,** by the lock's type: `opentmf.db.lock.held` (timer, by `outcome`),
    `opentmf.db.lock.held.age`, `opentmf.db.lock.wait` (timer), `opentmf.db.lock.refused` (by
    `reason`) and `opentmf.db.lock.expired` (by `cleared_by`). At most 75 series for an instance,
    none for one that takes no lock.
  - A refusal alone is normal with two instances: the second one is refused while the first works.
    The README has the alert expression for a lock that nobody gets.
- Updated `tmf630-toolkit` (10 modules) to **3.7.0** (from 3.6.0). The statements sent to the
  database are the same.
  - **On by default:** the timer `opentmf.tmf630.total.count.query`, by `entity` and `outcome`, for
    the lists whose count the toolkit runs itself (the correlated-sort executors, the JSONB filter
    executor, the child lists), and the counter `opentmf.tmf630.jsonb.undeclared.sorts`, by
    `entity`. A list read with `repository.findAll(predicate, pageable)` is not covered: Spring Data
    runs that count.
  - New: a `Tmf630ListQueryListener` bean receives the same events.
  - The toolkit's parent imports Spring Boot 4.2.1. A consumer without its own Spring Boot
    management gets Spring Framework 7.1.1 with it; a service on `spring-boot-starter-parent` or an
    imported `spring-boot-dependencies` keeps its own.
- Updated `opentmf-outbox-service` to **1.14.0** (from 1.13.0). No changeset, no column, no index;
  the ops OAS fragment is the one of 1.13.0, and pods of both versions work on one table. See
  "Upgrading to 1.14.0" in the README.
  - **On by default,** 14 series a pod, counted without a database read: `opentmf.outbox.failed` (by
    `lane` and `outcome`), `opentmf.outbox.wait` (timer, by `lane`) and
    `opentmf.outbox.send-slots.busy` / `.max`. A service with `opentmf.outbox.names` also gets
    `opentmf.outbox.name.lane.*`, eight series for each name.
  - **Behaviour:** a cancel or an unpark reads the row again under its lock. It now refuses, as
    documented, when the row was relayed, claimed or cancelled since the caller's own transaction
    had read it; since 1.1.0 it acted on the old picture of the row.
  - **Opt-in:** `opentmf.outbox.receivers` names your receivers and counts the parked rows by
    `receiver` and `cause` (`opentmf.outbox.receiver.parked`). A service that keeps a list of the
    library's loggers then adds `org.opentmf.outbox.internal.OutboxReceiverMetrics`.
  - New, in Java only: `OutboxMaintenanceService.cancelParked(id, parkedOn)` cancels a row only
    while it is parked since exactly that instant, and otherwise throws
    `OutboxRowNotParkedException`.
  - Fixed: `opentmf.outbox.priority.wait` counted unparked rows with the time they were parked; a
    row whose booking hook threw the same exception object twice was never booked.

## [2.1.49] - 2026-12-28

Five libraries move, none of them by a major version. `opentmf-outbox-service` 1.13.0 is the one
that asks something of its users: read its entry below before you take this BOM. Every pin with a
newer release is current, except the one named hold.

Every managed version that differs from 2.1.48; all others are the same.

| Library | From → To | What you notice |
|---|---|---|
| `opentmf-outbox-service` | 1.12.0 → **1.13.0** | One schema changeset (`011`) and one new property in the ops OAS fragment. On by default: a receiver that hangs or fails slowly holds one `CONCURRENT` slot per pod, and a record too large for Kafka parks at its first attempt. Priority classes and counts by name are opt-in. |
| `openid-rbac-security` | 3.3.0 → **3.4.0** | Access rules can demand scopes; opt-in. |
| `opentmf-http-clients` (10 modules) | 3.0.0 → **3.0.1** | Startup fixes. No configuration change. |
| `opentmf-api-clients` (5 modules) | 3.1.0 → **3.2.0** | Each endpoint gets only the client that matches its http-client's `client-type`. `TmfRequestContext.Builder` copies the maps it is given. |
| `opentmf-mockserver` (3 modules) | 2.1.17 → **2.1.18** | A new opt-in PATCH guard. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11, for the reason given under 2.1.48: "4.0.1.5"
is an older artifact with a higher number. The maintainer pins it by hand.

### Fixed

- The nine pom-packaged artifacts this BOM manages are now also managed with `<type>pom</type>`:
  `opentmf-errors`, `opentmf-v4-models`, `opentmf-v4-api`, `dnext-v4-models`, `opentmf-v4-utils`,
  `opentmf-http-clients`, `opentmf-api-clients`, `tmf630-toolkit` and `opentmf-mockserver-parent`.
  Maven manages a dependency by groupId, artifactId, type and classifier, and the entries without
  a type manage only a `jar`, which none of the nine publishes. A consumer that imports this BOM
  and declares one of them as a dependency of type `pom` now gets its version; until now its build
  stopped with "'dependencies.dependency.version' ... is missing". The entries without a type
  stay, so no declaration loses its version. A `<parent>` reference is unaffected: a parent's
  version never comes from a BOM.
- The README's artifact table lists `opentmf-mockserver-parent`, the one of the nine it did not
  name.

### Changed

- Building this BOM itself needs Maven 3.10.2 or later (before: 3.6.3). A project that imports the
  BOM can use any Maven version it used before: an import takes over the managed versions only,
  no plugin and no build rule. Only a project that names this BOM as its `<parent>` inherits
  the rule.

### Updated

- Updated `opentmf-outbox-service` to **1.13.0** (from 1.12.0). See "Upgrading to 1.13.0" in the
  [README](https://github.com/opentmf/opentmf-outbox-service/blob/opentmf-outbox-service-1.13.0/README.md#upgrading-to-1130).
  - **Schema:** changeset `011-outbox-priority` adds the nullable column `priority`. It waits 5 s at
    most for the table's lock; behind a longer transaction the start fails and the next start tries
    again. A deployment that runs the changelog out of band applies it first: a pod without the
    column refuses to start. Regenerate a schema snapshot.
  - **Roll at a low backlog:** as the column arrives, a pod of 1.12.0 may send a few rows twice, at
    most one per pooled connection, with the same idempotency key.
  - **Paste the ops OAS fragment again:** `OutboxRow` has the new optional, nullable property
    `priority`, and every served row carries it.
  - **On by default, the slow-receiver limit:** after three sends in a row to one receiver that each
    failed only after more than 1 s, that receiver's rows hold one `CONCURRENT` slot of the pod
    until its sends succeed again; the other receivers keep the slots.
    `opentmf.outbox.concurrent.slow-receiver.after-failures=0` switches it off.
  - **On by default, a record too large for Kafka** reaches its exhaustion outcome (parked, unless
    the publisher says otherwise) at the first attempt, with its size in `last_error`. It used to be
    retried through its whole budget.
  - **Opt-in:** priority classes with reserved shares (`OutboxAppend.withPriority`,
    `opentmf.outbox.priority.enabled`) and gauges of the waiting rows by name
    (`opentmf.outbox.names`), each with a changelog file of its own to include. While an opt-in
    index is missing the feature waits and a WARN names it; the start is not refused.
  - **Fixed:** while a transport is paused, its rows without an ordering key no longer hide the
    `CONCURRENT` rows behind them; changeset `010` no longer drops and rebuilds a valid index that
    was built before the upgrade.
  - `OutboxAppend` and `OutboxRowView` have one more record component, `priority`, and keep their
    1.12.0 constructors; only a record deconstruction pattern has to change.
  - Built with Spring Boot 4.2.1; Spring Boot 4.1 or later is still the requirement.
- Updated `openid-rbac-security` to **3.4.0** (from 3.3.0). Access rules can demand scopes as well
  as roles: `scope-claim` names the claim that carries a token's scopes, and
  `secure-endpoints[].scopes` lists what a rule requires. `roles-match` and `scopes-match`
  (`any`, the default, or `all`) say whether one entry of a list is enough. Everything is opt-in:
  no property is required, no request is answered differently, and a caller's authorities stay the
  same.
  - Fixed, only for an application whose component scan reaches `org.opentmf.security.config`
    and that sets `jwks.readiness: true`: on Spring Boot 4.2.x a pod without signing keys stayed
    Ready, and on 4.0.x the readiness probe failed instead of answering `503`.
  - Code that uses the `ResolvedIssuer` record directly: it has a ninth component, `scopeClaim`.
    The previous constructor is kept; only a record deconstruction pattern has to change.
- Updated `opentmf-mockserver` and `opentmf-mockserver-test-support` to **2.1.18** (from 2.1.17):
  - **New opt-in, the PATCH guard:** a JSON Patch or Merge Patch on a stored entry whose named
    field holds a configured value answers a configured status (`409` by default) and writes
    nothing. A JSON file named in `PATCH_GUARD_CONFIG` configures it; without one nothing changes.
  - jmustache 1.17 renders two kinds of response template that used to fail: a name with an empty
    part (such as `{{..}}`) renders as empty, and a set-delimiter tag may contain extra spaces.
  - Jackson 3.3.1, Netty 4.2.22, nimbus-jose-jwt 10.11.1 and ClassGraph 5.0.4;
    `-test-support` is on Spring Framework 7.1.1. The image takes Ubuntu's fix for CVE-2026-150246.
- Updated `opentmf-http-clients` (10 modules) to **3.0.1** (from 3.0.0):
  - **Fixed:** an application with only `opentmf-http-clients-starter-reactive` starts; in 2.5.1
    and 3.0.0 it stopped with a `FileNotFoundException`.
  - **Fixed:** with `opentmf-http-clients-starter`, an application whose clients are all `jdk` or
    `apache` starts without a `WebClient.Builder` bean. A reactive client without one is still
    refused, and the error now names the client and `spring-boot-starter-webclient`.
  - **Fixed, only without a Spring Boot BOM:** `opentmf-http-clients-starter` declares `slf4j-api`
    and `opentmf-http-clients-common` declares `jackson-databind`, so such an application no longer
    resolves an old one through this library.
  - Built with Spring Boot 4.2.1. An application that imports a Spring Boot BOM keeps the versions
    of that BOM.
- Updated `opentmf-api-clients` (5 modules) to **3.2.0** (from 3.1.0). It is built on
  http-clients 3.0.1; an application on this BOM's 2.1.48 already runs http-clients 3.0. See the
  [migration guide](https://github.com/opentmf/opentmf-api-clients/blob/opentmf-api-clients-3.2.0/MIGRATION.md#upgrading-from-310).
  - **Only the client that matches the http-client's `client-type` is registered**, for generic and
    hub clients alike. This removes a bean only for an application that supplied the other kind's
    `<client-ref>RestClient` or `<client-ref>WebClient` bean, with a token service of both kinds,
    itself.
  - **`TmfRequestContext.Builder` copies the maps it is given.** It used to write later headers and
    parameters into the first map passed, or into the source context's own. Read added entries from
    the context you built, and complete a map before you pass it.
  - **Fixed:** applications that stopped at start now start: one with `-reactive` alone, one with
    `-hub` and a single http-clients starter while the other kind's Spring client is on the
    classpath, and one with both the synchronous and the reactive clients.
  - **Fixed, only without a Spring Boot BOM:** `opentmf-api-clients-common` declares
    `jackson-databind`, so such a build no longer resolves an old one through this library.
  - `HeaderUtil.mergeFixedHeaders` returns an empty map instead of `null`. The two hub
    auto-configuration classes have private constructors, so code that instantiates or extends one
    no longer compiles.
  - Built with Spring Boot 4.2.1.

## [2.1.48] - 2026-11-24

Eight libraries move, cut together as one batch. One of them, `opentmf-http-clients` 3.0.0, is a
**MAJOR**: read its row before you take this BOM. The BOM also manages one third-party artifact for
the first time, `json-path` 3.0.0 (below). Every pin with a newer release is current, except the
one named hold.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-http-clients` (10 modules) | 2.5.1 → **3.0.0** (MAJOR) | RestTemplate support removed. A bean conditioned on `RestTemplateFactory` **by string** compiles and is then silently not created. A failed token call is a `BearerTokenException` with the identity provider's body withheld. Token calls of one key share one call. The library's meters now reach Boot's registry. Everything else is opt-in. [Upgrade notes](https://github.com/opentmf/opentmf-http-clients/blob/opentmf-http-clients-3.0.0/docs/upgrade-3.0.md). |
| `opentmf-outbox-service` | 1.11.0 → **1.12.0** | Two schema changesets (`009`, `010`). The idempotency key gains a random part and is opaque. A row appended inside a span carries its trace. A key's consecutive rows leave as one run (`key-run`, default 8; `1` is the 1.11.0 behaviour). One shutdown deadline of 15 s on the defaults. |
| `opentmf-db-lock-service` | 3.0.0 → **3.1.0** | New `renewLock`. **Needs `UPDATE` on `DB_LOCK`**, or a crashed holder's lock is never reclaimed. |
| `tmf630-toolkit` (+ 9 modules) | 3.5.2 → **3.6.0** | JSONB: a URL filter on a `Map` / `JsonNode` field answers instead of `400`; a table name that is not one table reference is refused at startup; many `500`s are now rows or `400`s. JPA case-insensitive filters no longer depend on the JVM locale. Everything else is opt-in. |
| `opentmf-mockserver` (+ `-test-support`) | 2.1.16 → **2.1.17** | Mustache response templates are served; every other template is refused at load with `400` (it used to hang). `netty-tcnative` no longer reaches consumers. `-test-support` needs Spring Framework 7. |
| `camunda7-incident-logger` | 2.0.1 → **2.1.0** | An incident without an execution id is no longer logged. Built on CibSeven 3.0.0. |
| `camunda7-test-framework` | 2.1.0 → **2.2.0** | **Consumers must be on a CibSeven 3.0.0 client.** `queueDepth` no longer counts locked tasks; the simulated engine outage answers JSON. |
| `opentmf-cadenzaflow` | 1.5.0 → **1.6.0** | The jar on Central catches up with the deployed line (1.5.1–1.5.4 and 1.6.0). Token sign-in for the webapps; PKCE; the engine starts under a Turkish locale; more values masked in the log. A deployable service: run its images. The engine's 1.6.0 images are published by its own release run, after this BOM; a deployment waits for them. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11. "4.0.1.5" is not newer content: it is the
April 2025 artifact, from before the 673 model was renumbered to the specification's 4.0.0
(2026-03-26), and taking it would be a downgrade. The maintainer pins it by hand, outside the
673-v4 release train. This hold is standing.

### Added
- **The BOM manages `com.jayway.jsonpath:json-path` 3.0.0** (new property `json-path.version`).
  `tmf630-toolkit` is built and tested on it, the first json-path release with native Jackson 3
  support. Spring Boot 4.0.x and 4.1.x manage 2.10.0; Spring Boot 4.2.0 manages 3.0.0 itself. The
  entry reaches your jar only where it is the first json-path management Maven sees: under
  `spring-boot-starter-parent` set `<json-path.version>3.0.0</json-path.version>` yourself, and
  import this BOM **before** an imported `spring-boot-dependencies`. On Spring Boot 4.2.x neither
  is needed. The README's "json-path 3" section has the table. The entry goes when no consumer is
  on a Spring Boot line below 4.2 any more.

### Updated
- Updated `opentmf-http-clients` to **3.0.0** (from 2.5.1), a **MAJOR**. Spring Framework 7.1
  marks `RestTemplate` for removal; 3.0.0 removes the library's RestTemplate support, and its
  synchronous clients use `RestClient`. Read the
  [upgrade notes](https://github.com/opentmf/opentmf-http-clients/blob/opentmf-http-clients-3.0.0/docs/upgrade-3.0.md)
  first.
  - **The change no compiler reports:** `RestTemplateFactory` is gone, so a bean conditioned on it
    by **string** (`@ConditionalOnBean(type = "…RestTemplateFactory")`, `@ConditionalOnClass(name
    = …)`) or through a marker type of your own compiles and is then **silently not created**.
    Condition it on `RestClientFactory` (`org.opentmf.client.rest.service.api`).
  - **Gone at start:** the `{clientId}RestTemplate` bean (use `{clientId}RestClient`);
    `JdkRestTemplateFactory` / `ApacheRestTemplateFactory` are renamed `JdkRestClientFactory` /
    `ApacheRestClientFactory` (bean and logger names follow).
  - **Removed API**, each replacement in the upgrade notes: `RestTemplateFactory`,
    `OpenTmfResponseErrorHandler`, `HttpClientRegistry.ManagedSyncClient` / `getOrCreate` /
    `replace`, `RestClientRegistrar.createRestTemplate` and every method taking a `RestTemplate`,
    `RestLogbookSupport.addInterceptor(RestTemplate)`, `TokenUtil.REST_TEMPLATE`.
  - **Unchanged:** every configuration key and value; the `{clientId}RestClient`, `TokenService`,
    `WebClient` and `ClientProperties` beans; the exceptions; interceptors and their order,
    resilience, Logbook, observation, mTLS; the reactive side.
  - **Behaviour changes:** a token endpoint's error status throws `BearerTokenException` (still an
    `OpenTmfClientResponseException`; `getResponseBody()` is `null`, and a token endpoint's `404`
    is no longer an `OpenTmfClientNotFoundException`); concurrent callers of one token key share
    one token call, so `opentmf.client.token.fetch` counts once per burst; a token fetch's
    observation carries `uri=token-fetch` (was `uri=none`); a `401` with
    `WWW-Authenticate: Bearer error="invalid_token"` drops that token from the cache. A client with
    `bearer-auth` but no absolute `http(s)` `token-url` is refused at start. Token URLs are shown
    without their user part, query and fragment.
  - **Fixed:** the library's meters (`opentmf.client.token.fetch`, `opentmf.client.pool.*`, the
    clients' resilience4j meters) were never registered where the `MeterRegistry` comes from
    Boot's metrics auto-configuration; they now appear on the scrape. On `apache` with Logbook at
    `TRACE`, a body cut by `response-timeout` no longer comes back as an empty `200`.
  - **New opt-ins**, each unset or at its old value by default: `exchange-timeout`;
    `bearer-auth.request-timeout` / `response-timeout` / `num-retries`;
    `bearer-auth.failure-memory`; `bearer-auth.refusal-memory`; `bearer-auth.log-response-body`;
    `peer-text-in-message` and `peer-text-cap-length`.
  - In this BOM, `opentmf-api-clients` 3.1.0, `camunda7-bpmn-sync-service` 2.1.1 and
    `dnext-catalog-sync-service` 2.0.4 depend on http-clients and get 3.0.0 through it. Their
    main code uses none of the removed API.
- Updated `opentmf-outbox-service` to **1.12.0** (from 1.11.0):
  - **Schema:** changeset `009-outbox-key-token` adds the nullable column `key_token`, and
    `010-outbox-aggregate-lookup` builds the index `ix_outbox_aggregate` `CONCURRENTLY` (about 10 s
    at 5,000,000 rows, appends and the relay not stopped). Where the library's changelog is
    included, nothing to do; a deployment that runs it out of band applies both first (the
    outbox README, "Upgrading").
  - **The idempotency key** is `<service>:outbox:<id>:<key_token>`, so a restored database no
    longer makes new events look like duplicates. The key is opaque: a consumer that parses it
    must stop. `OutboxHeaders.idempotencyKey(serviceName, id)` is deprecated.
  - **A row appended inside a span stores its trace context** (`traceparent`, `tracestate`); the
    relay sends the event in that trace. A test comparing stored headers exactly sees them now;
    `opentmf.outbox.stamp-trace-context=false` restores the old storage.
  - **A key's consecutive rows leave as one run** (`opentmf.outbox.concurrent.key-run`, default
    `8`; `1` is the 1.11.0 behaviour). A cancel of a row inside a claimed run is refused with `409`.
  - **One shutdown deadline:** `shutdown-grace` plus the new `shutdown-join`, 15 s on the
    defaults, with every library thread ended; the relay stops before the DataSource closes. The
    relay starts at context start, not in `@PostConstruct`.
  - New opt-ins: `GET /ops/outbox/{id}/payload`, `opentmf.outbox.ops.sensitive-in-views`, an
    `OutboxFailureText` bean. New meters: `opentmf.outbox.pruned`, `opentmf.outbox.relay.running`,
    the timer `opentmf.outbox.relay`.
  - The plain HTTP client ends within the send bound, the connect included, and follows no
    redirect; Apache HttpClient 5 and Jetty client are new optional dependencies. Explicit HTTP
    timeouts that cannot end before the bound are refused at boot.
  - Spring Boot 4.2.0 for the build; the requirement stays Spring Boot 4.1+.
- Updated `opentmf-db-lock-service` to **3.1.0** (from 3.0.0):
  - **`DbLockService.renewLock(AcquiredLock)`**, a heartbeat for long-held locks: it restarts the
    hold-timeout by the database's clock, only the acquiring instance can renew, and a renewal
    after the lease ran out throws the new `DbLockLostException`. A `default` method, so a class
    implementing the interface against 3.0.x still links.
  - **New database right: `UPDATE` on `DB_LOCK`** (3.0.x needed `SELECT`, `INSERT`, `DELETE`).
    Without it a crashed holder's lock is never reclaimed, and `acquireLock` of that type ends in
    `DbLockTimeoutException` until the row is deleted by hand. No schema change.
  - Spring Boot 4.2.0; Testcontainers 2.0.5 (test scope).
- Updated `tmf630-toolkit` to **3.6.0** (from 3.5.2). The defaults are the 3.5.2 behaviour except:
  - **JSONB:** a URL filter on a field of an open JSON type (`Map`, `JsonNode`) answers (it was a
    `400`; also on Mongo); startup refuses a table name that is not one table reference (each
    refused form named in the toolkit's CHANGELOG).
  - **Fixed, JSONB:** `filter=` with an equality uses `@?`, so a `GIN (payload jsonb_path_ops)`
    index serves it; array correlation without split collections; enum fields bound by their wire
    value; null tests, `in` / `nin`, operators inside arrays; `contains` / `startswith` /
    `endswith` match literally; forms PostgreSQL cannot parse are `400`, not `500`.
  - **Fixed, JPA:** case-insensitive operators no longer miss values with a capital `I` under a
    Turkish or Azerbaijani default locale.
  - **New opt-ins:** `@Tmf630JsonbColumn` (a payload field copied into a real column, used by the
    URL operators and the sort), `opentmf.tmf630.jsonb.equality=containment`,
    `jsonb.cast-mode=lenient` (PostgreSQL 16+), `jsonb.apply-regex-max-length`,
    `jsonb.querydsl-acceptance`.
  - Spring Boot 4.2.0 (Spring Framework 7.1.0) is the BOM the toolkit's parent imports. A
    consumer that manages Spring Boot itself keeps its own Spring versions; one without its own
    Spring Boot management now gets Spring 7.1.0.
- Updated `opentmf-mockserver` (with `opentmf-mockserver-parent` and
  `opentmf-mockserver-test-support`) to **2.1.17** (from 2.1.16):
  - **Added:** Mustache response templates (`"templateType": "MUSTACHE"`) echo a request's body
    field, path, parameters or headers. `{{value}}` escapes for HTML, not JSON.
  - **Fixed:** every other template (Velocity, JavaScript, any forward template) is refused at
    load with `400`; up to 2.1.16 it was accepted and every call it matched hung. The port-shadow
    WARN names what answered.
  - **Changed:** `netty-tcnative-boringssl-static` is optional, so a consumer's runtime classpath
    no longer gets its native jars; an embedded mock server uses the JDK TLS provider. A consumer
    that relied on getting it from here declares it itself.
  - **Changed:** `-test-support` is built against Spring Framework 7.1.0 and no longer declares
    `spring-boot-test` or `spring-boot`. A consumer on Spring Boot 3 keeps 2.1.16.
  - ClassGraph 5.0.2 (the server ships its split jars), Netty 4.2.21.Final, netty-tcnative
    2.0.86.Final, Bouncy Castle 1.87, Jackson 3.3.0, Testcontainers 2.0.5 (test scope). Held by
    name in the mock server's own release: ClassGraph 6.x (needs Java 25).
- Updated `camunda7-incident-logger` to **2.1.0** (from 2.0.1): an incident without an execution
  id (for example during a process instance migration) is no longer logged and goes straight to
  the default handler. Built on CibSeven 3.0.0; the jar is binary compatible with 2.2.0 and 3.0.0
  engines. Spring Boot 4.2.0.
- Updated `camunda7-test-framework` to **2.2.0** (from 2.1.0):
  - **Consumers must be on a CibSeven 3.0.0 client.** A service on a 2.2.0 client gets both lines
    on its test classpath and fails with duplicate classes or `NoSuchMethodError`; it overrides
    `camunda7-test-framework.version` to 2.1.0 until it moves. It brings
    `camunda7-incident-logger` 2.1.0.
  - **Added:** `@CamundaIT`, the supported way to declare an integration test on `BaseBpmIT`.
  - **Changed:** `ExternalTaskProbe.queueDepth(topic)` no longer counts locked tasks (the old total
    is `taskCount(topic)`); `EngineOutageFilter` answers its `503` with a JSON body;
    `camundaProcessId` comes from a JVM-wide counter; builds on Java 17 through 25.
  - **Fixed:** `EngineOutage.close()` ends only its own outage; `assertNoIncidentRaised` names the
    incidents it saw.
  - Spring Boot 4.2.0, GraalVM polyglot/JS 25.6.5.1, ArchUnit 1.5.1.
- Updated `opentmf-cadenzaflow` to **1.6.0** (from 1.5.0). 1.5.2–1.5.4 were released as images
  only; 1.6.0 is the first jar on Central since 1.5.1 and carries them all. The engine's 1.6.0 images are published by its own release run, after this BOM; a deployment waits for them.
  - **1.5.1, shared browser callback and token sign-in for the webapps** (opt-in, empty defaults
    change nothing): `cadenzaflow.sso.shared-callback-url`, `cadenzaflow.sso.shared-callback-sign-in`
    (default `false`; `true` only where the provider has no platform types, e.g. Keycloak),
    `cadenzaflow.sso.login-page-url` with the new `POST /cadenzaflow/v1/app/login-with-token`
    (204 / 401 / 403), `cadenzaflow.sso.bearer-session-max` (default `PT8H`),
    `cadenzaflow.sso.bearer-login.user-token-only` (default `true`) and
    `cadenzaflow.sso.bearer-login.user-claim`. A malformed value fails the boot.
  - **1.5.1, PKCE (S256) on every webapp sign-in**, with nothing to configure.
  - **1.5.1, fixed:** a signed-in user unknown to the identity provider gets `401`, not a `500`
    NPE (`keycloak` and `entra` providers); Cockpit no longer labels the user "null null"; a user
    without the Cockpit/Admin/Tasklist grant gets a plain no-access page.
  - **1.5.2–1.5.4, fixed:** the token sign-in checks `X-ID-Token` with its own audiences (the API
    audiences of its issuer plus the webapp registration's `client-id`; new
    `cadenzaflow.sso.id-token-audiences` narrows it), so Entra ID and Keycloak console sign-ins
    are accepted; single-issuer mode with the shared sign-in starts (1.5.3 crash-looped and is
    withdrawn); `server.max-http-request-header-size` is `32KB`, so a token login behind an AWS
    ALB with OIDC is no longer refused with `400`.
  - **1.6.0, added:** the incident list's `rootCauseOnly=true` (one row per chain) and
    `rootProcessDefinitionKeyIn`; the retry markers `withoutTenant` and `rootLevelOnly`.
  - **1.6.0, fixed:** the engine starts on an existing schema under a Turkish default locale; a
    report group without a tenant or caller, posted back verbatim, retries that group only; the
    log masks a user and password inside an address, an IBAN in groups of four, card and phone
    shapes it missed, and values followed by an underscore.
  - **1.6.0, changed:** Spring Boot 4.2.0 (the image keeps absolute redirects and the observations'
    long-task timers); GraalJS 25.6.5.1 for JavaScript script tasks and listeners; tmf630-toolkit 3.6.0
    (the engine uses only its paging and sort parsing, unchanged); AWS SDK 2.59.8, aws-msk-iam-auth
    2.4.0 and aws-advanced-jdbc-wrapper 4.7.0 in the `-aws` flavour only.

### Documentation
- `OPENTMF-LIBRARIES.md` updated for every library above, from its release tag; `README.md`
  regenerated, with a new "json-path 3" section.

### Build (contributors)
- maven-deploy-plugin 3.2.0 (from 3.1.4).
- `.gitignore` ignores `graphify-out/`, a local knowledge graph.

## [2.1.47] - 2026-11-04

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-mockserver` (+ `-test-support`) | 2.1.15 → **2.1.16** | None on the wire. `MockServerSupport.start()` detects a port shadowed by another loopback listener and rebinds; after three attempts it fails naming `MOCKSERVER-SUPPORT-PORT-SHADOW-1`. |
| `tmf630-toolkit` | 3.5.1 → **3.5.2** | None. A startup warning is gone; behaviour is unchanged. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-mockserver` (with `opentmf-mockserver-parent` and
  `opentmf-mockserver-test-support`) to **2.1.16** (from 2.1.15):
  - **Test support: `MockServerSupport.start()` detects a shadowed port.** On macOS another process
    listening on `127.0.0.1` can share the port of MockServer's wildcard bind, so requests to
    `baseUrl()` reached that process and got its 404. After binding, the support checks its own
    `baseUrl()` with `PUT /mockserver/status`; a port that does not answer as this server is
    released and a new one bound, up to three attempts, after which the start fails with an
    `IllegalStateException` naming `MOCKSERVER-SUPPORT-PORT-SHADOW-1` and the ports tried.
  - Netty 4.2.20.Final, Guava 33.8.0-jre, json-schema-validator 3.0.9. Spring Boot 3.5 / Spring
    Framework 6.2, Testcontainers 1.21 and ClassGraph 4.8.199 stay where they are (held by name
    in the mock server's own release).
- Updated `tmf630-toolkit` to **3.5.2** (from 3.5.1):
  - **No more `BeanPostProcessorChecker` warning at startup.** The resolver-ordering
    `BeanPostProcessor` of `Tmf630AttributeFilteringAutoConfiguration`
    (`tmf630ResolverOrderingPostProcessor`) is now declared by a `static` `@Bean` method, so
    applications no longer log that a bean "is not eligible for getting processed by all
    BeanPostProcessors". Code that called the method on an instance must call it on the class.
  - Built on Spring Boot 4.1.2.

### Documentation
- `OPENTMF-LIBRARIES.md`: the tmf630-toolkit entry gains 3.5.2, the mockserver test-support
  entry gains 2.1.16, and the file is verified against this BOM.

## [2.1.46] - 2026-11-03

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-outbox-service` | 1.10.0 → **1.11.0** | None on the wire and no schema change. A pod whose Kafka sends keep failing as out of reach now leaves Kafka rows to the other pods (on by default, `opentmf.outbox.claim-pause.after-failures: 0` switches it off). The `/ops/outbox` OAS fragment declares the list filters, so a consumer that pastes it re-pastes it. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-outbox-service` to **1.11.0** (from 1.10.0):
  - **Fix: a pod whose every send fails no longer takes rows from the healthy pods**
    (OUTBOX-FAILING-RELAY-CLAIMS-1). Before, a pod that could not reach its transport kept
    claiming, and each row it took paid a failed attempt and a backoff while a healthy pod could
    have sent it at once; with the defaults it could park rows for about half an hour.
  - **The claim pause, per transport** (`opentmf.outbox.claim-pause.*`). After `after-failures`
    (default 5) failures in a row over one named transport, with no success between them, a pod
    leaves that transport's rows to the other pods. It sends one probe row now and then (backoff
    up to `max`, default 1 min), and one successful send ends the pause. The library's Kafka
    publisher names the transport `kafka`; its HTTP publisher names none, so a dead HTTP receiver
    pauses nothing. `OutboxPublisher` gains two default methods, `transport(event)` and
    `transportDown(event, failure)`, so a custom publisher can take part.
  - New gauge `opentmf.outbox.claims.paused{transport}` (1 while paused), and a WARN line at each
    pause and resume.
  - The OAS fragment declares the equality list filters (`aggregateType`, `aggregateId`,
    `eventType`, `destination`, `clientProfile`, `reference`) on the three list operations
    (`info.version` 1.11.0). No behaviour change, but a drift test is red until the consumer
    re-pastes it.

### Documentation
- `OPENTMF-LIBRARIES.md`: the outbox entry gains 1.11.0, and the file is verified against this
  BOM.

## [2.1.45] - 2026-11-03

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-outbox-service` | 1.9.1 → **1.10.0** | None on the wire, in configuration or in the schema. The `/ops/outbox` OAS fragment now declares its security, so a consumer that pastes it re-pastes it. |
| `opentmf-mockserver` (+ `-test-support`) | 2.1.14 → **2.1.15** | None on the wire. The served `/mockserver/openapi` now declares its security; no operation, parameter or schema changes. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-outbox-service` to **1.10.0** (from 1.9.1). Nothing changes in the API,
  configuration or schema:
  - **The OAS fragment declares its security.** Each of the eight `/ops/outbox` operations
    carries `security: [{ bearerAuth: [] }]`, and the fragment adds the HTTP bearer (JWT) scheme
    `components.securitySchemes.bearerAuth`, marked `x-opentmf-refinable: true` (a consumer with
    another scheme keeps its own definition under that name). A consumer's drift test is red
    until it re-pastes the fragment (`info.version` 1.10.0).
  - **Fix: a `CONCURRENT` claim no longer skips a block of keys for a whole cursor cycle.** With
    two or more pods, a pass that came back short because another pod held its heads locked
    wrapped its cursor to the first keys, so every due key above it waited a full cycle. A
    short pass now checks the head keys it walked and does not wrap while due heads remain.
- Updated `opentmf-mockserver` (with `opentmf-mockserver-parent` and
  `opentmf-mockserver-test-support`) to **2.1.15** (from 2.1.14):
  - The served OpenAPI declares `security: [bearer]` at the document level and `security: []`
    on the four anonymous OIDC discovery/token endpoints; `redocly lint` is clean of
    `security-defined` errors.
  - netty-tcnative 2.0.85.Final. Spring Boot 3.5 / Spring Framework 6.2 and ClassGraph 4.8.199
    stay where they are (held by name in the mock server's own release).

### Build
- `maven-enforcer-plugin` 3.6.3 → 3.7.0 (this BOM's own build; not managed for consumers).

### Documentation
- `OPENTMF-LIBRARIES.md`: the outbox entry gains 1.10.0, the mockserver entry gains 2.1.15,
  and the file is verified against this BOM.

## [2.1.44] - 2026-10-26

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-outbox-service` | 1.9.0 → **1.9.1** | None. Dependencies and the build only; a drop-in upgrade. |
| `opentmf-mockserver` (+ `-test-support`) | 2.1.13 → **2.1.14** | Opt-in only. Generated ids keep the bare TSID unless `ID_FORMATS` / `ID_FORMAT_DEFAULT` are set; a `TSID_NODE` that is not an integer below the node count now answers 500 on id generation (before: silently wrapped or random). `MockServerSupport.start()` no longer races for its port. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-outbox-service` to **1.9.1** (from 1.9.0; train 7). Nothing a consumer can
  see in the API, configuration or schema changes:
  - `spring-boot-starter-parent` 4.1.1 → 4.1.2, the Boot line its consumers run (their own
    parent wins at runtime).
  - Build only: the gate is now `-Pmutation,sonar,invariants clean verify`, and a release
    refuses to build without `invariants`. Tests that read the host clock run on simulated
    time.
- Updated `opentmf-mockserver` (with `opentmf-mockserver-parent` and
  `opentmf-mockserver-test-support`) to **2.1.14** (from 2.1.13; train 7):
  - **Configurable generated-id format.** `ID_FORMATS` (comma-separated
    `<domain>=<template>`, e.g. `document=urn:example:document-id:{tsidNumber}`) and
    `ID_FORMAT_DEFAULT` set the shape of an id the server generates; a template carries one
    placeholder (`{tsid}`, `{tsidNumber}` or `{uuid}`). Unset, ids stay the bare 13-character
    TSID, and a client-supplied `id` is always kept. A malformed setting answers 500 on every
    request that would generate an id, naming the bad entry.
  - **`TSID_NODE` is validated.** A node that is not an integer below `TSID_NODE_COUNT`
    (default 1024) makes id generation answer 500 instead of being wrapped or replaced by a
    random node.
  - **Test support:** `MockServerSupport.start()` binds port 0 and reads back the bound port,
    so parallel builds no longer fail with `BindException: Address already in use`;
    `port()` and `baseUrl()` are unchanged.
  - Jackson 3.2.4, commons-codec 1.23.0, ClassGraph 4.8.199. Spring Framework 6.2 / Spring
    Boot 3.5 and Testcontainers 1.21 stay at their major (held by Gökhan).

### Documentation
- `OPENTMF-LIBRARIES.md`: the outbox entry gains 1.9.1, the mockserver and test-support
  entries gain 2.1.14, and the file is verified against this BOM.

## [2.1.43] - 2026-10-21

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-cadenzaflow` | 1.4.3 → **1.5.0** | **Standalone profile only (the image's own defaults):** `GET` on `/engine-rest/user`, `/group`, `/identity` and `/tenant`, and every method on `/engine-rest/authorization`, answer `403` to a non-`admin` token (before: any `reader` could list every user, any `writer` could edit authorizations). **Every profile:** changing or deleting an authorization of the administrator group answers `403`. A deployment that activates a profile keeps its own ACL. It is a deployable service, so a deployment moves when it takes the 1.5.0 image. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-cadenzaflow` to **1.5.0** (from 1.4.3; decision #583):
  - **The standalone ACL closes the identity and authorization endpoints** (pentest finding V02,
    config half). Eleven `admin`-only rules sit above the `/engine-rest/**` wildcards: `GET` on
    `/user`, `/group`, `/identity` and `/tenant`, and all four methods on `/authorization`. The
    `/engine-rest/external-task/**` whitelist entry is unchanged.
  - **A third identity provider, `plugin.identity.provider: token`** (an option; the default
    stays `keycloak`). The engine's one user is the signed-in principal and its groups are the
    token's authorities (an `authority-prefix` strips converter prefixes). No directory and no
    `User.Read.All` / Admin-API credentials are needed, and users cannot be enumerated. The
    configured `administrator-group-name` is still granted ALL at boot. Trade-offs are in the
    cadenzaflow README §8.3.
  - **The administrator group can no longer lock itself out** (pentest finding V01). Changing
    the group, resource, resource id or permissions of an existing authorization of an admin
    group, or deleting one, is refused with `AuthorizationException` (`403` over REST), through
    the webapp `/api`, `/engine-rest` and the Java API alike. New grants for the admin group
    and every other group's or user's grants are unaffected.
  - **Two replicas booting together can no longer deadlock between the schema lock and the
    index build.** The `act_idx_job_priority` build serializes on its own advisory key, and a
    failed schema-lock acquisition now fails the boot with the real cause (before, Postgres
    killed one boot with "deadlock detected" and it died later as a misleading ENGINE-03018).
  - AWS SDK BOM 2.56.0 → 2.57.1 (`-aws` flavour), Jackson 2.21.7 → 2.21.8 and 3.1.7 → 3.1.8.

  **Upgrade note:** on the standalone profile, a non-`admin` token that read users, groups,
  tenants or identity, or edited authorizations, now gets `403`. A deployment that activates a
  profile owns its ACL and should add the same eleven rules to close V02. A script that edited
  or deleted the administrator group's own authorizations now gets `403`.

### Documentation
- `OPENTMF-LIBRARIES.md`: the cadenzaflow entry gains 1.5.0 and its upgrade note, and the file
  is verified against this BOM.

## [2.1.42] - 2026-10-17

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-http-clients` | 2.5.0 → **2.5.1** | None on a good token answer. A success answer from the token endpoint without a usable token now fails the mint with `BearerTokenResponseException` (before: a bare `NullPointerException`, a parser error quoting the body, an empty reactive token, or a blank token used as one). |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-http-clients` (every module) to **2.5.1** (from 2.5.0; decision #291):
  - **A token answer without a usable token fails by name.** On both token paths
    (`SyncTokenClientImpl`, `BearerTokenClientImpl`) a success answer that has no token now throws
    `BearerTokenResponseException`, naming the token endpoint, the HTTP status and the token field
    (`bearer-auth.token-field`, default `access_token`), never the body. It is not retried and
    nothing is cached. Before, a missing field threw a bare `NullPointerException`, an empty body
    did the same on the sync path and made the reactive `getToken()` complete empty, a non-JSON
    body surfaced as a parser error quoting the body, and a `null` or blank token was handed back
    as a token (since 2.0.0).
  - Added `BearerTokenResponseException` (`org.opentmf.client.bearer.exception`, an
    `OpenTmfClientResponseException` with `tokenUrl`, `tokenField` and a `reason`: `EMPTY_BODY`,
    `NOT_A_JSON_OBJECT`, `FIELD_MISSING`, `FIELD_NOT_A_STRING`, `FIELD_BLANK`) and
    `BearerTokenUtil.readTokenResponse`, the shared check for code that mints tokens by hand.

  **Upgrade note:** the exception's status is the **success** status the token endpoint sent, so
  a handler that maps `OpenTmfClientResponseException` by status sees a 2xx; map this one on its
  type.

### Documentation
- `OPENTMF-LIBRARIES.md`: the http-clients entry gains 2.5.1, and the file is verified against
  this BOM.

## [2.1.41] - 2026-10-17

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-http-clients` | 2.4.0 → **2.5.0** | **On the token call only.** A bearer-token request no longer carries the client's `fixed-headers` (e.g. a backend `x-api-key` stops reaching the identity provider); it carries its protocol headers plus the new `bearer-auth.headers`. API calls are unchanged, except that a reactive client no longer picks up headers or a base URL from clients built before it. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-http-clients` (every module) to **2.5.0** (from 2.4.0; decision #286):
  - **A client's `fixed-headers` no longer reach its token endpoint**, on every client type and
    for the dynamic clients of `HttpClientRegistry` (since 2.0.0 an API key meant for the backend
    was also sent to the identity provider). The token call carries only `Content-Type`, Basic
    `Authorization` when client-id and client-secret are set, `Accept` on `netty`, and the new
    `bearer-auth.headers`. The sync token call still shares the pool, the
    `OutboundInterceptorContribution`s, resilience and Logbook.
  - **Added `bearer-auth.headers`** (name → value): headers on the token call only. They never
    reach API calls and cannot replace the token call's `Content-Type` or its Basic
    `Authorization`.
  - **Reactive clients no longer leak into each other.** Each library-built `WebClient` now comes
    from its own clone of the builder. Before, each one carried the fixed headers, base URL and
    error filter of every client built before it, and a client without a `base-url` resolved
    relative URIs against an earlier client's (since 2.0.0).
  - Added `FixedHeadersClientHttpRequestInterceptor` (the sync fixed-headers interceptor, now a
    named class, same semantics) and `createTokenWebClient` on `WebClientConfigUtil` and
    `ReactiveClientRegistrar`.

  **Upgrade note:** a client whose identity provider needs one of its fixed headers repeats it
  under `bearer-auth.headers`; otherwise its token mint fails after the upgrade.

### Documentation
- `OPENTMF-LIBRARIES.md`: the http-clients entry gains 2.5.0 and its upgrade note, and the file
  is verified against this BOM.

## [2.1.40] - 2026-10-16

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-outbox-service` | 1.7.0 → **1.9.0** | **Ops surface:** `POST /ops/outbox/unpark` with a wrongly typed body field (`{"destination": false}`, a number, an array, a date-time without an offset) answers `400` naming the field, where a coercing mapper made it a `200`, and a sent offset comes back as sent. The cancel `409`'s message now says the row is claimed (queued or sending). **Outbound relay:** an HTTP receiver answering `3xx` no longer counts as delivered (the attempt fails and the redirect is not followed); a row naming an unknown client profile parks instead of going out unauthenticated; the plain HTTP client now times out (connect 10 s, read 108 s by default). |
| `opentmf-cadenzaflow` | 1.4.1 → **1.4.3** | **New opt-in engine fields only.** `GET`/`POST /engine-rest/process-instance` accepts `sortBy=startTime`, and `withStartTimeInReturn=true` adds `startTime` to each result; without the flag the response is unchanged. It is a deployable service, so a deployment moves when it takes the 1.4.3 image. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-outbox-service` to **1.9.0** (from 1.7.0; 1.8.0 was never in a released BOM).
  From 1.8.0:
  - **The `CONCURRENT` lane no longer waits behind an ORDERED batch**
    (OUTBOX-CONCURRENT-CLAIM-INDEPENDENT-1). The ORDERED batch sends on the ORDERED lane's own
    thread (`opentmf-outbox-ordered`), and the relay thread only claims. ORDERED keeps one
    batch in flight per pod, rows one at a time in `id` order.
  - **The unpark by filter types its body strictly** (OUTBOX-UNPARK-FILTER-STRICT-TYPES-1).
    The library reads the JSON itself, whatever the consumer's mapper does, and never
    coerces.
  - **Every error in the OAS fragment's paths is a `$ref`**
    (OUTBOX-FRAGMENT-ERROR-MEDIA-TYPE-REFINABLE-1). The library's refusals are marked
    `x-opentmf-refinable: content`: their description and headers stay verbatim, and their
    content is the consumer's rendering. A consumer whose errors are not RFC 9457 pastes the
    paths verbatim.


  From 1.9.0, the release of the relay invariants suite (OUTBOX-RELAY-INVARIANTS-IT-1: 39
  scenarios over two or three real pods, a toxic-proxied database and a real broker). Several
  fixes change behaviour a consumer can see:
  - **A lease is a liveness lease.** A heartbeat thread per pod (`opentmf-outbox-heartbeat`)
    renews the lease of every send in flight up to the send's bound: the larger of its lease
    and its send timeout (`send-timeout`, or the new `OutboxPublisher.sendTimeout(event)`). A
    send still running at its bound is presumed hung and interrupted once.
  - **A lapsed lease counts as a failed attempt when its send was under way.** The row carries
    `sending_since` (changeset 007). The lapse is booked like any failure
    (`OutboxLeaseLapsedException`) under the publisher's backoff and budget. Before, a send that
    always outlived its lease was re-sent forever and stalled its lane or key. A lapse on a row
    still held unsent costs it nothing.
  - **Anything a publisher, booking hook or relayed listener throws is a failed attempt**,
    including an `Error` (booked as the cause of an `OutboxSendError`).
  - **Time is the database's.** Leases, retries, holds and `created_on` use the JVM clock plus an
    offset measured against the database every 30 s (`OutboxClock`, replaceable as a bean). A
    skew above a second logs a WARN.
  - **The plain HTTP client has timeouts**: `opentmf.outbox.http.connect-timeout` (10 s) and
    `opentmf.outbox.http.read-timeout` (default: the larger of `lease` and `send-timeout`, less
    a tenth, so 108 s; when set it must be below that, checked at startup). A profile's own
    client keeps its own timeouts.
  - **Only a 2xx relays an HTTP row.** A 3xx fails the attempt and is never followed.
  - **A row naming an unknown client profile parks** at once (`TerminalOutboxException`),
    including when no `OutboxClientProfileResolver` exists. A row that names no profile is
    unchanged.
  - **The Kafka publisher waits for its producer's own verdict** (`delivery.timeout.ms` plus
    `linger.ms`), so a key stays in flight until the broker or producer answers.
  - **The `CONCURRENT` claim stays bounded whatever the statistics say.** Changeset 008 rebuilds
    `ix_outbox_concurrent_keyed` and `ix_outbox_concurrent_unkeyed` `CONCURRENTLY`. The ORDERED
    claim is native SQL, so it keeps its index under a generic plan.
  - **A short-lease `CONCURRENT` row no longer starves in the hand-off queue behind slow
    sends** (OUTBOX-QUEUED-LEASE-STARVATION-1). The queue runs only as deep as the live slots
    start within about a second, and a queue stranded behind slots that turned slow is given
    back.

  **Upgrade notes:**
  - Size the connection pool above `concurrent.max-in-flight` + **4** (1.7.0 said + 2).
  - Re-paste the OAS fragment: four inline error responses became `$ref`s (1.8.0), and the
    cancel description changed (1.9.0). A drift test that refines a refusal's content compares
    those components by description and headers.
  - Lapses now count against the publisher's budget: a send that routinely outlives its lease
    parks or drops instead of being re-sent. Declare a long send with `sendTimeout(event)`.
  - An HTTP receiver slower than the read timeout (108 s by default) now fails the attempt.
    A receiver that answers with a redirect now fails it too.
  - A row that names a client profile the resolver does not know now parks.
  - During a broker outage each Kafka send holds its slot up to the producer's delivery
    timeout (120 s by default, plus 60 s of `max.block.ms`). Lower them on the producer to fail
    faster.
  - Changesets 007 and 008 apply on the first start. While 1.8.x pods still run, their
    `CONCURRENT` claim has no index of its own after 008, so roll 1.8.x → 1.9.0 at a low
    backlog.
  - The `opentmf.outbox.in-flight` gauge reads lower behind slow sends. Re-check dashboards and
    alerts on it.
- Updated `opentmf-cadenzaflow` to **1.4.3** (from 1.4.1; 1.4.2 was never in a released BOM). It is
  a deployable service; the BOM carries its managed version the way it carries `opentmf-camunda7`.
  From 1.4.2:
  - **One stated schema** (estate decision #117). `cadenzaflow.schema` (env
    `CADENZAFLOW_SCHEMA`, default `cadenzaflow`) feeds the engine's schema name and its table
    prefix, and must equal the JDBC URL's `currentSchema`. A boot guard refuses to start,
    before any DDL, when they differ.
  - CadenzaFlow engine 1.2.4, with the `startTime` sort and the opt-in `startTime` field
    above.
  - On PostgreSQL the engine creates its own job-priority index (`act_idx_job_priority`) on
    the first boot, and two replicas can boot together against an empty database.
  - OCI provenance labels on the images.
  - The base image is pinned by digest, closing HIGH CVE-2026-84782 (openssl).

  From 1.4.3: the release images really carry their provenance.
  `org.opencontainers.image.revision` is the source commit (it was empty on the published 1.4.2
  images), and `org.opencontainers.image.version` is the release tag (every earlier release
  reported `24.04`, inherited from the Ubuntu base). A guard fails the release before any tag
  is written when either is wrong.

  **Upgrade note:** a deployment that set `SPRING_DATASOURCE_HIKARI_SCHEMA` or
  `CADENZAFLOW_BPM_DATABASE_TABLE_PREFIX` replaces both with `currentSchema=<schema>` on
  `SPRING_DATASOURCE_URL` plus an explicit `CADENZAFLOW_SCHEMA: <schema>`. A deployment step
  that created `act_idx_job_priority` itself keeps working and can be retired.

### Documentation
- `OPENTMF-LIBRARIES.md`: the outbox entry gains 1.8.0 and 1.9.0, and the cadenzaflow entry
  1.4.2 and 1.4.3, each with its upgrade note. The file is verified against this BOM.

## [2.1.39] - 2026-10-15

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-outbox-service` | 1.6.0 → **1.7.0** | **On wrong paths only.** Under `/ops/outbox`, a row-id segment that is not digits matches no route: `/ops/outbox/state`, `/ops/outbox/-1` or `POST /ops/outbox/abc/cancel` answer `404` where they answered `400`, and `GET /ops/outbox/unpark` is a `405`. Every valid request answers as before. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-outbox-service` to **1.7.0** (from 1.6.0). It fixes three contract defects
  found by the first black-box suites run against the pasted OAS fragment:
  - **The row routes take an id of digits only** (OUTBOX-OPS-ID-PATH-DIGITS-1).
    `GET /ops/outbox/{id}` and the `{id}/unpark` and `{id}/cancel` POSTs are `{id:\d+}`, so
    `GET /ops/outbox/unpark` no longer reaches the inspect route.
  - **`limit` declares no `maximum`** (OUTBOX-OAS-LIMIT-CLAMP-1). The fragment said
    `maximum: 500`, while the toolkit clamps a larger value to `paging.max-limit`
    (`limit=501` is a `200`). The clamp stays, and the schema now agrees with it.
  - **Every error is documented, with its body** (OUTBOX-OAS-FRAGMENT-SECURITY-RESPONSES-1).
    Each operation names, by `$ref`, the consumer's own 401/403/405/406/503 (and 415 on the
    bulk unpark's body). Every error carries `OutboxProblem`, a generic RFC 9457 problem;
    the toolkit's 400s keep `Tmf630Error`. Components marked `x-opentmf-refinable: true` may
    be redefined under the same name.

  **Upgrade notes:**
  - Re-paste the fragment (`META-INF/openapi/opentmf-outbox-ops.oas.yaml`,
    `info.version` 1.7.0). Hand-layered 401/403/405/406/415/503 on the ops routes are now
    part of it, and a named waiver for the `limit` bound or for `/ops/outbox/unpark` can go.
  - A check that expected `400` on a wrong path now sees `404` (or `405` for
    `GET /ops/outbox/unpark`).
  - The library's own `tmf630-toolkit` dependency moves to 3.5.1, already this BOM's pin.

### Documentation
- `OPENTMF-LIBRARIES.md`: the outbox entry gains the 1.7.0 ops contract and its upgrade note,
  and the file is verified against this BOM.

## [2.1.38] - 2026-10-15

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact, even though the one library that moves takes a major. Every pin with a newer release
is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-db-lock-service` | 2.2.2 → **3.0.0** | **None.** Locks are taken the same way, with the same tables and config. The major is for one removed Java method (below). |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-db-lock-service` to **3.0.0** (from 2.2.2), a review of the library's
  transaction handling. **⚠ 3.0.0 upgrade — one removed method:**
  `JdbcHelper.createTables(JdbcTemplate)`, deprecated for removal since 2.2.0, is gone. Call
  `createTables(JdbcTemplate, Dialect)` instead (`Dialect.POSTGRESQL` reproduces what the
  removed overload did), or `createTables(JdbcTemplate, Resource)` for a script of your own.
  No DNMS service calls the removed method, and nothing else in the release breaks binary
  compatibility. **Fixed:**
  - The lock tables and the `lock_version` widening persist under a pool whose auto-commit
    default is off (Hikari `auto-commit: false`). Before, they were rolled back. On SQL Server
    and DB2 the bundled tables were never created, and the first `acquireLock` failed.
  - Instances starting together against an empty PostgreSQL schema all start.
  - On every dialect other than PostgreSQL, each recorded release after the first now updates
    `DB_LOCK_LATEST`. Before, work under `@UsingClusterLock` re-ran on every start.
  - A waiter decides on the version the previous holder recorded, even under a snapshot
    isolation level such as MySQL/MariaDB's default.
  - A lock's age and the `downgradeAllowedAfter` period are measured with the database's
    clock, not the JVM's.
  - On DB2, timestamps are read back at all.
  - An interrupted waiter gives up with a `DbLockException`.
  - No transaction is left open for the pool to finish.

  **Changed:** each lock step runs in its own short READ COMMITTED transaction on a
  connection borrowed for it alone, so a waiter no longer holds a pooled connection for its
  whole wait. Hold-timeouts share one daemon thread per service instance. `db/postgresql.sql`
  no longer carries its own `BEGIN`/`COMMIT`. The library builds on Spring Boot 4.1.1.
  **Added:** `JdbcHelper.inTransaction(JdbcTemplate, SqlWork)`,
  `JdbcHelper.getOffsetDateTime(ResultSet, String)`, `Dialect.getCurrentTimestampSql()`,
  `DialectDetector.fromConnection(Connection)` and `LatestLock.getReadAt()`.

### Documentation
- `OPENTMF-LIBRARIES.md` is verified against this BOM (it said 2.1.16). It gains the notes
  that releases 2.1.17 – 2.1.22 never added:
  - `opentmf-http-clients` 2.1.7: outbound `traceparent` via the `ObservationRegistry`.
  - `tmf630-toolkit` 3.1.0 and 3.1.1: `@Tmf630JsonbFilter` URL binding; the JSONB module on
    Jackson 3; the configured default page size honoured on plain `Pageable`.
  - `opentmf-db-lock-service` 2.2.2: no `ACCESS EXCLUSIVE` lock on every PostgreSQL boot.
  - `camunda7-test-framework` 2.1.0: the chaos, clock and lock test tools, and `VariableUtil`
    becoming `final`.
  - `opentmf-outbox-service` 1.1.0 and 1.2.0: scheduled sends, cancel, the per-publisher
    failure policy, the private `reference`, `OutboxHeaders`, and the 1.2.0 consumer actions.

  It also adds this release's db-lock 3.0.0 notes, and the db-lock config line gains the
  `dialect` and `ddl-location` keys it never listed. The outbox entry no longer claims the
  auto-configuration waits for a `DataSource`.

## [2.1.37] - 2026-10-14

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-http-clients` | 2.3.0 → **2.4.0** | **None unless a service declares the new bean.** An `OutboundInterceptorContribution` puts one application interceptor at the head of every synchronous client the library builds. Without one, every client is built exactly as before. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-http-clients` (every module) to **2.4.0** (from 2.3.0; decision #116).
  **Added:** `OutboundInterceptorContribution` (in `opentmf-http-clients-rest`), a
  `ClientHttpRequestInterceptor` plus an order. Declared as a bean, it runs first on every sync
  client the library builds, ahead of resilience, gzip, fixed headers and Logbook:
  - the `<id>RestTemplate` / `<id>RestClient` beans;
  - the token calls of `<id>TokenService`;
  - the sync clients of `HttpClientRegistry`.

  Several contributions run in ascending order, and an `@Order` on the `@Bean` method wins. A
  contribution that throws stops the call before anything goes on the wire, and the circuit
  breaker does not count it. Reactive (`WebClient`) clients do not take contributions. This is
  the hook dnms-service-template 1.4.19 uses for its no-HTTP-in-transaction guard. **Upgrade
  notes:**
  - `JdkRestTemplateFactory` and `ApacheRestTemplateFactory` take one more constructor
    argument (`ObjectProvider<OutboundInterceptorContribution>`). This matters only to code
    that constructs them by hand.
  - Declare a contribution in a configuration class that does not itself inject the library's
    client beans, or the two depend on each other.
  - A header a contribution sets wins over a `fixed-headers` default.
  - Also moves its own test dependency to opentmf-mockserver 2.1.13, already the BOM's pin.
- Updated the build plugin `central-publishing-maven-plugin` to **0.12.0** (from 0.11.0, used
  only by the `release` profile to publish this BOM). Consumers are not affected.

## [2.1.36] - 2026-10-13

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `tmf630-toolkit` | 3.5.0 → **3.5.1** | **None on the default `IGNORE`.** A service on `WARN`/`REJECT` now also judges TMF-630 **lists**: bare `page`/`size` there are reported (`WARN`) or refused with `400` (`REJECT`), and the message says the list pages with `offset`/`limit`. Under 3.5.0 they passed unjudged (`GET /sampleRecord?page=0&size=10` → `200`). `page.eq=` / `size.eq=` stay filters. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `tmf630-toolkit` (`-all` and every module) to **3.5.1** (from 3.5.0;
  TOOLKIT-LIST-PAGE-SIZE-REFUSE-1). The 3.5.0 guard left every TMF-630 list handler unjudged,
  and the filter parser skips `page`/`size` as reserved names. Spring's bare `page`/`size`
  therefore reached the paging resolver unjudged on the routes callers page the most: a
  `TmfRichPageable` list ignored both and served its default limit, and a plain-`Pageable`
  list read them through Spring's fallback. Under `WARN`/`REJECT` a list now reports or
  refuses them with the same `TmfUndeclaredQueryParameterException` (`isListRoute()` is
  `true`; `unknown query parameters 'page', 'size' — GET /x is a TMF-630 list, which pages
  with offset and limit`), under the same handler and counter tags. Untouched: `page.eq=` /
  `size.eq=` filters, a list that binds the name itself (`@RequestParam`,
  `@Tmf630PassThrough`, `@Tmf630AcceptsQueryParameters`, a classifier), and every handler
  open for another reason. Binary-compatible additions:
  `Tmf630DeclaredQueryParameters.listRefusals(HandlerMethod)` and `SPRING_PAGING`, and
  `TmfUndeclaredQueryParameterException.onList(...)` / `describeOnList(...)` /
  `isListRoute()`. **Upgrade notes:**
  - On `IGNORE` (the default) nothing changes.
  - On `WARN`/`REJECT`, list callers sending `page`/`size` now appear in the log and counter
    or get a `400`. They must page with `offset`/`limit`.
  - A list that genuinely takes a `size` parameter binds it on the handler.

## [2.1.35] - 2026-10-13

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-outbox-service` | 1.5.0 → **1.6.0** | No wire change: same topics, keys, headers and per-key order. **One pod relays an order of magnitude more `CONCURRENT` rows** (measured 49 → 562 rows/s at the default `max-in-flight` 8, 79 → 1,520 at 64), and `concurrent.max-in-flight` now actually sets the lane's throughput. The `opentmf.outbox.in-flight` gauge (lane `concurrent`) reads up to `batch-size` higher per pod. |
| `tmf630-toolkit` | 3.4.0 → **3.5.0** | **None until a service opts in.** New `opentmf.tmf630.undeclared-query-params.on-undeclared` defaults to `IGNORE`, which registers nothing. On `WARN` a `GET`/`HEAD` carrying a query parameter its handler does not declare is served, logged and counted. On `REJECT` it answers **400** (`"reason": "Unknown query parameter."`), and Spring's `page`/`size` are refused on `Pageable` reads. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-outbox-service` to **1.6.0** (from 1.5.0; OUTBOX-RELAY-CLAIM-CADENCE-1, the
  relay throughput fix from the 2026-10-13 load test). The `CONCURRENT` claim now runs ahead of
  the sending slots: the relay fills a hand-off queue up to `batch-size` rows, and
  `max-in-flight` workers send them in claim order. Each claim is one statement for the key
  locks plus one for the leases, whatever the row count, and a RELAYED booking is one guarded
  statement. A queued row whose wait reached a tenth of its lease is renewed right before its
  send, and the ORDERED claim runs only when ORDERED rows may be due (every sweep still checks).
  `CONCURRENT` bookings and renewals now run at the application's default isolation; claims and
  ORDERED bookings keep the READ COMMITTED pin. No schema change and no new or renamed
  property, and 1.5.x and 1.6.0 pods share lock ids and lease columns, so per-key order holds
  through a rolling deploy. **Upgrade notes:**
  - `opentmf.outbox.in-flight` (lane `concurrent`) now also counts queued rows, up to
    `batch-size` more per pod. An alert threshold tuned to `max-in-flight` fires under
    ordinary load.
  - Each sending slot holds a connection while it books, so size the pool above
    `max-in-flight` + 2.
  - On shutdown the rows still queued are dropped unsent, then redelivered once their leases
    lapse.
- Updated `tmf630-toolkit` (`-all` and every module) to **3.5.0** (from 3.4.0;
  TOOLKIT-UNDECLARED-QUERY-PARAM-1), an opt-in undeclared query-parameter guard. Spring MVC
  silently ignores a query parameter no argument binds, so a typo became a confident wrong
  answer. Two precedents: `?variantKey=` on dnms-catalog served the default variant, and
  `?rendtion=` on dnms-journal served the masked rendition. With
  `opentmf.tmf630.undeclared-query-params.on-undeclared`:
  - `IGNORE` (default) registers nothing;
  - `WARN` serves, logs and counts (`opentmf.tmf630.undeclared.query.params`, tagged
    `method`/`uri`/`outcome`);
  - `REJECT` answers 400 before any argument resolver runs.

  The declared set is read off each handler's signature (`@RequestParam`s; `offset`/`limit`/
  `sort` for a `Pageable`; `fields` where `@Tmf630Response` runs). TMF-630 filter lists and
  handlers the guard cannot see into stay open. `@Tmf630AcceptsQueryParameters({...})` names
  a handler's vocabulary, `@Tmf630AcceptsAnyQueryParameter` exempts one. The refusal is
  `TmfUndeclaredQueryParameterException`, a `ServletRequestBindingException`, rendered in
  the TMF-630 error shape unless
  `opentmf.tmf630.undeclared-query-params.exception-handler.enabled: false`. Contract-test
  API: `Tmf630DeclaredQueryParameters.of(HandlerMethod)` and `Tmf630QueryParameterContract`,
  which checks every judged GET route against its OAS operation's query parameters. New
  optional dependencies `snakeyaml` and `micrometer-core`, both BOM-managed. **Upgrade
  notes:**
  - The bump itself changes no request.
  - Switch a service to `WARN` for one release to audit callers, then to `REJECT`.
  - Under `REJECT`, Spring's `page`/`size` on a `Pageable` read are refused.
  - Under `REJECT`, run the OAS parity check: each OAS must declare `fields` on every
    `@Tmf630Response` read and `sort` on every `Pageable` read.
  - Services that render `ProblemDetail` turn the toolkit's handler off.
  - Services with their own argument resolvers list the non-query ones under
    `non-query-arguments`.

## [2.1.34] - 2026-10-11

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-api-clients` | 3.0.0 → **3.1.0** | **No request is retried automatically any more.** Up to 3.0.0 every client verb was retried (default 3 times, 5 s doubling backoff) on 408/429/500/502–504/509 — including `POST`, which could duplicate a create. Each request is now sent exactly once. No signature or configuration change. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

**Jackson:** this BOM neither manages nor imports Jackson (it imports no Spring Boot BOM), so the
Jackson 3.1.5 CVE override is not applied here. A consumer's Jackson version comes from its own
Spring Boot BOM, so each Boot 4.1.1 consumer applies the estate override itself (`jackson-bom`
3.1.7 / `jackson-2-bom` 2.21.7) until Boot manages a fixed version.

### Updated
- Updated `opentmf-api-clients` (`-common`, `-rest`, `-reactive`, `-hub`) to **3.1.0** (from
  3.0.0). **Behaviour change:** `TmfClient`, `ReactiveTmfClient`, `TmfHubClient` and
  `ReactiveTmfHubClient` no longer retry any request; `num-retries` / `retry-wait-duration`
  drive bearer-token retrieval only, as the `opentmf-http-clients` contract documents. **Upgrade
  notes:** callers that relied on the implicit retry (typically for a `GET`) wrap the call in
  `SyncClientUtil.executeWithRetry(...)` or `.retryWhen(WebClientUtil.retry(...))` — see the
  library's MIGRATION.md, "From 3.0 to 3.1". Also moves its own dependencies: opentmf-http-clients
  2.3.0 (already the BOM's pin) and Jackson 3.1.7.

## [2.1.33] - 2026-10-09

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-outbox-service` | 1.4.0 → **1.5.0** | New `opentmf.outbox.kafka.lane: ORDERED \| CONCURRENT` (default `ORDERED`, so **nothing changes until a consumer opts in**). On `CONCURRENT`, the Kafka publisher keys each row by `opentmf.outbox.kafka.ordering-key` (`AGGREGATE_ID` default, or `NONE`): one aggregate's rows are never in flight together on any pod and go in `id` order, while different aggregates relay in parallel — **per-aggregate Kafka order across several pods** (on `ORDERED` several relays could interleave one aggregate's rows). Record key, partitioning and headers are unchanged. New `opentmf.outbox.kafka.lease` (default 15 s, must exceed `send-timeout`). |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-outbox-service` to **1.5.0** (from 1.4.0; OUTBOX-KAFKA-PER-KEY-ORDER-1, the
  cross-pod Kafka ordering fix). **Added:** `opentmf.outbox.kafka.lane` (`ORDERED` default |
  `CONCURRENT`), `opentmf.outbox.kafka.ordering-key` (`AGGREGATE_ID` default | `NONE`) and
  `opentmf.outbox.kafka.lease` (default 15 s, validated to exceed `send-timeout`). With several
  pods the `ORDERED` lane never takes one row twice but can deliver one aggregate's rows out of
  order (e.g. an adapter's `delivered` ahead of its `accepted`); on `CONCURRENT` one aggregate's
  rows are never in flight together on any pod and relay in `id` order on the happy path, while
  different aggregates relay in parallel. The Kafka record key stays the raw `aggregateId`, so
  partitioning does not move; the header contract is unchanged. **Upgrade notes:** the lane is
  stamped at append, so after the switch rows already pending keep `ORDERED` and drain as before
  (an aggregate's old `ORDERED` row and new `CONCURRENT` row are not ordered against each other
  while both are open); per-aggregate order is complete once every pod that appends runs 1.5.0
  with the setting (a 1.4.x relay honours the stamped lane and key). On `CONCURRENT`, Kafka rows
  share `concurrent.max-in-flight` (default 8 per pod) with HTTP rows — raise it if a pod relays
  many Kafka rows and slow HTTP rows at once; the gauges count them under `lane="concurrent"`.

## [2.1.32] - 2026-10-08

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-http-clients` | 2.2.0 → **2.3.0** | **Default-behaviour change:** library-built **sync** bearer token clients now retry a retryable status from the token endpoint (`503`, `429`, …) per the client's `num-retries` (default **3**), `retry-wait-duration` and `max-retry-after`, as the reactive clients always did; set `num-retries: 0` to keep the 2.2.x behaviour. A servlet-only service carrying `spring-webflux` transitively no longer fails at startup with `NoClassDefFoundError` (2.2.1). The transport-retry `WARN` and `BearerTokenTransportException` message carry the whole cause chain. |
| `opentmf-mockserver` (+ `-parent`, `-test-support`) | 2.1.12 → **2.1.13** | New `mockserver.initializationYamlPath` (`MOCKSERVER_INITIALIZATION_YAML_PATH`) beside the JSON one. **Behaviour change:** a configured JSON or YAML init path that matches no file or does not parse now **fails startup by name and exits 1** (upstream warned and started empty); an unset path and an existing empty file stay lenient. A failed startup exits 1 instead of 0. |
| `opentmf-outbox-service` | 1.3.0 → **1.4.0** | **Metric shape change:** `pending`, `in-flight`, `parked`, `relay-lag` gauges carry a `lane` tag (`ordered`/`concurrent`), two series each — re-point dashboards (1.3.0 value = `sum without (lane)`, `max` for `relay-lag`). `POST /ops/outbox/{id}/cancel` on a row under a live lease now answers **409** (`OutboxRowInFlightException`) instead of success. `GET /ops/outbox` takes `?state=`. Changeset 006 builds three indexes `CONCURRENTLY` and drops `ix_outbox_open_since`. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-http-clients` to **2.3.0** (from 2.2.0; covers 2.2.1 and 2.3.0; module list
  unchanged). **Adopter-visible default change (2.3.0) — sync token clients retry retryable
  statuses:** a `503`/`429`/… from the token endpoint is now retried by the library-built sync
  clients per `num-retries` (default 3) / `retry-wait-duration` / `max-retry-after`, each attempt
  owning its own single transport retry, as the reactive clients already did. A service that
  relied on a sync mint failing fast on the first `503` now waits through up to three retries; set
  `num-retries: 0` on the client to keep the previous behaviour. **Added (2.3.0):** constructor
  `SyncTokenClientImpl(RestClient, ClientProperties, BearerAuthConfig, TokenFetchListener)` for
  hand-wired clients (the existing constructors keep the transport retry only), and
  `TransportFailures.describeChain(Throwable)`. **Changed (2.3.0):** the transport-retry `WARN`
  and the `BearerTokenTransportException` message carry the whole cause chain, outermost first,
  not only its root — log-based alerts matching the old message text may need updating.
  **Fixed (2.2.1):** the client registrars condition on their own module as well as the Spring
  class — `ReactiveClientRegistrar` also requires
  `org.opentmf.client.reactive.service.api.TokenService`, `RestClientRegistrar` also requires
  `org.opentmf.client.rest.service.api.SyncTokenService` — so a servlet-only service that carries
  `spring-webflux` transitively (e.g. via Spring AI's Ollama module) no longer fails at startup
  with `NoClassDefFoundError` on the absent `opentmf-http-clients-reactive` classes.
- Updated `opentmf-mockserver`, `opentmf-mockserver-parent` and `opentmf-mockserver-test-support`
  to **2.1.13** (from 2.1.12; module list unchanged). **Added:** YAML expectations initializer
  (issue #21): `mockserver.initializationYamlPath` (`MOCKSERVER_INITIALIZATION_YAML_PATH`) beside
  `mockserver.initializationJsonPath` — the same expectation document written as YAML (comments
  allowed), parsed into the same model; both may be set, globs supported;
  `jackson-dataformat-yaml` is now a declared dependency. **Behaviour change vs upstream
  MockServer:** a configured JSON or YAML initialization path that matches no file, or a file that
  does not parse into expectations, now **fails startup by name**
  (`failed to load JSON initialization file "<path>" (mockserver.initializationJsonPath): ...`)
  and the process **exits 1** — it used to log a warning and start with zero expectations from it.
  An unset path is still a no-op and an existing empty file still loads nothing (persisting to the
  init file keeps working on first boot); hot reloads via `watchInitializationJson` stay lenient.
  A deployment or IT whose init path was silently missing will now fail to start — check mounts
  and paths before upgrading. **Changed:** a failed startup exits with status 1 (was 0, so a
  container ended "Completed" instead of crash-looping). Release images are now Trivy-gated before
  push and keyless-cosign-signed on the index digest. Dependency bumps: netty 4.2.19.Final,
  json-schema-validator 3.0.8, ClassGraph 4.8.197.
- Updated `opentmf-outbox-service` to **1.4.0** (from 1.3.0). **Changed — gauges per lane
  (metric shape):** `opentmf.outbox.pending`, `in-flight`, `parked` and `relay-lag` each carry a
  `lane` tag, `ordered` or `concurrent` (a pre-1.3.0 row counts as `ordered`), so each is two
  series. The 1.3.0 value is `sum without (lane) (...)`, or `max without (lane) (...)` for
  `relay-lag`. A threshold alert such as `opentmf_outbox_parked > 0` keeps working and fires per
  lane. `metrics-age` and the counters are unchanged. Changeset `006-outbox-lane-gauge-indexes`
  builds `ix_outbox_parked_lane`, `ix_outbox_open_since_ordered` and
  `ix_outbox_open_since_concurrent` `CONCURRENTLY` and drops 005's `ix_outbox_open_since`;
  1.3.0-migrated databases upgrade with checksums intact. **Added:** `GET /ops/outbox?state=`
  (`pending`, `parked`, `relayed`, `cancelled`; unknown → 400), the same path as
  `/ops/outbox/state/{state}` (which stays), passed through the TMF630 filter grammar with
  `@Tmf630PassThrough` (tmf630-toolkit 3.4.0 — the BOM's pin). **Fixed:** `cancel` accepted a
  row whose send was in flight (since 1.3.0): `OutboxMaintenanceService.cancel(id)` now refuses a
  row under a live lease, on both lanes, with `OutboxRowInFlightException` (an
  `IllegalStateException`; `claimedUntil()` names the lease end), so
  `POST /ops/outbox/{id}/cancel` answers **409** at once. Cancel again once the send is booked: a
  failed send in backoff is cancellable, a delivered one refuses "already relayed". A caller that
  treated cancel success as "it will not go out" was being told so while the row was delivered.

## [2.1.31] - 2026-10-07

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact. Every pin with a newer release is current, except the one named hold below.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `opentmf-cadenzaflow` | 1.3.0 → **1.4.1** | **Breaking for incident-report clients:** `GET /engine-rest/extensions/incident/groups` returns one entry per definition **version** (`processDefinitionVersion` integer replaces the `processDefinitionVersions` array, `rootProcessDefinitionKey` leaves each entry), and a selector posted back to `.../incident/retry` retries that version only. Unknown application-port paths outside `/engine-rest/**` answer `404` instead of `401`; a signing-key outage answers `503` + `Retry-After` instead of `500`. 1.4.1 closes HIGH CVE-2026-68497 shipped in 1.4.0's images. |
| `opentmf-outbox-service` | 1.2.1 → **1.3.0** | **Behaviour change:** HTTP rows leave the ordered relay. They are sent in parallel on a lease, with no `id` order against Kafka rows or other receivers; order holds per receiver only on the happy path. A publisher's own DB write moves from `publish` to `onBooked`. Cancelling an in-flight row succeeds at once. A crash between send and booking redelivers once the lease lapses. Metrics scrapes no longer touch the database. Prune and unpark return `moreToPrune`/`moreToUnpark`; call again while true. Two new Liquibase changesets build eight indexes `CONCURRENTLY` on first start. |
| `opentmf-mockserver` (+ `-parent`, `-test-support`) | 2.1.11 → **2.1.12** | None — security and dependency patch (netty CRITICAL CVE-2026-75595, jackson-databind HIGH CVE-2026-68497); same API and behaviour. |

**Held:** `opentmf-673-v4-model` stays at 4.0.0.11 (4.0.1.5 is available) — pinned by hand by the
maintainer, outside the 673-v4 release train.

### Updated
- Updated `opentmf-cadenzaflow` to **1.4.1** (from 1.3.0; covers 1.4.0 and 1.4.1). **BREAKING
  (1.4.0) — the grouped incident report no longer merges definition versions.** The grouping
  columns are `processDefinitionKey`, `processDefinitionVersion`, `activityId`, `incidentType`,
  `tenantId` and `calledFrom`: a task failing in two versions comes back as **two** entries with
  their own counts; `processDefinitionVersions` (array) is replaced by `processDefinitionVersion`
  (integer); `rootProcessDefinitionKey` is removed from each entry (it stays in `selector`); each
  `selector` carries `processDefinitionVersion`, so a selector posted back verbatim retries that
  version only (omit the field in a hand-written request to retry every version); and
  `processDefinitionName`, `activityName`, `activityType`, `sampleMessage` come from the entry's
  own version. **Added:** the OpenAPI document is served unauthenticated at
  `GET /engine-rest/extensions/openapi.yaml` (moved from `docs/openapi.yaml` to
  `src/main/resources/openapi/openapi.yaml`); a deployment that authors its own
  `opentmf.security.whitelist` must add that path to serve it anonymously. **Changed** via
  openid-rbac-security 3.0.0 → 3.3.0: an unknown path outside `/engine-rest/**` answers `404`
  before authentication (was `401`; Jersey-served `/engine-rest/…` and unexposed actuator paths
  still answer `401`); signing keys are cached through an IdP outage and an issuer whose keys were
  never obtained answers a typed `503` with `Retry-After` instead of `500`; the JWKS fetch honours
  `HTTPS_PROXY`/`HTTP_PROXY`/`NO_PROXY` (a deployment exporting a proxy but reaching its IdP
  directly must list the IdP host in `NO_PROXY`); `opentmf_security_jwks_*` meters per issuer and
  the opt-in `opentmf.security.jwks.readiness`. Also Tomcat 11.0.26, GraalJS 25.4.4.1.1, AWS SDK
  2.55.6 aligned across every module and aws-msk-iam-auth 2.3.9 (`-aws`), tmf630-toolkit 3.4.0.
  **Fixed (1.4.0):** `minIncidents` no longer hides groups whose incidents are spread across
  versions. **Security (1.4.1):** Jackson pinned to 2.21.7 / 3.1.7, closing HIGH CVE-2026-68497 in
  `jackson-databind` that 1.4.0's images carried in every flavour; otherwise a drop-in replacement
  for 1.4.0.
- Updated `opentmf-outbox-service` to **1.3.0** (from 1.2.1). **HTTP lane with the lease:** every
  row is claimed by lease, not by one transaction around a batch. A short claim transaction
  stamps the new `claimed_until`. The send runs in no transaction and holds no connection. A short
  booking transaction then writes the outcome, guarded on the stamp. A publisher picks its lane
  with `OutboxPublisher.lane(event)`. `ORDERED` (default, Kafka) is the single relay thread in
  `id` order, with a 15 s lease renewed row by row (`opentmf.outbox.ordered.lease`, which must
  exceed `send-timeout`). `CONCURRENT` (the HTTP publisher) runs parallel sends, at most
  `opentmf.outbox.concurrent.max-in-flight` (8) per pod, on virtual threads where enabled, under
  `opentmf.outbox.lease` (2 min). **Cross-pod window closed:** rows sharing an
  `OutboxPublisher.orderingKey(event)` are never in flight together, across pods too. A keyed
  claim takes a transaction-scoped PostgreSQL advisory lock (`pg_try_advisory_xact_lock`, never
  waited for) and re-checks in a fresh snapshot. **Gauges off the scrape path:** `pending`,
  `parked` and `relay-lag` read a snapshot refreshed every `opentmf.outbox.metrics-refresh` (15 s),
  served by partial indexes over open rows (they were 7–20 s full scans on multi-million-row
  tables). They read NaN before the first refresh and after a failed one. The new
  `opentmf.outbox.metrics-age` gives seconds since the last good refresh: alert on it beside
  `parked`. New gauge `opentmf.outbox.in-flight`. **Bounded set-based prune:** it deletes in
  batches (`opentmf.outbox.maintenance.batch-size` 5,000, each batch `REQUIRES_NEW`) within
  `maintenance.time-budget` (10 s). The endpoint answers
  `{"outboxRowsPruned": n, "moreToPrune": bool}`; call again while `moreToPrune` is true.
  `pruneExpired()` returns `OutboxPruneResult`, and `prune()`/`pruneRelayed()` may leave rows for
  the next call. **Unpark by filter:** `POST /ops/outbox/unpark` / `OutboxMaintenanceService.unpark(destination, parkedFrom, parkedTo, reference)`
  returns every parked row of one destination to delivery, bounded the same way
  (`{"outboxRowsUnparked": n, "moreToUnpark": bool}`). **Ops OAS fragment:**
  `META-INF/openapi/opentmf-outbox-ops.oas.yaml` (`OutboxOpsOpenApi.fragment()`) documents the
  eight `/ops/outbox` routes and the TMF630 paging they answer; consumers paste it instead of
  hand-describing the surface. **Upgrade notes — behaviour changes:**
  - A publisher's own database write moves from `publish` (now outside any transaction) to
    `OutboxPublisher.onBooked(event, OutboxBooking)`, which runs in the booking transaction for
    every outcome. `OutboxRelayedListener.onRelayed` keeps its guarantee.
  - HTTP rows keep no `id` order against Kafka rows or other receivers. Rows to the same receiver
    keep it on the happy path only.
  - Cancelling an in-flight row succeeds at once. A send that still succeeds is booked
    *sent-but-cancelled*, with both `relayed_on` and `cancelled_on` set.
  - A crash between send and booking redelivers after the lease lapses (up to 15 s ORDERED,
    2 min CONCURRENT).
  - A booking refused by a hook or listener counts one attempt.
  - Lane and ordering key are stamped at append. Rows not written via `OutboxWriter`, including
    pre-1.3.0 rows, ride `ORDERED`.
  - While 1.2.x and 1.3.0 pods overlap in a rolling upgrade, sends are not duplicated but per-key
    order is not guaranteed.
  - Changesets `004-outbox-claim-lease` and `005-outbox-gauge-and-prune-indexes` are additive.
    They build eight indexes `CONCURRENTLY` (about 2.3 s per million rows), so the consumer's
    startup probe must allow for the first start.
  - New `opentmf.outbox.shutdown-grace` (10 s).
  - Compiled against tmf630-toolkit 3.4.0.
- Updated `opentmf-mockserver`, `opentmf-mockserver-parent` and `opentmf-mockserver-test-support`
  to **2.1.12** (from 2.1.11). **Security:** netty 4.2.18.Final closes CRITICAL CVE-2026-75595 in
  `netty-handler`, and Jackson 3.2.3 closes HIGH CVE-2026-68497 in
  `tools.jackson.core:jackson-databind`, both present in the published 2.1.11 image (2.1.12 image:
  0 HIGH/CRITICAL). Dependency and build-plugin patch bumps otherwise;
  `opentmf-mockserver-test-support` compiles against Spring Framework 6.2.19 / Spring Boot 3.5.16,
  both still `provided`/optional, so consumers keep their own versions.

## [2.1.30] - 2026-09-24

Only one managed version moves (no BOM structure change), so this is a patch of the BOM as an
artifact.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `tmf630-toolkit` | 3.3.0 → **3.4.0** | **None for a service that has not enabled regex** (`opentmf.tmf630.attribute-filtering.regex.enabled` still defaults to `false`, and that gate runs first on every backend). With regex enabled: `.regex`/`.regexi`/Part 6 `=~` on a JPA `@Entity` root answers `200` with the same rows as Mongo/JSONB for the `LIKE`-expressible subset, and `400` naming the subset for anything else (was `400` for every pattern, or a `500` under the compat flag for `^`, `[...]`, `\d`); JSONB `filter=` with `=~` answers rows instead of a `500`. |

### Updated
- Updated `tmf630-toolkit` to **3.4.0** (from 3.3.0). **Regex on JPA roots renders the
  `LIKE`-expressible subset and rejects the rest.** A new translator in `PredicateFactory` (used by
  attribute-side `.regex`/`.regexi`, the Part 1 `%3D~` form and the Part 6 `=~` literal alike)
  renders literal characters (with `%`, `_` and the escape character escaped so they match
  themselves), `\`-escaped metacharacters, `.` → `_`, `.*` and `.*?` → `%`, a leading `^` and a
  trailing `$` as anchors, and the `i` flag as `lower(column) LIKE lower(pattern)`; an unanchored
  side is padded with `%`, so `name.regex=p` means *contains* and `/^p$/` means *equals*, as the
  regex does. Anything outside the subset (`+`, `?` other than in `.*?`, `*` not after `.`, `[ ]`,
  `( )`, `{ }`, `|`, `\d`/`\w`/`\s`/back-references, `^`/`$` away from the ends) is a `400` whose
  message names the supported subset and the JSONB/Mongo escape. Mongo and JSONB keep real regex;
  inside the subset all three backends return identical rows. **Adopter note:** the bump changes
  nothing for a service that has not set `regex.enabled: true` — a test pinning `.regex` →
  `400 "Regex operator is disabled."` stays green; a test that pinned the pre-3.4.0 JPA refusal is
  re-pinned in the same change that enables the operator. **Deprecated:**
  `opentmf.tmf630.attribute-filtering.regex.allow-jpa-like-semantics` is inert (still binds, logs
  one warning asking for its removal; removal is a 4.0.0 item). **Fixed:** `=~` inside a JSONB
  `filter=` now lowers to Postgres `like_regex` (plus `flag "i"`) instead of failing with a
  `BadSqlGrammarException` `500`, gated by `regex.enabled` and accepting only the `i` flag
  (`JsonbJsonPathTranslator` gained a third constructor argument `regexEnabled`; the two-argument
  constructor keeps regex disabled). **Fixed:** under the compat flag (3.0.0 – 3.3.0), a pattern
  with `^`, `[`, `]` or a class escape reached querydsl-jpa's `regexToLike` at JPQL serialization
  and threw an unmapped `QueryException` — a `500` by default; every such pattern is now a `400` at
  parse time, and `%`/`_` typed by the caller match literally on every backend instead of acting
  as SQL wildcards on JPA. **Fixed:** `tmf630-toolkit-attribute-filtering-autoconfigure` ships
  `spring-configuration-metadata.json` again (no release up to 3.3.0 carried metadata for the 20
  `opentmf.tmf630.attribute-filtering.*` properties).

## [2.1.29] - 2026-09-21

Only managed versions move (no BOM structure change), so this is a patch of the BOM as an
artifact, as every release since 2.1.14 — including the ones that carried a library major.

| Library | From → To | Wire-visible effect |
|---|---|---|
| `tmf630-toolkit` | 3.2.2 → **3.3.0** | The paging `Link` header is **omitted** over a size budget (any query-parameter value > 256 chars, or an assembled header > 2048 chars); adopters and their clients must treat `Link` as optional and page by `offset`/`limit` against `X-Total-Count`. A query-parameter value > 2048 chars answers **400** and a query string > 4096 chars answers **414**, before any handler, as TMF `ErrorMessage` bodies. |
| `opentmf-http-clients` | 2.1.8 → **2.2.0** | A bearer token mint is retried once on a transport failure; a mint that still fails throws `BearerTokenTransportException` (was the raw `ResourceAccessException`/reactor error); new counter `opentmf.client.token.fetch{client, outcome}` and one `INFO` per mint. |
| `openid-rbac-security` | 3.2.1 → **3.3.0** | 3.2.2: the typed `503` carries `Retry-After` exactly once, whichever resolver renders it (servlet). 3.3.0: opt-in `jwks` health contributor per issuer (`opentmf.security.jwks.readiness: true`, default off) that joins the `readiness` group so a pod whose keys are unavailable goes NotReady instead of answering 503s, and a NotReady probe triggers one paced background JWKS retry; always-on `opentmf.security.jwks.*` meters when Micrometer is present; the boot line names the JWKS host and route (proxy/direct). |
| `opentmf-outbox-service` | 1.2.0 → **1.2.1** | A consumer **without `spring-kafka`** on the classpath now starts (1.0.0–1.2.0 failed at context start with `NoClassDefFoundError: org/springframework/kafka/core/KafkaTemplate`) and gets the HTTP publisher only; a web-less consumer starts with the Kafka one only. No behaviour change for a consumer that has both; the publisher configurations are not scan candidates, so a consumer whose scan root covers `org.opentmf.outbox` is safe. |

### Updated
- Updated `tmf630-toolkit` to **3.3.0** (from 3.2.2). Fixes a `500` with an empty body and
  `Connection: close` on any paged endpoint given one long query parameter (≥ ~2100 chars): the
  pagination `Link` header echoed the request's full query string in each of its four links, past
  Tomcat's 8 KB response-header buffer, and the application's catch-all handler then failed the
  same way (found by a DAST active scan on 2026-09-17; every adopter with a paged list endpoint was
  exposed). Three layers close it. **Bounded `Link` header:** when any single query-parameter value
  is longer than `opentmf.tmf630.paging.link.max-param-value-length` (default 256), or the
  assembled header would exceed `opentmf.tmf630.paging.link.max-length` (default 2048), the header
  is omitted — never truncated, because a `next` that drops a filter walks a different result set;
  `X-Total-Count`, `X-Result-Count`, `Content-Range` and the status are unchanged, and clients must
  treat `Link` as the SHOULD it is in TMF-630 Part 1 §4.5.1 (new `Tmf630LinkHeaderSettings` record,
  `Tmf630Util.applyLinkHeader(...)` overload; existing overload and `tmfPage(...)` use the
  defaults). **Query-parameter guard** (`opentmf.tmf630.query-limits.*`, `enabled=true`,
  independent of `paging.enabled`): `Tmf630QueryLimitsInterceptor` on every mapping answers **400**
  for a single value longer than `max-param-value-length` (2048) and **414 URI Too Long** for a
  query string longer than `max-query-string-length` (4096), as TMF `ErrorMessage` bodies via
  `Tmf630QueryLimitExceptionHandler`; the defaults reject nothing the filtering module accepts
  today. **`HeadersTooLargeException` recovery:** `Tmf630HeadersTooLargeRecoveryResolver`
  recognises Tomcat's overflow, logs which header overflowed, resets the uncommitted response and
  answers one chunked `500` TMF error body (covers adopter-added headers and raised budgets).
- Updated `opentmf-http-clients` to **2.2.0** (from 2.1.8). Bearer token mints — sync and reactive —
  retry exactly once, immediately, with one `WARN`, on a transport-level failure under the token
  `POST` (a keep-alive connection reused after the peer closed it, a reset, a premature EOF, an I/O
  timeout at the headers or body stage); the JDK HttpClient's own stale-connection retry covers
  `GET`/`HEAD` only. Status errors from the token endpoint and open circuit breakers are not
  retried. **Changed:** a mint that fails after the retry throws `BearerTokenTransportException`
  (`org.opentmf.client.bearer.exception`: `tokenUrl`, `attempts`, cause) instead of the raw
  `RestClientException`/`ResourceAccessException` (sync) or reactor error — not a response
  exception, so the retry utilities never retry it; map it to 503. One `INFO` line per successful
  mint (issuer URL, scope, attempt, duration) and, with a `MeterRegistry` bean, the counter
  `opentmf.client.token.fetch{client=<id>, outcome=ok|retried|failed}` (Prometheus
  `opentmf_client_token_fetch_total`); `TokenFetchListener` / `TokenFetchMeters` for hand-wired
  token clients; `RestClientRegistrar.createTokenService(String, RestClient, ClientProperties)`
  overload (the 2-arg form opts out of the counter). README corrected: only the reactive token
  client retries retryable statuses per `num-retries`. Spring Boot 4.1.1; build tooling bumps.
- Updated `openid-rbac-security` to **3.3.0** (from 3.2.1 — 3.2.2 and 3.3.0 in one step; both
  additive, nothing changes without a decision). **3.3.0 — `jwks` health, behind an opt-in.**
  `opentmf.security.jwks.readiness: true` (default `false`) registers a `jwks` health contributor
  with one component per issuer, read from the same key source the wire answers from: `UP` when a
  set is loaded and fresh; `UP` with `stale: true`, the age and the last failure when refreshes fail
  but the cached set still serves (readiness must not flip while tokens still validate); `DOWN`
  with the issuer, the last failure and since when, exactly when every bearer request from that
  issuer answers `503` (never loaded, or older than the outage TTL). It joins the `readiness` health
  group when Kubernetes probes are enabled (Boot's default), so the pod goes NotReady instead of
  serving `503`s, without touching `management.endpoint.health.group.readiness.include`; Boot's
  `management.health.jwks.enabled` still switches it off. A readiness probe that finds the keys
  unavailable also retries the load in the background (one attempt in flight, paced by the refresh
  interval), so a pod heals while NotReady; the probe never waits on the network. **Metrics, always
  on when Micrometer is present**, per issuer (tag `issuer`): `opentmf.security.jwks.keys`,
  `opentmf.security.jwks.keys.age` (seconds, `NaN` before the first load),
  `opentmf.security.jwks.fetch.failures` (Prometheus `opentmf_security_jwks_keys`,
  `opentmf_security_jwks_keys_age_seconds`, `opentmf_security_jwks_fetch_failures_total`). The boot
  line names the JWKS host and route — `… loaded (2 keys) from idp.example (via proxy
  10.0.0.1:3128)` / `… could not be loaded from … (direct): …` — host only, never a path or query,
  and a URL inside a Nimbus message is reduced to its host in the log and the health details; the
  `503` body still names the issuer alone. `spring-boot-health` and `micrometer-core` are optional
  dependencies; each half of `JwksObservabilityAutoConfiguration` is conditional on its own classes.
  **3.2.2:** the typed `503` shipped `Retry-After`
  twice (`30, 30`) in 3.2.1 when nothing in the application handled `ErrorResponseException` and it
  fell to Spring's default resolver, which copies the exception's headers with `addHeader` and then
  `sendError`s (after which the 3.2.1 collapse-after-rendering never ran). The resolvers now see a
  response on which re-adding a value the header already carries is a no-op, so the wire carries
  each value exactly once whoever renders — a mapper that rebuilds the response without headers,
  Spring's default resolver, the bare fallback, or a resolver that sets its own different value
  (kept). Servlet only.
- Updated `opentmf-outbox-service` to **1.2.1** (from 1.2.0). **Fixed:** a consumer without
  `spring-kafka` on the classpath could not start. `OutboxAutoConfiguration` named `KafkaTemplate` in
  a bean-method signature; the method-level `@ConditionalOnClass` did skip the bean, but Spring
  still introspects the auto-configuration class reflectively to resolve its other factory
  methods, and the missing type threw `NoClassDefFoundError: org/springframework/kafka/core/KafkaTemplate`
  before any context came up (found on the first Kafka-less consumer; consumers that carry Kafka
  were never affected, which is why 1.0.0–1.2.0 never hit it). The Kafka publisher now lives in a
  nested, name-guarded member class (`KafkaPublisherConfiguration`), so a Kafka-less consumer
  starts with the HTTP publisher only and nothing Kafka-typed is linked. **Changed, same reason:**
  the HTTP publisher's guard is name-based and nested too (`HttpPublisherConfiguration`,
  `@ConditionalOnClass(name = "org.springframework.web.client.RestClient")`), so a web-less
  consumer (a pure Kafka relay) also starts; no behaviour change for any consumer that has
  `spring-web`. Neither nested class is `@Configuration` — a stereotype would make it a
  component-scan candidate, and a consumer whose scan root covers `org.opentmf.outbox` would
  register it ahead of the auto-configuration order, where `@ConditionalOnBean(KafkaTemplate)`
  evaluates before `KafkaAutoConfiguration` exists and the publisher silently vanishes; lite
  member classes are processed only through the outer auto-configuration. Compiled against
  `tmf630-toolkit-all` 3.3.0 (was 3.1.1), the line this BOM pins; the dependency stays optional.
  No schema, relay or failure-policy change — 1.2.0's surface stands. `KafkaLessStartupTests`
  pins all of it (a child-first classloader that defines the library classes without the hidden
  package, a signature scan of the outer class, the no-stereotype rule on the nested ones).
  - **Consumer action:** a Kafka-less consumer that worked around this by adding `spring-kafka` and
    excluding `KafkaAutoConfiguration` can drop both at its next touch. Consumers with Kafka pick
    1.2.1 up through the BOM with no behaviour change.

## [2.1.28] - 2026-09-16

### Fixed
- Updated `openid-rbac-security` to **3.2.1** (from 3.2.0 — fix only, no configuration or API
  change). On the servlet stack the typed `503`'s `Retry-After` reached the wire only when the
  application's exception mapper carried the exception's headers through: the library handed
  `JwkSetUnavailableException` to the application's `HandlerExceptionResolver`s first and wrote the
  headers only on the bare fallback path, so a mapper that rebuilds the answer as
  `ResponseEntity.status(body.getStatus()).body(body)` sent the `503` without `Retry-After`. The
  renderer now writes the exception's headers before delegating (a `ResponseEntity` adds its headers
  without resetting those already set) and once more after rendering, so a resolver that copies them
  itself leaves one value. Reactive was already correct.

## [2.1.27] - 2026-09-16

### Updated
- Updated `openid-rbac-security` to **3.2.0** (from 3.1.0 — adopter checklist: the BOM bump and
  nothing else; no new configuration is required and the 3.1.0 status matrix is unchanged). The
  signing keys of every trusted issuer are now fetched **cache-first, off the request path**: the
  JWK set is loaded at startup by a background warm-up (logged by the issuer's configured name,
  never its URL), refreshed in the background ahead of the cache expiry, served stale while
  refreshes fail for up to `outage-ttl`, and refreshed on an unknown key id at most twice per
  interval — after the first successful load no request thread ever performs a fetch again (one
  cache, one refresh thread per issuer, shared by both stacks and both ports). An issuer whose keys
  have never been obtained answers a **typed `503`** with `Retry-After` and a problem body of type
  `urn:opentmf:security:problem:signing-keys-unavailable`, rendered through the application's own
  error rendering like the 3.1.0 404/405 — previously the lazy first-request fetch failed with
  `AuthenticationServiceException`, i.e. the container's 500. A bad or expired token is still 401,
  an unknown issuer is still 401 before any key is looked at, anonymous callers and whitelisted
  paths are unaffected; `JwtService.decodeJwt` throws the same typed `JwkSetUnavailableException`.
  Any service that added an interim filter of its own to render a 503 for this case should remove
  it with the bump, or two responders compete. New `opentmf.security.jwks.*` tuning, every default
  equal to the previous behaviour for a reachable issuer: `cache-ttl` (5m), `outage-ttl` (24h),
  `refresh-interval` (30s), `connect-timeout` / `read-timeout` (JVM defaults, then 30s),
  `on-startup-failure` (`warn` default — boot and serve 503 for that issuer until a refresh
  succeeds; `fail` stops the application when *no* issuer's keys could be loaded). **Proxy honour
  — the one deliberate change for a reachable issuer:** the fetch goes through the per-issuer
  `issuers[].proxy` (or `jwks.proxy` in single-issuer mode), else the JVM proxy properties, else
  the process environment `HTTPS_PROXY`/`HTTP_PROXY` with `NO_PROXY` exclusions (which the JDK
  never reads on its own), else direct. A deployment that exports `HTTPS_PROXY` without listing the
  identity provider's host in `NO_PROXY` fetched the keys *directly* before and goes through the
  proxy from 3.2.0 — set `NO_PROXY` or the per-issuer `proxy` if that is not what you want. The
  reactive fetch now honours the JVM proxy properties and gains a read timeout, and key lookup runs
  on `boundedElastic`, never an event-loop thread. A `classpath:` JWK set inside a fat jar now
  loads (its `jar:` URL used to fail every bearer request with a 500). Source-level:
  `ServletJwtSupport` / `ReactiveJwtSupport` take a `TrustedIssuerKeys` second constructor argument
  (provided by the new `JwksAutoConfiguration`); `ServletResourceRetriever`,
  `ReactiveResourceRetriever` and `ResourceRetrieverSupport` are removed.

## [2.1.26] - 2026-09-15

### Updated
- Updated `openid-rbac-security` to **3.1.0** (from 3.0.0 — **breaking for any consumer relying on
  401/403 for unknown paths, on the `Allow` header of a 405, or still setting
  `unmatched-method-response`**). Every request is now answered by one fixed HTTP-status matrix,
  evaluated before authentication and before the access rules, in this order: **404** when no
  handler serves the path — anonymous *and* authenticated (such a path used to fall to
  `other-endpoints` and answer 401/403; that non-disclosure posture is dropped, and a whitelisted
  prefix with nothing behind it or a path variable carrying a `/` is a 404 too); **405 with no
  `Allow` header** when the path exists but the method is not implemented on it, for every caller
  (3.0.0 answered 401 anonymously and 405 + `Allow` authenticated) and for unknown method names
  such as `PROPFIND`/`BREW` (previously a firewall 400 with Boot's error JSON — the library now
  registers a strict firewall that lets any method name through; a consumer's own firewall bean
  takes precedence); **401** for no or an invalid token; **403** for a valid token without the role.
  The 404/405 bodies are the application's own error rendering: the library raises the exceptions
  Spring raises natively (`NoHandlerFoundException`, `HttpRequestMethodNotSupportedException`;
  `ResponseStatusException`, `MethodNotAllowedException` on reactive) through the application's
  resolvers, so a `@ControllerAdvice`/`ProblemDetail`/TMF-`Error` renderer answers them like
  everything else; without one the application gets Spring's default resolver → the container's
  error page, which in a Boot application is Boot's default error JSON (the same body a permitted
  path gets natively). A handler lookup that fails is left to the access rules, never turned into a
  404 the mappings did not claim. Blacklisted paths are subject to the matrix first (unmapped → 404,
  unimplemented method → 405), so they no longer answer a uniform 403. "The path is served" now
  counts every `HandlerMapping` in dispatcher order — functional routes, resource handlers (a
  static-resource handler claims a path only when the resource resolves, and implements `GET`/`HEAD`
  only) and consumer-registered mappings — not just annotation-based controllers; a request the
  container dispatches to a non-MVC servlet bypasses the matrix. The management port follows the
  same matrix from its own handler mappings: an unexposed actuator path is 404, an unserved method
  405 — alerts keyed on 401/403 from that port need 404/405 added. Plain `OPTIONS` is unchanged in
  effect (401 anonymous; 200 + `Allow` with a valid token). **Removed:**
  `opentmf.security.unmatched-method-response` and its management twin — the matrix is not
  configurable, and a configuration that still sets either **fails at startup** naming the property
  (remove it); the public types `UnmatchedMethodResponse`, `MethodNotAllowedAccessDeniedHandler`,
  `MethodNotAllowedServerAccessDeniedHandler`, `BlacklistDecision`, `ReactiveBlacklistDenial`, and
  `EndpointRules.allowedFor` (replaced by `EndpointRules.answerFor`). Contract tests that pin
  `Allow` on a 405, 401 for an anonymous unimplemented method, or 401/403 for an unknown path must
  be rewritten. The `GET`→`HEAD` coverage and the upper-case method restriction of 3.0.0 are
  unchanged. Build-only tooling bumps; no dependency change in the published artifact.

## [2.1.25] - 2026-09-12

### Updated
- Updated `tmf630-toolkit` to **3.2.2** (from 3.1.1 — 3.2.0 to 3.2.2 in one step; additive API,
  plus one behavioural tightening on sorting). 3.2.0 adds `@Tmf630PassThrough({"version"})`: a
  handler names exact query parameters that are not entity properties (a mandatory `version`
  selector, a derived `state`), and both filter terminals (`@QuerydslPredicate`,
  `@Tmf630JsonbFilter`) leave them alone instead of answering 400 under
  `on-unknown-field: REJECT`. It is honoured on an API interface method as well as on the
  implementation, matches exact names only (`version.eq` is still a filter key) and has no global
  switch. **Behaviour change — a correct request can now fail:** on a handler that binds a filter
  root (`@QuerydslPredicate(root = X)` or `@Tmf630JsonbFilter(root = X)`), a plain `sort=` key must
  name a declared field of `X`, resolved exactly like a filter key, so **sorting on a getter-only
  (derived) property that Spring Data accepted now answers 400** with no typo involved. Unknown or
  mistyped keys answer **400** too (*"Unknown sort property"*), where JPA used to fail with a 500
  through a service's catch-all and Mongo/JSONB silently ignored them. Check which sort keys your
  clients send before rolling out, or declare a `TmfSortKeyValidator` bean of your own
  (e.g. `TmfSortKeyValidator.NONE`) to opt out. Handlers without a filter root, and correlated
  sort terms (`field[key=value].leaf`, JsonPath), are unchanged. No source break: the new
  `Tmf630FilterParser` / `Tmf630JsonbClauseBuilder` overloads and resolver constructors are
  additive. 3.2.1 removes regular-expression backtracking from JSONB `filter=` wrapper recognition
  (a crafted `$[?(...)]` / `length() == N` value with a long whitespace run could burn CPU on the
  request thread, bounded by the container's URL-length limit; the accepted grammar is unchanged),
  and a positional `[N]` in a correlated sort term containing a line break is now rejected with a
  message naming the real problem (still 400). 3.2.2 repairs three errors in the published
  Javadoc (a heading out of sequence, an unescaped `<…>`, a dead link); no code changed.
- Updated `opentmf-cadenzaflow` to **1.3.0** (from 1.2.3 — **breaking for any deployment that
  activates a Spring profile**). The image no longer supplies security defaults to a deployment:
  the whole `opentmf.security` block (issuer, `user-claim`, both ACLs) and the role-bearing
  actuator settings now live only under a `standalone` profile, activated through
  `spring.profiles.default: standalone`. Set `SPRING_PROFILES_ACTIVE` to anything and the image
  contributes **nothing** to those properties — supply your own. With neither
  `opentmf.security.jwk-set-uri` nor `opentmf.security.issuers` present the service refuses to
  start: the safe direction, but a **boot-time** failure that no render-time gate sees, so bring up
  one instance before trusting a green pipeline. Through 1.2.3 a deployment that mounted no
  security block silently inherited the image's ACL, written in role names that meant nothing to
  it, which could leave `/actuator`, `/actuator/metrics` and `/actuator/loggers` answering
  **200 anonymously** on the management port. A bare `docker run` keeps its defaults with one
  exception: **anonymous log-level writes are closed**. A tokenless
  `POST /actuator/loggers/<logger>` used to answer 204 and change the level; reading a level now
  needs a valid token and changing one needs `admin`, so scripts that change log levels on the
  management port without credentials stop working. `/actuator/env` values stay masked for a
  deployment (Spring Boot's `show-values: never` until it opts in), and `/actuator/info` left the
  standalone whitelist.

## [2.1.24] - 2026-09-08

### Updated
- Updated `opentmf-api-clients` to **3.0.0** (major — one breaking signature on the reactive
  surface). Adds an **entity view** on both surfaces: `client.entity()` returns a `TmfEntityClient` /
  `ReactiveTmfEntityClient` whose verbs answer `ResponseEntity<...>` / `Mono<ResponseEntity<...>>`,
  so `Location`, `ETag` and custom `X-*` headers are readable on the success path; `sub(...)`
  composes with it, and untyped `delete` now returns `ResponseEntity<Void>` instead of discarding
  the status. **Breaking:** reactive `listPaged*` returns `Mono<TmfPage<List<R>>>` instead of
  `Mono<TmfPage<Flux<R>>>` — a body `Flux` inside a page was a single-subscription live stream that
  left the connection undrained when only metadata was read; migrate `flatMapMany(TmfPage::getContent)`
  to `flatMapIterable(TmfPage::getContent)` (see the library's MIGRATION.md). **Fixed:** an
  `AuthType.NONE` client threw `Authorization token must not be empty.` before any request reached
  the network; it now sends no `Authorization` header. Conversely a BEARER/BASIC client whose token
  service returns a blank token now fails locally instead of collecting a remote 401.
- Updated `opentmf-cadenzaflow` to **1.2.3** (from 1.1.5 — 1.2.0, 1.2.1, 1.2.2 and 1.2.3 in one
  step; there was no 1.1.6). **Every deployment on 1.2.1 or earlier should move**, for two reasons
  that are not about features. 1.2.2 fixes a `logback-spring.xml` that left the root logger with an
  **empty appender list** on every release from 1.0.0 through 1.2.1 — the service started, served
  traffic and reported healthy while writing **no application logs at all**, unless a file was
  mounted via `LOGGING_CONFIG`; the appender is now chosen by plain variable substitution
  (`LOGGING_APPENDER`, defaulting to console). 1.2.1 moves embedded Tomcat to 11.0.25 via explicit
  `dependencyManagement` overrides, closing three CRITICAL findings including **CVE-2026-65182**
  (a security-constraint bypass) that no Boot GA pins a fix for yet. 1.2.2 and 1.2.3 also repair
  log masking for values reached through a URL-encoded request line — `Basic` and opaque bearer
  credentials leaked in full, and an encoded `+` exposed MSISDNs and card numbers verbatim.
  1.2.0 adds the incident-operations surface under `/engine-rest/extensions/incident*` (a grouped
  report across a root BPMN's whole call tree that counts each failure once, one-call bulk retry of
  a group, and a TMF-630-paged incident list) plus a published `docs/openapi.yaml` unioning the
  engine's API with this service's additions. It also picks up `openid-rbac-security` 3.0.0, whose
  405 behaviour reaches only the actuator endpoints — Jersey-served `/engine-rest/**` paths are
  invisible to the method resolver, so engine 401/403 answers are unchanged — plus CadenzaFlow
  engine 1.2.3 and Spring Boot 4.1.1.

## [2.1.23] - 2026-08-31

### Updated
- Updated `openid-rbac-security` to **3.0.0** (major — read before upgrading). A `GET` access rule
  now also covers `HEAD` on the same path with the same roles, so a `HEAD` probe that previously
  fell through to `other-endpoints` now carries that rule's roles (401/403 where it used to be
  served). A denied request for a method the application does not implement answers **405** with an
  `Allow` header instead of 403, governed by the new `unmatched-method-response` (default
  `method-not-allowed`; set `deny` to restore the old uniform 403); a plain `OPTIONS` on a served
  path answers 200 + `Allow`. **Breaking:** `secure-endpoints[].method` / `allowed-endpoints[].method`
  now accept only `GET`, `POST`, `PUT`, `PATCH`, `DELETE` in upper case — a `HEAD`/`OPTIONS`/`TRACE`
  entry, or a lower-case value, fails startup. Delete `HEAD` entries (a `GET` rule covers them) and
  replace `OPTIONS` entries with real CORS configuration. Spring Boot 4.1.1.

## [2.1.22] - 2026-08-27

### Updated
- Updated `opentmf-outbox-service` to 1.2.0 (additive throughout — a 1.0.0 or 1.1.0 consumer
  upgrades unchanged). Adds a **per-publisher failure policy**: `OutboxPublisher` gains default
  `maxAttempts(event)`, `backoff(event, attempt)` and `onExhausted(event)` → `PARK` (default) or
  `DROP`, so the resolved publisher — not the library-wide setting — books every failure. A
  publisher throws the new `TerminalOutboxException` to reach the exhaustion outcome immediately.
  Parking is now recorded by an explicit `parked_on` stamp, and the relay's claim predicate reads
  that stamp instead of bounding on the attempt count, so per-publisher budgets are honoured by the
  claim itself. Adds a private per-row `reference` (`OutboxAppend.withReference`, filterable on the
  ops list) that is never forwarded to the wire — `headers` is the wire, `reference` is private —
  and promotes `OutboxHeaders` to public API, since the idempotency-key format is a cross-service
  contract. Adds `GET /ops/outbox/state/{state}`, with the `/ops` surface answering 404/409/400
  through Spring's `ErrorResponse` contract. Onboarding a pre-library `outbox` table is now owned
  by the library: `001`/`002` are `MARK_RAN`-guarded when the table or its columns already exist and
  `003-outbox-policy-reference-onboarding` adds every missing column with `add column if not
  exists`, so recorded checksums are unchanged. Ships consumer-conformance ITs.
  - **Fixed:** the HTTP publisher appended a stored header that collided with a relay header
    (`x-event-type` went out twice); it now replaces the colliding value.
  - **Consumer action:** a global exception handler that swallows Spring's `ErrorResponse` turns the
    `/ops` 404/409/400 into a generic 500 — adopt the dnms-template `GlobalExceptionMapper` fix
    (PR #12) in the same release as this upgrade. Test fixtures that seed parked rows must now set
    `parkedOn`; attempts alone no longer park a row.
  - **Upgrade note:** a row parked under 1.1.0 has no `parked_on` stamp, so it becomes claimable
    again on upgrade and parks with the stamp on its next failure.

## [2.1.21] - 2026-08-27

### Updated
- Updated `opentmf-outbox-service` to 1.1.0 (purely additive — a 1.0.0 consumer upgrades unchanged).
  Adds a **scheduled-send hold**: `OutboxWriter.append(OutboxAppend)` accepts a `release_at` instant
  that is frozen at write time, so an effect is not delivered before it and delivery-retry backoff
  never moves it. Adds **cancellation of an unreleased effect** via
  `OutboxMaintenanceService.cancel(id)` and `POST /ops/outbox/{id}/cancel`, recorded as
  `cancelled_on`; if the relay has already claimed the row, the claim wins the race against a
  concurrent cancel. Liquibase changeset `002-outbox-hold-and-cancel` adds the two nullable columns
  and auto-applies on next start.

## [2.1.20] - 2026-08-26

### Added
- Added `opentmf-outbox-service` 1.0.0 (`org.opentmf.util:opentmf-outbox-service`) — transactional
  outbox pattern as a Spring Boot starter, using the client application's JDBC datasource and
  Kafka/HTTP infrastructure. The business transaction writes its state change and one outbox row in
  the same local transaction; an in-service relay then delivers the event at-least-once, so
  "state changed AND the platform heard it" never has a crash window. The library auto-configures
  itself when a JPA `DataSource` is present and owns a single `OUTBOX` table created by its bundled
  Liquibase changelog, which consumers include by reference. Kafka, web, and `tmf630-toolkit-all`
  are optional dependencies, so the delivery transport and the `/ops` query surface are opt-in.

## [2.1.19] - 2026-08-25

### Updated
- Updated `camunda7-test-framework` to 2.1.0 (chaos toolkit, engine clock control and scripted
  task outcomes; Spring Boot 4.1.1 clears 15 transitive HIGH/CRITICAL CVEs. `VariableUtil` is now
  `final` — code that instantiated or subclassed it no longer compiles).

## [2.1.18] - 2026-08-20

### Added
- Added `opentmf-cadenzaflow` 1.1.5 (`org.opentmf.cadenzaflow:opentmf-cadenzaflow`) — a Spring Boot 4
  microservice embedding CadenzaFlow CE, the maintained Camunda 7 fork, with Spin, Keycloak OpenID
  auth, and `openid-rbac-security`. Like `opentmf-camunda7`, this is a **deployable service** rather
  than a library: the normal way to consume it is the published image
  (`ghcr.io/opentmf/opentmf-cadenzaflow:<version>`, plus `-aws` and `-azure` flavours). The BOM
  manages its version so the coordinate is pinnable from one place.

### Updated
- Updated `opentmf-api-clients` to 2.1.0 (sub-resource path support: new `sub(template, vars...)`
  on both `TmfClient` and `ReactiveTmfClient` returns a derived client scoped to a nested path,
  so every existing verb works against it unchanged — e.g.
  `orderClient.sub("/{orderId}/action/{action}/item", orderId, action).get(itemId, Item.class)`.
  Path variables are strictly encoded and arity is validated eagerly. Adds the immutable
  `SubResourcePath` value type plus `UriBuilderUtil` overloads. **Source-compatibility note:**
  direct callers of `UriBuilderUtil.buildUriWithId(server, endpoint, id, null)` passing a null
  literal must now cast it to `(TmfRequestContext)` because of the new overload; binary
  compatibility and the typed clients' public API are unaffected).
- Updated `opentmf-http-clients` to 2.1.8 (build now enforces exact toolchain versions — JDK 17.x
  and Maven 3.9.x — instead of minimums; a consumer-facing no-op, source builds only).

## [2.1.17] - 2026-08-10

### Updated
- Updated `tmf630-toolkit` to 3.1.1 (Adds JSONB URL-binding bridge: `@Tmf630JsonbFilter`, 
  plus, migrates JSONB module to Jackson 3).
- Updated `opentmf-http-clients` to 2.1.7 (W3C trace-context propagation on outbound calls).
- Updated `opentmf-db-lock-service` to 2.2.2 (PostgreSQL: no more ACCESS EXCLUSIVE table lock on every startup)

## [2.1.16] - 2026-08-05

### Updated
- Updated `openid-rbac-security` to 2.3.0 (multi-issuer resource-server support via
  `opentmf.security.issuers`, each entry with its own JWK set / claim mapping / optional
  audience; opt-in — existing single-issuer config unchanged; Spring Boot 4.1.0).
- Updated `opentmf-http-clients` to 2.1.6 (transport-level Apache retry removed — retry
  policy is now solely owned by `executeWithRetry` / `WebClientUtil.retry`, so all three
  backends behave identically; `Retry-After` honoured as a floor, bounded by new
  `max-retry-after`; response headers and `Content-Type` charset carried through to
  error handling).
- Updated `tmf630-toolkit` to 3.0.1 (`.regex` / LIKE-family now accept polymorphic
  `Object` / `Serializable` fields on Mongo and JSONB backends; JPA still rejects and
  points at `@Tmf630JsonbBacked` as the escape).
- Updated `opentmf-mockserver` to 2.1.11 (Docker image coordinate restored to
  `ghcr.io/opentmf/opentmf-mockserver` — after the repo rename to
  `opentmf-mockserver-parent`, the 2.1.10 image published to the `-parent` path;
  Maven artifacts are unchanged from 2.1.10).

## [2.1.15] - 2026-07-30

### Fixed
- Updated `opentmf-http-clients` to 2.1.5 — fixes an `HttpClientRegistry` regression
  shipped in 2.1.4 that broke ApplicationContext startup on any classpath without
  reactor-netty (a synthetic registry method exposed a reactor-netty type, so Spring's
  bean introspection failed with `NoClassDefFoundError`). Sync-only apps that adopted
  2.1.14 should upgrade.

## [2.1.14] - 2026-07-30

### Added
- Added `opentmf-errors` 1.0.0 — shared error-code catalog with `opentmf-errors-core`
  (registry contract + seed catalog + generated OAS 3.1 components) and
  `opentmf-errors-spring` (ProblemDetail and TMF-style renderers).

### Updated
- Updated `tmf630-toolkit` to **3.0.0** (major): JPA positional `[N]` filter with
  `@OrderColumn`, multi-hop correlated sort with `min()`/`max()` aggregators, and
  entity versioning per TMF-630 Part 4 §2. Repo split adds new sub-modules
  `tmf630-toolkit-jpa-correlated-sort`, `tmf630-toolkit-jsonb`, and
  `tmf630-toolkit-mongo-split-collection`.
- Updated `openid-rbac-security` to 2.2.0 (pluggable 401/403 response handlers via
  bean-presence; fixes ineffective servlet management-port security shipped in 2.1.0).
- Updated `opentmf-http-clients` to 2.1.4 (new `HttpClientRegistry` for programmatic
  runtime lifecycle; optional resilience4j circuit-breaker / bulkhead / time-limiter
  integration; Apache pool micrometer gauges).
- Updated `opentmf-mockserver` to 2.1.10 (repo is now multi-module under
  `opentmf-mockserver-parent`; adds the new `opentmf-mockserver-test-support` module
  — fluent JUnit 5 harness with TMF/OIDC/stub builders and JVM-shared MockServer mode).
- Updated `camunda7-bpmn-sync-service` to 2.1.1 (single configurable
  `resource-location` for BPMN + DMN files; fixes 2.1.0 startup failure when
  `classpath:dmn/` is absent).

## [2.1.13] - 2026-07-24

### Updated
- Updated `tmf630-toolkit` to 2.1.5 (several further TMF630 compliancy improvements).
- Updated `opentmf-mockserver` to 2.1.8 (fixes: Rare concurrent cache update issues under heavy load).
- Updated `opentmf-camunda7` to 24.0.6 (fixes a GraalJS polyglot-context memory leak in
  JavaScript script tasks — contexts are now closed per evaluation; Spring Boot 3.5.16,
  GraalJS 25.1.3, Docker images on Eclipse Temurin JRE 25).
- Updated `camunda7-bpmn-sync-service` to 2.1.0 (DMN deployment support, and Multi tenancy deployment support)

## [2.1.12] - 2026-06-26

### Updated
- Updated `opentmf-db-lock-library` to 2.2.1 (dynamically removes stale locks).
- Updated `opentmf-mockserver` to 2.1.6 (external token validation enhancements, + idempotency-key handling)

## [2.1.11] - 2026-06-10

### Updated
- Updated `tmf630-toolkit` to 2.1.3 (JSONPath sort terms now accept coercion (num() / str() / date()) and aggregator (min() / max()) wrappers).

## [2.1.10] - 2026-06-03

### Updated
- Updated `tmf630-toolkit` to 2.1.2 (Fixes multi-term Mongo correlated sort failing with "parallel arrays").

## [2.1.9] - 2026-06-01

### Updated
- Updated `camunda7-incident-logger` to 2.0.1 (Migrates to cibseven 2.2.0).
- Updated `opentmf-mockserver` to 2.1.4 (Adds dynamic PUT callback).
- Updated `camunda7-test-framework` to 2.0.2 (Migrates to cibseven 2.2.0 and boot-4 starters, removing the previous bridge classes).
- Updated `opentmf-api-clients` to 2.0.9 (Adds PUT methods to TmfClient implementations).

## [2.1.8] - 2026-05-18

### Fixed
- Updated `opentmf-api-clients` to 2.0.8.
  - Fix double percent-encoding of resource path segments when UriBuilderUtil.withContext(...) or UriBuilderUtil.withPagination(...) is applied to a URI that already contains an encoded {id} (typically TMF composite keys like Spec:(version=1))

## [2.1.7] - 2026-05-16

### Fixed
- Updated `tmf630-toolkit` to 2.1.1.
  - Mongo correlated-sort executor now places rows with null / missing sort keys last regardless of direction.

## [2.1.6] - 2026-05-11

### Updated
- Updated `tmf630-toolkit` to 2.1.0.
  - Comma-separated value lists are now accepted for the multi-value attribute-filter operators .in, .nin, and .between.
  - JSON Path filter grammar now supports the unary negation form `[?(!@.field)]`
  - Simple-rich correlated sort now accepts the outer coercion wrapper form
  - New setting `opentmf.tmf630.attribute-filtering.on-unknown-json-path-field` (default IGNORE).

## [2.1.5] - 2026-05-11

### Updated
- Updated `opentmf-v4-api` to 4.1.1 (regeneration with the new version of openapi-multi-generator, and per-TMF api submodules from `*.10` to `*.11`).
- Updated `opentmf-v4-models` to 4.1.1 (regeneration with the new version of openapi-multi-generator, and per-TMF model submodules from `*.10` to `*.11`).
- Updated `dnext-v4-models` to 2.12.1 (Adds Snapshot API on product/service/resource inventories, `pointOfNoReturnIFOC`/`pointOfNoChange` on orders, `completionCallback` on cancel-orders, `extensions` on resource shapes, and with the release of the new openapi-multi-generator, fixes the datatypes that were set as String because the generator didn't follow `oneOf` previously).
- Updated `opentmf-api-clients` to 2.0.7 (supports multiple-add-objects through `patchCollections` methods).
- Updated `opentmf-commons` to 2.2.0 (starts accepting unicode alphabetical characters in `@SafeText`, makes `@SafeQuery` deprecated, introduces `@SafeUrl` and optimizations).
- Updated `opentmf-mockserver` to 2.1.3 (adds multi-jsonPatch add statements).

## [2.1.4] - 2026-05-06

### Fixed
- Updated tmf630-toolkit to 2.0.2 (Fixes filter coexistence with rich sort variations)

## [2.1.3] - 2026-05-05

### Added
- Added the new library tmf630-toolkit-mongo-aggregation version 2.0.1.

### Changed
- Updated tmf630-toolkit to 2.0.1 (Correlated sort for MongoDB + TMF630 syntax shorthand)

## [2.1.2] - 2026-04-27

### Added
- Added the new library auditor-aware version 3.0.0. It replaces now obsoleted auditor-aware-jpa 2.0.0 library.

## [2.1.1] - 2026-04-25

### Updated
- Updated openid-rbac-security version to 2.1.0. (Adds management server security configuration as well).

## [2.1.0] - 2026-04-23

### Updated
- Updated opentmf-db-lock-service version to 2.2.0. (Adds multi-db support).

## [2.0.9] - 2026-04-20

### Fixed
- Updated dnext-catalog-sync-service to 2.0.4. (Adds `Accept` headers).

### Updated
- Updated opentmf-db-lock-service to 2.1.0 (Enhances `@UsingClusterLock` so that the success condition can be specified)

## [2.0.8] - 2026-04-16

### Fixed
- Updated opentmf-http-clients to 2.1.3 (Fixes Content-Type header during token retrieval when Content-Type already exists in the fixed-headers).
- Updated opentmf-api-clients to 2.0.6 (Started setting `Accept: application/json` if the `Accept` header is not set via fixed-headers or in TmfRequestContext)

## [2.0.7] - 2026-04-14

### Fixed
- Updated opentmf-api-clients to 2.0.5 (re-adds the missed fixed-headers from the old library)

## [2.0.6] - 2026-04-14

### Fixed
- Updated camunda7-test-framework to 2.0.1 (fixes JerseyApplicationPath registration)

## [2.0.5] - 2026-04-06

### Fixed
- opentmf-http-clients updated to 2.1.2 (Fixes logbook configuration timing issue)

### Changed
- opentmf-api-clients updated to 2.0.3 (starts using opentmf-http-clients 2.1.2)

## [2.0.4] - 2026-04-06

### Fixed

- opentmf-api-clients updated to 2.0.3 (All four auto-configuration classes refactored from constructor-based bean registration to static BeanDefinitionRegistryPostProcessor pattern. This fixes the "Ghost Configuration" problem in Spring Boot 4 where auto-configuration classes that only register beans in their constructor are never instantiated if no @Bean method output is requested by the dependency graph.)

## [2.0.3] - 2026-04-06

### Changed

- opentmf-api-clients updated to 2.0.2 (Ensures autoconfiguration to run after opentmf-http-clients)

## [2.0.2] - 2026-03-30

### Changed

- opentmf-http-clients updated to 2.0.1 (Fixes scope:pom in the started artifacts).
- opentmf-api-clients updated to 2.0.1 (Starts using the newly released opentmf-http-clients)

## [2.0.1] - 2026-03-30

### Changed

- dnext-catalog-sync-service updated to 2.0.3 (Starts synchronizing product catalog endpoints too).

## [2.0.0] - 2026-03-28

**Backward Incompatible** — targets Spring Boot 4.x and Jackson 3.x.

### Added

- Added opentmf-json-patch for JSON Patch (RFC 6902) support
- Added opentmf-v4-api with generated model interfaces for 80+ TMF v4 specifications
- Added opentmf-http-clients with REST and reactive HTTP client support and cached bearer-token handling
- Added opentmf-api-clients with REST and reactive TMF-630 compliant API clients
- Expanded opentmf-v4-models from 25 to 85 per-TMF module versions
- Added dnext-v4-models, a complete set of models generated from DNext swaggers covering every available DNext microservice

### Changed

- All libraries upgraded to their 2.x versions for Spring Boot 4.x and Jackson 3.x compatibility

### Removed

- Removed opentmf-web-clients (replaced by opentmf-http-clients)
- Removed opentmf-clients-base (replaced by opentmf-api-clients)
- Removed opentmf-v4-clients (no direct replacement, but easy client bean generation via opentmf-api-clients)
- Removed dnext-opentmf-v4-models (replaced by dnext-v4-models)

## [1.4.9] - 2026-03-20

### Changed

- Updated `opentmf-clients-base` to 1.1.8 (Does not try to set Content-Type on post operations, if the header already exists).
- Updated `opentmf-v4-clients` and its submodules to 1.1.8 (Starts using the new opentmf-clients-base).

## [1.4.8] - 2026-03-20

### Changed

- Updated `dnext-catalog-sync-service` to 1.1.1 (Context-aware resourceSpecification endpoints)
- Updated `tmf630-toolkit` and its submodules to 1.0.7 (Better error messages for invalid dates and reduces noise in the logs).
- Updated `opentmf-clients-base` to 1.1.7 (Does not try to set Content-Type on patch operations, if the header already exists).
- Updated `opentmf-v4-clients` and its submodules to 1.1.7 (Starts using the new opentmf-clients-base).

## [1.4.7] - 2026-03-11

### Changed

- Updated tmf630-toolkit to 1.0.6 (new `@Tmf630Result` annotation)
- Updated opentmf-camunda7 to 24.0.3 (Separate docker image that supports AWS IAM)
- Updated opentmf-clients-base to 1.1.6 (Fix: Enforces jakarta validations for all client configurations)
- Updated opentmf-v4-clients to 1.1.6 (starts using 1.1.6 of opentmf-clients-base)

## [1.4.6] - 2026-03-03

### Fixed

- Updated tmf630-toolkit to 1.0.5. It adds offset, limit, and fields to the reserved parameter set to prevent 400 Bad Request when `onUnknownField=REJECT` and request contains offset, limit, and/or fields. 

## [1.4.5] - 2026-03-03

### Changed

- Updated tmf630-toolkit to 1.0.4 (enhances enum handling)
- Updated camunda7-test-framework to 1.0.8 (adds withCount/withExecutionConsumer builder methods)

## [1.4.4]

### Fixed

- Updated tmf630-toolkit to 1.0.3 (fixes a bug in the `sort=` parameter handling)

## [1.4.3]

### Fixed

- Updated tmf630-toolkit to 1.0.2 (fixes deep nested key parsing and enables default .eq match)

## [1.4.2]

### Added

- Updated tmf630-toolkit to 1.0.1 (adds `filter=` JsonPath support both for JPA and MongoDB)

## [1.4.1]

### Added

- Added tmf630-toolkit artifacts

## [1.4.0]

### Changed

- Updated camunda7-test-framework to 1.0.7 (enhances support for more task types that can receive a correlation message)

## [1.3.9]

### Changed

- Updated openid-rbac-security to 1.1.1 (includes fallback user claims support)
- Updated auditor-aware-jpa to 1.0.5 (fixes potential NPE in auditor-aware providers when authentication.getName() returns null)

## [1.3.8]

### Fixed

- Updated opentmf-commons to 1.0.7 (fixes reading from the classpath by using the current thread's classloader)

## [1.3.7]

### Changed

- Updated opentmf-mockserver to 1.1.1
- Updated opentmf-camunda7 to 24.0.2
- Updated opentmf-clients-base to 1.1.5
- Updated opentmf-v4-clients to 1.1.5

## [1.3.6]

### Changed

- Updated camunda-incident-logger to 1.0.4 (camunda 7.24 upgrade)
- Updated camunda7-test-framework to 1.0.6 (camunda 7.24 upgrade)
- Updated opentmf-camunda7 to 24.0.0 (camunda 7.24 upgrade)
- Updated opentmf-mockserver to 1.0.7 (fixes encoded path parsing)

## [1.3.5]

### Changed

- Updated opentmf-clients-base to 1.1.3 (fixes default error handling)
- Updated opentmf-v4-clients to 1.1.3 (uses the new opentmf-clients-base)
- Updated opentmf-db-lock-service to 1.0.9 (adds a new method isLocked(LockType))
- Updated auditor-aware-jpa to 1.0.4 (marks createdOn and createdBy fields as not updatable)

## [1.3.4]

### Fixed

- Updated opentmf-clients-base to 1.1.3 (fixes default error handling)
- Updated opentmf-v4-clients to 1.1.3 (uses the new opentmf-clients-base)

## [1.3.3]

### Fixed

- Updated camunda7-bpmn-sync-service from 1.1.1 to 1.1.3 (fixes resource name read issue)
- Updated opentmf-mockserver from 1.0.2 to 1.0.6 (fixes versioned entity handling)

### Changed

- Updated opentmf-camunda7 from 23.0.0 to 23.0.2 (single sign-on support added for OpenID auth)

## [1.3.2]

### Changed

- Updated opentmf-commons to 1.0.6 (numeric values allowed in OffsetDateTime deserialization)
- Updated opentmf-clients-base to 1.1.2 (better error handling for non-json content or no content)

## [1.3.1]

### Changed

- Updated dnext-catalog-sync-service to 1.1.0

## [1.3.0]

### Changed

- Initial open-source version, replacing pia with opentmf

## [1.2.7]

**Backward Incompatible**

### Changed

- Updated tmf-clients-base to 1.1.0
- Updated tmf-v4-clients to 1.1.1

## [1.2.6]

### Changed

- Updated tmf-clients-base to 1.0.5
- Updated tmf-v4-clients to 1.1.0

## [1.2.5]

### Added

- Updated dnext-tmf-v4-models to 1.0.9 (adds DNextProductOffering with the extended field "rules")

## [1.2.4]

### Added

- Updated camunda-7-test-framework to 1.0.3 (adds the ability to use set listeners for each and every task, not only receive tasks)

## [1.2.3]

### Added

- Updated pia-web-clients to 1.0.9 (adds the ability to use mutual TLS authentication)

## [1.2.2]

### Added

- Updated tmf-v4-utils to 1.0.4 (adds validateOrder method to ServiceOrderUtil)

## [1.2.1]

### Changed

- Updated dnext-tmf-v4-models to 1.0.8

## [1.2.0]

### Changed

- Updated dnext-tmf-v4-models to 1.0.7

## [1.1.9]

### Changed

- Updated auditor-aware-jpa to 1.0.2
- Updated pia-commons to 1.0.2

## [1.1.8]

### Changed

- Updated pia-security to 1.0.9

## [1.1.7]

### Changed

- Updated pia-commons to 1.0.1
- Updated dnext-tmf-v4-models to 1.0.6

## [1.1.6]

### Changed

- Updated pia-bpmn-sync-service to 1.1.0
- Updated pia-catalog-sync-service to 1.0.8

## [1.1.5]

### Changed

- Updated pia-security to 1.0.8

## [1.1.4]

### Changed

- Updated pia-web-clients to 1.0.8 (fewer dependencies for the reactive WebClient)
- Updated pia-bpmn-sync-service, pia-catalog-sync-service, pia-web-clients, tmf-clients-base, tmf-v4-clients
- Corrected the link from tmf-clients-base to pia-web-clients in pia-libraries.png

## [1.1.3]

### Changed

- Updated pia-bpmn-sync-service to 1.0.8

## [1.1.2]

### Changed

- Updated dynamic-mock-expectations to 1.0.1
- Updated pia-db-lock-service to 1.0.7
- Updated pia-bpmn-sync-service to 1.0.7
- Updated pia-catalog-sync-service to 1.0.6

## [1.1.1]

### Added

- Introduced auditor-aware-jpa
- Added dnext-tmf-633-model to dnext-tmf-v4-models

### Changed

- Updated pia-security to 1.0.7
- Updated pia-camunda-7 to 22.0.6

## [1.1.0]

### Changed

- Updated many library versions to their latest

### Fixed

- Fixed quoteClientProvider bean name

## [1.0.9]

### Added

- Added tmf-681 v4 model and tmf-client

### Changed

- Updated dnext tmf v4 models and tmf v4 utils

## [1.0.8]

### Changed

- Updated pia-security from 1.0.3 to 1.0.5
- Updated pia-db-lock-service from 1.0.4 to 1.0.5
- Updated pia-bpmn-sync-service from 1.0.4 to 1.0.5
- Updated pia-catalog-sync-service from 1.0.3 to 1.0.4

## [1.0.7]

### Changed

- Updated dnext-tmf-v4-models versions

## [1.0.6]

### Changed

- Updated pia-web-clients to 1.0.5
- Updated pia-db-lock-service to 1.0.3
- Updated pia-bpmn-sync-service to 1.0.3
- Updated pia-catalog-sync-service to 1.0.2
- Updated tmf-clients-base to 1.0.2
- Updated tmf-v4-clients to 1.0.4

## [1.0.5]

### Changed

- Updated pia-security to 1.0.3
- Updated pia-camunda-7 to 22.0.2 (to use pia-security 1.0.3)

## [1.0.0 - 1.0.4]

### Added

- Initial releases

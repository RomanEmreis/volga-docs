# Migration

The guides describe the current release, **0.18**. This page lists what changes when you upgrade, newest release first. Each release separates two kinds of change:

* **Does not compile**: the compiler finds every place for you, and the message usually names the fix.
* **Compiles, answers differently**: nothing flags these, so search your code, tests and clients for them.

To upgrade across several releases, read every section between your version and the current one. Releases before 0.10 are in the [CHANGELOG](https://github.com/RomanEmreis/volga/blob/main/CHANGELOG.md). The [agent skill](/volga-docs/en/agent-skill.html) carries the same notes, so a coding agent can do the upgrade for you.

## 0.18.0

Stricter defaults for uploads, trusted proxies, the `[tls]` section and rate limiters. This is a security release too: upgrade if clients you do not trust reach the server. Nothing stops compiling.

**Compiles, answers differently:**

* `File::save()`, `Field::save()` and `Multipart::save_all()` answer `409` if the file already exists. Before, they replaced it. To replace a file, call `save_as()` with a path you choose. See [Where `save()` Puts the File](/volga-docs/en/requests-responses/files.html#where-save-puts-the-file).
* `Multipart::save_all()` skips the fields without a file name. Before, it saved text fields as files too. If you need them, go over the fields with `next_field()`.
* An upload is written to a temporary file in the same folder and then moved, so the application needs permission to create files there. `save_as()` replaces a symbolic link itself and does not keep the permissions of the old file. See [When an Upload Fails](/volga-docs/en/requests-responses/files.html#when-an-upload-fails).
* `with_trusted_proxies()` reads only `X-Forwarded-For` from a proxy given as an IP address. Before, it preferred `Forwarded`, so a client behind a proxy that does not write that header could send its own and get around a `by::ip()` limit. If your proxy writes `Forwarded`, name it with `TrustedProxy::forwarded(ip)`; otherwise all its clients share one limit. See [Behind a Proxy](/volga-docs/en/middleware-infrastructure/rate-limiting.html#behind-a-proxy).
* The keys that the `by` helpers extract are hashed with a secret, random in each process by default. Before, a client could find an address or a name with the same key as another client and use up its limit. If processes share the store of a limiter, for example in Redis, set the same `with_rate_limit_secret()` in all of them. The keys already in the store are not used any more. See [A Common Secret](/volga-docs/en/middleware-infrastructure/rate-limiting.html#a-common-secret).
* The `[tls]` section of a configuration file overrides only the keys it contains. Before, it replaced all the TLS settings made in code, so a section without `client_auth` turned client authentication off. An unknown key in the section stops the application at startup. See [Settings Made in Code](/volga-docs/en/middleware-infrastructure/config-files.html#settings-made-in-code).
* An open WebSocket counts towards `with_max_connections()` over HTTP/1.1. Before, it was not counted after the upgrade. Raise the limit if the app keeps many of them open. See [Connection Limit](/volga-docs/en/protocols-realtime/ws.html#connection-limit).
* A `ValidationError` holds 100 failures at most.
* An I/O error at the end of an upload, such as a full disk, is no longer answered `400`.

## 0.17.1

A security release: upgrade if clients you do not trust reach the server. Nothing stops compiling.

**Compiles, answers differently:**

* A CORS preflight about a route without a policy is answered `405`, or by the `OPTIONS` route mapped on that path. Before, it ran the handler of the method it asked about, so a preflight for `DELETE` deleted. See [CORS on Unmatched Requests](/volga-docs/en/middleware-infrastructure/cors.html#cors-on-unmatched-requests).
* A rate limiter keeps the state of a client until its limit has recovered. Before, a token bucket and a GCRA limiter dropped it after an idle minute, so `Gcra::new(0.01, 1)`, one request per 100 seconds, let one through every 61, and a short `with_eviction()` did the same to every algorithm. A slow limit is enforced now, so its clients may see more `429`: check that its numbers are the ones you mean. See [Eviction](/volga-docs/en/middleware-infrastructure/rate-limiting.html#eviction).
* `by::ip()` behind `with_trusted_proxies()` reads all the lines of `Forwarded` and `X-Forwarded-For`, takes an address with a port, and falls back to the proxy's address at an element it cannot read. Before, it read the first line alone, which the client may have written, and all the clients of a proxy that writes ports shared one limit. See [Behind a Proxy](/volga-docs/en/middleware-infrastructure/rate-limiting.html#behind-a-proxy).
* Connections to the port of the [HTTPS redirection](/volga-docs/en/protocols-realtime/https.html#https-redirection) count towards `with_max_connections()` and have the header read timeout. Raise the limit if the app comes close to it.
* An algorithm in `Accept-Encoding` whose q-value is not a number from 0 to 1 is ignored, so `gzip;q=5` alone is answered `406`. A header such as `gzip;` no longer panics.
* Routes on one path for methods `http::Method` has no constant for, such as `QUERY` and `PURGE`, are separate. Before, the second one replaced the first together with its middleware, and answered any other such method, which is a `405` now.
* The OpenAPI document describes inputs it used to leave out or get wrong: enums, newtypes, `char`, and types that check their value, such as `Uuid`. A `serde_json::Value` is any value instead of an object. Regenerate the clients built from the document, and update the tests that compare it. See [What Is Inferred](/volga-docs/en/middleware-infrastructure/openapi.html#what-is-inferred).

**New:** `OpenApiSchema::one_of()` and `with_enum()` [describe an enum by hand](/volga-docs/en/middleware-infrastructure/openapi.html#enums-serde-reads-as-any-value). A body or query type may contain itself with the `openapi` feature on; mapping such a route used to abort the process. The server goes on accepting connections after an error to accept one, such as running out of file descriptors, where it used to stop.

## 0.17.0

The server checks `Host`, the static file server evaluates every precondition and serves ranges, and `http` 1.6 refuses non-ASCII header values given as strings. Nothing stops compiling.

**Compiles, answers differently:**

* An HTTP/1.1 request without `Host`, with more than one `Host` header, or with a `Host` that is empty or holds a userinfo, a path, whitespace or a non-ASCII byte is answered `400` before any middleware runs. Check clients that are not browsers or common HTTP libraries, such as health checks written against a raw socket or embedded devices. [`without_host_validation()`](/volga-docs/en/protocols-realtime/http.html#the-host-header), or `host_validation = false` in `[server]`, turns the check off. The HTTPS redirection port also answers `400` to a `Host` whose host is empty, such as `:8080`.
* The static file server answers `412` when `If-Match` or `If-Unmodified-Since` fails; it ignored both. Its tags are weak, so `If-Match` with a file's `ETag` fails: send `*`, or the date in `If-Unmodified-Since`. `If-None-Match: *` is answered `304` for a file that exists.
* The static file server answers a `GET` for one byte range with `206`, and one past the end of the file with `416`, and serves every file with `Accept-Ranges: bytes` and a `Content-Length`. See [Range Requests](/volga-docs/en/middleware-infrastructure/static-files.html#range-requests).
* The compression middleware drops `Range` and `If-Range` from a request whose response it re-encodes, so the client is sent the whole compressed body. A response negotiated as `identity` keeps `Content-Length` and `Accept-Ranges`, which the middleware used to remove.
* Volga requires `http` 1.6, whose string conversions refuse non-ASCII. A header value given as a string, in the list of a response macro, through `try_insert_raw_header` or as `Header::try_from(&str)`, fails on such text where 0.16 sent it. Search for header values built from user input or from text in other languages; encode them, or build the value with `HeaderValue::from_bytes`. See [Writing Response Headers](/volga-docs/en/requests-responses/headers.html#writing-response-headers).
* `with_protocols()` of a WebSocket connection selects the first of its protocols that the client offers. Before, a protocol after the first was compared only with some of the client's values, so a protocol both sides support could be missed.

**New:** [`file!` with a `RangeRequest`](/volga-docs/en/requests-responses/files.html#ranges) answers ranges; [slots](/volga-docs/en/advanced-patterns/di.html#slots), `add_scoped_slot::<T>()` and `Slot<T>`, replace a hand-written `OnceLock` scoped service; [static files under a prefix with a parameter](/volga-docs/en/middleware-infrastructure/static-files.html#a-parameter-in-the-prefix), `app.group("/{tenant}", ..)`, which used to be refused at startup; [`with_max_local_streams()`](/volga-docs/en/protocols-realtime/http.html#http-2-streams-in-the-connection-s-task), experimental, runs HTTP/2 streams in their connection's task; [`TestServer::graceful_shutdown()`](/volga-docs/en/reliability-observability/testing.html#testing-the-shutdown) tests the shutdown itself, while `shutdown()` stops the server at once, as it always did.

## 0.16.0

New defaults for connections, and a `CancellationToken` of its own for each request. Nothing stops compiling.

**Compiles, answers differently:**

* The [header read timeout](/volga-docs/en/protocols-realtime/http.html#header-read-timeout) is 30 seconds by default. A client that takes longer to send the head of a request, or to finish a TLS handshake, is disconnected, and an HTTP/1 keep-alive connection idle for 30 seconds is closed. If a proxy or a connection pool keeps idle connections to the server for longer, keep its idle timeout below 30 seconds or raise the server's. `with_header_read_timeout(Limit::Unlimited)`, or `header_read_timeout_secs = 0`, turns it off.
* [`TCP_NODELAY`](/volga-docs/en/protocols-realtime/http.html#tcp-nodelay) is on: a small write goes out as it is made instead of waiting to be coalesced with the next one. `without_no_delay()` turns it off.
* The listener `run()` creates [queues 1024 connections](/volga-docs/en/protocols-realtime/http.html#connection-queue) instead of 128, within the kernel's limit. `with_backlog(128)` restores the old length.
* A request's [`CancellationToken`](/volga-docs/en/reliability-observability/cancellation.html#when-the-token-is-cancelled) is its own, cancelled when the request is dropped before it is answered, as on an HTTP/2 stream reset. Before, it was its connection's and fired only when the connection failed. Work that has to finish even when the client gives up takes a token of its own.
* The TLS server and `volga-oauth-client` use the aws-lc-rs crypto provider whatever the process default is. A build that compiles both rustls providers no longer panics with "no process-level CryptoProvider available", and an application that installed ring as the process default no longer has Volga run on it.

**New:** `without_no_delay()` and `with_backlog()`. A DI factory that breaks the [factory rules](/volga-docs/en/advanced-patterns/di.html#factory-rules) fails with an error that states them.

## 0.15.2

A security release. Upgrade if text from clients goes into server-sent events.

**Compiles, answers differently:**

* `sse::Message` splits `data`, `append` and `comment` at `\r` and `\r\n` as well as at `\n`, and cuts `event` and `id` at their first line break. Before, a `\r` in `data`, or any line break in `event`, `id` or a comment, started another field, so text from a client could set the type, the id or more data of an event. A trailing newline on an `id` or an `event`, as from `format!` or a file, is dropped. A `\r\n` in `data` is sent as `\n`, which a client reads the same, but a test comparing the bytes of such an event sees the change. See [Line Breaks in a Value](/volga-docs/en/protocols-realtime/sse.html#line-breaks-in-a-value).
* With a subscriber that records `TRACE`, the `request` span is entered only while its request is polled. Before, events of other tasks that ran on the same worker while the request waited were reported inside its span.

**New:** the [Scalar API Reference](/volga-docs/en/middleware-infrastructure/openapi.html#choosing-the-ui) as the OpenAPI UI, selected with `with_ui_kind()`, and [`with_ui_assets_url()`](/volga-docs/en/middleware-infrastructure/openapi.html#serving-the-ui-without-a-cdn) to serve the UI's files yourself. [`with_slow_poll_warning()`](/volga-docs/en/reliability-observability/tracing.html#finding-blocking-requests) logs a request that holds a runtime worker without yielding.

## 0.15.1

A security release. Upgrade if file names or request bodies come from untrusted clients.

**Compiles, answers differently:**

* `File::save`, `Field::save` and `save_all` keep only the part of the client's file name after the last `/` or `\`, and answer `400` when nothing usable is left. Before, they joined the folder with the name as sent, so `filename="../../x"` wrote outside the folder and an absolute name replaced it. `save_as` is unchanged.
* `file!` escapes the file name in `Content-Disposition`. Before, it wrote the name as is, so a name such as `a"; filename="evil.exe` chose what the browser saved the file as. `file!` also takes a `String` name now, and [`ContentDisposition::attachment()`](/volga-docs/en/requests-responses/files.html) builds the same header for other responses.
* A compressed request body that is not a valid stream answers `400` instead of `500`. A Brotli stream with a window over 16 MiB, or a zstd frame with a window over 8 MiB, answers `400` too: before, a body of a few bytes could make the server allocate a gigabyte.
* An empty HMAC secret panics in `DecodingKey::from_secret`, as it already did in `from_env` and `from_file`. Use `try_from_secret` to get an error instead.
* A JWT whose header lists a critical extension (`crit`) that Volga does not know answers `401`.

**New:** [`with_header_read_timeout()`](/volga-docs/en/protocols-realtime/http.html#header-read-timeout) and `header_read_timeout_secs` in the config file. The timeout is off by default.

## 0.15.0

Custom extractors get one trait, and Volga's own rejections become errors.

**Does not compile:**

* A custom extractor implements [`FromRequestHead`](/volga-docs/en/advanced-patterns/custom-extractors.html). `FromRequest` and `FromRequestRef` are sealed, and `FromRequestParts` and `FromContainer` are removed. An impl of `FromRequestRef` becomes `impl FromRequestHead`, and its `dependencies` move with it.
* A handler cannot take two body extractors, an argument after `HttpRequest`, or positional parameters next to `Path<T>`. These used to fail on every request. The error appears in `cargo build`, not in `cargo check`.
* A custom `FromPathArg` type is read through `Path<T>`: `|Path(id): Path<OrderId>|` instead of `|id: OrderId|`. Built-in types such as `u64`, `String` and `Uuid` are still taken bare.
* `ClientIp`, `Path<T>`, `NamedPath<T>`, `ShutdownHandle` and other extractors no longer implement `TryFrom<&Extensions>`. Read them with `req.extract::<ClientIp>()`.
* `HttpRequestMut::into_parts()` and `from_parts()` are deprecated, which is an error under `-D warnings`. Replace the body with [`map_body()`](/volga-docs/en/middleware-infrastructure/middleware.html#replacing-the-body) or `try_map_body()`.

**Compiles, answers differently:**

* The router's `404` and `405`, the `400`/`401`/`403` of `authorize`, the `429` of rate limiting, the `403`/`404` of static files and the `406` of compression are errors now. They reach [`map_err` and `map_problem`](/volga-docs/en/reliability-observability/errors.html#errors-volga-produces-itself), and `map_ok` no longer sees them.
* A scoped `map_err` or `map_problem` covers its whole route or group, whatever order it was registered in. Before, `.filter(..).map_problem()` left the filter's rejection to the application's handler.
* A request without a required `Header<T>` answers `400` instead of `404`.
* CORS headers are added to error responses as well, not only to successful ones.

**New:** `tap_req` takes extractors after `HttpRequestMut`, with or without the `di` feature. Before, it took only `Dc<T>`, and only with `di`. `Error::with_header()` adds a header that survives any error handler.

## 0.14.1

Renames to one naming rule. The old names still compile, with a deprecation warning, and behave the same.

* `Route::cache_control()` and `RouteGroup::cache_control()` → `with_cache_control()`.
* `App::use_problem_details()` → `App::map_problem()`.
* `ValidPath<T>` → `ValidNamedPath<T>`, because it validates a `NamedPath<T>`, not a `Path<T>`.

**New:** a `set_X(config)` method next to every `with_X(closure)` that builds a config: `set_bearer_auth`, `set_oauth`, `set_cache_control`, `set_http2_limits`, `set_decompression_limits`. It takes a config built elsewhere, for example in a helper shared by the application and its tests.

## 0.14.0

**Does not compile:**

* `Dc<T>` no longer implements `DerefMut`. A write through it, such as `counter.hits += 1`, changed a private copy that no other request saw, and now fails with `E0594` or `E0596`. Move the state behind a `Mutex`, an `RwLock` or an atomic inside the service, or take `Dc::cloned()` where a private copy is what the handler meant.

**Compiles, answers differently:**

* `App::run()` does not start when a handler or middleware takes `Dc<T>` of a type nobody registered, and names the type. Before, the app started and that route answered `500` on every request.
* `map_*` panics when a handler reads more path parameters than its route declares. Before, the route answered `500` on every request.
* A filter that returns `false` answers with the message `Request rejected by filter`. Before, it said `Validation: One or more request parameters are incorrect`, also for requests to paths that do not exist.
* A body over the limit answers with the message `request body is larger than the limit` through every reader. `Json<T>` and `Form<T>` no longer put `JSON parsing error` or `Form Data parsing error` in front of it.

**New:** `map_ws` and `map_msg` hand their handler the parameters of its route, and a handler taking `HttpRequest` sees them too.

## 0.13.x

**0.13.3, compiles, answers differently.** All of it is bearer authentication:

* The first `with_alg()` replaces the default `HS256`, and later calls add to the list. `.with_alg(Algorithm::HS512)` alone no longer accepts `HS256` tokens: name both while clients move over.
* `BearerTokenService::encode` signs with the first algorithm from `with_alg`, not always with `HS256`.
* A key that does not fit the configured algorithms stops `App::run()` with an error that names the key and the algorithms.
* `with_iss()` makes the `iss` claim required, so a token without it answers `401`.

**0.13.2, new:** [`OAuthConfig::with_jwks_uri()`](/volga-docs/en/security-access/oauth.html) and `DecodingKey::from_jwk()`.

**0.13.1, compiles, answers differently:**

* A body over the limit answers `413 Content Too Large` instead of `400`.
* A `Content-Length` over the limit fails the first read, before any of the body arrives.
* New: [body limits per group and per route](/volga-docs/en/requests-responses/body.html#per-route-group-and-per-route).

**0.13.0, compiles, answers differently:**

* The router decodes the path once, and every extractor reads the decoded value: `John%20Doe` arrives as `John Doe`. Remove any decoding of your own, or a value with a literal `%` gets decoded twice.
* A malformed escape answers `400` before routing.
* A literal segment or group prefix written with a percent-escape panics at registration. Write its text instead: `"/docs v1"`, not `"/docs%20v1"`.

**0.13.0, does not compile:** a custom type is a path parameter only through [`FromPathArg`](/volga-docs/en/getting-started/route-params.html#parameters-of-your-own-types). Implementing `FromStr` is not enough.

## 0.12.0

A handler's `Err` is an error, not a second kind of response.

**Compiles, answers differently:**

* `Err(String)` and other strings answer `500` instead of `200`. Nothing flags it, so search for such handlers and give each error a status: `Err((StatusCode::NOT_FOUND, "not found"))`.
* `Err(StatusCode)` and `Err(Problem)` keep their status but reach `map_err`. `Err(StatusCode)` answers with its canonical reason instead of an empty body.

**Does not compile:**

* `Err(HttpResponse)`, `Err(Json<T>)` and other response types. Return the response as `Ok`, or return an error and attach the body with `Error::with_response()`.
* A type with its own `From<T> for Error` cannot be a handler's `Err` until that `From` becomes an [`IntoError`](/volga-docs/en/reliability-observability/errors.html#error-types-of-your-own) impl. If both exist, the compiler reports `E0119`: delete the `From`.
* A filter's `Err` must be `Error` or implement `IntoError`; a plain `std::error::Error` is not enough.

All of it applies to `map_err`, `map_fallback`, `with`, `map_ok` and filters as well.

## 0.11.x

**0.11.0, does not compile:** only calls that spell out handler generics with a turbofish. Every handler trait gained a marker parameter, so add a trailing `_`. See [Handler generics](/volga-docs/en/reference/handler-generics.html).

**0.11.0, compiles, answers differently:** connections still open when the shutdown timeout expires are closed, and their `CancellationToken` is cancelled. `Json<T>` goes out over a WebSocket as a text frame instead of a binary one.

**0.11.1:** the static-files fallback is a `GET` route, so another method answers `405`, and it no longer takes the application's `map_fallback` slot.

## 0.10.x

**0.10.1, compiles, answers differently:**

* A rejected bearer token answers `401` instead of `403`, and a malformed one `401` instead of `400`. Anything that reads `403` as "this token cannot be refreshed", such as a test, a client's refresh trigger or an alert, has to read `401` instead.
* `App::run()` checks the DI container and refuses to start on a cycle or a missing registration.

**0.10.0, does not compile:** `map_static_assets()` is renamed to `use_static_assets()`, because it registers no route. `App::without_implicit_head()` and `FromRawRequest` are removed.

**0.10.0, compiles, answers differently:**

* A group's middleware reaches every route of the group, wherever the route is registered. A route mapped above its group's `authorize` or `token_bucket` used to escape it, and now answers `401`, `403` or `429` where it answered `200`.
* Global middleware, rate limiting included, runs for requests that match no route.
* `HEAD` goes through the `GET` route and its middleware, so a health check over `HEAD` on an authorized route answers `401`.
* A static file answers before a route with the same path.

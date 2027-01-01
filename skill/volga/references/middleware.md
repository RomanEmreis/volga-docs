# Middleware and built-in infrastructure

Everything here needs the `middleware` feature (included in `full`).

## The pipeline

Five hooks, all registrable on the `App`, a `RouteGroup` or a single
`Route`. The most specific registration wins for `map_err`; the rest
compose outward-in. Every closure hook takes extractors of the head after
its first argument — `with`, `filter`, `map_ok`, `map_err` and, since
0.15.0, `tap_req` — whatever the features.

| Method | Sees | Use it for |
|---|---|---|
| `wrap` | `HttpContext` + `NextFn`, body included | compression, encoding, anything needing the raw body |
| `with` | extractors + `Next`, no body | 80% of cases — DI, headers, timing, short-circuiting |
| `attach` | a type implementing `Middleware` | reusable, configurable middleware |
| `filter` | extractors, returns `bool` / `Result<(), E>` | validation and access checks |
| `tap_req` | `HttpRequestMut` + extractors | mutate the request before the handler, replace its body |
| `map_ok` | `HttpResponse` + extractors | augment a successful response — not an error, volga's own `401` / `404` / `429` included (0.15.0) |
| `map_err` | `Error` + extractors | turn an error into a response; on a route or group it covers the whole scope, whatever the order (0.15.0) |

### `with` — the default choice

<!-- snippet: skip -->
```rust
use volga::{App, di::Dc, middleware::Next};

app.with(|cache: Dc<Cache>, next: Next| async move {
    // before the handler
    let response = next.await;
    // after the handler
    response
});
```

Not awaiting `next` short-circuits the pipeline:

```rust
app.with(|_next| async { status!(503, "draining") });
```

### `wrap` — full context including the body

<!-- snippet: skip -->
```rust
use volga::middleware::{HttpContext, NextFn};

app.wrap(|ctx, next| async move {
    let started = std::time::Instant::now();
    let response = next(ctx).await;
    tracing::info!(elapsed = ?started.elapsed(), "handled");
    response
});
```

Inside `wrap` there is no extractor injection — resolve dependencies from
the context: `ctx.resolve::<T>()` (needs `T: Clone`) or
`ctx.resolve_shared::<T>()` (gives `Arc<T>`).

### Unmatched requests reach global middleware

Since 0.10.0 routing's three outcomes — the matched route, the fallback,
and a `405` with its `Allow` header — all travel through the **global**
chain. Before that, a request nothing matched skipped the pipeline
entirely: no `wrap`, no `with`, no CORS headers, no compression, and **no
rate limiting** — a global `use_token_bucket(by::ip())` was bypassed
completely by asking for a path that does not exist.

Three consequences:

* A short-circuiting global middleware (`filter`, an early-returning
  `with`, `authorize`) now decides unmatched requests too — a global
  authorizer answers `401` where the router used to answer `404`.
* A global rate limiter **counts** unmatched requests, so a budget sized
  against the service's own routes is spent sooner than before.
* The per-request scope exists for them, so `ClientIp`,
  `CancellationToken`, `Config<T>`, `HostEnv` and `Dc<T>` work in a
  fallback handler.

`ctx.matched_route()` is `true` only when routing matched an endpoint, and
answers the same at every layer:

<!-- snippet: skip -->
```rust
app.wrap(|ctx, next| async move {
    if !ctx.matched_route() {
        return next(ctx).await;      // nothing to meter here
    }
    next(ctx).await
});
```

Per-route and per-group middleware are unaffected — those belong to a route
that by definition matched.

### `attach` — reusable middleware as a type

<!-- snippet: skip -->
```rust
use std::time::Duration;
use volga::{HttpResult, middleware::{HttpContext, Middleware, NextFn}};

struct Timeout { duration: Duration }

impl Middleware for Timeout {
    fn call(&self, ctx: HttpContext, next: NextFn) -> impl Future<Output = HttpResult> + Send + 'static {
        let duration = self.duration;
        async move {
            tokio::time::sleep(duration).await;
            next(ctx).await
        }
    }
}

app.attach(Timeout { duration: Duration::from_secs(1) });

app.map_get("/slow", handler)
    .attach(Timeout { duration: Duration::from_secs(5) });
```

`attach` also takes closures, but then the argument types must be spelled
out: `|ctx: HttpContext, next: NextFn| async move { next(ctx).await }`.

The same parameterized style exists for the other hooks — implement
`Filter`, `TapReq`, `MapOk`, `MapErr` or `With` on your own type and pass it
to the matching method. CORS, JWT auth and rate limiting are themselves
built this way.

### `filter`, `tap_req`, `map_ok`

```rust
use volga::{App, Path, HttpRequestMut, HttpResponse, HttpResult, error::Error, headers::headers};

headers! { (CustomHeader, "x-custom") }

app.group("/positive", |g| {
    g.filter(|Path((x, y)): Path<(i32, i32)>| async move { x >= 0 && y >= 0 });
    g.map_get("/sum/{x}/{y}", |x: i32, y: i32| async move { x + y });
});

app.map_get("/sum/{x}/{y}", |x: i32, y: i32| async move { x + y })
    .tap_req(add_req_header)
    .map_ok(add_resp_header);

async fn add_req_header(mut req: HttpRequestMut) -> Result<HttpRequestMut, Error> {
    req.try_insert_header::<CustomHeader>("value")?;
    Ok(req)
}

async fn add_resp_header(mut resp: HttpResponse) -> HttpResult {
    resp.try_insert_header::<CustomHeader>("value")?;
    Ok(resp)
}
```

Write `map_ok` bodies as **named functions**, not inline closures. A
closure ending in `Ok(resp)` gives the compiler no way to infer the error
type — `type annotations needed ... cannot infer type of the type parameter
E`. The return type on a named function settles it. `tap_req` takes
`Result<HttpRequestMut, Error>` only, so a closure ending in `Ok(req)` infers.

#### `tap_req`: extractors and the body (0.15.0)

`tap_req` reads its extractors before the closure runs, so they describe
the request as it arrives. A failing extractor answers instead of the
closure.

```rust
use volga::{App, HttpBody, HttpRequestMut, Query, error::Error, headers::headers};
use http_body_util::BodyExt;
use serde::Deserialize;

headers! { (Locale, "x-locale") }

#[derive(Deserialize)]
struct Lang { lang: String }

app.tap_req(|mut req: HttpRequestMut, q: Query<Lang>| {
    req.try_insert_header::<Locale>(q.lang.as_str())?;
    Ok(req)
});

// replace the body: a decoder volga does not have
app.tap_req(|req: HttpRequestMut| req.try_map_body(decode));

// read it first, e.g. to check a signature, then put the bytes back
app.tap_req(|req: HttpRequestMut| async move {
    req.try_map_body_async(|body| async move {
        let bytes = body.collect().await?.to_bytes();
        Ok(HttpBody::full(bytes))
    })
    .await
});

fn decode(body: HttpBody) -> Result<HttpBody, Error> { Ok(body) }
```

* `map_body` / `try_map_body` / `try_map_body_async` keep the new body
  under the request's body limit (`413` past it) and leave the headers as
  they are — `remove_header` a stale `Content-Length` / `Content-Encoding`.
* `HttpRequestMut::into_parts` / `from_parts` are deprecated: they handed
  out the request's extensions, volga's per-request state included.

Header mutation methods return `&mut Self` since 0.9.0, and
`append_header` is infallible.

#### What a filter returns

`bool`, `()`, `FilterResult` or `Result<(), E>`, where `E` is `Error` or
implements `IntoError` — the same bound as a handler's `Err`. A refused
request goes to the error handler:

| Verdict | Answer |
|---|---|
| `false`, `FilterResult::err()` | `400`, `Request rejected by filter` (0.14.0+; before: `Validation: One or more request parameters are incorrect`) |
| `Err` with a status — `Error`, `StatusCode`, `(StatusCode, E)`, `io::Error` (by kind), `OAuthError`, `ValidationError`, `Problem`, your `IntoError` type | that status (0.12.0+) |
| `Err` of a string or `Box<dyn Error + Send + Sync>` | `400` with the message — unlike a handler, where it is `500` |

```rust
use volga::{headers::HttpHeaders, http::StatusCode};

app.filter(|headers: HttpHeaders| match headers.get_raw("x-api-key") {
    Some(_) => Ok(()),
    None => Err((StatusCode::UNAUTHORIZED, "missing API key")),
});
```

An `Error` returned from a filter keeps its instance and its
`with_response` body; `FilterResult::with_error(e)` takes the same types as
`Err(e)`. Since 0.12.0 a type that is only `std::error::Error` —
`ParseIntError`, `anyhow::Error` — no longer compiles as a filter's `Err`:
`.map_err(|e| (StatusCode::BAD_REQUEST, e))`.

Since 0.11.0 `filter`, `tap_req`, `map_ok` and `map_err` also take a
**synchronous** `fn` or closure returning its verdict, request or response
directly — on `App`, `Route` and `RouteGroup`:

```rust
use volga::{App, HttpResponse, HttpResult, headers::{HttpHeaders, headers}};

headers! { (Tag, "x-tag") }

app.filter(|headers: HttpHeaders| headers.get_raw("x-api-key").is_some());

app.map_get("/sum/{x}/{y}", |x: i32, y: i32| x + y)
    .map_ok(tag);

fn tag(mut resp: HttpResponse) -> HttpResult {
    resp.try_insert_header::<Tag>("sync")?;
    Ok(resp)
}
```

The same inference rule holds: give a synchronous `map_ok` / `tap_req` a
named `fn` with a return type. `with`, `wrap` and `attach` stay
**async-only** — they exist to await `next`.

## CORS

Configure, then activate, then scope. Skipping any step is a silent or
panicking failure.

```rust
use volga::{App, http::Method};

let mut app = App::new()
    .with_cors(|cors| cors
        .with_origins(["https://example.com"])
        .with_headers(["content-type", "authorization"])
        .with_methods([Method::GET, Method::POST])
        .with_credentials());          // no argument

app.use_cors();                        // required; panics if nothing was configured
```

* An **unnamed** policy is the default policy and applies everywhere.
* A **named** policy (`cors.with_name("api")`) applies only where
  `cors_with("api")` is called on a route or group — routes without it emit
  no CORS headers at all, with no warning.
* `disable_cors()` opts a route or group out of the default policy.
* Since 0.10.0 a `404` and a `405` carry the policy's headers, and since
  0.15.0 every error passing the CORS middleware does — a handler's `Err`,
  an extractor's `400`, a `401`, a `413` — as error headers. A
  **preflight** is still answered `204` only for a route that exists;
  everything else falls through and picks the headers up on the way out.
* A preflight about a route **without a policy** (`disable_cors()`, or no
  `cors_with()` and no default policy) is routed as any other `OPTIONS`
  request: to the `OPTIONS` route on that path, or `405`. Before 0.17.1 it
  ran the handler of the method it asked about.
* A group's policy does not reach the static files that group serves — the
  application's does.
* `with_credentials()` cannot be combined with `with_any_origin()`,
  `with_any_header()` or `with_any_method()` — `use_cors()` panics on that
  combination.

## Compression and decompression

Features: `compression-full` / `decompression-full`, or the per-algorithm
`compression-brotli`, `-gzip`, `-zstd` (and the `decompression-*` twins).
Brotli, gzip, deflate and zstd are supported.

```rust
app.use_compression();     // honours Accept-Encoding, sets Content-Encoding
app.use_decompression();   // honours Content-Encoding on the request
```

An unsupported `Accept-Encoding` answers `406` — an error, with `Vary` and
`Accept-Encoding` as error headers, so `map_err` shapes it (0.15.0); an
unsupported `Content-Encoding` answers `415`. A decoder volga does not have
goes into a `tap_req` with `try_map_body`. `with_compression(...)` /
`with_decompression(...)` configure them, and
`with_decompression_limits(...)` bounds a decompressed body — set it when
accepting compressed uploads from untrusted clients. Since 0.14.1
`set_decompression_limits(limits)` installs limits built elsewhere.

Since 0.15.1 a body that is not a valid stream of its `Content-Encoding`
(garbage, cut short) answers `400` with `Decompression error:
InvalidCompressedBody` — most such bodies answered `500` before — and a
limit's `413` keeps its status. The window a stream declares is bounded
before any output: Brotli to RFC 7932 (16 MiB; a large-window stream is
`400`), zstd to 8 MiB (RFC 9659; a larger window is `400`). zstd stays
within 8 MiB up to level 19; `--ultra` levels 20 to 22 and `--long` do not, so
clients must not compress request bodies with them.

Since 0.17.0 compression drops `Range` and `If-Range` from a request whose
response it re-encodes, so the client gets the whole compressed body
(`200`); an `identity` response keeps `Content-Length` and `Accept-Ranges`,
which it used to remove, and a `206` passes through.

An algorithm in `Accept-Encoding` whose q-value is not a number from 0 to 1
is ignored (0.17.1), so `gzip;q=5` alone answers `406`. Before, a header
such as `gzip;` panicked.

## Static files (feature `static-files`)

```rust
use volga::App;

let mut app = App::new()
    .with_host_env(|env| env
        .with_content_root("/static")
        .with_fallback_file("404.html"));

app.use_compression();     // files are compressed
app.use_cors();            // files carry the CORS headers
app.use_static_files();    // = use_static_assets() + map_fallback_to_file()
```

Since 0.10.0 this is **middleware, not routing**. `map_static_assets()` is
renamed `use_static_assets()` — nothing is mapped any more — and it answers
`GET` and `HEAD` for everything under the content root, with `/` serving the
index file, at any depth. The fallback is only wired if a fallback file was
configured — pointing it at `index.html` is the SPA setup.
`with_files_listing()` enables directory browsing; leave it off in
production.

What follows from the mount being middleware:

* **Where you call it is where it sits.** Register it after
  `use_compression()` and `use_cors()`, before anything that should not run
  for a request answered from disk.
* **A file answers before a route does.** A `GET`/`HEAD` naming a file on
  disk is served even where a route was mapped for the same path. Any other
  method falls through to routing.
* **Nothing reaches the router**, so no route is shadowed, none of it shows
  up in the route listing or an OpenAPI spec, and `use_static_assets()`
  beside `map_get("/{id}", ..)` now works.
* **`static-files` implies `middleware`.**

Mount under a group prefix to keep files to one part of the URL space —
`app.group("/static", |g| g.use_static_files())`. Since 0.17.0 the prefix
may carry a parameter: `group("/{tenant}", ..)` serves one content root for
every value (`/acme/app.css` -> `app.css`), the group's `filter` /
`authorize` read it through `Path<T>` / `NamedPath<T>` around a file, and
the path parameters there are the prefix's alone. At the top level it claims
every path with a segment, ahead of routes — filter to known tenants or put
a literal in front (`/t/{tenant}`); asset URLs must carry the tenant. A
catch-all prefix (`/files/{*rest}`) is refused with a warning. It is compared with the **decoded** segments of a request, as the router
compares a route's (0.13.0), so write it as its text — `"/docs v1"`, never
`"/docs%20v1"`, which panics at registration.
The group's middleware wraps the files; the group's **CORS policy does
not** — a file is served without a matched route, so the application's
policy applies.

Traversal is refused by construction: a `.`, a `..`, an encoded separator
(`%2F`) or an embedded NUL is declined rather than looked up. A path that
does not decode (`%zz`, `%FF`) is left to the router, which answers `400`
through `map_err` / problem details.

`HostEnv` can also be built standalone (`HostEnv::new("/static")`, then
`set_host_env(env)`) and extracted in handlers and middleware.

### The fallback file (the shell)

Since 0.11.1 the fallback file is served by a `GET` route at the mount's
prefix and `{*path}` below it, resolved like any other route:

* **`GET` and `HEAD` only.** Any other method is `405` with
  `Allow: GET,HEAD` — a mistyped `POST` is refused where it is made instead
  of getting HTML and `200`.
* **A route of yours answers first**, in either registration order; a `GET`
  mapped by hand at one of the shell's positions takes it over.
* **It is not the application's fallback slot.** `map_fallback` and
  `map_fallback_to_file` coexist: the shell answers under the mount's
  prefix, `map_fallback` outside it. Under a root mount the shell covers
  every `GET` path, so `map_fallback` gets nothing — give an API group its
  own `RouteGroup::map_fallback` (the router prefers the deeper prefix).
* **Scoped to its prefix.** `RouteGroup::use_static_files()` serves the
  shell under that group's prefix alone, inside the group's middleware.
* Neither the files nor the shell route are listed at startup or described
  in OpenAPI.

### Caching

A file's `Cache-Control` is chosen by the role its name gives it: **assets**
(content-hashed names) get `max-age=86400, public, immutable`, and the
**shell** (the index and the fallback file) gets `no-cache`. Since 0.9.11
the shell is no longer served `immutable` — it used to be, so a user who
reloaded after a deploy kept yesterday's `index.html` for up to a day.

<!-- snippet: skip -->
```rust
App::new().with_host_env(|env| env
    .with_asset_cache_control(|cc| cc.with_max_age(60 * 60))
    .with_shell_cache_control(|cc| cc.with_no_store()));
```

Read back with `asset_cache_control()` / `shell_cache_control()`; the two
defaults are the `CacheControl::ASSET` / `CacheControl::SHELL` constants,
and `CacheControl::asset()` / `CacheControl::shell()` are the ready header
presets for a handler. `App::with_cache_control` does **not** reach the
static file server.

The `ETag` follows the same split. `ETagSource::Metadata` hashes the file's
length and the whole-second part of its `mtime`; `ETagSource::Content` hashes
the bytes, costing one read per file version (cached, keyed by length,
full-precision `mtime` and the platform's file identity). Assets default to
`Metadata` — they are served `immutable`, so the tag is never consulted —
and since 0.10.1 the shell defaults to `Content`, because two versions of an
`index.html` rewritten by a content-hashed build collide on metadata and the
old tag was answered `304` for changed content. Clients revalidate the shell
once after that upgrade; asset tags are unchanged. Both tags stay **weak**
whatever their source.

<!-- snippet: skip -->
```rust
use volga::headers::ETagSource;

App::new().with_host_env(|env| env
    .with_asset_cache_control(|cc| cc.with_max_age(60))
    .with_asset_etag(ETagSource::Content)   // narrowed ASSET, so tags matter
    .with_shell_etag(ETagSource::Metadata));
```

Narrow `CacheControl::ASSET` and assets start revalidating — that is when
`ETagSource::Content` is worth its read. Getters: `asset_etag()` /
`shell_etag()`.

Preconditions follow RFC 9110 Section 13.2.2 (0.17.0): a failed `If-Match` /
`If-Unmodified-Since` is `412`, then `If-None-Match` / `If-Modified-Since`
are `304`, then `Range`. The tags are weak and `If-Match` compares strongly,
so `If-Match` holds for `*` alone — send the date in `If-Unmodified-Since`;
`If-None-Match: *` is `304` for any existing file.

Ranges (0.17.0): every file carries `Accept-Ranges: bytes` and
`Content-Length`; a `GET` for one range (`bytes=0-1023`, `bytes=1024-`,
`bytes=-512`) is `206` with `Content-Range`, one past the end `416` with
`Content-Range: bytes */<len>`; several ranges, another unit, a bad
`Range`, `HEAD` or an empty file get the whole file, `200`. `If-Range`
holds only for the exact `Last-Modified` date (the weak `ETag` never
matches strongly). For a handler, see the ranged `file!` in
`references/responses.md`.

## Rate limiting (feature `rate-limiting`)

Four algorithms, same three-step shape: define a policy, register it, apply
it.

| Algorithm | Register | Apply globally | Apply per route/group |
|---|---|---|---|
| Token bucket | `with_token_bucket` | `use_token_bucket` | `.token_bucket(..)` |
| Fixed window | `with_fixed_window` | `use_fixed_window` | `.fixed_window(..)` |
| Sliding window | `with_sliding_window` | `use_sliding_window` | `.sliding_window(..)` |
| GCRA | `with_gcra` | `use_gcra` | `.gcra(..)` |

<!-- snippet: skip -->
```rust
use volga::{App, rate_limiting::{by, TokenBucket}};
use std::time::Duration;

let standard = TokenBucket::new(10, 5.0).with_name("standard");     // 10 burst, 5/s
let premium  = TokenBucket::new(100, 50.0)
    .with_name("premium")
    .with_eviction(Duration::from_secs(300));                       // default 60s, or more: see below

let mut app = App::new()
    .with_token_bucket(standard)
    .with_token_bucket(premium);

app.use_token_bucket(by::ip().using("standard"));        // global

app.group("/api", |api| {
    api.token_bucket(by::header("x-api-key").using("premium"));
    api.map_post("/upload", upload);
});
```

Partition keys: `by::ip()`, `by::header("x-api-key")`, `by::query("tenant")`,
`by::path("user_id")`, and `by::user(|claims| claims.sub.as_str())` when
authentication is on. Behind a proxy, register the hops with
`App::with_trusted_proxies` so `by::ip()` sees the real client rather than
the proxy. Since 0.18.0 each proxy is declared with the one header it writes,
and the other is ignored:

<!-- snippet: compile-fragment -->
```rust
use volga::rate_limiting::TrustedProxy;

let app = App::new().with_trusted_proxies([
    TrustedProxy::x_forwarded_for([10, 0, 0, 1]),  // the same as the bare IP address
    TrustedProxy::forwarded([10, 0, 0, 2]),        // RFC 7239
]);
```

Name the header the proxy really writes: a proxy passes the others on as
they are, and a client can put any address in them. Before 0.18.0 the method
took IP addresses only and preferred `Forwarded`. The header is read over all
its lines, from the last address to the first, with or without a port
(0.17.1); an element that cannot be read (`unknown`) makes the request count
as the proxy's. Only `by::ip()` does this: the `ClientIp` extractor is always
the peer.

The state of an idle client is evicted, by default after 60 s (token bucket,
GCRA) or two windows. Since 0.17.1 never before its limit has recovered:
`capacity / refill_rate` seconds, `burst / rate_per_second` seconds, one
fixed window or two sliding ones; a shorter `with_eviction` is raised to
that. A bucket with a refill rate of `0.0` never recovers, so its client is
given a new one after the eviction period: set `with_eviction` to how long
the bucket has to last.

A request over the limit is refused with `429` through the error handler, so
`map_err` / `map_problem` shape it (0.15.0; a plain response before). A
request missing the header or query parameter that `by::header` /
`by::query` names answers `400`.

Registering a policy does not activate it — the matching `use_*` or
per-route call is what applies it.

Since 0.10.0 a **global** limiter also counts requests that match no route,
so a budget sized against the service's own routes is spent sooner than it
used to be. A **group** limiter now reaches every route the group
registered, whatever the order inside the closure.

The default store is an in-memory `DashMap`. For multi-instance
deployments implement `TokenBucketStore` / `FixedWindowStore` /
`SlidingWindowStore` / `GcraStore` and build the limiter with
`TokenBucketRateLimiter::with_store(capacity, rate, store)`. A TTL in such a
store is no shorter than the grace period in the parameters, or a client
gets its limit back early. The `App` policies are always in memory, so apply
such a limiter in a `wrap` middleware:
`limiter.check(by::ip().extract(ctx.request())?)`, with the traits
`RateLimitKey` and `RateLimiter` in scope.

Since 0.18.0 `extract` hashes the value with a secret that is random in each
process, so processes that share a store must set the same one:
`App::with_rate_limit_secret(secret)`, at least 16 bytes (shorter panics),
random and kept out of the source code. The in-memory policies need none.

## Cache-Control

<!-- snippet: skip -->
```rust
let mut app = App::new()
    .with_cache_control(|cc| cc.with_max_age(60).with_public().with_immutable());

app.map_get("/assets/{name}", handler)
    .with_cache_control(|cc| cc.with_max_age(31_536_000).with_immutable());
```

`with_cache_control` is the name on `App`, `RouteGroup` and `Route` since
0.14.1; a route or a group called it `cache_control`, now deprecated.
`App::set_cache_control(CacheControl)` installs a policy built elsewhere.
A route's policy overrides a `Cache-Control` the handler set; the app's
and a group's fill the header only where it is absent.

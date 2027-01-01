---
name: volga
description: Build, review and debug HTTP services in Rust with the volga web framework — routing, extractors, response macros, middleware, dependency injection, JWT/OAuth 2.1 auth, input validation, rate limiting, TLS, WebSockets, SSE, configuration, graceful shutdown and testing. Use whenever Rust code depends on `volga`, whenever the task is to write or change a volga handler, middleware or `App` setup, and when upgrading such code across volga versions.
license: MIT
metadata:
  volga-version: "0.18.0"
  msrv: "1.90"
  edition: "2024"
  docs: "https://romanemreis.github.io/volga-docs/"
  api-reference: "https://docs.rs/volga"
---

# volga — HTTP services in Rust

`volga` is an explicit, composable web framework on top of Tokio and hyper.
An `App` owns the router, the DI container, the middleware pipeline and the
server configuration. Handlers are plain functions or closures, async or
synchronous, whose arguments are extractors and whose return value is
anything that implements `IntoResponse`.

**This skill describes volga 0.18.x.** Most volga code a model has seen is
older. The [Non-negotiables](#non-negotiables) are the places where older
volga, or a guess, looks right and then answers wrong, panics at startup or
rejects every request in production. Read them before writing code.

## Step 1 — establish the version and the features

```bash
cargo add volga --features full
cargo add tokio --features full
```

In an existing project, read `Cargo.toml` before touching anything:

| What you find | What it means |
|---|---|
| `volga = "0.18"` | This skill applies as written |
| an older version | Read the sections of `references/migration.md` above that version: what they describe is not there yet. Write for the version in `Cargo.lock`, and suggest the upgrade, above all when one of those sections is a security release |
| no `features` key | Only `http1` is on. Nearly everything below needs a feature: see the table in `references/operations.md` |
| `features = ["full"]` | Everything except `dev-cert`, `macros`, `jwt-derive` and `test` |

The exceptions bite: `#[derive(Claims)]` needs `jwt-auth-full` (or
`auth-full`), `#[http_header]` needs `macros`, self-signed certificates need
`dev-cert`, and `TestServer` needs `test` as a **dev-dependency**. Adding one
of them to a `full` build is always correct.

## Step 2 — route to the reference you need

Each file is self-contained; load only what the task calls for.

| The task | Read |
|---|---|
| Routes, groups, fallbacks, path and query parameters, JSON, forms, files, multipart, raw bodies, body limits, headers, cookies, extractors of your own | `references/routing.md` |
| Validating a payload: `Validate`, `Valid<E>`, `#[derive(Validate)]` | `references/validation.md` |
| Response macros, statuses, downloads, streaming, errors, `IntoError`, Problem Details | `references/responses.md` |
| `with` / `wrap` / `attach` / `filter` / `tap_req` / `map_ok` / `map_err`, CORS, compression, static files, rate limiting | `references/middleware.md` |
| Dependency injection, slots, configuration files, hot reload | `references/di-config.md` |
| Basic auth, JWT, authorizers, OAuth 2.1 / OIDC, DPoP, TLS, HSTS | `references/security.md` |
| WebSockets, Server-Sent Events | `references/realtime.md` |
| Feature flags, server limits, shutdown, cancellation, tracing, OpenAPI, tests, deployment | `references/operations.md` |
| A compile error, a panic at startup, an unexpected status | `references/troubleshooting.md` |
| Upgrading volga, or code written for an older release | `references/migration.md`. If the file is not there, open [its source](https://raw.githubusercontent.com/RomanEmreis/volga-docs/main/docs/en/reference/migration.md) |

If you can open neither copy of the migration notes, say so before you
upgrade: only they list the changes that still compile.

## An app that works

```rust
use volga::{App, Json, ok};
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize)]
struct User {
    name: String,
    age: u32,
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    // `with_*` builders consume and return `App` — chain them first.
    let mut app = App::new().bind("127.0.0.1:7878");

    // `map_*` borrow `&mut App` — hence `let mut`.
    app.map_get("/health", || async { ok!("healthy") });

    app.map_get("/users/{id}", |id: u64| async move {
        ok!({ "id": id })
    });

    app.map_post("/users", |user: Json<User>| async move {
        ok!(user.0)
    });

    app.run().await
}
```

Three things this shows and every volga app repeats:

* `App::new()` is a **builder returning `Self`**; `map_get` and friends take
  `&mut self`. Configuration comes first, in a chain, then routes.
* Handler parameters are extractors resolved from the request. A bare
  `id: u64` is the first path segment placeholder, in pattern order.
* `ok!` and its siblings return `HttpResult` (`Result<HttpResponse, Error>`),
  which is what a handler returns.

Unless told otherwise the server listens on `0.0.0.0:7878` — every
interface — and on `127.0.0.1:7878` on Windows. For anything not meant to be
reachable from the network, `bind` explicitly.

## Non-negotiables

### 1. Custom headers come after a semicolon

```rust
use volga::{not_found, ok, status};

let id = 42;

ok!("Hello"; [("x-api-key", "k")]);          // correct
status!(401, "Unauthorized"; [("www-authenticate", "Bearer")]);
not_found!(fmt: "no user {}", id; [("x-req-id", "1")]);
```

A **comma** before the header array matches the `format!` arm instead and
fails with "argument never used". This is the most common mistake in volga
code. A header value given as a string is ASCII: with other text the request
is answered `400`.

### 2. Configure, activate, route

```rust
use volga::{App, ok};

let mut app = App::new()
    .with_cors(|cors| cors.with_any_origin());   // takes and returns `App`

app.use_cors();                                  // takes `&mut self`
app.map_get("/", || async { ok!() });
```

`with_*` and `set_*` go first, in one chain; `use_*`, `map_*`, `add_*`,
`wrap`, `with` and `attach` follow. **Configuring is not activating**:
`with_cors` needs `use_cors`, `with_oauth` needs `use_oauth`,
`with_token_bucket` needs `use_token_bucket` or a call on the route. A
**named** CORS policy also needs `cors_with("name")`.

### 3. Path parameters: one style, declared by the route, already decoded

<!-- snippet: skip -->
```rust
|id: u64, name: String| async move { ... }                 // by position
|Path((id, name)): Path<(u64, String)>| async move { ... } // tuple, by position
|Path(id): Path<u64>| async move { ... }                   // the route declares exactly one
|NamedPath(p): NamedPath<Params>| async move { ... }       // struct with Deserialize, by name
```

* A handler that reads more parameters than its route and group prefix
  declare **panics where it is mapped**. An `Option<T>` reads `None` instead.
* A type of your own implements `FromPathArg` and is taken as `Path<T>`, not
  as a bare argument.
* Values arrive percent-decoded. Never decode them again. They may hold `/`
  and `..`, so a `{*path}` value is not a safe file path: serve files with
  `use_static_files()`.

### 4. One body extractor, and `HttpRequest` last

A handler takes one of `Json`, `Form`, `Multipart`, `File`, `HttpBody` and
`HttpRequest`, and `HttpRequest` stands last. A violation passes
`cargo check` and fails `cargo build`, so build before you hand code back.

An extractor of your own implements `FromRequestHead`. `FromRequest` and
`FromRequestRef` are sealed.

### 5. A bare string in `Err` is a `500`

```rust
use volga::{Json, http::StatusCode};

app.map_get("/orders/{id}", |id: u32| -> Result<Json<u32>, (StatusCode, &'static str)> {
    if id == 0 {
        return Err((StatusCode::NOT_FOUND, "no such order"));
    }
    Ok(Json(id))
});
```

* The `Err` of a handler is `Error`, `StatusCode`, `(StatusCode, E)`,
  `io::Error`, `Problem` or a type with `impl IntoError`. Do not write
  `From<T> for Error` as well: `IntoError` provides it.
* A response is not an error: `Err(Json(..))` does not compile. Attach the
  body: `Error::from_parts(status, None, msg).with_response(Json(body))`.

### 6. An error handler answers with `error.status()`

```rust
use volga::{HttpResult, error::Error, status};

app.map_err(|error: Error| -> HttpResult {
    status!(error.status().as_u16(), { "error": error.to_string() })
});
```

volga's own `401`, `403`, `404`, `405`, `413` and `429` go through `map_err`
too, and a fixed status replaces them all. `map_ok` does not see them. On a
route or a group, `map_err` covers the whole scope, whatever the order.

### 7. `Dc<T>` is read-only, and every `T` is registered

`Dc<T>` gives `&T`. State that changes is behind a `Mutex`, an `RwLock` or an
atomic inside `T`.

`run()` returns `Err` when a handler or middleware takes a `Dc<T>` nobody
registered; `Option<Dc<T>>` opts out. A hand-written `Inject` or
`FromRequestHead` names what it resolves in `dependencies`, or this check
does not see it.

### 8. Blocking work goes in `blocking`

A synchronous handler runs on the runtime worker. `std::fs`, a synchronous
database driver or a long computation there stalls other requests:

```rust
use volga::{HttpResult, blocking, ok};

app.map_get("/reports/{id}", blocking(|id: u32| -> HttpResult {
    ok!(std::fs::read_to_string(format!("reports/{id}.txt"))?)
}));
```

### 9. Bearer auth is strict by default

```rust
use volga::{App, auth::DecodingKey};

let secret = std::env::var("JWT_SECRET").expect("JWT_SECRET must be set");

App::new().with_bearer_auth(|auth| auth
    .set_decoding_key(DecodingKey::from_secret(secret.as_bytes()))
    .require_https(false)              // behind a TLS-terminating proxy
    .strip_token_from_request(false)); // if a handler reads `Authorization`
```

* With `require_https` on, a plain HTTP request from another machine is
  `400`: "works locally, 400 in production".
* `with_aud` and `with_iss` make their claims required. Only `aud` has an
  opt-out, `without_strict_aud()`.
* The algorithm is `HS256` until the first `with_alg`, which replaces it. An
  RSA, EC or Ed25519 key needs `with_alg`, or `run()` returns `Err`.
* A rejected token is `401`. `403` is a valid token without the role.
* An empty HMAC secret panics. Never read one with `unwrap_or_default()`.
* If the server cannot reach the issuer's public URL, keep it in
  `with_issuer` and add `with_jwks_uri`.

### 10. Global middleware also runs for unmatched requests

A global `authorize` answers `401` to an unknown path, and a global rate
limiter counts it. Check `ctx.matched_route()` to skip them. Middleware of a
group reaches every route of the group, wherever it is registered.

### 11. Static files answer before routes

`use_static_files()` is middleware: call it after `use_compression()` and
`use_cors()`. A file on disk wins over a route with the same path. The
fallback file answers every other `GET` under the mount with HTML, so an API
beside it needs a fallback of its own:

```rust
use volga::{http::Uri, not_found, ok};

app.group("/api", |api| {
    api.map_get("/users", || async { ok!("users") });
    api.map_fallback(|uri: Uri| async move {
        not_found!("no endpoint at {}", uri.path())
    });
});
app.use_static_files();
```

### 12. A client's file name goes to `save`, never into a path

`file.save(dir)` keeps the last part of the name, and answers `409` if the
file exists. `file.name()` is the name as sent, `..` included, so never
`save_as(dir.join(name))`. `save_as` with a path you choose replaces a file.

For a download, `file!` and `ContentDisposition::attachment` escape the name.
`format!` does not.

### 13. A body limit belongs to the route that needs it

```rust
use volga::{Limit, http::HttpBodyStream, ok};

app.map_post("/attachments", |_body: HttpBodyStream| async { ok!() })
    .with_body_limit(Limit::Limited(20 * 1024 * 1024));
```

The default is 5 MB, and a body over the limit is `413`. Do not raise the
limit of the whole app for one route.

### 14. Behind a proxy

* `by::ip()` needs `with_trusted_proxies`, or all clients share one limit.
  Name the header the proxy writes: an IP address stands for
  `X-Forwarded-For`, `TrustedProxy::forwarded(ip)` for `Forwarded`.
* Bearer auth needs `require_https(false)` if the proxy terminates TLS.
* The server closes a connection idle for 30 s. Keep the idle timeout of the
  proxy below that, or raise `with_header_read_timeout`.
* Processes that share the store of a rate limiter need the same
  `with_rate_limit_secret`.

### 15. Endless responses end on the shutdown signal

An SSE feed or a proxied stream takes the `ShutdownHandle` extractor and ends
on it: `events.take_until(shutdown.cancelled())`. Otherwise the shutdown cuts
it off after 10 s. The request's `CancellationToken` does not fire when the
shutdown starts.

Text from a client goes into an event through `Message`, never as a
hand-written `data:` line.

## Names from older code

| Older code | Now |
|---|---|
| `with_default_cors()`, `with_default_tracing()` | `set_cors(CorsConfig::default())`, `set_tracing(TracingConfig::default())` |
| `with_credentials(true)`, `with_vary_header(true)`, `with_preload(false)` and other switches | no argument: `with_credentials()`, `with_vary_header()`, `without_preload()` |
| `with_hsts_preload()` and other `with_hsts_*` | `.with_hsts(\|h\| h.with_preload())` |
| `problem!` | `volga::error::Problem::new(..)` |
| `error.status`, `error.instance` | `error.status()`, `error.instance()` |
| types of `jsonwebtoken` | `volga::auth::{EncodingKey, DecodingKey, Algorithm}` |
| `map_static_assets()` | `use_static_assets()` |
| `without_implicit_head()` | delete it: a `GET` route answers `HEAD` |
| `use_problem_details()` | `map_problem()` |
| `.cache_control(..)` on a route or a group | `.with_cache_control(..)` |
| `ValidPath<T>` | `ValidNamedPath<T>` |
| `impl FromRequestRef`, `FromRequestParts`, `FromContainer` | `impl FromRequestHead` |
| `HttpRequestMut::into_parts` / `from_parts` | `map_body`, `try_map_body`, `try_map_body_async` |
| a scoped `OnceLock` service a middleware fills | `add_scoped_slot::<T>()` and `Slot<T>` |

## Before handing code back

- [ ] `cargo build`, `cargo clippy --all-targets` and `cargo fmt --check` are clean
- [ ] The app was started, or a `TestServer` test was run: a missing service, a wrong number of path parameters and a key that does not fit its algorithm show up only then
- [ ] Every optional API has its feature in `Cargo.toml`, and every `with_*` that needs it has its `use_*`
- [ ] No `.unwrap()` in a handler: return `HttpResult` and use `?`
- [ ] Every client error has a status
- [ ] No secret is in the code or falls back to an empty string
- [ ] Text from a client is encoded before it goes into a header, and is never a file path
- [ ] Tests and clients expect `401` for a rejected token, `413` for a body over the limit, `400` for a missing header
- [ ] `with_max_connections` leaves room for open WebSockets

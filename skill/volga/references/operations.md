# Running, observing and testing a volga app

## Feature flags

`default = ["http1"]`. Adding no features means almost nothing below is
available.

| Feature | Enables | In `full`? |
|---|---|---|
| `http1` / `http2` | the HTTP transports (at least one is required) | yes |
| `middleware` | the middleware pipeline, CORS | yes |
| `di` | dependency injection | yes |
| `config` | TOML/JSON configuration files | yes |
| `tls` | HTTPS, HSTS, redirection | yes |
| `tracing` | the `tracing` integration | yes |
| `multipart` | `Multipart` in both directions | yes |
| `openapi` | OpenAPI registry, spec and UI | yes |
| `problem-details` | RFC 9457 responses | yes |
| `rate-limiting` | the four limiters | yes |
| `static-files` | static asset serving | yes |
| `compression-full` / `decompression-full` | brotli, gzip, deflate, zstd | yes |
| `ws` | WebSockets | yes |
| `cookie-full` | `cookie` + `signed-cookie` + `private-cookie` | yes |
| `validation-derive` | `#[derive(Validate)]` (the trait and `Valid<E>` need no feature) | yes |
| `uuid` | `uuid::Uuid` as a path parameter (0.13.0; add the `uuid` crate for the type name) | yes |
| `auth` | `basic-auth` + `jwt-auth` | yes |
| `oauth-client` | issuer-based bearer validation | yes |
| `jwt-derive` / `jwt-auth-full` / `auth-full` | `#[derive(Claims)]` | **no** |
| `macros` | `#[http_header]` | **no** |
| `dev-cert` | self-signed development certificates | **no** |
| `test` | `TestServer`, `TempFile`, `TestWebSocket` | **no** — a dev-dependency |

Cargo features are additive, so `features = ["full", "auth-full", "macros"]`
is the right way to top up a `full` build.

HTTP/2 is negotiated when both `http1` and `http2` are on; an `http2`-only
build serves HTTP/2 exclusively.

## Starting the server

```rust
#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new().bind("0.0.0.0:8080");
    app.map_get("/health", || async { "ok" });
    app.run().await
}
```

`run_blocking()` builds its own runtime and must **not** be called from
inside one — it is for prototypes and small tools. `run_with_listener` /
`run_with_std_listener` take a listener you already own (socket activation,
tests, systemd).

`bind` accepts what `tokio::net::TcpListener::bind` accepts: `"127.0.0.1:8080"`,
`"localhost:8080"`, `"[::1]:8080"`, the unbracketed `"::1:8080"`,
zone-scoped IPv6, and `SocketAddr` values. Names resolve when the server
starts, without blocking the runtime; a name resolving to several addresses
is tried in order. An address that cannot be understood is an `io::Error`
from `run()` — never a silent fallback (that silent fallback was the 0.9.7
security fix).

### Server limits

<!-- snippet: skip -->
```rust
App::new()
    .with_body_limit(Limit::Limited(10 * 1024 * 1024))   // default 5 MB; over it -> 413
    .without_body_limit()       // a group or route can still set its own (0.13.1)
    .with_max_connections(Limit::Limited(1_000))
    .with_max_header_count(Limit::Limited(64))
    .with_max_header_list_size(Limit::Limited(16 * 1024))   // Unlimited panics
    .with_header_read_timeout(Limit::Limited(Duration::from_secs(10)))   // default 30 s (0.16.0)
    .with_http2_limits(|l| l /* ... */)
    .without_no_delay()         // TCP_NODELAY is on by default (0.16.0)
    .with_backlog(4096)         // default 1024 (0.16.0)
    .without_host_validation()  // the Host check is on by default (0.17.0)
    .without_greeter()          // no startup banner
```

Since 0.18.0 an open WebSocket over HTTP/1.1 counts towards
`with_max_connections` until it closes (before, only up to the upgrade): leave
room for the ones open at once. Over HTTP/2 the WebSockets of one connection
count as one.

`set_http2_limits(Http2Limits)` installs limits built elsewhere (0.14.1).
It replaces them whole; `with_http2_limits` hands the closure the limits
already set.

`with_http2_limits(|l| l.with_max_local_streams(Limit::Limited(16)))`
(0.17.0, experimental, off by default) runs up to 16 streams of an HTTP/2
connection in the connection's own task instead of a task each — about
half the server CPU per HTTP/2 request in benchmarks; the rest are spawned.
`Limit::Unlimited` confines a connection to one core and collapses
throughput with a few busy connections (a proxy). A handler that blocks
holds up its connection's other streams: keep it in `blocking`. HTTP/1 is
not affected.

The `Host` check (0.17.0, feature `http1`) answers `400` before any
middleware to an HTTP/1.1 request without `Host` (`Missing Host header.`),
with two (`Multiple Host headers.`), or with an empty one or one holding a
userinfo, a path, whitespace or non-ASCII (`Invalid Host header.`). Bytes
are checked, not grammar; an absolute-form target and HTTP/1.0 are left
alone, HTTP/2 is not affected. `without_host_validation()` or
`[server] host_validation = false` turns it off — only behind a proxy that
does not read `Host` itself.

`with_header_read_timeout(Limit::Limited(Duration::from_secs(10)))`
(0.15.1, features `http1` or `tls`) closes a connection whose request line
and headers do not arrive in time — a slow-loris client otherwise holds a
permit of `with_max_connections` for as long as it likes. The same timeout
bounds the TLS handshake and the bytes a server with HTTP/1 and HTTP/2 (or
WebSockets) reads to tell the protocol, and closes an HTTP/1 keep-alive
connection idle that long. Since 0.17.1 it applies to the HTTPS redirection
port as well, whose connections also count towards `with_max_connections`; it does not run while a handler works or a body
is read, nor on HTTP/2 past its preface. `[server] header_read_timeout_secs`
sets it from a config file (`0` = none). **30 seconds by default** since
0.16.0 (`Limit::Default`); 0.15.x shipped it off, because hyper before
1.13.1 registered a new timer per request head on the runtime's locked
timer wheel and halved a plain-text HTTP/1 benchmark at ~1M RPS. With hyper
1.13.1 it costs ~2.8% of that benchmark, ~280 ns per request. A proxy or
pool that keeps idle connections longer than 30 s races the server's close:
keep its idle timeout lower (nginx `upstream` `keepalive_timeout` is 60 s by
default) or raise the server's. `Limit::Unlimited` turns it off, behind a
proxy that bounds slow clients itself. `Limit::Limited(Duration::ZERO)`
panics.

`TCP_NODELAY` is on by default (0.16.0): a small write that follows another
(an SSE event, a streamed chunk, a WebSocket frame) no longer waits up to
~40 ms for the peer's delayed ACK. `without_no_delay()` turns it off;
`with_no_delay()` turns it back on. `run()` sets it on the listener where
accepted sockets inherit it (Linux, Android, Apple), else on each
connection.

`with_backlog(n)` (0.16.0) sets the queue of connections waiting to be
accepted on the listener `run()` binds — 1024 by default, capped by the
kernel (`net.core.somaxconn`, `kern.ipc.somaxconn`, 128 on macOS). A full
queue drops new connections and their clients retry after a second or more.
A listener passed to `run_with_listener` / `run_with_std_listener` keeps
the backlog it was created with. Neither has a config file key.

`without_implicit_head()` is **removed** in 0.10.0. A `GET` route answers
`HEAD` itself rather than through a second bare route, so there is nothing
left to switch off, and `HEAD` is required of a general-purpose server
(RFC 9110 §9.1). Map a `HEAD` route that says so if some path must fail.

## Graceful shutdown

Ctrl+C and `SIGTERM` are handled out of the box. To add your own trigger:

<!-- snippet: skip -->
```rust
// the framework owns the handle
let (app, shutdown) = App::with_shutdown();
tokio::spawn(async move {
    watch_for_drain().await;
    shutdown.shutdown();
});
app.run().await

// or register one you own
let handle = ShutdownHandle::new();
let app = App::new().with_shutdown_signal(handle.clone());

// or chain a future
let app = App::new().shutdown_on(async move { let _ = rx.await; });
```

All three compose with the OS signal handler and with each other — whichever
fires first wins. `shutdown_on` is safe to call before any runtime exists.
Observe with `handle.is_shutdown_requested()` and `handle.cancelled()`.

Once the signal arrives, the accept loop stops and the open connections are
told to close after the response they are serving. `run()` waits for them up
to the **shutdown timeout** — 10 seconds by default — and then **closes**
whatever is still open: its request's `CancellationToken` is cancelled and
the response is dropped. `run()` returns once every connection is gone (the
HTTPS redirect listener's included), then releases the app's services. A TLS
handshake still in progress is dropped, not waited for.

Set the timeout (0.11.0+) in code or in the config file; `Duration::ZERO`
closes open connections immediately:

```rust
use std::time::Duration;

let app = App::new().with_shutdown_timeout(Duration::from_secs(30));
```

```toml
[server]
shutdown_timeout_secs = 30
```

`ShutdownHandle` is also an **extractor** (0.11.0+): a handler or middleware
taking one gets the running server's handle, whether or not the app was
built with `with_shutdown`. No DI registration is needed for an admin
endpoint:

```rust
use volga::{ShutdownHandle, ok};

app.map_post("/admin/shutdown", |handle: ShutdownHandle| {
    handle.shutdown();
    ok!("shutting down")
});
```

`handle.cancelled()` is a `'static` future resolving when the shutdown
starts — the signal for a response that never ends on its own (SSE, a
proxied stream) to end itself instead of being cut off at the timeout. See
`realtime.md`. It is **not** the same signal as the request's
`CancellationToken`, which is not cancelled when the shutdown starts, since
requests in flight are still answered.

## Request cancellation

<!-- snippet: skip -->
```rust
use volga::{App, CancellationToken, ok};

app.map_get("/long-task", |token: CancellationToken| async move {
    tokio::select! {
        _ = token.cancelled() => (),
        _ = long_running_task() => (),
    }
    ok!("done")
});
```

Each request has a token of its own (0.16.0), a child of its connection's.
It is cancelled when the client gives up before the request is answered —
closes the connection or, over HTTP/2, resets the stream, which drops the
handler — and when the connection fails or a graceful shutdown's timeout
closes it; not when a shutdown merely starts. Once the request is answered,
the token stays with the connection. A streamed body is not watched: when
its client goes, the body is dropped and its producer sees that (a closed
channel), not the token. A middleware and the handler of one request share
the token; a request that never takes it makes none. Before 0.16.0 it was
the connection's token and missed an HTTP/2 stream reset. This is Tokio's
`CancellationToken`, so `is_cancelled()` polling works too. The token
matters most for work that outlives the handler: a spawned task, or a
`blocking` body, which is never cancelled for you:

```rust
use volga::{CancellationToken, blocking};

app.map_get("/crunch", blocking(|token: CancellationToken| {
    for _ in 0..5 {
        if token.is_cancelled() { break; }
        std::thread::sleep(std::time::Duration::from_secs(1));
    }
    "done"
}));
``` Requests that
finish in a few hundred milliseconds are unaffected — the win is on long
work the client walked away from.

## Tracing (feature `tracing`)

Needs `tracing` and `tracing-subscriber` as direct dependencies too.

```rust
use volga::{App, tracing::TracingConfig};
use tracing_subscriber::prelude::*;

tracing_subscriber::registry()
    .with(tracing_subscriber::fmt::layer())
    .init();

let mut app = App::new()
    .set_tracing(TracingConfig::new()
        .with_header()
        .with_header_name("x-correlation-id"));   // default: request-id
```

`with_header()` is what puts the span id on the response;
`without_header()` removes it. `with_tracing(|t| ...)` is the closure form.
`App::with_default_tracing()` was removed — use
`.set_tracing(TracingConfig::default())`.

A request that blocks its worker — a blocking call outside `blocking`,
heavy CPU — is named by the slow poll warning (0.15.2+):

```rust
use std::time::Duration;

let mut app = App::new()
    .with_tracing(|t| t.with_slow_poll_warning(Duration::from_millis(5)));
```

* When one poll of a request's middleware or handler holds the worker
  longer than the threshold, it logs `WARN volga::tracing: slow poll: ...
  method=GET path="/report/42" held=51.3ms threshold=5ms` (the path
  without the query). A body streamed after the handler returns and a
  WebSocket connection after its upgrade are not timed.
* Off by default, and then nothing is timed. On, it reads the clock twice
  per poll, about 1% of a plain-text request: for development and
  diagnosis, not left on everywhere. `[tracing] slow_poll_warning_ms`
  sets it (`0` = none); `without_slow_poll_warning()` turns it off.

## OpenAPI (feature `openapi`)

```rust
use volga::openapi::OpenApiSchema;

let mut app = App::new().with_open_api(|api| api
    .with_title("Example API")
    .with_version("1.0.0")
    .with_specs(["v1", "v2"])   // /v1/openapi.json, /v2/openapi.json; default: /openapi.json
    .with_ui());                // the UI at /openapi, Swagger UI by default
app.use_open_api();             // serves the spec(s) and UI

app.group("/users", |api| {
    api.open_api(|cfg| cfg.with_tag("users").with_docs(["v1", "v2"]));
    api.map_get("/{id:integer}", |id: u64| id);
});

app.map_post("/upload", || "ok")
    .open_api(|route| route.with_doc("v2").produces_no_schema(200));
```

* `with_open_api` without `use_open_api()` serves nothing (debug builds
  warn); `use_open_api()` without a configuration **panics**. The
  `[openapi]` config section (`title`, `version`, `description`,
  `ui_enabled`, `ui_path`, `ui_kind`, `ui_assets_url`, `specs`)
  configures it too.
* Inferred: path params from the template (`{id:integer}` types them),
  bodies/queries from the `Deserialize` types of `Json`/`Form`/`Query`/
  `NamedPath`, validation constraints. Serialize-only response types need
  `produces_json::<T>(status)` or `with_response_schema`.
* A route bound to no document is described in the first spec. Group config
  merges with route config.
* `Result<T, E>` describes `T` and `E` (0.12.0); an error type describes
  itself via `IntoError::describe_openapi`.

The UI is Swagger UI or, since 0.15.2, the Scalar API Reference:

```rust
use volga::openapi::OpenApiUi;

let mut app = App::new().with_open_api(|api| api
    .with_ui()                               // still what turns the UI on
    .with_ui_kind(OpenApiUi::Scalar)         // default: OpenApiUi::Swagger
    .with_ui_assets_url("/assets/scalar"));  // default: jsDelivr
app.use_open_api();
```

* Scalar lists every spec as a source of its own. Its page turns off the
  AI agent (which uploads the document), the developer tools and
  telemetry, and sets no proxy.
* `with_ui_assets_url` loads the UI's files from that base URL, under
  their names in the npm package, so the package's folder served by
  `use_static_assets` runs the UI with no CDN. Scalar 1.85.0 needs
  `standalone.js` (`dist/browser` of `@scalar/api-reference`); Swagger UI
  5.31.2 needs `swagger-ui.css`, `swagger-ui-bundle.js` and
  `swagger-ui-standalone-preset.js` (the root of `swagger-ui-dist`).
* `OpenApiUi::html(&specs, title, assets_url)` returns either page as a
  `String`.

### What is inferred

A body or query type is deserialized from placeholders, so the document
shows it as serde reads it. A newtype is what it wraps; an enum without data
is a string with its names, one with data `oneOf` its variants; a `Uuid`,
`IpAddr` or `NonZeroU32` field is what it is read from, and a body where one
is required has no example; a type that contains itself is described down to
the level where it repeats; `serde_json::Value` is any value. All of these
are 0.17.1: before, an enum, newtype or `char` field left the whole input
without a schema, a `Uuid` field replaced the schema of its struct, and a
type containing itself aborted the process at startup.

### Hand-written schemas (0.11.2+)

A struct with a `#[serde(flatten)]` field is read by serde as a map, so
**none** of its fields are inferred: a body is published as an empty object
(any value when nested, e.g. in a `Vec`), a `Query<T>` as no parameters.
Debug builds name each such input at startup. Describe it by hand:

```rust
use volga::openapi::OpenApiSchema;

let schema = OpenApiSchema::object()
    .with_property("name", OpenApiSchema::string())
    .with_property("page", OpenApiSchema::integer())
    .with_required(["name", "page"]);

app.map_post("/search", || "ok")
    .open_api(|cfg| cfg.with_request_schema(schema.clone()));
app.map_get("/search", || "ok")
    .open_api(|cfg| cfg.with_query_schema(schema)); // one parameter per property
```

An enum with `#[serde(tag = "..")]` or `#[serde(untagged)]`, and a tuple,
are read as any value and described as such, field by field; the fields
beside them are inferred. Since 0.17.1 `one_of` and `with_enum` spell the
variants out:

```rust
use volga::openapi::OpenApiSchema;

// #[serde(tag = "type", rename_all = "snake_case")]
// enum Payment { Cash, Card { number: String } }
let payment = OpenApiSchema::one_of([
    OpenApiSchema::object()
        .with_property("type", OpenApiSchema::string().with_enum(["cash"]))
        .with_required(["type"]),
    OpenApiSchema::object()
        .with_property("type", OpenApiSchema::string().with_enum(["card"]))
        .with_property("number", OpenApiSchema::string())
        .with_required(["type", "number"]),
]);

app.map_post("/payments", || "ok")
    .open_api(|cfg| cfg.with_request_schema(payment));
```

`UndescribedInput::any_values()` names the places described as any value,
such as `Order.payment`.

`OpenApiSchema` is importable from `volga::openapi` since 0.11.2.
`OpenApiRouteConfig::undescribed_inputs()` lists what is still undescribed.

### One path per position (0.11.2+)

`GET /users/{id}` beside `POST /users/{name}` are described under **one**
templated path per document — the spelling most routes there use,
alphabetical first on a tie — and the others' parameters are renamed by
position (debug builds report each). The wire is unaffected. Name the
parameter alike to keep every route under its own names.

All three startup reports go to `tracing` at `WARN` when the `tracing`
feature is on (it is in `full`) — no subscriber, no report — and to stderr
otherwise. Debug builds only.

## Testing (feature `test`, as a dev-dependency)

```toml
[dev-dependencies]
volga = { version = "0.18", features = ["test"] }
```

```rust
use volga::test::TestServer;

#[tokio::test]
async fn health_check() {
    let server = TestServer::builder()
        .setup(|app| {
            app.map_get("/health", || async { "ok" });
        })
        .build()
        .await;

    let response = server.client()
        .get(server.url("/health"))
        .send()
        .await
        .unwrap();

    assert!(response.status().is_success());
    server.shutdown().await;
}
```

Each `TestServer` binds a free port and shares no global state, so tests run
in parallel. Since 0.10.1 the builder returns only once that port is bound,
so a test's first request is no longer occasionally refused. `TestServer::spawn(setup)` is the one-liner form;
`.configure(..)` reaches the `App` builder (for TLS, auth, CORS),
`.with_https()` turns on TLS, `server.client()` is a preconfigured
`reqwest::Client`, `server.ws("/ws")` opens a `TestWebSocket`, and
`TempFile` helps with upload tests.

`server.shutdown()` stops the server at once: it drops the `run` future,
which closes the listener and leaves open connections to their clients.
To test the shutdown itself, `server.graceful_shutdown().await` (0.17.0,
`io::Result<()>`) runs the app's graceful shutdown and returns once `run`
has returned: requests in flight finish, idle connections close, busy ones
are closed at the shutdown timeout. It has no timeout of its own, so set a
short `with_shutdown_timeout` in `configure` when a test leaves work running.

This is the right level for middleware ordering, headers, auth, CORS and
routing — the things a unit test cannot see.

## Deployment notes

* Behind a TLS-terminating proxy: `require_https(false)` on bearer auth, and
  `with_trusted_proxies([..])` so `by::ip()` rate limiting sees the real
  client. The `ClientIp` extractor stays the peer, that is the proxy.
* Multi-instance: the default rate-limit store is per-process. Implement the
  store trait against Redis and set one `with_rate_limit_secret` in all the
  instances (0.18.0), or accept per-instance limits.
* `App::new()` listens on **every interface** on non-Windows platforms.
  Bind explicitly for anything internal.
* Enable exactly the features you use — each one pulls dependencies and
  compile time.

## Rust conventions this project expects

* MSRV 1.90, edition 2024. The volga workspace itself sets
  `unsafe_code = "forbid"` and warns on `missing_docs`,
  `missing_debug_implementations` and `unreachable_pub`.
* No `.unwrap()` / `.expect()` in a handler — return `HttpResult` and use
  `?`. `expect` at startup, for configuration that must exist, is fine.
* Keep `std::sync` guards out of `.await` scopes; a handler future must be
  `Send`.
* `cargo clippy --all-targets` and `cargo fmt` clean before handing code
  back.

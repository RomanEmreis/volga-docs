# HTTP Versions and Methods

## HTTP/1 and HTTP/2
You can configure the HTTP version.
If you add Volga like this, HTTP/1 is used by default:
```toml
[dependencies]
volga = { version = "0.18" }
```
To enable HTTP/2, add the `http2` feature or use `full`:
```toml
[dependencies]
volga = { version = "0.18", features = ["full"] }
```
With `full`, HTTP/2 is used when possible, and it falls back to HTTP/1 automatically.

### HTTP/2 Streams in the Connection's Task

Each HTTP/2 stream is a task of its own by default. On the multi-threaded runtime other workers steal those tasks, so a response wakes its connection's task from another thread and both contend on the connection's lock. [`with_max_local_streams()`](https://docs.rs/volga/latest/volga/limits/struct.Http2Limits.html#method.with_max_local_streams) runs up to that many streams of a connection in the connection's own task instead, where they are polled together with it and their frames go out in one write:

```rust compile
use volga::{App, Limit};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new()
        .with_http2_limits(|limits| limits.with_max_local_streams(Limit::Limited(16)));

    app.run().await
}
```

In a benchmark it took about half the server CPU per HTTP/2 request, in plain text and over TLS. It is experimental and off by default.

* **Start with `Limit::Limited(16)`.** A connection with more streams in flight spawns the rest as before, so it still uses more than one core. `Limit::Default` and `Limit::Limited(0)` keep every stream a task of its own.
* **Avoid `Limit::Unlimited` where a few connections carry many requests at once**, as from a proxy: each connection then runs on one core at a time. With 2 connections of 100 streams and handlers that compute for about 30 µs, it served 60% fewer requests than the default.
* **HTTP/1 connections are not affected.** A server that speaks both protocols tells a connection apart by its first bytes.

::: warning Keep blocking work off these streams
A stream in the connection's task shares the thread with the connection and its other streams, so a handler that blocks or computes for long holds them all up, the connection's own reads and writes included. Run such a handler with [`blocking`](/volga-docs/en/advanced-patterns/blocking.html), and find the ones that block with the [slow poll warning](/volga-docs/en/reliability-observability/tracing.html#finding-blocking-requests).
:::

## Header Read Timeout

A client that sends the head of a request a byte at a time holds its connection for as long as it likes, and so does one that connects and sends nothing, or never finishes a TLS handshake. A few of them are enough to take every permit of [`with_max_connections()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_max_connections). So a client has **30 seconds** to send the request line and the headers before its connection is closed. [`with_header_read_timeout()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_header_read_timeout) sets another limit:

```rust compile
use std::time::Duration;
use volga::{App, Limit};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new()
        .with_header_read_timeout(Limit::Limited(Duration::from_secs(10)));

    app.run().await
}
```

or with the `header_read_timeout_secs` key of the `[server]` section in a [configuration file](/volga-docs/en/middleware-infrastructure/config-files.html#built-in-sections), where `0` means no timeout:

```toml
[server]
header_read_timeout_secs = 10
```

* The same timeout bounds what comes before the head: the [TLS handshake](/volga-docs/en/protocols-realtime/https.html), and the first bytes by which a server with both HTTP/1 and HTTP/2, or with [WebSockets](/volga-docs/en/protocols-realtime/ws.html), tells the protocol. Each of these steps has the whole timeout. The port of the [HTTPS redirection](/volga-docs/en/protocols-realtime/https.html#https-redirection) is timed the same way.
* The timer runs whenever the server waits for a request, so it also closes an HTTP/1 keep-alive connection left idle that long between requests. It does not run while a handler works or a body is read. A connection it closes is logged at `debug`, not `error`.
* Past its preface an HTTP/2 connection is not timed: its requests are frames on a connection that is already set up. The method exists with the `http1` or the `tls` feature.
* `Limit::Default` is 30 seconds, `Limit::Unlimited` means no timeout, and `Limit::Limited(Duration::ZERO)` panics.
* hyper keeps one timer per connection and resets it for each request head. In a plain-text HTTP/1 benchmark at about a million requests a second the timeout cost 2.8% of the throughput, about 280 ns of server time per request (hyper 1.13.1, tokio 1.54). A server behind a proxy that bounds slow clients itself can turn it off with `Limit::Unlimited`.

::: warning
The timeout also closes an HTTP/1 keep-alive connection left idle for 30 seconds. A proxy or a connection pool that keeps idle connections to the server for longer can send a request on a connection the server is closing at that moment, and the request fails. Keep the pool's idle timeout below the server's, or raise the server's: nginx, for one, keeps idle upstream connections for 60 seconds by default (`keepalive_timeout` in `upstream`).
:::

## The `Host` Header

An HTTP/1.1 request names the host it is addressed to in `Host`, and RFC 9112 §3.2 requires a server to refuse one that gets it wrong. So the server answers `400 Bad Request`, before any middleware or handler runs, to:

* an HTTP/1.1 request without `Host`;
* a request with more than one `Host` header;
* a request whose `Host` is empty or holds a byte that `host[:port]` cannot hold, such as a userinfo (`user@`), a path, whitespace or a non-ASCII byte.

```
> GET / HTTP/1.1
> Host: a
> Host: b

< HTTP/1.1 400 Bad Request
< content-type: text/plain; charset=utf-8
<
Multiple Host headers.
```

The bytes of the value are checked and its grammar is not, so the brackets of an IP literal and the digits of a port are left to whoever reads it. The value is not checked when the request target names its own authority (`GET http://example.com/ HTTP/1.1`, or the target of `CONNECT`), which takes precedence over `Host`, and an HTTP/1.0 request may still come without one. HTTP/2 requests carry the authority as a pseudo-header and are not affected.

[`without_host_validation()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.without_host_validation) turns the check off, for clients that cannot be fixed:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new().without_host_validation();

    app.run().await
}
```

or the `host_validation` key of the `[server]` section in a [configuration file](/volga-docs/en/middleware-infrastructure/config-files.html#built-in-sections):

```toml
[server]
host_validation = false
```

::: warning
Turn it off only behind a proxy that does not depend on `Host` itself. A cache or a proxy that reads one of two `Host` headers while the application reads the other is the reason the check exists, and with it off the [`Header<Host>`](/volga-docs/en/requests-responses/headers.html) extractor reads the first of several values.
:::

## TCP Connections

### `TCP_NODELAY`

The server sets `TCP_NODELAY` on its connections, which turns off Nagle's algorithm: a write goes out as soon as it is made, however small. With Nagle's algorithm on, a small write that follows another one, such as an SSE event, a streamed chunk or a WebSocket frame, can wait for the client's delayed acknowledgement, up to about 40 ms on Linux. [`without_no_delay()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.without_no_delay) turns it off, for a server that makes many small writes and cares more about the number of packets than about latency:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new().without_no_delay();

    app.run().await
}
```

### Connection Queue

A connection that has finished the TCP handshake waits in a queue until the server accepts it, and `run()` asks for a queue of 1024. When the queue is full, the kernel drops a new connection, and its client tries again after a second or more, so a burst of new connections shows up as requests that take a second longer. [`with_backlog()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_backlog) sets another length:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new().with_backlog(4096);

    app.run().await
}
```

* The kernel caps the length at its own limit: `net.core.somaxconn` on Linux, 4096 since Linux 5.4, and `kern.ipc.somaxconn` on macOS, 128 by default.
* A listener passed to `run_with_listener()` or `run_with_std_listener()` keeps the queue it was created with, so set the length where you create it.
* Neither setting has a key in the [configuration file](/volga-docs/en/middleware-infrastructure/config-files.html#built-in-sections).

## HTTP Methods
Volga has a named `map_*` method for every standard verb, registered on an [`App`](https://docs.rs/volga/latest/volga/app/struct.App.html) or on a [`RouteGroup`](https://docs.rs/volga/latest/volga/routing/struct.RouteGroup.html):

```rust compile-fragment
app.map_get("/items", || async { ok!("list") });
app.map_post("/items", || async { ok!("created") });
app.map_put("/items/{id}", || async { ok!("updated") });
app.map_patch("/items/{id}", || async { ok!("patched") });
app.map_delete("/items/{id}", || async { ok!("deleted") });
app.map_head("/items", || async { ok!() });
app.map_options("/items", || async { ok!() });
app.map_trace("/items", || async { ok!() });
```

::: tip
A `HEAD` request with no route of its own is answered by the `GET` route for the same path, through that route's middleware and CORS policy, so you only need [`map_head`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_head) for a custom implementation. See [Custom Handling of HEAD, OPTIONS, and TRACE](/volga-docs/en/advanced-patterns/custom-trace-opt-head.html).
:::

### The `QUERY` method
Volga supports the HTTP `QUERY` method — a safe, idempotent verb that carries a request body, for searches too large or too structured to express in a URI query string.

Register a handler with [`map_query()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_query):

```rust compile
use volga::{App, Json, ok};
use serde::Deserialize;

#[derive(Deserialize)]
struct SearchQuery {
    criteria: String
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    app.map_query("/search", |query: Json<SearchQuery>| async move {
        // run the search by query.criteria...
        ok!("search results...")
    });

    app.run().await
}
```

Test it with `curl`:
```bash
> curl -X QUERY "http://localhost:7878/search" -H "Content-Type: application/json" -d '{"criteria":"volga"}'
```

::: warning
Don't confuse [`map_query()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_query) with the [`Query<T>`](/volga-docs/en/getting-started/query-params.html) extractor: the former registers a route for the `QUERY` **verb**, the latter reads the URI **query string** of any request.
:::

::: tip
Prefer putting complex selection criteria in the request body of a `QUERY` request. Use URI query parameters only for routing or cache-affecting metadata — tenant, locale, version, flags, pagination compatibility.
:::

### Any method
[`map()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map) registers a route for any HTTP method. It is useful when the verb is only known at runtime, when the same handler serves several methods, or for non-standard verbs:

```rust compile
use volga::{App, ok};
use volga::http::Method;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    app.map(Method::GET, "/hello", || async {
        ok!("Hello, World!")
    });

    // a string verb and a runtime-built pattern work as well
    app.map("QUERY", format!("/search/{}", "v1"), || async {
        ok!("search results...")
    });

    app.run().await
}
```

The `method` argument accepts anything that converts into a [`Method`](https://docs.rs/http/latest/http/method/struct.Method.html) — including string verbs — and the pattern accepts both a borrowed `&str` (no allocation) and an owned `String` built at runtime.

::: warning
[`map()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map) **panics** if the method cannot be converted into a valid [`Method`](https://docs.rs/http/latest/http/method/struct.Method.html). Routes are registered at startup, so an invalid verb is a programming error rather than a runtime condition.
:::

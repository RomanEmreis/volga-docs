# Tracing & Logging

Volga's tracing and logging features are based on and support the [tracing framework](https://docs.rs/tracing/latest/tracing/index.html) to collect structured, event-based diagnostic information out of the box. 
In addition to that, you can configure the including of the span/request/correction id into response headers to improve your app's observability.

If you're not using the `full` feature set, ensure you enable the `tracing` feature in your `Cargo.toml`, additonally you need to install the [`tracing`](https://crates.io/crates/tracing) and [`tracing-subscriber`](https://crates.io/crates/tracing-subscriber) crates:

```toml
[dependencies]
volga = { version = "0.16", features = ["tracing"] }
tracing = "0.1"
tracing-subscriber = "0.3"
```

## Basic configuration
```rust compile
use volga::{App, tracing::TracingConfig};
use tracing::trace;
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    // Configuring tracing output to the stdout
    tracing_subscriber::registry()
        .with(tracing_subscriber::fmt::layer())
        .init();
    
    let mut app = App::new();

    app.map_get("/tracing", || async {
        trace!("handling the request!");
        "Done!"
    });

    app.run().await
}
```
The above code enables basic tracing configuration with output to stdout. After you run this code, in your terminal you should see the following:
```bash
2025-01-23T13:09:30.616257Z  INFO volga::app: listening on: http://127.0.0.1:7878
```
Then, if you'll hit the `GET http://127.0.0.1:7878/tracing` endpoint multiple times, and then turn off the server you should see something like this in your terminal:
```bash
2025-01-23T13:09:30.616257Z  INFO volga::app: listening on: http://127.0.0.1:7878
2025-01-23T13:09:37.633319Z TRACE request: tracing: handling the request!
2025-01-23T13:09:38.405932Z TRACE request: tracing: handling the request!
2025-01-23T13:09:39.084540Z TRACE request: tracing: handling the request!
2025-01-23T13:09:49.117861Z TRACE volga::app: shutdown signal received, not accepting new requests
2025-01-23T13:09:49.119618Z  INFO volga::app: shutting down the server...
```

## Enabling tracing middleware
With the above example, however, if you check the response headers, you won't find anything related to span id, etc.
To include it you may want to leverage the [`with_tracing()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_tracing) or [`set_tracing`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.set_tracing) methods that enable the low-level middleware that adds this header.
```rust compile
use volga::{App, tracing::TracingConfig};
use tracing::trace;
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    // Configuring tracing output to the stdout
    tracing_subscriber::registry()
        .with(tracing_subscriber::fmt::layer())
        .init();

    // Configure tracing parameters
    let tracing = TracingConfig::new()
        .with_header();
    
    let mut app = App::new()
        .set_tracing(tracing);

    app.map_get("/tracing", || async {
        trace!("handling the request!");
        "Done!"
    });

    app.run().await
}
```
By default it adds the `request-id` HTTP response header, if you want to use your own header you can configure it with the [`with_header_name()`](https://docs.rs/volga/latest/volga/tracing/struct.TracingConfig.html#method.with_header_name) method from [`TracingConfig`](https://docs.rs/volga/latest/volga/tracing/struct.TracingConfig.html):
```rust
let tracing = TracingConfig::new()
    .with_header()
    .with_header_name("x-correlation-id");
```
Then you can test in with the `curl` command:
```bash
> curl -v --location "http://127.0.0.1:7878/tracing"
```
```bash
*   Trying 127.0.0.1:7878...
* Connected to 127.0.0.1 (127.0.0.1) port 7878
> GET /tracing HTTP/1.1
> Host: 127.0.0.1:7878
> User-Agent: curl/8.9.1
> Accept: */*
>
* Request completely sent off
< HTTP/1.1 200 OK
< server: Volga
< content-type: text/plain
< x-correlation-id: 2252074691592193
< content-length: 5
< date: Fri, 10 Jan 2025 14:14:37 GMT
<
Done!
```

## Finding Blocking Requests

Each runtime worker runs the requests of many connections, one poll at a time. A request that does not yield, such as a long computation or blocking I/O through `std::fs` or a synchronous database driver, stalls every other request on its worker for as long, and shows up only as latency on unrelated routes. [`with_slow_poll_warning()`](https://docs.rs/volga/latest/volga/tracing/struct.TracingConfig.html#method.with_slow_poll_warning) finds such a request: when one poll of it holds the worker longer than the threshold, Volga logs a warning with its method and path.
```rust compile
use std::time::Duration;
use volga::App;
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    tracing_subscriber::registry()
        .with(tracing_subscriber::fmt::layer())
        .init();

    let mut app = App::new()
        .with_tracing(|tracing| tracing.with_slow_poll_warning(Duration::from_millis(5)));

    // Blocks its worker for 50 ms on every request
    app.map_get("/report/{id}", |id: u32| async move {
        std::thread::sleep(Duration::from_millis(50));
        format!("report {id}")
    });

    app.run().await
}
```
A request to `GET /report/42` logs:
```bash
2026-12-05T11:27:33.143565Z  WARN request{method=GET uri=/report/42}: volga::tracing: slow poll: a request held a runtime worker without yielding, which stalls every request on that worker; move blocking work to `volga::blocking`, `tokio::task::spawn_blocking` or an async API method=GET path="/report/42" held=51.359958ms threshold=5ms
```
The fix is to move the work to [`blocking`](/volga-docs/en/advanced-patterns/blocking.html), [`tokio::task::spawn_blocking`](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) or an asynchronous API, here `tokio::time::sleep`.

* Each poll of the request's middleware and handler is timed, from the first one until the response is returned. A response body streamed after that, as by `stream!` or `sse!`, and a WebSocket connection after its upgrade are not timed.
* The time is wall-clock time, so a poll during which the operating system takes the thread off the CPU counts too.
* The path is logged without the query string.
* A poll should reach an `.await` within 10 to 100 microseconds; a threshold of a few milliseconds catches what matters without noise.
* The warning is a `WARN` event of `volga::tracing`, seen once a subscriber is installed. `with_header()` is not needed for it.

::: warning
The warning is off by default, and then no request is timed. When it is on, every poll of every request reads the clock twice, about 1% of the server time of a plain-text request, so turn it on in development or while looking for a problem rather than everywhere.
:::

The threshold can also come from the `[tracing]` section of a [configuration file](/volga-docs/en/middleware-infrastructure/config-files.html), where `0` means no warning:
```toml
[tracing]
slow_poll_warning_ms = 5
```

Full example you can find [here](https://github.com/RomanEmreis/volga/blob/main/examples/tracing_example/src/main.rs)
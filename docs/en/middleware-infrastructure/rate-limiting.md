# Rate Limiting

Volga ships with a high-performance rate limiting system for HTTP APIs and microservices.
It offers four algorithms out of the box, flexible partition keys, pluggable storage backends, and can be scoped globally, per route group, or per individual route.

This guide walks through the basics using the **Token Bucket** algorithm — a good default choice that allows controlled bursts while enforcing a steady average rate.

## Enabling Rate Limiting

Rate limiting is an optional feature. Enable it in `Cargo.toml`:

```toml
[dependencies]
volga = { version = "0.18", features = ["rate-limiting"] }
```

Or enable all features at once:

```toml
[dependencies]
volga = { version = "0.18", features = ["full"] }
```

## Core Concepts

### Policy

A **policy** describes the rate limiting behavior:

* Algorithm (e.g. token bucket, fixed window)
* Limit parameters (capacity, refill rate, window size, etc.)
* Optional eviction period for cleaning up inactive client state
* Optional name — useful when different routes need different limits

Policies are configured once at the application level.

A request over the limit is refused with `429 Too Many Requests`. The refusal is an error, so it reaches [`map_err` and `map_problem`](/volga-docs/en/reliability-observability/errors.html#errors-volga-produces-itself) like any other.

### Partition Key

A **partition key** determines how requests are grouped for counting purposes.

Common examples:

* Client IP address
* HTTP header (e.g. `x-api-key`)
* Authenticated user identity
* Query or path parameter

Volga provides ready-made helpers under `volga::rate_limiting::by`.

### Application Scope

Rate limiting middleware can be attached at three levels:

* **Global** — all incoming requests
* **Route group** — a set of routes sharing a prefix
* **Individual route** — a single endpoint

::: warning
**Global** means every incoming request, including the ones that match no route — which is most of what a scanner or a naive flood sends. Size the budget against real traffic rather than against the route count, and give middleware that should skip unmatched requests a [`matched_route()`](https://docs.rs/volga/latest/volga/middleware/struct.HttpContext.html#method.matched_route) check.
:::

## Defining a Token Bucket Policy

A token bucket starts full (up to `capacity` tokens) and refills at a constant rate. Each request consumes one token. When the bucket is empty, requests are rejected until tokens are replenished.

```rust compile-fragment
use volga::rate_limiting::TokenBucket;

let bucket = TokenBucket::new(10, 5.0);
```

This creates a bucket with a **capacity of 10 tokens** and a **refill rate of 5 tokens per second** — allowing short bursts of up to 10 requests while sustaining an average of 5 req/s.

### Named Policies

When different parts of your API need different limits, give each policy a name:

```rust
let standard = TokenBucket::new(10, 5.0)
    .with_name("standard");

let premium = TokenBucket::new(100, 50.0)
    .with_name("premium");
```

### Eviction

The state of a client that stops sending requests is dropped after a while, so a limiter does not grow with every new client. By default that is 60 seconds for a token bucket and GCRA, and twice the window for the window algorithms. You can keep it for longer:

```rust
use std::time::Duration;

let bucket = TokenBucket::new(10, 5.0)
    .with_eviction(Duration::from_secs(300));
```

A client whose state is gone starts with the whole limit, so the state is always kept until the limit would have recovered by itself: `capacity / refill_rate` seconds for a token bucket, `burst / rate_per_second` for GCRA, one window for a fixed window and two for a sliding one. A shorter period, the default included, is raised to that.

::: warning
A token bucket with a refill rate of `0.0` never recovers, so its client is given a new bucket after the eviction period. Set `with_eviction()` to how long the bucket has to last.
:::

## Registering Policies

Register policies on the application before applying them:

```rust
use volga::App;

let mut app = App::new()
    .with_token_bucket(standard)
    .with_token_bucket(premium);
```

At this point, the policies exist but are **not yet active** — you still need to apply them to routes.

## Applying Rate Limiting

### Global

Apply rate limiting to all incoming requests:

```rust compile-fragment
use volga::rate_limiting::by;

app.use_token_bucket(by::ip());
```

This limits every client by their IP address using the default (unnamed) token bucket policy.

### Using a Named Policy

```rust
app.use_token_bucket(by::ip().using("standard"));
```

### Per Route

```rust
app.map_get("/upload", upload_handler)
    .token_bucket(by::ip());
```

Or with a named policy:

```rust
app.map_get("/upload", upload_handler)
    .token_bucket(by::ip().using("premium"));
```

### Per Route Group

```rust
app.group("/api", |api| {
    api.token_bucket(by::header("x-api-key").using("standard"));

    api.map_get("/status", status_handler);
    api.map_post("/upload", upload_handler);
});
```

## Partition Key Helpers

Volga provides built-in extractors for common partition keys:

```rust
by::ip()                // Client IP address
by::header("x-api-key") // Value of an HTTP header
by::query("tenant_id")  // Query string parameter
by::path("user_id")     // Path parameter
```

When authentication is enabled:

```rust
by::user(|claims| claims.sub.as_str())
```

A request without the header or the query parameter that `by::header` or `by::query` names is refused with `400 Bad Request`.

You can also layer multiple rate limiters with different keys by stacking middleware.

### Behind a Proxy

Behind a reverse proxy every request comes from the proxy, so `by::ip()` puts all the clients under one limit. Name the proxies you trust with [`with_trusted_proxies()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_trusted_proxies), and `by::ip()` takes the address of the client from the `X-Forwarded-For` header they write:

```rust compile
use std::net::Ipv4Addr;
use volga::{App, rate_limiting::{TokenBucket, by}};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_token_bucket(TokenBucket::new(10, 5.0))
        .with_trusted_proxies([Ipv4Addr::new(10, 0, 0, 1)]);

    app.use_token_bucket(by::ip());

    app.run().await
}
```

For a proxy that writes `Forwarded` (RFC 7239) instead, use [`TrustedProxy::forwarded()`](https://docs.rs/volga/latest/volga/rate_limiting/struct.TrustedProxy.html#method.forwarded):

```rust compile-fragment
use volga::rate_limiting::TrustedProxy;

let app = App::new()
    .with_trusted_proxies([
        TrustedProxy::x_forwarded_for([10, 0, 0, 1]),
        TrustedProxy::forwarded([10, 0, 0, 2]),
    ]);
```

* The header is read only when the request comes from one of these proxies.
* The addresses are read from the last one to the first, over all the lines of the header, and the first that is not a trusted proxy is the client's. After the address of another trusted proxy, the next one is read from the header which that proxy writes. An address may carry a port, as in `192.0.2.1:80` or `[2001:db8::1]:80`.
* An element with no address in it, such as `unknown`, ends the search, and the request counts as the proxy's own.

::: warning Name the header the proxy writes
A proxy usually passes the other headers on as they are, so a client can put any address in them and get around the limit. Check the configuration of the proxy: nginx, for one, adds the address of the client to `X-Forwarded-For` only with `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`.
:::

## Other Algorithms

In addition to **Token Bucket**, Volga supports three other algorithms:

| Algorithm | Best for | Method pattern |
|---|---|---|
| **Fixed Window** | Simple request counting per time window | `.with_fixed_window()` / `.fixed_window()` |
| **Sliding Window** | Smoother distribution without boundary spikes | `.with_sliding_window()` / `.sliding_window()` |
| **GCRA** | Precise pacing with configurable burst tolerance | `.with_gcra()` / `.gcra()` |

Each algorithm follows the same registration and application pattern. For example, with Fixed Window:

```rust
use std::time::Duration;
use volga::rate_limiting::FixedWindow;

let mut app = App::new()
    .with_fixed_window(FixedWindow::new(100, Duration::from_secs(30)));

app.use_fixed_window(by::ip());
```

## Pluggable Storage Backends

By default, all algorithms use an in-memory store backed by a concurrent hash map (`DashMap`). This works great for single-instance deployments.

For distributed scenarios (e.g. multiple instances behind a load balancer), you can implement a custom store — such as one backed by Redis — by implementing the corresponding store trait:

| Algorithm | Store trait |
|---|---|
| Token Bucket | `TokenBucketStore` |
| Fixed Window | `FixedWindowStore` |
| Sliding Window | `SlidingWindowStore` |
| GCRA | `GcraStore` |

Store traits are defined in the `volga_rate_limiter` crate and each requires a single atomic operation:

```rust compile
use volga::rate_limiting::TokenBucketStore;
use volga::rate_limiting::TokenBucketParams;

struct MyRedisStore { /* ... */ }

impl TokenBucketStore for MyRedisStore {
    fn try_consume(&self, params: TokenBucketParams) -> bool {
        let key = params.key;
        let capacity = params.capacity_scaled;
        // ... your Redis logic here
        true
    }
}
```

The policies of `App` keep their state in memory, so a limiter with a store of your own is applied by a middleware. It takes the key of the request from a [partition key helper](#partition-key-helpers):

```rust
use std::sync::Arc;
use volga::{App, status};
use volga::rate_limiting::{RateLimitKey, RateLimiter, TokenBucketRateLimiter, by};

let limiter = Arc::new(TokenBucketRateLimiter::with_store(10, 5.0, MyRedisStore::new()));

let mut app = App::new();

app.wrap(move |ctx, next| {
    let limiter = limiter.clone();
    async move {
        let key = by::ip().extract(ctx.request())?;
        if limiter.check(key) {
            next(ctx).await
        } else {
            status!(429, "Rate limit exceeded")
        }
    }
});
```

:::tip
Backends with built-in TTL support (like Redis) can skip the manual eviction step — the algorithm's eviction grace parameters are there for in-memory stores that do lazy cleanup. Make the TTL no shorter than the grace period in the parameters: a key dropped earlier gives its client the whole limit back.
:::

### A Common Secret

The partition key helpers hash the value they read with a secret. By default the secret is random in each process, so one client has a different key in each of them. If processes share a store, set a common secret with [`with_rate_limit_secret()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_rate_limit_secret), or each process counts its requests on its own:

```rust compile-fragment
let secret = std::env::var("RATE_LIMIT_SECRET")
    .expect("RATE_LIMIT_SECRET must be set");

let app = App::new()
    .with_rate_limit_secret(secret);
```

The secret is at least 16 bytes long; a shorter one stops the application at startup.

::: warning
Generate the secret randomly and keep it out of the source code. A client that knows it can find an address or a name with the same key as another client and use up the limit of that client.
:::

## Full Example

A complete working example with all four algorithms can be found [here](https://github.com/RomanEmreis/volga/blob/main/examples/rate_limiting/src/main.rs).

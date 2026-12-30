# CORS (Cross-Origin Resource Sharing)

Volga provides an easily configurable [CORS](https://developer.mozilla.org/docs/Web/HTTP/CORS) middleware.

It is included in the `full` feature set. However, if you are not using it, you can enable the `middleware` feature in your `Cargo.toml` to make CORS functionality available:

```toml
[dependencies]
volga = { version = "0.17", features = ["middleware"] }
```

## Basic Setup

The following example demonstrates a permissive CORS configuration:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {   
    let mut app = App::new()
        .with_cors(|cors| cors
            .with_any_origin()
            .with_any_header()
            .with_any_method());

    // Enable CORS middleware
    app.use_cors();

    app.map_post("/", || async {});

    app.run().await
}
```

By default, CORS is disabled. To avoid a runtime panic, you must call [`with_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_cors) before [`use_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_cors). 

If you need a stricter configuration, you can specify allowed origins, headers, and methods:

```rust compile
use volga::{App, http::Method};

#[tokio::main]
async fn main() -> std::io::Result<()> {   
    let mut app = App::new()
        .with_cors(|cors| cors
            .with_origins(["http://example.com", "http://example.net"])
            .with_headers(["Cache-Control", "Content-Language"])
            .with_methods([Method::GET, Method::POST]));

    // Enable CORS middleware
    app.use_cors();

    app.map_post("/", || async {});

    app.run().await
}
```

:::warning
If you need to enable credentials using [`with_credentials()`](https://docs.rs/volga/latest/volga/http/cors/struct.CorsConfig.html#method.with_credentials), note that it **cannot** be used with wildcard origins, headers, or methods for security reasons. These constraints are validated in [`use_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_cors), which will panic if misconfigured. The method takes no arguments — use [`without_credentials()`](https://docs.rs/volga/latest/volga/http/cors/struct.CorsConfig.html#method.without_credentials) to explicitly disable. Similarly, the `Vary` response header is controlled via [`with_vary_header()`](https://docs.rs/volga/latest/volga/http/cors/struct.CorsConfig.html#method.with_vary_header) / [`without_vary_header()`](https://docs.rs/volga/latest/volga/http/cors/struct.CorsConfig.html#method.without_vary_header).
:::

## CORS Policies and Scoping

Volga separates **CORS configuration** from **where it is applied**:

* [`with_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_cors) defines one or more CORS policies.
* [`use_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_cors) enables the CORS middleware (required).
* CORS is applied based on:

  * a **default policy** (applies to all routes unless overridden), or
  * a **named policy** (applies only where explicitly specified).

### Named Policy for a Route Group

If you configure only a named policy, routes will **not** get CORS unless you explicitly attach that policy via [`cors_with(...)`](https://docs.rs/volga/latest/volga/app/router/struct.Route.html#method.cors_with).

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_cors(|cors| cors
            .with_name("policy")
            .with_origins(["https://example.com"])
            .with_any_header()
            .with_any_method());

    // Enable the middleware (required)
    app.use_cors();

    app.group("/api", |api| {
        // Apply CORS only for `/api/*`
        api.cors_with("policy");

        api.map_get("/users", || async {});
        api.map_post("/posts", || async {});
    });

    // No CORS here (policy not applied)
    app.map_get("/internal", || async {});

    app.run().await
}
```

### Named Policy for an Individual Route

You can attach a policy to a single endpoint:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_cors(|cors| cors
            .with_name("permissive")
            .with_any_origin()
            .with_any_method()
            .with_any_header());

    app.use_cors();

    app.map_get("/public", || async {})
        .cors_with("permissive");

    app.map_get("/private", || async {})
        .disable_cors();

    app.run().await
}
```

:::warning
When using only named policies, endpoints without an explicitly attached policy will not emit CORS headers.
:::

### Overriding and Disabling

CORS can be explicitly disabled on a route (or group) using [`disable_cors()`](https://docs.rs/volga/latest/volga/app/router/struct.Route.html#method.disable_cors).
This is especially useful when you have a **default** policy enabled globally, but need to opt out for specific endpoints.

## CORS on Unmatched Requests

A `404` and a `405` carry the CORS headers the configured policy would have put on a `200`: global middleware runs for requests that matched no route, so a browser gets a usable CORS error instead of an opaque one.

The same goes for every error that passes the CORS middleware: a handler's `Err`, an extractor's `400`, a `401` from `authorize`, a `413`. The middleware adds its headers to the error as [error headers](/volga-docs/en/reliability-observability/errors.html#headers-on-an-error), so the browser shows the error instead of reporting a blocked origin.

A **preflight** is still answered `204` only for a route that exists — answering one for a path or a method the router did not match would advertise an endpoint that is not there. Those requests fall through to the `404` / `405` and pick the headers up on the way out. The CORS middleware tells the two apart with [`matched_route()`](https://docs.rs/volga/latest/volga/middleware/struct.HttpContext.html#method.matched_route).

A preflight about a route **without a policy** — one with `disable_cors()`, or one without `cors_with()` when there is no default policy — is routed like any other `OPTIONS` request: to the handler mapped for `OPTIONS` on that path, or to a `405`. It never reaches the handler of the method it asks about.

::: warning Static files
A [route group's](/volga-docs/en/getting-started/route-groups.html) CORS policy does not reach the files that group serves. A policy is resolved from the route that matched, and a static file is served without one, so the policy that applies to files is the **application's** — the one configured with [`with_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_cors). For the same reason a preflight aimed at a file's path is answered as one for an unmatched path: a `404` carrying the policy's headers rather than a `204`. Cross-origin `GET`s of static content never send one anyway.
:::

A complete example is available [here](https://github.com/RomanEmreis/volga/blob/main/examples/cors/src/main.rs).
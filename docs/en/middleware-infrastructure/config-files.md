# Configuration Files

Volga supports file-based application configuration. You can define settings in a TOML or JSON file, bind sections to strongly-typed Rust structs, and access them in request handlers via the [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html) extractor. Hot-reload is also supported.

## Prerequisites

### Dependencies

If you're not using the `full` feature set, you need to enable the `config` feature in your `Cargo.toml`:

```toml
[dependencies]
volga = { version = "0.18", features = ["config"] }
serde = { version = "1", features = ["derive"] }
```

[`serde`](https://crates.io/crates/serde) with the `derive` feature is required for deserializing config sections into your structs.

### Supported Formats

Volga supports two configuration file formats (detected by file extension):
- **TOML** (`.toml`) — recommended
- **JSON** (`.json`)

## Quick Start

Create a config file `app_config.toml` in your project root:

```toml
[server]
host = "0.0.0.0"
port = 3000

[handler]
msg = "World"
```

Define a struct for your custom section and bind it during app setup:

```rust compile
use volga::{App, Config, ok};
use serde::Deserialize;

#[derive(Deserialize)]
struct HandlerConfig {
    msg: String,
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new().with_config(|cfg| {
        cfg.with_file("app_config.toml")
            .bind_section::<HandlerConfig>("handler")
    });

    app.map_get("/hello", |cfg: Config<HandlerConfig>| async move {
        ok!(fmt: "Hello, {}!", cfg.msg)
    });

    app.run().await
}
```

Now a `GET /hello` request returns `Hello, World!`.

## Loading Configuration

Volga provides three ways to load a config file:

### Default Config

The simplest option — [`with_default_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_default_config) automatically discovers `app_config.toml` or `app_config.json` in the current working directory:

```rust compile-fragment
let app = App::new().with_default_config();
```

::: warning
[`with_default_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_default_config) panics at startup if neither `app_config.toml` nor `app_config.json` is found.
:::

### Builder Closure

For full control, use [`with_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_config) which gives you a [`ConfigBuilder`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html):

```rust
let app = App::new().with_config(|cfg| {
    cfg.with_file("config/prod.toml")
        .bind_section::<Database>("database")
        .bind_section::<Cache>("cache")
        .reload_on_change()
});
```

If you omit [`with_file()`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.with_file), the builder falls back to the same default file discovery as [`with_default_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_default_config) — it looks for `app_config.toml` or `app_config.json` in the current working directory. This is useful when you want the default file but also need to bind custom sections or enable hot-reload:

```rust
let app = App::new().with_config(|cfg| {
    cfg.bind_section::<Database>("database")
        .reload_on_change()
});
```

### Standalone Builder

You can also create a [`ConfigBuilder`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html) separately and pass it via [`set_config()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.set_config):

```rust
use volga::{App, ConfigBuilder};

let config = ConfigBuilder::from_file("config/prod.toml")
    .bind_section::<Database>("database")
    .reload_on_change();

let app = App::new().set_config(config);
```

## Binding Sections

### Required Sections

Use [`bind_section::<T>(key)`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.bind_section) to register a required section. If the section is missing or malformed, the application panics at startup:

```rust
#[derive(Deserialize)]
struct Database {
    url: String,
}

let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.toml")
        .bind_section::<Database>("database")
});
```

Corresponding `app_config.toml`:

```toml
[database]
url = "postgres://localhost/mydb"
```

### Optional Sections

Use [`bind_section_optional::<T>(key)`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.bind_section_optional) for sections that may be absent. If the section is missing, [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html) will not be available, but the app won't panic:

```rust
#[derive(Deserialize)]
struct Cache {
    ttl: u64,
}

let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.toml")
        .bind_section_optional::<Cache>("cache")
});
```

## Accessing Config in Handlers

Use the [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html) extractor to access a bound section in any request handler. It performs one atomic load + `Arc::clone` per request — no deserialization at runtime:

```rust compile
use volga::{App, Config, ok};
use serde::Deserialize;

#[derive(Deserialize)]
struct Database {
    url: String,
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new().with_config(|cfg| {
        cfg.with_file("app_config.toml")
            .bind_section::<Database>("database")
    });

    app.map_get("/db-url", |db: Config<Database>| async move {
        ok!(db.url.as_str())
    });

    app.run().await
}
```

## Built-in Sections

Volga automatically recognizes and applies certain reserved sections from the config file. These sections configure framework internals and do **not** require [`bind_section()`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.bind_section):

| Section      | Feature Flag   | Fields                                                        |
|--------------|----------------|---------------------------------------------------------------|
| `[server]`   | *(always)*     | `host`, `port`, `body_limit_bytes`, `max_header_count`, `max_connections`, `shutdown_timeout_secs`, `header_read_timeout_secs`, `host_validation` |
| `[tls]`      | `tls`          | [HTTPS](/volga-docs/en/protocols-realtime/https.html): `cert`, `key`, `client_auth`, `https_redirection_config`, `hsts_config` |
| `[tracing]`  | `tracing`      | [Tracing](/volga-docs/en/reliability-observability/tracing.html): `include_header`, `span_header_name`, `slow_poll_warning_ms` |
| `[openapi]`  | `openapi`      | [OpenAPI](/volga-docs/en/middleware-infrastructure/openapi.html): `title`, `version`, `description`, `specs`, `ui_enabled`, `ui_path`, `ui_kind`, `ui_assets_url` |
| `[cors]`     | `middleware`   | CORS policy configuration                                     |

For example, the `[server]` section lets you configure the host and port directly in the config file:

```toml
[server]
host = "0.0.0.0"
port = 8080
body_limit_bytes = 1048576
max_connections = 1000
shutdown_timeout_secs = 30
header_read_timeout_secs = 10
host_validation = true
```

`header_read_timeout_secs` is how long a client has to send the [head of a request](/volga-docs/en/protocols-realtime/http.html#header-read-timeout); `0` means no timeout, and without the key it is 30 seconds. `host_validation = false` turns off the [check of the `Host` header](/volga-docs/en/protocols-realtime/http.html#the-host-header) of HTTP/1 requests, which is on without the key. `shutdown_timeout_secs` is how long a [graceful shutdown](/volga-docs/en/reliability-observability/graceful-shutdown.html#shutdown-timeout) waits for open connections before it closes them; `0` closes them right away. `body_limit_bytes` is the application's [request body limit](/volga-docs/en/requests-responses/body.html#limiting-the-body-size); a route group or a route that sets its own in code keeps it.

The `[tls]` section holds what [`with_tls()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_tls) sets in code:

```toml
[tls]
cert = "certs/cert.pem"
key = "certs/key.pem"
client_auth = { type = "Required", path = "certs/ca.pem" }

[tls.https_redirection_config]
enabled = true
http_port = 7879

[tls.hsts_config]
max_age = 31536000
include_sub_domains = true
```

`client_auth` is of the type `"None"`, `"Optional"` or `"Required"`, and the last two name the certificate of the CA in `path`. An unknown key in the section stops the application at startup, so a typo in `client_auth` cannot leave client authentication off.

### Settings Made in Code

The sections take precedence over the settings made in code before `with_config()`:

* `[server]` and `[tls]` override only the keys they contain. `https_redirection_config` and `hsts_config` count as one key each, and what is missing inside them has its default value.
* Each of the other sections replaces its configuration as a whole.

::: tip
Built-in sections are applied at startup only. They are **not** affected by hot-reload.
:::

## Hot Reload

Enable automatic config reloading with [`reload_on_change()`](https://docs.rs/volga/latest/volga/config/struct.ConfigBuilder.html#method.reload_on_change). Volga will poll the config file every 5 seconds and update all bound sections:

```rust
let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.toml")
        .bind_section::<HandlerConfig>("handler")
        .reload_on_change()
});
```

Reload behavior:
- **Required sections** — if a required section disappears from the file or becomes malformed during reload, the previous value is retained.
- **Optional sections** — if an optional section disappears, [`Config<T>`](https://docs.rs/volga/latest/volga/config/struct.Config.html) becomes unavailable.
- **Built-in sections** (server, tls, etc.) are **not** reloaded — they are startup-only.

## JSON Format Example

You can use JSON instead of TOML. Create `app_config.json`:

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 3000
  },
  "database": {
    "url": "postgres://localhost/mydb"
  }
}
```

```rust
let app = App::new().with_config(|cfg| {
    cfg.with_file("app_config.json")
        .bind_section::<Database>("database")
});
```

## Full Example

For a complete working example, see the [config example](https://github.com/RomanEmreis/volga/tree/main/examples/config) in the Volga repository.

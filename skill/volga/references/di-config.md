# Dependency injection and configuration

## Dependency injection (feature `di`)

Three lifetimes, resolved by type. Everything registered must be `Send +
Sync + 'static`.

| Lifetime | Registration | Instance per |
|---|---|---|
| Singleton | `add_singleton(value)` | the whole application |
| Scoped | `add_scoped::<T>()`, `add_scoped_factory(f)`, `add_scoped_default::<T>()` | HTTP request |
| Transient | `add_transient::<T>()`, `add_transient_factory(f)`, `add_transient_default::<T>()` | every resolution |

### Singleton

The common case: a handle that is cheap to clone and internally shared.

```rust
use volga::{App, di::Dc, ok, not_found};
use std::{collections::HashMap, sync::{Arc, Mutex}};

#[derive(Clone, Default)]
struct Cache {
    inner: Arc<Mutex<HashMap<String, String>>>,
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();
    app.add_singleton(Cache::default());

    app.map_get("/users/{id}", |id: String, cache: Dc<Cache>| async move {
        let found = cache.inner.lock().unwrap().get(&id).cloned();
        match found {
            Some(name) => ok!(name),
            None => not_found!("user not found"),
        }
    });

    app.run().await
}
```

Hold a `std::sync::Mutex` across an `.await` and the future stops being
`Send` — the handler will not compile. Either drop the guard before
awaiting (as above, by cloning out of the map) or use
`tokio::sync::Mutex`.

### Changing a dependency: `Dc<T>` is `&T` (0.14.0)

`Dc<T>` is a handle on a shared instance — a singleton is shared by every
request, a scoped service by everything resolving it in one request — and
derefs to `&T` only. State that handlers change lives inside `T`, behind a
`Mutex` / `RwLock` (reads outnumber writes) / atomic, changed through
`&self`. `T` needs no `Arc` of its own for that unless it is `Clone` and
also resolved by value (`Container::resolve`, `Dc::cloned()`, a field of
another service) — which is why `Cache` above keeps one.

```rust
use volga::{di::Dc, ok};
use std::sync::atomic::{AtomicU64, Ordering};

#[derive(Default)]
struct Stats { hits: AtomicU64 }

app.add_singleton(Stats::default());
app.map_post("/hit", |stats: Dc<Stats>| async move {
    stats.hits.fetch_add(1, Ordering::Relaxed);
    ok!()
});
```

Before 0.14.0 `Dc<T>` had `DerefMut` through `Arc::make_mut`, so a write
(`stats.count += 1`) cloned the instance and changed a copy no other
request saw. It is E0594 / E0596 now. `Dc::cloned()` gives a private copy
where that is what the handler means; a clone of the `Dc<T>` itself is
another handle on the same instance, for any `T`.

### Scoped and transient

Register a scoped service with a factory. Its arguments are its
dependencies, so the startup check sees them with nothing to keep in sync:

<!-- snippet: skip -->
```rust
app.add_scoped_factory(|cache: Dc<Cache>| Ok(Repo { cache })); // with arguments: Result<T, di::Error>
app.add_scoped_factory(|| Repo::new());                         // no arguments: T
app.add_scoped_default::<Repo>();                               // T: Default
```

Factory rules:

* no arguments returns `T`; with arguments returns
  `Result<T, volga::di::error::Error>`. A plain `T` from a factory with
  arguments fails with `` `{closure}` is not a factory the DI container can
  call ``, whose notes give these rules (0.16.0; before, `GenericFactory<_>
  is not satisfied` with nothing about the return type): wrap the value in
  `Ok(..)`;
* up to five arguments, each anything the container resolves, normally
  `Dc<T>`;
* a `Container` argument declares nothing, so such a factory is left out of
  the startup check.

When construction does not fit a closure, implement `Inject` and register
with `add_scoped::<T>()`. It must declare what `inject` resolves in
`dependencies()`, or the type drops out of the startup check:

<!-- snippet: skip -->
```rust
use volga::di::{Container, Dependencies, Inject, error::Error};

impl Inject for Repo {
    // note: `&Container`, and `Error` lives at `volga::di::error::Error`
    fn inject(container: &Container) -> Result<Self, Error> {
        Ok(Self { cache: container.resolve::<Cache>()? })
    }

    fn dependencies(deps: &mut Dependencies) {
        deps.add::<Cache>();
    }
}

app.add_scoped::<Repo>();
```

Transient works identically; the only difference is that a new instance is
built for **every** injection, not once per request. A transient resolved
through `Container::resolve` is moved out rather than cloned since 0.10.1, so
a `Clone` or `Drop` with side effects runs one time less per resolution.

### Slots: a value from middleware to the handler (0.17.0)

`add_scoped_slot::<T>()` registers a value per request that the container
never builds: a middleware fills it once through the `Slot<T>` extractor,
and handlers read it as `Dc<T>`. It replaces a scoped `OnceLock` service.

```rust
use volga::{di::{Dc, Slot}, headers::HttpHeaders, middleware::Next, ok};

struct Session { user: String }

app.add_scoped_slot::<Session>();

app.with(|headers: HttpHeaders, slot: Slot<Session>, next: Next| async move {
    let user = headers.get_raw("x-user").and_then(|v| v.to_str().ok()).unwrap_or("guest");
    slot.fill(Session { user: user.into() })?;   // a second fill is an error
    next.await
});

app.map_get("/me", |s: Dc<Session>| async move { ok!("{}", s.user) });
```

* A `Dc<T>` read before the fill answers `500` and leaves the slot empty;
  take `Option<Dc<T>>` where it may stay empty.
* `App::run` refuses to start on a service depending on a slot, and on a
  `Slot<T>` whose `T` is registered with another lifetime.
* `volga-di` itself: `ContainerBuilder::register_scoped_slot`,
  `Container::fill`, `Dependencies::fills`.

### The graph is validated at startup (0.10.1)

`App::run()` checks the container before it binds anything and returns an
`Err` naming every cycle and every missing registration at once — nothing is
spawned, no port is taken, no greeter is printed. Before 0.10.1 a service
nobody registered failed the first request that resolved it, with a `500`.

What is checked is what a registration **declares**. A factory declares its
arguments. A hand-written `Inject` declares nothing unless it says so:

<!-- snippet: skip -->
```rust
use volga::di::{Container, Dependencies, Inject, error::Error};

impl Inject for Repo {
    fn inject(container: &Container) -> Result<Self, Error> {
        Ok(Self { cache: container.resolve::<Cache>()? })
    }

    // provided method; the default declares nothing, which leaves the type
    // out of the check without making it wrong
    fn dependencies(deps: &mut Dependencies) {
        deps.add::<Cache>();
    }
}
```

A type that declares nothing is checked when it is constructed instead: a
cycle reached while resolving panics naming the path, `A -> B -> A`, where it
used to deadlock the worker thread (scoped) or overflow the stack and abort
the process (transient).

**Handlers and middleware are checked too (0.14.0).** `App::run()` returns
`Err` when a handler, `map_ws` / `map_msg`, `map_err`, `map_fallback` (app
or group), or `with` / `filter` / `map_ok` / `map_err` / `tap_req` (app,
group, route) takes `Dc<T>` of a `T` nobody registered — or signed /
private cookies without their key:

```text
dependency injection: `app::Db` is not registered, and is resolved by `GET /users/{id}`, `with` on group `/api`. Register a service with ...
```

* Only what can still run is checked — not a route mapped again, a
  replaced `map_err` / fallback, or group middleware attached to no route.
* `Option<Dc<T>>` opts out (it is `None` when nothing is registered);
  `Result<Dc<T>, Error>` does not.
* Not checked: `wrap`, `attach`, `HttpContext::resolve`, the `Container`
  — a missing service there still fails the request.
* An extractor of your own (`FromRequestHead`, 0.15.0) declares what it
  resolves through `fn dependencies(deps: &mut Dependencies)` (default:
  nothing) — `deps.add::<T>()` for each `Dc<T>` it reads through
  `head.extract()`. `FromContainer`, `FromRequestParts` and implementing
  `FromRequestRef` are gone (see `references/routing.md`). Outside an
  `App`, `ContainerBuilder::require(consumer, |deps| ..)` declares a
  consumer, and `validate()` reports `Issue::Unregistered`.

`ContainerBuilder::validate()` runs the same check on a container built
outside an `App`:

<!-- snippet: compile -->
```rust
use volga::di::ContainerBuilder;

fn main() {
    let mut builder = ContainerBuilder::new();
    builder.register_singleton(42u32);

    assert!(builder.validate().is_ok());
    let _container = builder.build();
}
```

### DI in middleware

<!-- snippet: skip -->
```rust
// `with` — extractor style, same as a handler
app.with(|cache: Dc<Cache>, next: Next| async move { next.await });

// `wrap` — resolve from the context
app.wrap(|ctx: HttpContext, next: NextFn| async move {
    let cache = ctx.resolve::<Cache>()?;          // needs T: Clone
    let shared = ctx.resolve_shared::<Cache>()?;  // gives Arc<T>
    next(ctx).await
});
```

`with` is part of the startup check; what `wrap` resolves is not.
`Dc<T>` also works in WebSocket handlers at every layer — see
`realtime.md`.

## Configuration files (feature `config`)

TOML or JSON, chosen by extension. Needs `serde` with `derive`.

```toml
# app_config.toml
[server]
host = "0.0.0.0"
port = 8080

[handler]
msg = "World"
```

```rust
use volga::{App, Config, ok};
use serde::Deserialize;

#[derive(Deserialize)]
struct HandlerConfig { msg: String }

let mut app = App::new().with_config(|cfg| cfg
    .with_file("app_config.toml")
    .bind_section::<HandlerConfig>("handler")
    .reload_on_change());

app.map_get("/hello", |cfg: Config<HandlerConfig>| async move {
    ok!(fmt: "Hello, {}!", cfg.msg)
});
```

Three ways to load:

* `with_default_config()` — discovers `app_config.toml` or
  `app_config.json` in the working directory. **Panics** if neither exists.
* `with_config(|cfg| ...)` — a builder; omitting `with_file` falls back to
  the same discovery.
* `set_config(ConfigBuilder::from_file("config/prod.toml") ...)` — build the
  builder separately.

`bind_section::<T>("key")` is required — a missing or malformed section
panics at startup. `bind_section_optional::<T>("key")` makes `Config<T>`
simply unavailable instead.

`Config<T>` costs one atomic load plus an `Arc::clone` per request; nothing
is deserialized at request time.

### Built-in sections

These are applied automatically and need no `bind_section`:

| Section | Feature | Fields |
|---|---|---|
| `[server]` | always | `host`, `port`, `body_limit_bytes`, `max_header_count`, `max_connections`, `shutdown_timeout_secs` (0.11.0+), `header_read_timeout_secs` (0.15.1+, `0` = none; without the key 30 s since 0.16.0), `host_validation` (0.17.0+, `false` turns the `Host` check off; on without the key) |
| `[tls]` | `tls` | `cert`, `key`, `client_auth` (`{ type = "Required", path = ".." }`, or `"Optional"` / `"None"`), `https_redirection_config` (`enabled`, `http_port`), `hsts_config` (`max_age`, `include_sub_domains`, `preload`, `exclude_hosts`) |
| `[tracing]` | `tracing` | `include_header`, `span_header_name`, `slow_poll_warning_ms` (0.15.2+, `0` = none) |
| `[openapi]` | `openapi` | `title`, `version`, `description`, `specs`, `ui_enabled`, `ui_path`, `ui_kind` (0.15.2+, `"swagger"` / `"scalar"`), `ui_assets_url` (0.15.2+) |
| `[cors]` | `middleware` | CORS policy |
| `[oauth.client]` / `[oauth.server]` / `[oauth.resource]` | `oauth*` | issuer (and `jwks_uri`, 0.13.2+), metadata documents |

Built-in sections are **startup-only** — hot reload does not touch them.
`[server] host` accepts host names, resolved at startup like `App::bind`.

The sections win over the settings made in code before `with_config`.
`[server]` and `[tls]` override only the keys they contain;
`https_redirection_config` and `hsts_config` are replaced whole. An unknown
key in `[tls]` fails startup. Before 0.18.0 the `[tls]` section replaced every
TLS setting made in code, so one without `client_auth` turned client
authentication off, and unknown keys were ignored. `[tracing]`, `[openapi]` and `[cors]` replace
their configuration as a whole.

For the OAuth sections the file **overrides** the builder calls, unknown
keys fail startup, and activation still requires the explicit
`app.use_oauth()` in code.

### Hot reload

`reload_on_change()` polls the file every 5 seconds. A required section
that disappears or becomes malformed keeps its previous value; an optional
one becomes unavailable.

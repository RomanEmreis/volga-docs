# Static Files

Volga supports serving static files with features such as directory browsing, a configurable index file name, path prefixing, a content root folder, a special fallback file, and range requests.

## Prerequisites

### Dependencies

If you're not using the `full` feature set, you need to enable the `static-files` feature in your `Cargo.toml`:

```toml
[dependencies]
volga = { version = "0.17", features = ["static-files"] }
```

The `static-files` feature implies `middleware`, since middleware is what serves the files.

### Folder Structure

Let's assume we have the following folder structure:

```
project/
│── static/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│── src/
│   ├── main.rs
│── Cargo.toml
```

## Basic Static File Server

After creating `html`, `css`, and `js` files, you can set up a minimal static file server in `main.rs`:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env.with_content_root("/static"));

    // Enables serving static files
    app.use_static_assets();

    app.run().await
}
```

[`with_content_root()`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_content_root) sets the folder the files are served from. The path is used exactly as written, so a **relative** one — `with_content_root("static")` — resolves against the process's working directory, which is what a project laid out like the tree above wants. The default is the literal `/static`.

::: tip
A leading slash makes the path absolute on Unix, so `"/static"` means `/static` at the filesystem root, not `project/static`. Drop it unless that is what you meant. A content root of `/` is reported on startup.
:::

Then [`use_static_assets()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_static_assets) answers `GET` and `HEAD` requests from the content root:

- `/` → the index file (`index.html` by default)
- `/{any path}` → the file of that name under the content root, at any depth

::: tip
The call has no `map_` prefix, which in this crate means *a route was registered*: it registers no route, see [Middleware, not routing](#middleware-not-routing) below.
:::

## Middleware, not routing

The static file server is a middleware rather than a set of routes. It reads the request target, answers it from the content root when something is there, and declines otherwise. The router knows nothing about static content.

What follows from that:

* **No startup walk and no depth limit.** The content root is read when a request asks for something, not walked while the server starts, so a directory created while the server is running is served like any other.
* **Nothing is registered in the router.** No route is shadowed by static content, none of it shows up in the route listing printed at startup, and none of it has to be described in an OpenAPI spec. Static files and a dynamic route coexist: `app.map_get("/{id}", ..)` works beside `use_static_assets()`.
* **A file answers before a route does.** The mount is the first thing a `GET` or `HEAD` under it reaches, so a file that exists on disk is served even where a route was mapped for the same path. Any other method, and any path with nothing behind it, reaches routing.
* **Position in the pipeline matters** — see below.

A request that nothing under the content root answers goes on to routing, so [`map_fallback_to_file()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_fallback_to_file) answers it and an SPA shell works as usual.

### Where to put the call

Because the mount is middleware, where it sits in the pipeline is where you registered it:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_cors(|cors| cors.with_any_origin().with_any_header().with_any_method());

    app.use_compression(); // files are compressed
    app.use_cors();        // files carry the CORS headers

    app.use_static_assets();

    // Anything registered below runs only for requests
    // that were not answered from disk
    app.with(|next| async move { next.await });

    app.run().await
}
```

Register the mount **after** [`use_compression()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_compression) to have the files compressed, **after** [`use_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_cors) to have the headers on them, and **before** anything that should not run for a request answered from disk.

### Path resolution

The request target is read the way the router reads it: split into segments, each one percent-decoded, and the mount's prefix compared with the decoded segments — so a mount and a route under one prefix answer the same requests. `/st%61tic/app.css` and `//static/app.css` are both served under `/static`. A `+` in a request target is the literal character, not a space: a request target is not a form body.

What is left is resolved from its ordinary path components alone. A `.`, a `..`, an encoded separator (`%2F`) or an embedded NUL is declined rather than dropped or looked up, so traversal is refused by construction. A symlink under the content root that points outside of it — the one case a request target cannot describe — is still caught and answered `403`.

A target that does not decode — a malformed `%XX` escape, or one that is not UTF-8 — is left to the router, which answers it `400` through the [error handler](/volga-docs/en/reliability-observability/errors.html), so `map_err` and problem details apply to it as to any other malformed path.

::: warning Write the prefix as its text
A prefix is compared with decoded segments, so it is written as the text it spells: `app.group("/docs v1", ..)`, not `"/docs%20v1"`. A literal segment carrying a percent-escape panics where the mount is registered, as it does in a [route](/volga-docs/en/reference/routing.html#literal-segments-are-written-as-their-text).
:::

## Fallback

To serve a custom fallback file (e.g., `404.html`) for a `GET` or `HEAD` request that neither a file on disk nor a route answers, use [`map_fallback_to_file()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_fallback_to_file).

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_content_root("/static")
            .with_fallback_file("404.html"));

    // Enables serving static files
    app.use_static_assets();

    // Enables fallback to 404.html
    app.map_fallback_to_file();

    app.run().await
}
```

Since fallback files are disabled by default, we explicitly set the `404.html` file using [`with_fallback_file("404.html")`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_fallback_file).

A more concise version of the above code is:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_content_root("/static")
            .with_fallback_file("404.html"));

    // Enables serving static files 
    // and fallback to 404.html
    app.use_static_files();

    app.run().await
}
```

The [`use_static_files()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_static_files) method combines [`use_static_assets()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.use_static_assets) and [`map_fallback_to_file()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_fallback_to_file). However, the fallback feature is only enabled if a fallback file is specified.

::: tip
Point [`with_fallback_file()`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_fallback_file) at `index.html` to render every client-side URL from the one shell — the usual single-page application setup.
:::

### How the file is served

The fallback file is served by a `GET` route covering the mount's prefix and `{*path}` below it — an ordinary route in the router, which settles three questions worth knowing about:

* **It answers `GET` and `HEAD` only.** The shell is how a client-side URL renders the application, and a browser navigates with `GET`. Anything else — a `POST` to a mistyped API path, an `OPTIONS`, a `PUT` to the path of a file — is answered `405` with `Allow: GET,HEAD`, the same answer any route gives a method it lacks. That is what keeps a mistyped write from getting an HTML page and a `200`, and failing in the client at `res.json()` instead of where it was made.
* **A route of yours answers before the shell.** A literal or a parameter route is read before a catch-all at every position, so `map_get("/health", ..)` keeps answering with a root mount in place, in either registration order. A `GET` route mapped by hand at one of the shell's own positions — `map_get("/{*rest}", ..)` beside a root mount — simply takes that position over.
* **It is not the application's fallback slot.** [`map_fallback()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_fallback) and `map_fallback_to_file()` no longer replace each other: the shell answers under the mount's prefix, and `map_fallback` answers whatever lies outside it.

Like the files themselves, the shell route stays out of the route listing printed at startup and out of the OpenAPI document.

::: tip Serving an API from the same server
Under a **root** mount the shell covers every `GET` path, so `map_fallback` is left with nothing to answer — the shell gets there first, and other methods are answered `405`. To keep an API's misses in the API's own shape, give its group a [fallback of its own](/volga-docs/en/getting-started/route-groups.html#a-fallback-for-the-group): the router prefers it for sitting deeper than the shell.

```rust compile
use volga::{App, http::Uri, not_found, ok};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_content_root("static")
            .with_fallback_file("index.html"));

    app.group("/api", |api| {
        api.map_get("/users", || async { ok!("users") });

        // GET /api/uesrs -> 404 JSON, not the SPA shell
        api.map_fallback(|uri: Uri| async move {
            not_found!("no endpoint at {}", uri.path())
        });
    });

    // Every other unknown path renders the application
    app.use_static_files();

    app.run().await
}
```
:::

## Serving Under a Prefix

A [route group](/volga-docs/en/getting-started/route-groups.html) keeps the mount to one part of the URL space:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // Files are served under /static/* only
    app.group("/static", |g| {
        g.use_static_assets();
    });

    // Reached as usual: the mount declines everything outside its prefix
    app.map_get("/{id}", |id: i32| async move { id });

    app.run().await
}
```

The group's middleware — `wrap`, `with`, `filter`, `map_ok`, `authorize`, a rate limiter — wraps the files this mount serves, exactly as it wraps the routes the group registered, nested groups included.

[`RouteGroup::use_static_files()`](https://docs.rs/volga/latest/volga/app/router/struct.RouteGroup.html#method.use_static_files) mounts the files **and** the fallback file under that prefix, which is where the shell answers and nowhere else — one server can host a front end under `/app` and keep the rest of its URL space to itself:

```rust compile
use volga::{App, ok};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_content_root("static")
            .with_fallback_file("index.html"));

    // GET /app/assets/app.js -> the file
    // GET /app/settings      -> index.html
    app.group("/app", |g| {
        g.use_static_files();
    });

    // GET /health -> the route; GET /elsewhere -> 404, not the shell
    app.map_get("/health", || async { ok!("healthy") });

    app.run().await
}
```

The group's middleware runs around the shell as it does around the files.

### A parameter in the prefix

A prefix may carry a route parameter. It matches any one segment and names no directory, so one content root serves every value: `/acme/app.css` and `/globex/app.css` are both `app.css` under the content root, `/acme` is the index file, and the fallback file is the same shell for every tenant.

The group's middleware reads the value through the path extractors, around a file as around a route, so a `filter` or an `authorize` of the group decides who gets the files:

```rust compile
use volga::{App, Path};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_content_root("static")
            .with_fallback_file("index.html"));

    // GET /acme/assets/app.js -> static/assets/app.js
    // GET /acme/settings      -> index.html
    app.group("/{tenant}", |g| {
        // Only the tenants the application knows get the files
        g.filter(|Path(tenant): Path<String>| async move {
            matches!(tenant.as_str(), "acme" | "globex")
        });
        g.use_static_files();
    });

    app.run().await
}
```

Around a file and the fallback file, the path parameters are the prefix's alone, so `Path<String>` reads the tenant at a deep link as well as at `/acme`. Two mounts whose prefixes differ only in the names of their parameters, `/{tenant}` and `/{org}`, are one prefix, and the second is not registered.

::: warning A parameter claims almost every path
At the top level, `app.group("/{tenant}", ..)` matches any request with at least one segment, and a file answers before a route does: `/api/assets/app.js` is served `assets/app.js` as much as `/acme/assets/app.js` is, and with a fallback file set, every `GET` that no route claims, except `/`, is answered with the shell. A `filter` that accepts only the tenants the application knows keeps the files to them; a literal segment in front of the parameter, `/t/{tenant}`, keeps them to a part of the URL space.
:::

::: tip Asset URLs have to carry the tenant
A build that writes its asset URLs from the root, `/assets/app.js`, asks for `app.js` under the tenant `assets`, which is a `404`. Build the assets with a relative base and link to the page with a trailing slash, `/acme/`: from `/acme` the relative URL `assets/app.js` is `/assets/app.js`. Or serve the assets under a literal prefix of their own, a group at `/static`, and let the mount under `/{tenant}` answer with the shell.
:::

:::warning Two limits of a group mount
* **A catch-all in the prefix is refused.** `/files/{*rest}` reads the rest of the path and leaves nothing under it to name a file by, so the mount is not registered and a warning says so at startup.
* **A group's CORS policy does not reach the files**, the fallback file included. A policy is resolved from the route that matched, and a file is served without one, so the policy that applies is the application's — configured with [`with_cors()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_cors). For the same reason a preflight aimed at a file's path is answered as one for an unmatched path.
:::

## Directory Browsing

Like fallback files, directory browsing is disabled by default. You can enable it using [`with_files_listing()`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_files_listing). However, this is not recommended for production environments — an application that leaves it on in a release build says so on startup.

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_content_root("/static")
            .with_fallback_file("404.html")
            .with_files_listing());

    // Enables serving static files 
    // and fallback to 404.html
    app.use_static_files();

    app.run().await
}
```

## Caching

Every static file is served with an `ETag`, a `Last-Modified` and a `Cache-Control`, and a conditional request that still matches is answered `304`.

Which policy a file gets is decided by the **role** the name it is addressed by gives it, not by the file itself:

| Role | What it is | `Cache-Control` |
|---|---|---|
| **asset** | every file addressed by a content-hashed name — `assets/index-a1b2c3.js` | `max-age=86400, public, immutable` |
| **shell** | the index file and the fallback file, addressed by a stable name | `no-cache` |

An asset never changes under the same URL, so it is taken on trust and never revalidated. The shell does change under the same URL, so it is revalidated on every navigation — which costs a `304` and no body while it is unchanged, and picks a deploy up on the next request rather than a day later.

Conditional requests are read in the order RFC 9110 §13.2.2 gives them: `If-Match` and `If-Unmodified-Since` are answered `412 Precondition Failed` when they fail, then `If-None-Match`, which wins over `If-Modified-Since`, is answered `304` while it matches, and only then is [`Range`](#range-requests) read. `Last-Modified` is compared at whole-second precision so a client's echo of it still matches, validators are read for `GET` and `HEAD` only, and a `304` carries the same `Cache-Control` as the full response.

`If-Match` compares tags strongly and the server's tags are [weak](#where-the-etag-comes-from), so `If-Match` holds for `*` alone and a client sending a file's `ETag` in it is answered `412`; send the date in `If-Unmodified-Since` instead. `If-None-Match: *` is answered `304` for any file that exists.

### Configuring the policies

Both roles are configured on [`HostEnv`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html). The builders receive the policy currently in effect, so narrowing a single directive does not mean restating the rest:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_content_root("/static")
            // Assets stay fresh for an hour instead of a day
            .with_asset_cache_control(|cc| cc.with_max_age(60 * 60))
            // The shell is never stored at all
            .with_shell_cache_control(|cc| cc.with_no_store()));

    app.use_static_files();

    app.run().await
}
```

[`with_asset_cache_control()`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_asset_cache_control) and [`with_shell_cache_control()`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_shell_cache_control) are read back with `asset_cache_control()` / `shell_cache_control()`. The two defaults are named by the [`CacheControl::ASSET`](https://docs.rs/volga/latest/volga/headers/cache_control/struct.CacheControl.html#associatedconstant.ASSET) and `CacheControl::SHELL` constants for anyone building a policy from scratch; `CacheControl::EMPTY` is the `const` equivalent of `CacheControl::default()`.

To put the shell on the asset policy anyway — a deployment that never reuses a shell URL:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            .with_shell_cache_control(|cc| cc
                .with_max_age(86400)
                .with_public()
                .with_immutable()));

    app.use_static_files();

    app.run().await
}
```

### Where the `ETag` comes from

A tag is derived either from what the filesystem says about a file or from the bytes in it, and the role decides which — a tag that is never read does not need to cost a read:

| Role | Default | Why |
|---|---|---|
| **asset** | [`ETagSource::Metadata`](https://docs.rs/volga/latest/volga/headers/etag/enum.ETagSource.html) | it is served `immutable`, so a client never revalidates it and the tag is never consulted |
| **shell** | [`ETagSource::Content`](https://docs.rs/volga/latest/volga/headers/etag/enum.ETagSource.html) | it is served `no-cache`, so the tag is what decides between a `304` and a full body on every navigation |

`Metadata` hashes the file's byte length and the whole-second part of its `mtime` — what nginx, Apache and ASP.NET Core tag with, and free, because the server has already made that `stat`. `Content` hashes the bytes themselves: identical wherever one build is deployed, different as soon as a single byte is.

That difference is why the shell defaults to `Content`. Two versions of one file carry the same `Metadata` tag whenever they have the same length and an `mtime` in the same second, which is the ordinary case for the `index.html` of a content-hashed build: its `<script src="/assets/index-a1b2c3.js">` keeps its byte length across deploys, and a deployment that pins timestamps (`SOURCE_DATE_EPOCH`, `tar -p`, `rsync -t`) keeps the second too. A client holding the old tag would then be answered `304` for changed content.

Both sources are configurable, on the same `HostEnv`:

```rust compile
use volga::{App, headers::ETagSource};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_host_env(|env| env
            // Assets that revalidate rather than being taken on trust,
            // so their tags have to hold
            .with_asset_cache_control(|cc| cc.with_max_age(60))
            .with_asset_etag(ETagSource::Content)
            // Back to the cheaper tag, for a deployment that never
            // rewrites the shell in place
            .with_shell_etag(ETagSource::Metadata));

    app.use_static_files();

    app.run().await
}
```

[`with_asset_etag()`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_asset_etag) and [`with_shell_etag()`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html#method.with_shell_etag) are read back with `asset_etag()` / `shell_etag()`. The pairing to keep in mind is with `Cache-Control`: narrow [`CacheControl::ASSET`](https://docs.rs/volga/latest/volga/headers/cache_control/struct.CacheControl.html#associatedconstant.ASSET) so assets start revalidating, and `ETagSource::Content` is what makes their answers trustworthy.

A content tag costs **one read per file version**, not per request: it is remembered against the file's length and its `mtime` at full precision, plus whatever the platform can say about the file rather than its contents — the inode and change time on Unix, the creation time on Windows. A restart starts from an empty cache, and the cache is bounded, so a content root with a file per user does not grow an entry per file and keep it.

::: tip
The `ETag` is **weak** whatever it is derived from. RFC 9110 §8.8.1 reserves strong validation for octet-equality of the representation that is actually sent, and the compression middleware may re-encode a body after the static file server has set the header.
:::

For a handler attaching one of these policies to a response of its own rather than configuring a server, [`CacheControl::asset()`](https://docs.rs/volga/latest/volga/headers/cache_control/struct.CacheControl.html#method.asset) and `CacheControl::shell()` are the same two defaults as ready `Header<CacheControl>` presets, alongside `no_cache()`, `public()` and the rest.

## Range Requests

Every file is served with `Accept-Ranges: bytes` and its `Content-Length`, and a `GET` for one range of it is answered `206 Partial Content` with that slice and a `Content-Range`, read from the offset the range starts at. That is what resuming a download and seeking in `<video>` or `<audio>` ask for:

```
> GET /video.mp4 HTTP/1.1
> Range: bytes=1048576-

< HTTP/1.1 206 Partial Content
< content-type: video/mp4
< accept-ranges: bytes
< content-length: 4194304
< content-range: bytes 1048576-5242879/5242880
```

* **A range** is `bytes=0-1023`, `bytes=1024-` (to the end) or `bytes=-512` (the last 512 bytes). One that starts past the end of the file is answered `416 Range Not Satisfiable` with `Content-Range: bytes */5242880`, the length of the file.
* **Anything else is answered with the whole file**, `200`, as RFC 9110 §14.2 allows: more than one range, a unit other than `bytes`, a `Range` that does not parse, a `HEAD` and an empty file.
* **The [conditional headers](#caching) are read first.** A request that fails `If-Match` is answered `412`, and one that still matches `If-None-Match` is answered `304`, whatever range it asks for.
* **`If-Range` serves the range only while the file is the one the client started with.** It compares tags strongly and the server's tags are weak, so a client resuming with the `ETag` is sent the whole file; one resuming with the `Last-Modified` date, as a browser does when the tag it holds is weak, is sent the range while the date is still the file's.

The index file and the fallback file are served in ranges as well. To serve ranges of a file from a handler, use [`file!` with a `RangeRequest`](/volga-docs/en/requests-responses/files.html#ranges).

::: warning Compression sends the whole file
A range counts the bytes of the file as stored. When the [compression middleware](/volga-docs/en/middleware-infrastructure/compression.html) re-encodes a response, it drops `Range` and `If-Range` from the request, and the client is sent the whole compressed file without `Accept-Ranges`. A client that accepts only `identity`, as a browser does for `<video>`, is served ranges through it.
:::

## Host Environment

For more advanced scenarios, you can use the [`HostEnv`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html) struct, which represents the application's host environment. Using `HostEnv` directly makes it easier to switch between environments.

Here's how you can achieve the same configuration with `HostEnv`:

```rust compile
use volga::{App, File, app::HostEnv};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let env = HostEnv::new("/static")
        .with_fallback_file("404.html")
        .with_files_listing();

    let mut app = App::new()
        .set_host_env(env);

    // Enables serving static files 
    // and fallback to 404.html
    app.use_static_files();

    // Handles new static file uploads
    app.map_post("/upload", |file: File, env: HostEnv| async move {
        let root = env.content_root();
        file.save(root).await
    });

    app.run().await
}
```

Additionally, [`HostEnv`](https://docs.rs/volga/latest/volga/app/struct.HostEnv.html) can be extracted in middlewares and request handlers.

For a full example, see [this repository](https://github.com/RomanEmreis/volga/blob/main/examples/static_files/src/main.rs).

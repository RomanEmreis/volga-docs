# Agent Skill

A packaged [Agent Skill](https://agentskills.io/specification) that teaches a
coding assistant to write Volga correctly — the same material as this site,
reorganised for a model rather than a reader.

<SkillDownload href="/volga-skill.zip" label="Download volga-skill.zip" note="~107 KiB · MIT · tracks volga 0.18.0" />

Source: [`skill/volga`](https://github.com/RomanEmreis/volga-docs/tree/main/skill/volga).

## Why you might want it

Assistants are confidently wrong about Volga. Most Volga code a model has seen
was written before the releases below, and several of their changes still
compile while they answer differently:

| Release | What changed |
|---|---|
| 0.9 | Security defaults; the `with_default_*` helpers are gone |
| 0.10.0 | How requests reach middleware, and how route groups apply what they hold |
| 0.10.1 | What a rejected token is answered with |
| 0.11.0 | Synchronous handlers, catch-all routes, a shutdown timeout |
| 0.11.1 | A fallback of its own for a route group |
| 0.12.0 | A handler's `Err` is an error for `map_err`, not a second response |
| 0.13.0 | Every path parameter arrives percent-decoded |
| 0.13.1 | A request body limit per route group and per route |
| 0.13.2 | A resource server fetches an issuer's keys from a URL of its choosing |
| 0.13.3 | `with_alg` replaces the default `HS256`, and keys are checked against it at startup |
| 0.14.0 | `Dc<T>` is read-only; services and path parameters are checked at startup |
| 0.14.1 | `cache_control`, `use_problem_details` and `ValidPath` renamed after one rule |
| 0.15.0 | `FromRequestHead` is the one extractor trait of your own; Volga's own rejections reach `map_err` |
| 0.15.1 | Uploads stay in their folder, download names are escaped, an empty HMAC secret is refused |
| 0.15.2 | A line break in a server-sent event's value no longer starts another field |
| 0.16.0 | The header read timeout and `TCP_NODELAY` are on by default; each request has its own `CancellationToken` |
| 0.17.0 | `Host` is checked; `http` 1.6 refuses non-ASCII header values given as strings |
| 0.17.1 | A rate limit holds until it recovers; a preflight never runs the handler of a route without a CORS policy |
| 0.18.0 | `save` does not replace a file; a trusted proxy is declared with the header it writes; `[tls]` keeps the settings made in code |

So the typical mistake is not a forgotten method name. It is an assistant that:

* writes `ok!("hi", [("x-key", "v")])` with a comma instead of a semicolon;
* returns `Err("not found".to_string())` and gets a `500`;
* decodes a path parameter that arrived decoded already;
* reaches for `with_default_cors()`, or calls `use_cors()` on an app that never configured CORS;
* mounts static files with `map_static_assets()`;
* ships a bearer-auth setup that answers `400` to every request behind a TLS-terminating proxy.

The skill front-loads exactly those traps, then routes to detail on demand.

## What is in it

| File | Covers |
|---|---|
| `SKILL.md` | Establishing the version and features, the non-negotiables, a minimal app, routing |
| `references/routing.md` | Routes, groups, path/query params, path parameters of your own types, extractors of your own, which extractors go together, JSON, forms, files, multipart, body limits, headers, cookies |
| `references/responses.md` | Response macros, `IntoResponse`, status codes, streaming, errors and `IntoError`, Problem Details |
| `references/middleware.md` | `with` / `wrap` / `attach` / `filter` / `tap_req` / `map_ok`, CORS, compression, static files, rate limiting |
| `references/di-config.md` | DI lifetimes, `Inject`, factories, configuration files, hot reload |
| `references/security.md` | Basic auth, JWT, authorizers, OAuth 2.1 / OIDC, the client crate, TLS, HSTS |
| `references/realtime.md` | WebSockets, WebSocket-over-HTTP/2, Server-Sent Events |
| `references/operations.md` | Feature flags, graceful shutdown, cancellation, tracing, OpenAPI and hand-written schemas, `TestServer` |
| `references/migration.md` | Symptom → cause, and the 0.17.x → 0.18.0, 0.17.0 → 0.17.1, 0.16.x → 0.17.0, 0.15.x → 0.16.0, 0.15.1 → 0.15.2, 0.15.0 → 0.15.1, 0.14.x → 0.15.0, 0.14.0 → 0.14.1, 0.13.x → 0.14.0, 0.13.2 → 0.13.3, 0.13.1 → 0.13.2, 0.13.0 → 0.13.1, 0.12.x → 0.13.0, 0.11.x → 0.12.0, 0.10.x → 0.11.0, 0.10.0 → 0.10.1, 0.9.x → 0.10.x and 0.8.x → 0.9.x upgrade paths |

`SKILL.md` stays short on purpose: an entrypoint an agent always reads, and
eight references it loads only when the task needs one.

## Install

The SKILL.md format is a shared standard, so installation is the same
everywhere: unzip and **copy the `volga/` directory into the tool's skills
folder**, keeping the folder name — it has to match the `name` in the
frontmatter.

| Tool | Personal | Per project |
|---|---|---|
| Claude Code | `~/.claude/skills/volga/` | `.claude/skills/volga/` |
| opencode | `~/.config/opencode/skills/volga/` | `.opencode/skills/volga/` |
| Codex CLI | `~/.codex/skills/volga/` | `.codex/skills/volga/` |

```bash
unzip volga-skill.zip
mkdir -p ~/.claude/skills && cp -r volga ~/.claude/skills/
```

Restart the assistant afterwards — skills are discovered at startup.

opencode also reads `.claude/skills/` and `.agents/skills/`, so a single copy
inside a project can serve more than one tool.

### Anything else

Any assistant that can read a file will do. Point it at `SKILL.md` and let it
follow the links, or add a line to the project's `AGENTS.md`:

```markdown
For Rust web work with the `volga` crate, read
`.agents/skills/volga/SKILL.md` and the reference file it routes you to.
```

## What it front-loads

The whole point of shipping a skill rather than a prose summary is the list
of things a model gets wrong on its own. A sample of what `SKILL.md` puts
before anything else:

* **Custom headers come after a semicolon.** `ok!("Hello"; [("x-key", "v")])`.
  A comma matches the `format!` arm and fails to compile.
* **`with_*` consumes the `App`, `map_*` borrows it.** Configuration is
  chained first; routing needs `let mut app`.
* **`require_https` and `strip_token_from_request` default to on** for bearer
  authentication — the reason a working local setup returns `400` behind a
  reverse proxy.
* **`with_aud` makes `aud` a required claim** unless `without_strict_aud()`
  says otherwise.
* **`with_default_cors()` and `with_default_tracing()` are gone**, and the
  on/off builders (`with_credentials`, `with_preload`, …) no longer take a
  `bool`.
* **`Path<T>` is a tuple, `NamedPath<T>` is the named struct**, and neither
  may be mixed with positional path parameters in one handler. A type of
  your own becomes a path parameter through `FromPathArg` since 0.13.0.
* **`full` is not everything** — `#[derive(Claims)]`, `#[http_header]`,
  development certificates and `TestServer` each need a feature `full` does
  not include.
* **A rejected bearer token is `401`, not `403`** since 0.10.1 — `403` is
  left to a valid token that lacks the role or permission a route asks for.
* **An unresolvable DI graph stops the app at startup** since 0.10.1, so a
  hand-written `impl Inject` should declare what it resolves.
* **A synchronous handler runs on the runtime worker** — blocking work goes
  in `blocking`, not in a plain `fn` handler.
* **A catch-all value is not a safe file path**: `{*path}` arrives
  unnormalized, `..` included.
* **Endless responses end on the shutdown signal**, via the `ShutdownHandle`
  extractor, instead of being closed at the shutdown timeout.
* **The SPA shell answers `GET` and `HEAD` alone** since 0.11.1, and an API
  sharing the server gives its group a `map_fallback` of its own.
* **A handler's `Err` is an error** since 0.12.0: it reaches `map_err`, a
  bare string answers `500`, and an error type implements `IntoError` —
  never `From<T> for Error`.
* **Path parameters arrive decoded** since 0.13.0: a handler never decodes
  one again, and a literal segment written with `%XX` panics at mapping.
* **A body limit belongs where the body is read** since 0.13.1: a route
  group or a route raises or lowers it for itself, the most specific limit
  wins, and a body over it answers `413`.
* **`with_issuer` is the `iss` tokens carry** — when the server cannot
  reach it (a container, an ingress host), 0.13.2 fetches the keys from
  `with_jwks_uri` instead of pointing the issuer at an internal URL.
* **`with_alg` names the whole list** since 0.13.3: the first call replaces
  `HS256`, `encode` signs with the first, a static RSA, EC or Ed25519 key
  comes with `with_alg` of its family or the app does not start, and
  `with_iss` makes `iss` a required claim.
* **`Dc<T>` is read-only** since 0.14.0: changing state lives behind a
  `Mutex`, an `RwLock` or an atomic inside the service, and a handler or
  middleware taking a service nobody registered stops the app at startup.
* **A handler reads only the path parameters its route declares** since
  0.14.0: `map_get("/sum", |x: i32, y: i32| ..)` panics where it is mapped,
  instead of answering `500` on every request.
* **An extractor of your own implements `FromRequestHead`** since 0.15.0,
  and the same impl serves handlers and middleware; `FromRequest` and
  `FromRequestRef` are sealed bounds. `HttpRequest` stands last, and a
  `FromPathArg` type of your own is taken as `Path<T>`.
* **Volga's own `401`, `404`, `405` and `429` reach `map_err`** since
  0.15.0, so an error handler answers with `e.status()`, never a fixed
  status, and a scoped `map_err` covers its whole route or group.
* **An HMAC secret is never empty** since 0.15.1: `from_secret` panics on
  one, so a secret read with a fallback to `""` stops the start.
* **A client's file name goes to `save`**, which keeps the file in its
  folder since 0.15.1, never into a path joined by hand. Since 0.18.0 `save`
  answers `409` to a file that exists.
* **A header value given as a string is ASCII** since 0.17.0: `http` 1.6
  refuses anything else at run time, so text from users is encoded first.

## The code in it compiles

The Rust in the skill is compiled against the published `volga` crates in this
repository's CI, on the same job that checks the snippets on this site — so
what an assistant copies out of it builds. Blocks that show a shape rather
than a program (a signature, a trait impl with elided bodies) opt out
explicitly.

Run the same check yourself after editing:

```bash
python3 ci/check-snippets.py --docs-dir skill --default-mode compile-fragment --default-features "full auth-full macros dev-cert test"
```

## Version

The skill tracks volga **0.18.0** on MSRV **1.90**. The frontmatter records
both, so an assistant can tell whether the skill matches the crate in front
of it:

```yaml
metadata:
  volga-version: "0.18.0"
  msrv: "1.90"
```

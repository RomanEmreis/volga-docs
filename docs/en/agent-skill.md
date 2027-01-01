# Agent Skill

A packaged [Agent Skill](https://agentskills.io/specification) that teaches a
coding assistant to write Volga correctly — the same material as this site,
reorganised for a model rather than a reader.

<SkillDownload href="/volga-skill.zip" label="Download volga-skill.zip" note="~76 KiB · MIT · tracks volga 0.18.0" />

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
| `SKILL.md` | Establishing the version and features, a minimal app, the non-negotiables, names from older code, a checklist |
| `references/routing.md` | Routes, groups, path/query params, path parameters of your own types, extractors of your own, which extractors go together, JSON, forms, files, multipart, body limits, headers, cookies |
| `references/validation.md` | `Validate`, `Valid<E>`, `#[derive(Validate)]`, `ValidationError` |
| `references/responses.md` | Response macros, `IntoResponse`, status codes, streaming, errors and `IntoError`, Problem Details |
| `references/middleware.md` | `with` / `wrap` / `attach` / `filter` / `tap_req` / `map_ok`, CORS, compression, static files, rate limiting |
| `references/di-config.md` | DI lifetimes, `Inject`, factories, configuration files, hot reload |
| `references/security.md` | Basic auth, JWT, authorizers, OAuth 2.1 / OIDC, the client crate, TLS, HSTS |
| `references/realtime.md` | WebSockets, WebSocket-over-HTTP/2, Server-Sent Events |
| `references/operations.md` | Feature flags, graceful shutdown, cancellation, tracing, OpenAPI and hand-written schemas, `TestServer` |
| `references/troubleshooting.md` | Compile errors, panics at startup, unexpected statuses |
| `references/migration.md` | The [Migration](/volga-docs/en/reference/migration.html) page of this site |

`SKILL.md` stays short on purpose: an entrypoint an agent always reads, and
ten references it loads only when the task needs one.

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
* **Configuring is not activating.** `with_cors` needs `use_cors`, and
  `with_oauth` needs `use_oauth`.
* **A bare string in `Err` is a `500`.** A client error carries its status:
  `Err((StatusCode::NOT_FOUND, "no such order"))`.
* **Path parameters arrive decoded**, and a handler that reads more of them
  than its route declares panics where it is mapped.
* **A rejected bearer token is `401`, not `403`**, and behind a
  TLS-terminating proxy every request is a `400` until `require_https(false)`.
* **Global middleware also runs for requests that match no route.**
* **A client's file name goes to `save`**, never into a path joined by hand.
* **`full` is not everything**: `#[derive(Claims)]`, `#[http_header]`,
  development certificates and `TestServer` each need a feature of their own.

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

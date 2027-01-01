# Troubleshooting

Look up the message or the symptom before rewriting anything. This file
describes the release named in `SKILL.md`. For code written for an older one,
read `migration.md` as well.

* [Compile errors](#compile-errors)
* [Errors and panics at startup](#errors-and-panics-at-startup)
* [Unexpected statuses](#unexpected-statuses)
* [Something does not happen](#something-does-not-happen)
* [Connections and streams](#connections-and-streams)

## Compile errors

| Error | Cause and fix |
|---|---|
| `argument never used` in `ok!` / `status!` | the header array follows a comma. Put `;` before it |
| `` `X` cannot be the error of a request handler's `Result` `` | `X` is a response (`HttpResponse`, `Json<T>`), an integer, or a type without `IntoError`. Return the response as `Ok`, attach a body with `Error::with_response`, use `StatusCode`, or write `impl IntoError for X` |
| `conflicting implementations of trait From<X> for volga::error::Error` (E0119) | `IntoError` provides that `From`. Delete yours |
| `` `F` is not a filter `` with a `Result<(), E>` | `E` is only `std::error::Error`. `.map_err(\|e\| (StatusCode::BAD_REQUEST, e))` |
| `` `HttpRequest` takes the whole request, so it stands last `` (`cargo build` only) | move it last: `\|id: u64, req: HttpRequest\|` |
| `a handler takes one extractor of the request body, HttpRequest included` (`cargo build` only) | keep one and read the rest from it |
| `a handler reads path parameters either by position or through Path<T> / NamedPath<T>, not both` (`cargo build` only) | pick one style |
| `` `Path<X>` is not an extractor `` for a struct | `NamedPath<X>` with `Deserialize`, or a tuple |
| `` `OrderId` is not an extractor this handler or middleware can take `` | a `FromPathArg` type is read through `Path<T>`: `\|Path(id): Path<OrderId>\|`. Anything else of your own implements `FromRequestHead` |
| `` the trait `FromPathArg` is not implemented for `X` `` | `FromStr` is not enough. `impl FromPathArg for X`, with `arg.parse().map(X)` as the body |
| `` the trait bound `X: Sealed` is not satisfied `` on `impl FromRequestRef` / `FromRequest` | `impl FromRequestHead for X` |
| `cannot assign to data in dereference of Dc<T>` (E0594, E0596) | `Dc<T>` is read-only. Put the state behind a `Mutex`, an `RwLock` or an atomic inside `T` |
| `` `{closure}` is not a factory the DI container can call `` | a factory with arguments returns `Result<T, volga::di::error::Error>`: wrap the value in `Ok(..)` |
| `is not a request handler` on a synchronous closure | its result does not implement `IntoResponse` |
| `blocking` rejects a handler | it takes a synchronous one: drop `async`, or drop `blocking` |
| `type annotations needed` in an inline `map_ok` | use a named function with a return type |
| `method takes N generic arguments but N-1 ... were supplied` on `map_*` | add a trailing `_`: `map_get::<_, _, (i32,), _>(..)` |
| `no method named map_get found for struct App` | a `with_*` stands after the routes, or `App` is not `mut` |
| `cannot find derive macro Claims` | feature `jwt-auth-full` or `auth-full`; `full` does not include it |
| `cannot find derive macro Validate` | feature `validation-derive`, in `full` |
| `cannot find attribute http_header` | feature `macros`; `full` does not include it |
| `` `#[http_header]` can only be applied to a unit-like struct `` | `struct ApiKey;` without fields. The value is in `Header<ApiKey>` |
| `` `Claims` can only be derived for structs `` | derive it on the struct the payload deserializes into |
| `cannot create non-exhaustive struct` for `Problem`, `TlsConfig`, `RedirectionConfig` | use the builders |
| a `match` on `WsEvent`, `Authorizer`, `Encoding`, `OAuthErrorCode` is not exhaustive | add a `_ =>` arm |
| `future cannot be sent between threads safely` | a `std::sync` guard is held across `.await`. Drop it first, or use `tokio::sync` |

## Errors and panics at startup

`run()` returns `Err`, or the call that maps a route or configures the app
panics.

| Message | Cause and fix |
|---|---|
| `` `T` is not registered, and is resolved by `GET /..` `` | register `T`, or take `Option<Dc<T>>` where it is optional. Signed and private cookies need their key |
| `dependency cycle: A -> B -> A` | break the cycle the message names |
| `Bearer auth: the decoding key is ..., which cannot verify ... tokens` | the key does not fit `with_alg`. An RSA, EC or Ed25519 key needs `with_alg` of its family; without it the list is `HS256` |
| `[tls] section is invalid: unknown field` | a typo in the configuration file |
| an `io::Error` naming the address | `bind` got an address it cannot resolve |
| `an HMAC secret cannot be empty`, `JWT_SECRET env var is empty`, `key file .. is empty` | the secret is not set; usually read with `unwrap_or_default()`. Set it, or use `try_from_secret` / `try_from_env` / `try_from_file` |
| `the rate limit secret must be at least 16 bytes long` | the same for `with_rate_limit_secret` |
| `` the handler reads N path parameters, but the route declares M `` | declare them in the route or the group prefix, read them with `Query<T>`, or take `Option<T>` |
| `` the handler reads 1 path parameter through `Path<T>`, but the route declares 2 `` | a tuple, or `NamedPath<T>` |
| `invalid route ...: the segment ... carries a percent-escape` | write the text: `"/docs v1"`, not `"/docs%20v1"` |
| `a catch-all parameter reads the rest of the path` | `{*name}` is the last segment; a group prefix ending in one takes no routes |
| `ambiguous route` | one verb, or a `GET` and a `HEAD`, name one parameter differently. Use one name |
| `` CORS policy "x" is not configured `` | `cors_with("x")` without a policy named `x` in `with_cors` |
| a CORS panic in `use_cors()` | no `with_cors(..)`, or `with_credentials()` with a wildcard |
| an HSTS panic | `with_preload()` with `max_age` under one year |
| a configuration panic | `with_default_config()` without a file, or a required section is missing |
| a panic in `with_max_header_list_size` or `with_header_read_timeout` | `Limit::Unlimited` for the first, a zero `Limit::Limited` for the second |
| `run_blocking()` panics or hangs | it is called inside a Tokio runtime. Use `run().await` |

## Unexpected statuses

| Symptom | Cause and fix |
|---|---|
| `400` on every request to a protected route, though it works locally | a proxy terminates TLS and `require_https` is on. `require_https(false)` |
| `400` `invalid_request` | `Authorization` is there, but is not a bearer value |
| `400` `Missing Host header.`, `Multiple Host headers.`, `Invalid Host header.` | the client sends a bad `Host`, as raw-socket health checks do. Fix it, or `without_host_validation()` |
| `400` `Request rejected by filter` | a `filter` returned `false`. Return `Err((StatusCode::.., ".."))` for another status |
| `400` before any route runs | the path does not decode: `%zz`, `%FF` |
| `400` `Decompression error: InvalidCompressedBody` | the body is broken, or its window is too large: zstd `--ultra` levels and `--long`, large-window Brotli |
| `400` ``Header: `x` not found`` | `Header<T>` is required. Take `Option<Header<T>>` |
| `400` `Header: failed to parse header value` | the handler gives a header value as a string that is not ASCII. Encode it, or use `HeaderValue::from_bytes` |
| `401` with a bare `Bearer` challenge | no credentials |
| `401` `invalid_token` | expired, bad signature, wrong or missing claim. `with_aud` and `with_iss` make their claims required; the first `with_alg` replaces `HS256` |
| `401 invalid_token` for every token after `with_issuer` got an internal URL | `with_issuer` is the `iss` of the tokens. Restore it and add `with_jwks_uri(<reachable URL>)` |
| `401` or `403` for an unknown path, instead of `404` | global `authorize` or `filter` also runs for unmatched requests. Check `ctx.matched_route()` |
| `403` `insufficient_scope` | a valid token without the role or permission |
| `405` with `Allow: GET,HEAD` for an unknown path | the SPA shell answers only `GET` and `HEAD` |
| `405` for a CORS preflight | the route has no CORS policy |
| `406`, `415` | the feature of that compression algorithm is off |
| `409` `File exists` for an upload | `save` and `save_all` do not replace a file. `save_as` with a path you choose does |
| `403` or `500` for every upload | the app cannot create files in the folder |
| `412` for a static file | its `ETag` is weak, so `If-Match` fails. Send the date in `If-Unmodified-Since` |
| `413` | the body limit of the route, 5 MB by default. `with_body_limit` on that route |
| `429` for all the clients behind a proxy at once | the proxy is not in `with_trusted_proxies`, or is listed with the wrong header |
| `429` sooner than the routes are called | a global limiter counts unmatched requests too |
| `500` for an error a handler returned | `Err` of a string has no status. Return `(StatusCode, "..")` |
| `500` in place of every `401`, `404`, `405` and `429` | `map_err` answers a fixed status. Use `error.status()` |
| `500` `slot not filled` | a `Dc<T>` of a slot is read before the middleware fills it |
| `503` from a protected route | no keys of the issuer are loaded: it is unreachable, or `http://` with `require_https` on |

## Something does not happen

| Symptom | Cause and fix |
|---|---|
| rate limiting never triggers, tokens are not checked against the issuer, no OpenAPI page | `with_*` without its `use_*` |
| no CORS headers anywhere | the policy is **named**. Routes need `cors_with("name")` |
| a route stopped answering after `use_static_files()` | a file on disk answers first. Mount the files under a group prefix |
| `map_fallback` is never reached | the shell of a root mount answers every `GET`. Give the API group its own `map_fallback` |
| static files are not compressed or lack CORS headers | call `use_static_files()` after `use_compression()` and `use_cors()` |
| a handler cannot read `Authorization` | `strip_token_from_request(false)` keeps it |
| text fields of a form are missing after `save_all` | it saves only the fields with a file name. Read the others with `next_field` |
| a path parameter is decoded twice | the router decoded it already. Remove your own decoding |
| processes with a shared store count a client separately | set one `with_rate_limit_secret` in all of them |
| a TLS setting is in force though `[tls]` does not name it | it is made in code; the section overrides only its own keys |
| a compressed download does not resume | ranges are dropped from a response that is compressed |
| the server is reachable from the network | `App::new()` listens on every interface off Windows. `bind` explicitly |

## Connections and streams

| Symptom | Cause and fix |
|---|---|
| a proxy or a pool sees occasional failures on a reused connection | the server closes a keep-alive connection after 30 s idle. Keep the idle timeout of the pool lower, or raise `with_header_read_timeout` |
| a slow client is disconnected after 30 s | the same timeout bounds the request head and the TLS handshake |
| connections are refused under `with_max_connections` | open WebSockets and the HTTPS redirection port count too. Raise the limit |
| an SSE feed or a stream is cut off during shutdown | the shutdown timeout closed it. End it on `ShutdownHandle::cancelled()` |
| a spawned task stops when the client leaves | it holds the request's `CancellationToken`. Give it one of its own |
| a task that feeds a streamed body runs on after the client left | the token is not cancelled once the response has started. Watch the channel: `Sender::closed()` |
| other requests stall while one runs | a handler blocks the worker. Wrap it in `blocking`; `with_slow_poll_warning` finds it |

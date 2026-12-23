# Changelog

## 2.1.0 — ASGI for GA Python Workers

### ASGI request body limit (default 1 MiB)

- On the `app.asgi` entry point, request bodies are now read lazily (only
  when the handler touches them) and are capped by
  `Kinglet(max_body_size=...)`, default `1024 * 1024`. The cap counts bytes
  actually received, including chunked requests without `Content-Length`;
  exceeding it returns HTTP 413. Raise it for larger uploads, e.g.
  `Kinglet(max_body_size=8 * 1024 * 1024)`. Header-only authentication runs
  before any body is read. The legacy `await app(request, env)` entry point
  is unchanged.
- Concurrent body reads on one request are serialized; a failed or
  cancelled read is remembered and re-raised rather than retried against a
  partially consumed transport.

### Security hardening

- `SchemaLock.write_lock_file`/`read_lock_file` confine lock paths to the
  working directory: `..` escapes, outside absolute paths, NUL bytes and
  symlink escapes are refused (`ValueError` on write, `None` on read).
  `orm_deploy --output/--lock` paths outside the project directory no
  longer work; `os.PathLike` filenames are accepted.

### ASGI alignment (Cloudflare Python Workers GA)

- New explicit `app.asgi` entry point (ASGI 3 HTTP + lifespan) sharing one
  dispatch core with the preserved `await app(request, env)` Worker entry
  point. No signature guessing; no separate routing/auth/middleware pipeline.
- New `kinglet.asgi.with_env()` wrapper to inject settings/dependencies into
  the ASGI scope outside Workers.
- `Request.from_asgi(scope, receive)` construction path with exact binary
  bodies, cached buffered reads, raw/`raw_path`/query/header distinctions,
  mount handling via `scope["root_path"]`, per-request `state`, and
  `scope["env"]` bindings with identity preserved.
- Strict ASGI response emission: JSON/text/bytes/streaming with repeated
  headers preserved; unsupported types raise `TypeError` (no stringify,
  base64, or empty-success fallbacks). Workers-native responses stay
  supported on the legacy path only.
- Pinned behavior: `Request.body()` remains a text alias (binary access is
  `.bytes()`); empty/malformed JSON still parses to `None`; transport
  failures raise. One intentional narrowing: the legacy `bytes()` text
  fallback no longer swallows transport errors into `b""`.
- Added `docs/ASGI.md` with the entry-point, environment, lifespan,
  response, binary, and prefix contracts.

### ORM

- `IntegerField` once again accepts the legacy positional `Field` arguments
  (`default`, `null`, `unique`, `primary_key`) for backward compatibility.
- Positional booleans for `IntegerField` now raise `TypeError` because the first
  positional boolean is ambiguous: it could mean either `default=True` or
  `index=True`.
- Boolean defaults should be passed explicitly by keyword:
  `IntegerField(default=True)`.
- Integer indexes should be passed explicitly by keyword:
  `IntegerField(index=True)`.

### Generated migration endpoints (`orm_deploy`)

- Unauthorized calls to the generated `/api/_migrate` endpoints now return a
  real `Response(..., status=401)` instead of a `(dict, 401)` tuple that
  could be served as a success.
- Failed migrations now return HTTP 500 with the per-model/per-migration
  results instead of reporting success.
- The generated status endpoint now imports `Response` and
  `SCHEMA_LOCK_FILE` it previously referenced without importing, and the
  templates no longer emit doubled `{{ }}` braces.
- Regenerate these endpoints if you copied them into your app.

### Request

- Workers-native `request.json()` is parsed once and cached, so repeated
  `json()` calls no longer re-read the underlying body.

### Testing (`MockD1Database`)

- Savepoints now behave like SQLite/D1: `ROLLBACK TO` keeps surrounding
  work, an inner `RELEASE` merges without committing, the outermost
  `RELEASE` commits, and failed control statements leave transaction
  bookkeeping untouched.
- Rollback after a failed statement or batch no longer masks the original
  error, and a connection still in a transaction is never switched back to
  auto-commit.

### Demos

- Four live ASGI/legacy canary demos are deployed and documented. The R2
  demo requires an `UPLOAD_TOKEN` secret for uploads (constant-time
  compared), and the TOTP demo no longer ships hardcoded secrets in
  `wrangler.toml`. The values that file used to contain are public: if you
  deployed your own copy of the demo with them, replace them with fresh
  secrets (see `examples/totp_workers_demo/README.md`). The hosted canary
  was rotated on 2026-10-16 and verified on 2026-12-24.

## 2.0.0 — Default-deny route security

### ⚠️ Breaking change: routes must declare their access posture

Kinglet now refuses, by default, to register a route that does not declare how
it is secured. This closes a class of authorization-bypass findings at the
framework level: a security decorator applied **above** a route decorator used
to leave the route silently unprotected (because the route registers and
dispatches exactly the callable it was given, and the later wrapper is never
seen). Rather than recover the wrapper by name — which reintroduces route
confusion — the framework now requires every route to be explicitly public or
explicitly protected, and fails closed otherwise.

At route registration (import time for module-level routes), a route is accepted
only if **one** of these holds:

1. It is declared public: `@app.get("/health", public=True)`.
2. Its handler carries a recognized access-control marker — set by a built-in
   auth decorator applied with the route decorator outermost, or by a custom
   decorator wrapped with the new `@security_decorator`.

Otherwise registration raises `RuntimeError` with guidance.

### Migration

For each route, do **one** of the following:

- **Public endpoint** (health, status, docs, public listings):
  ```python
  @app.get("/health", public=True)
  async def health(request): ...
  ```

- **Protected by a built-in decorator** — no change if already in the correct
  order (route decorator outermost):
  ```python
  @app.get("/admin")
  @require_auth
  async def admin(request): ...
  ```

- **Protected by your own decorator** — wrap it once with `@security_decorator`:
  ```python
  from kinglet import security_decorator

  @security_decorator
  def require_admin(handler):
      @functools.wraps(handler)
      async def wrapped(request): ...
      return wrapped
  ```

- **Authorize in middleware, or migrate later** — opt out per app:
  ```python
  app = Kinglet(enforce_route_policy=False)
  ```

> `validate_json_body` and `require_field` are validation, not access control;
> a route carrying only validation still needs `public=True` or real auth.

### Added

- `security_decorator` — make a custom security decorator recognized by the
  route policy (and fail fast in reversed order).
- `mark_secured` / `is_secured` — low-level helpers for the access-control marker.
- `public=True` keyword on all route decorators (`get`/`post`/`put`/`delete`/
  `patch`/`head`/`options`/`route`) on both `Kinglet` and `Router`.
- `enforce_route_policy` constructor flag on `Kinglet` and `Router` (default `True`).

### Notes

- Built-in auth/access decorators (`require_auth`, `require_owner`,
  `require_participant`, `require_claim`, `require_elevated_session`,
  `require_elevated_claim`, `allow_public_or_owner`, `require_dev`) now mark
  their routes as secured automatically.
- **`geo_restrict` does NOT satisfy the policy.** It reads the forgeable
  `CF-IPCountry` hint and fails open in production, so it is a supplementary
  filter, not an identity posture. A geo-restricted route needs `public=True`
  or a real auth decorator. (`require_dev` fails closed → 404 in production, so
  it does count.)
- Disabling the policy (`enforce_route_policy=False`) emits a
  `RoutePolicyWarning` so an intentional opt-out is not mistaken for one
  forgotten during migration.
- The "secured" posture is tracked by **object identity** in an internal weak
  registry, set via `mark_secured()` / `@security_decorator`. There is no public
  `__kinglet_secured__` attribute: hand-setting that attribute does nothing
  (use `mark_secured()`), and it cannot be laundered onto an outer wrapper by
  `functools.wraps`. The route-registered order guard uses a single weak
  registry keyed by **logical identity**: `id()` for ordinary callables, and
  `(id(instance), id(function))` for bound methods, so a *fresh* `obj.method` access of
  a registered bound method is still recognized and the reversed-order guard
  still fires. It also tracks unhashable callable handlers, and is not copied by
  `functools.wraps`. (The secured marker deliberately stays strict-`id` only:
  logical/value equality there would let a value-equal callable launder the auth
  posture.)
- **Residual order-guard limitation (by design).** A handler that is not
  weakref-able (e.g. `__slots__` without `__weakref__`) cannot be tracked at
  all; Kinglet warns (`RoutePolicyWarning`) at registration. This is **not** a
  default-config risk (the default policy refuses an unsecured route before it
  registers); it only matters under `enforce_route_policy=False` with a reversed
  security decorator. Teams that want such cases to fail rather than warn should
  treat `RoutePolicyWarning` as an error in CI:
  `warnings.filterwarnings("error", category=RoutePolicyWarning)`.
- `Kinglet` now also exposes `head()` and `options()` route decorators (were
  previously only on `Router`).
- The registration error names the offending handler and points at
  `@security_decorator`.
- Dispatch is unchanged: a route still executes exactly the callable registered
  at declaration time. No module/global name lookup, closure walking, or
  `__wrapped__` traversal is used to select handlers.

# nox

A lightweight, statically typed web framework for [Dusky](https://github.com/duskylang/dusky), built on top of `std/http` and `std/json`.

## Features

- **Unified typed model**: `App[S, E]`, `Group[S, E]`, and standalone `Router[S, E]` carry your request state type `S` and error union `E`.
- **State transformations (`.with(...)`)**: Derive narrower typed contexts per route or group (for example `AppState -> AuthedCtx -> OrderCtx`) while preserving all parent middlewares.
- **Two-layer middleware**:
  - `app.intercept(...)` runs outside the router and `on_error` (non-generic HTTP boundary for logging, request IDs, CORS, and preflight handling).
  - `.use(...)` runs inside the router with full access to `S` and `try`.
- **Segment-tree router**: `static` > `:param` > `*wildcard` precedence with backtracking, strict trailing slashes, `404` vs `405` with canonical `Allow` headers, automatic `HEAD` fallback for `GET` routes, and fail-fast conflict detection on registration.
- **Pull-based `Context`**: Path params (`param`, `param_int`), lazy query parsing (`query`, `query_all`, `query_int`), JSON bodies (`json_body[T]`), URL-encoded and `multipart/form-data` parsing (`form`, `form_value`, `multipart`), lazy cookies (`cookie`, `cookies`), and cross-cutting string metadata (`set`, `get`).
- **Built-in utilities**: `middleware::request_id`, `middleware::logger`, `middleware::cors`, `app.static(...)`, RFC 6265 cookies (`src/cookie.dsk`), and Server-Sent Events (`src/sse.dsk`).
- **Native `std/http` handler builder**: `App` compiles down to `app.handler() -> func(http::Request) -> none!http::Response`, plugging straight into `http::listen(...)` + `server.serve(...)` so TLS, compression, timeouts, connection limits, and graceful shutdown come straight from `std/http`.
- **First-class testing**: Dispatch requests in memory with `app.dispatch(http::test_request(...))` or run loopback tests with `http::listen("127.0.0.1", 0)` and `server.serve(app.handler())`.

## Quickstart

Use Dusky 0.19.0-devel with support for typed error payloads and merged error methods.

```nim
import "std/http"
import "@/src/context"
import "@/src/middleware"
import "@/src/nox"

func main() -> http::HttpError!void
    let mut app = nox::App.init(void)
    app.intercept(middleware::request_id())
    app.intercept(middleware::logger())

    app.get("/hello/:name", func(mut ctx, _)
        let name = ctx.param("name") orelse "world"
        return http::text("Hello, ${name}!")
    end)

    let server = try http::listen("127.0.0.1", 8080)
    server.serve(app.handler())
end
```

## Typed State, Errors, `.with(...)`, and Routers

Define your shared dependencies `S` and a merged application error set `E`, then map errors once in `on_error`:

```nim
import "std/http"
import "@/src/context"
import "@/src/nox"

error AuthError
    unauthorized

    pub func status(self: @) -> int
        return 401
    end

    pub func message(self: @) -> string
        return "unauthorized"
    end
end

error AppError = AuthError | nox::ParamError

struct AppState
    service: string
end

struct AuthedCtx
    app: AppState
    user: string
end

func require_user(mut ctx: context::Context, state: AppState) -> AuthError!AuthedCtx
    let user = ctx.req.headers.get("X-User") orelse return AuthError.unauthorized
    return AuthedCtx(app = state, user = user)
end

func tasks_router() -> nox::Router[AuthedCtx, AppError]
    let r = nox::Router[AuthedCtx, AppError].init()
    r.get("/", func(mut ctx, state)
        return http::text("tasks for ${state.user}")
    end)
    r.get("/:id", func(mut ctx, state)
        let id = try ctx.param_int("id")
        return http::text("task #${id} for ${state.user}")
    end)
    return r
end

func build_app() -> nox::App[AppState, AppError]
    let state = AppState(service = "tasks-api")
    let mut app = nox::App.init(state, on_error = nox::json_error_handler[AppError]())

    app.get("/health", func(mut ctx, state)
        return http::text(state.service)
    end)

    app.group("/api")
        .with(require_user)
        .route("/tasks", tasks_router())

    return app
end
```

See [examples/tasks/](examples/tasks/app.dsk) for a complete modular example.

### Request errors

Pass `nox::json_error_handler[AppError]()` to `on_error` for JSON responses. Specify the merged error set so Dusky can infer the app type. For custom logging or response headers, call `nox::json_error(err)` inside your own mapper.

`nox::json_error(err)` sets the HTTP status from `err.status()` and writes `{"message":"..."}` using `err.message()`. These two public methods satisfy the optional `nox::HttpError` trait. Every member of a merged set passed to this helper must provide both methods. Write client-facing messages and keep diagnostics in the application.

| Error variant | Payload | Status |
| --- | --- | --- |
| `ParamError.missing_param`, `ParamError.invalid_int` | Parameter name | 400 |
| `BodyError.invalid_json` | `json::JsonError` | 400 |
| `BodyError.read_failed`, `FormError.read_failed` | `http::HttpError` | 413 for `BodyTooLarge`, otherwise 400 |
| `FormError.missing_boundary`, `FormError.invalid_multipart` | None | 400 |

The error sets are available through `nox` and their original `context` or `form` modules. When constructing a variant with a payload, supply its value, for example `nox::ParamError.invalid_int("id")`. In a `when` arm, use `nox::BodyError.invalid_json: cause then` to access `cause.diagnostic()`, which may contain a field path and source location. Matching just the variant still works.

Handlers can declare only the errors they produce. For example, the tasks example uses `(context::ParamError | types::TaskError)!http::Response` for a lookup. The app combines those errors with authentication and body errors. A custom `on_error` can match any error set directly without implementing the trait. Without a mapper, a handler error returns 500.

## Routing Rules

- **Precedence**: `static` > `:param` > `*wildcard`.
- **Trailing slashes**: strict (`/users` and `/users/` are distinct routes).
- **Method handling**:
  - Matched path with an unmatched method returns `405 Method Not Allowed` with an `Allow` header (customizable via `on_method_not_allowed`).
  - `HEAD` requests automatically fall back to matching `GET` routes with the response body stripped unless an explicit `HEAD` route is registered (disable with `auto_head = false`).
- **Fail-fast registration**: Duplicate `(method, path)`, conflicting parameter names at the same segment, or invalid wildcard positions fail immediately via `assert`.

## Context & Request Parsing

- **Params**: `ctx.param("id") -> ?string`, `ctx.param_int("id") -> ParamError!int`
- **Query (lazy)**: `ctx.query("q") -> ?string`, `ctx.query_all("tag") -> []string`, `ctx.query_int("page") -> ParamError!?int`
- **JSON**: `ctx.json_body[MyInput]() -> BodyError!MyInput`, `nox::json(value, status = 200) -> http::Response`
- **Forms**: `ctx.form() -> BodyError!map[string, []string]`, `ctx.form_value("name") -> BodyError!?string`
- **Multipart**: `ctx.multipart() -> FormError!form::MultipartForm` (`mp.field("title")`, `mp.file("avatar")`)
- **Cookies (lazy)**: `ctx.cookie("session") -> ?string`, `ctx.signed_cookie("session", secret) -> ?string`, `ctx.cookies() -> map[string, string]`
- **Metadata**: `ctx.set("key", "value")` and `ctx.get("key") -> ?string`

## Built-in Middlewares & Static Files

```nim
import "@/src/middleware"
import "@/src/nox"

let mut app = nox::App.init(void)
app.intercept(middleware::request_id())
app.intercept(middleware::logger())
app.intercept(middleware::cors(options = middleware::CorsOptions.defaults()))
app.static("/assets", "./public")
```

- `middleware::request_id(header = "X-Request-Id", context_key = "request_id", generator = null)`
- `middleware::logger(sink = null, request_id_key = "request_id")`
- `middleware::cors(options = middleware::CorsOptions.defaults())`
- `app.static(prefix, dir, index = "index.html")` — resolves files safely under `dir` via `fs::resolve_under`, serves with `http::file` and `http::content_type_of`, and blocks path traversal and directory listings.

## Cookies & Server-Sent Events

```nim
import "std/http"
import "std/io"
import "@/src/cookie"
import "@/src/sse"

let mut res = http::text("signed in")
let token = cookie::sign("user:42", secret)
cookie::set(res, cookie::Cookie.init("session", token, max_age = 3600, secure = true))
cookie::delete(res, "old_session")

let stream_res = sse::stream(func(mut w: sse::Writer) -> io::IoError!void
    try w.comment("connected")
    try w.send("hello", event = "greet", id = "1")
end)
```

## Running Tests

```bash
dusky run run_tests.dsk
dusky run --watch run_tests.dsk
```

## License

MIT — see [LICENSE.md](LICENSE.md).

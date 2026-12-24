# Components — rele

Major components and their responsibilities. All live under the `rele/`
package unless noted.

## Core Components

### `subscription.py` — declaration and message dispatch
- **`Subscription`**: wraps a callback function plus topic, prefix, suffix,
  local `filter_by` callables, backend (Pub/Sub-side) filter string, and
  optional per-subscription `RetryPolicy`. Name is computed as
  `prefix-topic-suffix` (empty parts dropped). `__call__` coerces
  `published_at` to float, applies local filters, then invokes the function.
  Can also be subclassed declaratively.
- **`@sub` decorator**: validates the callback signature (exactly one
  positional arg plus `**kwargs`), warns if the function lives outside a
  `subs` module (such modules are not autodiscovered), and returns a
  `Subscription`.
- **`Callback`**: the callable handed to the Google subscriber client.
  Runs `pre_process_message`, JSON-decodes the message, invokes the
  subscription with message attributes as kwargs, acks on success, and fires
  success/failure hooks. On failure it neither acks nor nacks.

### `client.py` — Google Cloud wrappers
- **`Subscriber`**: creates or updates Pub/Sub subscriptions
  (`update_or_create_subscription`, idempotent), auto-creates missing topics,
  applies message storage policy, ack deadline, filters, and translates rele
  `RetryPolicy` into Google protobuf types. Honors the Pub/Sub emulator via
  the `PUBSUB_EMULATOR_HOST` environment variable (no credentials then).
- **`Publisher`**: JSON-encodes payloads with the configured encoder, adds a
  `published_at` attribute, publishes non-blocking by default, and fires
  publish middleware hooks. Must stay a singleton per process.

### `worker.py` — consumption lifecycle
- **`Worker`**: bootstraps consumption per subscription with a
  `ThreadScheduler` (`THREADS_PER_SUBSCRIPTION` threads), stores
  `StreamingPullFuture`s, restarts done/cancelled futures in `_wait_forever`,
  and periodically checks internet connectivity against the configured
  `api_endpoint` (or `www.google.com`). `stop()` cancels futures, closes the
  subscriber, and exits the process.
- **`create_and_run(subs, config)`**: builds a `Worker` from a `Config` and
  wires stop signals (SIGINT, SIGTERM, SIGTSTP — SIGBREAK on Windows).
- **`NotConnectionError`**: raised when connectivity checks fail.

### `config.py` — settings and subscription loading
- **`Config`**: parses the `RELE` settings dict into typed attributes
  (project id, credentials, storage region, middleware list, ack deadline,
  publisher options, threads, filters, retry policy, client options).
  Lazily resolves credentials (service-account file or Application Default
  Credentials) and project id.
- **`setup(setting, **kwargs)`**: builds a `Config`, initializes the global
  publisher, and registers middleware.
- **`load_subscriptions_from_paths`**: imports subs modules, instantiates
  `Subscription` attributes/classes, applies global `SUB_PREFIX` and
  `FILTER_SUBS_BY`, and rejects duplicate subscription names.

### `middleware.py` — hook system
- Global `_middlewares` registry; `register_middleware(config)` imports the
  dotted paths from settings and calls each middleware's `setup()`.
- `run_middleware_hook(hook_name, *args)` dispatches to every registered
  middleware.
- **`BaseMiddleware`**: no-op implementations of all hooks; its metaclass
  `WarnDeprecatedHooks` emits `DeprecationWarning` for deprecated hooks
  (`post_publish` → `post_publish_success`).

### `publishing.py` — publish shortcut
- Module-level `_publisher` singleton; `init_global_publisher(config)`
  creates it once. `publish()` lazy-initializes via settings discovery if
  `setup()` was never called, raising `ValueError` when no settings module or
  no `RELE` dict is found.

### `retry_policy.py` — validation
- **`RetryPolicy`** dataclass: validates `minimum_backoff > 0`,
  `maximum_backoff > 0`, and `minimum_backoff <= maximum_backoff`.

## Discovery Components

### `discover.py` (CLI / standalone flow)
Walks the current directory with `pkgutil.walk_packages`, finds a `settings`
module and any package containing a `subs` submodule.

### `management/discover.py` (Django flow)
Walks each Django app's filesystem path looking for `subs.py` / `subs/`
modules.

## Entry Points

### `__main__.py` — `rele-cli`
`rele-cli run [--settings path] [--third-party-subscriptions pkg.subs ...]`:
autodiscovers settings and subs modules, loads subscriptions, and runs a
worker. Third-party subscription modules are validated by importability.

### `apps.py` — Django integration
`ReleConfig.ready()` calls `rele.config.setup(settings.RELE)`.

### `management/commands/` — Django commands
- **`runrele`**: loads subs from installed apps and runs a worker; warns when
  `CONN_MAX_AGE` is not 0 (connection-pool exhaustion risk).
- **`showsubscriptions`**: tabulates topic / subscription name / callback for
  all discovered subscriptions.

## Built-in Middleware (`rele/contrib/`)

| Middleware | Purpose |
|---|---|
| `LoggingMiddleware` (default) | Prometheus-oriented structured logging of publish/process events with metrics extras |
| `VerboseLoggingMiddleware` | Extends logging middleware to include full message payloads |
| `DjangoDBMiddleware` | Closes old DB connections around message processing and all connections on worker stop (Django optional import) |
| `FlaskMiddleware` | Pushes/pops a Flask app context around message processing; requires `flask_app` kwarg at setup |
| `UnrecoverableMiddleWare` | Acks messages whose processing raised `UnrecoverableException` (no redelivery) |

## Test Suite (`tests/`)

- `conftest.py` — shared fixtures (`config`, `mock_worker`, ...).
- `settings.py` + `dummy-pub-sub-credentials.json` — fake but well-formed
  GCP credentials for tests.
- `sample_app*/`, `more_subs/`, `sample_pypi_package/` — fixture
  apps/packages exercising subs discovery (including an installable package
  wired via `[tool.uv.sources]`).
- Unit tests per module (`test_worker.py`, `test_subscription.py`, ...) plus
  `commands/`, `contrib/`, `management/` test packages.

See `docs/ai/testing.md` for fixtures and known traps (global publisher
singleton reset, the `mock_consume` non-routable endpoint trick).

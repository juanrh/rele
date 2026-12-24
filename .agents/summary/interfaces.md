# Interfaces — rele

APIs, interfaces, and integration points exposed by rele.

## Public Python API (re-exported from `rele/__init__.py`)

```python
from rele import Publisher, Subscriber, setup, publish, Callback, Subscription, sub, Worker
```

Everything importable from `rele/` is public API surface; changes are
breaking for downstream users.

### Publishing

| Interface | Signature | Notes |
|---|---|---|
| `rele.publish` | `publish(topic: str, data: Any, **kwargs) -> None` | Shortcut; lazy-inits the global `Publisher` from discovered settings if `setup()` was not called. Extra kwargs become message attributes. |
| `Publisher.publish` | `publish(topic, data, blocking=None, timeout=None, raise_exception=True, **attrs) -> Future` | Non-blocking by default; adds `published_at` attribute; fires `pre_publish` / `post_publish_success` / `post_publish_failure` hooks. |
| `config.setup` | `setup(setting: dict \| None = None, **kwargs) -> Config` | Parses the `RELE` dict, initializes the global publisher, registers middleware. |

### Subscribing

| Interface | Signature | Notes |
|---|---|---|
| `@sub` | `sub(topic, prefix=None, suffix=None, filter_by=None, backend_filter_by=None, retry_policy=None)` | Decorator; callback must take exactly one positional arg and `**kwargs`. |
| `Subscription` | `Subscription(func, topic, prefix="", suffix="", filter_by=None, backend_filter_by=None, retry_policy=None)` | Also subclassable; `name` = `prefix-topic-suffix`. |
| `Callback` | `Callback(subscription, suffix=None)` | Callable passed to the Google subscriber client; handles decode/ack/hooks. |
| `Worker` | `Worker(subscriptions, client_options, gc_project_id=None, credentials=None, gc_storage_region=None, default_ack_deadline=None, threads_per_subscription=None, default_retry_policy=None)` | `setup()`, `start()`, `run_forever(sleep_interval=1)`, `stop()`. |
| `RetryPolicy` | `RetryPolicy(minimum_backoff: int, maximum_backoff: int)` | Validated: both > 0, min <= max. |

### Middleware interface

Subclass `rele.middleware.BaseMiddleware` and override any subset of hooks
(all default to no-ops). Registered via the `MIDDLEWARE` setting as dotted
paths; `setup(config, **kwargs)` is called at registration.

| Hook | When |
|---|---|
| `pre_publish(topic, data, attrs)` | Before publishing |
| `post_publish_success(topic, data, attrs)` | After successful publish |
| `post_publish_failure(topic, exception, message)` | After publish failure (currently only on `TimeoutError`) |
| `post_publish(topic)` | Deprecated alias of `post_publish_success` |
| `pre_process_message(subscription, message)` | When the worker receives a message |
| `post_process_message()` | After each message processing (always) |
| `post_process_message_success(subscription, start_time, message)` | After successful processing |
| `post_process_message_failure(subscription, exception, start_time, message)` | After failed processing |
| `pre_worker_start()` / `post_worker_start()` | Around worker startup |
| `pre_worker_stop(subscriptions)` / `post_worker_stop()` | Around worker shutdown |

## Settings interface (`RELE` dict)

Parsed by `rele.config.Config`. Documented in `docs/settings.rst`.

| Key | Default | Meaning |
|---|---|---|
| `GC_PROJECT_ID` | inferred from credentials | GCP project id |
| `GC_CREDENTIALS_PATH` | ADC | Path to service-account JSON |
| `GC_STORAGE_REGION` | 4 europe-west/southwest regions | Message storage policy regions (list; a plain string is deprecated) |
| `APP_NAME` | `None` | Application name used in logging metrics |
| `SUB_PREFIX` | `None` | Global prefix for subscription names |
| `MIDDLEWARE` | `["rele.contrib.LoggingMiddleware"]` | Dotted paths, FIFO execution order |
| `ACK_DEADLINE` | 60 (or `DEFAULT_ACK_DEADLINE` env) | Ack deadline seconds |
| `PUBLISHER_BLOCKING` | `False` | Default blocking behavior |
| `PUBLISHER_TIMEOUT` | `3.0` | Blocking publish timeout |
| `ENCODER_PATH` | `"json.JSONEncoder"` | Dotted path to a `json.JSONEncoder` subclass |
| `THREADS_PER_SUBSCRIPTION` | `2` | Worker thread pool size per subscription |
| `FILTER_SUBS_BY` | `None` | Global callable(s) filtering messages by attributes |
| `DEFAULT_RETRY_POLICY` | `None` | `RetryPolicy` applied to subscriptions without their own |
| `CLIENT_OPTIONS` | `None` | e.g. `{"api_endpoint": ...}` for custom/interconnect endpoints |

## Command-Line Interfaces

### `rele-cli` (standalone)
```
rele-cli run [--settings project.settings] [--third-party-subscriptions pkg.subs ...]
```
Autodiscovers `settings` and `subs` modules from the current directory.

### Django management commands
```
python manage.py runrele              # run a worker for discovered subs
python manage.py showsubscriptions   # tabulate discovered subscriptions
```
Requires `rele` in `INSTALLED_APPS` and a `RELE` dict in settings.

## Integration Points

- **Google Cloud Pub/Sub** via `google-cloud-pubsub` (`PublisherClient`,
  `SubscriberClient`, streaming pull with `ThreadScheduler`).
- **Pub/Sub emulator**: setting the `PUBSUB_EMULATOR_HOST` environment
  variable makes clients ignore credentials.
- **Django**: `ReleConfig` AppConfig, management commands, `DjangoDBMiddleware`.
- **Flask**: `FlaskMiddleware` (requires passing `flask_app` to `setup()`).
- **Observability**: `LoggingMiddleware` emits Prometheus-oriented structured
  logs via the `extra={"metrics": ...}` convention.

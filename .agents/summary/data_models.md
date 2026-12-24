# Data Models — rele

Core data structures and models.

## `Subscription` (`rele/subscription.py`)

Central model: a declared subscription to a Pub/Sub topic.

```mermaid
classDiagram
class Subscription {
    +Callable _func
    +str topic
    +str _prefix
    +str _suffix
    +Iterable~FilterBy~ _filters
    +str backend_filter_by
    +RetryPolicy retry_policy
    +name : str (property)
    +prefix : str (property)
    +filter_by : Iterable (property)
    +set_prefix(prefix)
    +set_filters(filter_by)
    +__call__(data, **kwargs)
}
class Callback {
    +Subscription _subscription
    +__call__(message)
}
class RetryPolicy {
    +int minimum_backoff
    +int maximum_backoff
}
Subscription --> RetryPolicy : optional per-sub policy
Callback --> Subscription : wraps
```

- **Name derivation:** `name` joins non-empty `[prefix, topic, suffix]` with
  `-`. Global `SUB_PREFIX` is applied at discovery time only when the sub has
  no prefix of its own.
- **Filters:** `filter_by` accepts a single callable or an iterable of
  callables; both are normalized to an iterable by `_init_filters`. Filters
  receive message attributes as kwargs; if any returns falsy, the wrapped
  function is not called — but `Callback` still acks the message and fires
  the success hooks (an early return is indistinguishable from success).
  `backend_filter_by` is a Pub/Sub-side filter string applied at subscription
  creation.
- **`__call__`:** coerces `published_at` kwarg to `float`, applies local
  filters, then delegates to the wrapped function.

## `RetryPolicy` (`rele/retry_policy.py`)

Dataclass with custom validated `__init__`:

| Field | Constraint |
|---|---|
| `minimum_backoff` (seconds) | > 0 |
| `maximum_backoff` (seconds) | > 0 and >= `minimum_backoff` (equal is legal) |

Translated to Google's `RetryPolicy` protobuf (with `Duration` backoffs) by
`client.Subscriber._build_gcloud_retry_policy`.

## `Config` (`rele/config.py`)

Parsed from the `RELE` settings dict (see interfaces.md for the full key
table). Holds: project id, credentials path, storage region, app name, sub
prefix, middleware paths, ack deadline, publisher blocking/timeout/encoder,
threads per subscription, global filters, default retry policy, client
options. Credentials and project id are resolved lazily via properties
(service-account file, or Application Default Credentials).

## Message Model

```mermaid
classDiagram
class PubSubMessage {
    +bytes data
    +dict attributes
    +ack()
    +ordering_key
}
class Payload {
    <<JSON encoded with configured encoder>>
}
class Attributes {
    <<published_at: epoch float as string>>
    <<user kwargs from publish()>>
}
PubSubMessage --> Payload : data
PubSubMessage --> Attributes : attributes
```

- **Payload:** `json.dumps(data, cls=config.encoder).encode("utf-8")`.
  Non-JSON-decodable messages are acked immediately (poison-message guard) and
  reported via `post_process_message_failure`.
- **Attributes:** every publish adds `published_at` (epoch float, stringified);
  extra `**kwargs` from `publish()` become additional attributes. On consume,
  attributes are passed to the subscription callback as `**kwargs`.

## Middleware Hook Signatures

Defined on `BaseMiddleware` (`rele/middleware.py`); see interfaces.md for the
hook table. Hook arguments carry: topic, data, attrs, subscription, message,
exception, and `start_time` (epoch float) for duration metrics.

## Settings Dict Shape

```python
RELE = {
    "GC_PROJECT_ID": str | None,
    "GC_CREDENTIALS_PATH": str | None,
    "GC_STORAGE_REGION": list[str] | None,
    "APP_NAME": str | None,
    "SUB_PREFIX": str | None,
    "MIDDLEWARE": list[str],               # dotted paths
    "ACK_DEADLINE": int,
    "PUBLISHER_BLOCKING": bool,
    "PUBLISHER_TIMEOUT": float,
    "ENCODER_PATH": str,                   # dotted path
    "THREADS_PER_SUBSCRIPTION": int,
    "FILTER_SUBS_BY": callable | iterable[callable] | None,
    "DEFAULT_RETRY_POLICY": RetryPolicy | None,
    "CLIENT_OPTIONS": dict | None,         # e.g. {"api_endpoint": ...}
}
```

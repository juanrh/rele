# Contract: Middleware hooks (public API)

rele's middleware hook system is public API (`rele/middleware.py`). This
feature adds exactly one hook; all existing hooks are unchanged. New hooks are
no-ops on `BaseMiddleware`, so existing middlewares keep working untouched.

## New hook (this feature)

```python
def post_publish_sent(
    self, topic: str, data: Any, attrs: dict[str, Any], future: Any
) -> None:
    """Called when the publish future completes (blocking or non-blocking).

    Fired from the future's done callback, which runs on the publisher's
    background thread — implementations MUST be thread-safe.
    :param topic: Pub/Sub topic name
    :param data: the published payload (pre-encoding)
    :param attrs: the same dict object passed to pre_publish
    :param future: the completed publish future; future.exception()
        is None on success
    """
```

- Fired exactly once per `Publisher.publish` call, after
  `self._client.publish(...)` returns a future, via
  `future.add_done_callback(...)`
- Exceptions raised by middleware inside the done callback MUST NOT affect
  the publish result (defensive wrapping in the middleware, per FR-009)

## Hooks used by the tracing middleware (existing, unchanged)

| Hook | Signature | Use in this feature |
|------|-----------|--------------------|
| `pre_publish` | `(topic, data, attrs)` | Start publish span; `propagate.inject(attrs)` |
| `pre_process_message` | `(subscription, message)` | Extract context, start consume span, detect filtered |
| `post_process_message_success` | `(subscription, start_time, message)` | End consume span, OK status |
| `post_process_message_failure` | `(subscription, exception, start_time, message)` | End consume span, ERROR status |

## New public module

`rele.contrib.otel_middleware.OpenTelemetryMiddleware(BaseMiddleware)` —
opt-in via the existing `RELE["MIDDLEWARE"]` setting:

```python
RELE = {
    "MIDDLEWARE": [
        "rele.contrib.LoggingMiddleware",
        "rele.contrib.otel_middleware.OpenTelemetryMiddleware",
    ],
}
```

Requires the `otel` extra (`pip install rele[otel]`) and a tracer provider
configured by the application; without a provider it is a no-op.

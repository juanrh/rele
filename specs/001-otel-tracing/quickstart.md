# Quickstart: Validating OpenTelemetry Tracing

Phase 1 output. Runnable validation scenarios proving the feature works
end-to-end. See [contracts/middleware-hooks.md](contracts/middleware-hooks.md)
for hook signatures and [data-model.md](data-model.md) for span semantics.

## Prerequisites

- Python 3.10–3.14, [uv](https://docs.astral.sh/uv/) installed
- Docker (for the manual Jaeger scenario only)
- `make install` (syncs all dependency groups, including the test group with
  `opentelemetry-sdk`)

## Scenario 1: Automated gates (CI-equivalent)

```console
$ make test        # includes tests/contrib/test_otel_middleware.py
$ make lint
$ make typecheck
```

**Expected**: all pass. The new tests assert, via the in-memory span
exporter: one consume span per message with correct name/status/parentage
(success, callback exception, malformed JSON, filtered); publish span ends
only on future completion in non-blocking mode; `traceparent` injected into
outgoing attributes; no spans and no errors when no provider is configured;
`post_publish_sent` fires exactly once per publish.

## Scenario 2: No-op when not opted in

```console
$ make test
```

**Expected**: the pre-existing suite passes unmodified — proof that the new
hook is a no-op for existing middlewares and that non-opted-in behavior is
unchanged (SC-004, SC-005).

## Scenario 3: Manual end-to-end with Jaeger (FR-011, SC-006)

1. Start the local backend: `docker compose up -d` (Jaeger UI on
   http://localhost:16686, OTLP ingestion on port 4318).
2. In a scratch app using rele, install `rele[otel]`, add
   `rele.contrib.otel_middleware.OpenTelemetryMiddleware` to
   `RELE["MIDDLEWARE"]`, and configure an OTLP exporter pointing at
   `localhost:4318`.
3. Run a worker against the Pub/Sub emulator and publish a message from
   inside an active trace.

**Expected**: in the Jaeger UI, a single trace containing the publish span
("`<topic>` publish") as ancestor of the consume span
("`<subscription>` process"); a failing subscriber shows the consume span in
error state while the message is still redelivered per existing ack-deadline
behavior. Stop with `docker compose down`.

## Scenario 4: Contributor onboarding time (SC-006)

A contributor following only `CONTRIBUTING.md` goes from fresh clone to
viewing a trace in the Jaeger UI in under 5 minutes.

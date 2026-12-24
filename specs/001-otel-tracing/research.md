# Research: OpenTelemetry Tracing for rele

Phase 0 output. All unknowns from Technical Context resolved below.

## Decision 1: Runtime depends on `opentelemetry-api` only, never the SDK

- **Decision**: the `otel` extra installs `opentelemetry-api`; the SDK
  (`opentelemetry-sdk`) is added only to the `test` dependency group.
- **Rationale**: without a configured `TracerProvider`, the API's
  `trace.get_tracer()` returns a no-op tracer — FR-008 (no-op when no provider
  is configured) comes free from the library itself, with zero wrapper code.
  The application owns provider/exporter configuration, which is the standard
  OTel deployment model.
- **Alternatives considered**: hard-depend on the SDK (rejected: bloat for a
  library, and configuring a global provider from a library is an anti-pattern);
  hand-rolled no-op wrapper (rejected: reinvents what the OTel API already does).

## Decision 2: Consume-side span lifetime via `ContextVar`

- **Decision**: `pre_process_message` starts the span and stores it in a
  module-level `ContextVar` (with token); `post_process_message_success` /
  `post_process_message_failure` set status, end the span, and reset the token.
- **Rationale**: all consume hooks fire synchronously on the same thread inside
  one `Callback.__call__` invocation, so a `ContextVar` pairs each span with
  its own outcome even under the worker's thread pool (no cross-talk between
  concurrent messages). Every path through `Callback.__call__` fires exactly
  one of success/failure, so the span always ends.
- **Alternatives considered**: `setattr` on the Pub/Sub message object
  (rejected: relies on the Google wrapper class not using `__slots__`, fragile
  against library upgrades); dict keyed by `id(message)` (rejected: manual
  cleanup, leak risk on unexpected paths).

## Decision 3: Publish-side span store keyed by `id(attrs)`

- **Decision**: `pre_publish` starts the span and stores it in a
  lock-guarded dict keyed by `id(attrs)`; the new `post_publish_sent` hook
  (fired from the future's done callback, on the publisher's background
  thread) looks up, pops, and ends the span. The core call site passes the
  same `attrs` dict object to both hooks, and the done-callback closure keeps
  it alive, so the id is stable.
- **Rationale**: `ContextVar` cannot cross the thread boundary to the done
  callback; the span object cannot be stashed inside `attrs` itself because
  its keys are serialized as Pub/Sub message attributes. A small lock-guarded
  dict inside the middleware is the smallest correct mechanism.
- **Alternatives considered**: passing the span through core (rejected: core
  must stay OTel-agnostic); only supporting blocking publish (rejected:
  non-blocking is the default, `DEFAULT_BLOCKING = False`).
- **Shortcut**: this keying is invisible to callers but indirect — the
  implementation MUST carry a `shortcut: span store keyed by id(attrs),
  upgrade to explicit context passing if the hook signature ever carries a
  per-publish handle` comment per constitution principle IV.

## Decision 4: Propagation via the OTel API's built-in W3C propagator

- **Decision**: `pre_publish` calls `propagate.inject(attrs)` (writes the
  `traceparent` key into the outgoing attributes dict); `pre_process_message`
  calls `propagate.extract(dict(message.attributes))` and starts the consume
  span with the extracted context as parent. Malformed/absent context simply
  yields a new root span (the propagator never raises).
- **Rationale**: W3C Trace Context is the OTel default global propagator and
  the industry standard; using the API's own inject/extract avoids
  hand-parsing header formats. Pub/Sub attributes are string key-value, which
  is exactly what the propagator expects.
- **Alternatives considered**: custom header format (rejected: non-standard,
  no interop); baggage (rejected: out of scope per spec).

## Decision 5: Filtered messages detected by re-evaluating public filters

- **Decision**: in `pre_process_message`, evaluate `subscription.filter_by`
  (public property) against `dict(message.attributes)` using the same call
  convention as `Subscription._any_filter_returns_false` (filters called with
  the attributes dict positionally); if any filter returns false, tag the span
  with a `filtered` attribute. The success hook then records outcome
  "filtered" instead of "processed" (the message was acked without the
  callback running).
- **Rationale**: filtered messages return early inside `Subscription.__call__`
  and flow through `post_process_message_success`, so hooks alone cannot
  distinguish them; FR-003 requires a distinct outcome. Only public API is
  used (no reach-in to `_any_filter_returns_false`).
- **Alternatives considered**: new core hook for filtered messages (rejected:
  expands the core diff beyond the one sanctioned hook); skipping the
  distinction (rejected: violates FR-003).
- **Shortcut**: filter re-evaluation duplicates `Subscription` logic —
  implementation MUST carry a `shortcut: filter outcomes re-evaluated in
  middleware, upgrade if Subscription ever exposes a filtered-hook` comment.

## Decision 6: New hook `post_publish_sent(topic, data, attrs, future)`

- **Decision**: add a no-op `post_publish_sent` to `BaseMiddleware`; in
  `Publisher.publish`, immediately after `self._client.publish(...)`, register
  `future.add_done_callback(...)` that fires
  `run_middleware_hook("post_publish_sent", topic, data, attrs, future)`.
  Fires in both blocking and non-blocking modes, exactly once per publish.
- **Rationale**: the done callback is the only signal that works for the
  default non-blocking mode; additive no-op hook means zero behavior change
  for existing middlewares (constitution V). Span status derives from
  `future.exception()`.
- **Alternatives considered**: reusing `post_publish_success` (rejected: never
  fires in non-blocking mode — the original blocker); firing the hook
  synchronously after `future.result()` in blocking mode only (rejected:
  two code paths, still broken for non-blocking).

## Decision 7: Span naming follows OTel messaging semantic conventions

- **Decision**: consume span name `"<subscription-name> process"`, publish
  span name `"<topic> publish"`; attributes per the OTel messaging semconv
  (`messaging.system` = Google Pub/Sub value, `messaging.operation.name`,
  `messaging.destination.name`, plus `messaging.message.id` when available).
  Exact attribute keys pinned during implementation against the installed
  `opentelemetry-semantic-conventions` version.
- **Rationale**: standard names make rele spans interoperate with existing
  dashboards and with the google-cloud-pubsub client's own spans.
- **Alternatives considered**: custom rele-specific names (rejected: invisible
  in standard OTel tooling).

## Decision 8: Test strategy — hook-level unit tests, in-memory exporter

- **Decision**: `tests/contrib/test_otel_middleware.py` drives the middleware
  hooks directly with mocked messages (pattern from
  `tests/contrib/test_logging_middleware.py`), asserting exported spans via
  `opentelemetry.sdk.trace.export.in_memory_span_exporter.InMemorySpanExporter`.
  `tests/test_publisher.py` gains one test that `post_publish_sent` fires when
  the publish future completes (mocked future). No emulator, no network, no
  Jaeger in CI.
- **Rationale**: matches the project's existing test conventions (constitution
  II: no network, mocks/fakes); the compose/Jaeger path is validated manually
  via quickstart.md.
- **Alternatives considered**: emulator-based end-to-end tests in CI
  (rejected: flaky, network-adjacent, against constitution II).

## Decision 9: Jaeger via repo-root `compose.yaml`

- **Decision**: `compose.yaml` at the repo root running
  `jaegertracing/all-in-one` (pinned recent tag, OTLP ingestion enabled on
  4317/4318, UI on 16686); documented in `CONTRIBUTING.md` under development
  setup. Manual development aid only.
- **Rationale**: matches the repo's existing root-level Docker precedent
  (`Dockerfile`, `make docker-*`); FR-011/SC-006.
- **Alternatives considered**: Makefile target wrapping compose (deferred:
  only if wanted later — YAGNI); docs/guides placement (rejected: that's
  user-facing, this is contributor-facing).

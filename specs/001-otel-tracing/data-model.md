# Data Model: OpenTelemetry Tracing for rele

Phase 1 output. Entities involved in the feature; no persistence — all state
is in-memory and per-process.

## Message trace context

W3C Trace Context carried in Pub/Sub message attributes.

- **Field**: `traceparent` (string attribute key) — `version-trace_id-parent_id-flags`
- **Produced**: at publish time, by `propagate.inject(attrs)` in
  `pre_publish`, when tracing is enabled and an active span exists
- **Consumed**: at consume time, by `propagate.extract(message.attributes)`
  in `pre_process_message`
- **Rules**:
  - Absent or malformed `traceparent` MUST NOT raise; the consume span starts
    a new root trace
  - Visible to subscriber callbacks among their `**kwargs` when the middleware
    is enabled (documented opt-in behavior)
  - Injected only when the middleware is registered; otherwise attributes are
    untouched

## Span

One timed operation exported to the application's tracing backend.

- **Kinds**:
  - *Consume span*: one per message entering `Callback.__call__`; covers
    decode + callback execution
  - *Publish span*: one per `Publisher.publish` call; ends when the send
    future completes
- **Fields**:
  - `name`: `"<subscription-name> process"` / `"<topic> publish"`
  - `attributes`: messaging semconv keys — `messaging.system`,
    `messaging.operation.name`, `messaging.destination.name`,
    `messaging.message.id` (consume, when available), `filtered` (consume,
    when skipped by local filters)
  - `status`: OK (acked / send succeeded), ERROR (callback exception, decode
    failure, send failure); filtered messages keep OK status with the
    `filtered` attribute
  - `parent`: extracted trace context (consume) or active context at publish
    time (publish); otherwise a new root
- **Lifecycle state transitions**:
  - Consume: started (`pre_process_message`) → ended with status
    (`post_process_message_success` / `post_process_message_failure`); exactly
    one end per start
  - Publish: started (`pre_publish`) → ended (`post_publish_sent`, from the
    future's done callback); exactly one end per start, in both blocking and
    non-blocking modes

## Middleware internal state (not public)

- `ContextVar` holding the current consume span + token (per-thread, set and
  reset within one `Callback.__call__`)
- Lock-guarded dict mapping `id(attrs)` → publish span, popped on
  `post_publish_sent` (see research.md decision 3 and its `shortcut:` comment
  requirement)

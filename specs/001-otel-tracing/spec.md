# Feature Specification: OpenTelemetry Tracing for rele

**Feature Branch**: `001-otel-tracing`

**Created**: 2026-12-24

**Status**: Draft

**Input**: User description: "add tracing instrumentation to this codebase, following your recommendation 'A plus one small core addition'" — i.e., tracing delivered as an opt-in contrib middleware (idiomatic extension point), plus exactly one small additive core hook so publish spans can close when the send future completes.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - See traces for consumed messages (Priority: P1)

A developer running a rele worker wants to see, in their tracing backend, one span per message the worker processes — covering message decode and callback execution — with the outcome (success, failure, filtered) visible on the span. If the incoming message carries W3C trace context, the consume span continues that trace instead of starting a new one.

**Why this priority**: The consume side is where rele's users feel pain (debugging slow or failing subscribers), and it works entirely within the existing middleware hook system — no core changes needed.

**Independent Test**: Enable the tracing middleware in a worker, process messages (success, callback exception, malformed payload, filter-skipped), and assert the exported spans: one per message, correct names/attributes, correct status, parentage taken from incoming trace context when present.

**Acceptance Scenarios**:

1. **Given** the tracing middleware is enabled and a tracer provider is configured, **When** a message is processed successfully, **Then** exactly one span is exported, marked successful, naming the subscription, and parented to the incoming trace context if the message carried any.
2. **Given** the tracing middleware is enabled, **When** the subscriber callback raises, **Then** the span is exported marked as error, and the message is still neither acked nor nacked (existing redelivery behavior unchanged).
3. **Given** the tracing middleware is enabled, **When** a message is skipped by a local `filter_by` filter (and acked early), **Then** the span is exported with a distinct outcome showing it was filtered, not processed.
4. **Given** the tracing middleware is enabled, **When** a message payload is not valid JSON, **Then** the span is exported marked as error and the message is acked as before.

---

### User Story 2 - Connect publish and consume into one end-to-end trace (Priority: P2)

A developer publishing with rele wants their publish to carry the current trace context into the message attributes, and wants a publish span that measures the actual send — including in the default non-blocking mode, where the send completes after `publish()` returns. A consumer with tracing enabled then continues the same trace, giving an end-to-end view across services.

**Why this priority**: Propagation is what makes tracing valuable across service boundaries, but it depends on Story 1's consume side and on one small core addition (a hook fired when the publish future completes), so it ships as the second slice.

**Independent Test**: With the middleware enabled, publish a message (blocking and non-blocking) while inside an active trace; assert the outgoing message attributes carry the trace context, and that exactly one publish span is exported only after the send future completes, with status reflecting the future's result or exception.

**Acceptance Scenarios**:

1. **Given** the tracing middleware is enabled and a publish happens inside an active trace, **When** the message is sent, **Then** the message attributes include the W3C trace context of the active trace.
2. **Given** the tracing middleware is enabled and publishing is non-blocking (the default), **When** `publish()` returns but the send future has not yet completed, **Then** no publish span has been exported yet; when the future completes, exactly one span is exported with status matching the future's outcome.
3. **Given** the tracing middleware is enabled and the send future fails, **When** the future completes with an exception, **Then** the publish span is exported marked as error.
4. **Given** a message published with tracing enabled is consumed by a worker with tracing enabled, **When** both spans are exported, **Then** they belong to the same trace (publish span is an ancestor of the consume span).

---

### User Story 3 - Zero impact when tracing is not enabled (Priority: P3)

A developer who does not opt in — or who opts in but has not configured a tracer provider — must see no behavior change: no spans, no errors, no new required dependencies, and the existing test suite passing unmodified.

**Why this priority**: rele is a library; silent behavior changes or new hard dependencies for non-opted-in users would be a breaking change. This story guards the blast radius of Stories 1–2.

**Independent Test**: Run the full existing test suite without the middleware enabled; run publish/consume flows with the middleware enabled but no tracer provider configured; assert identical behavior and no exported spans or errors in both cases.

**Acceptance Scenarios**:

1. **Given** the tracing middleware is not registered, **When** messages are published and consumed, **Then** behavior is byte-for-byte identical to the current release and no telemetry is emitted.
2. **Given** the tracing middleware is registered but no tracer provider is configured, **When** messages are published and consumed, **Then** no spans are exported, no errors are raised, and message flow is unchanged.
3. **Given** a project that does not install the tracing extra, **When** it installs and uses rele, **Then** everything works exactly as before (the tracing dependency is optional).

---

### Edge Cases

- Instrumentation code itself fails (bug in the middleware): publish and consume must proceed unaffected — tracing must never break message flow or change ack/nack behavior.
- Incoming message carries malformed or partial trace context: consume span starts a new trace rather than failing.
- Publish future is cancelled or times out: publish span closes with an error status.
- Messages processed concurrently on the worker's thread pool: each message's span is correctly paired with its own outcome (no cross-talk between concurrent spans).
- Pub/Sub emulator mode (`PUBSUB_EMULATOR_HOST`): tracing behaves the same as against real Pub/Sub.
- Subscribers receive message attributes as `**kwargs`: when tracing is enabled, the injected trace-context attribute is visible there (opt-in, documented).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Tracing MUST be delivered as an opt-in middleware enabled through the existing middleware configuration; no tracing occurs unless it is explicitly enabled.
- **FR-002**: Each processed message MUST produce exactly one span covering decode plus callback execution, annotated with messaging semantic attributes (messaging system, operation, destination/subscription name).
- **FR-003**: Span status MUST reflect the processing outcome: success on ack, error on callback exception or decode failure, and a distinct outcome for messages skipped by local filters.
- **FR-004**: When an incoming message carries valid W3C trace context in its attributes, the consume span MUST continue that trace; otherwise it MUST start a new trace. Malformed context MUST NOT cause errors.
- **FR-005**: When tracing is enabled, publishing MUST inject the current trace context into the outgoing message attributes.
- **FR-006**: A publish span MUST close when the send future completes — in both blocking and non-blocking modes — with status derived from the future's result or exception.
- **FR-007**: The core MUST gain exactly one new middleware hook, fired when the publish future completes; the hook MUST be a no-op for all existing middlewares (additive, non-breaking).
- **FR-008**: When no tracer provider is configured, all instrumentation MUST be a no-op: no spans, no errors, no measurable behavior change.
- **FR-009**: Instrumentation failures MUST NOT propagate into publish or consume paths; existing ack/nack and redelivery invariants MUST be preserved exactly.
- **FR-010**: The tracing dependency MUST be installable as an optional extra, mirroring the existing optional integrations; core installs MUST NOT require it.
- **FR-011**: Contributors MUST be able to launch a local tracing backend (Jaeger) with a single command from the repository root, so traces produced during development can be inspected in a local UI without external infrastructure. Instructions for this MUST live in the contributor guide's development setup section.

### Key Entities *(include if feature involves data)*

- **Message trace context**: W3C trace-context data carried in Pub/Sub message attributes, linking a publish to its subsequent consumes. Injected at publish time when tracing is enabled; read at consume time.
- **Span**: A single timed operation (one publish send, one message processing) with a name, messaging attributes, a status, and a parent link, exported to the application's configured tracing backend.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A developer enables tracing by adding a single entry to the existing middleware configuration — no other code or configuration changes required.
- **SC-002**: With tracing enabled and a tracer provider configured, 100% of processed messages and completed publishes yield exactly one span each, with correct outcome status.
- **SC-003**: A message published and consumed with tracing enabled produces spans belonging to a single end-to-end trace in 100% of cases where the message attributes survive transport intact.
- **SC-004**: With tracing disabled, or enabled without a configured provider, observable behavior (delivery, ack/nack timing, raised exceptions) is identical to the current release, verified by the existing test suite passing unmodified.
- **SC-005**: Projects that do not install the tracing extra can install and use rele with zero changes.
- **SC-006**: A contributor can go from a fresh clone to viewing a captured trace in a local UI in under 5 minutes, following only the contributor guide.

## Assumptions

- Delivered as a contrib middleware (the project's idiomatic extension point per its constitution) plus one additive core hook for publish-future completion; no other core changes.
- Propagation uses W3C Trace Context (`traceparent`) in message attributes — the standard default for tracing systems.
- When the middleware is enabled, the injected trace-context attribute is visible to subscriber callbacks among their `**kwargs`; this is acceptable because enabling the middleware is explicit opt-in.
- Span naming and attributes follow the OpenTelemetry messaging semantic conventions.
- The tracing API dependency becomes an optional extra, mirroring the existing `django`/`flask` extras pattern; without a configured provider it is a no-op.
- The local tracing backend is a repo-root Docker Compose definition launching Jaeger (UI on port 16686, OTLP ingestion on 4318), documented in `CONTRIBUTING.md` under development setup. It is a manual development aid only: automated tests use an in-memory exporter and MUST NOT depend on the container running.
- Out of scope for this feature: metrics, log correlation/bridges, baggage propagation, sampling configuration, and instrumenting the internals of user callbacks.

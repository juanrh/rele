---
description: "Task list for OpenTelemetry tracing feature (001-otel-tracing)"
---

# Tasks: OpenTelemetry Tracing for rele

**Input**: Design documents from `/specs/001-otel-tracing/` (plan.md, spec.md,
research.md, data-model.md, contracts/middleware-hooks.md, quickstart.md)

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

**Tests**: Included — the project constitution (Principle II) makes TDD
non-negotiable: write each test, watch it fail, then implement.

**Organization**: Tasks are grouped by user story (US1=P1 consume spans,
US2=P2 publish spans + propagation, US3=P3 zero-impact) so each story is
independently implementable and testable.

**Constitution reminders** (apply to every task): fully annotated code under
`rele/` (mypy strict); tests use mocks/fakes, no network; reset the publisher
singleton between tests; all gates (`make test`, `make lint`,
`make typecheck`) pass before pushing; PR title must be Conventional Commits.

## Format: `[ID] [P?] [Story] Description with file path`

- **[P]**: parallelizable (different files, no dependencies on incomplete tasks)
- **[USn]**: user story label (Setup/Foundational/Polish phases have none)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Dependency wiring and dev infrastructure.

- [ ] T001 Add `otel = ["opentelemetry-api"]` to `[project.optional-dependencies]`
  in pyproject.toml and `opentelemetry-sdk` to the `test` dependency group;
  run `uv sync` so uv.lock updates (research.md decision 1)
- [ ] T002 [P] Create compose.yaml at repo root: `jaegertracing/all-in-one`
  (pinned recent tag, OTLP enabled), UI port 16686, OTLP ports 4317/4318
  (research.md decision 9, FR-011)

**Checkpoint**: `uv sync` succeeds; `docker compose up -d` starts Jaeger.

---

## Phase 2: Foundational (The One Core Change)

**Purpose**: The single sanctioned core addition — new no-op hook
`post_publish_sent` — needed by US2. (US1 does not depend on this phase and
could be started in parallel after Phase 1.)

**TDD**: T003 first, watch it fail, then T004–T005.

- [ ] T003 Write failing test in tests/test_publisher.py: a registered
  recording middleware receives `post_publish_sent(topic, data, attrs, future)`
  exactly once when the publish future completes, in default non-blocking mode
  (mock the future; reset the publisher singleton per constitution II)
- [ ] T004 Add no-op `post_publish_sent(self, topic: str, data: Any,
  attrs: dict[str, Any], future: Any) -> None` hook to `BaseMiddleware` in
  rele/middleware.py, with docstring per contracts/middleware-hooks.md
- [ ] T005 In rele/client.py `Publisher.publish`, immediately after
  `self._client.publish(...)`, register `future.add_done_callback(...)` firing
  `run_middleware_hook("post_publish_sent", topic, data, attrs, future)`;
  verify T003 passes; run `make test && make lint && make typecheck`

**Checkpoint**: Hook exists, fires once per publish in both blocking and
non-blocking modes; existing middlewares untouched (no-op default).

---

## Phase 3: User Story 1 — Consume-side tracing (Priority: P1) 🎯 MVP

**Goal**: One span per processed message, with outcome status, messaging
semconv attributes, and trace-context continuation from incoming attributes.

**Independent Test**: tests/contrib/test_otel_middleware.py passes; spans
asserted via in-memory exporter (quickstart.md scenario 1).

### Tests for US1 (write FIRST, ensure they FAIL)

- [ ] T006 [P] [US1] Test in tests/contrib/test_otel_middleware.py: successful
  message yields exactly one consume span with name, attributes, and OK status
  per data-model.md `Span.name` / `Span.attributes` / `Span.status`
- [ ] T007 [P] [US1] Test: callback exception yields ERROR span per
  data-model.md `Span.status`, and the message is neither acked nor nacked
  (constitution VI invariant)
- [ ] T008 [P] [US1] Test: malformed JSON payload yields ERROR span and the
  message is acked (existing Callback behavior)
- [ ] T009 [P] [US1] Test: message skipped by `filter_by` yields a span with
  the `filtered` attribute per data-model.md `Span.attributes.filtered`
- [ ] T010 [P] [US1] Test: incoming `traceparent` attribute parents the consume
  span per data-model.md `Span.parent` and `Message trace context.traceparent`
  rules; malformed `traceparent` starts a new root without raising

### Implementation for US1

- [ ] T011 [US1] Create rele/contrib/otel_middleware.py:
  `OpenTelemetryMiddleware(BaseMiddleware)` with `setup()`, tracer via
  `trace.get_tracer()`; `pre_process_message` extracts context
  (`propagate.extract(dict(message.attributes))`), starts the span, stores
  span+token in a module-level `ContextVar`, and detects filtered messages by
  re-evaluating the public `subscription.filter_by` against
  `dict(message.attributes)` — with the mandatory `shortcut:` comment from
  research.md decision 5; `post_process_message_success` /
  `post_process_message_failure` set status, end the span, reset the token;
  every hook body defensively wrapped so instrumentation errors never
  propagate (FR-009); fully annotated (mypy strict)
- [ ] T012 [US1] Add guarded re-export to rele/contrib/__init__.py following
  the existing `try: from .otel_middleware import OpenTelemetryMiddleware
  except ImportError: pass` pattern (like DjangoDBMiddleware), so
  `"rele.contrib.OpenTelemetryMiddleware"` works in `RELE["MIDDLEWARE"]`
- [ ] T013 [US1] Run US1 tests plus `make test && make lint && make typecheck`;
  fix until green

**Checkpoint**: US1 fully functional and testable independently — consume
tracing works with zero core changes beyond Phase 2 (which US1 doesn't use).

---

## Phase 4: User Story 2 — Publish spans & end-to-end propagation (Priority: P2)

**Goal**: Publish span that closes on future completion (non-blocking default),
`traceparent` injected into outgoing attributes, traces connecting publish to
consume.

**Independent Test**: US2 tests in tests/contrib/test_otel_middleware.py pass
(quickstart.md scenario 1); depends on Phase 2 hook.

### Tests for US2 (write FIRST, ensure they FAIL)

- [ ] T014 [P] [US2] Test: `pre_publish` with an active span injects
  `traceparent` into `attrs` per data-model.md
  `Message trace context.traceparent`
- [ ] T015 [P] [US2] Test: non-blocking flow — after `pre_publish` alone no
  span is exported; after `post_publish_sent` with a successful future exactly
  one publish span is exported with OK status per data-model.md
  `Span` publish lifecycle
- [ ] T016 [P] [US2] Test: `post_publish_sent` with `future.exception()` set
  yields an ERROR publish span per data-model.md `Span.status`
- [ ] T017 [P] [US2] Test: end-to-end continuity — attributes injected by
  `pre_publish`, fed as `message.attributes` into `pre_process_message`,
  yield publish and consume spans in the same trace per data-model.md
  `Span.parent`

### Implementation for US2

- [ ] T018 [US2] Implement `pre_publish` in rele/contrib/otel_middleware.py:
  start publish span (name `"<topic> publish"`, semconv attributes per
  data-model.md `Span.name`/`Span.attributes`), store it in a lock-guarded
  dict keyed by `id(attrs)` with the mandatory `shortcut:` comment from
  research.md decision 3, then `propagate.inject(attrs)`
- [ ] T019 [US2] Implement `post_publish_sent` in
  rele/contrib/otel_middleware.py: pop the span by `id(attrs)`, set status
  from `future.exception()`, end the span; thread-safe (the done callback runs
  on the publisher's background thread — see contracts/middleware-hooks.md);
  defensively wrapped (FR-009)
- [ ] T020 [US2] Run US2 tests plus `make test && make lint && make typecheck`;
  fix until green

**Checkpoint**: US1 and US2 both work independently; end-to-end traces connect.

---

## Phase 5: User Story 3 — Zero impact when not enabled (Priority: P3)

**Goal**: No provider configured → no-op; middleware not registered → behavior
identical; instrumentation failures never break message flow.

**Independent Test**: US3 tests pass; full pre-existing suite passes
unmodified (quickstart.md scenarios 1–2).

### Tests for US3 (write FIRST, ensure they FAIL if guards are missing)

- [ ] T021 [P] [US3] Test in tests/contrib/test_otel_middleware.py: with no
  tracer provider configured, all hooks are no-ops — no spans exported, no
  errors raised (FR-008)
- [ ] T022 [P] [US3] Test: forced instrumentation failure (tracer/span
  raising) does not propagate out of any hook (FR-009)

### Implementation for US3

- [ ] T023 [US3] Run the full pre-existing test suite unmodified
  (`make test`) to prove zero behavior change when the middleware is not
  registered (SC-004, SC-005)
- [ ] T024 [US3] Add any missing no-op guards or defensive wrapping in
  rele/contrib/otel_middleware.py identified by T021–T022; re-run gates

**Checkpoint**: All user stories independently functional; blast radius proven
zero for non-opted-in users.

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T025 [P] Update the `MIDDLEWARE` section of docs/settings.rst: document
  the opt-in tracing middleware, the `otel` extra, and that the injected
  `traceparent` attribute is visible in subscriber `**kwargs` when enabled
- [ ] T026 [P] Add a "Local tracing backend" subsection to CONTRIBUTING.md
  under Development setup: `docker compose up -d`, Jaeger UI at
  http://localhost:16686, OTLP exporter endpoint `localhost:4318`,
  `docker compose down` (FR-011)
- [ ] T027 Run quickstart.md validation scenarios 1–4 end-to-end (automated
  gates, no-op suite, manual Jaeger E2E per scenario 3, contributor onboarding
  timing per scenario 4 / SC-006)
- [ ] T028 Final gates: `make test && make lint && make typecheck`; confirm
  mypy strict is clean on rele/ and both `shortcut:` comments (research.md
  decisions 3 and 5) are present in rele/contrib/otel_middleware.py

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: no dependencies — start immediately
- **Foundational (Phase 2)**: depends on T001 (needs the test group's
  `opentelemetry-sdk`); blocks US2 only
- **US1 (Phase 3)**: depends on T001; does NOT depend on Phase 2 — can run in
  parallel with it
- **US2 (Phase 4)**: depends on Phase 2 (T003–T005) and on US1's module
  (T011–T012, same file)
- **US3 (Phase 5)**: depends on US1 + US2 (verifies their guards)
- **Polish (Phase 6)**: depends on all stories; T027 needs T002 and T026

### User Story Dependencies

- **US1 (P1)**: starts after T001 — no dependency on other stories (MVP)
- **US2 (P2)**: starts after Phase 2 + T011 — extends the same middleware file
- **US3 (P3)**: starts after US1 + US2 — verification story

### Within Each User Story

- Tests MUST be written and FAIL before implementation (constitution II)
- Story complete (tests + gates green) before moving to the next priority

### Parallel Opportunities

- T002 (compose.yaml) parallel with T001
- T006–T010 (US1 tests) all parallel — same file, different test functions;
  coordinate edits or sequence them
- T014–T017 (US2 tests) parallel among themselves
- T021–T022 (US3 tests) parallel
- T025, T026 (docs) parallel with each other and with T027 preparation
- US1 implementation can proceed in parallel with Phase 2 (different files:
  rele/contrib/ vs rele/middleware.py + rele/client.py + tests/test_publisher.py)

---

## Parallel Example: User Story 1

```bash
# Write all US1 tests first (watch them fail):
Task: "T006 [US1] success-span test in tests/contrib/test_otel_middleware.py"
Task: "T007 [US1] callback-exception test in tests/contrib/test_otel_middleware.py"
Task: "T008 [US1] malformed-JSON test in tests/contrib/test_otel_middleware.py"
Task: "T009 [US1] filtered-message test in tests/contrib/test_otel_middleware.py"
Task: "T010 [US1] trace-context test in tests/contrib/test_otel_middleware.py"

# Then implement (single file, sequential):
Task: "T011 [US1] OpenTelemetryMiddleware in rele/contrib/otel_middleware.py"
Task: "T012 [US1] guarded re-export in rele/contrib/__init__.py"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (T001–T002)
2. Complete Phase 3 (US1) — skip Phase 2 for the MVP; consume tracing needs
   no core changes
3. **STOP and VALIDATE**: US1 tests + gates green; demo consume spans via
   in-memory exporter
4. This MVP already delivers the core user value (per-message visibility)

### Incremental Delivery

1. Setup → foundation ready
2. US1 → test independently → demo (MVP: consume-side tracing)
3. Phase 2 + US2 → test independently → demo (end-to-end traces)
4. US3 → test independently → demo (zero-impact proof)
5. Polish → quickstart validation → ready to PR

### Suggested PR slicing

- PR 1 (feat): T001–T002, T006–T013 — US1 MVP + dev infrastructure
- PR 2 (feat): T003–T005, T014–T020 — core hook + US2
- PR 3 (test/docs): T021–T028 — US3 verification + docs + quickstart

Each PR title must be Conventional Commits (`feat: ...`) so release-please
bumps the minor version correctly.

---

## Notes

- [P] tasks = different files or independent test functions, no dependencies
- [USn] label maps tasks to spec.md user stories for traceability
- Data-model citations (e.g., `data-model.md Span.status`) point at the
  canonical constraint definitions — do not duplicate them in task prose
- Verify tests fail before implementing (TDD, constitution II)
- Commit after each task or logical group
- Avoid: vague tasks, same-file conflicts between parallel tasks, core changes
  beyond the one sanctioned hook

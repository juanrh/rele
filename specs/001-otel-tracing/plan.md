# Implementation Plan: OpenTelemetry Tracing for rele

**Branch**: `001-otel-tracing` | **Date**: 2026-12-24 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-otel-tracing/spec.md`

## Summary

Add opt-in OpenTelemetry tracing to rele as a new contrib middleware
(`rele/contrib/otel_middleware.py`), plus exactly one additive core change: a
new no-op middleware hook `post_publish_sent` fired from `Publisher.publish`
via `future.add_done_callback`, so publish spans close when the send actually
completes (non-blocking is the default). Trace context propagates via W3C
`traceparent` in Pub/Sub message attributes. Runtime dependency is
`opentelemetry-api` only (optional extra); without a configured tracer
provider the OTel API is a natural no-op. A repo-root `compose.yaml` launches
Jaeger for manual development verification.

## Technical Context

**Language/Version**: Python 3.10–3.14, mypy `strict` on `rele/`

**Primary Dependencies**: `opentelemetry-api` (new optional extra `otel`);
`opentelemetry-sdk` in the `test` group only (in-memory span exporter);
existing `google-cloud-pubsub`

**Storage**: N/A

**Testing**: pytest via `make test` (`runtests.py`); unit tests call middleware
hooks directly with mocked Pub/Sub messages (pattern:
`tests/contrib/test_logging_middleware.py`); no network, no Jaeger dependency

**Target Platform**: any Python 3.10+ environment (library)

**Project Type**: library

**Performance Goals**: zero overhead when middleware not registered; no-op
(zero exported spans, no errors) when no tracer provider is configured

**Constraints**: public API additive-only (new hook is a no-op default; no
signature changes); ack/nack and redelivery invariants untouched; `Publisher`
singleton untouched; tests must run without network; all gates
(`make test`, `make lint`, `make typecheck`) must pass

**Scale/Scope**: 1 new contrib module (~150 lines), 1 new hook +
1 call site in core (~10 lines), 1 new test module, 1 compose file, small
docs updates

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Result |
|-----------|------|--------|
| I. Typing-First | New code under `rele/` fully annotated, mypy `strict` clean | Pass — planned |
| II. Test-First | TDD; tests use mocks/fakes, no network; publisher singleton reset between tests | Pass — planned |
| III. High Cohesion | Feature added as new middleware via the existing hook seam; core change is one new hook on that same seam, not reach-in imports | Pass |
| IV. KISS | No new config options beyond opting in via `MIDDLEWARE`; no abstractions beyond the one hook; any shortcut carries a `shortcut:` comment | Pass — planned |
| V. Public API Stability | Additive only: new module, new no-op hook, new optional extra; no renames or signature changes | Pass |
| VI. Preserve Invariants | Middleware never acks/nacks; `Callback` behavior unchanged; singleton untouched; version file untouched | Pass — FR-009 |
| Engineering constraints | `otel` extra in `pyproject.toml`; `opentelemetry-sdk` only in test group; `compose.yaml` is not a dotfile (blanket `.*` gitignore rule safe) | Pass |

No violations; Complexity Tracking not needed.

## Project Structure

### Documentation (this feature)

```text
specs/001-otel-tracing/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   └── middleware-hooks.md
└── tasks.md             # Phase 2 (/speckit-tasks - NOT created yet)
```

### Source Code (repository root)

```text
rele/
├── middleware.py                 # + post_publish_sent no-op hook on BaseMiddleware
├── client.py                     # + future.add_done_callback firing post_publish_sent
└── contrib/
    └── otel_middleware.py        # NEW: OpenTelemetryMiddleware

tests/
├── contrib/
│   └── test_otel_middleware.py   # NEW: hook-level tests, in-memory exporter
└── test_publisher.py             # + test: post_publish_sent fires on future completion

compose.yaml                      # NEW: Jaeger all-in-one for local dev
CONTRIBUTING.md                   # + "Local tracing backend" subsection
pyproject.toml                    # + otel extra; opentelemetry-sdk in test group
docs/settings.rst                 # + note in MIDDLEWARE section (opt-in tracing)
```

**Structure Decision**: single-project layout; the feature lives almost
entirely in `rele/contrib/` per the project's middleware convention, with the
single sanctioned core touch in `client.py`/`middleware.py`.

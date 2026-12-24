# rele Constitution
<!--
Sync Impact Report (temporary, remove before commit)
- Version change: (unratified template) -> 1.0.0
- Modified principles: none (initial ratification; template placeholders all replaced)
- Added sections: Core Principles I-VI, Engineering Constraints,
  Development Workflow & Quality Gates, Governance
- Removed sections: none
- Deferred TODOs: none
-->

## Core Principles

### I. Typing-First
All code under `rele/` MUST be fully annotated and pass mypy `strict`.
`rele/py.typed` ships in the wheel, so annotations are part of the public
contract: new or changed public signatures MUST be accurately typed, and
type errors are fixed at the source, not silenced with `Any` or blanket
`ignore` comments. Typing is the cheapest test the project has — use it.

### II. Test-First (NON-NEGOTIABLE)
TDD is the default workflow: write the test, watch it fail, implement the
minimum code that makes it pass, then refactor. New behavior ships with
tests in the same change; bug fixes ship with a regression test that
reproduces the bug before the fix. Tests MUST run without network access
(mocks/fakes for Google Pub/Sub) and MUST NOT depend on execution order or
leaked global state (reset the publisher singleton between tests).

### III. High Cohesion, Low Coupling
Each module MUST have one clear reason to change. Cross-module communication
MUST go through the existing seams — the middleware hook system
(`BaseMiddleware` / `run_middleware_hook`), the `Config` object, and small
well-defined interfaces — not through reach-in imports of another module's
internals. New features SHOULD be added as new middleware or new modules
rather than by growing existing ones.

### IV. KISS (Keep It Simple, Stupid)
The smallest change that fully solves the task wins. No abstractions,
wrappers, options, or configurability nobody asked for (YAGNI). Prefer the
standard library and existing project patterns over new dependencies and new
patterns. Deletion beats addition. A shortcut with a known limit MUST carry a
`shortcut: <limit>, <when to upgrade>` comment.

### V. Public API Stability & Semantic Versioning
Everything importable from `rele/` is public API: renames and signature
changes are breaking changes and MUST be treated as such (major bump,
deprecation path where feasible). Versioning is driven by release-please from
Conventional Commits PR titles — MAJOR/MINOR/PATCH bumps are decided by those
titles, never by hand-editing `CHANGELOG.md` or version files.

### VI. Preserve Project Invariants
These invariants are load-bearing; changes to them are behavior changes and
require explicit justification and tests:
- `Publisher` stays a process-wide singleton (re-instantiation leaks memory).
- Subscription names stay unique; duplicates raise at discovery time.
- On callback exception, `Callback` neither acks nor nacks — redelivery
  relies on ack-deadline expiry. Messages skipped by local `filter_by`
  filters ARE acked.
- `Worker.stop()` calls `sys.exit(0)`; tests expect `SystemExit`.
- The version lives only in `rele/__init__.py`
  (`# x-release-please-version`) and stays dynamic in `pyproject.toml`.

## Engineering Constraints

- Python 3.10–3.14, managed with `uv`; build backend is hatchling. The wheel
  contains `rele/` + `rele/py.typed` and nothing else.
- Linters (ruff, mypy) are pinned exactly in the `test` dependency group;
  bump pins deliberately and reformat in the same PR.
- mypy `strict` scopes to `rele/` (`files = ["rele"]`); tests are exempt from
  line-length (E501) but not from the rest of ruff.
- Tests run through `make test` (`runtests.py`, a Django-aware pytest
  wrapper); `make coverage` mirrors CI.
- `.gitignore` has a blanket `.*` rule: any new dotfile MUST be explicitly
  un-ignored or it will be silently skipped by `git add`.
- Never commit credentials; tests use the dummy credentials in
  `tests/dummy-pub-sub-credentials.json`.

## Development Workflow & Quality Gates

- All three gates MUST pass before pushing: `make test`, `make lint`,
  `make typecheck`.
- PR titles MUST be Conventional Commits — squash-merge titles drive
  release-please version bumps and the changelog.
- Never edit `CHANGELOG.md` by hand; never hand-edit the version outside the
  release process (see `docs/ai/release-process.md` and `docs/ai/gotchas.md`
  for the traps that have bitten before).
- Runtime development guidance lives in `AGENTS.md`, `.agents/summary/` and
  `docs/ai/`; consult them before changing behavior.

## Governance

This constitution supersedes ad-hoc practices for the projects it governs.
All PRs and reviews MUST verify compliance with the Core Principles;
complexity beyond KISS MUST be justified in the PR description. Amendments
require a PR that updates this document, increments `CONSTITUTION_VERSION`
per semantic versioning (MAJOR: principle removal or redefinition; MINOR: new
principle or materially expanded guidance; PATCH: clarifications), and
updates `Last Amended`. Runtime development guidance belongs in `AGENTS.md`
and `docs/ai/`, not here.

**Version**: 1.0.0 | **Ratified**: 2026-12-24 | **Last Amended**: 2026-12-24

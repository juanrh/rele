# Codebase Info — rele

## Overview

- **Name:** rele (Relé, Spanish for "relay")
- **Purpose:** Python library that makes Google Cloud Pub/Sub integration straightforward: declarative subscriptions via a `@sub` decorator, a managed worker that consumes messages, a publishing API, an extensible middleware hook system, and ready-to-go Django/Flask integrations plus a CLI.
- **Publisher:** Mercadona Tech — <https://github.com/mercadona/rele>
- **Docs:** <https://mercadonarele.readthedocs.io>
- **License:** Apache-2.0

## Technology Stack

| Aspect | Choice |
|---|---|
| Language | Python 3.10–3.14 (only language in the repo) |
| Package management | `uv` (dependencies in `pyproject.toml`, locked in `uv.lock`; no requirements.txt) |
| Build backend | hatchling; version is dynamic, read from `rele/__init__.py` |
| Type checking | mypy with `strict = true`, scoped to the `rele` package; `rele/py.typed` ships in the wheel |
| Linting/formatting | ruff (pinned exactly in the `test` dependency group), line-length 88 |
| Testing | pytest via `runtests.py` (Django-aware wrapper), coverage with `--fail-under=99` |
| Documentation | Sphinx (sources in `docs/`, RST) |
| CI | GitHub Actions (`.github/workflows/pr.yml`), matrix Python 3.10–3.14 |
| Releases | release-please (`.github/workflows/release-please.yml`), PyPI trusted publishing |

## Repository Layout

```
rele/
├── rele/                  # the library (all public API surface)
│   ├── __init__.py        # version + public re-exports
│   ├── __main__.py        # rele-cli entry point (argparse)
│   ├── apps.py            # Django AppConfig (calls config.setup on ready)
│   ├── client.py          # Publisher / Subscriber (Google Pub/Sub wrappers)
│   ├── config.py          # Config (parses RELE settings dict), setup(), subscription loading
│   ├── discover.py        # filesystem autodiscovery of settings/subs modules (CLI flow)
│   ├── middleware.py      # BaseMiddleware, hook dispatch, middleware registry
│   ├── publishing.py      # module-level Publisher singleton + publish() shortcut
│   ├── retry_policy.py    # RetryPolicy dataclass with validation
│   ├── subscription.py    # Subscription, Callback, @sub decorator
│   ├── worker.py          # Worker lifecycle, create_and_run, signal wiring
│   ├── contrib/           # built-in middleware implementations
│   └── management/        # Django commands (runrele, showsubscriptions) + Django discovery
├── tests/                 # pytest suite + sample apps/packages for discovery tests
├── docs/                  # Sphinx docs (guides, reference, settings) + docs/ai/ reference notes
├── .github/workflows/     # pr.yml (CI), release-please.yml (releases)
├── Makefile               # test/lint/typecheck/coverage/install targets
├── runtests.py            # Django-aware pytest runner
├── pyproject.toml         # project metadata, dependencies, tool config
└── uv.lock                # locked dependencies
```

## Existing AI-Oriented Documentation

The repo already maintains hand-written reference docs that this summary
builds on and cross-references:

- `CLAUDE.md` — ground rules: commands, hard rules (Conventional Commits, version single-sourcing, dotfile gitignore trap), pointers to reference docs.
- `docs/ai/architecture.md` — module map and runtime flow.
- `docs/ai/testing.md` — test suite layout, fixtures, known traps.
- `docs/ai/release-process.md` — release-please + PyPI trusted publishing flow.
- `docs/ai/gotchas.md` — non-obvious facts (packaging, CI, worker, release traps).

## Supported / Unsupported Languages

- **Supported:** Python (the entire codebase). Packaging/config files: TOML, JSON, YAML, RST, Makefile.
- **Unsupported:** none present; no other programming languages are used.

# Dependencies — rele

External dependencies and how they are used. All declared in `pyproject.toml`;
locked in `uv.lock`.

## Runtime Dependencies (required)

| Package | Usage |
|---|---|
| `google-cloud-pubsub` (>=2.7.1, !=2.31.0) | Core integration: `PublisherClient` / `SubscriberClient`, streaming pull, `ThreadScheduler`, subscription/topic management, protobuf types (`RetryPolicy`, `MessageStoragePolicy`, `FieldMask`, `Duration`). Version 2.31.0 is explicitly excluded. |
| `google-auth` | Credential resolution: Application Default Credentials (`google.auth.default()`) and service-account files (`google.oauth2.service_account`). |

## Optional Dependencies (extras)

| Extra | Packages | Usage |
|---|---|---|
| `django` | `django`, `tabulate` | `ReleConfig` AppConfig, management commands (`runrele`, `showsubscriptions` — tabulate renders the table), `DjangoDBMiddleware`. Django 3.2/4.2/5.2 supported per classifiers. |
| `flask` | `flask` | `FlaskMiddleware` app-context integration. |

## Development Dependencies (`test` dependency group, installed by default via `uv sync`)

| Package | Usage |
|---|---|
| `pytest` (pinned 8.4.2), `pytest-django`, `pytest-cov` | Test suite; Django integration; coverage |
| `coverage` | Coverage runs with `--fail-under=99` (`make coverage`) |
| `ruff` (pinned 0.15.22) | Lint + format (`make lint`); pinned exactly — see `docs/ai/gotchas.md` |
| `mypy` (pinned 2.3.0) | Strict type checking over the `rele` package (`make typecheck`) |
| `freezegun` | Time freezing in tests |
| `django`, `tabulate`, `flask` | Exercised by the test suite |
| `sample-pypi-package` | Local installable fixture package (path dependency via `[tool.uv.sources]`) used to test third-party subscription discovery |

## Documentation Dependencies (`docs` group)

- `Sphinx` — builds the RST documentation in `docs/` (Read the Docs config in
  `.readthedocs.yml`).

## CI / Release Tooling (GitHub Actions)

- `astral-sh/setup-uv` — Python/uv setup in CI.
- `py-cov-action/python-coverage-comment-action` — coverage badge and PR
  comments (runs once, on the Python 3.13 matrix entry).
- `googleapis/release-please-action` — release PRs, tags, and PyPI trusted
  publishing (OIDC, no long-lived tokens).

## Dependency Map

```mermaid
graph LR
    rele[rele library] --> GCP[google-cloud-pubsub]
    rele --> GA[google-auth]
    rele -. optional .-> DJ[django + tabulate]
    rele -. optional .-> FL[flask]
    GCP --> GA
    DEV[test group] --> PY[pytest / pytest-django / coverage]
    DEV --> RU[ruff]
    DEV --> MY[mypy]
    DEV --> FG[freezegun]
    DEV --> SP[sample-pypi-package<br/>local path dep]
    DOCS[docs group] --> SPH[Sphinx]
```

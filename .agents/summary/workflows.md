# Workflows — rele

Key processes and workflows.

## 1. Declaring a subscription

```mermaid
flowchart TD
    A[Write callback: one positional arg + **kwargs] --> B{Declaration style}
    B -->|Decorator| C["@sub(topic=..., prefix/suffix/filter_by/...)"]
    B -->|Subclass| D["class MySub(Subscription)"]
    C --> E[Place function in a module named subs.py or subs/ package]
    D --> E
    E --> F[Discovery imports the module and collects Subscription attributes]
    F --> G{Duplicate name?}
    G -->|Yes| H[RuntimeError at discovery time]
    G -->|No| I[Registered for worker setup]
```

Note: the `@sub` decorator warns when the function is outside a `subs`
module, because such modules are not autodiscovered.

## 2. Discovery and configuration (worker startup)

```mermaid
flowchart TD
    A[rele-cli run / manage.py runrele] --> B{Entry point}
    B -->|CLI| C["discover.sub_modules(): walk cwd for settings + subs modules"]
    B -->|Django| D["management.discover: walk INSTALLED_APPS for subs modules"]
    C --> E[config.setup(settings.RELE or defaults)]
    D --> E
    E --> F[Init global Publisher singleton]
    E --> G[Register middleware from MIDDLEWARE setting]
    E --> H["load_subscriptions_from_paths: import subs, apply SUB_PREFIX and FILTER_SUBS_BY, reject duplicates"]
    H --> I[create_and_run: build Worker, wire stop signals]
```

## 3. Publishing a message

See the sequence diagram in architecture.md. Summary:
`rele.publish()` → global `Publisher` singleton (lazy-init from discovered
settings if needed) → `pre_publish` hook → JSON-encode + `published_at`
attribute → `client.publish` → optional blocking wait → success/failure hooks.

## 4. Processing a message

```mermaid
flowchart TD
    A[GCP delivers message to Callback] --> B[pre_process_message hook]
    B --> C{JSON decode ok?}
    C -->|No| D[ack message + post_process_message_failure + post_process_message]
    C -->|Yes| E["subscription(data, **attributes): coerce published_at, apply local filters"]
    E --> F{Filters pass?}
    F -->|No| G["Return without calling func; Callback still acks and fires success hooks"]
    F -->|Yes| H[Call user function]
    H --> I{Success?}
    I -->|Yes| J[ack + post_process_message_success]
    I -->|No| K["post_process_message_failure; no ack, no nack"]
    J --> L[post_process_message hook]
    K --> L
    D --> L
```

`UnrecoverableMiddleWare` overrides the failure path: messages whose callback
raised `UnrecoverableException` are acked (deliberately not redelivered).

## 5. Worker lifecycle and shutdown

```mermaid
stateDiagram-v2
    [*] --> Setup: create_and_run
    Setup --> Start: update_or_create_subscription per sub (idempotent; auto-creates topics)
    Start --> Consuming: pre_worker_start hook, subscribe with ThreadScheduler per sub
    Consuming --> Consuming: _wait_forever loop — restart done/cancelled futures, periodic connectivity check
    Consuming --> Stopping: SIGINT / SIGTERM / SIGTSTP
    Stopping --> [*]: pre_worker_stop hook, cancel futures, close subscriber, post_worker_stop hook, sys.exit(0)
```

- Connectivity is probed against `CLIENT_OPTIONS["api_endpoint"]` when set,
  otherwise `www.google.com`; failure raises `NotConnectionError`.
- `runrele` warns when Django `CONN_MAX_AGE` is not 0 (connection pool
  exhaustion risk); `DjangoDBMiddleware` closes connections around each
  message.

## 6. Django integration

1. `pip install rele[django]`, add `"rele"` to `INSTALLED_APPS`.
2. Define `RELE` dict in settings (see interfaces.md).
3. `ReleConfig.ready()` calls `config.setup(settings.RELE)` at Django startup.
4. Run `python manage.py runrele` (worker) or `showsubscriptions` (listing).

## 7. Flask integration

1. `pip install rele[flask]`.
2. Call `rele.setup(RELE_dict, flask_app=app)` so `FlaskMiddleware.setup`
   receives the app; it pushes/pops an app context around each message.

## 8. Release workflow (repository-level)

Fully automated with release-please: PRs merge to `master` with Conventional
Commit titles → release PR accumulates version bump + CHANGELOG.md → merging
it tags and publishes to PyPI via trusted publishing. The version is
single-sourced in `rele/__init__.py`. See `docs/ai/release-process.md` for the
full flow and its traps.

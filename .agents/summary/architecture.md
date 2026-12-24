# Architecture — rele

## Mental Model

Users declare subscriptions with the `@sub` decorator (or by subclassing
`Subscription`). A `Worker` discovers them, creates/updates the corresponding
Pub/Sub subscriptions on Google Cloud (auto-creating missing topics), and
consumes messages, wrapping every lifecycle moment in middleware hooks.
Publishing goes through a process-wide `Publisher` singleton.

## Module Map

```mermaid
graph TB
    subgraph EntryPoints
        CLI["rele-cli run<br/>(__main__.py)"]
        DJ["Django commands<br/>runrele / showsubscriptions"]
        APP["Django AppConfig<br/>(apps.py)"]
        API["Library API<br/>rele.publish / @sub"]
    end

    subgraph Core["rele package"]
        DISC["discover.py<br/>filesystem autodiscovery"]
        MDISC["management/discover.py<br/>INSTALLED_APPS discovery"]
        CONF["config.py<br/>Config + setup()<br/>load_subscriptions_from_paths"]
        SUB["subscription.py<br/>Subscription / Callback / @sub"]
        PUB["publishing.py<br/>Publisher singleton"]
        CLI2["client.py<br/>Publisher / Subscriber"]
        WK["worker.py<br/>Worker / create_and_run"]
        MW["middleware.py<br/>hook dispatch"]
        RP["retry_policy.py<br/>RetryPolicy"]
        CONTRIB["contrib/<br/>built-in middleware"]
    end

    GCP["Google Cloud Pub/Sub<br/>(google-cloud-pubsub)"]

    CLI --> DISC
    DJ --> MDISC
    APP --> CONF
    DISC --> CONF
    MDISC --> CONF
    API --> PUB
    CONF --> SUB
    CONF --> PUB
    CONF --> MW
    PUB --> CLI2
    WK --> CLI2
    WK --> SUB
    SUB --> MW
    CLI2 --> MW
    CLI2 --> GCP
    WK --> GCP
    MW --> CONTRIB
    CONF --> RP
    SUB --> RP
```

## Runtime Flows

### Publishing

```mermaid
sequenceDiagram
    participant User
    participant publish as rele.publish()
    participant Singleton as publishing._publisher
    participant Pub as client.Publisher
    participant MW as middleware hooks
    participant GCP as Google Pub/Sub

    User->>publish: publish(topic, data, **attrs)
    alt no setup() called yet
        publish->>publish: discover settings module, config.setup(RELE)
    end
    publish->>Singleton: lazy-init global Publisher (once per process)
    publish->>Pub: publish(topic, data, **attrs)
    Pub->>MW: pre_publish(topic, data, attrs)
    Pub->>Pub: json.dumps(data, cls=encoder), add published_at attr
    Pub->>GCP: client.publish(topic_path, payload, **attrs)
    alt blocking=True
        Pub->>GCP: future.result(timeout)
        alt success
            Pub->>MW: post_publish_success (+ deprecated post_publish)
        else TimeoutError
            Pub->>MW: post_publish_failure
        end
    end
    Pub-->>User: Future
```

### Consuming (worker)

```mermaid
sequenceDiagram
    participant CLI as rele-cli run / manage.py runrele
    participant Disc as discovery
    participant Conf as config
    participant W as Worker
    participant Sub as client.Subscriber
    participant GCP as Google Pub/Sub
    participant CB as subscription.Callback

    CLI->>Disc: find settings + subs modules
    Disc-->>Conf: module paths
    Conf->>Conf: load_subscriptions_from_paths (dedupe, prefix, filters)
    CLI->>W: create_and_run(subs, config)
    W->>W: wire signals (SIGINT/SIGTERM/SIGTSTP)
    W->>Sub: setup(): update_or_create_subscription per sub
    Sub->>GCP: create subscription (auto-create topic if missing)
    W->>W: start(): pre_worker_start hook
    loop per subscription
        W->>Sub: consume(name, Callback(sub), ThreadScheduler)
        Sub->>GCP: streaming pull subscribe
    end
    W->>W: _wait_forever: restart done/cancelled futures, connectivity checks
    GCP-->>CB: message delivery
    CB->>CB: pre_process_message hook, JSON decode, run sub, ack on success
    Note over CB: on exception: neither ack nor nack;<br/>redelivery via ack-deadline expiry
    CLI->>W: stop() on signal: cancel futures, close subscriber, sys.exit(0)
```

## Key Invariants

- **`Publisher` must remain a singleton per process** — instantiating it
  repeatedly causes a memory leak. Use `rele.publish()` or
  `config.setup()`/`init_global_publisher()`.
- **Subscription names must be unique** — duplicates raise `RuntimeError` at
  discovery time (`load_subscriptions_from_paths`).
- **Everything importable from `rele/` is public API** — renames and signature
  changes are breaking changes for downstream users.
- **On message-processing failure, `Callback` neither acks nor nacks** —
  redelivery relies on ack-deadline expiry. Changing this alters user-visible
  retry semantics (issues #80/#196).
- **`Worker.stop()` calls `sys.exit(0)`** (typed `NoReturn`); tests must expect
  `SystemExit`.
- **The version lives only in `rele/__init__.py`** (marked
  `# x-release-please-version`); it must stay dynamic in `pyproject.toml`.

## Design Patterns

- **Decorator-based declaration** (`@sub`) turning plain functions into
  `Subscription` objects.
- **Singleton** for the process-wide `Publisher`.
- **Hook / middleware pattern**: `BaseMiddleware` defines no-op hooks;
  `run_middleware_hook` dispatches to all registered middleware (FIFO order).
- **Template-method lifecycle**: `Worker.setup/start/run_forever/stop` with
  middleware hooks around each phase.
- **Adapter**: rele's `RetryPolicy` is translated to Google's
  `RetryPolicy` protobuf type in `client.Subscriber`.
- **Autodiscovery**: two strategies — filesystem walk (`discover.py`, CLI) and
  Django `INSTALLED_APPS` walk (`management/discover.py`).

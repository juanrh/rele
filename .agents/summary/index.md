# Documentation Index — rele

Knowledge base index for AI assistants. This file is the primary entry point:
it contains enough metadata to decide which document to consult for a given
question, without loading every file into context.

## How to Use This Knowledge Base

1. Start here (`index.md`) to identify the relevant document(s).
2. Load only the document(s) needed for the question at hand.
3. Cross-reference the hand-written docs listed below when the question
   touches release process, testing traps, or non-obvious gotchas — they
   contain operational knowledge this summary deliberately does not duplicate.

## Documents

| File | Purpose | Consult when… |
|---|---|---|
| `codebase_info.md` | Project overview, technology stack, repository layout, existing AI docs | You need the big picture, the toolchain, or where things live |
| `architecture.md` | Mental model, module map, runtime sequence diagrams, key invariants, design patterns | You need to understand how components interact or before changing cross-module behavior |
| `components.md` | Every module/class and its responsibility, built-in middleware, test suite layout | You need to locate the code responsible for a behavior |
| `interfaces.md` | Public Python API, middleware hooks, `RELE` settings keys, CLI and Django commands, integration points | You need a signature, a setting name, or an entry point |
| `data_models.md` | `Subscription`, `RetryPolicy`, `Config`, message payload/attribute model, settings dict shape | You need field-level detail on a data structure |
| `workflows.md` | Step-by-step flows: declaring subs, discovery, publishing, message processing, worker lifecycle, Django/Flask integration, releases | You need to trace an end-to-end process |
| `dependencies.md` | Runtime/optional/dev/docs dependencies and their usage, dependency map | You need to know what a package is used for or before adding/bumping one |
| `review_notes.md` | Consistency and completeness review of this documentation set | You want to know known gaps or inconsistencies in these docs |

## Related Hand-Written Docs (authoritative for their topics)

| File | Topic |
|---|---|
| `CLAUDE.md` (repo root) | Ground rules: commands, hard rules (Conventional Commits, version single-sourcing, dotfile gitignore trap) |
| `docs/ai/architecture.md` | Module map and runtime flow (hand-maintained) |
| `docs/ai/testing.md` | Test suite layout, fixtures, known traps |
| `docs/ai/release-process.md` | release-please + PyPI trusted publishing |
| `docs/ai/gotchas.md` | Non-obvious facts; read before touching packaging, CI, or the worker |
| `docs/settings.rst` | User-facing reference for every `RELE` setting |
| `AGENTS.md` (repo root) | Consolidated, concise agent-oriented summary generated from this knowledge base |

## Document Relationships

```mermaid
graph TD
    IDX[index.md] --> CI[codebase_info.md]
    IDX --> AR[architecture.md]
    IDX --> CO[components.md]
    IDX --> IN[interfaces.md]
    IDX --> DM[data_models.md]
    IDX --> WF[workflows.md]
    IDX --> DE[dependencies.md]
    IDX --> RN[review_notes.md]
    AR --> CO
    AR --> WF
    CO --> IN
    CO --> DM
    IN --> DM
    WF --> AR
    CI --> DE
    IDX -. consolidates into .-> AG[AGENTS.md repo root]
    IDX -. cross-references .-> AI[docs/ai/* and CLAUDE.md]
```

## Example Queries

- "Where is the ack/nack logic for failed messages?" → `components.md`
  (`subscription.Callback`) + `architecture.md` (invariants) +
  `workflows.md` (processing flow).
- "What settings can I put in the RELE dict?" → `interfaces.md` (settings
  table) + `data_models.md` (dict shape) + `docs/settings.rst` (user docs).
- "How do I add a new middleware hook?" → `interfaces.md` (hook table) +
  `components.md` (`middleware.py`) + `data_models.md` (hook signatures).
- "Why does the worker restart futures?" → `workflows.md` (worker lifecycle) +
  `architecture.md` (runtime flows).
- "What does google-cloud-pubsub get used for?" → `dependencies.md`.
- "How are releases cut?" → `docs/ai/release-process.md` (authoritative) +
  `workflows.md` (summary).
- "What traps exist in the test suite?" → `docs/ai/testing.md`
  (authoritative) + `components.md` (test suite layout).

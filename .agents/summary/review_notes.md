# Review Notes — rele documentation set

Results of the consistency and completeness review of the documents in this
directory.

## Consistency Check

Cross-document facts were verified against the source code. Findings:

1. **Fixed during review — filtered messages are acked.** An earlier draft of
   `data_models.md` and `workflows.md` claimed messages skipped by local
   `filter_by` filters are not acked and are redelivered via ack-deadline
   expiry. The source (`subscription.Callback.__call__`) shows an early
   return from `Subscription.__call__` raises no exception, so the `else`
   branch acks the message and fires the success hooks. Both files now
   state this correctly. The "neither ack nor nack on failure" invariant
   applies only to exceptions raised by the user callback.
2. **`post_publish_failure` scope** is described consistently in
   `architecture.md`, `interfaces.md`, and `components.md`: it fires only on
   `TimeoutError` from the blocking `future.result()` wait (known limitation,
   issue #198). Synchronous errors from `client.publish` itself propagate
   without the hook.
3. **Emulator behavior** (`PUBSUB_EMULATOR_HOST` disables credentials) is
   described identically in `components.md` and `interfaces.md`.
4. **Singleton invariant** for `Publisher` appears in `architecture.md`,
   `components.md`, and `workflows.md` with the same rationale (memory leak).
5. No contradictions found between this summary and the hand-written
   `docs/ai/*` documents; where they overlap, they agree.

## Completeness Check

Areas lacking sufficient detail, and recommendations:

1. **Sphinx user guides (`docs/guides/`)** were not analyzed in depth; this
   summary covers the library code, not the user-facing tutorial content.
   Recommendation: consult `docs/guides/` directly for usage documentation
   questions.
2. **`Callback.__init__` accepts a `suffix` parameter that is stored but
   never used** anywhere in the codebase. Noted here so a future reader does
   not assume it has semantics; candidates for cleanup, but removing it is a
   public-API change.
3. **No language-support limitations.** The codebase is entirely Python and
   was read directly; no gaps result from tooling or language support.
4. **Test fixtures** (`tests/conftest.py`, sample apps) are summarized only at
   the layout level; `docs/ai/testing.md` remains the authoritative source for
   fixture behavior and traps.

## Repository Hygiene Note (affects this output directory)

`.gitignore` contains a blanket `.*` rule that ignores **all dotfiles and
dot-directories**, with explicit `!` exceptions. The chosen output directory
`.agents/summary/` matches that rule, so `git add` will **silently skip** these
generated files unless an exception such as `!.agents/` is added to
`.gitignore`. This exact trap has bitten the project before (see
`docs/ai/gotchas.md`, PR #319). Recommendation: either add `!.agents/` to
`.gitignore` if these docs should be committed, or treat `.agents/summary/` as
a local-only, untracked artifact.

## Recommendations for Documentation Quality

- Keep `index.md` as the single entry point; update the document table when
  files are added or removed.
- Re-run the consistency pass after any change to `subscription.Callback`,
  `client.Publisher.publish`, or `worker.Worker` — the ack/hook semantics
  documented here are the most error-prone facts.
- Prefer updating the hand-written `docs/ai/*` files for operational knowledge
  (releases, testing traps); this summary intentionally defers to them.

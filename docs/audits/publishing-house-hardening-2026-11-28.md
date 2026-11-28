# Publishing House hardening, 2026-11-28

Repository `kujolang/readersignal`, branch `main`. Baseline `e64fa13cf8ae14d5347e4eb8de7d41b88d4cd3f9`.
Verified implementation `ab299dfd1ebd92833ff021a26cfc4ac56162395d`.

Offline measurement and learning records tied to PressWire receipts.

## Findings

| ID | Priority | Area | Finding | Action | Status |
|---|---|---|---|---|---|
| RS-01 | P1 | Receipt verification | The exported receipt verifier compared computed HMAC text using ordinary equality. | Use the native constant-time verifier after validating the existing lowercase-hex encoding. | Fixed |

## Behavior and verification

The existing good-signature and wrong-key tests still pass. Added invalid and uppercase encoding cases. No CLI, schema, state, runtime minimum or record format changes. This is a library-only verifier and does not authorize publication, retention or any other effect. No timing improvement was measured.

Baseline and candidate passed `KUJO_BIN=<released Kujo 1.10.0> bash scripts/validate.sh`, including audit, recovery, backup and CLI suites. Released 1.5.0 lacks the native directory sync operation required by the existing runtime contract. `git diff --check` passed.

## Scope

The review followed the CLI and library interfaces, input and output limits,
immutable local storage, concurrency and recovery, fixtures, package and CI
configuration, API compatibility, and the factory's offline dependency graph.
The tool invokes no model. The CLI keeps its bounded JSON result and existing
evidence files. No dependency change or live publishing was required. The
Publishing House Factory fixture was run in an isolated checkout against the
current tools. Its installation lock still controls which revisions are
deployed.

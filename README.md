# TimeFork

**Preview a governance action before it touches live state.**

TimeFork is a copy-on-write state-diff engine for Gno.land, shipped as a reusable package plus a live governance sandbox. A signer runs any sequence of treasury, parameter, or signer changes against a shadow fork, sees a GitHub-style red/green diff, and only then commits.

- **Landing page:** https://timefork-site.vercel.app
- **Live realm (Onyx testnet):** https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v6
- **Live package:** `gno.land/p/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/statediff/v3`
- **Tests:** 44 passing (`gno test ./...`)
- **Demo film (1:41):** https://shotstack-studio.vercel.app/final/TimeFork-Demo.mp4
- **Built for:** Gnome Tavern Hackathon (DoraHacks), December 2026

## The problem

On Gno.land, governance actions execute directly against live state. A signer cannot see the exact state diff before committing, and a malicious "drain the treasury" action looks like any other call. Ethereum has simulation tooling; Gno realms have no equivalent preview primitive.

## The primitive — `p/statediff`

A drop-in copy-on-write overlay over Gno's `avl.Tree`:

```go
overlay := statediff.NewOverlay(baseTree) // one line
overlay.Set("treasury/main", "95000")
diff := statediff.ComputeDiff(baseTree, overlay) // Added / Modified / Deleted
overlay.Commit() // only when the signer approves
```

- `overlay.gno` — CoW tree with Get/Set/Remove/Size/Commit and a maintained size counter
- `diff.gno` — DiffEntry/DiffKind, ComputeDiff, DiffSummary, critical-key flags
- 16 unit tests cover shadowing, deletes, restores, commits, nil bases, and non-string guards

## The realm — `r/timefork`

A governance sandbox with treasury keys, parameters, and signers:

- `ProposeTransfer` / `ProposeSetParam` / `ProposeRotateSigner` — string-only helpers (the VM argument converter only accepts primitives, so `[]Action` cannot cross a wallet)
- `PreviewProposal` — executes the proposal's actions against three scoped overlays (`treasury`, `params`, `signers`) and stores the diff without touching live state
- `Vote` — signers only, one vote per address, quorum is a majority of current signers
- `Execute` — requires a preview in the current state version, quorum, and the open status; bumps state so stale previews cannot be reused
- `Render` — index and per-proposal diff pages, sanitized markdown

Safety guards: one-shot deployer-only `Init`, caller identity via `cur.Previous().IsUserCall()` (a `tx.origin`-style phishing fix), last-signer guard on rotation, proposal cap, digits-only treasury seeding, scoped `treasury/` keys, and stale-preview protection.

## Adversarial history

v1 was attacked by an adversarial workflow before release; eight issues were found and fixed. A ninth — unscoped treasury keys — was caught during final review and fixed in v5, the current live deployment. Fixes include cross-realm caller spoofing, instant-kill execution, tie handling, and action routing to the correct tree.

## Quick start

```sh
# 44 tests across both packages
gno test ./...

# local node with the realm and package loaded
gnodev local p/statediff r/timefork
```

## Deployment

The live deployment lives under the deploy key's personal namespace (`g1gjt…sn5w`); Gno's top-level namespaces are GovDAO-gated. The repository source imports `gno.land/p/nsevejk0/statediff` for local development; at deploy time the import and gnomod path are rewritten to the PA namespace (`statediff/v3`). Public packages and realms are immutable on Gno, so each fixed version is deployed under a new `vN` path (v1…v4).

See [`SUBMISSION.md`](SUBMISSION.md) for the deploy commands and [`DEMO.md`](DEMO.md) for the two-minute walkthrough.

## Repository layout

```text
p/statediff/   reusable CoW overlay + diff package (16 tests)
r/timefork/    governance sandbox realm (27 tests)
gnowork.toml   deploy key and Onyx RPC configuration
```

## License

MIT — see [`LICENSE`](LICENSE).

# TimeFork

**Preview a governance action before it touches live state.**

TimeFork is a copy-on-write state-diff engine for Gno.land, shipped as a reusable package plus a live governance sandbox. A signer runs any sequence of treasury, parameter, or signer changes against a shadow fork, sees a GitHub-style red/green diff, and only then commits.

- **Landing page:** https://timefork-site.vercel.app
- **Live realm (Onyx testnet):** https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7
- **Live package:** `gno.land/p/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/statediff/v3`
- **Tests:** 51 passing (`gno test ./...`)
- **On-chain walkthrough:** [`DEMO.md`](DEMO.md) — six live proposals and their transactions
- **Concept film (1:41, v6):** https://shotstack-studio.vercel.app/final/TimeFork-Demo.mp4 — the v7 guarantees are shown on the live proposal pages above

## The problem

On Gno.land, governance actions execute directly against live state. A signer cannot see the exact state diff before committing, and a malicious "drain the treasury" action looks like any other call. Ethereum has simulation tooling; Gno realms have no equivalent preview primitive.

## The primitive — `p/statediff`

A drop-in copy-on-write overlay over Gno's `avl.Tree`:

```go
overlay := statediff.NewOverlay(baseTree) // one line
overlay.Set("treasury/main", "95000")
diff := overlay.ComputeDiff() // Added / Modified / Deleted
overlay.Commit() // only when the signer approves
```

- `overlay.gno` — CoW tree with Get/Set/Remove/Size/Commit and a maintained size counter
- `diff.gno` — DiffEntry/DiffKind, ComputeDiff, DiffSummary, critical-key flags
- 16 unit tests cover shadowing, deletes, restores, commits, nil bases, and non-string guards

## The realm — `r/timefork`

A governance sandbox with treasury keys, parameters, and signers:

- `ProposeTransfer` / `ProposeSetParam` / `ProposeRotateSigner` — string-only helpers (the VM argument converter only accepts primitives, so `[]Action` cannot cross a wallet). A transfer moves funds from `treasury/main` to a `treasury/<name>` destination and is checked against `params/spend_limit`.
- `PreviewProposal` — executes the actions against three scoped overlays (`treasury`, `params`, `signers`) and stores the diff without touching live state. It snapshots the eligible signers, a quorum (majority of that snapshot), a voting deadline, and a canonical digest of the diff. A changed diff clears all votes.
- `Vote(id, digest, yes)` — signers only, one vote per address, and the vote must name the live preview digest. A vote for an older or different preview is refused.
- `Execute` — requires the quorum to approve the exact preview, refuses if the live signer set changed, rejects an under-quorum proposal after its deadline, and re-runs the diff before committing so stale previews cannot be reused. A policy refusal (for example a payout above the spending limit) is recorded and cannot execute.
- `Render` — index and per-proposal diff pages, with digest, eligible signer count, quorum, deadline and refusals, all sanitized markdown

Safety guards: one-shot deployer-only `Init`, caller identity via `cur.Previous().IsUserCall()` (a `tx.origin`-style phishing fix), last-signer guard on rotation, proposal cap, digits-only treasury amounts with overflow checks, scoped `treasury/` keys, preview-digest-bound votes, eligible signer snapshots, quorum plus deadline, and stale-preview protection.

## Live proof (Onyx v7)

Three independent signer keys, six proposals, all on chain:

| Step | Proposal | Transactions |
| --- | --- | --- |
| Add signer B | [1](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/1) | [propose](https://gnoscope.com/transactions/17fd755026248cb04bfb4becfe0caba186717ee23f8dc509cd6a7f4b9087dd9c?network=onyx) · [execute](https://gnoscope.com/transactions/2b5534b11ca28f13a1333a8dba194b0382059027736962954cd11315e0bdf901?network=onyx) |
| Add signer C | [2](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/2) | [propose](https://gnoscope.com/transactions/e6631f5192ffcf22e5656be1d2690e10edf86c5de14d83e6f066c1b33e04d126?network=onyx) · [vote A](https://gnoscope.com/transactions/e985f63687f0848422f8f79b79ae18b12c0257a379e90c0e902c1657327aa742?network=onyx) · [vote B](https://gnoscope.com/transactions/b60be49a30102c8015aec9b3ab12e0e5aa1929866bb45ec5a82e2bab7d61bfc1?network=onyx) · [execute](https://gnoscope.com/transactions/5ebc686e0bceb9543b74c2cdba0e581d1be8158f055226870d3f1b5f351ef748?network=onyx) |
| Lower spend limit | [3](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/3) | [propose](https://gnoscope.com/transactions/f595dbf8318dca192bd4c403df8225db6528fb48e3c4e98a042e56b3e6a64bd7?network=onyx) · [vote A](https://gnoscope.com/transactions/d4a74261bc0273ec1390fe391b636e4e4022ef03379d05ee22c9f728083b6a61?network=onyx) · [vote B](https://gnoscope.com/transactions/2e33efe2149ea9c8bb66a34e5aa1f99d3c628fa269361fd967c0375a47f0b89c?network=onyx) · [execute](https://gnoscope.com/transactions/331e79f77d06015c1e8a31691b0012eb537af45c5d113b4ab99ecbad6e0ce1e6?network=onyx) |
| Payout 500 | [4](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/4) | [propose](https://gnoscope.com/transactions/2d79e1ed925fa6085683eb246cf6a50adc37446650cd9920b1ddbbe14e95b09e?network=onyx) · [vote A](https://gnoscope.com/transactions/9926668759a1b2a7cd9248422e7180456e79435ea97a6098b4e927037ff3f737?network=onyx) · [vote B](https://gnoscope.com/transactions/11f8d62931c9abea139b366a87b026232e3aa54b4e4638e7c31a381fa0a28709?network=onyx) · [execute](https://gnoscope.com/transactions/77d9a0bc2053a4bdcf06e3e296366a9a57242c20af85a4fcb06e8f75bd7c7554?network=onyx) |
| Payout 5000 (refused) | [5](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/5) | [propose](https://gnoscope.com/transactions/5114975d39178b21657f49d234a00e16f1d9195b48ab325a48499fba31a5aafe?network=onyx) · [vote A](https://gnoscope.com/transactions/4d4d49ba542b782d450c024097f6f4eed31f22b99d9c68bea1e04b1cfd46646e?network=onyx) · [vote B](https://gnoscope.com/transactions/017276c0b9733656c4f32a8881f41e1adc295d5e391a53108371dbe9d04288c7?network=onyx) · [execute](https://gnoscope.com/transactions/e392786d31fb508ff01e78b9217568d57ea1853d8db60e772ec576be92438f29?network=onyx) |
| Re-preview clears votes | [6](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/6) | [propose](https://gnoscope.com/transactions/8dda415dc891d031492810d4d5350416749645193326edb76367dca300a7736a?network=onyx) · [preview 1](https://gnoscope.com/transactions/e560a31912812e5c6d1b14dde102fc3cb5626fa1d2b6070144d9dcb389a3f978?network=onyx) · [vote A](https://gnoscope.com/transactions/976fe442a6f8506083149a5ad6b6691aa33c8f4b2659b7d8d785ce27d680f3aa?network=onyx) · [state change](https://gnoscope.com/transactions/fe81d139c595a012cecda334e70a817f6297c9492a5e4ce91cd632321e286b5a?network=onyx) · [preview 2](https://gnoscope.com/transactions/dced9064f23bbe2248526dee7608d7dd6e2d51d3025d9974f70f0b07c2d6ffde?network=onyx) · [vote A](https://gnoscope.com/transactions/cb59af1456eb7c68f4b74bf8598eea091a4576d1dfab4a53a0e06271bad49ff7?network=onyx) · [vote B](https://gnoscope.com/transactions/aa63b18a615d59f3d8f1bb86f7cc35414d42e3065ca97d875ec9bcc329868b31?network=onyx) · [execute](https://gnoscope.com/transactions/807b24445cc61f307b7b989096ac2e7a1a7455d46b816b0408cc24d6e597f2ac?network=onyx) |

Final state: `treasury/main 89800`, `treasury/vendor 700`, `params/spend_limit 1000`,
three signers. Proposal 5 is visible as `REFUSED — amount exceeds the spending
limit` and ended `REJECTED`; proposal 6 ran a second preview after the treasury
changed, so the first vote no longer matched the digest and had to be recast.


## Quick start

```sh
# 51 tests across both packages
gno test ./...

# local node with the realm and package loaded
gnodev local p/statediff r/timefork
```

## Deployment

The live deployment lives under the deploy key's personal namespace (`g1gjt…sn5w`); Gno's top-level namespaces are GovDAO-gated. The repository source imports `gno.land/p/nsevejk0/statediff` for local development; at deploy time the import and gnomod path are rewritten to the PA namespace (`statediff/v3`). Public packages and realms are immutable on Gno, so each fixed version is deployed under a new `vN` path (v1…v7).

See [`DEMO.md`](DEMO.md) for a two-minute walkthrough.

## Repository layout

```text
p/statediff/   reusable CoW overlay + diff package (16 tests)
r/timefork/    governance sandbox realm (35 tests)
gnowork.toml   deploy key and Onyx RPC configuration
```

## License

MIT — see [`LICENSE`](LICENSE).

# TimeFork — improved Gnome Tavern submission (v7)

**Live realm (Onyx testnet):**
https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7

**Library package path:** `gno.land/p/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/statediff/v3`

**Repository:** https://github.com/NSEVEjk0/timefork
**Tests:** 51 passing (`gno test ./...`)

TimeFork is a copy-on-write state-diff engine for Gno.land: a signer previews a
governance action against shadow forks, sees the exact red/green diff, and only
then commits. v7 closes the gap between "a proposal was previewed" and "the
signer approved the change that is about to execute."

## What changed in v7

- **Votes name the preview digest.** `Vote(id, digest, yes)` refuses a vote for
  any digest other than the live preview. A vote is no longer tied to a
  proposal ID alone.
- **A changed preview clears approvals.** `PreviewProposal` snapshots the
  eligible signers, a quorum (majority), and a voting deadline. If a re-preview
  produces a different diff, the digest changes and every earlier vote is
  cleared; execution cannot proceed on the old approval.
- **Quorum plus deadline, not "all signers".** Execution needs the quorum, not
  every current signer. An under-quorum proposal becomes rejectable after its
  deadline, so one offline signer cannot hold it open forever.
- **Signer snapshot validation.** Execution fails if the live signer set changed
  since the preview, and a rotation that would remove every signer is refused.
- **A policy with visible consequences.** A transfer moves funds from
  `treasury/main` to a `treasury/<name>` destination and is checked against
  `params/spend_limit`. Lowering the limit, then attempting a payout above it,
  produces an on-chain `REFUSED — amount exceeds the spending limit` page and a
  rejected execution.

## On-chain proof (three independent signer keys)

| Step | Proposal | Result |
| --- | --- | --- |
| Add signer B | [1](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/1) | Executed |
| Add signer C | [2](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/2) | Executed with two votes |
| Lower spend limit to 1000 | [3](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/3) | Executed with two of three signers |
| Payout 500 | [4](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/4) | Executed by two separate wallets; `main 100000 → 99500`, `vendor 0 → 500` |
| Payout 5000 | [5](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/5) | `REFUSED`; execution ended `REJECTED` |
| Re-preview after state change | [6](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/6) | Digest changed, first vote cleared, fresh approval required, then executed |

Every transaction hash is linked in the repository README's **Live proof**
table. Final state: `treasury/main 89800`, `treasury/vendor 700`,
`params/spend_limit 1000`, three signers.

## Verify without trusting us

```sh
# Rendered proposal page straight from chain
gnokey query vm/qrender \
  -data 'gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/5' \
  -remote https://rpc.onyx.testnets.gno.land:443

# The digest a voter must name
gnokey query vm/qeval \
  -data 'gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7.PreviewDigest(5)' \
  -remote https://rpc.onyx.testnets.gno.land:443

# Local suite
cd timefork && gno test ./...
```

## Mainnet status

The Onyx testnet deployment is live and the submission was produced from the
same source. The mainnet deploy key has not received GNOT, so a mainnet realm is
not yet deployed; if the second batch allocates GNOT, the same key will deploy
`gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7` on
`gnoland-1` and this entry will be updated with the mainnet gnoweb link.

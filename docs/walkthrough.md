# TimeFork — on-chain walkthrough (v7, Onyx)

**Mainnet deployment link:** https://gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7
**Mainnet realm and package path:** `gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7`
**Onyx testnet realm:** https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7

The sandbox is a real realm with three independent signer keys. Every state
change below is an on-chain transaction; the proposal pages show the digest,
eligible signers, quorum, votes and the final diff.

## What the demo proves

1. **Two independent wallets approve and execute a payout.** Their keys are
   separate accounts; each vote names the preview digest.
2. **Quorum is a majority, not every signer.** The three-signer realm executes a
   proposal with two votes.
3. **The policy has a visible consequence.** The realm lowers its spending limit
   to 1,000, a compliant 500 payout executes, and a 5,000 payout is refused.
4. **A changed preview kills the old approval.** Re-previewing after a state
   change produces a new digest and clears the earlier vote; the proposal can
   only execute after fresh approval.

## The flow

| Step | Proposal | What to look at |
| --- | --- | --- |
| Add signer B | [1](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/1) | Rotation diff under `signers/` |
| Add signer C | [2](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/2) | Two votes, quorum 2 of 2 |
| Lower the limit | [3](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/3) | `params/spend_limit 50000 → 1000`; two of three signers execute |
| Payout 500 | [4](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/4) | `treasury/main 100000 → 99500`, `treasury/vendor 0 → 500`; two separate keys approved |
| Payout 5000 | [5](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/5) | **REFUSED — amount exceeds the spending limit**; execution ended rejected |
| Re-preview | [6](https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/6) | A second preview changed the digest, reset the vote count, and required fresh approval |

Every write above is a linked on-chain transaction in the README's
**Live proof** table. Final state: `treasury/main 89800`,
`treasury/vendor 700`, `params/spend_limit 1000`, three signers.

## Reproduce it

```sh
# Read the index and a proposal page straight from chain
gnokey query vm/qrender \
  -data 'gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7:proposal/6' \
  -remote https://rpc.onyx.testnets.gno.land:443

# The digest a voter must name
gnokey query vm/qeval \
  -data 'gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v7.PreviewDigest(6)' \
  -remote https://rpc.onyx.testnets.gno.land:443

# Local suite: 51 tests
cd timefork && gno test ./...
```

Voting signature:

```go
PreviewProposal(cur, 6)                     // snapshots signers, quorum, deadline, digest
digest := PreviewDigest(6)                  // canonical, length-prefixed diff digest
Vote(cur, 6, digest, true)                  // a vote names the exact preview
Execute(cur, 6)                             // quorum + unchanged signers + unchanged diff
```

A proposal that has not been previewed cannot be voted on. A changed diff clears
all votes. An under-quorum proposal becomes rejectable after its deadline, so an
offline signer cannot hold it open forever. A transfer above
`params/spend_limit` is recorded as `REFUSED` and cannot execute.

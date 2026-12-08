# TimeFork — two-minute demo script

**Setup:** open the live realm and the repository side by side.

https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v6

Rendered film: https://shotstack-studio.vercel.app/final/TimeFork-Demo.mp4

## 0:00–0:20 — The problem

- Gno governance executes directly against live state.
- A treasury drain and a harmless parameter change look identical when you sign.
- Show the live index: treasury main/dev, signers, proposals.

## 0:20–0:50 — Propose a hostile action

- Open `$help` and call `ProposeTransfer("Treasury drain attempt", "treasury/main", "99500")`.
- Point out that the proposal alone changes nothing.
- Call `PreviewProposal(1)`.
- Open the proposal page: the red/green diff shows `treasury/main 100000 → 99500`, scoped to the treasury tree. Live balances are unchanged.

## 0:50–1:20 — Vote and execute

- As a signer, `Vote(1, true)`; quorum is a majority of current signers.
- `Execute(1)`; the index now shows 99500. The preview is what the signer approved.
- Show the guard paths: executing without a preview fails; a second vote fails; a stale preview cannot be reused after state changes.

## 1:20–1:50 — The library

- Show `p/statediff`: an overlay in one line, `ComputeDiff`, then `Commit`.
- Run `gno test ./...` in the repo: 44 tests across the library and realm.
- Explain the adversarial history: v1 was attacked, eight issues fixed, v4 live.

## 1:50–2:00 — Close

- TimeFork gives Gno the missing primitive: see the exact state change before you vote.
- Live realm and public repo on screen; MIT licensed.

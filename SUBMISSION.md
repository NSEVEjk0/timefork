# TimeFork — Gnome Tavern submission

**Event:** Gnome Tavern Hackathon (DoraHacks) · $20,000 GNOT pool · deadline December 18, 2026, 01:00 UTC
**Entry:** TimeFork — copy-on-write state-diff preview engine for Gno.land
**Landing page:** https://timefork-site.vercel.app
**Live realm:** https://gnoweb.onyx.testnets.gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v6
**Previewed proposals:** `/v6:proposal/1` (treasury drain), `/v6:proposal/2` (fee), `/v6:proposal/3` (dev grant)
**Repository:** https://github.com/NSEVEjk0/timefork
**Demo film:** https://shotstack-studio.vercel.app/final/TimeFork-Demo.mp4 (1:41)

## What is new

Everything: the `statediff` library, the `timefork` realm, the adversarial test suite, and the Onyx deployment were built during the hackathon window. Dependencies are the Gno standard library and the public `avl`/`sanitize` packages.

## Judging map

| Criterion (weight) | Where to look |
| --- | --- |
| Technical quality (40%) | `p/statediff` — CoW overlay, maintained size counter, diff model, 16 unit tests; 27 realm tests including auth, quorum, stale-preview and last-signer guards |
| Creativity / user appeal / demo (60%) | Live realm: propose a treasury drain, preview the exact red/green diff, vote, execute; nothing touches live state until the preview is approved |
| Ecosystem integration | The library is a three-line wrapper any Gno realm can adopt; `gnodev local p/statediff r/timefork` runs the full stack locally |

## Live evidence

Deployed versions on Onyx (chain `onyx-1`):

- `gno.land/p/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/statediff/v3`
- `gno.land/r/g1gjt893waecpsx3x75rc5h86r0sug6hgdcasn5w/timefork/v6`

v1 was intentionally attacked before release; nine issues were confirmed and fixed across v2–v6 (caller spoofing, instant-kill execution, tie handling, scoped action routing, unscoped treasury keys). The v6 end-to-end test covered Init → Propose → Preview (CoW diff, live untouched) → Vote → Execute → index update, plus reject paths and guard failures.

## Deploy (PA namespace)

```sh
# package
gnokey maketx addpkg timefork-deploy \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -pkgdir /tmp/deploy-timefork/p/statediff \
  -pkgpath gno.land/p/<PA-address>/statediff/vN \
  -gas-fee 1000000ugnot -gas-wanted 20000000 -insecure-password-stdin

# realm (imports the deployed package path)
gnokey maketx addpkg timefork-deploy \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -pkgdir /tmp/deploy-timefork/r/timefork \
  -pkgpath gno.land/r/<PA-address>/timefork/vN \
  -gas-fee 1000000ugnot -gas-wanted 20000000 -insecure-password-stdin
```

Public packages are immutable: a fixed version ships under a new `vN` path rather than mutating the old one.

## Demo

The two-minute walkthrough script is in [`DEMO.md`](DEMO.md). It shows a treasury-drain proposal being previewed as an exact state diff, voted on, and executed — with the reject path and guards shown as well.

## Honest limitations

- The sandbox realm is a demonstration surface; the library is the reusable product.
- Gnoweb renders markdown, not a custom app shell; the UX is deliberately native to Gno.
- The live realm is deployed under a personal namespace because top-level namespaces are GovDAO-gated.
- Not audited beyond the adversarial test suite; treat v4 as a testnet reference.

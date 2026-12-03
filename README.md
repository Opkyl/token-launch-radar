# Token Radar — model "radar-2"

A token launch radar for the make.fun bounty "Build the best token launch radar".
It reads the sealed DefiLlama snapshot (758 protocols as of 2026-11-14), ranks the
protocols that record no token by what their launch would be worth, and gives every
row a concrete 7-step farm plan.

## The model

Implied value follows only from the snapshot's own figures:

```
implied = round(tvl_usd x category_multiple
  x (1 + clamp(change_7d, -50, 100) / 100 x 0.6)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + min(chains, 10) x 0.015))
```

The category multiple is the key improvement over a flat multiple: for each category
it is the median mcap/TVL of the snapshot's own tokenized protocols in that category
(at least 3 comps), otherwise the global median over all tokenized protocols
(0.1689 here), clamped to [0.05, 2.0]. A lending protocol is not priced like a bridge.

The board covers the full 40-protocol watchlist plus 138 genuine pre-token protocols
below the $50M floor (178 rows). Pre-token protocols above the floor that the
watchlist leaves out are left out too, because the house's rule uses parentProtocol,
which the snapshot does not carry. The live-token view shows the top 24 tokenized
protocols by market cap with their mcap/TVL ratio — the market's own pricing.

## How to run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Node 22, standard library only, deterministic: two runs write identical bytes.
The program writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and
`dossier.json` into the output directory.

Built by Zou Yong.

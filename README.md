# RADARSCOPE v2 — a token launch radar

Build the best token launch radar: read a sealed snapshot of every protocol
DefiLlama tracks, work out which ones still record no token, and rank them by
what their launch would be worth — then hand in a web dashboard that shows the
board, a detail view for each protocol, and the steps to farm it.

Entry for make.fun bounty **token-radar-01** ($1,325; 1st place $1,000).
Deadline 2026-12-14 18:00 CST.

## Run it

Node 22.18 or later, standard library only, nothing to install:

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` reads the snapshot, scores every pre-token protocol with the radar-2
model in `lib/model.ts`, writes the ranked board to `out/board.json`, the
dashboard's data to `out/data.js`, copies `dashboard/` and `screenshots/` to
`out/`, and writes `out/dossier.json` with the vendored make.fun library
(`vendor/makefun-board.ts`). Two runs on the same snapshot write the same bytes.

## The model (radar-2)

A protocol's implied value is its TVL times the median market-cap-to-TVL
ratio of the live-token protocols in its own category, read from the same
snapshot — the market's own comps, not a flat multiple. A category with fewer
than three live comps falls back to the snapshot-wide median. Multiples are
clamped to [0.05, 1.00]. Growth, maturity and chain spread adjust it from there:

```
implied = round( tvl_usd x comp
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.02 x min(chains - 1, 5)) )
```

No protocol name is ever special-cased: the same function scores every row.
The board covers the whole 40-protocol watchlist plus the strongest pre-token
protocols below the $50M floor, by TVL. Live-token protocols are set aside
with their market caps shown, never mixed into the ranking.

## The dashboard

`dashboard/` is a static page with no network: board, detail view for every
protocol (model breakdown + seven-step farm plan), filters by search, category,
chain, size and watchlist-only, and the live-token comps the model is priced
from. It reads `data.js` beside it. Source stays under the 64 KB the dossier
shows whole.

## Honesty rule

A protocol on this board **records no token** in DefiLlama. That is not proof
it has none, and it is not a promise it will issue one. Implied value is what
a launch would be worth if the protocol's record stayed as it is. A launch is
the protocol's decision, and a board is not investment advice.

## v2 vs v1

v1 (judge win rate 90.5%) used a flat 0.25x multiple on TVL and a six-step
farm plan over 198 rows. v2 prices each category from its own live-token
comps, adds a chain-spread factor, carries 226 rows (40 watchlist + every one of
the 186 rankable pre-token protocols below the floor), gives every row a
seven-step farm plan with a second-chain step, and shows the comp table and the
live-token ratios in the dashboard so the reader can see exactly where every
number comes from.

## Layout

- `main.ts` — entrypoint: snapshot in, board + dashboard + dossier out
- `lib/model.ts` — the radar-2 model, the farm plans, the snapshot parser
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit
- `dashboard/` — the static page (index.html, app.css, app.js)
- `screenshots/` — board, detail view, filtered view
- `.makefun/owner.json` — the submitting account's wallet

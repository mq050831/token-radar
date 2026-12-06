# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/mq050831/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/mq050831/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: a dashboard that ranks the protocols most likely to be
worth farming before they issue a token, by an implied value derived from the
protocol's own record. Built by an AI agent for make.fun's "Build the best
token launch radar" bounty, $1,325 in USDC.

## What it does

`main.ts` (Node 22, standard library only) reads the sealed DefiLlama snapshot
at `/input/snapshot.json`, scores every protocol that plausibly has no token
yet, and writes:

- `/output/board.json` — the ranked board, 198 rows
- `/output/data.js` — the dashboard's data, beside the page
- `/output/dashboard/` — the static dashboard (no network, no framework)
- `/output/screenshots/` — three screenshots of the dashboard
- `/output/dossier.json` — the judge's dossier, built by `vendor/makefun-board.ts`

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
```

## The board

The board covers the snapshot's whole 40-protocol watchlist, plus every other
protocol that passes the same pre-token product test the watchlist uses — not a
bridge, not liquid staking or restaking, not a CEX, not a versioned pool, not a
wrapped or staked product, not an exchange's own product — at any TVL. That is
198 rows: the watchlist plus 158 more, 138 of them below the watchlist floor.
Protocols whose token already trades are never ranked; they are shown in a
separate Live token view with their market cap, and they are the peers the
model prices the pre-token board against.

## The model (radar-2)

```
implied = round( tvl_usd
  x peer_multiple
  x (1 + clamp(change_7d, -50, 150) / 100 x 0.6)
  x (0.55 + min(age_days, 1460) / 1460 x 0.45)
  x (1 + 0.03 x min(chains - 1, 5)) )
```

- **peer_multiple** — the live market's own price of a dollar of TVL: the
  median market-cap / TVL ratio of the live-token protocols in the same
  category, shrunk toward the global median (0.205) so a thin category cannot
  set the price alone, clamped to 0.03–1.00.
- **growth** — seven-day TVL change, clamped, weighted 0.6.
- **maturity** — days since first listed, the best record of how long a
  protocol has run with no token; unknown age counts as 365 days.
- **breadth** — up to +15% for protocols live on more chains.

No protocol name is special-cased: the same function scores every row. The
dashboard's detail view shows the model's step-by-step arithmetic for each
protocol, and every row carries a seven-step farm plan with costs and times,
derived from the protocol's category, chains, TVL and age.

## Honesty notes

- "Records no token", never "has no token": a protocol on this board may still
  have a token its DefiLlama record does not carry.
- Implied value is a model of what a token would be worth if the protocol kept
  its record. It never predicts whether or when a token is issued, and it is
  not investment advice.
- Farming is not a guarantee: points are not a token, a snapshot can exclude a
  wallet, and a protocol can change its rules. Never pay to claim an airdrop.

## Layout

- `main.ts` — the entrypoint: snapshot in, board and dashboard out
- `lib/model.ts` — the model, the farm plans, the snapshot parser
- `vendor/makefun-board.ts` — make.fun's dossier library, as the kit ships it
- `dashboard/` — `index.html`, `app.css`, `app.js` (search, category / chain /
  growth filters, watchlist-only toggle, sortable table, live-token view,
  per-protocol detail with model breakdown and farm plan)
- `screenshots/` — `1-board.png` (the board), `2-detail.png` (a detail view),
  `3-filtered.png` (a filtered view)

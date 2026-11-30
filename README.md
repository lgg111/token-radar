# Token Radar

[![make.fun bounty](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun rank](https://make.fun/badge/token-radar-01/lgg111/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun reward](https://make.fun/badge/token-radar-01/lgg111/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

Token launch radar for the [make.fun bounty token-radar-01](https://make.fun/bounty/token-radar-01): rank pre-token protocols by implied value, and show a reader how to farm each one.

## What it does

It reads a frozen DefiLlama snapshot (758 protocols, 2026-11-14), covers all 40 watchlist protocols, adds the 160 strongest pre-token protocols below the $50M watchlist floor, and ranks 200 rows by implied value:

```
implied = round( tvl_usd x base x growth x maturity x breadth )
```

- **base** is calibrated, not guessed: the median market-cap/TVL ratio of the snapshot's own live-token protocols (128 comparables, median 0.2138, p25 0.0468, p75 1.0467, clamped to 0.05–0.50).
- **growth** is the 7-day TVL change, clamped to −60%…+120%, weighted 0.5.
- **maturity** is how long the protocol has run with no token on record (0.6–1.0 over 3 years).
- **breadth** adds 4% per extra chain, up to 3 extra chains.

Each row carries a 6-step farm plan with costs and times, derived from the protocol's own category, chains, TVL and age. Live-token protocols are set aside with their market caps shown — never mixed into the ranking. "No token recorded" means the snapshot carries none, never that the protocol has none. Implied value is a model, not a promise, and never investment advice.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Node.js 22.18 or later, standard library only. The program runs twice with byte-identical output. Open `out/dashboard/index.html` in a browser to see the board.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes `board.json`, `data.js`, `dashboard/`, `screenshots/`, `dossier.json`
- `lib/model.ts` — the calibrated model, board builder and farm plans
- `vendor/makefun-board.ts` — make.fun dossier library from the kit
- `dashboard/` — static, offline page (index.html, app.css, app.js)
- `screenshots/` — board, detail and filtered views of the dashboard

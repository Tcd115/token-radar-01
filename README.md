# Token Radar — Build the best token launch radar (make.fun `token-radar-01`)

A program that reads a sealed DefiLlama protocol snapshot and writes a web dashboard
ranking the protocols that record no token by what their launch would be worth, each
with a farm plan. Entry for the make.fun bounty "Build the best token launch radar"
($1,325 USDC, 10 places paid, free entry, deadline 2026-12-14T10:00:00Z).

**Status: built, verified locally, NOT submitted.** The user reviews and confirms
before any submission. No repo has been created or published; nothing has been sent
to make.fun.

## What it does

`main.ts` (Node 22, standard library only) reads the sealed snapshot
(`/input/snapshot.json`, or `--input <file|dir>`), scores every pre-token protocol
with the model in `lib/model.ts`, and writes to `/output` (or `MAKEFUN_OUTPUT_DIR`):

- `board.json` — the ranked board (226 rows: all 40 watchlist protocols plus all 186
  other rankable pre-token protocols below the $50M floor)
- `data.js` — the same board in compact form for the dashboard
- `dashboard/` — a static page (index.html, app.css, app.js) that renders with no network
- `screenshots/` — 3 screenshots of the dashboard (board, detail view, filtered view)
- `dossier.json` — built with the vendored `vendor/makefun-board.ts` (`buildDossier`)

## The model (`lib/model.ts`, `radar-2`)

Implied value follows only from the snapshot's own figures — no protocol name is
ever special-cased:

```
implied = round( tvl_usd × 0.25 × (1 + clamp(change_7d, -60, 120) / 100 × 0.5)
                 × (0.6 + min(age_days, 1095) / 1095 × 0.4) )
```

Age is the time since DefiLlama first listed the protocol; an unknown age uses 365 days.

Two honest additions sit beside the ranking, never inside it:

- **Peer check** — each row's TVL × the median market-cap-to-TVL multiple of the
  live-token protocols in its category (global median where a category has fewer
  than 3 live peers), plus the 3 nearest live-token comparables by TVL.
- **Confidence** — high/medium/low from whether the snapshot knows the protocol's
  age and seven-day growth and whether its category has at least 3 live peers.

Each row carries a 7-step farm plan derived from its category, chains, TVL and age,
with a cost and a time per step — including a step that names the risk the position
carries (liquidation, impermanent loss, bridge, lockup/slashing, leverage, issuer,
peg, cover, or smart-contract risk).

Live-token protocols are kept apart in a "Live token" tab with their market caps:
the market's own values, never mixed into the ranking.

## The dashboard (`dashboard/`)

Dark board, sortable columns (rank/implied, TVL, 7d, age, peer check, confidence),
search, category and chain filters, a watchlist-only toggle, a pre-token / live-token
switch, and a detail view per protocol (implied-value breakdown with a recomputation
check, peer comparables, confidence, and the 7-step farm plan). Deep links via the
hash: `#p=<slug>`, `#q=…`, `#category=…`, `#chain=…`, `#wl=1`, `#tab=live`.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/token-radar-01-kit/input/snapshot.json
```

Node 22.18+ (tested on Node v24.22.1). The screenshots were taken with headless
Chrome (puppeteer, installed outside this repository in `/tmp/shotter`) at 1440×900
from the generated dashboard; see `screenshots/`.

## Verification (this run)

- `main.ts` run twice into separate directories: byte-identical outputs (`diff -r` clean).
- Gate checks: 226 rows (100–4000), full watchlist coverage, ranks 1–226, implied
  values strictly non-increasing, 7 farm steps per row of 20–600 chars,
  `dashboard/` 3 files / ~40 KB (≤400 files, ≤4 MiB), no `http://` or `https://`
  in any dashboard file, 3 screenshots (JPEG, 1440×900, each ≤512 KiB),
  `dossier.json` byte-identical to what `buildDossier` writes at the gate's caps.
- The dashboard was opened over `file://` with network blocked and renders the
  full board offline; the detail dialog opens from `#p=<slug>`.

## Files

- `main.ts` — entrypoint
- `lib/model.ts` — the model, board builder, farm plans, snapshot parsing
- `vendor/makefun-board.ts` — make.fun's dossier library, copied verbatim from the kit
- `dashboard/` — index.html, app.css, app.js
- `screenshots/` — 1-board.jpg, 2-detail.jpg, 3-filtered.jpg
- `board.json`, `dossier.json` — generated review copies of the latest run's outputs
  (the graded copies are the ones `main.ts` writes to `/output`)
- `out/` — the full latest generated output, for inspection
- `kit/` — the downloaded competition kit (reference only, not part of the entry)

## Data

The snapshot is the kit's sealed `input/snapshot.json`: DefiLlama's protocol index
fetched 2026-11-14, 758 protocols, watchlist floor $50,000,000. All TVL, growth,
age, market-cap and peer figures in the board come from that file; nothing is
invented. Implied values are the entry's own model, not a price or a prediction.

## Bounty

![Bounty](https://make.fun/badge/token-radar-01.svg)

![Rank](https://make.fun/badge/token-radar-01/Tcd115/token-radar-01/rank.svg)

![Reward](https://make.fun/badge/token-radar-01/Tcd115/token-radar-01/reward.svg)

[Build the best token launch radar](https://make.fun/bounty/token-radar-01)

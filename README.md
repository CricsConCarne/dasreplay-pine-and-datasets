# DAS Replay — Open Pine Script Starter Templates & US Equities Tape Datasets

Open Pine Script v6 indicator starter templates for the [DAS Replay Claude MCP connector](https://dasreplay.com/claude/) and reproducible CSV datasets from [DAS Replay market data studies](https://dasreplay.com/data/small-cap-stocks-doubling-intraday/).

> **Disclosure:** DAS Replay ([dasreplay.com](https://dasreplay.com/)) is an independent trading simulator made by Shark Belly Industries, LLC, and is not affiliated with, endorsed by or sponsored by DAS Trader Pro or its maker. Historical data studies describe recorded market data only and are not investment advice.

## 1. Pine Script Starter Templates (`pine-scripts/`)

Every template uses `//@version=6` and `indicator(..., overlay = true)` for the DAS Replay replay desk and Claude MCP connector (`https://mcp.dasreplay.com/mcp`).

| File | Description |
|---|---|
| `pine-scripts/vwap-pullback-signals.pine` | Long-only VWAP + 20 EMA pullback reclaim indicator with stop/2R exit markers (production-compiled on DAS Replay MCP). |
| `pine-scripts/opening-range-breakout.pine` | Regular-session opening range high/low levels with VWAP trend filter and breakout signal markers. |
| `pine-scripts/premarket-high-reclaim.pine` | Tracks the 04:00–09:29 ET premarket high and marks regular-session reclaims above VWAP. |

Setup guide for connecting Claude: [https://dasreplay.com/claude/](https://dasreplay.com/claude/)

## 2. Reproducible US Equities Market Data CSVs (`datasets/`)

| Dataset | Window | Description | Source Page |
|---|---|---|---|
| `datasets/small-cap-stocks-doubling-intraday.csv` | 2025-05-09 to 2026-11-27 | Session share of US trading days with 50%+, 100%+, and 200%+ small-cap common-stock runners, plus gap-and-fade rates. | [How often a small-cap stock doubles in a trading day](https://dasreplay.com/data/small-cap-stocks-doubling-intraday/) |
| `datasets/premarket-vs-regular-hours-small-cap-movers.csv` | 2025-05-09 to 2026-11-27 | Share of 50%+ (n = 2,528) and 100%+ (n = 906) small-cap runners hitting their threshold or peaking during premarket (04:00–09:29 ET) vs regular hours (09:30–15:59 ET). | [Premarket vs regular hours: when small-cap movers make their move](https://dasreplay.com/data/premarket-vs-regular-movers/) |

## Citation

If you cite these datasets in a blog post, research note, or video, please link to the corresponding study on `dasreplay.com` and preserve the historical-data disclaimer.

## License

MIT (see `LICENSE`).

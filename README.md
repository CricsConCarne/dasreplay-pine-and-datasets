# DAS Replay — Open Pine Script Starter Templates & US Equities Tape Datasets

DAS Replay runs an MCP server for Claude to backtest Pine Script on historical US stock tick data. This repo holds open Pine Script v6 indicator starter templates for the [DAS Replay Claude MCP connector](https://dasreplay.com/claude/) and reproducible CSV datasets from [DAS Replay market data studies](https://dasreplay.com/data/small-cap-stocks-doubling-intraday/).

> **Disclosure:** DAS Replay is an independent trading simulator made by Shark Belly Industries, LLC, and is not affiliated with, endorsed by or sponsored by DAS Trader Pro or its maker. Website: [dasreplay.com](https://dasreplay.com/). Historical data studies describe recorded market data only and are not investment advice.

## 1. Pine Script Templates (`pine-scripts/`)

### Starter templates

Every template uses `//@version=6` and `indicator(..., overlay = true)` for the DAS Replay replay desk and Claude MCP connector (`https://mcp.dasreplay.com/mcp`).

| File | Description |
|---|---|
| `pine-scripts/vwap-pullback-signals.pine` | Long-only VWAP + 20 EMA pullback reclaim indicator with stop/2R exit markers (production-compiled on DAS Replay MCP). |
| `pine-scripts/opening-range-breakout.pine` | Regular-session opening range high/low levels with VWAP trend filter and breakout signal markers. |
| `pine-scripts/premarket-high-reclaim.pine` | Tracks the 04:00–09:29 ET premarket high and marks regular-session reclaims above VWAP. |

### Advanced scripts (`pine-scripts/advanced/`)

Original, MIT-licensed Pine Script v6 indicators. Each file opens with a docblock: what it draws, its inputs, and what it needs. Seven are standard Pine v6 and run on TradingView too; `orderflow-cvd-divergence.pine` reads DAS Replay's `flow.*` order-flow namespace and needs Orderflow mode.

| File | What it draws |
|---|---|
| `pine-scripts/advanced/fvg-liquidity-sweeps.pine` | Three-bar fair value gaps as boxes that shrink as price trades into them and disappear once filled, plus liquidity sweeps (a wick through the last swing high/low that closes back inside). |
| `pine-scripts/advanced/market-structure-bos-choch.pine` | Pivot-based Break of Structure / Change of Character lines and labels, with order blocks that turn grey when mitigated and are removed when invalidated. |
| `pine-scripts/advanced/anchored-vwap-bands.pine` | VWAP anchored to the session, the 09:30 open, or a chosen time of day, with 1σ / 2σ / 3σ volume-weighted bands and shaded zones. |
| `pine-scripts/advanced/session-volume-profile.pine` | The current session's volume-at-price histogram with Point of Control, Value Area High and Value Area Low. Full day or regular hours only. |
| `pine-scripts/advanced/orderflow-cvd-divergence.pine` | **DAS Replay only (`flow.*`).** Cumulative volume delta or per-bar delta, with price-vs-CVD divergences at swing pivots. Needs Orderflow mode; reads `na` elsewhere. |
| `pine-scripts/advanced/mtf-ema-cloud-atr-stop.pine` | Higher-timeframe EMA cloud (same symbol, non-repainting) and an ATR Chandelier trailing stop with flip markers. |
| `pine-scripts/advanced/rvol-hod-breakout-overlay.pine` | Running high of day, relative-volume spike bars, and closes above the prior HOD, marked separately when they come on a volume spike. |
| `pine-scripts/advanced/key-levels-suite.pine` | Premarket high/low (04:00–09:29 ET), prior day high/low/close, and two opening ranges (5 and 15 minutes by default), as lines with labels. |

DAS Replay runs `request.security` on the chart's own symbol only, and caps drawing objects; every script here stays inside both limits. Alerts are exposed as `alertcondition()` calls.

Setup guide for connecting Claude: [https://dasreplay.com/claude/](https://dasreplay.com/claude/)

## 2. Reproducible US Equities Market Data CSVs (`datasets/`)

| Dataset | Window | Description | Source Page |
|---|---|---|---|
| `datasets/small-cap-stocks-doubling-intraday.csv` | 2025-05-09 to 2026-11-27 | Session share of US trading days with 50%+, 100%+, and 200%+ small-cap common-stock runners, plus gap-and-fade rates. | [How often a small-cap stock doubles in a trading day](https://dasreplay.com/data/small-cap-stocks-doubling-intraday/) |
| `datasets/premarket-vs-regular-hours-small-cap-movers.csv` | 2025-05-09 to 2026-11-27 | Share of 50%+ (n = 2,528) and 100%+ (n = 906) small-cap runners hitting their threshold or peaking during premarket (04:00–09:29 ET) vs regular hours (09:30–15:59 ET). | [Premarket vs regular hours: when small-cap movers make their move](https://dasreplay.com/data/premarket-vs-regular-movers/) |
| `datasets/day-trading-slippage-by-latency.csv` | 2026-06-09 to 2026-11-10 | Simulated small-cap vs large-cap arrival slippage, book-walking spillover, and in-flight NBBO drift across Retail (180ms), Direct-Access (120ms), and Colo-Pro (30ms) latency profiles (2,430 fills). | [Day trading slippage by latency: small-cap vs large-cap fills](https://dasreplay.com/data/day-trading-slippage-by-latency/) |

## Citation

If you cite these datasets in a blog post, research note, or video, please link to the corresponding study on `dasreplay.com` and preserve the historical-data disclaimer.

## License

MIT (see `LICENSE`).

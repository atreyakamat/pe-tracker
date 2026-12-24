# pe-tracker

> New here or picking this up later? Read [HANDOVER.md](HANDOVER.md): what was built, how it runs, known issues and next steps.

Tells you when Indian equity indices are cheap vs their own history, and how they compare, for SIP top-ups.

- **Daily job** (GitHub Actions, weekdays 18:00 IST): fetch PE/PB/yield for every index, compare to the last 10 years, alert by GitHub issue (Telegram optional).
- **Dashboard** (Next.js, static, Netlify): per-index PE chart with buy/expensive bands, distance-from-median, distribution, data table; plus a **Compare** page (ranking, relative valuation, correlation, plain-language read-out).

## Indices

Defined in `tracker/indices.py`: Nifty 50, Nifty Next 50, Nifty 100, Nifty 500, Nifty Midcap 150, Nifty Smallcap 250, Nifty Bank, Nifty IT. Add one there and it flows through fetch, signal, compare, alerts and the UI.
Sensex is not included: BSE has no stable PE-history endpoint, and it overlaps Nifty 50 heavily.

## Compare and inference

All rule-based statistics on valuation history, not price forecasts (`tracker/compare.py`):

- **Valuation score** (0-100, lower is cheaper): mean of PE percentile, PB percentile and inverted dividend-yield percentile.
- **Relative valuation:** PE premium/discount of Midcap, Smallcap, Nifty 500, Bank and IT over Nifty 50, and where that gap sits in its own 10-year history.
- **Correlation** of daily PE changes (3y), which shows which indices actually diversify valuation risk.
- **Insights:** cheapest/richest, who is in the BUY zone, unusually high/low relative gaps.

Index PE methods differ slightly, so cross-index comparisons are approximate.

## The rule

Percentile of today's PE within the last 10 years of daily PE:

| Percentile | Zone | Meaning |
|---|---|---|
| ≤ 25 | BUY | Cheap vs history. Add beyond your regular SIP. |
| 25 to 75 | NEUTRAL | Keep the regular SIP. |
| ≥ 75 | EXPENSIVE | Keep the SIP, skip extra lump sums. |

Thresholds live in `tracker/signal.py` (and are mirrored in `dashboard/lib/stats.ts`, keep them in sync).
Signal only, not financial advice. Valuation can stay cheap or rich for years.

## Alerts

One digest message (not one per index) when: any index changes zone, a core index (Nifty 50, Nifty 500) is in its BUY zone (daily reminder), any fetch fails (so stale data never looks like "no signal"), or every Monday as a weekly summary. Otherwise it stays quiet.

## Setup

1. Actions → "Daily PE check" → Run workflow with **backfill** ticked (loads ~12 years of history), and **always_notify** ticked to test alerts. Alerts open a GitHub issue labelled `market-alert`, so no secrets are needed.
2. Netlify: new site from this repo. `netlify.toml` already sets base `dashboard`, build `npm run build`, publish `out`. Each daily data commit triggers a rebuild.

To also get alerts on Telegram (optional): create a bot with @BotFather, send it a message, find your chat id (`https://api.telegram.org/bot<TOKEN>/getUpdates`), then add `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` under Settings → Secrets and variables → Actions.

## Local

```bash
pip install -r requirements.txt
python -m pytest -q
python -m tracker.run demo          # SYNTHETIC data in data/demo/ to preview the UI (git-ignored)
python -m tracker.run backfill --only nifty50,midcap150   # backfill selected indices
python -m tracker.run probe        # test one live fetch from each source and print what came back
cd dashboard && npm install && npm run dev
```

`python -m tracker.run backfill` and `daily` need network access to niftyindices.com.

## Data sources (read this)

There is no official public PE API. This uses the niftyindices.com historical PE/PB/dividend-yield endpoint (`/BackPage/getpepbHistoricaldataDBtoString`), which is what stored history comes from. It is unofficial and can change or block cloud IPs. The NSE `allIndices` endpoint is only used by `python -m tracker.run probe` as a live check, never for stored history, because during market hours it reports the previous day's PE under today's date.

**Outliers:** when an index's earnings briefly collapse, the published PE spikes (Smallcap 250 once printed 44,711). Days with PE above 3x the window median are excluded from percentiles, bands, charts and comparisons, and indices with 3%+ such days (Midcap 150, Smallcap 250) get a warning mark: lean on PB and dividend yield for those. Raw data is kept as published.

## Hot stocks and SIP planner

- `python -m tracker.run stocks` ranks the Nifty 100 (which contains the Sensex 30) by momentum and volume, and rebuilds the SIP planner. The daily workflow runs it after the PE check. Prices come from Yahoo Finance, constituents from niftyindices. There is no free per-stock PE history, so the ranking says what is hot, not what is cheap.
- Hot score = percentile ranks of 1M return (20%), 3M (30%), 6M (15%), volume surge (15%) and closeness to the 52-week high (20%). "On sale" means 15%+ below the 52-week high.
- The planner never cuts the SIP. It adds extra money from a separate fund when Nifty 50 PE is in the BUY zone and/or Nifty is 10%/20% below its 52-week high. Backtest: the extra money earned about 1 point a year more than a plain SIP, in-sample, over mostly one rising market. Cutting the SIP when expensive lagged plain SIP and is shown as rejected.
- No intraday signals: they need paid real-time data and most retail intraday traders lose money.

## My money, index funds, results calendar and alerts

- **My money** page: enter your stock holdings (Nifty 100) and index-fund units; it shows value, profit/loss, sector allocation, an opportunity-fund log with the current dip levels, and flags holdings that are 15%+ below their high or have results coming up. Everything you type stays in your browser's localStorage — nothing is uploaded. Export/Import gives you a JSON backup.
- **Index funds**: the workflow snapshots all index-fund NAVs from AMFI's official NAVAll.txt into `data/mf.json` daily (browsers cannot call mfapi.in directly, no CORS).
- **Results calendar**: upcoming board meetings for results in the Nifty 100 from NSE's event calendar, into `data/earnings.json`.
- **Alerts without Telegram**: in GitHub Actions, alerts also open a GitHub issue (label `market-alert`) using the built-in token, and GitHub emails the repo owner. Telegram is now optional: if its secrets are missing the run no longer fails. With no channel at all, the digest is only printed in the run log. A SIP-planner alert fires when the extra-buy tier changes.

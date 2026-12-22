# PE Tracker: handover

Written 2026-12-22. It covers what was built, how it runs, what can go wrong, and what to do next. Items marked **(verified)** were checked against the repo and GitHub on this date; everything else comes from the code or the build history.

## TL;DR

- **What it is:** a valuation tracker for Indian equity indices, built to time SIP top-ups. It compares each index's PE against its own last 10 years and says BUY / NEUTRAL / EXPENSIVE. Around that sit a hot-stocks ranking, a SIP planner with a backtest, a private portfolio page, and daily alerts.
- **How it runs:** a GitHub Actions job runs every weekday at 18:00 IST, fetches data, commits it to `main`, and opens a GitHub issue when something needs attention. A static Next.js dashboard on Netlify shows it. No server, no database.
- **Status:** running unattended since 2026-11-12. **(verified)** The latest run succeeded and the data is current to 2026-12-21.
- **Nothing is required from you.** The most useful follow-ups are in section 10, ordered by value. The first is that the alert issues are noisy.

## 1. State on 2026-12-22 (verified)

| Item | State |
|---|---|
| Tests | 77 pass (`python -m pytest -q`) |
| Latest scheduled run | succeeded 2026-12-21; one failure on 2026-12-16 (section 9) |
| Index data | 8 indices, through 2026-12-21, about 12 years of history each |
| Signals | 6 of 8 in the BUY zone: Nifty Bank, Nifty 100, Nifty 50, Nifty Next 50, Nifty IT, Nifty 500. Midcap 150 and Smallcap 250 are NEUTRAL |
| Planner | BUY zone (Nifty 50 PE at about the 13th percentile), Nifty about 2% below its 52-week high. The rule says 1x SIP plus 1x extra |
| Hot stocks | 100 ranked, price data through 2026-12-18 (see the date quirk in section 9) |
| Index funds | 1,418 AMFI index-fund NAVs as of 2026-12-21 |
| Open alert issues | 27, label `market-alert` |
| Repo visibility | **public** |

The backtest figures in the planner move a little every day, so quote them from `data/planner.json`, not from this document.

## 2. What was built

| Area | What it does | Code |
|---|---|---|
| Index valuation | PE, PB and dividend yield for 8 indices; percentile of today's PE against the last 10 years; zone and a composite valuation score | `tracker/signal.py`, `tracker/indices.py` |
| Compare | Ranks indices by valuation score; PE premium over Nifty 50; correlation of daily PE changes; plain-language insights | `tracker/compare.py` |
| Hot stocks | Nifty 100 (which contains the Sensex 30) ranked by momentum and volume; an "on sale" list; sector heat | `tracker/stocks.py` |
| SIP planner | This month's amount, dip levels, and a month-by-month backtest of three strategies | `tracker/planner.py` |
| Index funds | Daily snapshot of all AMFI index-fund NAVs | `tracker/mf.py` |
| Results calendar | Upcoming results dates for Nifty 100 stocks, next 45 days | `tracker/earnings.py` |
| Alerts | GitHub issue (works with no setup) and optional Telegram | `tracker/notify.py`, `tracker/run.py` |
| Dashboard | Five pages: Overview `/`, `/compare`, `/stocks`, `/planner`, `/money` | `dashboard/` |

**My money** (`/money`) is a portfolio tracker for Nifty 100 stocks and index funds. It also holds an "opportunity fund" log. Everything entered is stored in the browser's localStorage, never uploaded and never in this repo, with JSON export and import for backup.

## 3. How it fits together

```
GitHub Actions, weekdays 12:30 UTC (18:00 IST)
  1. pytest                       a failing test stops the job before any data is touched
  2. tracker.run daily            PE data for 8 indices -> data/<index>.json, signals, alerts
  3. tracker.run stocks           hot stocks, planner, index funds, results calendar
  4. commit data/ to main         as "pe-tracker-bot"
                                       |
Netlify builds from main (base dashboard, npm run build, publish out)
  npm run prep copies ../data into public/data, then Next.js exports a static site
```

Manual runs (Actions, Run workflow) offer two inputs: `backfill` (re-download 12 years of history) and `always_notify` (send an alert even if nothing changed).

## 4. The rules

- **Zones:** percentile of today's PE inside the trailing 10-year window. At or below 25 is BUY, at or above 75 is EXPENSIVE, otherwise NEUTRAL (`BUY_PCT`, `EXPENSIVE_PCT` in `signal.py`).
- **Valuation score:** mean of the PE percentile, the PB percentile and 100 minus the dividend-yield percentile. Lower is cheaper.
- **Outliers:** when earnings briefly collapse, published PE spikes (Smallcap 250 once printed 44,711). Days with PE above 3x the window median (`OUTLIER_MULT`) are excluded from percentiles, bands, charts and comparisons. The raw data is kept as published. Indices with 3% or more outlier days get a warning mark in the Compare table. Lean on PB and dividend yield for those (Midcap 150, Smallcap 250).
- **Hot score (0 to 100):** percentile ranks of 1-month return (20%), 3-month (30%), 6-month (15%), volume surge, 10-day versus 60-day average (15%), and closeness to the 52-week high (20%). "On sale" means 15% or more below the 52-week high. This measures momentum, **not value**: there is no free per-stock PE history.
- **SIP planner:** the SIP is never cut. Extra money from a separate opportunity fund is added when Nifty 50 PE is in the BUY zone (+1x SIP) and when Nifty is 10% (+0.5x) or 20% (+1x) below its 52-week high, capped at +2x. The amounts are multiples of `SIP_AMOUNT` in `planner.py`.
- **Planner alerts:** an alert fires only when the extra-buy tier changes. The last tier is stored in `data/planner_state.json`.
- **Daily digest alerts** fire on any of: a zone change in any index, a core index (Nifty 50 or Nifty 500) sitting in BUY, any fetch failure, the Monday weekly digest, or a forced run.

Why "never cut the SIP": the backtest tried cutting it when the market was expensive and the strategy lagged plain SIP, because expensive months did not do worse than average. The "SIP + extra" rule was chosen **after** looking at this same history, so its backtest is in-sample and flatters it, and it covers about one 10-year, mostly rising market. Treat the edge as small and uncertain.

## 5. Data sources and how each fails

| Source | Used for | Notes |
|---|---|---|
| niftyindices.com `POST /BackPage/getpepbHistoricaldataDBtoString` | index PE, PB, yield | Unofficial. Needs a warm-up GET and a single-quoted pseudo-JSON body (`tracker/fetch.py`). The server answered 403 to GitHub's runners on 2026-12-16 |
| niftyindices.com constituent CSV | Nifty 100 list | Official file, stable |
| Yahoo Finance chart API | stock prices and volume, Nifty 50 price | Unofficial. Its daily bar can lag the index data by a day |
| AMFI `NAVAll.txt` | index-fund NAVs | Official daily file |
| NSE `event-calendar` | results dates | Unofficial, needs a cookie from the NSE homepage |
| NSE `allIndices` | `probe` command only | Never used for stored history: during market hours it returns the previous day's PE under today's date |

Failure behaviour:

- **Daily:** failures are collected per index. If every index fails there is an alert and the job exits non-zero. If alerting fails on every configured channel, the stored state is not advanced, so the same alert is retried next run, and the job fails.
- **Stocks step:** more than 20% of stocks failing is an error. The four sub-steps (stocks, planner, funds, earnings) are independent, so one failing does not stop the others. The job still fails at the end if any failed, and the data that did update is still committed.
- **No alert channel configured:** the digest is printed in the run log and the job passes.

## 6. Repo map

```
tracker/           Python, about 1,600 lines
  indices.py       index definitions. Add one here and it flows everywhere
  fetch.py         niftyindices client
  store.py         per-index JSON history in data/
  signal.py        percentile, zones, outlier handling
  compare.py       ranking, relative valuation, correlation, insights
  notify.py        GitHub issue + Telegram, multi-channel send
  stocks.py        universe, Yahoo prices, hot score
  planner.py       SIP rules, backtest, advice
  mf.py            AMFI NAVs
  earnings.py      NSE results calendar
  run.py           CLI: backfill | daily | stocks | publish | probe | demo
tests/             77 tests, network mocked
data/              committed JSON that the dashboard reads (about 1.8 MB)
dashboard/         Next.js 15 static export, Tailwind v4, Recharts, Framer Motion
.github/workflows/daily.yml
netlify.toml
```

`data/demo/` is gitignored and holds synthetic data made by `python -m tracker.run demo`, for UI previews only.

## 7. Run it yourself

```bash
git pull
# dashboard (Node 22, see netlify.toml)
cd dashboard && npm install && npm run dev        # http://localhost:3000

# python side
python -m pip install -r requirements.txt
python -m pytest -q
python -m tracker.run probe                       # live check of the data sources
python -m tracker.run publish                     # rebuild derived JSON, no network, no alerts
```

- `daily` and `stocks` fetch live data and rewrite files in `data/`. Undo with `git checkout data/`. You rarely need them, because the workflow does it and `git pull` brings the result.
- **Do not set `GITHUB_TOKEN` / `GITHUB_REPOSITORY` locally**: the code would then open a real alert issue.
- If `npm install` fails with `EEXIST` in `~/.npm/_cacache`, the npm cache is corrupted, not the project: `npm cache clean --force`, delete `dashboard/node_modules`, install again.
- If `pip` reports "No version is set for shim" you are using mise: set a Python version first (`mise use python@3.12`).

## 8. Operating it

- **Alerts:** the workflow has `issues: write` and uses the built-in `GITHUB_TOKEN`. GitHub emails the repo owner about each new issue, so no extra service is needed.
- **Telegram** is optional. Add repo secrets `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` to turn it on; with them missing the job still passes. Never commit a token. If one is ever pasted somewhere public, revoke it with BotFather and create a new one.
- **Bot commits go straight to `main`.** This was flagged when it was built. If you would rather review data changes, switch the commit step to open a PR.
- **Netlify** builds `dashboard/` from `main`, so each data commit lets it rebuild with fresh data, provided auto-publish on push is on in Netlify.
- **Re-seed history** (rarely needed): Actions, Run workflow, tick `backfill`.
- **Add an index:** one `Index(...)` entry in `tracker/indices.py`, then run `backfill --only <key>`.

## 9. Known issues and risks

1. **Alert noise.** A core index in the BUY zone triggers an alert on every weekday run, so one issue opens per day while Nifty is cheap. There are 27 open and nothing closes them. This is the first thing to fix (section 10).
2. **niftyindices can block GitHub's servers.** On 2026-12-16 the 21:18 UTC run got HTTP 403 "Access Denied" for all 8 indices, the job failed and an extra alert issue (#30) was opened. The next run worked, so it was temporary, but it can come back. The data was not corrupted: failures keep the last stored data.
3. **Unofficial sources.** The niftyindices history endpoint, Yahoo and the NSE calendar can change shape or block without notice. The failure alert and the tests are the safety net; the fix is usually in `fetch.py`, `stocks.py` or `earnings.py`.
4. **Date quirk.** Yahoo's daily bar for a stock can arrive a day after the index data. On 2026-12-21 the stocks file was dated 2026-12-18 while the index data was 2026-12-21. The pages print their as-of date. The planner's Nifty level and drawdown also come from Yahoo, so they can trail the PE date the same way.
5. **Midcap 150 and Smallcap 250 PE are distorted** by earnings collapses. The outlier rule handles the worst of it, but their PE history is the least reliable of the eight.
6. **The backtest is in-sample and covers one market regime** (section 4). It excludes dividends, brokerage and tax.
7. **The hot ranking is momentum only.** A high rank means the market is buying it, not that it is cheap. The "on sale" list can contain stocks that fell for a real reason.
8. **Stale documentation in `README.md`:** the intro still says "send one Telegram digest" (alerts now go to a GitHub issue and optionally Telegram), and the planner section quotes a backtest edge of "about 1 point a year" that has since moved.
9. **Workflow maintenance:** run logs warn that `actions/checkout@v4` and `actions/setup-python@v5` run on the deprecated Node 20 and are being forced onto Node 24. Bump them to current major versions at some point.
10. **Privacy:** the repo is public. `planner.py` and `data/planner.json` contain the monthly SIP amount. Nothing from the My money page is in the repo (browser storage only). If the SIP amount should not be public, make the repo private (Netlify can still deploy from a private repo) or move the amount to a config the dashboard reads locally.

## 10. Suggested next steps, in order

1. **Fix the alert noise.** Options: (a) alert only on a zone change or tier change, not every day; (b) keep one rolling issue and add a comment per day; (c) close the previous day's issue when opening a new one. Option (a) matches how the planner alert already works. Then close the 27 old issues.
2. **Retry on 403.** A short retry with a pause in `fetch.py`, plus one fallback attempt later in the run, would turn most outages like 2026-12-16 into non-events.
3. **Refresh the README** (item 8 above) and point it at this file.
4. **Bump the GitHub Actions versions** (item 9 above).
5. **Decide the repo's privacy** (item 10 above).
6. **Optional features, only if wanted:** Sensex (no stable PE-history source exists; it overlaps Nifty 50 heavily); a mutual-fund view that tracks SIP-style purchases; per-stock valuation, which needs a paid or scraped fundamentals source. Intraday signals were deliberately not built: they need paid real-time data, and most retail intraday trading loses money after costs.

## 11. How it was built

| PR | What it brought |
|---|---|
| #1 | MVP: Nifty 50 PE signal against its own history, Telegram alerts, first dashboard |
| #2 | Eight indices, compare page, inference text |
| #3 | Carried PR #2's work onto `main` (it had been merged into the old branch) |
| #4 | Fixed the data fetch (the old endpoint now redirects to a login page), 12 years of real history for all 8 indices, outlier handling in Python and the dashboard |
| #5 | Hot stocks, SIP planner and backtest, two new dashboard pages |
| #6 | My money, opportunity fund, AMFI funds, results calendar, GitHub-issue alerts, Telegram made optional |

Findings along the way that shaped the design:

- The first backfill failed with `Expecting value: line 1 column 2`: the old `Backpage.aspx/...` endpoints now 302 to a login page. The replacement endpoint, its request format and a per-index name mapping (Smallcap 250 uses a different trading name) are in `fetch.py`.
- NSE's live `allIndices` was rejected as a history source because it reports the previous day's PE under today's date.
- TypeScript is pinned to 5.x because TypeScript 7 broke Next 15's path alias resolution; imports in `dashboard/` are relative.
- Telegram was set aside at the owner's request, which led to GitHub-issue alerts as the default channel.

## 12. Working agreements for whoever continues

These are the owner's standing preferences from the build:

- Show a plan before acting; work on a branch and open a **draft PR**; never push to `main` by hand (the data bot is the one exception).
- Ask before spending money, signing up for paid tools, or deleting files, repos or data.
- Do not touch credentials, API keys, `.env` files, or any live client system.
- Stack: Next.js, TypeScript, Tailwind, Framer Motion, deployed on Netlify; Python for the heavier backend.
- Be short and direct, push back when you disagree, and build production-grade work rather than throwaway prototypes.

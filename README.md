# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--12%2014:00%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$47,804.90** | 🟢 `+1.85%` | Real-time Aggregate Spot |
| **24h Price Range** | `$46,883.75 — $47,984.73` | `Spread: $1,100.98` | Intraday Volatility Band |
| **24h Trading Volume** | `$144.83 M` | `3,029.61 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$948.93 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

---

### 📈 30-Day Rolling Price Action & Volatility Trend

<div align="center">
  <img src="assets/btc_trend.svg" alt="Bitcoin 30-Day Price Trend" width="100%" />
</div>

---

### 📊 Multi-Timeframe Performance & ROI Matrix

Comparison of current spot valuation against standard macroeconomic and historical milestones.

| Timeframe Horizon | Benchmark Date | Historical Base Price | Net Change ($) | ROI Return (%) | Direction & Velocity |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **24 Hours** | `2026-12-11` | $46,934.52 | `+$870.38` | 🟢 +1.85% | Intraday Shift |
| **7 Days** | `2026-12-05` | $43,021.46 | `+$4,783.44` | 🟢 +11.12% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-12` | $71,369.90 | `-$23,565.00` | 🔴 -33.02% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-13` | $76,799.85 | `-$28,994.95` | 🔴 -37.75% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-15` | $66,276.80 | `-$18,471.90` | 🔴 -27.87% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2025-12-28` | $87,877.29 | `-$40,072.39` | 🔴 -45.60% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$61,095.10` | 🔴 `-56.10%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-12` | $46,934.53 | $47,984.73 | $46,883.75 | $47,804.90 | 🟢 +1.85% | `3,029.61 BTC` |
| `2026-12-11` | $46,882.95 | $47,432.32 | $45,617.02 | $46,934.52 | 🟢 +0.11% | `13,117.50 BTC` |
| `2026-12-10` | $50,437.22 | $50,437.22 | $46,651.01 | $46,884.03 | 🔴 -7.04% | `17,070.05 BTC` |
| `2026-12-09` | $47,283.62 | $51,134.41 | $46,800.19 | $50,438.99 | 🟢 +6.67% | `24,803.47 BTC` |
| `2026-12-08` | $47,400.01 | $48,148.00 | $46,157.89 | $47,283.62 | 🔴 -0.25% | `20,464.10 BTC` |
| `2026-12-07` | $46,390.51 | $48,750.00 | $45,828.59 | $47,399.07 | 🟢 +2.17% | `31,994.68 BTC` |
| `2026-12-06` | $43,021.47 | $47,405.75 | $42,883.56 | $46,390.51 | 🟢 +7.83% | `29,805.06 BTC` |

---

### ⚙️ Automation & Pipeline Architecture

- **Automated Execution:** Synced daily at `00:00 UTC` via GitHub Actions (`.github/workflows/update.yml`).
- **Resilient Pipeline:** Cascading multi-exchange API architecture (Binance -> Coinbase -> Kraken -> CoinGecko).
- **Git-Native Telemetry:** Dynamic SVG vector graphics and Markdown dashboards saved directly into Git history.

```
[ GitHub Actions Cron: 00:00 UTC ]
               │
               ▼
   [ fetch_btc.py Executed ] ──► [ Query Multi-Exchange Feeds ]
               │
               ▼
   [ Generate assets/btc_trend.svg & README.md ]
               │
               ▼
   [ Auto Git Commit & Push (main) ]
```

---

<div align="center">

*Last Telemetry Sync: `2026-12-12 14:00:27 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

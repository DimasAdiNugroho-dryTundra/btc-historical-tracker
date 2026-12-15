# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--15%2018:50%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$45,360.39** | 🔴 `-0.75%` | Real-time Aggregate Spot |
| **24h Price Range** | `$43,628.88 — $46,130.48` | `Spread: $2,501.60` | Intraday Volatility Band |
| **24h Trading Volume** | `$682.18 M` | `15,039.03 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$900.40 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-14` | $45,702.56 | `-$342.17` | 🔴 -0.75% | Intraday Shift |
| **7 Days** | `2026-12-08` | $47,283.62 | `-$1,923.23` | 🔴 -4.07% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-15` | $65,315.35 | `-$19,954.96` | 🔴 -30.55% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-16` | $76,144.99 | `-$30,784.60` | 🔴 -40.43% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-18` | $62,879.01 | `-$17,518.62` | 🔴 -27.86% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2025-12-31` | $87,497.94 | `-$42,137.55` | 🔴 -48.16% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$63,539.61` | 🔴 `-58.35%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-15` | $45,702.55 | $46,130.48 | $43,628.88 | $45,360.39 | 🔴 -0.75% | `15,039.03 BTC` |
| `2026-12-14` | $47,568.40 | $48,001.90 | $45,000.00 | $45,702.56 | 🔴 -3.92% | `12,555.32 BTC` |
| `2026-12-13` | $47,606.49 | $48,720.72 | $47,371.53 | $47,568.40 | 🔴 -0.08% | `5,368.03 BTC` |
| `2026-12-12` | $46,934.53 | $48,291.21 | $46,883.75 | $47,606.49 | 🟢 +1.43% | `5,725.53 BTC` |
| `2026-12-11` | $46,882.95 | $47,432.32 | $45,617.02 | $46,934.52 | 🟢 +0.11% | `13,117.50 BTC` |
| `2026-12-10` | $50,437.22 | $50,437.22 | $46,651.01 | $46,884.03 | 🔴 -7.04% | `17,070.05 BTC` |
| `2026-12-09` | $47,283.62 | $51,134.41 | $46,800.19 | $50,438.99 | 🟢 +6.67% | `24,803.47 BTC` |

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

*Last Telemetry Sync: `2026-12-15 18:50:34 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

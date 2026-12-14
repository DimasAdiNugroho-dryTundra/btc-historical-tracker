# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--14%2013:00%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$46,779.92** | 🔴 `-1.66%` | Real-time Aggregate Spot |
| **24h Price Range** | `$46,660.00 — $48,001.90` | `Spread: $1,341.90` | Intraday Volatility Band |
| **24h Trading Volume** | `$182.59 M` | `3,903.21 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$928.58 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-13` | $47,568.40 | `-$788.48` | 🔴 -1.66% | Intraday Shift |
| **7 Days** | `2026-12-07` | $47,399.07 | `-$619.15` | 🔴 -1.31% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-14` | $64,118.79 | `-$17,338.87` | 🔴 -27.04% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-15` | $75,584.17 | `-$28,804.25` | 🔴 -38.11% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-17` | $64,446.04 | `-$17,666.12` | 🔴 -27.41% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2025-12-30` | $88,397.50 | `-$41,617.58` | 🔴 -47.08% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$62,120.08` | 🔴 `-57.04%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-14` | $47,568.40 | $48,001.90 | $46,660.00 | $46,779.92 | 🔴 -1.66% | `3,903.21 BTC` |
| `2026-12-13` | $47,606.49 | $48,720.72 | $47,371.53 | $47,568.40 | 🔴 -0.08% | `5,368.03 BTC` |
| `2026-12-12` | $46,934.53 | $48,291.21 | $46,883.75 | $47,606.49 | 🟢 +1.43% | `5,725.53 BTC` |
| `2026-12-11` | $46,882.95 | $47,432.32 | $45,617.02 | $46,934.52 | 🟢 +0.11% | `13,117.50 BTC` |
| `2026-12-10` | $50,437.22 | $50,437.22 | $46,651.01 | $46,884.03 | 🔴 -7.04% | `17,070.05 BTC` |
| `2026-12-09` | $47,283.62 | $51,134.41 | $46,800.19 | $50,438.99 | 🟢 +6.67% | `24,803.47 BTC` |
| `2026-12-08` | $47,400.01 | $48,148.00 | $46,157.89 | $47,283.62 | 🔴 -0.25% | `20,464.10 BTC` |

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

*Last Telemetry Sync: `2026-12-14 13:00:10 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

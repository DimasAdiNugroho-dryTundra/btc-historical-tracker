# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--04%2000:13%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$52,653.23** | 🔴 `-0.19%` | Real-time Aggregate Spot |
| **24h Price Range** | `$52,620.28 — $52,887.42` | `Spread: $267.14` | Intraday Volatility Band |
| **24h Trading Volume** | `$19.44 M` | `369.13 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$1.05 T` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-03` | $52,752.73 | `-$99.50` | 🔴 -0.19% | Intraday Shift |
| **7 Days** | `2026-11-27` | $59,858.49 | `-$7,205.26` | 🔴 -12.04% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-04` | $80,428.31 | `-$27,775.08` | 🔴 -34.53% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-05` | $79,831.57 | `-$27,178.34` | 🔴 -34.04% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-07` | $63,302.73 | `-$10,649.50` | 🔴 -16.82% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2025-12-20` | $88,324.00 | `-$35,670.77` | 🔴 -40.39% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$56,246.77` | 🔴 `-51.65%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-04` | $52,753.08 | $52,887.42 | $52,620.28 | $52,653.23 | 🔴 -0.19% | `369.13 BTC` |
| `2026-12-03` | $58,857.37 | $59,565.32 | $50,730.05 | $52,752.73 | 🔴 -10.37% | `74,332.15 BTC` |
| `2026-12-02` | $59,627.30 | $60,671.97 | $58,714.77 | $58,856.59 | 🔴 -1.29% | `9,810.63 BTC` |
| `2026-12-01` | $59,539.81 | $61,435.11 | $59,188.94 | $59,626.54 | 🟢 +0.15% | `11,727.50 BTC` |
| `2026-11-30` | $59,936.62 | $60,566.41 | $57,776.64 | $59,539.50 | 🔴 -0.66% | `12,092.02 BTC` |
| `2026-11-29` | $59,315.85 | $60,927.99 | $58,200.35 | $59,938.80 | 🟢 +1.05% | `7,033.79 BTC` |
| `2026-11-28` | $59,858.49 | $60,200.00 | $58,850.73 | $59,315.85 | 🔴 -0.91% | `4,707.76 BTC` |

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

*Last Telemetry Sync: `2026-12-04 00:13:37 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

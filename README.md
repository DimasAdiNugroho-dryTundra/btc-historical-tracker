# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--23%2005:12%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$47,090.79** | 🔴 `-1.84%` | Real-time Aggregate Spot |
| **24h Price Range** | `$46,635.03 — $48,085.86` | `Spread: $1,450.83` | Intraday Volatility Band |
| **24h Trading Volume** | `$169.87 M` | `3,607.29 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$934.75 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-22` | $47,976.41 | `-$885.62` | 🔴 -1.85% | Intraday Shift |
| **7 Days** | `2026-12-16` | $43,982.33 | `+$3,108.46` | 🟢 +7.07% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-23` | $61,189.97 | `-$14,099.18` | 🔴 -23.04% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-24` | $84,385.46 | `-$37,294.67` | 🔴 -44.20% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-26` | $60,002.53 | `-$12,911.74` | 🔴 -21.52% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2026-01-08` | $91,026.00 | `-$43,935.21` | 🔴 -48.27% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$61,809.21` | 🔴 `-56.76%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-23` | $47,973.46 | $48,085.86 | $46,635.03 | $47,090.79 | 🔴 -1.84% | `3,607.29 BTC` |
| `2026-12-22` | $44,995.98 | $49,500.00 | $44,586.90 | $47,976.41 | 🟢 +6.62% | `16,995.58 BTC` |
| `2026-12-21` | $46,402.86 | $46,435.86 | $44,424.52 | $44,995.99 | 🔴 -3.03% | `11,682.12 BTC` |
| `2026-12-20` | $47,045.29 | $47,383.04 | $45,672.07 | $46,402.85 | 🔴 -1.37% | `6,516.93 BTC` |
| `2026-12-19` | $45,696.65 | $47,437.54 | $45,667.02 | $47,045.29 | 🟢 +2.95% | `6,715.85 BTC` |
| `2026-12-18` | $44,770.85 | $46,177.51 | $43,773.67 | $45,696.65 | 🟢 +2.07% | `13,569.05 BTC` |
| `2026-12-17` | $43,982.30 | $46,444.44 | $43,810.55 | $44,770.85 | 🟢 +1.79% | `15,762.32 BTC` |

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

*Last Telemetry Sync: `2026-12-23 05:12:26 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

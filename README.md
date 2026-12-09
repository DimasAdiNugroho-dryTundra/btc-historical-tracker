# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--09%2010:14%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$48,423.23** | 🟢 `+2.41%` | Real-time Aggregate Spot |
| **24h Price Range** | `$46,801.84 — $48,600.00` | `Spread: $1,798.16` | Intraday Volatility Band |
| **24h Trading Volume** | `$206.16 M` | `4,257.53 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$961.20 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-08` | $47,283.62 | `+$1,139.61` | 🟢 +2.41% | Intraday Shift |
| **7 Days** | `2026-12-02` | $58,856.59 | `-$10,433.36` | 🔴 -17.73% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-09` | $75,259.28 | `-$26,836.05` | 🔴 -35.66% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-10` | $76,536.55 | `-$28,113.32` | 🔴 -36.73% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-12` | $63,538.43 | `-$15,115.20` | 🔴 -23.79% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2025-12-25` | $87,171.68 | `-$38,748.45` | 🔴 -44.45% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$60,476.77` | 🔴 `-55.53%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-09` | $47,283.62 | $48,600.00 | $46,801.84 | $48,423.23 | 🟢 +2.41% | `4,257.53 BTC` |
| `2026-12-08` | $47,400.01 | $48,148.00 | $46,157.89 | $47,283.62 | 🔴 -0.25% | `20,464.10 BTC` |
| `2026-12-07` | $46,390.51 | $48,736.65 | $45,828.59 | $47,399.07 | 🟢 +2.17% | `32,077.35 BTC` |
| `2026-12-06` | $43,021.46 | $47,267.54 | $42,883.56 | $46,390.51 | 🟢 +7.83% | `29,805.06 BTC` |
| `2026-12-05` | $45,429.12 | $45,871.34 | $40,810.66 | $43,023.47 | 🔴 -5.30% | `63,022.03 BTC` |
| `2026-12-04` | $52,753.08 | $53,527.59 | $41,679.00 | $45,442.63 | 🔴 -13.86% | `68,675.07 BTC` |
| `2026-12-03` | $58,857.37 | $59,565.32 | $50,730.05 | $52,752.73 | 🔴 -10.37% | `74,332.15 BTC` |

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

*Last Telemetry Sync: `2026-12-09 10:14:21 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

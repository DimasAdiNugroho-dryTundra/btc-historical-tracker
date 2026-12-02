# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--02%2020:39%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$59,658.75** | 🟢 `+0.05%` | Real-time Aggregate Spot |
| **24h Price Range** | `$59,141.67 — $60,671.97` | `Spread: $1,530.30` | Intraday Volatility Band |
| **24h Trading Volume** | `$478.65 M` | `8,023.12 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$1.18 T` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-01` | $59,626.54 | `+$32.21` | 🟢 +0.05% | Intraday Shift |
| **7 Days** | `2026-11-25` | $60,383.51 | `-$724.76` | 🔴 -1.20% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-02` | $76,674.13 | `-$17,015.38` | 🔴 -22.19% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-03` | $81,263.99 | `-$21,605.24` | 🔴 -26.59% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-05` | $61,028.00 | `-$1,369.25` | 🔴 -2.24% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2025-12-18` | $85,460.02 | `-$25,801.27` | 🔴 -30.19% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$49,241.25` | 🔴 `-45.22%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-02` | $59,627.30 | $60,671.97 | $59,141.67 | $59,658.75 | 🟢 +0.05% | `8,023.12 BTC` |
| `2026-12-01` | $59,539.81 | $61,435.11 | $59,188.94 | $59,626.54 | 🟢 +0.15% | `11,727.50 BTC` |
| `2026-11-30` | $59,936.62 | $60,566.41 | $57,776.64 | $59,539.50 | 🔴 -0.66% | `12,092.02 BTC` |
| `2026-11-29` | $59,315.85 | $60,927.99 | $58,200.35 | $59,938.80 | 🟢 +1.05% | `7,033.79 BTC` |
| `2026-11-28` | $59,858.49 | $60,200.00 | $58,850.73 | $59,315.85 | 🔴 -0.91% | `4,707.76 BTC` |
| `2026-11-27` | $60,495.56 | $62,122.55 | $58,700.00 | $59,858.49 | 🔴 -1.05% | `15,239.70 BTC` |
| `2026-11-26` | $60,383.18 | $61,524.42 | $59,842.43 | $60,495.57 | 🟢 +0.19% | `5,930.75 BTC` |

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

*Last Telemetry Sync: `2026-12-02 20:39:01 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--26%2004:59%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$49,009.79** | 🔴 `-1.73%` | Real-time Aggregate Spot |
| **24h Price Range** | `$48,705.32 — $50,105.52` | `Spread: $1,400.20` | Intraday Volatility Band |
| **24h Trading Volume** | `$97.07 M` | `1,980.70 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$972.84 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-25` | $49,873.28 | `-$863.49` | 🔴 -1.73% | Intraday Shift |
| **7 Days** | `2026-12-19` | $47,045.29 | `+$1,964.50` | 🟢 +4.18% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-26` | $60,495.57 | `-$11,485.78` | 🔴 -18.99% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-27` | $84,462.14 | `-$35,452.35` | 🔴 -41.97% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-29` | $60,162.73 | `-$11,152.94` | 🔴 -18.54% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2026-01-11` | $90,872.01 | `-$41,862.22` | 🔴 -46.07% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$59,890.21` | 🔴 `-55.00%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-26` | $49,873.28 | $50,105.52 | $48,705.32 | $49,009.79 | 🔴 -1.73% | `1,980.70 BTC` |
| `2026-12-25` | $49,181.35 | $50,681.33 | $49,053.90 | $49,873.28 | 🟢 +1.41% | `9,715.72 BTC` |
| `2026-12-24` | $47,002.85 | $49,926.29 | $46,850.00 | $49,181.35 | 🟢 +4.63% | `16,672.03 BTC` |
| `2026-12-23` | $47,973.46 | $48,085.86 | $46,073.10 | $47,002.85 | 🔴 -2.02% | `11,859.77 BTC` |
| `2026-12-22` | $44,995.98 | $49,500.00 | $44,586.90 | $47,976.41 | 🟢 +6.62% | `16,995.58 BTC` |
| `2026-12-21` | $46,402.86 | $46,435.86 | $44,424.52 | $44,995.99 | 🔴 -3.03% | `11,682.12 BTC` |
| `2026-12-20` | $47,045.29 | $47,383.04 | $45,672.07 | $46,402.85 | 🔴 -1.37% | `6,516.93 BTC` |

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

*Last Telemetry Sync: `2026-12-26 04:59:28 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

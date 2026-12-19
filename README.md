# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--19%2004:21%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$47,012.67** | 🟢 `+2.88%` | Real-time Aggregate Spot |
| **24h Price Range** | `$45,667.02 — $47,240.18` | `Spread: $1,573.16` | Intraday Volatility Band |
| **24h Trading Volume** | `$136.15 M` | `2,895.96 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$933.20 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-18` | $45,696.65 | `+$1,316.02` | 🟢 +2.88% | Intraday Shift |
| **7 Days** | `2026-12-12` | $47,606.49 | `-$593.82` | 🔴 -1.25% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-19` | $61,913.23 | `-$14,900.56` | 🔴 -24.07% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-20` | $81,159.64 | `-$34,146.97` | 🔴 -42.07% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-22` | $63,950.61 | `-$16,937.94` | 🔴 -26.49% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2026-01-04` | $91,494.00 | `-$44,481.33` | 🔴 -48.62% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$61,887.33` | 🔴 `-56.83%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-19` | $45,696.65 | $47,240.18 | $45,667.02 | $47,012.67 | 🟢 +2.88% | `2,895.96 BTC` |
| `2026-12-18` | $44,770.85 | $46,177.51 | $43,773.67 | $45,696.65 | 🟢 +2.07% | `13,569.05 BTC` |
| `2026-12-17` | $43,982.30 | $46,444.44 | $43,810.55 | $44,770.85 | 🟢 +1.79% | `15,762.32 BTC` |
| `2026-12-16` | $44,237.80 | $45,191.69 | $42,450.00 | $43,982.33 | 🔴 -0.58% | `20,862.84 BTC` |
| `2026-12-15` | $45,702.55 | $46,130.48 | $43,628.88 | $44,237.80 | 🔴 -3.20% | `20,906.92 BTC` |
| `2026-12-14` | $47,568.40 | $48,001.90 | $45,000.00 | $45,702.56 | 🔴 -3.92% | `12,555.32 BTC` |
| `2026-12-13` | $47,606.49 | $48,720.72 | $47,371.53 | $47,568.40 | 🔴 -0.08% | `5,368.03 BTC` |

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

*Last Telemetry Sync: `2026-12-19 04:21:27 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

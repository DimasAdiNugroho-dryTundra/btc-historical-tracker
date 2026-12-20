# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--20%2004:02%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$46,464.34** | 🔴 `-1.23%` | Real-time Aggregate Spot |
| **24h Price Range** | `$46,112.28 — $47,048.68` | `Spread: $936.40` | Intraday Volatility Band |
| **24h Trading Volume** | `$51.27 M` | `1,103.48 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$922.32 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-19` | $47,045.29 | `-$580.95` | 🔴 -1.23% | Intraday Shift |
| **7 Days** | `2026-12-13` | $47,568.40 | `-$1,104.06` | 🔴 -2.32% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-20` | $58,814.99 | `-$12,350.65` | 🔴 -21.00% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-21` | $86,594.94 | `-$40,130.60` | 🔴 -46.34% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-23` | $62,644.86 | `-$16,180.52` | 🔴 -25.83% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2026-01-05` | $93,870.06 | `-$47,405.72` | 🔴 -50.50% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$62,435.66` | 🔴 `-57.33%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-20` | $47,045.29 | $47,048.68 | $46,112.28 | $46,464.34 | 🔴 -1.23% | `1,103.48 BTC` |
| `2026-12-19` | $45,696.65 | $47,437.54 | $45,667.02 | $47,045.29 | 🟢 +2.95% | `6,715.85 BTC` |
| `2026-12-18` | $44,770.85 | $46,177.51 | $43,773.67 | $45,696.65 | 🟢 +2.07% | `13,569.05 BTC` |
| `2026-12-17` | $43,982.30 | $46,444.44 | $43,810.55 | $44,770.85 | 🟢 +1.79% | `15,762.32 BTC` |
| `2026-12-16` | $44,237.80 | $45,191.69 | $42,450.00 | $43,982.33 | 🔴 -0.58% | `20,862.84 BTC` |
| `2026-12-15` | $45,702.55 | $46,130.48 | $43,628.88 | $44,237.80 | 🔴 -3.20% | `20,906.92 BTC` |
| `2026-12-14` | $47,568.40 | $48,001.90 | $45,000.00 | $45,702.56 | 🔴 -3.92% | `12,555.32 BTC` |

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

*Last Telemetry Sync: `2026-12-20 04:02:27 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

# 🪙 Bitcoin & Crypto Historical Tracker

<div align="center">

[![Tracker Status](https://img.shields.io/badge/Tracker_Status-Live_Feed-00C853?style=for-the-badge&logo=rss&logoColor=white)](https://github.com)
[![Network](https://img.shields.io/badge/Network-Bitcoin_Mainnet-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com)
[![Automation](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Data Feed](https://img.shields.io/badge/Data_Feed-Coinbase_Exchange_API-F0B90B?style=for-the-badge&logo=binance&logoColor=black)](https://api.binance.com)
[![Last Updated](https://img.shields.io/badge/Last_Updated-2026--12--17%2005:00%20UTC-212121?style=for-the-badge&logo=clock&logoColor=white)](https://github.com)

</div>

---

### 📊 Executive Market Telemetry

Real-time Bitcoin ($BTC) market tracking telemetry, algorithmic historical benchmarks, and rolling price-action matrix. Fully automated and synced via GitHub Actions CI/CD pipeline with zero external database dependencies.

| Telemetry Metric | Spot Value (USD) | 24h Trend / Spread | Reference Context |
| :--- | :--- | :--- | :--- |
| **Current BTC Price** | **$44,954.43** | 🟢 `+2.21%` | Real-time Aggregate Spot |
| **24h Price Range** | `$43,810.55 — $45,332.43` | `Spread: $1,521.88` | Intraday Volatility Band |
| **24h Trading Volume** | `$123.57 M` | `2,748.82 BTC` | 24h Spot Pair Turnover |
| **Estimated Market Cap** | `$892.35 B` | `Rank #1` | Circulating Supply: ~19.85M BTC |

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
| **24 Hours** | `2026-12-16` | $43,982.33 | `+$972.10` | 🟢 +2.21% | Intraday Shift |
| **7 Days** | `2026-12-10` | $46,884.03 | `-$1,929.60` | 🔴 -4.12% | Weekly Momentum |
| **30 Days (1M)** | `2026-11-17` | $64,873.18 | `-$19,918.75` | 🔴 -30.70% | Monthly Trajectory |
| **90 Days (Quarterly)** | `2026-09-18` | $80,875.04 | `-$35,920.61` | 🔴 -44.41% | Quarterly Baseline |
| **180 Days (Half-Year)** | `2026-06-20` | $64,222.99 | `-$19,268.56` | 🔴 -30.00% | Semi-Annual Cycle |
| **365 Days (1 Year)** | `2026-01-02` | $89,957.99 | `-$45,003.56` | 🔴 -50.03% | Macro Annual Delta |
| **All-Time High (ATH)** | `2025-01-20` | $108,900.00 | `-$63,945.57` | 🔴 `-58.72%` | Peak Drawdown |

---

### 🗓️ Rolling 7-Day Price Action Log

Detailed historical daily candlestick telemetry for the last 7 trading sessions.

| Date (UTC) | Open (USD) | High (USD) | Low (USD) | Close (USD) | 24h Change | Volume (BTC) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `2026-12-17` | $43,982.30 | $45,332.43 | $43,810.55 | $44,954.43 | 🟢 +2.21% | `2,748.82 BTC` |
| `2026-12-16` | $44,237.80 | $45,191.69 | $42,450.00 | $43,982.33 | 🔴 -0.58% | `20,862.84 BTC` |
| `2026-12-15` | $45,702.55 | $46,130.48 | $43,628.88 | $44,237.80 | 🔴 -3.20% | `20,906.92 BTC` |
| `2026-12-14` | $47,568.40 | $48,001.90 | $45,000.00 | $45,702.56 | 🔴 -3.92% | `12,555.32 BTC` |
| `2026-12-13` | $47,606.49 | $48,720.72 | $47,371.53 | $47,568.40 | 🔴 -0.08% | `5,368.03 BTC` |
| `2026-12-12` | $46,934.53 | $48,291.21 | $46,883.75 | $47,606.49 | 🟢 +1.43% | `5,725.53 BTC` |
| `2026-12-11` | $46,882.95 | $47,432.32 | $45,617.02 | $46,934.52 | 🟢 +0.11% | `13,117.50 BTC` |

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

*Last Telemetry Sync: `2026-12-17 05:00:35 UTC` • Data Feed: `Coinbase Exchange API (BTC/USD)` • Status: `Operational (HTTP 200 OK)`*

</div>

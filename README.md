# Thomas Ballard

I'm a Technical Product Manager specialising in Fixed Income execution systems — spent the last six years building low-latency EMS infrastructure for Tier 1 banks, market makers, and hedge funds, most recently at Bloomberg following the acquisition of Broadway Technology.

My work sits at the intersection of market microstructure, systematic trading, and execution technology. These repos are what I build in the gaps — practical, domain-specific software that reflects how I actually think about markets and systems.

---

## 🛠 [market-tools](https://github.com/tcballard/market-tools)
**Microstructure & Execution Applications**

A suite of full applications for Fixed Income market analysis and execution workflow analytics. Each tool is independently runnable with its own README.

| Tool | Description |
|------|-------------|
| [eurobond-viz](https://github.com/tcballard/market-tools/tree/main/eurobond-viz) | European sovereign bond dashboard — ECB yield curve data, spread monitor, 2s10s shape, Z-score relative value |
| [lob-terminal](https://github.com/tcballard/market-tools/tree/main/lob-terminal) | L2 order book replay terminal — Eurex Bond Futures, animated depth ladder, VPIN, OTT ratio, scenario bookmarking |
| [fix-quote-analyser](https://github.com/tcballard/market-tools/tree/main/fix-quote-analyser) | FIX log parser — time-to-quote latency vs acceptance rate, counterparty filtering, intraday profile |

Stack: Python · FastAPI · Redis · React · D3 · AG Grid/Charts · WebSocket

---

## 📐 [rates-theory-models](https://github.com/tcballard/rates-theory-models)
**Interactive Implementations of Market Microstructure Theory**

Named academic models implemented as self-contained interactive utilities. No build step — open in a browser and explore. Each file references the original paper and explains every parameter.

| Model | Paper | Concept |
|-------|-------|---------|
| [Avellaneda-Stoikov](https://github.com/tcballard/rates-theory-models/blob/main/01_avellaneda_stoikov.html) | 2008 | Optimal market making — reservation price & spread under inventory risk |
| Glosten-Milgrom | 1985 | Adverse selection — why informed flow widens spreads |
| Kyle's Lambda | 1985 | Price impact — cost of trading against an informed insider |
| Almgren-Chriss | 2000 | Optimal execution — the speed/impact tradeoff efficient frontier |
| Ornstein-Uhlenbeck | — | Mean reversion fitting — half-life, entry/exit thresholds |

---

## ⚙️ [rates-utils](https://github.com/tcballard/rates-utils)
**Practical Rates Trading Scripts**

Operational utilities for Fixed Income desks — things a trader or quant would actually run. Short, single-concept, well-commented.

| Utility | Description |
|---------|-------------|
| rich-cheap | Nelson-Siegel curve fit + residual rich/cheap analysis |
| spread-to-mid-skew | Systematic skew controller — better buyer/seller logic |
| ctd-calculator | Cheapest-to-deliver and gross/net basis for bond futures |
| dv01-ladder | Duration bucketing and parallel/steepener scenario P&L |
| vwap-participation | Real-time participation rate monitor vs volume |

---

## 🌐 [socii-alpha](https://github.com/tcballard/socii-alpha)
Distributed social platform with Ed25519 cryptographic identity, stateless auth, and a custom message queue. Built to understand distributed systems patterns at the infrastructure level — Next.js, Supabase, TypeScript.

---

## Background

Six years building execution infrastructure across Fixed Income markets — Sovereign & Corporate Debt, Interest Rate Derivatives, Money Markets, Futures. Led greenfield Corporate Debt EMS from whiteboard to production trades in under 10 months. Currently at Bloomberg LP following the acquisition of Broadway Technology in 2023.

Interested in market microstructure, systematic execution, and the overlap between trading system design and modern software architecture.

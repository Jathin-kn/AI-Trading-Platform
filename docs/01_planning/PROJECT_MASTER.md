# Project master | draft v0.4 (proposed, T02-B)
Status: proposed for owner approval. Provisional defaults are not approvals.

## Vision
A personal, single-user Indian-equity market intelligence system that collects financial news, market and forex data, global signals, company announcements and accessible broker research; predicts probabilistic opportunities; ranks stocks; and converts the owner's selections into validated, monitored entry/exit strategies.

## Personal use
Exclusively for the owner. No commercialisation, distribution to other users, third-party funds or sale of recommendations. Personal use does not by itself grant permission to collect, store, train on or backtest with data, or to automate broker orders.

## Trading modes (owner decision, 2026-12-14)
The initial planned release supports both intraday and swing trading. Each mode has its own prediction engine, costs, execution rules and evaluation, and must pass its own data feasibility, model validation and paper-trading gates. Passing one does not release the other.

## Decision workflow
Data collection → data validation → financial event extraction → technical and quantitative features → AI prediction → stock ranking → owner selects opportunity → strategy generation → deterministic risk validation → owner approves the complete strategy → approved strategy monitoring → paper execution → performance evaluation.

Live execution stays disabled until separately approved and validated.

## Provisional engineering defaults (not owner-approved)
- NSE equities; initial pilot of 10 liquid stocks, selected using index membership and liquidity information available at a predetermined historical date, never future performance.
- Swing engine: daily data; separate one-, two- and three-session horizons; 8:00 PM IST decision time with an optional pre-market refresh.
- Intraday engine: minute-level data; 15-minute, 30-minute, 60-minute and remaining-session horizons; a NO TRADE outcome.
- Long-only initially in both modes. Short-selling needs separate broker product verification and risk controls.
- Forex is an analytical input, not a traded instrument. No futures and options execution in the initial release.
- Zerodha is the intended execution broker.
- ₹0 research and initial prototype budget; later operating budget decided after feasibility. No paid service without owner approval.
- Local Python development; files or PostgreSQL first, TimescaleDB only where justified; Streamlit is a candidate dashboard; GitHub is the canonical source of truth.
- Paper execution only; live trading deferred.

## Architecture principles
Two specialised prediction engines (intraday, swing) share data ingestion, historical storage, news intelligence, corporate event extraction, forex and global intelligence, feature infrastructure, stock ranking, the strategy framework, risk management, dashboard, monitoring and execution framework, audit logging and performance evaluation.

Modular Python application. Monitoring runs as its own process, separate from the dashboard. No multi-user, subscription, payment or public-facing services, commercial data distribution, Kubernetes, unnecessary cloud infrastructure, premature distributed systems or unrestricted AI-generated executable trading code. Keep security, testing, audit logging, data validation and risk controls.

## Model development sequence
Applies to each engine, evaluated separately.

| Version | Adds |
|---|---|
| V0 | Price and volume baseline |
| V1 | Technical indicators |
| V2 | Financial news and event intelligence |
| V3 | Forex and global market signals |
| V4 | Broker research and corporate events |
| V5 | Validated ensemble and stock ranking |
| V6 | Dynamic strategy selection and parameter generation |
| V7 | Live monitoring, performance feedback and controlled retraining |

Each addition must show measurable improvement or a justified functional benefit.

## Non-goals
Guaranteed profit, reliable prediction of exact daily highs or lows, unrestricted autonomous code execution, F&O and forex execution. No live trading in the initial release.

## Success
Permitted and reliable data, reproducible out-of-sample predictions, net-of-cost evaluation against simple baselines, transparent evidence and safe paper execution. Profitability is unproven.

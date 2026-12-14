# Project master | draft v0.2 (proposed, T02-B)
Status: proposed for owner approval. Provisional defaults are not approvals.

## Vision
A personal, single-user Indian-equity market intelligence system that collects financial news, market and forex data, global signals, company announcements and accessible broker research; predicts probabilistic opportunities; ranks stocks; and converts the owner's selections into validated, monitored entry/exit strategies.

## Personal use
Exclusively for the owner. No commercialisation, distribution to other users, third-party funds or sale of recommendations. Personal use does not by itself grant permission to collect, store, train on or backtest with data, or to automate broker orders.

## Decision workflow
Data collection → data validation → financial event extraction → technical and quantitative features → AI prediction → stock ranking → owner selects opportunity → strategy generation → deterministic risk validation → owner approves the complete strategy → approved strategy monitoring → paper execution → performance evaluation.

Live execution stays disabled until separately approved and validated.

## Provisional engineering defaults (not owner-approved)
- NSE equities; initial pilot of 10 liquid stocks. The selection rule must be fixed as of a stated past date.
- Start with daily prices and swing prediction, maximum holding three trading sessions. Add intraday after the baseline methodology is validated.
- Pilot is long-only until the broker's short-selling rules for multi-session cash positions are confirmed.
- Forex is an analytical input, not a traded instrument. No futures and options execution in the initial release.
- Zerodha is the intended execution broker.
- Additional operating budget ₹0; no paid service without owner approval.
- Local Python development; files or PostgreSQL first, TimescaleDB only where justified; Streamlit is a candidate dashboard; GitHub is the canonical source of truth.
- Paper trading before live trading.

## Architecture principles
Modular Python application. Monitoring runs as its own process, separate from the dashboard. No multi-user, subscription, payment or public-facing services, commercial data distribution, Kubernetes, unnecessary cloud infrastructure, premature distributed systems or unrestricted AI-generated executable trading code. Keep security, testing, audit logging, data validation and risk controls.

## Model development sequence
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

# Requirements | draft v0.4 (proposed, T02-B)
R01-R11 keep their original IDs. R12 onwards are new. No ID was renumbered.

## Functional requirements
| ID | Requirement | Acceptance criterion |
|---|---|---|
| R01 | Collect market, news, forex, global, announcement and accessible broker inputs | Source permitted per R21; sample validated; provenance retained |
| R02 | Extract events and affected companies, sectors and expected impact | Labelled evaluation set; duplicate stories grouped; contradictory reports flagged, not silently merged; evidence linked |
| R03 | Prediction engine estimates direction probabilities, expected return, price ranges and uncertainty | Chronological walk-forward evaluation; calibrated probabilities and interval coverage; targets and thresholds fixed before training; evaluated independently of strategy and jointly with it |
| R04 | Scan and rank opportunities | Net returns and ranking quality compared with price-only baseline |
| R05 | Owner approves the complete, validated strategy | Persist instrument, side, quantity or capital, limits, horizon, expiry and strategy version |
| R06 | Generate strategy after selection and before approval | Strategy engine, separate from prediction, sets capital allocation and parameters from tested templates, schema-validated; shows entry, exit, stop-loss, targets, trailing rules, expiry and maximum exposure; invalid plans rejected |
| R07 | Monitor and execute only within the approved boundaries | Replay tests cover gaps, stale ticks, halts and market close |
| R08 | Paper execution | Simulate fills, costs, slippage and rejected orders |
| R09 | Risk controls | Deterministic position and loss limits, duplicate protection and the emergency controls below |
| R10 | Audit | Record inputs, predictions, owner decisions, simulated or executed orders and outcomes |
| R11 | Live execution (deferred) | Current regulatory and broker requirements verified (including static IP, undertaking and automation approval where applicable), reconciliation and explicit release approval |
| R12 | Single-user personal operation | No multi-user, sharing, payment or public-facing features |
| R13 | Owner selects stock, direction, capital and horizon | Selection stored and used as the only input scope for strategy generation |
| R14 | Present recommendations with evidence | Each shows supporting evidence, uncertainty and risk |
| R15 | Market reference data | Trading calendar, symbol mapping, corporate actions, halts and circuit limits handled and tested |
| R16 | Cost model | Brokerage, taxes, statutory charges and slippage applied in every evaluation; rates sourced and dated |
| R17 | No information leakage | Historical index or pilot membership; publication time and first-availability time stored separately; only data available at decision time is used; point-in-time corporate actions; conservative availability for historical news; leakage controls below; language-model features evaluated on data after the model's training cutoff |
| R18 | Safe behaviour on provider or network outage | Stale or missing data blocks new entries, raises an alert and follows a defined rule for open positions; backfill marked as backfilled |
| R19 | Version datasets, features and models | Any prediction can be traced to the exact versions used |
| R20 | News-versus-price experiment | Same periods, stocks and costs; incremental value reported, including a negative result |
| R21 | Data rights register | Per source: collection, storage, ML training, backtesting and derived data or model rights, with evidence and date |
| R22 | Monitor model drift and market regime | Defined metrics and review trigger; no automatic retraining into use without owner approval |
| R23 | Event-extraction model controls | Model and data terms recorded; spending limit (currently ₹0); prompt-injection tests; external text treated as data |
| R24 | Two prediction engines, intraday and swing, on shared infrastructure (owner decision) | Separately versioned, validated, costed and reported; each has its own release gate |
| R25 | Intraday horizons: 15, 30, 60 minutes and remaining session | Prediction frequency and decision times configurable and fixed before evaluation; horizons that do not fit before square-off are not issued; NO TRADE supported |
| R26 | Intraday features | Minute price and volume, technical indicators, opening range, intraday volatility and volume, news events, market direction, sector strength, external signals; all point-in-time |
| R27 | Trading session, exchange calendar and pre-market processing | Sessions, holidays and special sessions handled; pre-market information timestamped |
| R28 | Minute candle validation and freshness | Duplicate, invalid, missing and late candles detected; stale data gives NO TRADE |
| R29 | Real-time event processing | End-to-end latency from source to signal measured against a limit set at T04 |
| R30 | Intraday entry and exit monitoring | Replay and live-paper tests cover gaps, outages and unfilled orders |
| R31 | Broker product rules | Intraday product, margin, short-selling and square-off rules verified from official sources and dated |
| R32 | No unintended overnight exposure | Square-off starts before a configured deadline ahead of the broker's; failures raise an alert and are reported as unresolved |
| R33 | Intraday cost model and limits | Costs, position limits and loss limits separate from swing |
| R34 | Conservative fill and stop simulation | Latency, slippage and partial or no fill modelled; if target and stop fall in the same candle and order is unknown, assume the stop |
| R35 | No reconstruction of intraday execution from daily candles | Intraday simulation requires intraday data |

## Proposed prediction targets for the swing engine (not approved)
Decision timestamp: 8:00 PM IST on trading day t. Only data available by then is used. Reference entry: open of session t+1. Three separate targets:

| Horizon | Reference exit |
|---|---|
| 1 session | Close of t+1 |
| 2 sessions | Close of t+2 |
| 3 sessions | Close of t+3 |

Reference returns are defined separately from actual strategy execution returns. Net-of-cost profitability is evaluated with the Phase 4 cost-aware harness (transaction costs and slippage). Pass thresholds and the stop criterion are fixed at T04, before training.

The 1-session target (open to close of t+1) is a same-day trade: for execution it is evaluated under intraday costs and product rules, and stays prediction-only until intraday simulation passes its gate. Initial multi-session swing simulation and execution use the 2 and 3-session horizons and are long-only. An optional pre-market refresh is a separately versioned prediction.

## Model evaluation
Report separately for intraday and swing: directional and balanced accuracy, probability calibration and Brier score, return prediction error, prediction interval coverage, Precision@K, net-of-cost returns, maximum drawdown, profit factor, risk-adjusted performance and turnover. No arbitrary accuracy targets. Thresholds, risk limits, evaluation windows and stop criteria are set at T04, before training and final-test evaluation. If news does not add predictive value, keep it for research or explanation only.

## Leakage controls
- Chronological walk-forward validation.
- Purge training samples whose label windows overlap validation or test periods.
- Keep a final untouched test period; no hyperparameter tuning on it.
- Fit feature transformations on training data only.
- Point-in-time company membership and corporate actions.
- Conservative treatment of historical news availability.

## Proposed approval boundaries (not approved)
One approval covers one strategy version: instrument, side, maximum quantity and capital, entry conditions, exit conditions, stop-loss, targets, trailing rules, expiry and risk parameters. Actions explicitly permitted inside it need no repeated approval. Anything outside it needs new approval. The software must never on its own increase exposure, switch instruments, extend expiry or alter approved risk parameters. Live execution is deferred; whether pre-authorised exits are permitted for live orders must be confirmed with the broker before Phase 13.

## Emergency controls
Three distinct owner actions:
1. Pause new entries.
2. Cancel pending orders.
3. Attempt emergency exit of open positions.

Rejected or unfilled exits are handled and unresolved positions reported. An emergency exit is never assumed to succeed.

## Non-functional requirements
UTC storage with IST display; reproducible environments with pinned versions; secret isolation; retry with backoff; fail closed on stale data; local dashboard not exposed publicly.

To be given measurable values at T04: data and decision latency, availability during market hours, backup and restore, data retention, dashboard access control, clock synchronisation, logging.

## Testing and validation requirements
Define the detailed plan before ingestion code (Phase 2), covering: data quality and provenance; leakage checks; API contracts; unit and integration tests; failure injection (outage, stale data, duplicates); risk limits and kill switch; security and secret scanning; a minimum paper-trading period with pass criteria, separately for intraday and swing; intraday paper trading uses live market data and live news.

No requirement is yet certified implemented.

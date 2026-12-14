# Roadmap | draft v0.4 (proposed, T02-B) | gated, estimates not commitments
Intraday and swing are both in the initial release (owner decision). Each passes its own gates.

| Phase | Shared and swing deliverable | Intraday deliverable | Exit gate |
|---|---|---|---|
| 0 | Documentation and audit corrections | Scope change recorded | Owner approves T02-B |
| 1 | T03 feasibility: daily prices, news, reference sources | Minute prices, live data, live news, broker rules | Permissions and samples recorded; scope and costs agreed |
| 2 | Small collection prototype | Minute and live-feed capture | Test plan approved; validated samples with provenance, timestamps, deduplication |
| 3 | Historical storage and validation | Minute-candle validation | Point-in-time, versioned datasets pass quality checks |
| 4 | Daily price-only baseline and technical analysis | Minute price-only baseline | Cost-aware walk-forward harness per mode; leakage audit |
| 5 | Financial news intelligence | Real-time event processing | Labelled evaluation; measured latency |
| 6 | Swing prediction models | Intraday prediction models | Calibration; news incremental value reported per mode |
| 7 | Scanner and ranking | Intraday scan with NO TRADE | Ranking compared with baseline |
| 8 | Additional sources | Additional sources | Measured benefit; ensemble revalidated |
| 9 | Strategy generation | Intraday templates and square-off | Invalid plans rejected |
| 10 | Backtesting and risk | Conservative intraday fill simulation | Cost-aware replay and risk tests per mode |
| 11 | Personal dashboard | Time-limited intraday approvals | Selection and approval flow tested |
| 12 | Swing paper trading | Intraday paper trading on live data | Each mode meets its own period and pass criteria |
| 13 | Optional Zerodha integration | Product and square-off rules | Regulatory and broker review; explicit approval |
| 14 | Continuous improvement | Continuous improvement | Drift monitoring; approved retraining |

Within a phase, shared and daily-data work can proceed while intraday data is unresolved; an unmet intraday gate blocks only the intraday release. Do not advance merely because a calendar date arrives.

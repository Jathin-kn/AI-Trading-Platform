# Roadmap | draft v0.2 (proposed, T02-B) | gated, estimates not commitments
| Phase | Deliverable | Exit gate |
|---|---|---|
| 0 | Documentation and audit corrections | Owner reviews and approves T02-B |
| 1 | Data source feasibility (T03) | Required sources have recorded permissions and samples; scope and costs agreed |
| 2 | Small data collection prototype | Test plan approved; validated sample with provenance, timestamps and deduplication |
| 3 | Historical data storage and validation | Point-in-time, versioned datasets pass quality checks |
| 4 | Price-only baseline and technical analysis (V0, V1) | Cost-aware walk-forward evaluation harness; leakage audit |
| 5 | Financial news intelligence | Labelled event evaluation and reproducible features |
| 6 | AI prediction models (V2) | Calibration; news shows or fails to show incremental value over baseline |
| 7 | Market scanner and stock ranking | Ranking compared with baseline |
| 8 | Additional sources (V3, V4) | Each addition justified by measured benefit; ensemble and ranking revalidated (V5) |
| 9 | Trading strategy generation (V6) | Only validated templates; invalid plans rejected |
| 10 | Strategy backtesting and risk management | Cost-aware replay and risk tests |
| 11 | Personal dashboard | Owner selection and approval flow tested |
| 12 | Paper trading | Agreed period and pass criteria met; reconciliation tested |
| 13 | Optional controlled Zerodha integration | Current regulatory and broker review; explicit approval |
| 14 | Continuous improvement (V7) | Drift monitoring; controlled, approved retraining |

The evaluation harness (walk-forward splits, cost model, leakage checks) is built in Phase 4 and reused; Phase 10 adds strategy-level replay. Do not advance merely because a calendar date arrives. An unavailable optional source does not block unrelated work.

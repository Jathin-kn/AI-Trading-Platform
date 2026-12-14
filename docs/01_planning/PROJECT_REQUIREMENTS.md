# Requirements | draft
| ID | Requirement | Acceptance criterion |
|---|---|---|
| R01 | Collect market, news, forex and broker inputs | Approved source; sample validated; provenance retained |
| R02 | Extract events and company impact | Labelled evaluation set; duplicate stories grouped; evidence linked |
| R03 | Predict direction and price ranges | Walk-forward evaluation, calibrated probabilities and interval coverage |
| R04 | Rank opportunities | Compare net returns and ranking quality against price-only baseline |
| R05 | Human approval | Persist instrument, side, quantity, limits, expiry and strategy version |
| R06 | Generate strategy | Schema-validated parameters from tested templates; reject invalid plans |
| R07 | Monitor entry, exit, trailing stops and range | Replay tests cover gaps, stale ticks and market close |
| R08 | Paper execution | Simulate fills, costs, slippage and rejected orders |
| R09 | Risk controls | Enforce position and loss limits, kill switch, duplicate protection |
| R10 | Audit | Record inputs, predictions, approvals, orders and outcomes |
| R11 | Live execution (deferred) | Compliance, broker permissions, reconciliation and explicit release approval |

Nonfunctional: UTC storage with IST display; reproducible environments; secret isolation; retry/backoff; fail closed on stale data; version models and datasets. Performance thresholds, capital, budget and retention are TBD. No requirement is yet certified implemented.

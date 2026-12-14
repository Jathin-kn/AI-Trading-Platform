# Requirements | draft v0.2 (proposed, T02-B)
R01-R11 keep their original IDs. R12 onwards are new. No ID was renumbered.

## Functional requirements
| ID | Requirement | Acceptance criterion |
|---|---|---|
| R01 | Collect market, news, forex, global, announcement and accessible broker inputs | Source permitted per R21; sample validated; provenance retained |
| R02 | Extract events and affected companies, sectors and expected impact | Labelled evaluation set; duplicate stories grouped; contradictory reports flagged, not silently merged; evidence linked |
| R03 | Predict direction, expected return and price ranges | Walk-forward evaluation; calibrated probabilities and interval coverage; target and thresholds fixed before training |
| R04 | Scan and rank opportunities | Net returns and ranking quality compared with price-only baseline |
| R05 | Owner approves the complete, validated strategy | Persist instrument, side, quantity or capital, limits, horizon, expiry and strategy version |
| R06 | Generate strategy after selection and before approval | Parameters from tested templates, schema-validated; shows entry, exit, stop-loss, targets, trailing rules, expiry and maximum exposure; invalid plans rejected |
| R07 | Monitor and execute only within the approved boundaries | Replay tests cover gaps, stale ticks, halts and market close |
| R08 | Paper execution | Simulate fills, costs, slippage and rejected orders |
| R09 | Risk controls | Deterministic position and loss limits, kill switch, duplicate protection |
| R10 | Audit | Record inputs, predictions, owner decisions, simulated or executed orders and outcomes |
| R11 | Live execution (deferred) | Current regulatory and broker requirements verified (including static IP, undertaking and automation approval where applicable), reconciliation and explicit release approval |
| R12 | Single-user personal operation | No multi-user, sharing, payment or public-facing features |
| R13 | Owner selects stock, direction, capital and horizon | Selection stored and used as the only input scope for strategy generation |
| R14 | Present recommendations with evidence | Each shows supporting evidence, uncertainty and risk |
| R15 | Market reference data | Trading calendar, symbol mapping, corporate actions, halts and circuit limits handled and tested |
| R16 | Cost model | Brokerage, taxes, statutory charges and slippage applied in every evaluation; rates sourced and dated |
| R17 | No information leakage | Historical index or pilot membership; publication time and first-availability time stored separately; only data available at decision time is used; language-model features evaluated on data after the model's training cutoff |
| R18 | Safe behaviour on provider or network outage | Stale or missing data blocks new entries, raises an alert and follows a defined rule for open positions; backfill marked as backfilled |
| R19 | Version datasets, features and models | Any prediction can be traced to the exact versions used |
| R20 | News-versus-price experiment | Same periods, stocks and costs; incremental value reported, including a negative result |
| R21 | Data rights register | Per source: collection, storage, ML training, backtesting and derived data or model rights, with evidence and date |
| R22 | Monitor model drift and market regime | Defined metrics and review trigger; no automatic retraining into use without owner approval |
| R23 | Event-extraction model controls | Model and data terms recorded; spending limit (currently ₹0); prompt-injection tests; external text treated as data |

## Proposed prediction target for the swing pilot (not approved)
Signal computed after the close of session t; entry assumed at the open of session t+1; exit by the close of session t+3; label is the return net of R16 costs. Pass thresholds and the stop criterion are to be fixed at T04, before training.

## Proposed approval boundaries (not approved)
One approval covers one strategy version: instrument, side, maximum quantity and capital, entry conditions, and exits (stop-loss, targets, trailing rules) pre-authorised inside it. Any change needs new approval. Unfilled entries expire with the validity window. The owner can cancel, square off or use the kill switch at any time. Whether pre-authorised exits are permitted for live orders must be confirmed with the broker before Phase 13.

## Non-functional requirements
UTC storage with IST display; reproducible environments with pinned versions; secret isolation; retry with backoff; fail closed on stale data; local dashboard not exposed publicly.

To be given measurable values at T04: data and decision latency, availability during market hours, backup and restore, data retention, dashboard access control, clock synchronisation, logging.

## Testing and validation requirements
Define the detailed plan before ingestion code (Phase 2), covering: data quality and provenance; leakage checks; API contracts; unit and integration tests; failure injection (outage, stale data, duplicates); risk limits and kill switch; security and secret scanning; a minimum paper-trading period with pass criteria.

No requirement is yet certified implemented.

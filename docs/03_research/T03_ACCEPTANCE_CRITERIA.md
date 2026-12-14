# T03 acceptance criteria | v0.4 | numeric targets provisional, not owner-approved
Source classifications: PASS, CONDITIONAL, FAIL, UNVERIFIED, DEFERRED (recorded in the "Final suitability" column of DATA_SOURCE_COMPARISON.xlsx).

## Historical data targets
| Data | Minimum | Preferred |
|---|---|---|
| Daily OHLCV | 3 years | 5 years |
| 1-minute OHLCV | 6 months | 2 years |
| 5 and 15-minute OHLCV (may be derived from validated 1-minute) | 1 year | 3 years |
| Financial news | 2 years | 5 years |
| Timestamped intraday news | 6 months | 2 years |

Deriving 5 and 15-minute data from 1-minute data only meets their 1-year minimum if the 1-minute history is at least 1 year.

## Price criteria
- All ten pilot stocks covered; raw prices plus adjusted prices or reproducible adjustment factors; spot-check against an independent source.
- Daily: at least 99.5% of expected sessions, measured per stock against the exchange calendar.
- Minute: coverage measured per stock and session; threshold to be set before testing.
- Missing records flagged, never silently filled. No unresolved duplicate or invalid OHLC records.
- Historical index, liquidity measure and selection date defined before testing; delisted, renamed and merged companies included where relevant to the pilot universe.
- Reproducible access.

## News criteria
- Publication timestamps with known timezone; identifiable publisher and article; company identification; enough content for event extraction; duplicate detection; Indian equity coverage.
- Conservative historical availability assumptions defined before testing.
- Reference sample of at least 50 independently identified corporate events across the pilot universe, with documented sampling method to avoid cherry-picking.
- Provisional thresholds: relevant event coverage at least 70%; company identification precision at least 90%; valid publication timestamps and traceable source for 100% of accepted records.
- News versus price-only comparison uses identical overlapping periods and stock universes.

## Live data criteria (intraday paper trading)
- Live market data and live news available with permission for personal use.
- Latency, gaps, reconnection and rate limits measured on samples; limits set before testing.

## All sources
- Mandatory sample validation.
- Collection, storage, ML training, backtesting and other usage permissions recorded separately. Unclear is not PASS.
- Every non-PASS result names the unmet criterion and required resolution.
- Record limitations; do not assume free providers meet these targets or invent capabilities.

## Research sequence
T03.01 daily prices; T03.02 minute prices; T03.03 historical news; T03.04 live market data; T03.05 live news; T03.06 forex; T03.07 global indices and commodities; T03.08 corporate announcements; T03.09 brokerage research; T03.10 trading costs and broker product rules; T03.11 pricing and comparison; T03.12 sample validation; T03.13 final provider selection.

# T03 acceptance criteria | provisional, not owner-approved
Source classifications: PASS, CONDITIONAL, FAIL, UNVERIFIED, DEFERRED (recorded in the "Final suitability" column of DATA_SOURCE_COMPARISON.xlsx).

## Historical equity prices
- At least three years of daily OHLCV, preferably five.
- All ten pilot stocks covered.
- At least 99.5% of expected trading sessions.
- No unresolved duplicate or invalid OHLC records.
- Documented corporate-action handling.
- Reproducible access.
- Suitable personal research permissions.
- Mandatory sample validation.

## Historical financial news
- At least two years, preferably five.
- Publication timestamps with known timezone.
- Identifiable publisher and article.
- Company identification.
- Enough content for event extraction.
- Duplicate detection.
- Recorded or conservatively estimated historical availability.
- Demonstrated Indian equity coverage.
- Suitable personal research permissions.
- Mandatory sample validation.

## Additions proposed by Claude, awaiting ChatGPT review and owner approval
1. Measure session coverage per stock against the exchange calendar; flag gaps, never fill silently.
2. Name the index, liquidity measure and selection date; the date precedes the test period.
3. Cover stocks later delisted, renamed or merged.
4. Require raw and adjusted prices; spot-check against a second source.
5. The news-versus-price comparison uses only the overlapping period.
6. State the availability delay rule before testing.
7. Record permissions separately for collection, storage, ML training and backtesting; unclear is not PASS.
8. Each non-PASS verdict names the unmet criterion.

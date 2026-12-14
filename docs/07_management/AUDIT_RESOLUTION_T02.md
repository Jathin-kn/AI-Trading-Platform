# Audit resolution: T02-A and T02-B
Date: 2026-12-14. Audited commit: cf78535b5be2aa575c6da55bf2ada91302c220e6.
Status key: **Applied** = written into this branch, pending owner approval. **Open** = still unresolved. **Deferred** = to a later gate. Acceptance by ChatGPT is not owner approval.

## ChatGPT review (from the T02-B brief)
ChatGPT reported reading the GitHub repository. It accepted C01, C02 and H01-H11 as a basis for proposed corrections, asked that Medium, Low and Suggestion items be addressed without unnecessary complexity, and added N01-N08. The brief gave no per-finding evidence and no T03 pass/fail criteria.

## Findings and resolutions
| ID | Sev. | File | Claude finding and reason | Recommended correction (blocks) | ChatGPT | Resolution | State |
|---|---|---|---|---|---|---|---|
| C01 | Critical | Data sources, master | NSE website is a candidate; terms bar scraping, storage without consent and simulation | Licensed data or written permission (T03, T05) | Accepted | R21, K19 | Open |
| C02 | Critical | Master, R01, R03, R10 | Kite terms restrict databases and derivative works; ML use not named | Written answer or other source (T04, T05, T07) | Accepted | R21, K19 | Open |
| H01 | High | Status, handover, tracker | Scope and budget undefined though T03 needs them | Provisional limits (T03) | Accepted | D08, D09 | Applied |
| H02 | High | Data register | Required columns missing | Add columns (T03) | Accepted | Register expanded | Applied |
| H03 | High | Master, R05, R06 | Approval preceded strategy | Generate and validate first (T04) | Accepted | Workflow, R05, R06, D10 | Applied |
| H04 | High | R05, R07, R09 | Approval boundaries undefined | Coverage, expiry, cancel, square-off (T04, T08) | Accepted | Proposed boundaries | Open: owner approval and broker confirmation |
| H05 | High | R03, R04 | No target or pass threshold | Fix before training (T07) | Accepted | Proposed swing target | Open: thresholds |
| H06 | High | R02, R03 | Survivorship, corporate-action and hindsight leakage | Point-in-time controls (T05-T07) | Accepted | R15, R17, K21 | Applied |
| H07 | High | Master | News edge unproven after delay and costs | Early go/no-go test (gates T07) | Accepted | R20, K15 | Open: stop criterion |
| H08 | High | Requirements, risks | Personal use not binding | State single user, no sharing | Accepted | R12, D07 | Applied |
| H09 | High | Roadmap, R11 | Live algo conditions missing | Capture at release gate (Phase 6, now 13) | Accepted, deferred | R11, K22 | Deferred |
| H10 | High | Testing | No test strategy | Define coverage (T05) | Accepted | Testing requirements section | Applied; detailed plan open |
| H11 | High | Protocol | Same-commit rule with no assured repo access; no reviewer for Claude | Commit hash and cross-review | Accepted; read access reported | Protocol updated | Applied; recheck after repo is private |
| M01 | Medium | Requirements | Missing calendar, mapping, halts, charges, alerts, backfill, source health | Add requirements (T04) | Where appropriate | R15, R16, R18 | Applied |
| M02 | Medium | Requirements | No measurable non-functional targets | Add values (T04) | Where appropriate | Listed for T04 | Open |
| M03 | Medium | Master | Intraday and swing treated alike | Pilot one mode (T04) | Where appropriate | Swing first, long-only | Applied; broker rules open |
| M04 | Medium | Master, roadmap | Two starting scopes | Name pilot set | Where appropriate | 10 stocks; selection rule to be fixed | Open: stock list |
| M05 | Medium | Master | Too many data types at once | Stage them | Where appropriate | V0-V7 | Applied |
| M06 | Medium | Stack | Early TimescaleDB; monitor process; unpinned versions (T05) | Simplify and pin | Where appropriate | Architecture principles | Applied; pinning at Phase 2 |
| M07 | Medium | Master, R07 | Laptop sleep and outages | Decide hosting before paper trading | Where appropriate | R18; hosting undecided | Deferred |
| M08 | Medium | R02 | Extraction model, cost and injection tests undefined (T06) | Specify | Where appropriate | R23 | Applied; model choice open |
| M09 | Medium | .gitignore, AGENTS | Missing ignore rules and secret scan (T05) | Extend and scan | Where appropriate | Not changed: outside documentation-only scope | Open: before Phase 2 |
| M10 | Medium | Registers | Binary trackers give no readable diffs | CSV or Markdown | Where appropriate | Kept .xlsx as the brief asks | Open: owner choice |
| L01 | Low | Tracker, status | T02 status and missing T02-A | Correct | Where appropriate | T02-A, T02-B added | Applied |
| L02 | Low | Decision log | Ambiguous approval | Clarify | Where appropriate | D13 | Applied |
| L03 | Low | README | Stale Git setup steps | Update | Where appropriate | README updated | Applied |
| L04 | Low | docs/ | Empty folders, no index | Add index | Where appropriate | README index | Applied |
| S01 | Suggestion | Roadmap | Baseline after news features | Move earlier | Adopted | Phase 4 | Applied |
| S02 | Suggestion | Protocol | No branch or approval convention | Add | Adopted | Protocol | Applied |
| S03 | Suggestion | src/ | No package layout | Define at prototype | Where appropriate | No change | Deferred |

## Additional findings from ChatGPT
| ID | Finding | Resolution | State |
|---|---|---|---|
| N01 | Repository was public at audit; briefly private; made public again temporarily by owner | K11, D14 | Open: accepted temporarily by owner |
| N02 | Rights for derived data and models unclear | R21, K12 | Open |
| N03 | Availability time differs from publication time | R17, K13 | Applied |
| N04 | Safe behaviour in provider outage | R18, K14 | Applied; open-position rule to be defined |
| N05 | News versus price experiment | R20, K15 | Applied |
| N06 | Version data, features, models | R19, K16 | Applied |
| N07 | Contradictory and duplicate reports | R02, K17 | Applied |
| N08 | Drift and regime change | R22, K18 | Applied |

## Claude's review of the T02-B direction
| ID | Concern | Proposal |
|---|---|---|
| V01 | ₹0 budget: Kite market data needs a paid plan (₹500 per month per key when checked 2026-12-14) and the NSE website is not a clean substitute | Make a permitted free price source the first price question in T03 |
| V02 | Cost-aware backtesting appears only at Phase 10 but the Phase 4 baseline needs it | Harness in Phase 4 (written into roadmap) |
| V03 | Multi-session short positions may not be available in cash equities | Long-only pilot until the broker confirms |
| V04 | 10 stocks is a small sample, and choosing them with today's knowledge biases results | Fix the selection rule at a past date; report uncertainty |
| V05 | Making the repository private may end ChatGPT's read access | Recheck access; otherwise owner supplies diffs |

## Outstanding owner decisions
1. Approve, amend or reject this branch.
2. When to make the repository private again (D14).
3. Confirm provisional defaults (D08, D09) and the 10-stock selection rule.
4. Approve the approval boundaries and prediction target; set pass thresholds and stop criterion.
5. Approve or reject moving registers to CSV (D17).
6. Approve the T03 acceptance criteria (D18).

## ChatGPT independent review of commit 382853599d5a70a8c582fe1c1a531283514ea72a
Base cf78535b5be2aa575c6da55bf2ada91302c220e6. Outcome: substantially acceptable; minor corrections required; owner approval still required.

| Ref | Correction requested | Applied in | State |
|---|---|---|---|
| A | Separate 1, 2, 3-session targets; 8:00 PM IST; reference vs execution returns | Requirements | Applied, provisional |
| B | Explicit leakage controls | Requirements, R17 | Applied |
| C | Separate prediction and strategy engines | R03, R06 | Applied |
| D | Approval boundaries | Requirements | Applied, provisional |
| E | Three emergency controls; exits not guaranteed | Requirements, R09 | Applied |
| - | Budget and pilot defaults | Master, D15, D16 | Applied, provisional |
| - | CSV registers | D17 | Open: owner approval |
| - | T03 criteria | T03_ACCEPTANCE_CRITERIA.md | Applied, provisional |

This changes the H05 target from a single three-day label to three horizons, and settles V02 and V03 from an engineering view. V01 is handled in T03; V04 is addressed by the historical selection rule, with sample size still a limitation.

## ChatGPT final review of commit b7f4180cadbe65fb5c8cfdd9ba48f6233dfdc6a8
Engineering review: PASS for that commit; recommended for owner approval and merge. ChatGPT did not open the binary Excel registers; spreadsheet validation is Claude's evidence. It recommended CSV registers (D17, owner approval needed).

## Owner scope change after that review
Intraday added to the initial release (D19). This is a material change: the PASS does not cover it and the new commit needs review.

Effect on findings: M03 is now handled by separate engines and gates (R24, R33), not by piloting one mode. H09, H04 and M07 become more urgent for intraday.

## Current owner decisions outstanding
1. Approve, amend or reject the branch and merge.
2. Numeric data targets, news thresholds, prediction horizons and decision times.
3. How intraday strategies are approved within their short validity windows.
4. Approval boundaries; pass thresholds and stop criteria (T04).
5. CSV migration (D17).
6. When to make the repository private (D14).
This list replaces the earlier one above.

# Decision log
| ID | Date | Decision | Status | Rationale |
|---|---|---|---|---|
| D01 | 2026-12-14 | Human makes trade decision | User stated | Preserve control |
| D02 | 2026-12-14 | Create starter documentation | User approved | Maintain continuity |
| D03 | 2026-12-14 | Python, private GitHub, local development | Proposed | Reproducibility |
| D04 | 2026-12-14 | Nifty 100, intraday/3-day scope | Proposed | Bound data needs |
| D05 | 2026-12-14 | Validated templates and paper-first execution | Proposed | Reduce execution risk |
| D06 | 2026-12-14 | Working name AI Trading Platform | Provisional | No name selected |
| D07 | 2026-12-14 | Exclusively personal use; no commercialisation, other users, third-party funds or sale of recommendations | User stated (relayed in T02-B brief) | Bounds scope and risk |
| D08 | 2026-12-14 | Pilot: 10 liquid NSE stocks, daily data, swing up to three sessions, intraday later. Supersedes the Nifty 100 starting scope in D04 | Provisional | Validate method on small scope |
| D09 | 2026-12-14 | Additional operating budget ₹0; no paid service without approval | Provisional | Cost control |
| D10 | 2026-12-14 | Generate and validate strategy before owner approval | Proposed (audit H03) | Approve an actual strategy version |
| D11 | 2026-12-14 | Modular Python application; no enterprise infrastructure | Proposed (T02-B) | Avoid premature complexity |
| D12 | 2026-12-14 | ChatGPT leads T03; Claude reviews | Proposed (T02-B) | Matches agreed roles |
| D13 | 2026-12-14 | D02 approved creating the starter documents, not their content | Proposed (audit L02) | Removes ambiguity |
| D14 | 2026-12-14 | Repository temporarily public for AI collaboration during research; recommended private before implementation, sensitive data or broker integration | User stated | Gives reviewers access; security risk K11 |
| D15 | 2026-12-14 | ₹0 applies to research and initial prototype; operating budget set after feasibility. Clarifies D09 | Provisional | Do not fix a permanent limit early |
| D16 | 2026-12-14 | Long-only swing pilot; 1, 2 and 3-session targets; decision time 8:00 PM IST | Provisional | ChatGPT review of 3828535 |
| D17 | 2026-12-14 | CSV as canonical register format, Excel as generated report only; no data discarded | Proposed, needs owner approval | Readable diffs, one source of truth |
| D18 | 2026-12-14 | T03 acceptance criteria in docs/03_research/T03_ACCEPTANCE_CRITERIA.md | Provisional | Define pass/fail before research |
| D19 | 2026-12-14 | Intraday is included with swing in the initial planned release, subject to data, validation and paper-trading gates. Supersedes "intraday later" in D08 and the swing-first scope in D16 | User stated (owner decision) | Owner scope change |
| D20 | 2026-12-14 | Separate intraday and swing engines on shared modular infrastructure | Proposed (T02-B) | Different data, costs and rules |
| D21 | 2026-12-14 | Intraday horizons 15, 30, 60 minutes and remaining session; data-history targets and news thresholds | Provisional | Pending feasibility |
| D22 | 2026-12-14 | 1-session target is same-day for execution, prediction-only at first; swing simulation uses 2 and 3 sessions | Provisional | Avoid daily-candle execution assumptions |

Append changes with evidence, alternatives and approval; do not erase history.

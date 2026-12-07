# Validation and limitations

## Evidence recorded on 7 December 2026

| Checkpoint | Result |
| --- | --- |
| Docker, React, FastAPI and PostgreSQL deployment | Passed on the local Windows environment |
| Original dataset technical audit | 35/35 groups passed |
| Original dataset economic audit | Rejected; excessive stock and insufficient sales |
| Calibrated dataset generation | Completed; 132,374 operational rows |
| Calibrated technical audit | 35/35 groups passed |
| Control Tower v3.1 regression audit | 35/35 groups passed |
| Analytical SQL validation | Passed; tested raw reads/writes and view updates denied to BI role |
| DAX validation | 15/15 benchmark outputs matched |
| Power BI report rendering | Three pages rendered; stock-table error corrected |
| Local AI v3.2 | Candidate only; mocked and SQLite tests reported, real model validation pending |

The technical audit comprises five infrastructure checks, two schema checks, four integrated transaction groups and 24 reconciliation checks across live and isolated data. Test transactions were rolled back. The principal differences for general ledger, inventory, receivables and payables were all zero.

## Economic calibration

| Metric | Original | Calibrated |
| --- | ---: | ---: |
| Revenue over 24 months (BRL) | 4,049,186.00 | 31,349,588.11 |
| Material margin | 61.78% | 44.59% |
| Closing inventory (BRL) | 43,442,723.93 | 766,403.26 |
| Stock coverage at average material cost of sales | 673.75 months | 1.06 months |
| Payroll / revenue | 162.17% | 20.95% |
| Simplified result (BRL) | -4,270,999.07 | 6,965,402.82 |

The calibrated scenario is more internally plausible, not a claim of industry benchmarking. It retains 178 below-cost sales, overdue receivables and a revenue budget shortfall. No commercial stock positions without invoiced sales in the previous 12 months were identified in the audited scenario.

## Known limitations

- No authentication, user-level access control, posting-period closing or systematic reversals.
- Simplified single-material orders, payment terms, payroll and manufacturing costs; no tax or full depreciation model.
- Demand-driven synthetic generation uses known demand; it is not a validated forecasting or MRP engine.
- No historical inventory or receivable snapshot model, comprehensive ageing histories or full industrial income statement.
- No load, concurrency, security, restore or complete visual interaction certification.
- No real local model evaluation yet; AI responses must be compared against SQL evidence and may be incorrect.
- Initial source consolidation and clean-clone reproduction remain unverified. GitHub Actions execution is not established.

These are explicit boundaries of the educational MVP, not production readiness claims.

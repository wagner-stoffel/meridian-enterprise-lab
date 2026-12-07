# Business intelligence

## Analytical layer

The `meridian_analytics` schema exposes six dimensions and five facts. The `meridian_bi` role is intended for read-only access to these views. The installation and validation SQL do not change business records.

```powershell
$cf = @('-f','compose.yaml','-f','compose.calibrated.yaml')
Get-Content -Raw .\bi\stage06\install-bi.sql | docker compose @cf exec -T db psql -X -v ON_ERROR_STOP=1 -U lab -d meridian_calibrated
docker compose @cf exec db psql -X -U lab -d meridian_calibrated -c '\password meridian_bi'
docker compose @cf exec -T db psql -X -v ON_ERROR_STOP=1 -U lab -d meridian_calibrated -c 'ALTER ROLE meridian_bi LOGIN;'
Get-Content -Raw .\bi\stage06\validate-bi.sql | docker compose @cf exec -T db psql -X -v ON_ERROR_STOP=1 -U lab -d meridian_calibrated | Tee-Object -FilePath .\bi-validation.txt
```

Set a unique local password interactively and never commit it. Expect `BI VALIDATION COMPLETE`, `raw_read`, `raw_insert` and `view_update` all false, and zero invoice-count difference. This validation concerns the calibrated database, not all databases in the cluster.

## Power BI Desktop

Connect using PostgreSQL, server `localhost:5433`, database `meridian_calibrated`, user `meridian_bi` and the local password. Select Import mode and the eleven analytical views. Rename queries without the schema prefix. Use fixed decimal types for monetary columns, dates for date fields and text for codes and periods. Refresh manually to retrieve current data.

| Dimensions | Facts |
| --- | --- |
| dim_unit | fact_sales |
| dim_material | fact_stock |
| dim_partner | fact_open_items |
| dim_center | fact_gl |
| dim_account | fact_budget_actual |
| dim_month | |

The validated TMDL v2 script defines 15 intended relationships and 21 measures. Remove conflicting automatically generated relationships before applying it to a fresh model. Preserve the existing Portuguese measure names and table identifiers; report definitions depend on them. Run the supplied DAX validation query after applying the model.

The report consists of three pages:

| Page | Content |
| --- | --- |
| Commercial Intelligence | Revenue, material margin, invoice counts, ticket size, exceptions and filters |
| Financial Intelligence | Current liquidity, ageing, budgets and period results |
| Operational Intelligence | Inventory position, availability, composition and unit/material table |

The PBIR installer v1.1 and stock-table patch have been exercised on the deployed Power BI Desktop project. Preserve the corrected local PBIP definitions as the preferred report source, after reviewing them for credentials and local paths. For reconstruction from blank report pages, use the installer and stock-table fix, then import the supplied theme if required. The original installer had a Windows PowerShell path-array binding problem; use the corrected version.

## Analytical semantics

Commercial sales use invoice date; the ledger uses posting date. These may diverge across periods. Current inventory and open-item balances are snapshots, not historical balances. The cash measure represents the current balance; do not interpret date filtering as historical reconstruction. The budget has cost-centre and period granularity, not material granularity. Ageing changes with the refresh date. Material margin excludes full industrial overhead. Fifteen benchmark outputs matched the audited data; not every filter interaction has been exhaustively checked.

## Publication

Prefer the PBIP, Report and SemanticModel text definitions over a binary PBIX. Exclude `.pbi`, caches, local settings and credentials. The existing report is in Portuguese/English mixed operational labels; the public documentation is English. Power BI Desktop is sufficient for local analysis; cloud publication is not required. The actual report and model source definitions remain to be consolidated into the public repository.

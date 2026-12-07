# Architecture and data model

## Principles

Separate presentation, business rules, persistence, analytics and language-model inference. PostgreSQL is the transactional source of truth; CSV is an exchange format rather than the primary datastore. The original and calibrated databases share a PostgreSQL cluster and persistent Docker volume.

| Service | Responsibility |
| --- | --- |
| `web` | React Control Tower, navigation, forms and API proxy |
| `api` | FastAPI validation, business transactions, exports and alerts |
| `db` | PostgreSQL persistence and referential integrity |
| `ollama` (v3.2 candidate) | Local text generation from selected evidence |

Power BI Desktop is an external analytical consumer using a dedicated read-only role on the calibrated analytical schema.

## Business flows

```mermaid
flowchart LR
    P[Purchase order] --> R[Goods receipt]
    R --> Q[Quality release]
    R --> I[Supplier invoice] --> AP[Payment]
    Q --> S[Available stock]
    S --> M[Production] --> T[Transfer]
    T --> O[Sales order] --> D[Delivery] --> B[Billing] --> AR[Collection]
```

This illustrates one possible sequence. Existing finished goods may be sold directly. Accounting entries accompany value and obligation events. Internal transfers and quality releases do not create sales revenue. Production values finished goods using consumed component costs, not full manufacturing absorption costing.

## Organisational structure

| Code | Unit | Location |
| --- | --- | --- |
| F01 | Vale factory | Novo Hamburgo |
| F02 | Serra factory | Caxias do Sul |
| CD01 | Distribution centre | Estância Velha |
| L01 | Centro store | Novo Hamburgo |
| L02 | Sul store | Porto Alegre |
| ADM | Headquarters | Novo Hamburgo |

## Operational data catalogue

| Table | Purpose | Baseline rows |
| --- | --- | ---: |
| units | Organisational units | 6 |
| cost_centers | Cost centres | 18 |
| partners | Customers and suppliers | 680 |
| materials | Material master | 120 |
| stock | Unit/material stock positions | 720 |
| bom | Bill-of-material components | 160 |
| accounts | Chart of accounts | 10 |
| journal | Accounting documents | 27,421 |
| journal_lines | Accounting lines | 54,842 |
| movements | Inventory movements | 21,640 |
| orders | Sales and purchase orders | 8,734 |
| open_items | Financial items, including settled items | 8,734 |
| production | Production orders | 1,731 |
| inspections | Quality inspections | 331 |
| assets | Maintenance assets | 24 |
| maintenance | Maintenance orders | 144 |
| employees | Employees | 72 |
| payroll | Payroll records | 1,728 |
| budget | Monthly budgets | 1,728 |
| transfers | Stock transfers | 3,531 |
| **Total** | | **132,374** |

## API catalogue

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Availability |
| GET | `/api/dashboard` | Executive indicators |
| GET | `/api/alerts` | Operational alerts |
| GET | `/api/balance` | Reconciliation |
| GET | `/api/tables` | Table catalogue |
| GET | `/api/table/{name}` | Paginated records |
| POST | `/api/command` | Validated business transactions |
| GET | `/api/budget-actual` | Budget versus actual |
| GET | `/api/bi/{name}.csv` | Export |
| POST | `/api/ai/diagnose` | Existing diagnosis endpoint |
| GET | `/api/ai/status` | Model status (candidate) |
| GET | `/api/ai/evidence` | Domain evidence (candidate) |
| POST | `/api/ai/ask` | Local model question (candidate) |

The running OpenAPI specification is authoritative for the installed version. The v3.2 candidate uses predefined evidence queries across five domains; it does not execute model-generated SQL or business commands. Read-only database transactions limit evidence collection but do not replace a dedicated least-privilege backend role.

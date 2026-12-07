# Meridian | Enterprise Management Lab

**Integrated ERP · Business intelligence · Operational analytics**

![Status](https://img.shields.io/badge/status-work_in_progress-168d91) ![Version](https://img.shields.io/badge/validated-v3.1.0-168d91)

Meridian is an independent enterprise management and data engineering laboratory. It simulates an industrial and commercial organisation to explore integrated business processes, transactional integrity, commercial planning, controlling, analytics and decision support.

Developed by Wagner Stoffel. All business records are synthetic. The project is intended for local experimentation, learning and portfolio demonstration, not production use.

**Publication status:** Work in progress. This initial public checkpoint documents the validated local implementation. Source consolidation and clean-clone reproduction are pending.

## Architecture

```mermaid
flowchart LR
    User --> Web[React / Nginx]
    Web --> API[Python / FastAPI]
    API --> DB[(PostgreSQL 16)]
    DB --> SQL[Analytical views]
    SQL --> BI[Power BI Desktop]
    API -. Candidate v3.2 .-> AI[Ollama / Qwen 2.5 3B]
```

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, CSS, Nginx |
| Backend | Python, FastAPI, SQLAlchemy |
| Database | PostgreSQL 16 |
| Analytics | SQL, Power BI Desktop, DAX, TMDL, PBIR |
| Local AI | Ollama, Qwen 2.5 3B (candidate; validation pending) |
| Infrastructure | Docker Compose |
| Quality | pytest, Python and SQL audit scripts |
| Version control | Git and GitHub |

## Business capabilities

| Domain | Implemented MVP processes |
| --- | --- |
| Materials management | Purchasing, receipt, stock and transfers |
| Sales | Orders, deliveries and invoicing |
| Finance | Double-entry journals, receivables, payables and settlements |
| Controlling | Cost centres, budgets and material profitability |
| Production | Bills of materials, component consumption and finished goods |
| Quality | Inspection, stock blocking and release |
| Maintenance | Assets and maintenance orders |
| Human resources | Employee records and simplified payroll |
| Master data | Units, partners, materials, accounts and cost centres |
| Business intelligence | Dimensional model and three interactive report pages |
| Artificial intelligence | Rule-based alerts; local language-model analysis prepared for v3.2 |

## Simulated enterprise

Two factories, a distribution centre, two stores and an administrative headquarters. The calibrated dataset covers December 2024 to November 2026 and incorporates demand seasonality, growth, replenishment and payment behaviour.

- 132,374 records across 20 operational tables; seven operational views and eleven additional analytical views.
- 120 materials, 600 customers, 80 suppliers, 72 employees and 18 cost centres.
- 6,873 invoiced sales, 1,861 purchase orders, 1,731 production orders and 3,531 transfers.

### Audited baseline — 7 December 2026

| Metric | Value |
| --- | ---: |
| Revenue | BRL 31,349,588.11 |
| Material cost of goods sold | BRL 17,370,493.29 |
| Material gross profit | BRL 13,979,094.82 |
| Material margin | 44.59% |
| Simplified result | BRL 6,965,402.82 |
| Closing inventory | BRL 766,403.26 |
| Below-cost sales | 178 |
| Revenue budget attainment | 92.93% |

The simplified result is not net profit. Taxation, full industrial overhead allocation and depreciation are not modelled.

## Getting started

See [Deployment and operations](docs/deployment.md) for prerequisites, commands and safe database calibration. The standard Compose configuration starts the original scenario; the calibrated scenario requires a separate generation step. These instructions describe the existing local implementation; a runnable source distribution is not yet published.

| Service | Local endpoint |
| --- | --- |
| ERP | http://localhost:8080 |
| API documentation | http://localhost:8000/docs |
| Health check | http://localhost:8000/api/health |
| PostgreSQL | localhost:5433 |

No paid model API is required. Docker Desktop and other third-party products are subject to their own licensing terms. Initial downloads require internet access.

## Validation and current status

Version 3.1 was deployed on Windows with Docker and PostgreSQL. All 35 automated audit groups passed, with zero differences in the four principal reconciliation checks. The analytical SQL layer and 15 DAX benchmark results were validated. Three Power BI pages rendered successfully after a targeted stock-table fix. Exhaustive visual interaction, load and concurrency tests remain outstanding.

Version 3.2 is a candidate update: the local AI integration has been prepared but has not yet been confirmed on the deployed environment.

## Documentation

- [Architecture](docs/architecture.md)
- [Deployment and operations](docs/deployment.md)
- [Business intelligence](bi/README.md)
- [Validation and limitations](docs/validation.md)
- [Roadmap](docs/roadmap.md)
- [Publication checklist](docs/publication.md)
- [Change history](CHANGELOG.md)

## Safety and licensing

This laboratory does not implement production-grade authentication, authorisation or security controls. Do not expose it publicly or import real personal or business data. Never commit credentials, database dumps or local BI caches.

A source-code licence has not yet been selected. Publication alone does not grant reuse rights; third-party components retain their respective licences.

# Healthcare Claims Data Pipeline — Azure (ADLS Gen2 + Data Factory)

*An end-to-end, medallion-architecture data pipeline on Azure: raw healthcare claims are ingested into a Data Lake, cleaned and typed with Azure Data Factory Mapping Data Flows, and modeled into curated analytics marts — orchestrated and scheduled with no servers to manage.*

**`Medallion: bronze → silver → gold`** &nbsp;|&nbsp; **`ADLS Gen2 (hierarchical namespace)`** &nbsp;|&nbsp; **`ADF Mapping Data Flows (managed Spark)`** &nbsp;|&nbsp; **`Parquet · scheduled triggers · monitored`**

---

## Overview

This pipeline turns raw, inconsistent healthcare claims into trustworthy, decision-ready data — automatically and on a schedule. Incoming claims are captured exactly as received, standardized into a clean and reliable layer, and rolled up into provider-level summaries that finance, operations, and analytics teams can act on. Because everything runs on managed, serverless Azure infrastructure, it delivers fresh data with no servers to maintain and no clusters to babysit — keeping costs low while every step stays monitored, auditable, and reproducible. The result is a dependable foundation for reporting, KPIs, and dashboards that the business can trust.

---

## Business Problem

Healthcare payers and providers continuously receive raw claims data — flat files and feeds that are untyped, inconsistent, and not query-ready. Teams need a pipeline that lands the raw data safely, transforms it into a clean and trustworthy layer, and produces business-facing aggregates for analytics and BI — reliably, on a schedule, and without standing up and babysitting infrastructure. This project builds exactly that on Azure: a layered Data Lake plus a managed orchestration engine that turns raw claims into curated marts.

## Architecture

See [`docs/architecture.md`](docs/architecture.md). In short: a single **ADLS Gen2** lake with three medallion zones (`bronze` → `silver` → `gold`), with **Azure Data Factory** Mapping Data Flows moving and transforming data between them, on **managed Spark** compute.

## What this pipeline does — and *why* each choice

| Stage / Feature | What it does here | Why it's the right tool |
|---|---|---|
| **ADLS Gen2 + hierarchical namespace** | One lake with real folders (`bronze`/`silver`/`gold`) | Hierarchical namespace makes it a true data lake (directories + ACLs), not plain blob — essential for medallion zones and analytics engines. |
| **Bronze (raw)** | Claims land verbatim as ingested | Never transform on ingest — always keep the original so the pipeline can be re-run/re-processed. |
| **`df_bronze_to_silver` Data Flow** | Reads raw CSV, casts types (e.g. `paid_amount → decimal`), standardizes, writes **Parquet** | Silver must be typed and clean; Parquet is columnar/compressed for fast, cheap queries. Mapping Data Flows run on managed Spark — no cluster to manage. |
| **`df_silver_to_gold` Data Flow** | Aggregates silver into curated marts (e.g. claims & paid by provider/month) | Gold is the business-facing layer that BI/stakeholders consume. |
| **Linked service (`ls_datalake`)** | One reusable connection to the lake | Credentials live in one place; datasets and activities reference it instead of repeating connection info. |
| **Pipeline + Schedule trigger** | Chains the flows and runs them daily | Dependencies guarantee order; a trigger makes it a hands-off, production-style daily pipeline. |
| **ADF Monitor** | Run history, activity status, retry | Observability — proving the pipeline runs and debugging failures is a core data-engineering skill. |

## Project structure

```text
healthcare-data-pipeline-azure/
├── adf/
│   ├── linkedServices/   -- ls_datalake (ADLS Gen2 connection)
│   ├── datasets/         -- ds_bronze_claims, ds_silver_claims, ds_gold_claims
│   ├── dataflows/        -- df_bronze_to_silver, df_silver_to_gold
│   └── pipelines/        -- pl_medallion (orchestrates the flows + trigger)
├── docs/
│   └── architecture.md
├── screenshots/          -- pipeline canvas, a successful Monitor run, the lake zones
└── README.md
```
*ADF artifacts are exported as JSON (ARM/Git integration) so the whole factory is reproducible from source control.*

## Tech stack

| Layer | Tools |
|---|---|
| Storage | Azure Data Lake Storage Gen2 (hierarchical namespace) |
| Orchestration | Azure Data Factory (pipelines, triggers, Monitor) |
| Transformation | ADF Mapping Data Flows (managed Spark) |
| Format | Parquet (silver/gold), DelimitedText (bronze) |
| Modeling | Medallion architecture (bronze/silver/gold) |

## Connect

- **LinkedIn:** [meagan-parsons-37321a177](https://www.linkedin.com/in/meagan-parsons-37321a177)
- **GitHub:** [morningstar1898-eng](https://github.com/morningstar1898-eng)
- **Portfolio:** [career-os-beta-gray.vercel.app](https://career-os-beta-gray.vercel.app)

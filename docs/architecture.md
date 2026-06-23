# Architecture

## Medallion data pipeline on Azure

```text
   Source (claims CSV / API)
        │
        ▼   Azure Data Factory  ── orchestration: pipelines + scheduled triggers
 ┌────────────────────────── ADLS Gen2 lake (hierarchical namespace) ──────────────────────────┐
 │                                                                                              │
 │   bronze/                         silver/                          gold/                     │
 │   ┌────────────┐   Data Flow      ┌────────────┐    Data Flow      ┌────────────────────┐    │
 │   │ claims.csv │ ───────────────► │ claims/    │ ────────────────► │ claims_by_provider │    │
 │   │ (raw, as-  │  df_bronze_to_   │ *.parquet  │  df_silver_to_    │ _month/ *.parquet  │    │
 │   │  ingested) │  silver:         │ (typed,    │  gold:            │ (aggregated marts) │    │
 │   └────────────┘  cast + clean    │  cleaned)  │  aggregate        └────────────────────┘    │
 │                                   └────────────┘                                             │
 └──────────────────────────────────────────────────────────────────────────────────────────────┘
        │
   Connection: ls_datalake (linked service, account-key auth)
   Compute:    AutoResolve Integration Runtime (managed Spark for data flows)
```

## Why this design

- **Separation of storage and compute.** ADLS Gen2 holds the data (cheap, scalable); Azure Data Factory's managed Spark provides compute on demand — no servers to run.
- **Medallion zones (bronze → silver → gold).** Raw data is preserved in bronze for traceability and safe re-processing; silver is the cleaned/typed/trustworthy layer; gold holds business-facing aggregates. Each zone has one job, so any layer can be rebuilt without re-ingesting.
- **Hierarchical namespace.** Enabling it turns the storage account into a true Data Lake (real directories + ACLs), which the medallion structure and analytics engines depend on.
- **Parquet in silver/gold.** Columnar, compressed, and splittable — far faster and cheaper to query than CSV.
- **Mapping Data Flows.** Visual, Spark-backed transformations (cast, standardize, aggregate) with no cluster to manage.
- **Scheduled trigger.** Turns the pipeline into a hands-off daily job; ADF Monitor provides run history and retry.

## Resources

| Resource | Name | Purpose |
|---|---|---|
| Resource group | `healthcare-de-rg` | groups + bills all project resources together |
| ADLS Gen2 storage | `hcclaimslakemp2026` | the data lake (hierarchical namespace enabled) |
| Containers | `bronze`, `silver`, `gold` | medallion zones |
| Data Factory | `healthcare-adf-mp2026` | orchestration engine |
| Linked service | `ls_datalake` | DF → lake connection |
| Data flow | `df_bronze_to_silver` | cast/clean raw CSV → typed Parquet |
| Data flow | `df_silver_to_gold` | aggregate silver → curated marts |

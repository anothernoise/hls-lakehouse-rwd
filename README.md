# hls-lakehouse-rwd

> Companion lab for the [**Health & Life Science Solution Architect**](https://github.com/anothernoise/hls-sa)
> handbook — **Part 5: Data platforms & RWD/RWE**.

A reference architecture for a **real-world data (RWD) lakehouse** that lands clinical and
claims data, transforms it to the **OMOP Common Data Model (CDM)**, and serves it for
analytics and real-world-evidence (RWE) studies — built to run on **Databricks** and
**Snowflake**.

## What you build

```mermaid
flowchart LR
  Sources["FHIR $export · claims · labs"] --> Raw["Bronze<br/>(raw, as-ingested)"]
  Raw --> Std["Silver<br/>(cleaned, conformed)"]
  Std --> OMOP["Gold<br/>(OMOP CDM)"]
  OMOP --> Analytics["Cohorts · RWE · BI"]
  OMOP --> Vocab["OMOP vocabularies<br/>(SNOMED/LOINC/RxNorm)"]
```

- **Medallion layout** — Bronze (raw) → Silver (conformed) → Gold (**OMOP CDM** tables).
- **Terminology mapping** — map source codes to OMOP standard concepts via the vocabularies.
- **Governance** — column-level access control and lineage on PHI-bearing tables.
- **Consumption** — build a simple cohort query and an RWE-style aggregate.

## Platform variants

The same medallion + OMOP design, two engines:

| Engine | Folder | Notes |
| --- | --- | --- |
| Databricks | `databricks/` | Delta Lake, Unity Catalog governance |
| Snowflake | `snowflake/` | Native tables, dynamic data masking |

## Repo layout

```
.
├── docs/architecture.md      # design write-up + trade-offs
├── databricks/               # notebooks + Delta DDL + DLT (stub)
├── snowflake/                # SQL DDL + transforms (stub)
├── omop/                     # OMOP CDM DDL + concept-mapping helpers
└── samples/                  # synthetic source data
```

> **Status:** scaffold. Architecture and lab plan documented; transforms stubbed for
> build-out. See `docs/architecture.md`.

## Synthetic data only

All samples are **synthetic**. Never commit real PHI to a public repo.

## License

Code is MIT-licensed (see [LICENSE](LICENSE)). The companion handbook text is CC-BY-4.0.

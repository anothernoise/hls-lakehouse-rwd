# Architecture: RWD lakehouse on OMOP

## Problem

An organization wants to run **real-world-evidence (RWE)** studies across clinical and claims
data from multiple sources. Each source speaks a different schema and vocabulary. Analysts
need a **stable, standard model** to query, with governed access to PHI.

## Forces / NFRs

- **Standardization:** analysts must query one model (OMOP CDM), not N source schemas.
- **Governance:** PHI columns need row/column-level access control and auditable lineage.
- **Scale & cost:** terabytes of claims; transformations must be incremental, not full-reload.
- **Reproducibility:** an RWE result must be re-runnable against a pinned data version.

## Decision

Adopt a **medallion lakehouse** (Bronze→Silver→Gold) where **Gold = OMOP CDM**. Keep raw
data immutable in Bronze for auditability; do all conforming in Silver; map to OMOP standard
concepts in Gold using the OMOP vocabularies.

```mermaid
flowchart TB
  subgraph Ingest
    S1["FHIR $export (NDJSON)"]
    S2["Claims (X12 837)"]
    S3["Lab feeds"]
  end
  S1 & S2 & S3 --> Bronze["Bronze (raw)"]
  Bronze --> Silver["Silver (conformed)"]
  Silver --> Gold["Gold: OMOP CDM"]
  Vocab["OMOP vocabularies"] --> Gold
  Gold --> Cohorts["Cohort builder"]
  Gold --> RWE["RWE aggregates"]
  Gov["Access control + lineage"] -.-> Silver
  Gov -.-> Gold
```

## Trade-offs recorded

- **Lakehouse vs classic warehouse:** chose lakehouse for cheap raw retention + schema
  evolution; accept more engineering than a turnkey warehouse. (Snowflake variant narrows
  this gap.)
- **OMOP as Gold vs source-specific marts:** chose OMOP for cross-source comparability and a
  large open analytics ecosystem (ATLAS, HADES); accept upfront mapping cost.
- **Convert claims to OMOP eagerly vs lazily:** eager, so analysts never touch raw X12.

## What to extend

- Wire the Bronze input to [`hls-fhir-interop`](https://github.com/anothernoise/hls-fhir-interop)
  `$export` output.
- Add an ATLAS-style cohort definition and a basic incidence-rate RWE query.
- Implement dynamic data masking (Snowflake) / Unity Catalog row filters (Databricks).

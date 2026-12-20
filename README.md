# Healthcare Multi-CRM ETL Pipeline & Power BI Analytics Architecture

> **Repository Type:** Sanitized Architecture Showcase *(Client source code, credentials, and operational datasets are strictly private under confidentiality).*

A production-ready Python ETL pipeline and Business Intelligence semantic model built to unify operational medical/dental clinic data and sales CRM funnels into a centralized cloud data warehouse for executive reporting.

![Healthcare ETL & Power BI Architecture](assets/healthcare-etl-architecture.png)

---

## Problem Solved

Clinic management teams struggled with siloed operational records (appointments, treatment plans, billing, inventory) in their clinical ERP and sales leads/pipelines in their CRM. Reporting required hours of manual CSV exports with frequent reconciliation errors.

---

## System Architecture

```mermaid
flowchart LR
    A["Clinical Management API\n(Patients, Appointments, Invoices, Cash Flow, Plans)"] --> C["Python Containerized ETL\n(Docker + Cloud Build)"]
    B["Sales CRM API\n(Leads, Pipelines, Sources, Buyers, Statuses)"] --> C
    C --> D["Data Warehouse\n(Bronze -> Silver -> Gold Layers\nAzure SQL / BigQuery)"]
    D --> E["Power BI Semantic Model\n(Star Schema & DAX Measures)"]
    E --> F["Executive BI Dashboards\n(Revenue, Conversion, Utilization)"]
```

---

## Engineering Highlights

- **15+ Modular Entity Extractors:** Independent, fault-isolated Python modules covering patients, payments, appointments, staff schedules, stock/invoiced items, treatment plan items, cash flow, spendings, CRM lead cards, pipelines, and acquisition sources.
- **Cross-System Reconciliation:** Automated matching layer linking CRM marketing leads directly to clinical visits, treatment plans, and actual collected revenue.
- **Warehouse Modeling (Bronze -> Gold):** Clean dimensional modeling (`dim_patients`, fact tables, date dimensions) powering a maintainable Power BI Semantic Model (`.SemanticModel` + `.Report`).
- **Automated Cloud Execution:** Containerized with `Dockerfile` and scheduled via `cloudbuild.yaml` with structured logging, retry handling, and zero manual intervention.

---

## Tech Stack

- **Ingestion & Orchestration:** Python 3.12, REST API integrations, modular ETL runner
- **Data Warehouse & BI:** Azure SQL Database, Google BigQuery, Power BI (Semantic Model / DAX)
- **DevOps:** Docker, Google Cloud Build, structured run logging

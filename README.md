# CareSync — Healthcare Data Integration Pipeline (Azure Data Factory)

![Azure Data Factory](https://img.shields.io/badge/Azure_Data_Factory-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure Data Lake](https://img.shields.io/badge/Azure_Data_Lake_Gen2-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure SQL](https://img.shields.io/badge/Azure_SQL_Database-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

## 📋 Overview

**CareSync** is an end-to-end ETL/ELT data engineering solution built using **Azure Data Factory (ADF)**. It automates the ingestion, validation, transformation, and loading of healthcare records (patient demographics, clinical encounters, billing, and provider metrics) from multiple raw sources into a centralized analytics-ready warehouse.

---

## 🏗️ Architecture

### Key Architectural Highlights
* **Medallion Architecture:** Organizes data across **Bronze** (raw ingestion), **Silver** (cleansed, deduplicated, standardized), and **Gold** (aggregated business-ready views) zones.
* **Metadata-Driven Ingestion:** Parameterized pipelines dynamically ingest multiple tables/files without duplicating pipeline logic.
* **Incremental Loading:** Watermark-based delta loads capture only new or updated records to optimize compute costs.
* **Error Handling & Logging:** Custom audit logs track pipeline run IDs, row counts, execution duration, and failure alerts.

---

## 📂 Repository Structure

* **This repository is synced directly with the Azure Data Factory Git integration branch:

```text
Ashwani_caresync_adf-repo/
├── dataset/                 # Linked datasets (ADLS Gen2, Azure SQL, CSV, Parquet, REST)
├── factory/                 # ADF factory-level configuration and global parameters
├── linkedService/           # Connection definitions (Key Vault, Storage, SQL, SHIR)
├── pipeline/                # Master orchestration, ingestion, and transformation pipelines
├── trigger/                 # Schedule and tumbling-window triggers
└── dataflow/                # Visual Mapping Data Flows for schema drift & transformations
```

### 🚀 Setup & Deployment

* **Prerequisites
An active Microsoft Azure Subscription

Azure Data Factory (V2) instance

Azure Data Lake Storage (ADLS) Gen2 account with bronze, silver, and gold containers

Azure SQL Database (or Azure Synapse Dedicated SQL Pool)

Azure Key Vault for securely storing connection strings and credentials

### 🛡️ Data Governance & Security
Credential Management: Zero hardcoded secrets; all connection strings and API keys are retrieved at runtime via Azure Key Vault.

HIPAA / PII Awareness: Sensitive patient identifiers (e.g., SSN, MRN, DOB) are [masked / hashed / encrypted] during the Silver transformation stage before reaching analytics consumers.

Access Control: Role-Based Access Control (RBAC) enforced across storage containers and SQL schemas.

### 👤 Author
Ashwani

GitHub: @Ashwani760

Project Repository: Ashwani_caresync_adf-repo

📄 License
This project is licensed under the MIT License — see the LICENSE file for details.

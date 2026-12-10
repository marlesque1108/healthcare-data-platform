# Healthcare Data Platform (HDP)

**An End-to-End Azure Healthcare Data Engineering Platform**

[![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure)](https://azure.microsoft.com/)
[![Databricks](https://img.shields.io/badge/Analytics-Azure%20Databricks-EF3E2C?logo=databricks)](https://www.databricks.com/)
[![Python](https://img.shields.io/badge/Language-Python-3776AB?logo=python)](https://www.python.org/)
[![PowerShell](https://img.shields.io/badge/Automation-PowerShell-5391FE?logo=powershell)](https://learn.microsoft.com/powershell/)
[![Infrastructure](https://img.shields.io/badge/IaC-Azure%20Bicep-0078D4)](https://learn.microsoft.com/azure/azure-resource-manager/bicep/)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions)](https://github.com/features/actions)

## Project Overview

The Healthcare Data Platform (HDP) is an end-to-end cloud-based data engineering solution built on Microsoft Azure. It demonstrates how healthcare data can be ingested, transformed, validated, secured, and delivered for analytical reporting using modern cloud data engineering technologies.

The platform implements a **Medallion Architecture (Bronze, Silver, and Gold)** to organize healthcare data into progressively refined layers.

It uses synthetic healthcare datasets generated with Synthea to simulate electronic health records (EHR), patient encounters, clinical conditions, insurance claims, and healthcare reference data.

The primary analytical use case is **30-day hospital readmission analysis**, allowing healthcare organizations to examine readmission patterns, hospital performance, length of stay, and healthcare costs.

The project also incorporates Infrastructure as Code (IaC), identity-based authentication, monitoring, cost controls, and GitHub Actions CI/CD automation.

## Architecture

The platform follows a modular, cloud-native architecture:

```text
                 Synthetic Healthcare Data
                         (Synthea)
                             |
                             v
                  Azure Data Lake Storage
                        Landing Zone
                             |
                             v
                   Azure Data Factory
                    Data Ingestion
                             |
                             v
                    BRONZE LAYER
                  Raw Healthcare Data
                             |
                             v
                    Azure Databricks
                   PySpark Transformations
                   Data Quality Validation
                   PHI Minimization
                             |
                             v
                    SILVER LAYER
                 Cleaned Delta Tables
                             |
                             v
                    Azure Databricks
                   Business Transformations
                   Readmission Analysis
                   Dimensional Modeling
                             |
                             v
                     GOLD LAYER
                 Business-Ready Delta Tables
                             |
                  +----------+----------+
                  |                     |
                  v                     v
          Azure Synapse SQL         Power BI
          Serverless SQL Views     Analytics
                  |                     |
                  +----------+----------+
                             |
                             v
                  Healthcare Analytics
```

### Infrastructure and Operational Services

The platform also integrates:

- **Azure Key Vault:** Secure storage of sensitive configuration and secrets.
- **Microsoft Entra ID:** Identity-based authentication and access management.
- **Unity Catalog:** Centralized governance and permissions for Databricks data assets.
- **Azure Monitor / Log Analytics:** Operational monitoring and diagnostic queries.
- **GitHub Actions:** Automated infrastructure validation and deployment.
- **Azure Cost Management:** Monthly budget configuration and cost guardrails.

## Technology Stack

| Category | Technology |
|---|---|
| Cloud Platform | Microsoft Azure |
| Data Lake | Azure Data Lake Storage Gen2 |
| Data Ingestion | Azure Data Factory |
| Data Processing | Azure Databricks |
| Processing Language | Python, PySpark |
| Data Format | Delta Lake, CSV, JSON |
| Data Governance | Unity Catalog |
| Data Warehousing / SQL | Azure Synapse Analytics (Serverless SQL) |
| Data Visualization | Power BI |
| Infrastructure as Code | Azure Bicep |
| Automation | PowerShell |
| CI/CD | GitHub Actions |
| Identity and Security | Microsoft Entra ID, Azure RBAC |
| Secrets Management | Azure Key Vault |
| Monitoring | Azure Monitor, Log Analytics, KQL |
| Source Control | Git, GitHub |

## Key Features

### 1. Infrastructure as Code (IaC)

The Azure environment is provisioned using reusable Bicep templates.

The infrastructure deployment includes:

- Azure Data Lake Storage Gen2.
- Azure Data Factory.
- Azure Databricks workspace.
- Databricks Access Connector for Unity Catalog.
- Azure Synapse Analytics.
- Azure Key Vault.
- Log Analytics Workspace.
- Azure Monitor diagnostic settings.
- Azure RBAC assignments.
- Azure budget and alert configuration.

The infrastructure is designed to support separate development, testing, and production environment configurations.

**Implementation:** `infra/main.bicep`

### 2. Healthcare Data Ingestion

Azure Data Factory orchestrates the ingestion of healthcare datasets from the landing zone into the Bronze layer.

The ingestion pipeline:

- Supports multiple healthcare data sources.
- Uses parameterized datasets and pipeline parameters.
- Processes multiple source folders concurrently.
- Preserves the original folder structure.
- Organizes ingested data using ingestion-date partitions.
- Implements retry policies for transient failures.

Supported source categories include:

- EHR CSV files.
- FHIR R4 JSON resources.
- Healthcare claims.
- Healthcare reference data.

**Implementation:** `pl_ingest_landing_to_bronze`

### 3. Medallion Architecture

The platform implements a three-layer data architecture.

**Bronze Layer – Raw Data**

- Stores ingested healthcare source files.
- Preserves source data for traceability.
- Organizes files by source and ingestion date.
- Supports repeatable downstream processing.

**Silver Layer – Cleaned and Conformed Data**

Azure Databricks and PySpark perform:

- Schema normalization and data type conversions.
- Data cleansing and standardization.
- Patient and encounter transformations.
- Healthcare reference data integration.
- Data quality validation.
- Duplicate handling.
- Incremental MERGE operations into Delta tables.
- Invalid record quarantine.

Data quality rules include:

- Primary key validation.
- Patient identifier validation.
- Birth date validation.
- Encounter date consistency.
- Non-negative healthcare costs.
- Required clinical coding fields.

Failed records are quarantined, while data quality results are recorded in operational Delta tables.

**Gold Layer – Business-Ready Analytics**

The Gold layer contains dimensional models and aggregated healthcare metrics.

It includes:

| Table | Description |
|---|---|
| dim_patient | Patient demographic and clinical dimensions |
| dim_hospital | Hospital dimension |
| dim_payer | Insurance payer dimension |
| fact_inpatient_stay | Inpatient encounter fact table |
| agg_readmission_monthly | Monthly readmission analytics |

Patient identifiers in the Gold layer are pseudonymized using SHA-256 hashing, and the reporting aggregate contains no patient-level records.

### 4. Healthcare Readmission Analytics

The main business use case is analyzing hospital readmissions within 30 days of discharge.

The platform calculates:

- Total inpatient stays.
- Number of 30-day readmissions.
- 30-day readmission rate.
- Average length of hospital stay.
- Total healthcare costs.
- Healthcare costs by condition.
- Readmission trends by hospital and payer.

The simplified readmission logic identifies an inpatient stay as having a readmission when the same patient has another inpatient admission within 30 days after discharge.

Stays ending in death are excluded as index stays.

The monthly aggregated Gold dataset is designed to support downstream healthcare reporting and business intelligence.

### 5. Azure Synapse Serverless SQL

Azure Synapse Analytics provides a SQL-based analytical serving layer over the Gold Delta tables.

Features include:

- Serverless SQL querying.
- External data sources.
- OPENROWSET queries using Delta format.
- SQL views for reporting.
- Entra ID-based authentication.
- Separation of data processing and analytical serving.

The serving database exposes the following reporting views:

- `rpt.agg_readmission_monthly`
- `rpt.fact_inpatient_stay`
- `rpt.dim_hospital`
- `rpt.dim_payer`
- `rpt.dim_patient`

**Implementation:** `sql/synapse_serverless_gold_views.sql`

### 6. Power BI Analytics

Power BI connects to the healthcare reporting layer to support business intelligence and healthcare performance analysis.

The project includes reusable DAX measures:

```dax
Index Stays =
SUM(agg_readmission_monthly[index_stays])

Readmissions =
SUM(agg_readmission_monthly[readmissions_30d])

Readmission Rate =
DIVIDE([Readmissions], [Index Stays])

Total Cost =
SUM(agg_readmission_monthly[total_cost])

Avg Length of Stay =
AVERAGE(agg_readmission_monthly[avg_length_of_stay_days])
```

These measures support healthcare operational reporting and readmission performance analysis.

**Implementation:** `powerbi/measures.dax`

### 7. Security and Data Governance

Security is incorporated throughout the platform.

Key security implementations include:

- Microsoft Entra ID authentication.
- Azure RBAC-based access control.
- Managed identities for Azure services.
- Databricks Unity Catalog.
- Azure Key Vault integration.
- Disabled public blob access.
- Disabled storage account shared-key authentication.
- TLS 1.2 minimum for storage.
- Separation of raw, refined, and analytical data.
- PHI minimization during Silver transformations.
- Pseudonymized patient identifiers in Gold.

The project uses synthetic healthcare data and is intended for demonstration and learning purposes, not production handling of real protected health information.

### 8. Monitoring and Observability

Azure Monitor and Log Analytics provide operational visibility into the platform.

The project includes KQL queries for:

- Azure Data Factory pipeline execution history.
- Failed pipeline activities.
- Storage access activity.
- Authentication methods used to access storage.
- Azure Key Vault secret access.

An Azure Monitor metric alert is configured for failed Data Factory pipeline runs.

The infrastructure also includes a monthly budget configuration to help control cloud spending.

**Implementation:** `monitoring/queries.kql`

### 9. CI/CD with GitHub Actions

GitHub Actions automates infrastructure validation and deployment.

The workflow supports:

**Pull Requests**
- Bicep validation and compilation.
- Azure authentication.
- Infrastructure What-If deployment validation.

**Main Branch**
- Automated deployment to the development environment.
- Sequential deployment to the testing environment.
- Approval gate for the testing environment.

Authentication uses Microsoft Entra ID federated credentials through GitHub OpenID Connect (OIDC), avoiding long-lived client secrets.

The CI/CD identity is granted scoped permissions on the designated CI resource groups.

**Implementation:** `.github/workflows/infra.yml`

## Repository Structure

```text
healthcare-data-platform/
│
├── .github/
│   └── workflows/
│       └── infra.yml
│
├── databricks/
│   ├── 00_setup_unity_catalog.py
│   ├── 01_bronze_to_silver.py
│   ├── 02_silver_to_gold.py
│   └── cluster-demo.json
│
├── docs/
│   ├── Healthcare-Data-Platform-Handbook.pdf
│   ├── Healthcare-Data-Platform-Handbook.docx
│   ├── HDP-Portal-Build-Guide.pdf
│   └── HDP-Portal-Build-Guide.docx
│
├── infra/
│   └── main.bicep
│
├── monitoring/
│   ├── queries.kql
│   └── run-queries.ps1
│
├── powerbi/
│   ├── make-pbids.ps1
│   └── measures.dax
│
├── scripts/
│   ├── demo-preflight.ps1
│   ├── deploy.ps1
│   ├── generate-data.ps1
│   ├── make-data-pack.ps1
│   ├── run-ingestion.ps1
│   ├── run-synapse-sql.ps1
│   ├── setup-cicd-identity.ps1
│   ├── teardown.ps1
│   └── upload-to-landing.ps1
│
├── sql/
│   ├── demo_check.sql
│   └── synapse_serverless_gold_views.sql
│
├── .gitignore
├── .gitattributes
└── README.md
```

## Getting Started

### Prerequisites

Before deploying the platform, ensure the following tools and services are available:

- An active Azure subscription.
- Azure CLI.
- Azure PowerShell / PowerShell 7 recommended.
- Java 17 or later (for Synthea data generation).
- Git.
- A GitHub account.
- An Azure Databricks workspace with the required Unity Catalog capabilities.
- Power BI Desktop (for reporting).

### Step 1: Clone the Repository

```bash
git clone https://github.com/marlesque1108/healthcare-data-platform.git

cd healthcare-data-platform
```

### Step 2: Authenticate with Azure

```powershell
az login

az account show

az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
```

### Step 3: Deploy Azure Infrastructure

Run the deployment script:

```powershell
./scripts/deploy.ps1 `
    -Suffix mbq `
    -OwnerEmail "your-email@example.com" `
    -Location "eastus2" `
    -BudgetAmount 20
```

To preview infrastructure changes before deployment:

```powershell
./scripts/deploy.ps1 `
    -Suffix mbq `
    -OwnerEmail "your-email@example.com" `
    -WhatIf
```

The deployment provisions the Azure resources defined in `infra/main.bicep`.

Deployment outputs are saved locally in `outputs.json`.

**Important:** Replace the sample suffix and email with your own values. Review the Azure resource configuration and expected costs before deploying.

### Step 4: Generate Synthetic Healthcare Data

Generate synthetic patient data using Synthea:

```powershell
./scripts/generate-data.ps1 `
    -Patients 1000 `
    -Seed 42 `
    -State "Massachusetts"
```

The script generates CSV and FHIR R4 JSON data and organizes the files into the following landing structure:

```text
data/
└── landing/
    ├── ehr_csv/
    ├── ehr_fhir/
    ├── claims/
    └── reference/
```

### Step 5: Upload Data to Azure Data Lake

```powershell
./scripts/upload-to-landing.ps1
```

The script uses Azure CLI authentication through Microsoft Entra ID rather than storage account keys.

### Step 6: Run Azure Data Factory Ingestion

Execute the ingestion pipeline:

```powershell
./scripts/run-ingestion.ps1
```

The pipeline copies data from the Landing container into the Bronze container.

### Step 7: Configure Unity Catalog

Open the Azure Databricks workspace and execute:

```text
databricks/00_setup_unity_catalog.py
```

Configure the required storage account and access connector widgets.

This notebook establishes the storage credential, external locations, catalog, and schemas.

### Step 8: Execute Bronze-to-Silver Transformations

Run:

```text
databricks/01_bronze_to_silver.py
```

This notebook performs data cleansing, standardization, data quality validation, quarantine handling, and Delta Lake MERGE operations.

### Step 9: Execute Silver-to-Gold Transformations

Run:

```text
databricks/02_silver_to_gold.py
```

This notebook creates the healthcare dimensional models and readmission analytics.

### Step 10: Configure Synapse Serverless SQL

Open Azure Synapse Studio and execute:

```text
sql/synapse_serverless_gold_views.sql
```

Replace `<storage_account>` with the storage account name from `outputs.json`.

The script creates the serving database, external data source, and reporting views.

### Step 11: Connect Power BI

Use the Synapse serverless SQL endpoint to connect Power BI to the reporting database.

Import the reporting views and add the DAX measures from:

```text
powerbi/measures.dax
```

You can then build reports around readmission rates, hospital performance, payer analysis, and healthcare costs.

## CI/CD Setup

To configure automated infrastructure deployment:

1. Create a GitHub repository.
2. Authenticate with Azure CLI.
3. Run the CI/CD identity setup script:

```powershell
./scripts/setup-cicd-identity.ps1 `
    -GitHubRepo "YOUR_GITHUB_USERNAME/healthcare-data-platform" `
    -OwnerEmail "your-email@example.com"
```

4. Add the five generated repository variables under:

   `GitHub → Settings → Secrets and variables → Actions → Variables`

   - `AZURE_CLIENT_ID`
   - `AZURE_TENANT_ID`
   - `AZURE_SUBSCRIPTION_ID`
   - `OWNER_EMAIL`
   - `DEPLOYER_OBJECT_ID`

5. Create GitHub environments named `dev` and `test`.
6. Configure a required reviewer for the `test` environment.
7. Push infrastructure changes to the `main` branch or open a pull request.

GitHub Actions will validate the Bicep template and execute the configured deployment workflow.

## Cost Management

This project is designed as a learning and portfolio environment with cost-conscious infrastructure settings.

Some built-in cost controls include:

- A configurable monthly resource group budget (default: $20).
- Log Analytics daily ingestion quota.
- Limited Log Analytics retention.
- Databricks trial SKU configuration.
- Azure Synapse serverless SQL instead of a dedicated SQL pool.
- Configurable Databricks secure cluster connectivity.

**Note:** The budget is an alerting mechanism, not a hard spending cap. Azure Databricks compute, storage, Synapse queries, and other provisioned resources can still incur charges. Review and delete resources when they are no longer needed.

## Documentation

Additional implementation and deployment documentation is available in the `docs/` directory:

- **Healthcare Data Platform Handbook:** Detailed platform architecture, implementation labs, and technical guidance.
- **HDP Portal Build Guide:** Instructions for building and configuring the platform portal.

## Future Enhancements

Potential areas for further development include:

- Implementing automated data quality testing and CI/CD for Databricks notebooks.
- Adding automated orchestration of Databricks transformations through Azure Data Factory.
- Implementing incremental processing and schema evolution.
- Expanding healthcare analytics with additional clinical and financial KPIs.
- Introducing automated data lineage and governance reporting.
- Implementing private endpoints and network isolation for production deployments.
- Adding automated Power BI semantic model deployment.
- Integrating additional healthcare FHIR APIs.

## Disclaimer

This project is an educational and portfolio demonstration of modern Azure data engineering practices.

All healthcare datasets generated through Synthea are synthetic. The platform is not intended for production clinical decision-making or processing real patient information.

---

## Author

**Melanie Qu**

GitHub: [@marlesque1108](https://github.com/marlesque1108)

Project Repository: [Healthcare Data Platform](https://github.com/marlesque1108/healthcare-data-platform)

**Technologies:** Azure | Azure Data Factory | Azure Databricks | PySpark | Delta Lake | Unity Catalog | Azure Synapse | Power BI | Bicep | PowerShell | GitHub Actions | CI/CD

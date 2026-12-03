
# Azure Energy Consumption Forecasting

An end-to-end cloud data engineering and machine learning project built with Microsoft Azure to process and forecast hourly electricity consumption using the PJME dataset.

**Project:** Hourly Energy Consumption Forecasting  
**Institution:** YouCode Safi  
**Project period:** November 24–27, 2026  
**Cloud provider:** Microsoft Azure  
**Region:** North Europe

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Architecture](#architecture)
- [Technologies](#technologies)
- [Dataset](#dataset)
- [Azure Infrastructure](#azure-infrastructure)
- [Data Engineering Pipeline](#data-engineering-pipeline)
- [Machine Learning Workflow](#machine-learning-workflow)
- [Model Evaluation](#model-evaluation)
- [Model Registration](#model-registration)
- [Inference Pipeline](#inference-pipeline)
- [Security and Governance](#security-and-governance)
- [Challenges and Solutions](#challenges-and-solutions)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Project Screenshots](#project-screenshots)

---

## Project Overview

This project demonstrates the implementation of a cloud-based data engineering and machine learning workflow using Microsoft Azure.

The objective is to build a pipeline that ingests historical electricity consumption data, prepares it for machine learning, trains a regression model, evaluates its performance, and prepares an inference workflow.

The project uses the PJME hourly electricity consumption dataset and Azure services to demonstrate how data engineering and machine learning workflows can be integrated within a cloud environment.

The solution covers:

1. Cloud storage configuration.
2. Automated data ingestion using Azure Data Factory.
3. Data preparation and processing.
4. Machine learning model training using Azure Machine Learning.
5. Model evaluation and registration.
6. Preparation of an inference pipeline.

## Objectives

- Build a cloud-based data ingestion workflow.
- Organize raw and processed data in Azure Data Lake Storage Gen2.
- Automate data movement using Azure Data Factory.
- Prepare time-series data for machine learning.
- Train a regression model using Azure Machine Learning.
- Evaluate model performance using regression metrics.
- Register the trained model.
- Prepare an inference pipeline for future deployment.

## Architecture

The project follows a cloud-based architecture combining Azure storage, data orchestration, and machine learning services.

![Project Architecture](figures/architecture.png)

### Architecture Workflow

```mermaid
flowchart TD
    A["PJME Hourly Dataset<br/>CSV"] --> B["Azure Data Lake Storage Gen2"]
    B --> C["Azure Data Factory"]
    C --> D["Raw Data Zone"]
    D --> E["Azure Machine Learning"]
    E --> F["Data Preparation"]
    F --> G["Feature Engineering"]
    G --> H["Train/Test Split"]
    H --> I["Boosted Decision Tree Regression"]
    I --> J["Model Evaluation"]
    J --> K["Model Registry"]
    K --> L["Inference Pipeline"]
    L --> M["Web Service Output"]
```

**Note:** The inference pipeline was created and validated in Azure Machine Learning. A deployed endpoint and a successful external API request were not part of the verified project results.

## Technologies

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Azure Data Lake Storage Gen2 | Data storage |
| Azure Data Factory | Data ingestion and orchestration |
| Azure Machine Learning | Data preparation and model training |
| ML Designer | Visual machine learning workflow |
| Python | Data preparation and feature engineering |
| Boosted Decision Tree Regression | Forecasting model |
| CSV | Dataset format |

## Dataset

The project uses the **PJME Hourly Energy Consumption** dataset.

The dataset contains historical hourly electricity consumption measurements.

### Dataset features

| Column | Description |
|---|---|
| `Datetime` | Timestamp of the electricity consumption measurement |
| `PJME_MW` | Electricity consumption in megawatts (MW) |

### Target variable

`PJME_MW`

The task is a supervised regression problem where the model learns to estimate electricity consumption based on historical and time-related features.

## Azure Infrastructure

### 1. Azure Storage Account

An Azure Storage Account was configured using:

- Storage type: StorageV2
- Performance: Standard
- Replication: Locally Redundant Storage (LRS)
- Access tier: Hot
- Hierarchical namespace: Enabled
- Secure transfer: Enabled
- Minimum TLS version: 1.2
- Anonymous blob access: Disabled

The storage account uses Azure Data Lake Storage Gen2 capabilities.

### 2. Data Organization

The dataset was organized using the following structure:

```text
energy-data/
│
├── incoming/
│   └── PJME source CSV
│
├── raw/
│   └── 2026/
│       └── 11/
│           └── 25/
│               └── PJME_hourly.csv
│
└── processed/
```

The `incoming` directory contains the source dataset, while the `raw` directory contains the ingested copy.

The `processed` directory is reserved for future processing outputs.

### 3. Azure Data Factory

An Azure Data Factory instance was created to automate data ingestion.

**Pipeline:** `PL_Ingest_PJME_Raw`

**Linked service:** `LS_ADLS_Energy`

The pipeline uses a Copy Data activity to transfer the source CSV file from the incoming directory to the raw data zone.

The pipeline was validated and executed successfully. The resulting CSV file was verified in the destination directory.

## Data Engineering Pipeline

The ingestion workflow follows these steps:

1. Upload the original PJME CSV dataset to the `incoming` directory.
2. Configure the Azure Data Lake Storage linked service.
3. Create the ingestion pipeline in Azure Data Factory.
4. Configure the source and destination datasets.
5. Use the Copy Data activity to move the CSV file.
6. Execute and validate the pipeline.
7. Verify that the file exists in the raw data zone.

This establishes the initial data ingestion stage of the project.

## Machine Learning Workflow

Azure Machine Learning was used to build and execute the forecasting workflow through ML Designer.

### 1. Data Access

A datastore named `ds_energy_raw` was configured to access the Azure Data Lake Storage Gen2 container.

A data asset was created:

- **Name:** `pjme-hourly-data`
- **Version:** `1`
- **Source:** `raw/2026/11/25/PJME_hourly.csv`

### 2. Compute Configuration

A compute cluster named `cpu-energy-forecasting` was created.

| Configuration | Value |
|---|---|
| Compute type | CPU cluster |
| VM size | Standard_D11_v2 |
| vCPUs | 2 |
| RAM | 14 GB |
| Disk | 100 GB |
| Minimum nodes | 0 |
| Maximum nodes | 1 |
| Autoscaling | Enabled |
| SSH | Disabled |

The displayed compute price was approximately $0.18 per hour per node. This is an indicative rate, not the total project cost.

### 3. Data Preparation

The training workflow includes the following preparation operations:

- Clean Missing Data
- Summarize Data
- Remove Duplicate Rows
- Edit Metadata
- Execute Python Script
- Select Columns in Dataset

The Python preparation script performs operations such as:

- Converting `Datetime` into a datetime representation.
- Removing invalid timestamps.
- Handling missing values.
- Removing duplicate timestamps.
- Sorting records chronologically.
- Restoring missing hourly timestamps.
- Extracting time-based features.

### 4. Feature Engineering

Additional features were created from the timestamp and historical consumption values.

**Time-based features:**

- Hour
- Day
- Month
- Day of the week

**Lag features:**

- Lag 1: previous hour consumption.
- Lag 24: consumption 24 hours earlier.
- Lag 168: consumption 168 hours earlier.

These features provide historical and temporal information to the regression model.

### 5. Model Training

The selected algorithm was:

**Boosted Decision Tree Regression**

The training workflow includes:

- Split Data
- Boosted Decision Tree Regression
- Train Model
- Score Model
- Evaluate Model

The training pipeline was executed successfully.

## Model Evaluation

The trained model was evaluated using regression metrics.

### Evaluation Results

| Metric | Result |
|---|---:|
| R² | 0.6194527 |
| MAE | 3067.913 MW |
| RMSE | 4002.552 MW |
| Relative Absolute Error | 0.6087938 |
| Relative Squared Error | 0.3805473 |

### Interpretation

**R² = 0.6195**

The model explains approximately 61.9% of the variance in the target variable on the evaluated data.

**MAE = 3067.913 MW**

The model's average absolute prediction error is approximately 3,067.9 MW.

**RMSE = 4002.552 MW**

The root mean squared error is approximately 4,002.6 MW. Since RMSE is higher than MAE, larger prediction errors have a noticeable influence on the evaluation result.

These results indicate moderate predictive performance and leave room for further optimization.

## Model Registration

After training, the model was registered in Azure Machine Learning.

| Property | Value |
|---|---|
| Model name | `forecastingmodelv1` |
| Version | `1` |
| Model type | Custom |
| Output folder | `trained_model_outputs` |

The registered model contains artifacts such as:

- `_meta.yaml`
- `_samples.json`
- `_schema.json`
- `conda_env.yaml`
- `data.ilearner`
- `model_spec.yaml`
- `score.py`

Model registration provides a way to manage and version trained models within Azure Machine Learning.

## Inference Pipeline

An inference pipeline was generated from the training workflow.

**Pipeline:** `PL_PJME_Forecasting_Training-real time inference`

The inference workflow reuses the data preparation and feature engineering logic, followed by model scoring.

The evaluation component was removed and a Web Service Output component was added.

Azure Machine Learning successfully validated the pipeline and displayed:

> The pipeline looks good, you can submit or publish now.

This confirms that the pipeline graph passed validation. It does not establish that an online endpoint was deployed or that an external API prediction request was successfully tested.

## Security and Governance

Several security configurations were applied during the project.

| Configuration | Implementation |
|---|---|
| Encryption at rest | Microsoft-managed keys |
| Secure transfer | Enabled |
| Minimum TLS | 1.2 |
| Anonymous blob access | Disabled |
| Blob soft delete | Enabled |
| Container soft delete | Enabled |
| Soft delete retention | 7 days |
| SSH on compute | Disabled |

Public network access remained enabled in the training environment.

For a production environment, additional network restrictions, identity controls, monitoring, and access reviews would be recommended.

## Challenges and Solutions

### Storage Authentication Issue

During the execution of the machine learning pipeline, the following error occurred:

```text
ScriptExecution.StreamAccess.Authentication
PermissionDenied(Some(NoIdentityOnCompute))
```

This indicated that the compute environment could not access the required storage resource using an available identity.

The issue required investigating:

- Compute identity configuration.
- Managed identity access.
- Azure role-based access control (RBAC).
- Storage permissions.

The pipeline subsequently executed successfully.

### School Subscription Permissions

The project was developed using a school-provided Azure subscription.

Some administrative operations, including assigning certain RBAC roles, were restricted by the permissions available to the student account.

This highlighted the importance of understanding Azure subscription permissions and the relationship between identities, roles, and storage resources.

## Limitations and Future Improvements

Although the project successfully demonstrates an end-to-end cloud training workflow, several improvements could be made.

### Data Engineering

- Add automated data quality checks.
- Implement a complete processed-data zone.
- Add pipeline scheduling and monitoring.
- Improve error handling and retry mechanisms.
- Track data versions and ingestion history.

### Machine Learning

- Compare multiple regression algorithms.
- Optimize model hyperparameters.
- Evaluate performance against baseline models.
- Investigate feature importance.
- Perform more extensive time-series validation.
- Avoid random data splitting when evaluating future forecasting performance; use chronological validation.

### Deployment

- Deploy the registered model as an online endpoint.
- Test the endpoint with real prediction requests.
- Add monitoring for prediction quality and service availability.
- Implement a complete prediction workflow.

### Security

- Restrict public network access where possible.
- Apply least-privilege RBAC permissions.
- Review managed identity configuration.
- Monitor access to storage and machine learning resources.

## Project Screenshots

The following screenshots document the Azure configuration, data ingestion, machine learning workflow, evaluation, model registration, and inference pipeline.

All screenshots are stored in the `figures/` directory.

### Architecture

![Architecture](figures/architecture.png)

### Azure Storage and Infrastructure

![Figure 01](figures/figure-01.png)
![Figure 02](figures/figure-02.png)
![Figure 03](figures/figure-03.png)
![Figure 04](figures/figure-04.png)
![Figure 05](figures/figure-05.png)
![Figure 06](figures/figure-06.png)
![Figure 07](figures/figure-07.png)
![Figure 08](figures/figure-08.png)

### Azure Data Factory

![Figure 09](figures/figure-09.png)
![Figure 10](figures/figure-10.png)
![Figure 11](figures/figure-11.png)
![Figure 12](figures/figure-12.png)
![Figure 13](figures/figure-13.png)
![Figure 14](figures/figure-14.png)
![Figure 15](figures/figure-15.png)
![Figure 16](figures/figure-16.png)

### Azure Machine Learning and Data Preparation

![Figure 17](figures/figure-17.png)
![Figure 18](figures/figure-18.png)
![Figure 19](figures/figure-19.png)
![Figure 20](figures/figure-20.png)
![Figure 21](figures/figure-21.png)
![Figure 22](figures/figure-22.png)
![Figure 23](figures/figure-23.png)
![Figure 24](figures/figure-24.png)

### Model Training and Evaluation

![Figure 25](figures/figure-25.png)
![Figure 26](figures/figure-26.png)
![Figure 27](figures/figure-27.png)
![Figure 28](figures/figure-28.png)
![Figure 29](figures/figure-29.png)
![Figure 30](figures/figure-30.png)
![Figure 31](figures/figure-31.png)
![Figure 32](figures/figure-32.png)

### Model Registration and Inference

![Figure 33](figures/figure-33.png)
![Figure 34](figures/figure-34.png)
![Figure 35](figures/figure-35.png)
![Figure 36](figures/figure-36.png)
![Figure 37](figures/figure-37.png)
![Figure 38](figures/figure-38.png)
![Figure 39](figures/figure-39.png)
![Figure 40](figures/figure-40.png)
![Figure 41](figures/figure-41.png)
![Figure 42](figures/figure-42.png)
![Figure 43](figures/figure-43.png)
![Figure 44](figures/figure-44.png)
![Figure 45](figures/figure-45.png)
![Figure 46](figures/figure-46.png)
![Figure 47](figures/figure-47.png)
![Figure 48](figures/figure-48.png)

---

## Conclusion

This project demonstrates how Microsoft Azure can be used to build an integrated data engineering and machine learning workflow.

Azure Data Lake Storage Gen2 provides the storage layer, Azure Data Factory handles data ingestion, and Azure Machine Learning provides the environment for data preparation, model training, evaluation, and model registration.

The project also demonstrates practical experience with cloud infrastructure configuration, data orchestration, identity and access management, and machine learning workflows.

While the model achieved an R² score of approximately 0.619, further experimentation and time-series validation would be necessary to improve its forecasting performance.

---

**Developed as an educational cloud data engineering and machine learning project at YouCode Safi.**

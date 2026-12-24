# 🏦 Banking Loan Portfolio & Repayment Risk Analytics

## 📌 Project Overview

This project focuses on building an end-to-end Data Engineering pipeline to analyze banking loan portfolios, customer repayments, and collection performance.

The pipeline processes raw banking data through multiple layers using the Medallion Architecture (Bronze, Silver, and Gold) to transform raw data into clean, reliable, and business-ready datasets.

The final analytical data helps banking businesses monitor loan performance, identify repayment risks, and improve collection strategies.

## 🎯 Problem Statement

Banking institutions generate large volumes of customer, loan, repayment, and collection data.

Managing this data from multiple sources makes it difficult to monitor overdue payments, identify repayment risks, and evaluate loan portfolio performance.

An automated and scalable data pipeline is required to clean, transform, and organize banking data for effective business analysis.

## 🎯 Project Objectives

- Build an end-to-end banking data engineering pipeline.
- Ingest raw banking datasets into the Bronze layer.
- Clean and validate data in the Silver layer.
- Create business-ready analytical datasets in the Gold layer.
- Analyze loan portfolio and repayment performance.
- Identify overdue EMIs and repayment risks.
- Support data-driven banking decisions.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data processing |
| PySpark | Distributed data transformation |
| Databricks | Data engineering platform |
| Delta Lake | Data storage |
| Lakeflow Spark Declarative Pipelines | Data pipeline development |
| Databricks Workflows | Pipeline orchestration |
| Medallion Architecture | Layered data processing |
| AI/BI Dashboard | Data visualization |

## 📂 Dataset Description

The project uses four banking datasets:

1. **Customers** – Customer-related information.
2. **Loans** – Loan details and portfolio information.
3. **Repayments** – Customer repayment transactions.
4. **Collections** – Loan collection-related information.

## 🔄 Project Workflow

### 1. Data Ingestion – Bronze Layer

- Ingest raw banking CSV files into Databricks.
- Store source data in Delta format.
- Maintain raw data for further processing.

### 2. Data Cleaning – Silver Layer

- Handle missing values.
- Remove duplicate records.
- Validate data quality.
- Identify invalid records.
- Separate valid and rejected records.

### 3. Data Transformation – Gold Layer

- Transform cleaned data into business-ready datasets.
- Prepare loan portfolio analytics.
- Organize repayment and collection information.
- Create analytical tables for reporting.

### 4. Pipeline Orchestration

- Develop data pipelines using Lakeflow Spark Declarative Pipelines.
- Manage pipeline execution using Databricks Workflows.
- Organize data processing across multiple layers.

### 5. Data Visualization

- Prepare analytical datasets for reporting.
- Use AI/BI Dashboard to understand banking performance.
- Support business analysis through meaningful insights.

## 🏗️ Project Architecture


```text
         Banking CSV Datasets
                  |
        ---------------------
        |         |         |
     Customers  Loans  Repayments
                  |
              Collections
                  |
                  ▼
          BRONZE LAYER
          Raw Data Ingestion
                  |
                  ▼
          SILVER LAYER
       Cleaning & Validation
                  |
                  ▼
           GOLD LAYER
      Business-Ready Datasets
                  |
                  ▼
        AI/BI DASHBOARD
                  |
                  ▼
       Business Insights
```

## 📊 Key Business Analysis Areas

- Loan portfolio performance.
- Customer repayment behavior.
- Overdue EMI identification.
- Repayment risk analysis by branch and loan type.
- Collection performance.
- Loan repayment trends.

## 💡 Expected Business Benefits

- Better visibility into loan portfolio performance.
- Improved monitoring of overdue repayments.
- Easier identification of repayment risks.
- Better understanding of collection performance.
- Reliable data for business reporting and decision-making.

## 📁 Project Structure

```text
Banking_ETL_SDP/
│
├── transformations/
│   ├── Bronze/
│   ├── Silver/
│   └── Gold/
│
└── README.md
```

*Note: Update the folder structure above to match the actual files in your repository.*

## 🚀 Final Outcome

Developed an end-to-end banking data engineering solution using Databricks and PySpark, following Medallion Architecture to transform raw banking data into structured analytical datasets.

The solution supports loan portfolio monitoring, repayment analysis, and collection performance evaluation.

## 👩‍💻 Author

**Nagalakshmi Kaleti**

Aspiring Data Engineer | Data Analyst


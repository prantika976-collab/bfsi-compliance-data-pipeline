# 🏦 BFSI Compliance Automation Data Pipeline

### Turning raw banking transactions into clean, structured, and analysis-ready data.

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Pandas-Data%20Processing-150458?style=for-the-badge&logo=pandas&logoColor=white](https://img.shields.io/badge/Pandas-Data%20Processing-150458?style=for-the-badge\&logo=pandas\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Scikit--learn-Preprocessing-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--learn-Preprocessing-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge\&logo=jupyter\&logoColor=white)" /> \</p>

\<p align="center">   \<b>Data Engineering\</b> • \<b>Data Quality\</b> • \<b>Financial Analytics\</b> • \<b>Privacy-Aware Processing\</b> \</p>

---

## 📌 Project Overview

Financial institutions work with enormous volumes of transaction data. Before this information can support meaningful analysis, it needs to be consistent, validated, structured, and reliable.

This project implements a **BFSI (Banking, Financial Services and Insurance) transaction data preprocessing pipeline** that transforms raw banking transaction records into a clean and analysis-ready dataset.

Using Python and data-processing libraries, the pipeline performs data inspection, quality assessment, duplicate handling, datetime standardization, categorical encoding, numerical scaling, validation, and exploratory data analysis.

The focus is on building a structured and reusable data preparation workflow that can support downstream financial and compliance-oriented analytics.

## 📊 Dataset at a Glance

| Attribute                        |                          Details |
| -------------------------------- | -------------------------------: |
| Dataset                          | Bank Transaction Fraud Detection |
| Source                           |                           Kaggle |
| Original records                 |                          200,000 |
| Original features                |                               24 |
| Fraud-labelled transactions      |                           10,088 |
| Legitimate-labelled transactions |                          189,912 |
| Fraud-labelled proportion        |                            5.04% |

🔗 **Dataset:** [Bank Transaction Fraud Detection – Kaggle](https://www.kaggle.com/datasets/marusagar/bank-transaction-fraud-detection)

The dataset contains transaction, customer, account, merchant, device, geographical, and fraud-indicator information.

## ⚙️ Pipeline Architecture

```mermaid
flowchart TD
    A["📂 Raw Banking Transaction Data"] --> B["🔍 Data Ingestion & Inspection"]
    B --> C["📋 Initial Data Quality Assessment"]
    C --> D["🧹 Data Cleaning"]
    D --> E["🕒 Date & Time Standardization"]
    E --> F["🔐 Privacy-Aware Field Handling"]
    F --> G["🔄 Feature Transformation"]
    G --> H["✅ Data Validation"]
    H --> I["📊 Exploratory Data Analysis"]
    I --> J["📦 Cleaned Dataset & Quality Reports"]

    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style J fill:#dcfce7,stroke:#16a34a,color:#14532d
```

## 🔬 Key Pipeline Components

### 1. Data Ingestion & Quality Assessment

- Load and inspect the original transaction dataset.
- Examine dimensions, data types, distributions, and summary statistics.
- Generate an initial data quality baseline.
- Check missing values, duplicate records, and repeated transaction identifiers.

### 2. Data Cleaning & Standardization

- Handle exact duplicate records.
- Identify conflicting records associated with repeated transaction IDs.
- Quarantine conflicting transaction-ID groups for review instead of arbitrarily retaining a record.
- Standardize date and time fields.
- Handle missing values and normalize categorical text representations.

### 3. Privacy-Aware Processing

- Remove direct personal identifiers, including customer names, contact details, and email addresses, from the exported analytical dataset.
- Retain necessary transaction and account attributes for analysis.
- Treat customer identifiers and transaction-level information as sensitive data.

### 4. Feature Transformation

- Apply one-hot encoding to selected categorical features.
- Use Min-Max scaling for numerical attributes.
- Preserve original transaction amount and account balance values.
- Create separate scaled versions of monetary fields for transformed analysis.

### 5. Validation & Quality Reporting

- Validate transaction identifiers and fraud-label values.
- Check missing values and numerical scaling ranges.
- Verify the final dataset structure.
- Generate data quality summaries and document the final output schema.

### 6. Exploratory Data Analysis

Explore transaction patterns across:

- Fraud-labelled and legitimate-labelled transactions.
- Transaction types and device categories.
- Merchant categories and account types.
- Geographical distributions.
- Numerical transaction and account characteristics.

## 📈 Selected Analytical Findings

The exploratory analysis highlights several patterns in the dataset:

| Dimension                 | Observation                                                                                      |
| ------------------------- | ------------------------------------------------------------------------------------------------ |
| Transaction type          | Transfers recorded the highest fraud-labelled rate among the examined transaction types (5.19%). |
| Device type               | Desktop transactions had the highest rate among examined device categories (5.10%).              |
| Merchant category         | Clothing recorded the highest rate among examined merchant categories (5.20%).                   |
| Account type              | Business accounts had the highest rate among examined account types (5.17%).                     |
| Geographical distribution | Lakshadweep recorded the highest fraud-labelled transaction count in the state-level analysis.   |

These are descriptive observations from the dataset, not evidence of causal relationships or predictive performance.

## 🛠️ Technology Stack

| Technology       | Purpose                        |
| ---------------- | ------------------------------ |
| Python           | Core programming               |
| Pandas           | Data manipulation and cleaning |
| NumPy            | Numerical operations           |
| Matplotlib       | Data visualization             |
| Seaborn          | Statistical visualization      |
| Scikit-learn     | Encoding and numerical scaling |
| Jupyter Notebook | Development and documentation  |
| OpenPyXL         | Excel data ingestion           |

## 📁 Repository Structure

```text
bfsi-compliance-data-pipeline/
│
├── 📓 bfsi_compliance_data_pipeline.ipynb
│
├── 📄 BFSI_Compliance_Automation_Project_Report.pdf
│
├── 📄 requirements.txt
│
├── 📄 README.md
│
└── 📂 data/
    └── (Place the downloaded source dataset here)
```

**Note:** The original dataset and generated transaction-level output files are not included in this repository.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prantika976-collab/bfsi-compliance-data-pipeline.git
cd bfsi-compliance-data-pipeline
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download the [Bank Transaction Fraud Detection dataset](https://www.kaggle.com/datasets/marusagar/bank-transaction-fraud-detection) and place the source Excel file in the `data/` directory.

### 4. Run the notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `bfsi_compliance_data_pipeline.ipynb` and execute the cells in sequence.

## 🎯 Project Scope & Limitations

This project focuses on **batch-based data preprocessing, quality assessment, and exploratory analysis**.

It does not implement:

- Predictive fraud classification or machine learning models.
- Real-time transaction monitoring.
- Automated KYC/AML verification or regulatory decision-making.
- Cloud deployment or production-scale streaming infrastructure.

The resulting dataset is intended to provide a structured foundation for further financial analytics and compliance-oriented applications.

## 🔮 Potential Future Enhancements

- Integrate anomaly detection and predictive fraud analytics.
- Extend the pipeline to support multiple financial data sources.
- Introduce automated data quality monitoring.
- Develop interactive dashboards for transaction analysis.
- Explore scalable and real-time financial data processing.

## 👩‍💻 Author

**Prantika Biswas**

[GitHub](https://github.com/prantika976-collab)

---

\<p align="center">
&#x20; \<b>Clean Data. Reliable Insights. Stronger Financial Analytics.\</b>
\</p>

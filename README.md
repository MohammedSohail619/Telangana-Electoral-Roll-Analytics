<div align="center">

# Telangana Electoral Roll Analytics

### Large-Scale Data Engineering | Data Quality | Comparative Analytics

**Processing 59.89 Million Records Across 119 Assembly Constituencies**

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-Analytics-yellow?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-Data%20Processing-orange?style=for-the-badge&logo=postgresql&logoColor=white)
![Parquet](https://img.shields.io/badge/Apache%20Parquet-Columnar%20Storage-blue?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</div>

---

## 📌 Project at a Glance

An end-to-end data engineering and analytics project focused on processing, enriching and comparing large-scale Telangana electoral roll datasets.

The project transforms distributed constituency-level Parquet files into structured analytical datasets using Python, DuckDB and SQL.

| Project Metric | Volume |
|:---|---:|
| PreSIR Dataset | **33.41 Million Records** |
| Draft Dataset | **26.48 Million Records** |
| Combined Dataset | **59.89 Million Records** |
| Assembly Constituencies | **119** |
| Primary Analytical Engine | **DuckDB** |

## 📚 Table of Contents

- [Project Overview](#-project-overview)
- [Project Inspiration and Data Source](#-project-inspiration--data-source)
- [Technical Challenges and Solutions](#-technical-challenges--engineering-solutions)
- [Data Engineering Workflow](#-data-engineering-workflow)
- [Comparative Analytics and KPIs](#-comparative-analytics--kpi-development)
- [Dashboard and Visualisation](#-dashboard--visualisation)
- [Technology Stack](#-technology-stack)
- [Repository Structure](#-repository-structure)
- [Execution and Setup](#-execution-and-setup)
- [Key Technical Learnings](#-key-technical-learnings)
- [Data Privacy and Disclaimer](#-data-privacy--disclaimer)

---

## 🎯 Project Overview

This project demonstrates an end-to-end data engineering and analytics workflow developed to process and compare two large electoral roll datasets for Telangana, India:

- **PreSIR Electoral Roll**
- **Draft Electoral Roll**

The source data was distributed across 119 Assembly Constituency folders. The challenge was to consolidate these datasets, enrich missing geographical metadata, validate identifiers and perform large-scale comparative analysis.

The solution involved:

- Python-based multi-file data ingestion.
- Custom mapping of 119 Assembly Constituencies.
- Metadata enrichment and data standardisation.
- Parquet consolidation and ZSTD compression.
- DuckDB-based analytical SQL processing.
- Composite identifier validation and matching.
- Statewide and constituency-level KPI development.

**Objective:** Build a scalable analytical workflow that converts distributed source datasets into structured data and meaningful comparative insights.

## 💡 Project Inspiration & Data Source

This project was inspired by **The ECI Project by s1d labs**, an initiative that made electoral roll datasets accessible for exploration and analysis.

**Original Data Initiative:** [The ECI Project – s1d labs](https://labs.s1d.me/the-eci-project)

Credit to **Sarthak Sidhant and the s1d labs team** for making the underlying data accessible.

### My Independent Technical Contribution

Building on the availability of the source data, I independently developed the Telangana-focused processing and analytics workflow.

My contributions include:

- Custom reference mapping for all 119 Telangana Assembly Constituencies.
- Enrichment of source records with missing constituency metadata.
- Large-scale Parquet processing and consolidation.
- Data quality validation and composite identifier matching.
- DuckDB SQL-based comparative analytics.
- KPI calculations and dashboard development.

---

## ⚙️ Technical Challenges & Engineering Solutions

### 1. Multi-File Data Ingestion and Consolidation

**Challenge:** Source data was distributed across multiple constituency-level Parquet files rather than being available as a single analytical dataset.

**Implementation:**

- Developed a Python-based ingestion workflow.
- Identified and processed files across 119 constituency folders.
- Dynamically constructed file-processing queries.
- Consolidated distributed datasets into unified Parquet files.
- Preserved source traceability using a `source_file` attribute.

### 2. Custom Assembly Constituency Mapping

**Challenge:** The original source structure did not provide a complete standardised constituency name mapping.

The source folders contained constituency identifiers, but corresponding constituency names needed to be mapped separately.

**Implementation:**

Developed a custom reference mapping covering all **119 Telangana Assembly Constituencies**.

| Enriched Attribute | Description |
|---|---|
| `ac_number` | Standardised Assembly Constituency number |
| `ac_name` | Corresponding Assembly Constituency name |
| `state` | State identification |
| `source_file` | Original source file reference |

This metadata enrichment established a consistent geographical reference layer for both datasets.

It enabled constituency-level aggregation, comparison and reporting.

### 3. Data Transformation & Storage Optimisation

**Challenge:** Consolidating tens of millions of records introduced storage and memory considerations.

**Implementation:**

- Apache Parquet for columnar data storage.
- ZSTD compression for storage optimisation.
- Standardisation of dataset attributes.
- Intermediate Parquet generation.
- Direct analytical querying of Parquet files through DuckDB.

### 4. Large-Scale SQL Processing with DuckDB

DuckDB served as the analytical query engine for processing large datasets without requiring a traditional database server.

Key implementation areas:

- SQL-based filtering and aggregation.
- Distinct identifier extraction.
- Analytical joins and matching.
- Full outer join-based comparison.
- Intermediate result materialisation.
- Memory-conscious query execution.

The workflow was designed to reduce unnecessary data movement and avoid loading the entire dataset into Pandas DataFrames.

### 5. Data Quality & Composite Identifier Validation

A significant challenge was the presence of duplicate and incomplete identifiers.

Rather than relying on a single identifier field, the comparison workflow used composite identifier attributes.

Validation included:

- Identifier completeness checks.
- Duplicate identifier validation.
- Composite identifier construction.
- Distinct identifier extraction.
- Cross-dataset matching.
- Identification of unmatched records.

---

## 🔄 Data Engineering Workflow

The overall processing architecture:

```mermaid
flowchart TD
    A["Source Electoral Roll Data"] --> B["PreSIR Dataset"]
    A --> C["Draft Dataset"]

    B --> D["Python Data Ingestion"]
    C --> D

    D --> E["119 Constituency Mapping"]
    E --> F["Metadata Enrichment"]
    F --> G["Data Standardisation"]
    G --> H["Parquet Consolidation"]
    H --> I["ZSTD Compression"]
    I --> J["DuckDB SQL Engine"]

    J --> K["Identifier Validation"]
    K --> L["Composite Identifier Extraction"]
    L --> M["SQL-Based Matching"]
    M --> N["PreSIR vs Draft Analysis"]
    N --> O["KPI Calculations"]
    O --> P["Constituency-Level Analysis"]
    P --> Q["Analytical Dashboards"]
```

---

## 📊 Comparative Analytics & KPI Development

The analytical workflow compares complete, unique composite identifiers across PreSIR and Draft datasets.

### Key Performance Indicators

| KPI | Calculation |
|---|---|
| Unmatched PreSIR Records | Unique complete PreSIR composite identifiers not found in Draft |
| Unmatched Draft Records | Unique complete Draft composite identifiers not found in PreSIR |
| Matched Records | Unique complete composite identifiers found in both datasets |
| Unmatched PreSIR Percentage | Unmatched PreSIR identifiers / PreSIR comparison baseline × 100 |

### Analytical Outputs

- Statewide comparison KPIs.
- Constituency-wise comparative analysis.
- Top 10 constituencies based on unmatched PreSIR records.
- Identifier-based record matching.
- Visual KPI dashboards.

> **Analytical methodology note:** Incomplete identifiers are excluded from matching, and duplicate identifiers are handled through distinct identifier extraction. Unmatched identifiers represent analytical differences, not independently verified individual voter deletions or additions. A record moving between constituencies can still be matched at the statewide level.

---

## 📈 Dashboard & Visualisation

The analytical outputs are organised in the `dashboard/` directory.

The visualisation layer is designed to translate large-scale SQL analysis into easily interpretable KPIs and constituency-level insights.

**Dashboard outputs include:**

- Statewide KPI dashboard.
- Constituency-wise comparative analysis.
- Top 10 constituencies based on unmatched PreSIR records.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data ingestion and processing |
| DuckDB | Large-scale analytical query execution |
| SQL | Transformation, aggregation and matching |
| Apache Parquet | Columnar data storage |
| ZSTD | Data compression |
| Pandas | Data inspection and supporting transformations |
| Matplotlib | KPI dashboards and visualisation |
| Jupyter Notebook | Development and analytical documentation |

---

## 📁 Repository Structure

```text
Telangana-Electoral-Roll-Analytics/
│
├── notebooks/
│   ├── Pre-SIR.ipynb
│   └── SIR-draft.ipynb
│
├── dashboard/
│   └── Dashboard visualisations
│
├── scripts/
│   └── SQL analysis scripts
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Execution & Setup

### Development Environment

- Windows
- Python
- Jupyter Notebook
- DuckDB
- Apache Parquet

### 1. Clone the Repository

```bash
git clone https://github.com/MohammedSohail619/Telangana-Electoral-Roll-Analytics.git
```

### 2. Navigate to the Project Directory

```bash
cd Telangana-Electoral-Roll-Analytics
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### Dataset Configuration

The notebooks require access to the original source datasets.

Update the input and output paths according to your local environment before execution.

Original electoral roll datasets and DuckDB database files are intentionally excluded from this repository.

---

## 🧠 Key Technical Learnings

This project provided practical experience in:

- Multi-file data ingestion and consolidation.
- Custom reference data mapping and metadata enrichment.
- Processing tens of millions of records.
- Columnar storage and compression optimisation.
- Analytical SQL operations directly on Parquet files.
- Memory-conscious query execution.
- Composite identifier validation and matching.
- Handling duplicate and incomplete identifiers.
- Statewide and constituency-level comparative analytics.
- Translating large-scale data processing into visual insights.

---

## 🔒 Data Privacy & Disclaimer

This repository contains project code, documentation and aggregate analytical visualisations only.

Original electoral roll datasets, individual-level records, EPIC identifiers, tokenised identifiers and other potentially sensitive information are excluded.

This is an independent technical project focused on data engineering, data quality and comparative analytics.

The results should not be interpreted as official Election Commission of India statistics or independently verified voter deletion figures.

---

<div align="center">

### Built as an Independent Data Engineering & Analytics Portfolio Project

**Python • DuckDB • SQL • Apache Parquet • Data Engineering • Analytics**

</div>

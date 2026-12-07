\# Telangana Electoral Roll Analytics

\### Large-Scale Data Engineering, Data Quality \& Comparative Analytics Using Python, DuckDB and SQL



!\[Python](https://img.shields.io/badge/Python-3.x-blue)

!\[DuckDB](https://img.shields.io/badge/Database-DuckDB-yellow)

!\[SQL](https://img.shields.io/badge/Query%20Language-SQL-orange)

!\[Parquet](https://img.shields.io/badge/Storage-Apache%20Parquet-blue)

!\[Analytics](https://img.shields.io/badge/Focus-Data%20Engineering%20%26%20Analytics-green)



\## 1. Project Overview



This project demonstrates an end-to-end data engineering and analytics workflow developed to process and compare large-scale electoral roll datasets for Telangana, India.



The implementation involves approximately \*\*59.89 million combined records\*\* from two datasets:



\- PreSIR Electoral Roll

\- Draft Electoral Roll



The source data was distributed across 119 Assembly Constituency (AC) folders. Processing these datasets required more than simple file consolidation. The workflow involved custom metadata enrichment, constituency mapping, data standardisation, storage optimisation, identifier validation, large-scale SQL processing and comparative analytics.



The solution was developed using Python, DuckDB, SQL and Apache Parquet, with particular attention to memory-efficient processing and analytical data quality.



\*\*Project objective:\*\* Transform large, distributed electoral roll datasets into structured analytical datasets and generate meaningful statewide and constituency-level insights.



\## 2. Project Inspiration \& Data Source



This project was inspired by an initiative showcased by India Plus highlighting the work of \*\*Sarthak Sidhant\*\*, who made India's electoral roll data accessible through The ECI Project.



\*\*Original initiative:\*\* The ECI Project – s1d labs.



The project uses electoral roll datasets obtained through this initiative.



\### Independent Technical Implementation



Building on the availability of the source datasets, I independently developed a Telangana-focused data processing and analytical workflow.



My implementation includes:



\- Custom mapping of all 119 Telangana Assembly Constituencies.

\- Metadata enrichment for constituency identification.

\- Consolidation of constituency-level Parquet files.

\- Compression and storage optimisation.

\- Data quality and identifier validation.

\- Composite identifier-based matching.

\- PreSIR versus Draft comparative analysis.

\- KPI calculations and dashboard development.



\*\*Acknowledgement:\*\* Credit to Sarthak Sidhant and the s1d labs team for making the underlying data accessible. The data processing workflow, constituency mapping, analytical implementation and visualisations in this repository represent my independent work.



\## 3. Dataset Overview



| Dataset | Total Records |

|---|---:|

| PreSIR | 33,413,757 |

| Draft | 26,480,606 |

| \*\*Combined Records\*\* | \*\*59,894,363\*\* |

| Assembly Constituencies | 119 |



\### Data Characteristics



\- Multiple constituency-level Parquet files.

\- Distributed source folder structure.

\- Tokenised identifier fields.

\- Structured attributes for analytical processing.

\- Missing constituency name mapping in the source structure.



\## 4. Technical Challenges \& Engineering Solutions



\### 4.1 Multi-File Data Ingestion and Consolidation



The source datasets were distributed across multiple constituency folders rather than provided as a single analytical dataset.



Implemented a Python-based ingestion workflow to:



\- Identify and process constituency-level Parquet files.

\- Dynamically construct file processing queries.

\- Consolidate distributed datasets into unified Parquet files.

\- Maintain source traceability using a `source\\\_file` attribute.

\- Standardise the data structure for downstream analytical processing.



\### 4.2 Custom Assembly Constituency Mapping \& Metadata Enrichment



One of the key challenges was the absence of a complete constituency name mapping in the original source structure.



The source folders contained constituency identifiers, but the corresponding standardised constituency names needed to be mapped separately.



To address this, I developed a custom reference mapping covering all \*\*119 Telangana Assembly Constituencies\*\*.



The mapping process enriched the records with:



| Attribute | Description |

|---|---|

| `ac\\\_number` | Standardised Assembly Constituency number |

| `ac\\\_name` | Corresponding Assembly Constituency name |

| `state` | State-level identification |

| `source\\\_file` | Original source file reference |



This enrichment established a consistent geographical reference layer across both datasets.



It also enabled reliable constituency-level aggregations, comparisons and analytical reporting.



\### 4.3 Data Transformation \& Storage Optimisation



Large-scale data consolidation introduced storage and memory considerations.



The implementation included:



\- Consolidation of individual Parquet files.

\- Columnar data storage using Apache Parquet.

\- ZSTD compression for reduced storage footprint.

\- Standardisation of dataset attributes.

\- Intermediate Parquet generation to simplify downstream processing.

\- Direct analytical access to Parquet datasets through DuckDB.



\### 4.4 DuckDB-Based Analytical Processing



DuckDB was used as the analytical query engine to perform large-scale SQL operations directly on Parquet datasets.



Key implementation areas:



\- SQL-based filtering and aggregation.

\- Distinct identifier extraction.

\- Analytical joins and matching operations.

\- Full outer join-based comparison.

\- Intermediate result materialisation.

\- Memory-conscious query execution.



The workflow was designed to reduce unnecessary data movement and avoid loading the entire dataset into Pandas DataFrames.



\### 4.5 Data Quality \& Composite Identifier Validation



A significant challenge in comparing the datasets was the presence of duplicate and incomplete identifier records.



Rather than relying on a single identifier field, the comparison workflow used composite identifier attributes.



Validation included:



\- Completeness checks.

\- Duplicate identifier checks.

\- Composite identifier construction.

\- Distinct identifier extraction.

\- Cross-dataset matching.

\- Identification of unmatched records.



This approach helped establish a consistent matching methodology while accounting for data quality limitations.



\## 5. Comparative Analytics \& KPI Development



The PreSIR and Draft datasets were compared to identify records present in both datasets and records that could not be matched.



\### Key Performance Indicators



| KPI | Calculation |

|---|---|

| Unmatched PreSIR Records | Unique complete PreSIR composite identifiers not found in Draft |

| Unmatched Draft Records | Unique complete Draft composite identifiers not found in PreSIR |

| Matched Records | Unique complete composite identifiers found in both datasets |

| Unmatched PreSIR Percentage | Unmatched PreSIR identifiers / PreSIR comparison baseline × 100 |



\### Analytical Outputs



\- Statewide comparison KPIs.

\- Constituency-wise comparative analysis.

\- Top 10 constituencies based on unmatched PreSIR records.

\- Record matching and movement analysis.

\- Visual KPI dashboards.



\### Important Analytical Note



The comparison is based on complete, unique composite identifiers.



Incomplete identifiers are excluded from the matching exercise, while duplicate identifiers are handled through distinct identifier extraction.



Consequently, unmatched records should be interpreted as identifier-based analytical differences, not independently verified individual voter deletions or additions.



A record appearing in a different constituency can still be matched at the statewide level if its composite identifier is present in both datasets.



\## 6. Dashboard \& Visualisation



The analytical results are presented through KPI cards and comparative visualisations.



The dashboard outputs are available in the `dashboard/` directory.



Suggested dashboard contents:



\- Statewide KPI Dashboard.

\- Constituency-wise Comparative Analysis.

\- Top 10 Constituencies by Unmatched PreSIR Records.



These visualisations translate large-scale SQL analysis into accessible analytical insights.



\## 7. End-to-End Data Processing Architecture



```text

\&#x20;      SOURCE ELECTORAL ROLL DATA

\&#x20;                   |

\&#x20;         ---------------------

\&#x20;         |                   |

\&#x20;       PreSIR               Draft

\&#x20;         |                   |

\&#x20;         ---------------------

\&#x20;                   |

\&#x20;                   v

\&#x20;      PYTHON-BASED DATA INGESTION

\&#x20;                   |

\&#x20;                   v

\&#x20;      119 CONSTITUENCY MAPPING

\&#x20;                   |

\&#x20;                   v

\&#x20;       METADATA ENRICHMENT

\&#x20;                   |

\&#x20;                   v

\&#x20;      DATA STANDARDISATION

\&#x20;                   |

\&#x20;                   v

\&#x20;      PARQUET CONSOLIDATION

\&#x20;                   |

\&#x20;                   v

\&#x20;       ZSTD COMPRESSION

\&#x20;                   |

\&#x20;                   v

\&#x20;         DUCKDB SQL ENGINE

\&#x20;                   |

\&#x20;                   v

\&#x20;      IDENTIFIER VALIDATION

\&#x20;                   |

\&#x20;                   v

\&#x20;     COMPOSITE KEY EXTRACTION

\&#x20;                   |

\&#x20;                   v

\&#x20;       SQL-BASED MATCHING

\&#x20;                   |

\&#x20;                   v

\&#x20;      PRESIR VS DRAFT ANALYSIS

\&#x20;                   |

\&#x20;                   v

\&#x20;        KPI CALCULATIONS

\&#x20;                   |

\&#x20;                   v

\&#x20;     CONSTITUENCY-LEVEL ANALYSIS

\&#x20;                   |

\&#x20;                   v

\&#x20;       ANALYTICAL DASHBOARDS

```



\## 8. Technology Stack



| Technology | Implementation |

|---|---|

| Python | Data ingestion and processing workflows |

| DuckDB | Large-scale analytical query execution |

| SQL | Data transformation, aggregation and matching |

| Apache Parquet | Columnar analytical storage |

| ZSTD | Dataset compression |

| Pandas | Data inspection and supporting transformations |

| Matplotlib | KPI cards and data visualisation |

| Jupyter Notebook | Development and analytical documentation |



\## 9. Repository Structure



```text

Telangana-Electoral-Roll-Analytics/

│

├── notebooks/

│   ├── 01\\\_PreSIR\\\_Data\\\_Processing.ipynb

│   └── 02\\\_Draft\\\_and\\\_Voter\\\_Comparison.ipynb

│

├── dashboard/

│   ├── Statewide\\\_KPI\\\_Dashboard.png

│   ├── Constituency\\\_Wise\\\_Analysis.png

│   └── Top\\\_10\\\_Constituencies.png

│

├── scripts/

│   └── voter\\\_analysis.sql

│

├── README.md

├── requirements.txt

└── .gitignore

```



\*The filenames above describe the intended repository organisation; adjust them to match the actual files uploaded.\*



\## 10. Execution Environment \& Setup



\### Development Environment



\- Windows

\- Python

\- Jupyter Notebook

\- DuckDB

\- Apache Parquet



\### Install Dependencies



Clone the repository:



```bash

git clone https://github.com/YOUR-USERNAME/Telangana-Electoral-Roll-Analytics.git

```



Navigate to the project directory:



```bash

cd Telangana-Electoral-Roll-Analytics

```



Install the required dependencies:



```bash

pip install -r requirements.txt

```



Launch Jupyter Notebook:



```bash

jupyter notebook

```



\### Dataset Configuration



The notebooks require access to the original source datasets.



Update the input and output directory paths according to your local environment before executing the notebooks.



The original electoral roll datasets and DuckDB database are intentionally excluded from this repository.



\## 11. Key Technical Learnings



This project provided practical experience in:



\- Building multi-file data ingestion and consolidation workflows.

\- Designing custom reference mapping and metadata enrichment.

\- Processing datasets containing tens of millions of records.

\- Working with columnar storage and compression techniques.

\- Performing analytical SQL operations directly on Parquet files.

\- Optimising query execution under memory constraints.

\- Implementing composite identifier validation and matching.

\- Handling duplicate and incomplete identifiers.

\- Building statewide and constituency-level comparative analytics.

\- Translating large-scale data processing results into visual insights.



\## 12. Data Privacy \& Disclaimer



This repository contains project code, documentation and aggregate analytical visualisations only.



Original electoral roll datasets, individual-level records, EPIC identifiers, tokenised identifiers and other potentially sensitive information are not included.



The project is an independent technical exercise focused on data engineering, data quality, large-scale data processing and comparative analytics.



The analytical results should not be interpreted as official Election Commission of India statistics or independently verified voter deletion figures.



\---



\### Developed as an Independent Data Engineering \& Analytics Portfolio Project



\*\*Python | DuckDB | SQL | Apache Parquet | Data Engineering | Analytics\*\*


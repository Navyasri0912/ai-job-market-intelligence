# System Architecture Document

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Document Type | System Architecture Document |
| Architecture Type | Modular Layered Architecture |
| Development Approach | Incremental Development |
| Document Status | Draft |
| Repository Visibility | Public |
| Implementation Status | Planned |

---

## 2. Purpose

This document defines the proposed end-to-end system
architecture of the AI Job Market Intelligence platform.

The architecture describes system components, technology
selection, data flow, component interactions, database
design, security, deployment, monitoring and development
strategies.

The architecture supports incremental development across
Data Analytics, Business Intelligence, Data Engineering,
Natural Language Processing and Generative AI.

---

## 3. Architecture Objectives

- Support permitted job market data collection.
- Enable reproducible data ingestion.
- Maintain centralized structured data storage.
- Preserve data lineage.
- Ensure data quality and integrity.
- Support efficient data transformation.
- Extract and normalize technical skills.
- Enable SQL and Python analytical processing.
- Provide interactive Power BI dashboards.
- Support remote job eligibility analysis.
- Enable automated data pipelines.
- Support historical job market analysis.
- Enable NLP-based skill extraction.
- Generate evidence-based career recommendations.
- Provide an interactive web application.
- Maintain secure and modular system components.
- Support incremental scalability.
- Minimize unnecessary infrastructure costs.

---

## 4. Architecture Principles

### 4.1 Separation of Concerns

Each system component shall have a clearly defined
responsibility.

Data ingestion, validation, transformation, storage,
analytics and presentation shall be maintained as
separate logical components.

### 4.2 Modular Design

Components shall be designed to support independent
development, testing and maintenance.

### 4.3 Data Integrity

Database constraints, validation rules and reconciliation
checks shall protect analytical data integrity.

### 4.4 Reproducibility

Source code, configuration, dependencies and processing
rules shall be version-controlled.

### 4.5 Security by Design

Credential protection, least-privilege access and
responsible data handling shall be considered throughout
development.

### 4.6 Incremental Development

Core analytics shall be implemented before introducing
automation and AI capabilities.

### 4.7 Cost Efficiency

The initial architecture shall prioritize local
development and affordable infrastructure.

### 4.8 Responsible Data Usage

Only authorized data sources shall be integrated.

Source-specific access, retention and redistribution
restrictions shall be respected.

### 4.9 Evidence-Based Intelligence

Analytical findings and AI-generated recommendations
shall be supported by available job market data.

---

## 5. Architecture Overview

The platform consists of eleven primary architectural
layers and several cross-cutting components.

| Layer ID | Architecture Layer |
|---|---|
| L01 | Data Source Layer |
| L02 | Data Ingestion Layer |
| L03 | Raw Data Storage Layer |
| L04 | Data Validation Layer |
| L05 | Data Transformation Layer |
| L06 | Skill Intelligence Layer |
| L07 | Curated Data Storage Layer |
| L08 | Analytics Layer |
| L09 | Business Intelligence Layer |
| L10 | AI Intelligence Layer |
| L11 | Application Layer |

Cross-cutting components include:

- Version control.
- Configuration management.
- Security.
- Data governance.
- Testing.
- Logging.
- Monitoring.
- Pipeline orchestration.
- Containerization.
- CI/CD.
- Documentation.

---

## 6. Logical Architecture Diagram

```mermaid
flowchart TD

    subgraph Sources["1. Data Source Layer"]
        A1["Licensed Datasets"]
        A2["Authorized APIs"]
        A3["CSV / Excel Files"]
        A4["Occupational Reference Data"]
    end

    subgraph Ingestion["2. Data Ingestion Layer"]
        B1["File Ingestion"]
        B2["API Connectors - V2"]
        B3["Source Metadata"]
        B4["Batch Tracking"]
    end

    subgraph Raw["3. Raw Storage Layer"]
        C1["Local Raw Storage"]
        C2["PostgreSQL Raw Schema"]
        C3["Dataset Fingerprints"]
    end

    subgraph Validation["4. Data Validation Layer"]
        D1["Schema Validation"]
        D2["Field Validation"]
        D3["Duplicate Detection"]
        D4{"Quality Gate"}
        D5["Quarantine / Rejection"]
    end

    subgraph Transformation["5. Transformation Layer"]
        E1["Data Cleaning"]
        E2["Job Role Normalization"]
        E3["Location Normalization"]
        E4["Salary and Experience Processing"]
        E5["Remote Eligibility Classification"]
    end

    subgraph Skills["6. Skill Intelligence Layer"]
        F1["Skill Dictionary"]
        F2["Keyword and Regex Extraction"]
        F3["NLP Extraction - V3"]
        F4["Skill Normalization"]
    end

    subgraph Curated["7. Curated Storage Layer"]
        G1["PostgreSQL Curated Tables"]
        G2["Reference Tables"]
        G3["Job-Skill Relationships"]
        G4["Analytical Views"]
    end

    subgraph Analytics["8. Analytics Layer"]
        H1["SQL Business Analysis"]
        H2["Python EDA"]
        H3["Statistical Analysis"]
        H4["Business KPIs"]
    end

    subgraph BI["9. Business Intelligence"]
        I1["Power BI Data Model"]
        I2["DAX Measures"]
        I3["Interactive Dashboards"]
    end

    subgraph AI["10. AI Intelligence - V3"]
        J1["User Skill Input"]
        J2["Skill Gap Analysis"]
        J3["Grounded LLM Recommendations"]
        J4["Output Validation"]
    end

    subgraph Application["11. Application Layer - V3"]
        K1["Streamlit Application"]
        K2["Interactive Analytics"]
        K3["Career Recommendations"]
    end

    A1 --> B1
    A3 --> B1
    A2 --> B2

    B1 --> B3
    B2 --> B3
    B3 --> B4

    B4 --> C1
    B4 --> C2
    C1 --> C3
    C2 --> D1

    D1 --> D2
    D2 --> D3
    D3 --> D4

    D4 -->|Pass| E1
    D4 -->|Fail| D5

    E1 --> E2
    E2 --> E3
    E3 --> E4
    E4 --> E5

    A4 --> F1
    E5 --> F2
    E5 -.-> F3
    F1 --> F2
    F1 --> F3
    F2 --> F4
    F3 --> F4

    E5 --> G1
    F4 --> G3
    F1 --> G2
    G1 --> G4
    G2 --> G4
    G3 --> G4

    G4 --> H1
    G4 --> H2
    H1 --> H4
    H2 --> H3
    H3 --> H4

    G4 --> I1
    I1 --> I2
    I2 --> I3

    H4 --> J2
    J1 --> J2
    J2 --> J3
    J3 --> J4

    G4 --> K2
    J4 --> K3
    K2 --> K1
    K3 --> K1

```

---

## 7. Layer 1: Data Source Layer

### Purpose

Provide authorized job market and occupational reference
information.

### Supported Data Sources

- Licensed job posting datasets.
- Authorized user-provided CSV files.
- Authorized user-provided Excel files.
- Authorized job market APIs.
- Occupational reference datasets.
- Synthetic datasets for testing.

### Responsibilities

- Verify source permissions.
- Document dataset licenses.
- Maintain source metadata.
- Identify geographic coverage.
- Identify collection periods.
- Document retention restrictions.
- Document redistribution restrictions.

### Outputs

- Job posting records.
- Job descriptions.
- Source metadata.
- Technical skill reference information.

### Implementation Versions

- V1: Static datasets and file-based ingestion.
- V2: Authorized API integration.
- V3: NLP reference and evaluation datasets.

---

## 8. Layer 2: Data Ingestion Layer

### Purpose

Collect job market records from approved sources and
prepare them for storage and processing.

### Technologies

- Python.
- Pandas.
- Openpyxl.
- Requests.
- Apache Airflow in V2.

### File Ingestion Components

- CSV reader.
- Excel reader.
- File format validation.
- Source column mapping.
- Dataset fingerprint generation.

### API Ingestion Components

- Source-specific API connectors.
- Authentication.
- Pagination.
- Request timeout handling.
- Retry handling.
- Rate-limit handling.
- Response schema validation.

### Ingestion Metadata

- Source identifier.
- Batch identifier.
- Dataset version.
- Collection timestamp.
- File fingerprint.
- Record count.
- Execution status.

### Outputs

- Ingested source records.
- Ingestion batch metadata.
- Ingestion summaries.
- Error reports.

Unauthorized sources shall not be ingested.

---

## 9. Layer 3: Raw Data Storage Layer

### Purpose

Preserve original source records where permitted and
maintain reproducible data lineage.

### Storage Components

- Local raw data directory.
- PostgreSQL raw schema.
- PostgreSQL metadata schema.

### Local Directory

data/raw/

### Database Tables

- metadata.data_sources
- metadata.ingestion_batches
- raw.raw_job_postings

### Responsibilities

- Preserve permitted original records.
- Maintain ingestion metadata.
- Generate dataset fingerprints.
- Generate record fingerprints.
- Support source traceability.
- Support controlled reprocessing.
- Apply source-specific retention policies.

Raw data shall not be published in the public
GitHub repository.

---

## 10. Layer 4: Data Validation Layer

### Purpose

Identify invalid, incomplete, inconsistent and
duplicate job market records.

### Technologies

- Python.
- Pandas.
- Pandera where appropriate.
- PostgreSQL constraints.

### Validation Components

- Source permission validation.
- Schema validation.
- Mandatory field validation.
- Data type validation.
- Range validation.
- Date validation.
- Duplicate detection.
- Controlled vocabulary validation.
- Referential integrity validation.

### Quality Gate Outcomes

- Accepted.
- Rejected.
- Quarantined.
- Duplicate.
- Excluded by project scope.

Critical batch-level failures shall prevent
unapproved curated data loading.

### Database Tables

- quality.data_quality_issues
- quality.data_quality_metrics

### Proposed Quality Targets

| Metric | Target |
|---|---|
| Incoming mandatory field completeness | >= 95% |
| Curated mandatory field completeness | 100% |
| Residual duplicate rate | < 1% |
| Unexplained reconciliation discrepancies | 0 |

### Outputs

- Validated records.
- Rejected record information.
- Duplicate detection reports.
- Data quality metrics.
- Validation summaries.

All targets require actual evaluation.

---

## 11. Layer 5: Data Transformation Layer

### Purpose

Convert validated source records into standardized
analytical records.

### Technologies

- Python.
- Pandas.
- NumPy.
- Regular expressions.

### Text Cleaning

- Remove unnecessary HTML markup.
- Normalize whitespace.
- Handle invalid characters.
- Preserve meaningful description content.

### Job Role Normalization

Map original job titles to standardized roles:

- Data Analyst.
- Data Scientist.
- Data Engineer.
- AI Engineer.
- Machine Learning Engineer.
- Power BI Developer.
- Business Intelligence Analyst.
- MLOps Engineer.
- Other.
- Unknown.

### Company Normalization

- Standardize company names.
- Preserve original source information.
- Avoid unsupported company identity merging.

### Location Normalization

- Standardize city names.
- Standardize state and region names.
- Standardize country information.
- Preserve original location text.

### Employment Classification

- Full-time.
- Part-time.
- Contract.
- Internship.
- Freelance.
- Temporary.
- Unknown.

### Workplace Classification

- Remote.
- Hybrid.
- On-site.
- Unknown.

### Experience Processing

- Minimum experience.
- Maximum experience.
- Experience level.
- Original experience information.

### Salary Processing

- Minimum salary.
- Maximum salary.
- Currency.
- Payment period.
- Estimated salary indicator.
- Original salary information.

Missing salary and experience information shall
not be replaced with fabricated values.

### Remote Eligibility Processing

- Geographic hiring scope.
- India eligibility.
- Geographic restrictions.
- Time zone requirements.
- Supporting eligibility evidence.

Remote workplace classification alone does not
establish eligibility for India-based candidates.

### Outputs

- Cleaned job descriptions.
- Standardized job titles.
- Normalized geographic information.
- Structured employment information.
- Structured salary and experience fields.
- Remote eligibility classifications.

---

## 12. Layer 6: Skill Intelligence Layer

### Purpose

Identify and standardize technical skills mentioned
in job descriptions.

### Version 1: Keyword-Based Skill Extraction

Technologies:

- Python.
- Regular expressions.
- Configurable skill dictionaries.

Processing steps:

1. Load the canonical skill dictionary.
2. Load skill aliases.
3. Normalize job description text.
4. Apply skill matching rules.
5. Apply contextual matching rules.
6. Remove duplicate skill mentions.
7. Generate job-to-skill relationships.
8. Preserve supporting skill evidence.

### Example

Input:

Experience with Python, SQL, PostgreSQL and PowerBI.

Extracted skills:

- Python.
- SQL.
- PostgreSQL.
- Power BI.

### Version 3: NLP-Based Skill Extraction

Proposed technologies:

- spaCy.
- Scikit-learn.
- Suitable pretrained NLP models.

Processing steps:

- Text preprocessing.
- Skill entity recognition.
- Context-aware extraction.
- Canonical skill normalization.
- Prediction evaluation.

### Evaluation Metrics

- Precision.
- Recall.
- F1-score.

The NLP approach shall be evaluated against the
keyword-based baseline using held-out labeled data.

### Database Tables

- reference.skills
- reference.skill_aliases
- curated.job_skills

### Outputs

- Extracted technical skills.
- Canonical skill identifiers.
- Job-to-skill relationships.
- Extraction metadata.
- Evaluation reports.

---

## 13. Layer 7: Curated Data Storage Layer

### Purpose

Maintain validated, standardized and relational
job market information.

### Technology

PostgreSQL.

### Database Schemas

| Schema | Responsibility |
|---|---|
| metadata | Source and ingestion metadata |
| raw | Original source records |
| reference | Standardized reference entities |
| curated | Validated job market records |
| quality | Data quality information |
| analytics | Analytical SQL views |
| monitoring | Pipeline execution information |
| evaluation | Skill extraction evaluation |

### Core Database Tables

- metadata.data_sources
- metadata.ingestion_batches
- raw.raw_job_postings
- reference.companies
- reference.job_roles
- reference.locations
- reference.skills
- reference.skill_aliases
- curated.job_postings
- curated.job_source_records
- curated.job_skills
- quality.data_quality_issues
- quality.data_quality_metrics

### Future Database Tables

- curated.job_observations
- monitoring.pipeline_runs
- evaluation.skill_extraction_evaluations

### Database Design Principles

- Relational normalization.
- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- Check constraints.
- Transaction management.
- Appropriate indexing.
- Data lineage.
- Version-controlled schema changes.

### Transaction Strategy

Curated job records and their associated
relationships shall be loaded transactionally.

Failed integrity checks shall prevent incomplete
or inconsistent curated data from being committed.

### Retention-Aware Database Architecture

The database architecture shall support source-specific
data retention, authorized deletion and permitted
lineage preservation. Raw and derived data retention
permissions shall be evaluated independently.

#### Retention-Aware Foreign Key Design

| Table | Foreign Key | Nullable | Deletion Behavior |
|---|---|---|---|
| curated.job_postings | primary_raw_job_id | Yes | ON DELETE SET NULL |
| curated.job_source_records | raw_job_id | Yes | ON DELETE SET NULL |
| quality.data_quality_issues | raw_job_id | Yes | ON DELETE SET NULL |
| quality.data_quality_issues | job_id | Yes | ON DELETE SET NULL |
| curated.job_observations | raw_job_id | Yes | ON DELETE SET NULL |

Mandatory job, batch and reference relationships shall
be protected against unintended deletion. Authorized
retention operations shall explicitly handle dependent
records before deleting parent records where required.

#### Source Lineage Preservation

The curated.job_source_records table shall preserve
permitted lineage using the following fields:

- Internal curated job identifier.
- Raw record identifier when retained.
- Approved data source identifier (source_id).
- Ingestion batch identifier (batch_id).
- Deduplication matching method and confidence.
- Relationship creation timestamp.
- Authorized raw record deletion timestamp (raw_deleted_at).

Source and batch associations shall be validated at
insertion. Raw deletion timestamps shall be updated
transactionally where applicable. Lineage shall remain
available only where source conditions permit it.

#### Multi-Source Job Retention

When retention expires for one source associated with
a curated job:

- Identify affected source associations and derived fields.
- Evaluate remaining authorized sources.
- Remove restricted source-specific information.
- Rebuild curated information from permitted source records
  where necessary, including the primary raw reference.
- Recalculate extracted skills and affected analytical results.
- Delete the curated job and dependent records when continued
  retention cannot be justified by permitted source data.

Another source association does not automatically authorize
retention of information obtained from a restricted source.
If field-level provenance is insufficient, rebuild from
permitted inputs or remove the affected record.

#### Retention Decision Workflow

Evaluate permissions separately for raw records, curated
records, historical observations, extracted skills,
fingerprints, metadata, analytical outputs and external
artifacts. Unknown permissions shall be resolved before
source approval.

#### Retention Workflow Diagram

```mermaid
flowchart TD
    A["Approved Data Source"] --> B["Source Retention Policy"]
    B --> C["Raw and Curated Data Storage"]
    C --> D["Evaluate Retention by Data Category"]
    D --> E{"Deletion Required?"}
    E -->|No| F["Retain Authorized Information"]
    E -->|Yes| G["Identify Affected Records and Artifacts"]
    G --> H{"Derived Data Retention Permitted?"}
    H -->|Yes| I["Delete Restricted Raw Data"]
    I --> J["Preserve Only Permitted Lineage and Derived Data"]
    H -->|No| K["Remove Restricted Data and Rebuild from Permitted Sources"]
    J --> L["Recalculate Affected Analytics"]
    K --> L
    L --> M["Validate Integrity and External Artifact Cleanup"]
    M --> N["Record Permitted Audit Information"]
```

#### Retention Execution and Recovery

Related database deletion and lineage updates shall be
performed transactionally. The workflow shall support:

- Identification of affected records and dependencies.
- Authorized deletion and transaction rollback on failure.
- Permitted lineage preservation.
- Analytical reconciliation and referential integrity checks.
- Permitted operation logging and retry of failed cleanup.

External artifact cleanup shall use a documented procedure,
since database transactions cannot guarantee external file
deletion. Failed cleanup shall be tracked and resolved;
restricted outputs shall not be served while cleanup is pending.
Backup restoration shall not reintroduce expired information.

#### External Artifact Retention

Retention requirements shall apply to:

- Raw CSV and Excel files and processed datasets.
- Database exports and backups.
- Application logs and data quality reports.
- Power BI embedded datasets and dashboard exports.
- NLP evaluation datasets.
- AI prompts, generated outputs and application caches.

Restricted information shall not be retained indirectly
beyond applicable permissions.

#### Version-Based Implementation

| Version | Retention Capability |
|---|---|
| V1 | Documented manual retention procedure |
| V2 | Automated retention workflow where required |
| V3 | Retention controls across NLP, Generative AI and application outputs |

Final retention implementation shall be validated against
approved source conditions and PostgreSQL integration tests.

References:

- [Data Dictionary](data_dictionary.md)
- [Data Sources](data_sources.md)

---

## 14. Layer 8: Analytics Layer

### Purpose

Generate business insights from validated job
market information.

### Technologies

- PostgreSQL.
- SQL.
- Python.
- Pandas.
- NumPy.
- Matplotlib.
- Seaborn.
- Jupyter Notebook.

### SQL Analytical Components

- Joins.
- Aggregations.
- Common Table Expressions.
- Subqueries.
- Window functions.
- Ranking functions.
- Analytical views.
- Date-based analysis.
- Skill combination analysis.

### Python Analytical Components

- Exploratory Data Analysis.
- Descriptive statistics.
- Missing value analysis.
- Distribution analysis.
- Categorical analysis.
- Job role analysis.
- Technical skill analysis.
- Geographic analysis.
- Remote job analysis.
- Salary and experience analysis.

### Business KPIs

- Total distinct jobs.
- Total companies.
- Total job roles.
- Total locations.
- Total remote jobs.
- Remote job percentage.
- India-eligible remote jobs.
- Technical skill demand.
- Salary coverage.
- Experience coverage.
- Data completeness.
- Duplicate rate.
- Pipeline success rate in V2.

### Analytical Views

- analytics.vw_job_market_overview
- analytics.vw_role_demand
- analytics.vw_skill_demand
- analytics.vw_role_skill_demand
- analytics.vw_skill_combinations
- analytics.vw_location_demand
- analytics.vw_remote_jobs
- analytics.vw_india_eligible_jobs
- analytics.vw_remote_skill_demand
- analytics.vw_experience_analysis
- analytics.vw_salary_analysis
- analytics.vw_monthly_job_trends
- analytics.vw_data_quality_summary
- analytics.vw_pipeline_summary

### Analytical Integrity

- Count distinct jobs where required.
- Avoid double counting job-skill relationships.
- Exclude synthetic records from real market statistics.
- Document KPI denominators.
- Preserve unknown remote eligibility.
- Avoid mixing incompatible salary currencies.
- Communicate data coverage limitations.

---

## 15. Layer 9: Business Intelligence Layer

### Purpose

Provide interactive visual analysis of job market
information.

### Technologies

- Power BI Desktop.
- Power Query.
- DAX.
- PostgreSQL connector.

### Data Connection Strategy

Power BI shall connect to approved analytical
tables or views in PostgreSQL.

Import mode is the proposed initial strategy.

DirectQuery may be evaluated when justified by
data volume or refresh requirements.

### Proposed Fact Tables

- FactJobs.
- FactJobSkills.
- FactJobObservations in V2.

### Proposed Dimension Tables

- DimCompany.
- DimJobRole.
- DimLocation.
- DimSkill.
- DimDate.
- DimEmploymentType.
- DimWorkplaceType.
- DimRemoteEligibility.

### Data Model Architecture

```mermaid
flowchart TD
    A["DimCompany"] --> J["FactJobs"]
    B["DimJobRole"] --> J
    C["DimLocation"] --> J
    D["DimDate"] --> J
    E["DimEmploymentType"] --> J
    F["DimWorkplaceType"] --> J
    G["DimRemoteEligibility"] --> J

    J --> S["FactJobSkills"]
    H["DimSkill"] --> S
```

Relationships and filter directions shall be
validated during Power BI implementation.

### Dashboard Page 1: Job Market Overview

- Total job postings.
- Role demand.
- Company demand.
- Geographic distribution.
- Employment type distribution.

### Dashboard Page 2: Technical Skills Analysis

- Top technical skills.
- Role-wise skill demand.
- Skill combinations.
- SQL demand.
- Python demand.
- Power BI demand.

### Dashboard Page 3: Remote Job Intelligence

- Remote job distribution.
- Geographic hiring restrictions.
- India-eligible opportunities.
- Unknown eligibility.
- Remote technical skill demand.

### Dashboard Page 4: Salary and Experience Analysis

- Salary distribution.
- Salary coverage.
- Experience requirements.
- Entry-level opportunities.

### Dashboard Page 5: Historical Job Market Trends

- Monthly job demand.
- Technical skill trends.
- Remote job trends.
- Role demand changes.

Salary analysis is conditional on sufficient reliable salary data.
Experience analysis is independent of salary availability and may
be integrated into a core dashboard page. A separate Page 4 is
optional; missing salary information alone does not block V1.

Page 5 depends on sufficient historical information.

### Outputs

- Power BI data model.
- DAX measures.
- Interactive dashboards.
- Approved dashboard screenshots.
- Documented business insights.

Power BI files shall be reviewed before publication
because they may contain embedded source data.

---

## 16. Layer 10: AI Intelligence Layer

### Purpose

Provide evidence-based career intelligence and
personalized skill development recommendations.

### Development Version

V3.

### User Skill Input

Accept:

- Target job role.
- Existing technical skills.
- Optional experience preferences.
- Optional geographic preferences.

Personal identifiers shall not be required.

### Skill Gap Analysis

1. Normalize user-provided skills.
2. Retrieve role-specific skill demand.
3. Identify matching skills.
4. Identify missing skills.
5. Rank missing skills by observed demand.
6. Generate learning priorities.

### Generative AI Architecture

```mermaid
flowchart TD
    A["User Input"] --> B["Input Validation"]
    B --> C["Skill Gap Calculation"]
    D["PostgreSQL Analytical Views"] --> C
    C --> E["Validated Analytical Context"]
    E --> F["Prompt Construction"]
    F --> G["Language Model"]
    G --> H["Output Validation"]
    H --> I["Career Recommendations"]
```

### Recommendation Requirements

- Use validated analytical information.
- Ground recommendations in observed skill demand.
- Validate quantitative claims.
- Communicate data limitations.
- Avoid unsupported hiring guarantees.
- Protect user information.
- Handle external model failures safely.

### Outputs

- Matching technical skills.
- Missing technical skills.
- Skill demand percentages.
- Prioritized learning areas.
- Career development recommendations.
- Supporting explanations.

### Optional Future Enhancements

- Retrieval-Augmented Generation.
- Vector databases.
- Semantic job search.
- Local language models.

These enhancements are not mandatory for V3.

---

## 17. Layer 11: Application Layer

### Purpose

Provide an interactive interface for job market
analytics and career intelligence.

### Technology

Streamlit.

### Proposed Application Pages

- Home.
- Job Market Overview.
- Technical Skills Analysis.
- Remote Job Intelligence.
- Salary and Experience Analysis.
- Skill Gap Analysis.
- AI Career Recommendations.
- Data Sources and Limitations.

### Application Responsibilities

- Display validated analytical information.
- Support role-based filtering.
- Support geographic filtering.
- Support skill-based filtering.
- Display remote eligibility information.
- Accept user-provided skills.
- Display skill gap results.
- Display AI-generated recommendations.
- Handle empty analytical results.
- Communicate data limitations.

### Database Access

The application shall access analytical data
through controlled SQL queries.

Read-only database access shall be used where
practical.

### Deployment

The initial application shall run locally.

External deployment requires security, privacy,
cost and data publishing reviews.

---

## 18. Data Engineering Architecture

### Development Version

V2.

### Processing Strategy

The system shall implement a raw-first loading
strategy followed by validation, transformation
and curated loading.

### Pipeline Architecture

```mermaid
flowchart TD
    A["Approved Data Sources"] --> B["Extract Records"]
    B --> C["Register Ingestion Batch"]
    C --> D["Load Raw Data"]
    D --> E["Validate Records"]
    E --> F{"Quality Gate"}

    F -->|Fail| G["Reject or Quarantine"]
    F -->|Pass| H["Transform Data"]

    H --> I["Extract Skills"]
    I --> J["Load Curated Data"]
    J --> K["Validate Database Integrity"]
    K --> L["Analytical Views"]
    L --> M["Dashboards and Reports"]
```

### Extract

- Retrieve approved source records.
- Read supported files.
- Retrieve authorized API responses.

### Load Raw

- Store original records where permitted.
- Record source and ingestion metadata.

### Transform

- Validate records.
- Clean records.
- Normalize structured fields.
- Extract technical skills.
- Classify remote eligibility.

### Load Curated

- Insert or update reference entities.
- Insert or update curated jobs.
- Maintain source relationships.
- Maintain job-skill relationships.

### Validate Output

- Execute database integrity checks.
- Reconcile input and output records.
- Calculate quality metrics.
- Generate execution summaries.

---

## 19. Apache Airflow Architecture

### Purpose

Automate and monitor data collection and
processing workflows.

### Development Version

V2.

### Proposed Components

- Airflow scheduler.
- Airflow user interface and API components.
- Task execution components.
- Airflow metadata database.
- DAG definitions.
- Task execution logs.

The exact component topology depends on the
selected Airflow version and executor.

### Proposed DAG Name

job_market_ingestion_pipeline

### DAG Architecture

```mermaid
flowchart TD
    A["Start"] --> B["Validate Source Configuration"]
    B --> C["Register Ingestion Batch"]
    C --> D["Collect Source Data"]
    D --> E["Load Raw Records"]
    E --> F["Validate Records"]
    F --> G{"Critical Quality Gate"}

    G -->|Fail| H["Record Failure and Quarantine"]
    H --> I["Failed Pipeline Status"]

    G -->|Pass| J["Clean and Transform"]
    J --> K["Classify Remote Eligibility"]
    K --> L["Extract Skills"]
    L --> M["Load and Validate Curated Data"]
    M --> N{"Transaction Quality Gate"}

    N -->|Fail| O["Roll Back Transaction"]
    O --> I

    N -->|Pass| P["Commit Curated Data"]
    P --> Q["Refresh Analytical Outputs"]
    Q --> R["Generate Execution Summary"]
    R --> S["Successful Pipeline Status"]
```

### Scheduling Strategy

- Configurable source-specific schedules.
- Daily collection where permitted.
- Manual execution for testing.
- Controlled retries.
- Source-specific rate-limit handling.

### Failure Handling

- Record failed tasks.
- Preserve valid existing data.
- Prevent unintended duplicates.
- Support controlled reruns.
- Maintain failure summaries.

Airflow shall orchestrate reusable Python modules
rather than contain all business logic inside
DAG files.

---

## 20. Docker Architecture

### Development Version

V2.

### Proposed Services

| Service | Responsibility |
|---|---|
| PostgreSQL | Job market database |
| Airflow metadata database | Airflow internal metadata |
| Airflow scheduler | Workflow scheduling |
| Airflow API or UI service | Workflow management |
| Airflow execution services | Task execution |
| Processing environment | Python dependencies |
| Streamlit | V3 application |

### Docker Compose Configuration

Docker Compose shall define:

- Required services.
- Service dependencies.
- Container networks.
- Persistent volumes.
- Environment variables.
- Health checks.
- Restart policies where appropriate.

### Persistent Storage

- PostgreSQL data.
- Airflow metadata.
- Required execution logs.
- Approved local datasets.

### Network Architecture

Containers shall communicate through controlled
internal Docker networks.

Only required ports shall be exposed to the
host environment.

Power BI Desktop shall run on Windows and connect
to PostgreSQL through an appropriately configured
local database connection.

### Security

- No hardcoded credentials.
- No credentials inside container images.
- No unnecessary public port exposure.
- Dedicated database credentials.
- Environment-based configuration.

---

## 21. Monitoring and Observability Architecture

### Version 1

- Python application logging.
- Ingestion summaries.
- Data quality reports.
- SQL integrity checks.
- Processing duration measurements.

### Version 2

- Airflow execution monitoring.
- DAG status.
- Task status.
- Pipeline duration.
- Retry counts.
- Data quality metrics.
- Source collection status.
- Data freshness.

### Version 3

- NLP extraction evaluation.
- Recommendation evaluation.
- AI response validation.
- Application error logging.
- AI service latency.
- External service usage.

### Optional Monitoring Tools

- Prometheus.
- Grafana.
- MLflow for experiment tracking.

Optional tools shall be introduced only when
project complexity justifies their use.

---

## 22. Testing Architecture

### Unit Testing

Test individual functions and modules:

- File reading.
- Text cleaning.
- Skill extraction.
- Salary validation.
- Experience validation.
- Remote eligibility classification.

### Integration Testing

Test interactions between:

- Python and PostgreSQL.
- PostgreSQL and Power BI.
- Airflow and processing modules.
- Streamlit and PostgreSQL.
- AI recommendation modules.

### Data Quality Testing

- Mandatory field validation.
- Duplicate detection.
- Referential integrity.
- Data reconciliation.
- Source traceability.

### Performance Testing

- Data processing benchmarks.
- SQL query benchmarks.
- Dashboard interaction benchmarks.
- Resource utilization.

### AI Evaluation

- Skill extraction precision.
- Skill extraction recall.
- Skill extraction F1-score.
- Recommendation relevance.
- Quantitative claim grounding.
- Responsible AI behavior.

### Proposed Tools

- Pytest.
- pytest-cov.
- PostgreSQL.
- Pandera where appropriate.
- Scikit-learn evaluation metrics.

---

## 23. CI/CD Architecture

### Proposed Platform

GitHub Actions.

### Development Strategy

Basic continuous integration may be introduced
during V1.

Complete CI/CD capabilities shall be evaluated
during V3.

### Continuous Integration Workflow

```mermaid
flowchart TD
    A["Code Commit or Pull Request"]
    A --> B["Checkout Repository"]
    B --> C["Configure Python Environment"]
    C --> D["Install Dependencies"]
    D --> E["Code Quality Checks"]
    E --> F["Run Automated Tests"]
    F --> G["Dependency and Secret Checks"]
    G --> H{"All Required Checks Passed?"}

    H -->|Yes| I["Successful Validation"]
    H -->|No| J["Report Failure"]
```

### Continuous Deployment

External deployment automation may be introduced
after an appropriate hosting environment has
been selected and approved.

### Security Requirements

- Use GitHub Secrets where required.
- Exclude real credentials.
- Exclude restricted datasets.
- Use synthetic test data.
- Review dependency vulnerabilities.
- Prevent deployment when required checks fail.

---

## 24. Security Architecture

### Credential Management

Sensitive configuration shall be maintained using:

- Environment variables.
- Local .env files.
- GitHub Secrets.
- Approved secret management mechanisms.

### Database Security

- Dedicated database users.
- Least-privilege access.
- Parameterized SQL queries.
- Controlled network access.
- Separate read and write permissions where practical.

### Repository Security

The following shall not be published:

- Real credentials.
- Restricted datasets.
- Confidential employer information.
- Private database backups.
- Sensitive execution logs.
- Private keys.
- Restricted notebook outputs.
- Restricted Power BI embedded datasets.

### AI Security

- Treat external job descriptions as untrusted data.
- Separate instructions from retrieved content.
- Validate user inputs.
- Validate generated outputs.
- Prevent unauthorized tool execution.
- Protect AI service credentials.
- Avoid sending restricted data to external services.

---

## 25. Data Governance Architecture

### Governance Areas

- Source approval.
- Dataset licensing.
- Data collection permissions.
- Data retention.
- Data redistribution.
- Data lineage.
- Data quality.
- Data privacy.
- Security.
- Analytical transparency.
- Responsible AI.

### Data Lineage Architecture

```mermaid
flowchart TD
    A["Data Source"] --> B["Ingestion Batch"]
    B --> C["Raw Record"]
    C --> D["Validation Result"]
    D --> E["Curated Job"]
    E --> F["Job-Skill Relationships"]
    F --> G["Analytical Views"]
    G --> H["Dashboards"]
    G --> I["AI Recommendations"]
```

Data lineage shall be maintained to the extent
permitted by source retention conditions.

The MIT software license does not automatically
grant redistribution rights for external datasets.

---

## 26. Deployment Architecture

### Version 1: Local Analytics Environment

Windows components:

- VS Code.
- Power BI Desktop.

WSL2 Ubuntu components:

- Python virtual environment.
- Git.
- Python processing modules.
- Jupyter Notebook.
- PostgreSQL.

```mermaid
flowchart TD
    A["CSV and Excel Datasets"] --> B["Python Processing"]
    B --> C["PostgreSQL"]
    C --> D["SQL Analysis"]
    C --> E["Python EDA"]
    C --> F["Power BI Desktop on Windows"]
```

### Version 2: Containerized Data Engineering

Components:

- WSL2 Ubuntu.
- Docker.
- Docker Compose.
- PostgreSQL container.
- Apache Airflow services.
- Python processing environment.
- Persistent storage.

```mermaid
flowchart TD
    A["Approved Data Sources"] --> B["Apache Airflow"]
    B --> C["Python Processing Modules"]
    C --> D["PostgreSQL Container"]
    D --> E["Analytical Views"]
    E --> F["Power BI Desktop"]
```

### Version 3: AI-Enhanced Application

Additional components:

- NLP skill extraction.
- Skill gap analysis.
- LLM integration.
- Streamlit.
- GitHub Actions.

```mermaid
flowchart TD
    A["PostgreSQL Analytical Views"] --> B["Skill Intelligence"]
    B --> C["Recommendation Engine"]
    C --> D["Output Validation"]
    D --> E["Streamlit Application"]
```

External hosting is optional and depends on
cost, security and data publishing permissions.

---

## 27. Project Directory Architecture

| Directory | Responsibility |
|---|---|
| app/ | Streamlit application |
| configs/ | Non-sensitive configuration files |
| dags/ | Apache Airflow DAG definitions |
| dashboard/powerbi/ | Reviewed Power BI files |
| dashboard/screenshots/ | Approved dashboard screenshots |
| data/raw/ | Local original source data |
| data/processed/ | Local transformed datasets |
| data/sample/ | Safe sample and synthetic datasets |
| docs/ | Project documentation |
| logs/ | Local execution logs |
| notebooks/ | Exploratory data analysis |
| reports/ | Approved analytical reports |
| scripts/ | Utility and execution scripts |
| sql/schema/ | Database schema definitions |
| sql/queries/ | SQL analytical queries |
| sql/views/ | Analytical view definitions |
| src/ingestion/ | Data ingestion modules |
| src/validation/ | Data validation modules |
| src/preprocessing/ | Data cleaning and transformation |
| src/analysis/ | Analytical processing |
| src/nlp/ | Skill extraction and NLP |
| src/recommendation/ | Recommendation engine |
| tests/ | Automated tests |
| .github/workflows/ | CI/CD workflows |

Additional directories may be introduced when
required by implementation.

---

## 28. Component Interaction Matrix

| Source Component | Target Component | Interface |
|---|---|---|
| Static Dataset | Python Ingestion | CSV or Excel |
| Authorized API | Python Connector | HTTPS and JSON |
| Python Ingestion | PostgreSQL | SQLAlchemy and Psycopg |
| Raw Database | Validation Module | SQL queries |
| Validation Module | Transformation Module | Python interfaces |
| Transformation Module | Skill Extraction | Python interfaces |
| Processing Modules | Curated Database | Database transactions |
| PostgreSQL | SQL Analytics | SQL queries and views |
| PostgreSQL | Python EDA | Database connection |
| PostgreSQL | Power BI | PostgreSQL connector |
| Airflow | Processing Modules | Task execution |
| Airflow | Monitoring | Execution metadata |
| Analytical Views | Recommendation Engine | Controlled SQL queries |
| Recommendation Engine | Language Model | Approved model interface |
| PostgreSQL | Streamlit | Controlled database connection |
| Recommendation Engine | Streamlit | Python interface |
| GitHub Actions | Test Environment | Automated workflows |

---

## 29. Architecture Decision Register

| ID | Decision | Rationale |
|---|---|---|
| ADR-001 | Modular layered architecture | Separation of responsibilities |
| ADR-002 | PostgreSQL database | Relational integrity and SQL analytics |
| ADR-003 | Raw and curated data separation | Traceability and reproducibility |
| ADR-004 | Python processing | Flexible ingestion and transformation |
| ADR-005 | Power BI for V1 | Business intelligence capabilities |
| ADR-006 | Keyword extraction before NLP | Establish measurable baseline |
| ADR-007 | Apache Airflow in V2 | Workflow orchestration |
| ADR-008 | Docker in V2 | Reproducible environments |
| ADR-009 | Streamlit in V3 | Interactive Python application |
| ADR-010 | Grounded AI recommendations | Reduce unsupported claims |
| ADR-011 | Local-first development | Reduce infrastructure costs |
| ADR-012 | Synthetic public sample data | Protect restricted datasets |
| ADR-013 | GitHub Actions for CI | Automated validation |
| ADR-014 | Unknown eligibility classification | Prevent unsupported claims |
| ADR-015 | Incremental implementation | Reduce development complexity |

All architecture decisions are proposed and may
be revised with documented justification.

---

## 30. Architecture Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Data source access unavailable | Maintain approved alternatives |
| API restrictions | Respect source terms |
| Dataset schema changes | Source-specific validation |
| Missing job descriptions | Dataset suitability assessment |
| Duplicate job records | Fingerprinting and deduplication |
| Incorrect skill extraction | Alias rules and evaluation |
| Incorrect remote eligibility | Evidence-based classification |
| Database performance issues | Indexing and query optimization |
| Pipeline failures | Retries and idempotent processing |
| Resource limitations | Batch processing and benchmarks |
| Credential exposure | Secure configuration and secret scanning |
| Restricted data publication | Repository and artifact review |
| AI hallucinations | Grounded context and output validation |
| Geographic sampling bias | Coverage disclosures |
| External service costs | Usage monitoring and prior approval |
| Retention and lineage conflicts | Retention-aware foreign keys, source-specific permissions, controlled deletion workflows and referential integrity testing |

---

## 31. Architecture Acceptance Criteria

The architecture shall be considered suitable when:

- Required business capabilities are supported.
- Functional requirements are traceable.
- Data flows are clearly documented.
- Component responsibilities are defined.
- Database relationships are consistent.
- Security requirements are addressed.
- Data governance requirements are addressed.
- Version-wise implementation is feasible.
- Components can be tested independently.
- Core analytics can operate without AI services.
- Core V1 functionality can run locally.
- Significant limitations are documented.

Actual architecture validation shall occur during
implementation and testing.

---

## 32. Assumptions and Limitations

- Final datasets have not been selected.
- Source permissions require verification.
- Hardware performance has not been benchmarked.
- PostgreSQL schema definitions remain provisional.
- Retention-aware database relationships have been defined
  at the architecture and documentation level.
- PostgreSQL retention constraints and deletion workflows
  require implementation and testing.
- Actual retention periods and derived data permissions
  depend on approved source conditions.
- Multi-source retention behavior requires integration testing.
- External artifact and backup deletion procedures require
  implementation and validation.
- Airflow deployment depends on the selected version.
- NLP model selection depends on evaluation results.
- External AI access has not been finalized.
- Historical analysis depends on sufficient data.
- Public deployment depends on data permissions.
- Power BI connectivity requires local verification.
- Power BI sharing may require additional licensing.
- Optional monitoring tools are not mandatory.
- Production-scale availability is not guaranteed.

---

## 33. Conclusion

The AI Job Market Intelligence architecture provides
a modular foundation for job market analytics,
business intelligence, data engineering and
artificial intelligence.

The platform will be implemented incrementally,
beginning with reliable data ingestion, PostgreSQL,
SQL analysis, Python EDA and Power BI.

Automation, historical analysis, NLP and Generative AI
will be introduced in subsequent development versions.

The architecture prioritizes data quality, security,
reproducibility, responsible data usage and
evidence-based analytical intelligence.

---

Author: Raavi Navyasri

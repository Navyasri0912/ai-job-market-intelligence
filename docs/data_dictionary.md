# Data Dictionary

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Document Type | Data Dictionary |
| Database | PostgreSQL |
| Document Status | Draft |
| Repository Visibility | Public |
| Schema Status | Proposed |

---

## 2. Purpose

This document defines the proposed database entities,
column names, data types, constraints, relationships,
validation rules and analytical definitions for the
AI Job Market Intelligence platform.

The data dictionary supports consistent implementation
across Python, PostgreSQL, SQL, Power BI, Apache Airflow,
Natural Language Processing and Streamlit.

---

## 3. Database Design Objectives

- Maintain structured job market information.
- Reduce unnecessary data duplication.
- Maintain referential integrity.
- Preserve source data where permitted.
- Support data validation and transformation.
- Support technical skill extraction.
- Support remote job eligibility analysis.
- Enable efficient SQL queries.
- Support Power BI data modeling.
- Support historical job market analysis.
- Enable automated data pipelines.
- Maintain data traceability.
- Support future AI-based recommendations.

---

## 4. Database Naming Conventions

| Component | Convention | Example |
|---|---|---|
| Database | snake_case | ai_job_market |
| Schema | lowercase | curated |
| Table | plural snake_case | job_postings |
| Column | snake_case | job_title |
| Primary Key | entity_id | job_id |
| Foreign Key | referenced entity identifier | company_id |
| Boolean | is_ or has_ prefix | is_remote |
| Timestamp | _at suffix | created_at |
| Date | _date suffix | posting_date |
| Index | idx_table_column | idx_jobs_role_id |
| Unique Constraint | uq_table_column | uq_skills_name |
| Check Constraint | chk_table_description | chk_salary_range |

All database identifiers shall use lowercase
snake_case naming conventions.

---

## 5. Proposed Database Schemas

| Schema | Purpose |
|---|---|
| metadata | Source and ingestion metadata |
| raw | Original source records |
| reference | Standardized reference entities |
| curated | Validated analytical job data |
| quality | Data quality metrics and issues |
| analytics | SQL reporting views |
| monitoring | Pipeline execution monitoring |
| evaluation | Skill extraction evaluation |

Database schemas provide logical separation
between different system responsibilities.

---

## 6. Data Type Standards

| PostgreSQL Data Type | Usage |
|---|---|
| BIGINT | Internal identifiers |
| INTEGER | Counts and durations |
| SMALLINT | Small numeric values |
| VARCHAR(n) | Short structured text |
| TEXT | Long text and descriptions |
| BOOLEAN | True or false indicators |
| NUMERIC(p,s) | Salary and decimal measurements |
| DATE | Calendar dates |
| TIMESTAMPTZ | Timezone-aware timestamps |
| JSONB | Flexible source records and metadata |
| UUID | Optional globally unique identifiers |

Internal primary keys will use BIGINT identity
columns unless another identifier is justified.

All operational timestamps shall be stored using
timezone-aware PostgreSQL timestamps.

---

## 7. Constraint Abbreviations

| Abbreviation | Meaning |
|---|---|
| PK | Primary Key |
| FK | Foreign Key |
| NN | Not Null |
| UQ | Unique |
| CK | Check Constraint |
| NULL | Nullable |
| DEFAULT | Default Value |

---

## 8. Metadata Schema

### 8.1 Table: metadata.data_sources

Purpose:

Maintain information about each approved data source.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| source_id | BIGINT | PK | Internal source identifier |
| source_code | VARCHAR(30) | NN, UQ | Unique source code |
| source_name | VARCHAR(150) | NN | Source name |
| source_type | VARCHAR(30) | NN | Dataset, API or synthetic |
| source_url | TEXT | NULL | Source website or endpoint |
| license_name | VARCHAR(150) | NULL | Applicable license |
| license_url | TEXT | NULL | License reference |
| access_method | VARCHAR(50) | NN | Collection method |
| permission_status | VARCHAR(30) | NN | Source approval status |
| redistribution_allowed | BOOLEAN | NULL | Redistribution permission |
| retention_policy | TEXT | NULL | Data retention conditions |
| attribution_required | BOOLEAN | NULL | Attribution requirement |
| attribution_text | TEXT | NULL | Required attribution |
| is_synthetic | BOOLEAN | NN | Synthetic source indicator |
| is_active | BOOLEAN | NN | Active source indicator |
| verified_at | TIMESTAMPTZ | NULL | Permission verification time |
| created_at | TIMESTAMPTZ | NN | Record creation time |
| updated_at | TIMESTAMPTZ | NN | Record update time |

Validation Rules:

- Source code must be unique.
- Source name must not be empty.
- Source approval status must use supported values.
- Unknown redistribution permission must not be
  interpreted as approval.
- Only approved sources may be used for ingestion.

---

### 8.2 Table: metadata.ingestion_batches

Purpose:

Track each dataset import or automated collection batch.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| batch_id | BIGINT | PK | Internal batch identifier |
| source_id | BIGINT | FK, NN | Associated data source |
| batch_reference | VARCHAR(100) | NN, UQ | Unique batch reference |
| dataset_name | VARCHAR(255) | NULL | Dataset name |
| dataset_version | VARCHAR(100) | NULL | Dataset version |
| file_name | VARCHAR(255) | NULL | Imported file name |
| file_format | VARCHAR(20) | NULL | CSV, XLSX or JSON |
| file_hash | VARCHAR(64) | NULL | SHA-256 file fingerprint |
| ingestion_method | VARCHAR(30) | NN | Manual or automated |
| started_at | TIMESTAMPTZ | NN | Ingestion start time |
| completed_at | TIMESTAMPTZ | NULL | Ingestion completion time |
| total_records | INTEGER | NULL | Number of input records |
| accepted_records | INTEGER | NULL | Accepted records |
| rejected_records | INTEGER | NULL | Rejected records |
| duplicate_records | INTEGER | NULL | Duplicate records |
| excluded_records | INTEGER | NULL | Out-of-scope records |
| batch_status | VARCHAR(30) | NN | Execution status |
| error_message | TEXT | NULL | Failure description |
| created_at | TIMESTAMPTZ | NN | Record creation time |

Foreign Key:

source_id references metadata.data_sources.source_id

Validation Rules:

- Record counts must be non-negative.
- Completion time must not precede start time.
- Completed batches must have reconciled record counts.
- Repeated file fingerprints shall be reviewed to
  prevent unintended duplicate ingestion.

---

## 9. Raw Data Schema

### 9.1 Table: raw.raw_job_postings

Purpose:

Preserve original source records where permitted.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| raw_job_id | BIGINT | PK | Internal raw record identifier |
| batch_id | BIGINT | FK, NN | Associated ingestion batch |
| source_job_id | VARCHAR(255) | NULL | Original source identifier |
| source_row_number | INTEGER | NULL | Original file row number |
| raw_payload | JSONB | NN | Original source record |
| record_hash | VARCHAR(64) | NN | Record fingerprint |
| validation_status | VARCHAR(30) | NN | Validation status |
| processing_status | VARCHAR(30) | NN | Processing status |
| collected_at | TIMESTAMPTZ | NN | Collection timestamp |
| ingested_at | TIMESTAMPTZ | NN | Ingestion timestamp |

Foreign Key:

batch_id references metadata.ingestion_batches.batch_id

Validation Rules:

- Raw payload must contain a valid JSON object.
- Every raw record must belong to an ingestion batch.
- Record fingerprints shall support duplicate detection.
- Raw records must not be overwritten by cleaning operations.
- Retention shall follow source-specific permissions.

---

## 10. Reference Data Schema

### 10.1 Table: reference.companies

Purpose:

Maintain standardized company information.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| company_id | BIGINT | PK | Internal company identifier |
| company_name | VARCHAR(255) | NN | Display company name |
| normalized_name | VARCHAR(255) | NN | Standardized company name |
| industry | VARCHAR(150) | NULL | Industry category |
| company_size | VARCHAR(50) | NULL | Company size category |
| headquarters_country | VARCHAR(100) | NULL | Headquarters country |
| company_website | TEXT | NULL | Official website |
| created_at | TIMESTAMPTZ | NN | Record creation time |
| updated_at | TIMESTAMPTZ | NN | Record update time |

Validation Rules:

- Company name must not be empty.
- Company names shall be normalized.
- Identical names shall not automatically be treated
  as the same legal company.
- Missing company information shall remain unknown.

---

### 10.2 Table: reference.job_roles

Purpose:

Maintain standardized target job roles.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| role_id | BIGINT | PK | Internal role identifier |
| role_code | VARCHAR(30) | NN, UQ | Unique role code |
| role_name | VARCHAR(150) | NN, UQ | Standardized role name |
| role_category | VARCHAR(100) | NN | Role category |
| role_description | TEXT | NULL | Role description |
| is_active | BOOLEAN | NN | Active role indicator |
| created_at | TIMESTAMPTZ | NN | Record creation time |

Initial Reference Values:

| Role Code | Role Name | Role Category |
|---|---|---|
| DA | Data Analyst | Data Analytics |
| DS | Data Scientist | Data Science |
| DE | Data Engineer | Data Engineering |
| AIE | AI Engineer | Artificial Intelligence |
| MLE | Machine Learning Engineer | Machine Learning |
| PBI | Power BI Developer | Business Intelligence |
| BIA | Business Intelligence Analyst | Business Intelligence |
| MLOPS | MLOps Engineer | MLOps |
| OTHER | Other | Other |
| UNKNOWN | Unknown | Unknown |

Validation Rules:

- Role codes must be unique.
- Role names must be unique.
- Original job titles must remain available.
- Unclear role mappings shall use Unknown.

---

### 10.3 Table: reference.locations

Purpose:

Maintain standardized geographic information.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| location_id | BIGINT | PK | Internal location identifier |
| city | VARCHAR(150) | NULL | City name |
| state_region | VARCHAR(150) | NULL | State or region |
| country_name | VARCHAR(100) | NULL | Country name |
| country_code | VARCHAR(2) | NULL | ISO country code |
| geographic_region | VARCHAR(100) | NULL | Geographic region |
| created_at | TIMESTAMPTZ | NN | Record creation time |

Validation Rules:

- Country codes shall follow ISO 3166-1 alpha-2.
- Missing geographic information shall remain null.
- Worldwide remote shall not be stored as a country.
- Job location and hiring eligibility shall be
  maintained separately.

---

### 10.4 Table: reference.skills

Purpose:

Maintain standardized technical skill information.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| skill_id | BIGINT | PK | Internal skill identifier |
| skill_name | VARCHAR(150) | NN, UQ | Canonical skill name |
| normalized_name | VARCHAR(150) | NN, UQ | Normalized skill name |
| skill_category | VARCHAR(100) | NN | Skill category |
| skill_subcategory | VARCHAR(100) | NULL | Skill subcategory |
| skill_description | TEXT | NULL | Skill description |
| reference_source | VARCHAR(100) | NULL | Taxonomy source |
| external_reference_id | VARCHAR(255) | NULL | External taxonomy identifier |
| is_active | BOOLEAN | NN | Active skill indicator |
| created_at | TIMESTAMPTZ | NN | Record creation time |
| updated_at | TIMESTAMPTZ | NN | Record update time |

Initial Skill Categories:

- Programming Languages.
- Query Languages.
- Databases.
- Data Analytics.
- Business Intelligence.
- Data Visualization.
- Statistics.
- Machine Learning.
- Deep Learning.
- Natural Language Processing.
- Generative AI.
- Computer Vision.
- Data Engineering.
- Cloud Computing.
- MLOps.
- DevOps.
- Big Data.
- Version Control.
- Software Testing.

Example Reference Values:

| Skill Name | Skill Category |
|---|---|
| Python | Programming Languages |
| R | Programming Languages |
| SQL | Query Languages |
| PostgreSQL | Databases |
| MySQL | Databases |
| Oracle Database | Databases |
| Microsoft Excel | Data Analytics |
| Pandas | Data Analytics |
| NumPy | Data Analytics |
| Power BI | Business Intelligence |
| Tableau | Business Intelligence |
| DAX | Business Intelligence |
| Matplotlib | Data Visualization |
| Statistics | Statistics |
| Scikit-learn | Machine Learning |
| TensorFlow | Deep Learning |
| PyTorch | Deep Learning |
| spaCy | Natural Language Processing |
| LLM | Generative AI |
| RAG | Generative AI |
| YOLO | Computer Vision |
| Apache Airflow | Data Engineering |
| Apache Spark | Big Data |
| AWS | Cloud Computing |
| Azure | Cloud Computing |
| MLflow | MLOps |
| Docker | DevOps |
| Kubernetes | DevOps |
| Git | Version Control |
| Pytest | Software Testing |

---

### 10.5 Table: reference.skill_aliases

Purpose:

Map alternative skill names to canonical skills.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| alias_id | BIGINT | PK | Internal alias identifier |
| skill_id | BIGINT | FK, NN | Canonical skill identifier |
| alias_name | VARCHAR(150) | NN | Alternative skill name |
| normalized_alias | VARCHAR(150) | NN | Normalized alias |
| match_type | VARCHAR(30) | NN | Exact, phrase or regex |
| case_sensitive | BOOLEAN | NN | Case sensitivity indicator |
| requires_context | BOOLEAN | NN | Context validation indicator |
| is_active | BOOLEAN | NN | Active alias indicator |
| created_at | TIMESTAMPTZ | NN | Record creation time |

Foreign Key:

skill_id references reference.skills.skill_id

Unique Constraint:

skill_id and normalized_alias

Example Values:

| Canonical Skill | Alias |
|---|---|
| Power BI | PowerBI |
| Power BI | Microsoft Power BI |
| PostgreSQL | Postgres |
| Microsoft Excel | MS Excel |
| AWS | Amazon Web Services |
| Apache Airflow | Airflow |
| Scikit-learn | sklearn |
| Natural Language Processing | NLP |
| Large Language Model | LLM |
| Retrieval-Augmented Generation | RAG |

Validation Rules:

- Each alias must reference an existing skill.
- Duplicate aliases for the same skill are prohibited.
- Ambiguous aliases require contextual validation.
- Substring matching must not create false positives.

For example, the skill R must not be extracted
from unrelated words containing the letter R.

---

## 11. Curated Data Schema

### 11.1 Table: curated.job_postings

Purpose:

Maintain validated and standardized job posting records.

Development Version: V1

#### Identification Fields

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| job_id | BIGINT | PK | Internal curated job identifier |
| primary_raw_job_id | BIGINT | FK, NULL | Primary raw source record when retained and permitted |
| company_id | BIGINT | FK, NULL | Associated company |
| role_id | BIGINT | FK, NN | Standardized job role |
| location_id | BIGINT | FK, NULL | Standardized primary location |
| job_title | VARCHAR(255) | NN | Original job title |
| normalized_job_title | VARCHAR(255) | NN | Standardized job title |
| job_description | TEXT | NN | Cleaned job description |
| job_url | TEXT | NULL | Original job posting URL |
| canonical_job_url | TEXT | NULL | Normalized job posting URL |
| job_fingerprint | VARCHAR(64) | NN | Deduplication fingerprint |

#### Employment Fields

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| employment_type | VARCHAR(30) | NN | Employment category |
| workplace_type | VARCHAR(30) | NN | Workplace arrangement |
| experience_level | VARCHAR(30) | NN | Experience category |
| experience_min_years | NUMERIC(5,2) | NULL | Minimum experience |
| experience_max_years | NUMERIC(5,2) | NULL | Maximum experience |
| experience_original | TEXT | NULL | Original experience text |
| education_requirement | TEXT | NULL | Education requirement |
| location_original | TEXT | NULL | Original location text |

#### Salary Fields

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| salary_min | NUMERIC(18,2) | NULL | Minimum salary |
| salary_max | NUMERIC(18,2) | NULL | Maximum salary |
| salary_currency | VARCHAR(3) | NULL | ISO currency code |
| salary_period | VARCHAR(20) | NULL | Salary payment period |
| salary_original | TEXT | NULL | Original salary information |
| salary_is_estimated | BOOLEAN | NULL | Estimated salary indicator |

#### Remote Eligibility Fields

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| remote_scope | VARCHAR(30) | NN | Geographic hiring scope |
| india_eligibility | VARCHAR(30) | NN | India-based candidate eligibility |
| eligibility_evidence | TEXT | NULL | Supporting eligibility evidence |
| eligibility_method | VARCHAR(30) | NULL | Classification method |
| eligibility_checked_at | TIMESTAMPTZ | NULL | Classification timestamp |
| timezone_requirement | TEXT | NULL | Required working time zone |
| hiring_location_text | TEXT | NULL | Original hiring restriction |

#### Lifecycle and Audit Fields

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| posting_date | DATE | NULL | Original posting date |
| expiration_date | DATE | NULL | Posting expiration date |
| first_seen_at | TIMESTAMPTZ | NN | First observation time |
| last_seen_at | TIMESTAMPTZ | NN | Latest observation time |
| job_status | VARCHAR(30) | NN | Known posting status |
| transformation_version | VARCHAR(50) | NN | Processing version |
| created_at | TIMESTAMPTZ | NN | Record creation time |
| updated_at | TIMESTAMPTZ | NN | Record update time |

Foreign Keys:

- primary_raw_job_id references raw.raw_job_postings.raw_job_id
  with ON DELETE SET NULL.
- A primary raw record shall be associated during
  initial curated record creation.
- The reference may become NULL following an
  authorized raw data retention operation.
- Curated information shall remain available only
  when continued retention is permitted.
- company_id references reference.companies.
- role_id references reference.job_roles.
- location_id references reference.locations.

Validation Rules:

- Job title must not be empty.
- Job description must not be empty.
- Minimum experience must be non-negative.
- Maximum experience must be non-negative.
- Minimum experience must not exceed maximum experience.
- Salary values must be non-negative.
- Minimum salary must not exceed maximum salary.
- Salary currency shall follow ISO 4217.
- First observation must not occur after last observation.
- Positive India eligibility requires supporting evidence.
- Missing salary values shall remain null.
- Missing experience values shall remain null.
- Unknown posting status shall not be interpreted as active.

---

### 11.2 Table: curated.job_source_records

Purpose:

Maintain lineage between curated job postings and
all associated raw source records.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| job_source_record_id | BIGINT | PK | Internal relationship identifier |
| job_id | BIGINT | FK, NN | Curated job identifier |
| raw_job_id | BIGINT | FK, NULL, UQ | Associated raw record when retained |
| source_id | BIGINT | FK, NN | Associated approved data source |
| batch_id | BIGINT | FK, NN | Associated ingestion batch |
| raw_deleted_at | TIMESTAMPTZ | NULL | Authorized raw record deletion timestamp |
| match_method | VARCHAR(50) | NN | Deduplication matching method |
| match_confidence | NUMERIC(5,4) | NULL | Matching confidence |
| linked_at | TIMESTAMPTZ | NN | Relationship creation time |

Foreign Keys:

- job_id references curated.job_postings.job_id.
- raw_job_id references raw.raw_job_postings.raw_job_id
  with ON DELETE SET NULL.
- source_id references metadata.data_sources.source_id.
- batch_id references metadata.ingestion_batches.batch_id.
- The source_id and batch_id shall be consistent
  with the original raw record at insertion.
- Source and batch metadata shall be retained only
  when permitted by applicable source conditions.
- Raw record deletion shall not remove permitted
  source-level lineage information.
- raw_deleted_at shall be populated by the
  authorized retention workflow when applicable.

Validation Rules:

- Each raw record maps to at most one curated job.
- A curated job may reference multiple raw records.
- Matching confidence must be between 0 and 1.
- Suspected duplicates shall not be merged without
  sufficient matching evidence.

---

### 11.3 Table: curated.job_skills

Purpose:

Maintain relationships between job postings and skills.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| job_skill_id | BIGINT | PK | Internal relationship identifier |
| job_id | BIGINT | FK, NN | Associated job posting |
| skill_id | BIGINT | FK, NN | Associated technical skill |
| extraction_method | VARCHAR(30) | NN | Extraction method |
| extraction_version | VARCHAR(50) | NN | Extraction configuration version |
| matched_text | TEXT | NULL | Extracted skill evidence |
| requirement_type | VARCHAR(30) | NN | Required, preferred or unknown |
| confidence_score | NUMERIC(5,4) | NULL | Extraction confidence |
| extracted_at | TIMESTAMPTZ | NN | Extraction timestamp |

Foreign Keys:

- job_id references curated.job_postings.job_id.
- skill_id references reference.skills.skill_id.

Unique Constraint:

job_id and skill_id

Validation Rules:

- A job may have multiple skills.
- A skill may belong to multiple jobs.
- Duplicate job-to-skill relationships are prohibited.
- Confidence scores must be between 0 and 1.
- Keyword extraction shall not fabricate confidence scores.
- Required and preferred skills shall be distinguished
  only when supported by job description evidence.

---

## 12. Data Quality Schema

### 12.1 Table: quality.data_quality_issues

Purpose:

Record individual data validation failures.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| issue_id | BIGINT | PK | Internal issue identifier |
| batch_id | BIGINT | FK, NN | Associated ingestion batch |
| raw_job_id | BIGINT | FK, NULL | Associated raw record when retained and permitted |
| job_id | BIGINT | FK, NULL | Associated curated record |
| rule_code | VARCHAR(50) | NN | Validation rule identifier |
| field_name | VARCHAR(100) | NULL | Affected field |
| issue_type | VARCHAR(50) | NN | Validation issue category |
| severity | VARCHAR(20) | NN | Issue severity |
| issue_description | TEXT | NN | Validation failure details |
| resolution_status | VARCHAR(30) | NN | Resolution status |
| detected_at | TIMESTAMPTZ | NN | Detection timestamp |
| resolved_at | TIMESTAMPTZ | NULL | Resolution timestamp |

Foreign Keys:

- batch_id references metadata.ingestion_batches.batch_id.
- raw_job_id references raw.raw_job_postings.raw_job_id
  with ON DELETE SET NULL.
- job_id references curated.job_postings.job_id
  with ON DELETE SET NULL.

Validation Rules:

- Each issue must reference an ingestion batch.
- Severity must use supported values.
- Sensitive information shall not be exposed.
- Critical failures shall prevent invalid curated loads.
- Raw record references may become NULL following
  authorized raw data deletion.
- Curated job references may become NULL following
  authorized curated data deletion.
- Data quality issue descriptions shall not retain
  restricted raw payload content.
- Quality records shall comply with applicable
  source-specific retention requirements.
---

### 12.2 Table: quality.data_quality_metrics

Purpose:

Store aggregated data quality measurements.

Development Version: V1

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| metric_id | BIGINT | PK | Internal metric identifier |
| batch_id | BIGINT | FK, NN | Associated ingestion batch |
| metric_name | VARCHAR(100) | NN | Metric name |
| measurement_stage | VARCHAR(30) | NN | Raw or curated stage |
| metric_value | NUMERIC(18,6) | NULL | Measured value |
| numerator | BIGINT | NULL | Metric numerator |
| denominator | BIGINT | NULL | Metric denominator |
| threshold_value | NUMERIC(18,6) | NULL | Configured threshold |
| threshold_operator | VARCHAR(10) | NULL | Comparison operator |
| metric_unit | VARCHAR(30) | NN | Count, ratio or percentage |
| metric_status | VARCHAR(30) | NN | Pass, fail or not applicable |
| measured_at | TIMESTAMPTZ | NN | Measurement timestamp |

Example Metrics:

- Total input records.
- Mandatory field completeness.
- Missing job descriptions.
- Duplicate record rate.
- Invalid record count.
- Accepted record count.
- Data validity rate.
- Record reconciliation difference.

Validation Rules:

- Counts must be non-negative.
- Percentage metrics must be between 0 and 100.
- Undefined ratios shall not be replaced with zero.
- Measurement definitions must be documented.

---

## 13. Historical Data Schema

### 13.1 Table: curated.job_observations

Purpose:

Maintain historical observations of job postings.

Development Version: V2

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| observation_id | BIGINT | PK | Internal observation identifier |
| job_id | BIGINT | FK, NN | Associated curated job |
| raw_job_id | BIGINT | FK, NULL | Associated raw source record when retained |
| batch_id | BIGINT | FK, NN | Associated ingestion batch |
| observed_at | TIMESTAMPTZ | NN | Observation timestamp |
| observed_status | VARCHAR(30) | NN | Observed posting status |
| content_hash | VARCHAR(64) | NULL | Content fingerprint |
| change_type | VARCHAR(30) | NN | New, unchanged or updated |

Foreign Keys:

- job_id references curated.job_postings.job_id.
- raw_job_id references raw.raw_job_postings.raw_job_id
  with ON DELETE SET NULL.
- batch_id references metadata.ingestion_batches.batch_id.

Validation Rules:

- Observations must reference valid jobs and batches.
- Repeated observations are not separate vacancies.
- Missing postings shall not automatically be marked
  closed without sufficient evidence.
- Historical retention must comply with source permissions.
- A valid raw record shall be associated during
  initial observation creation.
- Raw record references may become NULL following
  authorized raw data deletion.
- Historical observations may remain available
  after raw record deletion only when permitted.
- Historical content hashes and other derived
  information shall comply with source-specific
  retention requirements.
- Historical observations containing restricted
  information shall be removed when required.
- Dependent observations shall be removed before
  deleting their associated curated job when required.
---

## 14. Monitoring Schema

### 14.1 Table: monitoring.pipeline_runs

Purpose:

Maintain automated pipeline execution information.

Development Version: V2

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| pipeline_run_id | BIGINT | PK | Internal pipeline run identifier |
| dag_id | VARCHAR(255) | NN | Airflow DAG identifier |
| external_run_id | VARCHAR(255) | NN | Airflow run identifier |
| batch_id | BIGINT | FK, NULL | Associated ingestion batch |
| run_type | VARCHAR(30) | NN | Scheduled or manual |
| started_at | TIMESTAMPTZ | NN | Execution start time |
| completed_at | TIMESTAMPTZ | NULL | Execution completion time |
| duration_seconds | NUMERIC(12,3) | NULL | Execution duration |
| run_status | VARCHAR(30) | NN | Execution status |
| records_processed | INTEGER | NULL | Number of processed records |
| retry_count | INTEGER | NN | Retry count |
| error_message | TEXT | NULL | Failure summary |
| created_at | TIMESTAMPTZ | NN | Record creation time |

Unique Constraint:

dag_id and external_run_id

Validation Rules:

- Execution duration must be non-negative.
- Retry count must be non-negative.
- Completion time must not precede start time.
- Error messages must not expose credentials.

---

## 15. Evaluation Schema

### 15.1 Table: evaluation.skill_extraction_evaluations

Purpose:

Maintain skill extraction evaluation results.

Development Version: V3

| Column | Data Type | Constraint | Description |
|---|---|---|---|
| evaluation_id | BIGINT | PK | Internal evaluation identifier |
| model_name | VARCHAR(150) | NN | Extraction model or method |
| model_version | VARCHAR(100) | NN | Model version |
| dataset_version | VARCHAR(100) | NN | Evaluation dataset version |
| dataset_split | VARCHAR(30) | NN | Development or held-out test |
| averaging_method | VARCHAR(30) | NN | Micro, macro or other |
| evaluated_jobs | INTEGER | NN | Number of evaluated jobs |
| true_positives | INTEGER | NN | Correct skill predictions |
| false_positives | INTEGER | NN | Incorrect skill predictions |
| false_negatives | INTEGER | NN | Missed skills |
| precision_score | NUMERIC(7,6) | NULL | Precision score |
| recall_score | NUMERIC(7,6) | NULL | Recall score |
| f1_score | NUMERIC(7,6) | NULL | F1-score |
| evaluated_at | TIMESTAMPTZ | NN | Evaluation timestamp |
| evaluation_notes | TEXT | NULL | Evaluation observations |

Validation Rules:

- Evaluation counts must be non-negative.
- Metric scores must be between 0 and 1.
- Undefined metrics shall follow documented rules.
- Held-out test data must remain separate from
  model development data.

The same evaluation structure may be introduced
earlier for the V1 keyword extraction baseline.

---

## 16. Controlled Vocabulary

### 16.1 Source Type

| Value | Description |
|---|---|
| dataset | Licensed static dataset |
| api | Authorized API |
| user_upload | Authorized user-provided dataset |
| reference | Occupational reference data |
| synthetic | Artificial test dataset |

### 16.2 Source Permission Status

| Value |
|---|
| candidate |
| under_review |
| approved |
| rejected |
| blocked |
| inactive |

### 16.3 Employment Type

| Value |
|---|
| full_time |
| part_time |
| contract |
| internship |
| freelance |
| temporary |
| unknown |

### 16.4 Workplace Type

| Value |
|---|
| remote |
| hybrid |
| onsite |
| unknown |

### 16.5 Experience Level

| Value |
|---|
| internship |
| entry_level |
| junior |
| mid_level |
| senior |
| lead |
| unknown |

Experience level classification shall be based on
documented title and experience mapping rules.

### 16.6 Remote Scope

| Value | Description |
|---|---|
| worldwide | Explicit worldwide hiring |
| country_restricted | Restricted to specified countries |
| region_restricted | Restricted to a geographic region |
| unspecified | Remote hiring geography not specified |
| not_applicable | Posting is not classified as remote |
| unknown | Insufficient workplace or scope information |

### 16.7 India Eligibility

| Value | Description |
|---|---|
| eligible | Explicit evidence supports India eligibility |
| not_eligible | Explicit evidence excludes India |
| unknown | Insufficient or conflicting information |
| not_applicable | Posting is outside remote eligibility scope |

### 16.8 Salary Period

| Value |
|---|
| hourly |
| daily |
| weekly |
| monthly |
| annual |
| unknown |

### 16.9 Job Status

| Value |
|---|
| active |
| closed |
| expired |
| unknown |

### 16.10 Skill Requirement Type

| Value |
|---|
| required |
| preferred |
| mentioned |
| unknown |

### 16.11 Extraction Method

| Value |
|---|
| keyword |
| regex |
| source_provided |
| nlp |
| llm |
| manual |

### 16.12 Validation Status

| Value |
|---|
| pending |
| valid |
| invalid |
| quarantined |

### 16.13 Processing Status

| Value |
|---|
| pending |
| processed |
| duplicate |
| rejected |
| excluded |
| failed |

### 16.14 Execution Status

| Value |
|---|
| pending |
| running |
| success |
| failed |
| partial |
| cancelled |

### 16.15 Issue Severity

| Value |
|---|
| critical |
| high |
| medium |
| low |
| warning |

### 16.16 Resolution Status

| Value |
|---|
| open |
| resolved |
| accepted |
| deferred |

### 16.17 Metric Status

| Value |
|---|
| pass |
| fail |
| warning |
| not_applicable |
| not_tested |

---

## 17. Mandatory Field Classification

### 17.1 Source-Level Mandatory Fields

The following fields are required for the initial
job posting analytics dataset:

- Job title.
- Job description.

Source-specific mappings may use different original
column names.

### 17.2 System-Generated Mandatory Fields

- Internal job identifier.
- Source identifier through ingestion metadata.
- Ingestion batch identifier.
- Collection timestamp.
- Ingestion timestamp.
- Record fingerprint.
- Transformation version.

### 17.3 Optional Fields

- Company name.
- Industry.
- Location.
- Salary information.
- Experience requirements.
- Education requirements.
- Posting date.
- Job posting URL.
- Company size.

Missing optional fields shall not automatically
cause a job record to be rejected.

---

## 18. Missing Value Handling

| Field Type | Missing Value Strategy |
|---|---|
| Mandatory text | Reject or quarantine |
| Optional text | NULL |
| Salary | NULL |
| Experience | NULL |
| Posting date | NULL |
| Company identifier | NULL |
| Location identifier | NULL |
| Employment category | unknown |
| Workplace category | unknown |
| Experience category | unknown |
| India eligibility | unknown |
| Boolean permission | NULL when unverified |

Zero salary shall not represent missing salary.

Zero experience shall represent an explicitly
identified zero-year experience requirement.

Unknown geographic eligibility shall not be
classified as eligible or not eligible.

---

## 19. Data Validation Rules

| Rule ID | Field or Entity | Validation Rule | Severity |
|---|---|---|---|
| DQ-001 | job_title | Must not be empty | Critical |
| DQ-002 | job_description | Must not be empty | Critical |
| DQ-003 | source_id | Must reference an approved source | Critical |
| DQ-004 | batch_id | Must reference a valid batch | Critical |
| DQ-005 | salary_min | Must be non-negative | High |
| DQ-006 | salary_max | Must be non-negative | High |
| DQ-007 | salary range | Minimum must not exceed maximum | High |
| DQ-008 | experience_min_years | Must be non-negative | High |
| DQ-009 | experience_max_years | Must be non-negative | High |
| DQ-010 | experience range | Minimum must not exceed maximum | High |
| DQ-011 | salary_currency | Must use supported currency code | High |
| DQ-012 | country_code | Must use supported country code | Medium |
| DQ-013 | employment_type | Must use controlled vocabulary | High |
| DQ-014 | workplace_type | Must use controlled vocabulary | High |
| DQ-015 | india_eligibility | Must use controlled vocabulary | High |
| DQ-016 | eligibility_evidence | Required for positive eligibility | Critical |
| DQ-017 | job_skills | Duplicate relationships prohibited | Critical |
| DQ-018 | foreign keys | Referenced records must exist | Critical |
| DQ-019 | confidence_score | Must be between 0 and 1 | High |
| DQ-020 | record counts | Must be non-negative | High |
| DQ-021 | timestamps | Completion must follow start | High |
| DQ-022 | duplicate jobs | Exact duplicates must be handled | Critical |
| DQ-023 | source permissions | Restricted sources prohibited | Critical |
| DQ-024 | synthetic records | Excluded from real market statistics | Critical |
| DQ-025 | data reconciliation | No unexplained record loss | Critical |

Invalid optional fields may be corrected, set to
NULL or quarantined according to documented rules.

---

## 20. Deduplication Strategy

### Level 1: Source Identifier Matching

Identify repeated source job identifiers within
the same data source.

### Level 2: URL Matching

Compare canonical job posting URLs.

### Level 3: Exact Content Matching

Generate SHA-256 fingerprints using normalized
record content.

### Level 4: Composite Matching

Compare combinations of:

- Normalized job title.
- Company.
- Location.
- Job description.
- Posting date.

### Level 5: Similarity Matching

Future versions may evaluate text similarity
to identify suspected cross-source duplicates.

Uncertain matches shall be flagged for review
rather than automatically merged.

All raw source records shall remain traceable
where source retention permissions allow.

---

## 21. Database Relationships

| Parent Table | Child Table | Relationship |
|---|---|---|
| data_sources | ingestion_batches | One-to-Many |
| ingestion_batches | raw_job_postings | One-to-Many |
| companies | job_postings | One-to-Many |
| job_roles | job_postings | One-to-Many |
| locations | job_postings | One-to-Many |
| job_postings | job_source_records | One-to-Many |
| raw_job_postings | job_source_records | One-to-Zero-or-One |
| job_postings | job_skills | One-to-Many |
| skills | job_skills | One-to-Many |
| skills | skill_aliases | One-to-Many |
| ingestion_batches | data_quality_issues | One-to-Many |
| ingestion_batches | data_quality_metrics | One-to-Many |
| job_postings | job_observations | One-to-Many |
| ingestion_batches | pipeline_runs | Optional association |

The job_skills table implements the many-to-many
relationship between job postings and skills.

---

## 22. Proposed Database Indexes

| Table | Indexed Column or Columns | Purpose |
|---|---|---|
| ingestion_batches | source_id | Source-based filtering |
| ingestion_batches | started_at | Ingestion history |
| raw_job_postings | batch_id | Batch processing |
| raw_job_postings | record_hash | Duplicate detection |
| raw_job_postings | source_job_id | Source record lookup |
| job_postings | role_id | Role-based analysis |
| job_postings | company_id | Company analysis |
| job_postings | location_id | Geographic analysis |
| job_postings | posting_date | Historical analysis |
| job_postings | workplace_type | Workplace filtering |
| job_postings | india_eligibility | Eligibility filtering |
| job_postings | job_fingerprint | Duplicate detection |
| job_source_records | job_id | Source lineage |
| job_skills | skill_id | Skill demand analysis |
| job_skills | job_id, skill_id | Unique job-skill mapping |
| job_observations | job_id, observed_at | Historical observations |
| data_quality_issues | batch_id | Quality investigation |
| pipeline_runs | started_at | Pipeline monitoring |

Final index selection shall depend on actual
query execution plans and performance measurements.

Indexes already created by primary key and unique
constraints shall not be unnecessarily duplicated.

---

## 23. Proposed Analytical Views

| View Name | Purpose |
|---|---|
| vw_job_market_overview | Overall job market metrics |
| vw_role_demand | Job demand by role |
| vw_skill_demand | Technical skill frequencies |
| vw_role_skill_demand | Role-specific skill demand |
| vw_skill_combinations | Common skill combinations |
| vw_location_demand | Geographic job demand |
| vw_remote_jobs | Remote job information |
| vw_india_eligible_jobs | India-compatible remote jobs |
| vw_remote_skill_demand | Remote skill requirements |
| vw_experience_analysis | Experience requirements |
| vw_salary_analysis | Available salary information |
| vw_monthly_job_trends | Time-based job demand |
| vw_data_quality_summary | Data quality metrics |
| vw_pipeline_summary | Pipeline execution metrics |

Analytical views shall use validated curated data.

Synthetic records shall be excluded from genuine
job market reporting.

---

## 24. Analytical KPI Definitions

### KPI-01: Total Jobs

COUNT(DISTINCT job_id)

### KPI-02: Total Companies

COUNT(DISTINCT company_id)

Unknown companies shall be reported separately.

### KPI-03: Total Job Roles

COUNT(DISTINCT role_id)

Other and Unknown categories shall be disclosed.

### KPI-04: Total Remote Jobs

COUNT(DISTINCT job_id)

Filter:

workplace_type = remote

### KPI-05: Remote Job Percentage

Remote Job Percentage =
(Total Remote Jobs / Total Distinct Jobs) * 100

Unknown workplace classifications remain in
the denominator and are reported separately.

### KPI-06: India-Eligible Remote Jobs

COUNT(DISTINCT job_id)

Filters:

workplace_type = remote

india_eligibility = eligible

### KPI-07: India Eligibility Percentage

India Eligibility Percentage =
(India-Eligible Remote Jobs / Total Remote Jobs) * 100

Unknown eligibility shall be reported separately.

### KPI-08: Technical Skill Demand

Skill Demand Percentage =
(Distinct Jobs Mentioning Skill
 / Total Distinct Jobs in Selected Population) * 100

### KPI-09: Salary Coverage

Salary Coverage Percentage =
(Distinct Jobs with Available Salary Information
 / Total Distinct Jobs) * 100

### KPI-10: Experience Coverage

Experience Coverage Percentage =
(Distinct Jobs with Available Experience Information
 / Total Distinct Jobs) * 100

### KPI-11: Mandatory Field Completeness

Mandatory Field Completeness =
(Populated Mandatory Values
 / Total Expected Mandatory Values) * 100

### KPI-12: Duplicate Rate

Duplicate Rate =
(Redundant Duplicate Records
 / Total Evaluated Records) * 100

### KPI-13: Pipeline Success Rate

Pipeline Success Rate =
(Successful Scheduled Runs
 / Total Evaluated Scheduled Runs) * 100

For all percentage metrics, a zero denominator
shall produce NULL or Not Applicable.

---

## 25. Power BI Data Model

The PostgreSQL operational database will use
normalized relational tables.

The Power BI analytical model will use a
star-schema-oriented structure.

### Proposed Fact Tables

- FactJobs.
- FactJobSkills.
- FactJobObservations in Version 2.

### Proposed Dimension Tables

- DimCompany.
- DimJobRole.
- DimLocation.
- DimSkill.
- DimDate.
- DimEmploymentType.
- DimWorkplaceType.
- DimRemoteEligibility.

FactJobs grain:

One row per distinct curated job posting.

FactJobSkills grain:

One row per distinct job and skill relationship.

FactJobObservations grain:

One row per recorded job observation.

Relationships and DAX measures shall be designed
to avoid double counting when filtering jobs
through multiple skills.

---

## 26. Salary Data Governance

Salary analysis shall preserve:

- Original salary information.
- Salary currency.
- Salary payment period.
- Minimum and maximum values.
- Estimated salary indicators.

Salary comparisons shall not combine incompatible
currencies or payment periods.

Currency conversion, if implemented, shall record:

- Original currency.
- Target currency.
- Exchange rate.
- Exchange rate date.
- Exchange rate source.
- Conversion method.

Annualized salary estimates shall disclose
their conversion assumptions.

---

## 27. Remote Eligibility Governance

The following fields represent different concepts:

workplace_type:

Whether the job is remote, hybrid or onsite.

remote_scope:

Geographic restrictions associated with remote hiring.

india_eligibility:

Whether available evidence supports employment
of India-based candidates.

eligibility_evidence:

Supporting source information.

Example classifications:

| Workplace | Remote Scope | India Eligibility |
|---|---|---|
| remote | worldwide | eligible |
| remote | country_restricted to India | eligible |
| remote | country_restricted to US | not_eligible |
| remote | unspecified | unknown |
| remote | region_restricted | Depends on evidence |
| onsite | not_applicable | not_applicable |
| unknown | unknown | unknown |

Worldwide eligibility requires explicit evidence
and absence of conflicting hiring restrictions.

---

## 28. Data Privacy and Security

- Do not store credentials in analytical tables.
- Avoid collecting personal contact information.
- Avoid collecting candidate resumes.
- Exclude restricted data from public repositories.
- Protect raw data and database backups.
- Review job description content before redistribution.
- Review Power BI embedded data before publishing.
- Maintain source-specific retention rules.
- Use dedicated database users.
- Apply least-privilege database access.
- Use parameterized SQL queries.

### Retention-Aware Data Lifecycle

The database shall support source-specific data
retention and authorized deletion operations.

#### Retention Principles

- Raw data shall be retained only for the
  permitted retention period.
- Curated data shall not automatically be retained
  after raw data deletion.
- Source-specific permissions shall determine
  whether derived data may be retained.
- Historical observations, extracted skills,
  fingerprints and analytical outputs shall
  comply with applicable retention conditions.
- Unknown retention permissions shall be resolved
  before source approval.

#### Referential Integrity

- Raw record references may become NULL following
  authorized retention operations.
- Nullable raw-record foreign keys shall use
  ON DELETE SET NULL where specified.
- Initial record creation shall validate source
  and ingestion batch relationships.
- Permitted source-level and batch-level lineage
  shall be preserved where possible.
- Referential integrity shall be maintained
  throughout retention operations.

#### Authorized Retention Workflow

1. Identify applicable source retention conditions.
2. Identify records subject to retention expiry.
3. Identify associated curated records and derived data.
4. Determine which information may legally be retained.
5. Remove restricted raw and derived information.
6. Preserve only permitted lineage and audit information.
7. Recalculate affected analytical results.
8. Validate database referential integrity.
9. Record the authorized retention operation.

#### Retention Audit

Retention operations shall record permitted
operational information, including:

- Operation identifier.
- Source identifier where permitted.
- Execution timestamp.
- Number of affected records.
- Operation status.
- Reason for deletion.

Retention operations shall not preserve restricted
payload content through audit logs, backups,
fingerprints or other indirect storage.

#### Transaction Management

Related database deletion and lineage updates
shall be performed transactionally.

External artifacts, including files, reports,
dashboard extracts and backups, shall be handled
through a documented retention procedure.

#### Implementation Scope

- V1: Documented manual retention procedure.
- V2: Automated retention workflow where required.
- V3: Retention compliance across AI processing
  and application outputs.

---

## 29. Schema Version Management

| Version | Proposed Scope |
|---|---|
| 1.0 | Core analytics and reference tables |
| 2.0 | Historical observations and pipeline monitoring |
| 3.0 | NLP evaluation and AI-related extensions |

Database schema changes shall be version-controlled.

Each significant change shall document:

- Schema version.
- Affected table.
- Affected column.
- Previous definition.
- Updated definition.
- Reason for change.
- Migration requirements.
- Backward compatibility impact.

---

## 30. Assumptions and Limitations

- Final source datasets have not yet been selected.
- Source column names may differ from canonical names.
- Some datasets may not contain salary information.
- Some datasets may not contain posting dates.
- Remote eligibility evidence may be incomplete.
- Company and location normalization may require refinement.
- Multi-location jobs may require an additional bridge table.
- Final indexes depend on actual query performance.
- Data types may be refined after dataset inspection.
- Historical retention depends on source permissions.

The proposed schema is a canonical target structure
and does not represent an inspected source dataset.

---

## 31. Conclusion

The Data Dictionary defines the proposed structured
data model for the AI Job Market Intelligence platform.

It supports data ingestion, validation, transformation,
relational storage, SQL analysis, Power BI reporting,
historical data collection and future AI capabilities.

The final database schema will be refined after
actual dataset selection, profiling and validation.

---

Author: Raavi Navyasri

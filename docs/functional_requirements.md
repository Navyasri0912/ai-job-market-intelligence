# Functional Requirements Document (FRD)

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Domain | Recruitment and Job Market Analytics |
| Document Type | Functional Requirements Document |
| Document Status | Draft |
| Development Status | In Development |
| Repository Visibility | Public |

---

## 2. Purpose

This document defines the functional requirements of
the AI Job Market Intelligence platform.

It describes the expected system behavior, data processing
capabilities, analytical functionality, automation workflows,
artificial intelligence features and user-facing components.

The requirements will guide system design, implementation,
integration, testing and validation.

---

## 3. Reference Documents

- Business Requirements Document
- Project Scope Document
- Non-Functional Requirements Document
- Success Criteria Document
- System Architecture Document
- Data Dictionary
- Development Roadmap

---

## 4. System Overview

The AI Job Market Intelligence platform will collect,
process, store, analyze and visualize job market information
from permitted data sources.

The platform will support:

- Job market data ingestion.
- Centralized database storage.
- Data quality and validation.
- Data cleaning and transformation.
- Technical skill extraction.
- SQL-based business analysis.
- Python-based exploratory data analysis.
- Power BI dashboards.
- Remote job eligibility analysis.
- Automated data pipelines.
- Skill gap analysis.
- AI-powered career recommendations.
- Interactive web application.

---

## 5. System Actors

| Actor | Responsibility |
|---|---|
| Job Seeker | Explore job opportunities and skill requirements |
| Career Professional | Analyze market demand and skill gaps |
| Data Analyst | Analyze datasets and generate insights |
| Developer | Develop and maintain system components |
| Data Engineer | Manage ingestion and automated pipelines |
| Pipeline Scheduler | Execute scheduled data workflows |
| Administrator | Manage system configurations and monitoring |

The initial implementation will use a local development
environment without separate production user accounts.

---

## 6. Requirement Classification

### Priority Levels

| Priority | Description |
|---|---|
| Critical | Essential for core system functionality |
| High | Required for the corresponding development version |
| Medium | Important but dependent on available resources |
| Low | Optional enhancement |

### Development Versions

| Version | Description |
|---|---|
| V1 | Core Data Analytics and Business Intelligence |
| V2 | Data Engineering and Pipeline Automation |
| V3 | Artificial Intelligence and Web Application |

---

## 7. Functional Requirements

### 7.1 Data Collection and Ingestion

#### FR-01: CSV and Excel Data Import

**Priority:** Critical

**Version:** V1

**Description:**

The system shall import job market datasets from CSV
and Excel files.

**Inputs:**

- CSV files.
- Excel files.
- Source metadata.

**Processing:**

- Verify supported file formats.
- Read source records.
- Validate required columns.
- Record source information.
- Handle invalid or unreadable files.

**Outputs:**

- Imported job records.
- Import summary.
- Validation errors.

**Acceptance Criteria:**

- Valid CSV and Excel files are successfully imported.
- Unsupported file formats are rejected.
- Missing mandatory columns are reported.
- Import failures are recorded.

---

#### FR-02: Data Source Management

**Priority:** High

**Version:** V1

**Description:**

The system shall maintain information about each
job market data source.

**Required Information:**

- Source identifier.
- Source name.
- Source type.
- Source URL, where applicable.
- Data usage permissions.
- Collection date.
- Source status.

**Acceptance Criteria:**

- Each imported record is associated with a data source.
- Data source information is traceable.
- Source permissions are documented.
- Restricted sources are excluded from ingestion.

---

#### FR-03: Automated Data Collection

**Priority:** High

**Version:** V2

**Description:**

The system shall collect job market information
automatically from permitted APIs and authorized sources.

**Processing:**

- Connect to approved data sources.
- Handle authentication where required.
- Retrieve available job records.
- Respect source rate limits.
- Record collection timestamps.
- Handle collection failures.

**Acceptance Criteria:**

- Data is retrieved from at least one permitted
  automated source, subject to availability.
- Collection failures are logged.
- API credentials are not exposed.
- Source restrictions are respected.

---

### 7.2 Database Management

#### FR-04: PostgreSQL Data Storage

**Priority:** Critical

**Version:** V1

**Description:**

The system shall store structured job market data
in a PostgreSQL database.

**Expected Database Entities:**

- Data sources.
- Raw job records.
- Curated job postings.
- Companies.
- Job roles.
- Locations.
- Technical skills.
- Job-to-skill relationships.

**Acceptance Criteria:**

- PostgreSQL database connection is established.
- Required database tables are created.
- Valid records are successfully inserted.
- Database constraints are enforced.

---

#### FR-05: Raw and Curated Data Management

**Priority:** High

**Version:** V1

**Description:**

The system shall maintain separate raw and curated
representations of job market data.

**Raw Data:**

- Original source records.
- Collection metadata.
- Source identifiers.

**Curated Data:**

- Validated records.
- Standardized job titles.
- Normalized fields.
- Extracted technical skills.
- Cleaned analytical records.

**Acceptance Criteria:**

- Original source records are preserved where permitted.
- Curated records are traceable to source records.
- Cleaning operations do not overwrite raw data.

---

#### FR-06: Historical Data Management

**Priority:** Medium

**Version:** V2

**Description:**

The system shall maintain historical job market
information where source permissions allow retention.

**Acceptance Criteria:**

- Posting dates and collection dates are stored separately.
- Repeated collections are distinguishable.
- Historical records can be queried.
- Duplicate observations do not inflate job counts.

---

### 7.3 Data Quality and Validation

#### FR-07: Mandatory Field Validation

**Priority:** Critical

**Version:** V1

**Description:**

The system shall validate mandatory job posting fields.

**Proposed Mandatory Fields:**

- Internal job identifier.
- Job title.
- Job description.
- Data source identifier.
- Collection timestamp.

**Acceptance Criteria:**

- Missing mandatory fields are detected.
- Invalid records are flagged or quarantined.
- Validation results are documented.

The final mandatory fields will be confirmed in
the Data Dictionary.

---

#### FR-08: Data Type and Range Validation

**Priority:** High

**Version:** V1

**Description:**

The system shall validate data types and acceptable
ranges for structured job market fields.

**Validation Rules:**

- Valid date formats.
- Non-negative salary values.
- Non-negative experience values.
- Minimum salary not greater than maximum salary.
- Minimum experience not greater than maximum experience.
- Valid employment categories.
- Valid workplace categories.

**Acceptance Criteria:**

- Invalid data types are identified.
- Invalid ranges are reported.
- Unavailable values are distinguished from invalid values.

---

#### FR-09: Duplicate Detection

**Priority:** Critical

**Version:** V1

**Description:**

The system shall identify and manage duplicate
job postings.

**Proposed Detection Methods:**

- Source-specific job identifiers.
- Canonical job posting URLs.
- Normalized job titles.
- Company names.
- Location information.
- Job description similarity or fingerprints.

**Acceptance Criteria:**

- Exact duplicate records are detected.
- Suspected cross-source duplicates are flagged.
- Deduplication rules are documented.
- Duplicate records do not inflate analytical counts.

---

#### FR-10: Data Quality Reporting

**Priority:** High

**Version:** V1

**Description:**

The system shall generate data quality summaries.

**Required Metrics:**

- Total source records.
- Valid records.
- Invalid records.
- Duplicate records.
- Missing mandatory values.
- Missing optional values.
- Rejected records.
- Data completeness percentage.

**Acceptance Criteria:**

- Data quality metrics are calculated.
- Validation failures are traceable.
- Data quality reports are available for review.

---

### 7.4 Data Cleaning and Transformation

#### FR-11: Job Title Normalization

**Priority:** High

**Version:** V1

**Description:**

The system shall map job titles to standardized
job role categories.

**Target Categories:**

- Data Analyst.
- Data Scientist.
- Data Engineer.
- AI Engineer.
- Machine Learning Engineer.
- Power BI Developer.
- Business Intelligence Analyst.
- MLOps Engineer.
- Other or Unknown.

**Acceptance Criteria:**

- Supported job title variations are normalized.
- Original job titles are retained.
- Ambiguous job titles are classified appropriately.
- Mapping rules are documented.

---

#### FR-12: Location Normalization

**Priority:** High

**Version:** V1

**Description:**

The system shall standardize geographic information
associated with job postings.

**Required Information:**

- Original location.
- City, where available.
- State or region, where available.
- Country, where available.
- Geographic hiring restrictions.

**Acceptance Criteria:**

- Available locations are standardized.
- Original location information is retained.
- Missing geographic information is marked as unknown.

---

#### FR-13: Employment and Workplace Classification

**Priority:** High

**Version:** V1

**Description:**

The system shall classify job postings by employment
type and workplace arrangement.

**Employment Categories:**

- Full-time.
- Part-time.
- Contract.
- Internship.
- Freelance.
- Temporary.
- Unknown.

**Workplace Categories:**

- Remote.
- Hybrid.
- On-site.
- Unknown.

**Acceptance Criteria:**

- Job postings are assigned supported categories.
- Ambiguous information is marked as unknown.
- Classification rules are documented.

---

#### FR-14: Experience Requirement Processing

**Priority:** High

**Version:** V1

**Description:**

The system shall extract and normalize experience
requirements from available job posting information.

**Expected Fields:**

- Minimum experience.
- Maximum experience.
- Experience level.
- Original experience requirement.

**Acceptance Criteria:**

- Explicit experience ranges are extracted.
- Experience requirements are represented consistently.
- Missing experience information remains unknown.

---

#### FR-15: Salary Information Processing

**Priority:** Medium

**Version:** V1

**Description:**

The system shall process available salary information.

**Expected Fields:**

- Minimum salary.
- Maximum salary.
- Salary currency.
- Salary period.
- Original salary information.

**Acceptance Criteria:**

- Available salary ranges are extracted.
- Salary currency and period are retained.
- Missing salaries are not replaced with fabricated values.
- Incompatible currencies or salary periods are not
  combined without documented normalization.

---

### 7.5 Technical Skill Extraction

#### FR-16: Dictionary-Based Skill Extraction

**Priority:** Critical

**Version:** V1

**Description:**

The system shall identify technical skills from job
descriptions using a predefined skill dictionary
and keyword-matching techniques.

**Example Skills:**

- SQL.
- Python.
- Power BI.
- Excel.
- Tableau.
- PostgreSQL.
- Machine Learning.
- Deep Learning.
- Apache Airflow.
- Docker.
- Git.
- AWS.
- Azure.
- Generative AI.

**Acceptance Criteria:**

- Supported skills are extracted from job descriptions.
- Skill aliases are mapped to canonical names.
- Duplicate skill mentions within a posting are removed.
- Matching rules reduce substring-based false positives.

---

#### FR-17: Job-to-Skill Relationship Management

**Priority:** High

**Version:** V1

**Description:**

The system shall maintain relationships between
job postings and extracted technical skills.

**Acceptance Criteria:**

- One job can be associated with multiple skills.
- One skill can be associated with multiple jobs.
- Duplicate job-to-skill relationships are prevented.
- Skill demand can be queried using SQL.

---

#### FR-18: NLP-Based Skill Extraction

**Priority:** High

**Version:** V3

**Description:**

The system shall implement NLP-based skill extraction
to improve upon the baseline keyword-matching approach.

**Expected Capabilities:**

- Text preprocessing.
- Skill entity identification.
- Context-aware extraction.
- Skill normalization.
- Extraction evaluation.

**Acceptance Criteria:**

- NLP-based extraction is implemented.
- Performance is evaluated on labeled test data.
- Results are compared with the V1 baseline.
- Precision, recall and F1-score are documented.

---

### 7.6 SQL-Based Business Analysis

#### FR-19: Job Market Demand Analysis

**Priority:** Critical

**Version:** V1

**Description:**

The system shall provide SQL queries to analyze
job market demand.

**Required Analysis:**

- Job counts by role.
- Job counts by company.
- Job counts by industry, where available.
- Job counts by location.
- Job counts by employment type.
- Job counts by workplace type.

**Acceptance Criteria:**

- SQL queries execute successfully.
- Results are consistent with curated data.
- Duplicate records do not inflate job counts.

---

#### FR-20: Technical Skill Demand Analysis

**Priority:** Critical

**Version:** V1

**Description:**

The system shall analyze technical skill demand
using SQL.

**Required Analysis:**

- Most requested technical skills.
- Role-wise skill requirements.
- Skill demand by location.
- Skill demand by experience level.
- Commonly requested skill combinations.
- SQL, Python and Power BI demand.

**Acceptance Criteria:**

- Skill frequencies are calculated using distinct jobs.
- Role-specific skill demand is available.
- Skill rankings are generated.
- Analytical queries are documented.

---

#### FR-21: Salary and Experience Analysis

**Priority:** Medium

**Version:** V1

**Description:**

The system shall analyze available salary and
experience requirements.

**Required Analysis:**

- Salary ranges by job role.
- Salary distributions.
- Experience requirements by role.
- Entry-level job opportunities.
- Salary coverage and missing values.

**Acceptance Criteria:**

- Available salary and experience records are analyzed.
- Missing values are reported.
- Salary comparisons use compatible units.
- Results include data coverage limitations.

---

#### FR-22: Historical Trend Analysis

**Priority:** Medium

**Version:** V2

**Description:**

The system shall analyze changes in job demand
and technical skill requirements over time.

**Required Analysis:**

- Monthly job demand.
- Role-wise demand trends.
- Technical skill demand trends.
- Remote job trends.
- Emerging skill patterns.

**Acceptance Criteria:**

- Historical records can be grouped by time period.
- Trend calculations use consistent definitions.
- Incomplete historical coverage is disclosed.

---

### 7.7 Python-Based Data Analysis

#### FR-23: Exploratory Data Analysis

**Priority:** Critical

**Version:** V1

**Description:**

The system shall support exploratory data analysis
using Python.

**Required Analysis:**

- Dataset overview.
- Data types.
- Missing values.
- Duplicate records.
- Categorical distributions.
- Numerical distributions.
- Job role analysis.
- Technical skill analysis.
- Salary and experience analysis.
- Remote job analysis.

**Tools:**

- Pandas.
- NumPy.
- Matplotlib.
- Seaborn.
- Jupyter Notebook.

**Acceptance Criteria:**

- EDA notebooks execute successfully.
- Analytical visualizations are generated.
- Findings are documented.
- Analysis is reproducible.

---

### 7.8 Remote Job Intelligence

#### FR-24: Remote Job Identification

**Priority:** Critical

**Version:** V1

**Description:**

The system shall identify job postings advertised
as remote.

**Acceptance Criteria:**

- Explicitly remote jobs are identified.
- Hybrid and on-site jobs remain separate.
- Ambiguous workplace information is marked as unknown.

---

#### FR-25: Geographic Eligibility Classification

**Priority:** Critical

**Version:** V1

**Description:**

The system shall classify geographic eligibility
for remote employment opportunities.

**Proposed Categories:**

- Worldwide remote.
- India eligible.
- Region restricted.
- Country restricted.
- India not eligible.
- Unknown.

**Acceptance Criteria:**

- Explicit hiring restrictions are recorded.
- India eligibility is supported by available evidence.
- Conflicting or unclear restrictions are marked as unknown.
- Remote status alone does not establish India eligibility.

---

#### FR-26: Remote Job Analysis

**Priority:** High

**Version:** V1

**Description:**

The system shall provide analytical insights into
remote employment opportunities.

**Required Analysis:**

- Total remote jobs.
- Remote jobs by role.
- Remote jobs by company.
- Remote skill demand.
- India-compatible remote opportunities.
- Country-restricted opportunities.
- Jobs with unknown eligibility.

**Acceptance Criteria:**

- Remote job metrics are calculated.
- India-compatible opportunities can be filtered.
- Unknown eligibility is reported separately.

---

### 7.9 Power BI Dashboards

#### FR-27: Job Market Overview Dashboard

**Priority:** Critical

**Version:** V1

**Description:**

The system shall provide a Power BI dashboard
summarizing the job market dataset.

**Required KPIs:**

- Total distinct job postings.
- Total companies.
- Total job roles.
- Total locations.
- Total remote jobs.
- Remote job percentage.

**Acceptance Criteria:**

- KPI values match SQL validation queries.
- Dashboard filters function correctly.
- Dataset coverage and refresh dates are displayed.

---

#### FR-28: Technical Skills Dashboard

**Priority:** Critical

**Version:** V1

**Description:**

The system shall provide an interactive dashboard
for technical skill demand analysis.

**Required Visualizations:**

- Top technical skills.
- Role-wise skill demand.
- Skill demand by experience level.
- Skill demand by location.
- Common skill combinations.
- SQL, Python and Power BI demand.

**Acceptance Criteria:**

- Skill rankings match curated database results.
- Role and location filters work correctly.
- Skill demand calculations avoid duplicate counting.

---

#### FR-29: Remote Job Intelligence Dashboard

**Priority:** Critical

**Version:** V1

**Description:**

The system shall provide a dashboard for remote
employment analysis.

**Required Visualizations:**

- Remote versus hybrid versus on-site jobs.
- Remote opportunities by role.
- Remote opportunities by location.
- India-compatible remote jobs.
- Geographic eligibility categories.
- Remote technical skill requirements.

**Acceptance Criteria:**

- Remote job counts match SQL results.
- Geographic eligibility filters work correctly.
- Unknown eligibility is clearly displayed.

---

#### FR-30: Salary and Experience Analysis Dashboard

**Priority:** Medium

**Version:** V1

**Description:**

The system shall support the visualization and
analysis of salary and experience information
when sufficient reliable data is available.

Salary analysis shall be conditional on the
availability, completeness and validity of
salary-related fields in the approved datasets.

Experience analysis shall be supported independently
of salary data availability.

**Functional Requirements:**

- Display salary distributions when valid salary
  information is available.
- Analyze salary ranges by job role.
- Analyze salary ranges by geographic location.
- Analyze salary ranges by experience level.
- Display experience requirements by job role.
- Display minimum and maximum experience
  requirements where available.
- Analyze demand across experience categories.
- Display salary and experience data coverage.
- Support applicable dashboard filters.
- Clearly communicate data limitations.

**Salary Data Handling Rules:**

- Missing salary values shall remain NULL.
- Missing salaries shall not be replaced with zero.
- Salary values shall not be fabricated.
- Salary currencies shall be identified.
- Salary payment periods shall be identified.
- Different currencies shall not be combined
  without an approved conversion methodology.
- Different salary payment periods shall not be
  combined without appropriate normalization.
- Invalid salary ranges shall be excluded from
  salary calculations.
- Estimated salary values shall be clearly
  distinguished from employer-provided values.
- Synthetic salary records shall not be included
  in actual job market statistics.

**Data Coverage Requirements:**

Salary data coverage shall be calculated as:

Salary Coverage (%) =
(Number of distinct jobs with valid salary data /
Total number of distinct jobs in the applicable
analytical population) x 100

Experience data coverage shall be calculated as:

Experience Coverage (%) =
(Number of distinct jobs with valid experience data /
Total number of distinct jobs in the applicable
analytical population) x 100

When the denominator is zero, the corresponding
coverage metric shall be reported as unavailable.

Minimum acceptable analytical coverage shall be
determined and documented during dataset profiling.

**Acceptance Criteria:**

- Salary and experience data coverage is calculated
  and displayed.
- Salary analysis is available when sufficient
  reliable salary data exists.
- Experience analysis is available when sufficient
  reliable experience data exists.
- Salary calculations use compatible currencies
  and payment periods.
- Missing salary values are not treated as zero.
- Dashboard metrics are consistent with validated
  SQL analytical results.
- Applicable dashboard filters operate correctly.
- Data limitations are clearly communicated.
- Synthetic records are excluded from actual
  job market statistics.

**Conditional Acceptance:**

If salary data is insufficient:

- Salary visualizations may be deferred.
- Salary data coverage shall still be reported.
- The reason for deferral shall be documented.
- Experience analysis shall continue independently
  when sufficient experience data is available.
- Missing salary information alone shall not
  prevent V1 acceptance.

The three mandatory V1 Power BI dashboard pages
shall remain:

1. Job Market Overview.
2. Technical Skills Analysis.
3. Remote Job Intelligence.

Salary and Experience Analysis may be implemented
as an additional dashboard page or integrated
into the core dashboard pages, depending on
data availability and usability requirements.

**Verification Methods:**

- Dataset profiling.
- SQL query validation.
- Salary range validation.
- Currency and payment period validation.
- Dashboard functional testing.
- KPI reconciliation.
- Missing data testing.
- User acceptance testing.

---

#### FR-31: Historical Job Market Dashboard

**Priority:** Medium

**Version:** V2

**Description:**

The system shall visualize historical job market
and technical skill demand trends.

**Acceptance Criteria:**

- Time-based filters work correctly.
- Historical data coverage is displayed.
- Trend metrics match SQL calculations.

---

### 7.10 Data Pipeline Automation

#### FR-32: Apache Airflow Workflow

**Priority:** Critical

**Version:** V2

**Description:**

The system shall orchestrate automated data
processing workflows using Apache Airflow.

**Proposed Workflow:**

1. Collect source data.
2. Validate incoming records.
3. Load raw data.
4. Clean and transform records.
5. Extract technical skills.
6. Load curated data.
7. Execute data quality checks.
8. Generate execution summary.

**Acceptance Criteria:**

- Airflow DAG is successfully registered.
- Tasks execute in the required dependency order.
- Successful and failed task states are visible.

---

#### FR-33: Pipeline Scheduling

**Priority:** High

**Version:** V2

**Description:**

The system shall support scheduled data collection
and processing workflows.

**Acceptance Criteria:**

- Pipeline scheduling is configurable.
- Manual execution is supported.
- Collection schedules respect source restrictions.
- Repeated execution does not create unintended duplicates.

---

#### FR-34: Pipeline Error Handling

**Priority:** High

**Version:** V2

**Description:**

The system shall handle pipeline failures and
maintain execution logs.

**Acceptance Criteria:**

- Task failures are recorded.
- Retry behavior is configurable.
- Invalid records are handled appropriately.
- Sensitive credentials are excluded from logs.

---

#### FR-35: Docker-Based Execution

**Priority:** High

**Version:** V2

**Description:**

The system shall support reproducible execution
of selected components using Docker.

**Proposed Components:**

- PostgreSQL.
- Apache Airflow.
- Data processing services.
- Streamlit application in V3.

**Acceptance Criteria:**

- Required containers start successfully.
- Services communicate through configured networks.
- Configuration is documented.
- Credentials are supplied securely.

---

### 7.11 Skill Gap Analysis

#### FR-36: User Skill Input

**Priority:** High

**Version:** V3

**Description:**

The system shall accept user-provided technical
skills and a target job role.

**Acceptance Criteria:**

- Users can select a target role.
- Users can provide technical skills.
- Skill names are normalized.
- Unnecessary personal information is not required.

---

#### FR-37: Skill Gap Identification

**Priority:** High

**Version:** V3

**Description:**

The system shall compare user-provided skills
with observed job market requirements.

**Expected Outputs:**

- Matching skills.
- Missing skills.
- Skill demand percentages.
- Role-specific skill gaps.
- Prioritized learning areas.

**Acceptance Criteria:**

- User skills are compared with canonical skill names.
- Skill gaps are derived from observed job requirements.
- Recommendations disclose relevant data limitations.

---

### 7.12 AI-Powered Recommendations

#### FR-38: Career Recommendation Generation

**Priority:** High

**Version:** V3

**Description:**

The system shall generate career development
recommendations based on analyzed job market data
and identified skill gaps.

**Expected Outputs:**

- Recommended technical skills.
- Suggested learning priorities.
- Role-specific learning recommendations.
- Explanations of identified skill gaps.

**Acceptance Criteria:**

- Recommendations are grounded in available analytical data.
- Recommendations are relevant to the selected role.
- Unsupported claims are avoided.
- Employment outcomes are not guaranteed.

---

#### FR-39: Generative AI Integration

**Priority:** Medium

**Version:** V3

**Description:**

The system shall integrate a suitable language model
to generate natural-language career insights.

**Acceptance Criteria:**

- Model access is configured securely.
- Relevant analytical results are supplied as context.
- Generated responses are evaluated for relevance.
- Restricted data is not transmitted without permission.
- Model failures are handled gracefully.

---

### 7.13 Streamlit Application

#### FR-40: Interactive Web Application

**Priority:** High

**Version:** V3

**Description:**

The system shall provide an interactive Streamlit
application for accessing job market intelligence.

**Proposed Pages:**

- Home.
- Job Market Overview.
- Technical Skills Analysis.
- Remote Job Intelligence.
- Skill Gap Analysis.
- AI Career Recommendations.

**Acceptance Criteria:**

- Application starts successfully.
- Users can navigate between pages.
- Analytical results are displayed correctly.
- Filters function as expected.

---

#### FR-41: Search and Filtering

**Priority:** High

**Version:** V3

**Description:**

The application shall allow users to filter available
job market information.

**Proposed Filters:**

- Job role.
- Company.
- Location.
- Employment type.
- Workplace type.
- Experience level.
- Technical skill.
- Remote eligibility.
- Posting date.

**Acceptance Criteria:**

- Filters return relevant records.
- Multiple filters can be combined.
- Empty result sets are handled appropriately.

---

### 7.14 Testing and Deployment

#### FR-42: Automated Testing

**Priority:** High

**Version:** V1, V2 and V3

**Description:**

The system shall support automated testing of
critical functionality throughout development.

**Testing Scope:**

- Data ingestion.
- Data validation.
- Data transformation.
- Skill extraction.
- Database operations.
- Pipeline execution.
- Recommendation functionality.
- Application behavior.

**Acceptance Criteria:**

- Tests exist for implemented critical functionality.
- Test failures are reported.
- Tests are reproducible.

---

#### FR-43: CI/CD Workflow

**Priority:** Medium

**Version:** V3

**Description:**

The system shall implement GitHub Actions workflows
for automated project validation.

**Acceptance Criteria:**

- Configured workflows execute successfully.
- Automated tests are executed.
- Workflow failures are visible.
- Secrets are securely managed.

---

#### FR-44: Application Deployment

**Priority:** Medium

**Version:** V3

**Description:**

The system shall support deployment of the
Streamlit application where feasible.

**Acceptance Criteria:**

- Deployment instructions are documented.
- Required configurations are identified.
- Application functionality is validated.
- Public deployment excludes restricted data.

---

### 7.15 Documentation and Reporting

#### FR-45: Business Insights Reporting

**Priority:** High

**Version:** V1, V2 and V3

**Description:**

The system shall provide documented analytical
findings and business recommendations.

**Expected Outputs:**

- Job market insights.
- Technical skill demand findings.
- Remote employment insights.
- Salary and experience findings.
- Data quality limitations.
- Career development recommendations.

**Acceptance Criteria:**

- Findings are supported by analytical results.
- Data limitations are documented.
- Proposed outcomes are distinguished from achieved results.

---

#### FR-46: Project Documentation

**Priority:** Critical

**Version:** V1, V2 and V3

**Description:**

The project shall maintain reproducible technical
and business documentation.

**Required Documentation:**

- Business requirements.
- Project scope.
- Functional requirements.
- Non-functional requirements.
- Success criteria.
- Data source documentation.
- Data dictionary.
- System architecture.
- Database design.
- Installation instructions.
- Execution instructions.
- Testing documentation.
- Project limitations.

**Acceptance Criteria:**

- Documentation reflects implemented functionality.
- Setup instructions are reproducible.
- Public documentation excludes confidential information.
- Planned features are clearly identified.

---

## 8. Functional Requirement Summary

| Module | Requirement IDs | Count |
|---|---|---:|
| Data Collection and Ingestion | FR-01 to FR-03 | 3 |
| Database Management | FR-04 to FR-06 | 3 |
| Data Quality and Validation | FR-07 to FR-10 | 4 |
| Data Cleaning and Transformation | FR-11 to FR-15 | 5 |
| Technical Skill Extraction | FR-16 to FR-18 | 3 |
| SQL Business Analysis | FR-19 to FR-22 | 4 |
| Python Data Analysis | FR-23 | 1 |
| Remote Job Intelligence | FR-24 to FR-26 | 3 |
| Power BI Dashboards | FR-27 to FR-31 | 5 |
| Data Pipeline Automation | FR-32 to FR-35 | 4 |
| Skill Gap Analysis | FR-36 to FR-37 | 2 |
| AI Recommendations | FR-38 to FR-39 | 2 |
| Streamlit Application | FR-40 to FR-41 | 2 |
| Testing and Deployment | FR-42 to FR-44 | 3 |
| Documentation and Reporting | FR-45 to FR-46 | 2 |
| Total | FR-01 to FR-46 | 46 |

---

## 9. Requirements Traceability Matrix

| Business Requirement | Functional Requirements |
|---|---|
| BR-01: Data Collection | FR-01, FR-02, FR-03 |
| BR-02: Centralized Data | FR-04, FR-05, FR-06 |
| BR-03: Data Quality | FR-07, FR-08, FR-09, FR-10 |
| BR-04: Skill Intelligence | FR-16, FR-17, FR-18, FR-20 |
| BR-05: Role Demand | FR-11, FR-19, FR-27 |
| BR-06: Location Demand | FR-12, FR-19, FR-27 |
| BR-07: Remote Opportunities | FR-24, FR-26, FR-29 |
| BR-08: India Eligibility | FR-25, FR-26, FR-29 |
| BR-09: Experience Analysis | FR-14, FR-21, FR-30 |
| BR-10: Salary Analysis | FR-15, FR-21, FR-30 |
| BR-11: Dashboards | FR-27, FR-28, FR-29, FR-30, FR-31 |
| BR-12: Skill Gaps | FR-36, FR-37 |
| BR-13: Career Recommendations | FR-38, FR-39 |
| BR-14: Automation | FR-03, FR-32, FR-33, FR-34, FR-35 |
| BR-15: Historical Data | FR-06, FR-22 |
| BR-16: Skill Demand Trends | FR-22, FR-31 |
| BR-17: Responsible Data Usage | FR-02, FR-03, FR-34, FR-39, FR-44 |
| BR-18: Reproducibility | FR-35, FR-42, FR-43, FR-45, FR-46 |

---

## 10. Functional Acceptance Process

Each implemented functional requirement shall be
validated against its acceptance criteria.

The validation process will include:

1. Review the functional requirement.
2. Identify required inputs.
3. Prepare test data.
4. Execute the implemented functionality.
5. Compare actual and expected results.
6. Record validation outcomes.
7. Resolve identified defects.
8. Update requirement status.

---

## 11. Requirement Status Definitions

| Status | Description |
|---|---|
| Planned | Requirement identified but not implemented |
| In Development | Implementation is in progress |
| Implemented | Functionality has been developed |
| In Testing | Functionality is being validated |
| Passed | Acceptance criteria have been satisfied |
| Failed | Acceptance criteria have not been satisfied |
| Deferred | Requirement postponed |
| Blocked | Requirement cannot proceed due to a dependency |

All requirements are initially classified as Planned.

---

## 12. Assumptions and Dependencies

- Permitted job market datasets will be available.
- PostgreSQL will be available for local development.
- Python libraries will support the required processing.
- Power BI Desktop will run on Windows.
- WSL2 Ubuntu will support Python and SQL development.
- Automated collection depends on approved source access.
- Historical analysis depends on sufficient historical data.
- NLP evaluation depends on labeled test samples.
- AI integration depends on suitable model access.
- Deployment depends on available infrastructure.

---

## 13. Change Management

Functional requirements may be refined during
project development.

Changes shall be documented with:

- Requirement identifier.
- Previous requirement.
- Updated requirement.
- Reason for change.
- Business impact.
- Technical impact.
- Affected development version.
- Updated acceptance criteria.

---

## 14. Conclusion

This document defines the functional capabilities
of the AI Job Market Intelligence platform.

The requirements support structured implementation
across Data Analytics, Business Intelligence,
Data Engineering and Artificial Intelligence.

Development will begin with core analytical
functionality and progressively introduce automation
and AI-powered capabilities.

All requirements will be validated against their
defined acceptance criteria.

---

Author: Raavi Navyasri

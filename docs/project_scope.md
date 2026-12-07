# Project Scope Document

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Domain | Recruitment and Job Market Analytics |
| Document Status | Draft |
| Development Status | In Development |
| Repository Visibility | Public |

## 2. Project Purpose

The purpose of this project is to develop an end-to-end
job market intelligence platform that transforms job
posting data into actionable career and business insights.

The platform will help users understand technical skill
demand, employment trends, experience requirements,
salary patterns, remote job eligibility and relevant
upskilling opportunities.

The project will be developed incrementally using
Data Analytics, Business Intelligence, Data Engineering,
Natural Language Processing and Artificial Intelligence.

## 3. Project Scope Overview

The project covers the following major areas:

1. Data Collection
2. Data Ingestion
3. Data Storage
4. Data Quality and Validation
5. Data Cleaning and Transformation
6. Exploratory Data Analysis
7. SQL-Based Business Analysis
8. Technical Skill Extraction
9. Business Intelligence and Visualization
10. Remote Job Intelligence
11. Data Pipeline Automation
12. Skill Gap Analysis
13. AI-Powered Recommendations
14. Web Application Development
15. Testing and Deployment
16. Documentation and Version Control

## 4. Target Job Roles

| ID | Job Role |
|---|---|
| JR-01 | Data Analyst |
| JR-02 | Data Scientist |
| JR-03 | Data Engineer |
| JR-04 | AI Engineer |
| JR-05 | Machine Learning Engineer |
| JR-06 | Power BI Developer |
| JR-07 | Business Intelligence Analyst |
| JR-08 | MLOps Engineer |

Related job titles will be mapped to standardized
job role categories where appropriate.

## 5. Geographic Scope

The project will analyze available job postings from:

- India
- United States
- United Kingdom
- Canada
- European countries
- Asia-Pacific countries
- Worldwide remote opportunities

Geographic coverage will depend on permitted data
availability.

Special attention will be given to international remote
opportunities that explicitly accept India-based candidates.

Remote employment eligibility will not be assumed solely
because a job is advertised as remote.

## 6. Employment Scope

The system will analyze the following employment types
where information is available:

- Full-time
- Part-time
- Contract
- Internship
- Freelance
- Temporary employment

Workplace categories:

- Remote
- Hybrid
- On-site
- Unknown

Experience categories:

- Internship
- Entry-level
- Junior
- Mid-level
- Senior
- Lead
- Unknown

## 7. In-Scope Activities

### 7.1 Data Collection

- Import publicly available and appropriately licensed datasets.
- Import user-provided CSV and Excel files.
- Integrate permitted job market APIs.
- Collect job posting metadata.
- Track data source and collection timestamps.
- Maintain historical records where permitted.
- Document source permissions and usage restrictions.

### 7.2 Data Ingestion

- Read structured job market datasets.
- Validate incoming file formats.
- Standardize incoming column names.
- Load source records into PostgreSQL.
- Maintain ingestion logs.
- Handle ingestion failures.

### 7.3 Data Storage

- Design relational database schemas.
- Store raw and curated job records.
- Maintain standardized job role information.
- Maintain technical skill information.
- Maintain job-to-skill relationships.
- Store data source information.
- Maintain historical collection records.
- Create database views for reporting.

### 7.4 Data Quality and Validation

- Identify missing mandatory fields.
- Detect duplicate job postings.
- Validate data types.
- Validate date formats.
- Validate salary ranges.
- Validate experience ranges.
- Identify inconsistent job titles.
- Identify invalid location values.
- Maintain data quality reports.
- Record rejected or invalid records.

### 7.5 Data Cleaning and Transformation

- Handle missing values.
- Remove duplicate records.
- Normalize job titles.
- Standardize company names where possible.
- Standardize location information.
- Normalize experience requirements.
- Normalize salary information where appropriate.
- Categorize employment types.
- Categorize workplace types.
- Clean job description text.

Missing or ambiguous information will be retained
as unknown rather than inferred without evidence.

### 7.6 Exploratory Data Analysis

- Analyze dataset distributions.
- Analyze missing values.
- Analyze job demand by role.
- Analyze job demand by location.
- Analyze experience requirements.
- Analyze employment types.
- Analyze workplace categories.
- Analyze technical skill frequencies.
- Analyze salary distributions where available.
- Identify patterns and trends.

### 7.7 SQL-Based Business Analysis

- Data filtering and aggregation.
- SQL joins.
- Subqueries.
- Common Table Expressions.
- Window functions.
- Ranking and segmentation.
- Role-wise skill analysis.
- Location-wise job analysis.
- Remote job analysis.
- Salary and experience analysis.
- Time-based trend analysis.
- Analytical database views.

### 7.8 Technical Skill Extraction

Version 1:

- Dictionary-based skill extraction.
- Keyword matching.
- Regular expression matching.
- Skill name normalization.

Version 3:

- Natural Language Processing.
- Context-aware skill extraction.
- Skill entity recognition.
- Skill extraction evaluation.
- Comparison with baseline methods.

### 7.9 Business Intelligence

Develop interactive Power BI dashboards covering:

- Job market overview.
- Technical skill demand.
- Role-wise skill requirements.
- Remote job intelligence.
- Geographic job distribution.
- Salary analysis.
- Experience analysis.
- Historical job market trends.

Dashboard features:

- KPI cards.
- Interactive filters.
- Slicers.
- Drill-down analysis.
- Role-based comparisons.
- Time-series visualizations.
- Data coverage indicators.

### 7.10 Remote Job Intelligence

- Identify remote job postings.
- Categorize geographic hiring restrictions.
- Identify India-compatible remote opportunities.
- Distinguish worldwide and country-restricted jobs.
- Record eligibility evidence.
- Categorize unclear eligibility as unknown.
- Analyze remote job demand by role.
- Analyze remote skill requirements.

### 7.11 Data Pipeline Automation

- Automated data ingestion.
- Apache Airflow DAG development.
- Workflow scheduling.
- Task dependency management.
- Automated data quality checks.
- Retry mechanisms.
- Pipeline logging.
- Pipeline execution monitoring.

### 7.12 Skill Gap Analysis

- Accept user-provided technical skills.
- Compare user skills with job role requirements.
- Identify matching skills.
- Identify missing skills.
- Rank skill gaps based on observed market demand.
- Generate role-specific learning priorities.

### 7.13 AI-Powered Recommendations

- Generate role-specific skill recommendations.
- Suggest relevant upskilling areas.
- Explain identified skill gaps.
- Generate career development suggestions.
- Ground recommendations in analyzed job market data.
- Communicate uncertainty and data limitations.

Recommendations will support career planning and
will not guarantee employment outcomes.

### 7.14 Web Application

Develop a Streamlit application supporting:

- Job market overview.
- Role selection.
- Location filters.
- Skill demand analysis.
- Remote job analysis.
- User skill input.
- Skill gap analysis.
- Career recommendations.

### 7.15 Testing

- Unit testing.
- Data validation testing.
- Database testing.
- Integration testing.
- Pipeline execution testing.
- Skill extraction evaluation.
- Dashboard validation.
- Application functionality testing.

### 7.16 Deployment and Documentation

- Docker-based environment setup.
- Git and GitHub version control.
- CI/CD workflow development.
- Application deployment where feasible.
- Architecture documentation.
- Database documentation.
- Data dictionary.
- Installation instructions.
- User documentation.
- Project limitations and future improvements.

## 8. Out-of-Scope Activities

The following activities are excluded from the
initial project scope:

- Unauthorized web scraping.
- Bypassing platform access restrictions.
- Publishing restricted or proprietary datasets.
- Collecting confidential employer or client data.
- Collecting unnecessary personal information.
- Automatic job applications.
- Automated recruiter messaging.
- Resume screening and candidate rejection.
- Predicting individual hiring outcomes.
- Guaranteeing job placement.
- Real-time integration with every recruitment platform.
- Enterprise-scale distributed infrastructure.
- Production-grade commercial recruitment systems.
- Paid cloud infrastructure without prior approval.
- Mobile application development.

These activities may require separate requirements,
permissions, infrastructure or additional development.

## 9. Version-Wise Development Scope

### Version 1: Data Analytics

Objective:

Build the core job market analytics solution using
Python, SQL, PostgreSQL and Power BI.

Scope:

- Permitted CSV and Excel data ingestion.
- PostgreSQL database design.
- Data cleaning and validation.
- Job role normalization.
- Keyword-based skill extraction.
- Exploratory data analysis.
- SQL business analysis.
- Remote job eligibility analysis.
- Salary and experience analysis.
- Power BI dashboards.
- Project documentation.

Expected deliverables:

- Database schema.
- Python processing scripts.
- SQL analytical queries.
- EDA notebooks.
- Power BI dashboard.
- Data quality report.
- Business insights report.

### Version 2: Data Engineering

Objective:

Automate and improve the reliability of the
job market data pipeline.

Scope:

- Permitted API integration.
- Automated data ingestion.
- Docker configuration.
- Apache Airflow setup.
- Scheduled ETL pipelines.
- Automated data quality checks.
- Historical data management.
- Pipeline logging and monitoring.
- Pipeline failure handling.

Expected deliverables:

- Docker configuration files.
- Apache Airflow DAGs.
- Automated ETL pipelines.
- Data quality validation scripts.
- Pipeline execution reports.

### Version 3: Artificial Intelligence

Objective:

Extend the analytics platform with intelligent
skill extraction and career recommendations.

Scope:

- NLP-based skill extraction.
- Skill extraction evaluation.
- User skill gap analysis.
- Role-based recommendations.
- Generative AI integration.
- Streamlit application.
- Automated testing.
- CI/CD.
- Application deployment.

Expected deliverables:

- NLP processing pipeline.
- Skill extraction evaluation report.
- Skill gap analysis module.
- AI recommendation module.
- Streamlit application.
- Deployment documentation.

## 10. Technology Scope

| Layer | Proposed Technology |
|---|---|
| Programming | Python |
| Database | PostgreSQL |
| Query Language | SQL |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Business Intelligence | Power BI |
| Data Modeling | Power BI, PostgreSQL |
| Skill Extraction | Regex, spaCy |
| Machine Learning | Scikit-learn |
| Generative AI | Large Language Models |
| Workflow Orchestration | Apache Airflow |
| Containerization | Docker |
| Web Application | Streamlit |
| Testing | Pytest |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Development Environment | VS Code, WSL2 Ubuntu |

Technology selection may be refined based on
implementation requirements and compatibility.

## 11. Data Scope

The proposed dataset may contain:

- Job identifier.
- Job title.
- Standardized job role.
- Company name.
- Industry.
- Job description.
- Technical skills.
- Experience requirements.
- Education requirements.
- Employment type.
- Workplace type.
- Country.
- Location.
- Remote eligibility.
- Eligibility evidence.
- Salary minimum.
- Salary maximum.
- Salary currency.
- Salary period.
- Job posting date.
- Data collection date.
- Data source.
- Job posting URL.

The final dataset schema will be defined in the
Data Dictionary and Database Design documents.

## 12. Project Constraints

- Initial development will use local infrastructure.
- Development will prioritize free or low-cost tools.
- Data collection must comply with source permissions.
- Dataset availability may vary across countries.
- Salary information may be incomplete.
- Job posting information may become outdated.
- Remote eligibility may not always be explicitly stated.
- NLP extraction accuracy will depend on data quality.
- AI recommendations may contain uncertainty.
- Public GitHub content must not expose credentials.
- Public GitHub content must not include restricted data.

## 13. Project Dependencies

- Availability of permitted job market datasets.
- Availability of suitable API access.
- Python development environment.
- PostgreSQL database availability.
- Power BI Desktop installation.
- Docker and Airflow compatibility.
- Internet connectivity for permitted external services.
- GitHub repository access.
- Availability of labeled data for NLP evaluation.
- Availability of AI model access for Version 3.

## 14. Project Acceptance Criteria

### Version 1

- Permitted job market data successfully imported.
- PostgreSQL schema created and validated.
- Data cleaning and validation implemented.
- SQL business questions answered.
- Python EDA completed.
- Baseline technical skill extraction implemented.
- Minimum three Power BI dashboard pages developed.
- Data quality and business insights documented.
- Project execution instructions documented.

### Version 2

- Automated ingestion pipeline implemented.
- Airflow workflows successfully executed.
- Scheduled data quality checks implemented.
- Pipeline failures logged and handled.
- Docker-based environment documented.

### Version 3

- NLP-based skill extraction implemented and evaluated.
- Skill gap analysis implemented.
- AI recommendations generated from available evidence.
- Streamlit application developed.
- Application testing completed.
- Deployment instructions documented.

Quantitative targets will be maintained in the
Success Criteria document.

## 15. Scope Change Management

Any significant change to the project scope should
be documented before implementation.

Scope changes should include:

- Change identifier.
- Description of the proposed change.
- Reason for the change.
- Business impact.
- Technical impact.
- Data access implications.
- Implementation effort.
- Affected development version.
- Approval status.

Changes should be reflected in the project roadmap
and related documentation.

## 16. Conclusion

The AI Job Market Intelligence project will be
developed incrementally across three versions.

The initial version will focus on core analytics
using Python, SQL, PostgreSQL and Power BI.

Subsequent versions will introduce data engineering,
automation, natural language processing and
AI-powered career intelligence.

The defined scope will support structured development,
responsible data usage and reproducible implementation.

---

Author: Raavi Navyasri

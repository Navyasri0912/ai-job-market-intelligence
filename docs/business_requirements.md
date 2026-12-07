# Business Requirements Document (BRD)

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Domain | Recruitment and Job Market Analytics |
| Project Type | Data Analytics, Data Engineering and AI |
| Document Status | Draft |
| Development Status | In Development |
| Repository Visibility | Public |

## 2. Executive Summary

AI Job Market Intelligence is an end-to-end analytics
and artificial intelligence project designed to analyze
job market information and provide actionable career
insights.

The system aims to identify trending technical skills,
job demand patterns, experience requirements, salary
trends and remote employment opportunities.

The proposed solution combines Python, SQL, PostgreSQL,
Power BI, Apache Airflow, Natural Language Processing
and Generative AI to support data-driven career decisions.

## 3. Business Background

The employment market continuously evolves due to
technological advancements, changing business requirements
and emerging job roles.

Job seekers often depend on multiple recruitment platforms
to understand market requirements and identify suitable
employment opportunities.

Manually reviewing job descriptions across multiple
platforms is time-consuming and makes it difficult to
identify meaningful trends.

A centralized analytical solution can help users understand
market demand and make informed career development decisions.

## 4. Business Problem

Job seekers and career professionals face challenges in:

- Identifying in-demand technical skills.
- Understanding changing job market requirements.
- Comparing skill requirements across job roles.
- Identifying suitable entry-level opportunities.
- Finding remote employment opportunities.
- Understanding geographic hiring restrictions.
- Identifying international jobs that accept India-based
  candidates.
- Analyzing salary and experience requirements.
- Identifying skill gaps.
- Selecting relevant upskilling opportunities.

The lack of consolidated and structured job market
information increases manual effort and makes career
planning inefficient.

## 5. Proposed Solution

Develop an AI-powered job market intelligence platform
that collects, processes, analyzes and visualizes job
market information from permitted data sources.

The proposed system will:

1. Collect job market data.
2. Store structured records in PostgreSQL.
3. Validate and clean collected data.
4. Extract technical skills from job descriptions.
5. Analyze job market demand using SQL and Python.
6. Develop interactive Power BI dashboards.
7. Automate data workflows using Apache Airflow.
8. Identify skill gaps using NLP techniques.
9. Generate AI-powered career recommendations.
10. Present insights through a Streamlit application.

## 6. Business Objectives

### BO-01: Job Market Analysis

Identify job demand patterns across different roles,
industries, locations and experience levels.

### BO-02: Technical Skill Intelligence

Identify frequently requested technical skills and
analyze their demand across different job roles.

### BO-03: Remote Job Intelligence

Analyze remote employment opportunities and identify
geographic hiring restrictions.

### BO-04: Career Development

Help job seekers identify skill gaps and relevant
upskilling opportunities.

### BO-05: Business Intelligence

Develop interactive dashboards that communicate
meaningful job market insights.

### BO-06: Process Automation

Reduce manual data collection and processing effort
through automated data pipelines.

### BO-07: Data-Driven Decision Making

Enable users to make informed career and professional
development decisions.

## 7. Target Users

| Stakeholder | Expected Benefit |
|---|---|
| Job Seekers | Identify suitable roles and required skills |
| Fresh Graduates | Understand entry-level job requirements |
| Career Transition Professionals | Identify transferable skills and skill gaps |
| Experienced Professionals | Understand emerging technical requirements |
| Recruiters | Explore job market and skill demand patterns |
| Training Institutions | Understand industry learning requirements |
| Career Advisors | Support data-driven career guidance |

## 8. Target Job Roles

- Data Analyst
- Data Scientist
- Data Engineer
- AI Engineer
- Machine Learning Engineer
- Power BI Developer
- Business Intelligence Analyst
- MLOps Engineer

## 9. Business Requirements

| ID | Business Requirement | Priority |
|---|---|---|
| BR-01 | Collect job market information from permitted sources | High |
| BR-02 | Maintain centralized job market data | High |
| BR-03 | Ensure data quality and consistency | High |
| BR-04 | Identify in-demand technical skills | High |
| BR-05 | Analyze job demand by role | High |
| BR-06 | Analyze job demand by location | High |
| BR-07 | Identify remote employment opportunities | High |
| BR-08 | Identify India-compatible remote opportunities | High |
| BR-09 | Analyze experience requirements | High |
| BR-10 | Analyze salary information where available | Medium |
| BR-11 | Develop interactive analytical dashboards | High |
| BR-12 | Identify skill gaps | Medium |
| BR-13 | Generate personalized career recommendations | Medium |
| BR-14 | Automate data processing workflows | High |
| BR-15 | Maintain historical job market information | Medium |
| BR-16 | Analyze changing skill demand over time | Medium |
| BR-17 | Ensure responsible and permitted data usage | High |
| BR-18 | Maintain reproducible project documentation | High |

## 10. Business Questions

The proposed system should answer the following questions:

1. Which job roles have the highest demand?
2. What are the top 10 most requested technical skills?
3. Which skills are required for Data Analyst roles?
4. How frequently are SQL, Python and Power BI requested?
5. Which industries have the highest job demand?
6. Which locations offer the most job opportunities?
7. What percentage of job opportunities are remote?
8. Which international remote jobs accept India-based
   candidates?
9. Which technical skills are commonly requested together?
10. What are the most common experience requirements?
11. Which roles offer entry-level opportunities?
12. What are the salary trends across job roles?
13. Which companies appear most frequently in the dataset?
14. How does technical skill demand change over time?
15. Which skills should candidates learn to improve
    employability?

## 11. Business Constraints

- Data collection must comply with applicable platform
  terms and data usage permissions.
- Some job descriptions may contain incomplete information.
- Salary information may not be available for every job.
- Job postings may expire or become outdated.
- Remote employment eligibility may vary by country.
- Initial development will use local infrastructure.
- Development should prioritize free or low-cost tools.
- Public datasets must have suitable usage permissions.
- Confidential employer and client data must not be used.

## 12. Business Assumptions

- Sufficient permitted job market data will be available.
- Job descriptions contain identifiable technical skills.
- Job titles can be normalized into standardized roles.
- Experience requirements can be categorized.
- Remote work eligibility can be identified when explicitly
  stated in job postings.
- Missing information will be recorded as unknown rather
  than inferred without evidence.
- Historical analysis will depend on available collection
  dates and data coverage.

## 13. Business Success Criteria

The following business success targets define the
expected outcomes of the proposed AI Job Market
Intelligence platform.

Detailed evaluation methods, measurement conditions
and acceptance criteria are maintained in the
Project Success Criteria Document.

| Target ID | Success Metric | Proposed Target |
|---|---|---|
| BST-01 | Reduction in manual analysis time | At least 50% against a measured baseline |
| BST-02 | Incoming mandatory field completeness | At least 95% |
| BST-03 | Residual duplicate records in curated data | Less than 1% |
| BST-04 | NLP skill extraction micro-F1 score | At least 85% on held-out labeled test data |
| BST-05 | Successful scheduled pipeline executions | At least 95% |
| BST-06 | Interactive core Power BI dashboard pages | Minimum 3 |
| BST-07 | Development infrastructure | Free or low-cost tools |

### Success Target Traceability

| Business Target | Detailed Success Criterion |
|---|---|
| BST-01 | BSC-01 |
| BST-02 | DSC-01 |
| BST-03 | DSC-02 |
| BST-04 | AISC-02 |
| BST-05 | PSC-01 |
| BST-06 | BIC-01 |
| BST-07 | ESC-01, ESC-02 |

### Evaluation Principles

- All numerical targets are proposed acceptance targets.
- Targets shall be evaluated against documented
  measurement conditions.
- Business improvements shall be compared against
  an established baseline.
- Synthetic data shall not be used to represent
  actual job market outcomes.
- Performance results shall be reported only after
  implementation and testing.
- Evaluation shall follow the applicable development
  version and acceptance criteria.

The authoritative definitions and evaluation methods
are maintained in the
[Project Success Criteria Document](success_criteria.md).

## 14. Expected Business Benefits

- Improved understanding of technical skill demand.
- Reduced manual job market research.
- Better identification of relevant job opportunities.
- Improved career planning.
- Data-driven upskilling decisions.
- Centralized job market intelligence.
- Improved visibility into remote job opportunities.
- Automated and reproducible analytical workflows.

## 15. Expected Deliverables

- Business Requirements Document
- Functional Requirements Document
- Non-Functional Requirements Document
- Project Architecture
- Data Dictionary
- PostgreSQL Database
- Python Data Processing Scripts
- SQL Analytical Queries
- Exploratory Data Analysis Notebooks
- Power BI Dashboards
- Apache Airflow DAGs
- NLP Skill Extraction Pipeline
- AI Recommendation System
- Streamlit Application
- Testing and Validation Reports
- GitHub Project Documentation

## 16. Business Risks

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Restricted data access | Limited dataset availability | Use permitted APIs and licensed datasets |
| Missing salary information | Incomplete salary analysis | Report coverage and missing values |
| Duplicate job postings | Incorrect demand estimates | Implement deduplication |
| Inconsistent job titles | Incorrect role classification | Standardize job titles |
| Incorrect skill extraction | Unreliable skill insights | Validate against labeled samples |
| Outdated job postings | Misleading market insights | Track collection and posting dates |
| Unclear remote eligibility | Incorrect job recommendations | Classify uncertain eligibility as unknown |
| Credential exposure | Security risk | Use environment variables and Git exclusions |
| Biased data coverage | Misleading market conclusions | Document dataset limitations |

## 17. Development Strategy

### Version 1: Data Analytics

- Python
- SQL
- PostgreSQL
- Exploratory Data Analysis
- Power BI

### Version 2: Data Engineering

- Automated Data Ingestion
- Apache Airflow
- Docker
- ETL Pipelines
- Data Quality Automation

### Version 3: Artificial Intelligence

- Natural Language Processing
- Skill Gap Analysis
- Generative AI
- Career Recommendations
- Streamlit Application
- Deployment

## 18. Conclusion

AI Job Market Intelligence aims to transform job market
information into meaningful and actionable insights.

The project will combine data analytics, business
intelligence, data engineering and artificial intelligence
to support informed career decisions.

The system will be developed incrementally, beginning
with core analytics functionality and progressing toward
automation and AI-powered intelligence.

---

Author: Raavi Navyasri

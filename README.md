# AI Job Market Intelligence

### Data Analytics | Business Intelligence | Data Engineering | Artificial Intelligence

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Python](https://img.shields.io/badge/Python-Planned-blue)
![SQL](https://img.shields.io/badge/SQL-Analytics-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811)
![Airflow](https://img.shields.io/badge/Airflow-Planned-017CEE)
![Docker](https://img.shields.io/badge/Docker-Planned-2496ED)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 1. Project Overview

AI Job Market Intelligence is an end-to-end analytical
platform designed to transform job posting data into
actionable labor market and career development insights.

The project combines data analytics, relational database
management, business intelligence, automated data
engineering, Natural Language Processing (NLP) and
Generative AI.

The platform aims to help job seekers understand
technical skill demand, employment trends, experience
requirements, geographic hiring patterns and remote
employment opportunities.

A key focus is identifying remote opportunities that
are explicitly available to India-based candidates.

> Project Status: Initial planning and documentation completed.
> Repository review is in progress.
> Technical implementation has not yet started.

---

## 2. Business Problem

The technology job market is continuously evolving,
with changing technical skill requirements, emerging
job roles and geographic hiring restrictions.

Job seekers face several challenges:

- Identifying the most in-demand technical skills.
- Understanding role-specific skill requirements.
- Analyzing employment opportunities across locations.
- Identifying suitable remote job opportunities.
- Understanding experience and salary requirements.
- Identifying personal skill gaps.
- Prioritizing relevant learning opportunities.
- Manually analyzing large volumes of job descriptions.

This project proposes a centralized analytical
solution to address these challenges using
authorized job market information.

---

## 3. Business Objectives

- Analyze demand across technology job roles.
- Identify frequently requested technical skills.
- Understand role-specific skill combinations.
- Analyze geographic employment opportunities.
- Identify remote jobs eligible for India-based candidates.
- Analyze salary and experience requirements.
- Identify historical job market trends.
- Automate authorized data collection and processing.
- Generate evidence-based skill development recommendations.
- Reduce manual job market analysis effort.

---

## 4. Target Job Roles

| No. | Job Role |
|---|---|
| 1 | Data Analyst |
| 2 | Data Scientist |
| 3 | Data Engineer |
| 4 | AI Engineer |
| 5 | Machine Learning Engineer |
| 6 | Power BI Developer |
| 7 | Business Intelligence Analyst |
| 8 | MLOps Engineer |

---

## 5. Key Business Questions

The platform is designed to answer:

1. Which technology job roles have the highest demand?
2. Which technical skills are most frequently requested?
3. Which skills are commonly requested together?
4. Which locations have the most observed job opportunities?
5. Which companies have the most observed job postings?
6. What experience levels are commonly required?
7. What salary ranges are available in the collected data?
8. Which roles offer remote employment opportunities?
9. Which remote jobs explicitly accept India-based candidates?
10. Which skills are required for remote jobs?
11. How does technical skill demand change over time?
12. What skills should a candidate prioritize for a target role?

---

## 6. Proposed System Architecture

```mermaid
flowchart TD
    A["Authorized Data Sources"]
    B["Data Ingestion"]
    C["Raw Data Storage"]
    D["Data Validation"]
    E{"Data Quality Gate"}
    F["Rejected or Quarantined Records"]
    G["Data Cleaning and Transformation"]
    H["Skill Extraction and Remote Eligibility"]
    I["PostgreSQL Curated Database"]
    J["SQL Analytics"]
    K["Python Exploratory Data Analysis"]
    L["Power BI Dashboards"]
    M["NLP and Skill Gap Analysis"]
    N["Generative AI Recommendations"]
    O["Streamlit Application"]
    P["Apache Airflow - V2"]
    Q["Monitoring and Data Quality"]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|Fail| F
    E -->|Pass| G
    G --> H
    H --> I
    I --> J
    I --> K
    J --> L
    J --> M
    M --> N
    N --> O
    J --> O

    P -.-> B
    P -.-> D
    P -.-> G
    P -.-> H

    D -.-> Q
    I -.-> Q
    P -.-> Q
```

For the detailed architecture, refer to the
[System Architecture Document](docs/architecture.md).

---

## 7. Technology Stack

The following technologies represent the planned
implementation stack.

| Category | Technologies |
|---|---|
| Programming | Python |
| Database | PostgreSQL |
| Query Language | SQL |
| Data Processing | Pandas, NumPy |
| Database Connectivity | SQLAlchemy, Psycopg |
| Data Validation | Pandera, PostgreSQL Constraints |
| Data Visualization | Matplotlib, Seaborn |
| Business Intelligence | Power BI, DAX, Power Query |
| Exploratory Analysis | Jupyter Notebook |
| Data Engineering | ETL/ELT, Apache Airflow |
| API Integration | REST APIs, Requests |
| Containerization | Docker, Docker Compose |
| Natural Language Processing | Regex, spaCy, Scikit-learn |
| Generative AI | Large Language Models, Prompt Engineering |
| Application Development | Streamlit |
| Testing | Pytest, pytest-cov |
| CI/CD | GitHub Actions |
| Version Control | Git, GitHub |
| Development Environment | Windows, WSL2 Ubuntu, VS Code |

---

## 8. Development Strategy

The project follows an incremental development
approach across three major versions.

### Version 1 — Data Analytics and Business Intelligence

Focus: Build a reliable analytical foundation.

Planned capabilities:

- Authorized CSV and Excel ingestion.
- PostgreSQL database development.
- Data profiling.
- Data cleaning and transformation.
- Data quality validation.
- Duplicate detection.
- Job role normalization.
- Keyword-based technical skill extraction.
- Remote eligibility classification.
- SQL business analysis.
- Exploratory Data Analysis.
- Power BI dashboard development.
- Automated testing.

### Version 2 — Data Engineering and Automation

Focus: Build automated and reproducible data pipelines.

Planned capabilities:

- Authorized API integration.
- Automated data collection.
- Apache Airflow orchestration.
- Docker containerization.
- Scheduled data pipelines.
- Historical job market analysis.
- Pipeline monitoring.
- Data quality monitoring.
- Failure handling and recovery.

### Version 3 — AI and Career Intelligence

Focus: Introduce intelligent career analytics.

Planned capabilities:

- NLP-based skill extraction.
- Skill gap analysis.
- Role-specific learning recommendations.
- Generative AI integration.
- Evidence-based recommendation generation.
- Streamlit application.
- CI/CD workflows.
- Application deployment, subject to approval.

---

## 9. Data Sources

The project will use authorized data sources only.

Candidate sources include:

| Source | Proposed Purpose | Status |
|---|---|---|
| Kaggle | Licensed historical job datasets | Under evaluation |
| Hugging Face | Job description and NLP datasets | Under evaluation |
| Adzuna | Authorized job market API | Under evaluation |
| Remotive | Remote job information | Under evaluation |
| Remote OK | Remote job information | Under evaluation |
| O*NET | Occupational skill reference data | Under evaluation |
| ESCO | Occupational and skill taxonomy | Under evaluation |
| Authorized CSV/Excel | File-based ingestion | Planned |
| Synthetic Data | Development and testing | Planned |

Source access, licensing, retention and redistribution
permissions must be verified before use.

The project does not rely on unauthorized scraping
or bypassing platform access restrictions.

See the [Data Sources Document](docs/data_sources.md)
for the complete candidate source register.

---

## 10. Database Architecture

PostgreSQL is the proposed primary database.

### Database Schemas

| Schema | Purpose |
|---|---|
| metadata | Source and ingestion metadata |
| raw | Original source records |
| reference | Standardized reference information |
| curated | Validated analytical records |
| quality | Data quality issues and metrics |
| analytics | Business analytical views |
| monitoring | Pipeline monitoring information |
| evaluation | Skill extraction evaluation results |

### Core Database Entities

- Data Sources
- Ingestion Batches
- Raw Job Postings
- Companies
- Job Roles
- Locations
- Skills
- Skill Aliases
- Curated Job Postings
- Job Source Records
- Job Skills
- Data Quality Issues
- Data Quality Metrics

### Future Database Entities

- Job Observations
- Pipeline Runs
- Skill Extraction Evaluations

The database design is provisional until actual
dataset profiling and schema validation are completed.

See the [Data Dictionary](docs/data_dictionary.md)
for detailed schema definitions.

---

## 11. Data Processing Pipeline

```mermaid
flowchart LR
    A["Collect"] --> B["Ingest"]
    B --> C["Store Raw"]
    C --> D["Validate"]
    D --> E["Clean"]
    E --> F["Transform"]
    F --> G["Extract Skills"]
    G --> H["Load Curated"]
    H --> I["Analyze"]
    I --> J["Visualize"]
```

### Data Quality Controls

- Mandatory field validation.
- Data type validation.
- Missing value assessment.
- Duplicate detection.
- Date and range validation.
- Salary and experience validation.
- Referential integrity.
- Source traceability.
- Data reconciliation.
- Remote eligibility evidence validation.

---

## 12. Remote Job Intelligence

Remote employment classification and geographic
hiring eligibility are treated as separate concepts.

The platform will distinguish between:

- Worldwide remote opportunities.
- Country-restricted remote opportunities.
- Region-restricted remote opportunities.
- India-eligible opportunities.
- Opportunities not eligible for India-based candidates.
- Opportunities with unknown eligibility.

India eligibility will be determined using explicit
source information and documented classification rules.

Remote status alone does not establish international
employment eligibility.

---

## 13. Key Performance Indicators

### Job Market KPIs

- Total distinct job postings.
- Total companies.
- Job role demand.
- Geographic job distribution.
- Employment type distribution.

### Technical Skill KPIs

- Technical skill demand.
- Role-wise skill demand.
- Skill demand percentage.
- Frequently requested skill combinations.

### Remote Employment KPIs

- Total remote jobs.
- Remote job percentage.
- India-eligible remote jobs.
- Unknown eligibility percentage.
- Remote skill demand.

### Data Quality KPIs

- Mandatory field completeness.
- Duplicate rate.
- Validation failure rate.
- Data freshness.
- Pipeline success rate.

Synthetic records will be excluded from real
job market statistics.

---

## 14. Proposed Power BI Dashboards

### Dashboard 1 — Job Market Overview

- Total job postings.
- Role demand.
- Company distribution.
- Geographic opportunities.
- Employment categories.

### Dashboard 2 — Technical Skills Analysis

- Most requested technical skills.
- Role-wise skill requirements.
- Skill combinations.
- Skill demand percentages.

### Dashboard 3 — Remote Job Intelligence

- Remote job distribution.
- India-eligible opportunities.
- Geographic restrictions.
- Remote skill requirements.

### Dashboard 4 — Salary and Experience Analysis

- Salary distribution.
- Experience requirements.
- Entry-level opportunities.
- Salary and experience data coverage.

This dashboard depends on sufficient data availability.

### Dashboard 5 — Historical Job Market Trends

- Monthly job demand.
- Historical skill demand.
- Role demand changes.
- Remote employment trends.

This dashboard is planned for Version 2.

Dashboard screenshots will be added after implementation
and data publishing review.

---

## 15. AI and Career Intelligence

Planned for Version 3.

The AI component will combine structured analytical
results with user-provided technical skills.

```mermaid
flowchart TD
    A["Target Job Role"]
    B["Existing Technical Skills"]
    C["Validated Job Market Analytics"]
    D["Skill Gap Analysis"]
    E["Skill Demand Ranking"]
    F["Grounded AI Recommendations"]
    G["Output Validation"]
    H["Career Development Insights"]

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

### Expected Capabilities

- Identify matching skills.
- Identify missing technical skills.
- Prioritize learning opportunities.
- Generate role-specific recommendations.
- Explain recommendations using analytical evidence.
- Communicate data limitations.

Recommendations will not guarantee employment
or hiring outcomes.

---

## 16. Proposed Success Criteria

| Metric | Proposed Target |
|---|---|
| Manual analysis effort reduction | >= 50% |
| Incoming mandatory field completeness | >= 95% |
| Curated mandatory field completeness | 100% |
| Residual duplicate rate | < 1% |
| Referential integrity violations | 0 |
| Processing time for 10,000 records | <= 60 seconds |
| Standard SQL query response time | <= 3 seconds |
| Power BI filter response time | <= 5 seconds |
| Core Power BI dashboard pages | Minimum 3 |
| Scheduled pipeline success rate | >= 95% |
| NLP skill extraction micro-F1 | >= 85% |
| Core Python test coverage | >= 80% |
| Critical test pass rate | 100% |
| Exposed active credentials | 0 |

All values are proposed acceptance targets.

No performance, accuracy or business improvement
results have been measured yet.

See the [Success Criteria Document](docs/success_criteria.md)
for evaluation methods and acceptance conditions.

---

## 17. Project Structure

The following represents the planned local
development directory structure.

```text
ai-job-market-intelligence/
│
├── .github/
│   └── workflows/
├── app/
├── configs/
├── dags/
├── dashboard/
│   ├── powerbi/
│   └── screenshots/
├── data/
│   ├── raw/
│   ├── processed/
│   └── sample/
├── docs/
│   ├── architecture.md
│   ├── business_requirements.md
│   ├── data_dictionary.md
│   ├── data_sources.md
│   ├── development_roadmap.md
│   ├── functional_requirements.md
│   ├── non_functional_requirements.md
│   ├── project_scope.md
│   └── success_criteria.md
├── logs/
├── notebooks/
├── reports/
├── scripts/
├── sql/
│   ├── queries/
│   ├── schema/
│   └── views/
├── src/
│   ├── analysis/
│   ├── ingestion/
│   ├── nlp/
│   ├── preprocessing/
│   ├── recommendation/
│   └── validation/
├── tests/
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

Local-only directories and empty directories may not
appear in the public GitHub repository.

---

## 18. Project Documentation

| Document | Description |
|---|---|
| [Business Requirements](docs/business_requirements.md) | Business problem, objectives and requirements |
| [Project Scope](docs/project_scope.md) | Project boundaries and version-wise scope |
| [Functional Requirements](docs/functional_requirements.md) | 46 functional requirements |
| [Non-Functional Requirements](docs/non_functional_requirements.md) | 56 quality and operational requirements |
| [Success Criteria](docs/success_criteria.md) | Evaluation metrics and acceptance targets |
| [Data Sources](docs/data_sources.md) | Data collection and governance strategy |
| [Data Dictionary](docs/data_dictionary.md) | Database schemas and field definitions |
| [System Architecture](docs/architecture.md) | End-to-end technical architecture |
| [Development Roadmap](docs/development_roadmap.md) | Implementation phases and milestones |

The documentation defines 18 business requirements,
46 functional requirements and 56 non-functional
requirements.

---

## 19. Development Roadmap

| Phase | Activity | Status |
|---|---|---|
| 1 | GitHub Repository Setup | Completed |
| 2 | Project Directory Structure | Completed |
| 3 | Project Documentation | Completed |
| 4 | Documentation and Repository Review | In Progress |
| 5 | Development Environment Setup | Planned |
| 6 | Dataset Research and Selection | Planned |
| 7 | Data Profiling | Planned |
| 8 | PostgreSQL Database Development | Planned |
| 9 | Data Ingestion | Planned |
| 10 | Data Validation | Planned |
| 11 | Data Cleaning and Transformation | Planned |
| 12 | Technical Skill Extraction | Planned |
| 13 | Curated Database Loading | Planned |
| 14 | SQL Business Analysis | Planned |
| 15 | Exploratory Data Analysis | Planned |
| 16 | Power BI Dashboard Development | Planned |
| 17 | Version 1 Testing and Evaluation | Planned |
| 18 | Version 1 Release | Planned |
| 19 | API Integration | Planned |
| 20 | Docker Implementation | Planned |
| 21 | Apache Airflow Implementation | Planned |
| 22 | Historical Data Engineering | Planned |
| 23 | Monitoring and Recovery | Planned |
| 24 | Version 2 Testing and Release | Planned |
| 25 | NLP Skill Extraction | Planned |
| 26 | Skill Gap Analysis | Planned |
| 27 | Generative AI Integration | Planned |
| 28 | Streamlit Application | Planned |
| 29 | CI/CD Implementation | Planned |
| 30 | Deployment and Final Release | Planned |

---

## 20. Testing and Evaluation Strategy

The project will implement:

- Unit testing.
- Integration testing.
- Data quality testing.
- Database integrity testing.
- SQL query validation.
- Performance benchmarking.
- Dashboard validation.
- Pipeline recovery testing.
- NLP evaluation.
- AI recommendation evaluation.
- Regression testing.
- Security checks.

Testing results will be documented as each
implementation phase is completed.

---

## 21. Security and Responsible Data Usage

The project follows these principles:

- Use authorized data sources.
- Respect dataset licensing requirements.
- Protect database credentials.
- Protect API keys and access tokens.
- Exclude sensitive information from GitHub.
- Avoid unauthorized data collection.
- Avoid publishing restricted datasets.
- Use evidence-based analytical classifications.
- Protect user-provided information.
- Communicate limitations and sampling bias.
- Validate AI-generated recommendations.

Actual environment credentials, restricted datasets,
database backups and sensitive logs will not be
committed to the public repository.

---

## 22. Getting Started

The project is currently under development.

### Clone the Repository

```bash
git clone https://github.com/Navyasri0912/ai-job-market-intelligence.git

cd ai-job-market-intelligence
```

### Proposed Prerequisites

- Python.
- PostgreSQL.
- Git.
- VS Code.
- Power BI Desktop.
- Windows with WSL2 Ubuntu, or a compatible environment.

### Configuration

The repository includes:

- `.env.example` for environment configuration.
- `requirements.txt` for proposed Python dependencies.

Complete installation, database initialization and
execution instructions will be published after
environment setup and compatibility testing.

The application and analytical pipelines are not
yet available for execution.

---

## 23. Expected Project Deliverables

- Business and technical documentation.
- PostgreSQL relational database.
- Python data processing modules.
- Data validation framework.
- SQL analytical queries.
- Exploratory Data Analysis notebooks.
- Power BI dashboards.
- Automated data pipelines.
- Docker configuration.
- NLP skill extraction module.
- AI recommendation engine.
- Streamlit application.
- Automated tests.
- CI/CD workflows.
- Technical evaluation reports.

Deliverables will be introduced incrementally
across the three development versions.

---

## 24. Future Enhancements

Potential future enhancements include:

- Semantic job search.
- Retrieval-Augmented Generation.
- Vector database integration.
- Advanced skill recommendation models.
- Cloud-based deployment.
- Advanced monitoring.
- Multilingual job description analysis.

These enhancements are outside the mandatory
initial implementation scope.

---

## 25. Author

**Raavi Navyasri**

Computer Science and Engineering Graduate

Former Administrator at Wipro

Focused on Data Analytics, Data Science,
Artificial Intelligence and Data Engineering.

**Technical Areas**

Python | SQL | PostgreSQL | Power BI |
Machine Learning | Data Engineering |
Generative AI | MLOps

[GitHub Profile](https://github.com/Navyasri0912)

---

## 26. License

This project's original software code is licensed
under the MIT License.

See the [LICENSE](LICENSE) file for details.

Third-party datasets, APIs and reference materials
remain subject to their respective licenses and
usage conditions.

---

## 27. Disclaimer

This project is an independent portfolio and
educational initiative.

The analytical findings will depend on the
coverage, quality and availability of authorized
job market data.

The platform does not guarantee job availability,
employment eligibility, salary outcomes or
successful hiring.

---

**AI Job Market Intelligence**

Turning job market data into actionable career insights.

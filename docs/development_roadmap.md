# Development Roadmap

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Document Type | Development Roadmap |
| Development Methodology | Incremental and Iterative |
| Document Status | Draft |
| Repository Visibility | Public |
| Development Versions | V1, V2, V3 |

---

## 2. Purpose

This document defines the development roadmap for
the AI Job Market Intelligence platform.

It establishes the implementation sequence,
development phases, technical activities,
dependencies, deliverables, testing requirements
and release acceptance criteria.

The project will be developed incrementally,
beginning with Data Analytics and Business
Intelligence, followed by Data Engineering,
Automation and Artificial Intelligence.

---

## 3. Development Objectives

- Establish a professional GitHub project.
- Maintain structured project documentation.
- Develop reproducible data processing workflows.
- Implement PostgreSQL database architecture.
- Develop SQL analytical capabilities.
- Perform Python exploratory data analysis.
- Build interactive Power BI dashboards.
- Implement automated data collection.
- Develop Apache Airflow pipelines.
- Implement containerized environments.
- Support historical job market analysis.
- Develop NLP-based skill extraction.
- Implement skill gap analysis.
- Generate grounded AI recommendations.
- Develop an interactive Streamlit application.
- Implement automated testing and CI/CD.
- Maintain secure and responsible data usage.

---

## 4. Development Methodology

The project shall follow an incremental and
iterative development methodology.

Each development phase shall include:

1. Requirement identification.
2. Technical design.
3. Implementation.
4. Testing.
5. Validation.
6. Documentation.
7. Version control.
8. Review and improvement.

Critical issues shall be resolved before
dependent development phases proceed.

Development activities shall be tracked using
GitHub issues or an equivalent task register.

---

## 5. Development Version Strategy

### Version 1: Data Analytics and Business Intelligence

Objective:

Develop a complete job market analytics solution
using permitted static datasets.

Core technologies:

- Python.
- Pandas.
- NumPy.
- PostgreSQL.
- SQL.
- Matplotlib.
- Seaborn.
- Jupyter Notebook.
- Power BI.
- Power Query.
- DAX.
- Pytest.

Expected outputs:

- Validated job market dataset.
- Relational PostgreSQL database.
- SQL analytical queries.
- Exploratory data analysis.
- Technical skill demand analysis.
- Remote job intelligence.
- Interactive Power BI dashboards.
- Business insight reports.

### Version 2: Data Engineering and Automation

Objective:

Extend Version 1 into an automated and
reproducible data engineering solution.

Core technologies:

- Python.
- Authorized APIs.
- PostgreSQL.
- Apache Airflow.
- Docker.
- Docker Compose.
- Logging.
- Data quality monitoring.

Expected outputs:

- Automated data ingestion.
- Scheduled data pipelines.
- Containerized development environment.
- Historical job observations.
- Pipeline monitoring.
- Data quality gates.
- Recovery procedures.

### Version 3: AI and Career Intelligence

Objective:

Extend the analytical platform with NLP,
Generative AI and interactive career intelligence.

Core technologies:

- Python.
- spaCy.
- Scikit-learn.
- Large Language Models.
- Prompt Engineering.
- Streamlit.
- GitHub Actions.

Expected outputs:

- NLP-based skill extraction.
- Skill extraction evaluation.
- Skill gap analysis.
- AI-powered career recommendations.
- Interactive Streamlit application.
- Automated CI workflows.
- Deployment documentation.

---

## 6. Development Status Definitions

| Status | Description |
|---|---|
| Not Started | Development has not started |
| Planned | Activities have been defined |
| In Progress | Implementation is underway |
| In Review | Implementation is being reviewed |
| In Testing | Testing is underway |
| Completed | Required activities are completed |
| Blocked | Progress depends on unresolved conditions |
| Deferred | Activity postponed to a later version |

A completed planning activity does not indicate
that the associated software has been implemented.

---

# FOUNDATION

## 7. Phase 1: GitHub Repository Setup

Status: Completed based on developer confirmation.

### Activities

- Create a public GitHub repository.
- Configure repository name.
- Initialize README.md.
- Configure Python .gitignore.
- Add MIT software license.
- Clone the repository locally.
- Open the project using VS Code.

### Deliverables

- Public GitHub repository.
- Local Git repository.
- README.md.
- LICENSE.
- .gitignore.

### Acceptance Criteria

- Repository is accessible.
- Local repository is connected to GitHub.
- Git commands execute successfully.
- Repository visibility is intentional.

---

## 8. Phase 2: Project Directory Structure

Status: Completed based on developer confirmation.

### Activities

- Create source code directories.
- Create data directories.
- Create SQL directories.
- Create documentation directories.
- Create testing directories.
- Create dashboard directories.
- Create Airflow DAG directory.
- Create configuration directory.
- Create application directory.
- Create CI/CD workflow directory.

### Deliverables

- Modular project directory structure.
- Environment configuration template.
- Dependency specification file.
- Updated .gitignore.

### Acceptance Criteria

- Project directories exist locally.
- Directory responsibilities are documented.
- Sensitive files are excluded from Git tracking.
- Empty directories are tracked only where necessary.

---

## 9. Phase 3: Project Documentation

Status: Completed — planning documents drafted; final approval belongs to Phase 4.

### Required Documents

| Document | File |
|---|---|
| Business Requirements | docs/business_requirements.md |
| Project Scope | docs/project_scope.md |
| Functional Requirements | docs/functional_requirements.md |
| Non-Functional Requirements | docs/non_functional_requirements.md |
| Success Criteria | docs/success_criteria.md |
| Data Sources | docs/data_sources.md |
| Data Dictionary | docs/data_dictionary.md |
| System Architecture | docs/architecture.md |
| Development Roadmap | docs/development_roadmap.md |

### Acceptance Criteria

- All nine planning documents are available.
- Requirements are documented.
- Development scope is defined.
- Proposed architecture is documented.
- Success metrics are defined.
- Assumptions and limitations are disclosed.
- All nine documents are drafted; final consistency review and approval are tracked in Phase 4.

---

## 10. Phase 4: Documentation and Repository Review

Status: In Progress — final review, staging, commit and push pending.

### Activities

- Review all planning documents.
- Verify requirement identifiers.
- Review requirements traceability.
- Review architecture diagrams.
- Review database entity definitions.
- Review success criteria.
- Verify repository visibility.
- Review .gitignore rules.
- Review .env.example.
- Review Git staging contents.
- Check for exposed credentials.
- Check for confidential information.
- Update the project README.
- Verify all 120 requirement identifiers, seven business success targets and 52 detailed success criteria.
- Resolve remaining documentation corrections and record deferred implementation checks.
- Commit approved documentation and push to GitHub.

### Deliverables

- Reviewed project documentation.
- Updated project README.
- Secure repository configuration.
- Initial planning and structure commit.

### Acceptance Criteria

- No confidential project information is exposed.
- No real credentials are committed.
- No restricted datasets are committed.
- All intended planning files are tracked.
- GitHub repository reflects the approved project scope.

---

# VERSION 1: DATA ANALYTICS AND BUSINESS INTELLIGENCE

## 11. Phase 5: Development Environment Setup

Status: Not Started.

### Activities

- Verify Windows and WSL2 Ubuntu environment.
- Verify Python installation.
- Verify Git installation.
- Create Python virtual environment.
- Activate the virtual environment.
- Configure VS Code Python interpreter.
- Install required Python dependencies.
- Configure Jupyter Notebook support.
- Verify PostgreSQL installation.
- Verify Power BI Desktop availability.
- Configure environment variables.
- Record software versions.
- Resolve dependency compatibility and capture a reproducible pinned environment after installation.

### Proposed Python Dependencies

- pandas
- numpy
- sqlalchemy
- psycopg[binary]
- python-dotenv
- PyYAML
- pandera[pandas]
- openpyxl
- matplotlib
- seaborn
- jupyter
- ipykernel
- pytest
- pytest-cov
- scikit-learn
- psutil

Additional dependencies shall be introduced
only when required.

### Deliverables

- Working Python virtual environment.
- Updated requirements.txt.
- Configured VS Code interpreter.
- Environment setup documentation.

### Acceptance Criteria

- Python executes successfully.
- Required dependencies can be imported.
- Jupyter Notebook executes successfully.
- PostgreSQL connectivity can be established.
- Development environment is reproducible.

---

## 12. Phase 6: Dataset Research and Selection

Status: Not Started.

### Activities

- Research candidate job market datasets.
- Verify dataset origin.
- Review dataset licenses.
- Verify permitted usage.
- Review redistribution restrictions.
- Verify source-specific raw, curated, derived, historical and metadata retention permissions, expiry deadlines, backup obligations and deletion feasibility before approval.
- Block sources with unresolved permissions; record evidence in the source register.
- Inspect available fields.
- Evaluate target job role coverage.
- Evaluate geographic coverage.
- Evaluate remote job information.
- Evaluate salary and experience availability.
- Compare candidate datasets.
- Select an approved initial dataset.
- Record dataset metadata.
- Download the approved dataset locally.

### Deliverables

- Dataset comparison report.
- Source permission review.
- Approved dataset register.
- Local source dataset.
- Updated data source documentation.

### Acceptance Criteria

- Dataset usage is authorized.
- Job titles are available.
- Job descriptions are available.
- Dataset origin is documented.
- Dataset limitations are documented.
- Dataset is suitable for initial analytics.

### Dependencies

- Completed data source planning.
- Available permitted datasets.

---

## 13. Phase 7: Data Profiling

Status: Not Started.

### Activities

- Inspect dataset dimensions.
- Identify column names.
- Identify data types.
- Calculate missing values.
- Identify duplicate records.
- Inspect job title distributions.
- Inspect company distributions.
- Inspect geographic coverage.
- Inspect employment categories.
- Inspect workplace categories.
- Inspect job descriptions.
- Inspect salary information.
- Inspect experience information.
- Identify inconsistent values.
- Identify outliers.
- Evaluate remote eligibility evidence.
- Generate initial data quality report.
- Refine the canonical data dictionary.
- Document reliable salary coverage and a sufficiency threshold; assess experience coverage independently.

### Deliverables

- Data profiling notebook.
- Data quality assessment report.
- Source-to-target field mapping.
- Updated data dictionary.

### Acceptance Criteria

- Dataset structure is understood.
- Missing values are quantified.
- Duplicate records are quantified.
- Data limitations are identified.
- Database field mappings are documented.

### Dependencies

- Approved source dataset.

---

## 14. Phase 8: PostgreSQL Database Development

Status: Not Started.

### Activities

- Install or configure PostgreSQL.
- Create the project database.
- Create dedicated database users.
- Configure secure database access.
- Create required schemas.
- Create metadata tables.
- Create raw data tables.
- Create reference tables.
- Create curated tables.
- Create data quality tables.
- Define primary keys.
- Define foreign keys.
- Define unique constraints.
- Define check constraints.
- Create initial indexes.
- Insert reference data.
- Test database connectivity.
- Validate database relationships.
- Implement and test retention-aware nullable foreign keys and required source/batch lineage as defined in the Data Dictionary.

### Proposed Database Name

ai_job_market

### Initial Schemas

- metadata
- raw
- reference
- curated
- quality
- analytics

Monitoring and evaluation schemas shall be
introduced when required.

### Deliverables

- PostgreSQL database.
- Version-controlled SQL schema files.
- Reference data scripts.
- Database connection module.
- Database setup documentation.

### Acceptance Criteria

- Required tables are created.
- Database constraints are enforced.
- Database connection works.
- Reference data is available.
- Database credentials remain protected.

### Dependencies

- Development environment.
- Dataset profiling.
- Reviewed data dictionary.

---

## 15. Phase 9: Data Ingestion

Status: Not Started.

### Activities

- Develop CSV ingestion module.
- Develop Excel ingestion module.
- Validate file formats.
- Register approved data sources.
- Generate ingestion batch identifiers.
- Generate dataset and record fingerprints only where permitted.
- Capture source metadata.
- Load permitted raw records.
- Record ingestion timestamps.
- Generate ingestion summaries.
- Implement ingestion error handling.

### Proposed Modules

- src/ingestion/file_loader.py
- src/ingestion/source_registry.py
- src/ingestion/raw_loader.py

### Deliverables

- File ingestion modules.
- Raw database records.
- Ingestion metadata.
- Ingestion execution reports.

### Acceptance Criteria

- Supported files are ingested successfully.
- Raw records are traceable.
- Invalid file formats are handled.
- Input record counts are recorded.
- Source permissions are respected.

---

## 16. Phase 10: Data Validation

Status: Not Started.

### Activities

- Implement mandatory field validation.
- Implement data type validation.
- Implement salary range validation.
- Implement experience range validation.
- Implement date validation.
- Implement source permission validation.
- Implement exact duplicate detection.
- Implement controlled vocabulary validation.
- Identify invalid records.
- Implement quarantine handling.
- Generate data quality metrics.
- Implement record reconciliation.

### Proposed Modules

- src/validation/schema_validator.py
- src/validation/data_validator.py
- src/validation/duplicate_validator.py
- src/validation/quality_metrics.py

### Deliverables

- Data validation modules.
- Validation rules.
- Data quality reports.
- Rejected record summaries.
- Duplicate detection reports.

### Acceptance Criteria

- Invalid mandatory records are rejected.
- Accepted records satisfy mandatory rules.
- Duplicate records are identified.
- Validation results are traceable.
- Input and output records are reconciled.

---

## 17. Phase 11: Data Cleaning and Transformation

Status: Not Started.

### Activities

- Clean job descriptions.
- Remove unnecessary HTML.
- Normalize whitespace.
- Standardize job titles.
- Map standardized job roles.
- Normalize company names.
- Normalize geographic information.
- Standardize employment types.
- Standardize workplace types.
- Extract experience requirements.
- Standardize salary information.
- Preserve original salary values.
- Classify remote hiring scope.
- Classify India eligibility.
- Preserve supporting eligibility evidence.
- Handle missing optional values.
- Generate transformed datasets.

### Proposed Modules

- src/preprocessing/text_cleaner.py
- src/preprocessing/title_normalizer.py
- src/preprocessing/company_normalizer.py
- src/preprocessing/location_normalizer.py
- src/preprocessing/experience_parser.py
- src/preprocessing/salary_parser.py
- src/preprocessing/remote_classifier.py
- src/preprocessing/transformer.py

### Deliverables

- Data transformation modules.
- Standardized job records.
- Transformation rules.
- Transformation summary reports.

### Acceptance Criteria

- Job titles are standardized.
- Job roles are mapped consistently.
- Missing values are handled correctly.
- Salary and experience values are validated.
- Remote eligibility is evidence-based.
- Transformation outputs are reproducible.

---

## 18. Phase 12: Technical Skill Extraction

Status: Not Started.

### Activities

- Create technical skill dictionary.
- Define skill categories.
- Create skill aliases.
- Implement keyword matching.
- Implement regular expression matching.
- Handle case-sensitive skills.
- Handle ambiguous skill names.
- Normalize extracted skill names.
- Remove repeated skill mentions.
- Generate job-to-skill relationships.
- Prepare manually labeled evaluation data.
- Evaluate baseline precision.
- Evaluate baseline recall.
- Evaluate baseline F1-score.

### Proposed Modules

- src/nlp/skill_dictionary.py
- src/nlp/keyword_extractor.py
- src/nlp/skill_normalizer.py
- src/nlp/baseline_evaluator.py

### Proposed Configuration Files

- configs/skills.yaml
- configs/skill_aliases.yaml
- configs/job_roles.yaml

### Deliverables

- Technical skill dictionary.
- Skill alias configuration.
- Keyword extraction module.
- Job-to-skill mappings.
- Baseline evaluation report.

### Acceptance Criteria

- Relevant technical skills are extracted.
- Skill aliases are normalized.
- Duplicate job-skill relationships are prevented.
- Ambiguous matches are evaluated.
- Baseline extraction metrics are documented.

---

## 19. Phase 13: Curated Database Loading

Status: Not Started.

### Activities

- Load standardized company records.
- Load standardized location records.
- Load job role references.
- Load technical skill references.
- Load curated job records.
- Load source lineage relationships.
- Load job-to-skill relationships.
- Implement controlled insert and update operations.
- Implement transaction handling.
- Implement idempotent loading.
- Execute database integrity checks.
- Reconcile ingestion counts.
- Generate curated loading reports.
- Implement documented V1 manual retention checks and authorized deletion, including multi-source rebuild or removal, analytical refresh, permitted audit and external cleanup.

### Proposed Modules

- src/ingestion/curated_loader.py
- src/ingestion/reference_loader.py

### Deliverables

- Populated curated database.
- Job-to-skill relationships.
- Source lineage information.
- Database loading reports.

### Acceptance Criteria

- Curated records are valid.
- Foreign key relationships are consistent.
- Repeated ingestion does not create unintended duplicates.
- Database transactions are reliable.
- Record reconciliation succeeds.

---

## 20. Phase 14: SQL Business Analysis

Status: Not Started.

### Activities

Develop SQL queries for the following
business analysis areas:

#### Job Market Overview

- Total distinct jobs.
- Total companies.
- Job demand by role.
- Job demand by location.
- Employment type distribution.

#### Technical Skill Analysis

- Most demanded technical skills.
- Role-wise skill demand.
- SQL demand.
- Python demand.
- Power BI demand.
- Skill combinations.
- Skill demand rankings.

#### Remote Job Analysis

- Total remote jobs.
- Remote job percentage.
- Remote jobs by role.
- Remote jobs by geography.
- India-eligible remote jobs.
- Remote jobs with unknown eligibility.
- Technical skills required for remote jobs.

#### Experience Analysis

- Experience requirement distribution.
- Entry-level job opportunities.
- Experience requirements by role.
- Skill demand by experience level.

#### Salary Analysis

- Salary information coverage.
- Salary distribution.
- Salary by role.
- Salary by experience level.
- Salary by location where comparable.

#### Historical Analysis

- Monthly posting trends where dates are available.
- Role demand changes where data supports analysis.

### SQL Concepts

- SELECT statements.
- WHERE conditions.
- GROUP BY.
- HAVING.
- ORDER BY.
- INNER JOIN.
- LEFT JOIN.
- Subqueries.
- Common Table Expressions.
- Window functions.
- Ranking functions.
- CASE expressions.
- Aggregate functions.
- Date functions.
- SQL views.
- Query optimization.

### Deliverables

- SQL query files.
- Analytical SQL views.
- Business question answers.
- SQL validation results.
- Query performance reports.

### Acceptance Criteria

- Applicable business questions are answered.
- Queries return validated results.
- Distinct job counts are consistent.
- Skill demand denominators are documented.
- Standard query performance is measured.

---

## 21. Phase 15: Exploratory Data Analysis

Status: Not Started.

### Activities

- Perform descriptive statistics.
- Analyze data distributions.
- Analyze categorical variables.
- Analyze missing values.
- Analyze job role demand.
- Analyze company demand.
- Analyze geographic demand.
- Analyze technical skill demand.
- Analyze skill combinations.
- Analyze remote opportunities.
- Analyze India eligibility.
- Analyze experience requirements.
- Analyze salary information.
- Compare SQL and Python results.
- Generate business insights.
- Document data limitations.

### Proposed Notebooks

- notebooks/01_data_profiling.ipynb
- notebooks/02_data_quality_analysis.ipynb
- notebooks/03_job_market_eda.ipynb
- notebooks/04_skill_demand_analysis.ipynb
- notebooks/05_remote_job_analysis.ipynb
- notebooks/06_salary_experience_analysis.ipynb

### Deliverables

- Reproducible EDA notebooks.
- Analytical charts.
- Statistical summaries.
- Business insight report.

### Acceptance Criteria

- Notebooks execute successfully.
- Analytical results are reproducible.
- SQL and Python calculations are consistent.
- Visualizations are understandable.
- Data limitations are documented.

---

## 22. Phase 16: Power BI Dashboard Development

Status: Not Started.

### Activities

- Connect Power BI to PostgreSQL.
- Import approved analytical data.
- Develop Power Query transformations.
- Create fact tables.
- Create dimension tables.
- Configure table relationships.
- Create date dimension.
- Create DAX measures.
- Validate KPI calculations.
- Develop interactive visualizations.
- Configure slicers.
- Configure drill-through where useful.
- Test dashboard interactions.
- Evaluate dashboard performance.
- Review dashboard usability.

### Core Dashboard Pages

#### Page 1: Job Market Overview

- Total jobs.
- Total companies.
- Job role demand.
- Geographic distribution.
- Employment type distribution.

#### Page 2: Technical Skills Analysis

- Top demanded technical skills.
- Role-wise skill demand.
- SQL, Python and Power BI demand.
- Skill combinations.
- Skill demand rankings.

#### Page 3: Remote Job Intelligence

- Remote job percentage.
- Remote job demand by role.
- India-eligible opportunities.
- Unknown eligibility.
- Remote technical skill demand.

### Additional Dashboard Pages

#### Page 4: Salary and Experience Analysis

Salary analysis is conditional on sufficient reliable salary data; experience analysis is independent and may be integrated into a core page. A separate page is optional; missing salary alone does not block V1.

#### Page 5: Historical Job Market Trends

V2, subject to sufficient permitted historical information.

### Deliverables

- Power BI data model.
- DAX measures.
- Minimum three dashboard pages.
- Approved dashboard screenshots.
- KPI documentation.

### Acceptance Criteria

- Core dashboard pages are completed.
- Dashboard filters work correctly.
- KPI results match SQL results.
- Data coverage limitations are visible.
- Dashboard performance is measured.
- Restricted data is not published.

---

## 23. Phase 17: Version 1 Testing and Evaluation

Status: Not Started.

### Activities

- Develop unit tests.
- Develop integration tests.
- Validate data ingestion.
- Validate data transformation.
- Validate skill extraction.
- Validate remote eligibility classification.
- Validate database constraints.
- Validate duplicate prevention.
- Validate record reconciliation.
- Validate SQL results.
- Validate Python analytical results.
- Validate Power BI KPIs.
- Measure processing performance.
- Measure query performance.
- Measure dashboard performance.
- Evaluate test coverage.
- Test authorized deletion, rollback, lineage, external cleanup and backup restoration controls.
- Verify required local components against NFR-12 and evaluate applicable criteria in success_criteria.md, including DSC-08 and TSC-06.
- Review repository security.

### Proposed Targets

| Metric | Target |
|---|---|
| Incoming mandatory completeness | >= 95% |
| Curated mandatory completeness | 100% |
| Residual duplicate rate | < 1% |
| Critical test pass rate | 100% |
| Core Python line coverage | >= 80% |
| SQL and dashboard KPI consistency | 100% |
| Processing 10,000 records | <= 60 seconds |
| Standard SQL query response | <= 3 seconds |
| Core dashboard pages | >= 3 |

All targets require actual measurement.

### Deliverables

- Automated tests.
- Test execution reports.
- Data quality reports.
- Performance benchmark reports.
- Success criteria evaluation.

---

## 24. Phase 18: Version 1 Release

Status: Not Started.

### Activities

- Review implemented features.
- Resolve critical defects.
- Review evaluation results.
- Update README.md.
- Update architecture documentation.
- Update installation instructions.
- Add approved dashboard screenshots.
- Add approved sample datasets.
- Document analytical insights.
- Document known limitations.
- Review repository contents.
- Create Git release tag.

### Proposed Release Tag

v1.0.0

### Deliverables

- Complete V1 analytics project.
- PostgreSQL schema.
- Python processing modules.
- SQL analytical queries.
- EDA notebooks.
- Power BI dashboards.
- Testing reports.
- Updated GitHub portfolio.

### Release Acceptance Criteria

- Approved dataset is available.
- Core analytics workflow is operational.
- Database integrity checks pass.
- Critical tests pass.
- Minimum three dashboards are completed.
- Applicable success criteria are evaluated.
- Repository security review is completed.

---

# VERSION 2: DATA ENGINEERING AND AUTOMATION

## 25. Phase 19: API Integration

Status: Not Started.

### Activities

- Verify candidate API permissions, retention obligations and deletion feasibility before collection.
- Register for authorized API access.
- Configure API credentials.
- Develop API connectors.
- Implement pagination.
- Implement request timeouts.
- Implement retry handling.
- Implement rate-limit handling.
- Validate API response schemas.
- Register ingestion batches.
- Store permitted source records.
- Test API failure scenarios.

### Deliverables

- Authorized API connectors.
- API configuration templates.
- Automated collection modules.
- API integration documentation.

### Acceptance Criteria

- At least one permitted API is integrated,
  subject to source availability.
- API credentials remain protected.
- Source restrictions are respected.
- Collection failures are handled safely.

---

## 26. Phase 20: Docker Implementation

Status: Not Started.

### Activities

- Verify Docker installation.
- Verify Docker Compose.
- Create Dockerfile where required.
- Create Docker Compose configuration.
- Configure PostgreSQL container.
- Configure persistent volumes.
- Configure internal networks.
- Configure environment variables.
- Configure service health checks.
- Validate container connectivity.
- Test container restart behavior.

### Deliverables

- Dockerfile.
- Docker Compose configuration.
- Containerized database environment.
- Docker setup documentation.

### Acceptance Criteria

- Required containers start successfully.
- Service dependencies function correctly.
- Persistent data survives normal restarts.
- Credentials are not embedded in images.

---

## 27. Phase 21: Apache Airflow Implementation

Status: Not Started.

### Activities

- Select compatible Airflow version.
- Configure Airflow environment.
- Configure separate Airflow metadata database.
- Create DAG definitions.
- Configure task dependencies.
- Integrate API ingestion modules.
- Integrate raw data loading.
- Integrate validation modules.
- Integrate transformation modules.
- Integrate skill extraction modules.
- Integrate curated database loading.
- Configure schedules.
- Configure retries.
- Configure failure handling.
- Validate execution logs.
- Test scheduled workflows.
- Automate retention checks and authorized deletion where required, without missing source deadlines.

### Proposed DAGs

- job_market_ingestion_pipeline
- data_quality_monitoring_pipeline
- analytical_refresh_pipeline

Separate DAGs shall be introduced only when
operational requirements justify them.

### Deliverables

- Airflow DAG definitions.
- Scheduled data pipelines.
- Pipeline execution reports.
- Airflow setup documentation.

### Acceptance Criteria

- DAGs execute successfully.
- Task dependencies are correct.
- Critical quality gates are enforced.
- Failed tasks are identifiable.
- Workflows support controlled reruns.

---

## 28. Phase 22: Historical Data Engineering

Status: Not Started.

### Activities

- Implement incremental data collection.
- Maintain historical job observations.
- Track first observation timestamps.
- Track latest observation timestamps.
- Detect new job postings.
- Detect changed job postings.
- Track known posting status.
- Preserve historical source metadata.
- Develop time-based analytical views.
- Develop historical Power BI dashboards.

### Deliverables

- Historical job observation tables.
- Incremental ingestion logic.
- Historical analytical views.
- Historical trend dashboards.

### Acceptance Criteria

- Repeated observations are distinguishable.
- Historical records remain traceable.
- Job counts are not inflated by repeated observations.
- Retention restrictions are respected.

---

## 29. Phase 23: Monitoring and Recovery

Status: Not Started.

### Activities

- Implement structured application logging.
- Track pipeline execution status.
- Track task execution duration.
- Track records processed.
- Track validation failures.
- Track data freshness.
- Track retry counts.
- Configure quality thresholds.
- Implement controlled pipeline recovery.
- Document PostgreSQL backup procedures.
- Test database restoration without reintroducing expired data into active processing.
- Monitor retention deadlines, cleanup failures and affected analytical refreshes.
- Generate operational reports.

### Deliverables

- Pipeline monitoring reports.
- Data quality monitoring.
- Backup and recovery documentation.
- Operational troubleshooting guide.

### Acceptance Criteria

- Failed workflows are traceable.
- Quality violations are identifiable.
- Recovery does not introduce duplicates.
- Test database restoration succeeds.

---

## 30. Phase 24: Version 2 Testing and Release

Status: Not Started.

### Activities

- Test API integrations.
- Test Docker environment.
- Test Airflow workflows.
- Test scheduled ingestion.
- Test data quality gates.
- Test incremental processing.
- Test failure recovery.
- Evaluate pipeline reliability.
- Test retention automation, historical deletion, recovery and applicable local service checks before release.
- Review historical data accuracy.
- Update documentation.
- Review security and permissions.
- Create release tag.

### Proposed Target

Pipeline execution success rate >= 95%.

The target shall be evaluated using a documented
set of at least 20 scheduled runs.

### Proposed Release Tag

v2.0.0

### Deliverables

- Automated data engineering solution.
- Containerized environment.
- Scheduled Airflow pipelines.
- Historical job market analytics.
- Monitoring and recovery reports.
- Updated GitHub documentation.

---

# VERSION 3: AI AND CAREER INTELLIGENCE

## 31. Phase 25: NLP Skill Extraction

Status: Not Started.

### Activities

- Research suitable NLP approaches.
- Prepare labeled job descriptions.
- Define skill annotation guidelines.
- Separate development and test datasets.
- Implement NLP preprocessing.
- Implement skill entity extraction.
- Implement context-aware matching.
- Normalize extracted skill entities.
- Evaluate precision.
- Evaluate recall.
- Evaluate F1-score.
- Compare against keyword baseline.
- Analyze extraction errors.
- Select the appropriate extraction method.

### Proposed Target

Micro-averaged F1-score >= 85%.

### Deliverables

- NLP extraction module.
- Evaluation dataset metadata.
- Baseline comparison report.
- NLP evaluation report.

### Acceptance Criteria

- NLP extraction is evaluated.
- Held-out test data remains separate.
- Extraction limitations are documented.
- Selected method is justified by results.

---

## 32. Phase 26: Skill Gap Analysis

Status: Not Started.

### Activities

- Accept user-provided technical skills.
- Normalize user skill names.
- Retrieve role-specific skill demand.
- Identify matching skills.
- Identify missing skills.
- Calculate skill match percentage.
- Rank missing skills by observed demand.
- Generate learning priorities.
- Test deterministic matching logic.
- Handle empty or incomplete inputs.

### Deliverables

- Skill gap analysis module.
- Role-specific skill demand interface.
- Learning priority calculation.
- Skill matching test reports.

### Acceptance Criteria

- Matching skills are identified correctly.
- Missing skills are identified correctly.
- Recommendations reflect observed data.
- Personal identifiers are not required.
- Skill match is not represented as hiring probability.

---

## 33. Phase 27: Generative AI Integration

Status: Not Started.

### Activities

- Evaluate suitable language model options.
- Review model access and costs.
- Review external data handling conditions, including source permission for transfer and provider storage, logging, training and deletion terms.
- Use permitted local processing or omit external AI if permissions cannot be established.
- Configure model credentials securely.
- Develop prompt templates.
- Retrieve validated analytical context.
- Generate career recommendations.
- Generate skill development explanations.
- Validate quantitative claims.
- Evaluate recommendation relevance.
- Test malicious external instructions.
- Handle model service failures.
- Document model limitations.

### Proposed Targets

- Recommendation relevance >= 90%.
- Quantitative claims traceable to analytical
  evidence in all evaluated responses.

### Deliverables

- AI recommendation module.
- Prompt templates.
- Output validation module.
- Recommendation evaluation report.

### Acceptance Criteria

- Recommendations are evidence-based.
- Quantitative claims are validated.
- Unsupported employment guarantees are excluded.
- Restricted data is not exposed.
- AI service failures are handled safely.

---

## 34. Phase 28: Streamlit Application

Status: Not Started.

### Activities

- Configure Streamlit environment.
- Create application structure.
- Develop navigation.
- Develop job market overview.
- Develop technical skill analysis.
- Develop remote job intelligence.
- Develop salary and experience analysis.
- Develop skill gap analysis interface.
- Integrate AI recommendations.
- Configure database connectivity.
- Implement user input validation.
- Handle empty results.
- Implement application error handling.
- Evaluate application usability.
- Test standard analytical filters against the five-second local target; measure external AI latency separately.
- Verify retention controls for application caches and outputs.

### Deliverables

- Interactive Streamlit application.
- Analytical pages.
- Skill gap analysis interface.
- AI career recommendation interface.
- Application screenshots.

### Acceptance Criteria

- Application runs successfully.
- Analytical filters function correctly.
- Database queries are controlled.
- User inputs are validated.
- Recommendations are understandable.
- Data limitations are displayed.

---

## 35. Phase 29: CI/CD Implementation

Status: Not Started.

### Activities

- Configure GitHub Actions workflows.
- Configure Python test environment.
- Install project dependencies.
- Configure code quality checks.
- Configure automated unit tests.
- Configure integration tests where feasible.
- Configure dependency security checks.
- Configure secret scanning.
- Configure coverage reporting.
- Validate workflow execution.
- Configure release checks.
- Document CI/CD procedures.

Basic continuous integration may be introduced
during Version 1 when automated tests are available.

### Deliverables

- GitHub Actions workflow files.
- Automated test execution.
- Code quality reports.
- Security check results.

### Acceptance Criteria

- Workflows execute on configured Git events.
- Critical test failures are reported.
- Secrets remain protected.
- Required checks are reproducible.

---

## 36. Phase 30: Deployment and Final Release

Status: Not Started.

### Activities

- Review application functionality.
- Review architecture.
- Review database security.
- Review data publishing permissions.
- Review AI privacy requirements.
- Review dependency vulnerabilities.
- Evaluate hosting options.
- Estimate deployment costs.
- Configure approved deployment environment.
- Validate application startup.
- Validate database connectivity.
- Perform final integration testing.
- Evaluate applicable success criteria and all release-specific requirements, including AI retention and local service checks; record evidence and unresolved blockers.
- Update project documentation.
- Prepare project demonstration.
- Create final release tag.

External hosting is optional.

A reproducible local deployment is acceptable
for the proof-of-concept project.

### Proposed Release Tag

v3.0.0

### Deliverables

- Complete AI Job Market Intelligence platform.
- Data analytics solution.
- Automated data engineering solution.
- NLP skill extraction.
- AI recommendation engine.
- Streamlit application.
- CI/CD workflows.
- Final evaluation report.
- Complete GitHub portfolio documentation.

---

## 37. Development Milestones

| Milestone | Description | Version | Status |
|---|---|---|---|
| M01 | Repository and project structure | Foundation | Completed |
| M02 | Initial documentation completed | Foundation | Completed |
| M03 | Development environment operational | V1 | Not Started |
| M04 | Approved dataset selected | V1 | Not Started |
| M05 | Data profiling completed | V1 | Not Started |
| M06 | PostgreSQL database operational | V1 | Not Started |
| M07 | Data ingestion and validation operational | V1 | Not Started |
| M08 | Data transformation completed | V1 | Not Started |
| M09 | Baseline skill extraction operational | V1 | Not Started |
| M10 | Curated database populated | V1 | Not Started |
| M11 | SQL business analysis completed | V1 | Not Started |
| M12 | Python EDA completed | V1 | Not Started |
| M13 | Power BI dashboards completed | V1 | Not Started |
| M14 | V1 testing and release | V1 | Not Started |
| M15 | Authorized API integration | V2 | Not Started |
| M16 | Docker environment operational | V2 | Not Started |
| M17 | Airflow workflows operational | V2 | Not Started |
| M18 | Historical analytics completed | V2 | Not Started |
| M19 | Monitoring and recovery completed | V2 | Not Started |
| M20 | V2 testing and release | V2 | Not Started |
| M21 | NLP extraction evaluated | V3 | Not Started |
| M22 | Skill gap analysis operational | V3 | Not Started |
| M23 | AI recommendations evaluated | V3 | Not Started |
| M24 | Streamlit application operational | V3 | Not Started |
| M25 | CI/CD workflows operational | V3 | Not Started |
| M26 | Final project release | V3 | Not Started |

M02 records drafting completion only; Phase 4 approval and publication remain pending.

---

## 38. Proposed Development Timeline

| Development Stage | Estimated Duration |
|---|---|
| Foundation review | 2-3 days |
| Environment and dataset selection | 3-5 days |
| Data profiling and database design | 4-6 days |
| Ingestion and validation | 4-6 days |
| Transformation and skill extraction | 5-8 days |
| SQL analysis and Python EDA | 5-8 days |
| Power BI dashboard development | 5-8 days |
| V1 testing and release | 3-5 days |
| V2 data engineering | 15-25 days |
| V3 AI and application development | 20-35 days |

These durations are initial planning estimates.

Actual completion time depends on learning
requirements, available working hours,
dataset availability and technical challenges.

No fixed delivery deadline has been established.

---

## 39. Git Development Strategy

### Branch Strategy

Proposed branches:

- main
- Short-lived feature branches
- Short-lived bug-fix branches

Example feature branches:

- feature/data-ingestion
- feature/database-schema
- feature/data-validation
- feature/skill-extraction
- feature/sql-analysis
- feature/powerbi-dashboard
- feature/airflow-pipeline
- feature/nlp-extraction
- feature/streamlit-app

The main branch should contain reviewed
and reasonably stable project changes.

### Commit Message Convention

Examples:

- docs: add business requirements
- docs: define system architecture
- chore: configure project environment
- feat: implement CSV ingestion
- feat: create PostgreSQL schema
- feat: add data validation rules
- feat: implement skill extraction
- test: add ingestion unit tests
- fix: correct duplicate detection
- refactor: improve transformation logic
- ci: configure automated tests

### Release Strategy

| Release | Description |
|---|---|
| v1.0.0 | Data Analytics and Business Intelligence |
| v2.0.0 | Data Engineering and Automation |
| v3.0.0 | AI and Career Intelligence |

---

## 40. Definition of Done

A development task shall be considered completed
when applicable conditions are satisfied:

- Required functionality is implemented.
- Code is readable and maintainable.
- Relevant tests are available.
- Critical tests pass.
- Data integrity is preserved.
- Error handling is implemented.
- Security requirements are addressed.
- Documentation is updated.
- Changes are reviewed.
- Changes are committed to Git.
- Supporting evidence is recorded.

Planning completion and implementation completion
shall be tracked separately.

---

## 41. Development Risk Management

| Risk | Mitigation |
|---|---|
| Suitable dataset unavailable | Evaluate approved alternatives |
| Dataset license restrictions | Verify permissions before ingestion |
| Retention expiry or restricted derived data | Verify deletion feasibility, track deadlines, rebuild or remove affected outputs and test cleanup |
| Missing job descriptions | Select suitable datasets |
| Incomplete remote eligibility | Preserve unknown classifications |
| Database design changes | Use version-controlled schema changes |
| Learning complexity | Implement one component at a time |
| Hardware limitations | Use smaller development datasets |
| API access unavailable | Maintain file-based ingestion |
| Airflow compatibility issues | Select compatible software versions |
| Dependency conflicts | Maintain reproducible environments |
| Incorrect skill extraction | Evaluate against labeled data |
| AI hallucinations | Ground and validate recommendations |
| Unexpected service costs | Require approval before paid usage |
| Credential exposure | Review Git contents and scan secrets |
| Scope expansion | Prioritize version-specific deliverables |

---

## 42. Project Progress Register

| Phase | Activity | Status |
|---|---|---|
| 1 | GitHub Repository Setup | Completed |
| 2 | Project Directory Structure | Completed |
| 3 | Project Documentation | Completed |
| 4 | Documentation and Repository Review | In Progress |
| 5 | Development Environment Setup | Not Started |
| 6 | Dataset Research and Selection | Not Started |
| 7 | Data Profiling | Not Started |
| 8 | PostgreSQL Database Development | Not Started |
| 9 | Data Ingestion | Not Started |
| 10 | Data Validation | Not Started |
| 11 | Data Cleaning and Transformation | Not Started |
| 12 | Technical Skill Extraction | Not Started |
| 13 | Curated Database Loading | Not Started |
| 14 | SQL Business Analysis | Not Started |
| 15 | Exploratory Data Analysis | Not Started |
| 16 | Power BI Dashboard Development | Not Started |
| 17 | V1 Testing and Evaluation | Not Started |
| 18 | V1 Release | Not Started |
| 19 | API Integration | Not Started |
| 20 | Docker Implementation | Not Started |
| 21 | Apache Airflow Implementation | Not Started |
| 22 | Historical Data Engineering | Not Started |
| 23 | Monitoring and Recovery | Not Started |
| 24 | V2 Testing and Release | Not Started |
| 25 | NLP Skill Extraction | Not Started |
| 26 | Skill Gap Analysis | Not Started |
| 27 | Generative AI Integration | Not Started |
| 28 | Streamlit Application | Not Started |
| 29 | CI/CD Implementation | Not Started |
| 30 | Deployment and Final Release | Not Started |

Progress shall be updated after each
development phase is validated.

Current checkpoint: Phase 4 review. Phase 5 is the next implementation phase after the approved planning commit and push. No technical implementation or release has been verified. The 52 detailed success criteria are proposed targets; evaluate applicable criteria and separately test requirements not directly mapped in the Success Criteria document.

---

## 43. Final Project Deliverables

- Public GitHub repository.
- Complete project documentation.
- PostgreSQL database schema.
- Approved or synthetic sample datasets.
- Python ingestion modules.
- Data validation modules.
- Data transformation modules.
- Technical skill extraction modules.
- SQL analytical queries.
- Analytical SQL views.
- Exploratory data analysis notebooks.
- Power BI dashboards.
- Automated API ingestion.
- Docker configuration.
- Apache Airflow pipelines.
- Historical job market analysis.
- Pipeline monitoring reports.
- NLP evaluation reports.
- Skill gap analysis.
- AI recommendation engine.
- Streamlit application.
- Automated testing framework.
- CI/CD workflows.
- Deployment documentation.
- Project demonstration.
- Final success criteria evaluation.

---

## 44. Future Enhancements

The following enhancements may be considered
after completing the core development versions:

- Retrieval-Augmented Generation.
- Vector databases.
- Semantic job search.
- Advanced skill recommendation models.
- Job market forecasting.
- MLflow experiment tracking.
- Prometheus monitoring.
- Grafana dashboards.
- Cloud deployment.
- Advanced data lineage tools.
- Additional international data sources.
- Additional occupational categories.

Future enhancements are outside the mandatory
initial release scope unless formally approved.

---

## 45. Change Management

Significant roadmap changes shall document:

- Affected development phase.
- Previous implementation plan.
- Revised implementation plan.
- Reason for change.
- Business impact.
- Technical impact.
- Dependency impact.
- Estimated effort.
- Revised acceptance criteria.

The roadmap shall be updated as implementation
progresses and technical findings become available.

---

## 46. Conclusion

The development roadmap establishes a structured
implementation strategy for the AI Job Market
Intelligence platform.

The project will begin with core analytics
capabilities using Python, SQL, PostgreSQL
and Power BI.

Subsequent versions will introduce automated
data engineering, Apache Airflow, Docker,
Natural Language Processing, Generative AI
and interactive application development.

Each development phase will be implemented,
tested, documented and version-controlled
before dependent functionality is introduced.

The project will prioritize analytical accuracy,
data quality, responsible data usage, security,
reproducibility and practical business value.

---

Author: Raavi Navyasri

# Non-Functional Requirements Document (NFRD)

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Domain | Recruitment and Job Market Analytics |
| Document Type | Non-Functional Requirements Document |
| Document Status | Draft |
| Development Status | In Development |
| Repository Visibility | Public |

---

## 2. Purpose

This document defines the non-functional requirements
of the AI Job Market Intelligence platform.

It establishes system quality expectations related to
performance, security, reliability, scalability,
maintainability, usability, data integrity, portability
and operational efficiency.

These requirements will guide system architecture,
implementation, testing, deployment and maintenance.

---

## 3. Reference Documents

- Business Requirements Document (BRD)
- Project Scope Document
- Functional Requirements Document (FRD)
- Success Criteria Document
- System Architecture Document
- Data Dictionary
- Development Roadmap

---

## 4. Non-Functional Requirement Categories

| Category | Description |
|---|---|
| Performance | System response and processing efficiency |
| Scalability | Ability to handle increasing data volumes |
| Reliability | Consistent and dependable system operation |
| Availability | Accessibility of system components |
| Security | Protection of credentials and system resources |
| Privacy | Responsible handling of information |
| Data Integrity | Accuracy and consistency of stored data |
| Maintainability | Ease of modifying and maintaining code |
| Usability | Ease of understanding and using the system |
| Portability | Ability to execute across environments |
| Interoperability | Communication between system components |
| Observability | Logging, monitoring and diagnostics |
| Recoverability | Recovery from failures and data loss |
| Reproducibility | Consistent and repeatable execution |
| Compliance | Responsible and permitted data usage |
| AI Governance | Responsible AI-generated recommendations |
| Cost Efficiency | Efficient use of infrastructure and resources |

---

## 5. Requirement Classification

### 5.1 Priority Levels

| Priority | Description |
|---|---|
| Critical | Essential for secure and correct operation |
| High | Required for the corresponding development version |
| Medium | Important system quality improvement |
| Low | Optional future enhancement |

### 5.2 Development Versions

| Version | Description |
|---|---|
| V1 | Data Analytics and Business Intelligence |
| V2 | Data Engineering and Automation |
| V3 | Artificial Intelligence and Web Application |

---

## 6. Performance Requirements

### NFR-01: Data Processing Performance

**Priority:** High

**Version:** V1, V2

The system shall process job market datasets efficiently
without unnecessary computational overhead.

**Requirements:**

- Use efficient Python data processing operations.
- Avoid unnecessary row-by-row processing.
- Optimize data cleaning and transformation.
- Measure processing execution time.
- Monitor memory consumption.

**Proposed Acceptance Criteria:**

- Process 10,000 job records within 60 seconds,
  excluding external data collection.
- Record processing time and dataset size.
- Document hardware specifications used for testing.

---

### NFR-02: Database Query Performance

**Priority:** High

**Version:** V1

The PostgreSQL database shall support efficient
analytical queries.

**Requirements:**

- Use appropriate database indexes.
- Optimize SQL joins.
- Avoid unnecessary full-table scans.
- Use efficient aggregation queries.
- Review execution plans where required.

**Proposed Acceptance Criteria:**

- Standard analytical queries execute within
  3 seconds on a benchmark dataset of 10,000 jobs.
- Complex queries are reviewed using EXPLAIN ANALYZE.
- Query performance results are documented.

---

### NFR-03: Power BI Dashboard Performance

**Priority:** High

**Version:** V1

Power BI dashboards shall provide responsive
analytical interactions.

**Requirements:**

- Use efficient data models.
- Optimize DAX measures.
- Avoid unnecessary calculated columns.
- Reduce redundant data.
- Use appropriate relationships.
- Limit unnecessary visual complexity.

**Proposed Acceptance Criteria:**

- Standard dashboard filter interactions complete
  within 5 seconds on the benchmark dataset.
- Dashboard refresh time is measured.
- Performance bottlenecks are documented.

---

### NFR-04: Application Response Time

**Priority:** Medium

**Version:** V3

The Streamlit application shall provide reasonable
response times for standard user interactions.

**Proposed Acceptance Criteria:**

- Standard analytical filters respond within
  5 seconds under local test conditions.
- Long-running operations display progress information.
- External AI response times are measured separately.
- Application errors are handled gracefully.

---

## 7. Scalability Requirements

### NFR-05: Data Volume Scalability

**Priority:** High

**Version:** V1, V2

The system shall support increasing volumes of
job market data.

**Proposed Benchmark Levels:**

| Level | Job Records |
|---|---:|
| Initial development | 1,000 |
| Functional testing | 10,000 |
| Intermediate scalability testing | 50,000 |
| Extended scalability testing | 100,000 |

**Requirements:**

- Support incremental data loading.
- Use efficient database schemas.
- Avoid unnecessary duplication.
- Use batch processing where appropriate.
- Evaluate performance as data volume increases.

**Acceptance Criteria:**

- The system supports the initial benchmark datasets.
- Processing performance is measured at each tested level.
- Resource limitations are documented.

---

### NFR-06: Modular Scalability

**Priority:** High

**Version:** V1, V2, V3

The system architecture shall allow new functionality
to be introduced without major changes to existing
components.

**Requirements:**

- Separate ingestion and transformation modules.
- Separate analytical and AI components.
- Maintain reusable configurations.
- Support additional job roles.
- Support additional technical skills.
- Support additional permitted data sources.

**Acceptance Criteria:**

- New modules can be integrated independently.
- Existing functionality remains operational.
- Integration changes are documented.

---

### NFR-07: Pipeline Scalability

**Priority:** Medium

**Version:** V2

Automated data pipelines shall support increasing
data collection and processing requirements.

**Requirements:**

- Configurable batch sizes.
- Incremental ingestion.
- Configurable task concurrency.
- Efficient task dependencies.
- Resource-aware scheduling.

**Acceptance Criteria:**

- Pipeline configurations can be modified.
- Increasing data volumes do not cause silent data loss.
- Resource bottlenecks are identified.

---

## 8. Reliability Requirements

### NFR-08: Pipeline Reliability

**Priority:** Critical

**Version:** V2

Automated workflows shall execute consistently
under supported operating conditions.

**Proposed Acceptance Criteria:**

- At least 95% successful scheduled executions
  during a defined test period.
- Failed executions are recorded.
- Retry mechanisms are configurable.
- Failure reasons are traceable.

The target will be evaluated using a documented
number of scheduled pipeline runs.

---

### NFR-09: Error Handling

**Priority:** Critical

**Version:** V1, V2, V3

The system shall handle expected failures without
uncontrolled termination or silent data corruption.

**Expected Failure Scenarios:**

- Missing input files.
- Unsupported file formats.
- Invalid records.
- Database connection failures.
- API connection failures.
- Network interruptions.
- Missing configuration values.
- AI service failures.

**Acceptance Criteria:**

- Expected errors produce meaningful messages.
- Failures are logged.
- Invalid records are handled appropriately.
- Existing valid data is protected.

---

### NFR-10: Idempotent Processing

**Priority:** Critical

**Version:** V1, V2

Repeated execution of the same ingestion or
processing operation shall not create unintended
duplicate records.

**Requirements:**

- Unique record identifiers.
- Database uniqueness constraints.
- Duplicate detection.
- Controlled insert and update operations.
- Traceable ingestion batches.

**Acceptance Criteria:**

- Reprocessing the same dataset does not increase
  the number of distinct curated job records.
- Repeated executions produce consistent results.
- Duplicate handling is documented.

---

### NFR-11: Transaction Reliability

**Priority:** High

**Version:** V1, V2

Database operations shall maintain consistency
during successful and failed transactions.

**Requirements:**

- Use database transactions.
- Roll back failed operations.
- Enforce database constraints.
- Avoid incomplete curated records.

**Acceptance Criteria:**

- Failed transactions do not leave unintended
  partial database updates.
- Transaction failures are recorded.

---

## 9. Availability Requirements

### NFR-12: Local Service Availability

**Priority:** High

**Version:** V1, V2, V3

**Description:**

Required system components shall remain accessible
during supported local development, execution,
testing and demonstration.

Availability requirements shall apply only to the
components introduced in the applicable development
version.

**Component Availability Matrix:**

| Component | V1 | V2 | V3 |
|---|---|---|---|
| Python processing environment | Required | Required | Required |
| PostgreSQL database | Required | Required | Required |
| Power BI Desktop | Required | Required | Required |
| Docker environment | Not Required | Required | Required |
| Apache Airflow services | Not Required | Required | Required |
| NLP processing components | Not Required | Not Required | Required |
| Streamlit application | Not Required | Not Required | Required |
| External Generative AI services | Not Required | Not Required | Conditional |

**Availability Requirements:**

- Required components shall start successfully.
- Component dependencies shall be documented.
- Service connectivity shall be verified.
- Required components shall be accessible during
  their supported execution periods.
- Service failures shall be identifiable through
  logs, status checks or health checks.
- Recovery procedures shall be documented for
  applicable services.
- Failure of an optional external AI service shall
  not prevent access to existing analytical results.

**Acceptance Criteria:**

- All required components for the applicable
  development version start successfully.
- PostgreSQL connectivity is verified.
- Python processing scripts execute successfully.
- Power BI can access the required analytical data.
- Docker and Airflow services pass applicable
  availability checks from V2 onward.
- NLP components and the Streamlit application
  pass applicable availability checks in V3.
- Service dependencies and recovery procedures
  are documented.
- Service failures can be identified and reported.

**Verification Methods:**

- Component startup testing.
- Database connectivity testing.
- Application accessibility testing.
- Service health checks.
- Integration testing.
- Log inspection.
- Recovery testing.

**Limitations:**

- No production uptime SLA is defined for the
  initial local proof of concept.
- Continuous 24-hour service availability is
  not required for local development.
- External service availability depends on the
  respective service provider.
- Production availability targets shall be defined
  separately if cloud deployment is approved.

---

### NFR-13: Graceful Service Degradation

**Priority:** Medium

**Version:** V2, V3

Failure of an optional external service shall not
unnecessarily prevent access to existing analytical
results.

**Acceptance Criteria:**

- Existing stored data remains accessible when
  external collection services are unavailable.
- AI service failures do not prevent core analytics.
- Users receive meaningful status messages.

---

## 10. Security Requirements

### NFR-14: Credential Management

**Priority:** Critical

**Version:** V1, V2, V3

Sensitive credentials shall not be hardcoded
in source code or public documentation.

**Sensitive Information Includes:**

- Database passwords.
- API keys.
- Authentication tokens.
- AI service credentials.
- Cloud access credentials.
- Private connection strings.

**Requirements:**

- Use environment variables.
- Maintain a local .env file.
- Maintain a safe .env.example template.
- Exclude credentials from Git tracking.
- Use GitHub Secrets for CI/CD where required.

**Acceptance Criteria:**

- No real credentials exist in committed files.
- Configuration templates contain placeholders only.
- Repository contents are reviewed before publishing.

---

### NFR-15: Public Repository Security

**Priority:** Critical

**Version:** V1, V2, V3

The public GitHub repository shall not expose
confidential or restricted information.

**Requirements:**

- Maintain appropriate .gitignore rules.
- Exclude restricted datasets.
- Exclude database backups.
- Exclude private logs.
- Review staged files before committing.
- Check notebook outputs for sensitive information.
- Review Power BI files for embedded restricted data.
- Review screenshots before publishing.

**Acceptance Criteria:**

- Public files contain no confidential employer data.
- Public files contain no restricted source datasets.
- No active secrets are present in repository history.
- Any exposed credentials are revoked and rotated.

---

### NFR-16: Database Access Security

**Priority:** Critical

**Version:** V1, V2

Database access shall follow the principle
of least privilege.

**Requirements:**

- Use dedicated database users.
- Restrict unnecessary administrative privileges.
- Use password authentication.
- Restrict unnecessary network exposure.
- Use parameterized SQL queries.
- Separate read-only and write permissions where practical.

**Acceptance Criteria:**

- Application users have only required privileges.
- Unauthorized database operations are rejected.
- Database credentials are securely configured.

---

### NFR-17: API Security

**Priority:** High

**Version:** V2, V3

External API integrations shall use secure
communication and authentication mechanisms.

**Requirements:**

- Use HTTPS where supported.
- Protect API credentials.
- Respect API rate limits.
- Configure request timeouts.
- Validate API responses.
- Avoid logging authentication headers.

**Acceptance Criteria:**

- API credentials are not exposed.
- Invalid API responses are handled safely.
- Request failures are recorded.

---

### NFR-18: Dependency Security

**Priority:** High

**Version:** V1, V2, V3

Third-party libraries and dependencies shall
be managed responsibly.

**Requirements:**

- Maintain dependency specifications.
- Use supported library versions.
- Review known dependency vulnerabilities.
- Avoid unnecessary dependencies.
- Document significant dependency updates.

**Acceptance Criteria:**

- Required dependencies are documented.
- Dependency security checks are performed.
- Identified critical vulnerabilities are addressed
  or explicitly documented before release.

---

### NFR-19: Input Validation

**Priority:** Critical

**Version:** V1, V2, V3

The system shall validate external inputs before
processing or storing them.

**Requirements:**

- Validate file types.
- Validate required fields.
- Validate input data types.
- Use parameterized database operations.
- Validate application user inputs.
- Apply configurable file size limits.

**Acceptance Criteria:**

- Unsupported inputs are rejected.
- Invalid inputs do not corrupt stored data.
- SQL injection attempts are prevented through
  parameterized queries.

---

## 11. Privacy Requirements

### NFR-20: Data Minimization

**Priority:** Critical

**Version:** V1, V2, V3

The system shall collect only information required
for job market analysis.

**Requirements:**

- Avoid collecting personal contact details.
- Avoid collecting candidate resumes.
- Avoid collecting unnecessary personal identifiers.
- Focus on job posting and skill-related information.

**Acceptance Criteria:**

- Collected fields support documented project objectives.
- Unnecessary personal information is excluded.

---

### NFR-21: User Input Privacy

**Priority:** High

**Version:** V3

User-provided skills and career preferences shall
be handled responsibly.

**Requirements:**

- Do not require unnecessary personal information.
- Avoid storing user inputs by default.
- Do not expose user inputs in public logs.
- Do not transmit restricted information to AI services.

**Acceptance Criteria:**

- Skill gap analysis works without personal identifiers.
- User inputs are not unintentionally persisted.
- Data handling behavior is documented.

---

## 12. Data Integrity Requirements

### NFR-22: Data Completeness

**Priority:** Critical

**Version:** V1, V2

The system shall maintain measurable data completeness.

**Proposed Acceptance Criteria:**

- Mandatory field completeness is at least 95%
  in the incoming benchmark dataset.
- Accepted curated records contain all mandatory fields.
- Missing optional fields are reported.
- Invalid records are rejected or quarantined.

Completeness shall be measured before and after
validation to avoid misleading quality results.

---

### NFR-23: Data Uniqueness

**Priority:** Critical

**Version:** V1, V2

The system shall minimize duplicate job records.

**Proposed Acceptance Criteria:**

- Exact duplicates are prevented in curated data.
- Residual duplicate rate is less than 1%
  on an evaluated sample.
- Suspected duplicates are documented.
- Repeated job observations are not counted as
  separate vacancies without justification.

---

### NFR-24: Referential Integrity

**Priority:** Critical

**Version:** V1

Relationships between database entities shall
remain consistent.

**Requirements:**

- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- Appropriate NOT NULL constraints.
- Controlled relationship updates.

**Acceptance Criteria:**

- Invalid foreign key references are rejected.
- Duplicate job-to-skill relationships are prevented.
- Database integrity checks pass.

---

### NFR-25: Data Traceability

**Priority:** High

**Version:** V1, V2

Curated job records shall be traceable to their
original data sources.

**Required Metadata:**

- Source identifier.
- Source record identifier, where available.
- Ingestion timestamp.
- Processing timestamp.
- Ingestion batch identifier.
- Transformation version.

**Acceptance Criteria:**

- Curated records can be traced to source records
  where retention is permitted.
- Transformation rules are documented.
- Data lineage information is available.

---

### NFR-26: Analytical Consistency

**Priority:** Critical

**Version:** V1, V2, V3

Analytical results shall remain consistent across
SQL, Python, Power BI and Streamlit.

**Acceptance Criteria:**

- Equivalent KPI calculations produce matching
  results under equivalent filters.
- Job counts use consistent distinct identifiers.
- Percentage calculations use documented denominators.
- Salary comparisons use compatible units.
- Unknown values are handled consistently.

---

### NFR-27: Data Freshness

**Priority:** High

**Version:** V2

The system shall communicate the freshness of
available job market information.

**Requirements:**

- Track job posting dates.
- Track collection timestamps.
- Track successful pipeline execution times.
- Display dashboard refresh dates.
- Identify outdated data where possible.

**Acceptance Criteria:**

- Latest successful refresh information is available.
- Historical and current observations are distinguishable.
- Stale data is not presented as verified live availability.

---

## 13. Maintainability Requirements

### NFR-28: Modular Code Structure

**Priority:** High

**Version:** V1, V2, V3

The source code shall follow a modular architecture.

**Expected Modules:**

- Data ingestion.
- Data preprocessing.
- Data validation.
- Data analysis.
- NLP processing.
- Recommendation generation.
- Database operations.
- Application components.

**Acceptance Criteria:**

- Components have clearly defined responsibilities.
- Common functionality is reusable.
- Business logic is separated from presentation logic.

---

### NFR-29: Coding Standards

**Priority:** High

**Version:** V1, V2, V3

The project shall maintain consistent coding practices.

**Requirements:**

- Follow Python PEP 8 guidelines.
- Use meaningful variable and function names.
- Maintain consistent SQL formatting.
- Use docstrings for important functions.
- Avoid unnecessary code duplication.
- Maintain readable and understandable code.

**Acceptance Criteria:**

- Code is reviewed for readability.
- Naming conventions are consistent.
- Automated linting is introduced where appropriate.

---

### NFR-30: Configuration Management

**Priority:** High

**Version:** V1, V2, V3

System configuration shall be separated from
application logic.

**Configuration Examples:**

- Database connection settings.
- Input file paths.
- Data source settings.
- Skill dictionaries.
- Validation thresholds.
- Pipeline schedules.
- AI model settings.

**Acceptance Criteria:**

- Configuration changes do not require unnecessary
  source code modifications.
- Configuration templates are documented.
- Sensitive configuration remains outside Git.

---

### NFR-31: Testability

**Priority:** High

**Version:** V1, V2, V3

System components shall be designed to support
automated testing.

**Requirements:**

- Independently testable functions.
- Controlled test datasets.
- Predictable processing outputs.
- Unit and integration testing.
- Reproducible test execution.

**Proposed Acceptance Criteria:**

- Critical ingestion and validation tests pass.
- Critical transformation tests pass.
- Critical database tests pass.
- Target code coverage of at least 80% for
  core Python processing modules.

---

### NFR-32: Documentation Quality

**Priority:** High

**Version:** V1, V2, V3

Project documentation shall remain accurate
and consistent with implemented functionality.

**Requirements:**

- Maintain architecture documentation.
- Maintain installation instructions.
- Maintain execution instructions.
- Maintain database documentation.
- Maintain data source documentation.
- Maintain known limitations.
- Document significant design decisions.

**Acceptance Criteria:**

- A new developer can follow documented setup steps.
- Planned and implemented features are distinguishable.
- Documentation is updated with significant changes.

---

## 14. Usability Requirements

### NFR-33: Dashboard Usability

**Priority:** High

**Version:** V1

Power BI dashboards shall communicate analytical
information clearly.

**Requirements:**

- Meaningful dashboard titles.
- Consistent visual formatting.
- Clearly labeled KPIs.
- Appropriate chart selection.
- Understandable filters and slicers.
- Consistent date and number formatting.
- Visible data limitations.

**Acceptance Criteria:**

- Users can identify major job market insights.
- Dashboard filters are understandable.
- KPI definitions are documented.
- Visualizations avoid misleading representations.

---

### NFR-34: Application Usability

**Priority:** High

**Version:** V3

The Streamlit application shall provide a simple
and understandable user experience.

**Requirements:**

- Clear navigation.
- Meaningful input labels.
- Consistent page layouts.
- Understandable error messages.
- Empty result handling.
- Clear analytical explanations.

**Acceptance Criteria:**

- Users can navigate between application pages.
- Users can select roles and technical skills.
- Users can understand generated recommendations.

---

### NFR-35: Accessibility

**Priority:** Medium

**Version:** V1, V3

Dashboards and application interfaces shall
consider basic accessibility practices.

**Requirements:**

- Readable font sizes.
- Appropriate color contrast.
- Clear chart labels.
- Avoid using color alone to communicate meaning.
- Meaningful navigation labels.

**Acceptance Criteria:**

- Important information remains understandable
  without relying exclusively on color.
- Dashboard text is readable.
- Interface accessibility limitations are documented.

---

## 15. Portability Requirements

### NFR-36: Development Environment Portability

**Priority:** High

**Version:** V1, V2, V3

The project shall support reproducible execution
within its documented development environments.

**Supported Environment:**

- Windows.
- WSL2 Ubuntu.
- VS Code.
- Python.
- PostgreSQL.
- Docker.

Power BI Desktop will run on Windows.

**Acceptance Criteria:**

- Python components execute in the documented environment.
- Required environment setup is documented.
- Platform-specific limitations are identified.

---

### NFR-37: Container Portability

**Priority:** High

**Version:** V2, V3

Selected system components shall support
container-based execution.

**Requirements:**

- Document Docker configurations.
- Use compatible container images.
- Configure service networking.
- Use persistent volumes where required.
- Supply configuration through environment variables.

**Acceptance Criteria:**

- Required containers can be recreated.
- Service dependencies start correctly.
- Persistent data survives normal container restarts.

---

## 16. Interoperability Requirements

### NFR-38: Component Integration

**Priority:** High

**Version:** V1, V2, V3

System components shall communicate through
documented interfaces.

**Integration Scope:**

- Python and PostgreSQL.
- PostgreSQL and Power BI.
- Airflow and Python processing modules.
- Airflow and PostgreSQL.
- Streamlit and analytical data.
- Recommendation modules and AI services.

**Acceptance Criteria:**

- Required component integrations function correctly.
- Connection configurations are documented.
- Integration failures are traceable.

---

### NFR-39: Data Format Compatibility

**Priority:** High

**Version:** V1, V2

The system shall support commonly used
structured data formats.

**Supported Formats:**

- CSV.
- Excel.
- JSON for permitted API responses.
- PostgreSQL relational tables.

**Acceptance Criteria:**

- Supported data formats can be processed.
- Unsupported formats produce meaningful errors.
- Format-specific limitations are documented.

---

## 17. Observability Requirements

### NFR-40: Application Logging

**Priority:** High

**Version:** V1, V2, V3

The system shall generate meaningful execution logs.

**Required Log Information:**

- Execution timestamp.
- Module name.
- Execution status.
- Number of processed records.
- Validation failures.
- Error messages.
- Processing duration.

**Acceptance Criteria:**

- Important execution events are recorded.
- Errors are traceable.
- Logs do not expose credentials.
- Restricted data is excluded from public logs.

---

### NFR-41: Pipeline Monitoring

**Priority:** High

**Version:** V2

Automated pipelines shall provide visibility into
workflow execution.

**Monitoring Metrics:**

- DAG execution status.
- Task execution status.
- Pipeline duration.
- Successful execution count.
- Failed execution count.
- Retry count.
- Records processed.
- Data quality failures.

**Acceptance Criteria:**

- Pipeline execution status is visible in Airflow.
- Failed tasks can be identified.
- Execution history is available.

---

### NFR-42: Data Quality Monitoring

**Priority:** High

**Version:** V2

The system shall monitor important data quality
indicators during automated processing.

**Monitoring Metrics:**

- Record count.
- Missing mandatory fields.
- Duplicate rate.
- Invalid record count.
- Schema changes.
- Data completeness.
- Data freshness.

**Acceptance Criteria:**

- Quality metrics are generated for each processing batch.
- Threshold violations are recorded.
- Critical validation failures prevent invalid curated loads.

---

## 18. Recoverability Requirements

### NFR-43: Database Backup and Recovery

**Priority:** High

**Version:** V2

The system shall support database backup
and recovery procedures.

**Requirements:**

- Document PostgreSQL backup procedures.
- Document database restoration procedures.
- Protect backup files.
- Exclude backups from public Git tracking.
- Validate restoration using permitted test data.

**Acceptance Criteria:**

- A test database can be backed up.
- A backup can be restored successfully.
- Restored data passes integrity checks.

---

### NFR-44: Pipeline Recovery

**Priority:** High

**Version:** V2

Failed processing workflows shall support
controlled recovery.

**Requirements:**

- Configurable retries.
- Failed task identification.
- Controlled task reruns.
- Idempotent processing.
- Transaction rollback where applicable.

**Acceptance Criteria:**

- Failed workflows can be rerun.
- Recovery does not create unintended duplicates.
- Recovery procedures are documented.

---

## 19. Reproducibility Requirements

### NFR-45: Dependency Reproducibility

**Priority:** High

**Version:** V1, V2, V3

The project shall maintain reproducible
software dependencies.

**Requirements:**

- Maintain requirements.txt or equivalent dependency files.
- Document supported Python versions.
- Record tested dependency versions.
- Document PostgreSQL versions.
- Document Docker and Airflow versions.

**Acceptance Criteria:**

- Required dependencies can be installed.
- A clean environment can execute documented workflows.
- Version compatibility issues are documented.

---

### NFR-46: Version Control

**Priority:** Critical

**Version:** V1, V2, V3

Project source code and documentation shall
be maintained using Git and GitHub.

**Requirements:**

- Meaningful commit messages.
- Incremental commits.
- Version-controlled source code.
- Version-controlled documentation.
- Safe configuration templates.
- Release tags for completed project versions.

**Acceptance Criteria:**

- Significant project changes are traceable.
- Previous code versions can be reviewed.
- Restricted information is excluded from commits.

---

### NFR-47: Analytical Reproducibility

**Priority:** High

**Version:** V1, V2, V3

Analytical results shall be reproducible using
the same data and processing configuration.

**Requirements:**

- Record dataset versions or fingerprints.
- Maintain transformation rules.
- Maintain skill dictionary versions.
- Document analytical calculations.
- Maintain reproducible notebooks.

**Acceptance Criteria:**

- Repeated execution produces consistent results
  for deterministic processing.
- SQL and Python results can be independently validated.
- Changes in data or configuration are traceable.

---

## 20. Compliance and Responsible Data Usage

### NFR-48: Data Source Compliance

**Priority:** Critical

**Version:** V1, V2, V3

Data collection and usage shall comply with
applicable source permissions and restrictions.

**Requirements:**

- Review dataset licenses.
- Review API terms of use.
- Respect collection restrictions.
- Respect API rate limits.
- Respect retention restrictions.
- Document redistribution permissions.
- Avoid unauthorized scraping.

**Acceptance Criteria:**

- Every active data source has documented usage conditions.
- Restricted sources are excluded.
- Public redistribution occurs only when permitted.

---

### NFR-49: Public Dataset Governance

**Priority:** Critical

**Version:** V1, V2, V3

Datasets published in the public repository
shall have appropriate sharing permissions.

**Requirements:**

- Use synthetic sample datasets where appropriate.
- Document dataset origin.
- Document applicable dataset licenses.
- Exclude restricted raw and processed datasets.
- Review derived outputs for redistribution restrictions.

**Acceptance Criteria:**

- Published sample data is permitted for redistribution.
- Dataset attribution is provided where required.
- Confidential employer or client data is excluded.

The repository's software license does not automatically
grant redistribution rights for third-party datasets.

---

## 21. AI Governance Requirements

### NFR-50: Skill Extraction Quality

**Priority:** High

**Version:** V3

The NLP skill extraction component shall
be evaluated using labeled job descriptions.

**Evaluation Metrics:**

- Precision.
- Recall.
- F1-score.
- False positive rate.
- False negative rate.

**Proposed Acceptance Criteria:**

- Skill extraction micro-averaged F1-score
  is at least 85% on held-out labeled test data.
- Results are compared with the keyword-based baseline.
- Common extraction errors are documented.
- Test data is kept separate from model development data.

---

### NFR-51: AI Recommendation Grounding

**Priority:** Critical

**Version:** V3

AI-generated recommendations shall be grounded
in available analytical evidence.

**Requirements:**

- Use validated analytical results as context.
- Use observed skill demand.
- Use selected job role requirements.
- Avoid fabricated job market statistics.
- Avoid unsupported employment claims.
- Communicate relevant uncertainty.

**Acceptance Criteria:**

- Quantitative claims are traceable to analytical results.
- Recommendations are relevant to the selected role.
- Unsupported recommendations are identified during testing.

---

### NFR-52: AI Explainability

**Priority:** High

**Version:** V3

The recommendation system shall provide
understandable explanations.

**Requirements:**

- Explain why a skill is recommended.
- Display observed skill demand.
- Identify matching and missing skills.
- Explain relevant data limitations.
- Distinguish analytical findings from AI suggestions.

**Acceptance Criteria:**

- Recommendations include supporting explanations.
- Users can understand the basis of skill priorities.
- Recommendations do not guarantee employment outcomes.

---

### NFR-53: Responsible AI and Bias Awareness

**Priority:** High

**Version:** V3

The system shall recognize limitations and potential
biases in job market datasets and AI outputs.

**Requirements:**

- Document geographic coverage limitations.
- Document source coverage limitations.
- Avoid presenting sampled data as the entire job market.
- Avoid discriminatory career recommendations.
- Avoid inferring sensitive personal characteristics.
- Evaluate recommendation relevance.

**Acceptance Criteria:**

- Dataset limitations are visible.
- Recommendations are based on job-related skills.
- Unsupported generalizations are avoided.

---

### NFR-54: AI Input and Output Security

**Priority:** Critical

**Version:** V3

The AI component shall treat external job descriptions
and user inputs as untrusted content.

**Requirements:**

- Separate system instructions from external content.
- Treat job descriptions as data rather than instructions.
- Validate generated outputs.
- Prevent unauthorized tool execution.
- Avoid exposing system credentials.
- Avoid sending restricted data to external AI services.

**Acceptance Criteria:**

- Malicious instructions embedded in job descriptions
  do not trigger unauthorized actions.
- AI-generated outputs are validated.
- Restricted information is not exposed.

---

## 22. Cost and Resource Efficiency

### NFR-55: Infrastructure Cost Efficiency

**Priority:** High

**Version:** V1, V2, V3

The project shall prioritize affordable
development infrastructure.

**Requirements:**

- Use local development resources initially.
- Prefer open-source tools where suitable.
- Avoid unnecessary cloud services.
- Monitor external API usage.
- Obtain approval before introducing paid services.

**Acceptance Criteria:**

- Core V1 development can run locally.
- External service costs are documented.
- Paid infrastructure is not introduced without approval.

---

### NFR-56: Resource Utilization

**Priority:** Medium

**Version:** V1, V2, V3

System components shall use available computing
resources efficiently.

**Monitoring Areas:**

- CPU utilization.
- Memory utilization.
- Database storage.
- Container resource consumption.
- Processing duration.

**Acceptance Criteria:**

- Resource usage is measured during benchmark tests.
- Unnecessary background services are minimized.
- Resource constraints are documented.
- Processing configurations can be adjusted.

---

## 23. Non-Functional Requirements Summary

| Category | Requirement IDs | Count |
|---|---|---:|
| Performance | NFR-01 to NFR-04 | 4 |
| Scalability | NFR-05 to NFR-07 | 3 |
| Reliability | NFR-08 to NFR-11 | 4 |
| Availability | NFR-12 to NFR-13 | 2 |
| Security | NFR-14 to NFR-19 | 6 |
| Privacy | NFR-20 to NFR-21 | 2 |
| Data Integrity | NFR-22 to NFR-27 | 6 |
| Maintainability | NFR-28 to NFR-32 | 5 |
| Usability | NFR-33 to NFR-35 | 3 |
| Portability | NFR-36 to NFR-37 | 2 |
| Interoperability | NFR-38 to NFR-39 | 2 |
| Observability | NFR-40 to NFR-42 | 3 |
| Recoverability | NFR-43 to NFR-44 | 2 |
| Reproducibility | NFR-45 to NFR-47 | 3 |
| Compliance | NFR-48 to NFR-49 | 2 |
| AI Governance | NFR-50 to NFR-54 | 5 |
| Cost Efficiency | NFR-55 to NFR-56 | 2 |
| Total | NFR-01 to NFR-56 | 56 |

---

## 24. Proposed Performance and Quality Benchmarks

| Metric | Proposed Target |
|---|---|
| Initial dataset | 1,000 job records |
| Functional benchmark dataset | 10,000 job records |
| Extended scalability benchmark | 100,000 job records |
| Processing time for 10,000 records | Within 60 seconds |
| Standard SQL query response | Within 3 seconds |
| Standard Power BI filter response | Within 5 seconds |
| Standard Streamlit filter response | Within 5 seconds |
| Incoming mandatory field completeness | At least 95% |
| Accepted curated mandatory field completeness | 100% |
| Residual duplicate rate | Less than 1% |
| Pipeline execution success rate | At least 95% |
| NLP skill extraction F1-score | At least 85% |
| Core Python module test coverage | At least 80% |
| Active credentials exposed in Git | Zero |
| Restricted datasets published | Zero |

All numerical benchmarks are proposed targets.

Actual results will depend on dataset characteristics,
hardware specifications, software configurations
and available infrastructure.

Targets will be refined after baseline testing.

---

## 25. Non-Functional Requirements Traceability

| Functional Area | Related Functional Requirements | Related NFRs |
|---|---|---|
| Data Collection | FR-01 to FR-03 | NFR-14, NFR-17, NFR-19, NFR-48 |
| Database Management | FR-04 to FR-06 | NFR-02, NFR-10, NFR-11, NFR-16, NFR-24 |
| Data Validation | FR-07 to FR-10 | NFR-22, NFR-23, NFR-42 |
| Data Transformation | FR-11 to FR-15 | NFR-01, NFR-25, NFR-26 |
| Skill Extraction | FR-16 to FR-18 | NFR-47, NFR-50 |
| SQL Analysis | FR-19 to FR-22 | NFR-02, NFR-26 |
| Python Analysis | FR-23 | NFR-01, NFR-47 |
| Remote Intelligence | FR-24 to FR-26 | NFR-25, NFR-26, NFR-53 |
| Power BI | FR-27 to FR-31 | NFR-03, NFR-26, NFR-33, NFR-35 |
| Pipeline Automation | FR-32 to FR-35 | NFR-07, NFR-08, NFR-41, NFR-44 |
| Skill Gap Analysis | FR-36 to FR-37 | NFR-21, NFR-52, NFR-53 |
| AI Recommendations | FR-38 to FR-39 | NFR-51 to NFR-54 |
| Streamlit Application | FR-40 to FR-41 | NFR-04, NFR-34, NFR-35 |
| Testing and Deployment | FR-42 to FR-44 | NFR-31, NFR-36, NFR-37, NFR-45 |
| Documentation | FR-45 to FR-46 | NFR-32, NFR-46, NFR-47 |

---

## 26. Non-Functional Testing Strategy

| Testing Type | Purpose |
|---|---|
| Performance Testing | Measure processing and response times |
| Scalability Testing | Evaluate increasing data volumes |
| Reliability Testing | Validate consistent execution |
| Security Testing | Identify credential and access risks |
| Data Quality Testing | Validate completeness and uniqueness |
| Integration Testing | Verify component communication |
| Recovery Testing | Validate failure recovery |
| Usability Testing | Evaluate dashboard and application usability |
| Compatibility Testing | Verify supported environments |
| Regression Testing | Identify unintended changes |
| AI Evaluation | Measure extraction and recommendation quality |
| Compliance Review | Verify data usage and publishing permissions |

---

## 27. Requirement Status Definitions

| Status | Description |
|---|---|
| Planned | Requirement defined but not implemented |
| In Development | Implementation in progress |
| Implemented | Required functionality developed |
| In Testing | Requirement undergoing validation |
| Passed | Acceptance criteria satisfied |
| Failed | Acceptance criteria not satisfied |
| Deferred | Requirement postponed |
| Blocked | Requirement depends on unresolved conditions |

All non-functional requirements are initially
classified as Planned.

---

## 28. Assumptions and Dependencies

- Local hardware supports initial development.
- PostgreSQL is available for database operations.
- Python dependencies are compatible.
- Power BI Desktop is available on Windows.
- Docker and Airflow are compatible with WSL2.
- Permitted datasets are available.
- Automated data collection depends on source permissions.
- AI evaluation depends on labeled test data.
- External AI services depend on available access.
- Performance benchmarks depend on hardware and dataset size.

---

## 29. Change Management

Changes to non-functional requirements shall
be documented with:

- Requirement identifier.
- Previous requirement.
- Updated requirement.
- Reason for change.
- Business impact.
- Technical impact.
- Security impact.
- Performance impact.
- Affected development version.
- Updated acceptance criteria.

---

## 30. Conclusion

The Non-Functional Requirements Document defines
the quality standards of the AI Job Market Intelligence
platform.

These requirements support the development of a secure,
reliable, maintainable, scalable and reproducible
analytical solution.

All proposed performance, quality and reliability
targets will be validated during implementation
and testing.

The project will prioritize responsible data usage,
secure development practices, analytical accuracy
and transparent AI-generated recommendations.

---

Author: Raavi Navyasri

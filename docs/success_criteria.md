# Project Success Criteria

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Domain | Recruitment and Job Market Analytics |
| Document Type | Project Success Criteria |
| Document Status | Draft |
| Development Status | In Development |
| Repository Visibility | Public |

---

## 2. Purpose

This document defines the measurable success criteria
for the AI Job Market Intelligence platform.

The success criteria will be used to evaluate business
value, data quality, analytical accuracy, system
performance, pipeline reliability, artificial intelligence
capabilities and project deliverables.

All numerical targets are proposed benchmarks and
must be validated during implementation and testing.

---

## 3. Success Criteria Categories

| Category | Description |
|---|---|
| Business Success | Business value and operational improvement |
| Data Success | Data quality, completeness and consistency |
| Analytics Success | Accuracy and usefulness of analytical results |
| BI Success | Power BI dashboard functionality and accuracy |
| Technical Success | System performance and scalability |
| Pipeline Success | Automation and workflow reliability |
| AI Success | Skill extraction and recommendation quality |
| Security Success | Protection of credentials and restricted data |
| Economic Success | Cost and resource efficiency |
| Testing Success | Software quality and test coverage |
| Documentation Success | Reproducibility and project documentation |

---

## 4. Business Success Criteria

### BSC-01: Reduction in Manual Analysis Time

**Development Version:** V1, V2

**Objective:**

Reduce the time required to manually analyze job
market information.

**Proposed Target:** At least 50% reduction.

**Measurement Formula:**

Time Reduction (%) =
((Manual Analysis Time - System-Assisted Analysis Time)
 / Manual Analysis Time) * 100

**Measurement Method:**

1. Select a representative set of job postings.
2. Define a fixed set of business questions.
3. Measure the time required for manual analysis.
4. Measure the time required using the developed system.
5. Compare the results and verify analytical accuracy.

**Acceptance Criteria:**

- Manual analysis baseline is documented.
- System-assisted analysis time is measured.
- Analysis time is reduced by at least 50%.
- Both methods produce comparable analytical results.

---

### BSC-02: Business Question Coverage

**Development Version:** V1, V2, V3

**Objective:**

Ensure that the system addresses the business questions
defined in the Business Requirements Document.

**Proposed Target:** 100% of applicable business questions.

**Measurement Formula:**

Business Question Coverage (%) =
(Number of Answered Applicable Business Questions
 / Total Applicable Business Questions) * 100

**Acceptance Criteria:**

- Each applicable business question has an analytical output.
- Results are supported by SQL, Python or dashboard evidence.
- Questions blocked by unavailable data are documented.
- Deferred questions are tracked separately.

---

### BSC-03: Remote Job Intelligence

**Development Version:** V1

**Objective:**

Provide useful insights into remote employment
opportunities available to India-based candidates.

**Acceptance Criteria:**

- Remote jobs are distinguishable from hybrid and on-site jobs.
- Geographic hiring restrictions are recorded.
- India-compatible opportunities can be filtered.
- Unknown eligibility is displayed separately.
- Positive India eligibility classifications have supporting
  evidence.
- Remote status alone is not treated as India eligibility.

---

### BSC-04: Career Development Insights

**Development Version:** V3

**Objective:**

Support data-driven career planning and upskilling decisions.

**Acceptance Criteria:**

- Users can select a target job role.
- Users can provide their existing technical skills.
- Matching and missing skills are identified.
- Learning priorities are supported by observed skill demand.
- Recommendations communicate relevant data limitations.
- Employment outcomes are not guaranteed.

---

## 5. Data Success Criteria

### DSC-01: Mandatory Field Completeness

**Development Version:** V1, V2

**Proposed Targets:**

- Incoming data completeness: At least 95%.
- Accepted curated data completeness: 100%.

**Measurement Formula:**

Mandatory Field Completeness (%) =
(Number of Populated Mandatory Field Values
 / Total Expected Mandatory Field Values) * 100

**Measurement Method:**

- Identify stage-specific mandatory fields from the Data Dictionary.
- Generate internal identifiers and ingestion metadata before validating
  fields that are system-generated; do not require them in source files.
- Detect null, empty and invalid placeholder values.
- Calculate completeness before validation.
- Calculate completeness after validation.
- Document rejected records.

**Acceptance Criteria:**

- Incoming completeness meets the proposed target.
- Accepted curated records contain all mandatory fields.
- Missing optional fields are reported separately.

---

### DSC-02: Duplicate Record Rate

**Development Version:** V1, V2

**Proposed Target:** Less than 1% residual duplicates.

**Measurement Formula:**

Duplicate Rate (%) =
(Number of Redundant Duplicate Records
 / Total Evaluated Records) * 100

**Measurement Method:**

- Identify exact duplicate records.
- Identify repeated source identifiers.
- Compare canonical job posting URLs.
- Evaluate suspected cross-source duplicates.
- Calculate duplicate rates before and after cleaning.

**Acceptance Criteria:**

- Exact duplicates are prevented in curated data.
- Residual duplicate rate is less than 1%.
- Duplicate detection rules are documented.

---

### DSC-03: Data Validity

**Development Version:** V1, V2

**Proposed Target:** 100% of accepted curated records
pass mandatory validation rules.

**Measurement Formula:**

Data Validity (%) =
(Number of Records Passing Mandatory Validation
 / Total Accepted Curated Records) * 100

**Validation Areas:**

- Data types.
- Mandatory fields.
- Date formats.
- Salary ranges.
- Experience ranges.
- Employment categories.
- Workplace categories.
- Database constraints.

**Acceptance Criteria:**

- Invalid records are rejected or quarantined.
- Validation failures are documented.
- Accepted records satisfy mandatory validation rules.

---

### DSC-04: Referential Integrity

**Development Version:** V1

**Proposed Target:** Zero invalid database relationships.

**Acceptance Criteria:**

- Primary key constraints are enforced.
- Foreign key constraints are enforced.
- Duplicate job-to-skill relationships are prevented.
- No orphan records exist in required relationships.
- Database integrity checks pass.
- Authorized deletion leaves nullable raw references NULL only where
  specified; required source and batch relationships remain valid.
- Test deletion and rollback using controlled records, including V2 observations.

---

### DSC-05: Data Traceability

**Development Version:** V1, V2

**Proposed Target:** 100% of curated job records
have required, permitted source lineage.

**Measurement Formula:**

Traceability Rate (%) =
(Number of Curated Records Passing Applicable Lineage Checks
 / Total Curated Records) * 100

**Acceptance Criteria:**

- Verify source and batch identifiers, collection, ingestion and processing
  timestamps, transformation version and source record identifier where available
  and permitted.
- At initial loading, validate the raw record association and source/batch consistency.
- After authorized deletion, validate permitted source and batch lineage,
  nullable raw references and permitted deletion audit evidence.
- Do not retain restricted identifiers, timestamps or payloads merely to pass a test.
- Remove or rebuild records if required lineage cannot lawfully be maintained.
- Record the applicable lineage checks and exceptions before evaluation.

---

### DSC-06: Data Reconciliation

**Development Version:** V1, V2

**Proposed Target:** Zero unexplained record discrepancies.

**Measurement Method:**

For each ingestion batch, reconcile:

- Total input records.
- Accepted unique records.
- Rejected records.
- Removed duplicate records.
- Records excluded by documented scope rules.

Each input record must belong to exactly one final
processing outcome for reconciliation purposes.

**Acceptance Criteria:**

- All input records are accounted for.
- Unexpected record loss is investigated.
- Reconciliation results are documented.

---

### DSC-07: Data Freshness

**Development Version:** V2

**Proposed Target:**

Daily collection for sources that permit daily access.

**Acceptance Criteria:**

- Collection schedules are documented.
- Latest successful collection time is available.
- Dashboard refresh timestamps are displayed.
- Failed or delayed refreshes are identifiable.
- Outdated postings are not presented as verified
  current vacancies.

The collection frequency may vary by source permissions
and data availability.

---

### DSC-08: Retention Compliance

**Development Version:** V1, V2, V3

**Acceptance Criteria:**

- Every active source has verified retention conditions and a feasible deletion procedure.
- Controlled expiry tests remove restricted raw, curated, derived and external copies within applicable deadlines.
- Multi-source jobs are rebuilt from permitted evidence or removed; affected analytics are recalculated.
- Required relationships remain valid and only permitted audit information survives.
- Backup restoration does not reintroduce expired data into active processing.
- Failed cleanup is recorded and affected publication is blocked until resolved.
- V1 uses documented manual controls; V2 automates where required; V3 includes NLP and AI artifacts.

---

## 6. Analytics Success Criteria

### ASC-01: SQL Analytical Accuracy

**Development Version:** V1

**Proposed Target:** 100% of defined SQL validation tests pass.

**Measurement Formula:**

SQL Test Pass Rate (%) =
(Number of Passed SQL Tests
 / Total Executed SQL Tests) * 100

**Acceptance Criteria:**

- SQL queries execute successfully.
- Results match expected outputs on controlled test data.
- Job counts use distinct job identifiers.
- Skill counts avoid duplicate counting.
- Percentage denominators are documented.

---

### ASC-02: Python Analytical Accuracy

**Development Version:** V1

**Proposed Target:** 100% of critical analytical validation
tests pass.

**Acceptance Criteria:**

- Python EDA notebooks execute successfully.
- Missing values are correctly identified.
- Duplicate records are correctly identified.
- Analytical calculations are reproducible.
- Python results match equivalent SQL calculations.

---

### ASC-03: Cross-Platform KPI Consistency

**Development Version:** V1, V2, V3

**Proposed Target:** 100% consistency for validated KPIs,
subject to documented rounding tolerances.

**Measurement Formula:**

KPI Consistency (%) =
(Number of Matching KPI Comparisons
 / Total KPI Comparisons) * 100

**Validation Platforms:**

- PostgreSQL.
- Python.
- Power BI.
- Streamlit in Version 3.

**Acceptance Criteria:**

- Equivalent filters produce equivalent results.
- Integer counts match exactly.
- Decimal calculations follow documented rounding rules.
- Unknown and missing values are handled consistently.

---

### ASC-04: Salary Analysis Accuracy

**Development Version:** V1

**Acceptance Criteria:**

- Missing salary information is not fabricated.
- Salary currency and payment period are retained.
- Minimum salary does not exceed maximum salary.
- Incompatible currencies are not directly aggregated.
- Salary data coverage is displayed.
- Normalization methods are documented where used.
- Incompatible payment periods are not combined without normalization.
- Estimated salaries are distinguished from employer-provided values.
- Synthetic records are excluded from actual market statistics.
- Salary and experience coverage use distinct jobs with valid respective data
  divided by distinct jobs in the applicable population, multiplied by 100.
- A zero denominator is reported as unavailable.
- Salary analysis is conditional on a documented sufficiency threshold
  established during profiling; experience analysis is evaluated independently.

---

### ASC-05: Skill Demand Calculation

**Development Version:** V1

**Measurement Formula:**

Skill Demand (%) =
(Number of Distinct Jobs Mentioning a Skill
 / Total Distinct Jobs in the Selected Analysis Population)
 * 100

**Acceptance Criteria:**

- Repeated mentions of the same skill within one job
  are counted once.
- Role-specific denominators are used for role-specific
  skill demand.
- Skill aliases are mapped to canonical skill names.
- Skill rankings match validated database results.
- Skill percentages are not expected to sum to 100%,
  because a job may require multiple skills.

---

## 7. Business Intelligence Success Criteria

### BIC-01: Dashboard Development

**Development Version:** V1, V2

**Minimum V1 Target:** Three completed dashboard pages.

**Core V1 Pages:**

1. Job Market Overview.
2. Technical Skills Analysis.
3. Remote Job Intelligence.

**Additional Pages:**

4. Salary and Experience Analysis.
5. Historical Job Market Trends.

Salary analysis depends on sufficient reliable salary data; experience
analysis is independent and may be integrated into a core page. A separate
salary and experience page is optional. Missing salary data alone does not
block V1. The historical page applies in V2 with adequate permitted history.

**Acceptance Criteria:**

- Minimum three core dashboard pages are completed.
- Dashboard visualizations support business questions.
- KPI definitions are documented.
- Filters and slicers function correctly.
- Data coverage and refresh dates are displayed.

---

### BIC-02: Dashboard KPI Accuracy

**Development Version:** V1

**Proposed Target:** 100% of validated dashboard KPIs
match corresponding SQL results.

**Validation KPIs:**

- Total distinct jobs.
- Total companies.
- Total job roles.
- Total locations.
- Total remote jobs.
- Remote job percentage.
- India-compatible remote jobs.
- Technical skill demand.

---

### BIC-03: Dashboard Performance

**Development Version:** V1

**Proposed Target:**

Standard filter interactions complete within 5 seconds
on a benchmark dataset of 10,000 job records.

**Measurement Method:**

- Use Power BI Performance Analyzer.
- Test predefined filter interactions.
- Record visual and query execution durations.
- Document the hardware and Power BI configuration.

---

### BIC-04: Dashboard Usability

**Development Version:** V1

**Acceptance Criteria:**

- Dashboard titles are meaningful.
- Visualizations have clear labels.
- Filters are understandable.
- KPI definitions are accessible.
- Text and colors are readable.
- Data limitations are visible.
- Charts do not misrepresent analytical results.

---

## 8. Technical Success Criteria

### TSC-01: Data Processing Performance

**Development Version:** V1, V2

**Proposed Target:**

Process 10,000 job records within 60 seconds,
excluding external data collection.

**Measurement Method:**

- Record processing start and end times.
- Record input dataset size.
- Measure data cleaning and transformation duration.
- Record hardware specifications.
- Repeat tests under comparable conditions.

---

### TSC-02: Database Query Performance

**Development Version:** V1

**Proposed Target:**

Standard analytical queries complete within 3 seconds
on a benchmark dataset of 10,000 job records.

**Measurement Method:**

- Define representative SQL queries.
- Execute queries using PostgreSQL.
- Review EXPLAIN ANALYZE results.
- Record execution durations.
- Evaluate indexing and query optimization.

---

### TSC-03: Scalability

**Development Version:** V1, V2

| Benchmark Level | Job Records |
|---|---:|
| Initial development | 1,000 |
| Functional benchmark | 10,000 |
| Intermediate benchmark | 50,000 |
| Extended benchmark | 100,000 |

**Acceptance Criteria:**

- Initial and functional benchmarks are tested.
- Processing duration is recorded.
- CPU and memory usage are evaluated.
- Extended benchmarks are attempted where hardware permits.
- No unexplained data loss occurs.

Synthetic datasets may be used for performance testing.

Synthetic benchmark results must be distinguished
from real job market analysis.

---

### TSC-04: Idempotent Processing

**Development Version:** V1, V2

**Proposed Target:** Zero unintended duplicate records
after reprocessing the same dataset.

**Acceptance Criteria:**

- Reprocessing the same input does not increase
  distinct curated job counts.
- Deterministic transformations produce consistent results.
- Historical observations are handled separately
  where applicable.

---

### TSC-05: Database Transaction Reliability

**Development Version:** V1, V2

**Proposed Target:** Zero unintended partial database updates
during tested transaction failures.

**Acceptance Criteria:**

- Failed transactions are rolled back.
- Existing valid records remain consistent.
- Database constraints remain enforced.
- Transaction errors are logged.

---

### TSC-06: Local Service Availability and Application Response

**Development Version:** V1, V2, V3

**Acceptance Criteria:**

- Verify startup, connectivity, supported execution, failure visibility and recovery for the required components in the NFR-12 version matrix.
- V1: Python, PostgreSQL and Power BI; V2 adds Docker and Airflow; V3 adds NLP and Streamlit.
- Optional external AI failure does not block existing analytics; collection failures preserve stored analytics.
- In V3, standard Streamlit analytical filters respond within 5 seconds under documented local test conditions; external AI latency is measured separately.
- No production uptime SLA is implied.

---

## 9. Pipeline Success Criteria

### PSC-01: Pipeline Execution Success Rate

**Development Version:** V2

**Proposed Target:** At least 95%.

**Measurement Formula:**

Pipeline Success Rate (%) =
(Number of Successful Scheduled Pipeline Runs
 / Total Evaluated Scheduled Pipeline Runs) * 100

**Measurement Method:**

- Execute at least 20 scheduled pipeline runs.
- Record successful and failed runs.
- Count a run as successful only when all required
  tasks and quality gates complete successfully.
- Document retry behavior and external service failures.

**Acceptance Criteria:**

- Pipeline success rate meets the proposed target.
- Execution history is available.
- Failed runs are traceable.

---

### PSC-02: Pipeline Automation

**Development Version:** V2

**Acceptance Criteria:**

- At least one permitted automated data source is
  integrated, subject to availability.
- Airflow DAGs execute in the required dependency order.
- Data validation is automated.
- PostgreSQL loading is automated.
- Execution summaries are generated.
- Manual intervention is not required for normal runs.

---

### PSC-03: Pipeline Recovery

**Development Version:** V2

**Acceptance Criteria:**

- Failed tasks can be identified.
- Retry behavior is configurable.
- Failed workflows can be rerun.
- Recovery does not create unintended duplicates.
- Recovery procedures are documented.

---

### PSC-04: Data Quality Gate

**Development Version:** V2

**Proposed Target:** 100% of tested critical validation
failures prevent invalid curated data from being loaded.

**Acceptance Criteria:**

- Quality thresholds are configurable.
- Critical validation failures are detected.
- Invalid curated loads are prevented.
- Failure details are recorded.
- Valid records remain protected.

---

## 10. Artificial Intelligence Success Criteria

### AISC-01: Baseline Skill Extraction

**Development Version:** V1

**Objective:**

Establish a measurable keyword-based skill extraction
baseline for comparison with future NLP methods.

**Evaluation Metrics:**

- Precision.
- Recall.
- F1-score.

**Acceptance Criteria:**

- A skill dictionary is maintained.
- Skill aliases are normalized.
- A manually labeled evaluation dataset is prepared.
- Baseline precision, recall and F1-score are recorded.
- Common extraction errors are documented.

---

### AISC-02: NLP Skill Extraction Performance

**Development Version:** V3

**Proposed Target:** Micro-averaged F1-score of at least 85%.

**Evaluation Metrics:**

True Positive (TP):
A correctly extracted technical skill.

False Positive (FP):
A skill extracted incorrectly.

False Negative (FN):
A required skill that was not extracted.

**Measurement Formulas:**

Precision = TP / (TP + FP)

Recall = TP / (TP + FN)

F1-score = 2 * (Precision * Recall)
           / (Precision + Recall)

**Evaluation Method:**

- Prepare manually labeled job descriptions.
- Define canonical skill labels.
- Separate development and held-out test data.
- Evaluate predicted job-to-skill relationships.
- Compare NLP results with the keyword-based baseline.

**Acceptance Criteria:**

- Micro-averaged F1-score is at least 85%.
- Precision and recall are documented.
- Baseline and NLP results are compared.
- Evaluation data is not used for model development.
- Extraction limitations are documented.

---

### AISC-03: Skill Gap Analysis Accuracy

**Development Version:** V3

**Proposed Target:** 100% of deterministic skill matching
tests pass.

**Measurement Definitions:**

Matching Skills =
User Skills intersect Required Skills

Missing Skills =
Required Skills minus User Skills

Skill Match (%) =
(Number of Matching Required Skills
 / Total Required Skills) * 100

**Acceptance Criteria:**

- User skills are normalized.
- Matching skills are correctly identified.
- Missing skills are correctly identified.
- Empty requirement sets are handled safely.
- Skill match percentage is not presented as a
  probability of being hired.

---

### AISC-04: AI Recommendation Relevance

**Development Version:** V3

**Proposed Target:**

At least 90% of evaluated recommendations satisfy
the defined relevance rubric.

**Evaluation Dimensions:**

- Relevance to selected job role.
- Relevance to identified skill gaps.
- Support from observed job market data.
- Clarity of explanation.
- Practical usefulness.
- Appropriate disclosure of limitations.

**Measurement Formula:**

Recommendation Relevance Rate (%) =
(Number of Recommendations Passing the Evaluation Rubric
 / Total Evaluated Recommendations) * 100

**Acceptance Criteria:**

- Evaluation rubric is documented before testing.
- Representative user scenarios are evaluated.
- Recommendations are relevant to the selected role.
- Unsupported recommendations are identified.
- Evaluation results are documented.

---

### AISC-05: AI Grounding and Factual Accuracy

**Development Version:** V3

**Proposed Target:**

100% of quantitative claims in evaluated AI responses
are traceable to validated analytical evidence.

**Acceptance Criteria:**

- Job market statistics match analytical results.
- Fabricated statistics are not accepted.
- Recommendations distinguish facts from suggestions.
- Uncertainty and data limitations are communicated.
- Unsupported employment guarantees are excluded.

---

### AISC-06: Responsible AI

**Development Version:** V3

**Acceptance Criteria:**

- Recommendations focus on job-related skills.
- Sensitive personal characteristics are not inferred.
- Dataset coverage limitations are disclosed.
- Sampled data is not represented as the entire job market.
- External job descriptions are treated as untrusted data.
- Tested malicious instructions do not trigger
  unauthorized actions.

---

## 11. Security Success Criteria

### SSC-01: Credential Protection

**Development Version:** V1, V2, V3

**Proposed Target:** Zero exposed active credentials.

**Acceptance Criteria:**

- No real passwords exist in public source code.
- No API keys exist in public configuration files.
- Environment variables are used for sensitive settings.
- .env files are excluded from Git.
- .env.example contains placeholders only.
- Repository history is reviewed for exposed secrets.

---

### SSC-02: Data Publishing Compliance

**Development Version:** V1, V2, V3

**Proposed Target:** Zero restricted datasets published.

**Acceptance Criteria:**

- Dataset usage permissions are documented.
- Redistribution permissions are verified.
- Restricted raw and processed datasets remain private.
- Power BI files are checked for embedded restricted data.
- Notebook outputs and screenshots are reviewed.
- Confidential employer and client information is excluded.
- Source approval, retention and redistribution permissions are verified
  independently for raw, curated, derived and external artifacts.

---

### SSC-03: Database Security

**Development Version:** V1, V2

**Acceptance Criteria:**

- Dedicated database users are configured.
- Least-privilege access is applied.
- Parameterized SQL queries are used.
- Unnecessary network exposure is prevented.
- Unauthorized database operations are rejected.

---

### SSC-04: Privacy Protection

**Development Version:** V1, V2, V3

**Acceptance Criteria:**

- Unnecessary personal information is excluded.
- User skill input does not require personal identifiers.
- Sensitive information is excluded from logs.
- Restricted information is not sent to external AI services.
- External processing and provider retention permissions are verified before transfer.

---

## 12. Economic Success Criteria

### ESC-01: Infrastructure Cost

**Development Version:** V1

**Proposed Target:** Zero additional paid infrastructure cost
for core local development.

**Expected Tools:**

- Python.
- PostgreSQL.
- VS Code.
- Git and GitHub.
- Power BI Desktop.
- WSL2 Ubuntu.

Existing hardware, electricity and internet costs
are excluded from this target.

---

### ESC-02: External Service Cost

**Development Version:** V2, V3

**Acceptance Criteria:**

- API usage costs are documented.
- AI model usage costs are monitored.
- Free tiers are used where appropriate.
- Paid services require prior approval.
- Unexpected external service costs are avoided.

---

### ESC-03: Resource Efficiency

**Development Version:** V1, V2, V3

**Acceptance Criteria:**

- CPU utilization is measured during benchmark testing.
- Memory utilization is measured.
- Database storage requirements are recorded.
- Unnecessary services are minimized.
- Resource limitations are documented.

---

## 13. Testing Success Criteria

### QSC-01: Critical Test Pass Rate

**Development Version:** V1, V2, V3

**Proposed Target:** 100% of critical tests pass
before the corresponding version is released.

**Measurement Formula:**

Test Pass Rate (%) =
(Number of Passed Tests
 / Total Executed Tests) * 100

**Acceptance Criteria:**

- Critical functionality is tested.
- Failed critical tests are resolved before release.
- Skipped tests are reported separately.
- Testing results are documented.

---

### QSC-02: Python Code Coverage

**Development Version:** V1, V2, V3

**Proposed Target:** At least 80% line coverage for
core Python processing modules.

**Measurement Formula:**

Line Coverage (%) =
(Number of Executable Lines Covered by Tests
 / Total Executable Lines in Scope) * 100

**Proposed Tools:**

- Pytest.
- pytest-cov.

**Acceptance Criteria:**

- Core processing modules are tested.
- Coverage reports are generated.
- Critical processing paths have dedicated tests.
- Coverage exclusions are documented.

Code coverage alone does not establish software quality.

---

### QSC-03: Integration Testing

**Development Version:** V1, V2, V3

**Acceptance Criteria:**

- Python and PostgreSQL integration is validated.
- PostgreSQL and Power BI integration is validated.
- Airflow integration is validated in Version 2.
- Streamlit and AI integration are validated in Version 3.
- Integration failures are documented.

---

### QSC-04: Regression Testing

**Development Version:** V1, V2, V3

**Acceptance Criteria:**

- Existing critical tests pass after significant changes.
- Previously resolved defects are tested where practical.
- Changes do not introduce unexplained data discrepancies.
- Regression results are documented.

---

## 14. Documentation Success Criteria

### DOC-01: Requirements Documentation

**Proposed Target:** All nine initial planning documents
are completed and reviewed.

**Required Documents:**

1. Business Requirements Document.
2. Project Scope Document.
3. Functional Requirements Document.
4. Non-Functional Requirements Document.
5. Success Criteria Document.
6. Data Sources Document.
7. Data Dictionary.
8. System Architecture Document.
9. Development Roadmap.

---

### DOC-02: Technical Documentation

**Acceptance Criteria:**

- Installation instructions are available.
- Database setup instructions are available.
- Execution commands are documented.
- Configuration requirements are documented.
- Architecture diagrams are available.
- Testing procedures are documented.
- Project limitations are documented.

---

### DOC-03: GitHub Portfolio Readiness

**Acceptance Criteria:**

- Professional README is available.
- Project objectives are clearly explained.
- Technology stack is documented.
- Repository structure is understandable.
- Implemented features are distinguishable from planned features.
- Dashboard screenshots are included after development.
- Reproducible execution instructions are available.
- Restricted information is excluded.
- Significant development changes have meaningful commits.

---

### DOC-04: Analytical Reproducibility

**Acceptance Criteria:**

- Dataset versions or fingerprints are recorded.
- Transformation rules are documented.
- Skill dictionary versions are maintained.
- SQL queries are version-controlled.
- Python notebooks are reproducible.
- Dashboard KPI definitions are documented.

---

## 15. Consolidated Success Criteria

| Metric | Proposed Target | Version |
|---|---|---|
| Manual analysis time reduction | At least 50% | V1, V2 |
| Applicable business question coverage | 100% | All |
| Incoming mandatory field completeness | At least 95% | V1, V2 |
| Curated mandatory field completeness | 100% | V1, V2 |
| Residual duplicate rate | Less than 1% | V1, V2 |
| Accepted record validity | 100% | V1, V2 |
| Invalid database relationships | Zero | V1 |
| Applicable data lineage checks | 100% | V1, V2 |
| Retention compliance | All applicable controls pass | All |
| Required local component availability | All applicable checks pass | All |
| Standard Streamlit filter response | Within 5 seconds under local test conditions | V3 |
| Unexplained record discrepancies | Zero | V1, V2 |
| Critical SQL validation tests | 100% pass | V1 |
| Critical Python validation tests | 100% pass | V1 |
| Validated KPI consistency | 100% | All |
| Minimum Power BI dashboard pages | 3 | V1 |
| Processing time for 10,000 records | Within 60 seconds | V1, V2 |
| Standard SQL query response | Within 3 seconds | V1 |
| Standard Power BI filter response | Within 5 seconds | V1 |
| Extended scalability benchmark | 100,000 records | V1, V2 |
| Pipeline execution success rate | At least 95% | V2 |
| NLP skill extraction F1-score | At least 85% | V3 |
| AI recommendation relevance | At least 90% | V3 |
| Grounded quantitative AI claims | 100% in evaluated responses | V3 |
| Core Python line coverage | At least 80% | All |
| Critical test pass rate | 100% | All |
| Exposed active credentials | Zero | All |
| Restricted datasets published | Zero | All |
| Additional paid V1 infrastructure | Zero | V1 |
| Initial planning documents | 9 | V1 |

---

## 16. Baseline Measurement Register

| Metric | Baseline | Target | Actual Result | Status |
|---|---|---|---|---|
| Manual analysis time | Not measured | 50% reduction | Pending | Not Tested |
| Incoming data completeness | Not measured | >= 95% | Pending | Not Tested |
| Duplicate rate | Not measured | < 1% | Pending | Not Tested |
| Data processing time | Not measured | <= 60 seconds | Pending | Not Tested |
| SQL query response | Not measured | <= 3 seconds | Pending | Not Tested |
| Dashboard response | Not measured | <= 5 seconds | Pending | Not Tested |
| Pipeline success rate | Not measured | >= 95% | Pending | Not Tested |
| Baseline skill extraction F1 | Not measured | Establish baseline | Pending | Not Tested |
| NLP skill extraction F1 | Not measured | >= 85% | Pending | Not Tested |
| Recommendation relevance | Not measured | >= 90% | Pending | Not Tested |
| Python line coverage | Not measured | >= 80% | Pending | Not Tested |

No baseline or actual result will be fabricated.

---

## 17. Evaluation Tools

| Evaluation Area | Proposed Tool |
|---|---|
| Data quality | Python, Pandas, SQL |
| Database integrity | PostgreSQL constraints and SQL |
| SQL performance | EXPLAIN ANALYZE |
| Python performance | time.perf_counter |
| CPU and memory monitoring | psutil |
| Dashboard performance | Power BI Performance Analyzer |
| Pipeline monitoring | Apache Airflow |
| NLP evaluation | Scikit-learn metrics |
| Unit testing | Pytest |
| Code coverage | pytest-cov |
| Dependency security | pip-audit |
| Secret detection | Gitleaks |
| Version control | Git and GitHub |
| Evaluation reporting | Markdown, CSV and Python |

Tool selection may be refined during implementation.

---

## 18. Version-Wise Acceptance Gates

### Version 1: Data Analytics

Release requirements:

- Permitted dataset available.
- PostgreSQL database operational.
- Data validation implemented.
- Data cleaning completed.
- Baseline skill extraction implemented.
- SQL business analysis completed.
- Python EDA completed.
- Minimum three Power BI dashboard pages completed.
- Critical tests passed.
- Analytical results validated.
- Documentation completed.
- Security review completed.
- Applicable retention, lineage and local service checks passed.
- Experience analysis evaluated independently; salary coverage and any deferral documented.

### Version 2: Data Engineering

Release requirements:

- Automated ingestion implemented.
- Docker environment documented.
- Airflow DAGs operational.
- Scheduled workflows validated.
- Data quality gates implemented.
- Pipeline recovery tested.
- Pipeline reliability measured against PSC-01.
- Applicable retention, recovery and service availability checks passed.
- Documentation updated.

### Version 3: Artificial Intelligence

Release requirements:

- NLP skill extraction implemented.
- Extraction performance evaluated.
- Skill gap analysis validated.
- AI recommendations evaluated.
- Streamlit application operational.
- Responsible AI checks completed.
- Integration tests passed.
- Deployment instructions documented.
- Security and privacy reviews completed.
- Applicable AI retention, local service and application response checks passed.

---

## 19. Evaluation Result Template

Each evaluated success criterion shall record:

| Field | Description |
|---|---|
| Criterion ID | Unique success criterion identifier |
| Requirement Reference | Related BR, FR or NFR |
| Development Version | V1, V2 or V3 |
| Evaluation Date | Date of testing |
| Dataset Version | Dataset identifier or fingerprint |
| Environment | Hardware and software configuration |
| Measurement Method | Evaluation procedure |
| Baseline | Initial measured value |
| Target | Expected acceptance threshold |
| Actual Result | Observed result |
| Status | Use the status definitions in Section 20 |
| Evidence | Test report, SQL output or screenshot |
| Corrective Action | Required improvement if applicable |

---

## 20. Success Criteria Status Definitions

| Status | Description |
|---|---|
| Not Tested | Evaluation has not started |
| In Progress | Evaluation is underway |
| Pass | Acceptance threshold satisfied |
| Fail | Acceptance threshold not satisfied |
| Blocked | Evaluation depends on unresolved conditions |
| Deferred | Evaluation postponed to a later version |
| Not Applicable | Criterion does not apply to the evaluated scope |

---

## 21. Success Criteria Traceability

### Business Success Target Mapping

| BRD Target | Detailed Criterion |
|---|---|
| BST-01 | BSC-01 |
| BST-02 | DSC-01 |
| BST-03 | DSC-02 |
| BST-04 | AISC-02 |
| BST-05 | PSC-01 |
| BST-06 | BIC-01 |
| BST-07 | ESC-01, ESC-02 |

### Criterion-Level Requirement Mapping

The following references identify direct or supporting requirements. A mapping
is not evidence of a passed test or complete requirement coverage. Apply each
requirement only in its specified version. A dash means no direct reference
is assigned in that category.

| Criterion | BR | FR | NFR |
|---|---|---|---|
| BSC-01 | BR-14 | FR-19, FR-20, FR-23, FR-45 | NFR-01 |
| BSC-02 | BR-04, BR-05, BR-06, BR-07, BR-08, BR-09, BR-10, BR-11, BR-12, BR-13, BR-15, BR-16 | FR-19, FR-20, FR-21, FR-22, FR-26, FR-37, FR-45 | NFR-26 |
| BSC-03 | BR-07, BR-08 | FR-13, FR-24, FR-25, FR-26, FR-29 | NFR-26 |
| BSC-04 | BR-12, BR-13 | FR-36, FR-37, FR-38, FR-39 | NFR-51, NFR-52, NFR-53 |
| DSC-01 | BR-03 | FR-07, FR-10 | NFR-22 |
| DSC-02 | BR-03 | FR-09, FR-10 | NFR-23 |
| DSC-03 | BR-03 | FR-07, FR-08, FR-10 | NFR-19, NFR-22 |
| DSC-04 | BR-02, BR-03 | FR-04, FR-17 | NFR-24 |
| DSC-05 | BR-02, BR-17 | FR-02, FR-05 | NFR-25, NFR-48 |
| DSC-06 | BR-03 | FR-01, FR-09, FR-10 | NFR-23, NFR-42 |
| DSC-07 | BR-14, BR-15 | FR-03, FR-06, FR-33 | NFR-27 |
| DSC-08 | BR-17 | FR-02, FR-05, FR-06 | NFR-24, NFR-25, NFR-43, NFR-48, NFR-49 |
| ASC-01 | BR-04, BR-05, BR-06 | FR-19, FR-20, FR-21, FR-26 | NFR-26 |
| ASC-02 | BR-03 | FR-23 | NFR-26, NFR-47 |
| ASC-03 | BR-11 | FR-19, FR-27, FR-40 | NFR-26 |
| ASC-04 | BR-09, BR-10 | FR-14, FR-15, FR-21, FR-30 | NFR-26 |
| ASC-05 | BR-04 | FR-16, FR-17, FR-20 | NFR-26 |
| BIC-01 | BR-11 | FR-27, FR-28, FR-29, FR-30, FR-31 | NFR-33 |
| BIC-02 | BR-11 | FR-27, FR-28, FR-29 | NFR-26 |
| BIC-03 | BR-11 | FR-27, FR-28, FR-29 | NFR-03 |
| BIC-04 | BR-11 | FR-27, FR-28, FR-29 | NFR-33, NFR-35 |
| TSC-01 | BR-14 | FR-01, FR-32 | NFR-01 |
| TSC-02 | BR-02 | FR-04, FR-19 | NFR-02 |
| TSC-03 | BR-02, BR-14 | FR-04, FR-32 | NFR-05, NFR-07, NFR-56 |
| TSC-04 | BR-03 | FR-09, FR-32 | NFR-10 |
| TSC-05 | BR-02, BR-03 | FR-04, FR-05 | NFR-11 |
| TSC-06 | BR-02, BR-11, BR-14 | FR-04, FR-27, FR-32, FR-35, FR-40 | NFR-04, NFR-12, NFR-13 |
| PSC-01 | BR-14 | FR-32, FR-33, FR-34 | NFR-08, NFR-41 |
| PSC-02 | BR-01, BR-14 | FR-03, FR-32, FR-33, FR-35 | NFR-07, NFR-37 |
| PSC-03 | BR-14 | FR-34 | NFR-09, NFR-10, NFR-44 |
| PSC-04 | BR-03, BR-14 | FR-07, FR-08, FR-10, FR-32 | NFR-42 |
| AISC-01 | BR-04 | FR-16, FR-17 | NFR-50 |
| AISC-02 | BR-04 | FR-18 | NFR-50 |
| AISC-03 | BR-12 | FR-36, FR-37 | NFR-19 |
| AISC-04 | BR-13 | FR-38, FR-39 | NFR-51, NFR-52 |
| AISC-05 | BR-13 | FR-38, FR-39 | NFR-51, NFR-52 |
| AISC-06 | BR-13, BR-17 | FR-39 | NFR-53, NFR-54 |
| SSC-01 | BR-17 | FR-02, FR-03 | NFR-14, NFR-15, NFR-17 |
| SSC-02 | BR-17 | FR-02, FR-44 | NFR-15, NFR-48, NFR-49 |
| SSC-03 | BR-02, BR-17 | FR-04 | NFR-16 |
| SSC-04 | BR-17 | FR-36, FR-39 | NFR-20, NFR-21, NFR-54 |
| ESC-01 | — | — | NFR-55 |
| ESC-02 | — | FR-03, FR-39 | NFR-55 |
| ESC-03 | — | — | NFR-56 |
| QSC-01 | BR-03 | FR-42, FR-43 | NFR-31 |
| QSC-02 | — | FR-42 | NFR-31 |
| QSC-03 | BR-02, BR-11, BR-14 | FR-04, FR-32, FR-35, FR-40 | NFR-38 |
| QSC-04 | BR-03 | FR-42, FR-43 | NFR-31 |
| DOC-01 | BR-18 | FR-46 | NFR-32 |
| DOC-02 | BR-18 | FR-44, FR-46 | NFR-32, NFR-36 |
| DOC-03 | BR-17, BR-18 | FR-45, FR-46 | NFR-15, NFR-46 |
| DOC-04 | BR-18 | FR-45, FR-46 | NFR-25, NFR-45, NFR-47 |

### Additional Requirement-Level Verification

The following requirements are not directly mapped above and must be evaluated
using their own acceptance criteria in the FRD or NFRD, with evidence in the
evaluation register. They are not waived by the success criteria matrix.

FR-11, FR-12, FR-41, NFR-06, NFR-18, NFR-28, NFR-29, NFR-30, NFR-34, NFR-39, NFR-40.

For every release, review all applicable requirements, record blocked or deferred
items with justification, and do not treat skipped or unavailable tests as passes.

---

## 22. Change Management

Success criteria may be refined based on:

- Actual dataset availability.
- Data source permissions.
- Hardware specifications.
- Baseline performance measurements.
- Technical feasibility.
- Business requirement changes.
- Evaluation results.

Any change to a success criterion must document:

- Previous target.
- Revised target.
- Reason for change.
- Supporting evidence.
- Affected development version.

Targets must not be changed solely to conceal failed tests.

---

## 23. Conclusion

The success criteria defined in this document provide
a measurable framework for evaluating the AI Job
Market Intelligence platform.

The project will be evaluated across business value,
data quality, analytical accuracy, system performance,
automation reliability, artificial intelligence quality,
security and reproducibility.

All proposed targets will be validated using documented
measurement methods and supporting evidence.

Actual project achievements will be reported only
after successful implementation and evaluation.

---

Author: Raavi Navyasri

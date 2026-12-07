# Data Sources and Collection Strategy

## AI Job Market Intelligence

## 1. Document Information

| Attribute | Details |
|---|---|
| Project Name | AI Job Market Intelligence |
| Author | Raavi Navyasri |
| Version | 1.0 |
| Document Type | Data Sources and Collection Strategy |
| Document Status | Draft |
| Repository Visibility | Public |
| Source Verification Status | Pending |

---

## 2. Purpose

This document defines the proposed data sources,
data collection methods, source selection criteria,
data governance requirements and ingestion strategy
for the AI Job Market Intelligence platform.

The project will use permitted job market datasets,
authorized APIs and occupational reference datasets
to generate reliable and reproducible analytical insights.

---

## 3. Data Collection Objectives

The data collection process aims to:

- Collect genuine job market information.
- Identify technical skill requirements.
- Analyze demand across job roles.
- Analyze geographic job distributions.
- Identify international remote opportunities.
- Identify opportunities available to India-based candidates.
- Analyze experience and salary requirements.
- Support historical job market analysis.
- Enable automated data collection.
- Support NLP-based skill extraction.
- Support AI-powered career recommendations.

---

## 4. Data Source Classification

| Source Category | Description |
|---|---|
| Primary Analytical Data | Job postings and job descriptions |
| Reference Data | Occupational and technical skill taxonomies |
| Historical Data | Previously collected job market observations |
| User-Provided Data | Authorized CSV and Excel datasets |
| Synthetic Data | Artificial records for testing and validation |

Synthetic data shall not be used to represent
actual job market demand.

---

## 5. Proposed Data Source Register

| ID | Source | Source Type | Proposed Version | Status |
|---|---|---|---|---|
| DS-01 | Kaggle | Dataset | V1 | Candidate |
| DS-02 | Hugging Face | Dataset | V1, V3 | Candidate |
| DS-03 | Adzuna | API | V2 | Candidate |
| DS-04 | Remotive | API | V2 | Candidate |
| DS-05 | Remote OK | API | V2 | Candidate |
| DS-06 | Arbeitnow | API | V2 | Candidate |
| DS-07 | USAJOBS | API | V2 | Candidate |
| DS-08 | O*NET | Reference Dataset | V1, V3 | Candidate |
| DS-09 | ESCO | Reference Dataset | V1, V3 | Candidate |
| DS-10 | User-Provided Data | CSV/Excel | All | Candidate |
| DS-11 | Synthetic Data | Generated Dataset | All | Planned |

Candidate status does not indicate that access,
licensing or redistribution permissions have been verified.

---

## 6. Candidate Data Sources

### DS-01: Kaggle

Source URL:
https://www.kaggle.com/datasets

Proposed usage:

- Initial job market datasets.
- Data cleaning and preprocessing.
- Exploratory data analysis.
- SQL-based business analysis.
- Power BI dashboard development.
- Baseline skill extraction.

Dataset selection requirements:

- Relevant job roles.
- Job descriptions.
- Geographic information.
- Sufficient record count.
- Documented dataset origin.
- Appropriate dataset license.
- Collection or posting dates where available.

Limitations:

- Dataset freshness varies.
- Dataset licenses vary.
- Some datasets may have incomplete fields.
- Original collection permissions may require verification.

---

### DS-02: Hugging Face Datasets

Source URL:
https://huggingface.co/datasets

Proposed usage:

- Job description datasets.
- Skill extraction research.
- NLP model development.
- Labeled evaluation datasets.

Limitations:

- Dataset licenses vary.
- Some datasets require access approval.
- Data quality and geographic coverage vary.

---

### DS-03: Adzuna

Source URL:
https://developer.adzuna.com/

Proposed usage:

- Automated job market data collection.
- Job demand analysis.
- Location-based analysis.
- Salary analysis.
- Historical data collection where permitted.

Verification requirements:

- API registration requirements.
- Supported countries.
- Available fields.
- Request limits.
- Data retention restrictions.
- Attribution requirements.
- Redistribution permissions.
- API usage costs.

---

### DS-04: Remotive

Source URL:
https://remotive.com/

Proposed usage:

- International remote job analysis.
- Remote technical skill demand.
- Geographic eligibility analysis.
- Remote job description collection.

Verification requirements:

- API availability.
- Collection frequency restrictions.
- Attribution requirements.
- Data retention permissions.
- Public redistribution restrictions.

Remote jobs shall not automatically be classified
as available to India-based candidates.

---

### DS-05: Remote OK

Source URL:
https://remoteok.com/

Proposed usage:

- Remote job market analysis.
- Technical job role analysis.
- Remote skill demand.
- Geographic hiring restrictions.

Verification requirements:

- API access conditions.
- Available job posting fields.
- Attribution requirements.
- Commercial usage restrictions.
- Data retention and redistribution permissions.

---

### DS-06: Arbeitnow

Source URL:
https://www.arbeitnow.com/

Proposed usage:

- International job market analysis.
- European job opportunities.
- Remote job analysis.
- Technical skill extraction.

Verification requirements:

- API availability.
- Geographic coverage.
- Available job description fields.
- Collection restrictions.
- Data usage permissions.

---

### DS-07: USAJOBS

Source URL:
https://developer.usajobs.gov/

Proposed usage:

- US federal employment analysis.
- Technical job requirements.
- Experience requirement analysis.

Limitations:

- Focuses on US federal employment.
- Citizenship and eligibility restrictions may apply.
- Does not represent the entire US job market.
- May have limited relevance to India-based candidates.

This source is optional and has lower initial priority.

---

### DS-08: O*NET

Source URL:
https://www.onetcenter.org/database.html

Source category:
Occupational reference data.

Proposed usage:

- Occupational classification.
- Technical skill reference.
- Job role standardization.
- Skill taxonomy development.
- Career development analysis.

Limitations:

- Primarily reflects the US occupational framework.
- Does not directly represent current job posting demand.
- License and attribution requirements must be reviewed.

---

### DS-09: ESCO

Source URL:
https://esco.ec.europa.eu/

Source category:
Occupational and skill reference data.

Proposed usage:

- Standardized skill taxonomy.
- Skill alias normalization.
- Occupation classification.
- Skill-to-occupation relationships.
- NLP skill extraction support.

Limitations:

- Developed within a European occupational framework.
- Occupation mappings may require adaptation.
- Usage and attribution requirements must be reviewed.

---

### DS-10: User-Provided Datasets

Supported formats:

- CSV.
- Excel.

Proposed usage:

- Custom job market analysis.
- Additional geographic coverage.
- Role-specific analysis.
- Controlled data ingestion.

Requirements:

- Confirm data ownership or usage permission.
- Validate file structure.
- Record source metadata.
- Exclude unnecessary personal information.
- Do not publish restricted datasets.

---

### DS-11: Synthetic Data

Proposed generation method:

- Python.
- Controlled data generation scripts.

Proposed usage:

- Unit testing.
- Database testing.
- Data validation testing.
- Duplicate detection testing.
- Pipeline testing.
- Performance benchmarking.
- Scalability testing.

Synthetic data shall be clearly labeled.

Synthetic records shall not be included in genuine
job market demand statistics.

---

## 7. Recruitment Platform Restrictions

Potential recruitment platforms include:

- LinkedIn.
- Naukri.
- Indeed.
- Glassdoor.
- Other recruitment websites.

These platforms shall not be treated as automatically
approved data collection sources.

Data collection shall occur only through:

- Official authorized APIs.
- Explicitly permitted integrations.
- Appropriately licensed datasets.
- Authorized user-provided exports.

Unauthorized scraping, authentication bypass,
CAPTCHA bypass and circumvention of access restrictions
are outside the project scope.

---

## 8. Data Source Selection Criteria

Each candidate source shall be evaluated against
the following criteria:

| Criterion | Weight |
|---|---:|
| Data usage permissions | 20% |
| Job description availability | 15% |
| Target job role relevance | 15% |
| Geographic coverage | 10% |
| Data quality | 10% |
| Data freshness | 10% |
| Remote eligibility information | 10% |
| Automation feasibility | 5% |
| Cost efficiency | 5% |
| Total | 100% |

Each criterion may be scored from 1 to 5.

Weighted Source Score (%) =
SUM(Criterion Weight * Criterion Score / 5)

A source must pass the mandatory permission review
before its weighted score is considered.

A high weighted score does not override
licensing or access restrictions.

---

## 9. Mandatory Source Approval Criteria

A data source shall be approved only when:

- Data access is authorized.
- Applicable usage conditions are documented.
- Data collection methods are permitted.
- Required attribution can be provided.
- Raw, curated, derived and historical retention permissions are verified separately.
- Retention periods, expiry triggers and deletion obligations are documented.
- Required deletion and backup handling are feasible before ingestion.
- External AI processing is separately approved before use, where applicable.
- Redistribution conditions are understood.
- Credentials can be managed securely.
- Data supports the project objectives.

Sources that fail mandatory approval criteria
shall not be used. Unknown or conflicting retention conditions
shall block approval until resolved. Approval applies only to
verified uses and shall be reassessed when source terms change.

---

## 10. Required Job Posting Fields

| Field | Priority |
|---|---|
| Source job identifier | High |
| Job title | Mandatory |
| Job description | Mandatory |
| Company name | High |
| Industry | Optional |
| Country | High |
| City or region | High |
| Workplace type | High |
| Employment type | High |
| Minimum experience | High |
| Maximum experience | High |
| Minimum salary | Optional |
| Maximum salary | Optional |
| Salary currency | Optional |
| Salary period | Optional |
| Education requirements | Optional |
| Technical skills | Derived or source-provided |
| Remote eligibility | Derived or source-provided |
| Eligibility evidence | High for positive classifications |
| Posting date | High |
| Job posting URL | High |
| Data source | Mandatory |
| Collection timestamp | Mandatory |

The final field definitions will be maintained
in the Data Dictionary.

Internal job identifiers and ingestion metadata
will be generated during processing.

---

## 11. Remote Job Eligibility Strategy

Remote employment information shall be evaluated
using available job posting evidence.

Examples:

| Job Posting Information | India Eligibility |
|---|---|
| Remote worldwide, without conflicting restrictions | Eligible |
| Remote within India | Eligible |
| Explicitly accepts India-based candidates | Eligible |
| Remote US residents only | Not Eligible |
| Remote UK residents only | Not Eligible |
| Remote Canada residents only | Not Eligible |
| Remote with unspecified hiring location | Unknown |
| Time zone requirement without geographic clarification | Unknown |
| Conflicting geographic requirements | Unknown |

Workplace type, geographic hiring scope and India
eligibility shall be maintained as separate fields.

Positive eligibility classifications shall retain
supporting evidence.

Eligibility does not guarantee employment,
work authorization or contractual suitability.

---

## 12. Data Collection Strategy

### Version 1: Manual and File-Based Ingestion

- Identify permitted job market datasets.
- Download approved datasets.
- Record dataset metadata.
- Validate dataset structure.
- Import CSV and Excel files.
- Load raw records into PostgreSQL where permitted.
- Clean and transform records.
- Generate analytical datasets.
- Perform SQL and Python analysis.
- Develop Power BI dashboards.
- Execute a documented manual retention procedure before applicable deadlines.

### Version 2: Automated Data Collection

- Register for permitted API access.
- Configure API credentials securely.
- Develop source-specific ingestion modules.
- Implement request timeouts.
- Implement rate-limit handling.
- Implement retry mechanisms.
- Schedule workflows using Apache Airflow.
- Store raw records where permitted.
- Validate and transform incoming records.
- Update curated PostgreSQL tables.
- Generate pipeline execution reports.
- Automate retention checks and authorized deletion where required.

### Version 3: AI-Enhanced Data Processing

- Collect suitable NLP evaluation datasets.
- Prepare labeled job descriptions.
- Develop technical skill taxonomies.
- Implement NLP-based skill extraction.
- Evaluate extraction performance.
- Support skill gap analysis.
- Generate evidence-based career recommendations.
- Enforce approved retention and external processing conditions for NLP and AI outputs.

---

## 13. Proposed Collection Frequency

| Source Type | Proposed Frequency |
|---|---|
| Licensed static datasets | On approved dataset release |
| Job market APIs | Daily, where permitted |
| Remote job APIs | Based on source restrictions |
| Occupational reference datasets | On official updates |
| User-provided datasets | On demand |
| Synthetic datasets | During testing |

Actual collection frequency shall comply with
source-specific restrictions and project requirements.

---

## 14. Data Storage Strategy

### Raw Data Layer

Purpose:

Preserve original source records where permitted.

Local directory:

data/raw/

Proposed contents:

- Downloaded datasets.
- Authorized API responses.
- Source metadata.
- Original job posting records.

Raw data shall remain excluded from public Git tracking.

### Processed Data Layer

Purpose:

Maintain cleaned and standardized analytical records.

Local directory:

data/processed/

Proposed contents:

- Cleaned job records.
- Standardized job roles.
- Extracted technical skills.
- Remote eligibility classifications.
- Validation results.

Processed data shall remain excluded from public
Git tracking unless explicitly approved for redistribution.

### Sample Data Layer

Purpose:

Provide safe sample records for reproducible development.

Local directory:

data/sample/

Proposed contents:

- Synthetic sample datasets.
- Approved redistribution samples.
- Controlled test records.
- Dataset documentation.

Only approved sample data shall be published.

### PostgreSQL Database

Purpose:

Maintain centralized structured data for
processing and analytical queries.

Proposed storage areas:

- Raw records.
- Curated job records.
- Reference tables.
- Job-to-skill relationships.
- Ingestion metadata.
- Analytical views.

### Retention-Aware Storage

Raw and processed files, database records and derived outputs
shall be retained only within their independently verified
permissions. Raw deletion does not authorize continued storage
of curated descriptions, extracted skills or historical records.
Quarantined records, fingerprints and metadata are also subject
to applicable retention conditions.

Permitted source and batch lineage may survive raw deletion using
the nullable raw-record relationships defined in the Data Dictionary.
If lineage metadata itself must be deleted, dependent records
shall be explicitly handled before parent metadata is removed.

---

## 15. Source Metadata Requirements

Each approved dataset or API source shall maintain:

- Source identifier.
- Source name.
- Source URL.
- Source type.
- Dataset name.
- Dataset version.
- License name.
- License reference.
- Data access method.
- Collection date.
- Posting date range.
- Geographic coverage.
- Record count.
- Available fields.
- Data retention restrictions.
- Verified terms reference and applicable terms version or date.
- Raw retention period and expiry trigger.
- Curated, derived and historical retention permissions.
- Metadata, fingerprint and audit retention permissions.
- Deletion obligations and applicable deadlines.
- Backup, export and external artifact retention conditions.
- External AI processing and provider retention permissions, if applicable.
- Retention review date and responsible owner.
- Redistribution permissions.
- Attribution requirements.
- Verification date.
- Approval status.

---

## 16. Dataset Evaluation Register

| Evaluation Field | Value |
|---|---|
| Dataset Name | Pending |
| Source | Pending |
| Dataset URL | Pending |
| Dataset Version | Pending |
| License | Pending |
| Record Count | Pending |
| Number of Columns | Pending |
| Job Description Availability | Pending |
| Geographic Coverage | Pending |
| Remote Job Availability | Pending |
| Salary Availability | Pending |
| Experience Availability | Pending |
| Posting Date Range | Pending |
| Missing Value Percentage | Pending |
| Duplicate Rate | Pending |
| Redistribution Permission | Pending |
| Raw Retention Period and Expiry Trigger | Pending |
| Curated and Derived Retention Permission | Pending |
| Historical and Lineage Retention Permission | Pending |
| Deletion and Backup Obligations | Pending |
| External AI Processing Permission | Pending / Not Applicable |
| Retention Feasibility Review | Pending |
| Final Selection Status | Pending |

This register will be completed after actual
dataset inspection and permission verification.

---

## 17. Data Quality Assessment

Each selected dataset shall be evaluated for:

- Total record count.
- Column count.
- Missing mandatory fields.
- Missing optional fields.
- Duplicate records.
- Invalid data types.
- Invalid dates.
- Inconsistent job titles.
- Inconsistent location values.
- Missing job descriptions.
- Invalid salary ranges.
- Invalid experience ranges.
- Geographic coverage.
- Target job role coverage.
- Remote eligibility coverage.

Data quality findings shall be documented before
the dataset is approved for analytical processing.

---

## 18. Data Source Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Restricted source access | Collection unavailable | Use approved alternative sources |
| API rate limits | Collection delays | Respect limits and configure schedules |
| Outdated datasets | Limited current relevance | Track posting and collection dates |
| Missing descriptions | Reduced skill extraction coverage | Select suitable datasets |
| Missing salary information | Incomplete salary analysis | Report salary coverage |
| Duplicate postings | Inflated demand statistics | Implement deduplication |
| Geographic bias | Misleading market comparisons | Report geographic coverage |
| Unclear remote eligibility | Incorrect recommendations | Preserve unknown classifications |
| API schema changes | Pipeline failures | Validate incoming schemas |
| API service discontinuation | Source unavailable | Maintain modular ingestion |
| License restrictions | Publishing limitations | Verify redistribution permissions |
| Credential exposure | Security incident | Use secure environment variables |
| Unknown retention conditions | Unauthorized storage | Block approval until verified |
| Retention expiry | Restricted data retained | Track deadlines and execute controlled deletion |
| Multi-source retention conflicts | Restricted derived information retained | Rebuild from permitted sources or delete affected records |
| Stale exports or backups | Indirect retention of restricted data | Track copies, verify cleanup and control restoration |
| External AI retention | Unauthorized third-party processing | Verify provider and source permissions before transfer |

---

## 19. Data Governance Requirements

- Use only authorized data collection methods.
- Document dataset licenses.
- Maintain source attribution.
- Respect retention restrictions.
- Exclude confidential employer and client data.
- Avoid unnecessary personal information.
- Protect API credentials.
- Review datasets before publishing.
- Review notebook outputs before publishing.
- Review Power BI files for embedded restricted data.
- Review derived outputs for source restrictions.
- Maintain source traceability.

The MIT software license of the repository does not
automatically apply to third-party datasets.

### Source-Specific Retention Policy

Before ingestion, document the applicable retention period,
expiry trigger, permitted processing and deletion obligations
for each approved source. Do not assume that public access,
a dataset license or API availability permits indefinite storage.
Evaluate raw records, curated records, extracted skills,
historical observations, fingerprints, metadata, aggregates
and analytical outputs independently.

### Multi-Source Retention

When a source association expires, identify all affected jobs
and derived records. Retain only information supported by
remaining permitted sources or independently verified retention
rights. Rebuild curated records and skills from authorized
inputs when necessary; otherwise delete affected records.
Another source association does not authorize retaining
restricted information from the expired source.

### Authorized Deletion Workflow

1. Identify the applicable policy, deadline and affected records.
2. Identify dependent database records and external copies.
3. Determine which raw, curated, derived and lineage data may remain.
4. Remove restricted records and update permitted lineage transactionally.
5. Rebuild affected jobs from authorized sources where appropriate.
6. Recalculate affected analytics and refresh or remove stale extracts.
7. Validate referential integrity and verify external cleanup.
8. Record permitted audit information and unresolved cleanup failures.

Failed cleanup shall remain open for retry or escalation;
affected outputs shall not be published until restrictions are met.
Audit records shall not contain restricted payloads or identifiers.

### External Artifacts and Backups

Apply retention conditions to raw and processed files, quarantine
files, database exports, backups, logs, notebooks, reports,
Power BI embedded datasets, dashboard exports and application caches.
Track affected copies and verify removal within applicable deadlines.
Backup restoration shall not reintroduce expired data into active
processing; apply required deletion controls before restored data
is made available. Sources shall not be approved if their deletion
obligations cannot be met by the proposed backup strategy.

### AI Data Governance

Before external NLP or AI processing, verify source permission for
transfer and processing, and provider terms for storage, logging,
training use and deletion. Restrict prompts, evaluation datasets,
responses and caches to authorized content. If permissions cannot
be established, use permitted local processing or omit the feature.

### Version-Based Retention Controls

| Version | Control |
|---|---|
| V1 | Documented manual retention checks and deletion procedure |
| V2 | Automated retention checks and deletion workflows where required |
| V3 | Retention controls for NLP, AI processing and application outputs |

All versions shall meet applicable deadlines; automation is not a
prerequisite for compliance. Actual source conditions and deletion
feasibility must be verified before approval.

Related documents: [Data Dictionary](data_dictionary.md) and
[System Architecture](architecture.md).

---

## 20. Source Approval Status

| Status | Description |
|---|---|
| Candidate | Potential source identified |
| Under Review | Access and permissions being evaluated |
| Approved | Source meets mandatory requirements |
| Rejected | Source fails mandatory requirements |
| Blocked | Source depends on unresolved access |
| Active | Source integrated into the project |
| Inactive | Source no longer used; applicable retention and deletion obligations remain |

All external sources are initially classified
as candidates until verified.

If permissions expire or change, suspend affected collection and
processing, reassess approval and execute required retention actions.

---

## 21. Initial Dataset Selection Strategy

The Version 1 dataset should preferably contain:

- At least 1,000 job postings.
- Relevant technical job roles.
- Job titles.
- Job descriptions.
- Company information.
- Geographic information.
- Workplace information.
- Posting dates where available.
- Experience requirements where available.
- Salary information where available.
- Documented usage permissions.

A smaller dataset may be used for initial development
if suitable larger datasets are unavailable.

Additional datasets may be integrated to improve
coverage after schema and permission evaluation.

---

## 22. Conclusion

The AI Job Market Intelligence platform will use
a structured and responsible data collection strategy.

Version 1 will prioritize approved static datasets
and file-based ingestion.

Version 2 will introduce permitted automated data
collection using APIs and Apache Airflow.

Version 3 will extend data processing capabilities
through NLP and AI-powered career intelligence.

Final data source selection will depend on verified
permissions, dataset quality, geographic coverage,
technical feasibility and business relevance.

---

Author: Raavi Navyasri

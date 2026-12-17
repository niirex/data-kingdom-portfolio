# Data Engineering & Analytics Portfolio

I build data systems that connect business questions to trustworthy results. My work spans platform design, governed data engineering, and PostgreSQL analysis.

| Project | Technical focus | Evidence |
| --- | --- | --- |
| [Data Kingdom](#data-kingdom) | Business governance, data acquisition, reproducible engineering, decision support | 77 ORDER regression tests passed at the first workflow checkpoint. A later integration test verified identical join output digests across Python and SQLite. |
| [Transaction Fraud Analysis](#transaction-fraud-analysis) | SQL profiling, exception analysis, label and flag comparison | Profiled 6,362,620 transaction records in PostgreSQL. Cross-tabulated fraud labels and flags and investigated balance anomalies by transaction type. |

## Data Kingdom

**Universal Data Intelligence (UDI) · An organization’s path from business purpose to trustworthy decisions**

I’m building Data Kingdom around one architectural idea: a universal platform can serve many organizations through one core architecture, while each organization defines its own Data Kingdom. Each organization brings its own missions, responsibilities, rules, and data. The platform carries that context through acquisition, engineering, and use so a result can be traced back to the purpose it serves and the evidence behind it.

### The platform vision

```mermaid
flowchart LR
    A["Business purpose and governance"] --> B["Acquire and register data"]
    B --> C["Prepare and verify data"]
    C --> D["Use approved evidence"]
    D --> E["Review outcomes"]
```

| Stage | What the platform is building |
| --- | --- |
| **Step 1 · Define the organization and its purpose** | Model organizations, units, business objectives, and missions. Connect responsibilities, policies, principles, and external requirements to the work they govern. This gives the platform a way to ask who owns a decision, what it serves, and which rules apply. |
| **Step 2 · Bring data into the organization’s governed environment** | Register datasets and sources, acquire data from sources such as files and PostgreSQL, retain evidence of how the data entered, and control extraction and access. Quality evidence and readiness decisions help determine whether a specific artifact can be used for an intended purpose. |
| **Step 3 · Prepare, verify, and track the data** | ORDER is the dependency-aware engineering layer. It sequences operations, lets users select a supported engine, checks readiness at handoffs, and records how each result was produced. The validated first workflow covers profiling, missingness checks, reviewed standardization, exact-key joins, and projection. |
| **Downstream use · Put approved data to work** | The vision extends to analysis, reporting, and AI-assisted questions grounded in governed data. Existing retrieval and answer capabilities are foundations for that direction. The broader goal is to let users inspect a result’s source and approval context, then use what they learn to guide the next decision. |

### One architecture, many organizations and teams

Data Kingdom is designed to serve multiple organizations at the same time. Each organization has its own Data Kingdom, with its own users, organizational units, responsibilities, policies, and datasets. Organizational boundaries determine which records a person can access. Within an organization, assigned responsibilities and permissions determine what a person can do.

Personnel can work simultaneously across different parts of the platform. An ingestion operator can register a source while a data engineer prepares another dataset, a reviewer evaluates readiness, and an analyst works with previously approved data. Independent work can proceed in parallel, while required approvals still gate the downstream operations that depend on them.

The organizational model and governed API paths provide the foundation for this design. The concurrent, multi-organization operating model is part of the broader platform vision.

### The engineering scope

The planned ORDER engine covers ten capabilities. They share the same organizational context and build on the acquisition and governance foundation.

| Capabilities | What they contribute |
| --- | --- |
| **Profiling and discovery**, **Cleaning and remediation** | Understand what arrived and address identified problems through controlled changes. |
| **Validation and quality assurance**, **Standardization** | Test explicit quality rules and apply reviewed definitions or mappings. |
| **Integration and harmonization**, **Transformation and modeling** | Combine compatible sources and shape the output for a specific analytic purpose. |
| **Enrichment and reduction**, **Privacy and protection** | Add useful context, retain the necessary fields, and protect sensitive information. |
| **Metadata and lineage**, **Reconciliation and verification** | Trace inputs, rules, and outputs, and check that results match what the operation was meant to produce. |

### What this looks like in practice

Consider a finance team preparing an oversight report. This is an illustrative use case.

1. The organization defines the reporting mission, assigns responsibility, and specifies who can approve data use.
2. A source file and a reference table are registered. Their acquisition evidence and intended use travel with the data.
3. ORDER checks missingness, applies a reviewed code mapping, and joins on the standardized key. If a required check fails or readiness is withdrawn, the dependent operation is blocked.
4. The report consumer receives the fields required for that purpose. The end-state design lets them trace a figure back to its sources, transformations, and approval evidence.

### Implementation evidence

- **Governed handoffs.** PostgreSQL integration tests verified that a downstream operation rejects an output from the wrong workflow and blocks use after readiness is withdrawn. Completed runs remain visible in history.
- **Reproducible execution.** Python and SQLite produced identical output digests for the same governed exact-key join. Both execution paths use shared input checks and independent output verification.
- **Operational visibility.** Workflow status reports retained runs and blocked dependencies. Run lookup recovers the caller’s retained run IDs by workflow and operation.
- **Regression coverage.** The first governed workflow checkpoint passed 77 tests covering ORDER authorization, governed assessments, PostgreSQL artifact eligibility, and workflow integration.

I designed and implemented the workflow’s API and execution paths and validated its governance and integrity checks. The current evidence covers specific implemented capabilities. The full platform lifecycle and the complete ORDER module set remain in development.

**Core technologies**  
Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, SQLite, pytest, Git, and GitHub Actions.

The implementation repository is private. This portfolio uses an illustrative scenario and summarizes verified engineering work.

## Transaction Fraud Analysis

**PostgreSQL investigation of 6.36 million transaction records**

I profiled transaction types, amounts, balances, and fraud indicators. I checked for nulls and duplicates, compared fraud labels with flags, and grouped balance inconsistencies by transaction type.

| Check | Finding |
| --- | --- |
| Records profiled | 6,362,620 |
| Exact duplicate rows | 0 |
| SQL nulls | 0 across the 11 checked fields |
| Transactions labeled as fraud | 8,213 |
| Fraud-labeled transactions also flagged | 16 |

The label and flag measure different things in this dataset. The overlap was **16 of 8,213 fraud-labeled transactions**. I treated that as a descriptive finding about these fields, since evaluating detection performance would require knowing how the flag was generated and what it was intended to catch.

### Example SQL

This cross-tab keeps the label and flag visible together and counts all four possible combinations when present.

```sql
SELECT isfraud, isflaggedfraud, COUNT(*) AS transactions
FROM public.transactions
GROUP BY isfraud, isflaggedfraud
ORDER BY isfraud, isflaggedfraud;
```

I also compared expected and observed balance changes by transaction type. Grouping by type helped isolate cases for review where a single balance formula could produce misleading results across the full ledger.

**Stack**  
PostgreSQL, SQL.


## Governed AI foundation — December 2026

The independent UDI project has progressed to a governed AI recommendation foundation, with automated regression and database integration validation. The work emphasizes evidence-based recommendations, authorization boundaries and human oversight. It remains under development; production AI execution and full security clearance are not claimed.

## Customer Segmentation & Predictive Analytics

**Portfolio project | Python, RFM analysis, clustering, Power BI**

- Analyzed 5,878 customers and $17.7 million in transaction data.
- Used recency, frequency and monetary value (RFM) features to characterize purchasing behavior and applied clustering to identify customer segments.
- Used exploratory analysis and Power BI reporting to communicate behavioral patterns and potential retention and engagement opportunities.

The analysis is intended to support business decisions; realized commercial impact and out-of-sample predictive performance are not established here.

## Sales Performance & Business Intelligence

**Portfolio project | SQL, Python, Power BI**

- Compared sales across regions and product categories to investigate revenue trends and performance differences.
- Developed KPI reporting and interactive dashboards for communicating business performance.
- Related repository: [Retail Sales Analytics & Forecasting](https://github.com/niirex/latest-project).

## Hospital Patient Data Analysis

**Portfolio project | SQL, PostgreSQL, Tableau**

- Used SQL aggregation and exploratory analysis to examine patient and operational data.
- Developed analytical queries and Tableau visualizations to communicate findings.
- No patient-level data is published in this overview.

## Multimodal Retrieval-Augmented Generation (RAG)

**Portfolio project | Python, AWS, generative AI**

Explored a modular retrieval-augmented generation workflow involving content ingestion, semantic representation, retrieval, contextual augmentation and language-model responses. The project investigated how retrieved context can support AI answers across multiple information modalities. No benchmark or production deployment is claimed here.

## About this portfolio

Rexford Laryea Mensah — M.S. Computer Science (Data Science), Indiana State University, May 2026.

These projects represent academic study, independent learning and hands-on development, including AI-assisted engineering. They are not claims of senior-level industry experience. Project summaries without linked implementation artifacts are based on prior project descriptions; source code, datasets and reproducible results have not been verified for those entries.

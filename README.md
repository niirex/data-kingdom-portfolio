# Data Kingdom — Governed Data Engineering

I’m building Data Kingdom, a data intelligence platform that helps organizations prepare and validate data for a defined business purpose. This case study covers an implemented workflow that turns approved source records into a structured result with traceable inputs and processing steps.

## What I built

1. **Profile the source and check data quality.** The workflow profiles source records and checks for missing values and nulls against declared thresholds.
2. **Standardize values.** A reviewed policy maps source values to consistent codes before downstream processing.
3. **Join and shape the result.** A governed exact-key join combines approved inputs. A projection selects and renames fields for the output.
4. **Track how the result was produced.** Each run retains its workflow identity and engine. A status endpoint shows completed operations and identifies dependencies that block progress.

## How I verified it

- **Reproducibility.** Python and SQLite produced identical output digests for the same governed join.
- **Governance.** Integration tests verified that downstream processing is blocked when required readiness is withdrawn, while completed runs remain visible in the history.
- **Regression testing.** The first workflow checkpoint passed 77 tests covering ORDER authorization, governed assessments, PostgreSQL artifact eligibility, and workflow integration.

## Technology

Python, FastAPI, PostgreSQL, SQLite, SQLAlchemy, pytest, Git, and GitHub Actions.

## My role

I designed the workflow, implemented its API and execution paths, and validated the approval checks, output integrity, and regression behavior. I use pull requests and security checks to review changes before merging them.

The implementation repository is private. This case study describes the workflow and its verification at a level I can discuss in an interview.

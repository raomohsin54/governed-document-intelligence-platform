# From Paper Operations to Governed Data Products

A production Data & AI case study showing how a handwritten operational process was transformed into a governed platform connecting document intelligence, operational reconciliation, human decision controls, finance and trusted analytics.

## What the case study demonstrates

- Enterprise data platform architecture
- Governed AI and document intelligence
- Human-in-the-loop workflow design
- Snowflake and dbt data products
- Operational and finance workflow applications
- Deterministic validation and reconciliation
- Data governance and auditability
- Exception-based processing
- Production rollout and hypercare

## Production snapshot

- 50+ runsheets processed on a typical operational day
- 163 runsheets processed in an initial WA production snapshot
- 155 correction workflows completed
- 66 subcontractor records finance-ready at snapshot time
- 2 purpose-built Snowflake workflow applications

The published metrics are anonymised and intentionally separated from confidential company data.

## Core design principle

**AI accelerates. Humans remain accountable.**

AI is used to reduce the effort required to interpret unstructured documents, while operational and financial decisions remain governed through deterministic validation, reconciliation and human approval.

## Architecture

The platform follows a governed flow from:

`Operational Documents → Document Intelligence → Immutable Evidence → Validation & Reconciliation → Human Review → Trusted Data → Finance & Analytics`

Two purpose-built workflow applications support the operating model:

- **Runsheet Management App** for operational review, correction and approval
- **RCTI Finance App** for finance readiness, exception management and subcontractor payment processing

## Business outcome

The platform shifts a heavily manual paper-based process toward governed, exception-based operations.

The same trusted data foundation now supports:

- operational review and reconciliation
- human approval of hours and deductions
- compliance controls
- finance readiness
- weekly subcontractor RCTI/payment processing
- operational and cost visibility

## Technology

Snowflake · dbt · Azure Data Factory · Azure Document Intelligence · Power BI · Streamlit / Snowflake Applications · SQL · Python

## Public-safe case study

This repository intentionally excludes company-specific names, financial values, internal object names, source mappings, credentials, production screenshots and sensitive operational data.

## Live case study

https://raomohsin54.github.io/governed-document-intelligence-platform/

## Author

**Mohsin Mukhtiar**  
Data & Analytics Lead  
Perth, Western Australia

LinkedIn: https://www.linkedin.com/in/mohsin-mukhtiar  
GitHub: https://github.com/raomohsin54

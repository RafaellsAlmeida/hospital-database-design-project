# Hospital Database Design Project

## TL;DR
- What: Relational hospital-administration schema design package with ERD, data dictionary, and load-order documentation.
- Impact: Converts domain requirements into a normalized model with explicit referential integrity strategy.
- Review fast: open `assets/erd.png` and `docs/final-ordered-insert-statements.pdf` first.

## Overview
This project documents end-to-end database design for a hospital administration use case, including conceptual modeling, schema documentation, and insert-order planning for safe data loading.

## Problem
Healthcare admin processes involve tightly related entities (patients, wards, nurses, doctors, treatments, charges). Without a structured schema and loading plan, data quality and referential integrity break down quickly.

## Solution
I produced a structured database design package:
- ERD source and rendered portfolio visual.
- Data dictionary and design documentation.
- Ordered insert strategy to prevent foreign-key violations.

## Architecture / Data Flow
Conceptual entity groups represented in this model:
- Care delivery: Patient, Ward, Care, Treatment Administration.
- Staffing: Nurse, Doctor, Certification, Nurse-Cert relationships.
- Financials: Charge and itemized billing entities.

Data flow:
1. Define core entities and keys.
2. Model relationships and constraints.
3. Load reference tables before dependent/bridge tables.

See visuals in `assets/erd.png` and `assets/integrity-flow.png`.

## Stack
- Relational database design principles (normalization and FK planning)
- ERD modeling with Draw.io
- Technical documentation and SQL-oriented loading strategy

## Setup / Repro Steps
1. Open ERD source: `artifacts/hospital-admin-erd.drawio`.
2. Review document index: `docs/README.md`.
3. Read the design rationale in `docs/hospital-admin-design-document.pdf`.
4. Validate load-order strategy in `docs/final-ordered-insert-statements.pdf`.

## Results
- Produced a complete schema-design package suitable for implementation handoff.
- Captured key entity relationships across care, staffing, and billing domains.
- Defined insertion sequencing to reduce FK constraint failures during data loads.

## Screenshots / Visuals
- ERD portfolio render: `assets/erd.png`
- Referential integrity load order: `assets/integrity-flow.png`

## Tradeoffs & Next Improvements
- Tradeoff: this repository is design-first and does not yet include executable SQL migration scripts.
- Improvement: add `sql/` DDL and seed files aligned to the documented model.
- Improvement: add sample integrity tests and query examples for verification.

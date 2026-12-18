# Decisions log

Every cleaning or analysis choice, in the order I made it.

## 001 · Join on council code, not name
- Date: 2026-12-18
- Where: notebooks/02_clean.ipynb
- Decision: join the gas, electricity and deprivation tables on lad_code
- Why: council names are spelt differently between files
- Effect: rows matched / unmatched
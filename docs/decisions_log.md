# Decisions log

Every cleaning or analysis choice, in the order I made it.

| id | summary | date              | file  | decision | why | effect |
| --- | --- | --- | --- | --- | --- | --- |
| 001 | Look at the subquestions, work backwards from the charts | 2026-12-18 | notebooks/01_ingest.ipynb | Derive rows and columns needed to create the necessary chart |  To ensure the correct data is used  | Answer will or won't be accurate |
| 002 | Join on council code, not name | 2026-12-18 | notebooks/02_clean.ipynb | Join the gas, electricity and deprivation tables on lad_code | Council names are spelt differently between files | Rows will or won't match |
| 003 | Use 2021 as the baseline year | 2026-12-20 | notebooks/01_ingest.ipynb | 2021 on both gas and electricity tables shows the  point before and the point the prices increased.   | The few years before this (2019/2020) were the lockdown and may contain inaccuracies | Accuracy of readings and prices |
| 004 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

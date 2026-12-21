# Decisions log

Every cleaning or analysis choice, in the order I made it.

| id | summary | date              | file  | decision | why | effect |
| --- | --- | --- | --- | --- | --- | --- |
| 001 | Look at the subquestions, work backwards from the charts | 2026-12-18 | notebooks/01_data_ingest.ipynb | Derive rows and columns needed to create the necessary chart |  To ensure the correct data is used, this can be used to verify later  | Answer will or won't be accurate |
| 002 | Join on council code, not name | 2026-12-18 | notebooks/03_clean.ipynb | Join the gas, electricity and deprivation tables on lad_code | Council names are spelt differently between files | Rows will or won't match |
| 003 | Use 2021 as the baseline year | 2026-12-20 | notebooks/01_data_ingest.ipynb | 2021 on both gas and electricity tables shows the  point before and the point the prices increased.   | The few years before this (2019/2020) were the lockdown and may contain inaccuracies | Accuracy of readings and prices |
| 004 | Loaded 2015 - 2025 for both gas and electricity files | 2026-12-20 | notebooks/01_data_ingest.ipynb | I chose to load only data from 2015 to 2025 for the Gas and Electricity files | Prior to 2015 the data references old council boundaries. 2015 onwards uses todays council boundaries | Matching council boundaries in both tables |
| 005    | Gas file is weather corrected, Electricity file isn't                                                      | 2026-12-20           | notebooks/01_data_ingest.ipynb                               | The gas file is the weather corrected version, whereas the electricity file isn't, so the two fuels differ on this point                                                                              | Both files had the latest years data so is more upto date                                                                                                      | The electricity file takes weather conditions into account and the gas file does not and may effect accuracy (this limitation is also referenced in the final report) |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |

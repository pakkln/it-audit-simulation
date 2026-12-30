# IT Audit Simulation

## Project Overview

This project simulates an IT audit engagement for a fictional
financial services company.

The objective is to demonstrate how Python, pandas and SQL
can be used for data preparation, IT control testing,
evidence validation and audit reporting.

## Audit Objectives

1. Identify simulated active accounts belonging to potential leavers.
2. Identify violations of segregation of duties.
3. Detect transactions approved above authorized limits.
4. Identify duplicate and missing transaction IDs.

## Control Testing Results

| Control | Population | Exceptions | Exception Rate | Risk Rating |
|---|---:|---:|---:|---|
| C01 - User Access Deprovisioning | 16 | 4 | 25.0% | High |
| C02 - Segregation of Duties | 1,000 | 4 | 0.4% | High |
| C03 - Approval Limits | 1,000 | 283 | 28.3% | High |
| C04 - Transaction ID Integrity | 1,000 | 3 | 0.3% | Medium |

C01 is based on 16 potential leavers identified from 906 November employee records. C04 sequence gaps are reported separately from affected records.

## Tools

- Python
- pandas
- SQL (SQLite)
- Google Colab

## Project Files

- [Control Testing](notebooks/01_control_testing.ipynb)
- [Audit Reporting](notebooks/02_audit_reporting.ipynb)
- [Risk Control Matrix](documentation/risk_control_matrix.md)
- [Data Dictionary](documentation/data_dictionary.md)
- [Control Summary](reports/control_summary.csv)

## Data Sources

- [CMU CERT Insider Threat Test Dataset (r4.2)](https://doi.org/10.1184/R1/12841247.v1) — CC BY 4.0 and accompanying ExactData End User Agreement.
- [IBM Transactions for Anti-Money Laundering](https://github.com/IBM-Labs/AML-Data) — CDLA-Sharing-1.0 for the dataset.

Both datasets are synthetic. Original datasets and detailed exception evidence are not distributed in this repository.

Users should obtain the datasets from their respective providers and comply with the applicable license terms.

To respect dataset licensing and redistribution restrictions, source datasets and detailed exception evidence are excluded from this repository. Aggregate control testing results are provided for review without requiring notebook execution.

## Reproduction

1. Obtain CERT r4.2 and IBM AML datasets from the official sources above. Review their applicable license terms.
   Place the following files in a `data/` folder in the notebook runtime's working directory:
   - `2010-11.csv` (CERT LDAP)
   - `2010-12.csv` (CERT LDAP)
   - `HI-Small_Trans.csv` (IBM AML)
2. Open Notebook 1 in Google Colab and run all cells.
3. Download the generated evidence.zip file.
4. Open Notebook 2 and upload evidence.zip when prompted.
5. Run all cells to generate the control summary and review the audit findings.

Install the dependencies listed in requirements.txt if needed.

## Limitations

- Employment and system account statuses are simulated for control testing.
- Maker and Checker assignments, approval limits and transaction IDs are simulated.
- Transaction amounts are not representative of actual financial services operations.
- Financial exposure measurements do not represent confirmed financial losses.
- Risk ratings are illustrative, calculated as likelihood multiplied by impact.
- The results do not establish actual control effectiveness or verified root causes.

# Overdraft Data Quality and Account Monitoring Analysis

## Project Overview

This project demonstrates how Python, SQL, and data quality controls can be used to monitor overdraft activity across account, manager, event, and balance datasets.

The project uses synthetic banking-style data to simulate a data foundations workflow involving source file ingestion, validation, exception reporting, balance reconciliation, SQL analysis, and overdraft exposure reporting.

**All data used in this project is mock data created by David Wang and does not represent real customer or financial institution data**

## Business Problem

Financial institutions rely on accurate account, balance, and event data to monitor overdraft exposure and support operational reporting.

This project analyzes four source datasets to answer questions such as:

* Are there missing or invalid account manager assignments?
* Are account balances tied to valid accounts?
* Are there duplicate account or balance records?
* Do reported balances reconcile against daily event activity?
* Which accounts exceed their approved overdraft limits?
* Which account managers oversee the highest overdraft exposure?

## Datasets

The project uses four synthetic CSV files:

| File                   | Description                                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| `accounts.csv`         | Account master data, including account number, transit number, overdraft limit, and Account Management Code |
| `account_managers.csv` | Account manager reference data mapped by Account Management Code                                            |
| `account_events.csv`   | Daily account event activity, including deposits, withdrawals, fees, and comments                           |
| `account_balances.csv` | Daily account balance snapshots                                                                             |

## Tools Used

* Python
* pandas
* SQLite
* SQL
* matplotlib
* Jupyter Notebook

## Key Skills Demonstrated

* Data ingestion from CSV files
* Data quality validation
* Exception reporting
* Referential integrity checks
* Balance reconciliation
* Variance analysis
* SQL joins and aggregations
* Overdraft utilization reporting
* Account manager exposure analysis
* Data visualization
* Business documentation

## Data Quality Checks

The notebook performs checks for:

* Duplicate account numbers
* Missing Account Management Codes
* Invalid overdraft limits
* Account Management Codes not found in the manager reference file
* Blank Account Management Codes in the manager file
* Special characters in free-form comment fields
* Events linked to invalid accounts
* Invalid fee amounts
* Duplicate account balance snapshots
* Balance records linked to invalid accounts

## Reconciliation Logic

The project reconciles daily account balances using the following logic:

```text
Expected Balance = Prior Day Balance + Daily Event Total
Variance = Reported Current Balance - Expected Balance
```

Rows with non-zero variance are flagged for investigation.

## Reports Created

The notebook produces:

* Data Quality Summary
* Exception Report
* Balance Reconciliation and Variance Report
* SQL Analysis Queries
* Overdraft Utilization Report
* Account Manager Exposure Report
* Visual Summary Charts

## Project Structure

```text
overdraft-data-quality-analysis/
│
├── data/
│   ├── accounts.csv
│   ├── account_managers.csv
│   ├── account_events.csv
│   └── account_balances.csv
│
├── notebooks/
│   └── overdraft_analysis.ipynb
│
└── README.md
```

## How to Run

1. Install the required Python packages:

```bash
python3 -m pip install pandas matplotlib notebook
```

2. Open Jupyter Notebook:

```bash
python3 -m notebook
```

3. Open the notebook:

```text
notebooks/overdraft_analysis.ipynb
```

4. Run the notebook cells from top to bottom.

## Disclaimer

This project is for portfolio and learning purposes only. All datasets are synthetic and were created to demonstrate data analysis, data quality, reconciliation, and reporting techniques.
